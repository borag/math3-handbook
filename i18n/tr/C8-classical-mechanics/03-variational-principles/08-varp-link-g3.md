---
title: "G3'ün jeodezikleri"
source: content/C8-classical-mechanics/03-variational-principles/08-varp-link-g3.md
source_hash: "1ace6f61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G3 jeodeziklerle mekanik olmadan, bir yüzey üzerinde, yüzey boyunca ivmesi olmayan eğriler olarak karşılaştı. Bu kısım, onların @sec:varp-geodesics kısmındaki serbest hareketler olduğunu gösterir.

## Yüzeyler üzerinde jeodezikler {#sec:varp-link-g3-geodesics link=G3}

G3'te bir $S \subseteq \mathbb{R}^3$ yüzeyi üzerinde [[surface-geodesic|jeodezik]], hız vektörü paralel bir alan olan bir eğridir (@def:geo-geodesic). Bu, ivmesinin $S$'ye dik olması demektir. $S$ üzerindeki bir serbest hareketin de aynı özelliği vardır: ona yalnızca yüzeyin kuvveti etki eder. Bir haritada her ikisi de aynı denklemleri, @eq:varp-geodesic-equation ile @prop:geo-equations içindeki denklemleri, sağlar. @prop:varp-free-motion önermesinin 1. maddesi @prop:geo-constant-speed önermesidir, @ex:varp-great-circles ise @prop:geo-sphere önermesidir.

Bir eğrinin @def:geo-energy tanımındaki enerjisi, $U = 0$ ile bizim etkimizdir. Uzunluğun birinci varyasyonu (@thm:geo-first-variation), @thm:varp-first-variation teoreminin $L = \lvert v \rvert_g$ durumudur ve kovaryant türevle yazılmıştır. G3, eğrilerin durağan olmasından fazlasını ispatladı. En kısa eğriler jeodeziktir (@prop:geo-shortest-is-geodesic) ve bir jeodeziğin kısa bir parçası, uçları arasındaki en kısa eğridir (@thm:geo-locally-shortest). Bu, @prop:varp-short-minimum önermesinin 1. maddesinin benzeridir; orada kısa süreler için osilatörün etkisi en küçüktür.

@def:geo-exponential-map tanımındaki [[exponential-map|üstel dönüşüm]], $\mathbf{p}$'deki bir $\mathbf{w}$ hız vektörünü, serbest hareketin $1$ anındaki konumuna gönderir. Birim küre üzerinde $\mathbf{p}$'den çıkan bütün jeodezikler, $\pi$ uzunluğundan sonra $-\mathbf{p}$'de yeniden buluşur; osilatörün $0$'dan çıkan bütün hareketlerinin $\pi$ süresinden sonra $0$'da buluşması gibi. G8 böyle noktalara eşlenik noktalar der. G8, herhangi bir boyuttaki Riemann manifoldları üzerinde, bir jeodeziğin ilk eşlenik noktasından sonra en kısa eğri olmadığını ispatlar.
