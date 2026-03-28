***

# ObsidianPad 📝

[Russian](#russian) | [English](#english)

---

<a name="russian"></a>
## 🇷🇺 Русский

Минималистичный Markdown-редактор для Windows, интегрированный с **Obsidian** через REST API и дополненный функциями искусственного интеллекта для автоматического нейминга и перевода заметок.

> **⚠️ Осторожно, вайбкодинг!**  
> Этот проект был создан в потоке вдохновения с использованием современных нейросетей. Код живой, динамичный и местами экспериментальный.

### 🙏 Благодарности
Идея проекта вдохновлена работой [Skhmt](https://github.com/Skhmt) и его оригинальным виджетом [pad](https://github.com/Skhmt/pad). Спасибо за минималистичный концепт!

---

### 🛠 Инструкция по компиляции

Для сборки приложения вам понадобится [Node.js](https://nodejs.org/) (рекомендуется версия LTS).

1. **Подготовка файлов**: Убедитесь, что все файлы (`main.js`, `renderer.js`, `index.html`, `style.css`, `package.json`) находятся в одной папке.
2. **Установка зависимостей**: Откройте терминал в папке проекта и выполните:
   ```bash
   npm install
   ```
3. **Запуск в режиме разработки**:
   ```bash
   npm start
   ```
4. **Компиляция в .exe**:
   Для создания установочного файла или портативной версии Windows выполните:
   ```bash
   npm run dist
   ```
   Готовый файл появится в папке `dist/`.

---

### ⚙️ Настройка программы

#### 1. Подключение к Obsidian
Чтобы программа могла читать и сохранять ваши заметки:
1. Откройте **Obsidian**.
2. Установите плагин **Local REST API** из сообщества.
3. В настройках плагина:
   - Включите его.
   - Скопируйте **API Key**.
   - **Важно:** Включите опцию **"Enable Non-SSL (HTTP)"**.
4. В **ObsidianPad** нажмите на иконку шестеренки (**⚙️**):
   - Вставьте **API URL** (по умолчанию `http://127.0.0.1:27123`).
   - Вставьте ваш **API Key**.
   - Укажите папку (например, `Inbox`), где будут храниться заметки.

#### 2. Настройка ИИ (AI)
Программа поддерживает два типа ИИ (стандарт OpenAI):
- **Title AI**: Анализирует текст и придумывает короткое название файла.
- **Translate AI**: Переводит текст на русский язык (рекомендуется модель `translategemma`).
- Введите URL вашего провайдера (например, локальный Ollama или сторонний API), нажмите **"Load"** и выберите модель из списка.

#### 3. Внешние файлы
Рядом с `.exe` файлом создаются (или могут быть созданы вами) файлы:
- `settings.json` — все ваши ключи и настройки.
- `lang.json` — перевод интерфейса.
- `about.json` — информация в окне "О программе".

---

<a name="english"></a>
## 🇺🇸 English

A minimalist Markdown editor for Windows, seamlessly integrated with **Obsidian** via REST API and enhanced with AI features for automated naming and note translation.

> **⚠️ Caution: Vibe-coding inside!**  
> This project was built in a state of flow using modern AI tools. The code is vibrant, dynamic, and occasionally experimental.

### 🙏 Credits
The idea for this project was inspired by [Skhmt](https://github.com/Skhmt) and his original [pad](https://github.com/Skhmt/pad) widget. Special thanks for the minimalist concept!

---

### 🛠 Compilation Guide

To build the application, you need [Node.js](https://nodejs.org/) (LTS version recommended).

1. **Prepare Files**: Ensure all files (`main.js`, `renderer.js`, `index.html`, `style.css`, `package.json`) are in the same folder.
2. **Install Dependencies**: Open your terminal in the project folder and run:
   ```bash
   npm install
   ```
3. **Run in Development Mode**:
   ```bash
   npm start
   ```
4. **Compile to .exe**:
   To create a Windows installer or portable version, run:
   ```bash
   npm run dist
   ```
   The output will be located in the `dist/` folder.

---

### ⚙️ Configuration

#### 1. Connecting to Obsidian
To enable reading and saving notes:
1. Open **Obsidian**.
2. Install the **Local REST API** plugin from the community gallery.
3. In the plugin settings:
   - Enable the plugin.
   - Copy the **API Key**.
   - **Important:** Toggle on **"Enable Non-SSL (HTTP)"**.
4. In **ObsidianPad**, click the gear icon (**⚙️**):
   - Enter the **API URL** (default is `http://127.0.0.1:27123`).
   - Paste your **API Key**.
   - Specify the folder (e.g., `Inbox`) where your notes will be stored.

#### 2. AI Setup
The app supports two AI services (OpenAI standard):
- **Title AI**: Analyzes text to generate a short filename.
- **Translate AI**: Translates text into Russian (model `translategemma` is recommended).
- Enter your provider's URL (e.g., local Ollama or a 3rd-party API), click **"Load"**, and select a model from the list.

#### 3. External Files
The following files are located (or can be created) next to the `.exe` file:
- `settings.json` — stores all your keys and preferences.
- `lang.json` — interface localization strings.
- `about.json` — metadata for the "About" window.

---
*Created with ❤️ for the Obsidian community.*