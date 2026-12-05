==========================================
VPN sertifikatlari (Certificates / PKI)
==========================================

Bu bo'limda VPN autentifikatsiyasi uchun ishlatiladigan sertifikat
markazlari (CA) va ular chiqargan server/mijoz sertifikatlari boshqariladi.
Bu bo'limga o'tish uchun chap menyudan **VPN → Certificates (PKI)** bo'limini
tanlang (``/pki/authorities``).

Sahifa ikki tabdan iborat: **Authorities** va **Certificates**.

Asosiy tushunchalar
===================

- **CA (Certificate Authority)** — boshqa sertifikatlarni imzolovchi markaz.
- **Server sertifikati** — VPN gateway o'zini mijozlarga tasdiqlash uchun
  ishlatadi.
- **Mijoz sertifikati** — foydalanuvchi yoki peer'ni identifikatsiya qiladi.
- **CRL** — bekor qilingan sertifikatlar ro'yxati.

Authorities tabi
================

.. image:: /_static/img/pki_authorities.png
   :alt: Sertifikat markazlari
   :align: center
   :width: 100%

**Certificate Authorities** jadvalida **Name**, **Subject**, **Algorithm**,
**Expires** va **CRL #** ko'rsatiladi. Qator amallari: shu CA bilan
sertifikat chiqarish (**+**), CA sertifikatini yuklab olish, CRL'ni yangilash
va o'chirish.

CA yaratish
-----------

**Create Authority** tugmasini bosing:

.. image:: /_static/img/pki_create_ca.png
   :alt: CA yaratish
   :align: center
   :width: 100%

- **Name** \* — ichki identifikator: ``A-Z``, ``a-z``, ``0-9``, ``._-``
  (64 belgigacha).
- **Key algorithm** — ``ECDSA P-384 (recommended)``, ``ECDSA P-256``,
  ``RSA 3072`` yoki ``RSA 2048``.
- **Common Name** \* — CA nomi.
- **Validity (days)** — amal qilish muddati.
- **Country**, **Organization**, **State / Province**, **Locality**,
  **Organizational Unit** — ixtiyoriy.

**Create** tugmasini bosing. Tashqi CA'dan foydalanish uchun **Import CA**
tugmasi mavjud.

Certificates tabi
=================

.. image:: /_static/img/pki_certs.png
   :alt: Chiqarilgan sertifikatlar
   :align: center
   :width: 100%

**Issued Certificates** jadvalida **Type** (server/client), **Common Name**,
**Signer CA**, **SANs**, **Expires** va **Status** ko'rsatiladi. Ro'yxatni
turi bo'yicha filtrlash mumkin. Tashqi sertifikat uchun **Import certificate**
tugmasi mavjud.

Sertifikat chiqarish
--------------------

**Issue Certificate** tugmasini bosing:

.. image:: /_static/img/pki_issue.png
   :alt: Sertifikat chiqarish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Maydon
     - Tavsifi
   * - **Type** \*
     - ``Server (for IKE gateway)`` yoki ``Client (for a user / peer)``.
       Server sertifikatlari VPN dvigateli talab qiladigan *serverAuth* va
       *ikeIntermediate* EKU'larini o'z ichiga oladi.
   * - **Signed by** \*
     - Sertifikatni imzolaydigan CA.
   * - **Key algorithm**
     - ECDSA P-384/P-256 yoki RSA 3072/2048.
   * - **Common Name** \*
     - Xost nomi ko'rinishidagi nom. Server uchun mijozlar ulanadigan nomga
       mos bo'lishi kerak; mijoz uchun foydalanuvchini identifikatsiya qiladi.
   * - **Validity (days)**
     - Amal qilish muddati.
   * - **DNS SANs**
     - Har qatorda bitta xost nomi. Mijozlar ulanishi mumkin bo'lgan barcha
       nomlar shu yerda bo'lishi shart.
   * - **IP SANs**
     - Har qatorda bitta IP. Mijozlar IP orqali ulansa majburiy — aks holda
       iOS/macOS sertifikatni rad etadi.
   * - **Country / Organization**
     - Ixtiyoriy.

**Issue** tugmasini bosing.

Tipik ketma-ketlik
==================

1. CA yarating (masalan, ``ra-ca-cert``).
2. Shu CA bilan **Server** sertifikat chiqaring: Common Name va DNS/IP
   SANs'ga VPN'ning ommaviy nomi va WAN IP manzilini kiriting.
3. :doc:`/vpn/ra` da gateway yaratishda shu server sertifikatini tanlang.
4. Sertifikat bilan ishlaydigan S2S tunnel uchun ikkala tomonda ham mos
   sertifikatlar kerak bo'ladi (qarang: :doc:`/vpn/s2s`).

.. note::

   TLS tekshiruvi uchun sertifikatlar alohida sahifada boshqariladi
   (qarang: :doc:`/security/certificates`).
