## Встановлення необхідного ПО
1. Завантажуємо та встановлюємо останню версію [python](https://www.python.org/downloads/):  
`$ python --version`
`Python 3.10.2`
2. Качаємо прошивальник з репозиторію [cc2538-bsl.py](https://github.com/JelmerT/cc2538-bsl)  
3. Прошивка znp_CC1352P_E72_20220301.hex від [egony](https://github.com/egony/cc2652p_E72-2G4M20S1E) виявилась нестабільною, стік не завжди бачив пристрої, якість лінка 0. Тому спробуємо замінити прошивку іншу: `znp_CC2652P_E72_20220217.hex`  
4. Маємо стік ревізії 1.5:
![Stick](https://github.com/vit-um/hass/blob/main/img/Stick.jpg)  