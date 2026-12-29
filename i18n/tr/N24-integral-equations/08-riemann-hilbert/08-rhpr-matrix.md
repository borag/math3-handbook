---
title: Aynı anda birden çok fonksiyon
source: content/N24-integral-equations/08-riemann-hilbert/08-rhpr-matrix.md
source_hash: "4c15c906"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Phi$, $N$ fonksiyondan oluşan bir sütun ve $G(t)$ tersinir bir $N \times N$ matrisi olsun. O zaman $\Phi^+ = G\Phi^-$, bir taraftaki her fonksiyonun, öteki taraftaki bütün fonksiyonların bir bileşimi olduğu bir sistemdir. @sec:rhpr-homogeneous kısmındaki çözüm, $G$'nin bir logaritmasını ve $e^{A + B} = e^A e^B$ kuralını kullandı. Matrisler için, $AB \ne BA$ ise bu kural geçerli olmayabilir. Bu yüzden bir integralle yazılan bir formül yoktur. Bu kısımda $\Gamma$ birim çemberdir.

## Çarpanlara ayırma

$N = 1$ için kanonik çözüm $G = X^+ \, t^\kappa \, \frac{1}{t^\kappa X^-}$ verir. Birinci çarpan içeriye sıfırsız genişler. Sonuncusu dışarıya, $\infty$'da da, sıfırsız genişler. Bu biçimin matrisler için bir karşılığı vardır.

