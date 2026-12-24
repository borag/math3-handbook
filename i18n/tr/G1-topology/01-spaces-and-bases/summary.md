---
title: Özet
source: content/G1-topology/01-spaces-and-bases/summary.md
source_hash: "d910d490"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $X$ üzerindeki bir topoloji, $\varnothing$ ile $X$'i içeren ve birleşimler ile sonlu kesişimler altında kapalı olan bir küme ailesidir; bu ailenin kümelerine açık küme denir (@def:tsp-topology). Bir metrik uzayın açık kümeleri bir topoloji oluşturur. Ayrık, aşikâr, sonlu tümleyenler ve sayılabilir tümleyenler topolojileri ile Sierpiński uzayı başka örneklerdir ve bunların birçoğu hiçbir metrikten gelmez.
- Tümleyeni açık olan küme kapalıdır. Kapanış, bir kümeyi içeren en küçük kapalı kümedir; iç, kümenin içinde kalan en büyük açık kümedir; sınır da bu ikisinin farkıdır. Bir nokta, ancak ve ancak onu içeren her açık küme kümeyle kesişiyorsa kapanıştadır (@prop:tsp-closure-limit-points).
- Kapanış bir Kuratowski kapanış operatörüdür ve böyle her operatör tek bir topolojiden gelir (@thm:tsp-closure-axioms). Kapanış ve tümleyen, bir kümeden en çok 14 küme verir (@thm:tsp-fourteen).
- Bir küme, ancak ve ancak her noktasının bir komşuluğuysa açıktır. Dizilerin limitleri tek olmak zorunda değildir ve sayılabilir tümleyenler topolojisinde diziler kapanışı bulamaz (@prop:tsp-cocountable-sequences).
- Bir taban, açık kümeleri taban kümelerinin birleşimleri olan bir topoloji üretir (@thm:tsp-basis-criterion). Tabanlar topolojileri karşılaştırır (@prop:tsp-finer-bases): Sorgenfrey doğrusu $\mathbb{R}$'den kesin olarak daha incedir.
- Sonlu bir topoloji, en küçük açık kümeler $U_x$ ile belirlenir. Bir program altı nokta üzerinde 209 527 topoloji sayar (@alg:tsp-count).
- Her küme ailesi bir topolojinin alt tabanıdır (@prop:tsp-subbasis-generates). Bir tam sıralamanın açık ışınları, $\mathbb{R}$, sıralı kare ve $[0, \omega_1)$ üzerinde olduğu gibi, sıralama topolojisini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{T}$ | bir $X$ kümesi üzerindeki topoloji, açık kümelerinin ailesi | @sec:tsp-axioms |
| $\overline{A}$ | bir topolojik uzayın $A$ kümesinin kapanışı | @sec:tsp-closed |
| $\operatorname{int} A$ | bir topolojik uzayın $A$ kümesinin içi | @sec:tsp-closed |
| $\partial A$ | bir topolojik uzayın $A$ kümesinin sınırı | @sec:tsp-closed |
| $\mathbb{R}_{\ell}$ | Sorgenfrey doğrusu, $[a, b)$ yarı açık aralıklarını taban olarak alan gerçek doğru | @sec:tsp-bases |
