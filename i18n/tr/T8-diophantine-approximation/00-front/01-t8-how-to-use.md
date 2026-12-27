---
title: Bu kitap nasıl kullanılır
source: content/T8-diophantine-approximation/00-front/01-t8-how-to-use.md
source_hash: "945c9d16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 - 2y^2 = 1$ denkleminin pozitif tam sayılarda sonsuz çoklukta çözümü vardır. İlkleri $(3, 2)$, $(17, 12)$ ve $(99, 70)$ çözümleridir ve bir sonrakini veren bir kural vardır. Şimdi her karenin yerine bir küp yazın: $x^3 - 2y^3 = 1$. $(1, 0)$ ve $(-1, -1)$ çözümlerini bulmak kolaydır. İstediğiniz kadar başkalarını arayın: başka çözüm yoktur. Küçük bir değişiklik sonsuz çoklukta çözümü neden iki çözüme indirir?

Bir çözümü bir kesir olarak okuyun. $x^3 - 2y^3 = m$ ise ve $y$ büyükse $x/y$, $\sqrt[3]{2}$'ye yakındır. Hata yaklaşık $\frac{\lvert m \rvert}{3\sqrt[3]{4}\,y^3}$ kadardır, yani $1/y^3$ kadar küçüktür. Bu güçlü bir koşuldur. Her irrasyonel sayının, hatası $1/q^2$'nin altında olan sonsuz çoklukta $p/q$ kesri vardır. $\sqrt[3]{2}$ için bunlardan bazıları $5/4$, $63/50$ ve $635/504$ kesirleridir. Bunlar $5^3 - 2 \cdot 4^3 = -3$, sonra $63^3 - 2 \cdot 50^3 = 47$, sonra da $635^3 - 2 \cdot 504^3 = -253$ verir. Bu değerler küçük kalmaz. Böylece bir denklem hakkındaki soru artık bir sayı hakkındaki bir sorudur: $\sqrt[3]{2}$'nin, hatası $1/q^3$ büyüklüğünde olan sonsuz çoklukta kesri olabilir mi?

Liouville 1844'te, derecesi $n$ olan bir cebirsel sayının $1/q^n$'den çok daha iyi kesirleri olmadığını ispatladı. $\sqrt[3]{2}$ için bu sonuç, soruyu cevaplamak için biraz fazla zayıftır. Thue 1909'da ilk daha iyi üssü buldu ve onunla $x^3 - 2y^3 = m$ gibi denklemlerin sonlu çoklukta çözümü olduğunu ispatladı. Roth 1955'te en iyi üssü buldu. Bir $\alpha$ cebirsel irrasyonel sayısı ve her $\varepsilon > 0$ için yalnızca sonlu çoklukta kesir şunu sağlar:
$$ \left| \alpha - \frac{p}{q} \right| < \frac{1}{q^{2 + \varepsilon}} . $$
Bu teorem kitabın kilometre taşıdır.

Diofant yaklaşımı, kesirlerin ya da tam sayılardan kurulan sayıların verilen bir sayıya ne kadar yaklaşabildiğinin incelenmesidir. Kitabın büyük bölümünün arkasında küçük bir olgu vardır: sıfır olmayan bir tam sayının mutlak değeri en az 1'dir. Demek ki tam sayı olan ve $-1$ ile $1$ arasında bulunan bir sayı sıfırdır. Bu olguyla ve iyi seçilmiş bir fonksiyonla, $e$ ve $\pi$'nin sıfırdan farklı ve tam sayı katsayılı hiçbir polinomun kökü olmadığını ve $2^{\sqrt{2}}$'nin cebirsel olmadığını ispatlayacaksınız. Bazı denklemlerin, bir bilgisayarın kısa bir tabloda bulduğu çözümlerden başka çözümü olmadığını da göstereceksiniz. Bu sonuçlara giden yol @fig:t8-chapter-graph ile gösterilmiştir.

