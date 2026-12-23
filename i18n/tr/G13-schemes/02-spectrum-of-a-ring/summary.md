---
title: "Özet"
source: content/G13-schemes/02-spectrum-of-a-ring/summary.md
source_hash: "4631bd93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $f \in A$ elemanı, $\operatorname{Spec} A$ üzerinde, değeri $f(x) \in \kappa(x)$ olan bir fonksiyondur (@def:aff-residue-field). Bütün noktalardaki değeri, ancak ve ancak eleman nilpotent ise $0$'dır.
- $\operatorname{Spec}\mathbb{Z}[x]$, $\mathbb{Q}$ üzerindeki ve bütün $\mathbb{F}_p$'ler üzerindeki afin doğruların ailesidir (@fig:aff-zx).
- $D(f)$ üzerindeki fonksiyonlar $a/f^n$ kesirleridir. $A_f$ halkası yalnızca $D(f)$ kümesine bağlıdır (@lem:aff-canonical).
- Ortak kısımlarda uyuşan kesirler, bir $1 = \sum_i c_if_i^N$ bağıntısıyla yapışır (@thm:aff-exact, @alg:aff-glue).
- $\operatorname{Spec} A$, global fonksiyonları $A$ ve sapları $A_{\mathfrak{p}}$ olan bir yerel halkalı uzaydır (@thm:aff-structure-sheaf).
- $X \to \operatorname{Spec} A$ morfizmaları $A \to \Gamma(X, \mathcal{O}_X)$ halka homomorfizmalarıdır (@thm:aff-adjunction). Demek ki afin şemalar halkalara dualdir (@cor:aff-duality).
- Bir $\operatorname{Spec} A/I$ kapalı alt şeması yalnızca sıfırlarını değil, ideali hatırlar (@prop:aff-closed). Kesişimin ideali $I + J$'dir ve teması tutar (@ex:aff-tangent-line).
- Orijini çıkarılmış düzlem afin değildir (@prop:aff-punctured).
- $y$ üzerindeki lifin halkası $B \otimes_A \kappa(y)$'dir (@prop:aff-fibre). $B$, rankı $n$ olan serbest bir modül ise, her lifin uzunluk ve dereceyle sayılan noktaları $n$ verir (@prop:aff-fibre-degree).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa(x)$, $f(x)$ | $x$'in kalan sınıfı cismi ve $f$'nin ondaki değeri | @sec:aff-points |
| $S(U)$ | $A$'nın, $U$ üzerinde sıfırı olmayan elemanları | @sec:aff-structure-sheaf |
| $\mathcal{O}_{\operatorname{Spec} A}$ | $D(f)$ üzerinde $A_f$ olan yapı demeti | @sec:aff-structure-sheaf |
| $u_X$ | $X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ kanonik dönüşümü | @sec:aff-duality |
| $R[\varepsilon]$ | dual sayılar, $\varepsilon^2 = 0$ | @sec:aff-nilpotents |
