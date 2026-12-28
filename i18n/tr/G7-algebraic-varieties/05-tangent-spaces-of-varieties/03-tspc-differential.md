---
title: "Diferansiyel"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/03-tspc-differential.md
source_hash: "3da4c263"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir morfizma için bir doğrusal dönüşüm

$\varphi : X \to Y$, $\varphi(p) = q$ olan, kuazi projektif varyetelerin bir morfizması olsun. $\varphi^* : \mathcal{O}_{Y,q} \to \mathcal{O}_{X,p}$ geri çekmesi $q$'da sıfır olan fonksiyonları $p$'de sıfır olan fonksiyonlara götürür. Demek ki $\mathfrak{m}_q$'yu $\mathfrak{m}_p$'nin içine ve $\mathfrak{m}_q^2$'yi $\mathfrak{m}_p^2$'nin içine götürür ve bir $\mathfrak{m}_q/\mathfrak{m}_q^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$ doğrusal dönüşümü verir.

::: definition def:tspc-differential (Diferansiyel) {lean="none: this library has only the matrix of partial derivatives as a linear map, not the map between the tangent spaces of the varieties"}
Bir $\varphi : X \to Y$ **morfizmanın diferansiyeli** (differential of a morphism), $p$'de, $\varphi^*$'ın $\mathfrak{m}_{\varphi(p)}/\mathfrak{m}_{\varphi(p)}^2 \to \mathfrak{m}_p/\mathfrak{m}_p^2$ dönüşümünün duali olan $d_p\varphi : T_pX \to T_{\varphi(p)}Y$ doğrusal dönüşümüdür. Türetmeler için bu, $D \mapsto D \circ \varphi^*$'dır.
:::

