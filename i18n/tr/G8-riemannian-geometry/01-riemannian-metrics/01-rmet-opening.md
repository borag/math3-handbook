---
title: "Düz olan bir simit"
source: content/G8-riemannian-geometry/01-riemannian-metrics/01-rmet-opening.md
source_hash: "2aa1622d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F(u, v) = (\cos u, \sin u, \cos v, \sin v)$ olsun. $F \colon \mathbb{R}^2 \to \mathbb{R}^4$ dönüşümünün görüntüsü iki birim çemberin çarpımıdır, dolayısıyla bir $T$ simididir. $(-\sin u, \cos u, 0, 0)$ ve $(0, 0, -\sin v, \cos v)$ kısmi türevleri birbirine dik birim vektörlerdir. Demek ki $\mathbb{R}^4$'ün $T$ üzerinde indüklediği metrik $du^2 + dv^2$'dir ve $F$, düzlemden $T$ üzerine bir yerel izometridir (@eq:tlie-flat-torus). $T$'nin küçük bir parçası, düzlemin bükülmüş ama uzatılmamış bir parçasıdır. Her noktanın $\mathbb{R}^n$'nin bir açık kümesine izometrik olan bir komşuluğu varsa metriğe düz deriz. Demek ki $T$ bir düz simittir: @fig:rmet-opening içindeki yapıştırılmış kare.

$\mathbb{R}^3$ içindeki, yarıçapları $a > b$ olan dönel simidin metriği $(a + b\cos v)^2 du^2 + b^2 dv^2$'dir (@eq:tlie-torus-metric). $K = \frac{\cos v}{b(a + b\cos v)}$ eğriliği dış yarıda pozitif, iç yarıda negatiftir.

$\mathbb{R}^3$ içindeki hiçbir kompakt yüzey düz değildir. Orijine en uzak noktasında $K > 0$'dır (@thm:gcv-compact-elliptic). Düzlem için $K = 0$'dır ve bir yerel izometri $K$'yi korur (@thm:egr-theorema-egregium).

Bu nedenle bu cilt uzaydaki yüzeylerden başlamaz. Nesne, her teğet uzayında bir iç çarpım olan bir $M$ manifoldudur ve $\mathbb{R}^3$ içindeki bir yüzey bunun özel bir durumudur. Nash'in bir teoremine göre her Riemann manifoldu, bir $\mathbb{R}^N$'nin bir altmanifolduna izometriktir (notlara bakın), ama bunu kullanmıyoruz.

::: example ex:rmet-flat-lengths (İki simit üzerinde aynı eğri)
$(u, v)$ koordinatlarında, $0 \le t \le 2\pi$ için $\gamma(t) = (t, 2t + 1)$ olsun. Bu, iki simit üzerinde de kapalı bir eğridir: @fig:rmet-opening içindeki eğik çizgi. Düz simit üzerinde hızı $\sqrt5$'tir, dolayısıyla uzunluğu $2\pi\sqrt5 = 14.0496$'dır. $a = 2$ ve $b = 0.8$ olan dönel simit üzerinde hızı, $v = 2t + 1$ ile $\sqrt{(2 + 0.8\cos v)^2 + 2.56}$'dır. Sayısal bir toplam $16.2517$ uzunluğunu verir.
:::

@prop:rmet-flat-tori iki düz simidin ne zaman izometrik olduğunu belirler. Bölüm 4, $S^2$ küresinin düz bir metriği olmadığını ispatlar.

::: check chk:rmet-opening
1. Düz simit üzerinde $t \mapsto F(t, 0)$, $0 \le t \le 2\pi$, eğrisinin uzunluğu nedir?
2. $\mathbb{R}^3$ içindeki $x^2 + y^2 = 1$ silindiri düz müdür? Bu neden en uzak noktayla yapılan akıl yürütmeyle çelişmez?
:::
