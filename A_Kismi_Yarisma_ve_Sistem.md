# A Kısmı: Yarışma Analizi, GitHub İş Akışı ve Sistem Şeması

## A1. Şartname Özeti

* **Belge Adı:** TEKNOFEST Havacılık, Uzay ve Teknoloji Festivali – Çelikkubbe Hava Savunma Sistemleri Yarışması Teknik Şartnamesi (2026)
* **İndirilen Kaynak:** TEKNOFEST Resmi Web Sitesi (`https://www.teknofest.org`) — Erişim Tarihi: 29.11.2026
* **Sürüm ve Tarih Bilgisi:** Dosya sürümü **v1.5**'tir. Doküman içindeki Versiyonlar tablosunda en son **V1.4 (23.06.2026)** güncellemesi kayıtlıdır (İlk yayın V1.0: 02.01.2026).

---

### 1. Görev Aşamaları (Manuel / Otonom Durumu ve Sistemden Beklenenler)
Yarışma üç temel görev aşamasından oluşmaktadır ve sistemin kullanıcı denetiminde modlar arası geçiş yapabilmesi gerekmektedir **(Madde 5, Madde 6)**:

* **Aşama 1 – Farklı Menzillerde Duran Hedef İmhası (Tamamen Manuel Mod):** Sistemin iki eksende yönlendirilmesi, hedefe nişan alması ve ateş emri kullanıcı arayüzü üzerinden tamamen operatör komutuyla gerçekleştirilir **(Madde 5.1, Madde 6)**. Sistemden; yaklaşık 5, 10 ve 15 metre mesafelerde durağan halde bulunan kırmızı hedeflerin altındaki balonları, hazırlık aşaması sonunda kapalı zarfla verilen hedef türü sırasına göre 5 dakika (300 saniye) içinde patlatması beklenir **(Madde 5.4, Madde 6.1)**.
* **Aşama 2 – Sürü Saldırısı ve Hedeflerin İmhası (Tamamen Otonom Mod):** Sistem açılıp otonom moda alındıktan sonra operatör müdahalesi olmadan çalışır **(Madde 6)**. Sistemden; 3 farklı koldan önceden tanımlı güzergâh üzerinde A noktasından B noktasına doğru yaklaşan toplam 3 hedefi (her kolda 1 hedef) parkurdan çıkmadan otomatik olarak tespit etmesi, takip etmesi ve imha etmesi beklenir **(Madde 5.2, Madde 6, Madde 6.2)**. Görev süre sınırı olmaksızın 4 tur üzerinden yapılır ve bu aşamada hedef tipi sınıflandırması beklenmez **(Madde 6.2)**.
* **Aşama 3 – Farklı Katmanlardaki Hareketli Hedeflerin İmhası (Otonom Mod):** Sistem otonom modda renk ve şekil algılama algoritmalarını kullanarak hedef arama, teşhis ve imha görevlerini yürütür **(Madde 5.3, Madde 6)**. 8 tur boyunca her turda 3 koldan yaklaşan 1 düşman ve 2 dost unsur arasından düşman hedefi ayırt etmesi, hedef tipini sınıflandırması ve hedef tipine göre belirlenmiş geçerli menzil aralığında imha etmesi beklenir **(Madde 5.3, Madde 6.3)**.

