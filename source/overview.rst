============================
Tezkor boshlash
============================

Sarhad NGFW — yuqori unumdorlikka ega yangi avlod tarmoq xavfsizlik devori.
Barcha sozlamalar HTTPS veb-interfeysi (``https://<ip>:8443``) orqali
boshqariladi. Bu bo'lim qurilmani birinchi marta ishga tushirish uchun
asosiy qadamlarni ketma-ket ko'rsatadi.

Birinchi sozlash qadamlari
==========================

1. Qurilmaga ulanish
--------------------

Qurilma birinchi marta yoqilganda boshqaruv (MGMT) interfeysiga IP manzil
berish kerak. Buni qurilmaga ulangan fizik konsol (monitor/klaviatura)
orqali **Sarhad-Guard Console** menyusida bajaring.

.. image:: /_static/img/console.png
   :alt: Sarhad-Guard Console
   :align: center
   :width: 100%

Menyu yuqorisida joriy holat ko'rsatiladi: boshqaruv interfeysi nomi va MAC
manzili (**Management interface**), uning IP manzili (**IPv4 address**) va
veb-panel manzili (**Web UI**). Kerakli amal raqamini kiritib **Enter** ni
bosing:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Menyu bandi
     - Vazifasi
   * - **1) Set static IP / mask / gateway**
     - Boshqaruv interfeysiga statik IP manzil, tarmoq niqobi va shlyuzni
       qo'lda berish.
   * - **2) Use DHCP**
     - Boshqaruv interfeysi manzilni tarmoqdagi DHCP serverdan avtomatik
       oladi.
   * - **3) Choose management interface**
     - Qaysi fizik interfeys boshqaruv (MGMT) interfeysi bo'lishini tanlash.
   * - **4) Show status**
     - Joriy tarmoq holatini ko'rsatish.
   * - **5) Reboot**
     - Qurilmani qayta yuklash.

So'ngra shu tarmoqdagi kompyuter brauzeridan **Web UI** qatorida
ko'rsatilgan manzilni oching:

.. code-block:: text

   https://<mgmt-ip>:8443

.. tip::

   Agar veb-panel manzili noto'g'ri o'zgartirilib, ulanish yo'qolsa, shu
   konsol menyusi orqali boshqaruv IP manzilini qayta sozlash mumkin.

2. Litsenziyani faollashtirish
------------------------------

Litsenziya o'rnatilmagan bo'lsa, tizim avtomatik ``/license`` sahifasini
ko'rsatadi. Qurilmaning **Machine ID** sini nusxalab, yetkazib beruvchidan
litsenziya kalitini oling va uni faollashtiring.

Batafsil: :doc:`/introduction/licensing`.

3. Tizimga kirish va parolni almashtirish
-----------------------------------------

Standart hisob (``root`` / ``admin123`` yoki ``admin`` / ``admin123``)
bilan kiring. Birinchi kirishda tizim boshlang'ich parolni almashtirishni
talab qiladi — **root va admin parollarini darhol o'zgartiring**.

Batafsil: :doc:`/introduction/login`, :doc:`/system/administration`.

4. Interfeys va zonalarni sozlash
---------------------------------

**Network → Interfaces** sahifasida tarmoq interfeyslariga zona
(WAN / LAN / DMZ) tayinlang va IP manzillarni bering. WAN — internet tomon,
LAN — ichki tarmoq.

Batafsil: :doc:`/network/interface`.

5. Marshrut, NAT va DHCP
------------------------

- WAN interfeysi DHCP orqali manzil olsa, standart marshrut avtomatik
  qo'shiladi; aks holda **Routes** sahifasida ``0.0.0.0/0`` marshrutini
  qo'lda qo'shing.
- WAN orqali chiquvchi trafik uchun manba NAT (SNAT) avtomatik qo'llaniladi.
- Ichki mijozlarga manzil tarqatish uchun **DHCP** scope yarating.

Batafsil: :doc:`/network/routing`, :doc:`/network/nat`, :doc:`/network/dhcp`.

6. Firewall qoidalari
---------------------

Zonalar o'rtasidagi asosiy qoidalar (built-in zone rules) avtomatik
yaratiladi: LAN'dan internetga chiqishga ruxsat beriladi, kutilmagan kiruvchi
trafik bloklanadi. Qo'shimcha cheklov yoki ruxsatlarni **Firewall Policies**
sahifasida yarating va **Apply Rules** tugmasi bilan kuchga kiriting.

Batafsil: :doc:`/policies/acl`, :doc:`/policies/objects`.

7. Qo'shimcha xizmatlar (ixtiyoriy)
-----------------------------------

Asosiy tarmoq ishlaganidan so'ng kerakli qo'shimcha funksiyalarni yoqing:

- Hujumlarni aniqlash va oldini olish: :doc:`/security/ids`
- Shifrlangan trafikni tekshirish: :doc:`/security/tls-interception`
- Domenlar bo'yicha bloklash: :doc:`/security/dns-filter`
- Masofaviy xodimlar va filiallar uchun VPN: :doc:`/vpn/overview`

8. Holatni tekshirish
---------------------

**System → Diagnostics** sahifasidagi **Health** tabi tizimning barcha
qismlari ishlayotganini ko'rsatadi va muammolarni tuzatish bo'yicha maslahat
beradi. Batafsil: :doc:`/system/diagnostics`.

Qo'llanma tuzilishi
====================

Qo'llanma bo'limlari veb-interfeysning chap menyusi tartibida joylashgan:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Bo'lim
     - Mazmuni
   * - **Kirish**
     - Litsenziya, tizimga kirish va Dashboard.
   * - **Network**
     - Interfeyslar, marshrutlash, NAT, DHCP, DNS.
   * - **Firewall Policies**
     - Firewall qoidalari, manzil va xizmat obyektlari, MAC filtr, ABF,
       trafik cheklash (Policer), Flow Monitoring.
   * - **Security Profiles**
     - IDS/IPS, SSL/TLS tekshiruvi, DNS filtrlash, tekshiruv sertifikatlari.
   * - **VPN**
     - Umumiy ko'rinish, Site-to-Site, Remote Access, PKI va sozlamalar.
   * - **System**
     - Administration (umumiy sozlamalar, foydalanuvchilar, vaqt, texnik
       xizmat) va Diagnostics.
   * - **Logs**
     - Trafik, URL, DNS, VPN, IDS/IPS va tizim jurnallari hamda jurnal
       sozlamalari.

.. note::

   Sozlamalar **avtomatik saqlanadi**: har bir o'zgarish (**Save**, **Apply**
   yoki **Create** bosilganda) qurilma diskiga yoziladi va qayta yuklangandan
   keyin ham saqlanib qoladi. Alohida "konfiguratsiyani saqlash" amali talab
   qilinmaydi. Faqat firewall qoidalari uchun o'zgarishlarni kuchga kiritish
   maqsadida **Apply Rules** ni bosish kerak (qarang: :doc:`/policies/acl`).

.. tip::

   Konfiguratsiyaning zaxira nusxasini muntazam oling: chap pastki
   burchakdagi foydalanuvchi menyusidan **Download configuration** ni
   tanlang. Kerak bo'lganda uni **Restore from file** orqali tiklash mumkin
   (qarang: :doc:`/introduction/dashboard`).
