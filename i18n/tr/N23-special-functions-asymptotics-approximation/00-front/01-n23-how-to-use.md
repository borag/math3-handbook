---
title: "Bu kitap nasıl kullanılır"
source: content/N23-special-functions-asymptotics-approximation/00-front/01-n23-how-to-use.md
source_hash: "97db21a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1, \frac14, \frac19, \frac1{16}, \ldots$ sayılarını, on tanesi olana kadar toplayın. Toplam 1.5497677'dir. Sonsuz serinin toplamı $\frac{\pi^2}{6} = 1.6449341$'dir, dolayısıyla on terim neredeyse 0.1'lik bir hata bırakır. Daha iyisini yapmanın ucuz bir yolu vardır. On terimin toplamına $\frac1{10} - \frac1{200} + \frac1{6000}$ ekleyin. Hata artık $3.3 \cdot 10^{-7}$'dir. Düzeltmeler olmadan bu büyüklükte bir hata için yaklaşık üç milyon terime ihtiyacınız vardır. Euler ve Maclaurin bu üç düzeltmenin nereden geldiğini ve sonrakilerin nasıl bulunacağını biliyordu.

Sonraki düzeltmelerde bir sürpriz vardır. Düzeltmeler bir süre küçülür, sonra sınırsız büyür, dolayısıyla onların serisi ıraksar. Doğru yerde durursanız bu seri yine de iyi bir araçtır. $S(x) = \int_0^\infty \frac{e^{-t}}{1 + xt} \, dt$ integrali bunu kısa bir örnekte gösterir. Serisi $1 - x + 2x^2 - 6x^3 + \cdots$'tür ve her $x > 0$ için ıraksar. $x = 0.1$'de dokuz terim integrali $1.9 \cdot 10^{-4}$ hatayla verir. On beş terim daha kötüdür ve otuz terim 0.9156 yerine $-65$ verir. Kitap, böyle bir serinin hangi anlamda bir fonksiyona ait olduğunu ve nerede durulacağını söyler.

Bir toplam, bilmek istediğiniz şeyi gizleyebilir de. Bir milyona kadar 78 498 asal vardır ve $\frac{x}{\ln x}$ orada 72 382 verir. Oran 1.084'tür ve $x$ büyüdükçe yavaşça 1'e iner. Bu, asal sayı teoremidir. Asallar üzerinden alınan bazı ağırlıklı ortalamaları hesaplamak kolaydır. Zor olan, ortalamadan asallara geri dönen yoldur. Norbert Wiener, 1932 tarihli makalesinde böyle bir geri dönüş yolunun koşulunu buldu. Ortalamanın ağırlığının bir Fourier dönüşümü vardır ve bu dönüşümün gerçek doğru üzerinde hiçbir sıfırı olmamalıdır.

Wiener teoremi ve ondan çıkan asal sayı teoremi kitabın kilometre taşıdır. İkisinin de tam ispatı Bölüm 4'tedir. Onların çevresinde, bu tür soruları cevaplayan fonksiyonlar durur: gama fonksiyonu, hipergeometrik fonksiyonlar, ortogonal polinomlar ve Bessel fonksiyonları. İki bölüm dönüşümler üzerinedir, son iki bölüm ise polinomlarla yaklaşım üzerinedir. @fig:n23-chapter-graph yolu gösterir.

::: figure fig:n23-chapter-graph {fig=n23-front-chapter-graph width=0.95}
Bu kitabın on üç bölümü, kısa başlıklarıyla, beş kesim için çizilen çerçevelerin içinde. Boyalı Bölüm 4 kilometre taşını içerir. Oku yoktur, çünkü başka hiçbir bölümü kullanmaz. Bir bölümden başka bir bölüme giden ok, ikinci bölümün birinciyi kullandığını söyler. Bir bölüm, kendisine oklardan oluşan bir yolla ulaşılan bölümleri de kullanabilir. Yalnızca, oklardan oluşan başka hiçbir yolun vermediği oklar çizilmiştir. Çoğu zaman önceki bölümün yalnızca birkaç kısmı gerekir. Örneğin Bölüm 9'a, Bölüm 1'in yalnızca iki kısmı gerekir.
:::

