---
title: Notlar
source: content/P2-statistics/01-descriptive-statistics/notes.md
source_hash: "8291ec55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün iki veri kümesi teoriden daha eskidir. Ladislaus von Bortkiewicz, 1898'de küçük sayılar yasası üzerine yazdığı bir kitapta Prusya ordusunda at tepmesiyle ölenlerin sayısını yayımladı [@bortkiewicz1898]. W. S. Gosset, uyku verilerini 1908'de, $t$ istatistiğinin dağılımını bulan makalesinde yayımladı [@student1908]. Bu cildin Bölüm 2'si onun sorusuna geri dönüyor.

Ampirik dağılım fonksiyonunun teoremleri, tek bir derginin tek bir cildinden çıkmıştır. 1933'te Giornale dell'Istituto Italiano degli Attuari, neredeyse aynı başlığı taşıyan üç makale yayımladı. Andrey Kolmogorov, sürekli bir $F$ için $\sqrt{n} D_n$ değişkeninin limit dağılımını buldu [@kolmogorov1933b]. Valery Glivenko, sürekli bir $F$ için hemen hemen kesin olarak $D_n \to 0$ olduğunu ispatladı [@glivenko1933]. Francesco Paolo Cantelli sonucu her $F$'ye genişletti [@cantelli1933].

## Buradan nereye

Bölüm 2, normal bir örneklem için örneklem ortalamasının ve $S_n^2$'nin kesin dağılımını buluyor. Bölüm 3, hangi özetlerin bir parametrenin iyi kestirimleri olduğunu ve $S_n^2$'de neden $n - 1$'e bölündüğünü soruyor. Bölüm 8, değerleri atılmış sıra istatistikleri olan ranklardan testler kuruyor. Bölüm 9, her formülde $F$ yerine $F_n$ koyuyor (@prop:desc-ecdf-quantile ile gelen yerine koyma kuralı) ve $F_n$'den yeniden örnekleme yapıyor. Bölüm 10, bir serpilme grafiğine bir doğru uyduruyor.

P7 Matematiksel İstatistik dersi, $\sqrt{n}(F_n - F)$ ampirik sürecini ve onun limitini ele alır; bu cildin teoremlerinin genel biçimlerinin de yeri orasıdır. P17 Bayesçi Parametrik Olmayan Yöntemler dersi, $F$'nin kendisine bir önsel dağılım koyar. Dirençli kestirimler teorisi, kırılma noktasını ve tek bir değerin etkisini genel olarak inceler; @exr:desc-breakdown alıştırması bu teorinin ilk alıştırmasıdır [@huber1981].

## Başka kitaplar

John Tukey'in 1977 tarihli kitabı, veriyi elle çizme üzerine uzun bir derstir: gövde-yaprak çizimleri, kutu grafikleri ve düzleştirme [@tukey1977]. Bernard Silverman'ın kitabı, çekirdek kestirimleri üzerine hâlâ en iyi kısa metindir [@silverman1986]. Peter Huber (1981), aşırı değerlere direnen kestirimler üzerine klasik metindir [@huber1981].

## Lean

Mathlib'de $\mathbb{R}$ üzerindeki bir olasılık ölçüsünün dağılım fonksiyonu `ProbabilityTheory.cdf`'tir; yanında `ProbabilityTheory.monotone_cdf`, `ProbabilityTheory.tendsto_cdf_atBot` ve `ProbabilityTheory.tendsto_cdf_atTop` vardır. `MeasureTheory.Measure.eq_of_cdf`, dağılım fonksiyonunun dağılımı belirlediğini söyler. @thm:desc-ecdf-pointwise, b.a.d. ve sınırlı olan $\mathbf{1}\{X_i \le x\}$ göstergelerine uygulanan `ProbabilityTheory.strong_law_ae_real` teoremidir. @prop:desc-order-statistic-cdf içindeki sayım binom dağılımlıdır. Mathlib'de binom dağılımı hem `PMF.binomial` olarak hem de `ProbabilityTheory.binomial` ölçüsü olarak vardır. Mathlib'de bir örneklemin ampirik dağılım fonksiyonu yoktur: `Mathlib/Dynamics/Ergodic/EmpiricalMeasure.lean` içindeki `MeasureTheory.empiricalMeasure`, bir dönüşümün yörüngesinin ampirik ölçüsüdür. Bir Lean yazarı $F_n$'yi göstergelerin ortalaması olarak tanımlayabilir ve @thm:desc-glivenko-cantelli, @prop:desc-mean-minimizes ile @prop:desc-order-statistic-cdf sonuçlarını yeni sonuçlar olarak ispatlamalıdır.
