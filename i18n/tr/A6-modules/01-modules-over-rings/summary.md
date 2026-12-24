---
title: Özet
source: content/A6-modules/01-modules-over-rings/summary.md
source_hash: "a198e671"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\mathbb{Z}/n$-modülü, $n$ ile sıfırlanan değişmeli bir gruptur (@prop:lmod-zn-modules). Bir $k[x]$-modülü tek bir matrisi olan bir uzaydır, bir $k[x, y]$-modülü ise birbiriyle değişmeli iki matrisi olan bir uzaydır; bunlar, iki matrisin aynı matrisle eşlenmesi farkıyla belirlenir (@prop:lmod-commuting-pairs). $\mathbb{F}_2^2$ üzerinde $28$ sınıfa dağılan $88$ birbiriyle değişmeli ikili vardır.
- Herhangi bir halka üzerinde bir sol modülde $(rs)m = r(sm)$ olur (@def:lmod-left-module). Örnekler şunlardır: $M_n(k)$ üzerindeki sütunlar, ki bunların $0$ ve $k^n$ dışında alt modülü yoktur; ve $k[G]$ üzerindeki modüller, ki bunlar $G$'nin temsilleridir (@prop:lmod-group-action). Kuaterniyonlar bir modüldür, Weyl cebiri üzerinde $k[x]$ de öyledir ve karakteristik $0$'da bu cebirin sonlu boyutlu sıfırdan farklı bir modülü yoktur (@prop:lmod-weyl-no-finite).
- Bir sağ modülde $m(rs) = (mr)s$ olur ve sağ modül, karşıt halka $R^{\mathrm{op}}$ üzerinde bir sol modüldür (@prop:lmod-right-is-left). Bir çift modül, birbiriyle değişmeli bir sol etkiyi ve bir sağ etkiyi taşır (@def:lmod-bimodule).
- Alt modüller, bölüm modülleri, izomorfizma teoremleri ve direkt toplamlar her halka üzerinde çalışır. Ama $\operatorname{Hom}_R(M, N)$ yalnızca değişmeli bir gruptur ve $m \mapsto rm$ yalnızca $r$ merkezdeyse bir homomorfizmadır.
- $\operatorname{End}_R(R) \cong R^{\mathrm{op}}$ (@thm:lmod-end-of-r) ve $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$ (@thm:lmod-end-free). $\operatorname{End}_R(M)$ halkasının idempotent elemanları, $M = N \oplus K$ ayrışımlarına karşılık gelir (@thm:lmod-summands-idempotents). @alg:lmod-commutant bir matris listesinin komütantını hesaplar, @alg:lmod-submodules ise sonlu bir modülün alt modüllerini listeler.
- Bir sadağın temsili, onun yol cebiri üzerinde bir modüldür (@prop:lmod-quiver-modules). Tek bir okun temsilleri, üç ayrışmaz temsilin, sayıları rank ile belirlenen kopyalarının toplamıdır (@prop:lmod-two-vertex).
- Bir bölme halkasına homomorfizması olan bir halka değişmez taban sayısına sahiptir (@thm:lmod-ibn-division), sıfırdan farklı her değişmeli halka da öyledir. Sayılabilir boyutlu bir uzayın endomorfizma halkasında $R \cong R^2$ olur (@prop:lmod-no-ibn).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| ${}_RM$ | bir sol $R$-modül $M$ | @sec:lmod-left |
| $M_R$ | bir sağ $R$-modül $M$ | @sec:lmod-right |
| ${}_RM_S$ | bir $(R, S)$-çift modülü $M$ | @sec:lmod-right |
| $V_A$ | $A$ matrisinin $k[x]$-modülü | @sec:lmod-concrete |
| $k[G]$ | bir $G$ grubunun $k$ üzerindeki grup cebiri | @sec:lmod-left |
| $\mathbb{H}$ | kuaterniyonlar | @sec:lmod-left |
| $A_1(k)$ | $k$ üzerindeki Weyl cebiri | @sec:lmod-left |
| $T_2(k)$ | üst üçgen 2 çarpı 2 matrisler | @sec:lmod-left |
| $R^{\mathrm{op}}$ | $R$'nin, çarpımı $r * s = sr$ olan karşıt halkası | @sec:lmod-right |
| $\operatorname{End}_R(M)$ | $M$'nin endomorfizma halkası | @sec:lmod-endomorphisms |
| $\rho_a$ | $a$ ile sağdan çarpma | @sec:lmod-endomorphisms |
| $S'$, $S''$ | bir matris kümesinin komütantı ve çift komütantı | @sec:lmod-endomorphisms |
| $kQ$ | bir $Q$ sadağının $k$ üzerindeki yol cebiri | @sec:lmod-quivers |
