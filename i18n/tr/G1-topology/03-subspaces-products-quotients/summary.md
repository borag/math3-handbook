---
title: Özet
source: content/G1-topology/03-subspaces-products-quotients/summary.md
source_hash: "a4121c5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A \subseteq X$ üzerindeki alt uzay topolojisinin açık kümeleri, $U$ kümesi $X$ içinde açık olmak üzere $U \cap A$ biçimindeki kümelerdir (@def:spq-subspace). Kapalı kümeleri, kapalı kümelerin izleridir ve $B$ kümesinin $A$ içindeki kapanışı $\overline{B} \cap A$ kümesidir. $A$ içine giden bir dönüşüm, $X$ içine giden dönüşüm olarak sürekli olduğunda süreklidir (@thm:spq-subspace-universal) ve bir gömme, bir alt uzay üzerine bir homeomorfizmadır.
- $\prod_i X_i$ üzerindeki çarpım topolojisi, izdüşümlerin başlangıç topolojisidir. Temel açık kümeleri, sonlu sayıda koordinatı kısıtlayan $\prod_i U_i$ kümeleridir (@def:spq-product). Bir çarpıma giden dönüşüm, koordinatları sürekli olduğunda süreklidir (@thm:spq-product-universal). Bir çarpımın kapanışı, kapanışların çarpımıdır (@prop:spq-product-closure) ve izdüşümler açıktır (@prop:spq-projection-open).
- Kutu topolojisi, açık kümelerin bütün çarpımlarına izin verir (@def:spq-box). Sonsuz çarpımlarda daha incedir ve $\mathbb{R}^\omega$ içine giden $t \mapsto (t, t, \dots)$ dönüşümü bu topoloji için sürekli değildir (@prop:spq-box-fails).
- $X/{\sim}$ üzerindeki bölüm topolojisi, birleşimi açık olan sınıf kümelerini açık yapar (@def:spq-quotient). Bölüm dönüşümü, bu özelliğe sahip bir örten dönüşümdür (@def:spq-quotient-map). Sınıflar üzerinde sabit olan sürekli bir dönüşüm bölüm uzayına geçer (@thm:spq-quotient-universal). Açık ya da kapalı olan sürekli örten dönüşümler bölüm dönüşümleridir (@prop:spq-closed-surjection).
- $[0, 1]$ aralığının uçlarını yapıştırmak çemberi verir (@prop:spq-circle). Bir karenin kenarlarını yapıştırmak simidi, Klein şişesini, projektif düzlemi ve Möbius şeridini verir. Bir dairenin sınırını tek noktaya büzmek küreyi verir.
- Kama toplamı iki uzayı bir noktada yapıştırır (@def:spq-wedge), yapıştırma uzayı ise bir dönüşüm boyunca yapıştırır (@def:spq-adjunction). İki orijinli doğru, iki doğrunun bir bölüm uzayıdır ve içinde bir dizinin iki limiti vardır (@prop:spq-two-origins).
- Bir topolojik grubun çarpması ve tersi süreklidir (@def:spq-topological-group). Bir grup etkisinin yörünge uzayı bir bölüm uzayıdır (@def:spq-orbit-space) ve bölüm dönüşümü açıktır (@prop:spq-orbit-open). Örnekler $\mathbb{R}/\mathbb{Z} \cong S^1$ (@ex:spq-r-mod-z) ve $\mathbb{R}P^n = S^n/\{ \pm 1 \}$ uzaylarıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\prod_i X_i$ | $X_i$ uzaylarının çarpımı | @sec:spq-products |
| $X/{\sim}$ | $X$'in $\sim$ bağıntısına göre bölüm uzayı | @sec:spq-quotients |
| $X/A$ | $A$ alt kümesi tek noktaya büzülmüş $X$ | @sec:spq-quotients |
| $X \vee Y$ | $X$ ve $Y$ uzaylarının kama toplamı | @sec:spq-gluing |
| $X \sqcup Y$ | $X$ ve $Y$ uzaylarının ayrık birleşimi | @sec:spq-gluing |
| $X/G$ | $X$ üzerine etki eden $G$ grubunun yörünge uzayı | @sec:spq-groups |
| $\mathbb{R}P^n$ | $n$ boyutlu gerçek projektif uzay | @sec:spq-groups |
