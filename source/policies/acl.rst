============================================
Firewall qoidalari (Firewall Policies)
============================================

Firewall qoidalari tarmoq trafigining qaysi qismiga ruxsat berilishini
(**Allow**) yoki bloklanishini (**Deny**) belgilaydi. Ushbu bo'limga o'tish
uchun chap menyudagi **Firewall Policies → Firewall Policies** bo'limini
tanlang (``/acl``).

.. image:: /_static/img/acl.png
   :alt: Firewall qoidalari sahifasi
   :align: center
   :width: 100%

Qoidalar qanday ishlaydi
========================

- Qoidalar **yuqoridan pastga** qarab tekshiriladi. Trafik birinchi mos kelgan
  qoidaning amaliga bo'ysunadi, keyingi qoidalar tekshirilmaydi.
- Hech bir qoidaga mos kelmagan trafik **built-in zone rules** (zonalar
  asosidagi o'rnatilgan qoidalar) ga o'tadi.
- Ro'yxat oxirida **Implicit deny** amal qiladi: hech bir qoidaga mos
  kelmagan trafik bloklanadi.

Qoidalar jadvali
================

.. list-table::
   :header-rows: 1
   :widths: 22 78

   * - Ustun
     - Tavsifi
   * - **#**
     - Tartib raqami. Qoidani chap tomondagi ⠿ dastasidan ushlab sudrab
       tartibini o'zgartirish mumkin.
   * - **Policy**
     - Qoida nomi.
   * - **From / To**
     - Kiruvchi va chiquvchi interfeys (zona belgisi bilan).
   * - **Source / Destination**
     - Manba va manzil: manzil obyekti, guruh yoki CIDR.
   * - **Service**
     - Xizmat obyekti (masalan, ``PING``, ``HTTPS``, ``ALL``).
   * - **Action**
     - ``Allow`` yoki ``Deny``; jurnalga yozilsa ``Logged`` belgisi.
   * - **Hits today**
     - Bugun qoidaga mos kelgan paketlar va baytlar soni.
   * - **Actions**
     - Vaqtincha o'chirish (⏸), tahrirlash, nusxalash va o'chirish.

Yuqori qatorda **Search** (qidiruv), **Apply Rules** va **Add Policy**
tugmalari, hamda oxirgi qo'llanish vaqti (masalan, *Applied 1 d ago*)
ko'rsatiladi.

Yangi qoida qo'shish
====================

**Add Policy** tugmasini bosing — o'ng tomonda qoida paneli ochiladi.

.. image:: /_static/img/acl_add.png
   :alt: Yangi firewall qoidasini qo'shish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Name**
     - Qoidaning tushunarli nomi (masalan, ``Guest Wi-Fi to internet, HTTPS
       only``). Nom kiritilmaguncha qoidani saqlab bo'lmaydi.
   * - **Incoming interface**
     - *Traffic path* — trafik kiradigan interfeys.
   * - **Outgoing interface**
     - Trafik chiqadigan interfeys.
   * - **Source**
     - *Match* — manba: ``any``, manzil obyekti/guruhi yoki CIDR. **+**
       tugmasi orqali obyektlarni tanlang.
   * - **Destination**
     - Manzil: ``any``, obyekt/guruh yoki CIDR.
   * - **Service**
     - Xizmat obyekti/guruhi (masalan, ``HTTPS``). Ro'yxatda yo'q
       protokol/port uchun **Advanced: custom protocol & ports** havolasidan
       foydalaning.
   * - **Action**
     - *Decision* — ``Allow`` (ruxsat) yoki ``Deny`` (taqiq).
   * - **Order**
     - Tekshirish tartibi (``lower = first`` — kichik raqam birinchi).
   * - **Log**
     - **Log matched traffic** — mos kelgan trafikni
       :doc:`/logs/logs` dagi Traffic Logs jurnaliga yozish.

Panel pastida qoidaning qisqacha tavsifi ko'rsatiladi (masalan,
*Allow any traffic from anywhere to anywhere · WAN → LAN*) — saqlashdan oldin
uni tekshiring. So'ng **Save Policy** tugmasini bosing.

Qoidalarni kuchga kiritish
==========================

Qoidalarni qo'shib, tahrirlab yoki tartibini o'zgartirib bo'lgach,
**Apply Rules** tugmasini bosing.

.. warning::

   **Save Policy** qoidani faqat ro'yxatga qo'shadi. **Apply Rules** bosilmaguncha
   o'zgarishlar **ishlamaydi**. Qo'llanmagan o'zgarishlar bilan sahifadan
   chiqmoqchi bo'lsangiz, tizim ogohlantiradi: **Stay on page**,
   **Leave without applying** yoki **Apply and continue**.

Misol: tashqaridan veb-serverga ruxsat berish
---------------------------------------------

- **Name:** ``HTTPS to web server``
- **Incoming interface:** ``WAN``; **Outgoing interface:** ``LAN``
- **Source:** ``any``
- **Destination:** ``Web-Server`` manzil obyekti (``192.168.51.20``)
- **Service:** ``HTTPS``
- **Action:** Allow; **Log:** yoqilgan

Server tashqaridan ko'rinishi uchun :doc:`/network/nat` da DNAT moslashuvi ham
kerak bo'ladi.

Built-in zone rules
===================

Sahifa pastidagi **Built-in zone rules** bo'limini oching — interfeys
zonalari asosida avtomatik qo'llaniladigan qoidalar ko'rsatiladi. Ularni
o'zgartirib bo'lmaydi, faqat jurnalga yozishni (**Log**) yoqish/o'chirish
mumkin.

.. image:: /_static/img/acl_zone_rules.png
   :alt: Zonalar asosidagi o'rnatilgan qoidalar
   :align: center
   :width: 100%

Har bir qoida uchun interfeys, yo'nalish, qoida, amal va **Why** (nima uchun
kerakligi) ustuni ko'rsatiladi. Masalan:

- **LAN → internet** — ``Allow (stateful)``: chiquvchi trafikka ruxsat,
  javoblar so'rov yuborgan ulanishga moslashtiriladi; so'ralmagan kiruvchi
  trafik o'tkazilmaydi.
- **DHCP from the internet side** (WAN) — ``Deny``: provayder tarmog'idan
  kelgan DHCP so'rovlari bloklanadi.
- **Implicit deny** (barcha interfeyslar) — hech bir qoidaga mos kelmagan
  trafik bloklanadi.

.. tip::

   Aniqroq qoidalarni yuqoriga qo'ying. Masalan, "bitta hostni bloklash"
   qoidasi "butun tarmoqqa ruxsat" qoidasidan oldin turishi kerak.
   Manba/manzil sifatida CIDR o'rniga :doc:`/policies/objects` dagi
   obyektlardan foydalaning — obyekt o'zgarsa, barcha qoidalar unga
   avtomatik moslashadi.
