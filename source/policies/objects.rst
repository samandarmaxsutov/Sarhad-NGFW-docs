=====================================================
Manzil va xizmat obyektlari (Addresses & Services)
=====================================================

Obyektlar — firewall qoidalarida qayta ishlatiladigan nomlangan manzillar va
xizmatlar. Obyekt tahrirlansa, undan foydalanadigan barcha qoidalar unga
avtomatik moslashadi. Bu bo'limga o'tish uchun chap menyudan
**Firewall Policies → Addresses & Services** bo'limini tanlang
(``/firewall-objects``).

Sahifa to'rt tabdan iborat: **Addresses**, **Address Groups**, **Services**
va **Service Groups**. Tab yonidagi raqam obyektlar sonini ko'rsatadi.

Addresses (manzillar)
=====================

.. image:: /_static/img/firewall_objects.png
   :alt: Manzil obyektlari
   :align: center
   :width: 100%

Manzil obyekti — tarmoq (subnet), bitta host, IP diapazon yoki manzili
kuzatib boriladigan interfeys. Jadvalda **Name**, **Type**, **Value**,
**Used by** (nechta qoidada ishlatilgani) va **Comment** ko'rsatiladi.
Tizimda ommaviy DNS serverlar (Cloudflare, Google, OpenDNS, Quad9) uchun
tayyor obyektlar mavjud.

Manzil qo'shish uchun **New address** tugmasini bosing:

.. image:: /_static/img/obj_addr_add.png
   :alt: Yangi manzil obyekti
   :align: center
   :width: 100%

- **Name** — obyekt nomi (masalan, ``Web-Server``).
- **Type** — ``Subnet`` (tarmoq yoki bitta host), ``Range`` (IP diapazon)
  yoki ``Interface`` (interfeys manzilini kuzatadi).
- **IP / subnet / range** — qiymat (masalan, ``10.0.0.0/24`` yoki
  ``10.0.0.5``).
- **Comment** — izoh.

**Save** tugmasini bosing.

Address Groups (manzil guruhlari)
=================================

.. image:: /_static/img/obj_addr_groups.png
   :alt: Manzil guruhlari
   :align: center
   :width: 100%

Guruh bir nechta manzil obyektini (tarmoqlar, diapazonlar, interfeyslar yoki
boshqa guruhlar) bitta obyekt sifatida ishlatish imkonini beradi. Masalan,
tayyor ``Public-DNS`` guruhi barcha ommaviy DNS serverlarni birlashtiradi.
Yangi guruh yaratish uchun **New group** tugmasini bosing, nom berib a'zolarni
tanlang.

Services (xizmatlar)
====================

.. image:: /_static/img/obj_services.png
   :alt: Xizmat obyektlari
   :align: center
   :width: 100%

Xizmat — protokol va uning portlari. Tizimda keng tarqalgan xizmatlar tayyor
holda mavjud: ``ALL``, ``ALL_TCP``, ``ALL_UDP``, ``ALL_ICMP``, ``DHCP``,
``DNS``, ``FTP``, ``HTTP``, ``HTTPS``, ``IMAP``, ``IMAPS``, ``LDAP``, ``NTP``,
``PING``, ``POP3``, ``RDP``, ``SMTP``, ``SMTPS``, ``SNMP``, ``SSH``,
``SYSLOG``, ``TRACEROUTE``. Ro'yxatni kategoriya bo'yicha filtrlash mumkin.

Yangi xizmat qo'shish uchun **New service** tugmasini bosing:

.. image:: /_static/img/obj_service_add.png
   :alt: Yangi xizmat obyekti
   :align: center
   :width: 100%

- **Name** — xizmat nomi.
- **Protocol** — ``TCP``, ``UDP``, ``TCP+UDP``, ``SCTP``, ``ICMP`` yoki
  ``IP``.
- **Ports** — portlar yoki diapazonlar (masalan, ``8000-8080``). Bo'sh
  qoldirilsa — barcha portlar.
- **Category** va **Comment** — kategoriya va izoh.

Service Groups (xizmat guruhlari)
=================================

.. image:: /_static/img/obj_service_groups.png
   :alt: Xizmat guruhlari
   :align: center
   :width: 100%

Bir nechta xizmatni bitta obyektga birlashtiradi, masalan
``Web = HTTP + HTTPS``. **New group** tugmasi orqali yarating.

.. note::

   Qoidada ishlatilayotgan obyektni (**Used by** ustunida qoidalar soni
   ko'rsatilgan) o'chirishdan oldin uni qoidalardan olib tashlang.
   Obyekt qiymati o'zgartirilgach, :doc:`/policies/acl` sahifasida
   **Apply Rules** ni bosishni unutmang.
