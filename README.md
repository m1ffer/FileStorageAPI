# FileStorageAPI

## 1. Что это за проект
`FileStorageAPI` — HTTP-сервер, который предоставляет API для операций над файлами и директориями локальной файловой системы.

Каждый HTTP-запрос к пути `/**` интерпретируется как операция над ресурсом внутри базовой директории:
- тип ресурса определяется формой URL:
- путь с завершающим `/` -> директория;
- путь без завершающего `/` -> файл.

Проект реализует:
- чтение файлов и директорий (`GET`);
- создание, дописывание, перезапись и удаление (`POST`, `PUT`, `DELETE`);
- нестандартные файловые операции копирования и перемещения (`COPY`, `MOVE`);
- контроль согласованности через ETag и условные заголовки;
- защиту от выхода за пределы `BASE_DIR`;
- защиту от конфликтов конкурентного доступа (`423 Locked`).

## 2. HTTP-контракт

### 2.1 Общие свойства API
- Все маршруты маппятся на `/**`.
- Контент файла читается/пишется как UTF-8.
- Ошибки возвращаются строкой (`text/plain`) с текстом причины.
- Для `GET` используется `StreamingResponseBody` (потоковая отдача).

### 2.2 Правила интерпретации URL
- `/a/b/c.txt` -> ресурс `File`.
- `/a/b/c/` -> ресурс `Directory`.
- Преобразование URL в путь файловой системы выполняется через `FileService.resolve`:
1. удаляется ведущий `/`;
2. путь резолвится относительно `BASE_DIR`;
3. путь нормализуется;
4. проверяется, что результат начинается с `BASE_DIR`.

Если после нормализации путь выходит из `BASE_DIR`, выбрасывается `SecurityException` -> `400 Bad Request`.

### 2.3 Заголовки запроса

| Заголовок | Методы | Обязательность | Назначение |
|---|---|---|---|
| `If-Match` | `POST` | Опционально | Для append в существующий файл (conditional update) |
| `If-Match` | `PUT` | Обязательно | Защита полной перезаписи файла |
| `If-Match` | `DELETE` | Обязательно | Защита удаления ресурса |
| `Destination` | `COPY`, `MOVE` | Обязательно | Путь назначения |
| `Source-If-Match` | `COPY`, `MOVE` | Обязательно | Проверка ETag источника |
| `Destination-If-Match` | `COPY`, `MOVE` | Опционально | Проверка ETag destination перед overwrite |

Поддерживается wildcard `*` во всех precondition-заголовках.

### 2.4 Заголовки ответа

| Заголовок | Когда возвращается | Смысл |
|---|---|---|
| `ETag` | успешные `GET`, `POST`, `PUT`, `COPY`, `MOVE` | Текущая версия ресурса после операции |
| `Location` | `201 Created` | URI созданного ресурса |

## 3. ETag: как работает версия ресурса

### 3.1 Формат
- Файл: `"<size>-<lastModifiedMillis>"`.
- Директория: константа `"Directory"`.

### 3.2 Последствия
- После изменения файла (`POST` append, `PUT` rewrite, `COPY`, `MOVE`) ETag обычно меняется.
- Для директорий ETag не отражает изменение состава файлов (значение всегда `"Directory"`).

## 4. Подробная спецификация методов

## 4.1 GET `/**`
Возвращает файл или листинг директории.

Успех:
- `200 OK` для файла:
- `Content-Type: text/plain`
- `ETag: "size-lastModified"`
- тело: содержимое файла
- `200 OK` для директории:
- `Content-Type: application/json`
- `ETag: "Directory"`
- тело: JSON-массив имен (`subdir/` для директорий)

Ошибки:
- `404 Not Found` — ресурс отсутствует;
- `400 Bad Request` — невалидный/небезопасный путь;
- `500 Internal Server Error` — I/O и прочие внутренние ошибки.

## 4.2 POST `/**`
Метод имеет две семантики: create (без body) и create/append (с body).

