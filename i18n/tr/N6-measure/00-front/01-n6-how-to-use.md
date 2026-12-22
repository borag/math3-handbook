---
title: Bu kitap nasıl kullanılır
source: content/N6-measure/00-front/01-n6-how-to-use.md
source_hash: "3ba07e35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f_n$, $[0, 1]$ üzerinde şu fonksiyon olsun: bütün rasyonel sayıların bir listesindeki ilk $n$ rasyonel sayıda 1, diğer her noktada 0 değerini alır. Her $f_n$ fonksiyonunun Riemann integrali 0'dır. Fonksiyonlar artar ve limitleri, her rasyonel sayıda 1, her irrasyonel sayıda 0 olan fonksiyondur. Bu limitin hiç Riemann integrali yoktur. Yani her birinin integrali 0 olan integrallenebilir fonksiyonların bir limiti integralini kaybetmiştir. Analiz durmadan limit alır ve limitlerde bozulan bir integral zayıf bir araçtır. Bu kitap, bozulmayan Lebesgue integralini kurar. Önce bir kümenin ne kadar büyük olduğunu söyler: bir ölçü kurar. Sonra ölçüye göre integral alır. @fig:n6-chapter-graph içindeki resim kitabın beş kesimini, her kesimdeki bölümleri ve kesimlerin birbirine nasıl dayandığını gösterir.

::: figure fig:n6-chapter-graph {fig=n6-front-chapter-graph width=0.95}
Bu kitabın beş kesimi ve her birindeki bölümler. Bir kesimden başka bir kesime giden ok, ikinci kesimin birinciyi kullandığını söyler. Başka okların bir zincirinden çıkan ok çizilmemiştir. Gölgeli Kesim I ve Kesim II çekirdektir. Kesim IV ve Kesim V'in ikisi de Kesim III'ü kullanır ve birbirini kullanmaz.
:::

## Neden okumalı

Ölçü teorisi, modern analizin büyük kısmının dilidir. Olasılık, toplam kütlesi 1 olan ölçü teorisidir: bir olay ölçülebilir bir küme, bir rastgele değişken ölçülebilir bir fonksiyon, bir beklenen değer ise bir integraldir. Fourier analizi, bu kitabın kurduğu $L^1$ ve $L^2$ uzaylarında çalışır. Kısmi diferansiyel denklemler, ergodik teori ve geometrik ölçü teorisi, Bölüm 6'daki limit teoremlerinden ve Bölüm 9 ile 10'daki ölçülerin türevlerinden yola çıkar.

Kitap üç soru sorar. Hangi kümelerin bir büyüklüğü olabilir ve bu büyüklük nasıl kurulur? Limit ile integralin yer değiştirmesi için bir büyüklüğe göre nasıl integral alırız? Bir büyüklüğün başka bir büyüklüğe göre türevini nasıl alırız? Cevaplar şunlardır: Lebesgue ölçüsünün Carathéodory kuruluşu, monoton ve baskın yakınsaklık teoremleri ve Radon ile Nikodym'in teoremi. Kitabın dönüm noktası bunları birleştirir. Lebesgue türev teoremi, integrallenebilir bir fonksiyonun bir noktanın çevresindeki küçük yuvarlar üzerindeki ortalamalarının, hemen her noktada fonksiyonun o noktadaki değerine yakınsadığını söyler.

Kitabı bitirdiğinizde şunları yapabilirsiniz:

