# Звіт про тестування на проникнення: ColddBox: Easy

15 грудня 2026 · @andriimikheyenko-afk

## Титульні дані та Executive Summary

| Поле | Значення |
| --- | --- |
| Об'єкт тестування | Віртуальна машина ColddBox: Easy (VulnHub), навчальний стенд |
| Замовник | SoftServe, курс "Cybersecurity Advanced" |
| Виконавець | andriimikheyenko |
| Тип тесту | Black box (відомий лише діапазон мережі) |
| Період тестування | грудень 2026 |
| Версія звіту | 1.0 |
| Гриф | Для навчального використання |

Загальний рівень ризику — **критичний**: зовнішній зловмисник із мережі підбирає слабкий пароль адміністратора WordPress, через вбудований редактор тем впроваджує PHP-код і отримує виконання команд на сервері під `www-data`, а далі через облікові дані у відкритому вигляді (`wp-config.php`), повторне використання паролів та небезпечну конфігурацію `sudo` підвищує привілеї до **root**.

Мета тесту — перевірити, чи може зовнішній порушник отримати root-доступ до цільової машини. Мету досягнуто: підібрано пароль користувача WordPress `c0ldd`, отримано веб-шелл та reverse shell під `www-data`, з `wp-config.php` зібрано пароль, що повторно використовується для системного користувача `c0ldd`, і через небезпечні sudo-права (`chmod`, `vim`, `ftp`) отримано повний root-доступ (`uid=0`). Виявлено вісім знахідок: одну критичну, три високі, дві середні та дві низькі.

| Критичність | Кількість |
| --- | --- |
| Критична | 1 |
| Висока | 3 |
| Середня | 2 |
| Низька | 2 |

Ключові рекомендації для керівництва:

1. Заборонити редагування коду тем/плагінів через адмін-панель WordPress (`DISALLOW_FILE_EDIT`) — це усуває основний канал віддаленого виконання коду.
2. Запровадити політику складних паролів, захист від перебору (обмеження спроб входу) та прибрати повторне використання паролів між WordPress, БД і системними обліковими записами.
3. Переглянути конфігурацію `sudo` для `c0ldd`: прибрати право запускати `chmod`, `vim`, `ftp` від root, застосувати принцип найменших привілеїв.

## Область тестування та обмеження

Тестування обмежено однією віртуальною машиною в ізольованій лабораторній мережі; платформа віртуалізації — Oracle VirtualBox, атакуюча машина — Kali Linux.

| Параметр | Значення |
| --- | --- |
| Мережа, що сканувалась | 192.168.9.0/24 |
| Цільовий хост | 192.168.9.88 |
| Атакуюча машина | Kali Linux (192.168.9.97) |
| Платформа | Oracle VirtualBox |
| Дозволені дії | Сканування, аналіз вебдодатку, перебір пароля, виконання коду, використання облікових даних, локальне підвищення привілеїв |
| Заборонені дії | Атаки на відмову в обслуговуванні, дії поза лабораторною мережею |
| Авторизація | Навчальне завдання; тестування проводиться виключно на власному стенді |

Обмеження: тест виконувався в одному сеансі, без перевірки стійкості до виявлення (немає SIEM/IDS), а результати стосуються лише стану образу на момент тестування.

## Методологія та інструменти

Тестування виконано за фазами стандарту PTES (Penetration Testing Execution Standard); оцінка критичності — за CVSS v3.1.

| Фаза PTES | Що виконано | Інструменти |
| --- | --- | --- |
| Збір інформації | Виявлення хоста та відкритих сервісів, аналіз вебдодатку, перерахування користувачів WordPress | netdiscover, nmap, браузер, gobuster, wpscan |
| Аналіз вразливостей | Перевірка WordPress на слабкі паролі та можливість виконання коду | wpscan, браузер |
| Експлуатація | Перебір пароля, впровадження PHP-коду через редактор тем, reverse shell | wpscan, php-reverse-shell, netcat |
| Post-exploitation | Читання `wp-config.php`, перехід на системного користувача, підвищення до root | cat, su, sudo, ftp |
| Звітність | Складання цього звіту | Markdown, GitHub |

## Підсумок знахідок

Виявлено вісім знахідок, які разом утворюють ланцюг від анонімного мережевого доступу до root.

