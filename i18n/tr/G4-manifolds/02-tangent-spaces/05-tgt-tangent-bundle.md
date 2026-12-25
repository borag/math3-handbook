---
title: Teğet demet
source: content/G4-manifolds/02-tangent-spaces/05-tgt-tangent-bundle.md
source_hash: "553e1fde"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$M$'nin her noktasının kendi teğet uzayı vardır. Bölüm 5'in konusu olan bir vektör alanı, her noktada bir teğet vektör seçer ve biz bunu ne zaman pürüzsüz biçimde yaptığını söylemek istiyoruz. Bunun için bütün teğet uzayları tek bir manifoldda toplarız: teğet demet.

## Küme ve haritaları

::: definition def:tgt-tangent-bundle (Teğet demet)
Pürüzsüz bir $M$ manifoldunun teğet uzaylarının ayrık birleşimine, $\pi \colon TM \to M$, $\pi(p, v) = p$ izdüşümüyle birlikte, $M$'nin **teğet demet**i (tangent bundle) denir:
$$ TM = \bigsqcup_{p \in M} T_pM = \{ (p, v) : p \in M , \ v \in T_pM \} , $$
burada $\pi^{-1}(p)$ lifi, $T_pM$ teğet uzayıdır.
:::

::: lean def:tgt-tangent-bundle
:::

