# n8n Content Factory Workflows

Collection of n8n workflows for automated content creation: web scraping, image generation, and podcast production.

---

## 👨‍💻 Автор

**Розробник:** Сергій Щербаков
**Email:** sergiyscherbakov@ukr.net
**Telegram:** [@s_help_2010](https://t.me/s_help_2010)

### ☕ Задонатити на каву

> **USDT (BINANCE SMART CHAIN)**
> ```
> 0xDFD0A23d2FEd7c1ab8A0F9A4a1F8386832B6f95A
> ```
>
> Якщо ці workflows допомогли вам автоматизувати створення контенту - підтримайте розробку! 🙏

---

## 📋 Зміст

1. [Website Scraper](#1-website-scraper---збір-тексту-з-сайтів)
2. [Image Generator (варіант 1)](#2-image-generator-варіант-1---з-конвертацією)
3. [Image Generator (варіант 2)](#3-image-generator-варіант-2---готове-png)
4. [Podcast Creator](#4-podcast-creator---текст--mp3-аудіо)
5. [Швидкий старт](#швидкий-старт)
6. [Налаштування Credentials](#налаштування-credentials)

---

## Workflows Overview

| Workflow | Файл | Призначення | Credentials |
|----------|------|-------------|-------------|
| **Website Scraper** | `Website scraper.json` | Збір тексту з сайтів у Google Sheets | Google Sheets, Apify |
| **Image Generator v1** | `get_image.json` | Генерація зображень з конвертацією | OpenAI API |
| **Image Generator v2** | `get_image1.json` | Генерація зображень (готове PNG) | OpenAI API |
| **Podcast Creator** | `get_podcast.json` | Конвертація тексту в MP3 аудіо | OpenAI API |

---

## 1. Website Scraper - Збір тексту з сайтів

**Файл:** `Website scraper.json`

### Опис

Агент для автоматичного збору тексту з веб-сайтів та збереження в Google Sheets.

### Можливості

- 🌐 Скрапінг веб-сайтів через Apify Website Content Crawler
- 📊 Автоматичне збереження в Google Sheets
- 📝 Конвертація HTML → Markdown
- 🔄 Пакетна обробка кількох URLs

### Інструкція з налаштування

#### Крок 1: Імпорт workflow
```
1. Відкрийте n8n
2. Menu → Import from File
3. Виберіть "Website scraper.json"
4. Import
```

#### Крок 2: Підключення Google Sheets

**Створіть дві таблиці:**

**Таблиця 1 - Вхідні URLs (cc_input):**
```
| Website                                           |
|---------------------------------------------------|
| https://www.forbes.com/sites/forbestechcouncil/   |
| https://techcrunch.com/category/ai/               |
```

**Таблиця 2 - Результати (cc_output):**
```
| loadedTime | loadedUrl | text |
|------------|-----------|------|
| [авто]     | [авто]    | [авто] |
```

**Налаштування credentials:**
```
1. n8n → Credentials → Add Credential
2. Тип: Google Sheets OAuth2 API
3. Назва: Google Sheets account
4. Connect my account → Авторизація
5. Дозвольте доступ до Google Sheets
```

**Вставте Document IDs в workflow:**
- Нода "Get row(s) in sheet" → Document ID таблиці cc_input
- Нода "Append row in sheet" → Document ID таблиці cc_output

#### Крок 3: Підключення Apify

**Актор:** Website Content Crawler (`aYG0l9s7dbB7j3gbS`)

```
1. Зареєструйтесь: https://console.apify.com/
2. Account → Integrations → API tokens
3. Створіть новий токен
4. n8n → Credentials → Apify OAuth2 API
5. Вставте токен
```

#### Крок 4: Запуск

```
1. Додайте URLs у таблицю cc_input
2. Відкрийте workflow в n8n
3. Active → ON
4. Клік на ноду "Get row(s) in sheet"
5. Execute Node
```

### Процес роботи

```
Get row(s) in sheet (зчитує URLs)
         ↓
Run an Actor (запускає Apify scraper)
         ↓
Get dataset items (витягує результати)
         ↓
Append row in sheet (зберігає в cc_output)
```

### Скачати результат

```
1. Відкрийте Google Sheets таблицю cc_output
2. File → Download → CSV або Excel
```

### Приклад вихідних даних

```
loadedTime: 2024-10-30T10:00:00Z
loadedUrl: https://www.forbes.com/sites/forbestechcouncil/2024/10/25/ai-trends/
text: # 15 AI Trends Shaping The Future Of Technology

Artificial intelligence continues to evolve...
[Повний текст статті в markdown]
```

---

## 2. Image Generator (варіант 1) - З конвертацією

**Файл:** `get_image.json`

### Опис

Агент для генерації зображень з текстового запиту через OpenAI DALL-E API.

### Особливість

⚠️ Зображення повертається у вигляді **binary data** (коду), потрібна конвертація у файл.

### Інструкція з налаштування

#### Крок 1: Імпорт і credentials

```
1. Імпортуйте "get_image.json" у n8n
2. n8n → Credentials → OpenAI API
3. Назва: OpenAi account
4. API Key: sk-proj-XXXXX (з https://platform.openai.com/api-keys)
5. Save
```

#### Крок 2: Налаштування виводу

**Варіант A: Конвертація у файл**
```
Додайте після ноди генерації:

Convert to File
  - Operation: Convert to File
  - Input Binary Field: data
  - File Name: image.png
```

**Варіант B: Збереження на Google Drive**
```
Додайте ноду:

Google Drive
  - Operation: Upload
  - File: {{ $binary.data }}
  - Folder: /n8n-images/
```

**Варіант C: Збереження локально (self-hosted)**
```
Write Binary File
  - File Name: image-{{ $now.toISO() }}.png
  - File Path: /data/images/
```

#### Крок 3: Використання

```
1. Відкрийте workflow
2. Клік на ноду "When clicking 'Test workflow'"
3. Execute Node
4. Введіть промпт: "A futuristic robot in a modern office"
5. Execute
6. Дані в binary → конвертуйте через Convert to File
```

### Приклад промптів

```
✅ "Професійна інфографіка про AI технології, мінімалістичний стиль"
✅ "Футуристична нейронна мережа з світловими вузлами, 2K якість"
✅ "Сучасний офіс з роботами, горизонтальна орієнтація"
```

### Вихідні дані

```json
{
  "data": "[binary PNG data]",
  "mimeType": "image/png",
  "fileSize": 245632
}
```

---

## 3. Image Generator (варіант 2) - Готове PNG

**Файл:** `get_image1.json`

### Опис

Агент для генерації зображень із готовим виходом у форматі PNG (без конвертації).

### Переваги

✅ Одразу повертає файл PNG
✅ Не потрібна додаткова конвертація
✅ Готове до завантаження

### Інструкція з налаштування

#### Крок 1: Імпорт і credentials

```
1. Імпортуйте "get_image1.json" у n8n
2. Підключіть OpenAI API credentials (той самий що для варіанту 1)
```

#### Крок 2: Збереження результату

**Автоматичне збереження на комп'ютер:**
```
Додайте ноду після генерації:

Write Binary File
  - File Name: image-{{ $now.format('YYYY-MM-DD-HHmmss') }}.png
  - File Path: C:/Users/[USER]/Pictures/n8n-images/
  - Binary Data Field: data
```

**Або збереження на Google Drive:**
```
Google Drive Upload
  - File: {{ $binary.data }}
  - Folder: /AI Generated Images/
  - File Name: ai-image-{{ $now }}.png
```

#### Крок 3: Використання

```
1. Execute workflow
2. Введіть промпт
3. Зображення автоматично збережеться як PNG файл
```

### Різниця між варіантами

| Параметр | Варіант 1 (get_image.json) | Варіант 2 (get_image1.json) |
|----------|---------------------------|------------------------------|
| Вихід | Binary data | Готовий PNG файл |
| Конвертація | Потрібна | Не потрібна |
| Швидкість | Швидше | Трохи повільніше |
| Використання | Для інтеграцій | Для прямого використання |

### Приклад використання

```
Input: "Create a modern logo for AI company"
Output: logo-2024-10-30-153045.png (готовий файл)
```

---

## 4. Podcast Creator - Текст → MP3 аудіо

**Файл:** `get_podcast.json`

### Опис

Агент для створення аудіоподкасту з текстового контенту через OpenAI Text-to-Speech API.

### Можливості

- 🎙️ Конвертація тексту в аудіо MP3
- 🗣️ 6 різних голосів на вибір
- 🌍 Підтримка 50+ мов (включно з українською)
- ⚡ Швидка генерація (3-10 секунд)

### Інструкція з налаштування

#### Крок 1: Імпорт і credentials

```
1. Імпортуйте "get_podcast.json" у n8n
2. Підключіть OpenAI API credentials
```

#### Крок 2: Налаштування вводу

**Workflow приймає текст через:**
- Ручне введення
- З попередньої ноди (Execute Workflow)
- З AI Agent

**Параметр:**
```
podcast_text: "Ваш текст для озвучення"
```

#### Крок 3: Збереження аудіо

**Локальне збереження:**
```
Write Binary File
  - File Name: podcast-{{ $now.toISO() }}.mp3
  - File Path: /data/podcasts/
  - Binary Data: data
```

**Або на Google Drive:**
```
Google Drive Upload
  - File: {{ $binary.data }}
  - Folder: /Podcasts/
  - File Name: podcast-{{ $now }}.mp3
```

#### Крок 4: Використання

```
1. Execute workflow
2. Введіть текст (до 4096 символів)
3. MP3 файл згенерується автоматично
4. Збережіть через Write Binary File
```

### Доступні голоси

| Голос | Характеристика | Рекомендовано для |
|-------|----------------|-------------------|
| **alloy** | Нейтральний | Універсальне використання |
| **echo** | Чоловічий, чіткий | Новини, оголошення |
| **fable** | Британський акцент | Оповідання, книги |
| **onyx** | Глибокий чоловічий | Документальні фільми |
| **nova** | Жіночий, дружній | Подкасти, блоги |
| **shimmer** | Енергійний жіночий | Реклама, промо |

### Зміна голосу

```
1. Відкрийте ноду "Generate audio"
2. Options → Voice
3. Виберіть зі списку: alloy, echo, fable, onyx, nova, shimmer
4. Save
```

### Налаштування швидкості

```
Options → Speed
  - 0.75 - повільно (для навчання)
  - 1.0 - нормально (за замовчуванням)
  - 1.25 - трохи швидше
  - 1.5 - швидко
```

### Приклад вводу/виводу

**Input:**
```
podcast_text: "Вітаю, шановні слухачі! Сьогодні ми поговоримо про штучний інтелект. Технології AI розвиваються з неймовірною швидкістю..."
```

**Output:**
```
podcast.mp3
  - Формат: MP3
  - Розмір: ~52 KB (для 300 символів)
  - Тривалість: ~20 секунд
  - Бітрейт: 128 kbps
  - Sample rate: 24000 Hz
```

### Обмеження

⚠️ **Максимум:** 4096 символів на запит

**Якщо текст довший:**
```
1. Додайте ноду Code перед Generate audio
2. Код:
   const text = $json.podcast_text;
   if (text.length > 4000) {
     return { podcast_text: text.substring(0, 4000) };
   }
   return { podcast_text: text };
```

---

## Швидкий старт

### 1. Необхідні облікові записи

```
□ n8n (cloud або self-hosted)
□ OpenAI API key - https://platform.openai.com/api-keys
□ Google Cloud Project - для Google Sheets API
□ Apify account - https://console.apify.com/
```

### 2. Порядок імпорту

```bash
# Імпортуйте у такому порядку:
1. get_podcast.json
2. get_image.json або get_image1.json
3. Website scraper.json
```

### 3. Налаштування credentials

```
OpenAI API → всі workflows з генерацією контенту
Google Sheets → Website Scraper
Apify → Website Scraper
```

### 4. Активація

```
Website Scraper: ✅ ON
get_image: ❌ OFF (викликається вручну)
get_image1: ❌ OFF (викликається вручну)
get_podcast: ❌ OFF (викликається вручну)
```

---

## Налаштування Credentials

### OpenAI API

**Отримання ключа:**
```
1. Перейдіть: https://platform.openai.com/api-keys
2. Клік: + Create new secret key
3. Назва: "n8n-workflows"
4. Скопіюйте ключ (показується один раз!)
```

**Додавання в n8n:**
```
1. n8n → Credentials → Add Credential
2. Тип: OpenAI API
3. Назва: OpenAi account
4. API Key: sk-proj-XXXXXXXXXX
5. Save
```

**Використовується в:**
- get_image.json
- get_image1.json
- get_podcast.json

**Ціни:**
- DALL-E 3: $0.040 за зображення (1024x1024)
- TTS-1: $0.015 за 1000 символів

---

### Google Sheets OAuth2

**Створення проєкту:**
```
1. https://console.cloud.google.com/
2. Створіть новий проєкт
3. APIs & Services → Enable APIs → Google Sheets API
4. Enable
```

**OAuth2 Credentials:**
```
1. Credentials → Create Credentials → OAuth client ID
2. Application type: Web application
3. Authorized redirect URIs:
   https://[your-instance].app.n8n.cloud/rest/oauth2-credential/callback
4. Скопіюйте Client ID та Client Secret
```

**Додавання в n8n:**
```
1. n8n → Credentials → Google Sheets OAuth2 API
2. Client ID: [вставте]
3. Client Secret: [вставте]
4. Connect my account → Авторізація
5. Save
```

**Використовується в:**
- Website scraper.json

---

### Apify OAuth2

**Отримання токена:**
```
1. https://console.apify.com/account/integrations
2. Personal API tokens
3. Create new token або використайте існуючий
4. Скопіюйте токен
```

**Додавання в n8n:**
```
1. n8n → Credentials → Apify OAuth2 API
2. Access Token: [вставте токен]
   або
   Connect my account → OAuth авторізація
3. Save
```

**Використовується в:**
- Website scraper.json (Run an Actor, Get dataset items)

**Ціни:**
- Free tier: $5 кредитів щомісяця
- Website Content Crawler: ~$0.25 за 1000 сторінок

---

## Вартість використання

### Приклад повної вартості

**Сценарій:** Скрапинг 1 сайту + створення статті з зображенням та подкастом

```
1. Скрапінг 1 сайту (Apify):                    $0.01
2. Генерація зображення (DALL-E 3):             $0.04
3. Генерація подкасту 5 хв (TTS-1, 11K chars):  $0.165
──────────────────────────────────────────────────────
ЗАГАЛОМ:                                         $0.215
```

**При 100 контентів на місяць:**
```
100 × $0.215 = $21.50/місяць
```

### Оптимізація витрат

- ✅ Кешуйте зіскрапені дані (не скрапте повторно)
- ✅ Генеруйте зображення тільки для фінальних версій
- ✅ Використовуйте TTS-1 замість TTS-1-HD для тестів

---

## Troubleshooting

### Помилка: "Invalid API key" (OpenAI)

**Рішення:**
```
1. https://platform.openai.com/api-keys
2. Створіть новий ключ
3. n8n → Credentials → OpenAi account → Edit
4. Вставте новий ключ → Save
```

---

### Помилка: "Document not found" (Google Sheets)

**Рішення:**
```
1. Відкрийте таблицю в браузері
2. Скопіюйте ID з URL:
   https://docs.google.com/spreadsheets/d/[ЦЕЙ_ID]/edit
3. Вставте в параметр Document ID ноди
```

---

### Помилка: "Dataset is empty" (Apify)

**Рішення:**
```
1. Відкрийте https://console.apify.com/
2. Actors → Runs → перегляньте останній запуск
3. Якщо RUNNING - зачекайте
4. Якщо FAILED - перегляньте логи
```

---

### Помилка: "Input text too long" (Podcast)

**Рішення:**
```
Текст більше 4096 символів. Скоротіть до 4000 символів або розділіть на частини.
```

---

## Найкращі практики

### 1. Безпека

- ✅ НЕ діліться API ключами
- ✅ Регулярно оновлюйте credentials
- ✅ Використовуйте окремі ключі для dev/prod

### 2. Зберігання даних

- ✅ Зберігайте згенеровані зображення відразу
- ✅ Використовуйте Google Drive для довгострокового зберігання
- ✅ Робіть backup Google Sheets регулярно

### 3. Оптимізація

- ✅ Кешуйте зіскрапені дані
- ✅ Batch processing для кількох URLs
- ✅ Моніторте витрати OpenAI щотижня

---

## Корисні посилання

- **n8n Documentation:** https://docs.n8n.io/
- **OpenAI API Docs:** https://platform.openai.com/docs
- **Apify Docs:** https://docs.apify.com/
- **Google Sheets API:** https://developers.google.com/sheets/api

---

## License

Free to use and modify for personal and commercial projects.

Note: API usage subject to provider terms and pricing.

---

## 👨‍💻 Contact

**Розробник:** Сергій Щербаков
**Email:** sergiyscherbakov@ukr.net
**Telegram:** [@s_help_2010](https://t.me/s_help_2010)

### ☕ Support Development

Якщо ці workflows допомогли вам заощадити час - підтримайте розробку!

**USDT (BINANCE SMART CHAIN):**
```
0xDFD0A23d2FEd7c1ab8A0F9A4a1F8386832B6f95A
```

Дякую за підтримку! 🙏

---

**Version:** 1.0.0
**Last Updated:** October 30, 2024
