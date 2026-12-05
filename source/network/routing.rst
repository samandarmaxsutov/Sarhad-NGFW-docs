==========================
Marshrutlash (Routes)
==========================

Marshrutlash jadvali trafik qaysi tarmoqqa qaysi yo'l (keyingi tugun —
next hop) va qaysi interfeys orqali yuborilishini belgilaydi. Bu bo'limga
o'tish uchun chap menyudan **Network → Routes** bo'limini tanlang
(``/routes``).

.. image:: /_static/img/routes.png
   :alt: Marshrutlash jadvali
   :align: center
   :width: 100%

Marshrutlash jadvali
====================

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Ustun
     - Tavsifi
   * - **Type**
     - Marshrut turi: ``Static`` (qo'lda qo'shilgan), ``DHCP`` (WAN
       interfeysi DHCP orqali olgan standart marshrut), ``Connected``
       (interfeysga to'g'ridan-to'g'ri ulangan tarmoq).
   * - **Destination**
     - Manzil tarmog'i (CIDR). ``0.0.0.0/0`` — standart marshrut
       (default gateway).
   * - **Next hop**
     - Keyingi tugun manzili. ``Directly attached`` — tarmoq interfeysga
       bevosita ulangan.
   * - **Interface**
     - Trafik chiqadigan interfeys.
   * - **Priority**
     - Ustuvorlik: kichik raqam birinchi ishlatiladi.
   * - **Weight**
     - Bir xil ustuvorlikdagi bir nechta next hop o'rtasida trafik ulushi.
   * - **Actions**
     - Statik marshrutni tahrirlash yoki o'chirish.

**Show system entries** belgisi tizimning ichki (xizmat) marshrutlarini ham
ko'rsatadi.

Marshrut qo'shish
=================

**Add route** tugmasini bosing va maydonlarni to'ldiring:

.. image:: /_static/img/route_add.png
   :alt: Marshrut qo'shish oynasi
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Destination prefix**
     - Manzil tarmog'i (masalan, ``10.20.0.0/16``). Standart marshrut uchun
       ``0.0.0.0/0``.
   * - **Next hop**
     - Keyingi tugun (shlyuz) IP manzili (masalan, ``192.168.255.1``).
       Trafik to'g'ridan-to'g'ri interfeysdan chiqishi kerak bo'lsa, bo'sh
       qoldiring.
   * - **Interface**
     - Trafik chiqadigan interfeys.
   * - **Priority**
     - Kichik raqam birinchi ishlatiladi; kattaroq raqam — zaxira yo'l.
   * - **Weight**
     - Bir xil ustuvorlikdagi next hop'lar o'rtasidagi trafik ulushi.

**Save** tugmasini bosing.

Yuklamani taqsimlash va zaxira yo'l
===================================

- Bitta manzilga bir xil **Priority** bilan bir nechta next hop qo'shilsa,
  trafik ular o'rtasida **Weight** nisbatida taqsimlanadi (ECMP).
- Turli **Priority** bilan qo'shilsa, kichik raqamli yo'l asosiy, kattasi
  zaxira bo'ladi.

Misol: ikkinchi provayder orqali zaxira chiqish
-----------------------------------------------

- Asosiy: **Destination** ``0.0.0.0/0``, **Next hop** ``192.168.255.1``,
  **Interface** ``WAN``, **Priority** ``0``.
- Zaxira: **Destination** ``0.0.0.0/0``, **Next hop** ``172.16.0.1``,
  **Interface** ``WAN2``, **Priority** ``10``.

.. tip::

   Ma'lum manbalarning trafigini boshqa yo'ldan yuborish kerak bo'lsa
   (siyosatga asoslangan marshrutlash), :doc:`/policies/abf` dan
   foydalaning. Butun zonaning internet trafigini bitta WAN'ga biriktirish
   uchun interfeysning **Preferred WAN egress** sozlamasi mavjud
   (qarang: :doc:`/network/interface`).
