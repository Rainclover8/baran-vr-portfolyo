# Baran Çiçek · VR Portfolyo + VR Elektronik Atölyesi

Meta Quest için WebXR ile hazırlanmış iki sayfalık bir proje. Kurulum gerektirmez; tarayıcıda açılır.

**Canlı:** https://baran-vr-portfolyo.vercel.app · **Atölye:** https://baran-vr-portfolyo.vercel.app/atolye

**Kariyer günü demosu:** https://baran-vr-portfolyo.vercel.app/demo (3 görevlik, ~2 dakikalık sürükle-bırak devre kurma)

**Kaynak kod:** https://github.com/Rainclover8/baran-vr-portfolyo

## VR Portfolyo (`index.html`)
- Odam ve düzenli L masam: iki monitör, 3D yazıcı, havya istasyonu, neon tabela
- Masada çalışan avatarım (dokununca döner, el sallar, konuşur)
- Duvarlarda 8 proje çerçevesi, hakkımda portresi ve yetenek panosu
- Küçük monitör VR Elektronik Atölyesi'ne açılan bir kapı

## VR Elektronik Atölyesi (`atolye/index.html`)
- Kart: **Deneyap Kart** (ESP32). Pin sırası ve adları resmi pin diyagramına göre; 3,3V'luk pine 5V verilirse eğitmen uyarır
- İki mod: **Elektronik** (kodsuz, hazır programlar düz Türkçe anlatılır) ve **Yazılım + Elektronik** (kod blokları + gerçek Deneyap Kart kodu)
- Kod panosu: blokla program yaz, Deneyap Kart için C++ kodu canlı üretilir, çalışan satır sarı yanar, seri monitör
- Breadboard + geliştirme kartı, gerçek zamanlı devre çözücü (direnç, polarite, kısa devre, PWM, transistör)
- Parçalar: LED, direnç, buton, buzzer, potansiyometre, servo, HC-SR04, 16x2 I2C LCD, LM35, RGB LED, DC motor, NPN transistör
- 12 elektronik + 8 kodlama dersiyle sıfırdan eğitim, robot eğitmen **VOLT** (lazerle gösterir, Türkçe konuşur)
- Hata doktoru: LED neden yandı, ne yapmalı, tek tıkla düzelt
- Serbest mod: 12 görev

## Kontroller
- **Quest:** ENTER VR · tetik = seç · sol çubuk = yürü · sağ çubuk = dön
- **Bilgisayar:** sürükle = bak · WASD = yürü · tıkla = seç

## Teknoloji
Tek dosyalık HTML + [Three.js](https://threejs.org) 0.170 (WebXR), derleme adımı yok. Vercel'de statik olarak yayınlanır.

## Yerelde çalıştırma
```bash
python3 -m http.server 8123
```
Sonra http://localhost:8123 adresini aç. (Quest'te VR için HTTPS gerekir.)