### 2. Aşamalar Arası Geçiş Koşulları ve Yarışma Sonucunun Belirlenmesi
* **Rapor ve Video Ön Elemesi:** Ön Tasarım Raporu'nu (ÖTR) ve Kritik Tasarım Raporu'nu (KTR) teslim etmeyen veya baraj puanını geçemeyen takımlar bir sonraki aşamaya katılamaz **(Madde 2.4, 2.4.1, 2.4.3)**. KTR'yi geçen takımların final aşamasına kalabilmesi için Görev Kabiliyet Gösterimi Videosu'nu başarıyla tamamlaması zorunludur **(Madde 2.4.4.1)**.
* **Saha Aşamaları Geçiş Barajları:** Bir önceki aşamada belirlenen minimum baraj puanını alamayan takımlar üst aşamaya geçemez **(Madde 6)**:
  * Aşama 1'den Aşama 2'ye geçiş için minimum **20 puan** alınmalıdır **(Madde 6.1, Tablo 1)**.
  * Aşama 2'den Aşama 3'e geçiş için minimum **20 puan** alınmalıdır **(Madde 6.2)**.
  * Aşama 3'te başarılı sayılmak ve ödül sıralamasına girebilmek için minimum **10 puan** alınmalıdır **(Madde 6.3, Madde 7.1)**. Ayrıca 4 ardışık tur boyunca düşman hedefi vuramayan takım Aşama 3'ten başarısız sayılır ve 0 puan alır **(Madde 6.3)**.
