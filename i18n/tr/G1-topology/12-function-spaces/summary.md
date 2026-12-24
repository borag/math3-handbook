---
title: Özet
source: content/G1-topology/12-function-spaces/summary.md
source_hash: "0a2d3650"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $Y^X$ üzerindeki noktasal yakınsama topolojisi çarpım topolojisidir ve bir ağ bu topolojide ancak ve ancak her noktada yakınsıyorsa yakınsar (@def:fsp-pointwise, @prop:fsp-pointwise-product). Sürekli dönüşümlerin noktasal limitlerinin sürekli olması gerekmez ve $C([0, 1], \mathbb{R})$, $\mathbb{R}^{[0, 1]}$ içinde yoğundur.
- Hedef uzay metrik olduğunda, düzgün metrik ve kompakt yakınsama topolojisi dönüşümleri sırasıyla bütün $X$ üzerinde ve her kompakt küme üzerinde ölçer (@def:fsp-compact-convergence). Noktasal topoloji üçünün en kabası, düzgün topoloji ise en incesidir (@prop:fsp-comparison).
- $C(X, Y)$ üzerindeki kompakt-açık topolojinin alt tabanı $V(K, U)$ kümeleridir (@def:fsp-compact-open). Hedef uzay metrik olduğunda bu topoloji kompakt yakınsama topolojisidir (@thm:fsp-compact-open-metric) ve $Y$ Hausdorff ise kompakt-açık topoloji de Hausdorff'tur (@prop:fsp-hausdorff).
- Yerel kompakt Hausdorff bir $X$ için $C(X, Y) \times X \to Y$ değerlendirme dönüşümü süreklidir (@def:fsp-evaluation, @thm:fsp-evaluation). İki değişkenli sürekli bir $f$ dönüşümü, bir dönüşüm uzayına giden sürekli bir $\hat{f}$ dönüşümü verir ve ikinci çarpan yerel kompakt Hausdorff ise bunun karşıtı da doğrudur (@thm:fsp-exponential-law).
- Bir homotopi, bir dönüşümü başka bir dönüşüme dönüştürür (@def:fsp-homotopy). Yerel kompakt Hausdorff bir $X$ için iki dönüşüm ancak ve ancak $C(X, Y)$ içinde onları birleştiren bir yol varsa homotoptur (@prop:fsp-homotopy-paths).
- Eş sürekli bir aile üzerinde noktasal topoloji ve kompakt-açık topoloji çakışır (@lem:fsp-equicontinuous-topologies). Yerel kompakt Hausdorff bir $X$ için, $C(X, \mathbb{R}^n)$ içindeki bir ailenin kapanışı ancak ve ancak aile eş sürekli ve noktasal sınırlı ise kompakttır (@thm:fsp-ascoli).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C(X, Y)$ | $X$'ten $Y$'ye sürekli dönüşümlerin kompakt-açık topolojili uzayı | @sec:fsp-compact-open |
| $V(K, U)$ | $f(K)$ kümesi $U$ içinde olan sürekli $f$ dönüşümlerinin kümesi, kompakt-açık topolojinin bir alt taban kümesi | @sec:fsp-compact-open |
| $B_K(f, \varepsilon)$ | $K$ üzerinde $d(f, g)$ değerlerinin supremumu $\varepsilon$'dan küçük olan $g$ dönüşümleri, kompakt yakınsama topolojisinin bir temel kümesi | @sec:fsp-uniform |
| $\operatorname{ev}$ | değerlendirme dönüşümü, $\operatorname{ev}(f, x) = f(x)$ | @sec:fsp-evaluation |
| $\hat{f}$ | $x$'i, $y \mapsto f(x, y)$ dönüşümüne gönderen üstel yasa dönüşümü | @sec:fsp-evaluation |
