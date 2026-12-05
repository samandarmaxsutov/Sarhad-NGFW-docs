==================================================
Hujumlarni aniqlash va oldini olish (IDS/IPS)
==================================================

Sarhad NGFW tarmoqdagi shubhali va zararli faoliyatni aniqlash hamda oldini
olish uchun o'rnatilgan IDS/IPS tizimidan foydalanadi. Tizim **Snort**
dvigateli asosida ishlaydi, shuning uchun maxsus qoidalar Snort sintaksisida
yoziladi. Ushbu bo'limga o'tish uchun chap menyudan
**Security Profiles → IDS / IPS** bo'limini tanlang
(``/intrusion-prevention``).

.. image:: /_static/img/intrusion_prevention.png
   :alt: IDS/IPS sahifasi
   :align: center
   :width: 100%

Asosiy tushunchalar
===================

- **IDS (Intrusion Detection System)** — hujumlarni *aniqlaydi* va
  ogohlantirish (alert) yaratadi, lekin trafikni to'xtatmaydi.
- **IPS (Intrusion Prevention System)** — hujumlarni aniqlash bilan birga
  zararli trafikni *to'xtatadi* (bloklaydi).

Tizim tarmoq paketlarini **qoidalar (rules)** to'plami bilan solishtiradi.
Paket biror hujum imzosiga mos kelsa, tizim ogohlantirish yaratadi yoki
paketni bloklaydi.

Holat paneli
============

Sahifa yuqorisida himoya holati ko'rsatiladi:

- **Protection is on / off** — tekshiruv yoqilgan yoki o'chirilgan.
  **Turn on** tugmasi himoyani yoqadi; yoqilgan holatda **Restart** tugmasi
  dvigatelni qayta ishga tushiradi.
- **Critical / High** — oxirgi davrdagi kritik va yuqori darajali hodisalar
  soni.
- **Events (24h)** — oxirgi 24 soatdagi hodisalar soni.
- **Rules downloaded** — yuklab olingan qoidalar soni.

.. important::

   Tizim qayta yuklangandan so'ng IDS/IPS dvigateli avtomatik ishga
   tushmaydi. Holatni tekshiring va kerak bo'lsa **Turn on** ni bosing.
   Dvigatel to'xtab qolgani haqida :doc:`/system/diagnostics` sahifasi ham
   ogohlantiradi.

Sahifa to'rt tabdan iborat: **Protection**, **Alerts**, **Rules** va
**Advanced**.

Protection tabi
===============

Protected interfaces
--------------------

IDS/IPS qaysi interfeyslar trafigini tekshirishini belgilang: ro'yxatdan
interfeysni tanlab **Add** tugmasini bosing. Interfeysni olib tashlash uchun
uning yorlig'idagi **×** ni bosing.

Protection level
----------------

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Daraja
     - Tavsifi
   * - **Connectivity**
     - Eng kam qoidalar, eng tez. Faqat aniq hujumlarni bloklaydi.
   * - **Balanced**
     - Ko'pchilik tarmoqlar uchun tavsiya etiladi.
   * - **Security**
     - Eng ko'p qoidalar. Ko'proq CPU talab qiladi va ba'zan zararsiz
       trafikni ham shubhali deb belgilashi mumkin.

Alerts tabi
===========

.. image:: /_static/img/ids_alerts.png
   :alt: IDS/IPS ogohlantirishlari
   :align: center
   :width: 100%

Aniqlangan hodisalar jadvali. Filtrlar: **Period** (oxirgi soat, 24 soat yoki
barcha saqlanganlar), **Severity** (Critical, High, Medium), **Source**,
**Destination**, **Protocol** (TCP, UDP, ICMP) va **Search**. Filtrlarni
qo'llash uchun **Go** tugmasini bosing.

.. list-table::
   :header-rows: 1
   :widths: 18 82

   * - Ustun
     - Tavsifi
   * - **Time**
     - Hodisa sodir bo'lgan vaqt.
   * - **Severity**
     - Muhimlik darajasi.
   * - **ID**
     - Ishga tushgan qoida identifikatori (SID).
   * - **Proto**
     - Protokol.
   * - **Source / Destination**
     - Manba (hujum qayerdan) va manzil (nishon) IP va porti.
   * - **Action**
     - Tizim bajargan amal (ogohlantirish yoki bloklash).
   * - **Message**
     - Hodisa tavsifi.

