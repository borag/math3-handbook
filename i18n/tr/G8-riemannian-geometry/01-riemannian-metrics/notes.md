---
title: "Notlar"
source: content/G8-riemannian-geometry/01-riemannian-metrics/notes.md
source_hash: "2cdab43e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, geometrinin temelleri üzerine dersini 1854'te verdi ve ders 1868'de basıldı [@riemann1868]. $n$ boyutlu bir uzayı $n$ sayıyla ve bir uzunluk elemanıyla, yani diferansiyellere göre bir kuadratik formun kareköküyle betimledi. Sabit $\alpha$ eğrilikli metriği de düz metriğin bir katı olarak yazdı. Yuvar modeli, koordinatlarda bir $2$ çarpanı farkıyla, onun $\alpha = -1$ durumudur. Gauss, küçük şekillerin biçimini koruyan dönüşümleri daha önce incelemişti [@gauss1825].

1868'de Beltrami, Lobaçevski geometrisinin sabit negatif eğrilikli bir yüzey üzerinde geçerli olduğunu gösterdi [@beltrami1868]. Clifford 1870'lerde $S^3$ küresinin bir düz simit içerdiğini buldu; bu, @sec:rmet-opening kısmındaki simidin ölçeklenmiş bir kopyasıdır. 1904'te Fubini ve 1905'te Study, $\mathbb{C}P^n$ üzerinde kendi adlarını taşıyan metriği buldu [@study1905]. Hopf'un $S^3$'ten $S^2$'ye dönüşümü 1931'dendir [@hopf1931]. O'Neill 1966'da bir Riemann batırmasının iki tarafının eğriliklerini hesapladı [@oneill1966]; Kısım 4.8 onun formülünü ispatlar.

Whitney 1936'da her pürüzsüz manifoldun bir $\mathbb{R}^N$ içine gömüldüğünü ispatladı [@whitney1936]. Nash, her Riemann metriğinin böyle bir gömmeyle indüklendiğini ispatladı [@nash1956].

## Buradan nereye

Bölüm 2 bu bölümün her metriğinin Levi-Civita koneksiyonunu kurar ve @ex:rmet-hopf-lift örneğindeki dönmeyi açıklar. Bölüm 4 bükülmüş çarpımların, Riemann batırmalarının ve $\mathbb{C}P^n$'nin eğriliğini hesaplar. Bölüm 10 sabit eğrilikli tam manifoldları $\mathbb{R}^n$, $S^n$ ve $\mathbb{H}^n$'nin bölüm uzayları olarak sınıflandırır. Bölüm 11, @thm:rmet-quotient-metric teoremini simetrik uzaylara uygular.

## Başka kitaplar

Lee model uzayları, batırmaları ve değişmez metrikleri [@lee2018, Bölüm 2 ve 3] kaynağında işler. Petersen, [@petersen2016, Bölüm 1] kaynağında, bükülmüş çarpımlar ve batırmalarla birlikte birçok örnekten başlar. Do Carmo'nun, kompakt bir grup üzerindeki iki yanlı değişmez metrikle kısa bir anlatımı [@docarmo1992, Bölüm 1], Gallot, Hulin ve Lafontaine'in ise çözümlü alıştırmalarla birçok örneği vardır [@gallot2004, Bölüm 2].

Mathlib'de vektör demetleri üzerindeki pürüzsüz metrikler `Bundle.ContMDiffRiemannianMetric` olarak, uzaklık ise `IsRiemannianManifold` sınıfıyla birlikte `Manifold.riemannianEDist` olarak vardır [@mathlib2026]. Yarı düzlem için `UpperHalfPlane.dist_eq`, $2\operatorname{arsinh} \frac{|z - w|}{2\sqrt{\operatorname{Im} z \, \operatorname{Im} w}}$ uzaklığını verir; bu, @eq:rmet-half-space-distance ile uyuşur. Mathlib'de Riemann batırmaları bulamadık.
