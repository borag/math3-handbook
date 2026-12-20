---
title: Notlar
source: content/G4-manifolds/06-vector-bundles/notes.md
source_hash: "2e564a8a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Vektör demetleri, manifoldlar üzerindeki vektör alanlarının ve çatıların incelenmesinden doğdu. 1935'te Stiefel, tezinde bir manifoldun her noktada doğrusal bağımsız $k$ tane vektör alanını ne zaman taşıdığını sordu ve Whitney aynı yıl küre demetlerinin incelenmesine başladı. Teğet demet, bir altmanifoldun normal demeti ve bir örtünün demeti ilk örneklerdi. 1936'da Whitney, bu cildin kullandığı türevlenebilir manifold tanımını verdi ve her birinin bir Öklid uzayına gömüldüğünü ispatladı [@whitney1936]. 1931 tarihli Hopf dönüşümü [@hopf1931], yani @prop:vbd-ts3-trivial ile verilen çatının arkasındaki $S^3 \to S^2$ çember demeti, çarpım olmayan bir başka erken demetti.

Steenrod'un 1951 tarihli kitabı [@steenrod1951] genel teorisi ortaya koydu. Kitapta koordinat demetleri, @eq:vbd-cocycle koçevrim koşulunu sağlayan koordinat dönüşümleri ve bir demetin dönüşümlerinden kurulması vardır. Kitap ayrıca küreler üzerindeki demetleri karakteristik dönüşümlerle, yani @sec:vbd-clutching içindeki yapıştırma fonksiyonlarıyla sınıflandırır (@exr:vbd-steenrod). Milnor, 1957'de Princeton'da karakteristik sınıflar üzerine bir ders verdi. Stasheff ile birlikte ders notlarını 1974 tarihli kitaba dönüştürdü [@milnorstasheff1974]. Kitabın ilk kısımları $\mathbb{R}P^n$ üzerindeki kanonik doğru demetini ve Whitney toplamını ele alır (@exr:vbd-milnorstasheff). 1958'de Bott ile Milnor ve Kervaire, pozitif boyutlu paralelleştirilebilir kürelerin yalnızca $S^1$, $S^3$ ve $S^7$ olduğunu ispatladı.

## Buradan nereye

Bölüm 7, @sec:vbd-constructions içindeki yapılarla $TM$ ve $T^*M$'den $M$'nin tensör demetlerini kurar ve bir Riemann metriği, $TM$ üzerinde @eq:vbd-bundle-metric ile verilen bir demet metriğidir. Bölüm 8 diferansiyel formları $T^*M$'nin dış kuvvetlerinin kesitleri olarak tanımlar. Bölüm 9, $TM$'nin geçiş fonksiyonlarının hepsinin ne zaman pozitif determinantlı olabileceğini sorar. Bu, yönlendirilebilirliktir ve @thm:vbd-line-bundles-circle içindeki işaret çarpımı onun ilk durumudur. Bölüm 10, çift boyutlu bir küre üzerindeki her alanın derece yoluyla bir sıfırı olduğunu ispatlar. Bölüm 11, $TM$'nin altdemetleri olan dağılımları inceler. Bölüm 12, her Lie grubunun paralelleştirilebilir olduğunu gösterir. G8, vektör demetleri üzerine, kesitlerini türevlemenin bir yolu olan konneksiyonları koyar. G11, bir demetin aşikârdan ne kadar uzak olduğunu ölçen karakteristik sınıfları, @sec:vbd-tautological içindeki Grassmann manifoldlarına giden dönüşümler aracılığıyla inceler.

## Başka kitaplar

[@lee2013, Bölüm 10], vektör demetlerini, yerel ve global çatıları, demet homomorfizmalarını, altdemetleri ve bir koçevrimden kurmayı bu bölümle aynı sırada ele alır. [@lee2013, Bölüm 6] ise tüp komşuluk teoremini ispatlar. [@tu2011, Bölüm 12], vektör demetlerini teğet demet, onun kesitleri ve çatıları üzerinden, daha az önbilgiyle tanıtır. [@milnorstasheff1974, Kısım 2 ve 3], totolojik demetler dâhil örneklerin ve yapıların klasik kısa anlatımıdır. [@steenrod1951, Kısım I ve II], koordinat demetlerinin ve küreler üzerindeki demetlerin klasik anlatımıdır.

Mathlib, topolojik vektör demetlerini `VectorBundle 𝕜 F E` ile ve yerel aşikârlaştırmaları `Bundle.Trivialization` ile tanımlar [@mathlib2026]. `VectorBundleCore` yapısı bir demeti bir koçevrimden kurar: `coordChange`, `coordChange_self` ve `coordChange_comp` alanları geçiş fonksiyonlarıdır ve @eq:vbd-cocycle koşuludur. Teğet demet bu yolla, `tangentBundleCore` ile kurulur. Pürüzsüz demetler `ContMDiffVectorBundle`, pürüzsüz kesitler `ContMDiffSection` ile verilir. Yerel çatılar `IsLocalFrameOn` ile verilir. Çarpım demeti `Bundle.Trivial B F` ile verilir ve örneği `Bundle.Trivial.vectorBundle`'dır (@exr:vbd-lean). Whitney toplamı, `VectorBundle.prod` örneğiyle `E₁ ×ᵇ E₂` lif lif çarpımıdır, geri çekme ise `VectorBundle.pullback` ile `Bundle.Pullback`'tir. Sürekli doğrusal dönüşümlerin demeti `fun x ↦ E₁ x →L[ℝ] E₂ x` ile verilir ve örneği `Bundle.ContinuousLinearMap.vectorBundle`'dır. Demet metrikleri `RiemannianBundle` ile verilir. Mathlib'de henüz normal demet, totolojik demet ve yapıştırma yapısı yoktur.
