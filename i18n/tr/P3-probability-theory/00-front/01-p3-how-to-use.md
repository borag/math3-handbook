---
title: Bu kitap nasıl kullanılır
source: content/P3-probability-theory/00-front/01-p3-how-to-use.md
source_hash: "fac7b23e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kapta bir kırmızı ve bir siyah top var. Rastgele bir top çekin, geri koyun ve aynı renkten bir top daha ekleyin. Bunu tekrar tekrar yapın. Yüz çekilişten sonra kaptaki kırmızı topların oranı artık neredeyse hiç kıpırdamaz: oturmuştur. Deneyi baştan yeniden yapın; oran yine oturur, ama başka bir değerde. Oran her denemede yakınsar ve limiti rastgeledir, dağılımı $[0, 1]$ üzerinde düzgün dağılımdır. P1 Olasılık bunu ifade edebilirdi ama ispatlayamazdı, çünkü kırmızı topların oranı bağımsız terimlerin bir toplamı değildir ve P1'in büyük sayılar yasaları burada uygulanamaz. Bu kitap bunu ispatlayan aracı verir: martingal, yani geçmiş verildiğinde bir sonraki değerinin ortalaması şimdiki değerine eşit olan bir süreç. Kitabın dönüm noktası olan Doob'un martingal yakınsaklık teoremi, böyle bir sürecin ortalamada sınırlı kaldığında oturduğunu söyler. @fig:p3-chapter-graph içindeki resim kitabın dört kesimini, her kesimdeki bölümleri ve kesimlerin birbirine nasıl bağlı olduğunu gösterir.

::: figure fig:p3-chapter-graph {fig=p3-front-chapter-graph width=0.95}
Bu kitabın dört kesimi ve her birindeki bölümler. Bir kesimden başka bir kesime giden ok, ikinci kesimin birinciyi kullandığını söyler. Başka okların bir zincirinden çıkan ok çizilmemiştir. Gölgeli Kesim I ve Kesim III çekirdektir. Kesim II ve Kesim III'ün ikisi de Kesim I'i kullanır ve birbirini kullanmaz, bu yüzden hangisini isterseniz önce okuyabilirsiniz.
:::

## Neden okumalı

P1 olasılığı bir σ-cebir üzerine kurdu ve büyük limit teoremlerini ifade etti: büyük sayılar güçlü yasası, merkezî limit teoremi ve Markov zincirlerinin yakınsaması. Bunları özel durumlarda, dördüncü bir momentle ya da moment üreten fonksiyonla ispatladı. N6 Ölçü, olasılığın ihtiyaç duyduğu ölçüyü ve integrali kurdu. Bu kitap ikisini birleştirir. P1'in limit teoremlerini tam olarak ispatlar. Ayrıca modern olasılığın büyük kısmının dayandığı fikirleri ekler. Bunlar σ-cebirlerin bağımsızlığı ve sıfır-bir yasaları, dağılımların zayıf yakınsaması, karakteristik fonksiyonlar, büyük sapmalar, bir σ-cebire göre koşullu beklenen değer ve martingallerdir.

