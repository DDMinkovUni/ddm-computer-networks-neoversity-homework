# Домашнє завдання до модуля 3: Веб-протоколи та прикладний рівень

<sup><sub>Нотатка: це робилося через віртуальну машину від VMWare.</sub></sup>

## Завдання 1. Аналіз HTTP-заголовків та статус-кодів

```bash
ddminkov@ddminkov-virtual-machine:~$ curl -I http://example.com
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 21:05:29 GMT
Content-Type: text/html; charset=utf-8
Connection: keep-alive
Age: 6
Server: cloudflare
Last-Modified: Fri, 04 Dec 2026 18:02:55 GMT
Allow: GET, HEAD
Accept-Ranges: bytes
cf-cache-status: HIT
CF-RAY: a6667d2019578a94-WAW
alt-svc: h3=":443"; ma=86400

ddminkov@ddminkov-virtual-machine:~$ curl -I http://github.com
HTTP/1.1 301 Moved Permanently
Content-Length: 0
Location: https://github.com/
```

### Аналіз

| Параметр | example.com | github.com |
|---|---|---|
| Статус-код | `200 OK` | `301 Moved Permanently` |
| Location | немає | `https://github.com/` |
| Протокол | HTTP/1.1 | HTTP/1.1 |

- `200 OK` - запит успішний, сервер віддав сторінку. Заголовка `Location` немає, бо редиректу немає: example.com досі доступний через звичайний HTTP.
- `301 Moved Permanently` - ресурс назавжди переїхав на адресу з `Location`. GitHub примусово переводить усі запити з HTTP на HTTPS, тому `http://github.com` -> `https://github.com/`. Браузер запам'ятовує 301 і наступного разу одразу йде на HTTPS.
- Обидва сервери відповіли по HTTP/1.1, бо `curl` по `http://` не використовує HTTP/2 (він узгоджується через TLS/ALPN).
- Заголовок `alt-svc: h3=":443"` у example.com повідомляє, що сервер (Cloudflare) підтримує HTTP/3 на порту 443.
- `-I` - надіслати запит `HEAD` і показати лише заголовки, без тіла.

---

## Завдання 2. Робота з методами HTTP

Тестове API розгорнуто локально через `json-server`, який створює REST API з JSON-файлу.

```bash
ddminkov@ddminkov-virtual-machine:~$ mkdir ~/api-test && cd ~/api-test
ddminkov@ddminkov-virtual-machine:~/api-test$ echo '{"posts": []}' > db.json
ddminkov@ddminkov-virtual-machine:~/api-test$ npx json-server db.json
JSON Server started on PORT :3000
Press CTRL-C to stop
Watching db.json...

Endpoints:
http://localhost:3000/posts
```

У другому терміналі:

```bash
ddminkov@ddminkov-virtual-machine:~$ curl -i -X POST http://localhost:3000/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"foo","body":"bar","userId":1}'
HTTP/1.1 201 Created
X-Powered-By: tinyhttp
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, HEAD, PUT, PATCH, POST, DELETE
Access-Control-Allow-Headers: content-type
Content-Type: application/json
etag: W/"4b-5oNB0/zpI8htazvLt8jAayoj108"
Date: Mon, 07 Dec 2026 21:14:25 GMT
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 75

{
  "title": "foo",
  "body": "bar",
  "userId": 1,
  "id": "ACXJW0Em2TY"
}

ddminkov@ddminkov-virtual-machine:~$ curl -i http://localhost:3000/posts
HTTP/1.1 200 OK
Content-Type: application/json
etag: W/"5b-O2DOjNqvgxwuOpgs+R3hE7myGHQ"
Content-Length: 91

[
  {
    "title": "foo",
    "body": "bar",
    "userId": 1,
    "id": "ACXJW0Em2TY"
  }
]

ddminkov@ddminkov-virtual-machine:~$ curl -i "http://localhost:3000/posts?userId=1"
HTTP/1.1 200 OK
Content-Type: application/json
etag: W/"5b-O2DOjNqvgxwuOpgs+R3hE7myGHQ"
Content-Length: 91

[
  {
    "title": "foo",
    "body": "bar",
    "userId": 1,
    "id": "ACXJW0Em2TY"
  }
]
```

### Аналіз

- Статус-код успішного створення ресурсу: **`201 Created`**. Сервер повернув створений об'єкт із присвоєним `id`.
- Наступний `GET` повертає `200 OK` і вже містить створений запис.

