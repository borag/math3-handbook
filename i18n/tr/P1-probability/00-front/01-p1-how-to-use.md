---
title: Bu kitap nasıl kullanılır
source: content/P1-probability/00-front/01-p1-how-to-use.md
source_hash: "1ab4e35d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir anket, rastgele seçilmiş kişilere bir planı destekleyip desteklemediklerini sorar. Örneklemdeki oranın, en az yüzde 95 olasılıkla, gerçek oranın 3 puan yakınında olması için kaç kişiye sormalıdır? Chebyshev eşitsizliği 5556 (Kısım 10.2), Hoeffding eşitsizliği 2050 (Kısım 10.3) cevabını verir. Merkezî limit teoremi bu sayıyı yaklaşık 1068'e, gerçek anketlerin büyüklüğüne indirir, ama onun cevabı bir sınır değil, bir limittir (Kısım 11.7). 1875'ten 1894'e kadar Prusya ordusu, bir at tekmesiyle ölen askerleri saydı. 200 kolordu-yılından 109'unda hiç ölüm yoktu, 65'inde bir ölüm vardı; ortalaması 0.61 olan Poisson dağılımı 108.67 ve 66.29 öngörür (Kısım 5.5). $n$ zarın sayılarını toplayın ve toplamı, ortalaması 0 ve yayılımı 1 olacak biçimde ölçekleyin. Toplamın çubuk grafiği ile normal eğri arasındaki en büyük fark bir zar için 0.148, iki zar için 0.033, beş zar için 0.0125, yirmi zar için 0.0032'dir (Bölüm 11). Bu kitap bu sayıların her birini açıklar. Dönüm noktası merkezî limit teoremidir. Kısım 11.5 onu, moment üreten fonksiyonu 0 yakınında sonlu olan değişkenler için ispatlar (@thm:clt-mgf), Kısım 11.6 ise varyansı sonlu olan her dağılım için ifade eder (@thm:clt). @fig:p1-chapter-graph içindeki resim, kitabın dört kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:p1-chapter-graph {fig=p1-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarla, dört kesimde. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bir ok zincirinden çıkan bir ok çizilmemiştir; dolayısıyla Kesim III, Kesim I'i de; Kesim IV, Kesim I ve II'yi de kullanır. Gölgeli olan Kesim I, her okuma yolunun temelidir.
:::

## Neden okumalı

D1 Ayrık Matematik'te olasılık saymaktır: bir olayın şansı, sonuçlarının sayısının bütün sonuçların sayısına bölümüdür. Birçok soru bu çerçeveye uymaz. Bir madenî para ilk turaya kadar atılır ve atış sayısının üst sınırı yoktur. $[0, 1]$ içinde rastgele bir nokta seçilir ve tek başına her noktanın şansı 0'dır. Bu kitap bunların hepsi için bir çerçeve kurar. Bu, Kolmogorov'un 1933 tarihli çerçevesidir: bir sonuçlar kümesi, sayılabilir birleşimler altında kapalı bir olaylar ailesi ve sayılabilir sayıda ayrık olay üzerinde toplanan bir olasılık. Bölüm 1 çerçeveyi kurar, kitabın geri kalanı onun içinde hesap yapar.

Kitap ölçü teorisini kurmaz; bunu N6 Ölçü yapar. Kısım 1.8 olaylar ailesinin neden her zaman bütün alt kümelerin ailesi olamayacağını gösterir: $[0, 1)$ üzerinde, hiçbir adil olasılığın ölçemediği bir küme vardır. Bundan sonra kitap iki tür dağılımla hesap yapar. Kesikli dağılımlar, N1 Analiz'in serileriyle, toplamları kullanır. Yoğunluğu olan dağılımlar, N1'in has olmayan Riemann integralleriyle, integralleri kullanır. Beklenen değerin doğrusallığı, güçlü büyük sayılar yasası ve bir koşullu beklenen değerin varlığı gibi bazı teoremler bütün rastgele değişkenler için doğrudur. Kitap bunların her birini genel olarak ifade eder, özel durumlarda ispatlar ve genel ispatın nerede N6'yı beklediğini söyler. Özel durumlar bu iki tür dağılımdır; güçlü yasa içinse dördüncü momenti olan değişkenlerdir.

