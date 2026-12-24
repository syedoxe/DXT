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
<td><b>Стата матча.</b> Команды стоят друг напротив друга, сверху все 10 героев, и они живые, как на выборе в Доте. У каждого игрока ранг, винрейт, последние 20 игр, KDA и топ-герои. Плюс метки: смурф, винстрик, пати, сколько раз уже играли вместе.</td>
<td><b>Итоги катки.</b> GPM, XPM, нетворс, ласт-хиты и сравнение с твоими прошлыми играми на этом герое. График перевеса и оценка каждого в твоей команде: кто сделал больше всех, а кто заруинил. Открываются сами после игры.</td>
</tr>
<tr>
<td width="50%"><img src="docs/profile.jpg" alt="Мой профиль"></td>
<td width="50%"><img src="docs/overlay.jpg" alt="Оверлей поверх Доты"></td>
</tr>
<tr>
<td><b>Профиль.</b> Как сыграл за неделю, форма за 14 дней, серия побед или поражений, на ком заходит и на ком нет.</td>
<td><b>Оверлей поверх Доты.</b> Твой GPM, XPM и нетворс, нетворс врагов и союзников, график перевеса и предупреждение, когда враг собирает или уже купил важный предмет.</td>
</tr>
<tr>
<td width="50%"><img src="docs/themes.jpg" alt="Темы оформления"></td>
<td width="50%"><img src="docs/xmas.jpg" alt="Новогоднее оформление"></td>
</tr>
<tr>
<td><b>31 тема и 10 шрифтов.</b> А если положить свою картинку или видео в папку wallpapers рядом с DXT.exe, получится ещё одна тема, цвета DXT подберёт сам.</td>
<td><b>Новогоднее оформление</b> на всех вкладках: гирлянда, снег и зимний лес. Включается само на праздники, выключить можно в настройках.</td>
</tr>
</table>

- **Игроки находятся сами.** Тебя подключило к катке, и DXT уже знает, где искать. Valve отдаёт игроков через две минуты после подключения, а героев через две минуты после появления на карте, отсчёт видно на экране. Если что-то пошло не так, жми F8 прямо в Доте или кнопку "Найти игроков" в DXT.
- **Аналитика.** Показывает, чем опасны вражеские пики и на кого из них обратить внимание.
- **Протрекер внутри.** Билды с Dota2ProTracker открываются прямо в окне DXT, без рекламы.
- **Заметки на игроков.** Можно подписать человека, и в следующий раз, когда попадёшься с ним, заметка будет рядом с ником.
- **Работает в фоне и обновляется сам.** Крестик сворачивает DXT в трей, новые версии он скачивает отсюда сам.

## Как поставить

1. Скачай **[DXT.zip](https://github.com/syedoxe/DXT/releases/latest/download/DXT.zip)** и распакуй в любую папку.
2. Запусти `DXT.exe`. Он сам найдёт Доту и включит в ней передачу данных для DXT.
3. В Steam открой свойства Доты и впиши в параметры запуска `-gamestateintegration -condebug`. Без них DXT не найдёт игроков сам. Потом перезапусти Доту.
4. В настройках Доты поставь режим "Окно без рамки", иначе оверлей не будет виден. Остальное расписано в файле "Как пользоваться.txt" в архиве.

## Не забанят?

Нет. DXT не трогает память игры и ничего в неё не встраивает. Он берёт только то, что Valve сама разрешает: официальную интеграцию Game State Integration, консоль Доты и открытые API (OpenDota, STRATZ, Valve). Все данные лежат у тебя на компе, в папке с DXT.

<p align="center"><sub>Сделал <a href="https://github.com/syedoxe">syedoxe</a></sub></p>
