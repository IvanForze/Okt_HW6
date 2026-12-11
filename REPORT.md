# Отчёт по статическому анализу и CI (Домашнее задание 6)

## Конфигурации

- **`.flake8`:**
  ```ini
  [flake8]
  max-line-length = 88
  extend-ignore = E203
  ```
  `black` использует длину строки 88 и пробел перед `:` в срезах с выражениями; без этих двух настроек `flake8` конфликтует с кодом после `black`.
- **`pyrefly.toml`:** использован без изменений из исходного архива. В окружении установлен `types-requests` для устранения предупреждения `untyped-import` на `requests`.
- **`vulture_whitelist.py`:** содержит только публичные символы, к которым нет обращений внутри `src/`:
  - `Client`, `Client.get_account_manager` — публичный класс и метод для тестов;
  - `IAuthorizationSource.ping`, `ApiClient.ping` — метод публичного интерфейса и его реализация;
  - `OperationResponse.ACCOUNT_MANAGER_RESPONSE`, `NO_USER_INCORRECT_PASSWORD_RESPONSE`, `UNDEFINED_ERROR_RESPONSE`, `SUCCEED_RESPONSE`, `NO_MONEY_RESPONSE`, `ENCODING_ERROR_RESPONSE`, `ALREADY_INITIATED_RESPONSE`, `NULL_ARGUMENT_EXCEPTION` — предопределённые константы класса `OperationResponse`.
- **`.github/workflows/static-analysis.yml`:** запускается на `push` и `pull_request` (`ubuntu-latest`, Python 3.12, Java 17), последовательно выполняет 6 проверок и `pytest` с `set -euo pipefail` (без `|| true` и `continue-on-error: true`), сохраняет консольный вывод в `static-analysis-report.md`, публикует в `$GITHUB_STEP_SUMMARY` и загружает как artifact `static-analysis-report`.
- Директивы `# noqa`, `# type: ignore`, `# nosec` в проекте не используются.

---

## Шаг 1. `black`

- **Команда:** `black --check --diff src tests vulture_whitelist.py`
- **Вывод до:**
  ```text
  would reformat src/ru/hse/IAccountDataSource.py
  would reformat src/ru/hse/Account.py
  would reformat src/ru/hse/OperationException.py
  would reformat src/ru/hse/IAuthorizationSource.py
  would reformat src/ru/hse/client/Client.py
  would reformat src/ru/hse/OperationResponse.py
  would reformat src/ru/hse/client/ApiClient.py
  error: cannot format src/ru/hse/client/AccountManager.py: failed to parse source file AST: unindent does not match any outer indentation level (<unknown>, line 117)
  7 files would be reformatted, 4 files would be left unchanged, 1 file would fail to reformat.
  ```
  В `tests/` форматирования требовали все 5 файлов.
- **Исправления:**
  - В `src/ru/hse/client/AccountManager.py:97` добавлен отступ 4 пробела у `def call_register(...)` (метод находился вне класса, что вызывало `IndentationError` на строке 117).
  - Выполнено форматирование `black src tests vulture_whitelist.py`.
- **Вывод после:**
  ```text
  All done!
  17 files would be left unchanged.
  ```
  Код возврата: `0`.

---

## Шаг 2. `flake8` (`--extend-ignore=CCR001`)

- **Команда:** `flake8 --extend-ignore=CCR001 src`
- **Вывод до (исходный архив — 56 замечаний):**
  ```text
  src/ru/hse/Account.py:1:1: F401 'string' imported but unused
  src/ru/hse/Account.py:15:13: F821 undefined name 'random'
  src/ru/hse/OperationResponse.py:3:1: F401 'typing.Optional' imported but unused
  src/ru/hse/OperationResponse.py:3:1: F401 'typing.Union' imported but unused
  src/ru/hse/OperationResponse.py:5:1: F401 'javaobj' imported but unused
  src/ru/hse/OperationResponse.py:9:1: F401 'javaobj.v2.transformers.JavaInt' imported but unused
  src/ru/hse/OperationResponse.py:69:82: E203 whitespace before ':'
  src/ru/hse/OperationResponse.py:130:1: E305 expected 2 blank lines after class or function definition, found 1
  src/ru/hse/client/AccountManager.py:117:75: E999 IndentationError: unindent does not match any outer indentation level
  src/ru/hse/client/ApiClient.py:1:1: F401 'contextlib.closing' imported but unused
  src/ru/hse/client/ApiClient.py:2:1: F401 'urllib.parse.urlencode' imported but unused
  src/ru/hse/client/ApiClient.py:31:16: F821 undefined name 'timeout'
  src/ru/hse/client/ApiClient.py:41:5: E303 too many blank lines (2)
  src/ru/hse/client/ApiClient.py:95:1: W293 blank line contains whitespace
  (+ 36 × E501 и 6 × W292 по файлам src/)
  ```