Kitap üç soru sorar. Bağımsız rastgele değişkenlerin bir toplamı ne zaman oturur ve ne kadar hızlı? Dağılımlar ne zaman yakınsar ve neye? Kısmi bilgiden neyi öngörebiliriz ve zamanla iyileşen bir öngörü ne zaman yakınsar? Cevaplar şunlardır: Kolmogorov'un üç seri teoremi ve güçlü yasa; Lévy'nin süreklilik teoremi, Lindeberg ile Feller'in merkezî limit teoremi ve nadir olaylar üzerine Cramér teoremi; Doob'un martingal teorisi. Son iki bölüm, bütün bunları kullanan iki sürece ilk bir bakış atar: Poisson süreci ve Brown hareketi.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- ölçü zemininde bir olasılık modeli kurmak, bir rastgele değişkenin dağılımını hesaplamak ve iki dağılımın eşit olduğunu göstermek için π-λ teoremini kullanmak;
- beklenen değerleri integral olarak hesaplamak, limit ile beklenen değerin yerini monoton, baskın ve Vitali yakınsaklık teoremleriyle değiştirmek;
- σ-cebirlerin bağımsızlığını üreteçler yoluyla ispatlamak, Kolmogorov'un ve Hewitt ile Savage'ın sıfır-bir yasalarını ve Borel ile Cantelli'nin lemmalarını kullanmak;
- güçlü yasayı Kolmogorov maksimal eşitsizliği ve üç seri teoremiyle ispatlamak ve bir rastgele serinin yakınsayıp yakınsamadığına karar vermek;
- zayıf yakınsaklık, sıkılık ve Prokhorov teoremiyle çalışmak, portmanteau teoremini, Skorokhod temsilini ve Slutsky lemmasını kullanmak;
- karakteristik fonksiyonları hesaplamak, onları tersine çevirmek ve dağılımda yakınsaklığı Lévy süreklilik teoremiyle ispatlamak;
- merkezî limit teoremini Lindeberg koşulu altında ve rastgele vektörler için ispatlamak, hatasını Berry ile Esseen teoremiyle sınırlamak;
- Cramér teoreminin oran fonksiyonunu hesaplamak ve nadir olayları simüle etmek için üstel eğmeyi kullanmak;
- bir σ-cebire göre koşullu beklenen değerleri hesaplamak, özelliklerini ve düzenli koşullu dağılımları kullanmak;
- martingalleri, durma zamanlarını, isteğe bağlı durdurma teoremini, Doob eşitsizliklerini ve martingal yakınsaklık teoremlerini kullanmak;
- bir Poisson sürecini ve sürekli zamanlı bir Markov zincirini simüle etmek ve üreteçleriyle hesap yapmak;
- Brown hareketini Lévy yöntemiyle kurmak, simüle etmek ve ilk özelliklerini ispatlamak.

## Bu kitap kimler için

Kitap, P1 Olasılık ve N6 Ölçü'yü bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Tam ispatlarla, çok sayıda simülasyon ve resimle olasılık öğrenmek isteyen yetişkinler için de yazılmıştır. P4 Stokastik Süreçler, P7 Matematiksel İstatistik, P8 Yüksek Boyutlu Olasılık ve N16 Ergodik Teori bu kitaptan başlar; analiz, istatistik ve hesaplamadaki daha sonraki birçok kitap da öyle.

P1'in tamamına ihtiyacınız var. Bunlar olasılık uzayları, rastgele değişkenler ve dağılımları, beklenen değer ve varyans, yaygın dağılımlar ve üreten fonksiyonlardır. Bir rastgele değişkene göre koşullu beklenen değer, özel durumlardaki ispatlarıyla zayıf ve güçlü yasalar, merkezî limit teoremi ve sayılabilir bir küme üzerindeki Markov zincirleri de gerekir. N6'dan σ-cebirleri ve π-λ teoremini, Lebesgue ölçüsünü ve dağılım fonksiyonlarının ölçülerini ve ölçülebilir fonksiyonları bilmeniz gerekir. İntegrali ve limit teoremlerini, Fubini ve Tonelli teoremleriyle birlikte çarpım ölçülerini, $L^p$ uzaylarını ve Radon ile Nikodym'in teoremini de bilmeniz gerekir. N1 Analiz'den kalan terimli Taylor teoremi, dışbükey fonksiyonlar ve Stirling formülü gerekir. N3 Gerçek Analiz'den metrik uzaylar ve kompakt kümeler, düzgün yakınsama ve Weierstrass fonksiyonu gerekir. A1 Doğrusal Cebir'den iç çarpımlar, ortogonal izdüşümler, simetrik ve pozitif tanımlı matrisler ve bir matrisin üsteli gerekir. D1 Ayrık Matematik'ten bir permütasyonun devirleri, birinci tür Stirling sayıları ve kafes yolları için yansıma ilkesi gerekir. Önce @sec:p3-are-you-ready içindeki testi çözün. Yaklaşık 45 dakika sürer. Her cevap, ilgili beceriyi öğreten P1 ya da N6 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, bir zar, birkaç kez atılan bir madenî para ya da on adımlık bir rastgele yürüyüş gibi küçük bir durum üzerinde bir simülasyonla ya da çözülmüş bir örnekle açılır. Sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. Yarım sayfadan uzun bir ispat, birkaç numaralı adımdan oluşan planıyla başlar. Kitabın ispatsız verdiği bir teorem bunu söyler ve bir kaynak gösterir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarıyla algoritmalar verir. Örnekler: kantil dönüşümüyle örnekleme, bir atış dizisindeki en uzun tura serisi ve bir karakteristik fonksiyonun sayısal olarak tersine çevrilmesi. Başkaları: bir dışbükey fonksiyonun Legendre dönüşümü, bir kelime için beklenen bekleme süresi, Pólya kabı ve Brown hareketinin Lévy kuruluşu. Programlar kitabın kaynağındaki `examples/P3` klasöründedir. Her program sabit bir tohum kullanır, bu yüzden her seferinde aynı sayıları yazar ve testleri bu sayıları kesin değerlerle karşılaştırır. Kitaptaki resimlerin çoğu böyle bir programın çıktısından çizilmiştir.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib, bağımsızlıktan ve güçlü yasadan koşullu beklenen değere ve martingallere kadar olasılık teorisinin büyük bir kısmını içerir. Bu kitabın bazı ifadelerinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Her bölümde Lean ile bir alıştırma vardır. Lean'in nasıl okunacağını F1, Kısım 1.6'dan başlayarak öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımını ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan gelir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

