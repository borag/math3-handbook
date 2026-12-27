---
title: İki dağılımın ıraksaması
source: content/P5-information-theory/02-divergence-information/02-mutu-divergence.md
source_hash: "1649aa8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:mutu-cost içindeki yanlış inancın maliyeti, bir madenî paranın iki yüzü üzerinden bir toplamdır. Aynı toplam her sonlu küme için anlamlıdır.

Bölüm 1'deki gibi $0 \log 0 = 0$ alırız. Ayrıca her $t \ge 0$ için $0 \log \frac0t = 0$ ve $s > 0$ için $s \log \frac s0 = \infty$ alırız. Son kural, bir inancın sonsuz derecede yanlış olabileceğini söyler: böyle bir inanç, gerçekleşen bir şeye $0$ olasılığını verir.

::: definition def:mutu-divergence (İki dağılımın ıraksaması) {lean="none: Mathlib has it for finite measures and in nats as InformationTheory.klDiv"}
$p$ ve $q$, sonlu $\mathcal{X}$ kümesi üzerinde dağılımlar olsun. $p$ ve $q$ için **iki dağılımın ıraksaması** (divergence of two laws) şudur:
$$ D(p \,\Vert\, q) = \sum_{x \in \mathcal{X}} p(x) \log \frac{p(x)}{q(x)} . $$ {#eq:mutu-divergence}
$q(x) = 0 < p(x)$ olan bir $x$ varsa bu değer $\infty$'dur, böyle bir $x$ yoksa sonlu bir sayıdır. Olasılıkları $a$ ve $b$ olan iki madenî para için şöyle yazarız:
$$ d(a \,\Vert\, b) = a \log \frac ab + (1 - a) \log \frac{1 - a}{1 - b} . $$ {#eq:mutu-two-coins}
:::

Birinci dağılım doğru olandır, ikinci dağılım ise inançtır. Sıra önemlidir.

Iraksamanın birçok adı vardır. P2'de Kullback-Leibler ıraksaması, P3'te göreli entropi adını alır; P8 ise entropi denen bir fonksiyonelle çalışır. Bu ciltler doğal logaritmayı kullanır. Bu yüzden onların sayıları, buradaki sayıların $\ln 2 = 0.693$ ile çarpımıdır.

::: example ex:mutu-two-coins (Oyuncunun iki hatası)
@sec:mutu-opening kısmındaki iki maliyet $d(0.5 \,\Vert\, 0.9) = 0.737$ ve $d(0.9 \,\Vert\, 0.5) = 0.531$'dir. Paranın hilesiz olduğu inancı için @eq:mutu-two-coins, bir paranın entropisi $h(a)$ olmak üzere, $d(a \,\Vert\, \frac12) = 1 - h(a)$ olur. Demek ki $d(a \,\Vert\, \frac12)$ en çok $1$'dir. Öbür yönün sınırı yoktur: $b \to 0$ ya da $b \to 1$ iken $d(\frac12 \,\Vert\, b)$, $\infty$'a gider. @fig:mutu-divergence her ikisini de gösterir.
:::

::: figure fig:mutu-divergence {fig=p5-mutu-divergence width=1.0 panels=2}
Solda: para hilesizken $b$ inancının maliyeti $d(0.5 \,\Vert\, b)$. Bu maliyet $b = 0.5$ için $0$'dır ve iki uçta da sınırsız büyür. Sağda: olasılık $a$ iken paranın hilesiz olduğu inancının maliyeti $d(a \,\Vert\, 0.5)$. Bu maliyet hiçbir zaman $1$'den fazla değildir. Noktalar oyuncunun iki hatasıdır: $0.737$ ve $0.531$.
:::

Entropi, bir dağılımın onu bilen bir oyuncu için maliyetini ölçer; ıraksama ise yanlış bir inancın buna eklediğidir. $D(p \,\Vert\, q) < \infty$ ise bölümün logaritmasını ayırabiliriz ve şunu buluruz:
$$ \sum_{x : p(x) > 0} p(x) \log \frac1{q(x)} = H(p) + D(p \,\Vert\, q) . $$ {#eq:mutu-cross}
Sekiz harfli örnekte bu $4.25 = 3 + 1.25$ olur.

## Iraksama hiçbir zaman negatif değildir

::: theorem thm:mutu-nonnegative (Iraksama hiçbir zaman negatif değildir) {lean="none: Mathlib has the case of equality as InformationTheory.klDiv_eq_zero_iff"}
$\mathcal{X}$ üzerindeki bütün $p$ ve $q$ dağılımları için $D(p \,\Vert\, q) \ge 0$ olur; eşitlik ancak ve ancak $p = q$ ise geçerlidir.
:::

::: proof
$D(p \,\Vert\, q) = \infty$ ise en az bir $x$ için $p(x) > 0 = q(x)$ olur. Demek ki $p \ne q$ ve eşitsizlik kesindir. $D(p \,\Vert\, q) < \infty$ olsun. O zaman şu eşitlikteki her iki toplam
$$ D(p \,\Vert\, q) = \sum_{x : p(x) > 0} p(x) \log \frac1{q(x)} - \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} $$
sonludur. @lem:entr-gibbs gereğince birinci toplam en az ikincisi kadardır ve bunlar ancak ve ancak $q = p$ ise eşittir.
:::

Demek ki hiçbir maliyeti olmayan yalnız bir inanç vardır, o da doğru inançtır. $m$ harf üzerindeki $u$ düzgün dağılımı için $D(p \,\Vert\, u) = \log m - H(p)$ olur. Teorem $H(p) \le \log m$ olduğunu yeniden söyler ve neyin eksik olduğunu da söyler: düzgün dağılımdan ıraksama.

## Log-toplam eşitsizliği

Bu bölümün birçok eşitsizliği, $a_i \log(a_i/b_i)$ terimlerinin bir toplamını toplam değerler için yazılan bir terimle karşılaştırır. $a = (3, 1)$ ve $b = (1, 1)$ alın. Toplam $3 \log 3 + 0 = 4.755$ olur. Toplam değerler $4 \log \frac42 = 4$ verir. Bölümü almadan önce toplamak bir şey kaybettirir.

::: lemma lem:mutu-log-sum (Log-toplam eşitsizliği) {lean="none: a new tie, two terms are the Lean exercise of this chapter"}
$a_1, \ldots, a_n$ ve $b_1, \ldots, b_n$, toplamları $a$ ve $b$ olan negatif olmayan sayılar olsun. Şu eşitsizliğe **log-toplam eşitsizliği** (log sum inequality) denir:
$$ \sum_{i=1}^n a_i \log \frac{a_i}{b_i} \ge a \log \frac ab . $$ {#eq:mutu-log-sum}
Eşitlik ancak ve ancak bütün $i$'ler için $a_i b = b_i a$ ise geçerlidir. Bu, iki tarafın da $\infty$ olduğu durumu içerir.
:::

::: proof
$a = 0$ olsun. O zaman bütün $a_i$'ler $0$'dır, iki taraf da $0$'dır ve $a_i b = 0 = b_i a$ olur.

$a > 0$ ve $b = 0$ olsun. O zaman bütün $b_i$'ler $0$'dır ve en az bir $a_i$ pozitiftir. İki taraf da $\infty$'dur ve bütün $i$'ler için $a_i b = 0 = b_i a$ olur.

$a > 0$ ve $b > 0$ olsun. O zaman $p_i = a_i/a$ ve $q_i = b_i/b$ iki dağılımdır. En az bir $i$ için $b_i = 0 < a_i$ ise sol taraf $\infty$'dur, sağ taraf ise sonludur. Burada, iddia edildiği gibi, $a_i b > 0 = b_i a$ olur. Böyle bir $i$ yoksa bütün terimler sonludur. $a_i > 0$ için $\log \frac{a_i}{b_i} = \log \frac{p_i}{q_i} + \log \frac ab$ olur, dolayısıyla
$$ \sum_{i=1}^n a_i \log \frac{a_i}{b_i} = a \, D(p \,\Vert\, q) + a \log \frac ab . $$
@thm:mutu-nonnegative gereğince bu en az $a \log \frac ab$ kadardır ve eşitlik ancak ve ancak $p = q$ ise geçerlidir. Bu, bütün $i$'ler için $a_i b = b_i a$ demektir.
:::

Örnekte $D(p \,\Vert\, q)$, $(\frac34, \frac14)$ dağılımının $(\frac12, \frac12)$ dağılımından ıraksamasıdır ve $0.189$'dur. Aradaki fark $4 \cdot 0.189 = 0.755$'tir.

## Zincir kuralı

$p$ ve $q$, $(x, y)$ ikilileri üzerinde dağılımlar olsun. Bunları iki adımda karşılaştırırız: önce $x$'in dağılımlarını, sonra verilen bir $x$ için $y$'nin dağılımlarını. $p(x, y) = p_1(x) V_x(y)$ ve $q(x, y) = q_1(x) W_x(y)$ yazın. Burada $p_1$ ve $q_1$, $\mathcal{X}$ üzerindeki marjinal dağılımlardır; $V_x$ ve $W_x$ ise koşullu dağılımlardır. $p_1(x) = 0$ ya da $q_1(x) = 0$ ise $V_x$ ya da $W_x$ yerine herhangi bir dağılım alınabilir.

::: proposition prop:mutu-divergence-chain (Iraksama için zincir kuralı) {lean="none: Mathlib has a form for kernels as InformationTheory.klDiv_compProd_eq_add"}
$\mathcal{X} \times \mathcal{Y}$ üzerinde yukarıdaki gibi $p$ ve $q$ dağılımları için şu geçerlidir:
$$ D(p \,\Vert\, q) = D(p_1 \,\Vert\, q_1) + \sum_{x : p_1(x) > 0} p_1(x) \, D(V_x \,\Vert\, W_x) . $$ {#eq:mutu-divergence-chain}
İki taraf da $\infty$ olabilir. Özel olarak, $\mathcal{X}$ üzerindeki $p$ ve $q$ dağılımları ve $n \ge 1$ için $D(p^n \,\Vert\, q^n) = n D(p \,\Vert\, q)$ olur.
:::

::: proof
En az bir $x$ için $q_1(x) = 0 < p_1(x)$ ise $D(p_1 \,\Vert\, q_1) = \infty$ olur. En az bir $y$ için $p(x, y) > 0 = q(x, y)$ olur, dolayısıyla sol taraf da $\infty$'dur. Böyle bir $x$ olmadığını varsayalım. O zaman $p(x, y) > 0$ olan bir ikili için $q(x, y) = 0$ olması, ancak ve ancak $W_x(y) = 0 < V_x(y)$ ise gerçekleşir. Demek ki iki taraf yine aynı anda $\infty$ olur.

Kalan durumda bütün terimler sonludur. $p(x, y) > 0$ için şu geçerlidir:
$$ \log \frac{p(x, y)}{q(x, y)} = \log \frac{p_1(x)}{q_1(x)} + \log \frac{V_x(y)}{W_x(y)} . $$
$p_1(x) V_x(y)$ ile çarpın ve bütün ikililer üzerinden toplayın. $\sum_y V_x(y) = 1$ olduğundan birinci kısım $D(p_1 \,\Vert\, q_1)$ verir. İkinci kısım @eq:mutu-divergence-chain içindeki toplamı verir.

$p^n$ ve $q^n$ için son örnek, ilk $n - 1$ örnekten bağımsızdır. Demek ki uzunluğu $n - 1$ olan her $x$ kelimesi için $V_x = p$ ve $W_x = q$ olur ve $D(p^n \,\Vert\, q^n) = D(p^{n-1} \,\Vert\, q^{n-1}) + D(p \,\Vert\, q)$ elde edilir. $n$ üzerinde tümevarım iddiayı verir.
:::

Demek ki birinci oyuncunun $100$ atışı, @sec:mutu-opening kısmındaki gibi, $100 \cdot 0.737 = 73.7$ ikiye katlamaya mal olur.

## Iraksama bir metrik değildir

::: pitfall pit:mutu-metric (Iraksama bir uzaklık değildir)
Iraksama iki farklı dağılım için pozitif, eşit dağılımlar için $0$'dır. Bir uzaklık daha fazlasını gerektirir. Iraksama simetrik değildir: @ex:mutu-two-coins içindeki $0.737$ ve $0.531$. Üçgen eşitsizliği de sağlanmaz. $0.5$, $0.7$ ve $0.9$ olasılıkları için şu geçerlidir:
$$ d(0.5 \,\Vert\, 0.7) + d(0.7 \,\Vert\, 0.9) = 0.1258 + 0.2217 = 0.3475 < 0.7370 = d(0.5 \,\Vert\, 0.9) . $$
İki küçük hata birlikte, her birinin bedelinin iki katından fazlasına mal olabilir. Bir uzaklığın karesi daha iyi bir karşılaştırmadır: iki kat büyüklükte bir adımın maliyeti yaklaşık dört katıdır. @sec:mutu-pinsker ve @sec:mutu-max-entropy bunu kesinleştirir.
:::

::: check chk:mutu-divergence
1. $p = (\frac12, \frac12, 0)$ ve $q = (\frac14, \frac14, \frac12)$ için $D(p \,\Vert\, q)$ ve $D(q \,\Vert\, p)$ değerlerini hesaplayın.
2. $p$, $\mathcal{X}$ üzerinde bir dağılım, $A$, $p(A) > 0$ olan bir küme olsun; $x \in A$ için $p_A(x) = p(x)/p(A)$ ve diğer yerlerde $p_A(x) = 0$ olsun. $D(p_A \,\Vert\, p)$ değerini hesaplayın.
3. $b_1 = \cdots = b_n = 1$ alındığında log-toplam eşitsizliği hangi negatif olmayan sayılar için bir eşitliktir?
:::
