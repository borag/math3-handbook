---
title: "Bağlantı: N11'de eliptik denklemler"
source: content/N13-harmonic-analysis/04-singular-integrals/10-hcz-link-n11.md
source_hash: "111d6d1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N11'in bu bölümün teoremini nasıl kullandığını gösterir. Sonraki hiçbir şey ona bağlı değildir.

## Katsayılar, bölgeler ve sınır değerleri {#sec:hcz-n11-link link=N11}

@eq:hcz-second-derivatives içindeki eşitsizlik, $\mathbb{R}^n$'nin tümü üzerindeki $\Delta u = f$ denklemi içindir. N11 onu, katsayıların $x$'e bağlı olduğu $L u = \sum_{i,j} a_{ij} \, \partial_i \partial_j u = f$ için gerektirir. $1 < p < \infty$ ve $C = \lVert H \rVert_p^2$ olsun ve bütün $x$ için $|a_{ij}(x) - \delta_{ij}| \le \eta$ olduğunu varsayalım; burada $\delta_{ij}$'ler birim matrisin elemanlarıdır. $u \in \mathcal{S}(\mathbb{R}^n)$ için $D$, $\lVert \partial_i \partial_j u \rVert_p$ normlarının en büyüğü olsun. $\Delta u = Lu - \sum (a_{ij} - \delta_{ij}) \, \partial_i \partial_j u$ olduğundan
$$ D \le C \lVert \Delta u \rVert_p \le C \lVert Lu \rVert_p + n^2 \eta \, C D . $$
$n^2 \eta C \le \frac12$ ise $D \le 2C \lVert Lu \rVert_p$'dir. Bu, N11'in ilk adımıdır. $a_{ij}$'ler sürekliyse küçük yuvarlar üzerinde hemen hemen sabittirler ve doğrusal bir değişken değişimi sabit bir pozitif matrisi birim matrise çevirir. N11 böyle yuvarları birleştirir ve bölgeleri ve sınır değerlerini ele alır. Tekil integralleri buradan alır.
