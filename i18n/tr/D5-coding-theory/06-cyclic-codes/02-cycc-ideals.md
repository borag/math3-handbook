---
title: "Devirli kodlar ideallerdir"
source: content/D5-coding-theory/06-cyclic-codes/02-cycc-ideals.md
source_hash: "5ab5fd74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: theorem thm:cycc-ideals (Devirli kodlar ideallerdir)
$R_n$'nin bir $C$ alt kümesi, ancak ve ancak $R_n$'nin bir [[ideal|ideali]] ise devirli bir koddur.
:::

::: proof
$C$ devirli bir kod ve $c \in C$ olsun. @eq:cycc-shift gereğince $xc \in C$'dir, dolayısıyla her $i \ge 0$ için $x^i c \in C$ olur. $C$ doğrusal olduğu için bütün $a_i \in \mathbb{F}_q$ değerleri için $\sum_i a_i x^i c$'yi içerir. Demek ki her $a \in R_n$ için $ac \in C$'dir. $C$ bir alt uzay olarak farklar altında kapalıdır ve boş değildir. @prop:rng-ideal-test gereğince bir idealdir.

Tersine, bir ideal toplamlar altında ve $\mathbb{F}_q$'daki sabitlerle çarpma altında kapalıdır, dolayısıyla bir alt uzaydır. $x$ ile çarpma, yani kaydırma altında da kapalıdır.
:::

::: lean thm:cycc-ideals
:::

## Her kod için bir polinom

$\mathbb{F}_q[x]$ halkası bir [[principal-ideal-domain|esas ideal bölgesidir]] (@thm:ufd-euclidean-pid). $R_n$ bölüm halkası ise genel olarak bir tamlık bölgesi değildir.

::: proposition prop:cycc-principal (İdealler ve bölenler)
$R_n$'nin her $C$ ideali için, $x^n - 1$'in $\mathbb{F}_q[x]$'te, ürettiği ideal $C$ olan tek bir monik $g$ böleni vardır. Bu, $\gcd(n, q) > 1$ olduğunda da geçerlidir.
:::

::: proof
$J$, sınıfı $C$'de olan $f \in \mathbb{F}_q[x]$ polinomlarının kümesi olsun. @thm:rquo-correspondence gereğince $C \mapsto J$ kuralı, $R_n$'nin ideallerinden $\mathbb{F}_q[x]$'in $x^n - 1$'i içeren ideallerine birebir bir eşlemedir. Böyle her $J$'yi bir $g \ne 0$ polinomu üretir; $g$'yi monik alabiliriz ve $g$, $x^n - 1$'i böler. $J$'yi üreten iki monik polinom birbirini böler, dolayısıyla eşittir. Tersine, $x^n - 1$'in her monik $g$ böleni, $x^n - 1$'i içeren $(g)$ idealini verir.
:::

::: lean prop:cycc-principal
:::

::: definition def:cycc-generator (Üreteç polinomu)
Uzunluğu $n$ olan devirli bir $C$ kodunun **üreteç polinomu** (generator polynomial), $x^n - 1$'in, $C$'yi $R_n$'nin bir ideali olarak üreten monik $g$ bölenidir.
:::

::: lean def:cycc-generator
:::

Aynı [[principal-ideal|esas ideali]] başka elemanlar da üretir; örneğin $x$ tersinir olduğu için $xg$ bunu yapar. Bunlardan yalnızca $g$ moniktir ve $x^n - 1$'i böler.

::: theorem thm:cycc-generator (Kod kelimeleri üreteç polinomunun katlarıdır)
$C$, uzunluğu $n$ ve üreteç polinomu, derecesi $r$ olan $g = g_0 + \dots + g_r x^r$ olan devirli bir kod olsun.

1. Bir $c$ kelimesi, ancak ve ancak $g$, $\mathbb{F}_q[x]$'te $c(x)$'i bölüyorsa $C$'dedir.
2. Her kod kelimesi, 0 olan ya da derecesi $n - r$'den küçük olan tek bir $m$ için $m(x) g(x)$'tir. Demek ki $\dim C = n - r$'dir. $r < n$ ise $g, xg, \dots, x^{n-r-1} g$ kelimeleri bir üreteç matrisinin satırlarıdır.
3. $C \ne \{0\}$ ise sıfırdan farklı kod kelimeleri arasında derecesi en küçük olan tek bir monik polinom vardır ve bu, $g$'dir.
:::

