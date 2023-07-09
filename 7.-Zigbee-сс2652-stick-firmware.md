## Опис проблеми
1. Маємо Zigbee координатор від [вітчизняного виробника](https://izi.ua/m-106842-id106842) ревізії 1.5 та інструкцію з [прошивки](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki/Flashing):
![Stick](https://github.com/vit-um/hass/blob/main/img/Stick.jpg)  
2. Наявна прошивка znp_CC1352P_E72_20220301.hex від [egony](https://github.com/egony/cc2652p_E72-2G4M20S1E) виявилась нестабільною, стік не завжди бачить пристрої, в журналі наявні помилки від різних пристроїв, які з'являються після завантаження карти мережі. Мапа мережі виглядає наступним чином. Зліва як має бути, справа що сталося після зміни координатора та прошивки:  
![zig_bee](https://github.com/vit-um/hass/blob/main/img/zig_bee_old.jpg)  
3. До початку роботи версію прошивки визначаємо за датою:     
![Stick](https://github.com/vit-um/hass/blob/main/img/stick_version.jpg)  
4. Далі по тексту буде викладено як я змінював прошивку на наступну:   
    `znp_CC2652P_E72_sdk_5_10_00_48_20210813.hex`   
Виявилось, що [це](https://github.com/vit-um/hass/tree/main/cc2562/znp_CC2652P_E72_20210813.zip) остання стабільна прошивка що працює в моїй мережі  

## Встановлення необхідного ПО (варіант 1)
1. Завантажуємо та встановлюємо останню версію [python](https://www.python.org/downloads/):  
`$ python --version`
`Python 3.10.2`
2. Качаємо прошивальник з репозиторію [cc2538-bsl.py](https://github.com/JelmerT/cc2538-bsl)  
3. Встановлюємо програму для роботи з серійним портом:  
     `pip install pyserial`
4. Оновлюємо:
    `python -m pip install --upgrade pip`   
5. If you want to be able to program your device from an Intel Hex file, you will need to install the IntelHex [package](https://pypi.python.org/pypi/IntelHex):   
    `pip install intelhex`
6. The script will try to auto-detect whether your firmware is a raw binary or an Intel Hex by using [python-magic](https://pypi.python.org/pypi/python-magic). You can install it by running pip install python-magic. Please bear in mind that installation of python-magic may have additional dependencies, depending [on your OS](https://github.com/ahupp/python-magic#dependencies):  
    `pip install python-magic'   

## Підготовка необхідного ПО (варіант 2)
1. Качаємо за [інструкцію](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki/Flashing) або [тут](https://github.com/vit-um/hass/raw/main/cc2562/cc2538-bsl_x64.zip) exe-файл для платформи Windows 10.  

## Прошивка
1. Затиснути кнопки RESET (RST) и FLASH (BSL), відпустити RESET, після чого відпустити FLASH   
  або  
Затиснути кнопку FLASH (BSL), вставити стік в USB, відпустити FLASH. 
2. Відкрити **Панель керування - Диспетчер пристроїв - Порти**, та запам'ятовуємо номер порту, що був наданий системою для підключення стіку:  
![Port](https://github.com/vit-um/hass/blob/main/img/port_com3.jpg) 
3. a) З командного рядка запускаємо прошивальник з параметрами, вказуючи визначений в п.2 номер порту:  
 `./python cc2538-bsl.py -p COM3 -ewv znp_CC2652P_E72_sdk_5_10_00_48_20210813.hex`
3. b) В разі прошивки під Windows10 вводимо наступний варіант команди (в команді зазначена інша версія прошивки):  
  `./cc2538-bsl_x64.exe -p COM3 -ewv znp_CC2652P_E72_sdk_5_10_00_48_20210813.hex`  
4. Результат вдалої прошивки виглядає приблизно так:  
![Flashing](https://github.com/vit-um/hass/blob/main/img/Flashing.jpg) 

## Очищення пам'яті координатора

1. Очищення пам'яті координатора виконуємо скриптом [zStackEraseAllNvMem.js](https://github.com/Koenkk/zigbee2mqtt/blob/dev/scripts/zStackEraseAllNvMem.js), який зазвичай знаходиться в теці  
    `/opt/zigbee2mqtt/scripts`

2. Командний рядок буде виглядати наступним чином:  
   `node zStackEraseAllNvMem.js /dev/ttyUSB0`

3. Після очищення перетикнути координатор в USB або натиснути RESET. Зверніть увагу що порт в якому знаходиться стік має бути вільним від використання іншими процесами. Вірний результат очищення має приблизно такий вигляд:  
![Flashing](.img/StackErase.jpg)  
  

