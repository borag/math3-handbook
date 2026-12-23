---
title: "Bağlantı: aşkınlık derecesi"
source: content/G6-riemann-surfaces/08-algebraic-curves/08-acrv-link-a5.md
source_hash: "fc1f69e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım A5 okurları içindir. Cildin geri kalanı onu kullanmaz.

## Ortaya çıkan cisimler {#sec:acrv-link-a5-fields link=A5}

Hangi cisimler kompakt Riemann yüzeylerinin fonksiyon cisimleridir? A5'in sözleriyle, @thm:acrv-finite-extension, $\mathcal{M}(X)$'in $\mathbb{C}(f)$'nin sonlu bir genişlemesi olduğunu söyler (@def:fext-finite) ve $f$, $\mathbb{C}$ üzerinde aşkındır (@def:fext-algebraic). Demek ki $\{ f \}$, $\mathcal{M}(X)$'in $\mathbb{C}$ üzerindeki bir aşkınlık tabanıdır (@def:aclo-basis) ve aşkınlık derecesi $1$'dir. Karşıtı da geçerlidir.

::: proposition prop:acrv-transcendence (Aşkınlık derecesi 1 olan cisimler) {lean="none: Mathlib does not build a compact Riemann surface from a function field of transcendence degree 1"}
$L/\mathbb{C}$, sonlu sayıda elemanla üretilen ve aşkınlık derecesi $1$ olan bir cisim genişlemesi olsun. O zaman $L$, biholomorf dönüşümler farkıyla biricik olan bir $X$ kompakt Riemann yüzeyi için $\mathcal{M}(X)$'e $\mathbb{C}$ üzerinde izomorftur.
:::

::: proof
$\{ x \}$ bir aşkınlık tabanı olsun. O zaman $L$, $\mathbb{C}(x)$ üzerinde sonlu sayıda cebirsel elemanla üretilir, dolayısıyla $L/\mathbb{C}(x)$ sonludur. Karakteristik $0$'dır, dolayısıyla genişleme ayrılabilirdir ve @thm:sepn-primitive-element, $L = \mathbb{C}(x)(w)$ olan bir $w$ verir. $m$, $w$'nin $\mathbb{C}(x)$ üzerindeki minimal polinomu olsun (@def:fext-minimal-polynomial). @thm:acrv-primitive teoreminin ispatındaki gibi, $m$, $\mathbb{C}(x)$'teki bir çarpan ile indirgenemez bir $P \in \mathbb{C}[x, y]$'nin çarpımıdır ve $L \cong \mathbb{C}(x)[y]/(P)$'dir. Bu, @thm:acrv-equivalence teoreminin 2. maddesi gereğince $\mathcal{M}(X_P)$'dir ve 1. madde biricikliği verir.
:::

Demek ki biholomorf dönüşümler farkıyla kompakt Riemann yüzeyleri, $\mathbb{C}$ üzerindeki izomorfizmalar farkıyla bu cisimlerle aynı şeydir. Hipereliptik bir yüzey için $\mathcal{M}(X)$'in $\mathbb{C}(x)$'in genişlemesi olarak derecesi $2$'dir ve Galois grubunu $y \mapsto -y$ üretir.
