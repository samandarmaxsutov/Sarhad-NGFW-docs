==================
DHCP server
==================

DHCP server ichki tarmoqdagi qurilmalarga IP manzil, standart shlyuz va DNS
serverlarni avtomatik tarqatadi. Bu bo'limga o'tish uchun chap menyudan
**Network → DHCP** bo'limini tanlang (``/dhcp-server``).

Sahifa to'rt tabdan iborat: **Scopes** (manzillar hovuzlari), **Leases**
(berilgan manzillar), **Reservations** (zaxiralangan manzillar) va
**Address map** (manzillar xaritasi). Tab nomi yonidagi raqam elementlar
sonini ko'rsatadi.

Scopes
======

.. image:: /_static/img/dhcp_server.png
   :alt: DHCP scope'lar
   :align: center
   :width: 100%

**DHCP scopes** jadvalida har bir scope uchun interfeys, tarmoq, manzillar
diapazoni, standart shlyuz, DNS serverlar, ijara muddati va bandlik
(**Usage**, masalan ``0 / 241 · 0%``) ko'rsatiladi.

Scope qo'shish
--------------

**Add scope** tugmasini bosing:

.. image:: /_static/img/dhcp_add.png
   :alt: DHCP scope qo'shish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Interface**
     - Scope ishlaydigan interfeys (masalan, ``LAN``). Avval interfeysni
       tanlang — qolgan maydonlar shu interfeys tarmog'iga moslab to'ldiriladi.
   * - **Address range**
     - Avtomatik tarqatiladigan manzillar diapazoni (masalan,
       ``192.168.51.10`` – ``192.168.51.250``). Statik serverlar va shlyuz
       manzili diapazondan tashqarida bo'lishi kerak.
   * - **Default gateway**
     - Mijozlarga beriladigan standart shlyuz (option 3). Interfeys manzili
       bilan oldindan to'ldiriladi; diapazondan tashqarida bo'lishi shart.
   * - **Lease time**
     - Ijara muddati (daqiqa, soat yoki kun). Bo'sh qoldirilsa, standart qiymat
       ishlatiladi.
   * - **DNS servers**
     - Vergul bilan ajratilgan DNS manzillari. Bo'sh qoldirilsa, DNS resolver
       sozlamasiga amal qilinadi: DNS filtrlash yoqilgan bo'lsa, mijozlarga
       firewall manzili beriladi va bloklash ro'yxati qo'llaniladi.
   * - **Domain name**
     - Mijozlarga beriladigan qidiruv domeni (option 15). Ixtiyoriy.

**Save** tugmasini bosing.

.. note::

   DHCP serverni interfeysni tahrirlash panelidan ham yoqish mumkin
   (**DHCP Server** → **Address range**), qarang: :doc:`/network/interface`.

Leases
======

.. image:: /_static/img/dhcp_leases.png
   :alt: DHCP ijaralari
   :align: center
   :width: 100%

Bu tabda manzil olgan qurilmalar ko'rsatiladi: **IP**, **MAC**,
**Hostname**, **Scope**, **Expires** (tugash vaqti), **Remaining** (qolgan
vaqt) va **Status** (``Active`` / ``Expired``). Ro'yxatni scope va holat
bo'yicha filtrlash mumkin.

Reservations
============

.. image:: /_static/img/dhcp_reservations.png
   :alt: DHCP zaxiralari
   :align: center
   :width: 100%

Zaxiralangan manzil har doim bitta qurilmaga (MAC manzil bo'yicha) beriladi —
qurilma onlayn bo'lmasa ham. **Add reservation** tugmasini bosib IP, MAC va
xost nomini kiriting. MAC manzil ikki nuqta, chiziqcha bilan yoki
ajratgichsiz yozilishi mumkin (uchala ko'rinish ham qabul qilinadi).
Printerlar, serverlar va kameralar uchun qulay.

Address map
===========

.. image:: /_static/img/dhcp_map.png
   :alt: DHCP manzillar xaritasi
   :align: center
   :width: 100%

Tanlangan scope bo'yicha manzillar holatining umumiy ko'rinishi: bandlik
(**Utilisation**), bo'sh, ijaraga berilgan, zaxiralangan va muddati o'tgan
manzillar soni. Band manzillar alohida qator bo'lib, bo'sh manzillar
diapazon sifatida ko'rsatiladi. Filtrlar: **All**, **In use**, **Reserved**,
**Free ranges**.
