---
title: "Bundan sonra nereye"
source: content/C5-data-analysis/99-back/02-c5-where-next.md
source_hash: "b1285010"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## C12 Makine Öğreniminin Matematiği

Bu kitap öngörüyle ilgili her iddiayı, uyumun görmediği veriler üzerinde kontrol etti. C12, Bölüm 5'in sınıflandırıcıları ve Bölüm 6'daki model seçimi için, bir ispatın bu kontrolün yerini ne zaman alabileceğini sorar. Bir sınıflandırıcının yeni veriler üzerindeki hatasını, eğitim verisi üzerindeki hatası artı örneklemin büyüklüğüne ve sınıfın zenginliğine bağlı bir terimle sınırlar. Dönüm noktası PAC öğreniminin temel teoremidir: bir sınıflandırıcılar sınıfı, ancak ve ancak VC boyutu sonlu ise sonlu bir örneklemden öğrenilebilir. C12, Rademacher karmaşıklığı, marjinler, Bölüm 11'in yeniden üreten çekirdekli Hilbert uzayları, kararlılık, boosting ve sinir ağlarıyla sürer; kararlılıkta Bölüm 4'ün ridge cezası bir yöntemin neden genellediğini açıklar. C12, bu kitabın yanı sıra P8 Yüksek Boyutlu Olasılık'ı da gerektirir.

## C30 Topolojik Veri Analizi

Bölüm 7 ve 9 gruplar aradı; gruplar verideki en basit şekillerdir. Bir çemberin yakınından örneklenen noktalar, hiçbir kümelemenin görmediği bir ilmeği olan bir grup oluşturur. C30 böyle bir şekli kalıcı homolojiyle ölçer. Verinin üzerine her ölçekte bir kompleks kurar ve her bileşenin, ilmeğin ya da oyuğun ne zaman doğup ne zaman öldüğünü bir barkoda kaydeder. $0$ boyutunda barkod, tek bağlantılı kümelemedir: bileşenler, Kısım 7.5'teki en küçük kapsayan ağacın ayrıtlarının uzunluklarında ölür. C30'un dönüm noktası izometri teoremidir: iki kalıcılık modülü arasındaki iç içe geçme uzaklığı, barkodları arasındaki darboğaz uzaklığına eşittir. Bu yüzden verideki küçük bir değişiklik barkodu küçük bir miktar değiştirir. C30, bu kitabın yanı sıra G5 Cebirsel Topoloji ve P3 Olasılık Teorisi'ni de gerektirir.

## C26 Rastgele Sayısal Doğrusal Cebir

Bölüm 10 en küçük kareleri bir taslak üzerinde çözdü ve Kısım 10.7, C3'ün rastgele tekil değer ayrışımını bir rastgele izdüşüm olarak okudu. C26, taslakları büyük matrisler için ana araç yapar. Dönüm noktası, rastgele görüntü kümesi bulucu için Halko, Martinsson ve Tropp'un sınırıdır. Bir Gauss taslağı ve birkaç fazladan sütunla, bulucunun beklenen hatası $k$ ranklı en iyi hatanın küçük bir katını aşmaz. C26 ayrıca seyrek gömmeler kurar, en küçük kareleri bir taslakla ön koşullandırır ve bir matrisin izini, matrisin vektörlerle çarpımlarından kestirir. Nyström yaklaşımı Bölüm 11'in Gram matrislerini sıkıştırır. C26, C3 Sayısal Doğrusal Cebir ve P8 Yüksek Boyutlu Olasılık'ı gerektirir.

## P3 Olasılık Teorisi

Bölüm 10'un ispatları, bağımsız değişkenlerin bir toplamının kuyruğu için sınırlara dayanır. P3 olasılığı ölçü üzerine kurar ve bu sınırları yerlerine oturtur. P3'ün Kısım 8.5'i, böyle kuyrukların kesin üstel hızını veren Cramér teoremini ispatlar. Kısım 10.3'teki ki-kare sınırının üssü daha küçüktür: $(\varepsilon - \ln(1 + \varepsilon))/2$'ye karşı $(\varepsilon^2/2 - \varepsilon^3/3)/2$; dolayısıyla bu daha zayıf bir üst sınırdır. P3'ün Kısım 8.6'sı Sanov teoremini göreli entropiyle ispatlar; göreli entropi Bölüm 8'de, log-olabilirlik ile EM'nin yükselttiği alt sınır arasındaki farktır. P3'ün Kısım 10.8'i, adımları sınırlı martingaller için Azuma ve Hoeffding eşitsizliğini ispatlar. P3, P1 Olasılık ve N6 Ölçü'yü gerektirir.

## N7 Fonksiyonel Analiz

Bölüm 11 bir çekirdekten bir fonksiyonlar Hilbert uzayı kurdu. N7 böyle uzayların teorisidir. N7'nin Bölüm 2'si, bir Hilbert uzayındaki ortogonal izdüşümleri N6'nın izdüşüm teoreminden kurar; temsilci teoreminin ardındaki adım budur. N7'nin Bölüm 10'u kompakt öz-eşlenik operatörler için spektral teoremi, Kısım 10.6'sı ise Mercer teoremini ispatlar. Kompakt bir küme üzerindeki sürekli ve pozitif tanımlı bir çekirdek, integral operatörünün özfonksiyonlarının çarpımlarının düzgün yakınsak bir toplamıdır. Bu toplam, Bölüm 11'in öznitelik dönüşümünü bir koordinatlar dizisi olarak yazar ve çekirdek temel bileşenleri özfonksiyonlara veri noktalarında yaklaşır. N7, N6 Ölçü ve A2 İleri Doğrusal Cebir'i gerektirir.

## Başka kitaplar

Hastie, Tibshirani ve Friedman'ın The Elements of Statistical Learning kitabı [@hastie2009] bu kitabın yöntemlerinin çoğunu daha çok örnekle ele alır ve internette ücretsizdir. Blum, Hopcroft ve Kannan'ın Foundations of Data Science kitabı [@blumhopcroftkannan2020] yüksek boyutları, rastgele izdüşümleri, tekil değer ayrışımını ve kümelemeyi bilgisayar bilimi açısından ele alır. Strang'ın Linear Algebra and Learning from Data kitabı [@strang2019] Bölüm 3 ve 12'nin doğrusal cebirini öne koyar. Bishop'un Pattern Recognition and Machine Learning kitabı [@bishop2006] karışımları, EM'yi ve çekirdekleri Bayesçi açıdan ele alır. Wainwright'ın High-Dimensional Statistics kitabı [@wainwright2019] lassonun hızlarını, yoğunlaşmayı ve düşük ranklı matrislerin geri kazanılmasını tam olarak ispatlar.
