---
title: "Refleksiflik ve zayıf kompaktlık"
source: content/N7-functional-analysis/07-weak-topologies/06-wtop-reflexive.md
source_hash: "0a724193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Banach-Alaoglu teoremi bir dual uzayda kompaktlık verir. $X$'in kendisinin kapalı birim yuvarı için, $J \colon X \to X^{**}$ kanonik gömmesi soruyu, $X^*$'ın duali olan ikinci duale taşır. Bu kısım, $\overline{B}_X$'in, ancak ve ancak $X$ refleksif (@def:refl-reflexive) ise zayıf kompakt olduğunu gösterir.

## Goldstine teoremi

$X^{**}$'ın zayıf-yıldız topolojisi, $f \in X^*$ olmak üzere $\xi \mapsto \xi(f)$ dönüşümlerinin başlangıç topolojisidir. $J(X)$ üzerinde bu dönüşümler $J x \mapsto f(x)$'tir. Demek ki $J$, zayıf topolojiyle $X$'ten, $X^{**}$'ın zayıf-yıldız topolojisiyle $J(X)$ üzerine bir homeomorfizmadır. Bu anlamda $X$'in zayıf topolojisi, $X^{**}$'ın zayıf-yıldız topolojisinin $X$'e kısıtlanmışıdır. $X$'in $X^{**}$ içinde bu topolojiye göre, hatta yuvarlarla bile, yoğun olduğunu **Goldstine teoremi** (Goldstine's theorem) söyler.

::: theorem thm:wtop-goldstine (Goldstine teoremi)
$X$ bir normlu uzay olsun. $J(\overline{B}_X)$ kümesi, $X^{**}$'ın zayıf-yıldız topolojisine göre $\overline{B}_{X^{**}}$ içinde yoğundur.
:::

::: proof
$D$, $J(\overline{B}_X)$'in $X^{**}$ içindeki zayıf-yıldız kapanışı olsun. $J(\overline{B}_X)$ dışbükey olduğundan ve toplama ile skalerle çarpma zayıf-yıldız sürekli olduğundan $D$ dışbükeydir. $\overline{B}_{X^{**}}$ zayıf-yıldız kapalı olduğundan $D \subseteq \overline{B}_{X^{**}}$ olur. Bir $\xi \in \overline{B}_{X^{**}}$'ın $D$'de olmadığını varsayın. @eq:wtop-separation sonucunu $X^*$ normlu uzayının $X^{**}$ dual uzayına, $D$ kümesine ve $\xi$ noktasına uygulayın. Bu, şu koşulu sağlayan bir $f \in X^*$ verir:
$$ \xi(f) > \sup_{\eta \in D} \eta(f) \ge \sup_{x \in \overline{B}_X} f(x) = \lVert f \rVert . $$
Ama $\xi(f) \le \lVert \xi \rVert \lVert f \rVert \le \lVert f \rVert$'tir. Demek ki $D = \overline{B}_{X^{**}}$ olur.
:::

::: lean thm:wtop-goldstine
:::

Bölüm 6'nın Helly lemması (@lem:refl-helly), teoremin sonlu bir biçimidir. $\xi$'ye, her seferinde sonlu çoklukta fonksiyonel üzerinde, normda küçük bir kayıpla, $X$'in bir noktasıyla yaklaşır ve fonksiyonellerin bu sonlu kümeleri $X^{**}$'ın @eq:wtop-basic-star temel komşuluklarını verir.

@eq:wtop-sums-c0 içindeki $s_n$ toplamları teoremi örnekler. $c_0$'ın ikinci duali $\ell^\infty$'dur (@prop:refl-c0-bidual) ve $b \in \ell^\infty$ ile $a \in \ell^1 = c_0^*$'ın eşleşmesi $\sum_k a_k b_k$'dir. Demek ki @eq:wtop-sums-c0, $\ell^\infty$ içinde $J s_n \to \mathbf{1} = (1, 1, \ldots)$ zayıf-yıldız yakınsamasını söyler. $\mathbf{1}$ noktası $\overline{B}_{\ell^\infty}$ içindedir ve $c_0$ içinde değildir. @fig:wtop-goldstine içindeki resim yaklaşımı gösteriyor.

::: figure fig:wtop-goldstine {fig=n7-wtop-goldstine width=0.95}
Solda: $c_0$'ın birim yuvarının, ilk $n$ yerde $1$ yüksekliğinde çubuklar olarak çizilen $s_1$, $s_4$ ve $s_{12}$ noktaları ve kesikli bir doğru olarak $\ell^\infty$'un $\mathbf{1}$ sabit dizisi. Sağda: $s_n$'nin $a_k = 2^{-k}$ ile eşleşmeleri; bunlar $\mathbf{1}$ ile $a$'nın eşleşmesi olan $\sum_k a_k = 1$'e yakınsar.
:::

## Yuvarın zayıf kompaktlığı

::: theorem thm:wtop-reflexive-ball (Refleksiflik ve yuvar)
$X$ bir Banach uzayı olsun.

1. $X$, ancak ve ancak $\overline{B}_X$ zayıf kompakt ise refleksiftir.
2. $X$ refleksif ise $X$ içindeki her sınırlı dizinin zayıf yakınsak bir alt dizisi vardır.
:::

::: proof
$X$ refleksif olsun, yani $J(X) = X^{**}$ olsun. O zaman $J$, zayıf topolojiyle $X$'ten, zayıf-yıldız topolojisiyle $X^{**}$ üzerine bir homeomorfizmadır. @prop:hahn-bidual-isometry gereğince $\overline{B}_X$'i $\overline{B}_{X^{**}}$ üzerine gönderir. $\overline{B}_{X^{**}}$ kümesi, $X^*$'a uygulanan @thm:wtop-alaoglu gereğince zayıf-yıldız kompakttır. Demek ki $\overline{B}_X$ zayıf kompakttır.

Tersine, $\overline{B}_X$ zayıf kompakt olsun. O zaman $J(\overline{B}_X)$ zayıf-yıldız kompakttır ve zayıf-yıldız topolojisi Hausdorff olduğundan zayıf-yıldız kapalıdır. @thm:wtop-goldstine gereğince $\overline{B}_{X^{**}}$ içinde zayıf-yıldız yoğundur da. Demek ki $J(\overline{B}_X) = \overline{B}_{X^{**}}$ olur ve her $\xi \in X^{**}$'ın bir katı $\overline{B}_{X^{**}}$ içinde olduğundan $J$ örtendir.

2\. madde için, $(x_n)$ sınırlı olsun ve $Y$, $x_n$'lerin gerdiği uzayın kapanışı olsun. $x_n$'lerin rasyonel katsayılı bileşimleri $Y$ içinde yoğundur, dolayısıyla $Y$ ayrılabilirdir. @thm:refl-subspace gereğince refleksiftir. Demek ki $Y^{**} = J_Y(Y)$ ayrılabilirdir ve @prop:hahn-dual-separable gereğince $Y^*$ ayrılabilirdir. Ayrılabilir $Y^*$ uzayına uygulanan @prop:wtop-sequential gereğince, $Y^{**} = (Y^*)^*$ içindeki sınırlı $(J_Y x_n)$ dizisinin, $y \in Y$ olmak üzere bir $J_Y y$'ye zayıf-yıldız yakınsayan bir alt dizisi vardır. Demek ki her $g \in Y^*$ için $g(x_{n_k}) \to g(y)$ olur. Her $f \in X^*$'ın $Y$'ye kısıtlaması bir $g \in Y^*$'dır, dolayısıyla $X$ içinde $x_{n_k} \rightharpoonup y$ olur.
:::

::: lean thm:wtop-reflexive-ball
:::

Demek ki $1 < p < \infty$ olan $\ell^p$ ve $L^p[0, 1]$ içinde ve her Hilbert uzayında, sınırlı bir dizinin zayıf yakınsak bir alt dizisi vardır. $c_0$, $\ell^1$ ve $C[0, 1]$ içinde yuvar zayıf kompakt değildir, çünkü bu uzaylar refleksif değildir (@thm:refl-not-reflexive). $c_0$ içinde $(s_n)$ dizisinin zayıf yakınsak hiçbir alt dizisi yoktur: bir $s$ zayıf limiti her $k$ için $s_k = \lim_n e_k(s_n) = 1$ koşulunu sağlardı.

2\. maddenin karşıtı da geçerlidir. Bir Banach uzayının bir $A$ alt kümesinin, ancak ve ancak $A$ içindeki her dizinin $A$'nın bir noktasına zayıf yakınsayan bir alt dizisi varsa zayıf kompakt olduğunu **Eberlein-Šmulian teoremi** (Eberlein-Šmulian theorem) söyler [@brezis2011, Bölüm 3]. Sınırlı bir küme üzerindeki zayıf topoloji metriklenebilir olmak zorunda olmadığından ispatı daha zordur.

## Doğrudan yöntem

$\mathbb{R}^m$'nin kapalı ve sınırlı bir kümesi üzerindeki sürekli bir fonksiyonun bir minimumu vardır. Refleksif bir uzayda, zayıf kompaktlık ve @cor:wtop-lower-semicontinuous aynısını dışbükey fonksiyonlar için verir. Bu, varyasyonlar hesabının doğrudan yöntemidir.

::: proposition prop:wtop-direct-method (Doğrudan yöntem)
$X$ refleksif bir Banach uzayı, $A \subseteq X$ boş olmayan, kapalı ve dışbükey bir küme ve $\varphi \colon A \to \mathbb{R}$ dışbükey ve sürekli olsun. $A$ sınırlı değilse, $A$ içinde $\lVert x \rVert \to \infty$ iken $\varphi(x) \to \infty$ olsun. O zaman $\varphi$'nin $A$ üzerinde bir minimumu vardır.
:::

::: proof
$m = -\infty$ olmasına izin vererek $m = \inf_A \varphi$ olsun ve $\varphi(x_n) \to m$ olan $x_n \in A$ alın. $(x_n)$ dizisi sınırlıdır: $A$ sınırlı değilse, $\lVert x_n \rVert \to \infty$ olan bir alt dizi boyunca $\varphi(x_n) \to \infty$ olurdu. @thm:wtop-reflexive-ball gereğince bir alt dizi bir $x$'e zayıf yakınsar. @cor:wtop-lower-semicontinuous gereğince $x \in A$ ve $\varphi(x) \le \liminf_k \varphi(x_{n_k}) = m$ olur. Demek ki $m$ sonludur ve $\varphi(x) = m$'dir.
:::

::: lean prop:wtop-direct-method
:::

Büyüme koşulu, N2'nin [[coercive-function|koersif]] olma koşuludur. $a \in X$ için $\varphi(x) = \lVert x - a \rVert$ fonksiyonu dışbükey ve süreklidir ve sonsuzda büyür. Demek ki refleksif bir uzayda boş olmayan her kapalı dışbükey $A$ kümesinin $a$'ya en yakın bir noktası vardır. Refleksif olmayan $C[0, 1]$ içinde @prop:refl-no-nearest, bir fonksiyona en yakın noktası olmayan kapalı bir alt uzay verir.

::: check chk:wtop-reflexive
1. @thm:wtop-goldstine içinde $X$ sonlu boyutlu olsun. Teorem ne söyler?
2. $\ell^1$'in $(e_n)$ dizisinin zayıf yakınsak bir alt dizisi var mıdır? $\overline{B}_{\ell^1}$ zayıf kompakt mıdır?
3. $\ell^2$ üzerinde $\varphi(x) = \lVert x \rVert^2 - 2 x_1$ olsun. Minimumunu ve ona ulaşılan noktayı bulun.
:::
