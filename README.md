# BSAT Kulüp Sunucusu

- **Ad Soyad:** Tunahan Akgül
- **Port:** 8059

## Adımlar

- **Adım 0 – Depo ve SSH:** GitHub üzerinde herkese açık `bsat-kulup-sunucu` deposunu oluşturup SSH anahtarımla Windows WSL Ubuntu ortamına (`~/kulup-sunucu`) klonladım ve `kanitlar/` klasörünü açtım.
- **Adım 1 – Makineyi Tanıma:** `free -h`, `df -h /`, `nproc` ve `ip -br a` komutlarıyla RAM (7.5 GiB), kök disk (`/dev/sdd`, 1007G), işlemci çekirdeği sayısı (16) ve ağ arayüzü/IP bilgilerini (`eth0: 172.31.80.106/20`) `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 – Kulüp Klasörü ve İzinler:** `kulup` grubunu oluşturup `tunahan` kullanıcısını ekledim; `/srv/kulup` klasörünün sahibini `tunahan:kulup`, izinlerini ise `775` (`drwxrwxr-x`) olarak ayarladım.
- **Adım 3 – Web Sunucusu (Nginx):** Nginx'i kurup `/etc/nginx/sites-available/default` dosyasında portu `8059` ve kök dizini `/srv/kulup` olarak güncelledim; `nginx -t` ile test edip servisi yeniden başlattım ve açılışta otomatik çalışacak şekilde etkinleştirdim.
- **Adım 4 – Duyuru Betiği ve Cron:** `duyurular.txt` satırlarını okuyup `/srv/kulup/index.html` üreten `duyuru.sh` betiğini yazdım, `chmod +x` ile çalıştırma izni verdim ve cron ile her 5 dakikada bir çalışmasını sağladım.
- **Adım 5 – Ağdan Kontrol:** `ss -tln | grep 8059` ile portun dinlendiğini, `curl -I http://localhost:8059` ve Windows tarayıcısı ile `HTTP/1.1 200 OK` yanıtı döndüğünü doğruladım.
- **Adım 6 – Günlükler:** `journalctl` ile `nginx` servis günlüğünün son 5 satırını ve `/var/log/nginx/access.log` dosyasının son satırlarını `kanitlar/6-gunluk.txt` dosyasına aldım.
- **Adım 7 – Yedekleme:** `/srv/kulup` dizinini `tar` ile `~/yedek/kulup-2026-12-20.tar.gz` arşivine yedekledim ve arşivi açmadan içeriğini `kanitlar/7-yedek.txt` dosyasına listeledim.

## Yapay Zekâ Kullanımı

Ortam seçiminde (VirtualBox yerine WSL Ubuntu kurulumunda), komut ve bayrakların ne yaptığını anlamada, terminal çıktılarını yorumlamada ve karşılaştığım küçük hataları (yazım hataları, boş satır, tekrarlı günlük ve yedek dosyası) düzeltmede Gemini'den yararlandım. Tüm komutları Ubuntu terminalinde kendim çalıştırdım ve çıktıları kontrol ettim.
