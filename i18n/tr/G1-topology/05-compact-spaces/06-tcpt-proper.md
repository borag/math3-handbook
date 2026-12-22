---
title: Has dönüşümler
source: content/G1-topology/05-compact-spaces/06-tcpt-proper.md
source_hash: "4227594a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli bir dönüşüm kompakt kümeleri kompakt kümelere gönderir. Bazı dönüşümler de kompakt kümeleri geri kompakt kümelere çeker. Bu dönüşümler, kompakt uzaylar arasındaki dönüşümlere çok benzer davranır.

::: definition def:tcpt-proper (Has dönüşüm)
Her $K \subseteq Y$ kompakt kümesi için $f^{-1}(K)$ kompakt ise, sürekli bir $f \colon X \to Y$ dönüşümüne **has dönüşüm** (proper map) denir.
:::

::: lean def:tcpt-proper
:::

Bazı örnekler:

- Kompakt bir uzaydan bir Hausdorff uzayına giden sürekli bir dönüşüm hastır. $K$ kapalı olduğu için $f^{-1}(K)$ kümesi kapalıdır ve kompakt bir uzayın kapalı bir alt kümesi kompakttır.
- $X$ uzayının kapalı bir $F$ alt kümesinin içerme dönüşümü hastır, çünkü $F \cap K$, $K$ içinde kapalıdır.
- Derecesi en az $1$ olan bir $p \colon \mathbb{R} \to \mathbb{R}$ polinom dönüşümü hastır. $|x| \to \infty$ iken $|p(x)| \to \infty$ olur. Bu yüzden sınırlı bir kümenin ters görüntüsü sınırlıdır ve kapalı bir kümenin ters görüntüsü kapalıdır.
- Sabit bir $\mathbb{R} \to \mathbb{R}$ dönüşümü has değildir. $x \mapsto e^x$ dönüşümü de has değildir: $[0, 1]$ aralığının ters görüntüsü $(-\infty, 0]$ olur.

@fig:tcpt-proper, has olan bir dönüşümle has olmayan bir dönüşümü karşılaştırır.

::: figure fig:tcpt-proper {fig=g1-tcpt-proper width=0.9}
Solda: $x^3 - x$ fonksiyonunun grafiği. Dikey eksendeki $[-1, 1]$ aralığının ters görüntüsü, yatay eksende işaretli, sınırlı ve kapalı bir kümedir. Sağda: $\arctan x$ fonksiyonunun grafiği. $[-2, 2]$ aralığının ters görüntüsü bütün doğrudur ve kompakt değildir.
:::

::: proposition prop:tcpt-proper-closed (Has dönüşümler kapalıdır)
$f \colon X \to Y$ has olsun ve $Y$ yerel kompakt bir Hausdorff uzayı olsun. O zaman $f$ bir kapalı dönüşümdür.
:::

::: proof
$C \subseteq X$ kapalı olsun ve $y$, $f(C)$ kümesinin kapanışında bir nokta olsun. $y \in U \subseteq K$ olacak biçimde $U$ açık ve $K$ kompakt alın. $C \cap f^{-1}(K)$ kümesi kompakt $f^{-1}(K)$ kümesi içinde kapalıdır, bu yüzden kompakttır. Görüntüsü $f(C) \cap K$ kompakttır, bu yüzden $Y$ içinde kapalıdır. $y$ noktasını içeren her $W$ açık kümesi, $y$ noktasını içeren $W \cap U$ açık kümesini verir. Bu küme $f(C)$ ile $K$ içinde bir noktada kesişir. Demek ki $y$, $f(C) \cap K$ kümesinin kapanışındadır ve bu kapanış $f(C) \cap K$ kümesinin kendisidir. Buradan $y \in f(C)$ olur ve $f(C)$ kapalıdır.
:::

::: lean prop:tcpt-proper-closed
:::

Bir nokta kompakt olduğundan, has bir dönüşümün $f^{-1}(y)$ lifleri kompakttır. Karşıtı doğru değildir. $\arctan \colon \mathbb{R} \to \mathbb{R}$ dönüşümü birebirdir, bu yüzden her lifin en çok bir noktası vardır, ama has değildir. Kapalı da değildir: görüntüsü $(-\pi/2, \pi/2)$ kapalı değildir. @exr:tcpt-closed-fibres alıştırması, lifleri kompakt olan kapalı bir dönüşümün has olduğunu gösterir. Yani güzel uzaylarda has dönüşümler, lifleri kompakt olan kapalı dönüşümlerdir.

Has dönüşümler tek nokta kompaktlaştırmasına da uyar. Sürekli bir $f \colon X \to Y$ dönüşümü, $f^*(\infty) = \infty$ olacak biçimde $f^* \colon X^* \to Y^*$ dönüşümüne genişler. $X$ ve $Y$ yerel kompakt Hausdorff uzayları olduğunda, $f^*$ ancak ve ancak $f$ has ise süreklidir, çünkü $\infty$ noktasını içeren açık kümeler kompakt kümelerin tümleyenleridir. Sözle söylersek, has bir dönüşüm sonsuza giden noktaları sonsuza giden noktalara gönderir.

::: check chk:tcpt-proper
1. $(x, y) \mapsto x^2 + y^2$ ile verilen $\mathbb{R}^2 \to \mathbb{R}$ dönüşümü has mıdır? $(x, y) \mapsto x$ dönüşümü has mıdır?
2. İki has dönüşümün bileşkesinin has olduğunu gösterin.
3. Bir homeomorfizmanın has olduğunu gösterin.
:::
