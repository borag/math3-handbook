---
title: "Yerel üretece göre açılımlar"
source: content/T5-local-fields/02-completions/04-lcmp-expansion.md
source_hash: "74279921"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Basamaklar

$K$'nin, yerel üreteci $\pi$ olan bir ayrık değerlemesi olsun. Bir *temsilciler kümesi*, $k = \mathcal{O}_K/\mathfrak{m}_K$'deki her kalan sınıfının tam olarak bir elemanını içeren bir $S \subseteq \mathcal{O}_K$ kümesidir. Her zaman $0 \in S$ alırız. $\mathbb{Q}_p$ için alışılmış seçim $S = \{0, 1, \ldots, p - 1\}$'dir. $p = 5$ için $-2, -1, 0, 1, 2$ basamakları da kullanılabilir.

::: theorem thm:lcmp-expansion (Yerel üretece göre açılım) {lean="none: Mathlib has no expansion in a uniformizer for a complete field with a discrete valuation"}
$K$ bir ayrık değerlemeyle tam olsun, $\pi$ bir yerel üreteç olsun ve $S$, $0 \in S$ olan bir temsilciler kümesi olsun.

1. Her $m \in \mathbb{Z}$ ve bütün $s_i \in S$'ler için $\sum_{i \geq m} s_i\pi^i$ serisi $K$'de yakınsar.
2. Her $x \in K^\times$, $s_m \neq 0$ olan böyle serilerden tam olarak birinin toplamıdır ve o zaman $m = v_K(x)$'tir.
3. $x, y \in \mathcal{O}_K$'nin basamakları $i \geq 0$ için $s_i$ ve $s_i'$ olsun ve $n \geq 0$ olsun. O zaman ancak ve ancak bütün $i < n$ için $s_i = s_i'$ ise $x \equiv y \pmod{\pi^n}$ olur.
:::

::: proof
Plan şudur: bir kalan sınıfı ilk basamağı verir ve $\pi$'ye bölme aynı türden bir sonraki problemi verir. Biriciklik için iki açılımın farklı olduğu ilk konuma bakın.

1. $\lvert s_i\pi^i \rvert \leq \lvert \pi \rvert^i \to 0$'dır, dolayısıyla seri @prop:lcmp-series gereğince yakınsar.

*2. maddedeki varlık.* $x \in \mathcal{O}_K$ ve $x_0 = x$ olsun. $x_n \in \mathcal{O}_K$'nin verildiğini varsayın. $s_n \in S$, $x_n$'nin sınıfının temsilcisi olsun. O zaman $x_n - s_n \in \mathfrak{m}_K = \pi\mathcal{O}_K$'dir ve şunu koyarız:
$$ x_{n + 1} = \frac{x_n - s_n}{\pi} \in \mathcal{O}_K . $$ {#eq:lcmp-digit-step}
$n$ üzerinde tümevarımla şu elde edilir:
$$ x = s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1} + \pi^nx_n . $$ {#eq:lcmp-digits}
$\pi^nx_n \to 0$ olduğundan $\sum s_i\pi^i$ serisinin toplamı $x$'tir. $x \in K^\times$ için $m = v_K(x)$ olsun. O zaman $x\pi^{-m}$ bir birimdir, dolayısıyla $s_0$ basamağı 0 değildir. Onun açılımını $\pi^m$ ile çarpın.

*3. madde.* İlk $n$ basamak aynıysa $x - y$, $\pi^n$'ye bölünen terimlerin bir toplamıdır, dolayısıyla $x - y \in \pi^n\mathcal{O}_K$ olur. Şimdi basamaklar farklı olsun ve ilk fark $j < n$ konumunda olsun. O zaman $z \in \mathcal{O}_K$ olmak üzere $x - y = (s_j - s_j')\pi^j + \pi^{j + 1}z$'dir. $s_j$ ve $s_j'$ basamakları farklı sınıfları temsil eder, dolayısıyla $s_j - s_j'$ bir birimdir. Demek ki $\lvert x - y \rvert = \lvert \pi \rvert^j > \lvert \pi \rvert^n$ olur.

*2. maddedeki biriciklik.* $s_m \neq 0$ olan $\sum_{i \geq m} s_i\pi^i$'nin toplamı $x$ olsun. $s_m$ basamağı bir birimdir, çünkü temsilcisi 0 olan 0 sınıfını temsil etmez. Sonraki bütün terimler daha küçüktür, dolayısıyla @prop:lcmp-series gereğince $\lvert x \rvert = \lvert \pi \rvert^m$ ve $m = v_K(x)$ olur. Böyle iki serinin toplamı $x$ ise ikisini de $\pi^{-m}$ ile çarpın. Her $n$ için 3. madde gereğince bütün basamaklar aynıdır.
:::

