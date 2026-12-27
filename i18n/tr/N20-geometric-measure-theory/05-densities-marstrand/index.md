---
title: "Yoğunluklar ve Marstrand teoremi"
source: content/N20-geometric-measure-theory/05-densities-marstrand/index.md
source_hash: "00a5f1bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüz bir eğrinin bir noktası etrafındaki küçük bir yuvar, neredeyse tam olarak $2r$ uzunluğunu içerir. Cantor kümesinin bir noktası etrafındaki küçük bir yuvar için böyle bir kural yoktur. @fig:mdns-opening, yuvarın kütlesinin $(2r)^s$ ile bölümünü gösteriyor; burada $s$, kümenin boyutudur. Bu sayı iki değer arasında sonsuza kadar salınır. Bu boyutta olan, ölçüsü pozitif ve sonlu olan ve hemen her noktada bir limiti bulunan hiçbir küme yoktur.

::: figure fig:mdns-opening {fig=n20-mdns-opening width=0.95}
Cantor ölçüsü $\nu$ için $q(0, r) = \nu(\overline{B}(0, r))/(2r)^s$ bölümünün $\log r$'ye göre grafiği. Bölüm, her periyotta $4^{-s}$ ile $2^{-s}$ arasında gidip gelir.
:::

Kullandığımız araç, ölçüler için bir büyüteçtir. Yuvarların kütlesi için aynı sınırlar, ikinci yarıda bir kümenin ne kadar büyük olduğunu ve izdüşümlerinin ne kadar büyük olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kümelerin yoğunluklarını ve ölçülerin teğet ölçülerini hesaplamak;
- pozitif ve sonlu bir yoğunluğun teğet ölçüleri düzgün yaptığını ispatlamak;
- böyle bir yoğunluğun yalnızca tam sayı boyutlarda var olduğunu ispatlamak;
- düzlem olmayan bir düzgün ölçü vermek ve Preiss teoremini ifade etmek;
- Frostman lemması ile, küçük yuvarlar üzerinde kütlesi küçük olan bir ölçü kurmak;
- bir kümenin boyutunu enerjilerle bulmak ve hemen her izdüşümün bu boyutu koruduğunu ispatlamak;
- istisnai yönler ve Furstenberg kümeleri hakkında neyin bilindiğini söylemek.

## Ön koşullar

N3'ten: Hutchinson'ın kümeleri (@thm:cmap-hutchinson) ve ayrılabilir fonksiyon uzayları (@cor:sw-separable). N6'dan: Tonelli ve Riesz teoremleri (@thm:fub-tonelli, @thm:rmk-riesz), katmanlı pasta formülü (@prop:fub-layer-cake) ve dağılım fonksiyonlarından elde edilen ölçüler (@thm:omeas-stieltjes). Yine N6'dan: Hausdorff ölçüsü (@prop:haus-scaling, @prop:haus-countable-stability), kendine benzer kümeler (@thm:haus-self-similar, @exr:haus-hausdorff) ve kütle dağılımı ilkesi (@thm:haus-mass-distribution).

Bölüm 1'den: yoğunluklar (@def:hcov-density, @thm:hcov-density-comparison, @cor:hcov-density-bounds) ve örnek olarak Cantor kümesi (@ex:hcov-cantor-value, @exr:hcov-different-densities, @exr:hcov-cantor-densities). Yine Bölüm 1'den: ölçülerin türevleri (@lem:hcov-derivative-bounds, @thm:hcov-differentiation, @cor:hcov-lebesgue-points) ve zayıf yıldız limitler (@prop:hcov-weak-limits, @thm:hcov-weak-compactness). Bölüm 3'ten: bir grafiğin alanı (@prop:arco-surfaces). Bölüm 4'ten, örnekler ve karşılaştırma için: @thm:rcfb-tangent, @pit:rcfb-factor ve dört köşeli küme (@def:rcfb-four-corner, @thm:rcfb-four-corner).

“Kısım 5.4” ve benzerleri bu bölüme, “Kısım 4.6” ise Bölüm 4'e gönderme yapar. $\mathcal{H}^s$ ölçüsü ve $\mathcal{H}^s_\infty$ içeriği, Bölüm 1'deki $\omega_s 2^{-s}$ sabitini taşır. Kapalı yuvar $\overline{B}(x, r)$, açık yuvar $B(x, r)$ ile gösterilir ve $\dim_H$ Hausdorff boyutudur. $\operatorname{supp} \mu$ desteği, her $r > 0$ için $\mu(B(x, r)) > 0$ olan $x$'lerin kümesidir.
