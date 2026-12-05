================
Dashboard oynasi
================

Tizimga muvaffaqiyatli kirgandan so'ng siz avtomatik ravishda **Dashboard**
sahifasiga (``/``) o'tasiz. Bu — boshqaruv panelining bosh sahifasi bo'lib,
qurilmaning umumiy holatini va tarmoq faoliyatini bir qarashda ko'rish imkonini
beradi. Dashboard **vidjetlar** (widgets) dan tashkil topgan va ularni
o'zingizga moslab joylashtirishingiz mumkin.

.. image:: /_static/img/dashboard_full.png
   :alt: Dashboard
   :align: center
   :width: 100%

Vaqt oralig'i va joylashuv
==========================

Sahifa yuqorisida quyidagi boshqaruv elementlari bor:

- **Add widget** — yashirilgan vidjetlarni qaytadan qo'shish (masalan,
  *Intrusion alerts*, *VPN*, *Critical problems*, *System Information*).
- **Reset layout** — vidjetlar joylashuvini standart holatga qaytarish.
- **Live (5m) / 1h / 24h / 7d / 30d** — grafiklar ko'rsatadigan vaqt oralig'i.
  *Live* rejimida oxirgi 5 daqiqa real vaqtda yangilanib turadi.

Har bir vidjetning o'ng yuqori burchagidagi menyu (≡) orqali uni yashirish
(**Hide widget**) mumkin. **Open page** havolasi tegishli batafsil sahifani
ochadi.

.. image:: /_static/img/dashboard_add_widget.png
   :alt: Vidjet qo'shish menyusi
   :align: center
   :width: 100%

Vidjetlar
=========

.. list-table::
   :header-rows: 1
   :widths: 28 72

   * - Vidjet
     - Nimani ko'rsatadi
   * - **Throughput**
     - Interfeyslar bo'yicha o'tkazuvchanlik (bit/s) grafigi; ↓ qabul
       qilingan, ↑ yuborilgan. Ro'yxatdan bitta interfeysni yoki
       *All Interfaces* ni tanlash mumkin.
   * - **Packet Rate**
     - Interfeyslar bo'yicha paketlar tezligi (pps).
   * - **Sessions**
     - Joriy sessiyalar soni va maksimal chegaraga nisbatan ulushi
       (masalan, ``1 / 262,144 (0%)``).
   * - **CPU Usage**
     - Protsessor yuklanishi (foizda). Doimiy yuqori qiymat qurilma
       chegaraga yaqinlashayotganini bildiradi.
   * - **Memory Usage**
     - Operativ xotira (RAM) bandligi.
   * - **Disk**
     - Disk bandligi (ishlatilgan / jami hajm).
   * - **DNS queries**
     - DNS so'rovlari grafigi va bloklangan so'rovlar ulushi
       (*Blocked share*).
   * - **Top blocked domains**
     - Oxirgi 24 soatda eng ko'p bloklangan domenlar
       (qarang: :doc:`/security/dns-filter`).
   * - **Interfaces by role**
     - Interfeyslarning zonalar (LAN, WAN, MGMT, …) bo'yicha taqsimoti.
   * - **DHCP devices**
     - DHCP orqali manzil olgan faol qurilmalar ro'yxati.
   * - **DNS**
     - Yuqori (upstream) DNS serverlar va DNS kesh bandligi.
   * - **License**
     - Litsenziya nashri, muddati, yoqilgan funksiyalar va Machine ID.
   * - **Intrusion alerts** \*
     - IDS/IPS ogohlantirishlari (qarang: :doc:`/security/ids`).
   * - **VPN** \*
     - VPN tunnellar va sessiyalar holati.
   * - **Critical problems** \*
     - :doc:`/system/diagnostics` topgan jiddiy muammolar.
   * - **System Information** \*
     - Xost nomi (*Hostname*), dasturiy ta'minot versiyasi (*Firmware*),
       boshqaruv va WAN manzillari (*MGMT IP*, *WAN IP*), ish vaqti
       (*Uptime*), tizim vaqti va Machine ID.

\* — standart holatda yashirin; **Add widget** orqali qo'shiladi.

Navigatsiya
===========

Chap tomondagi menyu guruhlarga ajratilgan:

**Dashboard** — bosh sahifa.

**Network (Tarmoq)**
   - *Interfaces* — tarmoq interfeyslari va VLAN.
   - *Routes* — marshrutlash jadvali.
   - *NAT* — manba va manzil NAT, faol sessiyalar.
   - *DHCP* — DHCP server.
   - *DNS* — DNS resolver.

**Firewall Policies (Firewall qoidalari)**
   - *Firewall Policies* — firewall qoidalari.
   - *Addresses & Services* — manzil va xizmat obyektlari.
   - *MAC Filter* — MAC manzili bo'yicha filtrlash.
   - *ABF* — siyosatga asoslangan marshrutlash.
   - *Policer* — trafik tezligini cheklash.
   - *Flow Monitoring* — IPFIX oqim eksporti.

**Security Profiles (Xavfsizlik profillari)**
   - *IDS / IPS* — hujumlarni aniqlash va oldini olish.
   - *SSL / TLS Inspection* — shifrlangan trafikni tekshirish.
   - *DNS Filtering* — domenlarni bloklash.
   - *Inspection Certificates* — tekshiruv sertifikatlari.

**VPN**
   - *Overview* — VPN umumiy holati.
   - *Site-to-Site* — ofislararo tunnel.
   - *Remote Access* — masofaviy kirish.
   - *Certificates (PKI)* — sertifikat markazlari va sertifikatlar.
   - *Settings* — VPN standart sozlamalari.

**System (Tizim)**
   - *Administration* — umumiy sozlamalar, foydalanuvchilar, sana/vaqt,
     texnik xizmat.
   - *Diagnostics* — tarmoq testlari va tizim holati.

**Logs (Jurnallar)**
   - *Traffic Logs*, *URL Logs*, *DNS Logs*, *VPN Logs*, *IDS/IPS Logs*,
     *System Logs* va *Log settings*.

Menyuni yig'ish/yoyish uchun sahifa sarlavhasi yonidagi ☰ tugmasidan
foydalaning.

Yuqori panel
------------

Yuqori o'ng burchakda qurilmaning joriy vaqti, sanasi va vaqt mintaqasi
(masalan, ``UTC+05``) ko'rsatiladi. Uni bosish **Administration → Date &
time** tabini ochadi.

Foydalanuvchi menyusi
---------------------

Chap pastki burchakdagi foydalanuvchi nomini bosganda quyidagi menyu ochiladi:

.. image:: /_static/img/user_menu.png
   :alt: Foydalanuvchi menyusi
   :align: center
   :width: 100%

- **Download configuration** — joriy konfiguratsiyani faylga yuklab olish
  (zaxira nusxa).
- **Restore from file** — avval saqlangan konfiguratsiya faylidan tiklash.
- **Language** — interfeys tili: **UZ** (o'zbek) yoki **EN** (ingliz).
- **Switch theme** — yorug' va qorong'i ko'rinish o'rtasida almashtirish.
- **Sign Out** — tizimdan chiqish.

Menyuning pastida dasturiy ta'minot versiyasi ko'rsatiladi
(masalan, *Firewall Version 1.0.0*).

.. tip::

   Dashboard kuzatuv uchun qulay boshlang'ich nuqta: agar biror ko'rsatkich
   (masalan, CPU yuki yoki trafik) odatdagidan keskin farq qilsa, tegishli
   bo'limga (interfeyslar, jurnallar yoki :doc:`/system/diagnostics`) o'tib
   batafsil tekshiring.
