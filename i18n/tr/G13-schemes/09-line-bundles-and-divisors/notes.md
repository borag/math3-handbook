---
title: "Notlar"
source: content/G13-schemes/09-line-bundles-and-divisors/notes.md
source_hash: "3c06cd2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dedekind ve Weber, bir değişkenli cebirsel fonksiyonların teorisini, cebirsel sayıların teorisiyle aynı yolla, ideallerle kurdu [@dedekindweber1882]. Onların bölenleri bu bölümün ilk bölenleridir: bir eğrinin noktalarının çarpımları. Weil, cebirsel geometrinin temellerini herhangi bir cisim üzerinde, soyut varyetelerle ve bir kesişim teorisiyle yazdı [@weil1946]. Serre varyeteler için $\mathcal{O}(n)$ demetlerini tanıttı ve bir koherent demetin büyük bir burgudan sonra yeterince kesiti olduğunu ispatladı [@serre1955]. Bu teorem @def:lbd-ample tanımının modelidir. Auslander ve Buchsbaum, her düzenli yerel halkada çarpanlamanın tek türlü olduğunu ispatladı [@auslanderbuchsbaum1959]. Demek ki düzenli bir şema üzerinde her Weil böleni bir Cartier bölenidir.

Grothendieck genel biçimleri Éléments'ın ikinci parçasında verdi [@grothendieck1961a]. Önerme 4.2.3, bir projektif lif demetine giden dönüşümleri tersinir bölüm demetleriyle betimler ve @thm:lbd-maps serbest bir modülün durumudur. Tanım 4.4.2 ve 4.5.3 çok bol ve bol demetleri tanıtır ve @thm:lbd-ample, Önerme 4.5.10'un içindedir. Claborn, her değişmeli grubun bir Dedekind bölgesinin sınıf grubu olduğunu ispatladı [@claborn1966]. Kleiman, tamlık şeması olmayan şemalar üzerindeki $\mathcal{K}$ demetinin yaygın bir betimlemesini düzeltti [@kleiman1979].

## Buradan nereye

Bölüm 10, pürüzsüz bir şemanın kanonik demetini tanımlar ve bunun bir eğri üzerindeki böleni G7'nin (Bölüm 9) kanonik bölenidir. Bölüm 12, bir ailenin lifleri üzerindeki doğru demetlerinin derecesini kullanır. A10'da demetlerin kohomolojisi vardır. Orada $\operatorname{Pic}(X)$ bir kohomoloji grubu olur, @eq:lbd-cocycle onun koçevrim koşuludur ve Serre ölçütü, bolluğu kohomolojinin sıfır olmasıyla belirler.

Mathlib'de [@mathlib2026] `CommRing.Pic` bir halkanın Picard grubudur ve `ClassGroup.equivPic`, bir tamlık bölgesi için @prop:lbd-dedekind önermesidir. Koboyutu bir olan bir nokta boyunca mertebe `AlgebraicGeometry.Scheme.ord`'dur. Weil bölenleri, cebirsel çevrimlerin bir parçası olan `AlgebraicGeometry.AlgebraicCycle.weilDivisors`'tur. @thm:lbd-intersection, @thm:lbd-maps ve @thm:lbd-ample teoremlerini ve koninin sınıf grubunu orada bulamadık.

## Başka kitaplar

Hartshorne'da bölenler Bölüm II, Kısım 6'da, bol demetler Kısım 7'dedir [@hartshorne1977]. Onun Weil bölenleri, koboyut birde düzenli olan, Noether ve ayrılmış bir tamlık şeması üzerinde yaşar. Bu şema normal olmak zorunda değildir. Görtz ve Wedhorn bölenleri Bölüm 11'de, bol demetleri Bölüm 13'te ele alır [@gortzwedhorn2010]. Vakil'de sınıf gruplarının ve projektif uzaya giden dönüşümlerin birçok örneği vardır [@vakil2025]. Eisenbud'da tersinir modüllerin ve bölenlerin cebiri Bölüm 11'dedir [@eisenbud1995]. Stacks Project'te, Noether olmak zorunda olmayan şemalar üzerindeki bol demetler vardır [@stacksproject2026].
