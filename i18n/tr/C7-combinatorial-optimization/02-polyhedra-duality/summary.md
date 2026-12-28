---
title: Özet
source: content/C7-combinatorial-optimization/02-polyhedra-duality/summary.md
source_hash: "9658fa3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $F \subseteq E$ kümesi $\chi^F$ noktasına, maliyeti de doğrusal bir fonksiyona dönüşür (@def:pldy-incidence-vector). En iyi olurlu küme, problemin politopunun en iyi köşesidir (@prop:pldy-linear-over-hull).
- Politopunun köşeleri tam olarak olurlu kümelerse, bir eşitsizlik sistemi bir problem için doğrudur (@cor:pldy-right-system).
- Dualitenin bütün işaretler için kuralları vardır (@prop:pldy-duality). İki olurlu nokta ancak ve ancak tamamlayıcı gevşeklik sağlanıyorsa optimaldir (@prop:pldy-slackness). Çözümü olmayan bir sistemin bunu gösteren kısa bir ispatı vardır (@thm:pldy-farkas).
- Bir çokyüzlünün boş olmayan yüzleri, sıkı satırların kümelerinden gelir. Minimal olanlar, $n - \operatorname{rank} A$ boyutlu afin alt uzaylardır (@thm:pldy-faces).
- $P$ tam boyutluysa fasetler, gereksiz satırı olmayan tek sistemin satırlarıdır (@thm:pldy-facets).
- Rasyonel denklemlerin ya tam sayılı bir çözümü vardır ya da onların rasyonel bir bileşimi böyle bir çözüm olmadığını ispatlar (@lem:pldy-integer-farkas).
- Rasyonel bir çokyüzlü ancak ve ancak tam sayılı bir $c$ ile alınan her sonlu maksimum bir tam sayıysa tam sayılıdır (@thm:pldy-edmonds-giles).
- Sağ tarafı tam sayılı olan tümüyle dual tam sayılı bir sistem, tam sayılı bir çokyüzlü betimler (@thm:pldy-tdi). Bu özellik çokyüzlüye değil sisteme aittir.
- Elipsoit yöntemi bir ayırma yordamı ve en çok $2n(n+1) \ln(R/r)$ adım gerektirir (@thm:pldy-ellipsoid). Rasyonel çokyüzlüler için ayırma ve optimizasyon eşit zorluktadır (@thm:pldy-gls, yalnızca ifade).
- Uygulamada bir döngü ihlal edilen eşitsizlikleri ekler ve dual simpleks yöntemi eski temelden devam eder (@alg:pldy-cutting-loop).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\chi^F$ | $F$ kümesinin geliş vektörü | @sec:pldy-polytope |
| $x(F)$ | $e \in F$ olan $x_e$ koordinatlarının toplamı | @sec:pldy-polytope |
| $P_{\mathcal{F}}$ | olurlu kümeler ailesi $\mathcal{F}$ olan problemin politopu | @sec:pldy-polytope |
| $\delta(v)$ | $v$ köşesindeki ayrıtların kümesi | @sec:pldy-polytope |
| $a_i$ | $A$ matrisinin $i$. satırı | @sec:pldy-duality |
| $A_j$ | $A$ matrisinin $j$. sütunu | @sec:pldy-duality |
| $A_I x \le b_I$ | $Ax \le b$ sisteminin, numaraları $I$'de olan satırları | @sec:pldy-faces |
| $P_I$ | $P$ çokyüzlüsünün tam sayı zarfı | @sec:pldy-integral |
| $E(z, M)$ | merkezi $z$ ve matrisi $M$ olan elipsoit | @sec:pldy-separation |
