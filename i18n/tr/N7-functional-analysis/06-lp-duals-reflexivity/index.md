---
title: "$L^p$ uzaylarının dualleri ve refleksiflik"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/index.md
source_hash: "e23e5098"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde $f(t) = 1 - 2t$, $L^3[0, 1]$'in bir vektörü olsun. $\lVert g \rVert_{3/2} \le 1$ olan $g$ fonksiyonları arasında $\int_0^1 f g$'yi olabildiğince büyük yapan hangisidir? Hölder eşitsizliği integrali $\lVert f \rVert_3 = 4^{-1/3} \approx 0.630$ ile sınırlar. $g = \operatorname{sgn} f$ işareti $\int |f| = \frac12$ verir, $g = (\frac52)^{2/3} f$ ise yaklaşık $0.614$ verir. $g = 4^{2/3} (1 - 2t) |1 - 2t|$ fonksiyonu sınıra ulaşır. @fig:refl-opening içindeki resim onu gösteriyor.

::: figure fig:refl-opening {fig=n7-refl-opening width=0.95}
Solda: $f(t) = 1 - 2t$ fonksiyonu, Hölder eşitsizliğinin sınırına ulaşan $g = 4^{2/3} f |f|$ fonksiyonu ve kesikli çizgiyle $f$'nin işareti. Sağda: $f g$ ve $f \operatorname{sgn} f = |f|$ çarpımları. İntegralleri $4^{-1/3} \approx 0.630$ ve $\frac12$'dir.
:::

Demek ki $L^3$ içindeki her $f \ne 0$ için, normu $1$ olan ve normuna $f / \lVert f \rVert_3$'te ulaşılan bir $h \mapsto \int h g$ fonksiyoneli vardır. Bu bölüm karşıtını gösterir: $1 < p < \infty$ iken $L^p$ üzerindeki her sınırlı fonksiyonel, tek bir $g \in L^q$ için $h \mapsto \int h g$'dir. Aynısı $p = 1$ ve $\sigma$-sonlu bir ölçü için geçerlidir, ama $p = \infty$ için geçerli değildir. O zaman $1 < p < \infty$ olan $L^p$ uzayları refleksiftir: ikinci dualin içine kanonik gömme örtendir. Bölümün ikinci yarısı refleksif uzayları inceler. Düzgün dışbükeylik refleksifliği gerektirir ve refleksif bir uzayda her fonksiyonelin normuna ulaşılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $L^p$'nin bir vektörünün normuna ulaşan $L^q$ fonksiyonunu bulmak ve $L^p$ üzerindeki bir fonksiyonelin normunu hesaplamak;
- $1 < p < \infty$ için $L^p$'nin dualinin $L^q$ olduğunu Radon-Nikodym teoremiyle ispatlamak ve $\sigma$-sonlu bir ölçü için $L^1$'in dualinin $L^\infty$ olduğunu ispatlamak;
- $L^\infty[0, 1]$'in dualinin $L^1[0, 1]$'den daha büyük olduğunu göstermek;
- hangi klasik uzayların refleksif olduğuna karar vermek ve $\ell^1$, $c_0$, $\ell^\infty$, $L^1[0, 1]$ ve $C[0, 1]$ uzaylarının refleksif olmadığını ispatlamak;
- düzgün dışbükey bir uzayın refleksif olduğunu ispatlamak ve düzlemde $\ell^p$'nin dışbükeylik modülünü hesaplamak;
- refleksifliği kapalı alt uzaylara, bölüm uzaylarına, duallere ve izomorf uzaylara geçirmek;
- normuna ulaşılmayan fonksiyoneller ve en yakın noktası olmayan kapalı bir alt uzay bulmak.

## Ön koşullar

N6'dan $L^p(\mu)$ uzayları (@def:lsp-space), eşitlik durumuyla birlikte Hölder eşitsizliği (@thm:lsp-holder), @thm:lsp-dense teoreminin yoğun sınıfları ve Radon-Nikodym teoremi (@thm:radn-radon-nikodym) gerekir. Bölüm 1'den düzgün dışbükeylik ve Clarkson teoremi (@def:bsp-uniformly-convex, @prop:bsp-clarkson), bölüm uzayları (@def:bsp-quotient-norm) ve izomorfizmalar (@def:bsp-isomorphism) gerekir. Bölüm 3'ten dual uzay ve $c_0$, $\ell^1$ ve $\ell^p$ uzaylarının dualleri (@def:bop-dual, @thm:bop-dual-ell1, @thm:bop-dual-ellp) gerekir. Bölüm 4'ten normlayan fonksiyoneller (@thm:hahn-norming), ikinci dual (@def:hahn-bidual) ve Banach limitleri (@def:hahn-banach-limit) gerekir.

Skalerler gerçektir. Bir $\mu$ ölçüsü ölçülebilir bir $(\Omega, \mathcal{A})$ uzayı üzerindedir; $p$ ve $q$ eşlenik üslerdir, yani $\frac1p + \frac1q = 1$'dir ve $p = 1$ için $q = \infty$'dur.