::: figure fig:t8-chapter-graph {fig=t8-front-chapter-graph width=0.95}
Bu kitabın on bir bölümü, kısa başlıklarıyla, dört kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 5, 7 ve 8 kilometre taşına götürür. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendilerinden başlayan bir ok yolunun ona ulaştığı bölümleri de kullanabilir. Bir bölüm, kullandığı bir bölümün çoğu zaman yalnızca birkaç kısmını kullanır. Örneğin kilometre taşının ispatı Bölüm 5'in iki kısmına ihtiyaç duyar ve Bölüm 1-4'ten hiçbir şeye ihtiyaç duymaz. Yalnızca, başka hiçbir ok yolunun vermediği oklar çizilmiştir.
:::

## Neden okumalı

Bir bilgisayar bir denklemin çözümlerini bulabilir ama hiçbir arama başka çözüm olmadığını göstermez. Bu kitabın teoremleri bunu yapar. Belli bir büyüklüğün ötesindeki bir çözümün, bir sayıya fazla yakın bir kesir ya da kuvvet çarpımı vereceğini söylerler. O zaman çözümlerin listesi sonludur ve çoğu zaman eksiksiz olarak yazılabilir.

Aynı yöntem, önceden verilen bir sayının aşkın olduğunu ispatlar. Sayıların çoğunun aşkın olduğunu göstermek kolaydır, çünkü yalnızca sayılabilir çoklukta cebirsel sayı vardır. Bunu $\pi$ gibi sizin seçmediğiniz bir sayı için göstermek ise zordur. Hermite bunu 1873'te $e$ için, Lindemann 1882'de $\pi$ için yaptı. Demek ki cetvel ve pergelle yapılan hiçbir çizim bir daireyi aynı alana sahip bir kareye dönüştürmez.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- birkaç sayının ortak bir paydayla iyi yaklaşımlarını, kafesler ve onların indirgenmesi yoluyla bulmak;
- bir karesel irrasyonel sayıya ne kadar iyi yaklaşıldığını hesaplamak ve Markov spektrumunun ilk sayılarını bulmak;
- $e$ ve $\pi$'nin aşkın olduğunu ve cebirsel üsler birbirinden farklıysa $e^{\alpha_1}, \ldots, e^{\alpha_n}$ sayılarının cebirsel sayılar üzerinde doğrusal bağımsız olduğunu ispatlamak;
- $2^{\sqrt{2}}$ ve $e^\pi$'nin aşkın olduğunu ispatlamak;
- logaritmaların bir toplamını sıfırdan uzak tutan bir sınır bulmak ve bu sınırı bir denklemi eksiksiz çözmek için kullanmak;
- bir cebirsel sayının yüksekliğini hesaplamak ve yalnızca sonlu çoklukta sayının sınırlı bir dereceye ve sınırlı bir yüksekliğe sahip olduğunu ispatlamak;
- bir yardımcı polinom kurmak ve Thue ile Roth'un teoremlerini ispatlamak;
- Schmidt'in alt uzay teoremini ifade etmek, üç değişken için ispatlamak ve ondan sonluluk teoremleri çıkarmak;
- $x + y = 1$ denkleminin S-birimlerde sonlu çoklukta çözümü olduğunu ispatlamak;
- yaklaşımla tanımlanan bir sayı kümesinin ölçüsünün sıfır mı yoksa tam mı olduğuna karar vermek ve Hausdorff boyutunu bulmak.

## Bu kitap kimler için

Kitap, lisansüstü programının ilk yılında olan ve T2 Cebirsel Sayı Teorisi ile N6 Ölçü ciltlerini bitirmiş öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. Üç araştırma cildi onu kullanır: yükseklikler üzerine T21, aşkınlık ve periyotlar üzerine T22 ve homojen dinamik üzerine X8.

