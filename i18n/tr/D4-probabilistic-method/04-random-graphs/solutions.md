---
title: "Çözümler"
source: content/D4-probabilistic-method/04-random-graphs/solutions.md
source_hash: "b7c54395"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gnp-opening
1. $N = 6$ ikili vardır, dolayısıyla $G(4, 1/2)$'nin $2^{-6} = 1/64$ olasılıkla hiç ayrıtı yoktur. $G(4, 3)$ çizgesi, 3 ayrıtlı $\binom{6}{3} = 20$ çizge üzerinde düzgün dağılımlıdır ve bunların 4'ü üçgendir, dolayısıyla olasılık $1/5$'tir.
2. Hayır, bu özellik azalandır. Madde 1 monotonluk gerektirmez, dolayısıyla uygulanır. Madde 2 artan özellikler içindir. Onun ispatı, iki tarafın rolleri değiş tokuş edilerek, $p = (m + \omega \sqrt{m})/N$ ile azalan özellikler için aynı önermeyi verir.
3. Atlamalar geometriktir: iki ikilinin atlanması ve üçüncünün alınması olasılığı $(1/2)^2 \cdot (1/2) = 1/8$'dir.
:::

::: answer chk:gnp-monotone
1. “Derecesi 0 olan bir köşe vardır” azalandır: ayrıt çıkarmak yalıtılmış bir köşeyi yalıtılmış bırakır. “Derecesi tam olarak 1 olan bir köşe vardır” ikisi de değildir. Boş çizge bu özelliğe sahip değildir, bir ayrıt bu özelliği verir, $K_n$ ise $n \ge 3$ için bu özelliğe sahip değildir.
2. Olay, 3 ikilinin her biri için $1/2 < U_e \le 3/4$ olmasıdır, dolayısıyla olasılığı $(1/4)^3 = 1/64$'tür.
3. Burada $\omega = 5$ ve $k = 5$'tir, dolayısıyla $\mathbb{P}_{0.05}(Q) \ge 1 - 2^{-5} = 31/32 \approx 0.969$.
:::

::: answer chk:gnp-subgraphs
1. $P_4$'ün, köşe sayılarına göre en çok ayrıtı olan alt çizgeleri yollardır; oranları $1/2$, $2/3$ ve $3/4$'tür. Dolayısıyla $m(P_4) = 3/4$ ve eşik $n^{-4/3}$'tür.
2. $K_{2,3}$ için $d = 6/5$'tir. 4 köşe üzerindeki bir alt çizgenin en çok 4 ayrıtı vardır, bu 4-döngüdür ve oranı 1'dir; daha az köşe daha küçük oran verir. 5 köşenin hepsi üzerindeki bir öz alt çizgenin daha az ayrıtı vardır. Demek ki $K_{2,3}$ kesin dengelidir ve eşiği $n^{-5/6}$'dır.
3. $m(K_4) = 3/2$'dir, dolayısıyla eşik $n^{-2/3}$'tür ve $n^{-1/2}$ bunun çok üstündedir: evet, yüksek olasılıkla. $m(K_5) = 2$'dir, dolayısıyla $p = n^{-1/2}$ eşiktedir. $c = 1$ ve $a_{K_5} = 120$ ile @rem:gnp-poisson-copies gereğince, bir $K_5$ bulunması olasılığı $1 - e^{-1/120} \approx 0.0083$'e yakınsar. Dolayısıyla hayır.
:::

::: answer chk:gnp-connectivity
1. Burada $c = 2$'dir ve limit $e^{-e^{-2}} \approx 0.873$'tür.
2. $r = 2$ ile @eq:gnp-isolated-moment gereğince $\mathbb{E}[X^{\underline{2}}] = n(n - 1)(1 - p)^{2n - 3}$ olur. $p = \ln n / n$'de bu $n^2 e^{-2 \ln n + o(1)}$'dir ve 1'e yakınsar.
3. $q = 1 - p$ ile $C_2 = 1 - q = p$ ve $C_3 = 1 - q^2 - 2 C_2 q^2 = 1 - q^2 (1 + 2p) = 3p^2 - 2p^3$ olur.
:::

