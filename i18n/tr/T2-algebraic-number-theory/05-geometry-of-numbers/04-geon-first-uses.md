---
title: "İlk kullanımlar"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/04-geon-first-uses.md
source_hash: "7c394864"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayı cisimlerine dönmeden önce teoremi $\mathbb{Z}$ üzerindeki üç problemde deniyoruz. Her birinde bir kafes ve bir dışbükey küme seçiyor ve iki hacmi karşılaştırıyoruz.

## Kareler toplamları

T1 aşağıdaki teoremleri başka yöntemlerle ispatlar (T1, @thm:sqs-two-squares-prime ve @thm:sqs-four-squares). Burada her ikisini de aynı adım ispatlar.

::: proposition prop:geon-squares (İki kare ve dört kare)
1. Her $p \equiv 1 \pmod 4$ asalı iki karenin toplamıdır.
2. Negatif olmayan her tam sayı dört karenin toplamıdır.
:::

::: proof
1. $u^2 \equiv -1 \pmod p$ olan bir $u$ tam sayısı vardır. $\Lambda$, $y \equiv ux \pmod p$ olan $(x, y) \in \mathbb{Z}^2$'lerin kafesi olsun. Eş hacmi $p$'dir (@ex:geon-congruence). $x^2 + y^2 < 2p$ açık diski dışbükey ve simetriktir ve alanı $2\pi p > 4p$'dir. Demek ki $\Lambda$'nın bir $(x, y) \neq 0$ noktasını içerir. $x^2 + y^2 \equiv x^2(1 + u^2) \equiv 0 \pmod p$ ve $0 < x^2 + y^2 < 2p$'dir. Demek ki $x^2 + y^2 = p$ olur.
2. Euler özdeşliği (T1, @prop:sqs-euler-identity) gereğince dört karenin toplamlarının bir çarpımı da böyle bir toplamdır ve $0$ ile $1$ de öyledir. Demek ki bir $p$ asalını ele almak yeter. Şunu sağlayan $r$ ve $s$ tam sayıları vardır:
$$ r^2 + s^2 + 1 \equiv 0 \pmod p . $$
$p = 2$ için $r = 1$ ve $s = 0$ alın. Tek sayı olan $p$ için $p$ modülündeki $\frac{p+1}{2}$ kare ile $-1 - s^2$ sayılarının $\frac{p+1}{2}$ sınıfı birlikte $p + 1$ sınıftır, dolayısıyla bir sınıf her iki kümededir. Şöyle olsun:
$$ \Lambda = \{ (x, y, z, w) \in \mathbb{Z}^4 : z \equiv rx + sy, \; w \equiv sx - ry \pmod p \} . $$
Bu, örten bir $\mathbb{Z}^4 \to (\mathbb{Z}/p\mathbb{Z})^2$ homomorfizmasının çekirdeğidir. Demek ki @prop:geon-index gereğince eş hacmi $p^2$ olan bir kafestir. Noktaları için
$$ z^2 + w^2 \equiv (rx + sy)^2 + (sx - ry)^2 = (r^2 + s^2)(x^2 + y^2) \equiv -(x^2 + y^2) \pmod p , $$
olur, dolayısıyla $p$, $x^2 + y^2 + z^2 + w^2$'yi böler. $\mathbb{R}^4$'te yarıçapı $R$ olan yuvarın hacmi $\frac{\pi^2}{2}R^4$'tür (N2, @thm:volume-ball). $R^2 = 2p$ olan açık yuvar için bu $2\pi^2p^2 = 19.7\ldots p^2$'dir ve $2^4\operatorname{covol}(\Lambda) = 16p^2$'den büyüktür. Demek ki yuvar, $\Lambda$'nın $0$'dan başka bir noktasını içerir. Bu noktanın dört karesinin toplamı, $p$'nin $0$ ile $2p$ arasındaki bir katıdır, dolayısıyla $p$'dir.
:::

::: lean prop:geon-squares
:::

::: example ex:geon-seven ($p = 7$ için dört kare kafesi)
$4 + 9 + 1 = 14$ olduğundan $r = 2$ ve $s = 3$ alın. Kafesi $z \equiv 2x + 3y$ ve $w \equiv 3x - 2y \pmod 7$ verir ve eş hacmi $49$'dur. $R^2 = 14$ olan yuvarın hacmi $98\pi^2 = 967.2\ldots$'dir ve $16 \cdot 49 = 784$'tür. $x = y = 1$ için $z \equiv 5 \equiv -2$ ve $w \equiv 1$ elde ederiz. $(1, 1, -2, 1)$ noktası $7 = 1 + 1 + 4 + 1$'i verir.
:::