Fonksiyonel analize, ergodik teoriye, eliptik eğrilere ya da cebirsel geometriye ihtiyacınız yoktur. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- T2'den: Bölüm 1-8 ve Kısım 11.1-11.7. En çok gömmeler ve normlar, kafesler ve Minkowski teoremi, birimler ve S-birimler ve bir sayı cisminin yerleri kullanılır.
- T1'den: sürekli kesirler üzerine Bölüm 7 ve Pell denklemi üzerine Bölüm 8. Ayrıca Euler'in $\varphi$ fonksiyonu üzerine Kısım 5.5 ve 5.6, asalların büyüklükleri üzerine Kısım 10.1-10.6 ve Markov ağacı üzerine Kısım 12.3.
- N6'dan: Bölüm 1-7, 10 ve 13. Bunlar ölçüleri, doğru üzerindeki Lebesgue ölçüsünü, Borel ve Cantelli lemmasını, Lebesgue'in yoğunluk teoremini ve Hausdorff boyutunu verir. Bunları bu kitabın yalnızca Kısım 3.2'si ve Bölüm 11'i kullanır.
- N5'ten: Bölüm 1-6 ve Kısım 11.5. En çok maksimum ilkesi ve Cauchy integral formülü kullanılır.
- A5'ten: Kısım 1.4, 1.7, 2.7, 3.1-3.3 ve 6.1-6.3 ile Bölüm 11. Bunlar cebirsel ve aşkın sayıları, simetrik polinomları, çizilebilen sayıları, Galois gruplarını, Liouville teoremini ve cebirsel bağımsızlığı verir.
- N3'ten: Kısım 3.2 için, Bölüm 9'daki Baire teoremi.

Bu kitabın kapanışında A1-A4, A6, A7, F1, F3, G1, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:t8-are-you-ready içindeki testi yapın. Yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir. Böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve sayılar hakkında, bölümün cevapladığı bir soru.
2. Hedefler: bölümden sonra yapabilecekleriniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümün kullandığı bölümleri.
4. Kısımlar. Bunlarda tanımlar, tam ispatlarıyla teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, sözcüklerle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Her bölüm, Go dilinde programlarla birlikte algoritmalar verir. Bir kafes tabanının indirgenmesi, Markov denkleminin çözümlerinin ağacı ve bir kübik denklemin eksiksiz çözümü bunlara örnektir. Programlar kitabın kaynağındaki `examples/T8` klasöründedir ve sayılarını kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de bir sayı için Dirichlet teoremi, yakınsayanlar, Liouville sayıları, tam sayılar için Siegel lemması ve cebirsel sayıların yükseklikleri vardır. Onda $e$'nin ya da $\pi$'nin aşkın olduğunun bir ispatını bulamadık; Thue, Roth, Baker ya da Schmidt'in hiçbir teoremini de bulamadık. Bu yüzden bu kitabın teoremlerinin çoğu Mathlib'de hâlâ bir ispat bekliyor. Her bölümde Lean ile yapılacak bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye gittikleri ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte ister. Üç yıldız (★★★) bir fikir ister ve bazılarının bir ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları kendilerine ait bir kitap ister. Bunlardan ikisi, Matveev'in logaritma toplamları için açık sınırı ve üçten fazla değişkenli alt uzay teoremidir. Metin bunların her birini “ifade edildi” sözüyle işaretler ve kaynağını verir. Tam ispatı verilen hiçbir sonuç böyle bir teoreme dayanmaz. Birkaç sonuç ise böyle bir teoreme dayanır, örneğin Kısım 10.3'teki kübik denklemin çözümü. Bunların her biri, ifade edilen teoremi ilk sözlerinde adlandırır.

Bölüm 1, 2 ve 11, başlığı “Bağlantı” ile başlayan bir kısımla biter. Bu kısım, bölümün G12 Lie Grupları, N16 Ergodik Teori ve X8 Homojen Dinamik ile nerede buluştuğunu gösterir. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okumalı

Bu kitabın ana içeriği ispatlardır. Birçoğunda aynı dört adım vardır ve Kısım 3.4 bunları adlandırır.

1. Teoremdeki sayılardan bir fonksiyon ya da bir polinom kurun.
2. Bunun bir noktadaki değerinin 0'a yakın olduğunu ispatlayın.
3. Bu değerin sıfır olmadığını ispatlayın.
4. Bu türden, sıfır olmayan bir değerin bu kadar küçük olamayacağını ispatlayın.

Uzun bir ispatı okumadan önce, planında bu dört adımı bulun. Üçüncü adım küçük görünür ama çoğu zaman en zorudur. Roth teoreminin ispatı, bu adım çok değişkenli polinomlar için çözüldüğünde bulundu.

