---
title: Özet
source: content/F13-proof-theory/06-indp-unprovable/summary.md
source_hash: "764dd5ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Goodstein dizisinde sayılar uzun süre yükselir. Tabanın yerinde $\omega$'nın durduğu $o_b(m)$ ordinalleri her adımda düşer (@thm:oar-goodstein).
- Dizinin bir adımı, limit adımlarından ve bir ardıl adımından oluşan bir yürüyüştür (@lem:indp-step). Demek ki $b$ tabanında $m$'den başlayan dizinin son tabanı $H_{o_b(m)}(b)$'dir (@thm:indp-cichon).
- $2_{n + 2} + 2_{n + 1}$ başlangıçlarından çıkan dizilerin son tabanı $F_{\varepsilon_0}(n)$'den büyüktür. Demek ki $\mathsf{PA}$ her Goodstein dizisinin bittiğini ispatlamaz (@thm:indp-goodstein). Bunu tek tek her başlangıç için ispatlar (@prop:indp-each-start).
- Hidra oyununda bir kesim, her strateji ve her yeni kopya sayısı için hidranın ordinalini küçültür. Demek ki Herkül her zaman kazanır (@thm:indp-hydra-ends).
- Her zaman sağdaki başı keserse savaş en az bir Hardy yürüyüşü kadar uzundur. $\mathsf{PA}$ onun her zaman kazandığını ispatlamaz (@thm:indp-hydra-unprovable).
- Sonsuz Ramsey teoremi (@thm:indp-ramsey) ve König lemması Paris-Harrington ilkesini verir (@thm:indp-paris-harrington-true). İlke, en az, en küçük elemanının söylediği kadar elemanı olan homojen bir küme ister.
- Bir Goodstein dizisinin ordinallerinin ilk farkları, homojen kümeleri kısa olan bir boyama verir (@lem:indp-colouring). Demek ki ilkenin $N$ sayıları çok hızlı büyür ve $\mathsf{PA}$ ilkeyi ispatlamaz (@thm:indp-paris-harrington).
- Bütün bu ispatlar bir örüntü kullanır. Cümle “her $x$ için bir $y$ vardır” der, bir program koşulu kontrol edebilir ve uygun $x$ için en küçük $y$, $\mathsf{PA}$'nın tam olduğunu ispatladığı her fonksiyondan daha hızlı büyür.
- Çok daha güçlü teorilerin ispatlamadığı sonlu ifadeler vardır (@thm:indp-friedman) ve ispatlanabilir ile ispatlanamaz arasında keskin sınırlar vardır (@thm:indp-weiermann).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $B_b(m)$ | artırma: $m$'nin kalıtsal yazımında $b$'nin yerine $b + 1$ | @sec:indp-opening |
| $o_b(m)$ | $b$'nin yerinde $\omega$ olan ordinal | @sec:indp-opening |
| $v_c(\alpha)$ | $\omega$'nın yerinde $c$ olan sayı | @sec:indp-cichon |
| $K(\alpha)$ | $\alpha$'daki, herhangi bir derinlikteki en büyük katsayı | @sec:indp-cichon |
| $g(m, k)$, $G(b, m, j)$ | fonksiyon sembolü olarak Goodstein dizilerinin terimleri | @sec:indp-goodstein |
| $t(n)$ | $2_{n + 2} + 2_{n + 1}$ başlangıcı | @sec:indp-goodstein |
| $B_\alpha(n)$ | $\alpha$'dan $n$ numaralı aşamada başlayan savaşın bittiği aşama | @sec:indp-hydra-unprovable |
| $[X]^k$ | $X$'in $k$ elemanlı alt kümelerinin kümesi | @sec:indp-ramsey |
| $[n, N] \to_* (m)^k_c$ | $\{n, \dots, N\}$'nin $k$ elemanlı alt kümelerinin $c$ renkle her boyamasının, en az $m$ elemanlı, görece büyük homojen bir kümesi vardır | @sec:indp-ramsey |
| $\delta(\alpha, \beta)$ | katsayıları farklı olan en büyük üs | @sec:indp-paris-harrington |
| $c^r_j$ | farkların $r$ numaralı satırındaki $j$ numaralı eleman | @sec:indp-paris-harrington |
| $\lvert i \rvert_h$, $\operatorname{inv}(i)$ | $h$ kez alınan ikili uzunluk ve bunun en çok 2 olduğu ilk $h$ | @sec:indp-outlook |
