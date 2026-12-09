# Telegram → ChatGPT Dot setup skill

Скилл ведёт агента по подключению лички отдельного Telegram-бота к вашему ChatGPT Dot через [Dotagram](https://github.com/evansumarosenberg/Dotagram). Ответ запускается новым сообщением, без постоянно включённого компьютера и без опроса по расписанию.

## Установка

Из рабочего каталога с Node.js и npm:

```bash
npx skills add AlexLejbman/telegram-dotagram-setup --skill telegram-dotagram-setup
```

Выберите Codex в установщике. В новой сессии попросите:

> Используй $telegram-dotagram-setup. Подключи личку с моим отдельным Telegram-ботом к моему ChatGPT Dot. Сначала проведи один тест; постоянные ответы пока не включай.

Можно также [открыть SKILL.md](skills/telegram-dotagram-setup/SKILL.md) и дать его своему агенту как инструкцию. Установка скилла не подключает аккаунты сама по себе.

## Что понадобится

- Telegram и отдельный бот, созданный через официальный BotFather.
- Рабочая сессия с доступом к ChatGPT Sites и подключению плагина, а также ваш ChatGPT Dot с поддержкой [MCP Events](https://developers.openai.com/plugins/build/mcp-events).
- Владелец сам вводит токен в защищённом поле хостинга, подтверждает свой Telegram-аккаунт и отправляет тестовую фразу. Токен не нужно пересылать в чат.

Агент проверит сохранение подписки, затем дождётся одного события и подтверждения от Telegram, что ответ отправлен в ту же личку. После одного ответа тест останавливается. Постоянная переписка включается отдельно по вашему согласию; лимит запусков проверяется на вашей задаче.

## Границы и статус

Один владелец, личка с одним отдельным ботом. Группы, чужие лички, Telegram Business и импорт истории не входят в этот сценарий. Автоматический ответ подтверждён в исходном пилоте. Полная чистая установка по опубликованной версии скилла ещё не проверена.

Мост [Dotagram](https://github.com/evansumarosenberg/Dotagram) создал Evan Suma Rosenberg. В этом репозитории только инструкция по подключению и проверке, не исходный код моста. Лицензия на материалы этого репозитория: [MIT](LICENSE).


## Отзывы

- [Получил автоответ](https://github.com/AlexLejbman/telegram-dotagram-setup/issues/new?title=%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B8%D0%BB%20%D0%B0%D0%B2%D1%82%D0%BE%D0%BE%D1%82%D0%B2%D0%B5%D1%82&body=%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B0%D0%BB%20%D1%81%20%D0%BD%D1%83%D0%BB%D1%8F%20%D0%B8%D0%BB%D0%B8%20%D0%BF%D1%80%D0%BE%D0%B4%D0%BE%D0%BB%D0%B6%D0%B0%D0%BB%20%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D1%83%3A%0A%D0%A7%D1%82%D0%BE%20%D0%BF%D0%BE%D0%BC%D0%BE%D0%B3%D0%BB%D0%BE%3A%0A%D0%A7%D1%82%D0%BE%20%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%20%D1%81%D0%B4%D0%B5%D0%BB%D0%B0%D1%82%D1%8C%20%D0%BF%D0%BE%D0%BD%D1%8F%D1%82%D0%BD%D0%B5%D0%B5%3A)
- [Застрял на шаге](https://github.com/AlexLejbman/telegram-dotagram-setup/issues/new?title=%D0%97%D0%B0%D1%81%D1%82%D1%80%D1%8F%D0%BB%20%D0%BD%D0%B0%20%D1%88%D0%B0%D0%B3%D0%B5&body=%D0%A8%D0%B0%D0%B3%2C%20%D0%BD%D0%B0%20%D0%BA%D0%BE%D1%82%D0%BE%D1%80%D0%BE%D0%BC%20%D0%BE%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D0%BB%D1%81%D1%8F%3A%0A%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D1%8F%D1%8F%20%D1%83%D1%81%D0%BF%D0%B5%D1%88%D0%BD%D0%B0%D1%8F%20%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%3A%0A%D0%A7%D1%82%D0%BE%20%D0%BE%D0%B6%D0%B8%D0%B4%D0%B0%D0%BB%20%D0%B8%20%D1%87%D1%82%D0%BE%20%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%BE%D1%88%D0%BB%D0%BE%20(%D0%B1%D0%B5%D0%B7%20%D0%BB%D0%B8%D1%87%D0%BD%D1%8B%D1%85%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)%3A)

Ссылки открывают черновик публичного Issue. Отзыв появится только после отправки. Не добавляйте токены, коды входа, личную переписку, ID аккаунтов или ссылки с ключами.
