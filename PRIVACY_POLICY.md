# Политика конфиденциальности / Privacy Policy — ревьювер.ai

**Дата обновления / Last updated:** 12 декабря 2026 г. / December 12, 2026

---

## Русская версия

Настоящая Политика конфиденциальности описывает порядок обработки информации при использовании браузерного расширения **ревьювер.ai** (далее — «Расширение») и статического информационного сайта по адресу `https://didjas88-bot.github.io/reviewer-ai-public/` (далее — «Сайт»).

Расширение является независимым клиентским инструментом-помощником для соискателей на площадках `hh.ru`, `hh.kz` и `rabota.by` и **не связано с ООО «Хэдхантер»** (HeadHunter).

### 1. Принцип локальной работы и статус по 152-ФЗ

- Расширение работает **исключительно локально** на устройстве пользователя внутри браузера (Google Chrome, Opera, Microsoft Edge, Яндекс Браузер и другие браузеры на движке Chromium).
- Все настройки, фильтры, кэш резюме, история обработанных вакансий, очередь анкет, статистика требований работодателей и введённые пользователем API-ключи хранятся **только в локальном хранилище браузера** (`chrome.storage.local`).
- Разработчик **не имеет собственных серверов** для сбора, приёма, накопления, анализа или хранения данных пользователей, не получает доступа к содержимому браузера и не осуществляет обработку персональных данных пользователей по смыслу ст. 3 Федерального закона от 27.07.2006 № 152-ФЗ «О персональных данных». Вся обработка данных происходит на устройстве пользователя под его исключительным контролем и в его личных целях.
- Сайт носит исключительно информационный характер, не содержит форм регистрации, обратной связи или оплаты, не использует cookies, пиксели отслеживания и сторонние системы веб-аналитики.

### 2. Какие данные обрабатываются локально в браузере

Исключительно для выполнения заявленных пользователем функций Расширение считывает в рамках активной сессии браузера:

- сведения из резюме пользователя на открытых страницах HH.ru (должность, ключевые навыки, фрагменты опыта, грамматический род для корректного согласования писем);
- сведения из карточек и описаний вакансий (название, компания, требования, ключевые навыки, наличие обязательных вопросов/тестов);
- статусы откликов на странице переговоров для локального отображения воронки;
- пользовательские настройки фильтров, пауз, шаблоны сопроводительных писем и локальный журнал событий.

Расширение **не считывает, не сохраняет и не передаёт** пароли пользователя, платёжные реквизиты или авторизационные cookies на сторонние серверы. Сетевые запросы к доменам `hh.ru`, `hh.kz` и `rabota.by` выполняются непосредственно браузером в рамках существующей авторизованной сессии пользователя.

### 3. Подключение нейросети со своим ключом (BYOK) и трансграничная передача (ст. 12 152-ФЗ)

- По умолчанию Расширение работает полностью автономно на локальных шаблонах без отправки данных на внешние серверы ИИ. Пользователь также может использовать локальные модели (например, Ollama на `127.0.0.1`), не передавая данные в интернет.
- Если пользователь **по собственной инициативе** подключает внешний облачный сервис ИИ или шлюз (Ollama Cloud, OpenAI, Google Gemini, Anthropic Claude, DeepSeek, OpenRouter, Qwen, Moonshot, Z.ai, Groq, Nvidia NIM, OpenCode, Fluxion AI, AgentRouter, LiteLLM, 9Router, собственный OpenAI-совместимый API или пользовательский cURL-шлюз) со своим API-ключом, фрагменты описания вакансии и резюме отправляются напрямую из браузера пользователя на выбранный им адрес **только после явного предоставления разрешения браузера** (`optional_host_permissions`).
- Разработчик не выступает посредником, не проксирует запросы, не видит API-ключи и тексты писем и не контролирует политику обработки данных выбранного пользователем ИИ-провайдера.
- Пользователь самостоятельно оценивает применимость условий и политики конфиденциальности выбранного сервиса ИИ и самостоятельно несёт ответственность за возможную трансграничную передачу сведений из своего резюме в соответствии со ст. 12 152-ФЗ и применимым законодательством.

### 4. Статическая конфигурация селекторов

Для сохранения совместимости при изменении вёрстки HH.ru Расширение периодически выполняет запрос на чтение статического файла `config/hh-selectors.json` из публичного репозитория `reviewer-ai-public` на GitHub. Файл содержит исключительно декларативные CSS-селекторы; персональные данные пользователя в этом запросе не передаются, удалённый исполняемый код не загружается и не выполняется.

### 5. Диагностический «Отчёт для поддержки»

Экспорт файла диагностики выполняется **только вручную** по нажатию кнопки пользователем. Перед сохранением файл автоматически очищается от API-ключей, заголовков авторизации, адресов электронной почты, номеров телефонов, Telegram-ников, cookies, XSRF-токенов, идентификаторов и текстов резюме. Пользователь самостоятельно просматривает файл перед тем, как решить отправить его в поддержку.