Önce simülasyonu çalıştırın. Kitaptaki her fikir ilk olarak bir simülasyonda görünür. Bir kuyruk olayı, tekrar tekrar geri gelen bir tura serisidir. Bir martingal, adil bir oyundaki bir oyuncunun servetidir. Bir büyük sapma, logaritmik ölçekte düz bir doğru üzerine düşen bir olasılıktır. Programı çalıştırın ya da resmine bakın ve teoremi okumadan önce tahmin edin.

Küçük durumu elle yapın. σ-cebirler, filtrasyonlar ya da koşullu beklenen değerlerle ilgili bir tanımı okumadan önce bir zar ya da bir madenî paranın üç atışını alın ve her şeyi yazın. Sonlu bir uzayda bir σ-cebir bir bölüntüdür ve bir koşullu beklenen değer, bölüntünün her hücresi üzerinde bir ortalamadır. Bir martingal, her sayının altındaki sayıların ortalaması olduğu bir sayı ağacıdır.

Her varsayım olmadan neyin bozulduğunu sorun. Olasılığın limit teoremlerinin ifadeleri kısadır, koşulları özenlidir: değişkenler bağımsızdır, varyansların toplamı sonludur, aile düzgün integrallenebilirdir, durma zamanı sınırlıdır. Kitap her koşul için, teoremin o koşul olmadan bozulduğu bir örnek verir. Örneği okumadan önce kendiniz bulun.

## Gösterim

Bir olasılık uzayı $(\Omega, \mathcal{F}, \mathbb{P})$ ile gösterilir ve $\mathbb{E}$, P1'deki gibi beklenen değerdir. Bir $X$ rastgele değişkeninin ürettiği σ-cebir $\sigma(X)$, $X$'in dağılımı ise $\mathbb{P}$'nin $X$ altındaki görüntüsü olan $\mu_X$'tir. Hemen hemen kesin, olasılıkta ve dağılımda yakınsama P1'deki gibi $X_n \xrightarrow{\text{h.h.k.}} X$, $X_n \xrightarrow{\mathbb{P}} X$ ve $X_n \xrightarrow{d} X$ ile, $L^p$'de yakınsama ise “$L^p$'de $X_n \to X$” biçiminde yazılır. Olasılık ölçülerinin zayıf yakınsaması $\mu_n \Rightarrow \mu$ ile yazılır. $X$'in karakteristik fonksiyonu $\varphi_X(t) = \mathbb{E}[e^{itX}]$, kümülant üreten fonksiyonu $\Lambda(\theta) = \log \mathbb{E}[e^{\theta X}]$, Cramér teoreminin oran fonksiyonu ise $I$'dır. $X$'in bir $\mathcal{G}$ σ-cebirine göre koşullu beklenen değeri $\mathbb{E}[X \mid \mathcal{G}]$'dir. Bir filtrasyon $(\mathcal{F}_n)$, bir durma zamanı $\tau$, $\tau$ anında durdurulan süreç $X^\tau$ ve $\tau$ anındaki geçmişin σ-cebiri $\mathcal{F}_\tau$ ile gösterilir. Sürekli zamanlı bir zincirin Q-matrisi $Q$, bir Poisson sürecinin sayma süreci $N_t$, Brown hareketi ise $B_t$ ile gösterilir. Ortalaması $m$, varyansı $\sigma^2$ olan normal dağılım $N(m, \sigma^2)$, $N(0, 1)$'in dağılım fonksiyonu ise $\Phi$'dir. “P1, Teorem 10.4” ya da “N6, Teorem 6.3” gibi bir gönderme, P1'deki ya da N6'daki numaralı bir ifadeyi gösterir.

