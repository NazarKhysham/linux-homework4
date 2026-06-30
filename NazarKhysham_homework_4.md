##### Домашнє завдання №4. Пакети, сервіси та журнали

##### Завдання 1. Менеджери пакетів

Оновив список пакетів системи:

sudo apt update

Встановив пакет tree:

sudo apt install tree -y

Перевірив, що пакет встановлений:

dpkg -s tree

Перевірив версію пакета:

tree --version

Видалив пакет:

sudo apt remove tree -y

____________________________________

### Завдання 2. Керування сервісами через systemctl

Перевірив статус сервісу cron:

sudo systemctl status cron

Зупинив сервіс:

sudo systemctl stop cron

Переконався, що сервіс не активний:

sudo systemctl status cron

Запустив сервіс повторно:

sudo systemctl start cron

Додав сервіс в автозавантаження:

sudo systemctl enable cron

____________________________

##### Завдання 3. Робота з логами

Перейшов у директорію логів:

cd /var/log

Переглянув останні 10 рядків системного журналу:

tail -n 10 syslog

Переглянув тільки помилки системи:

journalctl -p err

Знайшов записи про роботу сервісу cron:

journalctl -u cron

_____________________________

#### Завдання 4. Створення власного сервісу

Створив bash-скрипт:

nano ~/myscript.sh

Вміст файлу:

#!/bin/bash
while true
do
    date >> ~/datetime.log
    sleep 1
done

Надав права на виконання:

chmod +x ~/myscript.sh

Створив файл сервісу:

sudo nano /etc/systemd/system/myscript.service

Вміст файлу:

[Unit]
Description=My Date Logger Service
[Service]
ExecStart=/home/user/myscript.sh
Restart=always
[Install]
WantedBy=multi-user.target

Оновив конфігурацію systemd:

sudo systemctl daemon-reload

Запустив сервіс:

sudo systemctl start myscript.service

Перевірив статус:

sudo systemctl status myscript.service

Додав сервіс в автозавантаження:

sudo systemctl enable myscript.service

Перевірив запис даних у файл:

tail ~/datetime.log

У результаті сервіс успішно запускається та щосекунди записує поточну дату і час у файл журналу.