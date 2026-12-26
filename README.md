# مساري الحاسوب وواجهات الربط

## نبذة عن المادة

تستعرض هذه المادة مفاهيم المساري والنواقل في أنظمة الحاسوب، وطرق ربط
المعالج والذاكرة ووحدات الدخل والخرج، إضافة إلى واجهات الاتصال والتخزين
الشائعة. تتدرج المحاضرات من المفاهيم المعمارية الأساسية إلى دراسة
بروتوكولات ونواقل عملية، مع أمثلة ومسائل تصميمية.

## فهرس المحاضرات

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  رقم        رابط شرائح المحاضرة                                                عنوان       محتوى المحاضرة   المراجع
  المحاضرة                                                                      المحاضرة                     
  ---------- ------------------------------------------------------------------ ----------- ---------------- ----------------------------------------------------------------------------------------------------------------------------
  الأولى     [عرض ملفات الشرائح في مجلد                                         تعريف عام   التعريف بمفردات  William Stallings، *Computer Organization and Architecture: Designing for Performance*، الفصل 3، الطبعة الحادية عشرة، 2019؛
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   بالمادة     المادة ووحداتها  [Northbridge (Computing)](https://en.wikipedia.org/wiki/Northbridge_(computing))؛ Application Report SLLA067C، مارس 2000.
                                                                                ومفهوم      المعرفية؛ مراجعة 
                                                                                المساري     مكونات النظام    
                                                                                وبنيتها     الحاسوبي         
                                                                                الهرمية     (الذاكرة         
                                                                                والتحديات   والمعالج ووحدات  
                                                                                التصميمية   الدخل والخرج)    
                                                                                            والإشارات        
                                                                                            الداخلة          
                                                                                            والخارجة؛ تصنيف  
                                                                                            المساري إلى      
                                                                                            خارجية ومساري    
                                                                                            ذواكر ونقل       
                                                                                            وشبكة؛ طرق نقل   
                                                                                            البيانات         
                                                                                            (المقاطعات       
                                                                                            والتحكم والنقل   
                                                                                            المباشر)؛        
                                                                                            الهرمية          
                                                                                            التقليدية        
                                                                                            للمساري ومسرى    
                                                                                            النظام (المعطيات 
                                                                                            والعنونة         
                                                                                            والتحكم)؛        
                                                                                            المساري المتعددة 
                                                                                            والجسران الشمالي 
                                                                                            والجنوبي؛ الناقل 
                                                                                            المشترك والناقل  
                                                                                            نقطة إلى نقطة؛   
                                                                                            تحديات الانحراف  
                                                                                            والتحميل         
                                                                                            الكهربائي؛       
                                                                                            واعتبارات تصميم  
                                                                                            الناقل.          

  الثانية    [عرض ملفات الشرائح في مجلد                                         الناقل PCI  التعريف بالناقل  Mike Jackson وRavi Budruk، *PCI Express Technology: A Comprehensive Guide to Generations 1.x, 2.x and 3.0*، 2012؛ William
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   والناقل     PCI بوصفه مثالاً  Stallings، *Computer Organization and Architecture: Designing for Performance*، الفصل 3، الطبعة الحادية عشرة، 2019؛ [PCI
                                                                                PCIe        على ناقل متوسط   PDF](http://teknirvana.com/documents/Pci.pdf)؛ [مادة CS520](https://www.cs.uml.edu/~bill/cs520/)؛ [شرائح PCI
                                                                                            (Mezzanine Bus)؛ Express](https://www.cs.uml.edu/~bill/cs520/slides_15B_PCI_Express.pdf)؛ PCI-SIG؛ Namaste FPGA Technologies.
                                                                                            ميزاته وإشاراته  
                                                                                            وأوامره؛ لمحة عن 
                                                                                            التحكيم ومثال    
                                                                                            على الإرسال؛     
                                                                                            محدوديات PCI     
                                                                                            التي أدت إلى     
                                                                                            ظهور PCIe؛ مزايا 
                                                                                            PCIe ومعماريته   
                                                                                            وطبقاته ورزمه؛   
                                                                                            المزامنة وإشارة  
                                                                                            الساعة المضمّنة   
                                                                                            ضمن الرزمة؛      
                                                                                            وأشكال الشقوق    
                                                                                            والموصلات.       

  الثالثة    [عرض ملفات الشرائح في مجلد                                         أمثلة عن    منفذ PS/2        [بروتوكول PS/2](https://www-ug.eecg.utoronto.ca/desl/nios_devices_SoC/datasheets/PS2%20Protocol.htm)؛ [ملف بروتوكول لوحة
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   النواقل     التسلسلي للماوس  مفاتيح PS/2](https://www.cs.columbia.edu/~sedwards/classes/2005/emsys-summer/ps2-keyboard.pdf)؛ [Serial
                                                                                القديمة     ولوحة المفاتيح   Port](https://en.wikipedia.org/wiki/Serial_port).
                                                                                (Legacy) في وآلية نقل        
                                                                                الحواسب     المعطيات عبره؛   
                                                                                            الاتصال التسلسلي 
                                                                                            وظهوره في الحاسب 
                                                                                            وإعداداته؛       
                                                                                            والاتصال التفرعي 
                                                                                            في الحاسب.       

  الرابعة    [عرض ملفات الشرائح في مجلد                                         الناقل USB  ميزات USB وأشكال Jan Axelson، *USB Complete: The Developer's Guide*، الطبعة الخامسة، 2015؛ [USB](https://en.wikipedia.org/wiki/USB)؛
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)               موصلاته؛ سرعات   *Universal Serial Bus Specification, Revision 2.0*؛ [مدخل عملي إلى أساسيات
                                                                                            الناقل وضبطها؛   USB](https://atadiat.com/ar/gentle-practical-introduction-usb-basics-terms/).
                                                                                            بنيته ومصطلحاته  
                                                                                            الأساسية؛ مراحل  
                                                                                            الاتصال بدءاً من  
                                                                                            التعداد          
                                                                                            (Enumeration)    
                                                                                            وتبادل الواصفات  
                                                                                            (Descriptors)؛   
                                                                                            لمحة عن نقاط     
                                                                                            النهاية          
                                                                                            (Endpoints)؛     
                                                                                            أنواع نقل        
                                                                                            البيانات؛ USB-C  
                                                                                            وUSB-PD؛         
                                                                                            والتعامل مع USB  
                                                                                            باستخدام لغة C.  

  الخامسة    [عرض ملفات الشرائح في مجلد                                         النواقل     الناقل UART      Jan Axelson، *Serial Port Complete: COM Ports, USB Virtual COM Ports, and Ports for Embedded Systems*، الطبعة الثانية؛ *UART
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   المستخدمة   وميزاته          Protocol Overview*، TI Precision Labs -- Microcontrollers؛ *RS-485 Basics Series*، TI؛ Dr. Yifeng Zhu، *Embedded Systems
                                                                                في النظم    واستخدامه؛       with ARM Cortex-M Microcontrollers in Assembly Language and C*، الطبعة الثالثة؛ *Serial Peripheral Interface (SPI)*،
                                                                                المضمّنة     التمييز بين      SparkFun؛ CprE 488، *Interfacing Technologies*.
                                                                                            الواجهة          
                                                                                            الكهربائية       
                                                                                            والناقل          
                                                                                            والبروتوكول؛     
                                                                                            الواجهات RS-232  
                                                                                            وRS-485 وRS-422؛ 
                                                                                            الناقلان SPI     
                                                                                            وI²C وطرق        
                                                                                            استخدامهما       
                                                                                            وميزاتهما؛ أثر   
                                                                                            مقاومات الرفع    
                                                                                            وسعة التحميل على 
                                                                                            سرعة الناقل؛     
                                                                                            والتحكيم في I²C. 

  السادسة    [عرض ملفات الشرائح في مجلد                                         الناقل      مقدمة عن         [Analog Devices، التطبيق EE-269](https://www.analog.com/media/en/technical-documentation/application-notes/ee-269.pdf)؛
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   Ethernet    Ethernet         [Microchip، التطبيق
                                                                                ولمحة عن    وإشاراته؛ تطور   01120A](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ApplicationNotes/ApplicationNotes/01120a.pdf)؛
                                                                                CAN         السرعات وأشكال   [Allied Components](https://alliedcomponents.com)؛ [مقدمة إلى CAN
                                                                                            الكابلات؛        Bus](https://www.digikey.com/en/maker/tutorials/2023/an-introduction-to-can-bus)؛ [CAN Bus
                                                                                            الإشارة          Basics](https://www.me-systeme.de/docs/grundlagen/canbus/kb-canbus-en.pdf).
                                                                                            الكهربائية وطرق  
                                                                                            الترميز؛ إطار    
                                                                                            Ethernet؛ تقنية  
                                                                                            Power over       
                                                                                            Ethernet (PoE)؛  
                                                                                            مقبس RJ45        
                                                                                            والمحولات        
                                                                                            الكهربائية؛      
                                                                                            طوبولوجيا        
                                                                                            الشبكة؛ توحيد    
                                                                                            الأرضي بين       
                                                                                            المرسل           
                                                                                            والمستقبل؛ لمحة  
                                                                                            عن CAN واستخدامه 
                                                                                            في السيارات؛     
                                                                                            ومسائل تصميمية   
                                                                                            باستخدام النواقل 
                                                                                            المدروسة.        

  السابعة    [عرض ملفات الشرائح في مجلد                                         هرمية       مراجعة هرمية     William Stallings، *Computer Organization and Architecture: Designing for Performance*، الفصلان 6 و7، الطبعة الحادية عشرة،
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   الذواكر     الذواكر؛ ذواكر   2019؛ [CSA Course -- Open Book Project](https://open-book-project.github.io/csa_course)؛ Kubiatowicz، CS194-24، UCB، خريف
                                                                                والذواكر    RAM وROM         2014؛ [Serial Attached SCSI](https://en.wikipedia.org/wiki/Serial_Attached_SCSI)؛ [Parallel
                                                                                الثانوية    وأنواعها وتقنيات ATA](https://en.wikipedia.org/wiki/Parallel_ATA)؛ [SATA](https://en.wikipedia.org/wiki/SATA)؛ [Introduction to
                                                                                ونواقلها    تصنيعها؛ وسائط   I/O](https://www.slideserve.com/yule/introduction-to-i-w25q16-datasheet)؛ ورقة بيانات W25Q16.
                                                                                            التخزين          
                                                                                            الميكانيكية      
                                                                                            والضوئية وأنصاف  
                                                                                            النواقل؛ HDD     
                                                                                            ومفاهيم عمله     
                                                                                            وزمن الوصول      
                                                                                            وعيوبه؛ واجهات   
                                                                                            SCSI وSAS        
                                                                                            وPATA/IDE وSATA  
                                                                                            وPCIe وUSB؛      
                                                                                            جدولة حركة رأس   
                                                                                            القرص؛ التخزين   
                                                                                            بالشريط          
                                                                                            المغناطيسي؛      
                                                                                            ذاكرة Flash      
                                                                                            واستخداماتها في  
                                                                                            SD Card وNAND    
                                                                                            Flash وNOR       
                                                                                            Flash؛ أقراص     
                                                                                            SSD؛ الوسائط     
                                                                                            الضوئية CD وDVD  
                                                                                            وBlu-ray؛        
                                                                                            ومصفوفات RAID.   

  الثامنة    [عرض ملفات الشرائح في مجلد                                         الذاكرة     مراجعة DRAM؛     [مقدمة عن DDR2 SDRAM](https://embeddedhardwaredesign.com/what-is-ddr2-sdram-memory/)؛ [مراجعة MSI MAG B460
             المحاضرات](https://github.com/yahyatawil/CE-CP/tree/main/Slides)   الرئيسية    ذاكرة DDR        TOMAHAWK](https://www.ixbt.com/platform/msi-mag-b460-tomahawk-review.html)؛ [Z80 Mini
                                                                                واللوحة     والاستباق        Frame](https://github.com/tomeucapo/z80miniframe)؛ [مخطط لوحة CPU
                                                                                الأم        (Prefetch)       I/O](https://github.com/tomeucapo/z80miniframe/blob/5d5a56e2522909b85ee7ca1d3a748de50b582a0f/schematics/CPU_IO_Board.pdf)؛
                                                                                والشريحة    وواجهة DDR؛      [ورقة بيانات 82C55A](https://www.renesas.com/en/document/dst/82c55a-datasheet).
                                                                                82C55       اللوحة الأم      
                                                                                            ومكوناتها؛ دور   
                                                                                            Chipset والربط   
                                                                                            بالمفهوم         
                                                                                            التاريخي للجسرين 
                                                                                            الشمالي          
                                                                                            والجنوبي؛ مجموعة 
                                                                                            الرقاقات ودورها؛ 
                                                                                            مثال تطبيقي على  
                                                                                            MSI MAG B460     
                                                                                            TOMAHAWK؛ الدخل  
                                                                                            والخرج تاريخياً   
                                                                                            في المعالجات     
                                                                                            القديمة 8086 عبر 
                                                                                            الشريحة 8255؛    
                                                                                            آلية عمل 8255؛   
                                                                                            ومسألة تصميمية   
                                                                                            باستخدامها.      
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

## الملخص

تتناول هذه المادة بنية الحاسوب ووسائل الاتصال ونقل البيانات بين مكوناته،
مع التركيز على المساري والنواقل ودورها في ربط المعالج والذاكرة ووحدات
الدخل والخرج. تبدأ المادة بالتعريف بمفهوم المساري وهرميتها وبنيتها
التقليدية والمتعددة، ثم تناقش الاعتبارات والتحديات التصميمية المرتبطة
بها، مثل الانحراف والتحميل الكهربائي.

تنتقل المحاضرات إلى دراسة أمثلة عملية وتقنيات متنوعة، تشمل PCI وPCI
Express، والنواقل القديمة مثل PS/2 والاتصالين التسلسلي والتفرعي، ثم USB
وواجهاته وطرائق نقل البيانات فيه. كما تتناول نواقل النظم المضمّنة، ومنها
UART وSPI وI²C، والواجهات الكهربائية RS-232 وRS-485 وRS-422، إضافة إلى
Ethernet ولمحة عن CAN.

وتغطي المادة كذلك هرمية الذواكر والوسائط الثانوية وواجهات ربطها، بما في
ذلك HDD وFlash وSSD والوسائط الضوئية وتقنيات RAID. وتختتم بموضوعات
الذاكرة الرئيسية وDDR واللوحة الأم ومجموعة الرقاقات، مع دراسة الشريحة
8255 بوصفها مثالاً على واجهات الدخل والخرج في الأنظمة الحاسوبية.

تهدف هذه الموضوعات مجتمعة إلى تقديم فهم معماري وعملي لطرق ربط مكونات
الحاسوب، وآليات تبادل البيانات، وخصائص النواقل والذواكر، مع توظيف مسائل
وأمثلة تصميمية لتطبيق المفاهيم المدروسة.

## الترخيص

تخضع الشرائح والمواد التعليمية في هذا المستودع لترخيص **Creative Commons
Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. يُسمح
بمشاركة المواد وتكييفها لأغراض غير تجارية، شريطة نسب العمل إلى مؤلفه
والإشارة إلى التعديلات. يتطلب أي استخدام تجاري الحصول على إذن خطي مسبق
من صاحب الحقوق.

للاطلاع على النص القانوني الكامل: [CC BY-NC
4.0](https://creativecommons.org/licenses/by-nc/4.0/).

© 2026 \[اسم صاحب الحقوق\]. جميع الحقوق محفوظة فيما عدا الأذونات
الممنوحة صراحةً بموجب هذا الترخيص.
