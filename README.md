<p align="center"><img src="WireVira.png" width="100" alt="WireVira"></p>

<h1 align="center">WireVira</h1>

<p align="center">Discord’u masaüstünden açın. WireVira bağlantıyı arka planda hazırlasın.</p>

<p align="center"><strong>Windows 10 ve 11 · x64 · Sürüm 1.0.16 · Ön sürüm</strong></p>

WireVira, Discord’un resmî masaüstü uygulamasıyla çalışan bağımsız bir Windows bağlantı yardımcısıdır. Discord’a özel yerel bir proxy ve [ByeDPI](THIRD_PARTY_NOTICES.txt) kullanır. Discord’un kendi arayüzünde sohbet edersiniz. WireVira panelini ayarları değiştirmek veya bağlantı sorunlarını incelemek için açabilirsiniz.

> [!IMPORTANT]
> **Kurulumdan önce**
>
> - **Kaynak kodu ve imza** · WireVira kapalı kaynaklıdır. Bu ön sürümün kurulum dosyasında dijital yayıncı imzası yoktur. [SHA-256 ile dosyayı kontrol edin.](KURULUM.md) Eşleşme, yayıncının kimliğini doğrulamaz.
> - **İstatistikler** · Kurulum ve çalışma bildirimleri varsayılan olarak açıktır. Kurulum ekranında **Kurulum ve çalışma durumu → Gönderimi durdur** seçeneğiyle kapatabilirsiniz. [Hangi bilgiler gönderiliyor?](PRIVACY.md)
> - **Güncelleme** · WireVira’yı kaldırmadan yeni kurulum dosyasını çalıştırın. Kaldırmayı onaylarsanız standart Discord masaüstü uygulaması da kaldırılır. Discord hesabınız silinmez.

<p align="center"><a href="https://github.com/gokhanemreozcetin/WireVira/releases/download/v1.0.16/WireVira-Setup.exe"><strong>Windows için indir · WireVira-Setup.exe</strong></a> &nbsp; · &nbsp; <a href="https://github.com/gokhanemreozcetin/WireVira/releases/tag/v1.0.16">Sürüm sayfası</a> &nbsp; · &nbsp; <a href="https://github.com/gokhanemreozcetin/WireVira/releases/download/v1.0.16/SHA256SUMS.txt">SHA-256</a></p>

## İlk kurulum

1. [Sürüm sayfasında](https://github.com/gokhanemreozcetin/WireVira/releases/tag/v1.0.16) **Assets** bölümünden **WireVira-Setup.exe** ve **SHA256SUMS.txt** dosyalarını indirin. [Dosyayı doğrulama adımlarını](KURULUM.md) izleyin. Özetler farklıysa dosyayı çalıştırmayın.
2. Dosyayı çalıştırıp **WireVira’yı kur** seçeneğini kullanın. Discord yüklü değilse **İndir ve kur** ile resmî yükleyiciyi indirebilirsiniz.
3. **Bağlantı hazır** yazısını gördüğünüzde paneli kapatıp masaüstündeki **Discord** simgesine çift tıklayın.

**İki kısayolun farklı görevleri var.** Discord simgesi sohbetlerinizi açar. WireVira simgesi bağlantı durumu, tanılama ve başlangıç ayarlarını gösterir. Var olan Discord kısayolu kurulumda yedeklenerek aynı konumda yenilenir.

## Kontrol paneli

<p align="center">
  <img src="Acik-Tema.png" width="42%" alt="Açık temada bağlantı hazır ekranı">
  &nbsp;&nbsp;
  <img src="Koyu-Tema.png" width="42%" alt="Koyu temada etkin bağlantı ekranı">
</p>

<p align="center"><em>Açık ve koyu tema önizlemeleri · Örnek bağlantı durumları</em></p>

- **Arka planda çalışma** · WireVira ilk kurulumdan sonra Windows ile başlar. Bu tercihi Ayarlar’dan değiştirebilirsiniz.
- **Sesli odalar** · Bağlantı kurulamazsa **Sorun gider → Ses bağlantısı → Uyumluluğu dene** seçeneğini kullanın. Sesli odadan çıkıp tekrar katılın. Gecikme ve bağlantı kalitesi ağınıza bağlıdır.
- **Bağlantı kapsamı** · WireVira Discord masaüstü bağlantısına odaklanır. Diğer uygulamaların trafiğini yönlendirmez.

## Kurulum ve çalışma bilgileri

Bu pakette bildirimler varsayılan olarak açıktır. Kurulum doğrulandığında ve WireVira çalışırken yaklaşık 30 saniyede bir rastgele kurulum kimliği, olay türü ve WireVira sürümü yayıncının sunucusuna iletilir. Discord kapalıyken de bildirim gönderilebilir. Kurulumdan önce **Kurulum ve çalışma durumu → Gönderimi durdur** seçeneğini kullanabilirsiniz. [Gizlilik ve tercih ayarları](PRIVACY.md)

## Deneyiminizi paylaşın

[Kurulum ve sesli oda geri bildirimi](https://github.com/gokhanemreozcetin/WireVira/issues/new?template=deneyim.yml) ile Discord’un açılıp açılmadığını ve sesli odaya katılıp katılamadığınızı ayrı ayrı bildirebilirsiniz. Form herkese açıktır. Kişisel bilgi, kurulum kodu veya günlük dosyası paylaşmayın. Güvenlik sorunları için [özel bildirim yolunu](SECURITY.md) kullanın.

## Belgeler

[Kurulum ve güncelleme](KURULUM.md) · [Sorun giderme ve iletişim](SUPPORT.md) · [Sürüm geçmişi](CHANGELOG.md) · [Güvenlik bildirimi](SECURITY.md) · [Bileşen lisansları](THIRD_PARTY_NOTICES.txt)

WireVira bağımsız bir projedir ve Discord Inc. ile bağlantısı yoktur. Discord adı ve logosu ilgili hak sahiplerine aittir. Bu depo kullanıcı belgeleri ve indirilebilir sürümler için kullanılır.
