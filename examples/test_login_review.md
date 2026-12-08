# Пример ревью автотеста с помощью навыка `test-review`

## Исходный код (`test_login.py`)

```python
def test_1(driver):
    driver.get("https://example.com")
    driver.find_element("xpath", "/html/body/div[2]/form/input[1]").send_keys("admin")
    driver.find_element("xpath", "/html/body/div[2]/form/input[2]").send_keys("123456")
    driver.find_element("xpath", "/html/body/div[2]/form/button").click()
    time.sleep(5)
    ok = "dashboard" in driver.current_url
```

## Результат ревью от GigaCode (`/test-review`)

# ИТОГОВОЕ ЗАКЛЮЧЕНИЕ

**Вердикт: Критические замечания**

Тест не проверяет результат (`ok` — это присваивание, а не ассерт), использует жёсткий `time.sleep(5)` и хрупкие абсолютные XPath-локаторы. В текущем виде тест бесполезен — он никогда не упадёт, даже если функциональность сломана.

---

# РАЗБОР ПО ПРАВИЛАМ

**1. Надежность и стабильность: [Оценка: Есть замечания]**
- `time.sleep(5)` — жёсткая пауза, тест будет ждать 5 секунд в любом сценарии (медленно на быстрых сетях, нестабильно на медленных).
- Абсолютные XPath-локаторы `/html/body/div[2]/form/input[1]` — крайне хрупкие; любое изменение DOM сломает тест.
- Нет явных ожиданий (`WebDriverWait` / `expected_conditions`).

**2. Ассерты и проверяемость: [Оценка: Есть замечания]**
- **Критическая ошибка:** `ok = "dashboard" in driver.current_url` — это присваивание переменной, а **не ассерт**. Тест никогда не упадёт, даже если результат неверный.
- Переменная `ok` нигде не используется.
- Нет проверки бизнес-результата (например, наличие элементов на dashboard, корректный статус-код и т.д.).

**3. Читаемость и намерение: [Оценка: Есть замечания]**
- Имя метода `test_1` — бессмысленное, не описывает проверяемый сценарий.
- Нет структуры Given-When-Then, код читается как линейная последовательность действий без пояснений.
- Нет комментариев, объясняющих намерение теста.

**4. Хардкод и тестовые данные: [Оценка: Есть замечания]**
- URL `"https://example.com"` — захардкожен.
- Логин `"admin"` и пароль `"123456"` — захардкожены.
- Магическое число `5` в `time.sleep(5)`.
- Все локаторы захардкожены внутри теста.

**5. Повторяемость и DRY: [Оценка: ОК]**
- Тест короткий, дублирований пока нет. Однако описанный паттерн (найти элемент → ввести значение → кликнуть) будет дублироваться при расширении.

**6. Архитектура тестов: [Оценка: Есть замечания]**
- Нет Page Object / Page Element — вся логика взаимодействия с UI внутри теста.
- Нет разделения на слои: навигация, ввод данных, ассерты — всё в одной функции.
- Нет фабрики/генератора тестовых данных.

---

# РЕКОМЕНДАЦИИ ПО УЛУЧШЕНИЮ

**1. Заменить `time.sleep` на явные ожидания:**
```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.by import By

WebDriverWait(driver, 10).until(
    EC.url_contains("dashboard")
)
```

**2. Добавить настоящий ассерт:**
```python
assert "dashboard" in driver.current_url, f"Ожидался dashboard в URL, но получил: {driver.current_url}"
```

**3. Заменить абсолютные XPath на стабильные локаторы:**
```python
# Вместо /html/body/div[2]/form/input[1]
driver.find_element(By.ID, "username")
# или
driver.find_element(By.CSS_SELECTOR, "form input[type='text']")
```

**4. Вынести данные в конфиг / константы:**
```python
# config.py
BASE_URL = "https://example.com"
VALID_CREDENTIALS = {"username": "admin", "password": "123456"}
```

**5. Внедрить Page Object:**
```python
class LoginPage:
    USERNAME_FIELD = (By.ID, "username")
    PASSWORD_FIELD = (By.ID, "password")
    SUBMIT_BUTTON = (By.CSS_SELECTOR, "form button[type='submit']")

    def __init__(self, driver):
        self.driver = driver

    def open(self):
        self.driver.get(BASE_URL)

    def login(self, username, password):
        WebDriverWait(self.driver, 10).until(
            EC.presence_of_element_located(self.USERNAME_FIELD)
        )
        self.driver.find_element(*self.USERNAME_FIELD).send_keys(username)
        self.driver.find_element(*self.PASSWORD_FIELD).send_keys(password)
        self.driver.find_element(*self.SUBMIT_BUTTON).click()


@pytest.fixture
def driver():
    # инициализация драйвера
    ...
    yield
    # teardown


def test_successful_login(driver):
    # Arrange
    login_page = LoginPage(driver)
    login_page.open()

    # Act
    login_page.login("admin", "123456")

    # Assert
    WebDriverWait(driver, 10).until(
        EC.url_contains("dashboard")
    )
    assert "dashboard" in driver.current_url, (
        f"Ожидается dashboard в URL, получен: {driver.current_url}"
    )
```

**6. Переименовать тест:**
`test_1` → `test_successful_login_redirects_to_dashboard` (или аналогичное осмысленное имя).