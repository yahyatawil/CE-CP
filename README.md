# مساري الحاسوب وواجهات الربط

## نبذة عن المادة

تستعرض هذه المادة مفاهيم المساري والنواقل في أنظمة الحاسوب، وطرق ربط المعالج والذاكرة ووحدات الدخل والخرج، إضافة إلى واجهات الاتصال والتخزين الشائعة.

## الملخص

تتناول هذه المادة بنية الحاسوب ووسائل الاتصال ونقل البيانات بين مكوناته، مع التركيز على المساري والنواقل ودورها في ربط المعالج والذاكرة ووحدات الدخل والخرج. تبدأ المادة بمفهوم المساري وهرميتها وبنيتها التقليدية والمتعددة، ثم تناقش التحديات والاعتبارات التصميمية المرتبطة بها.

وتدرس المحاضرات نواقل وتقنيات اتصال متنوعة، تشمل PCI وPCI Express، والنواقل القديمة مثل PS/2، وUSB، ونواقل النظم المضمّنة UART وSPI وI²C، والواجهات الكهربائية RS-232 وRS-485 وRS-422، إضافة إلى Ethernet ولمحة عن CAN.

كما تغطي المادة هرمية الذواكر ووسائط التخزين الثانوية وواجهات ربطها، بما في ذلك HDD وFlash وSSD والوسائط الضوئية وتقنيات RAID. وتختتم بموضوعات الذاكرة الرئيسية وDDR واللوحة الأم ومجموعة الرقاقات، مع دراسة الشريحة 8255 بوصفها مثالاً على واجهات الدخل والخرج.

تهدف المادة إلى تقديم فهم معماري وعملي لطرق ربط مكونات الحاسوب وآليات تبادل البيانات وخصائص النواقل والذواكر، مع توظيف أمثلة ومسائل تصميمية لتطبيق المفاهيم المدروسة.


## فهرس المحاضرات

> رابط الشرائح يفتح مجلد المحاضرات. يمكن لاحقاً استبداله برابط مباشر لكل ملف عند توفر أسماء ملفات الشرائح.

