---
title: Notlar
source: content/G4-manifolds/07-tensors-lie-derivative/notes.md
source_hash: "c1ac074e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss, bir yüzeyi içeriden $E \, du^2 + 2F \, du \, dv + G \, dv^2$ formuyla ölçtü. Riemann bu fikri, 1854 tarihli Göttingen dersinde, herhangi bir boyuta taşıdı. Ders onun ölümünden sonra basıldı [@riemann1868] (@exr:tlie-riemann). $n$ boyutlu bir manifolda bir çizgi elemanı $ds$ verilir. Bu eleman, diferansiyellerin pozitif bir kuadratik formunun kareköküdür ve geometriyi metrik belirler. Riemann ayrıca her noktadaki $n(n - 1)/2$ eğrilik sayısını da saydı.

Christoffel ve Lipschitz 1869'da, bu tür iki formun hangi durumda yalnızca bir koordinat değişimiyle birbirinden farklı olduğunu sordular. Cevapları, 1900 civarında Ricci ve Levi-Civita'nın tensör hesabına götürdü. Bu hesap bileşenleri @eq:tlie-change-of-components gibi kurallarla değiştirir. Einstein bu hesabı 1915'te kütle çekimi teorisi için kullandı. Bu bölümdeki demetler ve kesitler daha sonra, 1930'larda Whitney ve başkalarının çalışmalarıyla geldi ve tensör alanlarına koordinatsız bir anlam kazandırdı.

Killing, 1892'de çizgi elemanı olan bir uzayın hareketlerini inceledi [@killing1892] (@exr:tlie-killing). Sonsuz küçük bir harekete ait koşulları, doğrusal kısmi diferansiyel denklemlerden oluşan bir sistem olarak yazdı. Bu sistem, @eq:tlie-killing-equation ile verilen Killing denklemidir. Bir tensör alanının Lie türevini 1931'de Ślebodziński tanıttı ve ona adını van Dantzig verdi.

## Buradan nereye

Bölüm 8, alterne kovaryant tensörleri, yani diferansiyel formları, $f \mapsto df$ dönüşümünü genişleten dış türevle birlikte inceler. Lie türevi orada Cartan formülü $\mathcal{L}_X = d \, i_X + i_X \, d$ içinde yeniden karşımıza çıkar. Bölüm 9 formların integralini alır ve bir Riemann manifoldunun hacmi bu integrallerden biridir. Bölüm 10, @prop:tlie-angle-form içindeki açı formunu çemberin birinci de Rham kohomolojisine dönüştürür. Bölüm 12 her Lie grubuna, sol ötelemelerinin koruduğu bir metrik verir ve @thm:tlie-killing-sphere içindeki $\mathrm{SO}(3)$ Lie cebirini yeniden bulur. G8, Riemann geometrisi kitabıdır. Levi-Civita koneksiyonunu ve eğrilik tensörünü metrikten kurar; jeodezikleri de en kısa uzunluklu eğriler olarak ele alır.

## Başka kitaplar

[@lee2013, Bölüm 11 ile 13 arası] bu bölüm için en yakın kaynaktır: kovektör alanları ve eğrisel integraller, tensörler ve Lie türevi, uzaklık ve gradyanla birlikte Riemann metrikleri. [@docarmo2016, Kısım 2-5 ve 4-2], birinci temel form ve yüzeylerin izometrileri için G3'ün kaynağıdır. Bu bölüm onları genişletir.

Mathlib, bir vektör demeti üzerindeki Riemann metriğini `Bundle.RiemannianMetric` yapısı olarak tanımlar. Her lifte simetrik pozitif tanımlı bir iç çarpım olan `inner b` vardır [@mathlib2026]. `Bundle.RiemannianBundle` sınıfı böyle bir metriği kaydeder, `Bundle.ContMDiffRiemannianMetric` onun pürüzsüz olmasını ister ve `IsRiemannianManifold` bir manifoldun uzaklığının teğet demeti üzerindeki bir metrikten geldiğini belirtir. Bir yolun uzunluğu ve @def:tlie-riemannian-distance içindeki uzaklık, $[0, \infty]$ değerli `Manifold.pathELength` ve `Manifold.riemannianEDist` ile verilir. `Manifold.metrizableSpace` teoremi, sonlu boyutlu bir uzay üzerinde modellenen her $\sigma$-kompakt Hausdorff manifoldunun metriklenebilir olduğunu söyler, ama ispatı bir Riemann metriği kullanmaz. Bir noktadaki kovaryant tensörler `ContinuousMultilinearMap`, Bölüm 8'deki alterne olanlar ise `AlternatingMap` ile verilir. Mathlib'de Riemann metrikleri için henüz bir varlık teoremi, tensör alanlarının Lie türevi ve Killing alanları yoktur.
