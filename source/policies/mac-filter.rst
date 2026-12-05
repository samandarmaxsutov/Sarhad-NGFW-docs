===================================
MAC manzil bo'yicha filtrlash
===================================

MAC Filter — 2-darajadagi (L2) kiruvchi trafikni qurilmalarning MAC manzili
va IP prefiksi bo'yicha filtrlash. U ma'lum qurilmalarni tarmoqqa kiritmaslik
yoki faqat ruxsat etilgan qurilmalarni o'tkazish uchun ishlatiladi. Bu
bo'limga o'tish uchun chap menyudan **Firewall Policies → MAC Filter**
bo'limini tanlang (``/mac-filter``).

.. image:: /_static/img/mac_filter.png
   :alt: MAC filtr sahifasi
   :align: center
   :width: 100%

MAC siyosatini yaratish
=======================

**Create Policy** tugmasini bosing — **Create MAC Policy** oynasi ochiladi.

.. image:: /_static/img/mac_add.png
   :alt: MAC siyosatini yaratish
   :align: center
   :width: 100%

1. **Policy Name** — siyosat nomi.
2. **Applied to (input)** — siyosat qo'llaniladigan interfeyslar. Ro'yxatdan
   interfeysni tanlab **Add** tugmasini bosing (bir nechta interfeys
   qo'shish mumkin).
3. **Rules** bo'limida **Add Rule** orqali qoidalar qo'shing:

   .. list-table::
      :header-rows: 1
      :widths: 25 75

      * - Maydon
        - Tavsifi
      * - **Action**
        - ``PERMIT`` (o'tkazish) yoki ``DENY`` (bloklash).
      * - **Source MAC**
        - Qurilmaning MAC manzili (masalan, ``00:0c:29:38:d9:14``).
      * - **MAC mask**
        - MAC niqobi. To'liq moslik uchun ``ff:ff:ff:ff:ff:ff``; ishlab
          chiqaruvchi (OUI) bo'yicha moslik uchun ``ff:ff:ff:00:00:00``.
      * - **IP prefix**
        - Shu MAC bog'lanadigan IP tarmoq (masalan, ``192.168.51.0/24``) yoki
          ``any``.

4. **Save** tugmasini bosing.

Yaratilgan siyosatlar ro'yxatda ko'rsatiladi; ularni tahrirlash yoki o'chirish
mumkin.

.. note::

   Qoidalar tartib bilan tekshiriladi. "Faqat ruxsat etilgan qurilmalar"
   rejimini tuzmoqchi bo'lsangiz, avval kerakli MAC manzillar uchun ``PERMIT``
   qoidalarini, oxirida esa ``any`` uchun ``DENY`` qoidasini qo'shing.

.. warning::

   Boshqaruv uchun ishlatiladigan kompyuteringizning MAC manzilini tasodifan
   bloklab qo'ymang. Yangi siyosatni avval bitta interfeysda sinab ko'ring.
