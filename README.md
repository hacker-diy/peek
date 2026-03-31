# Peek GitHub Pages build

Что это:
- `index.html` — peek-клиент
- `sender.html` — main/тестовый отправитель
- `app-config.js` — можно один раз прописать URL сокета
- это готово для загрузки в GitHub Pages

Важно:
- если приложение открывается с GitHub Pages (`https://...github.io/...`), для сокета нужен `wss://...`
- обычный `ws://` с GitHub Pages браузер будет блокировать
- твой текущий ноутбучный сервер сейчас поднимает только `ws://`, не `wss://`

Как заливать:
1. Создай пустой репозиторий на GitHub.
2. Закинь содержимое этой папки в корень репозитория.
3. В GitHub: Settings -> Pages -> Deploy from a branch.
4. Выбери branch `main` и папку `/root`.
5. После публикации открой:
   - `https://USERNAME.github.io/REPO/` — peek
   - `https://USERNAME.github.io/REPO/sender.html` — sender

Как задать адрес сервера:
- либо вводить вручную в поле `WSS / WS сервер`
- либо один раз открыть `app-config.js` и вписать:
  `window.PEEK_DEFAULT_WS_URL = "wss://your-domain.example/ws";`

Что дальше:
- для реального теста с GitHub Pages нужен WSS-адрес до твоего ноутбука или внешнего сервера
- следующий правильный шаг: поднять WSS поверх текущего Node-сервера
