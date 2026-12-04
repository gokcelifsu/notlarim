# Ubuntu ve Linux Notları

## 1. Ubuntu ve Linux 

### Linux ve Ubuntu ne demek
* **Linux** aslında tek başına bildiğimiz bir masaüstü sistemi değil bir işletim sistemi çekirdeği yani **kernel**
  * **Kernel** dediğimiz şey bilgisayarın donanımı yani işlemci RAM ekran kartı sensörler ile kullandığımız programlar arasında iletişimi kuran ana motor
  * Açık kaynaklı ve ücretsiz kodları herkes inceleyebildiği için güvenlik açıkları hızlı kapanıyor bu yüzden virüs riski çok düşük ve sistem kararlı çalışıyor
  * Sadece bilgisayarlarda değil internet sunucularında Android telefonlarda süper bilgisayarlarda **IoT** cihazlarda ve robotlarda hep Linux çekirdeği kullanılıyor
  * **IoT** "internet of things" yani "nesnelerin interneti" demek akıllı priz kombi gibi internete bağlanıp veri toplayan cihazlar
* **Dağıtım / Distro** -> Linux tek başına sadece çekirdek olduğu için etrafına masaüstü arayüzü dosya yöneticisi ayarlar ve uygulama mağazası ekleyip paketliyorlar bu hazır sistemlere dağıtım deniyor
* **Ubuntu** -> **Debian** diye çok köklü ve sağlam bir Linux tabanı üzerine kurulmuş en yaygın ve kullanımı en kolay dağıtım (linux evin temeli debian ana mimari ubuntu eşyalı full paket hali)
  * Topluluğu çok geniş bir hata aldığımda internette çözümü hemen bulunuyor
* **Canonical** -> Ubuntu'yu 2004'te kuran ve geliştiren şirket kurucusu Mark Shuttleworth
  * Bireysel kullanıcıya Ubuntu'yu ücretsiz veriyor gelirini şirketlere sattığı teknik destek bulut hizmetleri ve **Ubuntu Pro** güvenlik paketlerinden sağlıyor

### LTS 
* **LTS** açılımı Long Term Support yani Uzun Süreli Destek demek
* Ubuntu'nun normal ara sürümleri 6 ayda bir çıkıyor ama sadece 9 ay destek alıyor
* **LTS sürümleri** ise 2 yılda bir çift yılların Nisan ayında çıkıyor ve 5 yıl boyunca ücretsiz güvenlik güncellemesi alıyor Ubuntu Pro ile bu süre 10 yıla kadar uzayabiliyor
* Sürüm numarası mantığı direkt tarihi veriyor mesela **22.04** demek 2022 yılının 4. ayı yani Nisan demek
* Uzun soluklu yazılım veya robotik projelerinde sorun yaşamamak için ara sürüm yerine her zaman LTS seçmeliyim

### Sürümler arası farklar
* **20.04 LTS - Focal Fossa** -> Nisan 2020 çıkışlı standart desteği Nisan 2025'te bitti artık eski sayılır eskiden **ROS 1 Noetic** ve **ROS 2 Foxy** için standarttı ama eski bir proje gerekmiyorsa sıfırdan bununla başlamam
* **22.04 LTS - Jammy Jellyfish** -> Nisan 2022 çıkışlı desteği Nisan 2027'ye kadar sürüyor **ROS 2 Humble** için ana sürüm şu an robotikte en oturmuş ve en az sürpriz çıkaran sürüm bu
* **24.04 LTS - Noble Numbat** -> Nisan 2024 çıkışlı desteği Nisan 2029'a kadar devam ediyor içinde daha yeni olan **Linux 6.8** çekirdeği var yeni nesil donanımlarla uyumu ve performansı daha iyi robotikte **ROS 2 Jazzy** destekliyor