## Dört kesim

Kesim I, Bölüm 1-4, olasılığı N6'nın zeminine oturtur ve güçlü yasayı genel hâliyle ispatlar. Bölüm 1 olasılık uzaylarını, rastgele değişkenleri ve dağılımlarını ve bir rastgele değişkenin σ-cebirini kurar. Bölüm 2, N6'nın limit teoremleri, düzgün integrallenebilirlik ve yakınsaklık türleriyle birlikte beklenen değeri bir integral yapar. Bölüm 3 σ-cebirlerin bağımsızlığını tanımlar ve Kolmogorov'un ve Hewitt ile Savage'ın sıfır-bir yasalarını ispatlar. Bölüm 4 Kolmogorov maksimal eşitsizliğini, üç seri teoremini ve güçlü yasayı karşıtıyla birlikte ispatlar. Kesim II, Bölüm 5-8, dağılımdaki limitleri inceler. Konuları zayıf yakınsaklık ve Prokhorov teoremi, Lévy süreklilik teoremiyle birlikte karakteristik fonksiyonlardır. Ardından Berry ile Esseen teoremiyle birlikte Lindeberg ile Feller'in merkezî limit teoremi ve Cramér ile Sanov'un büyük sapmaları gelir. Kesim III, Bölüm 9-11, koşullamayı ve martingalleri inceler: bir σ-cebire göre koşullu beklenen değer, martingaller ve isteğe bağlı durdurma ve kitabın dönüm noktası olan Doob yakınsaklık teoremleri. Kesim IV, Bölüm 12 ve 13, süreçlere ilk bir bakış atar: Markov çekirdekleri, Poisson süreci ve sürekli zamanlı Markov zincirleri, sonra Brown hareketi. P4 Stokastik Süreçler oradan devam eder.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Kesim I ve Kesim III çekirdektir ve her yol onlarla başlar. Aşağıdaki yollar, ardından okuyacağınız kitap için bölümler ekler.

- P4 Stokastik Süreçler'e: çekirdek, sonra Bölüm 5, 6 ve 7, sonra Kesim IV.
- P7 Matematiksel İstatistik'e: çekirdek, sonra “Bağlantı” kısımlarıyla birlikte Kesim II.
- P8 Yüksek Boyutlu Olasılık'a: çekirdek, sonra Bölüm 5, 6 ve 8.
- N16 Ergodik Teori'ye: çekirdek, sonra Bölüm 12.
- Bir dönemlik ders: Bölüm 1-7 ve Bölüm 9-11; Kısım 3.6, 5.6, 7.7, 9.6 ve 11.8 dışarıda bırakılır. Daha ileride gelen iki ispat, bu yolun dışarıda bıraktığı bir kısmın sonucunu kullanır. Kısım 6.6, Kısım 5.6'daki @prop:wconv-ui-means önermesini, @prop:cexp-gaussian önermesinin madde 2'si de Kısım 9.6'daki düzenli koşullu dağılımları kullanır. Bu ifadelere geldiğinizde onları okuyun.

Bazı kısımlar bir bölümü bitirir ve başlıklarında “Bağlantı” sözcüğü vardır. Bunlar bölümü, bu kitabın ön koşulu olmayan P2 İstatistik kitabına bağlar. Kitap orada, bölümün bir teoreminin istatistikte nasıl kullanıldığını gösterir; örneğin Slutsky'nin ve Glivenko ile Cantelli'nin teoremleri. Bu kısımları atlayabilirsiniz; sonraki hiçbir bölüm onlara ihtiyaç duymaz.
