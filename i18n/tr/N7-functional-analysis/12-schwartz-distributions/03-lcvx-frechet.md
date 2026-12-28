---
title: "Fréchet uzayları"
source: content/N7-functional-analysis/12-schwartz-distributions/03-lcvx-frechet.md
source_hash: "bf3adf00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G1, $C(\mathbb{R})$'nin gerçek fonksiyonları üzerinde, $p_k$ yarı normlarından tam bir metrik buldu (@exr:fsp-metric-r). Karmaşık fonksiyonlar için gerçek ve sanal kısımları alın. Aynı formül her sayılabilir aile için işler.

::: theorem thm:lcvx-frechet-metric (Sayılabilir bir aile bir metrik verir)
$X$, ailesi yarı normların bir $p_1, p_2, \ldots$ dizisi olan yerel dışbükey bir uzay olsun ve şöyle tanımlayalım:
$$ d(x, y) = \sum_{k \ge 1} 2^{-k} \min \big( 1, p_k(x - y) \big) . $$ {#eq:lcvx-metric}

1. $d$, $X$ üzerinde $d(x + z, y + z) = d(x, y)$ olan bir metriktir.
2. $d$ metriği ailenin topolojisini verir.
3. Bir $(x_j)$ dizisi, ancak ve ancak her $k$ için $i, j \to \infty$ iken $p_k(x_i - x_j) \to 0$ ise $d$ için bir Cauchy dizisidir.
:::

::: proof
Madde 1. Her terim en çok $2^{-k}$'dir ve $d$ yalnızca $x - y$'ye bağlıdır. $p_k(-z) = p_k(z)$ olduğundan $d(x, y) = d(y, x)$ olur. $d(x, y) = 0$ ise her $k$ için $p_k(x - y) = 0$, dolayısıyla $x = y$ olur. $t \mapsto \min(1, t)$ artan olduğundan ve $a, b \ge 0$ için $\min(1, a + b) \le \min(1, a) + \min(1, b)$ olduğundan üçgen eşitsizliği terim terim geçerlidir.

Madde 2. $\varepsilon > 0$ olsun ve $2^{-N} < \varepsilon/2$ olan bir $N$ seçin. $\max_{k \le N} p_k(y - x) < \varepsilon/2$ ise şu geçerlidir:
$$ d(x, y) < \sum_{k \le N} 2^{-k} \frac{\varepsilon}{2} + \sum_{k > N} 2^{-k} < \frac{\varepsilon}{2} + 2^{-N} < \varepsilon . $$
Demek ki her $B_d(x, \varepsilon)$ yuvarı $x$'te bir temel küme içerir. Tersine, $U(x; p_{k_1}, \dots, p_{k_m}; r)$, $r \le 1$ olan bir temel küme olsun ve $K = \max_i k_i$ olsun. $d(x, y) < 2^{-K} r$ ise, $k \le K$ için toplamın yalnızca $k$-inci terimi bile $\min(1, p_k(y - x)) < r \le 1$ verir, dolayısıyla $p_k(y - x) < r$ olur. Demek ki $B_d(x, 2^{-K} r)$ yuvarı temel kümenin içindedir.

Madde 3. $x$ ve $y$ yerine $x_i$ ve $x_j$ ile aynı iki kestirim, $d(x_i, x_j) \to 0$ olmasının ancak ve ancak her $p_k(x_i - x_j) \to 0$ ise geçerli olduğunu gösterir.
:::

::: lean thm:lcvx-frechet-metric
:::

Metrik bir norm değildir, çünkü $X$'in tamamında $d \le 1$'dir. $p_k$ yerine $\max_{j \le k} p_j$ almak aynı topolojiyi ve artan bir aile verir.

::: definition def:lcvx-frechet (Fréchet uzayı)
Bir **Fréchet uzayı** (Fréchet space), topolojisi yarı normların bir $p_1, p_2, \ldots$ dizisinden gelen ve tam olan yerel dışbükey bir uzaydır; tam olması şu demektir: her $k$ için $i, j \to \infty$ iken $p_k(x_i - x_j) \to 0$ olan her $(x_j)$ dizisi $X$ içinde yakınsar.
:::

::: lean def:lcvx-frechet
:::

@thm:lcvx-frechet-metric gereğince bir Fréchet uzayı, ötelemelerle değişmeyen @eq:lcvx-metric metriğiyle tam bir metrik uzaydır.

::: example ex:lcvx-frechet-spaces (Fréchet uzayları)
1. Yalnız kendi normuyla her Banach uzayı.
2. $p_k$ yarı normlarıyla $C(\mathbb{R})$. @eq:lcvx-metric metriği, gerçek ve sanal kısımlara uygulanan @exr:fsp-metric-r gereğince tamdır.
3. $q_k$ normlarıyla $C^\infty[0, 1]$. @exr:lcvx-smooth-complete alıştırması tam olduğunun ispatını ister.
4. $p_n(x) = |x_n|$ ile $\mathbb{R}^{\mathbb{N}}$. Bir Cauchy dizisi her koordinatta yakınsar, dolayısıyla yakınsar. @cor:lcvx-no-norm gereğince bu Fréchet uzayının sürekli bir normu yoktur.
:::

## Baire teoremi uygulanır

Bir Fréchet uzayı tam bir metrik uzaydır, dolayısıyla Baire teoremi (@thm:baire-category) onda geçerlidir.

::: theorem thm:lcvx-frechet-baire (Fréchet uzaylarında açık dönüşüm ve Banach-Steinhaus)
$X$ ve $Y$, $(p_k)$ ve $(q_l)$ aileleriyle Fréchet uzayları olsun.

1. $X$'ten $Y$ üzerine sürekli bir doğrusal $T$ dönüşümü açık kümeleri açık kümelere gönderir. Demek ki sürekli, doğrusal ve birebir örten bir $T : X \to Y$ dönüşümünün tersi süreklidir.
2. $T_j : X \to Y$, her $x \in X$ için $T_j x$ yakınsayacak biçimde sürekli doğrusal dönüşümler olsun. O zaman $T x = \lim_j T_j x$ sürekli bir doğrusal dönüşümdür. Her $l$ için öyle bir $C$ ve bir $k$ vardır ki bütün $j$ ve $x$'ler için $q_l(T_j x) \le C \max_{i \le k} p_i(x)$ olur.
:::

::: lean thm:lcvx-frechet-baire
:::

Bölüm 5'in ispatları yuvarların yerine temel kümelerle aynen yürür ve onları yinelemiyoruz. @thm:omap-open-mapping teoreminin ispatında 1. adım, $0$'da dışbükey ve dengeli bir $V$ temel kümesi için, $Y$'de Baire teoremini $n \, T(V)$ kümelerinin kapanışlarına uygular. 2\. adım yalnızca $X$'in tamlığını kullanır. 2\. madde için
$$ F_n = \{ x \in X : q_l(T_j x) \le n \text{, her indis için: } j \} $$
kümeleri kapalıdır ve $X$'i örter. Baire teoremi gereğince bunlardan biri bir temel küme içerir ve bu, @thm:baire-uniform-boundedness teoremindeki gibi, sınırı verir.

G1, N7'nin $C(K)$'yi Banach uzayının temel bir örneği yapacağına ve N7'nin ana teoremlerinin arkasında Baire teoreminin bulunacağına söz vermişti. @thm:lcvx-frechet-baire, $C(\mathbb{R})$, $C^\infty[0, 1]$ ve sonraki kısmın uzayları için, bu teoremlerin Fréchet uzaylarındaki biçimlerinin arkasında da aynı teoremin bulunduğunu gösterir.

::: check chk:lcvx-frechet
1. @eq:lcvx-metric metriğiyle $\mathbb{R}^{\mathbb{N}}$'de $x = (1, 1, 1, \ldots)$ için ve $x = (0, 5, 0, 0, \ldots)$ için $d(0, x)$'i hesaplayın.
2. $x_j = (j, 0, 0, \ldots)$ dizisinin $\mathbb{R}^{\mathbb{N}}$'de yakınsak bir alt dizisi var mıdır? Dizi metriğe göre sınırlı mıdır?
3. $C(\mathbb{R})$'de $g_j(x) = x/j$ yakınsar mı? Limitini bulun.
:::
