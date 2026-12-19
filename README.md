# Bilişim Kulübü Duyuru Sunucusu

**Hüseyin Alp Garip** · Ubuntu 24.04 LTS (WSL) · Port **8355**

Sunucu çalışırken duyurulara aynı bilgisayardan [http://localhost:8355](http://localhost:8355) adresiyle ulaşabiliyorum.

## Uygulama adımları

0. **GitHub bağlantısı** — GitHub'da herkese açık bir depo oluşturdum. SSH bağlantısını test edip depoyu Ubuntu'da `~/kulup-sunucu` dizinine klonladım.
1. **Makine bilgileri** — Bellek, disk, işlemci ve ağ bilgilerini kontrol ettim. Ubuntu'da 7,7 GiB bellek ve 12 mantıksal işlemci gördüm.
2. **Klasör ve izinler** — Kendimi `kulup` grubuna ekledim. `/srv/kulup` klasörüne 775 izni vererek sahibinin ve grubun yazabilmesini, diğer kullanıcıların ise yalnızca okuma ve dizine giriş yetkisine sahip olmasını sağladım.
3. **Web sunucusu** — Nginx'in varsayılan site ayarlarında IPv4 ve IPv6 için 8355 portunu, yayın klasörü olarak da `/srv/kulup` dizinini belirledim. Ayarları test ettikten sonra servisi yeniden başlattım ve açılışta çalışmasını etkinleştirdim.
4. **Duyurular ve Cron** — `duyuru.sh` betiği `duyurular.txt` dosyasındaki satırları sayıp duyuruları güncelleme saatiyle birlikte `/srv/kulup/index.html` dosyasına yazıyor. Cron görevini beş dakikada bir çalışacak şekilde ayarladım ve dördüncü duyurunun betiği elle çalıştırmadan saat 01.55'te yayımlandığını gördüm.
5. **Ağ testi** — `ss` ile 8355 portunun dinlendiğini, `curl -I` ile sunucunun `200 OK` döndürdüğünü doğruladım. Sayfayı Windows'taki tarayıcımdan da açtım.
6. **Günlükler** — Servis ve erişim günlüklerinin son beşer kaydını inceledim. Yerel IPv6 adresinden (`::1`) saat 01.58.02'de ana sayfaya yapılan GET isteğinin 200 koduyla yanıtlandığını gördüm.
7. **Yedekleme** — `/srv/kulup` klasörünü tarihli bir tar.gz arşivi olarak `~/yedek` dizinine kaydettim. Arşivi çıkarmadan içeriğini listeleyip `index.html` dosyasını kontrol ettim.
8. **GitHub kayıtları** — Komut çıktılarını `kanitlar/` dizininde topladım ve her adımı ayrı bir Git kaydıyla GitHub'a gönderdim.

## Yapay zekâ kullanımı

WSL ve Nginx kurulumu, Linux komutlarının seçimi, Bash betiğindeki eksik satırların tamamlanması, Cron ayarları ve Git işlemlerinde ChatGPT'den yardım aldım. Boş satırın duyuru sayısını artırması ve servis günlüğünde kayıt görünmemesi gibi sorunları çözerken ve bu README taslağını hazırlarken de ChatGPT kullandım.