* **Toplam Puan ve Sıralama Hesabı:** Yarışma toplam **500 puan** üzerinden değerlendirilir: Rapor ve Sunum 100 puan (ÖTR 10 + KTR 50 + Final Değerlendirme Sunumu 40), Ebat Puanlaması 20 puan (en uzun boyut <= 60 cm ise 20 puan, 60 cm < Boyut < 100 cm ise 0 puan), Aşama 1 maksimum 100 puan (80 görev + 20'ye kadar bonus süre puanı), Aşama 2 maksimum 120 puan ve Aşama 3 maksimum 160 puandır **(Madde 4.4.1, 4.4.2, 6.1, 6.2, 6.3, 6.4)**. Sıralamada takımlar önce ulaştıkları aşamaya ve 3. aşamadan en az 10 puan alıp almadıklarına göre gruplanır; ardından her grup kendi içinde toplam puana göre sıralanır (0 puan alanlar grubunun en arkasına yerleştirilir) **(Madde 7.1)**.

### 3. Hedefler (Türleri, Mesafeleri, Hareket Durumu ve Hızları)
* **Hedef Türleri:** Balistik Füze, Helikopter, Savaş Uçağı (F-16) ve Mini/Mikro İHA hedef maketleri kullanılmaktadır **(Madde 5.4, 6.3)**. Her hedef maketinin altına kırmızı renkli bir balon bağlanır; hedef maketleri yalnızca teşhis amacıyla kullanılır ve hedefin imha edilmiş sayılması için altındaki balonun patlatılması gerekir **(Madde 5.4)**.
* **Mesafeler:** Genel görev mesafesi 5–10–15 metredir **(Madde 4.1)**. Aşama 1'de hedefler yaklaşık 5, 10 ve 15 metre mesafelerde konumlanır **(Madde 6.1)**. Aşama 3'te geçerli imha menzilleri hedef tipine göre kısıtlanmıştır: F-16 için **10–15 m** (10 m'den yakın imha puanlanmaz), Helikopter ve Balistik Füze için **5–15 m** (5 m'den yakın imha puanlanmaz), Mini/Mikro İHA için **0–15 m**'dir **(Madde 6.3)**.
* **Hareket Durumu:** Aşama 1'de hedefler **durağan** haldedir **(Madde 5.1, 6.1)**. Aşama 2 ve Aşama 3'te ise 3 farklı koldan A noktasından B noktasına doğru **hareketli** olarak sisteme yaklaşırlar **(Madde 5.2, 5.3, 6.2, 6.3)**.
* **Hedef Hızları:** **Şartnamede belirtilmemiş** (hedeflerin ilerleme hızına dair m/s veya km/sa cinsinden sayısal bir veri verilmemiştir).

### 4. Dost ve Düşman Hedef Ayrımı ve Yanlış Hedef Cezaları
* **Ayrım Yöntemi:** Aşama 1 ve Aşama 2'de parkurda yalnızca kırmızı renkli düşman hedef maketleri yer alır **(Madde 5.4)**. Aşama 3'te ise dost ve düşman ayrımı hedef maketlerinin gövde renkleri üzerinden yapılır: **Düşman hedef kırmızı**, **dost hedef mavi** renklidir **(Madde 5.4, 6.3)**. (Not: Maketlerin altındaki balonlar tüm hedeflerde kırmızı renktedir **(Madde 5.4)**).
* **Yanlış Hedef / Yanlış Sıra Cezaları:**
  * Aşama 1'de kapalı zarfta verilen imha sırasına uyulmadan yanlış sıradaki bir hedefin imha edilmesi durumunda **-5 ceza puanı** uygulanır **(Madde 6.1, Tablo 5)**.
  * Aşama 3'te dost unsurun vurulması (veya düşman unsurun vurulamaması) durumunda tur başına **-10 ceza puanı** uygulanır; tur başına alınabilecek maksimum ceza puanı 10 puan ile sınırlandırılmıştır **(Madde 6.3, Tablo 7)**.

### 5. Emniyet Kuralları (Yasak Bölge, Acil Durdurma vb.)
* **Harekete ve Atışa Yasak Alanlar:** Sistem test alanında ortaya yakın konumlandırılır ve yalnızca hedeflerin yer aldığı tarafa yönelmesine izin verilir **(Madde 4.2)**. Sistemde tanımlanan yasak bölgeye kesinlikle dönemeyecek yapıda hem **harekete yasak alan** hem de **atışa yasak alan** tanımlama fonksiyonlarının bulunması zorunludur **(Madde 4.2)**.
* **Acil Durdurma Butonu:** Sistemlerde dışarıya uzanan bir kablo ile güvenli bir konumda erişilebilir fiziksel **acil durdurma butonu** (basmalı, çevirmeli veya manyetik) bulunması zorunludur **(Madde 6)**. Acil durdurma butonuna basıldığında sistemin hem eksen hareketlerini hem de ateşlemeyi derhal kesmesi gerekir **(Madde 2.4.4.1 Yetenek 3 ve 4)**. Butona basıldıktan sonra yarışmaya devam edilip edilmeyeceğine hakem heyeti karar verir **(Madde 6)**.
* **Fiziksel, Elektriksel ve Mühimmat Güvenliği:** Sistemin her boyutu (E x B x D) 100 cm'den küçük olmalıdır **(Madde 4.1)**. Hedef imha çözümü olarak **patlayıcı kullanımı yasaktır** **(Madde 6)**. Tüm kablolar yırtılma ve elektrik kaçaklarına karşı tam izole olmalı, açıkta elektriksel bağlantı bulunmamalı ve gövde üzerindeki keskin köşeler yuvarlatılmalıdır **(Madde 4.1, 4.2)**. Hakem güvenlik onayı almayan sistem yarışmaya katılamaz **(Madde 4.2)**.

### 6. Yarışma Takvimi ve Teslim Edilmesi Gerekenler
* **Yarışma Takvimi (Madde 2.1, Madde 2.2 – Tablo 2):**
  * Son Başvuru Tarihi: **28.02.2026** *(Not: Tablo 2'de yazım hatasıyla "28.20.2026" olarak basılmış olup Madde 2.1'de 28 Şubat 2026 olarak belirtilmiştir).*
  * Ön Tasarım Raporu (ÖTR) Son Teslim: **17.03.2026 – 17:00** (Sonuç ilanı: 13.04.2026)
  * Kritik Tasarım Raporu (KTR) Son Teslim: **02.06.2026 – 17:00** (Sonuç ilanı: 25.06.2026)
  * Sistem Kabiliyeti Videoları Son Teslim: **17.08.2026 – 17:00** (Finalist ilanı: 31.08.2026)
  * Yarışma Finalleri / TEKNOFEST: **30 Eylül – 4 Ekim 2026**
* **Teslim Edilmesi Gerekenler:**
  1. **Başvuru Belgeleri:** Takım tanıtım dosyası ve finale kalındığında ıslak imzalı onaylı öğrenci/danışman belgeleri **(Madde 2.1)**.
  2. **Ön Tasarım Raporu (ÖTR):** Kapak, içindekiler, görseller ve referanslar dahil en fazla **10 sayfa** **(Madde 2.4.1)**.
  3. **Kritik Tasarım Raporu (KTR):** Kapak, içindekiler, teknik resimler ve referanslar dahil en fazla **30 sayfa** **(Madde 2.4.3)**.
  4. **Görev Kabiliyet Gösterimi Videosu:** En az 720p çözünürlükte, 2–5 dakika uzunluğunda, tek parça halinde YouTube'a ("Liste dışı" olabilir) yüklenmiş; 6 zorunlu yeteneği ve isteğe bağlı 7. yeteneği sırasıyla gösteren video bağlantısı **(Madde 2.4.4.1, 2.4.4.2)**.
  5. **Final Değerlendirme Sunumu/Raporu:** Final etabı sonrası hakem mülakatında sunulacak, tasarım ile saha uygulamasını karşılaştıran sunum **(Madde 2.4.5, Madde 3)**.

### 7. Şartnamede Açıkça Yazmayan Ama Bir Takımın Bilmesi Gereken 3 Kritik Husus
1. **Atış Mekanizması ve Sekme (Ricochet) Kontrolü:** Şartname patlayıcıları yasaklamakta **(Madde 6)** ancak kullanılacak mühimmat türünü sınırlandırmamaktadır. Kısmen izole alanda sekme riski yaratmayacak, 15 metrede balonu tek vuruşta patlatabilecek enerjiye sahip ve geri tepmesi düşük bir mekanizma seçilmelidir.
2. **Kamera–Namlu Paralaksı ve Menzile Bağlı Balistik Düşme Kalibrasyonu:** 5 m, 10 m ve 15 m mesafelerde kamera optik ekseni ile namlu ekseni arasındaki fiziksel mesafe (paralaks) ve mermi düşüşü değişir. Görüntü merkezine doğrudan nişan almak yakın veya uzak menzilde ıskalamaya yol açar; mesafe kestirimine bağlı dinamik açısal düzeltme (offset tablosu) uygulanmalıdır.
3. **Saha Aydınlatma Değişkenliği ve Maket–Balon İlişkilendirme Mantığı:** Tüm balonlar kırmızı olduğu için Aşama 3'te dost (mavi) maketin altındaki kırmızı balona ateş etmemek adına sistem yalnızca kırmızı balon rengine odaklanmamalı; tespit edilen kırmızı düşman maketinin hemen altındaki ilgi bölgesi (ROI) içinde kalan balonu hedef almalıdır.

---

## A3. Sistem Mimari Şeması

![Sistem Mimarisi ve Emniyet Akış Şeması](Sistem_Semasi.png)

* **1. Kamera Sensörü:** Ortamdaki hedeflerin anlık görüntü karelerini yakalar ve düşük gecikmeyle görüntü işleme bilgisayarına aktarır.
* **2. Karar ve Tespit Birimi:** Görüntüden hedef tipini, rengini (dost/düşman) ve mesafesini hesaplayarak hedefin yasak bölge dışında olup olmadığını denetler.
* **3. Hareket Kontrol Birimi:** Karar biriminden gelen açısal hata değerlerine göre yan (pan) ve yükseliş (tilt) motorlarını PID kontrolcüsü ile hedefe yönlendirir.
* **4. Atış ve Emniyet Birimi:** Hedef kilitlendiğinde ve atışa yasak alan ihlali olmadığında ateşleme mekanizmasını tetikler.
* **Acil Durdurma ve Hata Yönetimi:** Fiziksel acil durdurma butonuna basıldığında, yazılım kilitlendiğinde (watchdog zaman aşımı) veya yasak bölge sınırı aşıldığında motor sürücülerinin ve ateşleme devresinin enerjisi donanımsal röle üzerinden anında kesilir.

### A Kısmı Kaynakları
1. TEKNOFEST Teknoloji Yarışmaları Resmi Web Sitesi – Çelikkubbe Hava Savunma Sistemleri Yarışması 2026 Teknik Şartnamesi (v1.5): `https://www.teknofest.org` (Erişim Tarihi: 29.11.2026)
