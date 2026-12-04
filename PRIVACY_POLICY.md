# Политика конфиденциальности / Privacy Policy — ревьювер.ai

**Дата обновления / Last updated:** 4 декабря 2026 г. / December 4, 2026

---

## Русская версия

Расширение **ревьювер.ai** — независимый инструмент-помощник для анализа вакансий, оценки совпадения резюме и подготовки сопроводительных писем на площадках `hh.ru`, `hh.kz` и `rabota.by`. Расширение не связано с сервисом HeadHunter (`hh.ru`) и не является его официальным продуктом.

### 1. Какие данные обрабатываются

Расширение работает исключительно в браузере пользователя (Google Chrome, Яндекс Браузер и другие браузеры на движке Chromium) и считывает со страниц HH.ru:

- данные резюме пользователя (должность, навыки, описание опыта);
- данные карточек и страниц вакансий (название, компания, описание, требуемые навыки);
- статусы откликов в разделе переговоров (воронка откликов);
- пользовательские настройки фильтров, шаблоны писем и локальный журнал событий.

### 2. Локальное хранение, целевое использование и требования 152-ФЗ

Все настройки, кэш резюме, история откликов, статистика требований работодателей и ключи доступа к нейросетям хранятся **исключительно локально** в хранилище браузера (`chrome.storage.local`) на устройстве пользователя. Разработчик не осуществляет сбор, продажу, передачу, накопление или хранение персональных данных пользователей на собственных серверах и не использует их для рекламы, трекинга или аналитики. Экспорт диагностического «Отчёта для поддержки» выполняется только по инициативе пользователя, автоматически очищает API-ключи и текст резюме и никуда не отправляется автоматически.

### 3. Подключение нейросети со своим ключом

- По умолчанию расширение работает в автономном шаблонном режиме без подключения сторонних нейросетей.
- Если пользователь самостоятельно подключает облачную или локальную нейросеть (DeepSeek, Google Gemini, OpenAI, OpenRouter, Qwen, Ollama и др.) со своим API-ключом, фрагменты резюме и вакансии отправляются напрямую из браузера пользователя на выбранный адрес только после явного подтверждения разрешения браузера (`optional_host_permissions`).
- Обработка запросов на стороне выбранного сервиса нейросети регулируется его политикой конфиденциальности. Разработчик не имеет доступа к вашим ключам и текстам писем.

### 4. Статическая конфигурация селекторов

Для сохранения совместимости при обновлении вёрстки HH.ru расширение периодически загружает статический JSON-файл `config/hh-selectors.json` из публичного репозитория `reviewer-ai-public` (только чтение). Персональные данные в этом запросе не передаются; удалённый исполняемый код не загружается.

### 5. Удаление данных и обратная связь

Пользователь может в любой момент очистить историю, кэш и ключи в панели управления либо удалить расширение (браузер автоматически удалит локальное хранилище).

Вопросы и обращения по конфиденциальности:
- E-mail: [help.reviewer.ai@yandex.com](mailto:help.reviewer.ai@yandex.com)
- GitHub Issues: https://github.com/didjas88-bot/reviewer-ai-public/issues

---

## English Version

**ревьювер.ai** is an independent browser assistant for job seekers on `hh.ru`, `hh.kz`, and `rabota.by`. It is not affiliated with or endorsed by HeadHunter (`hh.ru`).

### 1. Data Processed

The extension operates locally within the user's browser and reads page content on HH.ru domains when used:

- User resume details (title, skills, experience summary);
- Vacancy card and description details (title, employer, snippet, required skills);
- Application funnel statuses from the user's negotiations page;
- User preferences, letter templates, and local activity logs.

### 2. Local Storage Only & Limited Use

All preferences, resume snapshots, application history, market skill gap analytics, and user-provided API keys are stored **exclusively locally** in `chrome.storage.local`. The developer does not operate a backend server to collect, store, sell, or transfer user data. Data accessed by the extension is used solely to provide its core user-facing features and is never used for advertising, tracking, creditworthiness, or lending purposes. Diagnostic support reports are exported only manually by the user, automatically redact API keys and resume text, and are never transmitted automatically.

### 3. Optional User-Configured AI Providers

- The extension works offline using local templates without any external AI service.
- When the user explicitly configures an external or local AI provider with their own API key, relevant resume and vacancy text is sent directly from the user's browser to that chosen endpoint after the user grants host permission on demand (`optional_host_permissions`).
- Third-party AI data handling is governed by the respective provider's privacy policy.

### 4. Read-Only Selector Configuration

The extension periodically fetches a static JSON file (`config/hh-selectors.json`) from `reviewer-ai-public` containing CSS selector mappings for HH.ru layout compatibility. No personal data is sent and no remote executable code is fetched or executed.

### 5. Data Deletion & Contact

You can clear stored history, cached resumes, and API keys at any time inside the dashboard, or uninstall the extension to remove all local storage.

Privacy inquiries and support:
- E-mail: [help.reviewer.ai@yandex.com](mailto:help.reviewer.ai@yandex.com)
- GitHub Issues: https://github.com/didjas88-bot/reviewer-ai-public/issues
