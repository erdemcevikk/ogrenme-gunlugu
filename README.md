# Öğrenme günlüğüm

Ortaokul öğrencileri için bir öğrenme günlüğü. Öğrenci okulda öğrendiklerini yazar,
bilgi kartlarına ayırır, her kartın içerik türünü bulur, kendisine uyan yöntemle çalışır
ve aralıklı olarak pekiştirir. İçerik türleri ve teknikler, "İçerik Türlerine Dayalı
Öğretim" kitabındaki yaklaşımdan yola çıkarak kendi cümlelerimizle hazırlanmıştır.

## Veriler nerede durur?

Uygulamanın sunucusu ya da veri tabanı yoktur. Öğrencinin bütün kayıtları yalnızca
kendi cihazındaki tarayıcıda saklanır; hiçbir yere gönderilmez. Uygulama yapay zekâ
kullanmaz ve dış sitelere bağlanmaz. Cihaz değiştirirken ya da tarayıcı verisini
silmeden önce Ayarlar › Uygulama ayarları › Yedeğimi indir ile yedek alınmalıdır.

## Dosyalar

- `index.html`: uygulamanın kendisi (tek dosya)
- `manifest.webmanifest`, `simge/`: ana ekrana yükleme için ad ve simge
- `sw.js`: ilk açılıştan sonra internetsiz çalışma
- `durum.json`: uygulama yayından kaldırılırsa yüklü kopyaların bunu fark etmesi için

## Yazı tipi

Lexend yazı tipi SIL Open Font License 1.1 ile dağıtılır ve `index.html` içine gömülüdür
(Lexend Project Authors, https://github.com/googlefonts/lexend).
