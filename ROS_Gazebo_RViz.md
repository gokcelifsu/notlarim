#  ROS / ROS 2

## 1. ROS ve ROS 2 Kavramı

* **ROS nedir gerçekten bir işletim sistemi midir** -> Açılımı Robot Operating System yani Robot İşletim Sistemi ama aslında Windows veya Ubuntu gibi tek başına bir işletim sistemi değil doğrudan Ubuntu'nun üzerine kurulan bir **robotik yazılım çatısı (framework)** hazır kütüphaneler haberleşme altyapısı ve geliştirme araçları sunarak robotun parçalarını birbirine bağlıyor
* **Neden otonom araçlarda ROS kullanılır** -> Her şeyi sıfırdan yazmak zorunda kalmıyoruz kamera okuma haritalama rota planlama gibi işler için dünya çapında test edilmiş hazır paketler var ayrıca sistem modüler olduğu için ekipteki bir kişi kamera kodunu yazarken diğeri motor kontrolünü ayrı ayrı geliştirebiliyor simülasyonda yazdığımız kodları da neredeyse hiç değiştirmeden gerçek araca aktarabiliyoruz
* **ROS 1 ile ROS 2 arasındaki temel farklar**
  * ROS 1'in resmi desteği artık bitti (**EOL**) ve çalışmak için **roscore** denilen tek bir ana yöneticiye bağımlıydı o çökünce bütün robot duruyordu
  * **ROS 2** ise güncel standart tek bir merkeze bağlı değil bir parça çökse bile sistemin geri kalanı çalışmaya devam edebiliyor
  * ROS 2 gerçek zamanlı (real-time) çalışmaya çoklu robot kontrolüne şifreli güvenli haberleşmeye ve modern donanımlara çok daha uyumlu
* **DDS nedir** -> Açılımı **Data Distribution Service** ROS 2'nin arka planda kullandığı dağıtık haberleşme altyapısı merkezi bir sunucu olmadan çalışan programların birbirini otomatik keşfetmesini ve **QoS (Quality of Service)** ayarlarıyla verinin ne kadar hızlı ya da garantili iletileceğini belirlemeyi sağlıyor (mesela kamera görüntüsünde birkaç kare kaybolsa da hız önemliyken acil dur emrinin kesinlikle ulaşması gerekiyor DDS bunu yönetiyor)

---

## 2. ROS 2 Temel Yapı Taşları

* **Node (Düğüm)** -> Sistem içinde tek ve net bir işi yapan bağımsız küçük programlar her şey tek bir dev kod dosyasının içine tıkılmıyor mesela otonom araçta kamera görüntüsü alan ayrı bir node engel algılayan ayrı bir node motorları süren ayrı bir node olarak çalışıyor birinde hata çıkarsa sadece o küçük parçayı düzeltiyoruz
* **Topic (Konu)** -> Node'lar arasında sürekli akan verilerin taşındığı yayın kanalları radyo frekansı gibi düşünülebilir mesela aracın LiDAR verisi `/scan` hız komutları ise `/cmd_vel` gibi bir topic üzerinden akar
* **Publisher / Subscriber** -> Veriyi üretip kanala bırakan taraf (mesela LiDAR düğümü mesafe verisini /scan kanalına sürekli yayınlar) **Publisher (Yayıncı)** o kanala abone olup veriyi dinleyen tarafa **Subscriber (Abone)** deniyor örneğin LiDAR düğümü `/scan` kanalına mesafe verisi yayınlayan bir publisher iken engel algılama düğümü o kanalı dinleyen bir subscriber oluyor
* **Message (Mesaj)** -> Topic üzerinden gidip gelen verinin önceden tanımlı veri tipi ve şablonu. Bir program hız verisini düz yazı diğer program sayı olarak yollarsa anlaşamazlar o yüzden hız için `geometry_msgs/Twist` kamera görüntüsü için `sensor_msgs/Image` gibi standart kalıplar kullanılıyor
* **Service (Servis)** -> Sürekli akan veriler için değil anlık **istek-cevap (request-response)** gereken işler için kullanılıyor örneğin "haritayı şimdi kaydet" veya "kamerayı sıfırla" gibi tek seferlik bir komut yollayıp "tamam yapıldı" cevabını beklediğimiz durumlar
* **Action (Aksiyon)** -> Servis'in uzun süren işler için gelişmiş hali bir hedef veriyoruz araç işi yaparken bize sürekli ara bilgi (**feedback**) yolluyor ve gerekirse işi yarıda iptal edebiliyoruz mesela otonom araca "şu hedef noktaya git" emri verdiğimizde giderken kalan mesafeyi raporlaması ve önüne beklenmedik bir engel çıkarsa görevi iptal edebilmemiz Action mantığıyla yapılıyor
* **Parameter (Parametre)** -> Bir düğümün çalışma ayarlarını kodu baştan yazıp derlemeden dışardan değiştirmemizi sağlayan değişkenler mesela aracın maksimum hız limitini kameranın FPS değerini veya engel algılama mesafesini parametre olarak tanımlayıp sahada anlık ayarlayabiliyoruz

