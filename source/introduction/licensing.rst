============================
Litsenziya va faollashtirish
============================

Sarhad NGFW litsenziyalangan mahsulot bo'lib, boshqaruv interfeysidan
foydalanish uchun amaldagi litsenziya talab qilinadi. Litsenziya har bir
qurilmaga alohida bog'lanadi va internetsiz (offline) tekshiriladi.
Litsenziya sahifasi manzili: ``/license``.

.. image:: /_static/img/license.png
   :alt: Litsenziyani faollashtirish sahifasi
   :align: center
   :width: 100%

Qanday ishlaydi
===============

- Har bir qurilma o'zining noyob **Machine ID** (qurilma identifikatori) sini
  hisoblaydi. U asbob-uskuna ma'lumotlaridan (``product_uuid``,
  ``product_serial``, ``machine-id``) kelib chiqadi va
  ``XXXX-XXXX-XXXX-XXXX`` ko'rinishida ko'rsatiladi.
- Litsenziya aynan shu Machine ID ga bog'lab beriladi va boshqa qurilmada
  ishlamaydi.
- Tizim litsenziyani to'liq oflayn tekshiradi — hech qanday litsenziya
  serveriga ulanish shart emas.
- Litsenziya amal qilmagunicha, boshqaruv paneli faqat **faollashtirish
  sahifasini** ko'rsatadi; qolgan barcha bo'limlar yopiq bo'ladi.

Sahifa tarkibi
==============

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Bo'lim
     - Tavsifi
   * - **Product activation**
     - Litsenziya holati (masalan, ``License active.``).
   * - **Machine ID**
     - Qurilma identifikatori va uni nusxalash uchun **Copy** tugmasi.
   * - **Installed license**
     - O'rnatilgan litsenziya ma'lumotlari: **Customer** (mijoz), **Edition**
       (masalan, ``enterprise``), **Features** (yoqilgan funksiyalar —
       ``vpn``, ``ips``, ``ha``, ``tls-intercept``), **Expires** (amal qilish
       muddati) va **License ID**.
   * - **Renew / Replace license**
     - Yangi litsenziya kalitini joylash maydoni va **Activate** tugmasi.

Litsenziyani faollashtirish
===========================

1. Brauzerda boshqaruv manzilini oching — litsenziya o'rnatilmagan bo'lsa,
   avtomatik ravishda ``/license`` sahifasi ochiladi.
2. Sahifada ko'rsatilgan **Machine ID** ni **Copy** tugmasi bilan nusxalang.
3. Bu Machine ID ni mahsulot yetkazib beruvchiga (vendor) yuboring.
4. Yetkazib beruvchi sizning qurilmangiz uchun litsenziya kalitini yaratib
   beradi.
5. Kalitni **Paste your license key** maydoniga joylang va **Activate**
   tugmasini bosing.

Litsenziya to'g'ri bo'lsa, **Continue to dashboard** havolasi orqali boshqaruv
paneliga o'tishingiz mumkin.

Litsenziya muddati va ogohlantirishlar
======================================

- Muddat tugashiga oz qolganda barcha sahifalar pastida ogohlantirish satri
  chiqadi (masalan, *License expires in 3 days … Renew now*). **Renew now**
  havolasi to'g'ridan-to'g'ri ``/license`` sahifasini ochadi.
- Litsenziya holati Dashboard'dagi **License** vidjetida va
  :doc:`/system/diagnostics` sahifasida ham ko'rsatiladi.
- Muddat tugagach, boshqaruv konsoli yangi litsenziya faollashtirilmaguncha
  qulflanadi.

Soat noto'g'ri bo'lsa
=====================

Agar tizim soati qurilma tasdiqlay oladigan vaqtdan oldinga ketib qolgan
bo'lsa, sahifa litsenziya muddati tugamaganini, balki soat noto'g'ri ekanini
ko'rsatadi va **Correct it on Date & Time** havolasini beradi. Vaqtni
:doc:`/system/administration` dagi **Date & time** tabida to'g'rilang.

Litsenziyani o'chirish
======================

**Deactivate license on this appliance** — o'rnatilgan litsenziyani shu
qurilmadan olib tashlash (masalan, uni boshqa kalit bilan almashtirishdan
oldin). Litsenziya o'chirilgach, boshqaruv paneli yangi litsenziya
faollashtirilmaguncha yopiladi.

Litsenziyani uzaytirish
=======================

Yetkazib beruvchidan yangi kalit oling va ``/license`` sahifasidagi
**Renew / Replace license** bo'limiga joylab **Activate** ni bosing. Buni
joriy litsenziya hali amal qilayotgan paytda bajarish tavsiya etiladi.

.. note::

   Anakartni almashtirish yoki operatsion tizimni qayta o'rnatish Machine ID
   ni o'zgartiradi — bu holda mavjud litsenziya ishlamay qoladi va yangi
   Machine ID uchun yangi litsenziya kerak bo'ladi.
