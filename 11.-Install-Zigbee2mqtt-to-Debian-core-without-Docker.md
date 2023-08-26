## Встановлюємо Zigbee2mqtt під Debian, без контейнера Docker
1. Під'єднаємо координатор до USB та почнемо налаштування за [інструкцією](https://kvshome.ru/?p=2354) 
2. В консолі переходимо в теку /opt на клонуємо до неї код програми:  
  `cd /opt`  
  `sudo git clone https://github.com/Koenkk/zigbee2mqtt.git`    
![get-z2m](.img/get-z2m.jpg)  

3. Надаємо права для файлів та тек клонованого репозиторію:  
   `sudo chown -R pi:pi /opt/zigbee2mqtt`  
4. Встановлюємо npm:  
   `sudo apt install npm`  
   `cd zigbee2mqtt`  
5. Переходимо на гілку `dev`, де вже вирішена проблема з вразливістю пакета `minimist (npm)`:  
![z2m](.img/z2m_dev.jpg)  

6. Встановлюємо пакети:  
    `sudo npm ci`  
    `sudo npm install`  
![z2m](.img/z2m_npm.jpg)  

7. Пакет встановлено, робимо його сервісом, та дозволяємо завантажуватись автоматично:  
 `sudo nano /etc/systemd/system/zigbee2mqtt.service`  
8. Додаємо у цей файл порожній файл наступні рядки:  
> [Unit]  
> Description=zigbee2mqtt  
> After=network.target  
> 
> [Service]  
> ExecStart=/usr/bin/npm start  
> WorkingDirectory=/opt/zigbee2mqtt  
> StandardOutput=inherit  
> StandardError=inherit  
> Restart=always  
> User=pi  
> 
> [Install]  
> WantedBy=multi-user.target  
  
9. Виходимо з редактора комбінацією клавіш `Ctrl X`, обов'язково зберігаємо зміни натиснувши послідовно `Y` та `Enter` та виконуємо наступні команди:  
`sudo systemctl start zigbee2mqtt`  
`sudo systemctl enable zigbee2mqtt.service`  

10. Перевіряємо запуст служби командою:  
 `service zigbee2mqtt status`  

11. Визначаємо ідентифікатор порту до якого попередньо був приєднаний координатор CC2562:  
  `ls -l /dev/serial/by-id`  
![z2m](.img/z2m_usb.jpg)  

12. Маючи номер порту, налаштовуємо конфігураційний файл Zigbee2mqtt:  
 `sudo nano /opt/zigbee2mqtt/data/configuration.yaml`  
13. Обов'язковий вміст файлу:  
```yaml
homeassistant: true  
permit_join: false  
mqtt:  
    base_topic: zigbee2mqtt  
    server: 'mqtt://localhost'  
    user: my_user  
    password: my_password  
serial:  
    port: /dev/ttyUSB0  
queue:  
    delay: 5  
advanced:  
    channel: 11  
    log_level: warn  
    network_key:  
      - 11  
      - 22  
      - 33  
      - 44  
frontend:  
    port: 8080  
```  
14. Виходимо з редактора комбінацією клавіш `Ctrl X`, обов'язково зберігаємо зміни натиснувши послідовно `Y` та `Enter`:  
![z2m](.img/z2m_config.jpg)  
15. Пароль та логін мають бути тими що обрані при налаштуванні Mosquitto у попередньому розділу. Перезавантажуємо службу:  
  `sudo systemctl restart zigbee2mqtt`
16. Нижче команда, щоб бачити логування роботи сервісу, та оцінювати статуси роботи мережевих Zigbee пристроїв:  
   `sudo journalctl -u zigbee2mqtt.service -f`  
17. Перевіряємо журнал на помилки, маємо побачити приблизно таку картину:  
![z2m](.img/journal.jpg)  

18. Відкриваємо в браузері web-інтерфейс панелі керування `http://192.168.1.10:8080/`  
![z2m](.img/z2m_web.jpg)  

## Оновлення zigbee2mqtt
1. Переходимо в теку zigbee2mqtt, обов'язково під користувачем за умовчуванням `pi`:   
  `sudo su - pi`  
  `cd /opt/zigbee2mqtt`  
2. Запускаємо скрипт командою:  
 `./update.sh`
3. Якщо оновлення пройшло добре, то виглядає воно наступним чином:  
![z2m](.img/z2m_update.jpg)  
4. Згодом після оновлення з'явилось наступне повідомлення про застарілу версію node.js  
![z2m](.img/node_error.jpg) 
5. Оновлюємо версію nodeJS до мінімально потрібної та перевіреної:  
- Тимчасово вимикаємо рекомендовані засоби захисту:  
`sudo npm cache clean -f`  
![node](.img/node_force.jpg)  
- Перевіряємо пакет  
  `sudo npm i -g n`  
![node](.img/node_npm.jpg)      
- Встановлюємо потрібну '14' або останню 'stable' версію:  
   `sudo n 14`  
![node](.img/node_n.jpg)  
6. Оновлюємо версію менеджера пакетів до останньої або вказаної:  
  `sudo npm i -g npm@latest`  
  `sudo npm install -g npm@8.12.2`  
![node](.img/node_nmp.jpg)  
7. Перевіряємо результат оновлення:  
![node](.img/node_v.jpg)  

## Встановлення інтеграції MQTT в HA
1. Заходимо в меню Конфігурація (шестерня, на боковій панелі), обираємо інтеграції та у нижньому правому куті натискаємо `+ Додати інтеграцію`:  
![mqtt](.img/mqtt_add.jpg)  
2. Шукаємо потрібну нам MQTT та переходимо до налаштування, вказавши логін пароль, що ми обирали раніше:  
![mqtt](.img/mqtt_integr.jpg)  
3. Обмираємо топік `zigbee2mqtt`:    
![mqtt](.img/mqtt_topic.jpg)  

## Налаштовування зручного доступу до zigbee2mqtt з бокової панелі Home Assitant
1. Вивчаємо наступний розділ [документації Home Assitant](https://www.home-assistant.io/integrations/panel_iframe/)
2. Відкриваємо на редагування configuration.yaml та додаємо секцію `panel_iframe:`  
```
panel_iframe:
  zigbee:
    title: "Zigbee2MQTT"
    url: "http://rpi4.lan:8099/"
    icon: mdi:z-wave
``` 
3. Перезавантажуємо Home Assitant та отримуємо бажаний результат:  
![menu_z2m](.img/menu_zig.jpg)  

## Повне видалення кінцевого пристрою в разі якщо не усі данні з нього передаються
1. Примусово видаляємо пристрій з інтерфейсу  
![z2m](.img/zb_del.jpg)  
2. Заходимо у консоль, та зупиняємо сервіс:  
`sudo systemctl stop zigbee2mqtt`  
3. Відкриваємо для редагування файл бази даних, знаходимо невдало під'єднаний пристрій та видаляємо його 'Ctrl+K':  
 `nano /opt/zigbee2mqtt/data/database.db`   
4. Запускаємо сервіс  
`sudo systemctl start zigbee2mqtt`
5. Скидаємо по живленню пристрій, чотири рази під'єднав його до живлення.    

