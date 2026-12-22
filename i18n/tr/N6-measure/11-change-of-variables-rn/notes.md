---
title: Notlar
source: content/N6-measure/11-change-of-variables-rn/notes.md
source_hash: "201b4267"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Victor Katz [@katz1982], formülün ilk tarihini anlatır. Leonhard Euler 1769'da bir çift katlı integralin iki değişkenini değiştirdi ve bugün determinant olarak yazdığımız çarpanı buldu [@euler1769]. Joseph-Louis Lagrange 1773'te bir elipsoidin çekimini üç katlı bir integralle hesapladı ve küresel koordinatlara geçti [@lagrange1773]. Carl Gustav Jacob Jacobi 1841'de $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantını inceledi ve bileşke dönüşümler için çarpım kuralı da dâhil olmak üzere temel özelliklerini ispatladı [@jacobi1841].

Jacob Schwartz 1954'te kısa bir ispat verdi. Bu ispat küçük küpleri görüntüleriyle karşılaştırır ve ters yöndeki eşitsizliği ters dönüşümden elde eder [@schwartz1954]. @sec:cvar-theorem içindeki ispat bu planı izler, ancak doğrudan tahminlerin yerine Radon-Nikodym teoremini kullanır. Arthur Sard 1942'de, $\mathbb{R}^m$'den $\mathbb{R}^n$'ye $C^k$ sınıfından bir dönüşümün kritik değerlerinin, $k \ge \max(m - n + 1, 1)$ olduğunda sıfır ölçülü olduğunu ispatladı [@sard1942]. @thm:cvar-sard, $m = n$ durumudur ve bu durumda $C^1$ yeterlidir. G4 Manifoldlar, manifoldlar arası pürüzsüz dönüşümler için Sard teoremini ispatlar (@thm:pou-sard) ve pürüzsüz dönüşümün kritik değerini ele alır. @thm:cvar-sard bu iki G4 kavramıyla örtüşür. Bu teorem, $\mathbb{R}^n$'nin açık kümeleri arasındaki $C^1$ dönüşümler durumudur ve burada kritik nokta, $\det D\varphi = 0$ olan bir noktadır. George Box ve Mervin Muller, @prop:cvar-box-muller içindeki yöntemi 1958'de buldu [@boxmuller1958]. Peter Lax 1999'da formülü, sınırlı bir kümenin dışında birim dönüşüme eşit olan ve birebir olması gerekmeyen dönüşümler için, $|\det D\varphi|$ yerine $\det D\varphi$ ile ispatladı [@lax1999]. @exr:cvar-lax1999 alıştırmasında onun formülünü doğru üzerinde deneyebilirsiniz.

## Buradan nereye

Bölüm 12'de Lebesgue ölçüsü ve küre üzerindeki $\sigma$ ölçüsü Radon ölçülerine örnektir ve dönmeler ikisini de korur. Bölüm 13, @thm:cvar-lipschitz-null teoremini Hausdorff ölçüsüne genişletir: $L$ sabitli bir Lipschitz dönüşümü $\mathcal{H}^s$ ölçüsünü en çok $L^s$ ile çarpar (@prop:haus-lipschitz). G4 Manifoldlar, bir manifold üzerinde haritalarla integral alır ve değişken değiştirme formülü, integralin haritalara bağlı olmadığını gösterir. P3 Olasılık Teorisi, rastgele vektörlerin fonksiyonlarının yoğunlukları için @prop:cvar-density önermesini, $\mathbb{R}^n$ üzerindeki normal dağılım için de Gauss integralini kullanır.

## Başka kitaplar

Folland [@folland1999, Kısım 2.6], değişken değiştirme teoremini küçük küplerle ve ters dönüşümle ispatlar. Folland [@folland1999, Kısım 2.7], yüzey ölçüsünü @def:cvar-surface-measure tanımındaki gibi konilerle tanımlar ve kutupsal formülü ispatlar. Spivak [@spivak1965, Bölüm 3], formülü Riemann integralleri için birimin ayrışımı ile ispatlar ve $\mathbb{R}^n$'den $\mathbb{R}^n$'ye dönüşümler için Sard teoremini ispatlar.

Mathlib'de [@mathlib2026], @thm:cvar-linear teoremi `MeasureTheory.Measure.addHaar_image_linearMap` olarak geçer. Değişken değiştirme formülü, ölçülebilir bir kümenin her noktasında türevi olan birebir bir dönüşüm için `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul` olarak geçer. Sıfır ölçülü kümelerin sıfır ölçülü kümelere gitmesi `MeasureTheory.addHaar_image_eq_zero_of_differentiableOn_of_addHaar_eq_zero` ile verilir ve `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero`, @thm:cvar-sard teoremidir. Düzlemdeki kutupsal formül `integral_comp_polarCoord_symm` olarak geçer ve `integral_gaussian`, doğru üzerindeki Gauss integralidir. Yuvarın hacmi `InnerProductSpace.volume_ball` ve `EuclideanSpace.volume_ball` olarak geçer. Küre üzerindeki ölçü `MeasureTheory.Measure.toSphere` olarak geçer ve `MeasureTheory.integral_fun_norm_addHaar`, @eq:cvar-radial eşitliğidir.
