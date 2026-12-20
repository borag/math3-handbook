---
title: Notlar
source: content/N6-measure/04-measurable-functions/notes.md
source_hash: "f7f7f715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Lebesgue, 1902 tarihli tezinde [@lebesgue1902] ölçülebilir fonksiyonları, $\{a < f < b\}$ kümelerinin ölçülebilir olması koşuluyla tanımladı. 1904 tarihli derslerinde [@lebesgue1904] bir fonksiyonun görüntü kümesini küçük aralıklara böldü ve bu aralıkların ters görüntülerinin ölçülerini topladı. @sec:mfn-simple içindeki basamaklı yaklaşımların ardındaki fikir budur. Lebesgue, ölçülebilir fonksiyonların limitlerinin ölçülebilir kaldığını gördü. Bu yüzden onun integrali, Riemann integralinin yapamadığı yerde limite geçebilir.

Dmitri Egoroff 1911'de hemen her yerde yakınsamanın neredeyse düzgün olduğunu ispatladı [@egoroff1911]. Carlo Severini aynı sonucu 1910'da ortogonal fonksiyon serileri üzerine bir makalede bulmuştu. Bu yüzden bazı kitaplar sonuca Severini ve Egorov teoremi der. Egoroff'un Moskova'daki öğrencisi Nikolai Lusin 1912'de ölçülebilir bir fonksiyonun neredeyse sürekli olduğunu ispatladı [@lusin1912]. J. E. Littlewood bu bulguları daha sonra gerçek analizin üç ilkesi olarak bir araya getirdi. Bu ilkeler @sec:mfn-lusin kısmının sonunda alıntılanır.

Görüntü ölçüleri olasılıkla birlikte ortaya çıktı. Kolmogorov 1933'te olasılığı ölçü üzerine kurduğunda [@kolmogorov1933], bir rastgele değişken ölçülebilir bir fonksiyon, onun dağılımı da olasılığın bu fonksiyon altındaki görüntüsü oldu. Bunu @sec:mfn-link-p1 içinde görürsünüz.

## Buradan nereye

Bölüm 5, basit bir fonksiyonun integralini onun standart biçimiyle, $f \ge 0$ ölçülebilir bir fonksiyonun integralini de altındaki basit fonksiyonların integrallerinin supremumu olarak tanımlar. Bölümün ana lemması, @thm:mfn-simple-approx içindeki $\varphi_n$ basamaklı dizilerinin bu supremuma ulaştığını söyler. Bölüm 6 bu lemmayı monoton yakınsaklık teoremine dönüştürür. Bölüm 7, $\int |f| \, d\mu$ değerini $\lambda_f$ dağılım fonksiyonundan hesaplayan katmanlı pasta formülünü ispatlar. Bölüm 8, kompakt destekli sürekli fonksiyonların $L^p$ içinde yoğun olduğunu gösterir. Bu, Lusin teoreminin bir biçimidir. Bölüm 12 ise Lusin teoremini Radon ölçüleri için ispatlar.

## Başka kitaplar

[@folland1999, Bölüm 2], ölçülebilir fonksiyonları, basit fonksiyonları ve Egorov teoremini bu bölümle aynı sırayla işler ve Lusin teoremini Radon ölçüleri için kendi Bölüm 7'sinde ispatlar. [@steinshakarchi2005, Bölüm 1], iki teoremi de $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü için ispatlar ve Littlewood'un üç ilkesini belirtir. [@tao2011, Kısım 1.3], integrali basit fonksiyonlardan kurar ve Egorov ile Lusin teoremlerini Littlewood ilkelerinin biçimleri olarak ispatlar. [@billingsley1995], rastgele değişkenleri ölçülebilir dönüşümler, dağılımlarını da görüntü ölçüleri olarak ele alır.

Mathlib'de ölçülebilir bir dönüşüm `Measurable` ile ifade edilir. `Continuous.measurable`, `Measurable.add`, `Measurable.mul` ve `measurable_of_tendsto_metrizable`, @prop:mfn-continuous-borel, @thm:mfn-operations ve @thm:mfn-limits sonuçlarını verir. Basit fonksiyonlar `MeasureTheory.SimpleFunc` ile gösterilir ve `MeasureTheory.SimpleFunc.eapprox`, @thm:mfn-simple-approx içindeki gibi bir basamaklı dizidir. Egorov teoremi `MeasureTheory.tendstoUniformlyOn_of_ae_tendsto`, görüntü ölçüsü ise `MeasureTheory.Measure.map` ile gösterilir [@mathlib2026].
