Поднятие
1. Клонировать репозиторий
git@bitbucket.org:boouaa/boo-ua.git
2. Установить lfs (чтобы был локально)
3. Запустить докер
4. Запустить композер
5. Развернуть дамп базы

copy:
dbconn.php
catalog/index.php
/bitrix/.settings.php

docker exec -ti boo-ua_web_1 bash
cd root
sh menu.sh
- upd ate bitrix-env: all (1-4 bitrix, после обновления 1-4 all)
- upd ate php: 7.1 (1-8)

В контейнере boo-ua_web_1 сменить права
usermod -u 1000 bitrix
groupmod -g 1000 bitrix

//sudo yum upd ate percona-release

add:yum install php-soap

if (!is_writable(session_save_path())) {
echo 'Session path "'.session_save_path().'" is not writable for PHP!';
}
//
docker exec -ti boo-ua_db_1 bash
mysql -u root -p booua_bitrix
password: root
SET GLOBAL sort_buffer_size = 1024 * 1024 * 10; //~10
//
npm i
npm run buildFull