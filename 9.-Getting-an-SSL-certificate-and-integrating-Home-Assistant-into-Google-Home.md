# Getting an SSL certificate and integrating Home Assistant into Google Home (Отримання SSL сертифікату та інтеграція приладів Home Assistant у Google Home)

## Отримання SSL сертифікату та доступ до Home Assistant з інтернет

1. Для чого потрібен SSL сертифікат    
SSL-сертифікат нам потрібен для доступу до Home Assistant по захищеному та безпечному протоколу https.  
Завдяки цьому ми зможемо без перешкод:
- керувати сервером з будь-якої точки інтернету;
- транслювати зображення панелі чи камери з Home Assistant на телевізор за допомогою Chromecast;
- безкоштовно та безпечно передавати керування голосом приладами з Home Assistant у Google Home через колонку Nest Mini, наприклад  
  
2. SSL-сертифікат отримується на домен. Існує два варіанти вирішення задачі:  
**Варіант 1: "біла" статична IP-адреса**  
- З огляду на тотальний брак IP адрес IPv4 у світі, швидше за все Вам доведеться купувати статичну адресу у вашого інтернет-провайдера як окрему послугу. У мого провайдера така послуга коштує додатково до пакета +50 грн на місяць.
- Далі у Вас має бути зареєстроване доменне ім'я наприклад [тут](https://www.imena.ua/) 
- В панелі керування доменом додаємо А-запис з отриманою статичною адресою, в нашому прикладі це 42.42.42.42 
![ssl](.img/imena.jpg) 
- Будьте уважні, у Вас може бути за умовчуванням прописаний АААА-запис з посиланням на стандартну паркову сторінку, як на малюнку вище
- Видаліть цей запис, або якщо Ваш провайдер надає статичну адресу IPv6, то пропишіть її за аналогією з А-записом.  

**Варіант 2: "біла" динамічна IP-адреса**  
- Деякі провайдери видають відразу в пакеті послуг "білу" IP-адресу, але вона постійно змінюється, тому тут нам не обійтись без DDNS-сервісу.
- Зазвичай DDNS пропонується виробником Вашого раутера, реєструємося, та обираємо собі піддомен. Приклад для Wi-Fi раутера ASUS нижче на малюнку:  
![ssl](.img/ddns_asus.jpg)   
- Якщо в браузері при використані обраного домену відкривається сторінка налаштування вашого раутера, або проходить ping на домен, то Ви на вірному шляху.

3. Налаштування доступу з Інтернет до Home Assistant
- На більшості роутерів (Asus, D-Link, Linksys, Netis, Tp-Link, Tenda, Xiaomi, Zyxel, Keenetic, Mercusys, Edimax) для цього достатньо, в бік Home Assistant прокинути два порти, а саме 80 та 443
- Для MikroTik потрібно налаштувати Hairpin NAT  
Принцип дії Hairpin NAT в тому, що увесь трафік до зовнішнього IP (42.42.42.42) буде переадресуватись на локальну адресу нашого сервера Home Assistant (192.168.0.33) з підміною адреси(NAT).
- Налаштунки знаходяться в IP-Firewall-NAT  
`add action=dst-nat chain=dstnat dst-address=42.42.42.42 dst-port=80,443 protocol=tcp to-addresses=192.168.0.33`  
![ssl](.img/nat1.jpg)  
![ssl](.img/nat2.jpg)  
`add action=masquerade chain=srcnat dst-address=192.168.0.33 dst-port=80,443 protocol=tcp`  
![ssl](.img/nat3.jpg)  
![ssl](.img/nat4.jpg)    

