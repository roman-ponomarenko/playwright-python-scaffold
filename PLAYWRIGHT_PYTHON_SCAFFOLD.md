# Playwright Python AI-Assisted Test Automation Scaffold

A production-ready Playwright test automation scaffold built with Python and Pytest.
Designed from the ground up for **AI-assisted test development** — just describe what you need,
and your AI coding assistant generates tests, page objects, and schemas that follow the
framework's conventions automatically.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Directory Structure](#2-directory-structure)
3. [pyproject.toml](#3-pyprojecttoml)
4. [Environment Configuration](#4-environment-configuration)
5. [src/config.py](#5-srcconfigpy)
6. [src/constants.py](#6-srcconstantspy)
7. [tests/conftest.py](#7-testsconftestpy)
8. [Page Object Template](#8-page-object-template)
9. [Component Template](#9-component-template)
10. [Model (Enum) Template](#10-model-enum-template)
11. [Application Facade](#11-application-facade)
12. [Test File Template](#12-test-file-template)
13. [CLAUDE.md Template](#13-claudemd-template)
14. [GitHub Actions CI](#14-github-actions-ci)
15. [.gitignore](#15-gitignore)
16. [Quick Start](#16-quick-start)
17. [AI Prompt Templates](#17-ai-prompt-templates)

---

## 1. Project Overview

### Philosophy

This scaffold enforces a strict **Page Object Model** with components and enums so every new
artifact (page, component, model, test) follows the same shape. The framework is intentionally
convention-heavy: the more predictable the code structure, the more reliably an AI assistant
can generate correct code without human correction.

### Technology Stack

| Tool | Purpose |
|------|---------|
| Python 3.13+ | Language |
| Playwright (sync API) | Browser automation |
| pytest 8+ | Test runner |
| uv | Dependency & env management |
| Faker | Test data generation |
| python-decouple | `.env` loading into typed config |
| pytest-html | HTML test reports |
| Ruff | Linting and formatting |
| ty | Type checking |

### Key Design Decisions

- **Sync Playwright API** — simpler code, no `async/await` noise in tests.
- **Frozen dataclass config** — `Config` fields are immutable class-level attributes loaded once
  at import time; no instantiation needed in tests.
- **Fixture hierarchy** — one shared browser per session; context/page scoped per test for
  isolation (or per module for parametrized groups).
- **Application facade** — tests import one `Application` object and navigate all pages through
  it; page classes are never imported directly in test files.
- **Verify methods on page objects** — assertions live in page/component classes, not in tests.
  Tests read like acceptance criteria; pages handle the `expect()` details.
- **Components for repeated UI elements** — any element that appears on more than one page (card,
  modal, panel) becomes a `Component` class with a root `Locator`.

---

## 2. Directory Structure

```
my-playwright-project/
├── src/
│   ├── __init__.py
│   ├── config.py                  # Frozen dataclass; all env vars loaded here
│   ├── constants.py               # Static strings: page titles, labels
│   └── ui/
│       ├── __init__.py
│       ├── application.py         # Facade — single entry point to all page objects
│       ├── pages/                 # One file per page; filename = snake_case page name
│       │   ├── __init__.py
│       │   ├── login_page.py
│       │   └── home_page.py
│       ├── components/            # Reusable UI widgets (cards, panels, modals, dropdowns)
│       │   ├── __init__.py
│       │   └── example_card.py
│       └── models/                # Enums and namedtuples for type-safe test data
│           ├── __init__.py
│           ├── badge.py
│           └── checkbox_state.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py                # All fixtures — fixtures are never split across files
│   └── ui/
│       ├── __init__.py
│       └── login_page_tests.py    # One file per feature area
├── test-result/                   # Auto-created by pytest
│   ├── traces/                    # Playwright trace archives
│   └── report.html                # Self-contained HTML report
├── videos/                        # Auto-created by Playwright browser context
├── .env                           # Secrets — gitignored, never committed
├── .env.example                   # Committed template for onboarding
├── pyproject.toml                 # Single source of truth for all config
├── .gitignore
├── CLAUDE.md                      # AI assistant conventions (copy from Section 13)
└── README.md
```

---

## 3. pyproject.toml

```toml
[project]
name = "my-playwright-project"
version = "0.1.0"
description = "Playwright UI test automation"
requires-python = ">=3.13"
dependencies = [
    "dotenv>=0.9.9",
    "faker>=40.11.1",
    "pytest-playwright>=0.7.2",
    "pytest-html>=4.1.1",
    "python-decouple>=3.8",
]

[dependency-groups]
dev = [
    "ruff>=0.15.8",
    "ty>=0.0.26",
]

[tool.pytest.ini_options]
minversion = 8.0
testpaths = ["tests"]
python_files = ["*_tests.py", "test_*.py", "*_test.py"]
python_functions = "test_*"
norecursedirs = ["__pycache__"]

addopts = [
    "-v",
    "-ra",
    "--strict-markers",
    "--tb=short",
    "--headed",
    "--tracing=retain-on-failure",
    "--screenshot=on",
    "--output=test-result/traces/",
    "--slowmo=150",
    "--html=test-result/report.html",
    "--self-contained-html",
]

markers = [
    "smoke: Quick smoke tests for basic functionality",
    "regression: Full regression test suite",
    "ui: Web UI tests using Playwright",
    "slow: Tests that take longer to execute",
]

console_output_style = "progress"
log_cli = true
log_cli_level = "INFO"
log_cli_format = "%(asctime)s [%(levelname)s] %(message)s"
log_cli_date_format = "%Y-%m-%d %H:%M:%S"
xfail_strict = true

[tool.ruff]
line-length = 120
target-version = "py313"

[tool.ruff.lint]
select = ["E", "W", "F", "B", "I", "UP"]
ignore = ["E501"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
skip-magic-trailing-comma = false
line-ending = "auto"
```

---

## 4. Environment Configuration

**`.env.example`** — commit this file; never commit `.env`.

```dotenv
# Application URLs
APP_URL=https://example.com
APP_BASE_URL=https://app.example.com

# Test credentials
APP_USERNAME=your-email@example.com
APP_PASSWORD=your-password

# Playwright overrides (all optional — defaults shown)
PW_SLOWMO=100           # Milliseconds to slow down each browser operation
PW_TIMEOUT=60000        # Page/network timeout in milliseconds
PW_EXPECT_TIMEOUT=20000 # Assertion (expect) timeout in milliseconds
PW_HEADLESS=false       # true = headless CI mode; false = visible browser locally
PW_BROWSER=chrome       # Browser channel: chrome, chromium, firefox, webkit
PW_RATE_LIMIT_TIMEOUT=3000  # Delay between tests on shared_browser (anti-rate-limit)
```

---

## 5. src/config.py

```python
from dataclasses import dataclass

from decouple import config


@dataclass(frozen=True)
class Config:
    APP_URL: str = config("APP_URL")
    APP_BASE_URL: str = config("APP_BASE_URL")
    APP_SIGN_IN_URL: str = f"{config('APP_BASE_URL')}/users/sign_in"
    APP_USERNAME: str = config("APP_USERNAME")
    APP_PASSWORD: str = config("APP_PASSWORD")

    PW_SLOWMO: int = config("PW_SLOWMO", default=100, cast=int)
    PW_TIMEOUT: int = config("PW_TIMEOUT", default=60_000, cast=int)
    PW_EXPECT_TIMEOUT: int = config("PW_EXPECT_TIMEOUT", default=20_000, cast=int)
    PW_HEADLESS: bool = config("PW_HEADLESS", default=False, cast=bool)
    PW_BROWSER: str = config("PW_BROWSER", default="chrome")
    PW_RATE_LIMIT_TIMEOUT: int = config("PW_RATE_LIMIT_TIMEOUT", default=3000, cast=int)
```

> **Rule:** Add new env vars here first. Tests and page objects always read from `Config`, never
> from `os.environ` directly.

---

## 6. src/constants.py

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class PageTitles:
    HOME_TITLE: str = "My App — Home"
    LOGIN_TITLE: str = "My App — Sign In"
```

Add any string constant that appears in more than one file here. Keep this file short — it is
not a dumping ground for every string in the app.

---

## 7. tests/conftest.py

```python
from collections.abc import Generator

import pytest
from faker import Faker
from playwright.sync_api import Browser, Page, expect, sync_playwright

from src.config import Config
from src.ui.application import Application

BROWSER_ARGS: dict = {
    "channel": Config.PW_BROWSER,
    "headless": Config.PW_HEADLESS,
    "slow_mo": Config.PW_SLOWMO,
    "timeout": Config.PW_TIMEOUT,
}

CONTEXT_ARGS: dict = {
    "base_url": Config.APP_BASE_URL,
    "viewport": {"width": 1366, "height": 768},
    "locale": "en-US",
    "timezone_id": "America/New_York",
    "record_video_dir": "videos/",
    "permissions": ["geolocation"],
}


@pytest.fixture(scope="session")
def faker() -> Faker:
    return Faker()


@pytest.fixture(scope="session")
def browser_instance() -> Generator[Browser]:
    print(f"Running tests in {'headless' if Config.PW_HEADLESS else 'headed'} mode")
    print(f"Slowing down by {Config.PW_SLOWMO}ms")

    expect.set_options(timeout=Config.PW_EXPECT_TIMEOUT)

    with sync_playwright() as p:
        browser = p.chromium.launch(**BROWSER_ARGS)
        yield browser
        browser.close()


# ------------------------------------------------------------------
# Module-scoped: one browser context shared across an entire test file.
# Use for parametrized tests that don't mutate server-side state.
# ------------------------------------------------------------------
@pytest.fixture(scope="module")
def shared_browser(browser_instance: Browser) -> Generator[Page]:
    context = browser_instance.new_context(**CONTEXT_ARGS)
    page = context.new_page()
    yield page
    page.close()
    context.close()


@pytest.fixture(scope="function")
def shared_app(shared_browser: Page) -> Generator[Application]:
    # Pause between tests on the shared page to avoid server-side rate limiting.
    shared_browser.wait_for_timeout(Config.PW_RATE_LIMIT_TIMEOUT)
    yield Application(shared_browser)


# ------------------------------------------------------------------
# Function-scoped: fresh context + page per test. Full isolation.
# Use for tests that create/modify data.
# ------------------------------------------------------------------
@pytest.fixture(scope="function")
def app(browser_instance: Browser) -> Generator[Application]:
    context = browser_instance.new_context(**CONTEXT_ARGS)
    page = context.new_page()
    yield Application(page)
    page.close()
    context.close()


# ------------------------------------------------------------------
# Function-scoped: fresh context, pre-authenticated.
# Use for tests that require a logged-in session and mutate data.
# ------------------------------------------------------------------
@pytest.fixture(scope="function")
def logged_app(browser_instance: Browser) -> Generator[Application]:
    context = browser_instance.new_context(**CONTEXT_ARGS)
    page = context.new_page()
    application = Application(page)
    application.login_page.open().is_loaded()
    application.login_page.login(Config.APP_USERNAME, Config.APP_PASSWORD)
    yield application
    page.close()
    context.close()
```

### Fixture Selection Guide

| Fixture | Scope | When to use |
|---------|-------|-------------|
| `app` | function | Any test that opens pages but is NOT pre-authenticated, or needs a completely clean slate |
| `logged_app` | function | Any test that requires an authenticated session and creates/modifies state |
| `shared_app` | function (shared page) | Read-only tests or parametrized sets where re-authenticating each time is too slow |

---

## 8. Page Object Template

One file per page. File name: `<snake_case_page_name>_page.py`.

```python
from typing import Self

from playwright.sync_api import Locator, Page, expect

from src.config import Config


class LoginPage:
    def __init__(self, page: Page) -> None:
        self._page = page

    # ------------------------------------------------------------------
    # Navigation — always returns Self for fluent chaining:
    #   app.login_page.open().is_loaded()
    # ------------------------------------------------------------------
    def open(self) -> Self:
        self._page.goto(Config.APP_SIGN_IN_URL)
        return self

    def is_loaded(self) -> Self:
        expect(self._email_input).to_be_visible()
        return self

    # ------------------------------------------------------------------
    # Locators — always @property, never stored as instance attributes.
    # Private (_) when only used internally (e.g. in is_loaded).
    # Public when tests or actions need direct access.
    # ------------------------------------------------------------------
    @property
    def _email_input(self) -> Locator:
        return self._page.locator("#user_email")

    @property
    def _password_input(self) -> Locator:
        return self._page.locator("#user_password")

    @property
    def _error_message(self) -> Locator:
        return self._page.locator("p:has-text('Invalid Email or password.')")

    # ------------------------------------------------------------------
    # Actions — void methods that interact with the page.
    # ------------------------------------------------------------------
    def login(self, email: str, password: str) -> None:
        self._email_input.fill(email)
        self._password_input.fill(password)
        self._page.get_by_role("button", name="Sign in").click()

    # ------------------------------------------------------------------
    # Verifications — always return None, always use expect().
    # ------------------------------------------------------------------
    def verify_error_message_visible(self) -> None:
        expect(self._error_message).to_be_visible()
```

### Page Object Rules

1. **Properties for locators** — evaluate lazily; never assign `Locator` to `self.x =` in `__init__`.
2. **`Self` return** on `open()` and `is_loaded()` only — enables `page.open().is_loaded()` chains.
3. **Private locators** (`_`) for elements used only inside the class; public for elements
   referenced by components or multiple methods.
4. **Verify methods** always return `None` and always call `expect()`. No raw `assert` statements.
5. **No assertions in `__init__`** — construction never blocks.
6. **Locator priority** (descending preference):
   `get_by_role` > `get_by_test_id` > `#id` > `[data-*]` > `.class` > complex CSS > `:has-text()`

---

## 9. Component Template

A component wraps a **root locator** and exposes sub-elements relative to it.
Create a component when the same UI element appears on more than one page.

File name: `<snake_case_element_name>.py` inside `src/ui/components/`.

```python
from playwright.sync_api import Locator, expect

from src.ui.models.badge import Badge


class ProjectCard:
    def __init__(self, root: Locator) -> None:
        self._root = root

    def __repr__(self) -> str:
        return self.title.inner_text()

    # ------------------------------------------------------------------
    # Sub-element locators — all relative to self._root
    # ------------------------------------------------------------------
    @property
    def title(self) -> Locator:
        return self._root.locator("h3")

    @property
    def badge(self) -> Locator:
        return self._root.locator(".common-badge")

    @property
    def test_count(self) -> Locator:
        return self._root.locator("p")

    @property
    def link(self) -> Locator:
        return self._root.locator("a")

    # ------------------------------------------------------------------
    # Queries — return primitive values extracted from the DOM
    # ------------------------------------------------------------------
    def get_title_text(self) -> str:
        return self.title.inner_text()

    def get_badge_text(self) -> str:
        return self.badge.inner_text()

    def get_href(self) -> str | None:
        return self.link.get_attribute("href")

    # ------------------------------------------------------------------
    # Actions
    # ------------------------------------------------------------------
    def click(self) -> None:
        self.link.click()

    # ------------------------------------------------------------------
    # Verifications
    # ------------------------------------------------------------------
    def verify_badge(self, badge: Badge) -> None:
        expect(self.badge).to_have_text(badge.label)

    def verify_test_count(self, expected_count: int) -> None:
        expect(self.test_count).to_have_text(f"{expected_count} tests")
```

### How a Page Exposes Components

```python
# Inside a page object:
@property
def _card_elements(self) -> Locator:
    return self._page.locator("ul.project-list li")

@property
def project_cards(self) -> list[ProjectCard]:
    return [ProjectCard(el) for el in self._card_elements.all()]

def get_project_card_by_title(self, title: str) -> ProjectCard:
    return ProjectCard(self._card_elements.filter(has_text=title))
```

---

## 10. Model (Enum) Template

Use enums when a test needs to reference a UI concept that has both a **locator** and a **label**
(or any other paired data). This eliminates raw strings from test files.

```python
# src/ui/models/project_type.py
from collections import namedtuple
from enum import Enum

ProjectInfo = namedtuple("ProjectInfo", ["locator", "label"])


class ProjectType(Enum):
    CLASSICAL = ProjectInfo("#classical", "Classical Project")
    BDD = ProjectInfo("#bdd", "BDD Project")

    @property
    def locator(self) -> str:
        return self.value.locator

    @property
    def label(self) -> str:
        return self.value.label
```

```python
# src/ui/models/badge.py
from collections import namedtuple
from enum import Enum

BadgeInfo = namedtuple("BadgeInfo", ["label"])


class Badge(Enum):
    Demo = BadgeInfo("Demo")
    Classical = BadgeInfo("Classical")
    Pytest = BadgeInfo("Pytest")

    @property
    def label(self) -> str:
        return self.value.label
```

```python
# src/ui/models/checkbox_state.py
from enum import Enum


class CheckboxState(Enum):
    CHECKED = "checked"
    UNCHECKED = "unchecked"
```

### Usage in a Page Object

```python
def verify_demo_data_state(self, state: CheckboxState) -> None:
    if state == CheckboxState.CHECKED:
        expect(self._fill_demo_data_checkbox).to_be_checked()
    else:
        expect(self._fill_demo_data_checkbox).not_to_be_checked()
```

---

## 11. Application Facade

`Application` is the single object injected into every test via fixtures. Tests never import
page classes directly.

```python
# src/ui/application.py
from playwright.sync_api import Page

from src.ui.pages.home_page import HomePage
from src.ui.pages.login_page import LoginPage


class Application:
    def __init__(self, page: Page) -> None:
        self._page = page
        self._home_page = HomePage(page)
        self._login_page = LoginPage(page)
        # Add one attribute per page class

    @property
    def home_page(self) -> HomePage:
        return self._home_page

    @property
    def login_page(self) -> LoginPage:
        return self._login_page
```

> **Rule:** Every new page class gets a private `_<page>` attribute in `__init__` and a
> corresponding public `@property`. Never return a new instance inside the property — construct
> once in `__init__`.

---

## 12. Test File Template

File name: `<feature_area>_tests.py` inside `tests/ui/`.

```python
import pytest
from faker import Faker

from src.ui.application import Application
from src.ui.models.badge import Badge
from src.ui.models.checkbox_state import CheckboxState
from src.ui.models.project_type import ProjectType

# Apply markers to all tests in this file
pytestmark = [pytest.mark.ui, pytest.mark.regression]


# ------------------------------------------------------------------
# Parametrized test — use shared_app to avoid context re-creation overhead
# ------------------------------------------------------------------
invalid_credentials = [
    pytest.param("valid@email.com", "wrong-pass", id="valid_email_wrong_password"),
    pytest.param("bad-email", "any-pass", id="invalid_email_format"),
    pytest.param("", "", id="empty_credentials"),
]


@pytest.mark.smoke
@pytest.mark.parametrize("email, password", invalid_credentials)
def test_invalid_login_shows_error(shared_app: Application, email: str, password: str) -> None:
    shared_app.login_page.open().is_loaded()
    shared_app.login_page.login(email, password)
    shared_app.login_page.verify_error_message_visible()


# ------------------------------------------------------------------
# State-mutating test — use logged_app for fresh, authenticated context
# ------------------------------------------------------------------
@pytest.mark.smoke
def test_create_new_project(logged_app: Application, faker: Faker) -> None:
    project_name = faker.word().capitalize() + " project"

    # Step 1: Navigate to Create Project page
    logged_app.project_page.is_loaded()
    logged_app.project_page.click_create_project()

    # Step 2: Fill the form and submit
    new_project_page = logged_app.new_project_page.is_loaded()
    new_project_page.select(ProjectType.CLASSICAL)
    new_project_page.fill_project_title(project_name)
    new_project_page.submit_create_project()

    # Step 3: Verify landing on the new project page
    empty_page = logged_app.empty_project_page.is_loaded()
    empty_page.verify_project_title(project_name)


# ------------------------------------------------------------------
# Read-only flow test — use logged_app when pre-auth is needed but
# no data is mutated (or use shared_app if module-level session is enough)
# ------------------------------------------------------------------
@pytest.mark.regression
def test_project_card_shows_correct_badge(logged_app: Application) -> None:
    projects_page = logged_app.project_page.is_loaded()
    projects_page.search_project("E-commerce")
    projects_page.verify_count_of_project_visible(1)

    card = projects_page.get_project_card_by_title("E-commerce")
    card.verify_badge(Badge.Classical)
    card.verify_test_count(0)
```

### Test File Rules

- **`pytestmark`** at module level for markers shared by all tests in the file.
- **Step comments** (`# Step 1: ...`) for multi-step tests — not for trivial single-action tests.
- **`pytest.param(..., id="...")`** always use an explicit `id` for parametrized cases.
- **Faker** — call `faker.word()`, `faker.email()`, etc. at the top of the test body, not at
  module level (module-level calls run at collection time, not execution time).
- **No `assert` statements** in test bodies — delegate to verify methods on page objects.
- **No `time.sleep()`** — use Playwright's `wait_for_timeout()` only inside fixtures for
  rate-limit mitigation, never in page objects or tests.

---

## 13. CLAUDE.md Template

Copy this file verbatim as `CLAUDE.md` in your project root. Customize the URLs and credential
variable names for your target application.

```markdown
# CLAUDE.md — Playwright Python Test Automation

## Framework Overview

This project uses Playwright (sync API) + pytest for UI test automation.
All browser interactions go through **Page Object** classes in `src/ui/pages/`.
Reusable UI widgets live in `src/ui/components/`.
Type-safe test data (locator+label pairs, states) live as enums in `src/ui/models/`.
Tests access everything through the `Application` facade injected by fixtures.

## Project Structure

| Path | Purpose |
|------|---------|
| `src/config.py` | Frozen dataclass; all env vars loaded once |
| `src/constants.py` | Page titles and static strings |
| `src/ui/application.py` | Facade with one property per page |
| `src/ui/pages/` | Page object classes |
| `src/ui/components/` | Reusable element wrappers |
| `src/ui/models/` | Enums and namedtuples |
| `tests/conftest.py` | All pytest fixtures |
| `tests/ui/` | Test files |

## Naming Conventions

| Artifact | Convention | Example |
|----------|-----------|---------|
| Page file | `<name>_page.py` | `login_page.py` |
| Page class | `<Name>Page` | `LoginPage` |
| Component file | `<name>.py` | `project_card.py` |
| Component class | `<Name>` (noun) | `ProjectCard` |
| Model file | `<concept>.py` | `project_type.py` |
| Model class | `<Concept>` (noun) | `ProjectType` |
| Test file | `<feature>_tests.py` | `login_page_tests.py` |
| Test function | `test_<verb>_<subject>` | `test_create_new_project` |
| Fixture | `<noun>` or `<adj>_<noun>` | `app`, `logged_app`, `shared_app` |
| Locator property | `<element_type>` (noun) | `email_input`, `submit_button` |
| Action method | `<verb>_<noun>()` | `click_submit()`, `fill_title()` |
| Verify method | `verify_<noun>_<state/value>()` | `verify_error_visible()` |

## Fixture Selection

| Fixture | Use when |
|---------|---------|
| `app` | Test opens pages but is not pre-authenticated, or needs full isolation |
| `logged_app` | Test requires an active session AND creates or modifies data |
| `shared_app` | Test is read-only OR part of a parametrized set; avoids context overhead |

## Locator Priority

Prefer locators in this order. Stop at the first option that is stable:

1. `get_by_role("button", name="Submit")` — semantic, accessibility-aligned
2. `get_by_test_id("submit-btn")` — explicit test hook in the HTML
3. `locator("#submit-btn")` — stable unique ID
4. `locator("[data-action='submit']")` — stable data attribute
5. `locator(".submit-btn")` — CSS class (use only if unique on the page)
6. Complex CSS (`ul.list li:first-child`) — last resort for structural selectors
7. `:has-text()` or `filter(has_text=...)` — only for dynamic text matching

Never use XPath. Never use absolute CSS paths copied from DevTools.

## When to Create a Component

Create a Component class when:
- The same UI element (card, modal, row, panel) appears on more than one page, OR
- The element has 3 or more sub-elements that tests interact with independently.

Otherwise, define the locator as a `@property` directly on the page class.

## Page Object Pattern

```python
class SomePage:
    def __init__(self, page: Page) -> None:
        self._page = page          # Store page reference — never store Locators here

    def open(self) -> Self:        # Navigation returns Self
        self._page.goto("/path")
        return self

    def is_loaded(self) -> Self:   # Loading guard returns Self
        expect(self._key_element).to_be_visible()
        return self

    @property
    def _key_element(self) -> Locator:   # Private: used by is_loaded only
        return self._page.locator("#key")

    @property
    def title(self) -> Locator:          # Public: used by tests or verify methods
        return self._page.locator("h1")

    def click_submit(self) -> None:      # Action: void
        self._page.get_by_role("button", name="Submit").click()

    def verify_title(self, expected: str) -> None:   # Verify: void, uses expect()
        expect(self.title).to_have_text(expected)
```

## Component Pattern

```python
class SomeCard:
    def __init__(self, root: Locator) -> None:
        self._root = root          # All sub-locators are relative to root

    @property
    def title(self) -> Locator:
        return self._root.locator("h3")

    def click(self) -> None:
        self._root.locator("a").click()

    def verify_title(self, expected: str) -> None:
        expect(self.title).to_have_text(expected)
```

## Model Enum Pattern

```python
from collections import namedtuple
from enum import Enum

_Info = namedtuple("_Info", ["locator", "label"])

class FeatureType(Enum):
    TYPE_A = _Info("#type-a", "Type A")
    TYPE_B = _Info("#type-b", "Type B")

    @property
    def locator(self) -> str: return self.value.locator
    @property
    def label(self) -> str: return self.value.label
```

## Test Structure

```python
pytestmark = [pytest.mark.ui, pytest.mark.smoke]

def test_do_something(logged_app: Application, faker: Faker) -> None:
    name = faker.word().capitalize()     # Generate data at test start, not module level

    # Step 1: Navigate
    page = logged_app.some_page.open().is_loaded()

    # Step 2: Act
    page.do_action(name)

    # Step 3: Verify
    page.verify_result(name)
```

## Anti-Patterns to Avoid

| Anti-pattern | Instead |
|-------------|---------|
| `self.email = self._page.locator("#email")` in `__init__` | Use `@property` |
| `assert element.is_visible()` in a test | Call `page.verify_*(...)` |
| `time.sleep(2)` | Use `page.wait_for_timeout()` only in fixtures |
| `import LoginPage` in a test file | Access via `app.login_page` |
| Module-level `faker.word()` | Call inside the test function |
| XPath selectors | Use role/id/data-attribute locators |
| Storing `Locator` result: `el = locator.first; el.click()` — this is fine | Don't confuse with storing `Locator` definitions |
```

---

## 14. GitHub Actions CI

`.github/workflows/playwright.yml`

```yaml
name: Playwright Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v4
        with:
          version: "latest"

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.13"

      - name: Install dependencies
        run: uv sync --all-groups

      - name: Install Playwright browsers
        run: uv run playwright install chromium --with-deps

      - name: Run smoke tests
        env:
          APP_URL: ${{ secrets.APP_URL }}
          APP_BASE_URL: ${{ secrets.APP_BASE_URL }}
          APP_USERNAME: ${{ secrets.APP_USERNAME }}
          APP_PASSWORD: ${{ secrets.APP_PASSWORD }}
          PW_HEADLESS: "true"
          PW_SLOWMO: "0"
        run: uv run pytest -m smoke

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-results
          path: |
            test-result/
            videos/
          retention-days: 7
```

> **CI Secrets:** Add `APP_URL`, `APP_BASE_URL`, `APP_USERNAME`, `APP_PASSWORD` to your GitHub
> repository's Settings → Secrets → Actions.

---

## 15. .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
.venv/
.env

# Playwright artifacts (generated at runtime)
test-result/
videos/
.playwright/
.playwright-cli/

# IDE
.idea/
.vscode/
*.iml

# OS
.DS_Store
Thumbs.db
```

---

## 16. Quick Start

```bash
# 1. Create project directory
mkdir my-playwright-project && cd my-playwright-project

# 2. Initialize uv project
uv init --no-readme
uv add pytest-playwright pytest-html faker python-decouple dotenv
uv add --dev ruff ty

# 3. Create directory structure
mkdir -p src/ui/{pages,components,models} tests/ui
touch src/__init__.py src/ui/__init__.py src/ui/pages/__init__.py
touch src/ui/components/__init__.py src/ui/models/__init__.py
touch tests/__init__.py tests/ui/__init__.py

# 4. Copy templates from this scaffold into the created files

# 5. Install playwright-cli skill

playwright-cli install --skills

# 6. Configure environment
cp .env.example .env
# Edit .env with your application's credentials and URLs

# 7. Install browsers
uv run playwright install chromium

# 8. Run tests
uv run pytest -m smoke                  # Smoke suite only
uv run pytest -m regression             # Full regression suite
uv run pytest --headed                   # Force visible browser (overrides pyproject.toml)
uv run pytest --headless                 # Force headless
uv run pytest -k "test_login"           # Run tests matching a keyword
uv run pytest tests/ui/login_page_tests.py  # Single file

# 9. Open HTML report
open test-result/report.html            # macOS
xdg-open test-result/report.html       # Linux
```

---

## 17. AI Prompt Templates

Use these prompts verbatim (fill in the brackets) to generate new scaffold artifacts.
The AI will follow the patterns defined in `CLAUDE.md` automatically.

### Generate a Page Object

```
Create a new page object for the [PAGE NAME] page.

Locators needed:
- [element description] → selector: [CSS/role/id]
- [element description] → selector: [CSS/role/id]

Actions needed:
- [action description]

Verifications needed:
- [what to assert]

The page is navigated to via URL: [relative path]
The key element that confirms the page is loaded: [selector]
```

### Generate a Component

```
Create a new component class for [ELEMENT NAME].
It appears inside pages: [list of pages].

Root locator: [CSS selector for the repeating container element]

Sub-elements:
- [element name] → [sub-selector relative to root]

Actions:
- [action name]

Verifications:
- [what to verify]
```

### Generate a Test File

```
Create a new test file for the [FEATURE NAME] feature area.

Fixture to use: [app / logged_app / shared_app] (reason: [why])

Tests to include:
1. [test description] — marker: [smoke/regression]
2. [test description] — marker: [smoke/regression]

Test data: [describe what Faker methods to use, or list static data values]

Pages involved: [list Application properties, e.g. logged_app.project_page]
```

### Generate a Model Enum

```
Create a new enum model for [CONCEPT NAME].

Values:
- [VALUE_NAME]: locator = "[selector]", label = "[display text]"
- [VALUE_NAME]: locator = "[selector]", label = "[display text]"

Properties needed on each member: locator, label
```

### Add a New Page to the Application Facade

```
Add [PageClassName] to the Application facade.

The page class is in: src/ui/pages/[file_name].py
Import it and add a private attribute + public property following the existing pattern.
```

---

*Scaffold version: 1.0 — built from battle-tested patterns in a production Playwright Python project.*
