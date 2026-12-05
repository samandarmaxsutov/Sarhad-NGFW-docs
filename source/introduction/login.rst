==============
Tizimga kirish
==============

Sarhad NGFW boshqaruvi veb-brauzer orqali amalga oshiriladi. Kirish sahifasi
manzili:

.. code-block:: text

   https://<mgmt-ip>:8443/login

Masalan: ``https://192.168.255.240:8443/login``

.. image:: /_static/img/login_page.png
   :alt: Kirish sahifasi
   :align: center
   :width: 100%

Kirish tartibi
==============

1. **Username** maydoniga foydalanuvchi nomini kiriting.
2. **Password** maydoniga parolni kiriting.
3. **Sign In** tugmasini bosing.

Muvaffaqiyatli kirishdan so'ng :doc:`/introduction/dashboard` sahifasi
ochiladi. Har bir kirish (muvaffaqiyatli yoki muvaffaqiyatsiz) **System Logs**
jurnalida qayd etiladi (qarang: :doc:`/logs/logs`).

Standart hisoblar
=================

Tizimda standart holatda ikkita hisob yaratiladi. Ikkalasining ham
boshlang'ich paroli bir xil:

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Foydalanuvchi nomi
     - Parol
     - Rol
   * - ``root``
     - ``admin123``
     - root (to'liq huquq, foydalanuvchilarni boshqarish)
   * - ``admin``
     - ``admin123``
     - admin (firewall konfiguratsiyasi)

``readonly`` rolidagi hisoblar standart holda yaratilmaydi — ularni root yoki
admin qo'lda qo'shadi (qarang: :doc:`/system/administration`).

.. warning::

   Birinchi kirishda tizim **boshlang'ich parolni almashtirishni** talab
   qiladi. **Ikkala** hisobning (``root`` va ``admin``) standart parolini
   darhol o'zgartiring — aks holda tizim jiddiy xavf ostida qoladi.

Brauzer sertifikat ogohlantirishi
=================================

Boshqaruv paneli qurilmaning o'z CA'si imzolagan sertifikat bilan ishlaydi,
shuning uchun brauzer birinchi marta ogohlantirish ko'rsatadi. Buni bartaraf
qilish uchun **System → Administration → General** tabidagi
**Download CA certificate** tugmasi orqali CA sertifikatini yuklab oling va
uni boshqaruv kompyuterlariga ishonchli sertifikat sifatida o'rnating
(qarang: :doc:`/system/administration`).

Foydalanuvchi rollari
=====================

**root**
   Barcha huquqlarga ega: tizimni to'liq boshqarish, konfiguratsiyani
   o'zgartirish, foydalanuvchilar va litsenziyani boshqarish.

**admin**
   Konfiguratsiyani ko'rish va o'zgartirish huquqiga ega. Ayrim tizim
   darajasidagi amallar (masalan, boshqa admin hisoblarini boshqarish)
   faqat root uchun.

**readonly**
   Faqat ko'rish huquqi: tizim holati, statistika va hisobotlarni ko'radi,
   lekin sozlamalarni o'zgartira olmaydi.

Sessiya muddati
===============

Faolsizlik va maksimal sessiya davomiyligi **Administration → General**
tabidagi **Sign-in sessions** bo'limida sozlanadi. Belgilangan vaqt o'tgach
tizim qayta kirishni so'raydi.

Tizimdan chiqish
================

Chap pastki burchakdagi foydalanuvchi nomini bosing va menyudan
**Sign Out** ni tanlang.
