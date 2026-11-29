# Ek-1: Yapay Zekâ Kullanım Beyanı

| Bölüm | Kullandığım araç | Ne için kullandım | Nasıl kontrol ettim | Neyi değiştirdim / yanlış buldum |
| :--- | :--- | :--- | :--- | :--- |
| **A1** | Gemini | 2026 Teknik Şartnamesi maddelerini başlıklar altında özetlemek ve madde numaralarını eşleştirmek | Yüklenen `2026_Şartname_TR_v1.5_Y0WSf.pdf` dosyasındaki ilgili maddelerle (Madde 2.2, 4.2, 5.4, 6.1–6.4, 7.1) tek tek karşılaştırdım. | Takvim tablosundaki (Tablo 2) "28.20.2026" yazım hatasını tespit edip Madde 2.1'deki "28 Şubat 2026" bilgisiyle not düşerek düzelttim. |
| **A2** |  |
| **B1** | Gemini | 9 temel görüntü işleme kavramı için açık tanımlar ve yarışma odaklı örnekler oluşturmak | OpenCV ve Ultralytics resmi dokümantasyonlarındaki tanımlarla doğruladım. | Örnekleri genel fotoğrafçılık örnekleri yerine doğrudan Çelikkubbe 15 m balon ve maket senaryosuna uyarladım. |
| **B2** | Gemini | Renk eşikleme, hareket tespiti ve YOLO yöntemlerinin karşılaştırma metni ve tablosunu yapılandırmak | OpenCV dokümantasyonu ve Redmon vd. (2016) YOLO makalesi ile teknik doğruluğunu kontrol ettim. | Hareket tespitinin hareketli taret kamerasında başarısız olma nedenini daha teknik bir dille netleştirdim. |
| **B3** | Gemini | IoU, FPS/ms ve doğruluk paradoksu sorularının adım adım çözümlerini doğrulamak | Matematiksel işlemleri kalem-kâğıt ile bağımsız olarak yeniden hesapladım. | Hesaplamaların doğru olduğunu teyit ettim (IoU = 4/28 ≈ 0.143, 33.33 ms, 20 FPS); yorum cümlelerini sadeleştirdim. |
| **B4** | Gemini | Kapalı alan 5–15 m hedef tespiti senaryosu için yöntem seçimi ve bozucu etken analizini kurgulamak | Şartnamedeki Aşama 1–3 isterleri ve bilgisayarlı görü pratikleriyle (CLAHE, Kalman Filtresi, enstantane süresi) karşılaştırdım. | İlk aşama için doğrudan ağır bir derin öğrenme modeli yerine hızlı prototipleme sağlayan HSV + MOG2 hibrit yaklaşımını öne aldım. |
| **A3 / Demo** | Gemini | Sistem mimari akış şeması ve acil durdurma entegrasyonunu oluşturmak | Şartname Madde 4.2 (yasak bölgeler) ve Madde 6 (dış kablolu acil durdurma butonu) kurallarıyla kontrol ettim. | Acil durdurma butonunun yazılımdan bağımsız olarak donanımsal güç kesme hattına bağlı olduğunu şemada vurguladım. |

### Doğrulanan ve Düzeltilen Bilgi Notu
* **Tespit Edilen Eksik/Tutarsızlık ve Doğrulama:** Şartnamenin 2.2 Yarışma Takvimi bölümündeki **Tablo 2**'de son başvuru tarihi sehven `"28.20.2026"` olarak yazılmıştır. Bu bilgi, aynı şartnamenin **Madde 2.1 (Yarışma Katılım Koşulları)** bölümünde yer alan *"Başvurular 28 Şubat 2026 tarihine kadar www.t3kys.com başvuru sistemi üzerinden çevrimiçi olarak yapılır"* ifadesiyle karşılaştırılarak doğrulanmış ve raporda **28.02.2026** olarak düzeltilmiştir.
* **Kaynak:** TEKNOFEST 2026 Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi (v1.5), Madde 2.1 ve Tablo 2 (`https://www.teknofest.org`, Erişim Tarihi: 29.11.2026).