---

## 3. ROS 2 Otonom Araç Senaryosu

* Otonom araçta sensörlerden motorlara kadar her bileşen ayrı bir **Node** olarak çalışır ve birbirleriyle doğrudan değil **Topic** kanalları üzerinden mesajlaşır bu sayede araya yeni bir sensör ya da yeni bir yapay zeka algoritması eklemek gerektiğinde sistemin geri kalanını bozmuyoruz

### Otonom araç veri akış şeması

> **[Kamera / LiDAR Node]** *(Publisher)* -> Çevreyi tarar ham görüntüyü `/camera/image_raw` lazer mesafe verisini `/scan` topic'ine yayınlar
> ↓
> **[Engel Algılama Node]** *(Subscriber & Publisher)* -> `/camera/image_raw` ve `/scan` kanallarını dinler yapay zeka veya mesafe algoritmasıyla engelleri tespit edip konumlarını `/detected_obstacles` topic'ine yayınlar
> ↓
> **[Karar Mekanizması Node]** *(Subscriber & Publisher)* -> `/detected_obstacles` verisini dinler durma yavaşlama ya da şerit değiştirme kararını verip hedef hız ve direksiyon açısını `/cmd_vel` topic'ine yayınlar
> ↓
> **[Motor Kontrol Node]** *(Subscriber)* -> `/cmd_vel` topic'ini dinler gelen hız/yön mesajını motor sürücülerin (Arduino / STM32 / CAN-Bus gibi) anlayacağı elektrik sinyallerine çevirip aracı hareket ettirir

---

## 4. ROS 2 Çalışması ve Komutları 

* **Workspace (Çalışma Alanı)** -> ROS 2 projesindeki tüm kodlarımızı paketlerimizi ve derlenmiş dosyalarımızı tek bir çatı altında topladığımız ana proje klasörü genelde `ros2_ws` gibi isimlendiriliyor. İçinde `src``build` `install` ve `log` klasörleri bulunuyor. Kendi yazdığımız kodlar `src` klasöründe duruyor derleme sonrası ROS otomatik olarak `build` `install` ve `log` klasörlerini oluşturuyor
* **Package (Paket)** -> Workspace içindeki `src` klasöründe duran ve belirli bir göreve odaklanan düzenli kod birimi mesela kamera işleme ayrı bir paket motor kontrolü ayrı bir paket oluyor içinde Python veya C++ kodları ile paketin adını ve bağımlılıklarını tutan `package.xml` gibi dosyalar yer alıyor
* **`colcon build`** -> Yazdığımız kodları çalıştırılabilir hale getiren derleme komutu workspace ana klasöründe bu komutu çalıştırdığımızda `src` içindeki tüm paketleri tarayıp hazır hale getiriyor derleme bittikten sonra `source install/setup.bash` komutunu çalıştırıp yeni derlediğimiz paketleri terminale tanıtıyoruz

### Temel ROS 2 komutları
* `ros2 node list` -> Sistemde o an aktif olarak çalışan tüm node'ların isimlerini listeler
* `ros2 topic list` -> O an veri akışı olan veya açık duran tüm topic kanallarını ekrana döker
* `ros2 topic echo <topic_adi>` -> Belirttiğimiz topic üzerinden akan canlı mesajları anlık olarak terminal ekranında görmemizi sağlar (mesela `ros2 topic echo /cmd_vel` deyip motorlara hangi hız komutu gidiyor diye bakabiliyoruz)
* `ros2 run <paket_adi> <node_adi>` -> Bir paketin içindeki tek bir düğümü çalıştırır tek tek test yaparken kullanışlı
* `ros2 launch <paket_adi> <launch_dosyasi>` -> Büyük sistemlerde 10-15 tane node'u tek tek `ros2 run` ile açmak yerine hazırlanan tek bir launch dosyasıyla tüm düğümleri parametreleri ve gerekirse simülasyonla birlikte tek seferde ayağa kaldırır