::: answer chk:gnp-sparse
1. $\alpha(1/2) = 0.193$ ve $\alpha(0.9) = 0.00536$'dır. $\ln 10^6 = 13.8$ ile teorem, her $K' > 1$ sabiti için, köşe sayısı sırasıyla yaklaşık $71.5 K'$ ve $2577 K'$'ye kadar olan bileşenlere izin verir.
2. $k = 2$ için @eq:gnp-tree-components, $n c e^{-2c}/2$ verir. Yalıtılmış ayrıtların beklenen sayısı $\binom{n}{2} \frac{c}{n} (1 - c/n)^{2n - 4} \sim \frac{n}{2} c \, e^{-2c}$'dir, yani aynıdır.
3. @prop:gnp-cycles-poisson gereğince 4-döngülerin sayısının limit dağılımı, beklenen değeri $2^4/8 = 2$ olan Poisson dağılımıdır, dolayısıyla limit $e^{-2} \approx 0.135$'tir.
:::

::: answer chk:gnp-giant
1. $\beta_1 = 1 - e^{-2} = 0.8647$, $\beta_2 = 1 - e^{-1.7293} = 0.8226$, $\beta_3 = 1 - e^{-1.6452} = 0.8070$. Yinelemeler azalarak $\beta(2) = 0.7968$'e yakınsar.
2. $c \le 1$ ise $\beta > 0$ için $1 - e^{-c\beta} < c\beta \le \beta$ olur, dolayısıyla 0 tek köktür. $c = 1/2$ için $[0, 1]$ içindeki tek kök $\beta = 0$'dır.
3. $\beta(3) = 0.9405$'tir, dolayısıyla yaklaşık $(1 - 0.9405) \cdot 10^6 \approx 59\,500$ köşe dev bileşenin dışındadır. Derecelerin Poisson limiti gereğince bunların yaklaşık $10^6 e^{-3} \approx 49\,800$ tanesi yalıtılmıştır.
:::

::: answer chk:gnp-beyond
1. $A_z$ yalnızca $x \in U \cup W$ olan $\{z, x\}$ ikililerine bağlıdır. Farklı $z$'ler için bu ikili kümeleri ayrıktır ve ayrıt göstergeleri bağımsızdır.
2. İspat $z = 2^3 + 2^1 = 10$ verir. En küçük tanık da 10'dur: 3'ten 9'a kadar olan sayıların hepsinin ya 1'in ya da 4'ün yerindeki basamağı 1'dir ya da 2'nin yerindeki basamağı 0'dır.
3. Limit 0'dır. Her $c'$ sabiti için, büyük $n$'lerde $(\ln n + c)/n$, $(\ln n + \ln \ln n + c')/n$'den küçüktür. @prop:gnp-monotone-coupling ve @prop:gnp-hamilton gereğince üst limit en çok $e^{-e^{-c'}}$'dür ve bu, $c' \to -\infty$ iken 0'a yakınsar.
:::

## Alıştırmalar

::: solution exr:gnp-isolated-mean
Beklenen değer $n (1 - p)^{n - 1}$'dir. Logaritması $\ln n + (n - 1) \ln(1 - p) = \ln n - (n - 1)p + O(np^2) = O((\ln n)^2 / n)$'dir ve 0'a yakınsar. Dolayısıyla beklenen değer 1'e yakınsar. $n = 100$ için $0.940$, $n = 1000$ için $0.983$'tür.
:::

::: solution exr:gnp-pendant-triangle
$H$'nin 4 köşesi ve 4 ayrıtı vardır, dolayısıyla $d(H) = 1$'dir. Üçgenin oranı 1'dir ve öteki her alt çizgenin oranı daha küçüktür, dolayısıyla $m(H) = 1$'dir. $H$ dengelidir ama kesin dengeli değildir, çünkü üçgenin yoğunluğu aynıdır. Eşik $n^{-1/m(H)} = 1/n$'dir.
:::

::: solution exr:gnp-beta-two
1'den başlayan yineleme $0.8647, 0.8226, 0.8070, 0.8009, \dots$ verir ve $\beta(2) = 0.797$'de durulur. Demek ki yaklaşık $0.797 \cdot 10^5 \approx 79\,700$ köşe dev bileşendedir.
:::