Kitap bir makinede de hesap yapar. Her bölümde, Buffon'un iğnesinden bir Markov zincirine kadar, bölümün modellerini simüle eden Go dilinde programlar vardır. Bir simülasyon bir teoremi iş başında gösterir, bir teorem ise bir simülasyona ne kadar güveneceğinizi söyler.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir rastgele deneyi bir olasılık uzayıyla betimlemek ve olayların tümleyenleri, birleşimleri ve limitleri için kuralları aksiyomlardan ispatlamak;
- koşullu olasılıkları toplam olasılık kuralıyla ve Bayes kuralıyla hesaplamak, olayların bağımsız olup olmadığına karar vermek ve Borel ve Cantelli lemmalarını kullanmak;
- bir rastgele değişkenin ve onun bir fonksiyonunun dağılım fonksiyonunu, kütle fonksiyonunu ya da yoğunluğunu bulmak ve bir dağılımdan kantil fonksiyonuyla örnek çekmek;
- beklenen değerleri, varyansları ve momentleri hesaplamak ve kuyrukları Markov, Chebyshev ve Jensen eşitsizlikleriyle sınırlamak;
- binom, geometrik, hipergeometrik ve Poisson dağılımlarını ve düzgün, üstel, normal, gama ve beta dağılımlarını tanımak ve her biriyle hesap yapmak;
- ortak dağılımlarla, marjinallerle, kovaryans ve korelasyonla, bir toplamın dağılımıyla ve iki değişkenli normal dağılımla çalışmak;
- bir koşullu beklenen değeri hesaplamak ve kule kuralını, koşullu varyans formülünü ve Wald özdeşliğini kullanmak;
- bir toplamın dağılımını ve bir dallanan ailenin tükenme olasılığını bulmak için olasılık üreten fonksiyonları ve moment üreten fonksiyonları kullanmak;
- zayıf büyük sayılar yasasını ispatlamak, Chernoff ve Hoeffding sınırlarını kullanmak ve güçlü yasayı ifade edip kullanmak;
- merkezî limit teoremini, moment üreten fonksiyonu olan değişkenler için ispatlamak ve normal yaklaşımı, hatası için bir sınırla birlikte kullanmak;
- bir Markov zincirinin sınıflarını, periyodunu ve durağan dağılımını bulmak ve ulaşma olasılıklarını ve ortalama ulaşma sürelerini hesaplamak;
- bir simülasyon yazmak, yaygın dağılımlardan ters dönüşümle, reddetmeyle ve Box ve Muller yöntemiyle örnek çekmek ve bir Monte Carlo kestiriminin hatasını vermek.

## Bu kitap kimler için

Kitap, N1 Analiz'i ve D1 Ayrık Matematik'i okumuş, üniversitenin birinci yılındaki öğrenciler içindir. Olasılık kullanan ve kuralların arkasındaki ispatları isteyen mühendisler, bilim insanları ve programcılar için de yazılmıştır. S21 Sayma ve Olasılık'ın ilk fikirlerini bilen okurlar burada onlarla, ispatlarıyla birlikte, yeniden karşılaşacaktır. P2 İstatistik, P3 Olasılık Teorisi ve D12 Algoritmalar bu kitaptan başlar; P5 Bilgi Teorisi, C9 Kriptografi ve T20 Aritmetik İstatistik de yazıldıklarında bu kitaptan başlayacaktır.

