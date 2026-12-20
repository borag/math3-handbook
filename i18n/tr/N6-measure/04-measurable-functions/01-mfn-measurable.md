---
title: Ölçülebilir dönüşümler
source: content/N6-measure/04-measurable-functions/01-mfn-measurable.md
source_hash: "9a10935c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:mfn-opening içindeki merdivenin basamaklarını ölçmek için $f$ fonksiyonunun iki yükseklik arasında kaldığı kümeleri ölçmemiz gerekir. Bu kısım bunu ister ve bu tür kümelerden birkaçının yeterli olduğunu gösterir.

## Çözümlü bir örnek

$[0, 3)$ üzerinde tanımlı $f$ fonksiyonu $[0, 1)$ üzerinde $1$, $[1, 2)$ üzerinde $3$ ve $[2, 3)$ üzerinde $2$ değerini alsın. Bir $B$ yükseklik kümesi için [[preimage|ters görüntü]] $f^{-1}(B) = \{x : f(x) \in B\}$, değeri $B$ içinde kalan parçaların birleşimidir. Yani $f^{-1}([2, 5]) = [1, 3)$, $f^{-1}(\{1\}) = [0, 1)$ ve $f^{-1}((3.5, 4)) = \emptyset$. Her ters görüntü, üç parçanın $8$ birleşiminden biridir ve her biri bir Borel kümesidir.

$\{f > t\} = f^{-1}((t, \infty))$ kümeleri daha azdır:
$$ \{f > t\} = \begin{cases} [0, 3) & t < 1, \\ [1, 3) & 1 \le t < 2, \\ [1, 2) & 2 \le t < 3, \\ \emptyset & t \ge 3. \end{cases} $$
Bunlar parçaların her birleşimini doğrudan vermez ama diğerleri küme işlemleriyle elde edilir. Örneğin $f^{-1}(\{1\}) = \{f > 0\} \setminus \{f > 1\}$ ve $f^{-1}(\{2\}) = [2, 3) = \{f > 1\} \setminus \{f > 2\}$. Şimdi bunun her zaman işlediğini göstereceğiz.

## Ölçülebilir dönüşümler

::: definition def:mfn-measurable (Ölçülebilir dönüşüm)
$(X, \mathcal{A})$ ve $(Y, \mathcal{B})$ birer ölçülebilir uzay olsun. Her $B \in \mathcal{B}$ için $f^{-1}(B) \in \mathcal{A}$ ise $f : X \to Y$ dönüşümüne **ölçülebilir dönüşüm** (measurable map) denir. $Y = \mathbb{R}$ ve Borel kümeleri alındığında $f$'ye ölçülebilir fonksiyon deriz. $X$, Borel kümeleri $\mathcal{B}(X)$ ile birlikte bir topolojik uzaysa ve $Y = \mathbb{R}$ ise $f$'ye **Borel ölçülebilir** (Borel measurable) denir.
:::

Demek ki ölçülebilirlik iki σ-cebire bağlıdır. $X$ üzerindeki σ-cebir kuvvet kümesiyse her dönüşüm ölçülebilirdir. σ-cebir $\{\emptyset, X\}$ ise yalnızca sabit gerçek fonksiyonlar ölçülebilirdir. $E \subseteq X$ kümesinin [[indicator-function|gösterge fonksiyonu]] $\mathbf{1}_E$, ancak ve ancak $E \in \mathcal{A}$ ise ölçülebilirdir: ters görüntüleri $\emptyset$, $E$, $E^c$ ve $X$'tir.

En çok kullandığımız olgu, ters görüntülerin bir σ-cebirin işlemlerine uymasıdır:
$$ f^{-1}(Y \setminus B) = X \setminus f^{-1}(B), \qquad f^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n f^{-1}(B_n) . $$
Bu yüzden her $f : X \to Y$ dönüşümü için $\{B \subseteq Y : f^{-1}(B) \in \mathcal{A}\}$ ailesi $Y$ üzerinde bir σ-cebirdir. Bu, en çok kullandığımız testi verir.

::: proposition prop:mfn-test-sets (Üreteçler yeterlidir)
$f : X \to Y$ ölçülebilir uzaylar arasında bir dönüşüm olsun ve $Y$'nin alt kümelerinden oluşan bir $\mathcal{C}$ ailesi için $\mathcal{B} = \sigma(\mathcal{C})$ olsun. O zaman $f$ ancak ve ancak her $C \in \mathcal{C}$ için $f^{-1}(C) \in \mathcal{A}$ ise ölçülebilirdir. Özel olarak, $f : X \to \mathbb{R}$ fonksiyonu ancak ve ancak her rasyonel $t$ için $\{f > t\} \in \mathcal{A}$ ise ölçülebilirdir. Aynısı $\{f > t\}$ yerine $\{f \ge t\}$, $\{f < t\}$ ya da $\{f \le t\}$ alındığında da geçerlidir.
:::

::: proof
$\mathcal{D} = \{B : f^{-1}(B) \in \mathcal{A}\}$ ailesi $Y$ üzerinde bir σ-cebirdir. $\mathcal{C}$'yi içeriyorsa @def:salg-generated gereğince $\sigma(\mathcal{C}) = \mathcal{B}$'yi de içerir. Gerçek fonksiyonlar için, rasyonel $t$ ile $(-\infty, t]$ yarı doğruları @prop:salg-borel-generators gereğince $\mathcal{B}(\mathbb{R})$'yi üretir. Tümleyenleri olan $(t, \infty)$ aralıkları aynı σ-cebiri üretir. Yani $\{f > t\}$ kümeleri yeterlidir, $\{f \le t\}$ kümeleri de öyle. Diğer iki biçim için $\{f \ge t\} = \bigcap_{k} \{f > t - 1/k\}$ ve $\{f < t\} = \{f \ge t\}^c$ olduğuna, tersine $\{f > t\} = \bigcup_k \{f \ge t + 1/k\}$ olduğuna dikkat edin.
:::

