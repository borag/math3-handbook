---
title: "Notlar"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/notes.md
source_hash: "2edd8111"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre “Čech yöntemini” cebirsel varyeteler için 1955'te, bütün açık örtüler üzerinden bir limitle kullandı [@serre1955]. @thm:cech-affine teoremini afin varyeteler üzerindeki koherent demetler için (No. 46'daki Teorem 3) ve sonlu bir afin örtünün yettiğini (No. 47'deki Teorem 4) ispatladı. Kozincirleri ve dizilerin dönüşümlerinden gelen homotopiler, makalesinin I. bölümünün 3. kısmındadır.

Grothendieck ve Dieudonné teoremi bütün afin şemalar ve kuazi koherent demetler için ispatladı [@grothendieck1961, 1.3.1]. Onlar da Čech kompleksini kullanır. Düz taban değişimi aynı ciltte, sonlu tipte ayrılmış morfizmalar için, 1.4.15'tir. Künneth formülü, ikinci kısımdaki Teorem 6.7.8'in özel bir durumudur [@grothendieck1963].

@thm:cech-serre-criterion teoremine “critère de Serre” (Serre ölçütü) derler ve @exr:cech-chevalley alıştırmasındaki teoremi ondan çıkarırlar [@grothendieck1961a, 5.2.1 ve 6.7.1]. Chevalley bu teoremi cebirsel şemalar için başka yöntemlerle ispatlamıştı. Alıştırmanın üç adımı onların ispatını izler.

## Buradan nereye

Bölüm 3, $\mathbb{P}^n$'nin $n + 1$ standart kümesini alır ve @ex:cech-three-pieces örneğindeki sayımla bütün $H^i(\mathbb{P}^n_A, \mathcal{O}(d))$ gruplarını bulur. @ex:cech-pairing örneğindeki eşleme, Bölüm 5'te Serre dualitesine dönüşür. Bölüm 8, taban değişimi düz olmadığında kohomolojinin bir ailede nasıl değiştiğini inceler.

Mathlib'de [@mathlib2026] bir nesneler ailesinin Čech kompleksi `CategoryTheory.cechComplexFunctor`, @lem:cech-induction lemmasının ilkesi `AlgebraicGeometry.compact_open_induction_on` olarak vardır. Afin morfizmalar `AlgebraicGeometry.IsAffineHom`'dur. Kasım 2026 sürümünde @thm:cech-affine ve @thm:cech-serre-criterion teoremlerini ya da kuazi koherent demetlerin yüksek direkt görüntülerini bulamadık.

## Başka kitaplar

Hartshorne sıfırlanma teoremini Noether halkaları için injektif modüllerle Kısım III.3'te ispatlar; Čech kompleksi Kısım III.4'tedir [@hartshorne1977]. Stacks project'te kuazi koherent demetlerin Čech kohomolojisi Kısım 30.2'de, Serre ölçütü Kısım 30.3'te ve düz taban değişimi Lemma 30.5.2 olarak vardır [@stacksproject2026]. Vakil, Čech kompleksinden başlar ve kohomolojinin özelliklerini ondan ispatlar [@vakil2025].
