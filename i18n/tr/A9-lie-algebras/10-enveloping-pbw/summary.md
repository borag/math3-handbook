---
title: "Özet"
source: content/A9-lie-algebras/10-enveloping-pbw/summary.md
source_hash: "744f7cf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $U(L) = T(L)/J$, $L$'nin $xy - yx = [x, y]$ kuralıyla ürettiği cebirdir (@def:pbw-enveloping). $L \to A$ homomorfizmaları $U(L)$'ye tek bir biçimde genişler (@thm:pbw-universal) ve $L$-modülleri sol $U(L)$-modülleridir (@prop:pbw-modules).
- $U(L)$ kelimelerin uzunluğuyla filtrelenir ve $S(L)$, $\operatorname{gr} U(L)$'nin üzerine gider (@prop:pbw-surjection). PBW teoremi gereğince bu dönüşüm bir izomorfizmadır ve sıralı tek terimliler $U(L)$'nin bir tabanıdır (@thm:pbw-theorem).
- Demek ki $L$, $U(L)$'nin içindedir (@cor:pbw-injective), $U(L)$'nin sıfır böleni yoktur (@cor:pbw-domain) ve $\dim L = n$ için $\dim U_p(L) = \binom{n+p}{p}$'dir.
- $U(\mathfrak{sl}_2)$'nin tabanı $f^ah^be^c$'dir. $\mathbb{C}$ üzerinde merkezi, $c = ef + fe + \tfrac12h^2$ olmak üzere $\mathbb{C}[c]$'dir (@prop:pbw-center-sl2). Karakteristik $p$'de $e^p$, $f^p$ ve $h^p - h$ de merkezîdir (@prop:pbw-char-p).
- $\mathcal{L}(X)$'in zarf cebiri $k\langle X \rangle$ serbest cebiridir (@thm:pbw-free-envelope). $n$ harf için $\ell_m = \frac1m\sum_{d \mid m} \mu(d)n^{m/d}$'dir (@prop:pbw-witt).
- Bir $\langle X \mid R \rangle$ Lie cebiri $\mathcal{L}(X)$'in bir bölüm cebiridir ve parantez tablosu $\mathfrak{sl}_2$'yi sunar (@prop:pbw-sl2-presentation).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $U(L)$ | bir $L$ Lie cebirinin evrensel zarf cebiri | @sec:pbw-universal |
| $\iota$ | bir Lie cebirinden evrensel zarf cebirine giden dönüşüm | @sec:pbw-universal |
| $U_p(L)$ | $L$'nin en çok $p$ elemanının çarpımlarının $U(L)$ içinde gerdiği uzay | @sec:pbw-filtrations |
| $\operatorname{gr} A$ | filtrelenmiş bir $A$ cebirinin ilişkili dereceli cebiri | @sec:pbw-filtrations |
| $\mathcal{L}(X)$ | bir $X$ kümesi üzerindeki serbest Lie cebiri; $m$ indisiyle, onun $m$ dereceli parçası | @sec:pbw-free |
| $\ell_m$ | $n$ harf üzerindeki serbest Lie cebirinin $m$ dereceli parçasının boyutu | @sec:pbw-free |
