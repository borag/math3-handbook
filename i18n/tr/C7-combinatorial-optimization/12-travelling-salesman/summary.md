---
title: Özet
source: content/C7-combinatorial-optimization/12-travelling-salesman/summary.md
source_hash: "0ada29ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- P $\neq$ NP ise, üçgen eşitsizliği olmadan hiçbir polinom zamanlı algoritmanın bir oranı, $2^n$ bile, yoktur (@prop:trsp-no-ratio). Bu eşitsizlikle kestirmeler bir kapalı yürüyüşü hiçbir zaman uzatmaz (@lem:trsp-shortcut).
- İki kat alınmış bir en ucuz kapsayan ağaç 2 oranını verir (@thm:trsp-double-tree). İkinci kopyanın yerine derecesi tek sayı olan köşeler üzerinde bir en ucuz mükemmel eşleme $\frac32$ verir (@thm:trsp-christofides).
- Alt tur eleme gevşetmesi her köşede 2 derecesini ve her kesimde en az 2 ayrıt ister (@def:trsp-subtour-lp). Sağlanmayan bir eşitsizliği bir en küçük kesim bulur (@prop:trsp-separation).
- *Dönüm noktası:* algoritmanın turu en çok, gevşetmenin değerinin $\frac32 - \frac1n$ katına mal olur (@thm:trsp-milestone). İspat $\frac{n-1}{n} x$'i kapsayan ağaç politopuna, $\frac12 x$'i $T$-bağı çokyüzlüsüne koyar.
- Köşelerde en iyi fiyatlarla 1-ağaçlar, gevşetmeyle aynı sınırı verir (@thm:trsp-held-karp). Bir tırmanış böyle fiyatları yalnızca kapsayan ağaçlarla bulur (@alg:trsp-ascent).
- Üç uzun yollu iki üçgenin $\operatorname{opt} / \operatorname{sub}$ oranları $\frac43$'e yaklaşır (@prop:trsp-gap-example). Bunun en kötü durum olup olmadığı açıktır. Bir şerit, algoritmanın $\frac32$ oranının olanaklı en iyi oran olduğunu gösterir (@prop:trsp-tight).
- İki ucu verilmiş bir yol için aynı yöntem $\frac53$ oranını verir (@thm:trsp-path). Yönlü maliyetler için döngü örtüleri $\lfloor \log_2 n \rfloor$ verir (@thm:trsp-asymmetric).
- $\frac32$'nin altında, rastgele bir ağaç $\varepsilon > 10^{-36}$ ile $\frac32 - \varepsilon$ oranını verir; bunu kaynağıyla ifade ederiz (Kısım 12.9).
- Dal ve kesme yöntemi en iyi turu bulur (@alg:trsp-branch-and-cut). Her son düğümdeki fiyatlar ve genişlikler, küçük bir programın kontrol edebileceği bir ispattır (@prop:trsp-certificate).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c(uv)$ | üçgen eşitsizliğiyle, köşelerin $uv$ çiftinin maliyeti | @sec:trsp-first |
| $\operatorname{opt}$ | bir örneğin optimal değeri, bir turun en küçük maliyeti | @sec:trsp-first |
| $T$, $M$ | bir en ucuz kapsayan ağaç ve onun derecesi tek sayı olan köşeleri üzerinde bir en ucuz mükemmel eşleme | @sec:trsp-christofides |
| $S$ | $T$'de derecesi tek sayı olan köşelerin kümesi | @sec:trsp-christofides |
| $x(\delta(U))$ | bir $x$ vektörünün $x_e$ koordinatlarının, $\delta(U)$ kesiminin $e$ elemanları üzerinden toplamı | @sec:trsp-subtour |
| $\operatorname{sub}$ | alt tur eleme gevşetmesinin değeri | @sec:trsp-subtour |
| $p_v$ | $v$ köşesinin fiyatı | @sec:trsp-subtour |
| $y_U$ | $\delta(U)$ kesiminin dual değişkeni, bir hendeğin genişliği | @sec:trsp-subtour |
| $L(p)$ | $p$ fiyatları için bir en ucuz 1-ağacın sınırı | @sec:trsp-held-karp |
| $G_k$ | her birinin $k$ ayrıtı olan üç yolla birleştirilmiş iki üçgen | @sec:trsp-gap |
| $W$ | bir yol için paritesi yanlış olan köşelerin kümesi | @sec:trsp-variants |
| $r_e$ | $e$'nin maliyetinden fiyatları ve genişlikleri çıkarılınca kalan | @sec:trsp-computing |
