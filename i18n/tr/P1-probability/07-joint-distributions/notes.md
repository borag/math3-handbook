---
title: Notlar
source: content/P1-probability/07-joint-distributions/notes.md
source_hash: "7aed6d36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Joseph Bertrand, kiriş problemini 1889'da olasılık üzerine yazdığı kitabın başına yakın bir yere koydu [@bertrand1889]. Ona göre üç cevap, “rastgele bir kiriş” ifadesinin, seçme yolu verilmedikçe hiçbir anlam taşımadığını gösteriyordu. Problem, sonsuz kümeler için “rastgele” sözüne karşı standart bir uyarı oldu. 1973'te Edwin Jaynes, bir çembere atılan çubuklar gibi fiziksel bir problemin, dönmeler, ölçek değişimleri ve küçük kaydırmalar altındaki değişmezliği sayesinde cevabı $\frac12$ olarak belirlediğini savundu [@jaynes1973].

Irénée-Jules Bienaymé 1853'te bağımsız hataların toplamının varyansının, varyansların toplamı olduğunu ispatladı [@bienayme1853]. Bunu, @ex:jd-sample-mean içindeki gibi, bir ortalamanın hatasını sınırlamak için kullandı.

Francis Galton 1886'da ana babaların ve çocukların boylarını inceledi [@galton1886]. Ortak tabloda eliptik seviye eğrilerini ve çocukların ortalamaya doğru gerilemesini (regresyon) gördü.

Augustin-Louis Cauchy eşitsizliğini toplamlar için 1821'de ispatladı. Hermann Amandus Schwarz da integraller için bir biçimini 1888'de ispatladı [@steele2004, Bölüm 1]. @thm:cauchy-schwarz-expectation teoreminin $t$ cinsinden ikinci dereceden bir polinomla yapılan ispatı Schwarz'ı izler.

George Box ve Mervin Muller, normal rastgele sayılar için yöntemlerini 1958'de yayımladı [@boxmuller1958]. Bu yöntem, normal ikilinin kutupsal biçimini (@sec:jd-change-of-variables) bir algoritmaya dönüştürür.

## Buradan nereye

Bölüm 8, bir değişkeni diğerine koşullar. $X = x$ verildiğinde $Y$'nin koşullu yoğunluğu $f_{X,Y}(x, y) / f_X(x)$ ifadesidir ve iki değişkenli normal dağılım için ortalaması $\rho x$ olan bir normal dağılımdır. Bu, Galton'un regresyon doğrusudur. Bölüm 9, @sec:jd-sums kısmındaki toplamların ikinci bir ispatını verir: bağımsız değişkenlerin toplamının üreten fonksiyonu, üreten fonksiyonlarının çarpımıdır. Bölüm 10, büyük sayılar zayıf yasası için @thm:variance-of-sum teoremini kullanır. Bölüm 11 ise çok sayıda bağımsız değişkenin toplamlarının yaklaşık normal olduğunu gösterir. N2'nin Bölüm 11'i, @sec:jd-change-of-variables kısmında kullanılan düzlemdeki değişken değiştirmeyi ispatlar.

## Başka kitaplar

William Feller (1968), kesikli değişkenlerin ortak dağılımlarını, toplamları ve kovaryansı birçok örnekle ele alır [@feller1968]. Geoffrey Grimmett ve David Stirzaker (2020), ortak yoğunlukları, değişken değiştirmeyi ve iki değişkenli normal dağılımı kapsar [@grimmett2020]. Joseph Blitzstein ve Jessica Hwang (2019), ortak dağılımları ve çok değişkenli normal dağılımı hikâyelerle açıklar [@blitzstein2019]. Patrick Billingsley (1995), çarpım ölçülerini ve bağımsızlığı ölçü teorisinden kurar [@billingsley1995].

## Lean

Mathlib, iki rastgele değişkenin bağımsızlığını `ProbabilityTheory.IndepFun X Y μ` ile yazar ve gösterimi `X ⟂ᵢ[μ] Y` biçimindedir. Beklenen değerlerin çarpımı `ProbabilityTheory.IndepFun.integral_mul_eq_mul_integral` ile verilir. Kovaryans `ProbabilityTheory.covariance X Y μ` ile yazılır ve gösterimi `cov[X, Y; μ]` biçimindedir. Bu durumda `ProbabilityTheory.IndepFun.covariance_eq_zero`, @prop:jd-covariance-rules önermesinin 4. maddesidir ve `ProbabilityTheory.IndepFun.variance_add`, iki değişken için @thm:variance-of-sum teoremidir. Bağımsız değişkenlerin toplamının dağılımı, `MeasureTheory.Measure.conv` ölçü evrişimidir ve `ProbabilityTheory.gaussianReal_conv_gaussianReal`, @ex:jd-normal-sum örneğidir.
