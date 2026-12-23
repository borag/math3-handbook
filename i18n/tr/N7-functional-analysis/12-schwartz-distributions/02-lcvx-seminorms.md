---
title: "Yarı normlar ve yerel dışbükey uzaylar"
source: content/N7-functional-analysis/12-schwartz-distributions/02-lcvx-seminorms.md
source_hash: "5eee7590"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 12.1'in $p_k$ fonksiyonları, biri dışında bir normun bütün özelliklerini taşır: sıfırdan farklı bir vektörün değeri $0$ olabilir.

::: definition def:lcvx-seminorm (Yarı norm)
Karmaşık (ya da gerçek) bir $X$ vektör uzayı üzerinde bir **yarı norm** (seminorm), şu koşulları sağlayan bir $p : X \to [0, \infty)$ fonksiyonudur:
$$ p(x + y) \le p(x) + p(y) \quad \text{ve} \quad p(\lambda x) = |\lambda| \, p(x) \qquad (x, y \in X , \ \lambda \in \mathbb{C}) . $$
$X$ üzerindeki yarı normlardan oluşan bir $\mathcal{P}$ ailesine, her $x \ne 0$ için $p(x) \ne 0$ olan bir $p \in \mathcal{P}$ varsa ayırıcı denir.
:::

::: lean def:lcvx-seminorm
:::

Kısım 4.2 yarı normlarla karmaşık Hahn-Banach teoreminde karşılaştı. Her yarı norm için $p(0) = 0$ ve $|p(x) - p(y)| \le p(x - y)$ olur ve çekirdeği $\{ x : p(x) = 0 \}$ bir alt uzaydır. Sonlu sayıda yarı normun maksimumu bir yarı normdur.

## Bir yarı norm ailesinin topolojisi

