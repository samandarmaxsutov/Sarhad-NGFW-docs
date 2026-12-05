=======================================
DNS filtrlash (DNS Filtering)
=======================================

DNS filtrlash foydalanuvchilarning ma'lum domenlarga (masalan, zararli,
fishing, qimor yoki ijtimoiy tarmoq saytlariga) kirishini DNS darajasida
bloklaydi. Bloklangan nom so'ralganda firewall o'z manzilini qaytaradi va
mijozga **blok sahifasi** ko'rsatiladi. Bu bo'limga o'tish uchun chap
menyudan **Security Profiles → DNS Filtering** bo'limini tanlang
(``/dns-filter``).

.. important::

   DNS filtrlash ishlashi uchun :doc:`/network/dns` sahifasida
   **Enable DNS filtering** yoqilgan va mijozlar firewall DNS'idan
   foydalanayotgan bo'lishi kerak (qarang: :doc:`/network/dhcp`).

Agar filtrlash o'chirilgan bo'lsa, sahifa yuqorisida *DNS filtering is
turned off — nothing is being blocked* ogohlantirishi va **Open DNS
settings** havolasi chiqadi.

Sahifa ikki tabdan iborat: **Filtering** va **Configuration**.

Filtering tabi
==============

.. image:: /_static/img/dns_filter.png
   :alt: DNS filtrlash sahifasi
   :align: center
   :width: 100%

Lists (ro'yxatlar)
------------------

Har bir import qilingan fayl — alohida ro'yxat; uning kategoriyasi va izohi
undagi barcha nomlarga qo'llaniladi. Yuqorida jami ishlatilayotgan nomlar
soni ko'rsatiladi (masalan, ``1 / 1,000,000 names in use``). **Manual**
ro'yxati — qo'lda yoki joylab (paste) qo'shilgan nomlar.

Ro'yxat import qilish
~~~~~~~~~~~~~~~~~~~~~

**Import list** tugmasini bosing:

.. image:: /_static/img/dnsf_import.png
   :alt: Ro'yxat import qilish
   :align: center
   :width: 100%

1. ``.txt`` yoki ``.list`` faylini (64 MB gacha) tashlang yoki tanlang.
2. **List name**, **Category** va **Comment** ni kiriting.
3. Kerak bo'lsa **Also block every subdomain** ni belgilang.
4. **Import list** ni bosing.

Fayl qoidalari:

- Har qatorda bitta domen, masalan ``ads.example.com``.
- Subdomenlarni ham qamrab olish uchun ``*.`` prefiksi: ``*.example.com``.
- Bo'sh qatorlar va ``#`` bilan boshlanadigan qatorlar e'tiborga olinmaydi;
  nomdan keyin ``# izoh`` yozish mumkin.
- IP manzil, URL, port, yo'l yoki bir qatorda bir nechta nom bo'lmasligi kerak.
- Faqat ASCII — xalqaro nomlar ``xn--`` ko'rinishida.
- Bitta noto'g'ri qator butun faylni rad etadi — fayl yarim import qilinmaydi.

Categories (kategoriyalar)
~~~~~~~~~~~~~~~~~~~~~~~~~~

**Categories** tugmasi kategoriyalar ro'yxatini ochadi: ``Adult``,
``Gambling``, ``Malware``, ``Phishing``, ``Social``, ``Streaming`` va har
biridagi domenlar soni.

.. image:: /_static/img/dnsf_categories.png
   :alt: DNS kategoriyalari
   :align: center
   :width: 100%

Kategoriya o'chirilsa, uning domenlari bloklangan holda qoladi — faqat
yorlig'ini yo'qotadi.

Mavjud ro'yxatning nomi, kategoriyasi va izohini **Edit list** orqali
o'zgartirish, faylini yangilash yoki ro'yxatni o'chirish mumkin.

Blocked names (bloklangan nomlar)
---------------------------------

Barcha bloklangan domenlar jadvali: **Domain**, **Scope** (masalan,
``+ subdomains``), **List**, **Category**, **Comment**, **Status**.
Ro'yxat va kategoriya bo'yicha filtrlash mumkin.

Bitta domenni bloklash uchun **Block a domain** tugmasini bosing:

.. image:: /_static/img/dnsf_block.png
   :alt: Domenni bloklash
   :align: center
   :width: 100%

- **Domain** — domen nomi (masalan, ``example.com``).
- **Category** — kategoriya (ixtiyoriy).
- **Comment** — izoh.
- **Also block every subdomain** — barcha subdomenlarni ham bloklash.

**Save** tugmasini bosing. Ko'p nomlarni birdaniga qo'shish uchun
**Paste names** dan foydalaning: har qatorda bitta domen yoki bo'sh joy /
vergul bilan ajratilgan bir nechta domen.

Configuration tabi
==================

.. image:: /_static/img/dnsf_config.png
   :alt: DNS filtrlash sozlamalari
   :align: center
   :width: 100%

Block page (blok sahifasi)
--------------------------

Mijoz bloklangan saytni ochganda ko'radigan sahifa.

- **Serve the block page** — blok sahifasini ko'rsatishni yoqish. Sahifa
  HTTP va HTTPS orqali beriladi.
- **Page content** — sahifa mazmuni: **Upload** (o'z HTML faylingizni
  yuklash), **Download** (joriy sahifani yuklab olish), **Reset to default**.
  Sahifa mustaqil (self-contained) bo'lishi kerak — bloklangan mijoz boshqa
  resurslarga murojaat qila olmaydi.

HTTPS
-----

HTTPS orqali ochilgan bloklangan sayt uchun firewall **har bir sayt uchun
alohida sertifikat** (per-site certificates) chiqaradi va uni tanlangan CA
bilan imzolaydi. Bo'limda imzolovchi CA, uning muddati hamda chiqarilgan,
keshlangan, qayta ishlatilgan va rad etilgan sertifikatlar statistikasi
ko'rsatiladi.

**Download CA certificate** tugmasi orqali CA'ni yuklab oling va mijoz
qurilmalariga ishonchli sifatida o'rnating — shunda ular sertifikat
ogohlantirishi o'rniga blok sahifasini ko'radi.

**Advanced: use a fixed certificate instead** — har bir sayt uchun alohida
sertifikat o'rniga bitta qat'iy sertifikatdan foydalanish: **Certificate
(PEM)** va **Private key (PEM)** fayllarini tanlab **Upload** ni bosing.
Qaytadan har-sayt sertifikatlariga o'tish uchun **Remove — use per-site
certificates** tugmasini bosing.

Query logging (so'rovlarni jurnalga yozish)
-------------------------------------------

- **What to record** — ``Nothing`` (hech narsa), ``Blocked queries only``
  (faqat bloklanganlar) yoki ``Every query`` (barcha so'rovlar).
- **Keep for** — necha kun saqlash.

**Save** tugmasini bosing. **View logs** havolasi DNS jurnalini ochadi.

.. tip::

   Audit uchun ``Blocked queries only`` yetarli va hajmi kichik. Band
   tarmoqda ``Every query`` soniyasiga ko'plab yozuv hosil qiladi.
