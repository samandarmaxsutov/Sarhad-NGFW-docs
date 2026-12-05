==========================
Diagnostika (Diagnostics)
==========================

Diagnostika sahifasi tarmoq muammolarini tekshirish uchun vositalar va
tizimning barcha qismlari holatini bitta joyda ko'rsatadi. Bu bo'limga o'tish
uchun chap menyudan **System → Diagnostics** bo'limini tanlang
(``/diagnostics``).

Sahifa ikki tabdan iborat: **Network tests** va **Health** (yonidagi raqam —
e'tibor talab qiladigan muammolar soni).

Network tests (tarmoq testlari)
===============================

.. image:: /_static/img/diagnostics.png
   :alt: Tarmoq testlari
   :align: center
   :width: 100%

Testlar firewall'ning o'z tarmoq ulanishlari orqali — xuddi foydalanuvchilar
trafigi kabi — bajariladi.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Test
     - Vazifasi
   * - **Ping**
     - *Can the firewall reach it?* — manzil yoki nomga yetib borishni
       tekshirish (masalan, ``8.8.8.8``, ``google.com``).
   * - **Port check**
     - *Is the service open?* — manzildagi port ochiqligini tekshirish.
       Tezkor tugmalar: ``443`` (web), ``25`` (mail), ``3389`` (remote
       desktop), ``53`` (DNS).
   * - **Traceroute**
     - *Where does the path stop?* — paket yo'li qayerda to'xtashini
       aniqlash.
   * - **DNS lookup**
     - *Does the name work?* — domen nomi to'g'ri hal qilinishini tekshirish.

Manzil yoki nomni kiriting va **Test** tugmasini bosing.

Health (tizim holati)
=====================

.. image:: /_static/img/diag_health.png
   :alt: Tizim holati
   :align: center
   :width: 100%

Bu tab tizimni avtomatik tekshiradi va topilgan muammolarni tushunarli tilda
ko'rsatadi (masalan, *3 things need your attention*).

Here is what we found
---------------------

Har bir muammo kartasida:

- bo'lim nomi (masalan, *Intrusion prevention*, *TLS inspection*, *VPN*,
  *System*);
- muammo sarlavhasi va izohi (masalan, *IDPS engine is not running*,
  *Tunnel "…": the other side does not respond*, *The license expires in
  3 days*);
- uni tuzatish bo'yicha tavsiya;
- **Fix it** — tegishli sahifani ochadi;
- **Ignore 24h** / **Ignore** — ogohlantirishni 24 soatga yoki butunlay
  yashirish.

Every part of the firewall
--------------------------

Tizim qismlari bo'yicha holat: *Intrusion prevention*, *TLS inspection*,
*VPN*, *System*, *Packet engine*, *Interfaces*, *Firewall & NAT*, *DHCP*,
*DNS* — har biri uchun ``Working`` yoki muammolar soni.

What happened recently
----------------------

So'nggi hodisalar ro'yxati; **Full log** havolasi to'liq tizim jurnalini
ochadi (qarang: :doc:`/logs/logs`).

Qo'shimcha amallar
------------------

- **Check again** — tekshiruvni qayta o'tkazish.
- **Download support file** — texnik yordam uchun diagnostika paketini
  yuklab olish. Muammoni hal qila olmasangiz, bu faylni yetkazib beruvchining
  texnik yordam xizmatiga yuboring.

.. tip::

   Har qanday o'zgarishdan keyin (masalan, IDS/IPS yoki TLS tekshiruvini
   yoqqach, VPN tunnel yaratgach) **Health** tabini ochib tizim to'g'ri
   ishlayotganiga ishonch hosil qiling.