- Riemann integralinin limitlerde neden bozulduğunu ve doğrunun bütün alt kümeleri üzerinde neden bir uzunluk tanımlanamadığını açıklamak;
- σ-cebirlerle, üreteçlerle ve Borel kümeleriyle çalışmak ve iki ölçünün eşit olduğunu π-λ teoremiyle ispatlamak;
- $\mathbb{R}$ ve $\mathbb{R}^n$ üzerinde Lebesgue ölçüsünü ve artan bir fonksiyonun ölçüsünü bir dış ölçüden kurmak;
- ölçülebilir bir fonksiyonun herhangi bir ölçüye göre integralini almak ve monoton ve baskın yakınsaklık teoremlerini ve Fatou lemmasını kullanmak;
- çift katlı integralleri Fubini ve Tonelli teoremleriyle hesaplamak ve integral alma sırasının ne zaman önemli olduğunu bilmek;
- $L^p$ uzaylarında Hölder ve Minkowski eşitsizlikleriyle, evrişimle ve yakınsaklık türleriyle çalışmak;
- işaretli bir ölçüyü pozitif ve negatif kısımlarına ayırmak ve bir ölçünün başka bir ölçüye göre türevini bulmak;
- Lebesgue türev teoremini Hardy ve Littlewood'un maksimal fonksiyonuyla ispatlamak;
- $\mathbb{R}^n$ üzerindeki bir integralde her integrallenebilir fonksiyon için değişken değiştirmek;
- pozitif doğrusal bir fonksiyonelden Riesz temsil teoremiyle bir ölçü kurmak;
- Cantor kümesi gibi kendine benzer bir kümenin Hausdorff boyutunu hesaplamak.

## Bu kitap kimler için

Kitap, N2 Çok Değişkenli Analiz ve G1 Topoloji'yi bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Kendi başına öğrenen ve ölçü teorisini tam ispatlarla ve çok sayıda resimle isteyen yetişkinler için de yazılmıştır. Ölçü teorisi kuru olmakla tanınır ve bu kitap öyle olmamaya özen gösterir: her yeni fikir önce bir resimde ya da küçük bir örnekte gösterilir. P3 Olasılık Teorisi ve N7 Fonksiyonel Analiz bu kitaptan başlar. N8 Fourier Analizi, N16 Ergodik Teori ve N20 Geometrik Ölçü Teorisi bu kitabı kullanır.

N1'den Riemann integralini, has olmayan integralleri ve düzgün yakınsaklığı; N2'den bir kutu üzerinde integrali, kutu üzerinde Fubini teoremini ve değişken değiştirme teoremini bilmeniz gerekir. N3'ten metrik uzayları, kompakt kümeleri ve Cantor kümesini, normlu uzayları ve Banach uzaylarını, sınırlı değişimli fonksiyonları ve N3, Bölüm 13'teki sıfır ölçülü kümeleri ve Lebesgue ölçütünü bilmeniz gerekir. G1'den kompakt ve yerel kompakt uzayları ve Urysohn lemmasını, F1'den sayılabilir ve sayılamaz kümeleri bilmeniz gerekir. A1'den determinantları ve Bölüm 11'in kullandığı elemanter matrisleri bilmeniz gerekir. Önce @sec:n6-are-you-ready testini çözün. Yaklaşık 45 dakika sürer. Her cevap, o beceriyi öğreten F1, N1, N2, N3 ya da G1 kısmını belirtir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Her kısım, sonlu bir küme, bir aralık ya da bir basamak fonksiyonu gibi küçük bir durum üzerinde bir resimle ya da çözülmüş bir örnekle açılır. Sonra tanımları, tam ispatlarıyla teoremleri ve başka örnekleri verir. Yarım sayfadan uzun bir ispat, birkaç numaralı adımdan oluşan planıyla başlar. Kitabın ispatsız verdiği bir teorem bunu söyler ve bir kaynak gösterir. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarıyla algoritmalar verir. Örnekler: sonlu bir kümenin alt kümelerinden oluşan bir ailenin ürettiği σ-cebir ve dyadik kareler arasında sıkıştırılmış bir düzlem kümesinin alanı. Başka örnekler: bir dizinin maksimal fonksiyonu ve kendine benzer bir kümenin boyutu. Programlar kitabın kaynağındaki `examples/N6` klasöründedir; yanlarında sayılarını kesin değerlerle karşılaştıran testler vardır. Kitaptaki resimlerin çoğu böyle bir programın çıktısından çizilmiştir.
6. “Lean'de” adlı kutular. Kitaptaki bazı teoremler, bir ispatın her adımını denetleyen bir bilgisayar programı olan Lean'de de ispatlanmıştır. Lean'in kütüphanesi ölçü teorisinin büyük bir kısmını içerir, bu yüzden bu kutular çoktur. Kutu, teoremin Lean'deki adını ve Lean'in okuduğu hâliyle ifadesini verir. Bu kutuları atlayabilirsiniz. Onları nasıl okuyacağınızı F1, Bölüm 12 öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular, cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçimi ya da iki kısmın birlikte kullanımı ister. Üç yıldız (★★★) bir fikir ister ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir, bazıları araştırma makalelerinden ve klasik kitaplardan gelir. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

