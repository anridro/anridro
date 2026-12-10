<p align="center">
  <img src="assets/banner.svg" alt="anridro — Китайский тигр" width="100%">
</p>

<h3 align="center">虎 · Привет, я anridro</h3>

<p align="center">
Делаю свои сервисы и держу их на своих серверах, для этого использую:<br>
домашний NAS, VPS и Telegram-боты.
</p>

---

### 🏮 Проекты

| | Проект | О чём |
|---|---|---|
| 星 | **Астропрогноз** | Сайт с личными кабинетами и Telegram-ботом |
| 📡 | [**LiveRadar**](https://github.com/anridro/liveradar) | Следит за прямыми эфирами YouTube, Twitch и Kick: расширения для браузеров, приложение для Android с виджетом, сервер для NAS и роутера с уведомлениями в Telegram |
| 🔭 | [**Tagwatch**](https://github.com/anridro/tagwatch) | Следит за новыми релизами программ на GitHub, Gitea и Codeberg: версия, дата, платформы сборок |

### 📡 LiveRadar

Сообщает, когда на выбранных каналах YouTube, Twitch и Kick начался эфир: островок «В эфире» с сортировкой по зрителям, таймер эфира, табло «Сейчас в эфире» в Telegram. Версия для Android **BIG** умеет сама обходить замедление YouTube (встроенный ByeDPI).

<p>
  <a href="https://github.com/anridro/liveradar/releases/latest"><b>📱 Приложение для Android</b></a> ·
  <a href="https://github.com/anridro/liveradar/blob/main/INSTALL.md"><b>🧩 Расширение для Chrome и Firefox</b></a> ·
  <a href="https://github.com/anridro/liveradar/tree/main/nas"><b>🐳 Сервер для NAS</b></a> ·
  <a href="https://github.com/anridro/liveradar/tree/main/router"><b>📶 Роутер</b></a>
</p>

### 🔭 Tagwatch

<sub>Раньше назывался «Софтмонитор».</sub>

Следит за выходом новых версий программ: показывает последний релиз, дату и для каких систем есть сборки (Windows, macOS, Linux, Android). Понимает ссылки GitHub, Gitea, Codeberg и Obtainium, сортирует по дате и раскладывает по платформам, импортирует и экспортирует список пачкой.

<p>
  <a href="https://anridro.github.io/tagwatch/"><b>🌐 Открыть онлайн</b></a> ·
  <a href="https://github.com/anridro/tagwatch/releases/latest"><b>🧩 Расширение для Chrome и Firefox</b></a> ·
  <a href="https://github.com/anridro/tagwatch#docker-nas-домашний-сервер"><b>🐳 Docker для NAS</b></a>
</p>

```sh
docker run -d --name tagwatch -p 8080:8080 -v ./data:/data ghcr.io/anridro/tagwatch:latest
```

### 🐉 Чем пользуюсь

`Docker` · `Caddy` · `Node.js` · `SQLite` · `Telegram Bot API` · `Linux VPS` · `TerraMaster NAS`

---

<p align="center"><sub>Тигр 虎 — знак силы и смелости · знак 王 на лбу — «правитель»</sub></p>
