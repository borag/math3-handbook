---
title: "Notlar"
source: content/N7-functional-analysis/02-hilbert-spaces/notes.md
source_hash: "83a2b193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

David Hilbert, 1904'te başlayan altı makalelik bir dizide, simetrik çekirdekli integral denklemlerini doğrusal denklem sistemlerinin limitleri olarak inceledi [@hilbert1904]. 1906 tarihli dördüncü makale, karelerinin toplamı sonlu olan diziler üzerinde sınırlı kalan, sonsuz çoklukta değişkenli doğrusal ve kuadratik formları inceledi [@hilbert1906]. Bu uzay bugün $\ell^2$'dir.

Jørgen Gram 1883'te fonksiyonları birbiri ardınca ortogonal hâle getirdi; amacı onları en küçük karelerle serilere açmaktı [@gram1883]. Erhard Schmidt, 1907'de basılan tezinde yönteme bugünkü biçimini verdi [@schmidt1907]. 1908'de karelerinin toplamı sonlu olan dizileri geometri diliyle, uzaklıklar, ortogonallik ve izdüşümlerle betimledi [@schmidt1908].

1907'de Comptes rendus'deki dört kısa not $L^2$'yi geometrik bir uzay yaptı. Ernst Fischer $L^2$'nin tam olduğunu ispatladı [@fischer1907]. Frigyes Riesz, bir ortonormal sistem için karelerinin toplamı sonlu olan her katsayı dizisinin bir fonksiyondan geldiğini ispatladı [@riesz1907a]. Riesz ve Maurice Fréchet ayrıca aynı sıralarda, $L^2$ üzerindeki her sınırlı doğrusal fonksiyonelin sabit bir fonksiyonla iç çarpım olduğunu buldu [@riesz1907; @frechet1907]. Alfréd Haar, basamak fonksiyonlarından oluşan sistemini 1910 tarihli tezinde kurdu [@haar1910].

John von Neumann soyut bir Hilbert uzayının aksiyomlarını 1930'da verdi [@vonneumann1930] ve onu 1932 tarihli kitabında kuantum mekaniği için kullandı [@vonneumann1932]. Pascual Jordan ve von Neumann, bir iç çarpımdan gelen normları 1935'te paralelkenar yasasıyla karakterize etti [@jordanvonneumann1935]. Peter Lax ve Arthur Milgram, koersif çift doğrusal formlar üzerine lemmalarını 1954'te parabolik denklemleri çözmek için ispatladı [@laxmilgram1954].

## Buradan nereye

@cor:hilb-dual gereğince bir Hilbert uzayı, Bölüm 3'teki anlamda, eşlenik alma farkıyla kendi dualidir. Bölüm 4 fonksiyonelleri Hahn-Banach teoremiyle genişletir; @prop:hilb-extension bunun Hilbert uzayı durumudur ve bu durumda genişleme tektir. Bölüm 8, sınırlı bir operatörün eşlenik operatörünü @thm:hilb-riesz-frechet yoluyla tanımlar.

Bölüm 9 ve 10 kompakt operatörleri inceler ve kompakt bir öz-eşlenik operatörün, özvektörlerden oluşan bir tam ortonormal sistemi olduğunu ispatlar. @sec:hilb-riesz kısmındaki $\min(x, t) - xt$ çekirdekli $K$ operatörü ilk örnektir ve özvektörleri $\sqrt{2} \sin(n \pi x)$'tir. Kısmi diferansiyel denklemler üzerine sonraki bir cilt, çok değişkenli eliptik denklemler için $H_0^1$ gibi Sobolev uzaylarını ve @thm:hilb-lax-milgram teoremini kullanır.

## Başka kitaplar

[@folland1999, Bölüm 5] izdüşüm teoremini, Riesz temsilini ve Parseval özdeşliğini ispatlar. [@brezis2011, Bölüm 5] kapalı dışbükey kümeler için izdüşüm teoremini, Stampacchia ve Lax-Milgram teoremlerini ve bir Hilbert tabanının varlığını ispatlar. [@evans2010, Kısım 6.2] ikinci mertebeden eliptik denklemlerin zayıf çözümlerini bulmak için Lax-Milgram teoremini kullanır.

Mathlib'de [@mathlib2026] `parallelogram_law_with_norm`, @def:hilb-parallelogram-law tanımındaki yasadır; `Submodule.orthogonalProjectionOnto` ortogonal izdüşümdür ve `Submodule.orthogonal_orthogonal_eq_closure`, @prop:hilb-perp-perp önermesidir. $y \mapsto \langle y, \cdot \rangle$ dönüşümü `InnerProductSpace.toDual`'dir. Bir tam ortonormal sistem `HilbertBasis`'tir; Parseval için `HilbertBasis.tsum_inner_mul_inner`, @prop:hilb-zorn için `exists_hilbertBasis` vardır. Trigonometrik sistem `fourierBasis`'tir ve `hasSum_zeta_two`, @prop:hilb-basel önermesidir. Koersif bir form `IsCoercive`'dir ve `IsCoercive.continuousLinearEquivOfBilin`, @thm:hilb-lax-milgram teoremini verir.
