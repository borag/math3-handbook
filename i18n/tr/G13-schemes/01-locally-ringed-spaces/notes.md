---
title: "Notlar"
source: content/G13-schemes/01-locally-ringed-spaces/notes.md
source_hash: "971b686d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leray demetleri 1946'da, sürekli bir dönüşümün homolojisi üzerine kısa notlarda tanıttı [@leray1946]. Onun demetleri bir uzayın her kapalı kümesine bir modül veriyordu. Cartan 1951 tarihli bir konuşmasında bir demeti saplarıyla tanımlar: tabana, yerel olarak bir homeomorfizma olan bir izdüşümü olan bir uzay. Tanımın bu biçimini Lazard'a atfeder [@cartan1951].

Serre demetleri 1955'te cebirsel geometriye getirdi [@serre1955]. Onun makalesinde bir cebirsel varyete, değerleri cebirsel kapalı bir cisimde olan fonksiyonların bir demetini taşıyan ve afin parçalardan yapıştırılmış bir uzaydır. Grothendieck uzayı ve demeti korudu, kesitlerin değerleri tek bir cisimde olan fonksiyonlar olması koşulundan ise vazgeçti [@grothendieck1960]. Kitabının hazırlık bölümü bir taban üzerindeki demetleri, demetlerin yapıştırılmasını ve halkalı uzayları içerir.

Gelfand ve Kolmogorov 1939'da, kompakt bir Hausdorff uzayının sürekli fonksiyonlarının halkasıyla belirlendiğini ispatladı [@gelfandkolmogorov1939]. Bunu, noktaların maksimal idealler olarak geri geldiği @exr:lrs-gelfand alıştırmasında ispatlarsınız.

## Buradan nereye

Bölüm 2, @thm:lrs-basis ile bir halkanın spektrumu üzerinde bir halka demeti tanımlar ve orada $X_f$, $D(f)$ temel açık kümesidir. Bölüm 3 şemaları tanımlar ve onları @thm:lrs-glue-spaces ile yapıştırır. @ex:lrs-twisted örneğinin demeti işaretlerle yapıştırıldığı gibi, Bölüm 9'un doğru demetleri tersinir elemanlarla yapıştırılır. Bölüm 12 bir şemayı ona giden morfizmalarla betimler ve @prop:lrs-glue-morphisms önermesinden başlar.

Bir direkt görüntü sağdaki tamlığı yitirebilir (@ex:lrs-not-exact). A10 cildi bu yitimi bir demetin kohomoloji gruplarıyla ölçer ve orada @exr:lrs-flasque alıştırmasının gevşek demetlerinin yüksek kohomolojisi yoktur.

Mathlib'de [@mathlib2026] bir uzay üzerindeki bir demet `TopCat.Sheaf`, sapları `TopCat.Presheaf.stalk` olarak geçer. Bu bölümün uzayları `AlgebraicGeometry.RingedSpace` ve `AlgebraicGeometry.LocallyRingedSpace`, $X_f$ açık kümesi ise `AlgebraicGeometry.RingedSpace.basicOpen` adını taşır. Bir halka homomorfizması üzerindeki koşul `IsLocalHom` ile verilir.

## Başka kitaplar

Hartshorne demetleri Bölüm II, Kısım 1'de, yerel halkalı uzayları ise onun Kısım 2'sinin başında ele alır [@hartshorne1977]. Vakil demetlere, birçok küçük alıştırmayla, 2. bölümünü ayırır [@vakil2025]. Görtz ve Wedhorn demetleri ve yerel halkalı uzayları, bir halkanın spektrumuyla birlikte, 2. bölümlerinde ele alır [@gortzwedhorn2010]. Stacks Project'in “Sheaves on Spaces” bölümünde, sonlu kesişimler altında kapalı olmayan bir taban için de, tam ispatlar vardır (etiket 009H) [@stacksproject2026].
