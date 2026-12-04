# Docker

## 1. Docker Nedir

* **Docker nedir** -> Uygulamaları ve çalışmak için ihtiyaç duydukları her şeyi (kütüphaneler ve ayarlar) tek bir paket halinde izole bir şekilde çalıştırmamızı sağlayan konteyner platformu. sanal makine gibi koca bir işletim sistemini baştan kurmak yerine mevcut Linux çekirdeğini paylaşarak çok daha hafif ve hızlı çalışıyor
* **Neden kullanılır** -> Robotik ve yazılım projelerinde başka bilgisayara taşıdığımızda çalışmama sorununu bitiriyor mesela bir projede Ubuntu 20.04 ve ROS 1 gerekirken diğerinde Ubuntu 22.04 ve ROS 2 gerekebiliyor Docker sayesinde ikisini birbirine karıştırmadan aynı bilgisayarda ayrı ayrı çalıştırabiliyoruz

---

## 2. Image, Container ve Dockerfile Farkı

* **Dockerfile** -> İçinde "hangi temel sistemi al hangi paketleri kur hangi dosyayı kopyala hangi komutu çalıştır" gibi adım adım tariflerin yazılı olduğu düz metin (reçete)
* **Image (İmaj)** -> `Dockerfile` tarifinin derlenmiş halidir yani uygulama ve tüm bağımlılıkların(programın çalışmak için ihtiyaç duyduğu hazır kod paketleri kütüphaneler ve araçlar) donmuş şablonu/kalıbı gibi düşünebiliriz kurabiye kalıbı gibi tek başına çalışmaz ama ondan birden fazla container üretebiliyoruz
* **Container (Konteyner)** -> `Image` kalıbından oluşturulmuş canlı ve çalışan ortamdır kalıp kurabiye kalıbıysa container o kalıptan çıkmış çalışan kurabiyedir içinde komut çalıştırabilir dosya düzenleyebilir kapatıp tekrar açabilirsin

---

## 3. Kurulum 

* **Docker Desktop (uygulama) nasıl kurulur** -> Genelde Windows veya macOS tarafında (ya da masaüstü arayüzü istenen sistemlerde) resmi Docker sitesinden kurulum paketi indirilerek ya da paket yöneticisiyle kuruluyor arayüzü üzerinden container ve image'ları görsel olarak yönetmemizi sağlıyor ancak Linux'ta arka planda ekstra sanal makine katmanı çalıştırdığı için doğrudan Docker Engine tercih edilebiliyor
* **Terminalden Docker Engine nasıl kurulur (Ubuntu'da)** -> Önce varsa eski/çakışan paketler temizleniyor ardından `apt` paket listesi güncellenip `ca-certificates` ve `curl` gibi gerekli araçlar kuruluyor Docker'ın resmi GPG anahtarı ve `apt` deposu sisteme eklendikten sonra `docker-ce` `docker-ce-cli` ve `containerd.io` paketleri `apt` üzerinden kuruluyor kurulum sonrası kullanıcıyı `docker` grubuna ekleyince her komutta `sudo` yazmak zorunda kalmıyoruz
* **`docker run hello-world` komutu ne işe yarar** -> Docker kurulumunun gerçekten çalışıp çalışmadığını test eden klasik başlangıç komutu bilgisayarda `hello-world` image'ı yoksa otomatik olarak Docker Hub'dan indiriyor ondan bir container oluşturup çalıştırıyor ekrana Docker'ın düzgün çalıştığını anlatan kısa bir mesaj geliyor ve işini bitirince container kapanıyor

---

## 4. Temel Docker Komutları

* **`docker ps` ve `docker images`** 
  * `docker ps` -> Şu an arka planda aktif olarak çalışan container'ları listeler (`-a` parametresi eklenirse durmuş olanları da gösterir)
  * `docker images` -> Bilgisayarda kayıtlı duran tüm image şablonlarını listeler
* **`docker stop`** -> Şu an çalışan bir containerı düzgün bir şekilde durdurur (container ID'si veya adı verilerek kullanılır)
