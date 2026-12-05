===========================================
SSL / TLS trafigini tekshirish
===========================================

Bugungi kunda internet trafigining katta qismi shifrlangan (HTTPS/TLS).
Bu xavfsizlikni oshiradi, biroq zararli dasturlar ham o'z aloqasini shu
shifr ostida yashirishi mumkin. **SSL / TLS Inspection** (Traffic inspection)
funksiyasi tanlangan interfeyslardagi veb-trafikni ochadi — natijada u
filtrlanishi va jurnalga yozilishi mumkin. Bu bo'limga o'tish uchun chap
menyudan **Security Profiles → SSL / TLS Inspection** bo'limini tanlang
(``/tls-interception``).

.. image:: /_static/img/tls_full.png
   :alt: TLS trafigini tekshirish sahifasi
   :align: center
   :width: 100%

Qanday ishlaydi
===============

1. Mijoz qurilmasi HTTPS sayt bilan bog'lanishga harakat qiladi.
2. Sarhad NGFW bu ulanishni ushlaydi: mijozga o'z CA'si imzolagan sertifikat
   bilan, haqiqiy saytga esa alohida ulanadi.
3. Trafik tizim ichida ochiladi, tekshiriladi va qaytadan shifrlanadi.

Funksiya ishlashi uchun interfeysga **tekshiruv sertifikati** biriktirilgan
va bu CA mijoz qurilmalarida ishonchli sifatida o'rnatilgan bo'lishi shart
(qarang: :doc:`/security/certificates`).

Yoqish va o'chirish
===================

Sahifa yuqorisida holat ko'rsatiladi: **Inspection is on** yoki
**Inspection is off**. **Turn on** / **Turn off** tugmalari bilan
funksiyani yoqing yoki o'chiring.

What to inspect — nimani tekshirish
===================================

- **Network Interfaces** — tekshiriladigan interfeysni tanlab **Add**
  tugmasini bosing. Har bir interfeys uchun **Source subnet** maydoni
  interfeysning to'liq tarmog'i bilan to'ldiriladi; kerak bo'lsa uni bitta
  hostgacha (``/32``) toraytirish mumkin.
- **Intercept Ports** — tekshiriladigan TCP portlar. Port raqamini kiritib
  **Add** ni bosing yoki tayyor ``443``, ``80``, ``8080`` havolalaridan
  foydalaning. Qo'shilgan portlar yorliq ko'rinishida chiqadi (masalan,
  ``80 (HTTP)``, ``443 (HTTPS)``).

Sites to leave alone — istisnolar
=================================

Sertifikatni qattiq tekshiradigan (certificate pinning) bank saytlari va
ilovalar trafik ochilganda ishlamay qoladi. Ularni istisnolarga qo'shing:

- Bitta naqshni maydonga yozib **Add** ni bosing (masalan,
  ``analytics.google.com`` yoki ``/health``).
- Ko'p naqshlarni o'ng tomondagi maydonga har qatorda bittadan yozib
  **Import** ni bosing.

QUIC (HTTP/3)
=============

QUIC — UDP ustida ishlaydigan HTTP/3 protokoli bo'lib, uni odatiy TLS kabi
ochib bo'lmaydi. **QUIC (HTTP/3)** bo'limini oching va bloklanadigan UDP
portlarini qo'shing (odatda ``443``). Bu portlardagi UDP trafik tashlab
yuboriladi va brauzerlar tekshirib bo'ladigan oddiy HTTPS (TCP) ga qaytadi.
Port qo'shilmagan bo'lsa, bo'limda *No QUIC ports blocked* ko'rsatiladi.

O'zgarishlarni kuchga kiritish
==============================

Sozlamalarni o'zgartirgach **Apply** tugmasini bosing. Saqlanmagan
o'zgarishlarni **Reset** bilan bekor qilish mumkin.

Tekshirilgan veb-so'rovlar :doc:`/logs/logs` dagi **URL Logs** jurnalida
ko'rinadi.

.. warning::

   TLS tekshiruvi maxfiylikka ta'sir qiluvchi sezgir funksiya. Uni yoqishdan
   oldin tashkilotingizning xavfsizlik siyosati va qonuniy talablarga rioya
   qilinayotganiga ishonch hosil qiling. Bank va sog'liqni saqlash kabi maxfiy
   saytlarni istisnolarga qo'shish tavsiya etiladi.

.. note::

   Agar :doc:`/system/diagnostics` sahifasi *Inspection engine for "LAN" is
   not running* deb ogohlantirsa, ushbu sahifada funksiyani o'chirib, qayta
   yoqing (**Turn off** → **Turn on**).
