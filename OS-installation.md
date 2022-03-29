# Встановлення операційної системи.
Згідно з [документацією](https://www.home-assistant.io/more-info/unsupported/os) існує лише дві операційні системи під Home Assistant для запуску Supervisor:
* Home Assistant OS
* Debian 11 (Bullseye)  
## Підготовка та запис образу Debian 11 на SD-card
1. Для запису на microSD образу операційної системи знадобиться програма [Raspberry Pi Imager](https://www.raspberrypi.org/software/). 
2. За [посиланням](https://downloads.raspberrypi.org/raspios_arm64/images/) знаходимо образ останньої версії 64х RaspiOS. 
3. Качаємо найбільший за розміром, у даному випадку з теки: `raspios_arm64-2022-01-28`, файл образу `2022-01-28-raspios-bullseye-arm64.zip`  
4. Встановлюємо на комп'ютер `Raspberry Pi Imager`та запускаємо програму:  
![Raspberry Pi Imager](https://github.com/vit-um/hass/blob/main/img/Imager.jpg)
5. Натискаємо кнопку `CHOOSE OS`, скролимо донизу та тиснемо `Use custom`, де обираємо образ отриманий у п.3 цієї інструкції:  
![CHOOSE OS](https://github.com/vit-um/hass/blob/main/img/Select_image.jpg)  
6. Обираємо SD-card на яку буде записано образ, у нашому випадку це диск `E` розміром 32Gb.
7. Натискаємо шестерню або поєднання `Ctrl-Shift-X` для відкриття меню "Розширені налаштування в Raspberry Pi Imager".
8. Обираємо check box `Enable ssh`, та трохи нижче вказуємо логін (за умовчуванням `pi`) та пароль для входу в ОС:  
![Options](https://github.com/vit-um/hass/blob/main/img/adv_options.jpg)  
9. Натискаємо `WRITE` та чекаємо доки завершиться процес запису образу та перевірка коректності його запису на SD-карту:  
![WRITE](https://github.com/vit-um/hass/blob/main/img/write_verify.jpg) 
10. Доки триває процес запису скачаємо та встановимо [PuTTY](https://www.putty.org/), зручний SSH-клієнт для подальшого налаштування Raspberry Pi.
11. Про вдале завершення процесу створення завантажувального носія (SD-карти) свідчить наступе вікно Raspberry Pi Imager:  
![Done](https://github.com/vit-um/hass/blob/main/img/The_end.jpg) 
12. Видаляємо карту з кардридера та встановлюємо її у слот Raspberry Pi.  
13. Під'єднаємо кабелем Ethernet наш міні-комп'ютер, подаємо живлення та чекаємо на завантаження. 
14. Заходимо на маршрутизатор, в моєму випадку це Wi-Fi точка доступу Asus RT, знаходимо серед під'єднаних пристроїв Raspberry Pi, тицяємо мишкою та попадаємо в наступне меню:  
![Binding](https://github.com/vit-um/hass/blob/main/img/Binding.jpg) 
15. Далі згідно нумерації позначеною красним на малюнку вище, послідовно: 
 - Змінюємо MAC на назву для зручності ідентифікації, 
 - Обираємо вільну адресу з дозволеного пула адресів, щоб було легко запам'ятати,  
 - Пов'язуємо IP-адресу з MAC-адресою пристрою,
 - Натискаємо кнопку "Застосувати" та перезавантажуємо маршрутизатор та міні-комп'ютер.
16. Далі запускаємо PuTTY, що була встановлена у п.10 цієї інструкції, та заходимо на Raspberry Pi за допомогою адреси, що призначена в п.15, логіну та паролю, що були обрані у п.8 цієї інструкції (потрібно вказати тип з'єднання SSH, порт 22, логін та IP-адресу вказати у форматі login@IP, пароль вводиться пізніше після входу в операційну систему:  
![putty](https://github.com/vit-um/hass/blob/main/img/putty.jpg) 
 