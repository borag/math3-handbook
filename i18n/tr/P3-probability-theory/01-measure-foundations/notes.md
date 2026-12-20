---
title: Notlar
source: content/P3-probability-theory/01-measure-foundations/notes.md
source_hash: "2052ae79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Émile Borel 1909'da, rastgele seçilen bir sayının basamaklarına ilişkin verilen bir özelliğe sahip olma olasılığını sordu [@borel1909]. $[0, 1]$ aralığındaki bir noktanın ikili basamaklarını hilesiz bir madenî paranın bağımsız atışları olarak ele aldı ve hemen hemen her sayının normal olduğunu ispatladı. Bu, Kısım 1.1'deki ikili basamaklar modelidir. Onun sayılabilir toplamsallığı, yani başlığındaki “sayılabilir olasılıklar”, önceki teorinin sonlu oyunlarının ötesine atılmış bir adımdı.

Andrey Kolmogorov aksiyomları 1933'te verdi [@kolmogorov1933]. Olasılık, bir σ-cebir üzerinde kütlesi $1$ olan bir ölçüdür, rastgele değişken ölçülebilir bir fonksiyondur ve beklenen değer Lebesgue integralidir. Kitabı ayrıca, tutarlı sonlu boyutlu dağılımlardan dizi uzayı üzerinde bir olasılık kurar. Bu, Bölüm 3'ün ifade ettiği genişleme teoremidir. Bu teoremle Borel'in sonsuz deneme dizileri hakkındaki soruları, tek bir olasılık uzayı hakkındaki sorulara dönüştü.

Bir rastgele değişkenin σ-cebiri ve @thm:pspace-doob-dynkin teoremindeki çarpanlara ayırma, koşullu beklenen değer teorisinden gelir. Joseph Doob bu çarpanlara ayırmayı 1953 tarihli kitabında kullandı [@doob1953]. Bu kitapta koşullu beklenen değerleri ve martingalleri Kolmogorov'un aksiyomları üzerine kurdu. Lemma, Doob'un ve Eugene Dynkin'in adını taşır.

Cantor kümesi, Georg Cantor'un 1884 tarihli bir makalesinde, çıkarılan her aralıkta sabit olan sürekli bir fonksiyonla birlikte ortaya çıktı [@cantor1884]. Henri Lebesgue 1904'te bu tür fonksiyonları kullanarak [@lebesgue1904], sürekli artan bir fonksiyonun türevinin integrali olmak zorunda olmadığını gösterdi. Bir ölçünün mutlak sürekli ve tekil kısımlara Lebesgue ayrışımı, bu örneğin genel biçimidir. $\nu + \gamma$ toplamını kullanan @thm:pspace-lebesgue-decomposition-law teoreminin ispatı, John von Neumann'ın Radon-Nikodym teoremi ispatındaki bir fikri kullanır. Giuseppe Vitali'nin 1905 tarihli kümesi [@vitali1905], olayların bütün kümelerin ailesi değil de bir σ-cebir oluşturmasının nedenidir. @exr:pspace-flip-vitali alıştırması bunu madenî para atışı için gösterir.

## Buradan nereye

Bölüm 2, P1'deki beklenen değeri N6'daki integrale çevirir ve rastgele değişkenler için yakınsaklık teoremlerini ispatlar. Bölüm 3, bağımsızlığı $\sigma(X)$ gibi σ-cebirler aracılığıyla tanımlar, çarpım uzaylarını kurar ve bir dizinin kuyruk olayları için Kolmogorov 0-1 yasasını ispatlar. Bölüm 4, @prop:pspace-quantile-sample önermesindeki uzayda sonlu ortalamalı güçlü yasayı ispatlar. Bölüm 5, dağılımların yakınsamasını inceler. Orada Kısım 1.5'teki dağılım fonksiyonları, süreklilik noktalarında yakınsar. Bölüm 9, bir σ-cebire göre koşullu beklenen değeri tanımlar ve Doob-Dynkin lemması $\mathbb{E}[Y \mid \sigma(X)]$ ifadesini $X$'in bir fonksiyonuna dönüştürür. Bölüm 10, martingaller için, @ex:pspace-digits-information örneğindeki gibi artan σ-cebir ailelerini kullanır. P4, rastgele fonksiyonları, @ex:pspace-random-function örneğindeki gibi bir yol uzayının rastgele elemanları olarak ele alır.

## Başka kitaplar

Rick Durrett (2019), ilk bölümünde aynı ölçü teorisi zemini üzerinde olasılık uzaylarını ve rastgele değişkenleri kurar [@durrett2019, Bölüm 1]. David Williams (1991), ikili basamaklar modelini ve Doob-Dynkin lemmasını kısa ve canlı bir üslupla verir [@williams1991, Bölüm 1 ile 3 arası]. Patrick Billingsley (1995), Borel'in normal sayılarını, Cantor fonksiyonunu ve Lebesgue ayrışımını tam ispatlarla ele alır [@billingsley1995, Kısım 1, 14 ve 31].

## Lean

Mathlib'de bir rastgele eleman, `X : Ω → E` ölçülebilir fonksiyonudur ve dağılımı, @def:pspace-law tanımındaki gibi `MeasureTheory.Measure.map X P` görüntü ölçüsüdür. `MeasureTheory.Measure.map_apply` lemması bu ölçüyü ölçülebilir bir küme üzerinde hesaplar. @def:pspace-generated tanımındaki $\sigma(X)$ σ-cebiri `MeasurableSpace.comap X inferInstance` ifadesidir ve `comap_measurable`, $X$'in bu σ-cebire göre ölçülebilir olduğunu söyler. `measurable_generateFrom` ölçütü @prop:pspace-measurable-generator önermesidir. `MeasureTheory.ext_of_generate_finite` teoremi @thm:pspace-law-unique teoremidir ve `MeasureTheory.Measure.ext_of_Iic` onun yarı doğrular için biçimidir.

Doob-Dynkin lemması, standart bir Borel uzayında (`StandardBorelSpace`) değer alan fonksiyonlar için `Measurable.exists_eq_measurable_comp` olarak, güçlü ölçülebilir fonksiyonlar için ise `MeasureTheory.StronglyMeasurable.exists_eq_measurable_comp` olarak bulunur. @exr:pspace-lean birincisini kullanır. @prop:pspace-complete önermesindeki tamlama `MeasureTheory.Measure.completion` ifadesidir ve `MeasureTheory.Measure.IsComplete`, bir ölçünün tam olduğunu söyler.

Mathlib'de, bir $\mu$ ölçüsünün $\nu$ ölçüsüne göre iki parçalı Lebesgue ayrışımı vardır: `MeasureTheory.Measure.haveLebesgueDecomposition_add`, $\mu$ ölçüsünü `μ.singularPart ν + ν.withDensity (μ.rnDeriv ν)` olarak yazar. Tekil kısım `MeasureTheory.Measure.singularPart` ile, ilişki ise `MeasureTheory.Measure.MutuallySingular` ile gösterilir. @thm:pspace-lebesgue-decomposition-law teoremindeki, atomların ayrıldığı üç parçalı biçim Mathlib'de yoktur. $\mathbb{R}$ üzerindeki bir dağılımın dağılım fonksiyonu `ProbabilityTheory.cdf` ifadesidir.
