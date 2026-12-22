# WireVira ile başlangıç

[WireVira](https://github.com/gokhanemreozcetin/WireVira) · [Sürüm 1.0.16](https://github.com/gokhanemreozcetin/WireVira/releases/tag/v1.0.16) · [Sorun giderme](SUPPORT.md)

Windows 10 veya Windows 11’in 64 bit x64 sürümünü ve standart Discord masaüstü istemcisini kullanın. Discord PTB, Canary ve tarayıcı sürümleri bu paketin kapsamı dışındadır.

## İndirdiğiniz dosyayı kontrol edin

1. GitHub’da [WireVira 1.0.16](https://github.com/gokhanemreozcetin/WireVira/releases/tag/v1.0.16) sayfasını açın. **Assets** bölümünden **WireVira-Setup.exe** ve **SHA256SUMS.txt** dosyalarını aynı klasöre indirin. GitHub’ın oluşturduğu **Source code** arşivleri yalnızca depo içeriğini taşır.
2. Dosya Gezgini’nde indirdiğiniz klasörü açın. Adres çubuğuna `powershell` yazıp Enter’a basın. Aşağıdaki komutu çalıştırın.

```powershell
Get-FileHash -LiteralPath ".\WireVira-Setup.exe" -Algorithm SHA256
```

3. **Hash** sütununu [SHA-256 dosyasındaki](https://github.com/gokhanemreozcetin/WireVira/releases/download/v1.0.16/SHA256SUMS.txt) ilk değerle karşılaştırın. Büyük veya küçük harf farkı önemsizdir. Eşleşme yoksa dosyayı çalıştırmayın.

**Bu ön sürüm dijital olarak imzalanmamıştır.** Özet, dosyayı yayımlanan kopyayla karşılaştırır. Yayıncının kimliğini doğrulamaz. Windows uyarısı alırsanız korumaları kapatmayın. Kaynağından emin değilseniz çalıştırmayın.

## İlk kurulum

- **WireVira-Setup.exe** dosyasını kendi Windows hesabınızla açın. İlk kurulumda **Windows ile başlat** açıktır.
- [Veri gönderimi tercihinizi](PRIVACY.md) kurulumdan önce **Kurulum ve çalışma durumu** satırından değiştirebilirsiniz.
- Discord zaten yüklüyse **WireVira’yı kur**, yüklü değilse **İndir ve kur** seçeneğini kullanın. İkinci seçenekte WireVira resmî Discord yükleyicisini indirir ve yayıncı imzasını kontrol eder.
- Başka bir bağlantı aracıyla çakışma uyarısı alırsanız seçenekleri okuyun. Devam eden bir görüşme sırasında araç kaldırmayın.
- **Bağlantı hazır** göründüğünde paneli kapatın. Masaüstündeki **Discord** simgesinden uygulamayı açın. Oturum açma ve doğrulama Discord’un kendi ekranında yapılır.

## Güncelleme

**Kaldırmadan güncelleyin.** Önce açık görüşmelerinizi bitirin. Saat yanındaki Discord simgesinden Discord’dan çıkın. Ardından WireVira simgesinde **WireVira’dan çık** seçeneğini kullanın. Yeni kurulum dosyasını açıp **WireVira’yı güncelle** seçeneğini seçin. Masaüstündeki Discord kısayolunu kullanarak yeniden bağlanın.

## Kısayollar ve arka plan

| Yapmak istediğiniz | İzleyeceğiniz yol |
| --- | --- |
| Discord’u açmak | Masaüstü → Discord |
| Paneli açmak | Masaüstü → WireVira veya saat yanındaki W simgesi |
| Başlangıç tercihini değiştirmek | Ayarlar → Genel → Windows ile başlat |
| Discord kısayolunu yenilemek | Ayarlar → Masaüstü kısayolu → Discord kısayolu oluştur |
| WireVira simgesini geri getirmek | Başlat → WireVira → Ayarlar → Masaüstü kısayolu → WireVira kısayolu → Oluştur |
| İlk Discord kısayoluna dönmek | Aynı sekmede Discord kısayolunu kapatın. Varsa ilk yedeği geri yüklenir. |

**Discord kısayolu** açıkken kurulum, güncelleme ve elle yenileme işlemleri masaüstündeki geçerli `Discord.lnk` dosyasını aynı konumda ek soru sormadan günceller. Özel bir kısayolunuz varsa ilk yedek korunur. Kısayol doğrulanamaz veya yedek alınamazsa dosya yerinde bırakılır.

Paneli kapatınca bağlantı sürebilir. Arka planda çalışmayı tamamen durdurmak için saat yanındaki simgeden **WireVira’dan çık** seçeneğini kullanın. Bu işlem açık görüşmenizi kesebilir.

## Kaldırmadan önce

> [!WARNING]
> **Evet** seçeneği açık görüşmeleri sonlandırır. Standart Discord masaüstü uygulaması, WireVira ve WireVira’nın bağlantı ayarları kaldırılır. Discord hesabı silinmez. Discord’u bilgisayarda tutmak istiyorsanız **Hayır** seçin.

Windows’ta **Ayarlar → Uygulamalar → Yüklü uygulamalar** veya **Uygulamalar ve özellikler** bölümünden WireVira’yı seçebilirsiniz. Panelde **Ayarlar → Genel → WireVira’yı kaldır** seçeneği de aynı onayı açar. Varsayılan seçim **Hayır**’dır.

[Destek alın](SUPPORT.md) · [Gizlilik bilgileri](PRIVACY.md)