$\sum_{i \geq m} s_i\pi^i$ serisine, $x$'in $s_i \in S$ basamaklarıyla $\pi$ yerel üretecine göre açılımı, yani **yerel üretece göre açılım** (expansion in a uniformizer) denir. $\mathbb{Q}_p$ ve $\pi = p$ için bu, T2'nin [[p-adic-expansion|$p$-adik açılımıdır]].

Tamlık yalnızca bir yerde, 1. maddede kullanılır. $K$ tam değilse her $x \in K^\times$'in yine tam olarak bir açılımı vardır, ama her basamak dizisinin $K$'nin bir elemanına ait olduğu doğru değildir. @eq:lcmp-root-two dizisi hiçbir rasyonel sayıya ait değildir.

::: example ex:lcmp-digit-sets (İki basamak kümesi)
$\mathbb{Q}_5$'te $x = \frac13$ alın. $S = \{0, 1, 2, 3, 4\}$ ile ilk basamak 2'dir, çünkü $3 \cdot 2 = 6 \equiv 1$'dir. @eq:lcmp-digit-step gereğince $x_1 = \frac15(\frac13 - 2) = -\frac13$ olur ve basamağı 3'tür, sonra $x_2 = \frac15(-\frac13 - 3) = -\frac23$ olur ve basamağı 1'dir ve $x_3 = \frac15(-\frac23 - 1) = -\frac13 = x_1$ olur. Basamaklar $2, 3, 1, 3, 1, \ldots$'dir.

$S = \{-2, -1, 0, 1, 2\}$ ile ilk basamak yine 2'dir ve $x_1 = -\frac13$'tür. Şimdi $x_1$'in basamağı $-2$'dir ve $x_2 = \frac15(-\frac13 + 2) = \frac13 = x$ olur. Basamaklar $2, -2, 2, -2, \ldots$'dir. Kontrol: $2(1 - 5 + 25 - \cdots) = \frac{2}{1 + 5} = \frac13$.
:::

::: example ex:lcmp-f9 (Dokuz elemanlı bir kalan sınıfı cismi)
$P = t^2 + 1$ polinomu $\mathbb{F}_3$ üzerinde indirgenemezdir. $K$, $\mathbb{F}_3(t)$'nin $P$'nin yerindeki tamlaması olsun. @thm:labs-rational-places ve @prop:lcmp-invariants gereğince $P$, $K$'nin bir yerel üretecidir ve kalan sınıfı cismi $\mathbb{F}_3[t]/(t^2 + 1) = \mathbb{F}_9$'dur. $a, b \in \mathbb{F}_3$ olan dokuz $a + bt$ polinomu bir temsilciler kümesidir. Demek ki $\mathcal{O}_K$'nin her elemanı, tam olarak bir biçimde, şöyle bir seridir:
$$ (a_0 + b_0t) + (a_1 + b_1t)P + (a_2 + b_2t)P^2 + \cdots $$
$t^4$ için $P$'ye kalanlı bölme yaparız: $t^2 = P - 1$'dir, dolayısıyla $t^4 = P^2 - 2P + 1 = 1 + P + P^2$ olur. $t^4$'ün basamakları $1, 1, 1$ ve ondan sonra 0'dır. $\frac1t$ için $t \cdot t = P - 1$'i kullanırız, dolayısıyla $\frac1t = \frac{t}{P - 1} = -t(1 + P + P^2 + \cdots)$ olur. Bütün basamakları $-t = 2t$'dir.

Bu basamaklar çarpma altında kapalı değildir, çünkü $t \cdot t = -1 + P$'dir. $\mathbb{Z}_p$'nin basamaklarında olduğu gibi, $K$'nin karakteristiği 3 olduğu hâlde bir çarpımda eldeler olabilir. @sec:lcmp-laurent daha iyi basamaklar bulur.
:::

## Bir limit olarak tam sayılar halkası

$x \in \mathcal{O}_K$'nin ilk $n$ basamağı, onun $\pi^n$ modülündeki sınıfını belirler ve karşıtı da doğrudur. Demek ki $\mathcal{O}_K$'nin bir elemanı, birbirine uyan sınıfların bir dizisiyle aynı şeydir. $\mathcal{O}_K/\pi^n\mathcal{O}_K$ halkalarının [[inverse-limit|ters limiti]] bunu kesinleştirir. Elemanları, $x_n \in \mathcal{O}_K/\pi^n\mathcal{O}_K$ ve $x_{n + 1} \mapsto x_n$ olan $(x_n)$ dizileridir. Topolojisi, ayrık topolojili her $\mathcal{O}_K/\pi^n\mathcal{O}_K$ halkasına izdüşümün sürekli olduğu en kaba topolojidir.

