==========================================
Remote Access VPN (Masofaviy kirish)
==========================================

Remote Access (RA) VPN alohida foydalanuvchilarga o'z qurilmasidan (noutbuk,
telefon) korporativ tarmoqqa xavfsiz ulanish imkonini beradi. Ulanish
**IKEv2** protokoli va **EAP** (foydalanuvchi nomi/parol) autentifikatsiyasi
asosida ishlaydi. Bu bo'limga o'tish uchun chap menyudan
**VPN → Remote Access** bo'limini tanlang (``/vpn/ra``).

.. image:: /_static/img/vpn_ra.png
   :alt: Remote Access VPN sahifasi
   :align: center
   :width: 100%

Sahifa yuqorisida VPN tinglaydigan **WAN** interfeysi tanlanadi (standart:
``Auto (first WAN)``) va holat ko'rsatiladi (masalan,
*Listening on vmxnet3-0/2/3/0 (192.168.255.241/24)*).

Sahifa uch tabdan iborat: **Gateways**, **Users** va **Groups**.

1. Gateway yaratish
===================

Gateway — foydalanuvchilar ulanadigan kirish nuqtasi. **Gateways** jadvalida
nom, server sertifikati, manzillar hovuzi (**Pool**), DNS, rejim (**Mode**),
holat va **Enabled** ustunlari ko'rsatiladi.

**New Gateway** tugmasini bosing:

.. image:: /_static/img/ra_gw_add.png
   :alt: Yangi RA gateway yaratish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Maydon
     - Tavsifi
   * - **Name** \*
     - Gateway nomi (masalan, ``ra-main``).
   * - **Route mode**
     - **Split-tunnel** — faqat ichki tarmoqlarga trafik VPN orqali ketadi.
       **Full-tunnel** — mijozning butun trafigi VPN orqali o'tadi.
   * - **Enabled**
     - Gateway'ni yoqish.
   * - **Public address**
     - Mijozlar ulanadigan domen yoki IP (masalan, ``vpn.example.uz``).
       Yuklab olinadigan mijoz paketlariga yoziladi.
   * - **Listen interface**
     - IKE tinglovchi WAN interfeysi. ``Any WAN (recommended)`` — barcha WAN.
   * - **Server certificate** \*
     - PKI'dagi server sertifikati. Imzolagan CA va IKE ID avtomatik
       biriktiriladi. Qarang: :doc:`/vpn/authorities`.
   * - **Virtual-IP pool** \*
     - Ulangan mijozlarga beriladigan manzillar diapazoni (CIDR, masalan
       ``10.10.111.0/24``).
   * - **DNS servers**
     - Mijozlarga beriladigan DNS (vergul bilan). **Cloudflare**, **Google**,
       **Quad9** tezkor tugmalari mavjud.
   * - **Reachable LAN/DMZ interfaces**
     - Mijozlar kira oladigan ichki interfeyslar. Ularning tarmoqlari
       split-tunnel marshrutlari sifatida avtomatik yuboriladi (full-tunnel
       rejimida e'tiborga olinmaydi).
   * - **Crypto profile**
     - ``Recommended (use VPN Settings defaults)`` — global sozlamalar
       (deyarli barcha holatlar uchun mos) yoki boshqa profil/Custom.

**Show advanced** qo'shimcha parametrlarni ochadi. **Create** tugmasini
bosing.

2. Guruhlar (Groups)
====================

.. image:: /_static/img/ra_groups.png
   :alt: RA guruhlari
   :align: center
   :width: 100%

Guruhlar ruxsat etilgan tarmoqlar va protokollarni birlashtiradi — ularni
ko'p foydalanuvchilarga bir vaqtda qo'llash mumkin. Jadval ustunlari:
**Name**, **Members**, **Subnets**, **Protocols**, **Mode**.

**New Group** tugmasini bosing:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Maydon
     - Tavsifi
   * - **Name** \*
     - Guruh nomi (masalan, ``developers``).
   * - **Route mode**
     - Split-tunnel yoki full-tunnel.
   * - **Allowed subnets**
     - Guruh a'zolari kira oladigan ichki tarmoqlar (har qatorda bitta CIDR).
       Bo'sh — gateway sozlamasi meros qilinadi.
   * - **Allowed protocols**
     - Ruxsat etilgan protokol/portlar (masalan, ``tcp/443``, ``udp/53``,
       ``icmp``, ``any``).
   * - **Idle timeout (s)**
     - Faolsizlikdan so'ng sessiyani uzish vaqti (``0`` — cheksiz).
   * - **Max concurrent**
     - Bir a'zo uchun bir vaqtdagi maksimal sessiyalar soni (``0`` —
       cheksiz).
   * - **ACL ID**
     - Guruh trafigiga qo'llaniladigan ACL (ixtiyoriy).

