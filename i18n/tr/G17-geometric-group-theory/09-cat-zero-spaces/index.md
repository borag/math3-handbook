---
title: "CAT(0) uzayları ve onlara etki eden gruplar"
source: content/G17-geometric-group-theory/09-cat-zero-spaces/index.md
source_hash: "7346a00e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kenarları eşit bir üçgen alın ve bir köşeden karşı kenarın ortasına gidin. Bir küre üzerinde bu yol, kenarları aynı olan düzlem üçgenindekinden daha uzundur. Bir ağaçta ise daha kısadır (@fig:catz-opening).

::: figure fig:catz-opening {fig=g17-catz-opening width=1.0}
Kenarları eşit üç üçgen (üstte) ve düzlemde aynı kenarlara sahip üçgen (altta). Renkli çizgi bir kenarın orta noktası $m$'ye gider. Kenarları $2$ olan bir ağaçta uzunluğu $1.732$ yerine $1$'dir, kenarları $\frac\pi2$ olan birim kürede ise $1.360$ yerine $1.571$'dir.
:::

Bu bölümde, içindeki hiçbir üçgen aynı kenarlara sahip düzlem üçgeninden daha kalın değilse bir uzaya CAT(0) denir. Bu koşul yalnızca uzaklıkları kullanır, bu yüzden ağaçlar için de çokgenlerden oluşan kompleksler için de anlamlıdır. Böyle bir uzay üzerinde etki eden bir grup güçlü özellikler kazanır: sonlu alt gruplar noktaları sabit bırakır, sonsuz mertebeli elemanlar doğrular boyunca hareket eder ve değişmeli olan elemanlar düz düzlemler üretir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örneklerde bir uzayın CAT(0) olup olmadığına, orta noktalar için bir eşitsizlikle karar vermek;
- sınırlı bir kümenin merkezini bulmak ve onu sabit noktalar bulmak için kullanmak;
- üçgenlerden ya da karelerden oluşan bir kompleksi, linklerindeki ilmeklerin uzunluklarıyla test etmek;
- bir izometrinin bir CAT(0) uzayının noktalarını nasıl hareket ettirdiğini betimlemek;
- değişmeli olan elemanlardan düz alt uzayları okumak;
- bir grubun hiçbir CAT(0) uzayı üzerinde geometrik olarak etki etmediğini göstermek.

## Ön koşullar

Bölüm 1'den jeodezik uzaylar (@def:wmet-geodesic-space), kelime metrikleri ile Heisenberg ve Baumslag-Solitar grupları (@prop:wmet-heisenberg-centre, @prop:wmet-bs-normal) gerekir. Bölüm 2'den geometrik etkiler (@def:qiso-geometric-action), Švarc-Milnor lemması (@thm:qiso-svarc-milnor) ve hiperbolik düzlemin kosinüs teoremi (@prop:qiso-hyperbolic) gerekir. Kısım 9.4 örtü uzaylarını (@thm:covr-universal), Kısım 9.7 ise sonlu üreteçli değişmeli grupları (@thm:fab-structure) kullanır.

Bütün uzaylar boş kümeden farklıdır. Bir jeodezik, izometrik bir $c \colon [0, L] \to X$ dönüşümüdür ve $[x, y]$, $x$'ten $y$'ye bir jeodezik ya da onun görüntüsüdür. $[x, y]$'nin, $x$'ten $t\,d(x, y)$ uzaklığındaki noktası $t$ oranındaki noktadır ve $t = \frac12$ orta noktayı verir. Bir jeodezik doğru, izometrik bir $c \colon \mathbb{R} \to X$ dönüşümüdür. $E^n$, alışılmış uzaklıkla $\mathbb{R}^n$'dir ve $|v|$ bir vektörün uzunluğudur. $B(x, r)$ bir kapalı yuvardır. Bütün grup etkileri izometrilerle etkilerdir.