## Nasıl okunur

Önce resmi çizin. σ-cebirlerle ilgili bir tanımı okumadan önce dört noktalı bir küme alın ve aileyi yazın. Bir fonksiyon dizisiyle ilgili bir ispatı okumadan önce fonksiyonlardan üçünü çizin. Bu kitaptaki karşı örneklerin çoğu hareket eden bir tümsek, büyüyen bir diken ya da yayılan bir platodur; bunların resmi, bir teoremin neyi dışladığını hemen gösterir.

Her varsayım olmadan neyin bozulduğunu sorun. Ölçü teorisinin teoremlerinin ifadeleri kısadır, koşulları özenlidir: ölçü σ-sonludur, fonksiyonlar negatif değildir, dizi baskın bir fonksiyonla sınırlıdır. Kitap her koşul için, teoremin o koşul olmadan bozulduğu bir örnek verir. Örneği okumadan önce kendiniz bulun.

Doğruyu aklınızda tutun. Teoremlerin çoğu her küme üzerindeki her ölçü için geçerlidir, ama hemen hepsi önce doğru üzerindeki uzunluk için bulunmuştur. Bir ifade soyut göründüğünde onu önce $[0, 1]$ üzerindeki Lebesgue ölçüsü için, sonra pozitif tam sayılar üzerindeki sayma ölçüsü için okuyun; orada bir integral bir serinin toplamıdır.

## Gösterim

Bir ölçü uzayı $(X, \mathcal{A}, \mu)$ ile gösterilir: bir $X$ kümesi, $X$'in alt kümelerinden oluşan bir $\mathcal{A}$ σ-cebiri ve $\mathcal{A}$ üzerinde bir $\mu$ ölçüsü. $\mu$ ve $\nu$ harfleri ölçüleri adlandırır; istatistik ciltlerinde $\mu$ bir ortalamadır, bu kitapta ise hiçbir zaman ortalama değildir. Bir $\mathcal{C}$ ailesinin ürettiği σ-cebir $\sigma(\mathcal{C})$, bir $X$ uzayının Borel kümeleri $\mathcal{B}(X)$ ile gösterilir. $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü $m$ ile, boyutun önemli olduğu yerde $m_n$ ile gösterilir; $m^*$ Lebesgue dış ölçüsüdür. $f$'nin $\mu$'ye göre integrali $\int f \, d\mu$ ile gösterilir; Lebesgue ölçüsüne göre integral $\int f(x) \, dx$ olarak da yazılır. $f$'nin pozitif ve negatif kısımları $f^+$ ve $f^-$'dir. $L^p(\mu)$ normu $\|f\|_p$, $p$'nin eşlenik üssü $p'$ ile gösterilir; $1/p + 1/p' = 1$'dir. Ölçüler için $\nu \ll \mu$, $\nu$'nün $\mu$'ye göre mutlak sürekli olduğunu, $\mu \perp \nu$ ikisinin karşılıklı tekil olduğunu söyler; $d\nu/d\mu$ ise Radon-Nikodym türevidir. İki ölçünün çarpımı $\mu \times \nu$, iki fonksiyonun evrişimi $f * g$ ile gösterilir. $f$'nin maksimal fonksiyonu $Mf$'dir. $s$ boyutlu Hausdorff ölçüsü $\mathcal{H}^s$, bir $E$ kümesinin Hausdorff boyutu $\dim_H E$ ile gösterilir. h.h.y. diye kısaltılan “hemen her yerde” sözü, “sıfır ölçülü bir küme dışında” anlamına gelir. “N3, Teorem 13.4” gibi bir gönderme, N3'teki numaralı bir ifadeyi gösterir.

