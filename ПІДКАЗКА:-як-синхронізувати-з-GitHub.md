🧩 🔁 ПІДКАЗКА: як синхронізувати з GitHub
1. 🗂 Скопіюй файл у відповідну папку
shortcodes/ → PHP-файл

css/ → CSS-файл

functions/ → ініціалізатори

acf-json/ → якщо буде JSON з ACF

2. 📦 Відкрий термінал у корені Git-проєкту
(де твоя папка wp-shortcodes)

bash
Копировать
Редактировать
cd путь_до_папки/wp-shortcodes
3. 🔍 Перевір зміни
bash
Копировать
Редактировать
git status
4. 💾 Додай у Git
bash
Копировать
Редактировать
git add shortcodes/shortcode-related-top.php css/shortcode-related-top.css
(можна просто git add ., якщо зміни лише в поточному проєкті)

5. ✍️ Коміт
bash
Копировать
Редактировать
git commit -m "Оновлено блок related_top: додано excerpt"
6. ☁️ Відправ у GitHub
bash
Копировать
Редактировать
git push
🧠 Якщо ти забудеш — просто напиши підказка або що далі, і я нагадаю все автоматично.

Готовий чекати наступні правки 💡