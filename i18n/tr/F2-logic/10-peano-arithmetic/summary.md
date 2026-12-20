---
title: Özet
source: content/F2-logic/10-peano-arithmetic/summary.md
source_hash: "076b49b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Peano sisteminin tümevarım aksiyomu tüm alt kümeler hakkında konuşur. Birinci mertebeden mantık tümevarımı yalnızca formüllerin tanımladığı kümeler için ifade edebilir, her formül için bir aksiyom gerekir (@def:pa-induction-schema).
- Robinson aritmetiği $\mathsf{Q}$'nun $0$, $S$, $+$, $\cdot$ ve $<$ üzerine sekiz aksiyomu vardır (@def:pa-robinson). Sayı terimleriyle hesap yapar (@prop:pa-numerals) ama $x + y = y + x$ gibi genel yasaları ispatlamaz (@prop:pa-q-not-commutative).
- Peano aritmetiği $\mathsf{PA}$, tümevarım şeması eklenmiş $\mathsf{Q}$'dur (@def:pa-peano-arithmetic). Aritmetiğin ve sıralamanın yasalarını, en küçük sayı ilkesini ve kalanlı bölmeyi ispatlar (@prop:pa-add-commutative, @prop:pa-order, @prop:pa-least-number, @prop:pa-division).
- $\mathsf{Q}$ her sınırlı cümleye karar verir (@prop:pa-delta-zero-absolute) ve doğru olan her $\Sigma_1$ cümlesini ispatlar. Sınırlı bir arama, sınırlı bir formülün doğruluğunu hesaplar (@alg:pa-delta-zero).
- $\mathfrak{N}$ içinde doğru olan cümlelerin her kümesinin sayılabilir bir standart olmayan modeli vardır (@thm:pa-nonstandard-exists). Standart kısmı bir başlangıç dilimidir (@prop:pa-standard-initial) ve sıra tipi $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$'dir (@thm:pa-order-type).
- Taşma: her standart elemanda doğru olan bir formül, standart olmayan bir elemanda da doğrudur (@thm:pa-overspill). Bu yüzden standart kısım tanımlanamaz (@prop:pa-standard-not-definable) ve her standart sayıya bölünebilen standart olmayan bir eleman vardır (@prop:pa-divisible-element).
- Çarpmasız toplama teorisi olan Presburger aritmetiği tamdır ve karar verilebilirdir (@thm:pa-presburger-complete). Çarpma, toplamadan tanımlanamaz (@prop:pa-mul-not-definable).
- Goodstein teoremi ve Paris-Harrington teoremi $\mathfrak{N}$ içinde doğrudur ama $\mathsf{PA}$ içinde ispatlanamaz (@thm:pa-goodstein). $\mathsf{PA}$'nın hiçbir standart olmayan modelinin işlemleri hesaplanabilir değildir (@thm:pa-tennenbaum).