| رقم المحاضرة | رابط شرائح المحاضرة | عنوان المحاضرة | محتوى المحاضرة | المراجع |
|:---:|---|---|---|---|
| الأولى | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | تعريف عام بالمادة ومفهوم المساري وبنيتها الهرمية والتحديات التصميمية | مفردات المادة؛ مكونات النظام الحاسوبي وإشارات الدخل والخرج؛ تصنيف المساري وطرق نقل البيانات؛ هرمية المساري ومسرى النظام؛ المساري المتعددة والجسران الشمالي والجنوبي؛ الناقل المشترك والناقل نقطة إلى نقطة؛ تحديات الانحراف والتحميل الكهربائي واعتبارات التصميم. | William Stallings، *Computer Organization and Architecture: Designing for Performance*، الفصل 3، الطبعة 11، 2019؛ [Northbridge](https://en.wikipedia.org/wiki/Northbridge_(computing))؛ Application Report SLLA067C، 2000. |
| الثانية | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | الناقل PCI والناقل PCIe | ناقل PCI وميزاته وإشاراته وأوامره؛ التحكيم والإرسال؛ محدوديات PCI؛ مزايا PCIe ومعماريته وطبقاته ورزمه ومزامنته؛ أشكال الشقوق والموصلات. | Jackson وBudruk، *PCI Express Technology*، 2012؛ Stallings، *Computer Organization and Architecture*، الفصل 3، 2019؛ [ملف PCI](http://teknirvana.com/documents/Pci.pdf)؛ [CS520](https://www.cs.uml.edu/~bill/cs520/)؛ [شرائح PCIe](https://www.cs.uml.edu/~bill/cs520/slides_15B_PCI_Express.pdf)؛ PCI-SIG؛ Namaste FPGA Technologies. |
| الثالثة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | أمثلة عن النواقل القديمة (Legacy) في الحواسب | منفذ PS/2 للماوس ولوحة المفاتيح ونقل المعطيات؛ الاتصال التسلسلي وظهوره وإعداداته في الحاسب؛ الاتصال التفرعي. | [بروتوكول PS/2](https://www-ug.eecg.utoronto.ca/desl/nios_devices_SoC/datasheets/PS2%20Protocol.htm)؛ [ملف بروتوكول لوحة مفاتيح PS/2](https://www.cs.columbia.edu/~sedwards/classes/2005/emsys-summer/ps2-keyboard.pdf)؛ [Serial Port](https://en.wikipedia.org/wiki/Serial_port). |
| الرابعة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | الناقل USB | ميزات USB وموصلاته وسرعاته؛ البنية والمصطلحات؛ التعداد (Enumeration) والواصفات (Descriptors) ونقاط النهاية (Endpoints)؛ أنواع نقل البيانات؛ USB-C وUSB-PD؛ التعامل مع USB بلغة C. | Jan Axelson، *USB Complete: The Developer’s Guide*، الطبعة 5، 2015؛ [USB](https://en.wikipedia.org/wiki/USB)؛ *Universal Serial Bus Specification, Revision 2.0*؛ [مدخل عملي إلى USB](https://atadiat.com/ar/gentle-practical-introduction-usb-basics-terms/). |
| الخامسة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | النواقل المستخدمة في النظم المضمّنة | UART؛ الفرق بين الواجهة الكهربائية والناقل والبروتوكول؛ RS-232 وRS-485 وRS-422؛ SPI وI²C؛ أثر مقاومات الرفع وسعة التحميل على السرعة؛ التحكيم في I²C. | Jan Axelson، *Serial Port Complete*، الطبعة 2؛ *UART Protocol Overview*، TI؛ *RS-485 Basics Series*، TI؛ Yifeng Zhu، *Embedded Systems with ARM Cortex-M Microcontrollers*، الطبعة 3؛ [SPI](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi)؛ CprE 488، *Interfacing Technologies*. |
| السادسة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | الناقل Ethernet ولمحة عن CAN | مقدمة Ethernet وإشاراته؛ تطور السرعات والكابلات والترميز؛ إطار Ethernet؛ PoE؛ مقبس RJ45 والمحولات؛ طوبولوجيا الشبكة وتوحيد الأرضي؛ لمحة عن CAN واستخدامه في السيارات؛ مسائل تصميمية. | [Analog Devices EE-269](https://www.analog.com/media/en/technical-documentation/application-notes/ee-269.pdf)؛ [Microchip 01120A](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ApplicationNotes/ApplicationNotes/01120a.pdf)؛ [Allied Components](https://alliedcomponents.com)؛ [مقدمة CAN](https://www.digikey.com/en/maker/tutorials/2023/an-introduction-to-can-bus)؛ [CAN Bus Basics](https://www.me-systeme.de/docs/grundlagen/canbus/kb-canbus-en.pdf). |
| السابعة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | هرمية الذواكر والذواكر الثانوية ونواقلها | هرمية الذواكر وRAM وROM وتقنيات تصنيعها؛ وسائط التخزين؛ HDD وزمن الوصول وجدولة حركة الرأس وواجهات الربط؛ الأشرطة المغناطيسية؛ Flash وSD وNAND وNOR؛ SSD؛ CD وDVD وBlu-ray؛ RAID. | Stallings، *Computer Organization and Architecture*، الفصلان 6 و7، الطبعة 11، 2019؛ [CSA Course](https://open-book-project.github.io/csa_course)؛ Kubiatowicz، CS194-24، UCB، 2014؛ [SCSI](https://en.wikipedia.org/wiki/Serial_Attached_SCSI)؛ [PATA](https://en.wikipedia.org/wiki/Parallel_ATA)؛ [SATA](https://en.wikipedia.org/wiki/SATA)؛ [Introduction to I/O](https://www.slideserve.com/yule/introduction-to-i)؛ ورقة بيانات W25Q16. |
| الثامنة | [مجلد الشرائح](https://github.com/yahyatawil/CE-CP/tree/main/Slides) | الذاكرة الرئيسية واللوحة الأم والشريحة 82C55 | DRAM وDDR والاستباق (Prefetch) وواجهة DDR؛ اللوحة الأم ومكوناتها؛ Chipset والجسران الشمالي والجنوبي؛ مثال MSI MAG B460 TOMAHAWK؛ الدخل والخرج في 8086 عبر 8255؛ آلية عمل 8255 ومسألة تصميمية. | [مقدمة DDR2 SDRAM](https://embeddedhardwaredesign.com/what-is-ddr2-sdram-memory/)؛ [مراجعة MSI MAG B460 TOMAHAWK](https://www.ixbt.com/platform/msi-mag-b460-tomahawk-review.html)؛ [Z80 Mini Frame](https://github.com/tomeucapo/z80miniframe)؛ [مخطط CPU I/O](https://github.com/tomeucapo/z80miniframe/blob/5d5a56e2522909b85ee7ca1d3a748de50b582a0f/schematics/CPU_IO_Board.pdf)؛ [ورقة بيانات 82C55A](https://www.renesas.com/en/document/dst/82c55a-datasheet). |


## الترخيص

تخضع الشرائح والمواد التعليمية التي ألّفها صاحب الحقوق في هذا المستودع لترخيص **المشاع الإبداعي: النسب – غير تجاري 4.0 دولي (CC BY-NC 4.0)**. يُسمح بمشاركة المواد وتكييفها لأغراض غير تجارية، شريطة نسب العمل إلى مؤلفه والإشارة إلى التعديلات. يتطلب أي استخدام تجاري الحصول على إذن خطي مسبق من صاحب الحقوق.

للاطلاع على النص القانوني الكامل: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

© 2026 [اسم صاحب الحقوق].
