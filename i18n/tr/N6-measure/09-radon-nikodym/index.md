---
title: "İşaretli ölçüler ve Radon-Nikodym teoremi"
source: content/N6-measure/09-radon-nikodym/index.md
source_hash: "0cea081b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f \ge 0$ bir yoğunluk olsun. Bu yoğunluk $A \mapsto \int_A f \, d\mu$ ile bir ölçü verir (@prop:mct-density-measure). $f$ işaret değiştirirse ne olur? $[0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$ alın. Bu fonksiyon @fig:radn-opening içinde çizilmiştir. $\nu(A) = \int_A f \, dx$ küme fonksiyonu hâlâ sayılabilir toplamsaldır ama negatif olabilir. Dağılım fonksiyonu $F(x) = \sin \pi x + \frac{x}{2}$ kimi yerde artar, kimi yerde azalır. Bu bölümde böyle işaretli ölçüleri inceleriz. Sonra karşıt soruyu sorarız: hangi ölçülerin yoğunluğu vardır?

::: figure fig:radn-opening {fig=n6-radn-opening width=0.95}
Solda: $[0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$ yoğunluğu. $f$ ile eksen arasındaki bölge, $f > 0$ olduğu yerde renkli, $f < 0$ olduğu yerde gri boyanmıştır. Sağda: $F(x) = \nu([0, x]) = \sin \pi x + \frac{x}{2}$. $f > 0$ olduğu yerde artar, $f < 0$ olduğu yerde azalır. Sağdaki kesikli çizgiler $f$'nin sıfırlarını, $x_0 \approx 0.551$, $2 - x_0$ ve $2 + x_0$ noktalarını gösterir.
:::

Önce işaretli ölçüleri ve onların pozitif ve negatif kümelerini tanımlarız (@sec:radn-signed). Her işaretli ölçü uzayı bir pozitif parçaya ve bir negatif parçaya ayırır (@sec:radn-hahn). Bu yüzden her işaretli ölçü, ayrık kümeler üzerinde yaşayan iki ölçünün farkıdır (@sec:radn-jordan). Bir $\nu$ ölçüsü, $\mu$'nün sıfır kümelerine kütle vermiyorsa $\mu$'ye göre mutlak sürekli olur (@sec:radn-absolute). Radon-Nikodym teoremi, bu durumda $\nu$'nün bir $d\nu / d\mu$ yoğunluğu olduğunu söyler (@sec:radn-theorem). Genel durumda $\nu$, yoğunluğu olan bir parçaya ve bir tekil parçaya ayrışır (@sec:radn-lebesgue-decomposition). Aynı teorem koşullu beklenen değerleri de verir (@sec:radn-conditional) ve P1'e yoğunluklarını ve genel koşullu beklenen değerini kazandırır (@sec:radn-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir işaretli ölçünün pozitif ve negatif kümelerini, Jordan ayrışımını ve toplam değişimini bulmak;
- Hahn ve Jordan teoremlerini ispatlamak ve onları sınırlı değişimli bir fonksiyonun Jordan ayrışımıyla eşleştirmek;
- iki ölçünün mutlak sürekli ve karşılıklı tekil olup olmadığını test etmek;
- Radon-Nikodym teoremini $L^2$ üzerinde bir fonksiyonelle ispatlamak ve ölçülerin türevleri için zincir kuralını kullanmak;
- $\mathbb{R}$ üzerindeki bir ölçüyü mutlak sürekli, tekil sürekli ve atomik parçalarına ayırmak;
- bir σ-cebire göre koşullu beklenen değeri kurmak, var olduğunu ve tek olduğunu ispatlamak.

## Ön koşullar

Bölüm 2'den ölçülere, σ-sonlu ölçülere, ölçülerin tekliğine ve doğrunun Borel kümelerine ihtiyacınız var (@def:salg-measure, @thm:salg-continuity, @thm:salg-uniqueness, @cor:salg-line). Bölüm 3'ten Lebesgue-Stieltjes ölçülerine, Cantor ölçüsüne ve düzenliliğe ihtiyacınız var (@thm:omeas-stieltjes, @prop:omeas-cantor-measure, @thm:omeas-regularity). Bölüm 5'ten integrallenebilir fonksiyonlara (@def:lint-integrable, @prop:lint-zero-ae, @prop:lint-translation), integralin mutlak sürekliliğine (@thm:lint-absolute-continuity) ve Riemann ile has olmayan integrallere (@thm:lint-riemann, @thm:lint-improper) ihtiyacınız var. Bölüm 6'dan monoton yakınsaklık teoremine ve onun seri biçimine (@thm:mct-monotone, @cor:mct-series-signed), yoğunluklu ölçülere (@prop:mct-density-measure) ve Borel ile Cantelli'nin birinci lemmasına (@prop:mct-borel-cantelli) ihtiyacınız var. Bölüm 8'den Hölder eşitsizliğine ve $L^2$ üzerindeki sınırlı fonksiyonellere (@thm:lsp-holder, @prop:lsp-l2-functional) ihtiyacınız var. N3'ten sınırlı değişimli fonksiyonlara (@thm:bv-jordan, @prop:bv-variation-continuous) ihtiyacınız var. @sec:radn-link-p1 için P1'deki dağılımları, yoğunlukları ve koşullu beklenen değeri bilmek işinizi kolaylaştırır (@def:distribution, @def:density, @def:ce-general).