| | GET | POST |
|---|---|---|
| Призначення | Отримати ресурс | Створити ресурс / передати дані на обробку |
| Де передаються дані | У URL (query string: `?userId=1`) | У тілі запиту (`-d '{...}'`) |
| Кешування | Кешується браузером і проксі | Зазвичай не кешується |
| Ідемпотентність | Так: повторний запит не змінює стан | Ні: кожен повторний запит створює новий запис |
| Видимість даних | Потрапляють в історію браузера та логи серверів | У тілі запиту, не видно в URL |

- `-X POST` - метод запиту, `-H` - заголовок (`Content-Type` вказує, що тіло у форматі JSON), `-d` - тіло запиту, `-i` - показати заголовки відповіді разом із тілом.

---

## Завдання 3. Перевірка TLS-сертифіката

```bash
ddminkov@ddminkov-virtual-machine:~$ openssl s_client -connect itch.io:443 -servername itch.io </dev/null
CONNECTED(00000003)
depth=2 C = US, O = Google Trust Services LLC, CN = GTS Root R4
verify return:1
depth=1 C = US, O = Google Trust Services, CN = WE1
verify return:1
depth=0 CN = itch.io
verify return:1
---
Certificate chain
 0 s:CN = itch.io
   i:C = US, O = Google Trust Services, CN = WE1
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: ecdsa-with-SHA256
   v:NotBefore: Oct 18 17:22:50 2026 GMT; NotAfter: Jan 16 18:22:47 2027 GMT
 1 s:C = US, O = Google Trust Services, CN = WE1
   i:C = US, O = Google Trust Services LLC, CN = GTS Root R4
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: ecdsa-with-SHA384
   v:NotBefore: Dec 13 09:00:00 2023 GMT; NotAfter: Feb 20 14:00:00 2029 GMT
 2 s:C = US, O = Google Trust Services LLC, CN = GTS Root R4
   i:C = BE, O = GlobalSign nv-sa, OU = Root CA, CN = GlobalSign Root CA
   a:PKEY: id-ecPublicKey, 384 (bit); sigalg: RSA-SHA256
   v:NotBefore: Nov 15 03:43:21 2023 GMT; NotAfter: Jan 28 00:00:42 2028 GMT
---
Server certificate
-----BEGIN CERTIFICATE-----
(вміст сертифіката пропущено)
-----END CERTIFICATE-----
subject=CN = itch.io
issuer=C = US, O = Google Trust Services, CN = WE1
---
No client certificate CA names sent
Peer signing digest: SHA256
Peer signature type: ECDSA
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 2780 bytes and written 389 bytes
Verification: OK
---
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Server public key is 256 bit
Secure Renegotiation IS NOT supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
Early data was not sent
Verify return code: 0 (ok)
---
DONE
```

### Аналіз

| Параметр | Значення |
|---|---|
| Сайт | `itch.io` |
| Issuer (хто видав) | Google Trust Services, проміжний CA `WE1` |
| Протокол TLS | TLSv1.3 |
| Cipher Suite | `TLS_AES_256_GCM_SHA384` |
| Обмін ключами | X25519 (ECDHE) |
| Ключ сервера | ECDSA, 256 біт |
| Термін дії | 18.10.2026 – 16.01.2027 |

- Ланцюжок довіри: `itch.io` ← `WE1` ← `GTS Root R4` ← `GlobalSign Root CA`. `Verification: OK` / `Verify return code: 0` означає, що ланцюжок перевірено до кореневого сертифіката, якому довіряє система.
- `TLS_AES_256_GCM_SHA384`: AES з 256-бітним ключем у режимі GCM шифрує дані й одночасно перевіряє їх цілісність, SHA-384 використовується для виведення ключів. У TLS 1.3 обмін ключами задається окремо (тут X25519), тому в назві шифру його немає.
- Сертифікат короткостроковий (~90 днів) - типово для автоматичного випуску та оновлення.
- `-servername itch.io` передає SNI: на одній IP (Cloudflare) багато сайтів, і сервер має знати, чий сертифікат віддати. `</dev/null` закриває з'єднання одразу після рукостискання.

---

## Завдання 4. Аналіз безпеки Cookies

