перейдите в директорию с клиентами
cd /opt/SirenaSmith/clients/zbx
 и скопируйте содержимое(не папку) zbx в 

cp . /usr/lib/zabbix/alertscripts/

настройте права в директории и откройте файл /usr/lib/zabbix/alertscripts/zbx.yaml
В секции servers можно перечислить все доступные агенту sirenaSrv
Закройте конфигурацию и  установите зависимости

cd /usr/lib/zabbix/alertscripts/

pip3 install -r requirements.txt

Сделайте пробный запуск
python3 zbx.py test_msg
