---
title: "Özet"
source: content/C7-combinatorial-optimization/05-weighted-matchings/summary.md
source_hash: "6696249e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Köşelerde $y_u + y_v \le c_{uv}$ koşulunu sağlayan sayılar, her mükemmel eşleme için bir alt sınırdır. İki parçalı bir çizgede böyle sınırların en iyisi kesindir (@thm:wmat-egervary).
- Macar yöntemi fiyatlar ve sıkı çiftlerden oluşan bir eşleme tutar ve $O(n^3)$ adımda bir en ucuz atama bulur (@alg:wmat-hungarian).
- Çiçek algoritması, bir taban ve köprü tablosuyla, $O(n^3)$ adımda bir en büyük eşleme bulur (@prop:wmat-cardinality-time).
- Başka çizgelerde, köşe sayısı tek olan kümelerin de bir değişkeni olmalıdır. Bir mükemmel eşleme her tek kesimi geçmek zorundadır (@def:wmat-dual, @prop:wmat-weak-duality).
- Edmonds algoritması ağaçlar büyütür, çiçekleri büzer ve açar, çemberleri ve hendekleri değiştirir (@alg:wmat-weighted-blossom).
- Algoritma, bir en ucuz mükemmel eşleme ve aynı değerde bir dual çözümle ya da mükemmel eşleme olmadığının bir ispatıyla biter (@thm:wmat-edmonds-weighted). Tam sayı olan maliyetler için dual çözümde $\frac12$'nin katları vardır (@prop:wmat-half-integral).
- Algoritma daha erken durursa ağırlığı en büyük olan bir eşleme verir (@cor:wmat-max-weight). Böyle bir eşleme bir en ucuz ayrıt örtüsü verir (@prop:wmat-edge-cover).
- Bir en ucuz $T$-birleşimi, $T$ üzerinde, maliyetleri uzaklıklar olan bir en ucuz mükemmel eşlemeden elde edilir (@thm:wmat-t-join).
- Postacı, $T$ derecesi tek sayı olan köşelerin kümesi olmak üzere, bir en ucuz $T$-birleşiminin ayrıtlarını iki kez kullanır (@thm:wmat-postman).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $y_v$ | $v$ köşesinin dual değişkeni, bir çemberin yarıçapı | @sec:wmat-opening |
| $u_i$, $v_j$ | $i$ kişisinin ve $j$ işinin fiyatları | @sec:wmat-hungarian |
| $\varepsilon$ | dual çözümün bir turdaki değişimi | @sec:wmat-hungarian |
| $\delta(S)$ | tam olarak bir ucu $S$'de olan ayrıtların kümesi | @sec:wmat-dual |
| $\mathcal{O}$ | köşe sayısı tek ve en az üç olan kümelerin ailesi | @sec:wmat-dual |
| $y_S$ | köşe sayısı tek olan $S$ kümesinin dual değişkeni, bir hendeğin genişliği | @sec:wmat-dual |
| $V(B)$ | $B$ çiçeğindeki köşelerin kümesi | @sec:wmat-blossom |
| $p(v)$ | $y_v$'nin ve $v \in S$ olan bütün $y_S$'lerin toplamı | @sec:wmat-correct |
| $Y_v$, $z_S$ | en büyük ağırlık için dual değişkenler | @sec:wmat-variants |
| $X \mathbin{\triangle} Y$ | $X$ ve $Y$'den tam olarak birinde olan elemanların kümesi | @sec:wmat-t-join |
