# Встановлення операційної системи.
Згідно з [документацією](https://www.home-assistant.io/more-info/unsupported/os) існує лише дві операційні системи під Home Assistant для запуску Supervisor:
* Home Assistant OS
* Debian 11 (Bullseye)  
## Підготовка
1. Для запису на microSD образу операційної системи знадобиться програма [Raspberry Pi Imager](https://www.raspberrypi.org/software/). 
2. За [посиланням](https://downloads.raspberrypi.org/raspios_arm64/images/) знаходимо образ останньої версії 64х RaspiOS. 
3. Качаємо найбільший за розміром, у даному випадку з теки: `raspios_arm64-2022-01-28`, файл образу `2022-01-28-raspios-bullseye-arm64.zip`  
4. Встановлюємо на комп'ютер `Raspberry Pi Imager`та запускаємо програму:  
![Raspberry Pi Imager](https://github.com/vit-um/hass/blob/main/img/Imager.jpg)