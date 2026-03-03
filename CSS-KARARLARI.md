# CSS Kararları

## 1. Breakpoint Seçimi
- Neden 640px ve 1024px seçtim? İçeriğin mobil dikey görünümden yatay tablet görünümüne ve ardından geniş masaüstü ızgarasına en temiz şekilde geçtiği kırılım noktaları bu değerlerdi.
- İçeriğim bu noktalarda nasıl değişiyor? Mobilde dikey yığılan öğeler (navigasyon ve hakkımda kısmı), 640px'te yan yana diziliyor. 1024px'te ise ana kapsayıcı genişliği sabitleniyor ve proje kartları net üç sütuna oturuyor.

## 2. Layout Tercihleri
- Header için neden Flexbox seçtim? İçerik sayısının belirsiz olabileceği tek eksenli hizalamalar (logo solda, menü sağda) için Flexbox en uygun ve esnek çözümdü.
- Proje kartları için neden Grid seçtim? Kartların hem satır hem de sütun olarak tam bir ızgara mantığıyla dizilmesi ve iki boyutlu layout gereksinimi nedeniyle Grid kullandım.
- auto-fit mi auto-fill mi kullandım, neden? `auto-fit` kullandım çünkü ekran genişlediğinde boş sütun kalmasını istemedim, mevcut kartların o alanı doldurarak genişlemesi tasarımı daha esnek kıldı.

## 3. Design Tokens
- Hangi renk paletini seçtim ve neden? Güven veren mavi tonlarını primary ve secondary renk olarak belirledim. Kontrastı artırmak için arkaplanı açık renk tuttum.
- Spacing skalasını nasıl belirledim? Tasarımda ritim oluşturmak için `0.25rem` (4px) ile başlayan ve katlanarak artan (`sm`, `md`, `lg`...) tutarlı bir boşluk sistemi kurguladım.
- Fluid typography için clamp değerlerini nasıl ayarladım? Kullanıcının okuma deneyimini artırmak için en küçük boyutu `1rem` belirledim ve viewport genişliğine (`vw`) bağlı olarak esnekçe büyümesini sağladım.

## 4. Responsive Stratejiler
- Mobile-first yaklaşımını nasıl uyguladım? Varsayılan tüm CSS kurallarını dar ekranlara (0-639px) göre yazdım. Daha sonra `min-width` kullanarak büyük ekranlar için üzerine kurallar ekledim.
- Hangi elemanlar breakpoint'lerde değişiyor? Header dikeyden yataya geçiyor, "Hakkımda" bölümü hizalaması değişiyor ve Grid yapısı tek sütundan üç sütuna çıkıyor.
- Görsel boyutlarını nasıl yönettim? Görsellerin taşmasını önlemek için hepsine `max-width: 100%` verdim ve proje kartlarındaki görsellerin esnememesi için `object-fit: cover` kullandım.