N1 ve D1 gerekir. D1'den, binom katsayılarıyla sayma ve Bölüm 1'in hatırlattığı, Bölüm 2'nin daha ileri götürdüğü, D1'in Bölüm 15'indeki sonlu olasılık uzayı gerekir. Bölüm 12, D1, Bölüm 9 ve 10'un yürüyüşlerini, derecelerini ve iki parçalı çizgelerini ve D1, Bölüm 6'nın doğrusal indirgeme bağıntılarını kullanır. N1'den, kesikli dağılımların beklenen değerleri için seriler ve mutlak yakınsaklık, yoğunluğu olan dağılımlar için has olmayan integraller gerekir. Üreten fonksiyonlar için kuvvet serileri, limit teoremleri için de Taylor teoremi, Stirling formülü ve $(1 + x/n)^n \to e^x$ limiti gerekir. Bazı bölümler analizin temel teoremini, dışbükey fonksiyonları, ortalama değer teoremini ve düzgün sürekliliği de kullanır. Kitap, N1 ve D1'in de kullandığı F1 İspatlar'ın dilini de kullanır. Bölüm 1 kümeleri, De Morgan kurallarını ve Kısım 1.8'de denklik bağıntılarını kullanır. Bölüm 3 görüntüleri ve ters görüntüleri, Bölüm 12 ise denklik bağıntılarını ve Bézout teoremini kullanır.

Her bölüm, kullandığı bölümlerin ve ifadelerin adını veren bir “Ön koşullar” kısmıyla başlar. Bölüm 7, N2 Çok Değişkenli Analiz'den basit bölgeler üzerinde çift katlı integralleri kullanır ve her seferinde ne kullandığını söyler. Kısım 7.6, düzlemde değişken değiştirmeyi N2, Bölüm 11'den alıp ifade eder ve Kısım 13.5 onu yeniden kullanır. N2'yi okumadıysanız bu formülleri ispatsız kabul edin. Kısım 8.5 ve Kısım 12.2'de, ortogonal izdüşümler ve matrisler üzerine A1 Doğrusal Cebir'e kısa bağlantılar vardır. Sonraki hiçbir bölüm bu bağlantıları gerektirmez. Önce @sec:p1-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten N1, D1 ya da F1 kısmının adını verir; böylece yanlış bir cevap, başlamadan önce neyi okumanız gerektiğini söyler.

Birçok okur bu konuyu başkalarıyla birlikte öğrenir. On iki bölümün alıştırmaları “Konuşalım” adlı bir parçayla biter. Burada bir arkadaşla ya da bir grupla tartışılacak sorular vardır. Yetişkinlerin boyları neden normal dağılıma yakındır da gelirleri değildir? Bir hastalık testi yüzde 95 doğrudur ve bir doktor pozitif bir sonucu yüzde 95 olasılıkla hastalık olarak okur: doktor neyi neyle karıştırdı?

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve at tekmesi verileri ya da bir rastgele yürüyüşün uzun vadeli davranışı gibi, bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım tanımları, tam ispatlarıyla teoremleri ve sayılarla çözümlü örnekleri verir. Kitabın ispatsız ifade ettiği bir teorem bunu söyler ve onu ispatlayan kitabın adını verir. “Dikkat” adlı bir kutu, bir yoğunluğu bir olasılık olarak okumak gibi, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bölüm 1'deki Buffon'un iğnesinden Bölüm 13'teki RANDU üretecine kadar on iki algoritma sözde kodla yazılmıştır. Programlar, kitabın kaynağındaki `examples/P1` klasöründe, `github.com/tamnd/math3-handbook/examples` modülündedir. `buffon`'dan `randu`'ya kadar, her bölüm için bir, Bölüm 13 için iki tane olmak üzere on dört paket vardır. Her paketin, simülasyonlarını kesin değerlere ya da teoremlerin sınırlarına karşı kontrol eden testleri vardır. Simülasyonlar sabit bir tohum kullanır, bu yüzden bir çalıştırma her seferinde aynı sayıları yazdırır. Programlar yalnızca Go'nun standart kütüphanesini kullanır.
6. “Lean'de” adlı kutular. Kitabın birçok teoremi, bir ispatın her adımını kontrol eden bir bilgisayar programı olan Lean'de de ispatlanmıştır ve kısımların çoğunda böyle bir kutu vardır. Lean'in kütüphanesi olasılığı ölçü teorisinin diliyle ifade eder, bu yüzden teoremleri bütün rastgele değişkenler için doğrudur. Kutu, teoremin Lean'deki adını ve ifadesini verir. Bu kutuları atlayabilirsiniz. F1, Kısım 1.6'dan başlayarak bunları okumayı öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
8. Notlar: fikirlerin tarihi ve başka kitaplar.
9. Bölümün sembollerinin ve her birinin tanımlandığı kısmın bir tablosuyla birlikte bir özet.
10. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; sekreter problemi gibi, çoğu klasik makalelerden alınmıştır. (Hesaplama) ile işaretli alıştırmalar, bir simülasyon yazmanızı ya da çalıştırmanızı ve onu teoriyle karşılaştırmanızı ister. (Lean) ile işaretli alıştırmalar, Lean'in kütüphanesindeki bir teoremden kısa bir ispatı Lean'de tamamlamanızı ister.