- **Дополнительно в `AccountManager.py` после исправления `IndentationError` (29 замечаний):**
  ```text
  src/ru/hse/client/AccountManager.py:1:1: F401 'atexit' imported but unused
  src/ru/hse/client/AccountManager.py:2:1: F401 'threading' imported but unused
  src/ru/hse/client/AccountManager.py:4:1: F401 'collections' imported but unused
  src/ru/hse/client/AccountManager.py:5:1: F401 'typing.Dict' imported but unused
  src/ru/hse/client/AccountManager.py:14:1: F811 redefinition of unused 'Lock' from line 3
  src/ru/hse/client/AccountManager.py:88:59: E225 missing whitespace around operator
  (+ 23 × E501)
  ```
- **Исправления:**
  - Удалены неиспользуемые и дублирующиеся импорты (`string`, `Union`, `javaobj`, `JavaInt`, `atexit`, `threading`, `collections`, `Dict`, повторный `Lock`, `closing`, `urlencode`).
  - `Account.py:15`: `random.Random(hash(login))` заменён на `secrets` (устраняет `F821` и `bandit B311`).
  - `ApiClient.py:31–33`: удалён нерабочий блок `if timeout == -999: import time; time.sleep("5")`.
  - Проблемы форматирования (`E501`, `E203`, `E225`, `E303`, `E305`, `W292`, `W293`) устранены через `black` и `.flake8`.
- **Вывод после:** пустой вывод, код возврата: `0`.

---

## Шаг 3. `flake8-cognitive-complexity` (`CCR001 <= 7`)

- **Команда:** `flake8 --select=CCR001 --max-cognitive-complexity=7 src`
- **Вывод до:**
  ```text
  src/ru/hse/Account.py:25:5: CCR001 Cognitive complexity is too high (11 > 7)
  src/ru/hse/Account.py:49:5: CCR001 Cognitive complexity is too high (8 > 7)
  src/ru/hse/Account.py:69:5: CCR001 Cognitive complexity is too high (9 > 7)
  src/ru/hse/OperationResponse.py:56:5: CCR001 Cognitive complexity is too high (8 > 7)
  ```
- **Исправления:**
  - `Account.py` (`withdraw`, `deposit`, `get_balance`): общая логика разбора `OperationResponse` вынесена в статический метод `_process_response(response, mapped_errors, float_body_codes)`. Сложность `withdraw` снижена с 11 до 2, `deposit` — с 8 до 2, `get_balance` — с 9 до 2, `_process_response` — 4.
  - `OperationResponse.py` (`from_string`): разбор формата `code|mode|payload` вынесен в `_parse_with_body(cls, raw)` через `raw.split("|", 2)`, удалена недостижимая ветка `elif False: return 42`. Сложность `from_string` и `_parse_with_body` — по 4.
- **Вывод после:** пустой вывод, код возврата: `0`.

---

## Шаг 4. `pyrefly`