3. Foydalanuvchilar (Users)
===========================

.. image:: /_static/img/ra_users.png
   :alt: RA foydalanuvchilari
   :align: center
   :width: 100%

Jadvalda **Username**, **Group**, **Gateway**, **Expires** (amal qilish
muddati) va **Status** ko'rsatiladi; ro'yxatni guruh bo'yicha filtrlash
mumkin. **New User** tugmasini bosing:

.. image:: /_static/img/ra_user_add.png
   :alt: Yangi RA foydalanuvchisi
   :align: center
   :width: 100%

- **Username** \* — kirish nomi (yaratilgandan keyin o'zgartirib bo'lmaydi).
- **Password** \* — kamida 8 belgi; **Generate** tugmasi kuchli tasodifiy
  parol yaratadi.
- **Group** — guruh (``No group`` — gateway standartlari qo'llaniladi).
- **Gateway** — foydalanuvchini aniq gateway'ga biriktirish (to'g'ri mijoz
  paketi yaratilishi uchun). ``Any`` — birinchi yoqilgan gateway.
- **Advanced (overrides)** — faqat shu foydalanuvchi uchun:

  - **Static virtual IP** — har doim bir xil virtual IP berish;
  - **Expires at** — hisobning amal qilish muddati;
  - **Allowed subnets override** / **Allowed protocols override** — guruh
    yoki gateway sozlamasi o'rniga alohida ruxsatlar.

**Create** tugmasini bosing.

Mijoz konfiguratsiyasini tarqatish
==================================

Foydalanuvchi qatoridagi **yuklab olish** tugmasi orqali uning qurilmasi uchun
tayyor konfiguratsiya paketini olasiz:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Platforma
     - Fayl
   * - **iOS / macOS**
     - ``.mobileconfig`` — avtomatik o'rnatiladigan profil.
   * - **Windows**
     - ``.zip`` — sozlash skripti va mijoz sertifikati.
   * - **Linux**
     - ``.zip`` — ``swanctl.conf`` parchasi va sertifikat.
   * - **Android**
     - ``.sswan`` — strongSwan ilovasi uchun profil.

Faylni foydalanuvchiga **xavfsiz** yo'l bilan yetkazing.

Boshqa amallar
==============

Foydalanuvchi qatorida tahrirlash, parolni yangilash (**Rotate password**
oynasida yangi parol kiritib **Rotate** ni bosing),
yoqish/o'chirish va o'chirish amallari mavjud. Faol sessiyalarni
:doc:`/vpn/overview` sahifasida kuzatish va kerak bo'lsa uzish mumkin.

.. note::

   VPN mijozlari trafigi ham firewall qoidalariga bo'ysunadi. Masalan,
   VPN hovuzi (``10.10.111.0/24``) uchun ma'lum manzillarga kirishni
   :doc:`/policies/acl` da cheklash mumkin. Foydalanuvchi parolini
   yangilasangiz yoki hisobini o'chirsangiz, uning faol sessiyasini ham
   uzing.
