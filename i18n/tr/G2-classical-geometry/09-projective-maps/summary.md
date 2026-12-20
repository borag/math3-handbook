---
title: Özet
source: content/G2-classical-geometry/09-projective-maps/summary.md
source_hash: "17feee60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Projektif dönüşüm, tersinir bir matrisin $[v] \mapsto [Av]$ dönüşümüdür (@def:pmap-projective-transformation). İki matris ancak ve ancak biri ötekinin bir katı ise aynı dönüşümü verir (@prop:pmap-pgl-kernel), bu yüzden bu dönüşümler $\mathrm{PGL}_3(F)$ grubunu oluşturur (@def:pmap-pgl). Afin dönüşümler, sonsuzdaki doğruyu koruyan projektif dönüşümlerdir (@prop:pmap-affine-maps).
- Hiçbir üçü bir doğru üzerinde olmayan dört nokta bir çatı oluşturur ve bir çatıyı başka bir çatıya götüren tek bir projektif dönüşüm vardır (@thm:pmap-frame). $\mathbb{R}$ üzerinde her kolineasyon projektiftir (@thm:pmap-fundamental). Başka cisimlerde bir cisim otomorfizması işin içine girebilir (@rem:pmap-semilinear).
- Bir doğrunun dört noktasının $(A, B; C, D)$ çapraz oranı projektif dönüşümlerle korunur (@def:pmap-cross-ratio, @thm:pmap-cross-ratio-invariant). $24$ sıralama altı değer verir (@thm:pmap-six-values). $-1$ değeri harmonik dörtlüleri tanımlar (@def:pmap-harmonic) ve bunları bir tam dörtgen kurar (@prop:pmap-complete-quadrilateral).
- Perspektiviteler projektiftir (@prop:pmap-perspectivity-projective). Üç nokta, doğrular arasındaki bir projektif dönüşümü belirler (@thm:pmap-three-points) ve böyle her dönüşüm iki ya da üç perspektivitenin çarpımıdır (@thm:pmap-perspectivity-product).
- Projektif konik, tersinir simetrik bir matrisin sıfır kümesidir (@def:pmap-projective-conic). Bütün konikler projektif olarak aynıdır (@thm:pmap-conic-normal-form) ve $[s : t] \mapsto [s^2 : st : t^2]$ bir koniği parametreler (@prop:pmap-conic-parametrization). İki projektif demet bir konik çizer (@thm:pmap-steiner).
- $[p]$ noktasının kutup doğrusu $[Sp]$'dir ve konik üzerindeki bir noktada bu doğru teğet doğrudur (@def:pmap-polar, @prop:pmap-polar-symmetry). Pascal teoremi bir koniğin altı noktası için geçerlidir (@thm:pmap-pascal) ve onun duali Brianchon teoremidir (@thm:pmap-brianchon).
- @alg:pmap-four-points ve @alg:pmap-cross-ratio, $\mathbb{F}_p$ üzerinde hesap yapar. Testler, $p = 7$ ve $11$ için koniğin her altıgeninde Pascal teoremini kontrol eder.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{PGL}_n(F)$ | projektif doğrusal grup, $\mathrm{GL}_n(F)$'nin skalerlere göre bölüm grubu | @sec:pmap-transformations |
| $(A, B; C, D)$ | bir doğrunun dört noktasının çapraz oranı | @sec:pmap-cross-ratio |
| $\lvert x\, y \rvert$ | bir düzlemin iki vektörünün bir tabandaki determinantı | @sec:pmap-cross-ratio |
| $C_S$ | $x^{\mathsf T} S x = 0$ koniği | @sec:pmap-conics |
| $\operatorname{adj}(P)$ | ek matris; $P \operatorname{adj}(P) = (\det P) I$ eşitliğini sağlar | @sec:pmap-compute |
