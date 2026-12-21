---
title: Alt uzaylar
source: content/G1-topology/03-subspaces-products-quotients/01-spq-subspaces.md
source_hash: "b68b940c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3, bir metrik uzayın her $Y$ alt kümesine kendi açık kümelerini verir ve bunların, bütün uzayın $V$ açık kümelerinin $Y \cap V$ izleri olduğunu ispatlar (@prop:mtop-relatively-open). İz biçimi hiçbir metrik kullanmaz, bu yüzden her topolojik uzayda işe yarar.

::: definition def:spq-subspace (Alt uzay)
$X$ bir topolojik uzay olsun ve $A \subseteq X$ olsun. $A$ üzerindeki **alt uzay topolojisi** (subspace topology), $U$ kümesi $X$ içinde açık olmak üzere $U \cap A$ kümelerinin ailesidir. Bu topolojiyle $A$, $X$'in bir alt uzayıdır.
:::

::: lean def:spq-subspace
:::

Bu kümeler $A$ üzerinde bir topoloji oluşturur. $\varnothing \cap A$ ve $X \cap A$ kümeleri $\varnothing$ ve $A$'dır. Birleşimler ve sonlu kesişimler için,
$$ \bigcup_i (U_i \cap A) = \Big( \bigcup_i U_i \Big) \cap A , \qquad (U_1 \cap A) \cap (U_2 \cap A) = (U_1 \cap U_2) \cap A . $$
Topoloji $X$'e bağlıdır. $Y = [0, 1]$ içinde $[0, \tfrac12)$ kümesi, $(-\tfrac12, \tfrac12)$ kümesinin izi olarak açıktır, ama $\mathbb{R}$ içinde açık değildir (@fig:spq-subspace). $X$ bir metrik uzay olduğunda alt uzay topolojisinin açık kümeleri, N3'ün göreli açık kümeleridir. Bu yüzden $\mathbb{R}^n$'nin her alt kümesi, orada sahip olduğu topolojiyi korur.

::: figure fig:spq-subspace {fig=g1-spq-subspace width=0.95}
(a) Düzlemin açık bir $D$ dairesi, $A$ doğrusunu açık bir aralıkta keser ve bu aralık $A$ içinde açıktır. (b) $\mathbb{R}$'nin $Y = [0, 1]$ alt uzayında $[0, \tfrac12)$ kümesi, $(-\tfrac12, \tfrac12)$ kümesinin izi olarak açıktır.
:::

$A$'nın kapalı kümeleri, $F$ kümesi $X$ içinde kapalı olmak üzere $F \cap A$ kümeleridir, çünkü $A \setminus (U \cap A) = (X \setminus U) \cap A$. Kapanışlar da aynı biçimde davranır. $B \subseteq A$ için $B$'nin $X$ içindeki kapanışını $\overline{B}$ ile gösterelim. $\overline{B} \cap A$ kümesi $A$ içinde kapalıdır ve $B$'yi içerir. $A$ içinde kapalı olan ve $B$'yi içeren bir küme, $X$ içinde kapalı ve $B \subseteq F$ olan bir $F$ için $F \cap A$ biçimindedir, bu yüzden $\overline{B} \subseteq F$ olur. Demek ki $B$'nin $A$ içindeki kapanışı $\overline{B} \cap A$'dır. $\mathcal{B}$, $X$'in bir tabanı ise $B \in \mathcal{B}$ olmak üzere $B \cap A$ kümeleri $A$'nın bir tabanıdır, çünkü $U \cap A$ kümesi, $B \subseteq U$ olan $B \cap A$ kümelerinin birleşimidir.

Bazı alt uzaylarda yeni açık kümeler çıkmaz. $A$, $X$ içinde açıksa $U \cap A$ kümesi $X$'in iki açık kümesinin kesişimidir. Bu yüzden $A$'nın açık kümeleri, $X$'in $A$ içinde kalan açık kümeleridir. Aynı biçimde $A$, $X$ içinde kapalıysa $A$'nın kapalı kümeleri, $X$'in $A$ içinde kalan kapalı kümeleridir.