- **Команда:** `pyrefly check`
- **Вывод до (после исправления `IndentationError` в `AccountManager.py` — 18 ошибок, 1 предупреждение; до этого было 39 ошибок из-за каскада `parse-error`):**
  ```text
  ERROR Could not find name `random` [unknown-name] (src/ru/hse/Account.py:15:13)
  ERROR Cannot set item in `list[None]` [unsupported-operation] (src/ru/hse/Account.py:17:13)
  ERROR Expected a callable, got `str` [not-callable] (src/ru/hse/OperationResponse.py:103:20)
  ERROR Instance method `helper_function` must accept the instance as its first positional parameter [bad-function-definition] (src/ru/hse/OperationResponse.py:114:9)
  ERROR Argument `str | None` is not assignable to parameter `password` with type `str` in `call_register` [bad-argument-type] (src/ru/hse/client/AccountManager.py:52:50)
  ERROR Expected 1 positional argument, got 2 in `OperationException.__init__` [bad-argument-count] (src/ru/hse/client/AccountManager.py:65:106)
  ERROR Argument `str | None` is not assignable to parameter `password` with type `str` in `call_login` [bad-argument-type] (src/ru/hse/client/AccountManager.py:80:47)
  ERROR Expected 1 positional argument, got 2 in `OperationException.__init__` [bad-argument-count] (src/ru/hse/client/AccountManager.py:94:106)
  ERROR Argument `Unknown | None` is not assignable to parameter `active_session` with type `int` in `IAuthorizationSource.logout` [bad-argument-type] (src/ru/hse/client/AccountManager.py:142:70)
  ERROR Missing argument `resp` / Unexpected keyword argument `code`, `body` in `OperationException.__init__` (src/ru/hse/client/AccountManager.py:174)
  WARN Cannot find type stubs for module `requests` [untyped-import] (src/ru/hse/client/ApiClient.py:5:8)
  ERROR Could not find name `timeout` [unknown-name] (src/ru/hse/client/ApiClient.py:31:16)
  ERROR Argument `Literal['5']` is not assignable to parameter `seconds` in `time.sleep` [bad-argument-type] (src/ru/hse/client/ApiClient.py:33:28)
  ERROR Class member `ApiClient.deposit` overrides `IAccountDataSource` inconsistently: got `amount`, expected `balance` [bad-override-param-name] (src/ru/hse/client/ApiClient.py:41:9)
  ERROR Cannot index into `Collection[OperationException]` [bad-index] (src/ru/hse/client/Client.py:23, 40, 58)
  INFO 18 errors (1 warning)
  ```
- **Исправления:**
  - `Account.py`: аннотации `self._private_key: list[str] = [""] * 256`, `self.storage: Optional[IAccountDataSource] = None`, `self.active_session: Optional[int] = None` и сигнатур методов; замена `random` на `secrets`.
  - `OperationResponse.py`: в `__str__` исправлено `return sb()` на `return sb`; удалён неиспользуемый `helper_function()`; статические атрибуты аннотированы как `"OperationResponse"` вместо `= None`.
  - `AccountManager.py`: добавлена проверка `if hashed is None:` перед `call_register`/`call_login`; исправлены 3 вызова `OperationException(...)` (добавлена обёртка `OperationResponse(...)`); в `call_logout` результат `account.get_active_session()` сохранён в `active_session` и проверен перед передачей в `logout`; возвращаемый тип `get_exceptions()` изменён с `Collection[OperationException]` на `list[OperationException]` (что также устранило 3 ошибки `bad-index` в `Client.py`).
  - `ApiClient.py`: удалён блок с `timeout`/`time.sleep("5")`; параметр `amount` в `deposit` переименован в `balance: float` по интерфейсу `IAccountDataSource`; добавлены аннотации типов и установлен `types-requests`.
- **Вывод после:**
  ```text
  INFO Checking project configured at `pyrefly.toml`
  INFO 0 errors
  ```
  Код возврата: `0`.

---

## Шаг 5. `vulture` (`src/`)

