# Автозапуск скриптов через systemd на Sailfish OS и ОС «Аврора»

Инструкция по настройке системного сервиса, который при загрузке устройства запускает исполняемые файлы `*.sh` из выбранного каталога. В примере используется `/home/defaultuser/Desktop`.

Перед настройкой проверьте имя пользователя и путь к каталогу на своём устройстве. Если они отличаются, замените `defaultuser` и `/home/defaultuser/Desktop` во всех примерах. Для установки сервиса потребуются права администратора. Сам сервис запускает скрипты от имени `defaultuser`.

## 1. Создайте скрипт запуска

С правами администратора создайте каталог и откройте файл:

```sh
mkdir -p /usr/local/bin
vi /usr/local/bin/run-startup-scripts.sh
```

Сохраните в файле:

```sh
#!/bin/sh

script_dir="/home/defaultuser/Desktop"
status=0

if [ ! -d "$script_dir" ]; then
    printf 'Каталог не найден: %s\n' "$script_dir" >&2
    exit 1
fi

cd "$script_dir" || exit 1

for script in "$script_dir"/*.sh; do
    [ -f "$script" ] && [ -x "$script" ] || continue
    printf 'Запуск: %s\n' "$script"
    if ! "$script"; then
        printf 'Ошибка при выполнении: %s\n' "$script" >&2
        status=1
    fi
done

exit "$status"
```

```sh
chmod 755 /usr/local/bin/run-startup-scripts.sh
```

## 2. Создайте unit-файл systemd

С правами администратора создайте файл `/etc/systemd/system/startup-scripts.service`:

```ini
[Unit]
Description=Запуск пользовательских скриптов при загрузке
After=network.target

[Service]
Type=oneshot
User=defaultuser
ExecStart=/usr/local/bin/run-startup-scripts.sh

[Install]
WantedBy=multi-user.target
```

Если домашний каталог на вашем устройстве становится доступен только после входа или разблокировки, системный запуск при загрузке может произойти раньше.

## 3. Добавьте тестовый скрипт

От имени `defaultuser` создайте каталог и откройте файл:

```sh
mkdir -p /home/defaultuser/Desktop
vi /home/defaultuser/Desktop/test-script.sh
```

```sh
#!/bin/sh
date >> /home/defaultuser/Desktop/test-script.log
```

```sh
chmod u+x /home/defaultuser/Desktop/test-script.sh
```

Чтобы добавить другие скрипты, сохраните их в том же каталоге с расширением `.sh`. Укажите интерпретатор в первой строке каждого скрипта и выдайте владельцу право на выполнение.

## 4. Включите и проверьте сервис

С правами администратора выполните:

```sh
systemctl daemon-reload
systemctl enable startup-scripts.service
systemctl start startup-scripts.service
journalctl -u startup-scripts.service -b --no-pager
```

При успешном запуске в файле `/home/defaultuser/Desktop/test-script.log` появится дата и время. После выполнения всех скриптов сервис типа `oneshot` возвращается в состояние `inactive (dead)`.

Чтобы отключить автозапуск при следующих загрузках, выполните:

```sh
systemctl disable startup-scripts.service
```