Rules tabi
==========

.. image:: /_static/img/ids_rules.png
   :alt: IDS/IPS qoidalari
   :align: center
   :width: 100%

Rule Sources (qoidalar manbalari)
---------------------------------

- **Community Rules** (Cisco Talos, bepul) — ro'yxatdan o'tish talab
  qilinmaydigan ochiq qoidalar to'plami.
- **Talos LightSPD** (Cisco Talos) — obunachilar uchun kengaytirilgan to'plam.
  **Oinkcode** (bepul ro'yxatdan o'tgan yoki pullik obuna kaliti) talab
  qilinadi.

Har bir manba uchun **Download** tugmasi qoidalarni yuklab oladi; kartada
qoidalar soni va oxirgi yuklab olingan vaqt ko'rsatiladi. **Auto-update**
yoqilsa, qoidalar tanlangan oraliqda (6, 12, 24, 48 soat yoki haftada bir)
avtomatik yangilanadi va keyingi yangilanish vaqti ko'rsatiladi.

Custom rules (maxsus qoidalar)
------------------------------

O'z qoidalaringizni Snort sintaksisida yozishingiz mumkin:

- **Tezkor namunalar** — ``SSH (22) log``, ``DNS (53) log``,
  ``Block TCP port``, ``ICMP log`` tugmalari maydonlarni avtomatik
  to'ldiradi.
- **Konstruktor** — quyidagilarni tanlang va **Append to editor** ni bosing:

  - **Action** — ``Log (alert)``, ``Drop`` yoki ``Reject``.
  - **Protocol** — TCP, UDP, ICMP yoki IP (any).
  - **Source / Destination** — manba va manzil.
  - **Dest port** — manzil porti.
  - **Message** — qoida ishga tushganda yoziladigan izoh.

- **Qo'lda yozish** — qoidalarni to'g'ridan-to'g'ri tahrirlagichga yozish.

So'ng **Save rules** tugmasini bosing. Faol qoidalarni qayta yuklash uchun
**Reload active rules** dan foydalaning.

**Additional rule packs** bo'limida faol qoida paketlari (masalan,
``local.rules``, ``talos-lightspd.rules``) va ulardagi qoidalar soni
ko'rsatiladi.

Advanced tabi
=============

.. image:: /_static/img/ids_advanced.png
   :alt: IDS/IPS kengaytirilgan sozlamalari
   :align: center
   :width: 100%

- **Trusted internal networks (HOME_NET)** — himoyalanadigan ichki tarmoqlar
  (CIDR). Tizim himoyalangan interfeyslar asosida qiymatni taklif qiladi
  (*Detected from attached interfaces*) — uni qabul qilish uchun **Apply**,
  so'ng **Save** ni bosing.
- **Rule Variables** — qoidalarda ishlatiladigan o'zgaruvchilar:

  - *Network variables*: ``DNS_SERVERS``, ``SMTP_SERVERS``, ``HTTP_SERVERS``,
    ``SQL_SERVERS``, ``TELNET_SERVERS``, ``SSH_SERVERS``, ``FTP_SERVERS``,
    ``SIP_SERVERS``.
  - *Port variables*: ``HTTP_PORTS``, ``SHELLCODE_PORTS``, ``ORACLE_PORTS``,
    ``SSH_PORTS``, ``FTP_PORTS``, ``SIP_PORTS``, ``MAIL_PORTS``,
    ``FILE_DATA_PORTS``, ``GTP_PORTS``.

  O'zgarishlarni **Save variables** bilan saqlang; **Reset defaults** —
  standart qiymatlarga qaytarish.

To'g'ri belgilangan HOME_NET va server o'zgaruvchilari noto'g'ri
ogohlantirishlar sonini kamaytiradi.

.. note::

   IPS rejimida (``Drop`` / ``Reject``) noto'g'ri sozlangan qoidalar zararsiz
   trafikni ham bloklashi mumkin. Yangi qoidalarni avval ``Log (alert)``
   rejimida sinab ko'rib, so'ng bloklash rejimiga o'tkazing. Barcha hodisalar
   :doc:`/logs/logs` dagi **IDS/IPS Logs** jurnalida ham ko'rinadi.
