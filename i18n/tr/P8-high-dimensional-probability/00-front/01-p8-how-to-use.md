---
title: Bu kitap nasıl kullanılır
source: content/P8-high-dimensional-probability/00-front/01-p8-how-to-use.md
source_hash: "1f8d1aae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1000 tane bağımsız standart Gauss sayısından oluşan bir $g$ vektörü alın. Her $t$ birim vektörü için $\langle g, t\rangle$ çarpımı yine bir standart Gauss sayısıdır, bu yüzden büyüklüğü yaklaşık 1'dir. $t$, birim vektörlerden oluşan bir $T$ kümesini dolaşırsa bu çarpımların en büyüğü ne kadar büyüktür?

Cevap kümeye bağlıdır. $T$ bütün küre ise en büyük çarpım $g$'nin uzunluğudur. Bunun ortalaması 31.6'dır ve çekilişlerin çoğunda değer bu ortalamaya en çok 1.5 uzaklıktadır. $T$'de yalnızca standart tabanın 1000 vektörü varsa en büyük çarpım en büyük koordinattır ve ortalaması 3.24'tür. Şimdi tabanın vektörlerini biraz kısaltın ve $k$'nincisinin uzunluğu $1/\sqrt{1 + \log k}$ olsun. O zaman en büyük çarpımın ortalaması her boyutta 2'nin altındadır; bu, 1000 koordinat için de $10^{100}$ koordinat için de böyledir.

Demek ki büyüklüğü noktaların sayısı belirlemez, uzunlukları da belirlemez. Bu üç durum ikinci bir olguyu da gösterir. En büyük çarpım 1000 bağımsız değişkenin bir fonksiyonudur ama çoğunlukla ortalamasına yaklaşık 1 uzaklık içinde kalır ve bu her boyutta doğrudur. Bu yüzden ortalaması büyük olan bir en büyük çarpım neredeyse sabittir.

Bu kitabın kilometre taşı, Talagrand'ın bu soru üzerine bir teoremidir. Teorem, en büyük çarpımın ortalamasını, iki sabit çarpan farkıyla, $T$'nin geometrisinin verdiğini ve başka hiçbir şeyin etkisi olmadığını söyler. Bir $\gamma_2(T)$ sayısı; 1, 4, 16, 256 noktalı ve böyle devam eden sonlu kümelerin $T$'nin bütün noktalarına aynı anda ne kadar iyi yaklaşabildiğini ölçer. Sabitler her boyuttaki her küme için aynıdır.

Böyle sorular her yerde karşımıza çıkar. Bir rastgele matrisin normu, bütün $x$ ve $y$ birim vektörleri üzerinden $\langle Ax, y\rangle$ sayılarının en büyüğüdür. Bir örneklemden elde edilen bir kestirimin hatası, bir fonksiyon sınıfı üzerindeki en büyük hatadır. Yazı tura atışlarının toplamından Talagrand'ın teoremine giden yol, bu kitabın içinden geçen yoldur ve @fig:p8-chapter-graph bu yolu gösterir.

