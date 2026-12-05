=====================================
Manzillarni almashtirish (NAT)
=====================================

NAT (Network Address Translation) ichki (xususiy) IP manzillarni tashqi
(ommaviy) manzillarga va aksincha almashtiradi. Bu bo'limga o'tish uchun chap
menyudan **Network → NAT** bo'limini tanlang (``/nat``).

Sahifa to'rt tabdan iborat: **Source NAT**, **Destination NAT**,
**Active Sessions** va **Timeouts**.

Source NAT (SNAT)
=================

.. image:: /_static/img/nat.png
   :alt: Source NAT tabi
   :align: center
   :width: 100%

WAN source NAT
--------------

Har bir WAN interfeysi o'zi orqali chiquvchi trafikka manba NAT'ni
**avtomatik** qo'llaydi — ichki mijozlar internetga WAN manzili ostida
chiqadi. Alohida qoida yaratish shart emas. **Interfaces** jadvalida har bir
WAN uchun:

- **Mode** — manzil rejimi: ``Interface address`` (interfeysning o'z
  manzili) yoki IP hovuzi (pool).
- **Translated to** — almashtiriladigan tashqi manzil.

Manzil rejimi interfeys sozlamalarida belgilanadi
(qarang: :doc:`/network/interface`).

Per-host WAN
------------

Bir nechta WAN bo'lganda, ma'lum bir ichki hostni o'z tarmog'idan farqli
WAN orqali chiqarish va o'sha WAN'ning NAT manzilini berish mumkin:

1. **Host address** — ichki host manzili.
2. **Leaves via** — host trafigi chiqadigan WAN.
3. **Add** tugmasini bosing.

Destination NAT (DNAT / port forwarding)
========================================

DNAT ichki serverni tashqi manzil va port orqali internetga ochish
(*publish*) uchun ishlatiladi. **Static mappings** jadvalida mavjud
moslashuvlar ko'rsatiladi.

.. image:: /_static/img/nat_dnat.png
   :alt: Destination NAT tabi
   :align: center
   :width: 100%

Yangi moslashuv yaratish uchun **New mapping** tugmasini bosing:

.. image:: /_static/img/nat_dnat_add.png
   :alt: Yangi DNAT moslashuvi
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Protocol**
     - ``All protocols``, ``TCP``, ``UDP`` yoki ``ICMP``.
   * - **Label**
     - Moslashuvning tushunarli nomi (masalan, ``web-server``).
   * - **External IP / External port**
     - Tashqaridan murojaat qilinadigan manzil va port (masalan,
       ``203.0.113.10`` : ``443``). Port maydoni TCP yoki UDP tanlanganda
       paydo bo'ladi.
   * - **Internal IP / Internal port**
     - Trafik yo'naltiriladigan ichki server manzili va porti (masalan,
       ``192.168.51.20`` : ``443``).

**Create** tugmasini bosing.

.. tip::

   Manzil maydonlaridagi kitob belgisi (📖) orqali qiymatni
   :doc:`/policies/objects` dagi manzil obyektlaridan tanlash mumkin.

Active Sessions
===============

.. image:: /_static/img/nat_sessions.png
   :alt: Faol NAT sessiyalari
   :align: center
   :width: 100%

- **Session occupancy** — sessiyalar soni va chegaraga nisbatan bandlik
  grafigi (vaqt oralig'i: Live, 1h, 24h, 7d, 30d).
- **User Traffic Summary** — ichki IP manzillar bo'yicha sessiyalar,
  paketlar, yuklash (upload), yuklab olish (download), jami trafik va ulush
  (%). Shu orqali eng ko'p trafik ishlatayotgan foydalanuvchilarni aniqlash
  mumkin.
- **Active NAT sessions** — faol sessiyalar ro'yxati: protokol, ichki
  manzil (*Inside*), almashtirilgan manzil (*Outside (NAT)*), tashqi host,
  xizmat, uzatilgan baytlar. **Clear all** — barcha sessiyalarni tozalash.

Timeouts
========

.. image:: /_static/img/nat_timeouts.png
   :alt: NAT sessiya vaqtlari
   :align: center
   :width: 100%

Faolsiz sessiya qancha vaqt (soniyalarda) saqlanishini belgilaydi:

- **UDP** — UDP sessiyalari.
- **TCP established** — o'rnatilgan TCP ulanishlar.
- **TCP transitory** — ochilayotgan/yopilayotgan TCP ulanishlar.
- **ICMP** — ICMP sessiyalari.

Qiymatlarni o'zgartirib **Save** tugmasini bosing.

.. note::

   DNAT orqali ochilgan server firewall qoidalari bilan ham himoyalanishi
   kerak: faqat kerakli manbalar va portlarga ruxsat bering
   (qarang: :doc:`/policies/acl`).
