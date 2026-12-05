=================================
Tizim boshqaruvi (Administration)
=================================

Bu sahifada boshqaruv konsolining umumiy sozlamalari, foydalanuvchi
hisoblari, sana va vaqt hamda texnik xizmat amallari jamlangan. Bu bo'limga
o'tish uchun chap menyudan **System → Administration** bo'limini tanlang
(``/administration``).

Sahifa to'rt tabdan iborat: **General**, **Users**, **Date & time** va
**Maintenance**.

General tabi
============

.. image:: /_static/img/admin_general.png
   :alt: Administration — General
   :align: center
   :width: 100%

Sign-in sessions (sessiyalar)
-----------------------------

- **Sign out when idle** — shuncha daqiqa faolsizlikdan so'ng tizimdan
  avtomatik chiqarish. ``0`` — o'chirilgan.
- **Always sign out after** — sessiya faol bo'lsa ham shuncha soatdan so'ng
  chiqarish.

Web access (veb-kirish)
-----------------------

- **HTTPS port** — boshqaruv paneli porti (standart ``8443``).
- **Reach the internet through the WAN** — boshqaruv portida shlyuz bo'lmasa,
  yangilanishlar va vaqt sinxronizatsiyasi uchun internetga WAN orqali
  chiqish.

Certificate (boshqaruv sertifikati)
-----------------------------------

Boshqaruv paneli qurilmaning o'z CA'si imzolagan sertifikat bilan ishlaydi.

- **Download CA certificate** — firewall CA sertifikatini yuklab olish. Uni
  boshqaruv kompyuterlariga bir marta o'rnating (yoki guruh siyosati orqali
  tarqating) — shundan so'ng brauzer ogohlantirish ko'rsatmaydi, sertifikat
  yangilanganda yoki boshqaruv manzili o'zgarganda ham. **How to install it**
  bo'limida operatsion tizimlar bo'yicha yo'riqnoma bor:

  - *Windows* — faylni oching → **Install Certificate** → **Local Machine** →
    *Trusted Root Certification Authorities*;
  - *macOS* — faylni oching, *System* keychain'ga qo'shing va ishonchli deb
    belgilang;
  - *Linux* — faylni ``/usr/local/share/ca-certificates/`` ga nusxalab
    ``update-ca-certificates`` ni ishga tushiring;
  - *Firefox* — o'z sertifikat omboridan foydalanadi: **Settings → Privacy &
    Security → View Certificates → Import**.
- **Valid for** — sertifikat amal qiladigan manzillar (masalan,
  ``192.168.255.240, 127.0.0.1, localhost``).
- **Issued by**, **Expires** (avtomatik yangilanadi), **Fingerprint
  (SHA-256)** — sertifikat ma'lumotlari.
