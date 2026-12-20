---
title: Notlar
source: content/P3-probability-theory/03-independence-zero-one/notes.md
source_hash: "6db75bb6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Émile Borel 1909'da hemen hemen her sayının normal olduğunu ispatladı [@borel1909]. Bu yolda, olasılıklarının toplamı sonsuz olan bağımsız olaylardan sonsuz çoğunun gerçekleştiğini, toplam sonlu olduğunda ise yalnızca sonlu çoğunun gerçekleştiğini gösterdi. Francesco Paolo Cantelli 1917'de ikinci yarının bağımsızlığa ihtiyaç duymadığını gördü [@cantelli1917]. Kolmogorov, 1933 tarihli Grundbegriffe'de sonsuz çarpımlar üzerindeki ölçüleri genişleme teoremiyle kurdu ve 0-1 yasasını bu kitabın ekinde ispatladı [@kolmogorov1933].

Paul Erdős ve Alfréd Rényi 1959'da, Cantor serileri üzerine bir makalede, ikinci lemmanın olaylar yalnızca ikişerli bağımsız olduğunda da geçerli olduğunu ispatladı [@erdosrenyi1959]. 1970'te, $n$ adil atışta en uzun tura serisinin $\log_2 n$'ye yakın olduğunu buldular [@erdosrenyi1970]. Nasrollah Etemadi 1981'de ikişerli bağımsızlığın güçlü yasa için de yeterli olduğunu ispatladı [@etemadi1981]. Edwin Hewitt ve Leonard Savage, 1955'te, de Finetti teoremini genişleten simetrik ölçüler üzerine bir makalede kendi 0-1 yasalarını ispatladı [@hewittsavage1955]. Simon Broadbent ve John Hammersley 1957'de perkolasyonu ortaya attı [@broadbent1957] ve Harry Kesten 1980'de bunun kare kafes üzerindeki kritik değerini buldu [@kesten1980].

Birkaç rastgele bitten elde edilen ikişerli bağımsız bitler, 1980'lerde bilgisayar biliminin bir aracı oldu. @ex:indep-max-cut örneğindeki büyük kesim gibi algoritmalarda rastgele bitlerden tasarruf sağlarlar ve rastgelelikten arındırma çalışmasının başlangıcıdır.

## Buradan nereye

Bölüm 4, güçlü büyük sayılar yasasını genel hâliyle ve @ex:indep-sign-series örneğindeki rastgele serinin yakınsaklığına karar veren Kolmogorov üç seri teoremini ispatlar. Bu serilerin olayları kuyruk olaylarıdır. Bu bölüm olasılığın $0$ ya da $1$ olduğunu söyler, Bölüm 4 ise hangisi olduğunu söyler. Bölüm 9 koşullu beklenen değeri tanımlar ve 0-1 yasaları Bölüm 11'de martingaller üzerine teoremler olarak geri döner. Lévy'nin 0-1 yasası $\mathbb{P}(A \mid X_1, \ldots, X_n) \to \mathbf{1}_A$ olduğunu söyler ve Kolmogorov yasasının ikinci bir ispatını verir. Güçlü yasanın geriye doğru martingallerle ispatı, limitin bir sabit olduğunu göstermek için Hewitt-Savage yasasını kullanır. Bölüm 13, Brown hareketi için bir 0-1 yasası olan, yolun başlangıcına ilişkin Blumenthal 0-1 yasasını belirtir. P4, Kolmogorov'un genişleme teoremini ispatlar.

## Başka kitaplar

Rick Durrett (2019), bağımsızlığı, Borel ve Cantelli lemmalarını ve her iki 0-1 yasasını ikinci ve dördüncü bölümlerinde ele alır [@durrett2019, Kısım 2.1, 2.3, 2.5 ve 4.1]. En uzun tura serisi onun örneklerinden biridir. David Williams (1991), π-sistemi lemmasını, bağımsızlığı ve Kolmogorov yasasını kısa ve açık biçimde anlatır [@williams1991, Bölüm 4]. Patrick Billingsley (1995), birim aralık üzerinde bağımsız değişkenlerin sonsuz dizilerini kurar ve her iki lemmayı ve 0-1 yasasını seriler üzerine pek çok örnekle ispatlar [@billingsley1995, Kısım 4 ve 5].

## Lean

Mathlib'de `ProbabilityTheory.Indep m₁ m₂ μ` iki σ-cebirin bağımsız olduğunu söyler ve `ProbabilityTheory.iIndep m μ` bunu bir aile için söyler. Olaylar ve fonksiyonlar için adlar `IndepSet`, `iIndepSet`, `IndepFun` ve `iIndepFun`'dır ve `iIndepSet_iff_iIndep` bağımsız olayları bağımsız σ-cebirlere çevirir. @thm:indep-pi-system teoremindeki π-sistemi ölçütü `ProbabilityTheory.IndepSets.indep`'tir. @prop:indep-mean-product önermesindeki çarpımın beklenen değeri kuralı `ProbabilityTheory.IndepFun.integral_mul_eq_mul_integral`'dır.

Kolmogorov'un 0-1 yasası `Mathlib.Probability.Independence.ZeroOne` içindedir. Orada `indep_limsup_atTop_self` kuyruk σ-cebiri `limsup m atTop`'un kendisinden bağımsız olduğunu söyler, `measure_eq_zero_or_one_of_indepSet_self` bunu $0$ ve $1$ değerlerine çevirir ve `measure_zero_or_one_of_measurableSet_limsup_atTop` yasanın tamamıdır. @exr:indep-lean bu adları kullanır. Borel ve Cantelli lemmaları `MeasureTheory.measure_limsup_atTop_eq_zero` ve bağımsız olaylar için `ProbabilityTheory.measure_limsup_eq_one`'dır.
