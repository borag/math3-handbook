---
title: "Devirli kodların sıfırları"
source: content/D5-coding-theory/06-cyclic-codes/04-cycc-zeros.md
source_hash: "7acdad93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $\gcd(n, q) = 1$'dir ve $\alpha$, $\mathbb{F}_{q^m}$ genişlemesinde mertebesi $n$ olan bir elemandır; burada $m$, $q$'nun $n$ modülündeki mertebesidir. O zaman $x^n - 1$, birbirinden farklı $x - \alpha^i$ çarpanlarının çarpımıdır (@eq:ffc-xn-linear).

::: definition def:cycc-defining-set (Tanımlayıcı küme)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve üreteç polinomu $g$ olan devirli bir kod olsun. $T = \{ i \in \mathbb{Z}/n\mathbb{Z} : g(\alpha^i) = 0 \}$ kümesine, $\alpha$'ya göre bu **devirli kodun tanımlayıcı kümesi** (defining set of a cyclic code) denir.
:::

::: lean def:cycc-defining-set
:::

$i \in T$ olan $\alpha^i$ elemanlarına $C$'nin sıfırları denir.

::: theorem thm:cycc-zeros (Sıfırlarından kodlar) {lean="none: rests on prop:ffc-coset-degree"}
$\gcd(n, q) = 1$ olsun ve $C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ ve tanımlayıcı kümesi $T$ olan devirli bir kod olsun.

1. $T$ kümesi, $q$'nun $n$ modülündeki siklotomik yan kümelerinin bir birleşimidir, $g = \prod_{i \in T} (x - \alpha^i)$ ve $\dim C = n - \lvert T \rvert$'dir.
2. Bir $v \in \mathbb{F}_q^n$ kelimesi, ancak ve ancak her $j \in T$ için $V_j = v(\alpha^j) = 0$ ise $C$'dedir.
3. Siklotomik yan kümelerin her birleşimi, tek bir devirli kodun tanımlayıcı kümesidir.
:::

::: proof
1. @thm:ffc-xn-factor gereğince $g$, birbirinden farklı $M_s$ polinomlarının çarpımıdır. $M_s$'nin kökleri, her biri bir kez olmak üzere, $i \in K_s$ olan $\alpha^i$'lerdir (@prop:ffc-coset-degree). Demek ki $T$ bu $K_s$'lerin birleşimidir ve $g$, $i \in T$ olan $x - \alpha^i$'lerin çarpımıdır. Boyut $n - \deg g$'dir.
2. $g$, $v(x)$'i bölüyorsa $g$'nin her kökü $v(x)$'in bir köküdür. Tersine, her $j \in T$ için $V_j = 0$ olsun. @thm:pring-roots gereğince $g$ çarpımı $v(x)$'i $\mathbb{F}_{q^m}[x]$'te böler. $\mathbb{F}_q[x]$'te monik $g$ ile bölme bir kalan verir ve bu, $\mathbb{F}_{q^m}[x]$'teki kalandır da, çünkü o kalan tek türlü belirlidir. Demek ki kalan 0'dır ve @thm:cycc-generator gereğince $v \in C$'dir.
3. $s \in S'$ olan $K_s$ yan kümelerinin birleşimi, $g = \prod_{s \in S'} M_s$ olan kodun tanımlayıcı kümesidir. 1\. madde gereğince $T$, $g$'yi ve dolayısıyla $C$'yi belirler.
:::

$\mathbb{F}_q$ üzerindeki bir kelime için $V_s = 0$ değeri, $K_s$ yan kümesinin tamamında $V_j = 0$ verir (@prop:ffc-conjugate-spectrum). Demek ki $T$'deki her yan küme için $\mathbb{F}_{q^m}$ üzerinde bir $v(\alpha^s) = 0$ denklemi yeter. @ex:cycc-seven örneğinde $T = \{1, 2, 4\}$'tür ve gereken denklem yalnızca $v(\alpha) = 0$'dır.

