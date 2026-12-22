---
title: Notlar
source: content/P3-probability-theory/09-conditional-expectations/notes.md
source_hash: "df7ff62f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pierre-Simon Laplace, yanlılığı bilinmeyen bir madenî para için bir tura dizisinden sonra tura gelme olasılığını hesapladı ve 1814 tarihli denemesinde @prop:cexp-random-bias içindeki $\frac{S_n + 1}{n + 2}$ ardışıklık kuralını ortaya koydu [@laplace1814]. Ona göre yanlılık, atışlardan önce düzgün dağılmıştı ve atışlar bu dağılımı 4. maddedeki beta dağılımına dönüştürdü.

Otto Nikodym, 1930'da Radon'un ölçülerin yoğunlukları hakkındaki teoremini soyut ölçü uzaylarına genişletti [@nikodym1930]. Andrey Kolmogorov, 1933 tarihli Grundbegriffe kitabının V. Bölümünde bu teoremi, bir fonksiyonun değeri verildiğinde koşullu olasılığı ve koşullu beklenen değeri tanımlamak için kullandı [@kolmogorov1933]. Aynı bölümde Borel'in küre üzerindeki paradoksunu açıkladı: olasılığı sıfır olan bir koşul, ancak bir koşullar ailesinin parçası olarak anlam taşır.

Joseph Doob, bir σ-cebire göre koşullu beklenen değeri 1953 tarihli kitabının merkezî aracı yaptı ve orada gerçek değişkenler için koşullu dağılımların varlığını ispatladı [@doob1953]. Bölüm 10'daki martingaller aynı kitaptan gelir. Rudolf Kalman, @prop:cexp-kalman içindeki filtreyi 1960'ta Gauss gürültülü doğrusal sistemler için yayımladı [@kalman1960]. Bu filtre on yıl içinde Apollo uzay araçlarına yol gösterdi ve bugün çoğu navigasyon sisteminde çalışır.

## Buradan nereye

Bölüm 10, bir martingali $\mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = M_n$ koşulunu sağlayan bir $(M_n)$ dizisi olarak tanımlar ve açılış örneğindeki dyadik ortalamalar onun ilk örneğidir. Bölüm 11'deki yakınsaklık teoremi, açılıştaki tabloda yer alan hatanın yalnızca bu örnek için değil, her $X \in L^2$ için $0$'a yakınsadığını gösterir. Bölüm 12, @def:cexp-kernel içindeki çekirdekleri geçiş dağılımları olarak, @sec:cexp-conditional-independence içindeki koşullu bağımsızlığı da bütün gelecek için Markov özelliği olarak kullanır. Bayesçi istatistik, @prop:cexp-random-bias içindeki 4. maddede olduğu gibi, verilere göre bir parametrenin düzenli koşullu dağılımlarının incelenmesidir. Kalman filtresi, doğrusallaştırma ve parçacık yöntemleriyle doğrusal olmayan modellere genişler.

## Başka kitaplar

David Williams (1991), koşullu beklenen değeri @sec:cexp-projection içinde yapıldığı gibi $L^2$ içindeki izdüşümden kurar ve her adımı özenle açıklar [@williams1991, Bölüm 9]. Rick Durrett (2019), özellikleri ve düzenli koşullu dağılımları kısa bir biçimde verir [@durrett2019, Kısım 4.1]. Patrick Billingsley (1995), koşullu olasılığı koşullu beklenen değerden önce ele alır ve sıfır olasılıklı olaylara koşullamanın paradokslarından çok sayıda örnek verir [@billingsley1995, Kısım 33 ve 34].

## Lean

Mathlib, `m` σ-cebiri verildiğinde koşullu beklenen değer olan `MeasureTheory.condExp m μ X` için `μ[X | m]` yazar. @thm:cexp-l2-projection içindeki $L^2$ izdüşümü `MeasureTheory.condExpL2` olarak adlandırılır. Kule kuralı `MeasureTheory.condExp_condExp_of_le`, bilineni dışarı almak `MeasureTheory.condExp_mul_of_stronglyMeasurable_left`, koşullu Jensen eşitsizliği ise `ConvexOn.map_condExp_le` olarak geçer. @prop:cexp-independent içindeki bağımsız σ-cebir kuralı `MeasureTheory.condExp_indep_eq` olarak geçer ve @exr:cexp-lean-independent bunu kullanır. @def:cexp-conditional-independence içindeki koşullu bağımsızlık `ProbabilityTheory.CondIndep` olarak geçer. Çekirdekler `ProbabilityTheory.Kernel` ile gösterilir; olasılık çekirdekleri için `ProbabilityTheory.IsMarkovKernel` sınıfı vardır. @def:cexp-regular içindeki düzenli koşullu dağılım `ProbabilityTheory.condDistrib` olarak geçer ve `ProbabilityTheory.compProd_map_condDistrib`, ortak dağılım için @thm:cexp-disintegration içindeki ayrıştırmadır.
