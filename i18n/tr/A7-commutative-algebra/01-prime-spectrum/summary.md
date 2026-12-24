---
title: "Özet"
source: content/A7-commutative-algebra/01-prime-spectrum/summary.md
source_hash: "02d8504b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Spec} A$ asal spektrumu, $A$'nın asal ideallerinin kümesidir (@def:prsp-spectrum). Bir $f$ elemanının her $\mathfrak{p}$ noktasında bir değeri vardır: $A/\mathfrak{p}$ içindeki sınıfı.
- Nilradikal bütün asalların kesişimidir (@thm:prsp-nilradical), dolayısıyla $f$ ancak ve ancak nilpotent ise her noktada sıfır olur. $I$'nın radikali, $I$'yı içeren asalların kesişimidir (@cor:prsp-radical-primes).
- $V(I)$ kümeleri Zariski topolojisinin kapalı kümeleridir (@def:prsp-zariski). $D(f)$ temel açık kümeleri bir taban oluşturur. Spektrum kuazi kompakttır (@prop:prsp-quasi-compact) ve bir halka homomorfizması geriye doğru bir sürekli dönüşüm verir (@prop:prsp-functorial).
- $V$ ve $I$ dönüşümleri, radikal idealler ile kapalı kümeler arasında birbirinin tersi olan birebir eşlemelerdir (@thm:prsp-correspondence). Bir $\mathfrak{p}$ noktasının kapanışı $V(\mathfrak{p})$'dir, dolayısıyla kapalı noktalar maksimal ideallerdir.
- $A$'nın idempotentleri, $\operatorname{Spec} A$'nın hem açık hem kapalı kümeleriyle eşleşir (@prop:prsp-idempotents).
- İndirgenemez kapalı kümeler, her birinin biricik jenerik noktası $\mathfrak{p}$ olmak üzere, $V(\mathfrak{p})$ kümeleridir (@thm:prsp-irreducible). İndirgenemez bileşenler, $\mathfrak{p}$ minimal asalları için $V(\mathfrak{p})$ kümeleridir (@cor:prsp-minimal-components).
- Bir Noether halkasının spektrumu bir Noether uzayıdır (@prop:prsp-noetherian-space). Bir Noether uzayının sonlu sayıda indirgenemez bileşeni vardır (@thm:prsp-components), dolayısıyla bir Noether halkasının sonlu sayıda minimal asalı vardır.
- Krull boyutu, asal zincirlerinin uzunluklarının supremumudur (@def:prsp-krull-dimension). Bir cismin boyutu $0$, $\mathbb{Z}$ ve $k[x]$'in boyutu $1$, $\mathbb{Z}[x]$'in boyutu $2$'dir (@prop:prsp-dim-zx). Ayrıca $\operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A$'dır (@prop:prsp-height-dim).
- Bir spektrum kuazi kompakttır ve bir $T_0$ uzayıdır; ancak ve ancak her asal maksimalse bir $T_1$ uzayıdır. Hochster teoremi, spektrum olan uzayları betimler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Spec} A$ | bir $A$ halkasının asal spektrumu | @sec:prsp-opening |
| $\operatorname{nil}(A)$ | $A$'nın nilradikali | @sec:prsp-radical |
| $\operatorname{rad}(I)$ | bir $I$ idealinin radikali | @sec:prsp-radical |
| $V(I)$ | $I$'yı içeren asallar, bir kapalı küme | @sec:prsp-zariski |
| $D(f)$ | $f$'yi içermeyen asallar, bir temel açık küme | @sec:prsp-zariski |
| $I(Y)$ | bir $Y$ kümesindeki asalların kesişimi | @sec:prsp-correspondence |
| $\overline{Y}$ | bir $Y$ nokta kümesinin kapanışı | @sec:prsp-correspondence |
| $\dim A$ | $A$'nın Krull boyutu | @sec:prsp-dimension |
| $\operatorname{ht}(\mathfrak{p})$ | bir asal idealin yüksekliği | @sec:prsp-dimension |
