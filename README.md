# مساري الحاسوب وواجهات الربط

![Lecture Title Slide](./assets/Lecture_Heading.png)

## نبذة عن المادة

تستعرض هذه المادة مفاهيم المساري والنواقل في أنظمة الحاسوب، وطرق ربط المعالج والذاكرة ووحدات الدخل والخرج، إضافة إلى واجهات الاتصال والتخزين الشائعة. تتدرج المحاضرات من المفاهيم المعمارية الأساسية إلى دراسة بروتوكولات ونواقل عملية، مع أمثلة ومسائل تصميمية.

## الملخص

تتناول هذه المادة بنية الحاسوب ووسائل الاتصال ونقل البيانات بين مكوناته، مع التركيز على المساري والنواقل ودورها في ربط المعالج والذاكرة ووحدات الدخل والخرج. تبدأ المادة بمفهوم المساري وهرميتها وبنيتها التقليدية والمتعددة، ثم تناقش التحديات والاعتبارات التصميمية المرتبطة بها.

وتدرس المحاضرات نواقل وتقنيات اتصال متنوعة، تشمل PCI وPCI Express، والنواقل القديمة مثل PS/2، وUSB، ونواقل النظم المضمّنة UART وSPI وI²C، والواجهات الكهربائية RS-232 وRS-485 وRS-422، إضافة إلى Ethernet ولمحة عن CAN.

كما تغطي المادة هرمية الذواكر ووسائط التخزين الثانوية وواجهات ربطها، بما في ذلك HDD وFlash وSSD والوسائط الضوئية وتقنيات RAID. وتختتم بموضوعات الذاكرة الرئيسية وDDR واللوحة الأم ومجموعة الرقاقات، مع دراسة الشريحة 8255 بوصفها مثالاً على واجهات الدخل والخرج.

تهدف المادة إلى تقديم فهم معماري وعملي لطرق ربط مكونات الحاسوب وآليات تبادل البيانات وخصائص النواقل والذواكر، مع توظيف أمثلة ومسائل تصميمية لتطبيق المفاهيم المدروسة.

## فهرس المحاضرات