| ID | Назва | Критичність | CVSS v3.1 | Актив | Статус |
| --- | --- | --- | --- | --- | --- |
| F-01 | SSH на нестандартному порту (security by obscurity) | Низька | 3.1 | 192.168.9.88:4512 | Відкрито |
| F-02 | Перерахування користувачів WordPress (User Enumeration) | Середня | 5.3 | 192.168.9.88:80 | Відкрито |
| F-03 | Слабкий пароль адміністратора WordPress без захисту від перебору | Висока | 8.1 | 192.168.9.88:80 (`c0ldd`) | Відкрито |
| F-04 | Виконання довільного коду через редактор тем WordPress (RCE) | Критична | 9.9 | 192.168.9.88:80 (WP Theme Editor) | Відкрито |
| F-05 | Облікові дані у відкритому вигляді в `wp-config.php` + повторне використання пароля | Висока | 7.5 | /var/www/html/wp-config.php | Відкрито |
| F-06 | Небезпечна конфігурація `sudo` (chmod/vim/ftp → root) | Висока | 8.8 | обліковий запис c0ldd | Відкрито |
| F-07 | Слабке «кодування» замість шифрування (прапори в Base64) | Низька | 3.7 | user.txt, root.txt | Відкрито |
| F-08 | Застаріле та неоновлене ПЗ (Apache 2.4.18, WordPress) | Середня | 5.3 | 192.168.9.88:80 | Відкрито |

## Хронологія та шлях атаки

Корінь компрометації — слабкий пароль адміністратора WordPress, який відкриває доступ до редактора тем і дозволяє виконати довільний PHP-код на сервері. Далі облікові дані у відкритому вигляді, повторне використання пароля та небезпечні sudo-права послідовно ведуть до повного root.

1. **Розвідка.** `netdiscover -r 192.168.9.0/24` виявив цільовий хост `192.168.9.88` (Oracle VirtualBox NIC). `nmap -sV --reason 192.168.9.88` показав відкритий порт **80** (Apache httpd 2.4.18 (Ubuntu)); повне сканування `nmap -p- -sV 192.168.9.88` додатково виявило **SSH на нестандартному порту 4512** (OpenSSH — F-01).

   ![netdiscover та nmap: хост 192.168.9.88, порт 80 Apache 2.4.18](screenshots/01.png)

2. **Дослідження вебсервера.** У браузері `http://192.168.9.88/` відкривається блог на **WordPress**; `http://192.168.9.88/wp-login.php` — стандартна форма входу.

3. **Перерахування структури та користувачів.** `gobuster dir -u http://192.168.9.88/ -w directory-list-2.3-medium.txt` підтвердив типову структуру WordPress. `wpscan --url http://192.168.9.88/ -e u` виявив трьох користувачів: **c0ldd, hugo, philip** (F-02).

4. **Перебір пароля.** Для перебору обрано користувача `c0ldd` (адміністратор, за іменем збігається з назвою машини). `wpscan --url http://192.168.9.88/ -U c0ldd -P /usr/share/wordlists/rockyou.txt` підібрав пароль: **`c0ldd : 9876543210`** (F-03).

   ![wpscan: користувачі c0ldd/hugo/philip](screenshots/02a-wpscan-users.png)

   ![wpscan: підібраний пароль c0ldd:9876543210](screenshots/02b-wpscan-password.png)

