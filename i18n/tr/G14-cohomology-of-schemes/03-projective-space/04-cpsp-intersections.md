---
title: "Tam kesişimler"
source: content/G14-cohomology-of-schemes/03-projective-space/04-cpsp-intersections.md
source_hash: "2aef4671"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklemler birbiri ardına

$k$ bir cisim ve $S = k[x_0, \dots, x_n]$ olsun. $\mathbb{P}^3$'te ortak bileşeni olmayan bir kuadrik ve bir kübik yüzey bir eğri boyunca kesişir (@fig:cpsp-intersection). Eğrinin ideali iki formla üretilir ve ikinci form birincisi modülünde bir sıfır bölen değildir. Hesabı yürüten budur: her yeni denklem bir kısa tam dizi verir.

::: figure fig:cpsp-intersection {fig=g14-cpsp-intersection width=0.7}
$\mathbb{P}^3$'te bir kuadrik ve bir kübik yüzey, $\mathbb{R}$ üzerinde bir afin parçada çizilmiş olarak, ve kesiştikleri eğri. Eğri, tipi $(2, 3)$ olan bir tam kesişimdir. @ex:cpsp-space-curves gereğince $h^1(\mathcal{O}) = 4$'tür.
:::

$S$'de bir $f_1, \dots, f_r$ dizisi, her $f_j$, $S/(f_1, \dots, f_{j-1})$ üzerinde birebir bir dönüşüm olarak etki ediyorsa düzenlidir (A10, Kısım 5.6).

::: definition def:cpsp-intersection (Projektif tam kesişim) {lean="none: the definition is left to a later pass, with the results that use it"}
$0 \leq r < n$ olsun ve $f_1, \dots, f_r \in S$, dereceleri $d_1, \dots, d_r \geq 1$ olan formların bir düzenli dizisi olsun. $\mathbb{P}^n_k$'nin $X = V_+(f_1, \dots, f_r)$ kapalı alt şeması, *tipi* $(d_1, \dots, d_r)$ olan bir **projektif tam kesişim şeması**dır (projective complete intersection scheme).
:::

Demek ki $\mathcal{O}_X$, $R = S/(f_1, \dots, f_r)$ dereceli modülünün demetidir ve $\mathcal{O}_X(m)$, $R(m)$'nin demetidir. $r < n$ koşulu pozitif bir boyuta yer bırakır.

::: lemma lem:cpsp-dimension (Bir tam kesişimin boyutu) {lean="none: the statement uses closed subschemes of projective space, which this library has not stated yet"}
$X$ tanımdaki gibi olsun. $X$'in her $x$ kapalı noktasında $\mathcal{O}_{X,x}$ yerel halkasının boyutu $n - r$'dir. Demek ki $X$ boş değilse $\dim X = n - r$'dir.
:::

::: proof
$x \in U_i$ olsun. $A_i = k[x_0/x_i, \dots, x_n/x_i]$ halkası, $S_{x_i}$'nin derecesi $0$ olan parçasıdır. Yerelleştirme tamlığı korur, dolayısıyla $f_j/x_i^{d_j}$, $A_i/(f_1/x_i^{d_1}, \dots, f_{j-1}/x_i^{d_{j-1}})$ üzerinde ve bu halkanın $x$'teki yerelleştirmesi üzerinde birebir bir dönüşüm olarak etki eder. $\mathbb{P}^n_k$'nin $x$'teki yerel halkasının boyutu $n$'dir (@prop:mph-dimension). Bütün $f_j/x_i^{d_j}$'ler onun maksimal idealindedir. @prop:hsam-hypersurface önermesinin 3. maddesi gereğince bunların her biri boyutu $1$ küçültür. $k$ üzerinde sonlu tipli bir şemanın her noktasının kapanışında bir kapalı nokta vardır, dolayısıyla son iddia @prop:mph-dimension-local önermesinden çıkar.
:::

Sonraki teorem $X$'in hiçbir zaman boş olmadığını gösterir.

## Kohomoloji

$J \subseteq \{1, \dots, r\}$ için $d_J$, $j \in J$ olan $d_j$'lerin toplamı olsun. $\binom{m+n}{n}$ sembolü @eq:cpsp-euler polinomudur. @cor:cpsp-numbers içindeki gibi, $h^i$'lerin alterne toplamı için $\chi$ yazarız.

::: theorem thm:cpsp-intersection (Bir tam kesişimin kohomolojisi) {lean="none: the statement uses the cohomology of the twisting sheaves on projective space, which this library has not stated yet"}
$X \subseteq \mathbb{P}^n_k$, $r < n$ olmak üzere tipi $(d_1, \dots, d_r)$ olan bir tam kesişim, $D = n - r$ ve $R = S/(f_1, \dots, f_r)$ olsun. O zaman bütün $m \in \mathbb{Z}$ için:

