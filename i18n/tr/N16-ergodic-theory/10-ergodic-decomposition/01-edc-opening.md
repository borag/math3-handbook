---
title: "Her çemberi koruyan bir dönüşüm"
source: content/N16-ergodic-theory/10-ergodic-decomposition/01-edc-opening.md
source_hash: "62c7a755"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{T}^2$ simidi üzerinde $T(x, y) = (x, y + x)$ olsun. Bu, birim dönüşümün dönmelerle bir [[skew-product|çarpık çarpımıdır]], dolayısıyla $m$ Lebesgue ölçüsünü korur (@prop:mps-skew). Her $\{x\} \times \mathbb{T}$ çemberi kendisine gider ve orada $T$, $x$ kadar dönmedir (@fig:edc-opening). Sistem ergodik değildir: $[0, \frac12) \times \mathbb{T}$ kümesi değişmezdir ve ölçüsü $\frac12$'dir.

İrrasyonel $x$ için $x$ kadar dönme tek türlü ergodiktir (@thm:erg-rotation). Demek ki her sürekli $f$ ve her $y$ için
$$ A_N f(x, y) = \frac1N \sum_{n = 0}^{N - 1} f(x, y + nx) \to \int_0^1 f(x, t) \, dt \qquad (x \notin \mathbb{Q}) . $$ {#eq:edc-opening}
Limit, $f$'nin simit üzerindeki integrali değildir. $f$'nin, başlangıç noktasının çemberi üzerindeki ortalamasıdır. Rasyonel $x$ için bir yörünge sonludur ve limit, yörünge üzerindeki ortalamadır. Ama rasyonel çemberlerin hepsinin birlikte ölçüsü $0$'dır.

Burada değişmez kümelerin $\mathcal{I}$ σ-cebiri nedir? Sürekli $f$ için @thm:bkh-birkhoff ve @eq:edc-opening, hemen her yerde $\mathbb{E}[f \mid \mathcal{I}](x, y) = \int_0^1 f(x, t) \, dt$ olduğunu gösterir. Bu, $x$'in bir fonksiyonudur. Sürekli fonksiyonlar $L^1(m)$ içinde yoğundur ve koşullu beklenen değer orada bir büzülmedir (@prop:cexp-contraction). Demek ki her integrallenebilir $f$ için $\mathbb{E}[f \mid \mathcal{I}]$ hemen her yerde $x$'in bir fonksiyonudur. $A \in \mathcal{I}$ ile $f = 1_A$ alın: $A$, sıfır ölçülü bir küme farkıyla, çemberlerin bir birleşimidir.

Demek ki sistem, hemen hemen her $x$ için bir tane olmak üzere, ergodik dönmelerin bir ailesidir ve $m$ ölçüsü, çemberler üzerindeki $\delta_x \times m$ ölçülerinin ortalamasıdır:
$$ m(A) = \int_0^1 (\delta_x \times m)(A) \, dx . $$ {#eq:edc-circles}
Burada $\delta_x$ [[dirac-measure|Dirac ölçüsüdür]] ve ikinci $m$, çember üzerindeki Lebesgue ölçüsüdür.

Genel bir sistem için yalnızca $\mathcal{I}$ σ-cebirini biliriz. Kümeleri koordinatlarla birlikte gelmeyebilir ve tek başına bir parçanın ölçüsü genellikle $0$'dır. Her sistem yine de bu biçimde ergodik sistemlerden mi oluşur?

Cevap, standart uzaylar için evettir. Önce $x$'in parçası üzerinde $\mathbb{E}[f \mid \mathcal{I}](x)$ sayılarından bir ölçü kurarız. Bu, her $\mathcal{Y} \subseteq \mathcal{B}$ σ-cebiri için işe yarar. Sonra noktasal ergodik teorem bu ölçülerin hemen hemen hepsinin ergodik olduğunu gösterir.

::: check chk:edc-opening
1. Bu kısmın dönüşümü için $f(x, y) = \cos 2\pi(y + 3x)$'in ortalamalarının, irrasyonel $x$ için ve $x = 0$ için limitleri nedir?
2. $g(x, y) = x$ olsun. $\mathbb{E}[g \mid \mathcal{I}]$ nedir?
3. Yörüngesi simitte yoğun olan bir $(x, y)$ noktası var mıdır?
:::
