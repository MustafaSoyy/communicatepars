# CommunicatePars Pardus Cihaz Bağlantı Merkezi

CommunicatePars, Pardus GNOME işletim sistemi için geliştirilen açık kaynaklı bir cihaz entegrasyon uygulamasıdır. Android, iOS ve diğer ağ cihazlarıyla dosya paylaşımı, ekran yansıtma, uzaktan kontrol ve ikinci ekran gibi özellikleri tek bir arayüz altında sunmayı amaçlar.

## Özellikler

- Kablolu veya kablosuz Android kontrolü ve iPhone/iPad ekran paylaşımı
- İkinci ekran, dokunmatik giriş ve kalem desteği
- Yerel ağ üzerinden dosya paylaşımı
- WhatsApp paneli ve bağlı Bluetooth cihazlarının pil göstergeleri

## Gereksinimler

- Pardus GNOME, amd64 işlemci ve kurulum için internet bağlantısı
- Kullanılan özelliğe göre Wi-Fi ve Bluetooth
- iOS kontrolü için X11 oturumu ve USB fare. Dokunmatik yüzey desteklenmiyor. Bluetooth fare henüz doğrulanmadı.

## İlk kurulum

**Code → Download ZIP** ile kaynak kodunu indirin. Arşivi açıp proje klasöründe terminali başlatın.

```bash
chmod +x install-pardus.sh start-communicatepars.sh check-system.sh
./install-pardus.sh
```

Kurulumdan sonra uygulamalar menüsünden CommunicatePars'ı açın.

## iOS kontrolü için oturum seçimi

`echo "$XDG_SESSION_TYPE"` komutuyla etkin oturumu kontrol edin. Sonuç `x11` ise oturumu değiştirmeniz gerekmez. `wayland` ise çalışmalarınızı kaydedip oturumu kapatın. Giriş ekranında varsa dişli menüsünden **GNOME on Xorg** seçeneğini seçin. Yeniden giriş yaptıktan sonra aynı komutla doğrulayın.

Sorun bildirirken işletim sistemi sürümünü, oturum türünü, cihaz türünü ve kablolu veya kablosuz bağlantı kullandığınızı belirtin. Eşleştirme kodlarını paylaşmayın.