::: solution exr:gnp-union-coupling
$p = 1$ ise $p' = 1$'dir ve her iki çizge de tamdır. Öteki durumda $r = 1 - (1 - p')/(1 - p)$, $[0, 1]$ içindedir. Bir ikili, ancak ve ancak iki çizgeden hiçbirinin ayrıtı değilse birleşimin ayrıtı değildir; bunun olasılığı $(1 - p)(1 - r) = 1 - p'$'dür. Farklı ikililer bağımsızdır, dolayısıyla birleşimin dağılımı $G(n, p')$'nün dağılımıdır. Birleşim $G(n, p)$'yi içerir, bu yüzden $G(n, p)$ için sağlanan artan bir $Q$ birleşim için de sağlanır ve $\mathbb{P}_p(Q) \le \mathbb{P}_{p'}(Q)$ olur.
:::

::: solution exr:gnp-bt-decreasing
$G \in Q^c$ ve $G \subseteq G'$ ise $G' \notin Q$ olur, çünkü öteki durumda, $Q$ azalan olduğundan, $G \in Q$ olurdu. Dolayısıyla $Q^c$ artandır; $Q$ aşikâr olmadığından $Q^c$ de aşikâr değildir. $p^*$, @thm:gnp-bollobas-thomason gereğince $Q^c$'nin bir eşiği olsun. $\mathbb{P}_p(Q) = 1 - \mathbb{P}_p(Q^c)$ olduğundan $p / p^* \to 0$ olduğunda $\mathbb{P}_p(Q) \to 1$, $p / p^* \to \infty$ olduğunda $\mathbb{P}_p(Q) \to 0$ olur.
:::

::: solution exr:gnp-edges-poisson
Ayrıtların sayısı $X$, $N$ denemeli binom dağılımlıdır, dolayısıyla $\mathbb{E}[X^{\underline{r}}] = N^{\underline{r}} p^r$ olur. Burada $Np = a(1 - 1/n) \to a$ ve $N^{\underline{r}} / N^r \to 1$'dir, dolayısıyla her $r$ için $\mathbb{E}[X^{\underline{r}}] \to a^r$ olur. @prop:gnp-factorial-moments, beklenen değeri $a$ olan Poisson limitini verir.
:::

::: solution exr:gnp-degree-one
Bir köşenin derecesi $(n - 1) p (1 - p)^{n - 2}$ olasılıkla 1'dir. Burada $(n - 1)p = (1 + o(1)) \ln n$ ve $(1 - p)^{n - 2} = e^{-np + o(1)} = (1 + o(1)) \, e^{-c} / (n \ln n)$'dir. Dolayısıyla beklenen sayı $(1 + o(1)) \, n \ln n \, e^{-c} / (n \ln n) \to e^{-c}$ olur. Yalıtılmış köşelerin beklenen sayısı $n (1 - p)^{n - 1} = (1 + o(1)) \, e^{-c} / \ln n \to 0$'dır.
:::

::: solution exr:gnp-gilbert-small
$n = 4$ ile özyinelemenin $k = 1, 2, 3$ terimleri vardır:
$$ C_4 = 1 - q^3 - 3 C_2 q^4 - 3 C_3 q^3 = 1 - q^3 - 3p q^4 - 3(3p^2 - 2p^3) q^3 . $$
$p = 1/2$'de bu $1 - 1/8 - 3/32 - 3/16 = 19/32$'dir. 4 etiketli köşe üzerindeki 64 çizgeden 16'sı ağaçtır. 4 ayrıtlı 15 çizgenin hepsi bağlantılıdır, çünkü 3 köşe en çok 3 ayrıt, iki köşe ikilisi ise en çok 2 ayrıt taşır. 5 ayrıtlı 6 çizge ve $K_4$ ile birlikte $16 + 15 + 6 + 1 = 38$ bağlantılı çizge vardır ve $38/64 = 19/32$'dir.
:::

::: solution exr:gnp-cycles-mean
$k$ uzunluğunda $n^{\underline{k}} / (2k)$ olası döngü vardır ve her biri $p^k$ olasılıkla bulunur. Dolayısıyla $k$-döngülerin beklenen sayısı en çok $c^k / (2k)$, bütün döngülerin beklenen sayısı da en çok $\sum_{k \ge 3} c^k / (2k) \le \sum_{k \ge 1} c^k / (2k) = \frac{1}{2} \ln \frac{1}{1 - c}$'dir. $c = 1/2$ için sınır $0.347$'dir. Sınır $n$ ile büyümez, çünkü bir döngünün $c^k / n^k$ olasılığı, köşelerinin $n^k$ seçimiyle sadeleşir ve $k$ üzerinden seri $c < 1$ için yakınsar.
:::

::: solution exr:gnp-components-count
@thm:gnp-connectivity teoreminin ispatından sonraki paragraf, yüksek olasılıkla hiçbir bileşenin köşe sayısının 2 ile $n/2$ arasında olmadığını söyler. Bu olay üzerinde her bileşen ya yalıtılmış bir köşedir ya da $n/2$'den çok köşesi vardır ve en çok bir bileşen büyüktür. Yüksek olasılıkla $n$'den az yalıtılmış köşe vardır, dolayısıyla büyük bileşen vardır ve $X$ yalıtılmış köşelerin sayısı olmak üzere $K = X + 1$'dir. @thm:gnp-isolated-poisson gereğince $K - 1$ dağılımda, beklenen değeri $e^{-c}$ olan Poisson dağılımına yakınsar.
:::

::: solution exr:gnp-star-threshold
$X \ge 1$ özelliği artandır. Bir köşenin derecesinin en az 3 olması olasılığı en çok $\binom{n - 1}{3} p^3 \le (np)^3/6$'dır, dolayısıyla $n^{4/3} p \to 0$ olduğunda $\mathbb{E} X \le (n^{4/3} p)^3 / 6 \to 0$ olur ve Markov eşitsizliği $\mathbb{P}(X \ge 1) \to 0$ verir.

Şimdi $n^{4/3} p \to \infty$ olsun. Monotonluk gereği $p$'yi, ayrıca $np \to 0$ olacak biçimde küçültebiliriz. O zaman bir köşenin derecesi $(1 + o(1))(np)^3/6$ olasılıkla en az 3'tür, dolayısıyla $\mu = \mathbb{E} X \sim n (np)^3 / 6 \to \infty$ olur. $X = \sum_v I_v$ yazın. $u \ne v$ için $I_u$ ve $I_v$ göstergeleri, $\{u, v\}$ ikilisi verildiğinde bağımsızdır. $a_1$ ve $a_0$, $n - 2$ denemeli bir binom sayımının sırasıyla en az 2 ve en az 3 olması olasılıkları olsun. O zaman
$$ \operatorname{Cov}(I_u, I_v) = p(1 - p)(a_1 - a_0)^2 \le p \, a_1^2 \le p (np)^4 . $$
Dolayısıyla $\operatorname{Var} X \le \mu + n^2 p (np)^4$ ve, $n^2 p \ge n^{4/3} p$ olduğundan, $\operatorname{Var} X / \mu^2 \le 1/\mu + 36 / (n^2 p) \to 0$ olur. Chebyshev eşitsizliği $\mathbb{P}(X = 0) \to 0$ verir. $n^{-4/3}$ eşiği, @thm:gnp-subgraph-threshold teoreminin öngördüğü gibi, $m(K_{1,3}) = 3/4$ ile $n^{-1/m}$'dir.
:::

::: solution exr:gnp-unicyclic
$k$ köşeli ve $k$ ayrıtlı bağlantılı bir çizge, bir kapsayan ağaca bir ikili daha eklenerek elde edilir, dolayısıyla böyle en çok $k^{k - 2} \binom{k}{2} \le k^k / 2$ çizge vardır. $k$ köşeli bir küme, ancak bu çizgelerden biri bulunduğunda ve kümeden çıkan $k(n - k)$ ikiliden hiçbiri ayrıt olmadığında böyle bir bileşen olabilir. $\binom{n}{k} \le n^k / k!$ ve $k! \ge (k/e)^k$ ile, böyle bileşenlerin beklenen sayısı en çok şudur:
$$ \frac{n^k e^k}{k^k} \cdot \frac{k^k}{2} \cdot \frac{c^k}{n^k} \, e^{-ck} e^{ck^2/n} = \frac{1}{2} \big( c e^{1 - c} \big)^k e^{ck^2/n} . $$
$k \le \ln^2 n$ için son çarpan büyük $n$'lerde en çok 2'dir. Dolayısıyla bu bileşenlerdeki köşelerin beklenen sayısı en çok $\sum_{k \ge 3} k (c e^{1 - c})^k$'dir; bu sonludur, çünkü $c \ne 1$ için $c e^{1 - c} < 1$'dir.
:::

::: solution exr:gnp-rado-universal
1. $F$'nin köşeleri $x_1, \dots, x_k$ olsun. $x_1$'i herhangi bir köşeye gönderin. $x_1, \dots, x_j$ gönderilmişken $U$, bunlardan $x_{j + 1}$'in komşusu olanların görüntüleri, $W$ ötekilerin görüntüleri olsun. $(U, W)$ için bir $z$ tanığı yenidir ve doğru komşuluklara sahiptir, dolayısıyla $x_{j + 1}$'i $z$'ye gönderin. Görüntü, $F$'nin bir kopyasını üretir.
2. $S$ sonlu olsun, $U$ ve $W$ de $S$'nin dışında ayrık ve sonlu kümeler olsun. $(U, W \cup S)$ için $R$'deki bir tanık $S$'nin dışındadır ve $R - S$'de bir tanıktır.
3. $(W, U)$ için $R$'deki bir tanık, tümleyende $U$'nun bütün köşelerine komşudur ve $W$'nin hiçbir köşesine komşu değildir. Demek ki tümleyen bir Rado çizgesidir ve @prop:gnp-rado gereğince $R$'ye izomorftur.
:::

::: solution exr:gnp-sprinkling
@exr:gnp-union-coupling gereğince birleşimin dağılımı $G(n, c/n)$'nin dağılımıdır. Varsayılan özelliğe sahip $G_1 = G(n, p_1)$ çizgesini sabitleyin ve $L \ge 2 n^{2/3}$, büyük bileşenlerindeki köşelerin sayısı olsun; $L < 2n^{2/3}$ ise bunlardan en çok bir tane vardır. En çok $L / n^{2/3}$ büyük bileşen vardır, dolayısıyla bunları boş olmayan iki $A$ ve $B$ grubuna ayırmanın en çok $2^{L / n^{2/3}}$ yolu vardır. Her grupta en az $n^{2/3}$ köşe vardır, dolayısıyla $\lvert A \rvert \lvert B \rvert \ge n^{2/3} (L - n^{2/3}) \ge n^{2/3} L / 2$ olur. Bu ikililer $G_1$'in ayrıtı değildir ve $G(n, p_2)$, $G_1$'den bağımsızdır. Dolayısıyla $A$ ile $B$ arasındaki hiçbir ikilinin $G(n, p_2)$'nin ayrıtı olmaması olasılığı en çok $\exp(-p_2 n^{2/3} L / 2) = \exp(-L n^{-1/3} / (2 \ln n))$'dir. Ayırmalar üzerinden birleşim sınırı gereğince, büyük bileşenlerin ayrı kalması olasılığı en çok şudur:
$$ \exp\Big( \frac{L}{n^{2/3}} \Big( \ln 2 - \frac{n^{1/3}}{2 \ln n} \Big) \Big) \le \exp\Big( 2 \ln 2 - \frac{n^{1/3}}{\ln n} \Big) \to 0 . $$
Hiçbir ayırma ayrı kalmazsa $G(n, p_2)$'nin ayrıtları bütün büyük bileşenleri bir bileşende birleştirir.
:::

::: hint exr:gnp-evolution
Erdős ve Rényi, $c > 1/2$ ile $m \sim cn$ için $G(n, m)$'nin en büyük bileşeninin, $1 - G(c) = \frac{1}{2c} \sum_{k \ge 1} \frac{k^{k - 1}}{k!} (2c e^{-2c})^k$ olmak üzere, yaklaşık $G(c) \, n$ köşesi olduğunu gösterir. $G(n, p)$'de bu $p \approx 2c/n$'dir ve @prop:gnp-models önermeyi taşır. Toplam, $c$ yerine $2c$ ile @eq:gnp-tree-components gereğince, ağaç bileşenlerdeki köşelerin oranıdır. $t = 2c(1 - \beta)$ ile $t e^{-t} = 2c \, e^{-2c}$ olduğu kontrol edilir; bu, $G(c) = \beta(2c)$ verir. Onların yöntemi, @sec:gnp-sparse kısmındaki gibi ağaçları ve bir döngülü bileşenleri sayar ve geri kalan köşelerin bir bileşen oluşturduğunu gösterir. Keşif ise dev bileşeni doğrudan bulur ve tekliğini iki çalıştırmayla verir.
:::

::: hint exr:gnp-bt-paper
Makale, $M$ elemanlı sonlu bir $X$ kümesi ve $X$'in alt kümelerinden oluşan aşikâr olmayan artan bir $\mathcal{A}$ ailesiyle çalışır. $X_p$ rastgele alt kümesi her elemanı, birbirinden bağımsız olarak, $p$ olasılıkla alır ve $\mathbb{P}(X_p \in \mathcal{A})$'nın bir eşiği vardır. İspat, @lem:gnp-union lemmasındaki gibi bağımsız kopyaların birleşimidir. Çizgeler için $X$, $[n]$'nin $N$ ikilisinin kümesi, $X_p$, $G(n, p)$'nin ayrıt kümesi, $\mathcal{A}$ da $Q$ içindeki çizgelerin ayrıt kümelerinin kümesidir. İzomorfizma altında kapalılık gerekmez.
:::

::: solution exr:gnp-connected-compute
`rand.NewPCG(2026, 2)` üreteci ve $p$'nin üç değeri için sırayla `Scan(1000, ps, 1000, Connected, rng)` ile program aşağıdaki oranları verir.

| $c$ | kestirim | $e^{-e^{-c}}$ |
| --- | --- | --- |
| $-1$ | 0.057 | 0.066 |
| $0$ | 0.372 | 0.368 |
| $1$ | 0.688 | 0.692 |

Kestirimlerin standart hataları yaklaşık $0.008$, $0.015$ ve $0.015$'tir, dolayısıyla farklar 1000 örneğin gürültüsü içindedir. `TestConnectedScan` testi bu değerleri yazdırır ve her birinin limitten farkının 0.05'i aşmadığını kontrol eder.
:::

::: solution exr:gnp-lean-apply
`G(V, p)`, `SimpleGraph V` üzerindeki `binomialRandom V p` ölçüsüdür ve `setBer(Sym2.diagSetᶜ, p)` rastgele ikili kümesinden tanımlanır. `binomialRandom_apply` lemması, bir `S` kümesinin olasılığını her `e : Sym2 V` ikilisi için bir Bernoulli dağılımının çarpımıyla yazar. `Ber(¬ e.IsDiag, False, p)` dağılımı `¬ e.IsDiag` değerini `p` olasılıkla, `False` değerini ise öteki durumda verir. Demek ki, @def:gnp-model tanımındaki gibi, köşegendeki bir ikili hiçbir zaman ayrıt değildir ve öteki her ikili, birbirinden bağımsız olarak, `p` olasılıkla ayrıttır.

```lean
import Mathlib.Probability.Combinatorics.BinomialRandomGraph.Defs

open MeasureTheory ProbabilityTheory unitInterval SimpleGraph

variable {V : Type*} [Finite V] (p : I)

/-- The probability of a set of graphs, by `binomialRandom_apply`. -/
example [Countable V] (S : Set (SimpleGraph V)) :
    G(V, p) S = Measure.infinitePi (fun e : Sym2 V ↦ Ber(¬ e.IsDiag, False, p))
      ((fun G e ↦ e ∈ G.edgeSet) '' S) :=
  binomialRandom_apply p S
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
