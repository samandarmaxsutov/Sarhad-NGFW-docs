===================
Jurnallar (Logs)
===================

Sarhad NGFW tizimda sodir bo'layotgan barcha muhim hodisalarni batafsil yozib
boradi. Jurnallar tizim faoliyatini kuzatish, muammolarni aniqlash va
xavfsizlik tekshiruvlari uchun zarur. Jurnallar chap menyudagi **Logs**
guruhida joylashgan va turlarga ajratilgan (``/logs?type=…``).

Umumiy vositalar
================

Barcha jurnal turlarida bir xil boshqaruv elementlari mavjud:

- **Vaqt oralig'i** — ``Last 15 minutes``, ``Last hour``, ``Last 24 hours``,
  ``Last 7 days``, ``Last 30 days`` yoki ``Custom range…`` (ixtiyoriy
  oraliq).
- **Add filter** — ustunlar bo'yicha filtr qo'shish (masalan, manba IP,
  natija yoki foydalanuvchi). **Clear** — filtrlarni tozalash.
- **Date/Time** ustuni sarlavhasini bosib tartibni o'zgartirish.
- **Load** — yuklanadigan yozuvlar soni (``500``, ``1000``, ``5000``) va
  sahifadagi qatorlar soni (``25`` – ``200``).
- **Clear log** — joriy jurnalni tozalash.
- **Yozuv tafsilotlari** — qatorni bosing: **Log details** oynasida yozuvning
  barcha maydonlari ko'rsatiladi.
- **Yuklab olish** — tanlangan vaqt oralig'idagi *barcha* mos yozuvlarni
  (faqat ekrandagilarni emas) faylga yuklab olish. Formatlar:
  ``Spreadsheet (.csv)``, ``JSON lines (.jsonl)`` yoki ``Log file (.log)``.
  ``Custom range…`` tanlanganda **From** / **To** sanalari kiritiladi.

Agar tanlangan oraliqda juda ko'p yozuv bo'lsa, eng yangi 1000 tasi
ko'rsatiladi va tizim oraliqni toraytirish, filtr qo'shish yoki barchasini
yuklab olishni taklif qiladi.

Traffic Logs
============

Firewall ruxsat bergan yoki bloklagan ulanishlar va bajarilgan NAT
almashtirishlari.

.. image:: /_static/img/logs_type_traffic.png
   :alt: Trafik jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **Source interface**, **Source**, **Destination
interface**, **Destination**, **Service**, **Result** (``Allow``, ``Deny``,
``NAT → …`` va uzatilgan baytlar) va **Policy** (qaysi qoida qaror qilgani,
masalan ``Implicit deny`` yoki ``Zone WAN default``).

Qoida jurnalga yozilishi uchun unda **Log matched traffic** yoqilgan bo'lishi
kerak (qarang: :doc:`/policies/acl`).

URL Logs
========

Trafik tekshiruvi (:doc:`/security/tls-interception`) ko'rgan veb-so'rovlar.

.. image:: /_static/img/logs_type_url.png
   :alt: URL jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **Source interface**, **Source**, **Method**
(GET/POST), **Host**, **URL**, **HTTP status**, **Result**.

DNS Logs
========

Mijozlar so'ragan domen nomlari va DNS filtrlash bloklagan so'rovlar.

.. image:: /_static/img/logs_type_dns.png
   :alt: DNS jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **Source** (mijoz IP va xost nomi), **Query**