## Neden okumalı

Birçok problem, hiçbir temel fonksiyonun çözmediği bir integralle, bir toplamla ya da bir diferansiyel denklemle biter. Cevabın çoğu zaman zaten bir adı vardır. Adla birlikte küçük değerler için bir seri, büyük değerler için bir formül, bir sıfırlar listesi ve bir hesaplama yolu gelir. O zaman zor bir soru kısa bir soruya dönüşür. Yuvarlak bir davulun tonlarını Bessel fonksiyonlarının sıfırları verir. Bir sarkacın periyodu, en büyük açısının bir hipergeometrik fonksiyonunun bir katıdır. $[-1, 1]$ üzerindeki bir sayısal integral yalnızca on nokta kullanabiliyorsa, en iyi noktalar bir Legendre polinomunun sıfırlarıdır.

Yöntemler fonksiyonların listesinden de önemlidir. İçindeki bir parametre büyükse bir integral ne kadar büyüktür? Derecesi 20 olan bir polinom verilen bir fonksiyona ne kadar yaklaşabilir? Ortalamalarının bir limiti varsa bir toplamın da limiti var mıdır? Kitap bu soruların cevaplarını ispatlarıyla ve bir programda kullanabileceğiniz hata sınırlarıyla verir.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- gama fonksiyonu için bir özdeşliği, fonksiyonel denkleminden ve büyüme ya da dışbükeylik hakkında tek bir özellikten ispatlamak;
- bir toplamı bir integralle karşılaştırmak ve hatanın işaretiyle birlikte bir hata sınırı vermek;
- bir toplanabilme yönteminin ne zaman düzenli olduğunu söylemek ve Abel, Borel ya da Euler yönteminin ıraksak bir seriye verdiği değeri hesaplamak;
- Wiener Tauber teoremini ispatlamak ve ondan asal sayı teoremini çıkarmak;
- bir asimptotik açılım yazmak, ne anlama geldiğini söylemek ve en iyi teriminde durmak;
- büyük parametreli bir integralin büyüklüğünü Laplace, durağan faz ve en dik iniş yöntemleriyle bulmak;
- bir hipergeometrik fonksiyonu dönüştürmek ve 1'in yakınındaki ve sonsuzun yakınındaki davranışını bulmak;
- bir ölçünün ortogonal polinomlarının indirgeme bağıntısını, sıfırlarını ve Gauss kuralını bulmak;
- Bessel fonksiyonlarını ve sıfırlarını küçük ve büyük argümanlar için hesaplamak;
- bir Laplace, Mellin ya da Hankel dönüşümünü ters çevirmek ve bir fonksiyonun büyümesini dönüşümünün kutuplarından okumak;
- bir polinomun bir fonksiyona en iyi yaklaşım olup olmadığına karar vermek ve en iyisini hesaplamak;
- verilen pürüzsüzlükte bir fonksiyon için en iyi yaklaşımın ne kadar hızlı yakınsadığını söylemek ve hızdan pürüzsüzlüğe geri dönmek.

## Bu kitap kimin için

Kitap, yüksek lisansın ilk yılında olan ve N4 Adi Diferansiyel Denklemler ile N8 Fourier Analizi kitaplarını bitirmiş öğrenciler içindir. Kendi kendine öğrenen yetişkinler için de yazılmıştır. Daha sonraki iki cilt onu doğrudan kullanır. N25, karmaşık bölgede diferansiyel ve fark denklemleri üzerinedir; N39, rasyonel fonksiyonlarla yaklaşım üzerinedir.

Fonksiyonel analizden, Hilbert uzayları hakkında birkaç olgudan fazlasına ihtiyacınız yoktur; sayı teorisine ise hiç ihtiyacınız yoktur. Bölüm 4'ün asallar hakkında kullandığı olgular orada ya da N5'te ispatlanır. Önceki kitapların şu parçalarına ihtiyacınız vardır.

