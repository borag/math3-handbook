---
title: Notlar
source: content/N6-measure/08-lp-spaces/notes.md
source_hash: "e1610f86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Otto Hölder, eşitsizliğini 1889'da sonlu toplamlar için, ortalamalar arasındaki bir eşitsizlik olarak ispatladı [@holder1889a]. Hermann Minkowski, üçgen eşitsizliğini $p$-inci kuvvetlerin toplamları için sayıların geometrisi üzerine yazdığı kitapta ispatladı [@minkowski1896]. Bu kitapta @fig:lsp-unit-balls içindeki birim yuvarlar gibi dışbükey cisimler başrolü oynar. Johan Jensen, dışbükey fonksiyonlar için eşitsizliğini 1906'da verdi [@jensen1906].

1907'de Ernst Fischer, $L^2$ uzayının tam olduğunu ispatladı [@fischer1907]. Aynı yıl Frigyes Riesz, buna denk olan şu önermeyi ispatladı: bir ortonormal sistemin kare toplanabilir katsayı dizileri, $L^2$ içindeki fonksiyonlardan gelir [@riesz1907a]. Ayrıca $L^2$ üzerindeki her sınırlı doğrusal fonksiyoneli bir iç çarpımla temsil etti [@riesz1907]. 1910'da Riesz, $1 < p < \infty$ için $L^p$ uzaylarını tanımladı [@riesz1910]. İntegraller için Hölder ve Minkowski eşitsizliklerini ispatladı ve her $L^p$ uzayının dualini buldu. W. H. Young, evrişimler için eşitsizliklerini 1912'de ispatladı [@young1912].

@sec:lsp-compact içindeki kompaktlık testi, sınırlı bir küme üzerindeki fonksiyonlar için 1931'de Kolmogorov'a [@kolmogorov1931], bütün $\mathbb{R}^n$ için 1933'te M. Riesz'e [@riesz1933] dayanır. [@hancheolsen2010] bu testin tarihini anlatır ve kısa bir ispat verir.

## Buradan nereye

Bölüm 9, bir ölçünün başka bir ölçüye göre yoğunluğunu bulmak için von Neumann'ın bir ispatında, @prop:lsp-l2-functional ile verilen temsili kullanır. Sonraki bir cilt Hilbert uzaylarını ve $L^p$ uzaylarının dualini inceler. Olasılık tarafında P3, koşullu beklenen değerin varlığını $L^2$ içindeki bir izdüşümle ispatlar ve @fig:lsp-modes içindeki yakınsaklık türlerine dağılımda yakınsamayı ekler.

## Başka kitaplar

[@folland1999, Bölüm 6], $L^p$ uzaylarını dualite ve interpolasyonla birlikte işler. [@steinshakarchi2005, Bölüm 2 ve 4], $\mathbb{R}^n$ üzerindeki $L^1$ ve $L^2$ uzaylarıyla ve Hilbert uzaylarıyla çalışır. [@tao2011, Kısım 1.5], @fig:lsp-modes içindeki gibi yakınsaklık türlerini karşılaştırır. [@billingsley1995, Kısım 19 ve 20], olasılık için $L^p$ uzaylarını ve yakınsaklık türlerini işler.

Mathlib'de [@mathlib2026] $\lVert f \rVert_p$ normu `MeasureTheory.eLpNorm`, $L^p$ uzayı `MeasureTheory.Lp` ile gösterilir. Bu uzayın fonksiyonları için `MeasureTheory.MemLp` kullanılır. Hölder eşitsizliği `ENNReal.lintegral_mul_le_Lp_mul_Lq`, Minkowski eşitsizliği `MeasureTheory.eLpNorm_add_le`, Jensen eşitsizliği `ConvexOn.map_integral_le` adını taşır. $L^p$ uzayının tamlığı `MeasureTheory.Lp.instCompleteSpace` örneğidir. Ölçüde yakınsaklık `MeasureTheory.TendstoInMeasure`, Riesz'in alt dizi teoremi `MeasureTheory.TendstoInMeasure.exists_seq_tendsto_ae` adını taşır. Kompakt destekli sürekli fonksiyonların yoğunluğu `MeasureTheory.MemLp.exists_hasCompactSupport_eLpNorm_sub_le` ile verilir. İzdüşüm teoremi `exists_norm_eq_iInf_of_complete_convex`, Riesz temsili `InnerProductSpace.toDual` adını taşır.
