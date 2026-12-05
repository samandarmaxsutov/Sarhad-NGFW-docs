==========================================
VPN — Umumiy ko'rinish (Overview)
==========================================

VPN ulanishlari ochiq internet orqali xavfsiz, shifrlangan tunnel yaratadi.
Sarhad NGFW **IKEv2 / IPsec** protokoliga asoslangan ikki turdagi VPN'ni
qo'llab-quvvatlaydi. Bu bo'limga o'tish uchun chap menyudan
**VPN → Overview** bo'limini tanlang (``/vpn``).

.. image:: /_static/img/vpn.png
   :alt: VPN Dashboard
   :align: center
   :width: 100%

**VPN Dashboard** — kuzatuv sahifasi. U yerda ulanishlar sozlanmaydi, balki
faol sessiyalar va trafik real vaqtda kuzatiladi. O'ng yuqoridagi
**Settings** tugmasi :doc:`/vpn/settings` sahifasini ochadi.

VPN turlari
===========

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Tur
     - Tavsifi
   * - **Site-to-Site (S2S)**
     - Ikki ofis tarmog'ini doimiy IKEv2 tunnel bilan bog'laydi.
       Qarang: :doc:`/vpn/s2s`.
   * - **Remote Access (RA)**
     - Alohida foydalanuvchilar o'z qurilmasidan korporativ tarmoqqa ulanadi.
       IKEv2 + EAP autentifikatsiyasi ishlatiladi. Qarang: :doc:`/vpn/ra`.

Throughput grafigi
==================

**Throughput (kbps)** grafigi barcha SA (Security Association) lar bo'yicha
jami trafikni ko'rsatadi: **In** — kiruvchi, **Out** — chiquvchi.

- Ro'yxatdan *All users*, alohida RA foydalanuvchisi yoki S2S tunnelni
  (masalan, *Site-to-site: with-fw-behind-ad*) tanlash mumkin.
- Vaqt oralig'i: **Live (5m)**, **1h**, **24h**, **7d**, **30d**.
- **view VPN logs →** havolasi VPN jurnalini ochadi.

Faol sessiyalar (Live sessions)
===============================

Jadvalda ayni paytda o'rnatilgan barcha IKE SA'lar ko'rsatiladi; o'ng
yuqorida faol sessiyalar soni (masalan, ``0 active``).

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Ustun
     - Tavsifi
   * - **User / IKE**
     - RA uchun — foydalanuvchi nomi va gateway; S2S uchun — tunnel nomi.
   * - **VIP**
     - RA mijoziga berilgan virtual IP. S2S uchun bo'sh.
   * - **Public IP**
     - Mijoz yoki masofaviy peer'ning tashqi IP manzili.
   * - **State**
     - IKE SA holati (Established, Connecting, Rekeying, Deleting).
   * - **Bytes (in / out)**
     - Sessiyada uzatilgan va qabul qilingan ma'lumot hajmi.
   * - **Duration**
     - Sessiya o'rnatilganidan beri o'tgan vaqt.
   * - **Actions**
     - Sessiyani majburan uzish.

Sessiya IKE SA o'rnatilishi bilanoq jadvalda paydo bo'ladi.

Tayyorgarlik
============

VPN'ni sozlashdan oldin quyidagilarni tayyorlang:

1. **Sertifikatlar (PKI)** — sertifikat bilan autentifikatsiya uchun CA va
   server sertifikatlari. Qarang: :doc:`/vpn/authorities`.
2. **WAN interfeysi** — VPN tashqi ulanishlarni qabul qiladigan interfeys
   (UDP 500 va 4500 portlari ochiq bo'lishi kerak).
3. **Standart sozlamalar** — shifrlash profili va vaqt parametrlari.
   Qarang: :doc:`/vpn/settings`.