4. Встановимо офіційний аддон (доповнення) Let's encrypt  
- Його Ви знайдете в списку Add-on Store:  
![ssl](.img/addon_add.jpg) 
- Після встановлення перейдіть у вкладку "Конфігурація", три крапки, "Редагувати в YAML" та зробіть наступні налаштунки:   
```yaml
domains:
  - vash.net.ua
email: vash-email@gmail.com
keyfile: privkey.pem
certfile: fullchain.pem
challenge: http
dns: {}
```
- Тепер переходимо на вкладку "Інформація" та тиснемо "СТАРТ" 
![ssl](.img/addon_lets.jpg)  
- Якщо Ви все зробили за інструкцією, то друге натискання "СТАРТ" у вкладці "Журнал" дає приблизно такі записи: 
![ssl](.img/lets_script.png)  
- Зверніть увагу що це доповнення активне тільки під час отримання сертифікату. 
- Безкоштовний SSL сертифікат службою Let's encrypt видається на три місяці, от же потребує періодичного оновлення системою.
- Існує можливість купити приблизно за 5$ на рік персональний сертифікат, наприклад на сайті [ssls.com](https://www.ssls.com/), та оновлювати його без додатка, напряму у системі раз на рік

5. Встановимо теж з офіційного магазину додатків NGINX Home Assistant SSL proxy
- Його Ви знайдете в списку Add-on Store: 
![ssl](.img/nginx-proxy.jpg)  
- Після встановлення перейдіть у вкладку "Конфігурація", три крапки, "Редагувати в YAML" та зробіть наступні налаштунки:  
```yaml
domain: vash.net.ua
hsts: max-age=31536000; includeSubDomains
certfile: fullchain.pem
keyfile: privkey.pem
cloudflare: false
customize:
  active: false
  default: nginx_proxy_default*.conf
  servers: nginx_proxy/*.conf
```
- Якщо все налаштовано вірно, то в журналі маємо побачити щось на кшталт цього:  
![ssl](.img/nginx-log.jpg)  
- Тепер Ваш Home Assistan має відкриватись з Інтернет без вказівки номеру порту просто за адресою `https://vash.net.ua`
- В локальній мережі Home Assistant при цьому залишається доступним за адресою http://192.168.0.33:8123, але порт і http тут вказувати обов’язково.

##  Інтеграція приладів Home Assistant у Google Home
1. Перш за все велика подяка автору [відео на YouTube](https://youtu.be/RqGi_GI0ltU)  
2. Відкриваємо під обраним обліковим записом [Actions on Google](https://console.actions.google.com/) - це платформа для розробників розширень Google Assistant.  
![actions](.img/action_console.jpg)   
3. Створюємо новий проект "New Project"  
![actions](.img/new_project.jpg)  
- Обираємо "Smart Home" та натискаємо "Smart Building"  
![actions](.img/ha_newpr.jpg)  
- Коли перша сторінка нашого проекту буде побудована натискаємо "Name your Smart Home action"  
![actions](.img/ha-name.jpg)  
- Обираємо назву дії та натискаємо "Save"  
![actions](.img/ha_name2.jpg)
- В боковій панелі переходимо в меню "Actions" де обираємо адресу серверу HA (https://vash.net.ua/api/google_assistant), після чого натискаємо "Save"  
![actions](.img/ha_actions.jpg)  
- В боковій панелі переходимо в меню "Account linking" та уважно заповнюємо наступні поля:  
![actions](.img/ha-account.jpg)  
- В `Client ID issued by your Actions to Google` вписуємо https://oauth-redirect.googleusercontent.com/r/ID, де після останнього слешу замість `ID` підставляємо частину URL адреси з відкритого вікна (див. малюнок вище)  
- В `Client secret` вписуємо вигаданий секретний код  
- В поле `Authorization URL` вписуємо https://vash.net.ua/auth/authorize   
- І на решті в поле `Token URL` вписуємо https://vash.net.ua/auth/token  
- Тиснемо "Next" та переходимо на другий крок, тут все залишаємо за умовчуванням, натиснувши "Next"   
![actions](.img/ha_account-next.jpg)
- Переходимо до третього кроку, де заповнюємо список дозволів, з якими користувач повинен погодитися, щоб використовувати ваш сервіс, останній рядок залишаємо порожнім  
![actions](.img/ha_accounnt_scopes.jpg)  
- Натискаємо "Next" та "Save" 
- Праворуч вгорі з'явиться кнопка "Test" - натискаємо та чекаємо перевірку. В решті маємо отримати наступний вигляд вікна:
![actions](.img/ha_account_test.jpg)   

4. Відкриваємо в новій вкладці хмарну платформу [Google Cloud](https://console.cloud.google.com/)  
![cloud](.img/gcloud_platform.jpg)  
- Обираємо вгорі щойно створений проект home-assistant  
![cloud](.img/gcloud_select.jpg)  
- Тиснемо в горі три рисочки щоб відкрити бокове меню та обираємо пункт "Credentials"  
![cloud](.img/gcloud_credentials.jpg) 
- Створюємо облікові дані, перейшовши по шляху "+ CREATE CREDENTIALS" -> "Service accout"  
![cloud](.img/gcloud_serv_acc.jpg)  
- На першому кроці вказуємо назву облікового запису, та створюємо його натиснувши "CREATE AND CONTINUE":  
![cloud](.img/gcloud_sa_1.jpg)
- На другому кроці створюємо токен, для чого шукаємо наступне меню:  
![cloud](.img/gcloud_sa_2.jpg)  
- Обираємо та натискаємо "CONTINUE", залишивши усі інші поля за умовчуванням   
- Третій крок пропускаємо натиснувши "DONE" та бачимо створені облікові записи:  
![cloud](.img/gcloud_sa_3.jpg)  
- Натискаємо пензлика для редагування створеного облікового запису homeassistant, та додаємо новий ключ у форматі JSON   
![cloud](.img/gcloud_add_key.jpg)  
- Зберігаємо створений файл у себе на комп'ютері, та тиснемо "CLOSE"  
- Вгорі пишемо у рядок пошуку: `homegraph` та відкриваємо меню "HomeGraph API"  
![cloud](.img/gcloud_homegraph.jpg)  
- Дозволяємо використання послуги кнопкою "ENABLE"  
![cloud](.img/gcloud_homegraph_en.jpg)  

5. Налаштування Home Assistant 
- Вносимо зміни в конфігураційний файл `configuration.yaml`  
```yaml
google_assistant:
    project_id: home-assistant-c9053 # це частина URL, названа як ID, див. в п.3 де його взяти
    service_account: !include home-assistant-service-account.json # файл що ми зберегли в п.4, перенесіть його в ту ж саму теку, де знаходиться configuration.yaml
    report_state: true
```
- перевіряємо конфігурацію та парезавантажуємо Home Assistant 

6. Переходимо на смартфон та запускаємо додаток "Home" 
- Заходимо під тим же обліковим записом, що виконувались попередні налаштування  
![android](.img/android-1.jpg) 
- Натискаємо зліва вгорі '+'  
![android](.img/android-2.jpg)
- Заходимо в меню "Налаштувати пристрій"  
![android](.img/android-5.jpg)   
- Переходимо за посиланням 'Працює з Google'  
![android](.img/android-3.jpg) 
- Шукаємо наш застосунок "[test] Home Assistant" по ключу `home`, наприклад  
![android](.img/android-4.jpg)  
- Після встановлення зв'язку на наступному екрані, тиснемо "Продовжити"  
![android](.img/android-6.jpg) 
- Переходимо в застосунок "Home" та насолоджуємось можливістю керування в ньому сутностями з Home Assistant  
![android](.img/android-7.jpg)  
- Тепер залишається в застосунку "Home" видалити зайві сутності, та перекласти все на англійську мову для зручного голосового керування Розумним Будинком через Гугл Колонку.   


