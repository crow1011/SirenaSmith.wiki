перейдите в /opt

cd /opt

склонируйте репозиторий

sudo git clone https://github.com/crow1011/SirenaSmith.git

Установите зависимости: virtualenv python3 python3-pip 


Установите nginx

перейдите в директорию

cd  /opt/SirenaSmith/sirena/

узнайте, от какого пользователя запущен nginx

head /etc/nginx/nginx.conf

Запустите скрипт установки с именем пользователя от которого работает nginx в качестве аргумента:

sudo bash sirena.sh <username>

проверьте статус службы:

sudo systemctl sirena status

перезапустите nginx:

sudo nginx -t

sudo systemctl nginx restart

отредактируйте конфигурацию sirena:

nano /etc/sirena/sirena.yaml

alerter.tg.api_key - укажите api-ключ бота
alerter.tg.default_send_id - id чата в который будут отправляться сообщения. 
proxy - отредактируйте для использования прокси

\
Если вы не знаете chat.id, сохраните конфигурацию с остальными настройками и запустите tg_echo.py

cd  /opt/SirenaSmith/sirena/

source venv/bin/activate

python3 tg_echo.py

Отправьте боту команду /get_chat_id . Если бот находится в чате /get_chat_id@<bot_name>

deactivate

Теперь внесите chat.id в конфигурацию

///