::: proposition prop:lcmp-limit (Bir ters limit olarak $\mathcal{O}_K$) {lean="none: Mathlib has the adic completion of a ring, but not its link with the topology of the absolute value"}
$K$'nin, yerel üreteci $\pi$ olan bir ayrık değerlemesi olsun.

1. $K$ tamsa
$$ \mathcal{O}_K \to \varprojlim_n \mathcal{O}_K/\pi^n\mathcal{O}_K , \qquad x \mapsto (x \bmod \pi^n)_{n \geq 1} , $$ {#eq:lcmp-limit}
dönüşümü bir halka izomorfizması ve bir homeomorfizmadır.
2. Genel olarak, tamlamanın $\mathcal{O}_{\hat K}$ tam sayılar halkası, @def:acmp-completion anlamında $\mathcal{O}_K$ halkasının $\mathfrak{m}_K$-adik tamlamasıdır.
:::

::: proof
1. Dönüşüm bir halka homomorfizmasıdır. $x$'in görüntüsü 0 ise bütün $n$'ler için $\lvert x \rvert \leq \lvert \pi \rvert^n$'dir, dolayısıyla $x = 0$ olur. $(x_n)$ limitte olsun ve $x_n$ sınıfında $a_n \in \mathcal{O}_K$ seçin. $m \geq n$ için $a_m \equiv a_n \pmod{\pi^n}$'dir, dolayısıyla $(a_n)$ bir Cauchy dizisidir. Bir $a$ limiti vardır ve $a \equiv a_n \pmod{\pi^n}$ olur, çünkü $a_n + \pi^n\mathcal{O}_K$ diski kapalıdır. Demek ki $a \mapsto (x_n)$'dir.

Verilen bir $x_N$ bileşeni olan bütün $(x_n)$ dizilerinin kümeleri, limitin topolojisinin bir tabanını oluşturur, çünkü $x_N$ bileşeni kendisinden önceki bileşenleri belirler. Böyle bir kümenin ters görüntüsü bir $a + \pi^N\mathcal{O}_K$ diskidir ve bu diskler $\mathcal{O}_K$'nin topolojisinin bir tabanını oluşturur. Demek ki dönüşüm bir homeomorfizmadır.

2. @prop:lcmp-invariants gereğince $\mathcal{O}_K/\pi^n\mathcal{O}_K \cong \mathcal{O}_{\hat K}/\pi^n\mathcal{O}_{\hat K}$'dir ve $\pi^n\mathcal{O}_K = \mathfrak{m}_K^n$'dir. Demek ki $\mathcal{O}_K$'nin $\mathfrak{m}_K$-adik tamlaması $\varprojlim \mathcal{O}_{\hat K}/\pi^n\mathcal{O}_{\hat K}$'dir. 1. maddeyi $\hat K$'ye uygulayın.
:::

@fig:lcmp-limit, $\mathbb{Z}_3$ için kuleyi çizer. $\mathcal{O}_K$'nin bir elemanı, en altta başlayan ve hiç bitmeyen bir yoldur. $p$-adik mutlak değerle $K = \mathbb{Q}$ için 2. madde, $\mathbb{Z}_{(p)}$ yerel halkasının tamlamasının $\mathbb{Z}_p$ olduğunu söyler.

::: figure fig:lcmp-limit {fig=t5-lcmp-limit width=0.95}
$K = \mathbb{Q}_3$ ve $n = 1, 2, 3$ için $\mathcal{O}_K/\pi^n$ halkaları. $3^n$ modülündeki her sınıfın üzerinde $3^{n + 1}$ modülünde üç sınıf vardır. İşaretli yol, 3, 9, 27 modülünde 1, 7, 7 sınıfları ve $1, 2, 0$ basamaklarıyla $\frac14$'tür.
:::

$x$'i $\pi^n$ modülünde bilmek $n$ basamağı bilmektir ve izdüşümler halka homomorfizmalarıdır. Demek ki $\mathcal{O}_K$'deki bir toplamın ya da bir çarpımın ilk $n$ basamağı yalnızca iki elemanın ilk $n$ basamağına bağlıdır. @sec:lcmp-computing bunu kullanır.

::: check chk:lcmp-expansion
1. $-2$'nin $\mathbb{Q}_5$'teki basamaklarını $S = \{0, 1, 2, 3, 4\}$ için ve $S = \{-2, -1, 0, 1, 2\}$ için bulun.
2. Teoremde $S$ neden 0'ı içermek zorundadır? $\mathbb{Q}_5$'te $S = \{1, 2, 3, 4, 5\}$'i ve 5 elemanını deneyin.
3. @ex:lcmp-f9 örneğinde $t^3$'ün basamaklarını bulun.
:::
