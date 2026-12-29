---
title: Aritmetiksel kavrama
source: content/F13-proof-theory/10-second-order-arithmetic/04-soar-aca.md
source_hash: "70dfa98d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ kümesi, bir niceleyicili bir formülle tanımlanır: Bir çalışma $t$ adımdan sonra bitmiştir. $\mathsf{RCA}_0$ bu kümeyi vermez. Kavramada böyle formüllere izin verirsek ne elde ederiz? Artan diziler hakkındaki teoremin gerektirdiği de bu mudur?

## Teori

::: definition def:soar-aca (ACA₀ teorisi) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
**Aritmetiksel kavrama** (arithmetical comprehension) şu şemadır:
$$ \exists X \, \forall n \, \bigl( n \in X \leftrightarrow A(n) \bigr) $$
Burada $A(n)$, $X$'in serbest olmadığı bütün aritmetik formülleri, yani kümeler üzerinde niceleyicisi olmayan formülleri dolaşır. Sayılar ve kümeler için parametrelere izin verilir. $\mathsf{ACA}_0$, bu şemayla birlikte $\mathsf{RCA}_0$'dır.
:::

$\mathsf{ACA}_0$'da her $A(n)$ aritmetik formülü için tümevarımımız vardır: $A(n)$'yi sağlayan bütün $n$'lerin $X$ kümesini oluşturun ve $n \in X$ formülü için tümevarım kullanın. Demek ki Bölüm 8'in $\mathsf{I}\Sigma_n$ teorileri için söylediği her şey, örneğin koleksiyon (@thm:frag-collection), yine küme parametreleriyle, burada geçerlidir.

$\mathsf{ACA}_0$'ın bir $\mathcal{S}$ ω-modeli, her $X$ elemanının $X'$ [[turing-jump|Turing sıçramasını]] içeren bir Turing idealidir, çünkü Turing sıçraması $X$ parametreli bir $\Sigma^0_1$ formülüyle tanımlanır. Özellikle $\emptyset'$ ve $K$ kümelerini içerir. Hesaplanabilir kümeler böyle bir model değildir.

::: example ex:soar-range-of-f (Bir fonksiyonun görüntü kümesi)
$f$ bir fonksiyon olsun. *Görüntü kümesi* $\{ n : \exists j \; f(j) = n \}$ kümesidir. Formül $\Sigma^0_1$'dir, dolayısıyla $\mathsf{ACA}_0$ görüntü kümesini verir. $\mathsf{RCA}_0$'da aynı küme için bir $\Pi^0_1$ formülüne ihtiyacımız olurdu ve böyle bir formülün var olması için hiçbir neden yoktur. $n$'yi $f(0), f(1), f(2), \dots$ arasında arıyorsak ve henüz bulmadıysak, daha gelip gelmeyeceğini bilmeyiz.

@ex:soar-eight-programs içindeki programlar bu sorunu taşıyan bir fonksiyon verir. Programları durdukları sırayla listeleyin: $f(0) = 2$, $f(1) = 0$, $f(2) = 5$, $f(3) = 3$. Tablonun daha sonraki hiçbir programı durmaz. Sonsuz bir listemiz olsun diye $j \ge 4$ için $f(j) = 2j$ ile devam ederiz. Fonksiyon *birebirdir*: Hiçbir değeri iki kez almaz.
:::

## Görüntü kümelerinden kavramaya geri

Bu örneğin fonksiyonları özel görünür. Ama her birinin bir görüntü kümesi varsa, *bütün* aritmetiksel kavrama bundan çıkar.