Логика определения "есть тело или нет":
- учитывается `Content-Length > 0` или наличие `Transfer-Encoding`.

### Режим A: POST без тела
Назначение: создать пустой ресурс по типу URL.

- URL с `/` -> создать директорию;
- URL без `/` -> создать пустой файл.

Ответ:
- `201 Created` + `ETag` + `Location`.

Ошибки:
- `409 Conflict` — ресурс уже существует;
- `404 Not Found`/`409 Conflict` — некорректная структура пути на ФС;
- `423 Locked`;
- `500`.

### Режим B: POST с телом
Назначение: создать новый файл с содержимым или дописать в существующий файл.

Decision table:

| Условие | Результат |
|---|---|
| Целевой ресурс — директория | `400 Body is not allowed for directory resource` |
| `If-Match` отсутствует и файл не существует | создать файл, `201 Created` + `ETag` |
| `If-Match` отсутствует и файл уже существует | `409 Conflict` |
| `If-Match` задан, файла нет | `404 Not Found` |
| `If-Match` задан и совпал (`*` или точный ETag) | append, `204 No Content` + `ETag` |
| `If-Match` задан и не совпал | `412 Precondition Failed` |

## 4.3 PUT `/**`
Назначение: полная перезапись файла.

Обязательные условия:
- тело должно присутствовать;
- должен быть передан `If-Match`;
- ресурс должен быть файлом.

Decision table:

| Условие | Результат |
|---|---|
| Тела нет | `400 PUT request must contain a body` |
| Нет `If-Match` | `428 Precondition Required` |
| Ресурс — директория | `400 PUT is allowed only for file resources` |
| `If-Match` совпал (`*` или точный ETag) | rewrite, `204 No Content` + `ETag` |
| `If-Match` не совпал | `412 Precondition Failed` |
| Файл отсутствует, но требуется ETag | `404 Not Found` |

## 4.4 DELETE `/**`
Назначение: удалить файл или директорию (директория удаляется рекурсивно).

Обязательное условие:
- `If-Match` обязателен.

Decision table:

| Условие | Результат |
|---|---|
| Нет `If-Match` | `428 Precondition Required` |
| `If-Match` совпал (`*` или точный ETag) | delete, `204 No Content` |
| `If-Match` не совпал | `412 Precondition Failed` |
| Ресурс не существует | `404 Not Found` |
| Ресурс занят | `423 Locked` |

## 4.5 COPY `/**`
Нестандартный HTTP-метод, копирует только файл-источник.

Обязательные заголовки:
- `Destination`
- `Source-If-Match`

Опционально:
- `Destination-If-Match`

Decision table:

| Условие | Результат |
|---|---|
| Source — не файл | `400 COPY source must be a file resource` |
| Нет `Source-If-Match` | `428 Precondition Required` |
| `Source-If-Match` не совпал | `412 Precondition Failed` |
| `Destination-If-Match` задан, destination отсутствует | `404 Not Found` |
| `Destination-If-Match` задан, но не совпал | `412 Precondition Failed` |
| `Destination-If-Match` задан и совпал | overwrite, `204 No Content` + `ETag` |
| `Destination-If-Match` не задан, destination существует | `409 Conflict` |
| `Destination-If-Match` не задан, destination отсутствует | create, `201 Created` + `ETag` + `Location` |

## 4.6 MOVE `/**`
Нестандартный HTTP-метод, логически равен `COPY` + удаление source.

Те же заголовки и precondition-правила, что у `COPY`.

Успешный результат:
- `201 Created` + `ETag` + `Location`, если destination создается;
- `204 No Content` + `ETag`, если overwrite по `Destination-If-Match`.

Ветки ошибок полностью аналогичны `COPY`.

## 5. Полный каталог возвращаемых статус-кодов

## 5.1 Коды, заданные бизнес-логикой контроллера