```bash
ddminkov@ddminkov-virtual-machine:~$ curl -sI https://github.com | grep -i set-cookie
set-cookie: _gh_sess=gDDesFfDnA7DjUwILMpUtm2cgomKPef7OiIAiDER2jVtpZknI7%2F29x1gTJtStf3mn18pPTcYkA%2BJkHoQdsi%2F4YNp9Ubvj97ZiU%2BWQcSjHTnryTXAeUQSc22RWOnFiCFhtEWhWQp5O5SqiboK0NVZBISvZLvsaOgFK7qolPLmGhjCYYZ%2FlHmiHro0Od5OCDbsp7avDuaUZdjLaYNwcvZYONZ%2BXQqZr8lfnU4Q6kFUb0tdh9bNFPWsYXNg3dBH%2FfDuRwtNmYY36vPibzzRGV7trw%3D%3D--Sob7rDRDVQVsbuxc--KRO83RVJ1szLG7COeM01UA%3D%3D; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=GH1.1.25959791.1796678364; expires=Tue, 07 Dec 2027 21:19:24 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Tue, 07 Dec 2027 21:19:24 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
```

### Аналіз

| Cookie | Призначення | HttpOnly | Secure | SameSite | Термін |
|---|---|---|---|---|---|
| `_gh_sess` | Сесія | ✓ | ✓ | Lax | До закриття браузера |
| `_octo` | Аналітика / ідентифікатор клієнта | X | ✓ | Lax | 1 рік |
| `logged_in` | Ознака входу (`no`) | ✓ | ✓ | Lax | 1 рік |

- **HttpOnly** захищає від крадіжки cookie через **XSS** (міжсайтовий скриптинг). Якщо зловмисник впровадить на сторінку свій JavaScript, то через `document.cookie` він не прочитає cookie з HttpOnly і не зможе відправити сесію `_gh_sess` на свій сервер та захопити акаунт (session hijacking). Браузер усе одно надсилає таку cookie з запитами, просто скрипти до неї не мають доступу.
- **Secure** - cookie надсилається лише через HTTPS. По незашифрованому HTTP браузер її не передасть, тому її не можна перехопити, прослуховуючи трафік (наприклад, у публічному Wi-Fi чи при атаці «людина посередині»).
- **SameSite=Lax** - cookie не надсилається з міжсайтовими POST-запитами та фоновими запитами з інших сайтів, лише при звичайному переході за посиланням. Це захист від **CSRF**.
- `_octo` не має HttpOnly навмисно: це не сесійна cookie, а ідентифікатор для аналітики, який читає JavaScript на сторінці. Її крадіжка не дає доступу до акаунта.
- `_gh_sess` не має `expires`, тобто це сесійна cookie, яка видаляється після закриття браузера.

---

## Завдання 5. Архітектурне моделювання (Кейс)

### Сценарій А: оновлення графіків цін у браузері в реальному часі

**Вибір: WebSocket.**

- Одне постійне з'єднання, через яке сервер сам надсилає нові ціни, щойно вони змінюються. Не потрібно постійно опитувати сервер (polling), коли більшість відповідей порожні, а кожен запит несе повні HTTP-заголовки.
- Повний дуплекс: клієнт через те саме з'єднання може підписуватися на інші акції чи відписуватися від них.
- Мінімальні накладні витрати на кадр (кілька байт заголовка) - важливо, коли оновлення приходять щосекунди.
- Нативно підтримується всіма браузерами, працює через порт 443 (`wss://`) з TLS.
- Альтернатива - SSE (Server-Sent Events): простіше, але лише в один бік (сервер -> клієнт). gRPC не підходить, бо браузери не підтримують його напряму (потрібен проксі gRPC-Web).

### Сценарій Б: взаємодія внутрішніх мікросервісів (білінг ↔ облік)

**Вибір: gRPC.**

- Працює поверх HTTP/2: одне з'єднання з мультиплексуванням багатьох запитів, без затримок на встановлення нових з'єднань.
- Protocol Buffers - компактний бінарний формат, серіалізується й парситься значно швидше за JSON, менше даних по мережі.
- Строгий контракт у `.proto`-файлі: обидва сервіси генерують код з одного опису, тому помилки типів (наприклад, у сумі транзакції) виявляються ще на етапі компіляції. Для фінансових даних це критично.
- Підтримує потокову передачу (streaming) в обидва боки, дедлайни та скасування запитів.
- Мінус - не читається людиною і не працює напряму з браузера, але для внутрішньої мережі між сервісами це не має значення. REST/JSON тут повільніший через текстовий формат і відсутність строгої схеми.