İki boyutta hacimlerin oranı $\frac{\pi}{2} = 1.57\ldots$, dört boyutta $\frac{\pi^2}{8} = 1.23\ldots$'tür. Demek ki her iki ispat da işler, ama ikincisinde az yer vardır.

## Doğrusal formlar

::: proposition prop:geon-linear-forms (Doğrusal formlar üzerine Minkowski teoremi) {lean="none: the theorem of Minkowski on linear forms needs the volume of a box under a linear map and a compactness argument, which Mathlib does not package"}
$i = 1, \dots, n$ için $L_i(x) = \sum_j a_{ij}x_j$, katsayıları gerçek olan doğrusal formlar ve $D = \det(a_{ij}) \neq 0$ olsun. $c_1, \dots, c_n$, $c_1c_2 \cdots c_n \geq \lvert D \rvert$ olan pozitif sayılar olsun. O zaman şunu sağlayan bir $x \in \mathbb{Z}^n$, $x \neq 0$ vardır:
$$ \lvert L_1(x) \rvert \leq c_1, \qquad \lvert L_i(x) \rvert < c_i \quad (i = 2, \dots, n) . $$
:::

Bu, **doğrusal formlar üzerine Minkowski teoremi**dir (Minkowski's theorem on linear forms). Bütün $i$'ler için $\lvert L_i(x) \rvert \leq c_i$ olan bütün $x \in \mathbb{R}^n$'lerin kümesi, hacmi $2^nc_1 \cdots c_n/\lvert D \rvert \geq 2^n$ olan bir paralelyüzdür. Demek ki @cor:geon-compact, ifadeyi her yerde $\leq$ ile verir. Biri dışında her yerde kesin eşitsizlik elde etmek bir adım daha gerektirir ve bu, @exr:geon-linear-forms alıştırmasıdır. $c_i = 1$ ile $L_i(x) = x_i$ formlarının gösterdiği gibi, eşitsizliklerin hepsi birden kesin olamaz.

Yaklaştırma üzerine Dirichlet teoremi (T1, @prop:cfr-dirichlet) hemen çıkar. T1 onu tek bir sayı için güvercin yuvası ilkesiyle ya da sürekli kesirlerle ispatlar. Bu kısmın yöntemi birkaç sayıyı birlikte ele alır.

::: corollary cor:geon-dirichlet (Birkaç sayı için Dirichlet teoremi) {lean="none: the proof uses the theorem of Minkowski on linear forms, which Mathlib does not have"}
$x_1, \dots, x_m$ gerçek sayılar ve $N \geq 1$ bir tam sayı olsun. Öyle $q, p_1, \dots, p_m$ tam sayıları vardır ki $1 \leq q \leq N^m$ ve bütün $i$'ler için $\lvert qx_i - p_i \rvert < \frac1N$ olur.
:::

::: proof
$q, p_1, \dots, p_m$ değişkenlerinde $L_1 = q$ ve $L_{i+1} = qx_i - p_i$ olan $m + 1$ formu alın. Matrisleri, köşegeni $1, -1, \dots, -1$ olan bir üçgensel matristir, dolayısıyla $\lvert D \rvert = 1$'dir. $c_1 = N^m$ ve $c_2 = \dots = c_{m+1} = \frac1N$ olsun. Çarpım $1$'dir ve @prop:geon-linear-forms, hepsi birden $0$ olmayan ve $\lvert q \rvert \leq N^m$ ile $\lvert qx_i - p_i \rvert < \frac1N$'yi sağlayan tam sayılar verir. $q = 0$ ise $\lvert p_i \rvert < \frac1N \leq 1$'dir, dolayısıyla bütün $p_i = 0$ olur; bu bir çelişkidir. $q < 0$ ise bütün işaretleri değiştirin.
:::

$x_1 = \sqrt2$, $x_2 = \sqrt3$ ve $N = 10$ için bu sonuç, her iki hatanın da $0.1$'den küçük olduğu bir $q \leq 100$ verir. Böyle en küçük $q$, $41$'dir. Burada $41\sqrt2 = 57.98\ldots$ ve $41\sqrt3 = 71.01\ldots$'dir, dolayısıyla $\frac{58}{41}$ ve $\frac{71}{41}$ kesirleri tek bir ortak paydayla $\sqrt2$ ve $\sqrt3$'e yakındır.

::: check chk:geon-first-uses
1. $y \equiv 5x \pmod{13}$ kafesiyle $13$'ü iki karenin toplamı olarak yazın.
2. @prop:geon-squares önermesinin 1. maddesinin ispatı $p \equiv 3 \pmod 4$ için neden başarısız olur?
3. @cor:geon-dirichlet sonucunda $m = 1$, $x_1 = \sqrt2$ ve $N = 5$ olsun. $q$ ve $p_1$'i bulun.
:::
