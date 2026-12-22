# Gizlilik ve çalışma bildirimleri

**WireVira 1.0.16 · 21 Aralık 2026**  
Yayıncı ve iletişim kişisi Gökhan Özçetin’dir.

## Tercih sizin

Kurulum ve çalışma bildirimleri bu dağıtımda varsayılan olarak açıktır. İsterseniz kurulumdan önce veya sonra kapatabilirsiniz. Discord bağlantısını kullanmak için bu bildirimlerin açık olması gerekmez.

| Zaman | Gönderimi durdurma |
| --- | --- |
| Kurulumdan önce | Kurulum ekranı → Kurulum ve çalışma durumu → Gönderimi durdur |
| Kurulumdan sonra | Ayarlar → Genel → Kurulum bilgileri → Gönderimi durdur |

Aynı ekrandan **Gönderimi başlat** seçilirse mevcut kurulum kimliği yeniden kullanılır.

## Hangi bilgiler iletilir?

Amaç toplam kurulum sayısını ve o sırada çalışan WireVira kurulumlarını izlemektir. Uygulama, kurulum doğrulandıktan sonra yayıncının `https://wirevira.gokhanozcetin.com` adresine HTTPS üzerinden bildirim gönderir. Discord oturumu açılması gerekmez.

- **Rastgele kurulum kimliği** · Bir kurulumu diğerinden ayırır. Bilgisayar adından veya donanımdan türetilmez.
- **Olay türü** · İlk kurulum bildirimi ya da uygulamanın çalıştığını gösteren durum bildirimi.
- **WireVira sürümü** · Bildirimi gönderen yazılım sürümü.

WireVira, yalnızca bildirim alanında çalışsa veya Discord kapalı olsa da yaklaşık 30 saniyede bir durum bildirimi gönderebilir. Son 90 saniyede bildirim gönderen kurulumlar etkin görünür. Bu sayı kullanıcıların o anda Discord’da olduğunu göstermez.

İstatistik bildirimlerinde bilgisayar adı, Windows kullanıcı adı, donanım bilgileri, Discord hesabı, parola, sohbet, ses içeriği veya yerel tanı raporu yer almaz. İnternet bağlantısı sırasında sunucu ve altyapı sağlayıcıları IP adresi, istek saati ve benzeri erişim bilgilerini kendi günlüklerine yazabilir.

## Saklama ve silme

İstatistik veritabanı kurulum kimliğinin sunucuya özgü bir özetini, ilk bildirim zamanını ve ilk sürümü tutar. Yönetim ekranında kısa bir kurulum kodu görünür. Etkinlik tablosundaki son bildirim zamanı 90 saniyeyi doldurduğunda ilgili satır sonraki bildirim veya rapor işleminde temizlenir.

Kalıcı kurulum kayıtları için otomatik silme süresi tanımlanmamıştır. Gönderimi durdurmak ya da yazılımı kaldırmak önceki kayıtları otomatik silmez. Verilerle ilgili bilgi veya silme talebi için aşağıdaki e-posta adresini kullanın. Kurulum kodu gerekirse yalnızca özel yazışmada paylaşın.

## Bağlantı ve yerel tanılama

WireVira, Discord masaüstü uygulaması ve gerektiğinde insan doğrulaması için yerel bağlantı sağlar. Discord ve hCaptcha kendi hizmetlerini işletir. Ad çözümlemesinde Google veya Cloudflare üzerinden HTTPS ile DNS ve sistem çözümleyicisi kullanılabilir. Uygulama tüm cihaz trafiğini taşımaz.

Açılış denetimi yerel Discord günlüklerindeki güncel hata işaretlerini inceler. Ses tanısı istendiğinde Discord’a ait yerel UDP soketleri sayılabilir ve yakın tarihli WebRTC hata türleri ayırt edilebilir. WireVira bu tanı raporlarını istatistik sunucusuna göndermez.

GitHub, belgeler ve kurulum dosyasının dağıtımı için kullanılır. WireVira kurulum ve etkinlik sayaçları uygulamanın gönderdiği bildirimlerden oluşur. GitHub’da açılan genel destek kayıtlarını herkes okuyabilir.

## İletişim

- **E-posta** · [gokhanemre34@hotmail.com](mailto:gokhanemre34@hotmail.com)
- **Telefon** · [0533 600 92 07](tel:+905336009207)

[Kurulum](KURULUM.md) · [Güvenlik bildirimi](SECURITY.md)
