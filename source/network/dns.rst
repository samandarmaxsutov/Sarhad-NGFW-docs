==================
DNS resolver
==================

Sarhad NGFW o'rnatilgan DNS resolver'ga ega. U ichki mijozlarning DNS
so'rovlariga javob beradi, javoblarni keshlaydi va DNS filtrlash yoqilganda
bloklangan domenlarni to'xtatadi. Bu bo'limga o'tish uchun chap menyudan
**Network → DNS** bo'limini tanlang (``/dns``).

.. image:: /_static/img/dns.png
   :alt: DNS resolver sahifasi
   :align: center
   :width: 100%

Resolver sozlamalari
====================

- **Enable DNS filtering** — DNS filtrlashni yoqish. Yoqilganda bloklash
  ro'yxatidagi domenlar uchun so'rovlar to'xtatiladi
  (qarang: :doc:`/security/dns-filter`).
- **Upstream servers** — yuqori (upstream) DNS serverlar, vergul bilan
  ajratilgan (masalan, ``8.8.8.8, 1.1.1.1``). Ular bloklanmagan va keshda
  bo'lmagan nomlar uchun ishlatiladi.

O'zgarishlarni **Save** tugmasi bilan saqlang.

Sahifa yuqorisidagi tugmalar:

- **Flush cache** — DNS keshini tozalash (masalan, domen manzili
  o'zgarganda).
- **Refresh** — sahifa ma'lumotlarini yangilash.

Lookup tekshiruvi
=================

**Test a lookup** bo'limida domen nomini kiriting va **Resolve** tugmasini
bosing. So'rov to'g'ridan-to'g'ri ma'lumotlar tekisligi (data plane) orqali
bajariladi — bu bloklash haqiqatan ishlayotganini tekshirishning eng tezkor
usuli.

.. tip::

   Mijozlar firewall DNS'idan foydalanishi uchun DHCP scope'dagi
   **DNS servers** maydonini bo'sh qoldiring yoki interfeys manzilini
   kiriting (qarang: :doc:`/network/dhcp`). DNS so'rovlari
   :doc:`/logs/logs` dagi **DNS Logs** jurnalida qayd etiladi.