- N4'ten: Laplace dönüşümü üzerine Kısım 2.7 ve doğrusal sistemler ile Wronskiyen üzerine Kısım 5.1-5.3. Sonra Legendre, Hermite, Airy ve Bessel fonksiyonlarıyla birlikte seri çözümleri üzerine Kısım 6.2-6.7 ve çözümlerin sıfırları üzerine Kısım 8.3.
- N5'ten: logaritmalar ve kuvvetler üzerine Kısım 2.6 ve 2.7, Cauchy teoremi üzerine Kısım 3.7 ve Cauchy integral formülü üzerine Bölüm 4. Sonra Laurent serileri üzerine Kısım 5.1-5.3 ve rezidüler üzerine Bölüm 6. Ayrıca holomorf fonksiyonların sıfırları üzerine Kısım 7.2-7.5, Hadamard teoremi üzerine Kısım 11.7 ve gama fonksiyonu ile zeta fonksiyonu üzerine Kısım 12.4-12.8.
- N6'dan: Lebesgue ve Stieltjes ölçüleri üzerine Kısım 3.6, baskın yakınsaklık üzerine Bölüm 6 ve Tonelli ile Fubini teoremleri üzerine Bölüm 7. Sonra $L^p$ uzayları üzerine Kısım 8.2-8.6 ve mutlak sürekli fonksiyonlar üzerine Kısım 10.6.
- N8'den: mutlak yakınsak Fourier serileri üzerine Kısım 1.7, bir Fourier serisinin ortalamaları üzerine Kısım 2.4-2.6 ve Bernoulli polinomları üzerine Kısım 3.7. Sonra Fourier dönüşümü üzerine Bölüm 5 ve Poisson toplaması üzerine Kısım 7.3 ve 7.4.
- N3'ten: kompakt uzaylar üzerindeki sürekli fonksiyonlar üzerine Kısım 5.4 ve 5.5, sınırlı değişimli fonksiyonlar üzerine Bölüm 12 ve polinomlarla yaklaşım üzerine Kısım 14.6 ve 14.7.
- N7'den: ortonormal tabanlar üzerine Kısım 2.5 ve Banach-Steinhaus teoremi üzerine Kısım 5.2.
- N1'den: has olmayan integraller ve gama fonksiyonu üzerine Kısım 12.4-12.7, Bernstein polinomları üzerine Kısım 14.7 ve Abel teoremi üzerine Kısım 15.6.

Bu kitabın kapanışında N2, A1, A2, G1, F1, F3 ve okul ciltleri de vardır. Önce @sec:n23-are-you-ready testini çözün. Yaklaşık 60 dakika sürer. Her cevap o beceriyi öğreten kısmın adını verir, böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir şekil ve bölümün sayılarla verilen bir örnek üzerinde cevapladığı bir soru.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bu kitabın ve önceki kitapların, bölümde kullanılan bölümleri.
4. Kısımlar. Bunlarda tanımlar, tam ispatlarıyla teoremler ve sayılarla çözülmüş örnekler vardır. Uzun bir ispat, sözle anlatılan planıyla başlar. “Dikkat” adlı bir kutu, kolayca yapılan bir hatayı belirtir.
5. Algoritmalar. Her bölümde Go dilinde programlar vardır. Hata sınırıyla birlikte zeta fonksiyonu, bir matristen elde edilen bir Gauss kuralı, Bessel fonksiyonları için Miller'ın indirgeme bağıntısı ve en iyi polinom için değişim yöntemi bunlara örnektir. Programlar kitabın kaynağındaki `examples/N23` klasöründedir ve metindeki sayıları kontrol eden testleri vardır.
6. Lean. Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Kütüphanesi Mathlib'de Bohr-Mollerup teoremi, Mellin dönüşümünün ters çevrilmesi ve Wiener-Ikehara teoremi vardır. Onda $L^1(\mathbb{R})$ için Wiener teoremini, Watson lemmasını, Hankel dönüşümünü ve Jackson teoremini bulamadık. Demek ki bu kitabın birçok teoremi hâlâ Mathlib'de bir ispat bekliyor. Her bölümde bir Lean alıştırması vardır. F1, Kısım 1.6'dan başlayarak Lean'in nasıl okunacağını öğretir.
7. Her kısmın sonunda “Kendinizi sınayın”: cevapları bölümün sonunda olan kısa sorular.
8. Notlar: fikirlerin tarihi, daha sonraki matematikte nereye vardıkları ve başka kitaplar.
9. Bir özet.
10. Dört basamaklı bir merdiven üzerinde alıştırmalar. Tek yıldız (★), bir kısmın doğrudan kullanımıdır. İki yıldız (★★), bir yöntem seçimi ya da iki kısmı birlikte gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bunların bazılarında ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir ve bunların çoğu özgün makalelerden alınmıştır. Her alıştırmanın, bölümünün sonunda bir çözümü ya da bir ipucu vardır.