---

# GAZEBO VE RViz

## 1. Simülasyon Kavramı ve Gazebo

* **Simülasyon nedir otonom araçlarda niye önemli** -> Gerçek dünyadaki bir aracın ve çevresinin bilgisayar ortamında fizik kurallarıyla taklit edilmesi otonom araçlarda hayati önem taşıyor çünkü yazdığımız kodda küçük bir hata varsa gerçek araç duvara çarpıp ciddi maddi hasar alabilir ya da birine zarar verebilir simülasyon sayesinde hem güvenli hem maliyetsiz şekilde binlerce kez test yapıp algoritmayı geliştirebiliyoruz ayrıca yağmur gece karanlığı veya aniden yola fırlayan engel gibi gerçekte zor denenecek senaryoları üretebiliyoruz
* **Gazebo nedir** -> ROS ekosistemiyle tam uyumlu çalışan açık kaynaklı 3 boyutlu robot simülatörü. içinde gelişmiş fizik motorları ışık/gölge grafikleri gerçekçi sensör taklitleri (kamera LiDAR IMU GPS gibi) ve eklenti (**plugin**) desteği bulunuyor yani robotu sanal bir parkura koyup tıpkı gerçek dünyadaymış gibi sürmemizi sağlıyor
  > [!NOT]
  > IMU: IMU (Inertial Measurement Unit – Ataletsel Ölçüm Birimi), robotun veya aracın hareketini, yönünü ve dengesini algılayan sensördür.
  >
  > İnsan iç kulağındaki denge organı gibi düşünebiliriz gözler kapalıyken bile arabanın hızlandığını fren yaptığını sağa döndüğünü ya da yokuş çıktığını nasıl hissediyorsak IMU da robotun bunları hissetmesini sağlar. Aynı sensör telefonunun ekranını yan çevirdiğinde görüntünün dönmesi için telefonda da bulunur

* **Gerçek dünya ile simülasyon arasındaki farklar** -> Simülasyon ne kadar iyi olsa da gerçek dünya kadar karmaşık ve kusurlu değil gerçekte tekerlek zeminde beklenmedik şekilde kayabilir güneş ışığı kamerayı kör edebilir LiDAR sensörü yağmurdan veya camdan yansıma yapıp hatalı ölçüm verebilir batarya azaldıkça motor performansı düşebilir simülasyon ortamı genelde daha temiz ve ideal koşullara yakın çalışır
* **Sim-to-Real (Simülasyondan Gerçeğe) kavramı** -> Simülasyonda geliştirilip sorunsuz çalışan bir yazılımın veya yapay zeka modelinin gerçek fiziksel araca aktarılması süreci aradaki o kusur farkına **Sim-to-Real Gap (boşluğu)** deniyo bu boşluğu kapatmak için simülasyonda sensörlere bilerek yapay gürültü sürtünme değişimi veya ışık farkları ekleniyor ki kod gerçek araca yüklendiğinde şaşırıp bozulmasın

---

## 2. Gazebo Mimarisi ve Temel Bileşenler

