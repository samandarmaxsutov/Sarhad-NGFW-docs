===============================================================
Tarmoq interfeyslarini sozlash va boshqarish
===============================================================

Bu bo'limda Sarhad NGFW tizimida tarmoq interfeyslarini ko'rish, sozlash
va boshqarish bo'yicha qo'llanma keltirilgan. Interfeyslar bo'limiga
o'tish uchun chap menyudagi **Network → Interfaces** bo'limini tanlang
(``/interfaces``).

.. image:: /_static/img/interfaces.png
   :alt: Interfeyslar ro'yxati
   :align: center
   :width: 100%

Umumiy ma'lumot
===============

Sarhad NGFW ikki turdagi tarmoq interfeyslarini boshqaradi:

- **MGMT (boshqaruv) interfeysi** — tizimni boshqarish uchun ajratilgan
  interfeys (masalan, ``ens34``). Boshqaruv veb-paneli
  (``https://<ip>:8443``) aynan shu interfeys orqali ochiladi. Bu interfeys
  himoyalangan va ma'lumotlar trafigini tashimaydi, shu sababli boshqaruv
  aloqasi uzilmaydi.

- **Ma'lumotlar interfeyslari** — tarmoq trafigini tashuvchi interfeyslar
  (masalan, ``WAN``, ``LAN``). Trafik aynan shu interfeyslar orqali
  filtrlanadi, marshrutlanadi va himoyalanadi. ``ipsec0`` — VPN tunnellari
  uchun tizim tomonidan yaratiladigan maxsus interfeys.

Interfeyslar jadvali
====================

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Ustun
     - Tavsifi
   * - **Interface**
     - Interfeys nomi (taxallusi) va tizimdagi indeks raqami.
   * - **Type**
     - Interfeys turi: ``PHYSICAL``, ``VMXNET3``, ``VLAN`` va h.k.
   * - **Zone**
     - Tayinlangan zona: ``WAN``, ``LAN``, ``DMZ``, ``MGMT`` yoki
       ``UNDEFINED``.
   * - **VLAN ID**
     - VLAN interfeysi uchun 802.1Q tegi.
   * - **Ref**
     - Bu interfeysdan foydalanayotgan obyektlar (qoidalar, NAT, DHCP va
       h.k.) soni.
   * - **MAC / MTU**
     - Interfeysning MAC manzili va MTU qiymati.
   * - **IP Mode**
     - ``STATIC`` (qo'lda berilgan) yoki ``DHCP`` (avtomatik olingan).
   * - **IP Addresses**
     - Interfeys IP manzil(lar)i. **×** belgisi manzilni olib tashlaydi.
   * - **Status**
     - ``UP`` (faol) yoki ``DOWN`` (o'chiq).
   * - **Actions**
     - Interfeysni tahrirlash (**Edit**).

Interfeys zonalari
==================

Har bir ma'lumotlar interfeysiga **zona** tayinlanadi. Zona interfeysning
xavfsizlik darajasini va unga avtomatik qo'llaniladigan qoidalarni belgilaydi:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Zona
     - Tavsifi
   * - **WAN**
     - Tashqi (internet) tomonga ulangan interfeys. WAN orqali chiquvchi
       trafik uchun manba NAT avtomatik qo'llaniladi.
   * - **LAN**
     - Ichki (lokal) tarmoq interfeysi — ishonchli foydalanuvchilar tarmog'i.
   * - **DMZ**
     - Tashqaridan ko'rinadigan serverlar (veb, pochta) uchun oraliq zona.
   * - **UNDEFINED**
     - Zona tayinlanmagan interfeys.

Zonalar asosida tizim **built-in zone rules** ni avtomatik yaratadi
(masalan, LAN'dan internetga chiqishga ruxsat, WAN'dan kutilmagan kiruvchi
trafikni bloklash). Qarang: :doc:`/policies/acl`.

Interfeysni tahrirlash
======================

Interfeys qatoridagi **Edit** (qalam) tugmasini bosing — o'ng tomonda
**Edit Interface** paneli ochiladi.

.. image:: /_static/img/interface_edit.png
   :alt: Interfeysni tahrirlash paneli
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Interface Name**
     - Interfeysga eslab qolish oson nom (masalan, ``LAN``). Nom yonidagi
       **Save** tugmasi bilan alohida saqlanadi.
   * - **MAC Address**
     - Interfeysning MAC manzili (kerak bo'lsa o'zgartiriladi).
   * - **Zone**
     - ``UNDEFINED``, ``WAN``, ``LAN`` yoki ``DMZ``.
   * - **Admin Up**
     - Interfeysni yoqish/o'chirish.
   * - **Use DHCP**
     - Yoqilsa, interfeys manzilni tashqi DHCP serverdan oladi (odatda WAN
       uchun).
   * - **WAN Source NAT**
     - Faqat WAN zonasida. ``Use interface IP`` — chiquvchi trafik interfeysning
       o'z manzili ostida chiqadi (standart). ``Assign IP pool`` — NAT uchun
       manzillar hovuzini belgilash (bir nechta ommaviy IP bo'lganda).
   * - **Gateway**
     - Faqat WAN zonasida. Standart marshrut uchun keyingi tugun (shu
       interfeys tarmog'idagi manzil). **Use DHCP** yoqilgan bo'lsa, DHCP'dan
       olinadi (option 3); qo'lda berish uchun **Use DHCP** ni o'chiring.
   * - **Preferred WAN egress**
     - Bir nechta WAN bo'lganda bu zonaning internetga chiquvchi trafigini
       bitta WAN'ga biriktirish. ``Auto (FIB / ECMP)`` — marshrutlash
       jadvaliga ko'ra. Ichki (LAN/DMZ) trafik odatdagidek marshrutlanadi.
   * - **DHCP Server**
     - Shu interfeys uchun DHCP serverni yoqish va manzillar diapazonini
       (**Address range**) belgilash. Batafsil: :doc:`/network/dhcp`.
   * - **IP manzillar**
     - O'ng tomondagi maydonga statik manzilni CIDR ko'rinishida kiriting
       (masalan, ``192.168.51.1/24``) va **Add** ni bosing. Bir interfeysga
       bir nechta manzil berish mumkin.
   * - **References**
     - Bu interfeysdan foydalanayotgan obyektlar ro'yxati.

O'zgarishlarni kuchga kiritish uchun **Apply** tugmasini bosing; **Close**
— panelni yopadi.

WAN interfeysi uchun tahrirlash paneli:

.. image:: /_static/img/interface_edit_wan.png
   :alt: WAN interfeysini tahrirlash
   :align: center
   :width: 100%

Boshqaruv (MGMT) interfeysini tahrirlash
----------------------------------------

MGMT interfeysi (masalan, ``ens34``) ma'lumotlar tekisligidan tashqarida
ishlaydi, shuning uchun uning paneli boshqacha — faqat **Management address**
bo'limi bor:

.. image:: /_static/img/interface_edit_mgmt.png
   :alt: Boshqaruv interfeysini tahrirlash
   :align: center
   :width: 100%

- **Addressing** — ``DHCP`` yoki ``Static``.
- ``Static`` tanlanganda: **IP address**, **Prefix**, **Gateway** va
  **DNS servers**.

O'zgarish qayta ishga tushirishsiz darhol qo'llanadi. Eski manzil siz yangi
manzilga ulanmaguningizcha ishlab turadi: sahifa yuqorisida **Open new
address** havolasi va **Keep** / **Revert now** tugmalari chiqadi. Yangi
manzil orqali ulanib **Keep** ni bosing. **Ikki daqiqa** ichida ulanmasangiz,
sozlama o'zi avvalgi holatga qaytadi — shu sababli noto'g'ri manzil kiritib
boshqaruvni yo'qotib qo'yish xavfi kam.

VLAN qo'shish
=============

VLAN (802.1Q) bir fizik interfeysni bir nechta mantiqiy tarmoqqa bo'lish
imkonini beradi. **Add Interface** tugmasini bosing — **Create VLAN** oynasi
ochiladi.

.. image:: /_static/img/interface_add.png
   :alt: VLAN yaratish oynasi
   :align: center
   :width: 100%

- **Parent Interface** — VLAN qaysi interfeys ustida yaratilishi.
- **VLAN ID** — 1 dan 4094 gacha tartib raqami (masalan, ``100``).
- **Name (optional)** — VLAN interfeysi nomi.

**Create** tugmasini bosing. VLAN alohida interfeys sifatida ro'yxatda paydo
bo'ladi; uni tahrirlab zona va IP manzil bering. Kerak bo'lmay qolgan VLAN'ni
tahrirlash panelidagi **Delete VLAN** tugmasi bilan o'chirish mumkin
(avval **References** bo'limida undan foydalanayotgan obyektlar yo'qligini
tekshiring).

.. note::

   Boshqaruv (MGMT) interfeysining manzili noto'g'ri o'zgartirilsa,
   veb-panelga ulanish yo'qolishi mumkin. Bunday holatda fizik konsoldagi
   **Sarhad-Guard Console** menyusi orqali IP manzilni qayta sozlang
   (qarang: :doc:`/overview`).
