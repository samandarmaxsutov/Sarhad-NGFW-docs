==================================
Oqim monitoringi (Flow Monitoring)
==================================

Flow Monitoring har bir trafik oqimi (flow) haqidagi yozuvlarni **IPFIX**
formatida kollektorga eksport qiladi. Bu orqali kim, qayerga, qaysi protokol
bo'yicha va qancha trafik uzatganini tahlil qilish mumkin. Bu bo'limga o'tish
uchun chap menyudan **Firewall Policies → Flow Monitoring** bo'limini tanlang
(``/flow-monitoring``).

.. image:: /_static/img/flow_monitoring.png
   :alt: Flow Monitoring sahifasi
   :align: center
   :width: 100%

IPFIX exporter
==============

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Maydon
     - Tavsifi
   * - **Collector IP**
     - IPFIX yozuvlarini qabul qiluvchi kollektor manzili.
   * - **Port**
     - Kollektor porti (odatda ``4739`` yoki kollektor talab qilgan port).
   * - **Source IP**
     - Eksport paketlarining manba manzili (firewall'ning kollektorga yetib
       boradigan interfeys manzili).

Manzillar bo'sh qoldirilsa, qurilmaning o'zidagi **o'rnatilgan kollektor**
ishlatiladi. Maydon ichidagi kitob belgisi (📖) orqali manzilni
:doc:`/policies/objects` dagi obyektlardan tanlash mumkin.

Sozlamalarni **Save** tugmasi bilan saqlang.

Flowprobe
=========

**Enable Flowprobe** — oqimlarni yig'ishni (flowprobe) yoqish yoki o'chirish.
Eksport ishlashi uchun Flowprobe yoqilgan bo'lishi kerak.

.. note::

   Flowprobe har bir paketni hisobga oladi va yuqori trafikda qo'shimcha
   protsessor resursi talab qiladi. Uni faqat kerak bo'lganda yoqing.