* **World (Dünya)** -> Robotun içinde hareket edeceği tüm sanal sahneyi tanımlayan dosya (`.world` veya `.sdf`) zeminin yapısı yerçekimi ışıklandırma duvarlar yollar trafik konileri ağaçlar ve sahnedeki tüm nesnelerin yerleşimi bu dosyanın içinde yer alır
* **Model** -> Dünyanın içine koyduğumuz 3 boyutlu nesnelerin her biri robotun kendisi bir model olduğu gibi sahnedeki bir ağaç masa bina ya da yol dubası da ayrı bir modeldir bir kez hazırlanan modeller farklı dünyalarda tekrar tekrar kullanılabilir
* **Plugin (Eklenti)** -> Gazebo'nun kendi standart özelliklerinin yetmediği yerde ona ekstra yetenek kazandıran küçük C++ kod parçaları örneğin sanal bir kameranın görüntüsünü alıp ROS 2 topic'ine veren ya da tekerlek motorlarına hız emri uygulayan köprü görevini bu eklentiler yapıyor
* **Physics Engine (Fizik Motoru)** -> Simülasyondaki yerçekimi çarpışma sürtünme kütle ve momentum gibi fizik kurallarını arka planda matematiksel olarak hesaplayan motor Gazebo tek bir motora bağlı değil ihtiyaca göre **ODE** (en yaygın varsayılan) **Bullet** **DART** veya **Simbody** gibi farklı fizik motorlarını seçip kullanabiliyoruz
* **Sensör simülasyonu nasıl yapılır** -> Robot modelinin üzerine sanal sensör parçaları ve bunların ilgili eklentileri ekleniyor Gazebo sahnedeki 3D nesnelere bakarak her sensörün verisini ayrı hesaplıyor
  * **Kamera** -> Sanal dünyanın o açıdan anlık görüntüsünü alıp görüntü verisi olarak üretiyor
  * **LiDAR** -> Etrafa sanal lazer ışınları gönderip duvarlara ve engellere çarpıp dönme mesafesini hesaplıyor
  * **IMU** -> Aracın simülasyondaki ivmesini ve dönüş açısını fizik motorundan okuyup gerçekçi olması için hafif sensör gürültüsü (sapmalar) ekleyerek veriyor
  * **GPS** -> Aracın sanal haritadaki X-Y koordinatını enlem ve boylam bilgisine çevirip yayınlıyor

---

## 3. Robot Modelleme (URDF & SDF)

* **URDF (Unified Robot Description Format) nedir** -> Robotun fiziksel yapısını ölçülerini ağırlığını ve parçalarını XML formatında tanımladığımız ROS'un standart robot çizim dosyası. ROS'a "bu robotun gövdesi şu boyda ağırlığı şu kadar şurada 4 tekerleği tepesinde LiDAR'ı var" diye robotu tanıtıyoruz RViz2 ve TF gibi araçlar robotun şeklini buradan okuyor
* **SDF (Simulation Description Format) nedir** -> Gazebo'nun kendi yerel formatı sadece tek bir robotu değil bütün bir dünyayı (ışıklar yerçekimi binalar zemin sürtünmesi sensör ayarları ve birden fazla robotu) tanımlayabiliyor
* **URDF ve SDF arasındaki farklar nelerdir**
  * **URDF** sadece tek bir robotun yapısını anlatır dünya ışıklandırma veya sürtünme gibi ortam özelliklerini tek başına tutamaz ayrıca kapalı mekanik döngüleri (birbirine iki farklı yerden bağlanan mekanizmalar) desteklemez
  * **SDF** ise çok daha kapsamlıdır hem tüm simülasyon dünyasını hem robotları hem de gelişmiş fizik/sensör ayarlarını destekler Gazebo arka planda kendisine verilen URDF dosyasını da otomatik olarak SDF'e çevirip kullanır
* **Link ve Joint kavramları** -> Robot modelinin iki temel yapı taşı
  * **Link** -> Robotun katı fiziksel parçaları (örneğin şasi gövde tekerlekler kamera kutusu LiDAR kasası) bunların görsel şekli çarpışma sınırları ve ağırlığı tanımlanır. Kemikler diyebiliriz
  * **Joint** -> İki link'in birbirine nasıl bağlandığını ve nasıl hareket ettiğini belirleyen eklem noktaları mesela gövde ile LiDAR birbirine sabit (`fixed`) bağlanırken tekerlekler sürekli dönebilen (`continuous`) direksiyon ise belirli açıda dönebilen (`revolute`) joint ile bağlanır. Eklemler diyebiliriz.
* **Xacro nedir neden kullanılır** -> Açılımı XML Macros yani URDF dosyalarını daha temiz ve akıllı yazmamızı sağlayan bir makro aracı normal URDF'te 4 tekerlek varsa aynı uzun kod bloğunu 4 kere kopyala-yapıştır yapmak gerekiyor Xacro ile matematiksel hesaplama değişken tanımlama (mesela `tekerlek_yaricapi`) ve tek şablondan 4 tekerlek üretme işini kolayca yapıp sonradan otomatik olarak saf URDF'e çeviriyoruz

---

## 4. RViz2 ve Görselleştirme

