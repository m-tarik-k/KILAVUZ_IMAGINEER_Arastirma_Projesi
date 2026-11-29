# B Kısmı: Bilgisayarlı Görü ve Görüntü İşleme Araştırması

## B1. Temel Kavramlar

1. **Piksel:** Dijital bir görüntüyü oluşturan ve konum ile renk/parlaklık bilgisi taşıyan en küçük yapı taşıdır. *Örnek:* 1920 x 1080 boyutundaki bir fotoğrafta sol en üst köşedeki (0,0) koordinatlı tek bir nokta bir pikseldir.
2. **Çözünürlük:** Bir görüntüdeki yatay ve dikey piksel sayısını ifade eder; çözünürlük arttıkça uzaktaki küçük nesnelerin detayları daha net seçilir. *Örnek:* 15 metre uzaktaki bir Mini/Mikro İHA maketini ayırt edebilmek için 640 x 480 yerine 1280 x 720 (720p) çözünürlük kullanmak detayı artırır.
3. **FPS (Frames Per Second – Saniyedeki Kare Sayısı):** Kameranın bir saniyede yakaladığı veya yazılımın işleyebildiği ardışık görüntü sayısıdır. *Örnek:* 60 FPS çalışan bir kamera, saniyede 60 fotoğraf karesi üreterek hızlı hareket eden hedeflerin akıcı takip edilmesini sağlar.
4. **RGB ve HSV Renk Uzayları:** RGB renkleri Kırmızı (Red), Yeşil (Green) ve Mavi (Blue) ışık bileşenlerinin karışımıyla tanımlarken; HSV renkleri Renk Özü (Hue), Doygunluk (Saturation) ve Parlaklık (Value) bileşenlerine ayırır. *Örnek:* Sahadaki ışık şiddeti değiştiğinde kırmızı bir balonu RGB ile bulmak zorlaşırken, HSV uzayında yalnızca Hue aralığını sabitleyip Value aralığını genişleterek aynı balonu daha kararlı tespit edebiliriz.
5. **Hareket Bulanıklığı (Motion Blur):** Kameranın pozlama süresi boyunca hedefin veya kameranın hızlı hareket etmesi sonucu görüntüde oluşan iz ve netlik kaybıdır. *Örnek:* Taret hızlı bir şekilde sağdan sola dönerken yakalanan karede hedefin kenarlarının çizgi şeklinde uzamış görünmesi hareket bulanıklığıdır.
6. **Nesne Tespiti (Object Detection):** Bir görüntü içerisindeki ilgi duyulan nesnelerin hem hangi sınıfa ait olduğunu (sınıflandırma) hem de görüntüdeki konumunu (yerelleştirme) aynı anda bulma işlemidir. *Örnek:* Bir karede hem kırmızı savaş uçağı maketini "F-16" olarak etiketlemek hem de ekrandaki koordinatlarını çıkarmak nesne tespitidir.
7. **Sınırlayıcı Kutu (Bounding Box):** Nesne tespiti algoritmasının tespit ettiği nesnenin etrafını çevreleyen dikdörtgen çerçevedir; genellikle sol-üst ve sağ-alt köşe koordinatlarıyla (xmin, ymin, xmax, ymax) tanımlanır. *Örnek:* Tespit edilen helikopter maketinin tam etrafına çizilen yeşil dikdörtgen kutu onun sınırlayıcı kutusudur.
8. **IoU (Intersection over Union – Kesişim / Birleşim Oranı):** Modelin tahmin ettiği sınırlayıcı kutu ile gerçek (referans) sınırlayıcı kutunun kesişim alanının birleşim alanına bölünmesiyle elde edilen ve 0 ile 1 arasında değer alan örtüşme ölçütüdür. *Örnek:* Tahmin kutusu ile gerçek kutu birebir üst üste biniyorsa IoU = 1.0, hiç kesişmiyorsa IoU = 0 olur.
9. **Güven Skoru (Confidence Score):** Bir nesne tespiti modelinin, belirli bir kutu içinde gerçekten bir nesne bulunduğuna ve o nesnenin tahmin edilen sınıfa ait olduğuna dair 0 ile 1 (veya %0–%100) arasında ürettiği olasılık değeridir. *Örnek:* Modelin bir maket için `F-16: 0.92` çıktısı vermesi, %92 güvenle o nesnenin F-16 olduğunu tahmin ettiğini gösterir.

---

