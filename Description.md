# Welcome to Eshelon!

**Эшелон** - это распределенная очередь задач, разработанная в СКБ-Контур. Является аналогом RabbitMQ, Celery и др. Эшелон позволяет работать с тяжелыми операциями (например, обработка, анализ и печать PDF).
Принцип распределенной очереди применяется в веб-приложениях, чтобы тяжелые задачи не обрабатывались во время работы http-запроса.
Работать с Эшелоном можно как через API, так и через клиент. 

## Роли

В Эшелоне есть 2 взаимодействующие роли: Producer и Consumer.

Producer - программа, которая генерирует задачи и складывает их в очередь. Может откладывать, продлевать задания.

Consumer - программа-обработчик, которая забирает задачи, выполняет их и отправляет, куда нужно. Периодически может обращаться к очереди, чтобы проверить, есть ли задания. Можеть брать задания одного или нескольких типов.

## Принцип работы

При поступлении запроса задача не выполняется сразу, а поступает в очередь. Это спасает consumer’а от перегрузки, если он уже занят обработкой какой-то задачи. Consumer сам заберет задачу, когда будет готов. 

## Методы работы 

**Добавить задание.** Задачи складывают в очередь Producer’ы. Все задачи попадают в отдельное файловое хранилище. Это гарантирует сохранность задания.  Очередь отправляет сообщение о статусе добавления задания.

`namespace Kontur.Echelon`
`{`
    `public enum EchelonPutResult`
    `{`
        `Success = 0,`
        `ConflictingId = 1,`
        `IncorrectArguments = 2,`
        `ServiceUnavailable = 3,`
        `Unauthenticated = 4,`
        `UnknownError = 5`
    `}`
`}`

В запросе на добавление может быть несколько заданий. Если хоть одно не может быть добавлено в очередь, то операция провалится целиком - все задания не будут добавлены.
У каждого задания есть параметры id, type, content(ключ-значение из словаря). Заданиям можно назначать приоритеты (priority), если они работают в рамках типов. 

public EchelonTaskOptions(

           EchelonRetry[] retryStrategies,
           int maxAttempts = 5,
           int initialDelaySeconds = 0,
           int timeToLiveSeconds = -1,
           int priority = 0
       )

       [JsonConstructor]
       internal EchelonTask(Guid id, string type, IDictionary<string, string> content)
       {
           Id = id;
           Type = type;
           Content = content;
       }

       [JsonProperty(PropertyName = "id", Required = Required.Always)]
       public Guid Id { get; private set; }

       [JsonProperty(PropertyName = "type", Required = Required.Always)]
       public string Type { get; private set; }

       [JsonProperty(PropertyName = "content", Required = Required.Always)]
       public IDictionary<string, string> Content { get; private set; }


**Взять задание.** Из очереди задачи забирают consumer’ы. После выполнения задания Consumer отправляется очереди сообщение о выполненном задании (Acknowledge). 

`namespace Kontur.Echelon`
`{`
   `public enum EchelonAcknowledgeResult`
   `{`
       `Success = 0,`
       `ServiceUnavailable = 1,`
       `Unauthenticated = 2,`
       `UnknownError = 3`
   `}`
`}`

Если Consumer не успевает отправить сообщение, то задание снова может стать доступным, и его может взять другой Consumer. Чтобы этого не произошло, Consumer должен отправить уведомление в течение определенного времени. Время можно указать в значении параметра retryDelaySeconds.


**Продлить время. **У Consumer’а есть возможность продлить время для выполнения задания или перенести его на другое время. Иначе задача может исчезнуть.

Задание исчезает из очереди, если:
* заканчиваются попытки его выполнения (maxAttempts)
* закончилось время жизни задания (ttl) 

Если задание не выполнено, и не отправлено сообщение о выполнении, заработает стратегия попыток повторного выполнения задания через retryDelaySeconds.

**Настройка retryDelayseconds. **

Consumer продолжает запрашивать задание с той же частотой, но в очередь оно возвращается реже. Попытки не заработают, если задание продлили. При этом попытки взять задание начнутся не сразу. 

Возврат задания в очередь определяет retryDelaySeconds. 

Значение параметра меняется от попытки к попытке. За настройку retryDelaySeconds отвечает retryStrategy.

Какие бывают стратегии: 
* linear - время одинаковое для всех попыток, оно не меняется.
* exponential - время увеличивается в два раза от попытке к попытке.
* linearbackoff - задержка увеличивается на retryDelaySeconds с каждой попыткой.

**Комбинирование стратегий.** Можно комбинировать стратегии, то есть задавать их выполнение по очереди. Например, несколько раз задание будет доступно по linear, затем по exponential.

Для комбинирования стратегий вместо одного параметра retryStrategy используется массив retryStrategies. В этом массиве должны содержаться все элементы retryStrategy.

Для одной стратегии нужно определить параметры:
* AttemptsCount  - сколько раз будет использоваться стратегия
* RetryStrategy - название стратегии
* BaseDelaySeconds - базовая задержка для стратегии. Повторяет логику retryDelaySeconds.

[JsonConverter(typeof(StringEnumConverter))]
       public EchelonRetryStrategy RetryStrategy { get; }
       public int AttemptsCount { get; }
       public int BaseDelaySeconds { get; }
       public static EchelonRetry Linear(int baseDelaySeconds = 600, int attemptsCount = 5)
           => new EchelonRetry(EchelonRetryStrategy.Linear, baseDelaySeconds, attemptsCount);
 
       public static EchelonRetry LinearBackoff(int baseDelaySeconds = 600, int attemptsCount = 5)
           => new EchelonRetry(EchelonRetryStrategy.LinearBackoff, baseDelaySeconds, attemptsCount);
 
       public static EchelonRetry Exponential(int baseDelaySeconds = 600, int attemptsCount = 5)
           => new EchelonRetry(EchelonRetryStrategy.Exponential, baseDelaySeconds, attemptsCount);
 
 
AttemptsCount  не учитывается для последней стратегии в массиве. Стратегия будет использоваться, пока не закончится maxAttempts. Например, если у первой стратегии AttemptsCount=3, а у второй AttemptsCount=5, а у задания maxAttempts=15, то вторая стратегия применится не 5, а 12 раз.





