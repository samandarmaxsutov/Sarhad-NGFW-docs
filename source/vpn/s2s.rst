==========================================
Site-to-Site VPN (Ofislararo tunnel)
==========================================

Site-to-Site (S2S) VPN ikki ofis tarmog'ini internet orqali doimiy, shifrlangan
IKEv2 tunnel bilan bog'laydi. Har ikki tarmoqdagi qurilmalar bir-biri bilan
xuddi bitta lokal tarmoqdagidek ishlaydi. Bu bo'limga o'tish uchun chap
menyudan **VPN → Site-to-Site** bo'limini tanlang (``/vpn/s2s``).

.. image:: /_static/img/vpn_s2s.png
   :alt: Site-to-Site VPN sahifasi
   :align: center
   :width: 100%

Tunnellar jadvali
=================

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Ustun
     - Tavsifi
   * - **Name**
     - Tunnel nomi.
   * - **Peer**
     - Masofaviy gateway manzili.
   * - **Auth**
     - Autentifikatsiya usuli: ``psk``, ``rsa`` yoki ``ecdsa``.
   * - **Subnets**
     - Mahalliy va masofaviy tarmoqlar (masalan,
       ``192.168.51.0/24 ↔ 10.10.10.0/24``).
   * - **Status**
     - Tunnel holati: ``Up`` yoki ``Down``.
   * - **Enabled**
     - Tunnelni yoqish/o'chirish.
   * - **Actions**
     - Tahrirlash, masofaviy tomon uchun konfiguratsiyani ko'rish/nusxalash
       va o'chirish.

Yangi tunnel yaratish
=====================

**New Tunnel** tugmasini bosing:

.. image:: /_static/img/s2s_add.png
   :alt: Yangi S2S tunnel yaratish
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Maydon
     - Tavsifi
   * - **Name** \*
     - Tunnel nomi: ``A–Z``, ``0–9``, ``._-`` (64 belgigacha). IKE ulanish
       nomi sifatida ishlatiladi.
   * - **Auth** \*
     - ``Pre-shared key`` (umumiy kalit), ``RSA certificate`` yoki
       ``ECDSA certificate``.
   * - **Enabled**
     - Tunnelni yaratilishi bilan yoqish.
   * - **Remote gateway(s)** \*
     - Masofaviy tomonning ommaviy IP manzili yoki domen nomi. Zaxira
       (failover) uchun har qatorda bittadan bir nechta manzil kiritish mumkin.
   * - **Listen on (this side)**
     - VPN tinglaydigan WAN interfeysi. ``Any interface (recommended)`` —
       ko'pchilik holatlar uchun mos.
   * - **Pre-shared key** \*
     - Umumiy kalit — ikkala tomonda bir xil bo'lishi kerak, kamida 16 belgi.
       (Sertifikat tanlanganda uning o'rniga sertifikat maydonlari chiqadi —
       qarang: :doc:`/vpn/authorities`.)
   * - **Local subnets** \*
     - Shu gateway ortidagi tarmoqlar, har qatorda bitta CIDR.
   * - **Remote subnets** \*
     - Masofaviy tomon ortidagi tarmoqlar, har qatorda bitta CIDR.
   * - **Crypto profile**
     - ``Recommended (use VPN Settings defaults)`` — global sozlamalardan
       foydalanish (tavsiya etiladi). Boshqa variantlar: *Modern only*,
       *Compatible*, *Widely compatible*, *Legacy* (xavfsiz emas) yoki
       *Custom* — proposal va vaqtlarni qo'lda tanlash.

**Show advanced** orqali qo'shimcha parametrlar (IKE identifikatorlari,
DPD, vaqtlar va h.k.) ochiladi. **Create** tugmasini bosing.

Masofaviy tomonni sozlash
=========================

Masofaviy tomonda ham ko'zgu (mirror) konfiguratsiya bo'lishi kerak:

- **Remote gateway** — shu firewall'ning WAN manzili.
- **Local / Remote subnets** — o'rinlari almashtirilgan.
- **Pre-shared key** va **Crypto profile** — bir xil.

Agar masofaviy tomon ham Sarhad NGFW bo'lsa, tunnel qatoridagi amal orqali
tayyor konfiguratsiyani ko'rib, **Copy** tugmasi bilan nusxalash mumkin.

Muammolarni bartaraf etish
==========================

Tunnel ``Down`` holatida qolsa:

- Firewall'ning internetga chiqishi borligini va masofaviy gateway manzili
  to'g'riligini tekshiring.
- Masofaviy tomonda UDP **500** va **4500** portlari ochiq ekanligiga ishonch
  hosil qiling.
- Ikkala tomonda kalit, tarmoqlar va crypto profili mosligini tekshiring.
- :doc:`/system/diagnostics` sahifasidagi **Health** tabi (*the other side
  does not respond* kabi xabarlar) va :doc:`/logs/logs` dagi **VPN Logs**
  jurnali sababni aniqlashga yordam beradi.

.. note::

   Tunnel orqali o'tadigan trafik ham firewall qoidalariga bo'ysunadi.
   VPN interfeysi (``ipsec0``) uchun kerakli ruxsat qoidalari mavjudligini
   tekshiring (qarang: :doc:`/policies/acl`).