$\iota \colon A \to X$ içerme dönüşümü süreklidir, çünkü $\iota^{-1}(U) = U \cap A$. Alt uzay topolojisi $\iota$'nın başlangıç topolojisidir (@def:tmap-initial), yani $\iota$'yı sürekli yapan, $A$ üzerindeki en kaba topolojidir. Bu yüzden @thm:tmap-initial-universal onun evrensel özelliğini verir.

::: theorem thm:spq-subspace-universal (Bir alt uzaya giden dönüşümler)
$A$, $\iota \colon A \to X$ içerme dönüşümüyle $X$'in bir alt uzayı olsun. Bir $g \colon Z \to A$ dönüşümü, ancak ve ancak $\iota \circ g \colon Z \to X$ sürekli ise süreklidir.
:::

::: lean thm:spq-subspace-universal
:::

Teorem, sürekli kullandığımız iki kural verir. $f \colon X \to Y$ sürekliyse ve $A \subseteq X$ ise $f|_A = f \circ \iota$ kısıtlaması süreklidir. $f(X) \subseteq B \subseteq Y$ ise, değer kümesi $B$'ye daraltılmış $f$ dönüşümü süreklidir, çünkü bu dönüşümün $B$'nin içerme dönüşümüyle bileşkesi $f$'dir. Örneğin $x \mapsto (\cos x, \sin x)$ dönüşümü, $\mathbb{R}$'den düzlemin $S^1$ alt uzayına süreklidir, çünkü koordinatları süreklidir.

Alt uzay topolojisi, $A$ üzerinde evrensel özelliğe sahip tek topolojidir. $A$ üzerindeki bir $\mathcal{T}$ topolojisi bu özelliğe sahipse, özelliği $(A, \mathcal{T})$'nin birim dönüşümüne uygulayın: o zaman $\iota$, $\mathcal{T}$ için süreklidir, bu yüzden $\mathcal{T}$ alt uzay topolojisinden daha incedir. Şimdi özelliği, alt uzay topolojisiyle $A$'dan çıkan birim dönüşüme uygulayın: bu dönüşüm $(A, \mathcal{T})$ içine süreklidir, bu yüzden $\mathcal{T}$ daha kabadır.

Artık gömmeleri betimlemek kolaydır. @def:tmap-embedding gereğince, birebir bir $f \colon X \to Y$ dönüşümü, $f \colon X \to f(X)$ dönüşümü $f(X)$ alt uzayı üzerine bir homeomorfizma olduğunda bir gömmedir. Bu, ancak ve ancak $X$'in topolojisi $f$'nin başlangıç topolojisi ise sağlanır: $X$'in açık kümeleri, $V$ kümesi $Y$ içinde açık olmak üzere $f^{-1}(V)$ kümeleridir. $x \mapsto (x, 0)$ dönüşümü $\mathbb{R}$'yi düzleme gömer ve $\mathbb{R} \to \mathbb{R}$ biçimindeki her sürekli dönüşümün grafiği $\mathbb{R}$'nin bir kopyasıdır. @ex:tmap-wrap örneğindeki $w$ dönüşümü birebir ve süreklidir, ama $[0, \tfrac14)$ kümesi $[0, 1)$ içinde açıktır ve düzlemin hiçbir açık $V$ kümesi için $w^{-1}(V)$ değildir.

::: check chk:spq-subspaces
1. $\mathbb{R}$'nin bir alt kümesi olarak $A = \{ 0 \} \cup \{ 1/n : n \ge 1 \}$ üzerindeki alt uzay topolojisini bulun. Hangi noktalar açıktır?
2. $X$ aşikâr topolojiye sahip olsun. Bir $A$ alt uzayının topolojisi nedir?
3. $A = (0, 2) \cap \mathbb{Q}$, $\mathbb{R}$'nin bir alt uzayı olsun. $(0, 1] \cap \mathbb{Q}$ kümesi $A$ içinde açık mıdır? $A$ içinde kapalı mıdır?
:::