1. $S_m \to H^0(X, \mathcal{O}_X(m))$ kısıtlaması örtendir ve bir $R_m \cong H^0(X, \mathcal{O}_X(m))$ izomorfizması verir.
2. Bütün $i \neq 0, D$ için $H^i(X, \mathcal{O}_X(m)) = 0$'dır.
3. $\displaystyle\chi(\mathcal{O}_X(m)) = \sum_{J \subseteq \{1, \dots, r\}} (-1)^{|J|}\binom{m - d_J + n}{n}$'dir, dolayısıyla $h^D(\mathcal{O}_X(m)) = (-1)^D\bigl(\chi(\mathcal{O}_X(m)) - \dim_k R_m\bigr)$'dir.
:::

::: proof
$r$ üzerinden tümevarım kullanırız. $r = 0$ için $X = \mathbb{P}^n_k$'dir ve iddialar @thm:cpsp-cohomology ve @cor:cpsp-numbers sonuçlarıdır. $r \geq 1$ olsun. $X'$, $f_1, \dots, f_{r-1}$'in tam kesişimi, $R'$ de onun halkası olsun. Boyutu $D + 1 \geq 2$'dir. $f_r$, $R'$ üzerinde birebir etki ettiğinden, dereceli modüllerin şu dizisi
$$ 0 \to R'(-d_r) \xrightarrow{\ f_r\ } R' \to R \to 0 $$
tamdır. Dereceli modüllerden demetlere giden funktör iki yandan tamdır, çünkü yerelleştirme tamlığı korur, derecesi $0$ olan parçayı almak da korur (@def:qcoh-graded). Demek ki her $m$ için $\mathbb{P}^n_k$ üzerindeki demetlerin bir tam dizisini elde ederiz:
$$ 0 \to \mathcal{O}_{X'}(m - d_r) \xrightarrow{\ f_r\ } \mathcal{O}_{X'}(m) \to \mathcal{O}_X(m) \to 0 . $$ {#eq:cpsp-cut}
Bu demetlerin $\mathbb{P}^n_k$ üzerindeki kohomolojisi, $X'$ ve $X$ üzerindeki kohomolojileridir (@eq:shfc-closed). Uzun tam dizi şu parçayı içerir:
$$ H^i(X', \mathcal{O}_{X'}(m)) \to H^i(X, \mathcal{O}_X(m)) \to H^{i+1}(X', \mathcal{O}_{X'}(m - d_r)) . $$

