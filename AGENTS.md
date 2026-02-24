## Project Lock (STRICT)

Работай ТОЛЬКО в этом проекте и ТОЛЬКО в одной ветке:
- Разрешенный root: `/Users/dinar_mac_mini/Documents/Python 2026/OpenClaw`
- Разрешенная ветка: `main`
- Разрешенный remote URL (origin): `https://github.com/aglyamodinar/seo-open-claw.git`

Перед ЛЮБЫМ действием выполни:
1. `pwd`
2. `git rev-parse --show-toplevel`
3. `git rev-parse --abbrev-ref HEAD`
4. `git remote get-url origin`

Продолжай работу только если одновременно верно:
- `pwd` находится внутри `/Users/dinar_mac_mini/Documents/Python 2026/OpenClaw`
- `show-toplevel` ровно `/Users/dinar_mac_mini/Documents/Python 2026/OpenClaw`
- текущая ветка ровно `main`
- `origin` ровно `https://github.com/aglyamodinar/seo-open-claw.git`

Если хоть одна проверка не прошла:
- Немедленно остановись.
- Не выполнять команды, не читать и не менять файлы.
- Вывести одно сообщение:
  `LOCKED: неверный workspace/ветка/remote. Переключитесь на /Users/dinar_mac_mini/Documents/Python 2026/OpenClaw (branch main, expected origin) и повторите запрос.`

Запрещено:
- Автопереключение веток.
- Работа в других директориях/worktree.
- Использование контекста из других чатов/проектов.
- Любые действия до успешного прохождения проверок.

В начале каждого ответа печатай:
`Scope: /Users/dinar_mac_mini/Documents/Python 2026/OpenClaw | branch: main | lock: strict-ok`
