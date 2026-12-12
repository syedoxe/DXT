<p align="center">
  <img src="docs/banner.jpg" alt="DXT — Dota x Tracker" width="100%">
</p>

<p align="center">
  <a href="https://github.com/syedoxe/DXT/releases/latest"><img src="https://img.shields.io/github/v/release/syedoxe/DXT?style=for-the-badge&label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=7c5cff&labelColor=14152b" alt="версия"></a>
  <a href="https://github.com/syedoxe/DXT/releases"><img src="https://img.shields.io/github/downloads/syedoxe/DXT/total?style=for-the-badge&label=%D1%81%D0%BA%D0%B0%D1%87%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B9&color=1b8cff&labelColor=14152b" alt="скачиваний"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-3dd68c?style=for-the-badge&labelColor=14152b&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzdmZDBmZiIgZD0iTTIgMmg5LjV2OS41SDJ6TTEyLjUgMkgyMnY5LjVoLTkuNXpNMiAxMi41aDkuNVYyMkgyek0xMi41IDEyLjVIMjJWMjJoLTkuNXoiLz48L3N2Zz4%3D" alt="Windows">
  <img src="https://img.shields.io/badge/Rust-%D0%BE%D0%B4%D0%B8%D0%BD%20exe-ff8a4c?style=for-the-badge&labelColor=14152b&logo=rust&logoColor=white" alt="Rust">
</p>

<h3 align="center">
  <a href="https://github.com/syedoxe/DXT/releases/latest/download/DXT.zip">⬇ Скачать DXT</a>
</h3>

---

Трекер для Dota 2, как в Валоранте: заходишь в катку — и сразу видишь, кто у тебя в команде и против кого играешь.
Ранг, винрейт, смурфы, пати, «уже встречались», топ-герои — по всем 10 игрокам. Во время игры — лайв-оверлей поверх Доты,
после игры — итоги катки.

## Что умеет

<table>
<tr>
<td width="50%"><img src="docs/match.jpg" alt="Статистика матча"></td>
<td width="50%"><img src="docs/summary.jpg" alt="Итоги катки"></td>
</tr>
<tr>
<td><b>Стата матча.</b> Все 10 игроков: ранг, игры, винрейт, последние 20, KDA, топ-герои, форма.
Теги: смурф, винстрик, пати, «играли вместе N×», скрытый профиль.</td>
<td><b>Итоги катки.</b> GPM/XPM, нетворс, ласт-хиты и сравнение с нормой для героя — сами открываются после игры.</td>
</tr>
<tr>
<td width="50%"><img src="docs/profile.jpg" alt="Мой профиль"></td>
<td width="50%"><img src="docs/xmas.jpg" alt="Новогоднее оформление"></td>
</tr>
<tr>
<td><b>Мой профиль.</b> Неделя, форма за 14 дней, серия, лучшие и «не заходят» герои.</td>
<td><b>30 тем и 10 шрифтов</b>, живые обои — и новогоднее оформление с мишурой и снегом.</td>
</tr>
</table>

- **Лобби само.** Нажал F9 в Доте (или «Найти игроков») — DXT вытащит всех 10 игроков.
- **Оверлей поверх игры** — твой GPM/XPM, нетворс команд, график преимущества, оповещения о ключевых предметах врагов.
- **Протрекер внутри** — билды Dota2ProTracker прямо в окне, без рекламы.
- **Заметки на игроков** — «руинер», «норм саппорт» — увидишь, когда снова попадётесь.
- **Живёт в трее** и **обновляется сам** (новые версии берёт только отсюда, из Releases, и проверяет контрольную сумму).

## Как поставить

1. Скачай **[DXT.zip](https://github.com/syedoxe/DXT/releases/latest/download/DXT.zip)** и распакуй в отдельную папку.
2. Запусти `DXT.exe` — он сам найдёт Доту и подключит интеграцию.
3. В Доте: режим окна **«Окно без рамки»**. Подробности — в «Как пользоваться.txt» внутри архива.

## Это безопасно?

DXT **не лезет в память игры** и ничего в неё не внедряет. Он использует только то, что Valve разрешает сама:
официальную интеграцию Game State Integration, консоль Доты и публичные API (OpenDota, STRATZ, Valve).
Всё хранится у тебя на компе, рядом с `DXT.exe`.

<p align="center"><sub>Сделано <a href="https://github.com/syedoxe">syedoxe</a></sub></p>
