# 🌐 SGBA Live Experience
👉[Web Site](https://invisibleshield-v3.netlify.app)

## 🧪 Live Demos

👉 [v4 Final Demo TR (End-to-End Flow)](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_gesture_demo.html) | [EN](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_gesture_demo_v4_NEW_eng.html)

👉 [v4 UI Mockup TR (Advanced Interface)](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_ui_mockup.html) | [EN](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_ui_mockup_v2_eng.html)

👉 [v2 Registration System TR (Advanced Vector)](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_gesture_kayit_v2%20NEW.html) | [EN](https://doganselvi.github.io/SGBA_Teknik_Rapor/SGBA___Gesture_Registration__EN_.html)

👉 [Security Analysis TR](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_guvenlik_analizi.html) | [EN](https://doganselvi.github.io/SGBA_Teknik_Rapor/Writing_sgba_security_analysis_eng_html.html)

👉 [v3 Use Cases TR](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_kullanim_senaryolari.html) | [EN](https://doganselvi.github.io/SGBA_Teknik_Rapor/sgba_use_cases_eng.html)

# 🛡️ HTGE — Sıfır Görsel İzli Güvenlik Algoritması (v3.0)

**(Hareket Tabanlı Gizli Erişim)**, mobil cihazlarda herhangi bir görsel iz bırakmadan gizli katmanlara erişim sağlayan, hareket tabanlı ve davranış analizi odaklı yeni nesil bir güvenlik yaklaşımıdır. Artık yalnızca bir konsept değil; **gerçek bir mobil cihaz üzerinde uçtan uca çalışan** aktif bir sistemdir.

## 🚀 Proje Vizyonu
Geleneksel güvenlik çözümleri (ör. gizli klasörler) her zaman bir iz bırakır:
- Simge (icon)
- Kilit ekranı
- Erişim ipuçları

SGBA bu izlerin tamamını ortadan kaldırır. Dışarıdan bakıldığında cihaz tamamen normal görünür. Gizli katman yalnızca kullanıcının kendi belirlediği ve sergilediği hareketle tetiklenir.

## 🧠 Temel Yaklaşım
SGBA, kullanıcıya özgü dokunma davranışını analiz eder ve doğrular:
- Zamanlama
- Hareket deseni
- Hız
- Basınç (genişletilebilir)

Bu sayede sistem:
- Rastgele dokunuşları reddeder
- Yalnızca gerçek kullanıcıyı tanır

## 🛠️ Teknik Özellikler

### 🔹 Algoritma
- DTW (Dynamic Time Warping) tabanlı hareket doğrulama
- Vektörleştirilmiş hareket karşılaştırma

### 🔹 Yapay Zekâ ve Optimizasyon
- NPU (Neural Processing Unit) üzerinde çalışacak şekilde tasarlandı
- Olay güdümlü (event-driven) tetikleme (yalnızca ihtiyaç anında aktif)
- Ultra düşük güç tüketimi

### 🔹 Güvenlik Katmanları
- **Hız filtresi** → kazara dokunuşları engeller
- **Yakınlık Sensörü** → cepte tetiklenmeyi önler
- **Geri bildirim bastırma** → kaba kuvvet (brute-force) denemelerini zorlaştırır

## 🧪 Güvenlik Analizi
SGBA aşağıdaki saldırı türlerine karşı test edilmiştir:
- ❌ **Brute Force** → geri bildirim yok → öğrenme engellenir
- ❌ **Shoulder Surfing (Omuz Sörfü)** → görsel iz yok → görsel olarak takip edilemez
- ❌ **Kazara Tetikleme** → sensör + hız filtresi ile engellenir

## 🧩 Demolar ve Simülasyonlar
- `sgba_gesture_kayit.html` → Hareket kayıt ve doğrulama süreci
- `sgba_guvenlik_analizi.html` → Saldırı simülasyonları
- `sgba_kullanim_senaryolari.html` → Gerçek dünya kullanım senaryoları
- `SGBA_Konsept_Demo_v2.9.pdf` → Matematiksel temeller ve sistem mimarisi

## 🌍 Kullanım Senaryoları
- 📰 Gazetecilik ve Aktivizm
- 👨‍👩‍👧‍👦 Ebeveyn gizlilik ihtiyaçları
- 🏢 Kurumsal BYOD politikaları
- 🔐 Yüksek gizlilik gerektiren bireysel kullanım

## 👨‍💻 Geliştirici
Bu proje, Ankara'da öğrenim gören bir **12. sınıf ATP öğrencisi** tarafından geliştirilmiştir.

## 📌 Güncel Durum
HTGE **gerçek mobil cihaz üzerinde %100 çalışır duruma** getirilmiş olup, mevcut mobil güvenlik yaklaşımlarına alternatif ve uygulanabilir bir model sunmaktadır.