Her sonluluk teoremi için etkin olup olmadığını sorun. Bu sözcüğün bu kitapta tek bir anlamı vardır: ispat, verilerden hesaplayabileceğiniz ve bütün çözümleri sınırlayan bir sayı verir. Thue ve Roth teoremleri etkin değildir. İspatları çözümlerin listesinin sona erdiğini gösterir ama nerede sona erdiğini söylemez. Baker teorisinin sınırları etkindir. Metin bunu her sonluluk teoremi için söyler.

Bir sabitin neye bağlı olduğuna bakın. Kitap, yalnızca $\alpha$ ve $\varepsilon$'a bağlı olan bir sabit için $c(\alpha, \varepsilon)$ yazar. $c$ harfi her teoremde farklı bir sayının yerine geçebilir.

Beş sayı birçok bölümde yeniden karşımıza çıkar. Her yeni teoremi bunlar üzerinde deneyin.

- Altın oran $\frac{1 + \sqrt{5}}{2}$, kesirlerin en kötü yaklaştığı sayı.
- $\sqrt[3]{2}$, derecesi 3 olan bir cebirsel sayı. Kısmi bölümlerinin sınırlı olup olmadığını kimse bilmiyor.
- $e$, sürekli kesrinin basit bir örüntüsü vardır.
- $\pi$, bunun için bilinen bir örüntü yoktur.
- $\frac{\log 2}{\log 3}$, 2'nin kuvvetlerinin 3'ün kuvvetlerine ne kadar yaklaştığını söyler.

## Gösterim

Bir $x$ gerçek sayısının en yakın tam sayıya uzaklığı $\lVert x \rVert$ ile gösterilir, yani $\lVert 3.8 \rVert = 0.2$. $\mathbb{R}^n$ üzerindeki bir normun her iki yanında birer çizgi ve bir indisi vardır; örneğin $\lvert x \rvert_\infty$, koordinatların mutlak değerlerinin en büyüğüdür. Bir $p/q$ kesrinde $q \ge 1$'dir ve $p_n/q_n$, T1'deki gibi, kısmi bölümleri $a_n$ olan bir yakınsayandır.

Bir yaklaşımı ölçmenin iki yolu vardır: $\left| \xi - \frac{p}{q} \right|$ ile ve $\lVert q\xi \rVert$ ile. En iyi $p$ için ikincisi birincinin $q$ katıdır, bu yüzden üsleri arasındaki fark 1'dir. Kitapların seçimleri farklıdır. Bu kitapta bir sayının irrasyonellik üssü birinciye aittir ve Roth teoreminde üs 2'dir. Kısım 1.2'deki sistemlerin üsleri ikinciye aittir.

$\alpha$, $\beta$ ve $\gamma$ sayıları cebirseldir; yalnızca Bölüm 1, 2 ve 11'de gerçek sayılardır. Bir $\xi$ ya da $\theta$ sayısı gerçektir ve başka bir varsayım yoktur. Bir kafes $\Lambda$ ile gösterilir ve $\lambda_1 \le \cdots \le \lambda_n$ onun ardışık minimumlarıdır. Bölüm 6'da $\Lambda$ harfi logaritmaların bir toplamıdır.

Bir sayı cismi $K$ ile, onun tam sayılar halkası $\mathcal{O}_K$ ile gösterilir. $K$'nin bir yeri $v$'dir; mutlak değeri $\lvert x \rvert_v$ ile, her zaman indisiyle birlikte yazılır. $S$ kümesi, bütün sonsuz yerleri içeren sonlu bir yer kümesidir. T2'de $S$ kümesinde yalnızca asallar vardır ve S-birimlerin grubu aynıdır. Bir cebirsel sayının logaritmik yüksekliği $h(\alpha)$'dır ve $H(P)$, bir $P$ polinomunun katsayılarının mutlak değerlerinin en büyüğüdür. Metin başka bir taban belirtmiyorsa logaritma doğaldır. Gerçek sayılardan oluşan bir $E$ kümesinin Lebesgue ölçüsü $\operatorname{leb}(E)$'dir. “T2, Kısım 7.7” gibi bir gönderme T2'nin bir kısmını gösterir.