- **Команда:** `vulture src vulture_whitelist.py`
- **Вывод до (после исправления `IndentationError` — 34 замечания):**
  ```text
  src/ru/hse/Account.py:60: unreachable code after 'return' (100%)
  src/ru/hse/client/AccountManager.py:1,5: unused import 'atexit', 'Dict' (90%)
  src/ru/hse/client/ApiClient.py:1,2: unused import 'closing', 'urlencode' (90%)
  src/ru/hse/client/ApiClient.py:93: unused method 'ping_server' (60%)
  src/ru/hse/client/ApiClient.py:96: unused method 'ping' (60%), unused variable 'retry_count' (100%)
  src/ru/hse/client/Client.py:7,16: unused class 'Client', unused method 'get_account_manager' (60%)
  src/ru/hse/IAuthorizationSource.py:19,20: unused method 'ping' (60%), unused variable 'retry_count' (100%)
  src/ru/hse/OperationResponse.py:3,5,9: unused import 'Union', 'javaobj', 'JavaInt' (90%)
  src/ru/hse/OperationResponse.py:28-37,130-139: 8 неиспользуемых предопределённых констант *_RESPONSE / NULL_ARGUMENT_EXCEPTION (60%)
  src/ru/hse/OperationResponse.py:70: unsatisfiable 'if' condition (100%)
  src/ru/hse/OperationResponse.py:114,117: unused function 'helper_function' (60%), unreachable code after 'return' (100%)
  ```
  *(До исправления `IndentationError` также фиксировался `unused import 'Optional'` в `Account.py:2`, т.к. аннотация была заключена в кавычки `"Optional[IAccountDataSource]"`.)*
- **Исправления:**
  - Удалён реальный мёртвый код: `return 42` (`Account.py:60`), `elif False: return 42` и `helper_function` (`OperationResponse.py`), `ping_server` (`ApiClient.py`), неиспользуемые импорты.
  - В `Account.py` сняты кавычки с `Optional[IAccountDataSource]`.
  - В `ApiClient.ping` задействован параметр `retry_count` (цикл попыток подключения), что устранило `unused variable 'retry_count'` и в `ApiClient.py`, и в `IAuthorizationSource.py`.
  - Публичные символы API вынесены в `vulture_whitelist.py`.
- **Вывод после:** пустой вывод, код возврата: `0`.

---

## Шаг 6. `bandit` (`src/`)

- **Команда:** `bandit -r src`
- **Вывод до (12 замечаний до исправления `IndentationError` + 4 в `AccountManager.py` = 16 замечаний: 3 High, 6 Medium, 7 Low):**
  - `B311` (Low) — `Account.py:15`: `random.Random(hash(login))`.
  - `B403` (Low) — `OperationResponse.py:2`: `import pickle` (`pickle.dumps`).
  - `B404` (Low) — `ApiClient.py:4`: `import subprocess`.
  - `B602` × 2 (High) — `ApiClient.py:94, 97`: `subprocess.Popen(..., shell=True)` в `ping_server` и `ping`.
  - `B501` (High) — `ApiClient.py:53`: `verify=False` в `deposit`.
  - `B113` × 6 (Medium) — `ApiClient.py:25, 49, 69, 81, 105, 125`: вызовы `requests.post` без `timeout`.
  - `B107` (Low) — `AccountManager.py:29`: `password: str = ""` в `get_encoded_password`.
  - `B101` × 3 (Low) — `AccountManager.py:98, 118, 139`: `assert self.server_auth_data is not None`.
- **Исправления:**
  - `Account.py`: `random.Random` заменён на `secrets.randbits(64)` и `secrets.token_hex(8)`.
  - `OperationResponse.py`: `pickle.dumps(obj)` заменён на `json.dumps(obj).encode("utf-8")`, импорт `pickle` удалён.
  - `ApiClient.py`: `ping_server` удалён; `ping` переписан через `urllib.parse.urlparse` и `socket.create_connection` без `subprocess`; все 6 `requests.post` сведены к `_post` с `timeout=self.timeout` (`DEFAULT_TIMEOUT = 10.0`) и без `verify=False`.
  - `AccountManager.py`: в `get_encoded_password` значение по умолчанию изменено на `password: Optional[str] = None`; 3 `assert` заменены на `if self.server_auth_data is None: raise OperationException(OperationResponse(code=OperationResponse.NULL_ARGUMENT))`.
- **Вывод после:**
  ```text
  Test results:
      No issues identified.
  Code scanned:
      Total lines of code: 676
      Total lines skipped (#nosec): 0
  Run metrics:
      Low: 0, Medium: 0, High: 0
  ```
  Код возврата: `0`.

---

## Шаг 7. `pytest`