| Код | Где | Когда |
|---|---|---|
| `200 OK` | `GET` | Успешное чтение файла/директории |
| `201 Created` | `POST`, `COPY`, `MOVE` | Создан новый ресурс |
| `204 No Content` | `POST`, `PUT`, `DELETE`, `COPY`, `MOVE` | Операция выполнена без тела ответа |
| `400 Bad Request` | `POST`, `PUT`, `COPY`, `MOVE` | Невалидный сценарий для типа ресурса/запроса |
| `404 Not Found` | `GET` + операции с обязательным существованием | Ресурс отсутствует |
| `409 Conflict` | `POST`, `COPY`, `MOVE` | Конфликт существования ресурса |
| `412 Precondition Failed` | методы с precondition | ETag не совпал |
| `423 Locked` | все mutating-операции через `PathLocker` | Ресурс занят конкурентной операцией |
| `428 Precondition Required` | `PUT`, `DELETE`, `COPY`, `MOVE` | Не передан обязательный precondition-заголовок |
| `500 Internal Server Error` | fallback | Непредвиденная внутренняя ошибка |

## 5.2 Коды через глобальный `ControllerAdvice`

| Исключение | Код | Типичный источник |
|---|---|---|
| `NoSuchFileException` | `404` | операция по отсутствующему пути |
| `FileAlreadyExistsException` | `409` | попытка создать существующий ресурс |
| `NotDirectoryException` | `409` | ожидалась директория, но путь ей не является |
| `ResourceLockedException` | `423` | конфликт локов |
| `SecurityException` | `400` | попытка выхода за `BASE_DIR` |
| `InvalidPathException` | `400` | синтаксически неверный путь |
| `IllegalArgumentException` | `400` | невалидные параметры запроса |
| `IOException` / `UncheckedIOException` | `500` | ошибки файловой системы |
| `Exception` | `500` | fallback на необработанные случаи |

## 5.3 Инфраструктурные коды Spring MVC (вне бизнес-веток)

Эти коды не прописаны явно в контроллере, но могут возвращаться инфраструктурой Spring MVC:
- `405 Method Not Allowed` — для неподдерживаемых HTTP-методов (например, `PATCH`), когда путь совпадает, но метода-обработчика нет.

## 6. Архитектура

## 6.1 Слои и ответственность

1. Web/API слой
- `com.example.controllers.Controller`
- принимает HTTP-запрос;
- разбирает заголовки preconditions;
- выбирает бизнес-сценарий;
- формирует `ResponseEntity`.
- `com.example.controllers.ControllerAdvice`
- единая точка преобразования исключений в HTTP-ответы.

2. Service слой
- `com.example.service.FileService`
- конвертация request path -> `Resource`;
- вычисление ETag;
- операции append/rewrite/create/delete/copy/move;
- инициализация базовой директории при старте.
- `com.example.service.PathLocker`
- синхронные lock/unlock по путям;
- запрет конфликтующих операций;
- выброс `ResourceLockedException` при конфликте.

3. Repository слой
- `com.example.repository.FileRepository`
- низкоуровневые операции `java.nio.file.Files`;
- чтение/запись/копирование/перемещение;
- рекурсивное удаление директорий;
- получение метаданных (`size`, `lastModified`).

4. Extension слой Spring MVC
- `@HttpMethod` — аннотация для пользовательского метода.
- `CustomMethodCondition` — условие матчинга по `request.getMethod()`.
- `CustomRequestMappingHandlerMapping` — подключение custom condition к handler mapping.
- `WebConfig` (`WebMvcRegistrations`) — регистрация кастомного `RequestMappingHandlerMapping`.

## 6.2 Граф зависимостей
- `Controller` -> `FileService`
- `Controller` -> `ObjectMapper`
- `FileService` -> `FileRepository`
- `FileService` -> `PathLocker`
- `PathLocker` и `FileRepository` не зависят от web-слоя