## Nasıl okunmalı

İspatlamadan önce simüle edin. Buffon'un iğnesinde bir kesişme şansının $\frac{2\ell}{\pi d}$ olduğunun ispatını okumadan önce, tahta döşeli bir zemine yüz kez iğne bırakın ya da `buffon` programını çalıştırın. Bölüm 11'i okumadan önce on zarın sayılarını bin kez toplayın ve toplamların çubuk grafiğini çizin. Bir simülasyon neyin doğru olduğunu sezdirir, ama birkaç yüz çalıştırma 0.37'yi 0.38'den ayırt edemez. Bölüm 10 ve 11'in teoremleri kaç çalıştırma gerektiğini söyler.

Örnek uzayı yazın. Olasılıktaki hataların çoğu, yazılmamış bir modelden gelir. Bir koşullu olasılığı hesaplamadan önce sonuçları ve olasılıklarını yazın ya da bir ağaç çizin. Kısım 2.6'nın bilmeceleri, model yazılana kadar çoğu kişiyi şaşırtır. Sürekli bir model için neyin, hangi küme üzerinde düzgün olduğunu söyleyin. Kısım 7.6'daki Bertrand paradoksu bir soruya üç cevap verir, çünkü üç model gizler.

Küçük durumu elle yapın. $n$ bağımsız deneme hakkındaki bir teorem, önce iki deneme hakkındaki bir teoremdir. Zayıf yasanın ispatını okumadan önce, dört atıştaki tura sayısının ortalamasını ve varyansını hesaplayın.

Her teoremi, geçersiz kaldığı bir dağılımla test edin. Büyük sayılar yasası bir ortalama gerektirir, bir Cauchy değişkeninin ise ortalaması yoktur. Merkezî limit teoremi sonlu bir varyans gerektirir. Markov zincirlerinin yakınsama teoremi periyodik olmayan bir zincir gerektirir, dört durumlu bir döngü üzerindeki bir yürüyüşün ise periyodu 2'dir. Her varsayım, onsuz teoremi bozan bir dağılım bulunduğu için oradadır.

## Gösterim

Bir olasılık uzayı $(\Omega, \mathcal{F}, \mathbb{P})$'dir: bir sonuçlar kümesi, olayların bir σ-cebiri ve bir olasılık. $A^c$ bir $A$ olayının tümleyeni, $\mathbf{1}_A$ göstergesi, $\mathbb{P}(A \mid B)$ ise $B$ verildiğinde $A$'nın olasılığıdır. Bir $X$ rastgele değişkeni için $F_X(x) = \mathbb{P}(X \le x)$ dağılım fonksiyonu, $F_X^{-1}$ kantil fonksiyonudur. $p_X(x) = \mathbb{P}(X = x)$, $X$ kesikli olduğunda kütle fonksiyonu, $f_X$ ise varsa yoğunluğudur. $\mathbb{E}[X]$ beklenen değer, $\operatorname{Var}(X)$ varyans, $\operatorname{Cov}(X, Y)$ kovaryans, $\rho(X, Y)$ korelasyondur. $\mathbb{E}[X \mid Y]$, $Y$ verildiğinde $X$'in koşullu beklenen değeridir ve bir rastgele değişkendir.

