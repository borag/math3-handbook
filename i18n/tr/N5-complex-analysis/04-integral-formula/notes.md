---
title: Notlar
source: content/N5-complex-analysis/04-integral-formula/notes.md
source_hash: "0f12b380"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Cauchy integral formülünü Torino'da yaşarken buldu. 1831'de Torino Akademisi'ne sunduğu bir incelemede, bir fonksiyonun bir çemberin içindeki değerini çember üzerinde bir integral olarak yazdı [@cauchy1831]. $1/(\zeta - z)$ çekirdeğini, @thm:cif-analytic içindeki gibi bir geometrik seriye açtı ve böylece fonksiyonun kuvvet serisini elde etti. İntegralin sınırını, @thm:cif-estimates teoremindeki gibi, katsayıları sınırlamak için kullandı. Yönteme limitler hesabı adını verdi ve onu gök mekaniğinin serilerine uyguladı. Orada soru, bir pertürbasyon serisinin yakınsayıp yakınsamadığıydı.

Sınırlı tam fonksiyonların sabit olduğunu söyleyen teorem, onu 1847'de çift periyotlu fonksiyonlar üzerine verdiği derslerde kullanan Liouville'in adını taşır. Bu derslerin notlarını Borchardt ancak 1880'de yayımladı [@borchardt1880]. Cauchy genel ifadeyi 1844'te zaten yayımlamıştı, bu yüzden ad bir gelenek meselesidir. Karmaşık analiz üzerine yazılmış kitapların çoğu, @sec:cif-liouville içinde olduğu gibi, cebirin temel teoremini @thm:cif-liouville ile ispatlar.

Giacinto Morera, Cauchy teoreminin karşıtını 1886'da, fonksiyonlar teorisinin temel bir teoremi üzerine yazdığı kısa bir notta ispatladı [@morera1886]. Weierstrass 1880'de, her kompakt küme üzerinde düzgün yakınsayan analitik fonksiyonlar serisinin limitinin analitik olduğunu ve türevler serisinin türeve yakınsadığını gösterdi [@weierstrass1880]. Aynı makalede, toplamı bir bölgede bir analitik fonksiyon, başka bir bölgede ise farklı bir fonksiyon olan bir seri verdi. Bu seri, bir formülün tek bir analitik fonksiyon tanımlaması gerekmediğini gösterdi.

@sec:cif-general içindeki @thm:cif-general-formula ispatı John Dixon'a aittir [@dixon1971]. Cauchy teoreminin çevrimler için daha önceki ispatları kare ızgaralarını ya da bölgenin topolojisini kullanırdı. Dixon'ın ispatı ise yalnızca bir disk üzerindeki formülü ve Liouville teoremini kullanır. Türevleri hesaplamak için bir çember üzerinde yamuk kuralını kullanma fikri, en azından, örtüşme hatasını inceleyen Lyness ve Moler'e [@lynessmoler1967] kadar uzanır. Trefethen ve Weideman, periyodik ve analitik integrandlar için yamuk kuralının hızlı yakınsamasını, ana örnek olarak Cauchy integrallerini alarak derler [@trefethen2014].

## Buradan nereye

Bölüm 5, @eq:cif-annulus içindeki iki integrali bir Laurent serisine açar ve yalıtılmış tekil noktaları sınıflandırır. Bölüm 6, genel formülü rezidü teoremine dönüştürür. Bölüm 7, argüman ilkesiyle sıfırları sayar ve Hurwitz teoremini ispatlamak için @thm:cif-weierstrass teoremini kullanır. Bölüm 8, @prop:cif-mean-value ile ve @exr:cif-poisson içindeki Poisson formülüyle başlar. Bölüm 9, Schwarz lemmasını maksimum modül ilkesiyle ispatlar. Bölüm 10, Riemann dönüşüm teoremine giden ana adım olan normal aileler üzerine Montel teoremini ispatlamak için Cauchy kestirimlerini kullanır. Bölüm 11, kestirimleri sonlu mertebeli tam fonksiyonlar teorisine geliştirir. Bölüm 12 ise gama ve zeta fonksiyonlarını tanımlamak ve onları analitik olarak sürdürmek için @thm:cif-weierstrass ile @thm:cif-identity teoremlerini kullanır. @sec:cif-computing içindeki ayrık formül, analitik fonksiyonların türevlerini, sıfırlarını ve kontur integrallerini hesaplayan birçok programın temelidir.

## Başka kitaplar

[@ahlfors1979, Bölüm 4], Cauchy teoremini çevrimler için indis koşuluyla ispatlar ve integral formülünü, Taylor serisini ve analitik fonksiyonların yerel özelliklerini türetir. [@steinshakarchi2003, Bölüm 2], diskler ve oyuncak konturlar üzerindeki teoremle birkaç sayfada integral formülüne, Liouville teoremine, Morera teoremine ve özdeşlik teoremine ulaşır. [@trefethen2014], çemberler üzerinde yamuk kuralının birçok sayısal örneğini verir.

Mathlib'de [@mathlib2026], bir disk üzerindeki Cauchy formülü `DiffContOnCl.two_pi_i_inv_smul_circleIntegral_sub_inv_smul`, bir yuvar üzerindeki kuvvet serisi `DifferentiableOn.hasFPowerSeriesOnBall` ile verilir ve Cauchy kuvvet serisi `hasSum_two_pi_I_cauchyPowerSeries_integral` içindedir. Türev için kestirim `Complex.norm_deriv_le_of_forall_mem_sphere_norm_le` ile verilir. Liouville teoremi `Differentiable.apply_eq_apply_of_bounded`, onun polinom biçimi `Differentiable.exists_eq_polynomial_eval_of_isBigO_pow`, cebirin temel teoremi ise `Complex.exists_root` ile verilir. Morera teoremi `Complex.isConservativeOn_and_continuousOn_iff_isDifferentiableOn` içindedir ve Weierstrass teoremi `TendstoLocallyUniformlyOn.differentiableOn` ile `TendstoLocallyUniformlyOn.deriv` ile verilir. Bir sıfırın mertebesi `analyticOrderAt`, özdeşlik teoremi ise `AnalyticOnNhd.eqOn_of_preconnected_of_frequently_eq` ile verilir. Maksimum modül ilkesi `Complex.eqOn_of_isPreconnected_of_isMaxOn_norm` ve `Complex.norm_le_of_forall_mem_frontier_norm_le` ile verilir.