Koordinatlarda bildik matrisi elde ederiz. $X \subseteq \mathbb{A}^m$ ve $Y \subseteq \mathbb{A}^n$ afin ve $\varphi_j$ polinomlarıyla $\varphi = (\varphi_1, \dots, \varphi_n)$ olsun. $D_v$ türetmesi, $y_j$ koordinatının $\varphi_j$ geri çekmesini $d_p\varphi_j(v)$'ye götürür. Demek ki şu geçerlidir:
$$ d_p\varphi(v) = \big( d_p\varphi_1(v), \dots, d_p\varphi_n(v) \big) = \left( \frac{\partial \varphi_j}{\partial x_i}(p) \right) v . $$ {#eq:tspc-jacobian}
Tanım, bu vektörün $T_{\varphi(p)}Y$'nin içinde olduğunu ve $\varphi_j$ polinomlarının başka bir seçiminin $T_pX$ üzerinde aynı dönüşümü verdiğini gösterir. $Y = \mathbb{A}^1$ ve bir $f$ polinomu için yine @eq:tspc-linear-part içindeki $d_pf$'yi elde ederiz.

::: proposition prop:tspc-chain (Zincir kuralı) {lean="none: the Lean files define the differential of a list of polynomials, but Mathlib has no differential of a morphism of varieties on tangent spaces, which the chain rule needs"}
$\varphi : X \to Y$ ve $\psi : Y \to Z$ morfizmalar ve $p \in X$ olsun. O zaman şu geçerlidir:
$$ d_p(\psi \circ \varphi) = d_{\varphi(p)}\psi \circ d_p\varphi . $$
$X$'in birim dönüşümünün diferansiyeli $T_pX$'in birim dönüşümüdür. $\varphi$ bir izomorfizma ise $d_p\varphi$ bir izomorfizmadır. Sabit bir dönüşümün diferansiyeli $0$'dır.
:::

İspat kısadır ve @exr:tspc-chain alıştırmasıdır. Kapalı bir alt kümenin içerme dönüşümü için diferansiyel, önceki kısımdaki $T_pY \subseteq T_pX$ içerme dönüşümüdür.

::: proposition prop:tspc-product (Bir çarpımın teğet uzayı) {lean="none: Mathlib has no product of affine varieties with its ideal, so the tangent space of a product has no statement there"}
$p \in X$ ve $q \in Y$ olsun. İki izdüşümün diferansiyelleri şu izomorfizmayı verir:
$$ T_{(p,q)}(X \times Y) \cong T_pX \times T_qY . $$
:::

$X \subseteq \mathbb{A}^m$ ve $Y \subseteq \mathbb{A}^n$ için bu izomorfizma, $k^{m + n}$'nin alt uzaylarının bir eşitliğidir. İspat @exr:tspc-product alıştırmasıdır.

## Lifler

$F = \varphi^{-1}(q)$, $p$'den geçen lif olsun. $F$ üzerinde dönüşüm sabittir. Diferansiyeli $T_pF$'ye ne yapar?

::: proposition prop:tspc-fibre (Bir lifin teğet uzayı) {lean="none: Mathlib has no differential of a morphism of varieties and no ideal of a fibre, so this inclusion has no statement there"}
$\varphi : X \to Y$ bir morfizma, $p \in X$ ve $F = \varphi^{-1}(\varphi(p))$ olsun. O zaman $T_pF \subseteq \ker d_p\varphi$ olur.
:::

::: proof
$i : F \to X$ içerme dönüşümü olsun. $\varphi \circ i$ dönüşümü sabittir. Demek ki @prop:tspc-chain gereğince $d_p\varphi \circ d_pi$ diferansiyeli $0$'dır ve $d_pi$ içerme dönüşümünün görüntüsü $T_pF$'dir.
:::

İki uzay eşit olmayabilir. Lif bir varyetedir, dolayısıyla yalnızca $Y$ üzerindeki fonksiyonların geri çekmeleri değil, üzerinde sıfır olan bütün fonksiyonlar idealine aittir.

::: example ex:tspc-fibre (Lifler ve çekirdekler)
- $\varphi : \mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^2$ olsun. $0$ üzerindeki lif $0$ noktasıdır, dolayısıyla $T_0F = 0$'dır. $d_0\varphi$'nin matrisi, $(2t)$'nin $t = 0$'daki değeridir, yani $0$'dır. Demek ki çekirdek $k$'dir.
- $\operatorname{char} k = p > 0$ olsun. $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^p$ Frobenius dönüşümü bir birebir eşlemedir. Bütün lifleri birer noktadır. Ama $d(t^p) = pt^{p - 1} = 0$'dır, dolayısıyla diferansiyeli her noktada $0$'dır. Bu, onun bir izomorfizma olmadığının başka bir ispatıdır (@ex:avar-frobenius ile karşılaştırın).
- $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $(x, y) \mapsto xy$ olsun. $0$ üzerindeki lif iki eksenin birleşimidir. Orijinde teğet uzayı $k^2$'dir ve $d_0\varphi = 0$'dır. Burada iki uzay eşittir.
:::

Karakteristik $0$'da birinci durum özeldir: genel bir $q$ noktası üzerinde lif ile çekirdek uyuşur (@thm:tspc-generic-smooth).

Diferansiyel bir eğrinin nasıl parametrelendiğini de söyler. $\operatorname{char} k \ne 2$ olsun. $t \mapsto (t^2 - 1, t^3 - t)$ dönüşümü $y^2 = x^2 + x^3$ düğümlü eğrisinin üzerine gider ve $t = 1$ ile $t = -1$'in ikisi de orijine gider. $t$'deki diferansiyeli $(2t, 3t^2 - 1)$ sütunudur. $t = 1$'de bu $(2, 2)$, $t = -1$'de ise $(-2, 2)$'dir. Bunlar @ex:tspc-orders içindeki kesişen iki yayın yönleridir ve birlikte $T_0X = k^2$'yi gererler.

::: check chk:tspc-differential
1. $\mathbb{A}^2 \to \mathbb{A}^2$, $(x, y) \mapsto (x, xy)$'nin diferansiyelini her noktada bulun. Çekirdeğini lifin teğet uzayıyla karşılaştırın.
2. $\varphi : X \to Y$ bir morfizma ve $p \in X$, $d_p\varphi$'nin birebir olmadığı bir nokta olsun. $\varphi$, $Y$'nin kapalı bir alt kümesi üzerine bir izomorfizma olabilir mi?
3. $\mathrm{SL}_n(k) \to \mathrm{SL}_n(k)$, $A \mapsto A^2$ dönüşümünün $E$ birim matrisinde bir diferansiyeli vardır. Onu bulun.
:::
