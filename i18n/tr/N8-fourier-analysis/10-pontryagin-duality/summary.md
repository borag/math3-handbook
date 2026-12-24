---
title: "Özet"
source: content/N8-fourier-analysis/10-pontryagin-duality/summary.md
source_hash: "9e0905d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir LCA grubunun (@def:pont-lca) bir Haar ölçüsü vardır ve $L^1(G)$ değişmeli bir Banach cebiridir; bu cebirin birimi ancak ve ancak $G$ ayrık ise vardır (@prop:pont-l1-algebra).
- $\hat G$ dual grubu, kompakt-açık topolojiyle karakterlerden oluşur (@def:pont-dual). Bir LCA grubudur ve aynı zamanda $L^1(G)$ cebirinin karakterlerinin uzayıdır (@prop:pont-gelfand).
- $\mathbb{R}$ ve sonlu gruplar duallerine izomorftur, $\mathbb{T}$ ile $\mathbb{Z}$ ise yer değiştirir (@thm:pont-dual-examples). Kompakt grupların dualleri ayrıktır ve tersine, ayrık grupların dualleri kompakttır (@thm:pont-compact-discrete); çarpımlar çarpımlara gider (@prop:pont-dual-product).
- $\hat f(\chi) = \int f \overline{\chi}$ dönüşümü (@def:pont-fourier) $L^1(G)$'nin Gelfand dönüşümüdür ve sonsuzda $0$'a yakınsar (@prop:pont-riemann-lebesgue).
- $\hat G$ üzerindeki sonlu pozitif ölçülerin dönüşümleri sürekli ve pozitif tanımlıdır (@prop:pont-positive-measure). Karşıt, $\mathbb{R}^n$ üzerinde @thm:pont-bochner teoreminde ispatlanır.
- Dual ölçüyle, ters çevirmede ve Plancherel teoreminde başka bir çarpan yoktur (@thm:pont-inversion, @thm:pont-plancherel). $G$ üzerindeki bir $c$ çarpanı, $\hat G$ üzerinde bir $c^{-1}$ çarpanıdır.
- $x \mapsto e_x$ ile $G \cong \hat{\hat G}$ olur (@thm:pont-duality); bu, burada dört örneğin çarpımları için ispatlandı. $G$'nin alt grupları $\hat G$'nin bölümlerine karşılık gelir (@prop:pont-subgroups).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{T}$ | açılarla ya da modülü 1 olan sayılarla çember grubu | @sec:pont-lca |
| $f * g$ | $G$'nin Haar ölçüsü için evrişim | @sec:pont-lca |
| $\hat G$ | $G$'nin dual grubu | @sec:pont-dual |
| $W(K, \varepsilon)$ | $K$ üzerinde 1'e uzaklığı $\varepsilon$'dan küçük olan karakterler | @sec:pont-dual |
| $\hat f(\chi)$ | $G$ üzerinde Fourier dönüşümü | @sec:pont-fourier |
| $e_x$ | $x$'te değerlendirme, dual grubun bir karakteri | @sec:pont-duality |
| $H^\perp$ | $H$ alt grubunun sıfırlayanı | @sec:pont-duality |