(so'ralgan nom), **Answer** (javob), **Result** (``Allow`` / ``Block``).
Nima yozilishi :doc:`/security/dns-filter` sahifasidagi **Query logging**
bo'limida belgilanadi.

VPN Logs
========

VPN'ga kirishlar, tunnellarning ochilishi va yopilishi hamda VPN
sozlamalaridagi o'zgarishlar.

.. image:: /_static/img/logs_type_vpn.png
   :alt: VPN jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **User**, **Remote address**, **Assigned address**,
**Tunnel**, **Action** (masalan, ``Tunnel down``), **Status**.

IDS/IPS Logs
============

Hujumlarni aniqlash tizimi (:doc:`/security/ids`) aniqlagan yoki to'xtatgan
hujumlar va shubhali trafik.

.. image:: /_static/img/logs_type_idps.png
   :alt: IDS/IPS jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **Level**, **Attack**, **Source**, **Destination**,
**Service**, **Result**.

System Logs
===========

Firewall o'zi bajargan amallar, konfiguratsiya o'zgarishlari va boshqaruv
konsoliga kirishlar (audit jurnali).

.. image:: /_static/img/logs_type_system.png
   :alt: Tizim jurnali
   :align: center
   :width: 100%

Ustunlar: **Date/Time**, **Event** (masalan, ``Administrator sign-in``,
``Sign-in failed``, ``Configuration changed``, ``System event``), **Level**
(``Information``, ``Notice``, ``Warning``, ``Error``), **User**, **Source**,
**Message**, **Status**.

.. tip::

   ``Sign-in failed`` yozuvlarini muntazam tekshirib turing — bir manbadan
   ko'p sonli muvaffaqiyatsiz urinishlar parolni topishga (brute-force)
   urinish belgisi bo'lishi mumkin.

Log settings (jurnal sozlamalari)
=================================

**Logs → Log settings** (``/logs/settings``) sahifasida jurnallarni saqlash
siyosati sozlanadi.

.. image:: /_static/img/logs_settings_full.png
   :alt: Jurnal sozlamalari
   :align: center
   :width: 100%

Har bir jurnal har kuni aylantiriladi (rotate) va bir kundan so'ng
siqiladi. Har bir tur o'z muddati davomida saqlanadi; disk to'lsa, barcha
turlarning eng eski yozuvlari birinchi o'chiriladi.

Log disk
--------

Jurnal diski bandligi (masalan, *33% used · 3.9 GB of 11 GB · logs 22 MB*)
va chegaralar: *Compress everything at 70%*, *Delete oldest logs at 85%*.
**Run cleanup now** — tozalashni darhol ishga tushirish.

Log types (saqlash muddatlari)
------------------------------

Har bir jurnal turi uchun **Keep for** (necha kun saqlash), diskdagi hajmi
va eng eski saqlangan sana ko'rsatiladi:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tur
     - Mazmuni
   * - **Traffic**
     - Ruxsat berilgan va bloklangan ulanishlar.
   * - **NAT**
     - Manzil almashtirishlari (eng katta hajmli jurnal).
   * - **DNS**
     - Kim qaysi nomni so'ragani.
   * - **Web**
     - Trafik tekshiruvi ko'rgan so'rovlar.
   * - **Intrusion prevention**
     - Hujum imzolariga mosliklar.
   * - **Events**
     - Konfiguratsiya, kirish, tizim va VPN hodisalari (audit jurnali).
   * - **Charts history**
     - Dashboard va hisobot grafiklari tarixi (uch darajadagi aniqlikda).

Disk protection
---------------

- **Maximum disk for IDS/IPS (GiB)** — hujum ostida IDS/IPS ogohlantirishlari
  tez o'sishi mumkin. Bu hajmdan oshganda eng eski kunlar o'chiriladi.
  ``0`` — cheklovsiz.
- **Emergency cleanup at (%)** — disk shu foizdan oshganda barcha turlarning
  eng eski yozuvlari disk 5% pastga tushguncha o'chiriladi; 15% pastroqda
  barcha jurnallar oldindan siqiladi.

**Save** — saqlash; **Restore defaults** — standart qiymatlar.

Firewall log scope
------------------

Har bir firewall qoidasi o'zi jurnalga yozilish-yozilmasligini belgilaydi.
Quyidagi ikki kalit hech bir qoida qamramaydigan trafikka tegishli:

- **Log traffic no rule matched** — har bir ro'yxat oxiridagi
  *implicit deny* ga tushgan trafikni yozish.
- **Log every blocked packet** — barcha tashlangan paketlarni yozish (deny
  qoidalari o'z sozlamasidan qat'i nazar va implicit deny ham).

**Save** tugmasini bosing — sozlama darhol kuchga kiradi.

Bog'liq bo'limlar
=================

- Tizim holati va so'nggi hodisalar: :doc:`/system/diagnostics`
- Oqim eksporti (IPFIX): :doc:`/policies/flow`
- Xavfsizlik ogohlantirishlari: :doc:`/security/ids`