## B2. Yöntem Karşılaştırması

### 1. Renk Eşikleme ve Kontur Bulma
* **Ne Yapar?** Görüntüyü genellikle HSV renk uzayına dönüştürerek belirlenen alt ve üst renk sınırları arasında kalan pikselleri beyaz (1), diğerlerini siyah (0) yapan ikili (binary) bir maske oluşturur. Ardından morfolojik işlemlerle (aşındırma/genişletme) gürültü temizlenir ve maske üzerindeki kapalı sınır çizgileri (konturlar) bulunarak nesnenin alanı ile merkez koordinatı hesaplanır.
* **Nerede İyi Çalışır?** Aydınlatmanın sabit olduğu, hedef renginin arka plandan keskin biçimde ayrıldığı ve nesnelerin birbirinin önüne geçmediği kontrollü iç mekân senaryolarında (örneğin siyah arka plan önündeki kırmızı balonların tespitinde) çok verimlidir.
* **Nerede Başarısız Olur?** Ortam ışığının değişmesi (gölge veya parlama), arka planda hedefle aynı renkte başka nesnelerin bulunması ve aynı renge sahip farklı şekillerdeki maketlerin (örneğin kırmızı F-16 ile kırmızı helikopterin) sınıflandırılması gerektiğinde yetersiz kalır.
* **Hız / Doğruluk:** İşlem maliyeti çok düşüktür; CPU üzerinde dahi **100+ FPS** hızlara ulaşabilir. Ancak değişen ışık ve karmaşık arka planlarda yanlış pozitif oranı yüksek olduğundan doğruluğu düşüktür.

