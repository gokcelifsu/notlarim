# Docker Çalışma Notları


## 1. Docker neyi çözüyor?
Normalde bir kodu başka bilgisayara taşıyınca Python sürümü, paket çakışması, eksik kütüphane ya da işletim sistemi farkı yüzünden bozulabiliyor. Docker, uygulamayı ve çalışması için gereken ortamı tek bir paket halinde izole ediyor. Böylece "bende çalışıyordu" sorunu azalıyor.

## 2. Image ile container farkı
- **Image:** Hazır kalıp / fotoğraf gibi düşün. İçinde işletim sistemi katmanı, kurulu araçlar ve uygulama dosyaları var; dokunulmayan kalıp gibi davranıyor.
- **Container:** O kalıptan ayağa kaldırılan canlı örnek. Aynı image'dan birden fazla container açabiliyorum. İçeride dosya silersem veya ayar bozarsam bu doğrudan image'ı değiştirmiyor; volume bağlamadıysam container kapanınca o değişiklikler de gidiyor.
- **Volume:** Container'ın geçici dünyasıyla bilgisayarım arasındaki köprü. Bilgisayardaki bir klasörle container arasındaki ortak alan. Kayıt dosyalarını veya kodları kalıcı tutmak için kullanılıyor.

## 3. Dockerfile
Kendi ortamımı tarif ettiğim reçete gibi:
- `FROM`: Hangi temel image'dan başlayacağımı seçiyor (örneğin `python:3.10-slim`).
- `RUN`: Image inşa edilirken ( adımların okunup dockerın imagei oluşturduğu an) komut çalıştırıyor; mesela `pip install ...` ile paketleri içine gömüyor.
- `COPY`: Bilgisayardaki dosyaları image'ın içine kopyalıyor.
- `CMD`: Container açıldığında varsayılan olarak hangi komutun çalışacağını söylüyor.
- `WORKDIR`: İçeride çalışılacak varsayılan klasörü seçer.

- `from` taban katman > hazır python
- `workdir` ikinci katman > klasör
- `run` üçüncü katman > paketler
- `copy` dördüncü katman > kod

Not: `RUN` build sırasında bir kere çalışıp katman üretiyor, `CMD` ise container her başlatıldığında devreye giriyor. (mesela `pip install roslibpy` bir kere yapılır ve image içine gömülür sonraki her açılışta hazırdır.)

## 4. Temel komutlar ve ne işe yaradıkları
- `docker pull ubuntu:20.04`: İlgili image'ı indiriyor.
- `docker images`: Bilgisayardaki image'ları listeliyor.
- `docker run -it --rm ubuntu:20.04`: Etkileşimli terminal açıyor (`-it`), iş bitip çıkınca container'ı otomatik siliyor (`--rm`).
- `docker ps` / `docker ps -a`: O an çalışan containerları (ps) ya da durmuş olanlar dahil hepsini gösteriyor (ps -a)
- `docker exec -it <container> bash`: Zaten çalışan container'ın içine ikinci bir terminal açıyor. (exec çalışanın içine girer)
- `docker stop`: Container'ı düzgünce durduruyor.
- `docker rm`: Durmuş container'ı siliyor.
- `docker rmi`: Image'ı diskten kaldırıyor.

## 5. `docker run` ile Docker Compose farkı
Tek bir container'ı hızlıca deneyeceksem `docker run` yetiyor. Ama servis adı, build klasörü, ağ ayarı (`network_mode` vb.) gibi şeyleri her seferinde uzun uzun yazmak hem yorucu hem hataya açık. Docker Compose bunları tek bir `docker-compose.yml` dosyasında topluyor; `docker compose up` ile ayağa kaldırıp `docker compose down` ile topluca indiriyorum.

## 6. Bazı hatalar
- `permission denied` (`docker.sock`): Kullanıcı `docker` grubunda değilse ya da grup değişikliği yeni açılan terminale henüz yansımadıysa çıkıyor. Oturumu kapatıp açmak veya grubu yenilemek gerekiyor.
- Port çakışması: Arka planda eski bir süreç aynı portu tutuyorsa yeni başlatma hata veriyor.

## Rosbag2:
Topic mesajlarını kaydedip sonra aynı zamanlamayla oynatır araç olmadan test yapabiliriz.

## ROS'a bağlanma yolları: rosbridge ve UDP köprüsü
Container içindeki kodun doğrudan ROS 2 ile konuşabilmesi için iki yol var. Ben **rosbridge** tarafını seçtim çünkü sıfırdan mesaj taşıma düzeni kurmakla uğraşmak istemedim.
- **rosbridge (seçtiğim yol):** Hazır bir köprü sunduğu için container içindeki kodu ROS 2 Foxy'ye bağlamak daha pratik oluyor; ekstra haberleşme protokolü yazmaya gerek kalmıyor. Buna karşılık ana bilgisayarda `rosbridge` servisinin hep açık kalması gerekiyor. Ayrıca port çakışması, servisin kapanması ya da bağlantı kopması gibi durumlarda nerede takıldığını anlamak için ekstra kontrol ve log bakma işi çıkıyor. (kodu roslibpy ile 9090 portuna bağlıyoruz kolay ama rosbridge açık olmazsa konuşamıyoruz)
- **UDP köprüsü (diğer yol):** Burada hazır bir köprü yok; container'daki kod doğrudan UDP paketi atıyor, bilgisayardaki küçük bir ROS 2 düğümü de bunu yakalayıp topic'e çeviriyor (gerekiyorsa cevabı geri yolluyor). Kurulum yükü ve dış servis bağımlılığı azalıyor ama köprü kodunu kendin yazdığın için mesaj tipleri arttıkça veya iki yönlü akış karmaşıklaştıkça bakımını üstlenmek zorunda kalıyorsun. (kod paket fırlatıyor ubuntudaki küçük nodeu yakalayıp topice çeviriyor ek kurulum yok ama bakımı bizde ve paket kaybolabilir)
- **Kayit Klasörü:** `ros2 bag record` ile kayıt aldığımda `kayit` klasörünün içinde tek bir video dosyası gibi değil, kaydı ayakta tutan birkaç parça oluşuyor.
- `kayit_0.db3`: Asıl kayıt veritabanı; topic'lerden gelen mesajların sırasıyla tutulduğu yer burası. Oynatma (`play`) yaptığında veriler buradan okunuyor.
- `metadata.yaml`: Kaydın künyesi gibi düşünülebilir; kaydın ne kadar sürdüğü, toplam kaç mesaj olduğu, hangi topic'lerin kaydedildiği ve veri tipi bilgileri bu dosyada duruyor.
- Geçici çalışma dosyaları (`-wal` ve `-shm` uzantılı olanlar): Kayıt veya oynatma sırasında veritabanı yazma/okuma işlemini hızlandırmak ve çakışmayı önlemek için arka planda açılan yardımcı dosyalar. İşlem düzgün bittiğinde çoğu zaman temizlenir ama süreç yarım kalırsa klasörde takılı kalmış halde görebiliyorum.