::: lemma lem:soar-range (Görüntü kümeleri ACA₀'ı verir) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$, “birebir her fonksiyonun bir görüntü kümesi vardır” aksiyomuyla birlikte $\mathsf{ACA}_0$'ın bütün aksiyomlarını ispatlar.
:::

::: proof
Bu aksiyomla birlikte $\mathsf{RCA}_0$'da çalışıyoruz.

1. *$\Sigma^0_1$ formülleri için kavrama.* $A(n)$, $\theta$ sınırlı olmak üzere $\exists m \, \theta(n, m)$ olsun (birkaç değişken için tek bir $m$ sınırı yeter). Şöyle tanımlayın:
$$ f(j) = \begin{cases} 2n + 1 & \text{eğer } j \text{ sayısı şu ikiliyi kodluyorsa: } (n, m) \text{ ve } m \text{ şunu sağlayan en küçük sayıysa: } \theta(n, m) , \\ 2j & \text{değilse.} \end{cases} $$
Koşul sınırlı bir formüldür, dolayısıyla $f$ fonksiyonu vardır. Birebirdir. Çift sayı olan bir $2j$ değeri yalnızca $j$'den gelir. Tek sayı olan bir $2n + 1$ değeri yalnızca, en küçük $m$ ile $(n, m)$'nin kodundan gelir. $R$, $f$'nin görüntü kümesi olsun. $A(n)$ sağlanıyorsa $\theta(n, m)$'yi sağlayan bir en küçük $m$ vardır, dolayısıyla $2n + 1 \in R$'dir. $2n + 1 \in R$ ise $A(n)$ sağlanır. Demek ki $\{ n : A(n) \} = \{ n : 2n + 1 \in R \}$'dir ve bu küme, $R$ parametreli $\Delta^0_1$ kavraması gereğince vardır.

2. *Bütün aritmetik formüller için kavrama.* Formülü, sınırlı olanlar da içinde olmak üzere, bütün niceleyicileri önde olacak biçimde yazın. Bu, koleksiyon değil yalnızca mantık kuralları kullanır ve niceleyicilerin arkasında niceleyicisiz bir formül bırakır. Yan yana duran, bir türden niceleyiciler bir blok oluşturur. Demek ki $k$ bloklu ve $\theta$'sı niceleyicisiz olan $\exists \vec{y}_1 \, \forall \vec{y}_2 \, \exists \vec{y}_3 \dots \theta$'yı ele almak yeter. Bir formül $\forall$ ile başlıyorsa, değillemesinin kümesinin tümleyenini alırız. $k$ üzerinde tümevarım kullanırız. Bu tümevarım bizimdir. Teorinin dışında yapılır ve her $k$ için teoride başka bir ispat verir. $k = 1$ durumu 1. adımdır. $A(n)$, $B$, $\forall$ ile başlayan ve $k$ bloğu olan bir formül olmak üzere $\exists \vec{y} \, B(n, \vec{y})$ olsun. $\neg B$ formülü için hipotez gereğince, $\neg B(n, \vec{y})$'yi sağlayan bütün $(n, \vec{y})$'lerin kodlarının $Y$ kümesi vardır. Demek ki $A(n)$, $\exists \vec{y} \; (n, \vec{y}) \notin Y$'ye denktir. Bu, $Y$ parametreli bir $\Sigma^0_1$ formülüdür ve 1. adım uygulanır.
:::

İkinci adım $\mathsf{ACA}_0$ için tipiktir. Bir niceleyici birçok niceleyici kadar iyidir, çünkü bir adımın sonucu bir kümedir ve bir küme sonraki adımda bir parametre olabilir.

## Aynı güçte dört önerme

Bir *ağaç*, her elemanının her başlangıç dilimini içeren bir sonlu sayı dizileri kümesi $T$'dir. Elemanları *düğümleridir*; $n$ sayısı eklenmiş $\sigma n$ düğümleri de $\sigma$'nın *çocuklarıdır*. $T$'nin bir *yolu*, her $k$ için $P(0), \dots, P(k - 1)$ bir düğüm olacak biçimde bir $P$ fonksiyonudur. [[konig-lemma|König lemması]] F2'de sıfır ve birlerden oluşan ağaçlar için ispatlanmıştı (@thm:psc-konig). Burada bir düğümün çocuklarının sayısı herhangi bir sonlu sayı olabilir.

::: theorem thm:soar-aca (Denk dört önerme) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$ üzerinde aşağıdakiler denktir.

1. $\mathsf{ACA}_0$.
2. Birebir her fonksiyonun bir görüntü kümesi vardır.
3. Gerçek sayılardan oluşan ve üst sınırı olan her $x_0 \le x_1 \le x_2 \le \dots$ dizisinin bir limiti vardır.
4. Her düğümünün yalnızca sonlu sayıda çocuğu olan her sonsuz ağacın bir yolu vardır.
:::

“$\mathsf{RCA}_0$ üzerinde denk” şu demektir: Dördünden birini $\mathsf{RCA}_0$'a eklersek öbür üçünü ispatlayabiliriz. 1'i bir aksiyom şeması, 2, 3 ve 4'ün her birini tek bir cümle olarak düşünün. @fig:soar-aca planı gösterir. Bütün oklar 1 ve 2'den geçer.

::: figure fig:soar-aca {fig=f13-soar-aca width=0.9}
İspatın planı. Aritmetiksel kavramadan üç teoremi ispatlarız. Sağdaki iki teoremin her birinden, verilen birebir bir fonksiyonun görüntü kümesini geri elde ederiz, görüntü kümelerinden de kavramayı. Okların yanındaki sayılar ispatın adımlarıdır.
:::

::: proof
Her adım, okun başındaki önermeyle birlikte $\mathsf{RCA}_0$'da yapılır.

*Adım 1, 1'den 2'ye.* Görüntü kümesi $\exists j \, f(j) = n$ $\Sigma^0_1$ formülüyle tanımlanır.

*Adım 2, 2'den 1'e.* Bu, @lem:soar-range lemmasıdır.

*Adım 3, 1'den 3'e.* $b$, bütün $x_k$'lerin rasyonel bir üst sınırı olsun. Her $n$ için, bir $k$'de $i \cdot 2^{-n - 1} < x_k$ olan $i$ tam sayılarına bakın. Böyle tam sayılar vardır ve $i \cdot 2^{-n - 1} < b$ olduğundan üstten sınırlıdırlar. Aritmetik formüller için tümevarım gereğince en büyük bir tane vardır: $i(n)$. $n \mapsto i(n)$ fonksiyonunun aritmetik bir tanımı vardır, dolayısıyla fonksiyon vardır. $q_n = i(n) \cdot 2^{-n - 1}$ olsun. O zaman
$$ q_n < x_k \; \text{ şu sayılardan en az biri için: } k , \qquad \text{ve} \qquad x_k \le q_n + 2^{-n - 1} \; \text{ şu sayıların hepsi için: } k . $$ {#eq:soar-limit-steps}
$n \le m$ olsun ve $k$'yi, $x_k$ hem $q_n$'yi hem $q_m$'yi aşacak kadar büyük alın. O zaman $q_n < x_k \le q_m + 2^{-m - 1}$ ve $q_m < x_k \le q_n + 2^{-n - 1}$'dir. Demek ki $|q_n - q_m| < 2^{-n - 1}$'dir. Bu, $q$'yu, $|x - q_n| \le 2^{-n - 1}$ olan bir $x$ gerçek sayısı yapar. @eq:soar-limit-steps gereğince, $x_k > q_n$ olur olmaz $|x_k - q_n| \le 2^{-n - 1}$'dir. Demek ki bir $k$'den sonra $|x - x_k| \le 2^{-n}$'dir. Dolayısıyla $x$ limittir.

*Adım 4, 3'ten 2'ye.* $f$ birebir olsun. @sec:soar-opening kısmındaki gibi, her değer için küçük bir sayı ekleriz:
$$ c_k = \sum_{i \le k} 2^{-f(i) - 1} . $$
Bu toplamlar @lem:soar-recursion gereğince vardır ve artar. 1 onların bir sınırıdır. Bunu görmek için $k$'yi sabitleyin ve $c_k$ toplamından yalnızca $f(i) \le j$ olan terimleri alın. $j$ üzerinde tümevarımla, toplamları en çok $2^{-1} + 2^{-2} + \dots + 2^{-j - 1} < 1$'dir. Her adımda en çok bir terim yenidir, çünkü $f$, $j + 1$ değerini en çok bir kez alır. (İki sonlu toplamı karşılaştırıyoruz ve bu bir $\Delta^0_1$ formülüdür.) $f(0), \dots, f(k)$ arasındaki en büyük $j$ değeri için $c_k < 1$ elde ederiz.

$c$ limit olsun, dolayısıyla bütün $k$'ler için $c_k \le c$'dir. $n$'nin, ancak ve ancak aşağıdaki doğruysa $f$'nin görüntü kümesinde olduğunu iddia ediyoruz:
$$ \forall k \, \bigl( c - c_k < 2^{-n - 1} \rightarrow \exists i \le k \; f(i) = n \bigr) . $$ {#eq:soar-range-from-limit}
Önce $n = f(i)$ ve $i > k$ olduğunu varsayalım. O zaman $c - c_k \ge c_i - c_k \ge 2^{-n - 1}$'dir. Demek ki $c - c_k < 2^{-n - 1}$ ise $i \le k$'dir. Şimdi @eq:soar-range-from-limit sağlansın. $c$ limit olduğundan $c - c_k < 2^{-n - 1}$ olan bir $k$ vardır, dolayısıyla bir $i \le k$ için $f(i) = n$'dir.

@eq:soar-range-from-limit içinde $c < c_k + 2^{-n - 1}$ karşılaştırması $\Sigma^0_1$'dir (@def:soar-real). Bir koşullu önermenin solunda durur, dolayısıyla formülün tamamı, $c$ ve $f$ parametreleriyle $\Pi^0_1$'dir. Görüntü kümesinin tanımı $\Sigma^0_1$'dir. Demek ki $\Delta^0_1$ kavraması görüntü kümesini verir.

*Adım 5, 1'den 4'e.* $T$ böyle bir ağaç olsun. Şu kümenin
$$ E = \{ \sigma \in T : \text{sonsuz sayıda düğüm, } T \text{ içinde, şunu uzatır: } \sigma \} $$
aritmetik bir tanımı vardır, dolayısıyla küme vardır. Boş dizi $E$'dedir. Her $\sigma \in E$'nin $E$'de bir çocuğu olduğunu iddia ediyoruz. Olmadığını varsayalım. $\sigma$'nın çocukları sonlu sayıdadır ve her birinin $T$'de yalnızca sonlu sayıda uzantısı vardır. Koleksiyon gereğince bütün bu uzantıların kodları için ortak bir sınır vardır. Demek ki $\sigma$'nın sonlu sayıda uzantısı vardır ve bu bir çelişkidir. Şimdi boş diziyle başlayın ve her $\sigma \in E$'den onun $E$'deki ilk çocuğuna gidin. @lem:soar-recursion gereğince bu bir yol verir.

*Adım 6, 4'ten 2'ye.* $f$ birebir olsun. Yolu bir tablo olan bir ağaç kuruyoruz: Tablo, $n$ yerinde $n$'nin $f$'nin bir değeri olup olmadığını ve hangi yerde olduğunu söyler. $T$, aşağıdakileri sağlayan bütün sonlu $\tau$ dizilerinin kümesi olsun:

- $\tau$'nun uzunluğunun altındaki bütün $m$ ve $n$'ler için: ancak ve ancak $\tau(n) = m + 1$ ise $f(m) = n$'dir;
- $\tau$'nun uzunluğunun altındaki her $n$ için: $\tau(n) > 0$ ise $f(\tau(n) - 1) = n$'dir.

Demek ki $\tau(n) = 0$, “$n$, $f$'nin ilk değerleri arasında değildir” anlamına gelir. $T$ kümesi sınırlı bir formülle verilir ve $\tau$ ile birlikte onun her başlangıç dilimini içerir, çünkü o zaman daha az $m$ ve $n$ test edilir. $n$ uzunluğundaki bir düğümün en çok iki çocuğu vardır: $\tau(n)$ ya 0'dır ya da $f(m) = n$ olmak üzere $m + 1$'dir ve böyle en çok bir $m$ vardır.

*$T$ sonsuzdur.* $k$ verilsin. @lem:soar-bounded-sets gereğince $f$'nin görüntü kümesindeki bütün $n < k$'lerin kümesi vardır. @lem:frag-coding gereğince, bu $n$'ler için $f(m) = n$ olmak üzere $\tau(n) = m + 1$, öbür $n < k$'ler için $\tau(n) = 0$ olan, $k$ uzunluğunda bir $\tau$ dizisi vardır. Bu bir düğümdür.

$P$ bir yol olsun. $P(n) > 0$ ise $n$ görüntü kümesindedir. $n = f(m)$ ise yolun, uzunluğu $m$ ve $n$'den büyük olan düğümüne bakın. O düğüm $P(n) = m + 1 > 0$ olduğunu söyler. Demek ki $f$'nin görüntü kümesi $\{ n : P(n) > 0 \}$'dır ve vardır.
:::

::: example ex:soar-back-and-forth (Fonksiyondan limite ve geriye)
@ex:soar-range-of-f içindeki, değerleri 2, 0, 5, 3 ve sonra 8, 10, 12 diye giden $f$'yi alın. İlk toplamlar şunlardır:
$$ c_0 = \tfrac{1}{8} , \quad c_1 = \tfrac{5}{8} , \quad c_2 = \tfrac{41}{64} , \quad c_3 = \tfrac{45}{64} , \qquad \text{ve limit şudur:} \quad c = \tfrac{45}{64} + \tfrac{1}{384} = \tfrac{271}{384} . $$
Şimdi $f(4), f(5), \dots$'i unutun ve yalnızca $c$'yi kullanın. 4 bir değer midir? $c - c_k < 2^{-5}$ olan bir $k$'ye ihtiyacımız vardır. $k = 3$ için fark $\frac{1}{384}$'tür. $f(3)$'e kadar olan değerler 2, 0, 5, 3'tür. Demek ki 4 ne şimdi ne de daha sonra bir değerdir. 1 bir değer midir? Burada $k = 1$ yeter: $c - c_1 = \frac{31}{384} < \frac{1}{4}$'tür ve 1, 2 ile 0 arasında yoktur.

Adım 6'nın ağacında yol $2, 0, 1, 4, 0, 3$ ile başlar. Şunu söyler: 0, $f(1)$ değeridir; 1 bir değer değildir; 2, $f(0)$ değeridir; 3, $f(3)$ değeridir; 4 bir değer değildir; 5, $f(2)$ değeridir. Uzunluğu 1 olan $0$ dizisi de bir düğümdür. 0'ın bir değer olmadığını iddia eder ve test yalnızca $f(0)$'a bakar. 2 uzunluğunda test $f(1) = 0$'ı görür, dolayısıyla bu düğümün çocuğu yoktur.
:::

Adım 6'nın ağacında her düğümün en çok iki çocuğu vardır. Sonraki kısımdaki, sıfır ve birlerden oluşan ağaçlar daha zayıfken bu ağaç neden bu kadar güçlüdür? Sıfır ve birlerden oluşan bir ağaçta, $\sigma$'nın çocuklarının $\sigma 0$ ve $\sigma 1$ arasında olduğunu biliriz. Adım 6'da ise yalnızca, bir $\sigma (m + 1)$ çocuğunun türünün tek örneği olacağını biliriz. Hiçbir program $m$ için bir sınır bulmaz. $f$'nin görüntü kümesi bu eksik sınırda saklıdır.

## Tersine matematik

İlk derslerde bir teorem aksiyomlardan ispatlanır. Burada ise, zayıf bir temel teori üzerinde, bir teoremden bir *aksiyom* da ispatladık. Böyle denkliklerin incelenmesine **tersine matematik** (reverse mathematics) denir. H. Friedman onu 1970'lerde başlattı [@friedman1975]; Simpson'ın kitabı temel kaynaktır [@simpson2009].

Temel teori zayıf olmalıdır. Dört önermenin hepsini ispatlayan bir teori üzerinde bunlar aşikâr bir nedenle denktir. $\mathsf{RCA}_0$ üzerinde teorem bilgi verir: Artan diziler hakkındaki teoremin bir ispatı, aritmetiksel kavramadan azıyla yetinemez. $\mathsf{RCA}_0$'ı içeren ve artan diziler hakkındaki teoremi ispatlayan her teori, $\mathsf{ACA}_0$'ın bütün aksiyomlarını da ispatlar.

::: check chk:soar-aca

1. @ex:soar-back-and-forth içinde, 6'nın $f$'nin bir değeri olmadığını hangi $k$ gösterir? ($c - c_3 = \frac{1}{384}$'ü kullanın.)
2. Adım 4, $f$'nin birebir olduğunu nerede kullanır?
3. Adım 5'in hangi parçası $\mathsf{RCA}_0$'da yapılamaz?
4. $\mathsf{ACA}_0$'da sonsuz sayıda formül için bir şema vardır, 2. önerme ise tek bir cümledir. Bundan $\mathsf{ACA}_0$'ın aksiyomları için ne çıkar?
:::
