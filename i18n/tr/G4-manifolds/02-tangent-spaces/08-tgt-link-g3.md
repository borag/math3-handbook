---
title: Regüler yüzeylerin teğet düzlemleri
source: content/G4-manifolds/02-tangent-spaces/08-tgt-link-g3.md
source_hash: "0463b92f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, $\mathbb{R}^3$ içindeki yüzeyler için teğet düzlemleri ve diferansiyelleri eğriler yardımıyla tanımladı. Bu kısım, yüzeyin $\mathbb{R}^3$ içindeki içerme dönüşümü aracılığıyla bunların bu bölümdeki teğet uzaylarla ve diferansiyellerle örtüştüğünü gösterir.

## G3'ün teğet düzlemi ve diferansiyeli {#sec:tgt-link-g3-planes link=G3}

$S$ bir [[regular-surface|regüler yüzey]] olsun. @prop:smf-regular-surface gereğince $S$, haritaları parametrizasyonlarının tersleri olan pürüzsüz bir $2$-manifolddur. G3, $\mathbf{w} \in \mathbb{R}^3$ vektörü $S$ üzerinde $\mathbf{p}$ noktasından geçen bir eğrinin hızı ise, bu vektöre $S$'ye $\mathbf{p}$ noktasında teğet der. Bu vektörlerin kümesi G3'ün [[tangent-plane-surface|teğet düzlemi]] $T_{\mathbf{p}}S$'dir (@def:rsf-tangent-plane). @thm:rsf-tangent-plane gereğince bu küme, $\mathbf{x}(\mathbf{q}) = \mathbf{p}$ olan bir $\mathbf{x}$ parametrizasyonu için $d\mathbf{x}_{\mathbf{q}}(\mathbb{R}^2)$ görüntüsüdür.

$S$'nin haritaları @prop:tgt-level-set koşullarını sağlar. $\mathbf{x}$ parametrizasyonu $\mathbb{R}^3$'e giden pürüzsüz bir dönüşümdür ve tersi, G3'teki @lem:rsf-smooth-inverse gereğince her noktanın yakınında $\mathbb{R}^3$'ün bir açık kümesi üzerindeki pürüzsüz bir dönüşümün kısıtlamasıdır. Haritaları daralttıktan sonra @prop:tgt-level-set uygulanır ve $d\iota_{\mathbf{p}}$, @def:tgt-tangent-space içindeki $T_{\mathbf{p}}S$ teğet uzayından G3'ün teğet düzlemi üzerine bir izomorfizmadır. $\mathbf{x}^{-1}$ haritasının koordinat teğet vektörleri, @eq:tgt-coordinate-vector gereğince $\mathbf{x}_u(\mathbf{q})$ ve $\mathbf{x}_v(\mathbf{q})$ vektörlerine gider:
$$ d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial u}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_u(\mathbf{q}) , \qquad d\iota_{\mathbf{p}}\Big( \frac{\partial}{\partial v}\Big|_{\mathbf{p}} \Big) = \mathbf{x}_v(\mathbf{q}) . $$

Şimdi $\boldsymbol{\varphi} \colon S_1 \to S_2$ bir [[smooth-map-of-surfaces|yüzeyler arası pürüzsüz dönüşüm]] olsun (@def:rsf-smooth-map). $\mathbf{x}^{-1}$ ve $\mathbf{y}^{-1}$ haritalarında yerel temsilcisi $\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$'tir. Dolayısıyla $\boldsymbol{\varphi}$, @def:tgt-smooth-map anlamında manifoldlar arası pürüzsüz bir dönüşümdür ve bunun karşıtı da doğrudur. G3, [[differential-of-map|diferansiyelini]] $d\boldsymbol{\varphi}_{\mathbf{p}}(\boldsymbol{\alpha}'(0)) = (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})'(0)$ ile tanımlar (@def:rsf-differential). @prop:tgt-velocity-derivation gereğince @def:tgt-differential içindeki diferansiyel de aynı kurala uyar. Yani $d\iota$ ile yapılan özdeşleştirme altında iki diferansiyel aynı doğrusal dönüşümdür.

Yüzeyler için ters fonksiyon teoremi olan @thm:rsf-inverse-function, @thm:tgt-inverse-function teoreminin $\dim = 2$ durumudur. G3 bunu aynı yolla, haritalara geçerek ve N2'nin teoremini kullanarak ispatlamıştı.

Yeni bakış yüzeyler için ne katar? G3'ün teğet düzlemi $\mathbb{R}^3$ içinde bir düzlemdir ve farklı noktalardaki iki teğet düzlem kesişebilir. Bu bölümün teğet uzayları yüzeyin kendisine aittir ve $TS$'nin lifleri olarak kuruluş gereğince ayrıktır. G3'ün teğet vektörü $\mathbb{R}^3$'ün bir vektörüdür, bu bölümün teğet vektörü ise bir türetmedir. @prop:tgt-level-set ikisini eşleştirir. Türetmelerle bakış, Bölüm 1'de belirtildiği gibi regüler yüzey olmayan $\mathbb{R}P^2$ üzerinde de işler. G3 ayrıca bir yüzeyin $\mathbf{N}$ normal vektörünü kullanmıştı; bu vektör, yüzeyin çevresindeki uzayı gerektirir. Bir manifoldun normal vektörü yoktur ve Bölüm 9, birim normal seçimini bir yönlendirmeyle değiştirir.

::: check chk:tgt-link-g3
1. $\mathbf{x}(u, v) = (\cos u \cos v, \sin u \cos v, \sin v)$, $S^2$'nin boylam ve enlemle parametrizasyonu olsun. $(1, 0, 0)$ noktasında $d\iota(\partial/\partial u)$ ve $d\iota(\partial/\partial v)$ vektörlerini bulun.
2. $\boldsymbol{\varphi}$, $S^2$'nin $z$ ekseni etrafında $\pi/2$ kadar dönmesi olsun. $\mathbf{p} = (1, 0, 0)$ noktasında $d\boldsymbol{\varphi}_{\mathbf{p}}$, $\mathbb{R}^3$ içindeki düzlemlerin bir dönüşümü olarak nedir?
:::