## 6.3 Жизненный цикл запроса
1. `DispatcherServlet` выбирает handler по пути `/**` и HTTP-методу.
2. Для `COPY`/`MOVE` дополнительно срабатывает кастомный method condition.
3. Контроллер извлекает путь через `HandlerMapping.PATH_WITHIN_HANDLER_MAPPING_ATTRIBUTE`.
4. `FileService` выполняет нормализацию/валидацию пути.
5. Для mutating-операций выполняется lock через `PathLocker`.
6. `FileRepository` выполняет файловую операцию.
7. `FileService` возвращает новый ETag (если применимо).
8. Контроллер формирует `ResponseEntity`.
9. Исключения перехватываются `ControllerAdvice`.

## 6.4 Модель конкурентности (`PathLocker`)
- Используется `TreeSet<Path>` заблокированных путей.
- Для директории lock разрешается только если:
- не заблокирован ни один предок;
- не заблокирован ни один потомок.
- Для файла lock разрешается, если не заблокирован ни один предок.
- При неудачном lock нескольких ресурсов выполняется rollback ранее установленных lock в текущей операции.

## 7. Использованные технологии

## 7.1 Платформа и язык
- `Java 21`
- `Spring Boot 4.0.5`

## 7.2 Зависимости из `pom.xml`
- `spring-boot-starter-webmvc` — HTTP API и MVC инфраструктура.
- `spring-boot-starter-restclient` — подключен в проект (серверная логика его не использует напрямую).
- `spring-boot-devtools` — dev-утилиты.
- `lombok` — генерация конструктора зависимостей.
- `spring-boot-starter-webmvc-test` — тестирование MVC через MockMvc.
- `spring-boot-starter-restclient-test` — тестовые утилиты для restclient-стека.

## 7.3 API/библиотеки Java
- `java.nio.file.Files` / `Path` / `StandardCopyOption` / `StandardOpenOption`.
- `StreamingResponseBody` для потоковых ответов.
- `tools.jackson.databind.ObjectMapper` для JSON-сериализации листинга директории.

## 7.4 Сборка
- Maven (`mvnw`, `mvnw.cmd`)
- `spring-boot-maven-plugin`
- `maven-compiler-plugin` c annotation processing для Lombok

## 8. Тестовое покрытие и соответствие спецификации
Интеграционный набор `ApiIntegrationTest` проверяет:
- успешные и ошибочные ветки `GET`/`POST`/`PUT`/`DELETE`;
- precondition-семантику (`If-Match`, `Source-If-Match`, `Destination-If-Match`);
- сценарии `COPY`/`MOVE` для нового и существующего destination;
- path traversal (`/../../...`) -> `400`;
- конкурентную блокировку -> `423`;
- консистентность ETag между mutating-ответом и следующим `GET`.

## 9. Ограничения текущей реализации
- Базовая директория зашита константой `D:/lab_rep/` (не вынесена в `application.properties`).
- ETag директории константный (`"Directory"`) и не отражает изменение содержимого директории.
- Ошибки возвращаются текстом, без унифицированного JSON-формата (`code`, `message`, `details`).
- Модель прав доступа файловой системы полагается на ОС, отдельного ACL-слоя в приложении нет.

## 10. Структура исходников
- `src/main/java/com/example/ServerApplication.java` — точка входа.
- `src/main/java/com/example/controllers/Controller.java` — HTTP-контракт.
- `src/main/java/com/example/controllers/ControllerAdvice.java` — маппинг исключений.
- `src/main/java/com/example/service/FileService.java` — бизнес-логика и ETag.
- `src/main/java/com/example/service/PathLocker.java` — блокировки путей.
- `src/main/java/com/example/repository/FileRepository.java` — работа с ФС.
- `src/main/java/com/example/extension/*` — поддержка `COPY`/`MOVE`.
- `src/test/java/com/example/server/ApiIntegrationTest.java` — интеграционные проверки API.

## 11. Краткий вывод
Это файловый HTTP-сервер с условными операциями по ETag, расширением HTTP-методов (`COPY`/`MOVE`), централизованной обработкой ошибок и механизмом блокировок для безопасной конкурентной модификации ресурсов.
