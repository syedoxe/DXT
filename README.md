<p align="center">
  <img src="docs/banner.jpg" alt="DXT, Dota x Tracker" width="100%">
</p>

<p align="center">
  <a href="https://github.com/syedoxe/DXT/releases/latest/download/DXT.zip"><img src="docs/download.png" alt="Скачать DXT" width="420"></a>
</p>

<p align="center">
  <a href="https://github.com/syedoxe/DXT/releases/latest"><img src="https://img.shields.io/github/v/release/syedoxe/DXT?style=flat-square&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&labelColor=1b1c36&color=7c5cff" alt="версия"></a>
  <a href="https://github.com/syedoxe/DXT/releases"><img src="https://img.shields.io/github/downloads/syedoxe/DXT/total?style=flat-square&label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&labelColor=1b1c36&color=2f9bff" alt="скачиваний"></a>
  <img src="https://img.shields.io/badge/Windows%2010%20%2F%2011-1b1c36?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdmZDBmZiIgZD0iTTIgMmg5LjV2OS41SDJ6TTEyLjUgMkgyMnY5LjVoLTkuNXpNMiAxMi41aDkuNVYyMkgyek0xMi41IDEyLjVIMjJWMjJoLTkuNXoiLz48L3N2Zz4%3D" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/Rust-1b1c36?style=flat-square&logo=rust&logoColor=ff8a4c" alt="Rust">
</p>

---

Трекер для Dota 2 по типу тех, что есть в Валоранте. Заходишь в катку и сразу видишь, кто с тобой в команде и против кого играешь: ранг, винрейт, топ-герои, смурфы, пати и с кем ты уже пересекался раньше. Во время игры поверх Доты висит оверлей, а после игры открываются итоги.

## Что умеет

<table>
<tr>
<td width="50%"><img src="docs/match.jpg" alt="Статистика матча"></td>
<td width="50%"><img src="docs/summary.jpg" alt="Итоги катки"></td>
</tr>
<tr>
<td><b>Стата матча.</b> Все 10 игроков: ранг, сколько игр, винрейт, последние 20 игр, KDA, топ-герои. Плюс метки: смурф, винстрик, пати, скрытый профиль, сколько раз уже играли вместе.</td>
<td><b>Итоги катки.</b> GPM, XPM, нетворс, ласт-хиты и сравнение с тем, сколько обычно фармят на этом герое. Открываются сами после игры.</td>
</tr>
<tr>
<td width="50%"><img src="docs/profile.jpg" alt="Мой профиль"></td>
<td width="50%"><img src="docs/xmas.jpg" alt="Новогоднее оформление"></td>
</tr>
<tr>
<td><b>Мой профиль.</b> Как сыграл за неделю, форма за 14 дней, серия побед или поражений, на ком заходит и на ком нет.</td>
<td><b>30 тем и 10 шрифтов</b>, живые обои и новогоднее оформление на всех вкладках: мишура, снег, сосульки, а в итогах катки гирлянда и салют после победы.</td>
</tr>
</table>

- **Игроки подгружаются по кнопке.** Когда загрузилась катка, жмёшь F9 прямо в Доте (или кнопку "Найти игроков" в DXT), и через пару секунд там все 10 человек.
- **Оверлей в игре.** Твой GPM и XPM, нетворс обеих команд, график преимущества и предупреждения, когда враги собирают важные предметы.
- **Протрекер внутри.** Билды с Dota2ProTracker открываются прямо в окне DXT, без рекламы.
- **Заметки на игроков.** Можно подписать человека, и в следующий раз, когда попадёшься с ним, заметка будет рядом с ником.
- **Работает в фоне и обновляется сам.** Крестик сворачивает DXT в трей, новые версии он скачивает отсюда сам.

## Как поставить

1. Скачай **[DXT.zip](https://github.com/syedoxe/DXT/releases/latest/download/DXT.zip)** и распакуй в любую папку.
2. Запусти `DXT.exe`. Он сам найдёт Доту и всё настроит.
3. В настройках Доты поставь режим окна "Окно без рамки", иначе оверлей не будет виден. Остальное расписано в файле "Как пользоваться.txt" в архиве.

## Не забанят?

Нет. DXT не трогает память игры и ничего в неё не встраивает. Он берёт только то, что Valve сама разрешает: официальную интеграцию Game State Integration, консоль Доты и открытые API (OpenDota, STRATZ, Valve). Все данные лежат у тебя на компе, в папке с DXT.

<p align="center"><sub>Сделал <a href="https://github.com/syedoxe">syedoxe</a></sub></p>