::: figure fig:p8-chapter-graph {fig=p8-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarıyla ve beş kesim için çizilen çerçeveler içinde. Boyalı olan Bölüm 1, 3, 6, 8, 10 ve 12 kilometre taşına götürür. Bir bölümden ötekine giden bir ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan bölümleri de kullanır; Bölüm 12 kendinden önceki bölümlerden altısını kullanır. Bir bölüm çoğu zaman başka bir bölümün yalnızca birkaç kısmını kullanır ve aşağıdaki okuma yolları bunu hesaba katar. Yalnızca yerini oklardan oluşan başka bir yolun tutmadığı oklar çizilmiştir.
:::

## Neden okumalı

Düşük boyutta rastgele bir nesneyi öngörmek zordur. Yüksek boyutta ise bu çoğu zaman kolaydır. Bir rastgele vektörün uzunluğu, iki rastgele vektör arasındaki açı, bir rastgele matrisin normu ve rastgele noktalardan geçen en kısa turun uzunluğu, hepsi kendi ortalamalarına yakındır. Bunun nedeni hep aynıdır: birçok bağımsız değişken etki eder ve hiçbirinin tek başına büyük bir etkisi yoktur.

Modern istatistik, öğrenme teorisi ve büyük matrislerin sayısal cebiri bu olguyu kullanır. Bunların, yalnızca bir limitte değil, her büyüklük için geçerli olan açık sınırlara ihtiyacı vardır. Bu kitap böyle sınırları ispatlar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- hafif kuyruklu bir değişken için doğru normu bulmak ve bir toplamın kuyruğunu ondan elde etmek;
- bir rastgele vektörün ne kadar uzun olduğunu ve iki rastgele vektörün hangi açıyla buluştuğunu söylemek;
- bir Gauss vektörünün Lipschitz fonksiyonunun ortalamasına yakın olduğunu iki yolla ispatlamak;
- bağımsız değişkenlerin fonksiyonları için Talagrand'ın dışbükey uzaklığını ve entropi yöntemini kullanmak;
- bir rastgele matrisin tekil değerlerini ve rastgele matrislerin bir toplamının normunu sınırlamak;
- iki Gauss sürecini, değişkenlerinin uzaklıklarıyla karşılaştırmak;
- bir küme sınıfının VC boyutunu bulmak ve bu sınıf için bir düzgün büyük sayılar yasası ispatlamak;
- bir sürecin supremumunu zincirlemeyle sınırlamak ve Dudley integralinin ne zaman fazla büyük olduğunu görmek;
- bir kovaryans matrisi için kaç örnek, bir seyrek vektör için kaç ölçüm gerektiğini söylemek;
- $\gamma_2$'nin her Gauss sürecinin büyüklüğünü verdiğini ispatlamak.

## Bu kitap kimler için

Kitap, P3 Olasılık Teorisi ve N7 Fonksiyonel Analiz ciltlerini bitirmiş olan, lisansüstü programın ilk yılındaki öğrenciler içindir. Kendi başına öğrenen yetişkinler için de uygundur. P9 Rastgele Matrisler, P15 Yüksek Boyutlu İstatistik, C12 Makine Öğrenmesinin Matematiği ve C26 Rastgeleleştirilmiş Sayısal Doğrusal Cebir bu kitaptan yola çıkar. Yüksek boyutta dışbükey cisimler üzerine iki cilt de bu kitaptan yola çıkar: N46 ve G42.

İstatistik, öğrenme teorisi, dışbükey optimizasyon ya da stokastik kalkülüs bilmeniz gerekmez. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- P3'ten: bağımsızlık, Lindeberg yöntemi ve Gauss vektörleri, kümülant üreten fonksiyon, koşullu beklenen değerler ve Azuma ile Hoeffding'in eşitsizliğiyle birlikte martingaller. Brown hareketinin tanımı örneklerde kullanılır.
- P1'den: Markov ve Chebyshev eşitsizlikleri, moment üreten fonksiyonlar ve Hoeffding eşitsizliği.
- N7'den: dual uzaylar, dışbükey kümelerin ayrılmasıyla birlikte Hahn ve Banach'ın teoremleri ve Hilbert uzayları.
- N6'dan: Tonelli ve Fubini teoremleri, Hölder ve Minkowski eşitsizlikleri, baskın yakınsaklık ve kutupsal koordinatlar.
- N3'ten: tümüyle sınırlı kümeler, kompaktlık ve Lipschitz dönüşümleri.
- A1 ve A2'den: spektral teorem, pozitif yarı tanımlı matrisler, tekil değer ayrışımı ve min-max ilkesi.

Bu kitabın kapanışında D1, F1, F3, G1, N1 ve N2 ile okul ciltleri de vardır. Önce @sec:p8-are-you-ready kısmındaki testi çözün. Test yaklaşık 60 dakika sürer. Her cevap, o beceriyi öğreten kısmın adını verir; böylece yanlış bir cevap, başlamadan önce ne okumanız gerektiğini size söyler.

## Bir bölüm nasıl ilerler

Her bölüm aynı parçalardan oluşur.

1. Bir şekil ve bölümün çözdüğü bir problem. Kural olarak problem, 1000 yazı tura atışı ya da rastgele işaretlerden oluşan bir matris gibi, sayılarla verilen bir rastgele nesnedir.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitaptaki ve önceki kitaplardaki bölümler.
4. Kısımlar. Bunlarda tanımlar, tam ispatlarıyla teoremler ve çözümlü örnekler vardır. Metin her sınırı gerçek değerle karşılaştırır. Sınırın bir sabit farkıyla ne zaman keskin olduğunu söyler ve keskin olmadığı bir durumu gösterir. Uzun bir ispat, planının sözcüklerle anlatılmasıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölüm, Go dilinde programlarla birlikte algoritmalar verir. Bir binom dağılımının kesin kuyruğu, sonlu bir sınıfın VC boyutu ve bölüntülerden oluşan açgözlü bir dizi bunlara örnektir. Programlar, kitabın kaynağındaki `examples/P8` klasöründedir ve yanlarında sayılarını kesin değerlerle karşılaştıran testler vardır.
6. Lean. Lean, bir ispatın her adımını denetleyen bir bilgisayar programıdır. Kütüphanesi Mathlib'de alt Gauss moment üreten fonksiyonlar, göreli entropi, örtme sayıları ve Sauer ile Shelah'ın lemması vardır. Zincirleme ve Gauss karşılaştırması yoktur, bu yüzden bu kitabın teoremlerinin çoğu hâlâ biçimsel bir ispat beklemektedir. Her bölümde Lean ile yapılacak bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda verilen kısa sorular.
8. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Bir yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların birçoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da ipucu vardır.

Birkaç teorem ispatsız verilir, çünkü ispatları başka araçlar ya da kendilerine ait bir kitap gerektirir. Küre üzerindeki ve Gauss uzayındaki izoperimetrik eşitsizlikler bunlardan ikisidir. Metin bunların her birini işaretler ve ispatının nerede bulunacağını söyler. Bölüm 1, 3, 4, 8, 9 ve 11 bir Bağlantı kısmıyla biter. Bu kısmın başlığı, kapanışın dışındaki bir kitabın, yani C5, C6, D4, P2 ve P4 kitaplarından birinin adını verir ve kısım, bölümün o kitapla nerede buluştuğunu gösterir. Bu kitabın sonraki hiçbir kısmı bir Bağlantı kısmını kullanmaz.

## Nasıl okumalı

Bu kitabın teoremlerinin çoğu, bir olasılık için eşitsizliklerdir. Her ispatı elinizde kalemle okuyun ve her eşitsizliğe üç soru sorun.

Birincisi, eşitsizlik bir Gauss değişkeni için ya da işaretlerin bir toplamı için ne söylüyor? Orada gerçek değeri bilirsiniz. Bu durumlarda gerçek değerden uzak olan bir sınır, ispatında bir şey kaybeder ve bunun olduğu satırı bulabilirsiniz.

İkincisi, her bir taraf $n$ boyutuna, $N$ nokta sayısına ve $K$ normuna nasıl bağlı? $C$ harfinin içinde gizlenen bir sabit bu sayılara hiçbir zaman bağlı değildir.

Üçüncüsü, bağımsızlık nerede kullanıldı? Moment üreten fonksiyonların çarpımı gibi bazı adımlar ona ihtiyaç duyar. Birleşim sınırı gibi başka adımlar ise duymaz. Birçok değişken üzerinden alınan bir supremum, çoğu zaman yalnızca ikinci türden adımlarla sınırlanır.

Birkaç örnek birçok bölümde geri döner. Her yeni teoremi bunlar üzerinde deneyin.

- $n$ rastgele işaretin toplamı ve bunun bir katsayılar kümesi üzerindeki en büyük değeri.
- $\mathbb{R}^n$ içinde bir standart Gauss vektörü $g$, bunun uzunluğu ve en büyük koordinatı.
- Ölçeklenmiş $\sqrt{n}\,e_1, \ldots, \sqrt{n}\,e_n$ tabanının rastgele bir vektörü. $\mathbb{E}[XX^\top]$ matrisi, $g$ için olduğu gibi $I$'dır, ama izdüşümlerinin kuyrukları çok daha ağır olabilir.
- Elemanları bağımsız rastgele işaretler ya da bağımsız Gauss değişkenleri olan bir $m \times n$ matris.
- Basit yöntemlerin başarısız olduğu $e_k/\sqrt{1 + \log k}$ noktaları.

## Gösterim

$\mathbb{P}$ ve $\mathbb{E}$ olasılık ve ortalamadır, $\log$ ise doğal logaritmadır. $|x|$, $x \in \mathbb{R}^n$ vektörünün Öklid normudur ve $\langle x, y\rangle$ iç çarpımdır. Bir rastgele değişkenin alt Gauss normu $\lVert X \rVert_{\psi_2}$, alt üstel normu $\lVert X \rVert_{\psi_1}$ ile gösterilir. Bölüm 1 her ikisini de tanımlar.

$g$ bir standart Gauss vektörüdür, $G$ elemanları bağımsız standart Gauss değişkenleri olan bir matristir ve $\gamma^n$, $g$'nin $\mathbb{R}^n$ içindeki dağılımıdır. İndisli $\varepsilon_1, \varepsilon_2, \ldots$ harfleri bağımsız rastgele işaretlerdir, indissiz $\varepsilon$ ise küçük bir sayıdır. $\theta$, $S^{n-1}$ küresinin $\sigma_{n-1}$ düzgün dağılımına sahip rastgele bir noktasıdır.

Bir matrisin $m$ satırı ve $n$ sütunu vardır. Tekil değerleri $s_1 \ge s_2 \ge \cdots \ge s_n$, operatör normu $\lVert A \rVert$ ve Frobenius normu $\lVert A \rVert_F$ ile gösterilir. Simetrik matrisler için $A \preceq B$, $B - A$'nın pozitif yarı tanımlı olduğunu söyler.

$N(T, d, \varepsilon)$ örtme sayısıdır: yarıçapı $\varepsilon$ ve merkezleri $T$'de olan, $T$'yi örten açık yuvarların en küçük sayısı. $P(T, d, \varepsilon)$ paketleme sayısıdır: $T$'nin, aralarındaki uzaklıklar en az $\varepsilon$ olan noktalarının en büyük sayısı. $\mathbb{R}^n$ içindeki bir $T$ kümesi için $w(T) = \mathbb{E}\sup_{t \in T}\langle g, t\rangle$ onun Gauss genişliğidir. Alt indisli $\gamma_2(T, d)$ sembolünün $\gamma^n$ ölçüsüyle hiçbir ilgisi yoktur.

$C$ ve $c$ evrensel sabitlerdir; $C$ büyük, $c$ küçüktür. Satırdan satıra değişebilirler ve hiçbir zaman boyuta, değişkenlerin dağılımına ya da $T$ kümesine bağlı değildirler. Bir sabit bir şeye bağlıysa metin neye bağlı olduğunu söyler. “P3, Kısım 7.5” gibi bir gönderme P3'ün bir kısmını gösterir.

Sayılabilir olmayan bir $T$ kümesi üzerinden alınan bir supremum özen ister, çünkü bir rastgele değişken olması gerekmez. Bu kitapta bu, sayılabilir yoğun bir alt küme üzerinden ya da supremumu aynı olan sayılabilir bir alt sınıf üzerinden alınan supremumdur. Üçüncü bir durum, yoğun alt kümenin seçiminin hiçbir etkisinin olmadığı ayrılabilir bir süreçtir. Kısım 8.1, 9.1 ve 10.2 bu kuralı açıklar.

## Beş kesim

Kesim I, yani Bölüm 1 ve 2, tek tek değişkenler ve vektörler hakkındadır. Bölüm 1 bir değişkenin kuyruğunu bir normla ölçer ve toplamlar için Bernstein eşitsizliğini ispatlar. Bölüm 2, yüksek boyutta bir rastgele vektörün uzunluğunun neredeyse sabit olduğunu ve böyle iki vektörün neredeyse ortogonal olduğunu gösterir.

Kesim II, yani Bölüm 3-5, çok sayıda değişkenin fonksiyonları hakkındadır. Bölüm 3, küre üzerindeki ya da Gauss uzayındaki bir Lipschitz fonksiyonunun neredeyse sabit olduğunu ispatlar. Bölüm 4, çarpım uzayları için Talagrand eşitsizliğini ispatlar; burada dışbükeylik yardımcı olur. Bölüm 5, varyansın yerine entropiyi koyan ikinci bir yöntem verir ve bu yöntem Gauss uzayındaki en iyi sabiti bulur.

Kesim III, yani Bölüm 6 ve 7, rastgele matrisler hakkındadır. Bölüm 6, kürenin yerine noktalardan oluşan sonlu bir ağ koyar. Bölüm 7, Lieb'in teoremiyle, rastgele matrislerin bir toplamını rastgele sayıların bir toplamı gibi ele alır.

Kesim IV, yani Bölüm 8-10, supremumlar hakkındadır. Bölüm 8, Gauss süreçlerini birbiriyle karşılaştırır. Bölüm 9, bir küme sınıfının bir örneklemden kesip çıkarabildiği alt kümeleri sayar. Bölüm 10, her noktaya gittikçe incelen ağlardaki noktalardan oluşan bir zincirle yaklaşır ve Dudley eşitsizliğini ispatlar.

Kesim V, yani Bölüm 11 ve 12, uygulamaları ve kilometre taşını içerir. Bölüm 11, kovaryans matrislerini kestirir ve seyrek vektörleri geri kazanır. Bölüm 12, Bölüm 10'daki zincirleri iyileştirir ve Talagrand'ı izleyerek hiçbir yöntemin sonucu sabit bir çarpandan daha fazla iyileştiremeyeceğini ispatlar.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının kullandığı her kısmı içerir ve @fig:p8-chapter-graph şeklini çizen program bunu kısım kısım denetler.

- Kilometre taşı: Kısım 1.1-1.4 ve 1.8, 3.1-3.3, 6.2, 8.1-8.4 ve 8.7. Sonra Kısım 10.1-10.3 ve 10.8 ile 12.1-12.5'i okuyun.
- C12 Makine Öğrenmesinin Matematiği cildine giden yol: Bölüm 1 ve Kısım 2.1-2.4, 3.1-3.4, 5.1-5.6 ve 6.1-6.3. Sonra Kısım 8.1'i, Bölüm 9'u ve Kısım 10.1-10.7'yi okuyun.
- P9 Rastgele Matrisler cildine giden yol: Bölüm 1-3, Kısım 5.1-5.6, Bölüm 6 ve 7 ve Kısım 8.1-8.6.
- P15 Yüksek Boyutlu İstatistik cildine giden yol: Bölüm 1-3, Kısım 5.1-5.6, Bölüm 6-8 ve Bölüm 11.
- C26 Rastgeleleştirilmiş Sayısal Doğrusal Cebir cildine giden yol: Bölüm 1 ve 2, Kısım 3.1-3.7 ve Bölüm 6 ve 7.
- Dışbükey cisimler üzerine N46 ve G42 ciltlerine giden yol: Bölüm 1-3, Kısım 5.1-5.6 ve 6.1-6.4 ve Bölüm 8. Sonra Kısım 10.1-10.4, 10.8 ve 12.1-12.7'yi okuyun.
- Bir yarıyıllık bir ders: Bölüm 1-3 ve Kısım 5.1-5.6, 6.1-6.4 ve 7.1-7.6. Sonra Kısım 8.1-8.4, 9.1-9.5 ve 10.1-10.4'ü okuyun. Bölüm 12 bir proje olarak kullanılabilir.