Tanımlayıcı küme $\alpha$'ya bağlıdır. $\gcd(u, n) = 1$ olmak üzere $\alpha' = \alpha^u$ ise, ancak ve ancak $ui \in T$ olduğunda $g(\alpha'^i) = 0$ olur. Demek ki $\alpha'$'ya göre tanımlayıcı küme $u^{-1} T$'dir. @ex:cycc-seven örneğindeki kod ve $\alpha' = \alpha^3$ için bu küme $5 \cdot \{1, 2, 4\} = \{3, 5, 6\}$'dır.

## Hamming kodları

::: proposition prop:cycc-hamming-cyclic (İkili Hamming kodları devirlidir) {lean="none: rests on thm:cycc-zeros"}
$m \ge 2$, $n = 2^m - 1$ olsun ve $\alpha$, $\mathbb{F}_{2^m}^\times$ grubunun bir üreteci olsun. Uzunluğu $n$ ve tanımlayıcı kümesi $K_1 = \{1, 2, 4, \dots, 2^{m-1}\}$ olan ikili devirli kod $\operatorname{Ham}(m, 2)$ koduna denktir.
:::

::: proof
@thm:cycc-zeros gereğince bir $c$ kelimesi ancak ve ancak $c(\alpha) = \sum_i c_i \alpha^i = 0$ ise koddadır. $\mathbb{F}_{2^m}$'nin $\mathbb{F}_2$ üzerinde bir tabanını alın ve $\alpha^i$'yi $m$ bitlik bir sütun olarak yazın. O zaman denklem, sütunları $\alpha^0, \dots, \alpha^{n-1}$ olan $H$ ile $H c^{\mathsf T} = 0$'dır. $\alpha$ bir üreteç olduğu için bunlar, her biri bir kez olmak üzere, $\mathbb{F}_2^m$'nin sıfırdan farklı bütün vektörleridir. Demek ki $H$, @def:hgol-hamming tanımındaki gibi bir matristir ve sütunlarının başka bir sırası denk bir kod verir.
:::

Üreteç polinomu $M_1$'dir ve bu, ilkel bir polinomdur. $m = 4$ için $1 + x + x^4$ alabiliriz. $q > 2$ için aynı argüman $m$ üzerinde bir koşul gerektirir (@exr:cycc-hamming-q).

## İkili Golay kodu

23 modülünde 2'nin yan kümeleri 1, 11 ve 11 elemanlı $\{0\}$, $K_1$ ve $K_5$'tir. Demek ki iki ikili devirli $[23, 12]$ kodu vardır. Bunlardan birinin üreteç polinomu şudur:
$$ g = 1 + x^2 + x^4 + x^5 + x^6 + x^{10} + x^{11} . $$ {#eq:cycc-golay-g}
$\alpha$ bu $g$'nin bir kökü olsun. O zaman kodun tanımlayıcı kümesi $K_1 = \{1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18\}$'dir (@fig:cycc-zeros).

::: figure fig:cycc-zeros {fig=d5-cycc-zeros width=1}
$x^{15} - 1$'in (solda) ve $x^{23} - 1$'in (sağda) $\alpha^i$ köklerinin $i$ üsleri. Dolu noktalar, uzunluğu 15 olan Hamming kodunun ve devirli Golay kodunun tanımlayıcı kümesini oluşturur. Kapalı yol 2 ile çarpar.
:::

::: proposition prop:cycc-golay-cyclic (İkili Golay kodu devirlidir) {lean="none: needs an explicit permutation of the 23 positions that maps one code onto the other; it is not in the module"}
Uzunluğu 23 ve üreteç polinomu @eq:cycc-golay-g içindeki polinom olan ikili devirli kod, @def:hgol-golay tanımındaki $\mathcal{G}_{23}$ Golay koduna denktir.
:::

::: proof
$\mathcal{G}_{23}$'ün konumlarını 1'den 23'e kadar numaralayın. $i = 0, 1, \dots, 22$ için $x^i$'nin harfini, şu listenin $i + 1$ numaralı elemanı olan konuma taşıyın:
$$ \begin{gathered} 1, 2, 3, 4, 5, 12, 17, 21, 19, 18, 14, 10, \\ 16, 22, 20, 9, 7, 15, 8, 6, 13, 11, 23 . \end{gathered} $$
$g, xg, \dots, x^{11} g$ kelimeleri devirli kodun bir tabanını oluşturur. `examples/D5/cyclic` içindeki `TestGolay` testi, permütasyonun on iki kelimenin hepsini $\mathcal{G}_{23}$'ün içine gönderdiğini kontrol eder. Demek ki permütasyon devirli kodu $\mathcal{G}_{23}$'ün içine gönderir. İki kodun da boyutu 12'dir, dolayısıyla denktirler.
:::

Demek ki devirli kod mükemmel bir $[23, 12, 7]$ kodudur (@thm:hgol-golay23-perfect). Onu 11 hücreli bir yazmaç kodlar.

Tanımlayıcı küme ardışık dört üssü, 1, 2, 3 ve 4'ü içerir. Bölüm 7 bu durumda $d \ge 5$ olduğunu, Kısım 6.6 ise tek sayı olan ağırlıkların en az 7 olduğunu ispatlar.

::: check chk:cycc-zeros
1. $\alpha \in \mathbb{F}_{16}$ ve $\alpha^4 = \alpha + 1$ olsun. Uzunluğu 15 ve $g = (1 + x)(1 + x + x^4)$ olan ikili devirli kodun tanımlayıcı kümesini ve boyutunu verin. Bu kod Hamming kodunun hangi kelimelerini içerir?
2. $\gcd(n, q) = 1$ olsun. $0 \in T$ olması kod kelimeleri hakkında ne söyler?
3. Uzunluğu 23 olan kaç ikili devirli kod vardır ve boyutları nedir?
:::
