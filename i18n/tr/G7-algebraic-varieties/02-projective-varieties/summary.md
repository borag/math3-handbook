---
title: "Özet"
source: content/G7-algebraic-varieties/02-projective-varieties/summary.md
source_hash: "b5682373"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{P}^n$'nin noktaları, $k^{n + 1}$'de $0$'dan geçen doğrulardır (@def:pvar-space). $x_i \ne 0$ olan $n + 1$ standart afin parça $\mathbb{P}^n$'yi örter ve her biri, topolojisiyle birlikte $\mathbb{A}^n$'nin bir kopyasıdır (@prop:pvar-pieces). Bir elips, bir parabol ve bir hiperbol, tek bir koniğin üç görünüşüdür (@prop:pvar-three-views).
- $r + s \ge n$ olmak üzere, boyutları $r$ ve $s$ olan doğrusal alt uzaylar her zaman kesişir (@prop:pvar-linear).
- Bir projektif varyete, formların ortak sıfır kümesidir ve ideali homojendir. Projektif varyeteler hakkındaki önermeler afin koniler hakkındaki önermelerden çıkar (@prop:pvar-cone).
- Formların $\mathbb{P}^n$'de ancak ve ancak idealleri bir derecenin bütün formlarını içeriyorsa ortak sıfırı yoktur. Aksi hâlde $I(V(J)) = \operatorname{rad}(J)$'dir (@thm:pvar-nullstellensatz).
- Bir doğru, derecesi $d$ olan ve onu içermeyen bir hiperyüzeyi en az bir ve en çok $d$ noktada keser (@prop:pvar-line-hypersurface).
- $X$'in projektif kapanışının ideali, $I(X)$'in bütün elemanlarının homojenleştirmeleri tarafından üretilir (@thm:pvar-closure). Bir üreteçler kümesininkiler yetmeyebilir (@ex:pvar-extra-line).
- $\operatorname{char} k \ne 2$ ise iki kuadrik ancak ve ancak rankları aynıysa projektif denktir (@thm:pvar-quadrics).
- Burulmuş kübik üç kuadriğin sıfır kümesidir ve bunlar onun idealini üretir (@prop:pvar-twisted-cubic). Bunların herhangi ikisi, kübikte ve bir doğruda kesişir (@prop:pvar-two-quadrics).
- Tek bir projektif dönüşüm, genel doğrusal konumdaki $n + 2$ noktayı başka $n + 2$ noktaya taşır (@prop:pvar-frames). Hiçbir dördü bir doğru üzerinde olmayan beş noktadan tek bir konik geçer (@prop:pvar-five-points).
- $\mathbb{P}^n(\mathbb{F}_q)$'nun $1 + q + \dots + q^n$ noktası vardır (@prop:pvar-count-space). $q$ tek sayı olduğunda rankı $3$ olan bir koniğin $q + 1$ noktası vardır (@prop:pvar-count-conic).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{P}^n$ | $k$ üzerinde $n$ boyutlu projektif uzay; $\mathbb{P}^n(K)$, bir $K$ cismi üzerinde aynısıdır | @sec:pvar-space |
| $[a_0 : \dots : a_n]$ | homojen koordinatları bunlar olan nokta | @sec:pvar-space |
| $U_i$ | $\mathbb{A}^n$'ye giden $\varphi_i$ dönüşümüyle birlikte $x_i \ne 0$ standart afin parçası | @sec:pvar-space |
| $H_\infty$ | sonsuzdaki $x_0 = 0$ hiperdüzlemi | @sec:pvar-space |
| $\mathbb{P}(W)$ | $W \subseteq k^{n + 1}$'deki noktaların doğrusal alt uzayı | @sec:pvar-space |
| $S_d$ | $S = k[x_0, \dots, x_n]$'de derecesi $d$ olan formların uzayı | @sec:pvar-varieties |
| $V_{\mathrm{aff}}(J)$ | $J$'nin $\mathbb{A}^{n + 1}$'deki sıfır kümesi; $V(J)$, $\mathbb{P}^n$'dekidir | @sec:pvar-varieties |
| $C(X)$ | $X$ üzerindeki afin koni | @sec:pvar-varieties |
| $f^{\mathrm{h}}$ | $f$'nin homojenleştirmesi | @sec:pvar-closure |
| $\overline{X}$ | $X$'in projektif kapanışı | @sec:pvar-closure |