$0 < i < D$ için $i$ ve $i + 1$ sayıları kesin olarak $0$ ile $D + 1$ arasındadır. Demek ki tümevarım gereğince dıştaki iki grup da $0$'dır ve ortadaki grup $0$'dır. $i > D$ için grup, @lem:cpsp-dimension ve @thm:shfc-vanishing gereğince $0$'dır. Bu, 2. maddedir. $i = 0$ için, $1 < D + 1$ olduğundan, $H^1(X', \mathcal{O}_{X'}(m - d_r)) = 0$'dır. Demek ki $H^0(X, \mathcal{O}_X(m))$, $f_r : R'_{m - d_r} \to R'_m$'nin koçekirdeğidir ve bu $R_m$'dir. Bu, 1. maddedir.

Aynı tümevarımla bütün grupların $k$ üzerindeki boyutu sonludur. Demek ki $\chi$ tanımlıdır ve tam dizilerde toplamsaldır. Bu yüzden $\chi(\mathcal{O}_X(m)) = \chi(\mathcal{O}_{X'}(m)) - \chi(\mathcal{O}_{X'}(m - d_r))$'dir. 3\. maddenin toplamında birinci terim $r \notin J$ olan $J$'ler üzerinden, ikinci terim $r \in J$ olan $J$'ler üzerinden toplamdır. 2\. madde gereğince yalnızca $h^0$ ve $h^D$ kalır ve bu, son formülü verir.
:::

::: corollary cor:cpsp-connected (Tam kesişimler bağlantılıdır) {lean="none: the statement uses closed subschemes of projective space, which this library has not stated yet"}
Boyutu en az $1$ olan bir $X$ tam kesişimi için $H^0(X, \mathcal{O}_X) = k$'dir. Boş değildir ve bağlantılıdır. Her $K \supseteq k$ cismi için $X \times_k K$ şeması da bağlantılıdır.
:::

::: proof
Bütün $d_j$'ler en az $1$'dir, dolayısıyla $R_0 = k$'dir. Boş şema üzerinde bu $0$ olurdu. $X$ boş olmayan iki açık kümenin ayrık birleşimi olsaydı, birincisi üzerinde $1$, ikincisi üzerinde $0$ olan fonksiyon, $0$'dan ve $1$'den farklı bir idempotent olurdu. $k$ cisminde böyle bir eleman yoktur. Birebir bir dönüşüm $\otimes_k K$'den sonra birebir kalır. Demek ki $f_j$'ler $K[x_0, \dots, x_n]$'de bir düzenli dizidir ve $X \times_k K$, $K$ üzerinde bir tam kesişimdir.
:::

$\dim X = 0$ durumu farklıdır. Düzlemde iki konik dört noktada kesişebilir ve bu küme bağlantılı değildir.

İspat aynı zamanda bir algoritmadır. Programın bu parçası $h^0, \dots, h^D$'yi, $X'$'nün sayılarından (`big`) ve onun $-d_r$ ile burgusunun sayılarından (`twisted`) hesaplar:

```go file=examples/G14/projective/projective.go region=intersection
// Intersection returns h^0, h^1, ... of O(m) on a complete intersection of dimension at least 1 in P^n whose equations
// have the given degrees.
func Intersection(n int, degrees []int, m int) []int {
    if len(degrees) == 0 {
        return LineBundle(n, m)
    }
    last := len(degrees) - 1
    d := degrees[last]
    big, twisted := Intersection(n, degrees[:last], m), Intersection(n, degrees[:last], m-d)
    top := len(big) - 1                 // the dimension before the last equation
    h := make([]int, top)               // the last equation makes the dimension smaller by 1
    h[0] = big[0] - twisted[0]          // the forms modulo the multiples of the last equation
    h[top-1] += twisted[top] - big[top] // the kernel on the top cohomology
    return h
}
```

## Hiperyüzeyler ve eğriler

::: proposition prop:cpsp-hypersurface (Hiperyüzeyler) {lean="none: the statement uses the cohomology of the twisting sheaves on projective space, which this library has not stated yet"}
$n \geq 2$, $F \in k[x_0, \dots, x_n]$, derecesi $d \geq 1$ olan sıfırdan farklı bir form ve $Y = V_+(F)$ olsun. O zaman $i \neq 0, n - 1$ için $h^i(\mathcal{O}_Y) = 0$'dır ve
$$ h^0(\mathcal{O}_Y) = 1 , \qquad h^{n-1}(\mathcal{O}_Y) = \binom{d-1}{n} . $$ {#eq:cpsp-hypersurface}
$n = 1$ için $h^0(\mathcal{O}_Y) = d$'dir ve öteki bütün gruplar $0$'dır.
:::

::: proof
$S$ halkası bir tamlık bölgesidir, dolayısıyla $F$ tek elemanlı bir düzenli dizidir. $X' = \mathbb{P}^n_k$ ve $m = 0$ ile @eq:cpsp-cut dizisi şunu verir:
$$ H^{n-1}(\mathcal{O}) \to H^{n-1}(\mathcal{O}_Y) \xrightarrow{\ \delta\ } H^n(\mathcal{O}(-d)) \to H^n(\mathcal{O}) = 0 . $$
$n \geq 2$ için birinci grup $0$'dır. Demek ki $\delta$ bir izomorfizmadır ve @cor:cpsp-numbers gereğince $h^n(\mathcal{O}(-d)) = \binom{d-1}{n}$'dir. Öteki iddialar @thm:cpsp-intersection içindedir. $n = 1$ için $Y$ şemasının boyutu $0$'dır ve $H^0(\mathcal{O}(-d)) = 0$'dır. Demek ki $h^0(\mathcal{O}_Y) = h^0(\mathcal{O}) + h^1(\mathcal{O}(-d)) = 1 + (d - 1)$'dir.
:::

Sıfırdan farklı bir grup yine eksik tek terimlilere aittir: $H^{n-1}(\mathcal{O}_Y)$'nin, derecesi $-d$ olan ve bütün üsleri negatif olan her tek terimli için bir taban elemanı vardır.

| $Y$ | $d$ | $\binom{d-1}{n}$ |
| --- | --- | --- |
| düzlem kübiği, düzlem kuartiği | $3$, $4$ | $h^1(\mathcal{O}_Y) = 1$, $3$ |
| $\mathbb{P}^3$'te yüzey | $3$, $4$, $5$ | $h^2(\mathcal{O}_Y) = 0$, $1$, $4$ |
| $\mathbb{P}^4$'te üç boyutlu hiperyüzey | $5$ | $h^3(\mathcal{O}_Y) = 1$ |

$n = 2$ için sayı $\frac{(d-1)(d-2)}{2}$'dir. Cebirsel kapalı bir cisim üzerindeki pürüzsüz bir düzlem eğrisi için bu, G7'nin cinsidir (@thm:cdiv-plane-genus). Önermenin formülü, her cisim üzerinde, tekil noktaları ya da çok katlı bileşenleri olanlar da içinde olmak üzere her düzlem eğrisi için geçerlidir. @ex:cech-plane-curve örneğinde iki afin parça üzerinde yapılan sayımla uyuşur.

::: example ex:cpsp-space-curves (Tam kesişim olan eğriler)
$X \subset \mathbb{P}^3$, tipi $(a, b)$ olan bir eğri olsun. $m = 0$ ile teoremin 3. maddesi $\chi(\mathcal{O}_X) = 1 - \binom{3-a}{3} - \binom{3-b}{3} + \binom{3-a-b}{3}$'ü verir. Burada $\binom{3-a}{3} = \frac{(3-a)(2-a)(1-a)}{6} = -\binom{a-1}{3}$'tür. $h^0(\mathcal{O}_X) = 1$ ile şunu elde ederiz:
$$ h^1(\mathcal{O}_X) = \binom{a+b-1}{3} - \binom{a-1}{3} - \binom{b-1}{3} . $$ {#eq:cpsp-space-curve}
$(2, 3)$ ve $(3, 3)$ tipleri için bu, $4$ ve $\binom{5}{3} = 10$'dur. $\mathbb{P}^4$'te $(2, 2, 2)$ tipi için $\chi = 1 - 3\binom{2}{4} + 3\binom{0}{4} - \binom{-2}{4} = 1 - 5 = -4$'tür, dolayısıyla $h^1 = 5$'tir.

$(2, 3)$ tipi için $m = 0$'ın yakınındaki bütün sayılar şunlardır. 3\. maddedeki formül $\chi(\mathcal{O}_X(m)) = 6m - 3$'tür.

| $m$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $h^0(\mathcal{O}_X(m))$ | $0$ | $0$ | $1$ | $4$ | $9$ | $15$ |
| $h^1(\mathcal{O}_X(m))$ | $15$ | $9$ | $4$ | $1$ | $0$ | $0$ |

Bu tablo da simetriktir, $m = \frac{1}{2}$'ye göre. Nedeni $X$ üzerindeki bir eşlemedir; @exr:cpsp-hypersurface-pairing onu hiperyüzeyler için bulur.
:::

::: example ex:cpsp-twisted-cubic (Burulmuş kübik bir tam kesişim değildir)
$C \subset \mathbb{P}^3$, @ex:lbd-twisted-cubic örneğinin burulmuş kübiği, yani $\mathcal{O}_C(1) = \mathcal{O}_{\mathbb{P}^1}(3)$ olmak üzere $\mathbb{P}^1$'in görüntüsü olsun. Demek ki $\chi(\mathcal{O}_C(m)) = 3m + 1$ ve $h^1(\mathcal{O}_C) = 0$'dır. $\mathbb{P}^3$'te boyutu $1$ olan bir tam kesişimin iki denklemi vardır (@lem:cpsp-dimension). Tipi $(a, b)$ olan bir tam kesişim için 3. maddedeki toplam, $m$'nin, ilk terimi $ab\,m$ olan bir polinomudur. Gerçekten bu toplam, ilk terimi $\frac{m^3}{6}$ olan bir polinoma $f(m) \mapsto f(m) - f(m - a)$ ve $f(m) \mapsto f(m) - f(m - b)$ işlemlerini uygular. Demek ki $ab = 3$'tür ve tip, sıra farkıyla, $(1, 3)$'tür. Ama o zaman @eq:cpsp-space-curve gereğince $h^1 = \binom{3}{3} = 1$'dir. Bu yüzden $C$ bir tam kesişim değildir.
:::

::: check chk:cpsp-intersections

1. $\mathbb{P}^4$'te tipi $(2, 2)$ olan bir tam kesişim için $h^0(\mathcal{O}_X(2))$ ve $h^2(\mathcal{O}_X)$'i hesaplayın.
2. @thm:cpsp-intersection teoreminin 1. maddesinin ispatı $r < n$ koşulunu nerede kullanır?
3. $X = V_+(x_0x_1, x_0x_2) \subset \mathbb{P}^3_k$ olsun. $x_0x_1, x_0x_2$ bir düzenli dizi midir? $\dim X$ nedir?
4. Derecesi $d$ olan bir $Y \subset \mathbb{P}^3$ yüzeyi için hangi $d$'lerde $h^2(\mathcal{O}_Y) = 10$'dur?
:::
