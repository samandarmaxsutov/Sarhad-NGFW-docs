=====================================
Trafik tezligini cheklash (Policer)
=====================================

Traffic Policer interfeys orqali o'tadigan trafik tezligini (o'tkazuvchanlikni)
cheklaydi. Bu kanalni adolatli taqsimlash va ma'lum segmentlar butun kanalni
egallab olmasligi uchun ishlatiladi. Bu bo'limga o'tish uchun chap menyudan
**Firewall Policies → Policer** bo'limini tanlang (``/policer``).

.. image:: /_static/img/policer.png
   :alt: Traffic Policer sahifasi
   :align: center
   :width: 100%

Sahifada mavjud QoS siyosatlari va har biri bo'yicha bugungi (yarim tundan
beri) trafik hajmi ko'rsatiladi. **Refresh** tugmasi ma'lumotlarni yangilaydi.

QoS siyosatini yaratish
=======================

**Create Policy** tugmasini bosing:

.. image:: /_static/img/policer_add.png
   :alt: QoS siyosatini yaratish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Maydon
     - Tavsifi
   * - **Policy Name**
     - Siyosat nomi: harflar, raqamlar, bo'sh joy va ``- _ .`` belgilari,
       56 belgigacha. **Keyinchalik o'zgartirib bo'lmaydi.**
   * - **Committed Rate (CIR)**
     - Kafolatlangan tezlik — Kbit/s, Mbit/s yoki Gbit/s da. Bu tezlikdan
       oshgan trafik tashlab yuboriladi.
   * - **Committed Burst (CB)**
     - Cheklov qo'llanishidan oldin bir vaqtda qabul qilinadigan trafik
       hajmi (KB yoki MB).

**Create** tugmasini bosing.

Siyosatni interfeysga qo'llash
==============================

Yaratilgan siyosatni interfeysga biriktirish uchun siyosat kartasidagi
qo'llash tugmasini bosing — **Apply Policy to Interface** oynasi ochiladi:

- **Policy** — qo'llaniladigan siyosat.
- **Direction** — yo'nalish:

  - **IN (Input)** — interfeysga *kiruvchi* trafikni cheklaydi.
  - **OUT (Output)** — interfeysdan *chiquvchi* trafikni cheklaydi.

- **Interface** — siyosat qo'llaniladigan interfeys.

**Apply** tugmasini bosing.

- Har bir interfeysda har bir yo'nalish uchun **bitta** siyosat bo'ladi.
  Siyosati bor interfeyslar ro'yxatda o'sha siyosat bilan ko'rsatiladi.
- Bitta siyosat bir nechta joyga qo'llansa, har biri **alohida, mustaqil**
  limit oladi — umumiy (bo'lingan) limit emas.

Misol
=====

Mehmonlar tarmog'i (``GUEST`` VLAN) uchun 20 Mbit/s cheklov:

- **Policy Name:** ``guest-20m``
- **Committed Rate:** ``20`` Mbit/s
- **Committed Burst:** ``2`` MB
- Interfeys: ``GUEST``, yo'nalish: **OUT** (mehmonlarga ketayotgan
  yuklab olish trafigi)

.. note::

   Bu mexanizm trafikni cheklaydi (policing), lekin uni navbatga qo'yib
   kechiktirmaydi (shaping emas). Chegaradan oshgan paketlar darhol tashlab
   yuboriladi. Juda kichik **Committed Burst** qiymati TCP ulanishlarida
   tezlikning keskin pasayishiga olib kelishi mumkin.
