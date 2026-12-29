---
title: Özet
source: content/F13-proof-theory/09-bounded-arithmetic/summary.md
source_hash: "d93e83dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $+$ ve $\cdot$ ile yapılan bir terim, bir sayının uzunluğunu sabit bir çarpanla büyütür. $\#$ sembolü uzunlukları çarpar ve onunla yapılan terimlerin uzunlukları polinomlardır (@prop:barm-growth).
- $\mathsf{I}\Delta_0$ bir şeyin var olduğunu ispatlarsa bir terim onu sınırlar (@thm:barm-parikh). Demek ki $\mathsf{I}\Delta_0$, $2^x$'in var olduğunu ispatlamaz (@cor:barm-no-exponential).
- Basamaklar üzerinde özyinelemenin $|z|$ adımı vardır. Değerler için bir sınırla, polinom zamanda hesaplanabilir fonksiyonları verir, başka hiçbir fonksiyon vermez (@thm:barm-cobham).
- Bir $\Sigma^b_1$ formülünde, açık bir formülün önünde sınırlı bir varlıksal niceleyici vardır. Bu formüller NP'deki kümeleri tanımlar (@thm:barm-np). Dönüşümlü $i$ niceleyiciyle polinom hiyerarşisinin $i$ numaralı düzeyi elde edilir.
- Polinom tümevarımı $x$'in yarısından $x$'e gider. $\mathsf{S}^i_2$'de $\Sigma^b_i$ formülleri için polinom tümevarımı, $\mathsf{T}^i_2$'de onlar için olağan tümevarım vardır. Teoriler bir merdiven oluşturur (@prop:barm-s-in-t, @thm:barm-t-in-s).
- $A$, $\Sigma^b_1$'de olmak üzere $\forall x \, \exists y \, A$'nın $\mathsf{S}^1_2$'deki bir ispatından, $\mathsf{FP}$'de, $y$'yi bulan bir fonksiyon elde edilir (@thm:barm-witnessing). Tümevarım formülünün sınırı, özyinelemenin sınırı olur.
- $\mathsf{S}^1_2$ bir kümenin hem NP'de hem coNP'de olduğunu ispatlarsa küme P'dedir (@cor:barm-delta).
- En az bir $i \ge 1$ için $\mathsf{T}^i_2 = \mathsf{S}^{i + 1}_2$ ise polinom hiyerarşisi çöker (@thm:barm-collapse). Merdivende birbirine eşit iki teori olup olmadığını hiç kimse bilmiyor (Aralık 2026).
- Bir program sınırlı özyinelemeleri uygular ve adımları sayar (@alg:barm-recursion).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{I}\Delta_0$ | sınırlı formüller için tümevarımlı aritmetik | @sec:barm-parikh |
| $\lvert x \rvert$ | $x$'in ikili basamaklarının sayısı | @sec:barm-smash |
| $x \mathbin{\#} y$ | $2^{\lvert x \rvert \cdot \lvert y \rvert}$ | @sec:barm-smash |
| $\mathsf{FP}$ | polinom zamanda hesaplanabilir fonksiyonlar | @sec:barm-cobham |
| $\mathcal{C}$ | bileşke ve gösterim üzerinde sınırlı özyinelemeyle yapılan fonksiyonlar | @sec:barm-cobham |
| $\mathrm{sh}(x, z)$ | son $\lvert z \rvert$ basamağı atılmış $x$ | @sec:barm-cobham |
| $\mathrm{top}(x, u)$ | $x$'in ilk $u$ basamağının oluşturduğu sayı | @sec:barm-theories |
| $\Sigma^b_i$, $\Pi^b_i$ | sınırlı niceleyicilere göre formül sınıfları | @sec:barm-formulas |
| $\mathsf{BFP}$ | $\mathsf{FP}$'deki her fonksiyon için bir sembolü olan temel teori | @sec:barm-theories |
| $\langle y, z \rangle$, $\ell$, $r$ | iki sayının ikilisi ve onun iki parçası | @sec:barm-theories |
| $\mathsf{S}^i_2$, $\mathsf{T}^i_2$ | $\Sigma^b_i$ için polinom tümevarımlı ve olağan tümevarımlı teoriler | @sec:barm-theories |
| $\mathsf{S}_2$ | bütün $\mathsf{S}^i_2$'lerin birleşimi | @sec:barm-theories |