- **До:** на исходном архиве 3 ошибки collection из-за `IndentationError` в `AccountManager.py`; после снятия `IndentationError` 54 из 69 serverless-тестов падали с `NameError: name 'random' is not defined`.
- **Дополнительные правки для системных тестов на чистой БД в CI:**
  - В `TestServerClientSystem.py` функция `_wait_port` проверяла только открытие TCP-порта, тогда как `ApiServer` в `HomeTask04Java.jar` вызывает `Javalin.start(7000)` до регистрации маршрутов (`/register`, `/login`), из-за чего запросы получали `404`. Ожидание заменено на проверку HTTP `200` на `GET /`.
  - В HSQLDB (`GENERATED BY DEFAULT AS IDENTITY`) первая сессия на чистой БД получает `id = 0`. В `AccountManager.call_register` (`if answer and isinstance(answer, int)` → `if isinstance(answer, int)`), `AccountManager.call_logout` (`if not active_session` → `if active_session is None`) и `TestServerClientSystem.py` (`assert account.active_session` → `assert account.active_session is not None`) исправлена обработка нулевого идентификатора сессии.
- **После:** 71/71 тестов проходят (включая `TestServerClientSystem.py` против `server/HomeTask04Java.jar` на чистой БД). *(Локально на macOS порт `7000` занят системным процессом `ControlCenter` / AirPlay Receiver; при запуске на другом порту через `SERVER_URL` и на Linux-раннере GitHub Actions проходят все 71/71.)*

---

## Дополнительный анализ `tests/`

### `vulture tests`

Обнаружено 117 замечаний (код возврата `3`):

- **Ложные срабатывания (84):**
  - `unused attribute 'return_value'` (78) и `unused attribute 'side_effect'` (5) — атрибуты моков `unittest.mock`, читаются внутри реализации `Mock.__call__`.
  - `unused method 'server_for_tests'` (`TestServerClientSystem.py:24`, 1) — фикстура `@pytest.fixture(scope="module", autouse=True)`, вызывается фреймворком `pytest`.
- **Реальный мёртвый код и дефекты в тестах (33):**
  - `unused variable 'encoded_password'` (28) и `unused variable 'encodedIncorrect'` (3) — неиспользуемые переменные, оставшиеся после переноса тестов с Java Mockito.
  - `unused variable 'manager'` (`TestServerlessAccountManagerAuth.py:282`, 1) — объявлена `manager = None` и не используется.
  - `unused attribute 'activeSession'` (`TestServerlessClientIntegrationAuth.py:183`, 1) — опечатка в имени поля (`a.activeSession = session_id` вместо `a.active_session = session_id`). Тест проходит только потому, что `AccountManager.logout` проверяет локальный кэш `active_accounts` раньше чтения `active_session`.

### `bandit -r tests`

Обнаружено 182 замечания (все `Low`; `Medium: 0`, `High: 0`):

- **`B101` (`assert_used`, 142):** ложное срабатывание для тестов — в `pytest` оператор `assert` является основным механизмом проверок.
- **`B105` (`hardcoded_password_string`, 33: `'somePassword'` × 32, `'wrongPassword'` × 1):** ложное срабатывание — тестовые фиктивные строки, не реальные секреты.
- **`B311` (`randint`, 2, `TestServerClientSystem.py`):** ложное срабатывание — генерация случайного суффикса логина в тесте, не криптография.
- **`B404`, `B603`, `B607` (по 1, `TestServerClientSystem.py`):** запуск локального тестового Java-сервера `Popen(["java", "-jar", jar_path.name], ...)` без `shell=True` с фиксированным путём к JAR; риск инъекции отсутствует, `java` берётся из `PATH` для переносимости между ОС.
- **`B110` (`try_except_pass`, 2, `TestServerClientSystem.py`):** подавление ошибок при завершении фонового процесса сервера в teardown фикстуры.

---

## Локальный запуск проверок

```bash
black --check --diff src tests vulture_whitelist.py
flake8 --extend-ignore=CCR001 src
flake8 --select=CCR001 --max-cognitive-complexity=7 src
pyrefly check
vulture src vulture_whitelist.py
bandit -r src
pytest -v
```