<div dir="rtl">
<table dir="rtl">
<thead><tr><th>رقم المحاضرة</th><th>رابط الشرائح</th><th>عنوان المحاضرة</th><th>محتوى المحاضرة</th><th>المراجع (References)</th></tr></thead>
<tbody>
<tr>
<td>1</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>تعريف عام بالمادة ومفهوم المساري وبنيتها الهرمية والتحديات التصميمية</td>
<td><ul><li>مفردات المادة ووحداتها المعرفية.</li><li>مكونات النظام الحاسوبي: الذاكرة والمعالج ووحدات الدخل والخرج، مع الإشارات الداخلة والخارجة.</li><li>تصنيف المساري إلى مساري خارجية وذواكر ونقل وشبكة.</li><li>طرق نقل البيانات: المقاطعات والتحكم والنقل المباشر.</li><li>الهرمية التقليدية للمساري ومسرى النظام: المعطيات والعنونة والتحكم.</li><li>المساري المتعددة والجسران الشمالي والجنوبي.</li><li>الناقل المشترك والناقل نقطة إلى نقطة.</li><li>تحديات تصميمية: الانحراف والتحميل الكهربائي، واعتبارات عرض الناقل وطبيعته ونوع النقل.</li></ul></td>
<td><ul><li>William Stallings, *Computer Organization and Architecture: Designing for Performance*, 11th ed., 2019, Chapter 3.</li><li><a href="https://en.wikipedia.org/wiki/Northbridge_(computing)">Northbridge (Computing)</a></li><li>Application Report SLLA067C, March 2000.</li></ul></td>
</tr>
<tr>
<td>2</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>الناقل PCI والناقل PCIe</td>
<td><ul><li>التعريف بالناقل PCI بوصفه مثالاً على ناقل متوسط (Mezzanine Bus).</li><li>ميزات الناقل PCI وإشاراته وأوامره.</li><li>لمحة عن عملية التحكيم ومثال على عملية إرسال.</li><li>محدوديات PCI التي أدت إلى ظهور PCIe.</li><li>مزايا PCIe ومعماريته والطبقات والرزم.</li><li>المزامنة وإشارة الساعة المضمّنة ضمن الرزمة.</li><li>أشكال شقوق وموصلات الناقل.</li></ul></td>
<td><ul><li>Mike Jackson and Ravi Budruk, *PCI Express Technology: Comprehensive Guide to Generations 1.x, 2.x and 3.0*, 2012.</li><li>William Stallings, *Computer Organization and Architecture: Designing for Performance*, 11th ed., 2019, Chapter 3.</li><li><a href="http://teknirvana.com/documents/Pci.pdf">PCI</a></li><li><a href="https://www.cs.uml.edu/~bill/cs520/">CS520</a></li><li><a href="https://www.cs.uml.edu/~bill/cs520/slides_15B_PCI_Express.pdf">PCI Express slides</a></li><li>PCI-SIG; Namaste FPGA Technologies.</li></ul></td>
</tr>
<tr>
<td>3</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>أمثلة عن النواقل القديمة (Legacy) في الحواسب</td>
<td><ul><li>منفذ PS/2 التسلسلي للماوس ولوحة المفاتيح وكيفية نقل المعطيات عبره.</li><li>الاتصال التسلسلي وظهوره في الحاسب.</li><li>إعدادات الاتصال التسلسلي في الحاسب.</li><li>الاتصال التفرعي في الحاسب.</li></ul></td>
<td><ul><li><a href="https://www-ug.eecg.utoronto.ca/desl/nios_devices_SoC/datasheets/PS2%20Protocol.htm">PS/2 Protocol</a></li><li><a href="https://www.cs.columbia.edu/~sedwards/classes/2005/emsys-summer/ps2-keyboard.pdf">PS/2 Keyboard Protocol</a></li><li><a href="https://en.wikipedia.org/wiki/Serial_port">Serial Port</a></li></ul></td>
</tr>
<tr>
<td>4</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>الناقل USB</td>
<td><ul><li>ميزات الناقل USB وأشكال موصلاته.</li><li>سرعات USB وكيفية ضبطها.</li><li>بنية الناقل والمصطلحات الأساسية.</li><li>مراحل الاتصال بدءاً من Enumeration وتبادل Descriptors.</li><li>لمحة عن USB Endpoints.</li><li>أنواع نقل البيانات في USB.</li><li>USB-C وUSB-PD.</li><li>التعامل مع USB باستخدام لغة C.</li></ul></td>
<td><ul><li>Jan Axelson, *USB Complete: The Developer's Guide*, 5th ed., 2015.</li><li><a href="https://en.wikipedia.org/wiki/USB">USB</a></li><li>Universal Serial Bus Specification, Revision 2.0.</li><li><a href="https://atadiat.com/ar/gentle-practical-introduction-usb-basics-terms/">A Gentle Practical Introduction to USB Basics and Terms</a></li></ul></td>
</tr>
<tr>
<td>5</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>النواقل المستخدمة في النظم المضمّنة</td>
<td><ul><li>الناقل UART وميزاته وطريقة استخدامه.</li><li>التمييز بين الواجهة الكهربائية والناقل والبروتوكول.</li><li>الواجهات RS-232 وRS-485 وRS-422.</li><li>الناقل SPI وطريقة استخدامه وميزاته.</li><li>الناقل I2C وطريقة استخدامه وميزاته.</li><li>حساب أثر مقاومات الرفع وتحميل المكثفات على سرعة الناقل.</li><li>التحكيم في I2C.</li></ul></td>
<td><ul><li>Jan Axelson, *Serial Port Complete: COM Ports, USB Virtual COM Ports, and Ports for Embedded Systems*, 2nd ed.</li><li>TI Precision Labs – Microcontrollers, *UART Protocol Overview*.</li><li>TI, *RS-485 Basics Series*.</li><li>Yifeng Zhu, *Embedded Systems with ARM Cortex-M Microcontrollers in Assembly Language and C*, 3rd ed.</li><li>SparkFun, *Serial Peripheral Interface (SPI)*.</li><li>CprE 488, *Interfacing Technologies*.</li></ul></td>
</tr>
<tr>
<td>6</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>الناقل Ethernet ولمحة عن CAN</td>
<td><ul><li>مقدمة عن Ethernet وإشاراته.</li><li>تطور السرعات وأشكال الكابلات.</li><li>الإشارة الكهربائية وطرق الترميز المتبعة.</li><li>إطار Ethernet.</li><li>تقنية Power over Ethernet (PoE).</li><li>مقبس RJ45 والمحولات الكهربائية.</li><li>طوبولوجيا الشبكة في Ethernet.</li><li>مناقشة توحيد الأرضي بين المرسل والمستقبل.</li><li>لمحة عن CAN واستخدامه في السيارات.</li><li>مسائل تصميمية باستخدام النواقل المدروسة.</li></ul></td>
<td><ul><li><a href="https://www.analog.com/media/en/technical-documentation/application-notes/ee-269.pdf">Analog Devices, Application Note EE-269</a></li><li><a href="https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ApplicationNotes/ApplicationNotes/01120a.pdf">Microchip, Application Note 01120A</a></li><li><a href="https://alliedcomponents.com">Allied Components</a></li><li><a href="https://www.digikey.com/en/maker/tutorials/2023/an-introduction-to-can-bus">DigiKey, *An Introduction to CAN Bus*</a></li><li><a href="https://www.me-systeme.de/docs/grundlagen/canbus/kb-canbus-en.pdf">CAN Bus Basics</a></li></ul></td>
</tr>
<tr>
<td>7</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>هرمية الذواكر والذواكر الثانوية ونواقلها</td>
<td><ul><li>مراجعة هرمية الذواكر.</li><li>ذواكر RAM وROM وأنواعها وتقنيات تصنيعها.</li><li>تقنيات تصنيع وسائط التخزين: ميكانيكية وضوئية وأنصاف نواقل.</li><li>وحدة التخزين الثانوية HDD ومفاهيم عملها وحساب زمن الوصول وعيوبها.</li><li>واجهات HDD: SCSI وSAS وPATA/IDE وSATA وPCIe وUSB.</li><li>جدولة حركة رأس القرص (Disk Head Scheduling).</li><li>التخزين بالشريط المغناطيسي.</li><li>ذاكرة Flash غير المتلاشية واستخداماتها في SD Card وNAND Flash وNOR Flash.</li><li>ذاكرة SSD والذواكر الضوئية CD وDVD وBlu-ray.</li><li>مصفوفة الأقراص المكررة RAID.</li></ul></td>
<td><ul><li>William Stallings, *Computer Organization and Architecture: Designing for Performance*, 11th ed., 2019, Chapters 6–7.</li><li><a href="https://open-book-project.github.io/csa_course">Open Book Project, CSA Course</a></li><li>Kubiatowicz, CS194-24, UCB, Fall 2014.</li><li><a href="https://en.wikipedia.org/wiki/Serial_Attached_SCSI">Serial Attached SCSI</a></li><li><a href="https://en.wikipedia.org/wiki/Parallel_ATA">Parallel ATA</a></li><li><a href="https://en.wikipedia.org/wiki/SATA">SATA</a></li><li><a href="https://www.slideserve.com/yule/introduction-to-i">Introduction to I/O</a></li><li>W25Q16 datasheet.</li></ul></td>
</tr>
<tr>
<td>8</td>
<td><a href="https://github.com/yahyatawil/CE-CP/tree/main/Slides">PDF</a></td>
<td>الذاكرة الرئيسية واللوحة الأم والشريحة 82C55</td>
<td><ul><li>مراجعة DRAM.</li><li>Double Data Rate (DDR) والاستباق (Prefetch) وواجهة DDR Memory Interface.</li><li>اللوحة الأم ومكوناتها.</li><li>دور Chipset والربط بالمفهوم التاريخي للجسر الشمالي والجنوبي.</li><li>مجموعة رقاقات Chipset ودورها في اللوحة الأم.</li><li>مثال على اللوحة الأم MSI MAG B460 TOMAHAWK.</li><li>الدخل والخرج تاريخياً في المعالجات القديمة 8086 عبر الشريحة 8255.</li><li>الشريحة 8255 وطريقة عملها ومسألة تصميمية باستخدامها.</li></ul></td>
<td><ul><li><a href="https://embeddedhardwaredesign.com/what-is-ddr2-sdram-memory/">DDR2 SDRAM overview</a></li><li><a href="https://www.ixbt.com/platform/msi-mag-b460-tomahawk-review.html">MSI MAG B460 TOMAHAWK review</a></li><li><a href="https://github.com/tomeucapo/z80miniframe">Z80 Mini Frame</a></li><li><a href="https://github.com/tomeucapo/z80miniframe/blob/5d5a56e2522909b85ee7ca1d3a748de50b582a0f/schematics/CPU_IO_Board.pdf">CPU I/O Board schematic</a></li><li><a href="https://www.renesas.com/en/document/dst/82c55a-datasheet">Renesas, 82C55A datasheet</a></li></ul></td>
</tr>
</tbody></table>
</div>



## الترخيص

تخضع الشرائح والمواد التعليمية التي ألّفها صاحب الحقوق في هذا المستودع لترخيص **المشاع الإبداعي: النسب – غير تجاري 4.0 دولي (CC BY-NC 4.0)**. يُسمح بمشاركة المواد وتكييفها لأغراض غير تجارية، شريطة نسب العمل إلى مؤلفه والإشارة إلى التعديلات. يتطلب أي استخدام تجاري الحصول على إذن خطي مسبق من صاحب الحقوق.

للاطلاع على النص القانوني الكامل: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).

© 2026 [Yahya Tawil].