$p$ açıkça belli olduğunda çoğu zaman $(p, v)$ yerine $v$ yazarız. Bir harita, $TM$'nin onun üzerindeki parçasında koordinatlar verir. $(U, \varphi) = (x^i)$, $M$'nin pürüzsüz bir haritası olsun. $p \in U$ olan her $v \in T_pM$ için @eq:tgt-components içindeki $v^i = v(x^i)$ bileşenleri vardır. Şunu tanımlayın:
$$ \tilde{\varphi} \colon \pi^{-1}(U) \to \varphi(U) \times \mathbb{R}^n , \qquad \tilde{\varphi}\Big( p, \sum_{i=1}^n v^i \frac{\partial}{\partial x^i}\Big|_p \Big) = \big( x^1(p), \dots, x^n(p), v^1, \dots, v^n \big) . $$ {#eq:tgt-natural-chart}
Bu, $(U, \varphi)$ haritası için $TM$'nin doğal haritasıdır. Koordinat teğet vektörleri her $T_pM$'nin tabanı olduğundan bu harita birebir örtendir.

::: theorem thm:tgt-tangent-bundle (Teğet demet bir manifolddur)
$M$ pürüzsüz bir $n$-manifold olsun. O zaman $TM$ üzerinde, @eq:tgt-natural-chart doğal haritalarının pürüzsüz harita olduğu tek bir topoloji ve pürüzsüz yapı vardır. Bunlarla $TM$, $2n$ boyutlu pürüzsüz bir manifolddur ve $\pi \colon TM \to M$ pürüzsüzdür.
:::

::: proof
$M$'nin bütün pürüzsüz haritalarının doğal haritaları için @thm:smf-chart-lemma harita lemmasının koşullarını kontrol ederiz.

1. Her $\tilde{\varphi}$ birebirdir ve görüntüsü, $\mathbb{R}^{2n}$ içinde açık olan $\varphi(U) \times \mathbb{R}^n$ kümesidir.
2. İki harita için $\tilde{\varphi}\big( \pi^{-1}(U) \cap \pi^{-1}(V) \big) = \varphi(U \cap V) \times \mathbb{R}^n$ olur ve bu küme açıktır.
3. $\tau = \psi \circ \varphi^{-1}$, $(x^i)$ ve $(\tilde{x}^j)$ haritalarının geçiş dönüşümü olsun. @eq:tgt-change-components gereğince bileşenler $\tau$'nun Jacobi matrisiyle değişir, dolayısıyla şu eşitlik vardır:
$$ \tilde{\psi} \circ \tilde{\varphi}^{-1}(\mathbf{x}, \mathbf{v}) = \big( \tau(\mathbf{x}), \, D\tau(\mathbf{x}) \mathbf{v} \big) . $$ {#eq:tgt-bundle-transition}
$D\tau(\mathbf{x})$'in elemanları $\mathbf{x}$'e göre pürüzsüzdür, bu yüzden bu dönüşüm pürüzsüzdür.
4. $M$ ikinci sayılabilir olduğundan sayılabilir çoklukta harita tanım kümesiyle örtülür ve bunların ters görüntüleri $TM$'yi örter.
5. $TM$ içinde $\xi \ne \eta$ olsun. $\pi(\xi) = \pi(\eta)$ ise ikisini de içeren bir harita tanım kümesi vardır. Değilse $M$ Hausdorff olduğundan $\pi(\xi)$ ve $\pi(\eta)$ ayrık $U$ ve $V$ harita tanım kümelerinde yer alır ve o zaman $\pi^{-1}(U)$ ile $\pi^{-1}(V)$ ayrıktır.

Böylece $TM$ topolojik bir $2n$-manifolddur ve doğal haritalar pürüzsüz bir atlas oluşturur. Doğal haritada ve $\varphi$ haritasında $\pi$'nin yerel temsilcisi $(\mathbf{x}, \mathbf{v}) \mapsto \mathbf{x}$'tir ve bu pürüzsüzdür.
:::

::: lean thm:tgt-tangent-bundle
:::

@eq:tgt-bundle-transition geçiş dönüşümü her lif üzerinde doğrusaldır. Taban noktasını $\tau$ ile, vektörü $D\tau(\mathbf{x})$ matrisiyle taşır. Bu, Bölüm 6'da genel olarak tanımlanan vektör demetinin örüntüsüdür.

Açık bir $U \subseteq \mathbb{R}^n$ kümesi için birim harita bir doğal harita verir ve $TU = U \times \mathbb{R}^n$ olur. $TU$'nun bir noktası, üzerinde bir ok bulunan bir taban noktasıdır.

## Çemberler ve küreler

::: example ex:tgt-circle-bundle (Çemberin teğet demeti)
$TS^1$, $S^1 \times \mathbb{R}$ silindirine difeomorftur. $p = (\cos\theta, \sin\theta)$ için $\partial_\theta|_p$, $t \mapsto (\cos(\theta + t), \sin(\theta + t))$ eğrisinin $0$ anındaki hızı olsun. Bu vektör $\theta$ seçimine bağlı değildir. Bir açı haritasında, yani $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümünün uzunluğu $2\pi$'den küçük bir açık aralıktaki tersinde, bu vektör $\partial/\partial\theta$ koordinat teğet vektörüdür. Şunu tanımlayın:
$$ F \colon S^1 \times \mathbb{R} \to TS^1 , \qquad F(p, t) = \big( p, \, t \, \partial_\theta|_p \big) . $$
$S^1$ üzerindeki bir açı haritasında ve $TS^1$ üzerindeki doğal haritasında $F$'nin yerel temsilcisi $(\theta, t) \mapsto (\theta, t)$'dir. Dolayısıyla $F$ ve tersi pürüzsüzdür ve $F$ bir difeomorfizmadır.
:::

@fig:tgt-tangent-bundle içindeki resim bunu gösterir. Düzlemdeki çemberin teğet doğruları birbirini keser. $TS^1$ içinde ise ayrıktırlar ve her birini kendi noktasında dik duracak biçimde çevirmek onları bir silindirin ana doğruları yapar.

::: figure fig:tgt-tangent-bundle {fig=g4-tgt-tangent-bundle width=1.0}
Çemberin teğet demeti. (a) Düzlemdeki çember ve on iki noktadaki teğet doğruları; her biri $\partial_\theta$ vektörüyle işaretlenmiştir ve doğrular düzlemde birbirini keser. (b) Aynı doğruların $TS^1 = S^1 \times \mathbb{R}$ demetinin lifleri olarak dik çevrilmiş hâli. Her lifin noktaları $t \, \partial_\theta$ vektörlerini $t$ yüksekliğinde taşır ve silindir üzerinde bir eğri olarak bir vektör alanı çizilmiştir.
:::

$S^2$ için böyle bir çarpım resmi yoktur. @prop:tgt-level-set gereğince $TS^2$, $\lVert \mathbf{p} \rVert = 1$ ve $\mathbf{p} \cdot \mathbf{v} = 0$ olan $(\mathbf{p}, \mathbf{v}) \in \mathbb{R}^3 \times \mathbb{R}^3$ ikililerinin kümesidir ve $\mathbb{R}^6$ içinde $4$ boyutlu bir manifolddur. Liflerde doğrusal olan bir $S^2 \times \mathbb{R}^2 \to TS^2$ difeomorfizması, $S^2$ üzerinde her noktada bağımsız iki vektör alanı verirdi. Bölüm 10, $S^2$ üzerindeki her vektör alanının bir yerde sıfır olduğunu ispatlar, yani böyle bir dönüşüm yoktur. $S^2$'nin teğet demeti, $S^1$'in teğet demetinde olmayan bir biçimde bükülmüştür.

## Global diferansiyel

Pürüzsüz bir dönüşümün bütün noktalardaki diferansiyelleri bir araya gelir.

::: proposition prop:tgt-global-differential (Global diferansiyel)
$F \colon M \to N$ pürüzsüz olsun. $dF \colon TM \to TN$, $dF(p, v) = \big( F(p), dF_p(v) \big)$ dönüşümü pürüzsüzdür ve pürüzsüz her $G \colon N \to P$ için $d(G \circ F) = dG \circ dF$ olur.
:::

::: proof
Doğal haritalarda, @eq:tgt-differential-coordinates gereğince $dF$'nin yerel temsilcisi şudur:
$$ (\mathbf{x}, \mathbf{v}) \mapsto \big( \hat{F}(\mathbf{x}), \, D\hat{F}(\mathbf{x}) \mathbf{v} \big) , $$
ve $D\hat{F}(\mathbf{x})$'in elemanları pürüzsüz olduğundan bu dönüşüm pürüzsüzdür. Bileşke kuralı, her noktada @thm:tgt-chain-rule ile verilir.
:::

::: lean prop:tgt-global-differential
:::

Örneğin $\iota \colon S^2 \to \mathbb{R}^3$ içerme dönüşümünün diferansiyeli, $(\mathbf{p}, v)$'yi $(\mathbf{p}, d\iota_{\mathbf{p}}(v))$'ye götüren $TS^2 \to T\mathbb{R}^3 = \mathbb{R}^3 \times \mathbb{R}^3$ dönüşümüdür. Görüntüsü yukarıdaki ikililerin kümesidir ve $TS^2$'nin $\mathbb{R}^6$ içinde bir küme olması bu anlamdadır. $S^2$'nin bir $A$ dönmesinin diferansiyeli $(\mathbf{p}, \mathbf{v}) \mapsto (A\mathbf{p}, A\mathbf{v})$'dir.

$n$ boyutlu bir manifoldun teğet demetinin boyutu $2n$'dir ve onu yalnızca $n = 1$ için çizebiliriz. $n = 2$ için @fig:tgt-opening içindeki gibi her noktaya bir düzlem çizeriz ve düzlemlerin $TM$ içinde kesişmediğini hatırlarız.

::: check chk:tgt-tangent-bundle
1. $T\mathbb{R}^2$'nin Kartezyen harita ve kutupsal harita için geçiş dönüşümünü @eq:tgt-bundle-transition ile, $r = 2$, $\theta = 0$ olan noktada yazın.
2. $p \mapsto (p, 0)$ sıfır kesiti, $M \to TM$ pürüzsüz bir dönüşüm müdür? Bir doğal harita kullanın.
3. $T(TM)$'nin boyutu kaçtır?
:::
