---
title: "Özet"
source: content/C7-combinatorial-optimization/10-lp-rounding/summary.md
source_hash: "c9f0112a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir doğrusal programın $L$ değeri optimumu sınırlar, dualinin her olurlu çözümü de öyle. $\rho$ oranının bir ispatı, maliyeti bu sayılardan biriyle karşılaştırır (@eq:lpro-pattern).
- Köşe örtüsü programının köşelerinin elemanları 0, $\frac12$ ve 1'dir. Yukarı yuvarlamak 2 oranını verir (@thm:lpro-half-integral).
- Değeri 1 olan bütün köşeleri içeren ve değeri 0 olan hiçbir köşeyi içermeyen bir en ucuz örtü vardır. Demek ki yalnızca yarımlı parça kalır (@thm:lpro-nemhauser-trotter).
- Açgözlü küme örtüsü en çok $H_k L$ öder. Fiyatlarının $H_k$'ye bölünmüşleri olurlu bir dual çözümdür (@thm:lpro-greedy-set-cover).
- Hilesiz para uzun tümceler için, para olarak program kısa tümceler için iyidir. İkisinin iyisi $\frac34 L$'ye ulaşır (@thm:lpro-max-sat).
- Koşullu beklenen değerler paranın yerine, hiçbir zaman ortalamadan kötü olmayan bir hesap koyar (@prop:lpro-derandomize).
- Primal-dual yöntemi dual değişkenleri yükseltir, bedeli ödeneni satın alır ve gerekmeyeni çıkarır. Köşe örtüleri için doğrusal zaman gerektirir (@thm:lpro-vertex-cover), en kısa yollar için Dijkstra algoritmasıdır (@prop:lpro-dijkstra).
- Büyüyen hendekler $2 - \frac2k$ oranlı bir Steiner ormanı verir (@thm:lpro-steiner-forest). İspat bir ormandaki dereceleri sayar (@lem:lpro-degrees).
- Bir metrikte müşteriler yerler için öder ve ortak bir ödeyeni olan yerler birlikte açılmaz. Oran 3'tür (@thm:lpro-facility-location).
- Az satırlı bir programın bir köşesinde az kesir vardır. Bu, makinelerdeki işler için 2 oranını verir (@thm:lpro-scheduling).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | bir probleme ait doğrusal programın değeri | @sec:lpro-opening |
| $\operatorname{opt}$ | bir örneğin optimal değeri, burada bir en iyi çözümün maliyeti | @sec:lpro-opening |
| $f$, $k$ | ortak bir elemanı olan kümelerin en büyük sayısı, bir kümenin en büyük eleman sayısı | @sec:lpro-set-cover |
| $H_k$ | $1 + \frac12 + \dots + \frac1k$ harmonik sayısı | @sec:lpro-set-cover |
| $\mathbb{E}(p)$ | $p$ olasılıkları için doğru tümcelerin beklenen ağırlığı | @sec:lpro-random |
| $\delta(U)$ | tam olarak bir ucu $U$'da olan ayrıtların kümesi | @sec:lpro-primal-dual |
| $y_U$ | $\delta(U)$ kesiminin dual değişkeni, bir hendeğin genişliği | @sec:lpro-primal-dual |
| $k$ | Kısım 10.6'da: farklı terminallerin sayısı | @sec:lpro-steiner |
| $\alpha_j$, $\beta_{ij}$ | $j$ müşterisinin ödediği ve onun $i$ yeri için payı | @sec:lpro-facility |
| $T^*$ | işler için programın çözümü olan en küçük tam sayı | @sec:lpro-corner |