Bazı teoremler ispatsız ifade edilir, çünkü ispatları uzundur ya da bu kitapta olmayan araçlar gerektirir. Bunlardan ikisi, evrişimler üzerine Titchmarsh teoremi ve Bessel fonksiyonları için Graf toplama teoremidir. Metin her seferinde ispat vermediğini söyler ve bir kaynağın adını verir. Tam ispatı verilen hiçbir sonuç böyle bir teoreme dayanmaz.

Metin bir şeyin bilinmediğini söylediğinde bir tarih verir. Hiçbir hakemin okumadığı bir ön baskı tarihiyle birlikte anılır ve kitabın hiçbir ispatı onu kullanmaz.

Her bölümün son kısmının başlığında “Bağlantı” sözcüğü vardır. Bu kısım, bölümün başka bir ciltle nerede buluştuğunu gösterir. Sonraki hiçbir kısım onu kullanmaz.

## Nasıl okumalı

Bu kitabın teoremlerinin çoğu, bir değişken bir limite giderken iki şeyi karşılaştırır. Bir ispatı okumadan önce üç soru sorun.

1. Hangi değişken hareket eder, hangileri sabittir? Büyük $x$ ve sabit $\nu$ için bir formül, $\nu$ da $x$ ile birlikte büyürse yanlış olabilir. “Düzgün” sözcüğü, hangi değerler için tek bir sabitin yettiğini söyler.
2. Ana kısım nereden gelir? Bir integral için bu, çoğu zaman tek bir noktanın küçük bir komşuluğudur: bir uç, bir maksimum ya da bir eyer noktası. Bir dönüşüm için bu bir kutuptur. Önce noktayı bulun; cevabın ilk terimi ondan çıkar.
3. Hata sınırı neyi kullanır? Sayılarla verilen bir sınır bir programa girebilir. Bilinmeyen bir sabitle verilen bir sınır yalnızca hızı verir.

Bazı nesneler birçok bölümde yeniden karşınıza çıkar. Her yeni tanımı onların üzerinde deneyin.

- Gama fonksiyonu. O bir integraldir, bir çarpımdır, $f(x + 1) = x f(x)$ denkleminin bir çözümüdür, birçok açılımda bir çarpandır ve $e^{-x}$'in Mellin dönüşümüdür.
- $1 - 2 + 3 - 4 + \cdots$ serisi. Bu seri ıraksar ve Abel yöntemi ona $\frac14$ toplamını verir.
- İlk sayfadaki $S(x)$ integrali, ıraksak serisiyle birlikte. Asimptotik açılımlar hakkındaki her ifadeyi önce onun üzerinde deneyin.
- $J_0$ Bessel fonksiyonu. Yuvarlak bir davulun en alçak tonundaki biçimini verir. 0'ın yakınında iyi olan bir kuvvet serisi ve uzakta iyi olan bir açılımı vardır.
- $[-1, 1]$ üzerinde $e^x$ ve $\lvert x \rvert$ fonksiyonları. Birincisine polinomlarla yaklaşmak kolaydır; ikincisine kolay değildir, çünkü onun bir köşesi vardır.