::: theorem thm:rhpr-birkhoff (Birkhoff çarpanlara ayırması) {lean="none: the book states the theorem without a proof, and Mathlib has no factorization of matrix functions"}
$0 < \alpha < 1$ olsun ve $G$, elemanları $C^\alpha(\Gamma)$'da olan ve her $t$ için $\det G(t) \ne 0$ olan bir $N \times N$ matrisi olsun. O zaman $\kappa_1 \ge \kappa_2 \ge \dots \ge \kappa_N$ tam sayıları ve aşağıdaki eşitliği sağlayan $X^+$ ve $X^-$ matrisleri vardır:
$$ G(t) = X^+(t) \begin{pmatrix} t^{\kappa_1} & & \\ & \ddots & \\ & & t^{\kappa_N} \end{pmatrix} X^-(t) \qquad (|t| = 1) . $$ {#eq:rhpr-birkhoff}
$X^+$'nın elemanları $|z| \le 1$ için, $|z| < 1$ için holomorf olan Hölder sürekli fonksiyonlara genişler ve $|z| \le 1$ için $\det X^+(z) \ne 0$'dır. $X^-$'nin elemanları $|z| \ge 1$ için, $|z| > 1$ için ve $\infty$'da holomorf olan Hölder sürekli fonksiyonlara genişler ve $|z| \ge 1$ için ve $\infty$'da $\det X^-(z) \ne 0$'dır.
:::

Bu teoremi ispatsız kullanıyoruz. Josip Plemelj [@plemelj1908a] ve George Birkhoff [@birkhoff1913b], diferansiyel denklemler üzerine çalışmalarında bu türden çarpanlara ayırmalar buldu. Hölder sürekli matrisler için olan biçimi [@muskhelishvili1977] içindedir.

@eq:rhpr-birkhoff biçimindeki bir yazılışa $G$'nin bir **Birkhoff çarpanlara ayırması** (Birkhoff factorization) denir. $G$'nin bu yazılışındaki $\kappa_1, \ldots, \kappa_N$ tam sayılarına **kısmi indeksler** (partial indices) denir. Çarpanların sırasına dikkat edin. $\Phi^+ = G\Phi^-$ ile, içeriden gelen çarpan solda durmalıdır. Bazı kitaplarda çarpanlar öteki sıradadır ve orada kısmi indeksler başka sayılar olabilir.

Çarpanlar tek türlü belirli değildir. $G = I$ için her sabit ve tersinir $X^+$ matrisi, $X^- = (X^+)^{-1}$ ile olabilir. Ama kısmi indeksler tek türlü belirlidir, çünkü çözümleri sayarlar.

::: proposition prop:rhpr-partial-indices (Kısmi indeksler çözümleri sayar) {lean="none: rests on thm:rhpr-homogeneous"}
$G$, @eq:rhpr-birkhoff biçiminde ve $m \in \mathbb{Z}$ olsun. $\Phi^+ = G\Phi^-$'nin, büyük $|z|$ için $|\Phi(z)| \le M|z|^m$ olan çözümleri, boyutu aşağıdaki sayı olan bir uzay oluşturur:
$$ d(m) = \sum_{j=1}^N \max(\kappa_j + m + 1, \, 0) . $$ {#eq:rhpr-count}
Demek ki kısmi indeksleri, sıraları dışında, $G$ belirler. $\Phi(\infty) = 0$ istenirse ($m = -1$), ancak ve ancak bütün $\kappa_j$'ler için $\kappa_j \le 0$ ise yalnızca 0 bir çözümdür.
:::

::: proof
İçeride $u(z) = X^+(z)^{-1} \Phi(z)$ ve dışarıda $u(z) = X^-(z) \Phi(z)$ olsun. Bu, çember üzerinde olmayan noktalarda holomorf ve iki taraftan çembere kadar sürekli olan fonksiyonlardan oluşan sütunlar üzerinde birebir bir dönüşümdür. $X^-(z)$ ve $X^-(z)^{-1}$ matrisleri $\infty$'un yakınında sınırlıdır. Demek ki $u$ ve $\Phi$ için, farklı $M$'lerle, aynı $M|z|^m$ sınırı geçerlidir. $\Phi^+ = G\Phi^-$ denklemi şu hâle gelir:
$$ u_j^+ = t^{\kappa_j} \, u_j^- \qquad (j = 1, \ldots, N) . $$ {#eq:rhpr-uncoupled}
Bunlar $N$ ayrı problemdir. @thm:rhpr-homogeneous gereğince, bir $P_j$ polinomuyla $u_j = X_j P_j$'dir; burada içeride $X_j = 1$ ve dışarıda $X_j = z^{-\kappa_j}$'dir. Sınır, $\deg P_j \le \kappa_j + m$ der. Bu, $\max(\kappa_j + m + 1, 0)$ sabit verir.

$d(m) - d(m - 1)$ farkı, $\kappa_j \ge -m$ olan bütün $j$'lerin sayısıdır. Demek ki $d$ fonksiyonu, $\kappa_j$'lerden kaç tanesinin verilen bir tam sayıya eşit olduğunu belirler.
:::

Kısmi indekslerin toplamı bir fonksiyonun indeksidir: $\kappa_1 + \dots + \kappa_N = \operatorname{wind} \det G$ (@exr:rhpr-determinant). $N = 1$ için başka bir şey yoktur. $N \ge 2$ için toplam, sayıları ayrı ayrı belirlemez ve matrisleri daha zor yapan budur. @prop:rhpr-index gereğince $G$'nin küçük değişikliklerinde toplam değişmez. Kısmi indekslerin kendileri değişebilir.

## Sayılarla bir örnek

::: example ex:rhpr-partial-indices (Kısmi indeksler sıçrar)
$\varepsilon \in \mathbb{C}$ olsun ve
$$ G(t) = \begin{pmatrix} t & 0 \\ \varepsilon & \frac1t \end{pmatrix} . $$ {#eq:rhpr-triangular}
O zaman $\det G = 1$'dir, dolayısıyla her $\varepsilon$ için kısmi indekslerin toplamı 0'dır.

*$\varepsilon = 0$ durumu.* Burada $G$ bir köşegen matristir ve @eq:rhpr-birkhoff, $X^+ = X^- = I$ ile geçerlidir. Kısmi indeksler 1 ve $-1$'dir.

*$\varepsilon \ne 0$ durumu.* Şimdi
$$ G(t) = \underbrace{\begin{pmatrix} t & 1 \\ \varepsilon & 0 \end{pmatrix}}_{X^+(t)} \; \underbrace{\begin{pmatrix} 1 & \frac{1}{\varepsilon t} \\ 0 & -\frac1\varepsilon \end{pmatrix}}_{X^-(t)} . $$ {#eq:rhpr-triangular-factors}
Çarpım $G$'dir: elemanları $t \cdot 1$, $\frac{t}{\varepsilon t} - \frac1\varepsilon = 0$, $\varepsilon$ ve $\frac1t$'dir. Birinci çarpan $t$'nin bir polinomudur ve determinantı $-\varepsilon$'dur, ikincisi $\frac1t$'nin bir polinomudur ve determinantı $-\frac1\varepsilon$'dur. Demek ki iki kısmi indeks de 0'dır.

*Çözümler.* $\varepsilon = 0$ için $\infty$'da sınırlı olan çözümler içeride $\big( c_0 + c_1 z, \, 0 \big)$ ve dışarıda $\big( c_1 + \frac{c_0}{z}, \, 0 \big)$'dır. $c_1 = 0$ için $\infty$'da 0'a yakınsarlar. $\varepsilon \ne 0$ için sabit $u = (u_1, u_2)$ sütunları şu çözümleri verir:
$$ \Phi(z) = \begin{pmatrix} u_1 z + u_2 \\ \varepsilon u_1 \end{pmatrix} \quad \text{içeride} , \qquad \Phi(z) = \begin{pmatrix} u_1 + \frac{u_2}{z} \\ -\varepsilon u_2 \end{pmatrix} \quad \text{dışarıda} . $$ {#eq:rhpr-triangular-solutions}
İki durumda da iki sabit vardır. Ama $\varepsilon \ne 0$ için $\Phi(\infty) = 0$'ı yalnızca $u = 0$ verir. Fourier katsayıları için doğrusal denklemleri çözen bir program (`examples/N24/rhp` içindeki `Count` fonksiyonu) şu $d(m)$ boyutlarını bulur:

| $m$ | $-3$ | $-2$ | $-1$ | 0 | 1 | 2 |
| --- | --- | --- | --- | --- | --- | --- |
| $\varepsilon = 0$ | 0 | 0 | 1 | 2 | 4 | 6 |
| $\varepsilon = 0.1$ ve $\varepsilon = 1$ | 0 | 0 | 0 | 2 | 4 | 6 |

Bunlar $\kappa_j = 1, -1$ için ve $\kappa_j = 0, 0$ için @eq:rhpr-count ile uyuşur.
:::

Sıçramayı @fig:rhpr-partial gösteriyor. Şeklin sağ tarafı, küçük bir $\varepsilon \ne 0$'ın bedelini gösteriyor: çarpanlardan biri büyüktür.

::: figure fig:rhpr-partial {fig=n24-rhpr-partial width=0.95}
Solda: @eq:rhpr-triangular matrisinin kısmi indeksleri, $\varepsilon$'un fonksiyonu olarak. $\varepsilon = 0$ için 1 ve $-1$, bütün öteki değerler için 0'dırlar. Sağda: @eq:rhpr-triangular-factors içindeki $X^-$ çarpanının bir elemanının çember üzerindeki en büyük mutlak değeri. $|\varepsilon| \le 1$ için $\frac{1}{|\varepsilon|}$'dur.
:::

Örneğin denklemler ve programlar için bir sonucu vardır. $\Phi(\infty) = 0$ ile $\Phi^+ = G\Phi^- + g$ problemini ele alın. İspattaki değişkenlerle bu, $j$ numaralı bileşende $u_j^+ = t^{\kappa_j} u_j^- + (X^+)^{-1}g$'dir. @thm:rhpr-nonhomogeneous gereğince, ancak ve ancak bütün $\kappa_j$'ler 0 ise her Hölder sürekli $g$ için tam olarak bir çözümü vardır. $\varepsilon = 0$ için $\det G$'nin indeksi 0'dır, ama homojen problemin 0'dan farklı bir çözümü vardır ve $g$ üzerinde bir koşul vardır. Bir fonksiyon için indeksin 0 olması tam olarak bir çözüm için yeterlidir. Birden çok fonksiyon için yeterli değildir. Küçük bir $\varepsilon \ne 0$ için ise çözüm vardır, ama @eq:rhpr-triangular-factors gereğince büyüklüğü $\frac{1}{|\varepsilon|}$ kadar olabilir. $\varepsilon$'u kesin olarak bilmeyen bir bilgisayar iki durum arasında karar veremez.

## Ortogonal polinomlar

$w > 0$, $\mathbb{R}$ üzerinde, $\frac{1}{|x|}$'in her kuvvetinden daha hızlı azalan, Hölder sürekli bir ağırlık olsun, örneğin $e^{-x^2}$, ve $n \ge 1$ olsun. $\mathbb{R}$ üzerinde olmayan noktalarda holomorf ve iki taraftan $\mathbb{R}$'ye kadar sürekli olan, aşağıdaki koşulları sağlayan bir $2 \times 2$ $Y(z)$ matrisi arayın:
$$ Y^+(x) = Y^-(x) \begin{pmatrix} 1 & w(x) \\ 0 & 1 \end{pmatrix} , \qquad Y(z) \begin{pmatrix} z^{-n} & 0 \\ 0 & z^n \end{pmatrix} \to I \quad (z \to \infty) . $$ {#eq:rhpr-fik}
Burada artı taraf üst yarı düzlemdir. Sıçramanın matrisi sağda durur, dolayısıyla $Y$'nin satırları ayrı problemlerdir. Athanassios Fokas, Alexander Its ve Alexander Kitaev bu problemin tam olarak bir çözümü olduğunu buldu. $Y_{11}$ elemanı, $w$ ağırlığıyla, derecesi daha küçük olan bütün polinomlara ortogonal olan $\pi_n(x) = x^n + \dots$ polinomudur [@fokas1992].

Bunu tam bir ispat vermeden ifade ediyoruz, ama ortogonalliğin nereden geldiğini görebiliriz. Birinci satır $Y_{11}$'in sıçraması olmadığını söyler. $Y_{11}$, $Y_{11} \sim z^n$ olan bir tam fonksiyondur, dolayısıyla bir $\pi_n$ polinomudur. O zaman $Y_{12}^+ - Y_{12}^- = \pi_n w$'dir, dolayısıyla
$$ Y_{12}(z) = \frac{1}{2\pi i} \int_{-\infty}^\infty \frac{\pi_n(x) \, w(x)}{x - z} \, dx . $$
$z^n Y_{12}(z) \to 0$ gerekir. @eq:rhpr-moment-series içindeki gibi bu, $m = 0, \ldots, n - 1$ için $\int \pi_n(x) \, x^m \, w(x) \, dx = 0$ der. Burada serinin yakınsaması gerekmez, ama ilk $n$ terim bir hata terimiyle birlikte yeterlidir, çünkü $w$'nin bütün momentleri vardır. Demek ki @sec:rhpr-nonhomogeneous kısmının koşulları burada ortogonalliktir. @eq:rhpr-fik problemi $n$ sayısını yalnızca $\infty$'da içerir ve büyük $n$ için $\pi_n$'yi incelemekte bu yüzden kullanılır.

::: check chk:rhpr-matrix
1. Köşegen elemanları $\frac{2t - 1}{t + 3}$ ve $\frac{1}{t^2}$ olan köşegen matrisin kısmi indekslerini bulun.
2. Kısmi indeksler 2, 0 ve $-3$ ise homojen problemin $\Phi(\infty) = 0$ olan kaç çözümü vardır? $g$ kaç koşul sağlamalıdır?
3. $G$'nin kısmi indeksleri $\kappa_1, \ldots, \kappa_N$ olsun. $t^k G(t)$'nin kısmi indeksleri nedir?
:::