::: proof
1. $J$ bir önceki ispattaki gibi olsun. $c$ kelimesi ancak ve ancak $c(x) \in J = (g)$ ise $C$'dedir.
2. 1\. madde gereğince $\mathbb{F}_q[x]$'te $c(x) = m(x) g(x)$'tir ve $m$ tek türlü belirlidir. $c \ne 0$ için $\deg m = \deg c - r < n - r$'dir. Tersine, böyle her $m$, derecesi $n$'den küçük bir polinom verir. $m$'de serbest $n - r$ katsayı vardır.
3. $C \ne \{0\}$ ise $r < n$'dir ve $g$ bir kod kelimesidir. 1\. madde gereğince sıfırdan farklı bir kod kelimesinin derecesi en az $r$'dir. Derecesi $r$ ise ve monikse $g$'nin kendisidir.
:::

::: lean thm:cycc-generator
:::

Bütün uzay için $g = 1$'dir. Sıfır kodu için $g = x^n - 1$'dir; bu, $R_n$'de 0'dır ve 3. madde onu dışarıda bırakır.

@ex:cycc-seven örneğindeki kod için $g = 1 + x + x^3$'tür. Bu bir kod kelimesidir, çünkü $1 + \alpha + \alpha^3 = 0$'dır, ve derece $\dim C = 4$ ile uyuşur. Üreteç matrisi şudur:
$$ G = \begin{bmatrix} 1 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 1 & 0 & 1 \end{bmatrix} . $$

## Denetim polinomu ve dual kod

::: definition def:cycc-check (Denetim polinomu)
$C$, uzunluğu $n$ ve üreteç polinomu $g$ olan devirli bir kod olsun. $C$'nin **denetim polinomu** (check polynomial) $h = (x^n - 1)/g$'dir.
:::

::: lean def:cycc-check
:::

Bu polinom moniktir ve derecesi $n - \deg g = \dim C$'dir. Bir $c$ kelimesi ancak ve ancak $R_n$'de $c(x) h(x) = 0$ ise $C$'dedir. Çünkü bu eşitlik, $\mathbb{F}_q[x]$'te $gh$'nin $ch$'yi böldüğünü, dolayısıyla $g$'nin $c$'yi böldüğünü söyler.

::: theorem thm:cycc-dual (Devirli bir kodun duali) {lean="none: needs the reversed check polynomial and the products of its shifts with all codewords; the proof is long"}
$C$, uzunluğu $n$, boyutu $k$ ve denetim polinomu $h = h_0 + h_1 x + \dots + h_k x^k$ olan devirli bir kod olsun. Şunu tanımlayın:
$$ h^*(x) = x^k h(1/x) = h_k + h_{k-1} x + \dots + h_0 x^k . $$
O zaman $h_0 \ne 0$'dır ve $C^{\perp}$ dual kodu, üreteç polinomu $h_0^{-1} h^*(x)$ olan devirli bir koddur. $k < n$ için $h^*, x h^*, \dots, x^{n-k-1} h^*$ kelimeleri $C$'nin bir parite denetim matrisinin satırlarıdır.
:::

