==================================================
Manbaga asoslangan marshrutlash (ABF)
==================================================

ABF (Access-Based Forwarding) — siyosatga asoslangan marshrutlash
(policy-based routing). Oddiy marshrutlash faqat manzil (destination) IP'ga
qarab yo'l tanlaydi; ABF esa trafikni boshqa belgilari (manba, manzil,
xizmat) bo'yicha tanlab, uni maxsus keyingi tugunga (next-hop) yo'naltiradi.
Ushbu bo'limga o'tish uchun chap menyudan **Firewall Policies → ABF**
bo'limini tanlang (``/abf``).

.. image:: /_static/img/abf.png
   :alt: ABF sahifasi
   :align: center
   :width: 100%

Qachon ishlatiladi
==================

- Ma'lum bir tarmoq yoki foydalanuvchilar trafigini boshqa kanal (masalan,
  ikkinchi internet provayder) orqali yuborish.
- Ayrim ilovalar trafigini alohida yo'nalishga ajratish.

ABF ikki bosqichda sozlanadi
============================

1. **ACL Match Rules** — qaysi trafikni tanlash kerakligini aniqlaydi.
2. **ABF Policies** — tanlangan trafikni qayerga (next-hop) yo'naltirishni
   belgilaydi va interfeysga biriktiradi.

1-bosqich: ACL Match Rule yaratish
==================================

**Create ACL** tugmasini bosing:

.. image:: /_static/img/abf_acl_add.png
   :alt: ABF uchun ACL yaratish
   :align: center
   :width: 100%

1. **ACL Name** — nom kiriting (masalan, ``match-guest-lan``).
2. **Rules** bo'limida **Add Rule** orqali bir yoki bir nechta qoida qo'shing:

   .. list-table::
      :header-rows: 1
      :widths: 25 75

      * - Maydon
        - Tavsifi
      * - **PERMIT / DENY**
        - ``PERMIT`` — mos trafik ABF orqali yo'naltiriladi; ``DENY`` — mos
          trafik ABF'dan chiqarib tashlanadi (odatdagidek marshrutlanadi).
      * - **Source**
        - Manba: ``any``, CIDR yoki manzil obyekti.
      * - **Destination**
        - Manzil: ``any``, CIDR yoki manzil obyekti.
      * - **Service**
        - Xizmat: ``any`` yoki xizmat obyekti.
      * - **Src Port(s)**
        - Manba port(lar)i (ixtiyoriy).

3. **Save ACL** tugmasini bosing.

2-bosqich: ABF Policy yaratish
==============================

**Create Policy** tugmasini bosing:

.. image:: /_static/img/abf_policy_add.png
   :alt: ABF siyosatini yaratish
   :align: center
   :width: 100%

- **ACL (traffic to match)** — yuqorida yaratilgan ACL.
- **Next-Hop IP** — mos trafik yo'naltiriladigan keyingi tugun manzili
  (masalan, ``10.10.0.1``).
- **Apply to Interface (input)** — siyosat qo'llaniladigan interfeys
  (kiruvchi yo'nalishda).
- **Priority** — bir interfeysda bir nechta siyosat bo'lganda tartib:
  kichik raqam — yuqori ustuvorlik.

**Create & Apply** tugmasini bosing. Siyosat darhol kuchga kiradi va
**ABF Policies** jadvalida ACL, Next-Hop, interfeys va ustuvorlik bilan
ko'rsatiladi.

.. note::

   ABF tanlangan trafikni odatiy marshrutlash jadvalini chetlab o'tib,
   ko'rsatilgan next-hop'ga yuboradi. Next-hop manzili tegishli interfeys
   orqali yetib boradigan ishlaydigan manzil ekanligiga ishonch hosil qiling.
   Butun zona trafigini bitta WAN'ga biriktirish uchun interfeysning
   **Preferred WAN egress** sozlamasi soddaroq yechim bo'lishi mumkin
   (qarang: :doc:`/network/interface`).
