---
title: Doğrunun bağlantılı alt kümeleri
source: content/N3-real-analysis/06-connectedness/02-mcon-intervals.md
source_hash: "42ba3349"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, bir $S \subseteq \mathbb{R}$ kümesine, $x, y \in S$ ve $x < z < y$ olduğunda her zaman $z \in S$ oluyorsa dışbükey demişti. @cor:int-image-interval sonrasında, bu özelliği taşıyan boş olmayan kümelerin tam olarak @def:reals-interval tanımındaki aralıklar olduğunu göstermişti. Burada bunların aynı zamanda bağlantılı kümeler olduğunu bulacağız.

::: theorem thm:mcon-intervals (Doğrunun bağlantılı kümeleri)
$\mathbb{R}$'nin boş olmayan bir alt kümesi, ancak ve ancak bir aralıksa bağlantılıdır.
:::

::: proof
*Bağlantılı kümeler aralıktır.* $A \subseteq \mathbb{R}$ bağlantılı olsun. $x, y \in A$ ve $x < z < y$ olacak şekilde bir $z$ alın. $z \notin A$ ise $(-\infty, z)$ ve $(z, \infty)$ açık kümeleri $A$'yı ayırır: bunlar ayrıktır, $A$'yı örterler ve $x$ ile $y$'yi içerirler. Demek ki $z \in A$ ve $A$ bir aralıktır.

*Aralıklar bağlantılıdır.* $I$ bir aralık olsun ve $(U, V)$, $I$ alt uzayının bir ayrışımı olsun. $a \in U$ ve $b \in V$ alın. $b < a$ ise $U$ ile $V$'nin adlarını değiştirin, böylece $a < b$ olur. O zaman $[a, b] \subseteq I$. Şunu tanımlayın:
$$ S = \{ t \in [a, b] : [a, t] \subseteq U \} . $$
$S$ kümesi $a$'yı içerir ve $b$ ile üstten sınırlıdır, bu yüzden @def:reals-supremum gereğince bir $s$ supremumu vardır ve $a \le s \le b$. Dolayısıyla $s \in I$ ve $s$, $U$'da ya da $V$'dedir. $U$ ve $V$, $I$ içinde açık olduğundan öyle bir $\varepsilon > 0$ vardır ki $[a, b]$'nin $(s - \varepsilon, s + \varepsilon)$ içindeki noktalarının hepsi $s$ ile aynı kümede yer alır. @fig:mcon-supremum-proof içindeki resim iki durumu gösterir.

*$s \in U$ durumu.* O zaman $b \in V$ olduğundan $s < b$. @prop:reals-sup-approx gereğince $t > s - \varepsilon$ olacak şekilde bir $t \in S$ vardır ve böylece $[a, t] \subseteq U$. $s' = \min(s + \varepsilon/2, b)$ olmak üzere $[t, s']$ aralığının noktaları $(s - \varepsilon, s + \varepsilon)$ içinde yer alır, dolayısıyla $U$'dadır. Demek ki $[a, s'] \subseteq U$ ve $s' \in S$. Ama $s' > s$ ve $s$, $S$'nin bir üst sınırıdır.

*$s \in V$ durumu.* O zaman $a \in U$ olduğundan $s > a$. @prop:reals-sup-approx gereğince $s - \varepsilon < t \le s$ olacak şekilde bir $t \in S$ vardır. $t \in S$ olduğundan $t$ noktası $U$'dadır. $t \in [a, b] \cap (s - \varepsilon, s + \varepsilon)$ olduğundan $t$, $V$'dedir. Ama $U$ ve $V$ ayrıktır.

İki durum da imkânsızdır, bu yüzden $I$'nın bir ayrışımı yoktur.
:::

::: lean thm:mcon-intervals
:::

::: figure fig:mcon-supremum-proof {fig=n3-mcon-supremum-proof width=0.85}
İspatın iki durumu. $a$'dan $s$'ye giden kalın doğru parçası, $U$ içinde yer alan $S$ kümesidir. Üstte: $s \in U$ ise $s$ çevresindeki bir aralık $U$ içinde kalır ve $S$, $s$'nin ötesine geçer. Altta: $s \in V$ ise $s$ çevresindeki bir aralık $V$ içinde kalır ve $S$ ile kesişir.
:::

İspat, $\mathbb{R}$'nin tamlığını supremum aracılığıyla kullandı. $\mathbb{Q}$ içindeki aynı $S$ kümesinin $\mathbb{Q}$ içinde bir supremumu olmayabilir ve @ex:mcon-not-connected, $\mathbb{Q}$'nun $\sqrt 2$ noktasında bir ayrışımını bulmuştu.

Özel olarak $\mathbb{R}$ bağlantılıdır. Böylece @prop:mcon-two-values gereğince $\mathbb{R}$'nin hem açık hem kapalı olan alt kümeleri yalnızca $\emptyset$ ve $\mathbb{R}$'dir. Tek bir nokta, $[a, a]$ aralığıdır ve bağlantılıdır.

Ara değer teoremi artık her bağlantılı uzayda geçerlidir. İspat yalnızca tanımı kullanır, supremum kullanmaz.

::: corollary cor:mcon-ivt (Ara değer teoremi)
$X$ bağlantılı bir metrik uzay ve $f \colon X \to \mathbb{R}$ sürekli olsun. $x, y \in X$ ise ve $c$, $f(x)$ ile $f(y)$ arasındaysa, bir $z \in X$ için $f(z) = c$ olur.
:::

::: proof
$f$'nin $c$ değerini almadığını varsayın. Şu kümeleri ele alın:
$$ U = f^{-1}\big( (-\infty, c) \big) , \qquad V = f^{-1}\big( (c, \infty) \big) $$
@thm:mcont-open-preimage gereğince bunlar açıktır, ayrıktır ve $X$'i örter. Biri $x$'i, öbürü $y$'yi içerir. Yalnızca $c = f(x)$ ya da $c = f(y)$ ise böyle olmaz, ama o zaman $c$ zaten $f$'nin bir değeridir. Böylece $(U, V)$, $X$'in bir ayrışımıdır ve bu imkânsızdır.
:::

::: lean cor:mcon-ivt
:::

@thm:mcon-intervals gereğince bağlantılı olan $X = [a, b]$ alındığında bu sonuç, N1'deki @thm:intermediate-value teoremidir. N1 ispatının işi artık aralıklar teoremindedir ve sonucun kendisi ters görüntülerle yapılan kısa bir akıl yürütmedir.

Bu sonuç, bağlantılılık olmadan geçersizdir. $X = \{ x \in \mathbb{Q} : 0 \le x \le 2 \}$ üzerinde $f(x) = x^2$ sürekli fonksiyonu $0$ ve $4$ değerlerini alır, ama $2$ değerini almaz.

::: check chk:mcon-intervals
1. Bu kümelerden hangileri bağlantılıdır: $\{ 0 \}$, $\mathbb{Q} \cap [0, 1]$, $[0, 1] \setminus \{ \tfrac12 \}$, $\mathbb{R} \setminus \mathbb{Q}$?
2. @thm:mcon-intervals ispatında $s$ neden $I$'nın bir noktasıdır?
3. $f \colon [0, 1] \to \mathbb{R}$ sürekli olsun ve $f(0) = -1$, $f(1) = 1$ olsun. @cor:mcon-ivt sonucunu kullanarak bir $x$ için $f(x) = 0$ olduğunu gösterin.
:::
