# Плагин для установки antigravity-cli (agy) через mise или asdf

В составе 2 скрипта:
bin/install - Установщик agy
bin/list-all - Вывод списка версий

Версии и бинарники берутся из GitHub-релизов https://github.com/google-antigravity/antigravity-cli

Ознакомиться с настройкой плагинов можно здесь https://asdf-vm.com/plugins/create.html#bin-download

## Использование

```sh
asdf plugin add antigravity-cli <путь-к-этому-репозиторию или git-URL>
asdf list-all antigravity-cli
asdf install antigravity-cli 1.0.11
asdf global antigravity-cli 1.0.11
agy --version
```

Чтобы не упираться в rate-limit GitHub API (60 запросов/час), можно задать
переменную `GITHUB_API_TOKEN` (или `GITHUB_TOKEN`) с персональным токеном.

## Известное ограничение

`agy` умеет самообновляться в фоне. Это может перезаписать установленную через asdf
версию и сломать пиннинг. Готового флага отключения самообновления у плагина нет.
