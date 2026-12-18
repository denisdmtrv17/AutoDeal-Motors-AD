# DNS и поща: работен лист

Ученик: Денис Димитров 12г

Фирма от курсовата работа: AutoDeal Motors AD

Домейн за част 2: предстои: чака се домейн (в urok-10/vhod/ още няма domein.txt и internet-nl.png)

Всяко твърдение в този лист има доказателство: ред от заглавията (pismo-A.txt, pismo-B.txt) или изход от команда (domein-izhodi.txt). Твърдение без доказателство не се брои.

## Част 1. Истинско ли е това писмо?

Заглавията (без тялото) са в pismo-A.txt и pismo-B.txt.

### 1.1 Обобщението на Gmail

| | Писмо A | Писмо B |
|---|---|---|
| Тема | Upcoming changes to Google Play purchase verification | Step Into the World of Physical AI |
| From: (име и адрес) | Google Play <googleplay-noreply@google.com> | Ultra Librarian <ultra@ultralibrarian.com> |
| SPF (от обобщението) | PASS with IP 209.85.220.69 | PASS with IP 108.179.149.65 |
| DKIM (от обобщението) | 'PASS' with domain google.com | 'PASS' with domain ultralibrarian.com (обобщението показва само изравнения подпис; вторият, от 45617798m.ema-eda.com, се вижда в Authentication-Results, виж 1.3) |
| DMARC (от обобщението) | 'PASS' | 'PASS' |

Доказателство: Тема в pismo-A.txt ред 25 и pismo-B.txt ред 22. From: в pismo-A.txt ред 26 и pismo-B.txt ред 18. SPF, DKIM и DMARC в Authentication-Results: pismo-A.txt ред 10 и pismo-B.txt ред 10. IP-тата са в Received-SPF: pismo-A.txt ред 9 и pismo-B.txt ред 9. Обобщението в Gmail („Show original“) за двете писма е потвърдено от ученика на 2026-12-18 и съвпада с Authentication-Results (pismo-A.txt ред 10, pismo-B.txt ред 10); за двете Gmail показва и „Delivered after 0 seconds“, което съвпада с 1.2.

### 1.2 Веригата Received

Чете се отдолу нагоре. Вярвате само на редовете, добавени от сървърите на Google.

| | Писмо A | Писмо B |
|---|---|---|
| Изпращащ сървър (името и IP в квадратните скоби от реда „from ... by mx.google.com“) | mail-sor-f69.google.com, 209.85.220.69 | 4f2oq7.45617798m.ema-eda.com, 108.179.149.65 |
| Колко Received реда има общо | 2 (ред 8: от mail-sor-f69.google.com до mx.google.com; ред 2: вътрешен ред на Google до кутията). Отделно: 2 реда X-Received: (редове 3 и 15), не се броят. | 3 (ред 11: „by 172.16.110.118“, вътрешен адрес, написан от подателя, на него не вярваме; ред 8: до mx.google.com; ред 2: вътрешен ред на Google). Отделно: 1 ред X-Received: (ред 3), не се брои. |
| Време между първия и последния ред | 0 секунди: първият (ред 8) и последният (ред 2) са 03:13:40 -0800, тоест 11:13:40 UTC | 0 секунди: първият (ред 11) е 13:18:16 GMT, последният (ред 2) е 05:18:16 -0800, тоест 13:18:16 UTC |

Доказателство: pismo-A.txt редове 2, 3, 8 и 15; pismo-B.txt редове 2, 3, 8 и 11.

### 1.3 Authentication-Results, ред по ред

| | Писмо A | Писмо B |
|---|---|---|
| spf= и за кой домейн (smtp.mailfrom=) | spf=pass за scoutcamp.bounces.google.com | spf=pass за 45617798m.ema-eda.com |
| dkim= и за кой домейн (header.i= или header.d=) | dkim=pass, header.i=@google.com (header.s=20260707) | два подписа: dkim=pass, header.i=@45617798m.ema-eda.com (header.s=hs1) и dkim=pass, header.i=@ultralibrarian.com (header.s=hs2-45617798) |
| dmarc=, политиката p= и header.from= | dmarc=pass, p=REJECT (sp=REJECT), header.from=google.com | dmarc=pass, p=NONE (sp=NONE), header.from=ultralibrarian.com |
| Изравнен ли е SPF с домейна в From: (да/не, защо) | да, защото пликът scoutcamp.bounces.google.com е поддомейн на google.com, а From: е google.com | не, защото пликът е 45617798m.ema-eda.com, а From: е ultralibrarian.com: два различни домейна |
| Изравнен ли е DKIM с домейна в From: (да/не, защо) | да, защото подписът е от google.com, а From: е google.com: същият домейн | да, защото вторият подпис е от ultralibrarian.com, а From: е ultralibrarian.com: същият домейн. Първият подпис (45617798m.ema-eda.com) не е изравнен. DMARC минава заради втория. |

Доказателство: pismo-A.txt ред 10 (Authentication-Results); pismo-B.txt ред 10 (Authentication-Results).

### 1.4 От подписа до ключа в DNS

