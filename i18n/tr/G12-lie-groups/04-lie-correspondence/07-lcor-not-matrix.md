---
title: "Matris grubu olmayan bir grup"
source: content/G12-lie-groups/04-lie-correspondence/07-lcor-not-matrix.md
source_hash: "16e5fe01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ado teoremi gereğince sonlu boyutlu her Lie cebiri bir matris cebiridir. Şimdi bağlantılı bir Lie grubunun bir matris grubu olmayabileceğini gösteriyoruz.

Kutupsal ayrışım (@thm:gsub-polar) gereğince her $g \in SL(2, \mathbb{R})$, yalnız bir $R(\theta)$ dönmesi ve izi $0$ olan yalnız bir $X$ simetrik matrisi ile $R(\theta)e^X$'tir ve $(R(\theta), X) \mapsto R(\theta)e^X$ bir difeomorfizmadır. $X$ matrisleri, açık bir diske difeomorf olan bir düzlem oluşturur. Demek ki $SL(2, \mathbb{R})$, $S^1 \times \mathbb{R}^2$'ye, yani açık bir dolu simide difeomorftur (@fig:lcor-sl2). Evrensel örtü grubu $\mathbb{R} \times \mathbb{R}^2$'ye difeomorftur ve örtünün çekirdeği, $0 \le \theta \le 2\pi$ olmak üzere $\theta \mapsto R(\theta)$'nın yükseltmesinin bitiş noktasının ürettiği $\mathbb{Z}$'dir.

::: figure fig:lcor-sl2 {fig=g12-lcor-sl2 width=1.0}
(a) Açık bir dolu simit olarak $SL(2, \mathbb{R})$. Ortadaki çember dönmelerin grubudur. (b) Evrensel örtü grubunun bir parçası, sonsuz bir dolu silindir olarak. Eksen üzerindeki işaretli noktalar $I$'nın üzerindedir. Bunlar örtünün çekirdeğidir ve simidin çevresinde bir tur, bir adım yukarı çıkar.
:::

::: theorem thm:lcor-not-matrix ($SL(2, \mathbb{R})$'nin evrensel örtü grubu bir matris grubu değildir) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
$p \colon \widetilde G \to SL(2, \mathbb{R})$ evrensel örtü olsun ve herhangi bir $n \ge 1$ için $F \colon \widetilde G \to GL(n, \mathbb{C})$ sürekli bir homomorfizma olsun. O zaman $F$, $\ker p \cong \mathbb{Z}$ üzerinde aşikârdır. Demek ki $F$ birebir değildir ve $\widetilde G$, hiçbir $n$ için, bir Lie grubu olarak $GL(n, \mathbb{C})$'nin bir Lie alt grubuna izomorf değildir.
:::

Fikir, $F$'nin ikinci bir betimlemesinin olmasıdır. Diferansiyeli $\mathfrak{sl}(2, \mathbb{C})$'ye genişler ve orada grup basit bağlantılıdır ve bir matris grubudur.

::: proof
@thm:gexp-continuous-smooth gereğince $F$ homomorfizması pürüzsüzdür. $\widetilde G$'nin cebirini $dp$ ile $\mathfrak{sl}(2, \mathbb{R})$ ile özdeşleştirin ve $\varphi = dF \colon \mathfrak{sl}(2, \mathbb{R}) \to \mathfrak{gl}(n, \mathbb{C})$ olsun. Şunu alın:
$$ \varphi_{\mathbb{C}}(X + iY) = \varphi(X) + i\varphi(Y) , \qquad X, Y \in \mathfrak{sl}(2, \mathbb{R}) . $$
Bu, $\mathfrak{sl}(2, \mathbb{C})$ üzerinde karmaşık doğrusal bir dönüşümdür. Parantezleri korur, çünkü $\varphi_{\mathbb{C}}([Z, Z']) = [\varphi_{\mathbb{C}}(Z), \varphi_{\mathbb{C}}(Z')]$ eşitliğinin iki tarafı da karmaşık çift doğrusaldır ve gerçek $Z$ ve $Z'$ için uyuşur.

$SL(2, \mathbb{C})$ grubu basit bağlantılıdır (@ex:lcor-integrate). @thm:lcor-integrate gereğince $\varphi_{\mathbb{C}}$ dönüşümü, gerçek Lie gruplarının bir $\Phi \colon SL(2, \mathbb{C}) \to GL(n, \mathbb{C})$ homomorfizmasına integrallenir. $j \colon SL(2, \mathbb{R}) \to SL(2, \mathbb{C})$ içerme dönüşümü olsun. Bağlantılı $\widetilde G$ grubundan çıkan $\Phi \circ j \circ p$ ve $F$ homomorfizmalarının diferansiyeli aynıdır, yani $\varphi$'dir. Demek ki $F = \Phi \circ j \circ p$'dir ve $F$, $\ker p$ üzerinde aşikârdır. $\ker p$ aşikâr olmadığından $F$ birebir değildir.
:::

İspat, $\mathfrak{sl}(2, \mathbb{R})$'nin sonlu boyutlu her temsilinin $SL(2, \mathbb{R})$'ye integrallendiğini gösterir, oysa bu grup basit bağlantılı değildir. $SL(2, \mathbb{R})$'nin ilmekleri $SL(2, \mathbb{C})$ içinde bir noktaya büzülebilir.

::: check chk:lcor-not-matrix
1. İspat, $SL(2, \mathbb{C})$'nin, $SL(2, \mathbb{R})$'de bulunmayan hangi özelliğini kullanır?
2. $U(n)$'nin evrensel örtü grubu bir matris grubu mudur?
3. $\widetilde G$'nin cebirinin sadık bir temsili var mıdır?
:::
