==========================================
VPN sozlamalari (Settings)
==========================================

Bu sahifada barcha Site-to-Site tunnellar va Remote Access gateway'lar uchun
**standart** parametrlar belgilanadi. Tunnel yoki gateway o'zining alohida
qiymatini belgilagan bo'lsa, o'shani saqlab qoladi. Bu bo'limga o'tish uchun
chap menyudan **VPN → Settings** bo'limini tanlang (``/vpn/settings``).

.. image:: /_static/img/vpn_settings_full.png
   :alt: VPN sozlamalari
   :align: center
   :width: 100%

Encryption (shifrlash)
======================

**Crypto profile** — peer'larga taklif qilinadigan va ulardan qabul
qilinadigan algoritmlar. Ikkala tomon kamida bitta umumiy algoritmga ega
bo'lishi kerak.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Profil
     - Tavsifi
   * - **Modern**
     - AES-256-GCM · ECP384. Eng xavfsiz, zamonaviy qurilmalar uchun.
   * - **Compatible**
     - Modern + MODP3072 zaxira varianti.
   * - **Widely compatible**
     - AES-256 · SHA-256 · DH 14. Eski qurilmalar bilan keng moslik.
   * - **Legacy**
     - 3DES / SHA1 / MODP1024 — **xavfsiz emas**, faqat favqulodda holatlar
       uchun.
   * - **Custom**
     - Algoritmlarni qo'lda tanlash.

**Allow legacy crypto** — 3DES, SHA-1, MD5 va DH 1–2 guruhlariga ruxsat
berish. Faqat yangiroq algoritmlarni qo'llab-quvvatlamaydigan eski peer'lar
uchun.

Key lifetimes (kalit muddatlari)
================================

- **IKE lifetime (s)** — boshqaruv kanali kalitlari muddati
  (``14400`` = 4 soat).
- **ESP lifetime (s)** — trafikni shifrlovchi kalitlar muddati
  (``3600`` = 1 soat).
- **Rekey margin (s)** — eski kalitlar tugashidan shuncha oldin yangi
  kalitlar kelishiladi, shunda trafik uzilmaydi.

Dead peer detection (DPD)
=========================

- **DPD delay (s)** — shuncha jimlikdan so'ng peer tirikligi so'raladi.
- **DPD timeout (s)** — shuncha vaqt javob bo'lmasa, peer yo'qolgan deb
  hisoblanadi.
- **When the peer is gone (site-to-site)** — peer yo'qolganda S2S tunnel
  bilan nima qilish: ``Close the tunnel`` (yopish), ``Reopen when traffic
  arrives`` (trafik kelganda qayta ochish) yoki ``Reconnect at once``
  (darhol qayta ulanish). Remote Access mijozlari har doim uziladi.

Transport
=========

- **NAT traversal (site-to-site)** — ``Automatic`` (peer'lar orasida NAT
  bo'lsagina trafik UDP'ga o'raladi) yoki ``Always use UDP 4500``. Remote
  Access har doim UDP ishlatadi.
- **Fragmentation** — ``On``, ``Accept from peers only`` yoki ``Off``.
  Sertifikatlar sababli kattalashgan kalit almashinuvi xabarlarini bo'ladi.
  Peer bilan muammo bo'lmasa yoqilgan qoldiring.
- **MOBIKE** — mijozga tarmoqni almashtirganda (masalan, Wi-Fi'dan mobil
  internetga) qayta ulanmasdan davom etish imkonini beradi.

Remote-access defaults
======================

Yangi RA gateway yaratilganda to'ldiriladigan standart qiymatlar (mavjud
gateway'lar o'zgarmaydi):

- **Default virtual-IP pool** — standart manzillar hovuzi (masalan,
  ``10.10.10.0/24``).
- **Default DNS** — standart DNS (**Cloudflare**, **Google**, **Quad9**
  tezkor tugmalari).

O'zgarishlarni **Save** tugmasi bilan saqlang; **Reset to defaults** —
zavod qiymatlariga qaytarish.

.. tip::

   Agar barcha peer'lar zamonaviy bo'lsa, **Modern** profilini tanlang.
   Eski uskunalar bilan muammo bo'lsa, avval **Compatible** yoki **Widely
   compatible** ni sinab ko'ring; **Legacy** ni faqat oxirgi chora sifatida
   ishlating.
