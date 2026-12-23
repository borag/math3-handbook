---
title: "Notlar"
source: content/G13-schemes/02-spectrum-of-a-ring/notes.md
source_hash: "aa3042d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind ve Weber 1882'de bir cebirsel eğriyi, sayı teorisindeki gibi, bir fonksiyonlar halkasının idealleriyle ele aldı [@dedekindweber1882]. Onlar için bir nokta, cismin her fonksiyonuna bir değer veren bir kuraldır. Krull 1928'de herhangi bir değişmeli halkadaki asal ideal zincirlerini inceledi [@krull1928b]. Zariski bir fonksiyon cisminin bütün değerlemelerinin kümesine bir topoloji koydu ve 1944'te bu uzayın kuazi kompakt olduğunu ispatladı [@zariski1944].

Grothendieck nokta olarak herhangi bir değişmeli halkanın bütün asal ideallerini aldı ve yapı demetini ekledi [@grothendieck1960]. Mumford'un ders notları, $\operatorname{Spec}\mathbb{Z}[x]$'in, $\operatorname{Spec}\mathbb{Z}$ doğrusu üzerinde bir düzlem olarak resmini içerir [@mumford1999]. Hochster 1969'da hangi topolojik uzayların halkaların spektrumu olduğunu buldu [@hochster1969]. Sonlu durum @exr:aff-finite-space alıştırmasıdır.

## Buradan nereye

Bölüm 3 afin şemaları şemalara yapıştırır. Bölüm 4, @prop:aff-fibre önermesinin lifini bir lif çarpımı yapar ve kapalı alt şemaları genel olarak tanımlar. Bölüm 8, @thm:aff-exact teoremini her modül için bir demete dönüştürür, Bölüm 10 ise $\operatorname{Spec} k[\varepsilon]$'un taşıdığı teğet vektörlerini inceler. G14, delinmiş düzlemin neden afin olmadığını kohomolojiyle açıklar. Varyetelerle karşılaştırma G7'de başlar (@sec:vspc-link-g13).

Mathlib'de [@mathlib2026] bir şema olarak spektrum `AlgebraicGeometry.Spec`, $D(f)$ ise `PrimeSpectrum.basicOpen` olarak geçer. @thm:aff-adjunction teoreminin eşlenikliği `AlgebraicGeometry.ΓSpec.locallyRingedSpaceAdjunction`, @cor:aff-duality içindeki dualite `AlgebraicGeometry.AffineScheme.equivCommRingCat` adını taşır. Bir afin şemanın $u_X$ izomorfizması `AlgebraicGeometry.Scheme.isoSpec` ile verilir.

## Başka kitaplar

Hartshorne'da bu konular Bölüm II, Kısım 2'dedir [@hartshorne1977]. Eisenbud ve Harris nilpotentleri, kesişimleri ve $\mathbb{Z}$ üzerindeki şemaları, birçok resimle, I. ve II. bölümlerinde açıklar [@eisenbudharris2000]. Mumford'un II. bölümü kısadır ve geometriye yakındır. Vakil noktaları ve demeti, birçok alıştırmayla, 3. ve 4. bölümlerinde ele alır [@vakil2025].