::: proof
$gh = x^n - 1$ eşitliğinin sabit terimi $g_0 h_0 = -1$ verir, dolayısıyla $h_0 \ne 0$'dır. $c = mg$, $m = 0$ ya da $\deg m < k$ olan bir kod kelimesi olsun. O zaman $c(x) h(x) = m(x) (x^n - 1) = x^n m(x) - m(x)$'tir. Demek ki $k \le j \le n - 1$ için $c(x) h(x)$'te $x^j$'nin katsayısı 0'dır, yani
$$ h_k c_{j-k} + h_{k-1} c_{j-k+1} + \dots + h_0 c_j = 0 . $$ {#eq:cycc-check-row}
Bu, $c$'nin, $j - k, \dots, j$ konumlarında $h_k, \dots, h_0$ bulunan $x^{j-k} h^*$ kelimesiyle standart iç çarpımıdır. Demek ki $0 \le i < n - k$ olan $n - k$ tane $x^i h^*$ kelimesi $C^{\perp}$'dedir. Bunlar bağımsızdır, çünkü $h_k = 1$'dir ve her biri kendinden öncekinden bir konum sonra başlar. $\dim C^{\perp} = n - k$ olduğu için (@thm:lcod-dual-dimension) $C^{\perp}$'in bir tabanını oluştururlar.

Demek ki $C^{\perp}$, $m = 0$ ya da $\deg m < n - k$ olan $m h^*$ kelimelerinden oluşur. $gh = x^n - 1$'in katsayılarını ters sırada yazmak, $g^* = x^{n-k} g(1/x)$ olmak üzere $g^* h^* = 1 - x^n$ verir. Demek ki $h_0^{-1} h^*$, $x^n - 1$'in monik bir bölenidir. @thm:cycc-generator gereğince üreteç polinomu bu olan devirli kodun kelimeleri aynıdır.
:::

::: example ex:cycc-dual-seven (Uzunluğu 7 olan kodun duali)
$g = 1 + x + x^3$ için $h = (x + 1)(x^3 + x^2 + 1) = 1 + x + x^2 + x^4$'tür. Dual kodun üreteç polinomu $h^* = 1 + x^2 + x^3 + x^4$'tür. $1011100$, $0101110$ ve $0010111$ kelimeleri bir denetim matrisi oluşturur. Dual, Bölüm 3'teki $[7, 3, 4]$ simpleks kodunun devirli bir sırayla yazılmış hâlidir. Katsayıların ters sırada yazıldığına dikkat edin: $h$'nin kendisi $xg$'ye ortogonal değildir.
:::

## Bir uzunluktaki bütün devirli kodlar

::: proposition prop:cycc-count (Devirli kodların sayısı) {lean="none: rests on thm:ffc-xn-factor"}
$\gcd(n, q) = 1$ olsun ve $s$, $q$'nun $n$ modülündeki siklotomik yan kümelerinin sayısı olsun. O zaman $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan $2^s$ devirli kod vardır.
:::

::: proof
@prop:cycc-principal gereğince $x^n - 1$'in monik bölenlerini sayarız. @thm:ffc-xn-factor gereğince bu polinom, birbirinden farklı $s$ monik indirgenemez polinomun çarpımıdır. Çarpanlara ayrılış tek türlü olduğu için her bölen bunların bir alt kümesinin çarpımıdır.
:::

$\gcd(n, q) > 1$ ise çarpanlar yinelenir ve bölenleri @exr:ffc-repeated-roots sayar.

::: algorithm alg:cycc-codes (Bir uzunluktaki bütün devirli kodlar)
1. girdi: $\gcd(n, q) = 1$ olan $q$ ve $n$ ile $\mathbb{F}_q$'nun bir genişlemesinde mertebesi $n$ olan $\alpha$
2. listeye $(\emptyset, 1)$ ikilisiyle başlayın
3. $q$'nun $n$ modülündeki her $K$ siklotomik yan kümesi için:
4. | bir $s \in K$ için $M \leftarrow$ $\alpha^s$'nin $\mathbb{F}_q$ üzerindeki minimal polinomu
5. | şu anda listede olan her $(T, g)$ ikilisi için: $(T \cup K, g M)$'yi listeye ekleyin
6. listeyi döndürün
:::

$T$ kümesi adını Kısım 6.4'te alır. $q = 2$ ve $n = 7$ için üç çarpan (@ex:ffc-xn), dolayısıyla @fig:cycc-ideals içinde gösterilen sekiz kod vardır.

| $g$ | Kod | Dualin $g$'si |
| --- | --- | --- |
| $1$ | bütün uzay, $[7, 7, 1]$ | $x^7 - 1$ |
| $1 + x$ | çift ağırlık, $[7, 6, 2]$ | $1 + x + \dots + x^6$ |
| $1 + x + x^3$ | Hamming, $[7, 4, 3]$ | $1 + x^2 + x^3 + x^4$ |
| $1 + x^2 + x^3$ | Hamming, $[7, 4, 3]$ | $1 + x + x^2 + x^4$ |
| $1 + x^2 + x^3 + x^4$ | simpleks, $[7, 3, 4]$ | $1 + x + x^3$ |
| $1 + x + x^2 + x^4$ | simpleks, $[7, 3, 4]$ | $1 + x^2 + x^3$ |
| $1 + x + \dots + x^6$ | tekrar, $[7, 1, 7]$ | $1 + x$ |
| $x^7 - 1$ | sıfır kodu | $1$ |

::: figure fig:cycc-ideals {fig=d5-cycc-ideals width=0.9}
Uzunluğu 7 olan sekiz ikili devirli kod; her biri üreteç polinomu ve boyutuyla birlikte. Bir çizgi, bir koddan yukarıya, onu içeren daha büyük bir koda gider.
:::

@thm:cycc-generator gereğince $g_1$'in kodu, ancak ve ancak $g_1$, $g_2$'yi bölüyorsa $g_2$'nin kodunu içerir.

::: check chk:cycc-ideals
1. $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan tekrar kodu için $g$ ve $h$'yi bulun.
2. Uzunluğu 15 olan ikili devirli bir kodun üreteç polinomunun derecesi 11'dir. Kodun kaç kod kelimesi vardır?
3. $x + x^5 + x^6$ kelimesi, uzunluğu 7 olan ikili devirli bir $C$ kodundadır. $C$'nin, tablodaki iki Hamming kodundan birini içerdiğini gösterin. Hangisini?
:::