@fig:mfn-preimage testi iki değişkenli bir fonksiyon için gösterir. $\{f > t\}$ kümesi, grafiğin $t$ yüksekliğinin üstünde kaldığı düzlem parçasıdır. Sürekli bir $f$ için bu küme, bir seviye eğrisinin içindeki açık bölgedir.

::: figure fig:mfn-preimage {fig=n6-mfn-preimage width=0.95}
Solda: $f(x, y) = e^{-(x^2 + 2y^2)} + 0.6 e^{-((x - 1.8)^2 + y^2)/0.3}$ fonksiyonunun $y = 0$ doğrusu boyunca grafiği ve onu kesen $t = 0.5$ yüksekliği. Sağda: düzlemde $\{f > 0.5\}$ kümesi, yani $f = 0.5$ seviye eğrisinin içi. Burada iki parçadan oluşur.
:::

## Sürekli ve monoton fonksiyonlar

::: proposition prop:mfn-continuous-borel (Sürekli dönüşümler Borel ölçülebilirdir)
$X$ ve $Y$ Borel σ-cebirleriyle birer topolojik uzay olsun. Her sürekli $f : X \to Y$ dönüşümü ölçülebilirdir. Her monoton $f : \mathbb{R} \to \mathbb{R}$ fonksiyonu Borel ölçülebilirdir.
:::

::: proof
$U \subseteq Y$ açık bir küme ise $f^{-1}(U)$, $X$ içinde açıktır, dolayısıyla bir Borel kümesidir. Açık kümeler $\mathcal{B}(Y)$'yi üretir, bu yüzden @prop:mfn-test-sets uygulanır. $f$ artansa ve $f(x) > t$ ise her $y \ge x$ için $f(y) > t$ olur. Yani $\{f > t\}$ boş küme, bütün $\mathbb{R}$ ya da $(a, \infty)$ veya $[a, \infty)$ biçiminde bir yarı doğrudur. Bunların her biri bir Borel kümesidir. $f$ azalansa $-f$ kullanın: $\{-f > t\} = \{f < -t\}$ kümeleri aynı testle sonucu verir.
:::

Demek ki N1'deki [[continuous-function|sürekli fonksiyonlar]] Borel ölçülebilirdir. Artan bir fonksiyon sonsuz sayıda noktada sıçrayabilir ve yine de Borel ölçülebilir olabilir.

Ölçülebilir dönüşümler, sürekli dönüşümler gibi bileşkelenir.

::: proposition prop:mfn-composition (Bileşkeler)
$f : X \to Y$ ve $g : Y \to Z$ ölçülebilir uzaylar arasında ölçülebilir dönüşümler olsun. O zaman $g \circ f : X \to Z$ ölçülebilirdir. Özel olarak, $f : X \to \mathbb{R}$ ölçülebilir ve $g : \mathbb{R} \to \mathbb{R}$ Borel ölçülebilir ise $g \circ f$ ölçülebilirdir.
:::

::: proof
Ölçülebilir bir $C \subseteq Z$ için $g^{-1}(C)$ kümesi $Y$ içinde ölçülebilirdir ve $(g \circ f)^{-1}(C) = f^{-1}(g^{-1}(C))$ kümesi $X$ içinde ölçülebilirdir.
:::

Yani $f$ ölçülebilirse $|f|$, $f^2$, $e^f$ ve $\arctan f$ de ölçülebilirdir.

$\mathbb{R}^n$ içine giden dönüşümler koordinatlarına indirgenir. $F = (f_1, \dots, f_n) : X \to \mathbb{R}^n$ dönüşümü ancak ve ancak her $f_i$ ölçülebilirse $\mathcal{B}(\mathbb{R}^n)$ için ölçülebilirdir. Bir yön, her koordinatın sürekli $\pi_i$ izdüşümüyle $f_i = \pi_i \circ F$ olmasından gelir. Diğer yön için, $(a_1, b_1] \times \dots \times (a_n, b_n]$ kutuları @prop:salg-dyadic gereğince $\mathcal{B}(\mathbb{R}^n)$'yi üretir ve böyle bir kutunun $F^{-1}$ altındaki ters görüntüsü $\bigcap_i \{a_i < f_i \le b_i\}$ kümesidir.

::: check chk:mfn-measurable
1. $X = \{1, 2, 3, 4\}$ kümesi $\{\emptyset, \{1, 2\}, \{3, 4\}, X\}$ σ-cebiriyle verilsin. $f = \mathbf{1}_{\{1\}}$, $g = 5 \cdot \mathbf{1}_{\{3, 4\}}$ ve $h(x) = x$ fonksiyonlarından hangileri ölçülebilirdir?
2. $\mathbb{R}$ üzerinde $f(x) = x^2$ için $\{f > t\}$ kümelerini bulun ve her birinin bir Borel kümesi olduğunu kontrol edin.
3. $E \subseteq \mathbb{R}$ Borel olmayan bir küme olsun. $\mathbf{1}_E$ Borel ölçülebilir mi? $\mathbf{1}_E - \mathbf{1}_E$ Borel ölçülebilir mi?
:::
