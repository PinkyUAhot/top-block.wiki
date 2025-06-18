# 📘 Інструкція: Підключення Git до Visual Studio Code (VS Code)

Ця інструкція створена спеціально для проєкту WordPress (`wp-shortcodes`), що вже має підключення до GitHub.

---

## ✅ Передумови

- Git встановлений (`git --version` працює)
- Локальний проєкт уже ініціалізований через `git init`
- GitHub-репозиторій підключений як `origin`
- VS Code встановлено

---

## 📁 Шлях до проєкту

G:\wamp64\www\maratnews.test\wp-content\themes\kadence-child\template-parts\blocks\wp-shortcodes\wp-shortcodes

---

## 🪜 Крок 1. Відкрити проєкт у VS Code

1. Відкрий Visual Studio Code
2. Натисни `File → Open Folder`
3. Вибери папку `wp-shortcodes`
4. Переконайся, що в корені є `.git` (прихована система Git)

---

## 🔃 Крок 2. Перейти у Source Control

1. Натисни на іконку **«банки»** зліва (або натисни `Ctrl + Shift + G`)
2. VS Code автоматично підключиться до Git
3. Ти побачиш:

   - поточну гілку (`main`)
   - змінені файли
   - поле для коментаря
   - кнопки `+`, `✔`, `Sync Changes`

---

## 🧪 Крок 3. Зробити тестовий коміт

1. Зміни будь-який файл, наприклад `.css`
2. Натисни `+` (додати файл до індексу)
3. Напиши коментар (наприклад, `оновлено стилі`)
4. Натисни `✔` (зробити коміт)
5. Потім натисни `Push` або `Sync Changes`

---

## 🛠 Якщо Git не підключається автоматично

1. Відкрий командну панель `Ctrl+Shift+P`
2. Введи `Git: Enable`
3. Якщо Git не знайдено:

   - Відкрий `Ctrl+Shift+P` → `Preferences: Open Settings (JSON)`
   - Додай:

     ```json
     "git.path": "C:\\Program Files\\Git\\bin\\git.exe"
     ```

   - Перезапусти VS Code

---

## 📦 Рекомендовані розширення

- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) — історія змін, blame, diff
- [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) — візуалізація комітів

---

## 🧠 Після цього

- Ви можете робити `git add`, `git commit`, `git push` прямо з VS Code
- Зручно переглядати історію, diff, відновлювати версії
- Команди більше не потрібні вручну у PowerShell

---
🔹 КРОК 4. Зроби commit і push прямо в інтерфейсі
Зміни будь-який файл (наприклад, .css)

У вкладці Source Control натисни + навпроти файлу (це git add)

Введи повідомлення: оновив стиль

Натисни ✔ (це git commit)

Зʼявиться кнопка Sync Changes або Push — натисни (це git push)

🎯 Це ідеально підходить для роботи з шорткодами WordPress, якщо ви хочете тримати структуру чистою та контрольованою.