- **Issue a new certificate** — yangi sertifikat chiqarish;
  **Upload your own** — o'z sertifikatingizni yuklash: **Certificate** va
  **Private key** PEM fayllarini tanlab **Install** ni bosing (sertifikat
  oraliq sertifikatlarni ham o'z ichiga olishi mumkin).

O'zgarishlarni **Save** bilan saqlang; **Restore defaults** — standart
qiymatlarga qaytarish.

Users tabi
==========

.. image:: /_static/img/admin_users.png
   :alt: Administration — Users
   :align: center
   :width: 100%

**Accounts** jadvalida boshqaruv paneliga kirish huquqiga ega hisoblar
ko'rsatiladi: **Username**, **Role**, **Permissions**, **Updated** va
**Actions**. O'ng yuqorida ko'rinadigan hisoblar soni (masalan,
``2 VISIBLE USERS``) ko'rsatiladi. Joriy sessiya hisobi *Current session*
deb belgilanadi. Yuqoridagi rasm ``root`` hisobidagi ko'rinishni aks
ettiradi.

Rollar va ko'rinish
-------------------

.. list-table::
   :header-rows: 1
   :widths: 18 42 40

   * - Rol
     - Ruxsatlari
     - Ko'rish darajasi
   * - **root**
     - *Full user-management access* — foydalanuvchilarni to'liq boshqarish:
       hisob yaratish, tahrirlash, o'chirish, nom va parollarni o'zgartirish.
     - Barcha hisoblarni ko'radi.
   * - **admin**
     - *Firewall configuration access only* — firewall konfiguratsiyasini
       boshqarish. Faqat ``readonly`` hisoblar yarata oladi.
     - Faqat ``readonly`` hisoblarni ko'radi.
   * - **readonly**
     - Faqat ko'rish: holat va sozlamalarni ko'radi, o'zgartira olmaydi.
     - Foydalanuvchilar ro'yxatini ko'rmaydi.

Shu sababli ``admin`` hisobida ro'yxat bo'sh bo'lishi mumkin
(``0 VISIBLE USERS``) — u ``root`` va boshqa ``admin`` hisoblarini ko'rmaydi.
``readonly`` sessiyasida esa *User inventory is not available* xabari
ko'rsatiladi.

Foydalanuvchi qo'shish
----------------------

**Add User** tugmasini bosing — **Create User** paneli ochiladi:

.. image:: /_static/img/admin_user_add.png
   :alt: Yangi foydalanuvchi yaratish
   :align: center
   :width: 100%

- **Role** — ``Admin`` yoki ``Read-only`` (``admin`` hisobi faqat
  ``Read-only`` yarata oladi).
- **Username** — kirish nomi.
- **Password** — parol.

**Create** tugmasini bosing.

Foydalanuvchini tahrirlash va o'chirish
---------------------------------------

Hisob qatoridagi **Actions** tugmalari orqali uni tahrirlash (rol, nom,
yangi parol) yoki o'chirish mumkin. Parol maydoni bo'sh qoldirilsa, joriy
parol o'zgarmaydi. ``root`` hisobi jadvalda tahrirlanmaydi
(*Managed from root panel*).

Root parolini o'zgartirish
--------------------------

``root`` o'z parolini yuqoridagi **Change Root Password** tugmasi orqali
o'zgartiradi. Bu tugma faqat ``root`` hisobida ko'rinadi.

.. warning::

   So'nggi **root** hisobini o'chirib qo'ymang — aks holda tizimni to'liq
   boshqarish imkoniyatini yo'qotasiz.

Xavfsizlik tavsiyalari
----------------------

- Standart parollarni (``admin123``) birinchi kirishdayoq o'zgartiring.
- Kamida 12 belgili, harf, raqam va maxsus belgilar aralash parollardan
  foydalaning.
- Har bir xodimga alohida hisob bering; ko'rish kifoya qilsa, ``readonly``
  rolini tanlang.
- Kirishlar :doc:`/logs/logs` dagi **System Logs** jurnalida qayd etiladi —
  muvaffaqiyatsiz urinishlarni muntazam tekshiring.

Date & time tabi
================

.. image:: /_static/img/admin_time.png
   :alt: Administration — Date & time
   :align: center
   :width: 100%

Yuqorida joriy vaqt, sana, vaqt mintaqasi (**Timezone**), sinxronizatsiya
holati (**Synchronization**) va vaqt manbai (**Time source**, masalan
``ntp.ubuntu.com``) ko'rsatiladi.

- **Timezone** — mintaqa/shahar (masalan, ``Asia/Tashkent`` yoki
  ``Asia/Samarkand``). Jurnallardagi vaqt belgilari va konsol soati shu
  mintaqaga amal qiladi. Yozib qidirish mumkin. **Apply** bilan qo'llang.
- **Network time (NTP)** — NTP sinxronizatsiyasini yoqish. **Servers**
  maydoniga har qatorda bitta server nomi yoki IP yozing (tartib bilan
  sinab ko'riladi). Bo'sh qoldirilsa, standart serverlar ishlatiladi.
  **Apply** bilan qo'llang.
- **Set manually** — vaqtni qo'lda o'rnatish (faqat NTP o'chirilganda):
  **Date** va **Time** ni kiriting yoki **Use this computer's time** ni
  bosing, so'ng **Set time**.

.. note::

   Vaqtning katta sakrashi faol sessiyalarni tugatishi va trafik
   grafiklarida uzilish qoldirishi mumkin. To'g'ri vaqt jurnallar,
   sertifikatlar va VPN uchun muhim — NTP'ni yoqilgan holda saqlang.

Maintenance tabi
================

.. image:: /_static/img/admin_maint.png
   :alt: Administration — Maintenance
   :align: center
   :width: 100%

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Amal
     - Tavsifi
   * - **Restart services**
     - Trafikni qayta ishlash xizmatlari va veb-interfeysni qayta ishga
       tushiradi (**Restart**).
   * - **Reboot the firewall**
     - Butun qurilmani qayta yuklaydi (**Reboot**).
   * - **Reset configuration**
     - Konfiguratsiyani zavod sozlamalariga qaytaradi (**Reset**). Jurnallar
       va hisoblar saqlanib qoladi.

**Reset** bosilganda **Confirm factory reset** oynasi ochiladi:

- **Reset configuration** — faqat konfiguratsiya tiklanadi; jurnallar va
  hisoblar saqlanadi.
- **Full reset** — bundan tashqari foydalanuvchi hisoblari va boshqaruv
  manzili ham standart holatga qaytadi (standart ``root`` / ``admin`` hisoblari va MGMT
  manzili). Shundan so'ng qurilmaga konsol orqali qayta ulanish kerak
  bo'lishi mumkin.
- Tasdiqlash uchun **Your password** maydoniga parolingizni kiriting va
  **I understand this cannot be undone** belgisini qo'ying.

.. warning::

   Har uchala amal ham trafikni vaqtincha uzadi. **Reset configuration**
   dan oldin foydalanuvchi menyusidagi **Download configuration** orqali
   zaxira nusxa oling (qarang: :doc:`/introduction/dashboard`).
