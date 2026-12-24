---
title: Küçük kümeler ve Cᵏ dönüşümler
source: content/G9-differential-topology/01-sard-theorem/02-msrd-small-sets.md
source_hash: "4bd02a60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x \in \mathbb{R}^m$'nin Öklid normu için $|x|$ yazarız. Pürüzsüz manifoldlar arasındaki bir dönüşümün sınıfı, haritalardaki sınıfıdır.

## G4'ten aldıklarımız

Pürüzsüz bir manifoldun bir alt kümesinin her pürüzsüz haritadaki görüntüsü sıfır ölçülü ise bu alt küme [[measure-zero-manifold|sıfır ölçülüdür]] (@def:pou-measure-zero). Bunu denetlemek için bir atlas yeterlidir. G4'ten iki olgu yalnızca bir türev gerektirir.

1. $f \colon U \to \mathbb{R}^n$, bir $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde $C^1$ sınıfından olsun. $A \subseteq U$ sıfır ölçülü ise $f(A)$ da sıfır ölçülüdür (@prop:pou-measure-zero-invariant).
2. $f \colon M \to N$, $C^1$ sınıfından olsun ve $\dim M < \dim N$ olsun. O zaman $f(M)$, $N$ içinde sıfır ölçülüdür.

G4 ikinci olguyu pürüzsüz dönüşümler için ifade eder (@prop:pou-mini-sard). Haritalarda bu olgu, $C^1$ sınıfından her dönüşüm için birincisinden çıkar. $m < n$ olmak üzere $U \subseteq \mathbb{R}^m$ olsun. $U \times \mathbb{R}^{n-m}$ üzerindeki $G(x, y) = f(x)$ dönüşümü $C^1$ sınıfındandır ve $f(U)$, $\mathbb{R}^n$ içinde sıfır ölçülü olan $U \times \{0\}$ kümesinin görüntüsüdür.

## Dilimler

::: lemma lem:msrd-slices (Çok değişkende dilimler) {lean="none: a direct form of measure_prod_null of Mathlib"}
$r, q \geq 1$ olsun ve $S \subseteq \mathbb{R}^r \times \mathbb{R}^q$, kompakt kümelerin sayılabilir bir birleşimi olsun. Her $u \in \mathbb{R}^r$ için $S_u = \{ v : (u, v) \in S \}$ diliminin $\mathbb{R}^q$ içinde sıfır ölçülü olduğunu varsayalım. O zaman $S$, $\mathbb{R}^{r+q}$ içinde sıfır ölçülüdür.
:::

::: proof
$S$'nin bir alt kümesinin dilimleri, $S$'nin dilimlerinin alt kümeleridir. Bu yüzden $S$'nin kompakt olduğunu varsayabiliriz. $r = 1$ için iddia @lem:pou-fubini ile verilir. $r \geq 2$ olsun ve iddianın $r - 1$ için geçerli olduğunu varsayalım. $t \in \mathbb{R}$ için $S_t \subseteq \mathbb{R}^{r-1} \times \mathbb{R}^q$, $S$'nin birinci koordinatı $t$ olan dilimi olsun. Bu dilim kompakttır ve onun her dilimi $S$'nin bir dilimidir. O hâlde tümevarımla $S_t$ sıfır ölçülüdür. @lem:pou-fubini gereğince $S$ kümesi sıfır ölçülüdür.
:::

$\mathbb{R}^m$'nin bir açık kümesi, kapalı yuvarların sayılabilir bir birleşimidir. Dolayısıyla bir açık kümenin kapalı bir alt kümesi, kompakt kümelerin sayılabilir bir birleşimidir; sürekli bir dönüşüm altındaki görüntüsü de öyledir.

## Küplerin sayımı

