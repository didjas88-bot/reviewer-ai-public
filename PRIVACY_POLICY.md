# Политика конфиденциальности / Privacy Policy — ревьювер.ai

**Дата обновления / Last updated:** 2026-11-29

---

## Русская версия

Расширение **ревьювер.ai** — независимый инструмент-ассистент для анализа вакансий, оценки совпадения резюме и подготовки сопроводительных писем на площадках `hh.ru`, `hh.kz` и `rabota.by`. Расширение не аффилировано с сервисом HeadHunter (`hh.ru`).

### 1. Какие данные обрабатываются
Расширение работает исключительно в браузере пользователя и может считывать со страниц HH.ru:
- данные резюме пользователя (должность, навыки, текст опыта);
- данные карточек и страниц вакансий (название, компания, описание, требуемые навыки);
- статусы откликов в разделе переговоров (воронка откликов);
- пользовательские настройки фильтров, шаблоны писем и журнал событий.

### 2. Где хранятся данные
Все настройки, кэш резюме, история откликов, аналитика ATS и API-ключи AI-провайдеров хранятся **исключительно локально** в `chrome.storage.local` на устройстве пользователя. У разработчика нет собственного сервера для сбора, хранения или передачи персональных данных, резюме или ключей пользователей.

### 3. Передача данных третьим лицам (модель BYOK)
- По умолчанию расширение может работать в автономном шаблонном режиме без подключения внешних нейросетей.
- Если пользователь самостоятельно подключает внешний AI-провайдер (OpenAI, DeepSeek, Google Gemini, OpenRouter, Anthropic, Ollama или пользовательский endpoint) со своим API-ключом (BYOK), фрагменты текста резюме и описания вакансии отправляются **напрямую из браузера пользователя** на выбранный им endpoint после явного предоставления браузерного разрешения (`optional_host_permissions`).
- Обработка таких запросов регулируется политикой конфиденциальности выбранного пользователем AI-провайдера. Разработчик расширения не имеет доступа к вашим API-ключам и переписке.

### 4. Статическая конфигурация селекторов
Для совместимости с обновлениями вёрстки HH.ru расширение периодически загружает статический JSON-файл `config/hh-selectors.json` (только чтение). Персональные данные или идентификаторы пользователя в этом запросе не передаются.

### 5. Удаление данных и обратная связь
Пользователь может в любой момент очистить историю, кэш резюме и API-ключи в панели настроек или удалить расширение (браузер автоматически удалит локальное хранилище).

Вопросы и обращения по конфиденциальности принимаются через раздел [GitHub Issues](https://github.com/didjas88-bot/reviewer-ai-public/issues).

---

## English Version

**ревьювер.ai** is an independent browser assistant for job seekers on `hh.ru`, `hh.kz`, and `rabota.by`. It is not affiliated with or endorsed by HeadHunter (`hh.ru`).

### 1. Data Processed
The extension operates locally within the user's browser and reads the following page content on HH.ru domains when used:
- User resume details (title, skills, work experience summary);
- Vacancy card and description details (title, employer, snippet, required skills);
- Application funnel statuses from the user's negotiations page;
- User preferences, letter templates, and local activity logs.

### 2. Local Storage Only
All preferences, resume snapshots, application history, ATS gap statistics, and user-provided API keys are stored **exclusively locally** in `chrome.storage.local`. The developer does not operate a backend server to collect, sell, or store user data or API keys.

### 3. Third-Party AI Providers (BYOK)
- The extension works offline using local templates without any third-party AI service.
- When the user explicitly configures an external AI provider (e.g., OpenAI, DeepSeek, Google Gemini, OpenRouter, Anthropic, local Ollama, or a custom endpoint) with their own API key (Bring Your Own Key), relevant resume and vacancy text is sent **directly from the user's browser** to that chosen endpoint after the user grants host permission on demand.
- Data handling by third-party AI providers is governed by their respective privacy policies. The developer never sees or relays user API keys.

### 4. Read-Only Selector Configuration
The extension periodically fetches a static JSON file (`config/hh-selectors.json`) containing CSS selector mappings for HH.ru layout compatibility. No personal data is sent in this request, and no remote executable code is fetched or run.

### 5. Data Deletion & Contact
You can clear all stored history, cached resumes, and API keys at any time inside the extension dashboard, or uninstall the extension to remove all local storage.

For privacy inquiries or support, please open a ticket via [GitHub Issues](https://github.com/didjas88-bot/reviewer-ai-public/issues).