5. **Виконання коду через редактор тем.** Вхід у `wp-admin` під `c0ldd:9876543210`. У розділі **Appearance → Theme Editor** вміст шаблону `404.php` (або `footer.php`) замінено кодом [pentestmonkey php-reverse-shell](https://github.com/pentestmonkey/php-reverse-shell) з адресою Kali `192.168.9.97` та портом `4444` (F-04).

6. **Початковий доступ (reverse shell).** На Kali відкрито слухач `nc -lvnp 4444`; звернення до зміненого шаблону (`http://192.168.9.88/wp-content/themes/<theme>/404.php`) викликало PHP-код і дало інтерактивну оболонку під **`www-data`**. Термінал стабілізовано через `python3 -c 'import pty;pty.spawn("/bin/bash")'`.

   ![Theme Editor: 404.php замінено на php-reverse-shell](screenshots/03a-reverse-shell-404php.png)

   ![Отриманий reverse shell під www-data (uid=33)](screenshots/03b-reverse-shell-www-data.png)

7. **Збір облікових даних та перехід на користувача.** У `/var/www/html/wp-config.php` знайдено облікові дані БД у відкритому вигляді (`DB_USER = c0ldd`, `DB_PASSWORD = cybersecurity`). Пароль повторно використовується: `su c0ldd` з паролем **`cybersecurity`** дав сесію системного користувача `c0ldd` (F-05). У домашньому каталозі — `user.txt` у Base64 (F-07).

   ![wp-config.php: DB_USER=c0ldd, DB_PASSWORD=cybersecurity](screenshots/04-wp-config.png)

8. **Розвідка привілеїв і підвищення до root.** `sudo -l` показав, що `c0ldd` може запускати від імені root небезпечні бінарні файли: **`/usr/bin/vim`, `/bin/chmod`, `/usr/bin/ftp`** (F-06). Кожен дозволяє вихід в оболонку згідно з [GTFOBins](https://gtfobins.github.io/). Використано техніку для `ftp`:

   ```sh
   sudo ftp
   !/bin/bash
   id   # uid=0(root)
   ```

   Отримано **root-сесію (`uid=0`)**. Альтернативно root досягається через `sudo vim -c ':!/bin/bash'` або `LFILE=/etc/passwd; sudo chmod 777 $LFILE` (три незалежні шляхи).

   ![su c0ldd та sudo -l: дозволені vim/chmod/ftp](screenshots/05-sudo-l.png)

9. **Фінал.** Мету досягнуто — отримано повний контроль над системою. У `/root/root.txt` — фінальний прапор у Base64; після декодування — вітальне повідомлення про завершення машини (іспанською). Доказом компрометації є отриманий root-доступ (`uid=0`).

   ![root.txt (`!/bin/bash`, uid=0) та декодований прапор](screenshots/06-root-flag.png)

   ![user.txt декодовано](screenshots/07-user-flag.png)

## Мапінг на MITRE ATT&CK

Відповідність реальних дій тактикам і технікам MITRE ATT&CK (Enterprise).

| Тактика | Техніка (ID) | Крок / команда |
| --- | --- | --- |
| Reconnaissance | Active Scanning (T1595) | `netdiscover -r 192.168.9.0/24` |
| Discovery | Network Service Discovery (T1046) | `nmap -p- -sV 192.168.9.88` (80, 4512) |
| Reconnaissance | Gather Victim Identity Information (T1589) | `wpscan --url http://192.168.9.88/ -e u` (c0ldd, hugo, philip) |
| Credential Access | Brute Force: Password Cracking (T1110.002) | `wpscan -U c0ldd -P rockyou.txt` → `9876543210` |
| Initial Access | Valid Accounts (T1078) | вхід у `wp-admin` під `c0ldd` |
| Persistence / Execution | Server Software Component: Web Shell (T1505.003) | впровадження PHP-шеллу через Theme Editor (`404.php`) |
| Execution | Command and Scripting Interpreter: Unix Shell (T1059.004) | PHP reverse shell → `www-data` |
| Credential Access | Unsecured Credentials: Credentials In Files (T1552.001) | `cat /var/www/html/wp-config.php` → `cybersecurity` |
| Privilege Escalation | Valid Accounts: Local Accounts (T1078.003) | `su c0ldd` (пароль `cybersecurity`, повторне використання) |
| Privilege Escalation | Abuse Elevation Control Mechanism: Sudo and Sudo Caching (T1548.003) | `sudo ftp` → `!/bin/bash` → `uid=0` |
| Defense Evasion | Deobfuscate/Decode Files or Information (T1140) | `base64 -d user.txt` / `root.txt` |

## Детальний опис знахідок

### F-01. SSH на нестандартному порту (security by obscurity)

**Критичність:** Низька | **CVSS v3.1:** 3.1 (AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N) **Уражений актив:** 192.168.9.88:4512

**Опис.** Служба OpenSSH перенесена зі стандартного порту 22 на 4512. Зміна порту ускладнює автоматичне сканування, але не є засобом захисту — сервіс легко виявляється повним скануванням портів (`nmap -p-`).

**Вплив.** Створює хибне відчуття захищеності; не перешкоджає цілеспрямованому зловмиснику.

**Кроки відтворення:**

1. `nmap -p- -sV 192.168.9.88`
2. У виводі побачити `4512/tcp open ssh OpenSSH`

**Докази:**

![nmap: SSH на порту 4512](screenshots/01.png)

**Рекомендації:** не покладатися на зміну порту як на захист; застосувати автентифікацію за ключами, fail2ban, обмеження доступу за IP.

**Посилання:** [CWE-656](https://cwe.mitre.org/data/definitions/656.html) (Reliance on Security Through Obscurity), [OWASP Top 10 A05:2021](https://owasp.org/Top10/A05_2021-Security_Misconfiguration/)

---

### F-02. Перерахування користувачів WordPress (User Enumeration)

**Критичність:** Середня | **CVSS v3.1:** 5.3 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N) **Уражений актив:** 192.168.9.88:80

**Опис.** WordPress дозволяє неавтентифікованому користувачу перерахувати облікові записи (через `wpscan -e u`, кінцеві точки `/?author=N`, REST API). Виявлено трьох користувачів: `c0ldd`, `hugo`, `philip`.

**Вплив.** Зловмисник отримує дійсні імена користувачів — половину облікових даних, що робить перебір паролів значно ефективнішим (див. F-03).

**Кроки відтворення:**

1. `wpscan --url http://192.168.9.88/ -e u`
2. Переглянути перелік знайдених користувачів

**Докази:**

![wpscan: користувачі](screenshots/02a-wpscan-users.png)

**Рекомендації:** вимкнути перерахування користувачів (блокувати `/?author=`, обмежити REST API `users`), не використовувати однакові `login` та `nickname`.

**Посилання:** [CWE-200](https://cwe.mitre.org/data/definitions/200.html) (Exposure of Sensitive Information), [OWASP Top 10 A07:2021](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

---

### F-03. Слабкий пароль адміністратора WordPress без захисту від перебору

**Критичність:** Висока | **CVSS v3.1:** 8.1 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N) **Уражений актив:** 192.168.9.88:80 (`c0ldd`)

**Опис.** Пароль адміністратора `c0ldd` — `9876543210` — присутній у словнику `rockyou.txt` і підбирається за секунди. Форма входу WordPress не має обмеження на кількість спроб (rate limiting / lockout).

**Вплив.** Неавтентифікований зловмисник отримує повний адміністративний доступ до WordPress, що безпосередньо веде до виконання коду на сервері (див. F-04).

**Кроки відтворення:**

1. `wpscan --url http://192.168.9.88/ -U c0ldd -P /usr/share/wordlists/rockyou.txt`
2. Отримати `c0ldd : 9876543210`
3. Увійти на `http://192.168.9.88/wp-login.php`

**Докази:**

![wpscan: підібраний пароль](screenshots/02b-wpscan-password.png)

**Рекомендації:** запровадити політику складних паролів; увімкнути обмеження спроб входу (наприклад, плагін Limit Login Attempts), 2FA; моніторити невдалі спроби.

**Посилання:** [CWE-521](https://cwe.mitre.org/data/definitions/521.html) (Weak Password Requirements), [CWE-307](https://cwe.mitre.org/data/definitions/307.html) (Improper Restriction of Excessive Authentication Attempts), [OWASP Top 10 A07:2021](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/)

---

### F-04. Виконання довільного коду через редактор тем WordPress (RCE)

**Критичність:** Критична | **CVSS v3.1:** 9.9 (AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) **Уражений актив:** 192.168.9.88:80 (WP Theme Editor)

**Опис.** Вбудований редактор тем WordPress (**Appearance → Theme Editor**) дозволяє адміністратору редагувати PHP-файли шаблонів прямо з браузера. Отримавши адмін-доступ (через F-03), зловмисник вписує у шаблон (`404.php`, `footer.php`) довільний PHP-код і виконує його на сервері під `www-data`.

**Вплив.** Повне віддалене виконання коду: інтерактивна оболонка, читання файлів застосунку та БД, подальше підвищення привілеїв до root. Оскільки адмін-доступ отримується тривіально (F-03), вплив еквівалентний повній компрометації сервера.

**Кроки відтворення:**

1. Увійти в `wp-admin` під `c0ldd:9876543210`
2. Appearance → Theme Editor → `404.php` → вставити [php-reverse-shell](https://github.com/pentestmonkey/php-reverse-shell) (IP `192.168.9.97`, порт `4444`)
3. На Kali: `nc -lvnp 4444`
4. Відкрити `http://192.168.9.88/wp-content/themes/<theme>/404.php`
5. Отримати reverse shell під `www-data`

**Докази:**

![Theme Editor: 404.php = php-reverse-shell](screenshots/03a-reverse-shell-404php.png)

![Reverse shell під www-data](screenshots/03b-reverse-shell-www-data.png)

**Рекомендації:** заборонити редагування файлів через адмін-панель (`define('DISALLOW_FILE_EDIT', true);` у `wp-config.php`); обмежити права запису у каталоги тем; відокремити адмін-панель мережево; тримати WordPress оновленим.

**Посилання:** [CWE-94](https://cwe.mitre.org/data/definitions/94.html) (Improper Control of Generation of Code / Code Injection), [OWASP Top 10 A03:2021](https://owasp.org/Top10/A03_2021-Injection/)

---

### F-05. Облікові дані у відкритому вигляді в `wp-config.php` + повторне використання пароля

**Критичність:** Висока | **CVSS v3.1:** 7.5 (AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N) **Уражений актив:** /var/www/html/wp-config.php

**Опис.** Файл `wp-config.php` містить облікові дані бази даних у відкритому вигляді (`DB_USER = c0ldd`, `DB_PASSWORD = cybersecurity`) і доступний для читання процесу вебсервера (`www-data`). Той самий пароль **повторно використовується** для системного користувача `c0ldd`, тож `su c0ldd` з паролем `cybersecurity` дає сесію реального користувача.

**Вплив.** Зловмисник із мінімальним доступом (`www-data`) переходить на повноцінного користувача `c0ldd`, що є ключовою ланкою до підвищення привілеїв (F-06).

**Кроки відтворення:**

1. `cat /var/www/html/wp-config.php` → `c0ldd` / `cybersecurity`
2. `su c0ldd` (пароль `cybersecurity`)

**Докази:**

![wp-config.php: DB_USER=c0ldd, DB_PASSWORD=cybersecurity](screenshots/04-wp-config.png)

![su c0ldd (той самий пароль cybersecurity)](screenshots/05-sudo-l.png)

**Рекомендації:** обмежити права доступу до `wp-config.php`; не використовувати однакові паролі для БД, WordPress і системних облікових записів; провести ротацію всіх розкритих паролів; зберігати секрети поза веб-коренем.

**Посилання:** [CWE-312](https://cwe.mitre.org/data/definitions/312.html) (Cleartext Storage of Sensitive Information), [CWE-522](https://cwe.mitre.org/data/definitions/522.html) (Insufficiently Protected Credentials), [OWASP Top 10 A02:2021](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

---

### F-06. Небезпечна конфігурація `sudo` (chmod/vim/ftp → root)

**Критичність:** Висока | **CVSS v3.1:** 8.8 (AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) **Уражений актив:** обліковий запис c0ldd

**Опис.** Користувач `c0ldd` має право запускати від імені root бінарні файли `/usr/bin/vim`, `/bin/chmod`, `/usr/bin/ftp`. Кожен із них, згідно з [GTFOBins](https://gtfobins.github.io/), дозволяє вихід у root-оболонку: `vim` — через `:!/bin/bash`, `ftp` — через `!/bin/bash`, `chmod` — зміною прав на чутливі файли (`/etc/passwd`, `/etc/shadow`, бінарники).

**Вплив.** Повне локальне підвищення привілеїв до root і, як наслідок, повна компрометація системи.

**Кроки відтворення:**

1. `sudo -l` → дозволені `vim`, `chmod`, `ftp`
2. `sudo ftp` → `!/bin/bash` → `id` = `uid=0(root)`

**Докази:**

![su c0ldd та sudo -l: дозволені vim/chmod/ftp](screenshots/05-sudo-l.png)

**Рекомендації:** прибрати з `sudoers` право запускати інтерактивні редактори та клієнти (`vim`, `ftp`) і `chmod` від root; застосувати принцип найменших привілеїв; за потреби — обмежений allowlist команд без можливості shell escape; журналювати використання sudo.

**Посилання:** [CWE-250](https://cwe.mitre.org/data/definitions/250.html) (Execution with Unnecessary Privileges), [CWE-732](https://cwe.mitre.org/data/definitions/732.html) (Incorrect Permission Assignment), [OWASP Top 10 A01:2021](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

---

### F-07. Слабке «кодування» замість шифрування (прапори в Base64)

**Критичність:** Низька | **CVSS v3.1:** 3.7 (AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N) **Уражений актив:** user.txt, root.txt

**Опис.** Чутливий вміст (файли-прапори `user.txt`, `root.txt`) зберігається у кодуванні Base64. Base64 не є шифруванням — воно оборотне без ключа (`base64 -d`) і не забезпечує конфіденційності.

**Вплив.** Створює ілюзію захисту; будь-хто з доступом до файлу миттєво відновлює вихідний вміст.

**Кроки відтворення:**

1. `cat user.txt` / `cat /root/root.txt`
2. `base64 -d` → вихідний текст

**Докази:**

![Декодування root.txt (Base64)](screenshots/06-root-flag.png)

![Декодування user.txt (Base64)](screenshots/07-user-flag.png)

**Рекомендації:** не плутати кодування з шифруванням; для захисту даних у спокої використовувати реальну криптографію (AES, GPG) з належним керуванням ключами.

**Посилання:** [CWE-326](https://cwe.mitre.org/data/definitions/326.html) (Inadequate Encryption Strength), [CWE-327](https://cwe.mitre.org/data/definitions/327.html), [OWASP Top 10 A02:2021](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/)

---

### F-08. Застаріле та неоновлене ПЗ (Apache 2.4.18, WordPress)

**Критичність:** Середня | **CVSS v3.1:** 5.3 (AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N) **Уражений актив:** 192.168.9.88:80

**Опис.** Сервер працює на Apache httpd **2.4.18 (Ubuntu)** — версії 2016 року з багатьма відомими CVE, а також на WordPress без ознак регулярного оновлення. Застаріле ПЗ розширює поверхню атаки відомими вразливостями.

**Вплив.** Збільшує ймовірність експлуатації відомих вразливостей веб-сервера й CMS без потреби у складних техніках.

**Кроки відтворення:**

1. `nmap -sV 192.168.9.88` → `Apache httpd 2.4.18`
2. `wpscan --url http://192.168.9.88/` → версія ядра/плагінів WordPress

**Докази:**

![nmap: Apache 2.4.18](screenshots/01.png)

**Рекомендації:** запровадити процес регулярного оновлення ОС, веб-сервера та WordPress (ядро, теми, плагіни); вилучити невикористовувані компоненти; відстежувати CVE для встановлених версій.

**Посилання:** [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html) (Use of Unmaintained Third Party Components), [OWASP Top 10 A06:2021](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)

## Рекомендації та план усунення

| № | Знахідка | Рекомендація | Пріоритет | Термін |
| --- | --- | --- | --- | --- |
| 1 | F-04 | Заборонити редагування файлів через адмін-панель (`DISALLOW_FILE_EDIT`), обмежити права запису у теми | Критичний | Негайно |
| 2 | F-06 | Прибрати `vim`/`chmod`/`ftp` із sudo для c0ldd, найменші привілеї | Критичний | Негайно |
| 3 | F-03 | Політика складних паролів, обмеження спроб входу, 2FA | Високий | 7 днів |
| 4 | F-05 | Прибрати повторне використання паролів, ротація, обмежити доступ до wp-config.php | Високий | 7 днів |
| 5 | F-08 | Оновити Apache та WordPress, налаштувати регулярні оновлення | Середній | 30 днів |
| 6 | F-02 | Вимкнути перерахування користувачів WordPress | Середній | 30 днів |
| 7 | F-07 | Замінити Base64 на реальне шифрування для чутливих даних | Низький | 30 днів |
| 8 | F-01 | SSH: ключова автентифікація, fail2ban, обмеження за IP | Низький | 30 днів |

Порядок визначено за комбінацією критичності й простоти усунення: пункти 1–2 закривають найкоротший шлях (виконання коду через редактор тем та підвищення до root через sudo), далі усуваються ланки, що живлять ланцюг атаки.

## Висновки та критерії ретесту

Ціль тестування досягнута повністю: отримано повний root-доступ (`uid=0`). Причиною стала не одна вразливість, а ланцюг слабких місць — слабкий пароль адміністратора WordPress, можливість виконання коду через редактор тем, облікові дані у відкритому вигляді з повторним використанням пароля та небезпечна конфігурація `sudo`. Усунення лише однієї ланки знизило б ризик, але не усунуло б шлях до root повністю.

Ретест вважається успішним, якщо:

- адмін-панель WordPress не дозволяє редагування PHP-коду тем/плагінів;
- паролі користувачів відповідають політиці складності, діє захист від перебору;
- облікові дані не зберігаються у відкритому вигляді та не використовуються повторно між сервісами;
- `sudo -l` для `c0ldd` не містить команд, що дозволяють shell escape (`vim`, `ftp`, `chmod`);
- ПЗ сервера та WordPress оновлені до підтримуваних версій.

Рекомендований термін повторної перевірки — після виконання пунктів 1–4 плану усунення, орієнтовно протягом 14 днів з моменту подання цього звіту.

## Додатки

### A. Використані команди

```sh
# Розвідка мережі та сервісів
sudo netdiscover -r 192.168.9.0/24
sudo nmap -sV --reason 192.168.9.88        # 80 (Apache 2.4.18 Ubuntu)
sudo nmap -p- -sV 192.168.9.88             # + 4512 (OpenSSH)

# Веб-розвідка
gobuster dir -u http://192.168.9.88/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
wpscan --url http://192.168.9.88/ -e u     # користувачі: c0ldd, hugo, philip

# Перебір пароля
wpscan --url http://192.168.9.88/ -U c0ldd -P /usr/share/wordlists/rockyou.txt   # c0ldd:9876543210

# Виконання коду: wp-admin → Appearance → Theme Editor → 404.php = php-reverse-shell
# на Kali:
nc -lvnp 4444
# відкрити http://192.168.9.88/wp-content/themes/<theme>/404.php
python3 -c 'import pty;pty.spawn("/bin/bash")'

# Збір облікових даних
cat /var/www/html/wp-config.php            # DB_USER c0ldd / DB_PASSWORD cybersecurity
su c0ldd                                   # пароль cybersecurity (повторне використання)

# Підвищення привілеїв
sudo -l                                    # (root) /usr/bin/vim, /bin/chmod, /usr/bin/ftp
sudo ftp
!/bin/bash                                 # uid=0(root)
# альтернативи:
# sudo vim -c ':!/bin/bash'
# LFILE=/etc/passwd; sudo chmod 777 $LFILE

# Прапори
cat /root/root.txt | base64 -d
```

### B. Перелік інструментів

| Інструмент | Призначення |
| --- | --- |
| netdiscover | Виявлення живих хостів у мережі через ARP |
| nmap | Сканування портів і визначення сервісів |
| gobuster | Перерахування каталогів і файлів вебсервера |
| wpscan | Перерахування користувачів WordPress та перебір пароля |
| браузер | Аналіз вебдодатку та редактор тем WordPress |
| php-reverse-shell | PHP-код для отримання reverse shell |
| netcat (nc) | Слухач для reverse shell |
| su / sudo / ftp | Перехід на користувача та підвищення привілеїв до root |

### C. Шкала оцінювання критичності (CVSS v3.1)

| Діапазон CVSS | Критичність |
| --- | --- |
| 9.0 – 10.0 | Критична |
| 7.0 – 8.9 | Висока |
| 4.0 – 6.9 | Середня |
| 0.1 – 3.9 | Низька |

### D. Зібрані облікові дані

| Користувач | Пароль | Джерело |
| --- | --- | --- |
| c0ldd (WordPress) | 9876543210 | wpscan, перебір за `rockyou.txt` |
| c0ldd (система / БД) | cybersecurity | `wp-config.php` → `su c0ldd` |
| root | — | через `sudo ftp` (`!/bin/bash`) |

### E. Результат

| Ціль | Розташування | Спосіб отримання |
| --- | --- | --- |
| Доступ www-data | reverse shell | PHP-код через редактор тем WordPress |
| Доступ c0ldd | `su c0ldd` | Пароль з `wp-config.php` (повторне використання) |
| Root (`uid=0`) | `sudo ftp` → `!/bin/bash` | Небезпечна конфігурація `sudo` |
| Прапори | `user.txt`, `/root/root.txt` | Base64-декодування |

> Примітка: три файли-прапори машини (user та root) зберігаються у кодуванні Base64; доказом повної компрометації є отриманий root-доступ (`uid=0`).
