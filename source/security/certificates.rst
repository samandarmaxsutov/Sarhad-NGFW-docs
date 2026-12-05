==================================================
Tekshiruv sertifikatlari (Inspection Certificates)
==================================================

Bu sahifa TLS trafigini tekshirish (:doc:`/security/tls-interception`) va
DNS blok sahifasi uchun ishlatiladigan CA sertifikatlarini boshqaradi.
Sertifikat yaratiladi (yoki yuklanadi) va interfeyslarga biriktiriladi.
Bu bo'limga o'tish uchun chap menyudan
**Security Profiles → Inspection Certificates** bo'limini tanlang
(``/certificates``).

.. image:: /_static/img/certificates.png
   :alt: Tekshiruv sertifikatlari sahifasi
   :align: center
   :width: 100%

.. note::

   VPN ulanishlari uchun CA va server/mijoz sertifikatlari alohida sahifada
   boshqariladi (qarang: :doc:`/vpn/authorities`).

**Certificates** jadvalida har bir sertifikat uchun **Name**,
**Subject (CN)**, **Valid until** (amal qilish muddati) va **Attached to**
(qaysi interfeyslarga biriktirilgani) ko'rsatiladi.

1-qadam: Sertifikat yaratish yoki yuklash
=========================================

Yangi CA yaratish
-----------------

**Add certificate** tugmasini bosing:

.. image:: /_static/img/cert_add.png
   :alt: Sertifikat yaratish oynasi
   :align: center
   :width: 100%

- **Name** \* — sertifikat nomi.
- **Common Name (CN)** \* — sertifikat egasining nomi (masalan,
  ``Sarhad Inspection CA``).
- **Country** (2 harf), **State / Province**, **Locality**,
  **Organization**, **Organizational Unit** — ixtiyoriy ma'lumotlar.
- **Validity (days)** — amal qilish muddati (kunlarda).

**Create** tugmasini bosing.

Mavjud CA'ni yuklash
--------------------

**Upload CA bundle** bo'limida:

1. **Certificate name** — nom bering.
2. **PEM file (certificate + private key)** — sertifikat va maxfiy kalitni
   o'z ichiga olgan PEM faylni tanlang.
3. **Upload** tugmasini bosing.

Mijozlar uchun CA yaratish va yuklash bo'yicha qo'llanma
**How to create and upload a CA (for clients)** havolasida keltirilgan.

2-qadam: Sertifikatni interfeyslarga biriktirish
================================================

**Attach certificate to LAN interfaces** jadvalida har bir interfeys
(masalan, ``LAN``, ``ipsec0``) uchun ro'yxatdan kerakli sertifikatni tanlang
(``— None —`` — biriktirilmagan) va **Save attachments** tugmasini bosing.

Biriktirilgan interfeyslar yuqoridagi jadvalning **Attached to** ustunida
ko'rinadi.

3-qadam: CA'ni mijoz qurilmalariga o'rnatish
============================================

Tekshiruv ishlashi uchun CA sertifikatining **ochiq qismini** (maxfiy kalitni
emas!) barcha mijoz qurilmalariga **ishonchli (trusted)** sifatida o'rnating.
Aks holda foydalanuvchilar brauzerda sertifikat xatoliklarini ko'radi.
Domen tarmog'ida buni guruh siyosati (Group Policy) orqali barcha
kompyuterlarga tarqatish qulay.

.. warning::

   CA'ning maxfiy kaliti juda muhim: u tushib qolsa, tajovuzkor sizning
   foydalanuvchilaringiz uchun ishonchli soxta sertifikatlar yarata oladi.
   PEM faylni xavfsiz saqlang va uni hech kimga yubormang.