### 2. Hareket Tespiti (Kare Farkı ve Arka Plan Çıkarma)
* **Ne Yapar?** Ardışık iki veya daha fazla video karesi arasındaki piksel yoğunluk farklarını hesaplar (Kare Farkı) ya da sabit bir sahnenin istatistiksel arka plan modelini (örneğin MOG2 – Mixture of Gaussians) öğrenerek sahneye sonradan giren hareketli nesneleri ön plan maskesi olarak ayırır.
* **Nerede İyi Çalışır?** Kameranın tamamen sabit olduğu, arka planın hareketsiz kaldığı ve yalnızca hareket eden nesnelerin (Aşama 2'deki sürü hedefleri gibi) yakalanması gereken durumlarda hedef renginden bağımsız olarak başarılı sonuç verir.
* **Nerede Başarısız Olur?** Kamera hareket ettiğinde (örneğin taret hedefi takip etmek için pan-tilt eksenlerinde döndüğünde) tüm arka plan kaydığı için sahnenin tamamını hareketli algılar ve işlevsiz kalır. Ayrıca Aşama 1'deki gibi durağan hedefleri tespit edemez.
* **Hız / Doğruluk:** Çok hızlıdır (**60–120 FPS** arası CPU performansı). Sabit kamerada hareketli nesne yakalama doğruluğu yüksektir, ancak nesnenin ne olduğunu (dost/düşman veya F-16/İHA) tek başına söyleyemez.

### 3. Derin Öğrenme ile Nesne Tespiti (YOLO'nun Temel Fikri)
* **Ne Yapar?** YOLO (You Only Look Once), görüntüyü tek bir ileri beslemeli evrişimsel sinir ağı (CNN) geçişinde S x S boyutunda ızgaralara (grid) böler. Her ızgara hücresi, merkezi kendi içine düşen nesneler için aynı anda sınırlayıcı kutu koordinatlarını, nesnelik skorunu ve sınıf olasılıklarını tahmin eder; ardından Non-Maximum Suppression (NMS) algoritması ile üst üste binen fazlalık kutular elenir.
* **Nerede İyi Çalışır?** Karmaşık arka planlarda, değişken ışık koşullarında, kısmi kapanmalarda ve nesnelerin hem türünün (F-16, Helikopter, Balistik Füze, İHA) hem de renginin (kırmızı düşman / mavi dost) aynı anda ayırt edilmesi gereken senaryolarda yüksek başarı sağlar.
* **Nerede Başarısız Olur?** Eğitim veri setinde yer almayan açı veya ölçeklerdeki nesnelerde, aşırı hareket bulanıklığında ve donanım hızlandırıcı (GPU/NPU) bulunmayan düşük güçlü gömülü işlemcilerde gecikme yaşanması durumunda başarım düşer.
* **Hız / Doğruluk:** Doğruluğu en yüksek yöntemdir (iyi eğitilmiş bir veri setinde %90+ mAP). GPU üzerinde **60–150+ FPS**, hafif modellerle (YOLOv8n/v11n) Jetson Orin veya modern CPU'larda **25–50 FPS** hızında gerçek zamanlı çalışabilir.

### Yöntemlerin Karşılaştırma Tablosu

| Değerlendirme Ölçütü | Renk Eşikleme ve Kontur | Hareket Tespiti (Kare Farkı / MOG2) | Derin Öğrenme (YOLO) |
| :--- | :--- | :--- | :--- |
| **Temel Çalışma Prensibi** | HSV renk aralığı filtreleme ve geometrik sınır çıkarma | Ardışık kareler veya arka plan modeli ile piksel değişimi analizi | Tek aşamalı evrişimsel sinir ağı (CNN) ile ızgara tabanlı tahmin |
| **Eğitim Verisi İhtiyacı** | Yok (Manuel eşik ayarı gerekir) | Yok (Arka plan öğrenme süresi gerekir) | Yüksek (Etiketli görüntü veri seti gerekir) |
| **Hareketli Kamera Uyumu** | Yüksek | Düşük (Kamera hareketinde bozulur) | Yüksek |
| **Hedef Sınıfı Ayrımı (F-16 / İHA)** | Çok Düşük (Yalnızca basit şekil/alan ayrımı) | Yok (Sadece hareket var/yok bilgisi verir) | Çok Yüksek (Çok sınıflı ve yüksek doğruluklu ayrım) |
| **Işık Değişimine Dayanıklılık** | Düşük | Orta | Yüksek (Veri artırımı ile güçlendirilebilir) |
| **İşlem Hızı (FPS)** | Çok Yüksek (100+ FPS - CPU) | Çok Yüksek (60–120 FPS - CPU) | Orta–Yüksek (GPU'da 60+ FPS, CPU'da 15–35 FPS) |

### B2 Kaynakları
1. OpenCV Resmi Dokümantasyonu – *Changing Colorspaces & Background Subtraction*: `https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html` ve `https://docs.opencv.org/4.x/d1/dc5/tutorial_background_subtraction.html` (Erişim Tarihi: 29.11.2026)
2. Redmon, J., Divvala, S., Girshick, R., & Farhadi, A. (2016) – *You Only Look Once: Unified, Real-Time Object Detection* (CVPR / arXiv): `https://arxiv.org/abs/1506.02640` (Erişim Tarihi: 29.11.2026)
3. Ultralytics YOLOv8 Resmi Dokümantasyonu – *Object Detection Tasks & Performance Benchmarks*: `https://docs.ultralytics.com/tasks/detect/` (Erişim Tarihi: 29.11.2026)

---

## B3. Kısa Sorular

### 1) IoU Hesabı
* **Verilenler:**
  * A kutusu: (0,0) - (4,4)
  * B kutusu: (2,2) - (6,6)
* **Adım Adım Çözüm:**
  1. A kutusunun alanı: `(4 - 0) x (4 - 0) = 4 x 4 = 16 sqpx`
  2. B kutusunun alanı: `(6 - 2) x (6 - 2) = 4 x 4 = 16 sqpx`
  3. Kesişim bölgesinin köşe koordinatları: Sol-üst `(max(0,2), max(0,2)) = (2,2)`, Sağ-alt `(min(4,6), min(4,6)) = (4,4)`
  4. Kesişim alanı: `(4 - 2) x (4 - 2) = 2 x 2 = 4 sqpx`
  5. Birleşim alanı: `16 + 16 - 4 = 28 sqpx`
  6. IoU değeri: `4 / 28 = 1 / 7 ≈ 0.143 (%14,3)`

  ![Soru 1 Çözüm Görseli](Soru_1_Cozum_Gorseli.png)

* **Yorum:** İki kutu arasındaki örtüşme oranı yalnızca yaklaşık %14,3 olduğu için tahmin kutusu gerçek hedef konumunu yeterince kapsamamaktadır ve standart IoU >= 0.5 başarı eşiğinin oldukça altındadır.

### 2) Kamera Kare Süresi ve İşlem Kapasitesi
* **İki kare arasındaki süre (30 FPS kamera):** `1000 ms / 30 kare ≈ 33,33 ms`
* **Saniyede işlenebilecek kare sayısı (kare başına 50 ms işlem süresi):** `1000 ms / 50 ms/kare = 20 kare/saniye (20 FPS)`
  *(Not: Kamera her 33,33 ms'de yeni bir kare üretirken yazılım 50 ms'de işlem tamamladığı için gerçek zamanlı akışta saniyede 10 kare atlanır).*

### 3) Sınıf Dengesizliği ve Doğruluk (Accuracy) Yanılgısı
* **Neden Yanıltıcıdır?** Bu durum **Doğruluk Paradoksu (Accuracy Paradox)** ve **sınıf dengesizliği (class imbalance)** kaynaklıdır. Görüntülerin %95'inde hedef bulunmadığı için hiçbir hedef bulamayan (her kareye "hedef yok" diyen) bir model, negatif örneklerin tamamını doğru tahmin ederek %95 doğruluk elde eder; ancak gerçekte var olan %5'lik hedeflerin hiçbirini yakalayamadığı için hava savunma görevi açısından tamamen işlevsizdir.
* **Hangi Ölçütlere Bakmak Gerekir?**
  * **Precision (Kesinlik):** Modelin "hedef var" dediği tespitlerin kaçta kaçının gerçekten hedef olduğunu ölçer (`TP / (TP + FP)`).
  * **Recall (Duyarlılık / Yakalama Oranı):** Sahadaki gerçek hedeflerin kaçta kaçının tespit edilebildiğini ölçer (`TP / (TP + FN)`).
  * **F1-Skoru:** Precision ve Recall değerlerinin harmonik ortalamasını alarak dengeli bir başarı özeti sunar.
  * **mAP (Mean Average Precision):** Farklı güven eşikleri ve IoU seviyelerinde modelin genel yerelleştirme ve sınıflandırma başarısını ölçer.
  * **Confusion Matrix (Karmaşıklık Matrisi):** Doğru Pozitif (TP), Yanlış Pozitif (FP), Doğru Negatif (TN) ve Yanlış Negatif (FN) sayılarını ayrı ayrı görünür kılar.

---

## B4. Saha Senaryosu Analizi

### 1. İlk Denenecek Yöntem ve Nedeni
Kapalı bir alanda sabit bir kamera ile 5–15 m mesafedeki balon ve maket hedefleri tespit etmek için ilk prototip aşamasında **HSV Renk Eşikleme + Morfolojik Filtreleme + Kontur Analizi** yöntemini (hareketli hedeflerde **MOG2 Arka Plan Çıkarma** ile destekleyerek) denerdim. Bunun nedeni; veri toplama ve etiketleme beklemeden dakikalar içinde çalışır bir prototip kurabilmesi, hedeflerin belirgin kırmızı/mavi renklere sahip olması ve 15 metre mesafedeki nispeten küçük balon piksel alanlarının klasik görüntü işleme ile CPU üzerinde çok düşük gecikmeyle (100+ FPS) yakalanabilmesidir. Ardından F-16, Helikopter, Balistik Füze ve İHA sınıflandırması gereken Aşama-3 için bu klasik yöntemle toplanan etiketli görüntüler üzerinde eğitilmiş hafif bir **YOLOv8n / YOLOv11n** modeline geçiş yapardım.

### 2. Zorlayıcı Koşulların Etkisi, Tespit Yöntemi ve Çözüm Stratejileri
* **Işık Değişimi (Parlama veya Gölgeleme):**
  * *Nasıl Etkiler?* Ortam aydınlatması düştüğünde veya spot ışığı parladığında pikselin HSV içindeki *Value* ve *Saturation* değerleri tanımlanan eşik dışına çıkar; hedef maskede kaybolur veya arka plandaki yansımalar sahte hedef (false positive) üretir.
  * *Nasıl Fark Ederiz?* Kontur alanlarında ani küçülme/parçalanma görülür veya ardışık karelerde tespit edilen hedef sayısında beklenmedik sıçramalar oluşur.
  * *Ne Yaparız?* Kamera otomatik pozlama (auto-exposure) ayarını sabitler, görüntüye ön işleme olarak **CLAHE (Kontrast Sınırlı Adaptif Histogram Eşitleme)** uygular ve derin öğrenme modelini farklı parlaklık/kontrast değerleriyle veri artırımı (data augmentation) yaparak eğitiriz.
* **Hedefin Bir Kısmının Kapanması (Kısmi Occlusion):**
  * *Nasıl Etkiler?* Hedefin bir bölümü başka bir maket veya parkur direği arkasında kaldığında kontur iki parçaya bölünür, sınırlayıcı kutunun merkez noktası (centroid) kayar ve YOLO güven skoru düşer.
  * *Nasıl Fark Ederiz?* Sınırlayıcı kutu en-boy oranında (aspect ratio) ani bozulma, güven skorunda eşik altı dalgalanma ve konum bilgisinde fiziksel olmayan sıçramalar gözlenir.
  * *Ne Yaparız?* Tespit çıktısını doğrudan motora vermek yerine **Kalman Filtresi** (veya ByteTrack) entegre ederek hedefin hız ve ivme vektöründen kısa süreli kapanmalarda konumunu kestirir, ayrıca modeli **Cutout / Mosaic** veri artırımı ile kısmi kapanmalara dirençli hale getiririz.
* **Hareket Bulanıklığı (Motion Blur):**
  * *Nasıl Etkiler?* Hedefin yüksek hızla kameraya yaklaşması veya taretin hızlı manevrası sırasında hedefin keskin kenarları silikleşir; renk sınırları arka planla karışır ve özellik çıkarımı zayıflar.
  * *Nasıl Fark Ederiz?* Görüntüdeki kenar keskinliği ölçütü olan **Laplacian Varyansı** değerinin belirgin biçimde düşmesiyle ve nesne tespit güven skorlarının azalmasıyla fark edilir.
  * *Ne Yaparız?* Kameranın **enstantane süresini (shutter speed / exposure time)** kısaltarak (örneğin < 1/500 s) sensör kazancını (ISO/Gain) artırır, taret hareket profilinde yumuşak S-eğrisi ivmelenme kullanır ve eğitim veri setine yapay hareket bulanıklığı (motion blur augmentation) ekleriz.

---

## İsteğe Bağlı Demo Gözlemi

* **Kullanılan Açık Demo Bağlantısı:** Ultralytics YOLOv8 Web Demo (Hugging Face Spaces): `https://huggingface.co/spaces/Ultralytics/YOLOv8` (Erişim Tarihi: 29.11.2026)
* **Gözlemler:** Demo arayüzüne uçak ve hava aracı içeren örnek görseller yüklenerek farklı güven eşiği (confidence threshold) değerleri test edildi. Modelin arka plandan net ayrılan hava araçlarını `airplane` sınıfı altında 0,85 üzeri güven skoru ile hızlı biçimde sınırlayıcı kutu içine aldığı gözlemlendi. Ancak görüntüdeki nesne çok küçük piksel boyutuna indiğinde (uzak menzil senaryosunda) hava aracının mevcut çözünürlük ve Confidence-IoU şartları altında tespit edilemediği ancak (`imgsz`) artırılmasının küçük hedef tespitini doğrudan iyileştirdiği görüldü.

![Yakın Uçak Görseli](Yakın_Ucak.png)
- Uçağın kameraya yakın olduğu bir kare üzerinde uçağın isabetli tespiti. (Model=Yolov8m,Im.Sz.=640)

![Yakın Uçak Görseli, Düşük Çözünürlük](Uzak_Ucak_Lowres.png)
- Uçağın kameraya uzak olduğu bir kare üzerinde çözünürlüğün yetersiz kalması sonucunda uçağın tespit edilememesi. (Model=Yolov8m,Im.Sz.=640)

![Yakın Uçak Görseli, Yüksek Çözünürlük](Uzak_Ucak_Hires.png)
- Uçağın kameraya uzak olduğu bir kare üzerinde çözünürlüğün arttırılması sonucunda uçağın tespit edilebilmesi. (Model=Yolov8m,Im.Sz.=1024)

### B Kısmı Kaynakları
1. OpenCV Resmi Dokümantasyonu – *Image Filtering, Thresholding and Background Subtraction*: `https://docs.opencv.org/4.x/d7/d4d/tutorial_py_thresholding.html` (Erişim Tarihi: 29.11.2026)
2. Ultralytics Resmi Dokümantasyonu – *Performance Metrics Deep Dive (IoU, Precision, Recall, mAP)*: `https://docs.ultralytics.com/guides/yolo-performance-metrics/` (Erişim Tarihi: 29.11.2026)
3. Redmon, J. et al. – *You Only Look Once: Unified, Real-Time Object Detection*: `https://arxiv.org/abs/1506.02640` (Erişim Tarihi: 29.11.2026)