### Robotik ve otonom araçlarda neden Linux kullanılıyor
* **ROS uyumu** -> **ROS** yani Robot Operating System robotik dünyasının standart yazılım altyapısı demek ROS ve ROS 2 doğrudan Ubuntu üstünde çalışacak şekilde geliştiriliyor Windows'ta kullanmaya çalışmak ciddi uyumluluk sorunları ve zaman kaybı çıkarıyor
* **Hafiflik ve kontrol** -> Windows arka planda habersiz güncellemeler ve birçok servis çalıştırarak kaynak tüketiyor Linux açık kaynak olduğu için gereksiz servisleri kapatıp sistemi hafifletebiliyoruz hatta donanıma özel çekirdek bile derlenebiliyor
* **Gerçek zamanlılık / Real-Time** -> **Real-Time** verinin beklemeden anlık olarak işlenmesi demek otonom araçta **LiDAR** yani lazerli mesafe tarayıcı kamera radar ve **IMU** yani hareket yön sensörü gibi parçalardan saniyede yoğun veri akıyor aracın engeli fark edip milisaniyeler içinde karar vermesi gerekiyor Linux donanımı verimli kullandığı için bu gecikmeyi en aza indiriyor
* **Geliştirme ve uzaktan yönetim** -> Robotikte temel diller olan **C++** ve **Python** Linux'ta sorunsuz çalışıyor **Bash** dediğimiz terminal arayüzünden tek komutla kütüphane kurmak ve işleri otomatize etmek çok kolay
  * Ayrıca **SSH** yani ağ üzerinden başka bir bilgisayara uzaktan bağlanma protokolü sayesinde robotun içindeki bilgisayara ekran klavye takmadan kendi bilgisayarımdan kablosuz bağlanıp her şeyi yönetebiliyorum

---

## 2. Kurulum 

### Dual Boot nedir ve kaç GB alan gerekir
* **Dual Boot** -> Mevcut Windows'u silmeden diski ikiye bölüp yanına Ubuntu kurmak demek bilgisayar açılırken **GRUB** adında bir başlangıç menüsü geliyor ok tuşlarıyla Windows mu Ubuntu mu açılacak oradan seçiliyor
* **Alan ihtiyacı** -> Resmi minimum 25 GB ama bu sadece boş sisteme yetiyor içine ROS paketleri kütüphaneler kod editörleri simülasyonlar ve kendi projelerim eklendiğinde alan hızla doluyor o yüzden en az 50 - 100 GB disk uygunsa 80 - 100 GB civarı ayırmak en sağlıklı yol

### Kurulum adımları nasıl işliyor
1. **Diskte yer açma** -> Windows'ta Disk Yönetimi açılıyor mevcut diske sağ tıklayıp **Birimi Küçült / Shrink Volume** diyerek yer açıyoruz oluşan boş alan **Ayrılmamış / Unallocated** yani hiçbir sürücü harfi atanmamış ham boş alan olarak kalmalı oraya yeni D sürücüsü oluşturmuyoruz
2. **Kurulum USB'si hazırlama** -> Ubuntu'nun resmi sitesinden **ISO** yani işletim sistemi kurulum kalıp dosyasını indiriyoruz **Rufus** veya **BalenaEtcher** programıyla boş bir USB belleğe yazdırıyoruz bu işlemde USB içindeki her şey siliniyor
3. **BIOS / UEFI ayarları** -> **BIOS** veya yeni adıyla **UEFI** bilgisayarın işletim sistemi açılmadan önceki temel donanım ayar ekranı bilgisayarı yeniden başlatıp açılışta F2 F12 Esc veya Del hangisiyse ona basıp sistemi USB'den başlatıyoruz
   * Kurulumda çakışma olmaması için öncesinde Windows'tan bilgisayarın tam kapanmayıp hızlı açılmasını sağlayan **Fast Startup** ayarını gerekirse BIOS'tan farklı sistem kurulmasını engelleyebilen **Secure Boot** güvenliğini kapatmak gerekebiliyor (*bios/uefı* bilgisayarın güç tuşuna bastığın anda Windows veya Ubuntu daha açılmadan devreye giren doğrudan anakartın içine gömülü ilk başlangıç yazılımları uefı daha hızlı yeni nesil)
4. **Kurulum ekranı** -> Disk seçiminde **Ubuntu'yu Windows Boot Manager yanına kur** seçeneğini işaretliyoruz dikkat etmem gereken nokta **Diski sil ve Ubuntu yükle** seçeneğine kesinlikle basmamak yoksa Windows tamamen gider kurulum bitince açılışta GRUB menüsü aktif oluyor