## Beş kesim

Kesim I, Bölüm 1 ile 3 arası, ölçüleri kurar. Bölüm 1, Riemann integralinin nerede bozulduğunu ve neden hiçbir uzunluğun doğrunun bütün alt kümelerine uymadığını gösterir: Vitali kümesi. Bölüm 2 σ-cebirleri, ölçüleri ve iki ölçünün eşit olduğunu ispatlayan π-λ teoremini kurar. Bölüm 3, Lebesgue ölçüsünü aralıklarla örtülerden ve Carathéodory testinden kurar; artan fonksiyonların ölçülerini de aynı yolla kurar. Kesim II, Bölüm 4 ile 6 arası, integrali kurar: ölçülebilir fonksiyonlar, herhangi bir ölçüye göre Lebesgue integrali ve Beppo Levi'nin, Fatou'nun ve Lebesgue'in limit teoremleri. Kesim III, Bölüm 7 ile 9 arası, ölçülerden yeni nesneler yapmanın üç yolunu verir. Bunlar ölçülerin çarpımları ile Fubini ve Tonelli teoremleri, $L^p$ uzayları ve bir ölçünün başka bir ölçüye göre türevidir. Kesim IV, Bölüm 10 ve 11, $\mathbb{R}^n$ içindeki ölçüyü inceler. Bölüm 10 kitabın dönüm noktası olan Lebesgue türev teoremini, Bölüm 11 ise her integrallenebilir fonksiyon için değişken değiştirme formülünü ispatlar. Kesim V, Bölüm 12 ve 13, ölçüleri başka uzaylara taşır: yerel kompakt bir uzay üzerinde doğrusal fonksiyonellerden kurulan Radon ölçüleri ve metrik bir uzay üzerinde her boyuttaki kümeleri ölçen Hausdorff ölçüsü.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Bölüm 1-6 çekirdektir ve her yol onlarla başlar. Aşağıdaki yollar, ardından okuyacağınız kitap için bölümler ekler.

- P3 Olasılık Teorisi'ne: çekirdek, sonra Bölüm 7, 8 ve 9, “Bağlantı” kısımlarıyla birlikte.
- N7 Fonksiyonel Analiz'e: çekirdek, sonra Bölüm 7, 8, 9 ve 12.
- Harmonik analize ve kısmi diferansiyel denklemlere: çekirdek, sonra Bölüm 7, 8, 10 ve 11.
- Geometrik ölçü teorisine ve fraktallara: çekirdek, sonra Bölüm 7, 8, 10, 11 ve 13.
- Bir dönemlik ders: Bölüm 1-8; Kısım 1.6, 3.6, 6.6 ve 8.8 dışarıda bırakılır.

Bazı kısımlar bir bölümü bitirir ve başlıklarında “Bağlantı” sözcüğü vardır. Bunlar bölümü, bu kitabın ön koşulu olmayan P1 Olasılık kitabına bağlar. Kitap orada, P1'in ifade edip bu kitaba bıraktığı sonuçları ispatlar; örneğin $[0, 1]$ üzerinde düzgün olasılığın varlığını ve büyük sayılar güçlü yasasını. Bu kısımları atlayabilirsiniz; sonraki hiçbir bölüm onlara ihtiyaç duymaz.