$X \sim \operatorname{Bin}(n, p)$, $X$'in binom dağılımlı olduğunu söyler. Öteki dağılımlar $\operatorname{Ber}(p)$, $\{1, 2, \ldots\}$ üzerinde $\operatorname{Geom}(p)$, $\operatorname{NegBin}(r, p)$, $\operatorname{Hyp}(N, K, n)$ ve $\operatorname{Poisson}(\lambda)$ ile $\operatorname{Unif}(a, b)$, hızı $\lambda$ olan $\operatorname{Exp}(\lambda)$, $\mathcal{N}(\mu, \sigma^2)$, $\operatorname{Gamma}(\alpha, \lambda)$, $\operatorname{Beta}(a, b)$ ve $\operatorname{Cauchy}$'dir. $\varphi$ ve $\Phi$, $\mathcal{N}(0, 1)$'in yoğunluğu ve dağılım fonksiyonudur. $G_X(s) = \mathbb{E}[s^X]$ olasılık üreten fonksiyon, $M_X(t) = \mathbb{E}[e^{tX}]$ moment üreten fonksiyondur. Bir $X_1, X_2, \ldots$ dizisi için $S_n = X_1 + \cdots + X_n$ ve $\overline{X}_n = S_n / n$ olur; “i.i.d.” ise bağımsız ve aynı dağılımlı demektir. $X_n \xrightarrow{\text{a.s.}} X$, $X_n \xrightarrow{\mathbb{P}} X$ ve $X_n \xrightarrow{d} X$ hemen hemen kesin yakınsama, olasılıkta yakınsama ve dağılımda yakınsamadır.

Bir Markov zinciri için $P(i, j)$, $i$'den $j$'ye bir adımın olasılığı, $P^n(i, j)$ ise $n$ adımın olasılığıdır; $\pi$, $\pi P = \pi$ olan bir durağan dağılımdır. $\mathbb{P}_i$ ve $\mathbb{E}_i$, $i$'den başlatılan zincir için olasılık ve beklenen değerdir. $H_A$ bir $A$ kümesine ulaşma zamanı, $T_i$ $i$'ye dönüş zamanı, $d(i)$ ise $i$'nin periyodudur. “N1, Kısım 12.6” gibi bir gönderme N1'in bir kısmını gösterir.

## Dört kesim

Kesim I, Bölüm 1 ile 4 arası, olasılık uzaylarını ve rastgele değişkenleri verir. Bölüm 1 aksiyomları ifade eder, olasılığın sürekliliğini ispatlar ve bir aralık üzerindeki düzgün olasılığı, Buffon'un iğnesi ve Vitali kümesiyle birlikte tanımlar. Bölüm 2 koşullu olasılığı, Bayes kuralını, bağımsızlığı ve Borel ve Cantelli lemmalarını işler. Bölüm 3 rastgele değişkenleri, dağılımlarını, dağılım fonksiyonlarını, kütle fonksiyonlarını ve yoğunluklarını ve kantil fonksiyonunu tanımlar. Bölüm 4 beklenen değeri önce kesikli dağılımlar ve yoğunluğu olan dağılımlar için, sonra genel olarak tanımlar. Doğrusallığı ve Markov, Chebyshev ve Jensen eşitsizliklerini ispatlar.

Kesim II, Bölüm 5 ile 9 arası, dağılımları verir. Bölüm 5 klasik kesikli dağılımları, nadir olayların yasası olarak Poisson dağılımıyla birlikte işler. Bölüm 6 düzgün, üstel, normal, gama ve beta dağılımlarını, normal dağılımdan türeyen dağılımları ve bunlardan nasıl örnek çekileceğini işler. Bölüm 7 ortak dağılımları, toplamları, kovaryansı, Bertrand paradoksunu ve iki değişkenli normal dağılımı işler. Bölüm 8 koşullu dağılımları ve koşullu beklenen değeri; kule kuralı, en iyi kestirici ve Wald özdeşliğiyle birlikte işler. Bölüm 9 olasılık üreten fonksiyonları ve moment üreten fonksiyonları, bir dallanan ailenin tükenmesini ve bir moment üreten fonksiyonun dağılımı belirlediği teoremini işler.