### Ubuntu sürümleri arasında geçiş yapılabilir mi
* Format atmadan ve dosyaları silmeden terminalden `sudo do-release-upgrade` komutuyla ya da Yazılım Güncelleyici üzerinden bir üst LTS sürümüne mesela 22.04'ten 24.04'e yükseltme yapılabiliyor
* **Dikkat** -> ROS sürümleri Ubuntu sürümüne sıkı sıkıya bağlı ROS 2 Humble sadece 22.04'te Jazzy sadece 24.04'te resmi olarak destekleniyor bu yüzden proje devam ederken kontrol etmeden sürüm yükseltmek kütüphanelerin ve bağımlılıkların bozulmasına yol açabiliyor

### Kurulumdan önce neden yedek alınır
* Disk bölümleme ekranında Windows'un bulunduğu bölümü seçersem tüm kişisel dosyalarım ve projelerim kalıcı olarak silinebilir
* Kurulum sırasında elektrik kesilirse şarj biterse veya diske yazma hatası yaşanırsa **Bootloader / EFI** dediğimiz yani bilgisayarın hangi işletim sistemini açacağını gösteren başlangıç dosyaları bozulabiliyor o durumda Ubuntu kurulmadığı gibi Windows da açılmayabilir
* Özellikle ekran kartı mesela NVIDIA veya Wi-Fi sürücülerinde beklenmedik bir sorun çıkıp sistemi sıfırlamam gerekirse önemli dosyaların harici diskte veya bulutta yedekli olması geri dönüşü garantiye alıyor

## 3. Komutlar

### Temel gezinme ve dosya komutları
* **pwd** (Print Working Directory) -> Şu an hangi klasörün içinde olduğumuzu tam dosya yoluyla ekrana yazıyor terminalde nerede olduğumu kaybettiğimde buna bakıyorum
* **ls** (List) -> Bulunduğumuz klasörün içindeki tüm dosya ve klasörleri listeliyor sonuna `-la` eklersek (`ls -la`) gizli dosyaları ve boyut tarih gibi detayları da gösteriyor
* **cd** (Change Directory) -> Klasörler arası geçiş yapmayı sağlıyor `cd belgeler` yazınca o klasöre giriyor `cd ..` yazınca bir üst klasöre çıkıyor sadece `cd` yazınca direkt ana klasöre dönüyor
* **mkdir** (Make Directory) -> Yeni boş bir klasör oluşturuyor mesela `mkdir projeler`
* **touch** -> Yeni boş bir dosya oluşturuyor mesela `touch notlar.txt`
* **rm** (Remove) -> Dosya siliyor `rm notlar.txt` gibi ama dikkat etmek lazım Windows'taki gibi çöp kutusuna gitmiyor direkt kalıcı siliniyor klasör ve içindekileri silmek için `rm -r klasor_adi` yazılıyor
* **cp** (Copy) -> Dosya veya klasör kopyalıyor mesela `cp not.txt yedek.txt` klasör kopyalarken sonuna `-r` ekleniyor (`cp -r klasor1 klasor2`)
* **mv** (Move) -> İki işi birden yapıyor dosyayı başka klasöre taşıyor (`mv not.txt belgeler/`) ya da aynı yerdeyken adını değiştiriyor (`mv eski.txt yeni.txt`)
* **cat** (Concatenate) -> Bir dosyanın içindeki yazıları düzenleyici açmadan direkt terminal ekranına döküyor hızlıca içine bakmak için pratik
* **nano** -> Terminal içinde çalışan basit metin düzenleyici `nano notlar.txt` deyip dosyayı düzenleyebiliyorum işim bitince `Ctrl + O` ile kaydedip `Ctrl + X` ile çıkılıyor

### Yönetici yetkisi ve paket güncelleme
* **sudo** (SuperUser Do) -> Yönetici olarak çalıştır demek sistem dosyalarına dokunan program kuran veya önemli ayar değiştiren komutların başına yazılıyor ve güvenlik için şifre istiyor Windows'taki yönetici olarak çalıştır mantığının aynısı
* **apt** -> Ubuntu ve Debian tabanlı sistemlerde internetten tek komutla program indirip kuran paket yöneticisi
* **apt update ve apt upgrade farkı**
  * `sudo apt update` -> Kurulu programları güncellemiyor sadece internet depolarına bağlanıp hangi programın yeni sürümü çıkmış diye eldeki paket listesini yeniliyor bir nevi market kataloğunu güncellemek gibi
  * `sudo apt upgrade` -> `update` ile yenilenen listeye bakarak bilgisayardaki programların yeni sürümlerini gerçekten indirip kuruyor o yüzden önce hep `update` sonra `upgrade` çalıştırılıyor