$\mathcal{P}$, $X$ üzerinde bir yarı norm ailesi olsun. $x \in X$, sonlu sayıda $p_1, \dots, p_k \in \mathcal{P}$ ve $r > 0$ için şöyle tanımlayalım:
$$ U(x; p_1, \dots, p_k; r) = \{ y \in X : \max_{i \le k} p_i(y - x) < r \} . $$ {#eq:lcvx-basic}
Her $x \in G$ için $x$'teki bir @eq:lcvx-basic kümesi $G$'nin içindeyse $G \subseteq X$ kümesine açık deyin. $x$'teki iki @eq:lcvx-basic kümesinin ikisi de, listelerin birleşimi ve küçük olan yarıçapla kurulan bir üçüncüsünü içerir. @eq:lcvx-basic kümesinin bir $y$ noktası için, $s = \max_i p_i(y - x)$ olmak üzere, $U(y; p_1, \dots, p_k; r - s)$ bu kümenin içindedir. Demek ki açık kümeler bir topoloji oluşturur ve @eq:lcvx-basic kümeleri açıktır.

@fig:lcvx-seminorms içindeki resim $\mathbb{R}^2$ üzerinde iki yarı norm gösteriyor. $p_1(x) = |x_1|$ için $p_1 < 1$ kümesi bir şerittir, çünkü $p_1$, $x_2$ ekseni üzerinde sıfırdır. $p_2(x) = \frac12 (|x_1| + |x_2|)$ için küme bir kare, $\max(p_1, p_2)$ için ise bir altıgendir.

::: figure fig:lcvx-seminorms {fig=n7-lcvx-seminorms width=0.95}
Solda: $|x_1| < 1$ olan şerit. Ortada: $\frac12 (|x_1| + |x_2|) < 1$ olan kare. Sağda: iki eşitsizliğin de geçerli olduğu küme. Her küme dışbükeydir ve $0$'a göre simetriktir.
:::

::: definition def:lcvx-locally-convex (Yerel dışbükey uzay)
Bir **topolojik vektör uzayı** (topological vector space), $X \times X \to X$ toplamasının ve $\mathbb{C} \times X \to X$ (ya da $\mathbb{R} \times X \to X$) skalerle çarpmasının sürekli olduğu bir Hausdorff topolojisi taşıyan karmaşık (ya da gerçek) bir vektör uzayıdır. Bir **yerel dışbükey uzay** (locally convex space), ayırıcı bir $\mathcal{P}$ yarı norm ailesi ve $\mathcal{P}$'nin topolojisiyle birlikte karmaşık (ya da gerçek) bir $X$ vektör uzayıdır.
:::

::: lean def:lcvx-locally-convex
:::

Yerel dışbükey bir uzay bir topolojik vektör uzayıdır. $x \ne y$ için $p(x - y) > 0$ olan bir $p \in \mathcal{P}$ seçin. O zaman $r = \frac12 p(x - y)$ ile $U(x; p; r)$ ve $U(y; p; r)$ ayrıktır. İşlemler süreklidir, çünkü şunlar geçerlidir:
$$ p((x + y) - (x_0 + y_0)) \le p(x - x_0) + p(y - y_0) , $$
$$ p(\lambda x - \lambda_0 x_0) \le |\lambda - \lambda_0| \, \big( p(x_0) + p(x - x_0) \big) + |\lambda_0| \, p(x - x_0) . $$
Bir dizi için $x_j \to x$ olması, ancak ve ancak her $p \in \mathcal{P}$ için $p(x_j - x) \to 0$ ise geçerlidir. Her @eq:lcvx-basic kümesi dışbükeydir; ad buradan gelir.

::: example ex:lcvx-spaces (Yerel dışbükey uzaylar)
1. $\{ \lVert \cdot \rVert \}$ ailesiyle bir normlu uzay.
2. Kısım 12.1'in $p_k$ yarı normlarıyla $C(\mathbb{R})$. Topolojisi, G1'in kompakt yakınsama topolojisidir.
3. Kısım 12.1'in $q_k$ normlarıyla $C^\infty[0, 1]$.
4. Bütün gerçek dizilerin, gerçek skalerlerle ve $p_n(x) = |x_n|$ ile alınan $\mathbb{R}^{\mathbb{N}}$ uzayı. Bir dizi ancak ve ancak her koordinatı yakınsıyorsa yakınsar, dolayısıyla bu, çarpım topolojisidir.
5. Bir $X$ normlu uzayı için, $f \in X^*$ olmak üzere $x \mapsto |f(x)|$ yarı normları zayıf topolojiyi (@def:wtop-weak), $X^*$ üzerindeki $f \mapsto |f(x)|$ yarı normları ise zayıf-yıldız topolojiyi (@def:wtop-weak-star) verir.
:::

## Sürekli doğrusal dönüşümler

::: proposition prop:lcvx-continuity (Yarı normlarla süreklilik)
$X$ ve $Y$, $\mathcal{P}$ ve $\mathcal{Q}$ aileleriyle yerel dışbükey uzaylar olsun ve $T : X \to Y$ doğrusal olsun. Aşağıdakiler denktir.

1. $T$ süreklidir.
2. $T$, $0$'da süreklidir.
3. Her $q \in \mathcal{Q}$ için, şu eşitsizliği sağlayan bir $C$ sabiti ve sonlu sayıda $p_1, \dots, p_k \in \mathcal{P}$ vardır:
$$ q(T x) \le C \max_{i \le k} p_i(x) \qquad (x \in X) . $$ {#eq:lcvx-bound}
:::

::: proof
1\. madde 2. maddeyi verir. 2\. maddeyi varsayın ve $q \in \mathcal{Q}$ olsun. $\{ y : q(y) < 1 \}$'in ters görüntüsü bir $U(0; p_1, \dots, p_k; r)$ kümesini içerir. $m = \max_i p_i(x)$ olsun. $m > 0$ ise, $t = r/(2 m)$ ile $t x$ bu kümededir, dolayısıyla $q(T x) < 1/t = 2 m / r$ olur. $m = 0$ ise her $t > 0$ için $q(T x) < 1/t$, dolayısıyla $q(T x) = 0$ olur. Bu, $C = 2/r$ ile @eq:lcvx-bound eşitsizliğidir.

3\. maddeyi varsayın ve $U(T x; q_1, \dots, q_l; r)$ bir temel küme olsun. $q_1, \dots, q_l$ için @eq:lcvx-bound sınırlarını ortak bir $C > 0$ sabiti ve ortak bir $p_1, \dots, p_k$ listesiyle yazın. $\max_i p_i(y - x) < r/C$ ise her $j$ için $q_j(T y - T x) < r$ olur. Demek ki $T$, $x$'te süreklidir.
:::

::: lean prop:lcvx-continuity
:::

Demek ki $X$ üzerinde bir $f$ doğrusal fonksiyoneli, ancak ve ancak bir $C$ ve bazı $p_i \in \mathcal{P}$'ler için $|f(x)| \le C \max_{i \le k} p_i(x)$ ise süreklidir. Aynı akıl yürütme, $X$ üzerinde bir $q$ yarı normunun ancak ve ancak $q \le C \max_{i \le k} p_i$ ise sürekli olduğunu gösterir. $X$ üzerindeki sürekli doğrusal fonksiyoneller $X'$ dualini oluşturur.

## Hahn-Banach teoremi

Kısım 4.6'nın ispatları normu tek bir yerde kullanır: açık ve dışbükey bir kümenin içindeki bir yuvar, kümenin ölçerini sınırlar. Bir temel küme aynı işi görür.

::: theorem thm:lcvx-hahn-banach (Yerel dışbükey bir uzayda Hahn-Banach teoremi)
$X$, $\mathcal{P}$ ailesiyle yerel dışbükey bir uzay olsun.

1. $M$, $X$'in bir alt uzayı olsun ve $g$, $M$ üzerinde, $p_1, \dots, p_k \in \mathcal{P}$ olmak üzere $x \in M$ için $|g(x)| \le C \max_{i \le k} p_i(x)$ olan bir doğrusal fonksiyonel olsun. O zaman $g$'nin, $X$ üzerinde aynı sınırı sağlayan bir $f \in X'$ genişlemesi vardır.
2. $A$, $X$'in boş olmayan kapalı ve dışbükey bir alt kümesi olsun ve $x_0 \notin A$ olsun. O zaman $\sup_{x \in A} \operatorname{Re} f(x) < \operatorname{Re} f(x_0)$ olan bir $f \in X'$ vardır.
3. Her $x \ne 0$ için $f(x) \ne 0$ olan bir $f \in X'$ vardır.
:::

::: proof
Madde 1. $C \max_i p_i$ fonksiyonu $X$ üzerinde bir yarı normdur. @thm:hahn-complex gereğince $g$'nin, $X$ üzerinde $|f| \le C \max_i p_i$ olan doğrusal bir $f$ genişlemesi vardır ve @prop:lcvx-continuity gereğince $f \in X'$ olur.

Madde 2. Önce $V$, $0 \in V$ ve $x_0 \notin V$ olan açık ve dışbükey bir küme olsun. @lem:hahn-point-open lemmasının ispatı, $X$ gerçek bir uzay olarak alındığında, iki değişiklikle burada da geçerlidir. $V$, bir yuvar yerine bir $U(0; p_1, \dots, p_k; r)$ temel kümesini içerir, dolayısıyla ölçer için $p_V \le \max_i p_i / r$ olur. Ayrıca $V$ açık olduğundan $V = \{ p_V < 1 \}$'dir. O ispattaki gerçek $F$ fonksiyoneli için $F \le p_V$, dolayısıyla $|F| \le \max_i p_i / r$ olur ve $x \in V$ için $F(x) < F(x_0)$'dır. O zaman $f(x) = F(x) - i F(i x)$, $X'$ içindedir ve $\operatorname{Re} f = F$'dir.

Şimdi $A$ kapalı olsun ve $0 \in A$ olacak biçimde öteleyin. $U(x_0; p_1, \dots, p_k; \eta) \cap A = \emptyset$ olan $p_1, \dots, p_k$ ve $\eta > 0$ vardır. $W = U(0; p_1, \dots, p_k; \eta)$ olsun. O zaman $V = A + W$ açık ve dışbükeydir, $0$'ı içerir ve $x_0$'ı içermez. İlk adım, $a \in A$ ve $w \in W$ için $\operatorname{Re} f(a) + \operatorname{Re} f(w) < \operatorname{Re} f(x_0)$ olan bir $f$ verir. $f \ne 0$ ve $W$ yutucu olduğundan $s = \sup_W \operatorname{Re} f > 0$ ve $\sup_A \operatorname{Re} f \le \operatorname{Re} f(x_0) - s$ olur.

Madde 3. $p(x) > 0$ olan bir $p \in \mathcal{P}$ seçin ve 1. maddeyi $M = \mathbb{C} x$'e ve $|g(t x)| = p(t x)$ olan $g(t x) = t \, p(x)$'e uygulayın.
:::

::: lean thm:lcvx-hahn-banach
:::

## Sürekli normu olmayan bir uzay

::: corollary cor:lcvx-no-norm (Sürekli normu olmayan bir uzay)
$\mathbb{R}^{\mathbb{N}}$ üzerinde hiçbir norm çarpım topolojisine göre sürekli değildir. Demek ki hiçbir norm çarpım topolojisini vermez.
:::

::: proof
$\lVert \cdot \rVert$ sürekli bir norm olsun. @prop:lcvx-continuity önermesinden sonraki açıklama gereğince bir $C$ ve bir $N$ için $\lVert x \rVert \le C \max_{n \le N} |x_n|$ olur. $e_{N + 1}$ birim vektörü için $\max_{n \le N} |(e_{N + 1})_n| = 0$, dolayısıyla $\lVert e_{N + 1} \rVert = 0$ olur; bu, bir norm için yanlıştır. Topolojiyi veren bir norm o topolojiye göre süreklidir, dolayısıyla hiçbir norm onu vermez.
:::

::: lean cor:lcvx-no-norm
:::

Aynı ispat, $[-k, k]$ üzerinde sıfır olan sıfırdan farklı bir $g$ ile, $C(\mathbb{R})$ için de işler. $C^\infty[0, 1]$ uzayının sürekli normları, yani $q_k$'ler, vardır, ama yine de hiçbir norm topolojisini vermez (@exr:lcvx-smooth-no-norm).

::: check chk:lcvx-seminorms
1. $p(x) = |x_1 - x_2|$, $\mathbb{R}^2$ üzerinde bir yarı norm mudur? $p < 1$ kümesini betimleyin.
2. $C(\mathbb{R})$ üzerinde $T g(x) = g(2 x)$ dönüşümünün sürekli olduğunu bir @eq:lcvx-bound sınırıyla gösterin.
3. $C(\mathbb{R})$ üzerinde $g \mapsto \int_0^5 g(x) \, dx$ fonksiyoneli sürekli midir? $C$'yi ve yarı normu verin.
:::