::: lemma lem:msrd-cubes (Küplerin sayımı) {lean="none: Mathlib bounds the Hausdorff measure of the image under a Hölder map, and has no statement in this form"}
$m, n, k \geq 1$, $kn \geq m$ koşulunu sağlayan tam sayılar olsun. $A \subseteq \mathbb{R}^m$ sınırlı ve $f \colon A \to \mathbb{R}^n$ bir dönüşüm olsun. Her $\varepsilon > 0$ için öyle bir $\delta > 0$ bulunduğunu varsayalım ki şu sağlansın:
$$ |f(x) - f(y)| \leq \varepsilon |x - y|^k \qquad \text{bütün } x, y \in A \text{ için, yeter ki } |x - y| < \delta . $$ {#eq:msrd-cubes}
O zaman $f(A)$, $\mathbb{R}^n$ içinde sıfır ölçülüdür.
:::

::: proof
$A$, kenarı $L$ olan kapalı bir $Q$ küpünün içinde bulunsun. $\varepsilon > 0$ olsun ve $\delta$'yı varsayımdan alalım. $Q$'yu, kenarı $L/s$ olan $s^m$ kapalı küpe bölelim; burada $s$ o kadar büyüktür ki bu küplerin çapı olan $\sqrt{m} \, L/s$, $\delta$'dan küçüktür. $q$ küçük küplerden biri olsun. @eq:msrd-cubes eşitsizliği gereğince $f(A \cap q)$ kümesinin çapı en çok $d = \varepsilon (\sqrt{m} \, L)^k s^{-k}$ olur. O hâlde bu küme, kenarı $2d$ ve hacmi $(2d)^n$ olan kapalı bir küpün içindedir. Böylece $f(A)$, toplam hacmi en çok şu kadar olan küplerle örtülür:
$$ s^m \cdot (2\varepsilon)^n (\sqrt{m} \, L)^{kn} s^{-kn} \leq (2\varepsilon)^n (\sqrt{m} \, L)^{kn} , $$
çünkü $m - kn \leq 0$. Burada $\varepsilon$ keyfîdir. O hâlde $f(A)$ sıfır ölçülüdür.
:::

@fig:msrd-cubes düzlemdeki sayımı gösterir. Varsayım yalnızca parçalar üzerinde gereklidir: $A$'nın sınırlı kümelerin sayılabilir bir birleşimi olması ve bu kümelerin her birinin kendi $\delta$ sayılarının bulunması yeterlidir.

::: figure fig:msrd-cubes {fig=g9-msrd-cubes width=0.95}
Kenarı $1/s$ olan karelerden oluşan bir ızgarada bir $A$ kümesi ve işaretli karelerin doğru üzerindeki görüntüleri. Her görüntünün uzunluğu en çok bir sabit çarpı $\varepsilon/s^2$ kadardır. Bütün $s^2$ kare işaretli olsa bile toplam en çok bu sabit çarpı $\varepsilon$ olur.
:::

::: pitfall pit:msrd-one-epsilon (Bir sabit yeterli değildir)
$[0, 1]^m$'nin özdeşlik dönüşümü $|f(x) - f(y)| \leq 1 \cdot |x - y|$ eşitsizliğini sağlar. Burada $k = 1$ ve $n = m$, dolayısıyla $kn = m$ olur. Ama görüntünün hacmi $1$'dir. Hacim yalnızca her $\varepsilon$'a izin verildiği için $0$ olur.
:::

$kn > m$ ise bir sabit yeterlidir, çünkü $s^{m-kn}$ çarpanı $0$'a gider. G4'teki ispat bu fazlalığı kullanmıştı.

::: check chk:msrd-small-sets
1. $A = \{ 1/j : j \geq 1 \} \subseteq \mathbb{R}$ ve $f(1/j) = 1/j^2$ olsun. @lem:msrd-cubes içindeki varsayım $k = 1$ için doğru mudur?
2. @lem:msrd-slices içindeki $S$ kümesi neden keyfî bir kümeden fazlası olmalıdır? İspat kompakt kümeleri nerede kullanır?
3. Uzunluğu $1$ olan bir doğru parçası, ızgaranın kenarı $1/s$ olan karelerinden, sabit bir çarpan farkıyla, kaç tanesiyle kesişebilir? Bu durumda doğru parçasından doğruya bir dönüşüm için $|f(x) - f(y)|$ üzerindeki hangi sınır yeterlidir?
:::
