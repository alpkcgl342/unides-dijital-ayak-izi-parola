# Modül 5: Dijital Ayak İzi ve Parola Kırma

> **İGÜ Genç Yazılımcılar Kulübü • ÜNİDES Projesi** — “Güvenli Dijital Gelecek: Gençler İçin Siber Güvenlik ve Yapay Zekâ Okuryazarlığı Atölyesi” 2. hafta uygulamalı atölye (8–12 Şubat 2027) için eğitim simülasyonu.

⚠️ **Bu bir eğitim simülasyonudur.** Hiçbir gerçek kurumu taklit etmez, hiçbir veri toplamaz veya kaydetmez.

| | |
|---|---|
| **Tür** | OSINT & Parola Testi |
| **Süre** | 5–7 dakika |
| **Zorluk** | Kolay |
| **Hedeflenen kazanım** | Sosyal medyada paylaşılan kişisel verilerin kaba kuvvet (brute-force) ve sözlük saldırılarında nasıl kullanıldığı ve 2FA zorunluluğu. |
| **Sorumlu** | _(Seyit Karakaş)_ |
| **Son teslim** | 15 Ocak 2027 |

Detaylı görev tanımı: [docs/gorev-tanimi.pdf](docs/gorev-tanimi.pdf)

## Amaç
Katılımcının, herkese açık paylaşımlardaki küçük bilgilerin bir araya gelince parola tahminini nasıl kolaylaştırdığını görmesi hedeflenir.

Ana mesaj: “Doğum tarihin, evcil hayvanının adı veya tuttuğun takım parolan olmamalı. Uzun parola + parola yöneticisi + 2FA kullan.”

## Kullanıcı akışı (3 adım)
1. **Senaryo Ekranı:** Kurgusal profil ve 4 paylaşım gösterilir.
2. **Karar / Etkileşim:** Kullanıcı her parola kartını, türetildiği paylaşımla eşleştirir ya da “Bu bilgilerle tahmin edilemez” kutusuna koyar (mobilde sürükle-bırak yerine “dokun-seç, dokun-eşleştir” yöntemi).
3. **Anında Geri Bildirim:** Doğru/yanlış eşleştirmeler gösterilir. Basit bir karşılaştırma ile “Bu parolayı bir saldırgan birkaç denemede bulurdu” vs. “Bu parolayı kırmak yıllar sürer” mesajı verilir.

## Tuzak noktaları
| Tuzak | Nasıl fark edilir? |
|---|---|
| Doğum tarihi | Gün/ay/yıl kombinasyonları sözlük saldırılarında ilk denenen şeylerdir. |
| Evcil hayvan adı | Hem parola hem de güvenlik sorusu cevabı olarak sık kullanılır ve kolayca bulunur. |
| Takım ve okul yılı | İlgi alanları ve yıllar birleştirilerek otomatik parola listeleri oluşturulur. |
| Harf yerine sembol koymak | “a” yerine “@”, “o” yerine “0” yazmak parolayı güçlendirmez; saldırı araçları bu değişimleri otomatik dener. |

## Teknoloji
- **HTML + CSS + JavaScript**

## Klasör yapısı
```
index.html
css/style.css
js/script.js
assets/        → görseller, ses dosyaları, logolar
docs/          → görev tanımı PDF
```

## KVKK kuralları (zorunlu)
- ❌ Hiçbir veri bir yere gönderilmez veya kaydedilmez (isim, numara, e-posta, şifre, IP…).
- ❌ Harici bağlantı yok: analitik, Google Fonts, CDN.
- ❌ Gerçek kurum/banka/marka logosu veya tasarımı kopyalanmaz; kurgusal isimler kullanılır.
- ❌ Gerçek tarayıcı izinleri (konum, kamera, rehber) istenmez.
- ✅ Her ekranın altında: “Bu ekran İGÜ Genç Yazılımcılar Kulübü ÜNİDES Projesi kapsamında eğitim simülasyonu amacıyla hazırlanmıştır. Hiçbir veriniz kaydedilmemektedir.”
- ✅ Teslimden önce DevTools → **Network** sekmesinde dışarı giden istek olmadığı kontrol edilir.

## Kontrol noktaları
| Tarih | Beklenen |
|---|---|
| 7 Aralık 2026 | Geliştirmeye başlama |
| 18 Aralık 2026 | 1. kontrol: 3 adımlı akış çalışıyor |
| 8 Ocak 2027 | 2. kontrol: içerik ve tasarım tamam |
| 15 Ocak 2027 | Son teslim + KVKK denetimi |
| 29 Ocak 2027 | 100 telefonla saha testi |

## Teslim kriterleri
- [ ] 3 adımlı akış uçtan uca çalışıyor
- [ ] Tüm tuzak noktaları geri bildirim ekranında doğru gösteriliyor
- [ ] Android + iOS telefonda ve 1 dizüstünde test edildi
- [ ] Network sekmesinde dışarı giden istek yok (ekran görüntüsü)
- [ ] KVKK alt bilgisi tüm ekranlarda görünüyor