| | Писмо A | Писмо B |
|---|---|---|
| d= и s= от DKIM-Signature | d=google.com; s=20260707 | (1) d=45617798m.ema-eda.com; s=hs1 (2) d=ultralibrarian.com; s=hs2-45617798 |
| Командата, която пуснахте | Resolve-DnsName 20260707._domainkey.google.com -Type TXT | (1) Resolve-DnsName hs1._domainkey.45617798m.ema-eda.com -Type TXT (2) Resolve-DnsName hs2-45617798._domainkey.ultralibrarian.com -Type TXT |
| Има ли ключ (p=...)? | да: „v=DKIM1; k=rsa; p=MIIBIjANBgkqh...“ | да и за двата. Записите са CNAME към HubSpot, там има „k=rsa;t=s;p=MIIBIjANBgkqh...“: (1) 45617798m-ema--eda-com.hs01a.dkim.hubspotemail.net (2) ultralibrarian-com.hs16b.dkim.hubspotemail.net |

Доказателство: d= и s= в pismo-A.txt ред 11 и pismo-B.txt редове 12 и 13. Командите и изходите са в domein-izhodi.txt: редове 7–8 (писмо A), редове 19–21 и 23–25 (писмо B).

И двете писма имат DKIM-Signature, затова „няма подпис“ не важи.

### 1.5 Подателят

| | Писмо A | Писмо B |
|---|---|---|
| SPF записът на домейна от плика (изход) | scoutcamp.bounces.google.com: „v=spf1 redirect=_spf.google.com“. Пренасочва към _spf.google.com, където има „ip4:209.85.128.0/17“ (в тази мрежа е 209.85.220.69) и окончание ~all | 45617798m.ema-eda.com: „v=spf1 include:45617798.spf01.hubspotemail.net -all“, окончание -all |
| DMARC записът на домейна в From: (изход) | _dmarc.google.com: „v=DMARC1; p=reject; rua=mailto:mailauth-reports@google.com“, тоест p=reject | _dmarc.ultralibrarian.com: „v=DMARC1;p=none;sp=none;rua=...“, тоест p=none |
| Дата на регистрация на домейна (whois) | google.com: 1997-09-15T04:00:00Z (RDAP) | ultralibrarian.com: 2016-08-07T19:11:34Z (RDAP) |
| Прилича ли на позната марка? На коя и по какво се различава? | Това е самата марка Google: домейнът е точно google.com, без сменени или добавени букви. Reply-To е същият адрес (ред 17). Не е двойник. | Името „Ultra Librarian“ съвпада точно с домейна ultralibrarian.com, без сменени букви. Не е двойник. Разликата е, че пликът е от друг домейн (45617798m.ema-eda.com): писмото е пратено през HubSpot (abuse@hubspot.com ред 27, list-id.hubspot.com ред 29, Feedback-ID ...HubSpot ред 30). Чий е ema-eda.com: не е установено (не съм търсил RDAP за него). |

Доказателство: domein-izhodi.txt редове 10–11 и 13–14 (SPF A), 27–28 (SPF B), 16–17 (DMARC A), 30–31 (DMARC B), 35 и 144–145 (RDAP google.com), 232 и 336–337 (RDAP ultralibrarian.com); pismo-A.txt ред 17; pismo-B.txt редове 27, 29 и 30.

### 1.6 Присъдата

Писмо A: Писмото е истинско от Google, защото е пратено от сървър на Google (209.85.220.69), SPF и DKIM минават и са изравнени с google.com, а google.com е самият домейн на марката, регистриран през 1997 г., с политика p=reject.

Писмо B: Писмото е технически истинско рекламно писмо от ultralibrarian.com, въпреки че е в Спам, защото подписът DKIM от ultralibrarian.com минава и е изравнен с From:, а домейнът е регистриран през 2016 г. и не е двойник; трите PASS доказват домейна, не доверието, а защо Gmail го е сложил в Спам, от заглавията не е установено (те показват само масово писмо: Precedence: bulk, pismo-B.txt ред 26).

## Част 2. Може ли някой да прати писмо от името на домейна на фирмата (предстои: чака се домейн)?

Изходите от командите са в domein-izhodi.txt, резултатът от internet.nl е в internet-nl.png.

### 2.1 Записите

| # | Какво | Резултат (запис или „няма“) | Оценка |
|---|---|---|---|
| 1 | MX: пощенските сървъри | предстои: чака се домейн | предстои |
| 2 | SPF: записът и окончанието му (-all, ~all, ?all, +all) | предстои: чака се домейн | предстои |
| 3 | DMARC: политиката p= и има ли rua= | предстои: чака се домейн | предстои |
| 4 | DNSSEC: има ли DS запис | предстои: чака се домейн | предстои |
| 5 | MTA-STS: има ли _mta-sts и файла с политиката | предстои: чака се домейн | предстои |
| 6 | DANE: има ли TLSA за MX (от internet.nl или dig) | предстои: чака се домейн | предстои |
| 7 | internet.nl: резултатът за поща в проценти | предстои: чака се домейн | предстои |

Доказателство: domein-izhodi.txt, раздел „Част 2“ (последните редове): предстои: чака се домейн.

Снимка internet-nl.png: предстои: чака се домейн (файлът още не е даден).

### 2.2 Присъдата

Подправено писмо с From: от домейна на фирмата: предстои: чака се домейн, защото без домейн не може да се види политиката p=.

Какво остава дори при най-добрата политика (двойници, подправено име): домейни двойници с разменени или добавени букви и подправено име на подателя от безплатна поща. DMARC пази само точния домейн, не името и не приликата.

### 2.3 Препоръката към управителя

предстои: чака се домейн.

## Задача по желание: двойниците на домейна

dnstwist --registered --mxcheck (домейн: предстои)

Не е изпълнена.

| Колко двойника са регистрирани | Колко имат MX | Най-новият (име и дата) |
|---|---|---|
| не е изпълнена | не е изпълнена | не е изпълнена |