## Gösterim

Pozitif bir sayının doğal logaritması $\ln x$ ile gösterilir. $(-\infty, 0]$ dışındaki bir karmaşık $z$ için esas logaritma $\operatorname{Log} z$'dir ve bir kuvvet $z^s = e^{s \operatorname{Log} z}$'dir. $\operatorname{Log} \Gamma$ fonksiyonu, $\Gamma$'nın bu küme üzerindeki, $z > 0$ için gerçek olan sürekli logaritmasıdır. $\Gamma(z)$ sayısının esas logaritması her zaman bu değildir. $a (a + 1) \cdots (a + n - 1)$ çarpımı $(a)_n$ ile gösterilir ve $B_1$ Bernoulli sayısı $-\frac12$'dir.

Fourier dönüşümü, N8'deki gibi, $\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} \, dx$'tir. $f$'nin Laplace dönüşümü $\mathcal{L} f(s) = \int_0^\infty e^{-st} f(t) \, dt$, Mellin dönüşümü ise $f^*(s) = \int_0^\infty f(x) x^{s-1} \, dx$'tir. $\langle f, g \rangle = \int \overline{f} g \, d\mu$ iç çarpımı, N7 ve N8'deki gibi, $f$'ye göre eşlenik doğrusaldır. N4 ise ikinci yerin eşleniğini alır. Metin “has olmayan” demedikçe bütün integraller Lebesgue integralidir.

$\sim$ işaretinin iki kullanımı vardır. İki fonksiyon arasında $f \sim g$, $\frac{f}{g}$'nin 1'e yakınsadığını söyler. Sağ tarafta bir seri olduğunda $f \sim \sum a_n \varphi_n$, serinin $f$'nin bir asimptotik açılımı olduğunu söyler. O zaman $N$ terimden sonraki hata her $N$ için $O(\varphi_N)$'dir ve serinin kendisi ıraksayabilir.