Kesim III, Bölüm 10 ve 11, limit teoremlerini verir. Bölüm 10 üç tür yakınsama tanımlar. Zayıf büyük sayılar yasasını ve Chernoff ve Hoeffding sınırlarını ispatlar, güçlü yasayı da dördüncü momenti olan değişkenler için ispatlar. Monte Carlo integraliyle ve Bernstein'ın Weierstrass teoremi için yazı turayla verdiği ispatla biter. Bölüm 11 de Moivre ve Laplace teoremini ispatlar. Dönüm noktası olan merkezî limit teoremini, moment üreten fonksiyonu olan değişkenler için, P3'ün ispatladığı bir süreklilik teoreminden ispatlar. Teoremi varyansı sonlu olan her dağılım için ifade eder. Teoremi anketlere ve güven aralıklarına uygular ve hatayı, ispatsız ifade ettiği Berry ve Esseen teoremiyle sınırlar.

Kesim IV, Bölüm 12 ve 13, süreçleri ve simülasyonu verir. Bölüm 12 Markov zincirlerini işler: sınıflar ve periyotlar, ulaşma zamanları, kalıcılık ve rastgele yürüyüşler üzerine Pólya teoremi, durağan dağılımlar, yakınsama ve PageRank. Bölüm 13 simülasyonlar kurar: rastgele sayı üreteçleri, ters dönüşümle ve reddetmeyle örnek çekme, Monte Carlo hataları, Metropolis algoritması ve RANDU gibi kötü bir üreteci yakalayan testler.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki bir kitaba ya da bir hedefe götürür.

- Her okur için çekirdek: Kesim I, Bölüm 1 ile 4 arası. Vitali kümesi üzerine Kısım 1.8 sonraya bırakılabilir ve sonraki hiçbir kısım onu gerektirmez.
- Dönüm noktasına giden en kısa yol: Bölüm 1 ile 7 arası, Kısım 9.1, 9.2, 9.4 ve 9.5, Kısım 10.1 ve 10.2, sonra Kısım 11.1 ile 11.5 arası. Kısım 10.3 ile 10.5 arası, 11.6 ve 11.7 eklendiğinde bu aynı zamanda bir dönemlik bir derstir.
- D12 Algoritmalar'a giden yol: Bölüm 1 ile 5 arası. D12, Bölüm 4'ün beklenen değerini ve doğrusallığını rastgele algoritmaların çalışma süresi için kullanır, testi de Kısım 5.2'nin geometrik dağılımını sorar.
- P2 İstatistik'e giden yol: Bölüm 1 ile 11 arası, sonra Kısım 13.7 dışında Bölüm 13. P2, Bölüm 12 dışındaki her bölümden kısımlara gönderme yapar ve Markov zincirlerini kullanmaz.
- Erkenden Markov zincirleri: Bölüm 1 ile 5 arası, sonra Kısım 12.1 ile 12.7 arası. Kısım 12.8, Kısım 10.4'ün güçlü yasasını kullanır.
- P3 Olasılık Teorisi'ne giden yol: kitabın tamamı. P3 dört kesimin hepsinden kısımlara gönderme yapar ve bu kitabın genel olarak ifade edip özel durumlarda ispatladığı teoremleri tam olarak ispatlar.

Bölüm 9, bir istisnayla, Bölüm 8'den önce gelebilir. Kısım 9.2 ve 9.3, terim sayısı rastgele olan bir toplamın ortalaması için Kısım 8.7'deki Wald özdeşliğini kullanır. Bölüm 9'u önce okursanız özdeşliği ispatsız kabul edin ve ispatını Bölüm 8'e geldiğinizde kontrol edin.
