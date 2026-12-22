---
title: Özet
source: content/G2-classical-geometry/07-spherical-geometry/summary.md
source_hash: "c407b7c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kürenin doğruları büyük çemberlerdir (@def:sph-great-circle) ve iki büyük çember iki antipodal noktada kesişir (@def:sph-antipodal, @prop:sph-great-circles-meet). $d(x, y) = \arccos \langle x, y \rangle$ uzaklığı üçgen eşitsizliğini sağlar (@def:sph-distance, @thm:sph-triangle-inequality).
- Kürenin izometrileri ortogonal matrislerdir (@def:sph-isometry, @thm:sph-isometries). Her biri, büyük çemberlere göre en çok üç yansımanın çarpımıdır (@def:sph-reflection, @thm:sph-three-reflections).
- Bir küresel üçgenin kenarları ve açıları $(0, \pi)$ aralığındadır (@def:sph-triangle). Üç teorem bunları birbirine bağlar (@thm:sph-law-cosines, @thm:sph-dual-law-cosines, @thm:sph-law-sines). Kutupsal üçgen kenarlar ile açıların bütünlerinin yerini değiştirir (@def:sph-polar-triangle, @prop:sph-polar-duality).
- $\alpha$ açılı bir küresel ikigenin alanı $2\alpha$'dır (@def:sph-lune, @prop:sph-lune-area). Girard teoremi, bir küresel üçgenin alanının küresel fazlalığı olan $A + B + C - \pi$ ile eşit olduğunu söyler (@def:sph-excess, @thm:sph-girard). Bu yüzden açıları eşit olan iki üçgen eştir (@cor:sph-no-similar) ve Euler formülü $V - E + F = 2$ de buradan çıkar (@thm:sph-legendre-euler).
- Stereografik izdüşüm (@def:sph-stereographic) çemberleri çemberlere ve doğrulara götürür ve açıları korur (@thm:sph-stereographic-circles, @thm:sph-stereographic-conformal).
- Eliptik düzlem, antipodal noktaları özdeşleştirilmiş küredir (@def:sph-elliptic-plane). Doğrularından ikisi tek bir noktada kesişir (@prop:sph-elliptic-lines).
- @alg:sph-solve bir üçgeni köşelerinden atan2 ile çözer ve @alg:sph-area alanını iki yolla hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S^2$ | $\mathbb{R}^3$'ün birim küresi, uzunluğu $1$ olan vektörler | @sec:sph-great-circles |
| $d(x, y)$ | birim kürenin iki noktasının küresel uzaklığı $\arccos \langle x, y \rangle$ | @sec:sph-great-circles |
| $\sigma_C$ | birim kürenin $C$ büyük çemberine göre yansıması | @sec:sph-isometries |
