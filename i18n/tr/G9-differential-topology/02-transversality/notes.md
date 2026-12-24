---
title: Notlar
source: content/G9-differential-topology/02-transversality/notes.md
source_hash: "ed42a8de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney'nin 1936 tarihli makalesi [@whitney1936], gömmeleri ve pürüzsüz dönüşümlerle yaklaşımı bütün manifoldlar için araçlar hâline getirdi. Thom'un 1954 tarihli makalesi [@thom1954], hangi homoloji sınıflarının altmanifoldlarla temsil edildiğini incelemek ve kobordizm gruplarını hesaplamak için bir altmanifolda transversal olan dönüşümleri kullanır. @sec:trnv-theorem kısmındaki teoremin sık sık onun adını taşımasının nedeni budur. Pontryagin, regüler değerlerin ters görüntülerini homotopi teorisinde daha önce kullanmıştı ve kitabı [@pontryagin1959] bu yöntemin bir anlatımıdır. Bölüm 8 her ikisine de geri döner.

Whitney'nin 1955 tarihli makalesi [@whitney1955] düzlemden düzleme dönüşümleri ele alır ve katlanmaları ve sivri noktaları bulur. Thom'un 1956 tarihli makalesi [@thom1956], bütün boyutlarda dönüşümlerin tekilliklerine jetler yardımıyla bakar.

## Buradan nereye

Bölüm 3 transversal kesişimlerin noktalarını mod 2 sayar, Bölüm 4 ise onları işaretleriyle sayar. Bölüm 5, @lem:trnv-compact-tube ile verilen tüplerin biricikliğini ispatlar. Bölüm 6, @cor:trnv-generic ile verilen fonksiyonlardan başlar. Bölüm 9, @prop:trnv-discs önermesine bağıl biçimiyle ihtiyaç duyar. Bölüm 8 ve 9, temel gruplar için @prop:trnv-complement önermesini kullanır. Bu bölüm ayrıca G4'ün @prop:pou-approximation içinde ispatsız ifade ettiği şeyi de ispatlar.

N10'da jenerik sözcüğü dinamik sistemler için aynı anlamı taşıyacaktır: sistemlerin rezidüel bir kümesi üzerinde geçerli olan bir özellik.

Mathlib'de [@mathlib2026] Sard teoreminin eşit boyutlar durumu, birimin ayrışımları, `Manifold.IsSubmersionAt` adıyla bir noktada batırmalar ve `Continuous.exists_contMDiff_approx_and_eqOn` adıyla @lem:trnv-euclidean içindeki yaklaşım vardır. Dönüşümlerin bir altmanifolda transversalliği ve jetlerin manifoldu ise yoktur.

## Başka kitaplar

Guillemin ve Pollack [@guillemin1974, Bölüm 1 ve 2], $\mathbb{R}^K$'nin altmanifoldlarıyla ve birçok resimle çalışır. Hirsch [@hirsch1976, Bölüm 2 ve 3], yoğunluk teoremlerini kompakt olmayan manifoldlar için ispatlar. Lee [@lee2013, Bölüm 6], yaklaşım ve homotopi teoremlerini tam ispatlarıyla verir. Kosinski [@kosinski1993, Bölüm IV], kulpları ve cerrahiyi hazırlar. Golubitsky ve Guillemin [@golubitsky1973], jetlerden kararlı dönüşümlere ve hazırlık teoremine ilerler.