* **RViz2 nedir** -> Açılımı ROS Visualization 2 yani robotun sensörlerinden gelen verileri ve ROS 2 içinde dönen bilgileri 3 boyutlu ekranda izlememizi sağlayan görselleştirme ve hata ayıklama aracı robotun etrafı doğru algılayıp algılamadığını anlık olarak buradan takip ediyoruz
* **Gazebo ile RViz2 arasındaki farklar** -> İkisi sık karıştırılır ama tamamen farklı işler yapar
* **Gazebo** gerçek dünyayı yerçekimini çarpışmaları ve sensörleri taklit eden bir **fizik simülatörüdür**
* **RViz2** ise hiçbir fizik hesabı yapmayan sadece ROS 2 topic'lerinden akan verileri ekrana çizen bir **görselleştirme monitörüdür** kısaca Gazebo gerçek dünyayı taklit eder RViz2 ise robotun beyninin dünyayı nasıl gördüğünü gösterir
* **RViz2'de hangi veriler görselleştirilebilir**
  * **LiDAR (`/scan` veya PointCloud)** -> Lazerin çarptığı noktalar renkli çizgi ve nokta bulutu olarak görünür
  * **Kamera** -> Aracın gördüğü canlı görüntü küçük bir pencerede izlenebilir
  * **TF (Transform)** -> Robotun parçalarının ve sensörlerinin 3 boyutlu eksen okları (X-Y-Z) ve birbirine göre konumları görülür
  * **Map (Harita)** -> Aracın cıkardığ veya hazır yüklenen 2D/3D ortam haritası çizilir
  * **Path (Rota)** -> Navigasyon algoritmasının hedefe gitmek için çizdiği yol çizgisi takip edilir
* **Fixed Frame kavramı** -> RViz2'de ekrandaki tüm verilerin hangi sabit referans noktasına göre çizileceğini belirleyen ana koordinat merkezi mesela Fixed Frame olarak **`map`** veya **`odom`** seçersek harita sabit durur araç ekranda hareket eder eğer **`base_link`** (aracın gövdesi) seçersek araç hep ekranın ortasında sabit durur ve etraftaki engellerle harita araca göre kayarak görünür

---

## 5. Gazebo + ROS 2 + RViz2 Entegrasyonu

* **Gazebo'da üretilen sensör verileri ROS 2'ye nasıl aktarılır** -> Gazebo ile ROS 2 kendi başlarına ayrı çalışan programlar aralarında köprü kuran **`ros_gz_bridge`** (eski sürümde `gazebo_ros` pluginleri) kullanılır bu köprü Gazebo'daki sanal LiDAR veya kamera verisini alıp ROS 2 mesaj tipine çevirir ve `/scan` veya `/camera/image_raw` gibi topic'lere yayınlar
* **ROS 2 düğümleri simülasyondaki aracı nasıl kontrol eder** -> Bizim yazdığımız sürüş kodu (veya klavye kontrol paketi) gitmek istediğimiz hız ve dönüş açısını /cmd_vel kanalına geometry_msgs/Twist mesajı olarak yolluyor aradaki köprü/eklenti bu emri alıp Gazebo'daki aracın tekerlek eklemlerine güç olarak uyguluyor ve araç sanal pistte hareket ediyor
* **Örnek sistem akışı (Gazebo -> ROS 2 -> RViz2)**

> **[Gazebo Simülasyonu]** -> Sanal parkurda aracı ve sensörleri fizik kurallarıyla çalıştırır üretilen sahte ama gerçekçi LiDAR ve kamera verilerini köprü üzerinden ROS 2'ye aktarır
> ↓
> **[ROS 2 Algılama & Karar Düğümleri]** -> `/scan` ve `/camera/image_raw` topic'lerini dinler engelleri ve yolu analiz edip aracın ne yapacağına karar verir hız/yön emrini `/cmd_vel` topic'ine yayınlar
> ↓
> **[Gazebo Hareket Kontrolü]** *(Geri Bildirim Döngüsü)* -> `/cmd_vel` komutunu alıp simülasyondaki aracın tekerleklerini döndürür araç ilerledikçe yeni sensör verileri tekrar üretilir
> ↓
> **[RViz2 Görselleştirme]** -> Aynı anda ROS 2 topic'lerini (`/scan` `/tf` `/map` `/path`) dinleyerek robotun engelleri nasıl gördüğünü konumunu ve çizdiği rotayı bizim ekranımızda 3D olarak canlı gösterir