## Dört kesim

Kesim I, yani Bölüm 1 ve 2, kesirler ve kafesler üzerinedir. Bölüm 1 birkaç sayıya aynı anda yaklaşır. Bir kafesin kaç bağımsız noktasının bir dışbükey cisimde bulunduğunu bulur ve bir noktanın 1 modülüne göre katları üzerine Kronecker teoremini ispatlar. Bölüm 2 bir sayıya ve onun sürekli kesrine döner. Bir sayıya ne kadar iyi yaklaşılabildiğini ölçer, en kötü yaklaşılan sayıları bulur ve $e$'nin kesrindeki örüntüyü ispatlar.

Kesim II, yani Bölüm 3-6, aşkın sayılar üzerinedir. Bölüm 3, $e$ ve $\pi$'nin aşkın olduğunu ispatlar. Bölüm 4, her cebirsel $\alpha \neq 0$ için $e^\alpha$'nın aşkın olduğunu ispatlar. Üsleri birbirinden farklı olan böyle kuvvetlerin, cebirsel katsayılı ve aşikâr olmayan hiçbir doğrusal bağıntısı olmadığını da ispatlar. Bölüm 5, Hilbert'in $2^{\sqrt{2}}$ gibi kuvvetler üzerine yedinci problemini çözer. Bölüm 6, logaritmalar üzerine Baker teoremini ispatlar ve bu türden bir sınırın bir denklemin bütün çözümlerini nasıl bulduğunu gösterir.

Kesim III, yani Bölüm 7-10, cebirsel sayılar üzerinedir. Bölüm 7, Thue teoremini iki değişkenli bir polinomla ispatlar. Bölüm 8 çok sayıda değişken alır ve Roth teoremini ispatlar. Bölüm 9, Schmidt'in alt uzay teoremiyle bir sayıdan birkaç sayıya geçer. Bölüm 10 denklemler üzerinedir: Thue denklemleri ve S-birimlerde $x + y = 1$.

Kesim IV, yani Bölüm 11, hemen hemen her sayı için neyin doğru olduğunu sorar. Yaklaşımla tanımlanan sayı kümelerinin ölçüsünün sıfır ya da tam olduğunu ispatlar, birçok durumda bu ikisinden hangisinin geçerli olduğuna karar verir ve ölçüsü sıfır olan bazı kümelerin boyutunu bulur.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarındaki tanımların ve ispatların kullandığı her kısmı içerir ve @fig:t8-chapter-graph için kullanılan program bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışından bir sonucu da ifade eder ya da karşılaştırmak için bir sonucun adını anar. Orada ifade yeterlidir.

- Kilometre taşı: Kısım 5.2, 5.3, 7.1, 7.3-7.7 ve 8.1-8.7.
- Aşkınlık: Kısım 2.5 ve 2.6, Bölüm 3, 4 ve 5 ve Kısım 6.1-6.5.
- Denklemler: Kısım 5.2, 5.3, 6.1, 6.2, 6.6, 6.7, 7.1 ve 7.3-7.7 ve Bölüm 10.
- N6 okurları için, hemen hemen bütün sayılar: Kısım 1.1-1.3, 2.1, 2.2, 2.6 ve 3.1-3.3 ve Bölüm 11.
- T21 Yükseklikler ve Olasılık Dışı Kesişimler cildine giden yol: Kısım 1.1-1.6, 5.2, 5.3, 6.1, 6.2, 6.6 ve 6.7 ve Bölüm 7-10.
- T22 Aşkınlık ve Periyotlar cildine giden yol: Kısım 2.5 ve 2.6 ve Bölüm 3-6.
- X8 Homojen Dinamik cildine giden yol: Bölüm 1, Kısım 2.1-2.3, 2.6 ve 3.1-3.3 ve Bölüm 11.
- Bir yarıyıllık bir ders: Kısım 1.1-1.7, 2.1, 2.2, 2.5, 2.6 ve 3.1-3.6. Sonra Kısım 5.1-5.7, 7.1-7.7, 8.1-8.8 ve 11.1-11.5'i okuyun.
