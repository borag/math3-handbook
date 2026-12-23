---
title: "Teorinin devam ettiği yerler"
source: content/A9-lie-algebras/10-enveloping-pbw/08-pbw-limits.md
source_hash: "0c0f15fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karakteristik p

$k$'nin karakteristiği $p > 0$ olsun. PBW teoremi geçerlidir, ama $U(L)$'nin merkezi çok daha büyük olur. Nedeni tek bir hesaptır.

::: lemma lem:pbw-p-power ($\operatorname{ad} x$'in kuvvetleri)
$A$, karakteristiği $p$ olan bir cisim üzerinde bir cebir ve $x, u \in A$ olsun. O zaman $(\operatorname{ad} x)^p u = x^pu - ux^p$'dir.
:::

::: proof
$\operatorname{ad} x$ dönüşümü, $x$ ile soldan çarpma olan $\lambda$ ile $x$ ile sağdan çarpma olan $\rho$'nun $\lambda - \rho$ farkıdır. Bu iki dönüşüm birbiriyle değişmelidir, dolayısıyla binom teoremi uygulanır. $0 < i < p$ için $\binom pi$ katsayısı $p$ ile bölünür. Demek ki $(\lambda - \rho)^p = \lambda^p + (-1)^p\rho^p = \lambda^p - \rho^p$'dir. $p = 2$ için son adım $1 = -1$'i kullanır.
:::

::: lean lem:pbw-p-power
:::

::: proposition prop:pbw-char-p (Yeni merkezî elemanlar) {lean="none: needs the PBW theorem to show the elements are new, which Mathlib does not have"}
$k$'nin karakteristiği $p$ olsun; $p = 2$'ye izin verilir.

1. $e^p$, $f^p$ ve $h^p - h$ elemanları $U(\mathfrak{sl}_2)$'nin merkezindedir.
2. $U(\mathfrak{sl}_2)$, bu üç elemanın ürettiği değişmeli alt cebir üzerinde, rankı $p^3$ olan bir serbest modüldür.
:::

::: proof
1. $\mathfrak{sl}_2$, $U(\mathfrak{sl}_2)$'yi ürettiğinden, lemma gereğince, $\mathfrak{sl}_2$ üzerinde $(\operatorname{ad} e)^p = 0$ olduğunda $e^p$ merkezîdir. $\operatorname{ad} e$ dönüşümü $f \mapsto h \mapsto -2e \mapsto 0$ gönderir. Demek ki $(\operatorname{ad} e)^3 = 0$'dır ve bu $p \ge 3$ için yeter. $p = 2$ için $-2e = 0$'dır, dolayısıyla $(\operatorname{ad} e)^2 = 0$ bile geçerlidir. $f$ için akıl yürütme aynıdır; burada $e \mapsto -h \mapsto -2f \mapsto 0$'dır. $\operatorname{ad} h$ dönüşümünün $e, h, f$ üzerindeki özdeğerleri $2, 0, -2$'dir. Bunlar $\mathbb{F}_p$'dedir ve orada Fermat teoremi gereğince $a^p = a$'dır. Demek ki $\mathfrak{sl}_2$ üzerinde $(\operatorname{ad} h)^p = \operatorname{ad} h$'dir ve $h^p - h$ merkezîdir.
2. Şu çarpımları ele alın:
$$ (f^p)^a (h^p - h)^b (e^p)^c \, f^ih^je^l \qquad \text{burada } a, b, c \ge 0 \text{ ve } 0 \le i, j, l < p . $$
Böyle bir çarpımın $\operatorname{gr} U(\mathfrak{sl}_2) = k[f, h, e]$'deki baş terimi, @lem:pbw-leading gereğince $f^{pa+i}h^{pb+j}e^{pc+l}$'dir. Kalanlı bölme gereğince $k[f, h, e]$'nin her tek terimlisi tam olarak bir kez ortaya çıkar. Demek ki derece üzerinde tümevarımla, çarpımlar $U(\mathfrak{sl}_2)$'nin bir tabanıdır. Demek ki $p^3$ tane $f^ih^je^l$ elemanı alt cebir üzerinde bir tabandır.
:::

Karakteristik $0$'da merkez yalnızca $k[c]$'dir (@exr:pbw-center-sl2) ve $U(\mathfrak{sl}_2)$ onun üzerinde sonlu olmaktan uzaktır. Karakteristik $p$'de aynı yapı, her $x \in L$'nin $x^{[p]}$ matris kuvvetini içeren, $n \times n$ matrislerin bir $L$ Lie cebiri için işler. $\mathfrak{gl}_n$'deki lemma gereğince $L$ üzerinde $(\operatorname{ad} x)^p = \operatorname{ad} x^{[p]}$'dir. Demek ki $x^p$, $U(L)$'de alınmak üzere, $x^p - x^{[p]}$, $U(L)$'de merkezîdir. $\mathfrak{sl}_2$ için $e^{[p]} = f^{[p]} = 0$ ve $h^{[p]} = h$'dir.

## Serbest Lie cebirinin bir tabanı

Witt formülü $\ell_m$ boyutlarını verir, ama bir taban vermez. $\mathcal{L}(X)$'in, harflerin iç içe parantezlerinden oluşan tabanları bütün derecelerde bilinir. Bunlara Hall tabanları denir ve içlerindeki parantezler, ağaçların sıralı bir kümesi üzerindeki bir kuralla seçilir. Var olduklarını ispatlamıyoruz ve bunu kullanmıyoruz. İspat [@hall1950] içindedir.

## Kohomoloji

$L$-modülleri bir halka üzerindeki modüller olduğundan homolojik cebirin yöntemleri onlara uygulanır. $k$ aşikâr modül olmak üzere, $U(L)$-modüllerinin $\operatorname{Ext}$ grupları, $L$ Lie cebirinin kohomolojisini tanımlar. Bölüm 5'teki Whitehead lemması (@prop:ssla-whitehead) bu grupların birincisi hakkında bir ifadedir. A10 Homolojik Cebir bunları ele alır. Orada PBW teoremi, $k$'nin serbest $U(L)$-modülleriyle bir çözülümünü sağlar.

::: check chk:pbw-limits
1. $p = 2$ için $h$'nin kendisinin $U(\mathfrak{sl}_2)$'de merkezî olduğunu doğrudan gösterin.
2. $L$'nin, karakteristiği $p$ olan bir cisim üzerinde, $[x, y] = y$ olan bir $x, y$ tabanı olsun. $U(L)$'nin, derecesi $p$ olan iki merkezî elemanını bulun.
3. $k$'nin karakteristiği $0$ olsun. $m \ge 1$ olmak üzere $e^m$'nin $U(\mathfrak{sl}_2)$'de merkezî olmadığını gösterin.
:::