### 6. Соответствие требованиям Chrome Web Store (Limited Use)

Использование информации, полученной Расширением со страниц и через API браузера, строго соответствует политике **Chrome Web Store User Data Policy**, включая требования **Limited Use**. Данные используются исключительно для предоставления видимых пользователю функций Расширения и никогда не продаются, не передаются брокерам данных и не используются для рекламы, профилирования, оценки кредитоспособности или скоринга.

### 7. Удаление данных, возрастные ограничения и контакты

- Расширение предназначено для дееспособных лиц, достигших возраста самостоятельного трудоустройства (18+ либо с соблюдением требований ТК РФ).
- Пользователь может в любой момент очистить историю, очередь, журнал и API-ключи в панели управления либо удалить Расширение — браузер полностью удалит локальное хранилище.
- Актуальная версия Политики всегда публикуется по адресу `https://didjas88-bot.github.io/reviewer-ai-public/privacy.html`.

Контакты по вопросам конфиденциальности:
- E-mail: [help.reviewer.ai@yandex.com](mailto:help.reviewer.ai@yandex.com)
- GitHub Issues: https://github.com/didjas88-bot/reviewer-ai-public/issues

---

## English Version

This Privacy Policy explains how information is handled when you use the **ревьювер.ai** browser extension (the "Extension") and its static informational website at `https://didjas88-bot.github.io/reviewer-ai-public/` (the "Site").

The Extension is an independent client-side job-search assistant for `hh.ru`, `hh.kz`, and `rabota.by`. It is **not affiliated with, endorsed by, or sponsored by HeadHunter** (`hh.ru`).

### 1. Local-Only Architecture & No Backend Collection

- The Extension runs **exclusively locally** inside your Chromium-based browser (Google Chrome, Opera, Microsoft Edge, Yandex Browser, etc.).
- All settings, filters, resume caches, application history, questionnaire queues, employer skill-gap statistics, and user-provided API keys are stored **strictly locally** in `chrome.storage.local` on your device.
- The developer operates **no backend server** to collect, store, sell, aggregate, or access user data. Under Russian Federal Law No. 152-FZ and international privacy principles, the developer does not collect or control personal data; all processing occurs strictly on the user's device under the user's direct control.
- The informational Site uses no cookies, no analytics trackers, no advertising scripts, and no data-collection forms.

### 2. Information Processed Locally

Solely to deliver its visible features, the Extension reads page data on HH.ru domains during active use:

- Resume details from your HH.ru profile (title, skills, experience summary, grammatical gender for accurate cover letter phrasing);
- Vacancy card and description details (title, employer, requirements, key skills, questionnaire/test indicators);
- Application funnel statuses from your negotiations page;
- Local preferences, delays, letter templates, and local activity logs.

The Extension **never reads, stores, or transmits** user passwords, payment details, or session cookies to third-party servers.

### 3. Optional Bring-Your-Own-Key (BYOK) AI Providers

- By default, the Extension operates offline using local templates with zero external AI traffic, and also supports local models (e.g., Ollama on `127.0.0.1`).
- If you voluntarily configure an external AI provider or gateway (Ollama Cloud, OpenAI, Google Gemini, Anthropic Claude, DeepSeek, OpenRouter, Qwen, Moonshot, Z.ai, Groq, Nvidia NIM, OpenCode, Fluxion AI, AgentRouter, LiteLLM, 9Router, custom OpenAI-compatible API, or a custom cURL endpoint) with your own API key, relevant vacancy and resume excerpts are sent directly from your browser to that chosen endpoint **only after you grant on-demand host permission** (`optional_host_permissions`).
- The developer does not proxy these requests, cannot access your API keys or letters, and is not responsible for third-party AI providers' data practices. You are solely responsible for reviewing the chosen AI provider's privacy terms and any cross-border data transfer initiated by your configuration.

### 4. Read-Only Selector Configuration

To maintain layout compatibility with HH.ru updates, the Extension periodically fetches a static, read-only JSON file (`config/hh-selectors.json`) from the public `reviewer-ai-public` repository. No personal data is transmitted and no remote executable code is downloaded or executed.

### 5. Diagnostic Support Reports

Diagnostic reports are exported **only manually** when initiated by the user. Before saving locally, the exporter automatically redacts API keys, authorization headers, emails, phone numbers, handles, cookies, XSRF tokens, and resume hashes/text.

### 6. Chrome Web Store Limited Use Compliance

The use of information received from browser APIs and web pages strictly adheres to the **Chrome Web Store User Data Policy**, including the **Limited Use** requirements. Data is never sold, shared with data brokers, or used for advertising, tracking, creditworthiness, or lending determinations.

### 7. Data Deletion & Contact

You can clear history, queues, logs, and API keys at any time inside the dashboard, or uninstall the Extension to permanently erase its local browser storage.

Privacy inquiries and support:
- E-mail: [help.reviewer.ai@yandex.com](mailto:help.reviewer.ai@yandex.com)
- GitHub Issues: https://github.com/didjas88-bot/reviewer-ai-public/issues