$\psi$ harfi, $\frac{\Gamma'}{\Gamma}$ digama fonksiyonudur. Bölüm 4'te ise asal kuvvetleri üzerinden alınan Chebyshev toplamıdır ve metin bunu söyler. $P_n$, $P_n(1) = 1$ olan Legendre polinomudur; $p_n$ ise verilen bir ölçünün derecesi $n$ olan ortonormal polinomudur. Derecesi en çok $n$ olan bir polinomun, $f$'ye bir yaklaşım olarak yapacağı en küçük hata $E_n(f)$'dir. “N5, Kısım 12.4” gibi bir gönderme N5'in bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-4, toplamlar ve limitler üzerinedir. Bölüm 1, $f(x + 1) = x f(x)$ olan bütün fonksiyonlar arasından gama fonksiyonunu seçen özellikleri bulur. Bölüm 2 bir toplamı bir integralle karşılaştırır ve düzlemdeki Stirling formülünü bir hata sınırıyla birlikte çıkarır. Bölüm 3 birçok ıraksak seriye bir değer verir ve iki yöntemin ne zaman aynı değeri vermesi gerektiğini sorar. Bölüm 4, Wiener teoremi ve asal sayı teoremiyle, ortalamadan nesnenin kendisine geri döner.

Kesim II, Bölüm 5 ve 6, asimptotik üzerinedir. Bölüm 5 bir asimptotik açılımın ne olduğunu söyler ve 0'ın yakınındaki bir seriyi sonsuzun yakınındaki bir açılıma çeviren Watson lemmasını ispatlar. Bölüm 6 büyük parametreli integralleri ele alır. İntegral yolunu bir eyer noktasından geçirir ve Airy fonksiyonlarının 0'ın iki yanındaki davranışını bulur.

Kesim III, Bölüm 7-9, özel fonksiyonlar üzerinedir. Bölüm 7'de hipergeometrik fonksiyonlar vardır; bu, logaritmayı, arksinüsü ve eliptik integralleri içeren üç parametreli bir ailedir. Bölüm 8 bir ölçüden başlar ve onun ortogonal polinomlarını, bunların sıfırlarını ve sayısal integraller için en iyi kuralları kurar. Bölüm 9 Bessel fonksiyonları üzerinedir: integralleri, büyüklükleri, sıfırları ve bir disk üzerindeki dalgalar.

Kesim IV, Bölüm 10 ve 11, dönüşümler üzerinedir. Bölüm 10, N4'ün ispatsız kullandığı bir olguyu, Laplace dönüşümünün fonksiyonu belirlediğini ispatlar ve dönüşümü düzlemde bir integralle ve gerçek doğru üzerinde türevlerle ters çevirir. Bölüm 11, bir Mellin dönüşümünün kutuplarının bir fonksiyonun 0'ın yakınındaki davranışını nasıl verdiğini gösterir. Hankel dönüşümüyle biter.

Kesim V, Bölüm 12 ve 13, yaklaşım üzerinedir. Bölüm 12, bir fonksiyonun bir polinomla ya da daha genel bir uzayın bir fonksiyonuyla en iyi yaklaşımını sorar. En iyisinin biricik olduğunu ispatlar ve nasıl hesaplanacağını gösterir. Bölüm 13'te derece büyür. Jackson ve Bernstein teoremleri, en iyi yaklaşımın hızı ile fonksiyonun pürüzsüzlüğünün birbirini belirlediğini söyler.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır. Her yol, kısımlarının tanımlarının ve ispatlarının kullandığı her kısmı içerir ve @fig:n23-chapter-graph için yazılan program bunu kısım kısım kontrol eder. Bazı kısımlar yolun dışındaki bir sonucu da ifade eder ya da karşılaştırmak için böyle bir sonucun adını anar. Orada ifadenin kendisi yeterlidir. Her bölümün ilk kısmı onun açılış sorusudur ve kısadır, bu yüzden onu da okuyun.

- Kilometre taşı: Kısım 4.2, 4.4, 4.5 ve 4.7.
- Asal sayılar, teoremin iki ispatıyla: Kısım 4.2, 4.4, 4.5 ve 4.7-4.9.
- Iraksak seriler: Kısım 1.3, 2.2, 2.3, 3.2-3.9, 5.1, 5.2 ve 5.8.
- Büyük parametreli integraller: Kısım 1.3, 1.7, 5.1-5.6, 5.8 ve 6.2-6.6.
- Özel fonksiyonlar: Kısım 1.2-1.4, 1.7, 2.2, 2.3, 2.5, 5.2, 5.3, 5.5, 5.6, 6.2, 6.3 ve 6.5. Sonra Bölüm 7, 8 ve 9'u okuyun.
- Dönüşümler: Kısım 1.2-1.4, 1.7, 1.8, 2.2-2.5, 2.7, 5.2, 5.5, 5.6, 7.2, 8.2, 8.6 ve 8.7. Sonra Kısım 9.2, 9.3, 10.1-10.5, 10.8, 10.9 ve 11.1-11.8'i okuyun.
- Yaklaşım: Bölüm 12 ve 13.
- N25 Karmaşık Bölgede Diferansiyel ve Fark Denklemleri cildine giden yol: Kısım 1.2-1.4, 1.7, 2.2, 2.3, 2.5 ve 5.1-5.8. Sonra Kısım 6.2, 6.5, 6.6, 7.2-7.5, 7.7 ve 9.2-9.4 gelir.
- N39 Rasyonel Yaklaşım cildine giden yol: Bölüm 12 ile Kısım 13.2-13.7 ve 13.9.
- Bir dönemlik bir ders: Kısım 1.2-1.4, 1.7, 2.2-2.5, 3.2, 3.4, 4.2, 4.4, 4.5 ve 4.7. Sonra Kısım 5.2, 5.3, 5.5, 5.6, 6.2, 6.5, 6.6, 7.2, 8.2-8.4 ve 8.7'yi okuyun. Kısım 9.2-9.5, 12.2-12.5, 13.2, 13.3, 13.5 ve 13.6 ile bitirin.
