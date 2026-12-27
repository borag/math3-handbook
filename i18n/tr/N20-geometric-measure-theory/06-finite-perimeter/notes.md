---
title: Notlar
source: content/N20-geometric-measure-theory/06-finite-perimeter/notes.md
source_hash: "7afac319"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1952'de Caccioppoli, verilen bir boyuttaki yönlendirilmiş kümeler için ölçü ve integral üzerine iki not yazdı [@caccioppoli1952]. De Giorgi, ölçülebilir bir kümenin çevresini tanımladı ve bunun teorisini, yapı teoremiyle birlikte, 1954 [@degiorgi1954] ve 1955 tarihli makalelerde geliştirdi. Yerel sonlu çevreli bir kümeye *Caccioppoli kümesi* de denir.

Federer, Lipschitz dönüşümleri için koalan formülünü 1959'da ispatladı [@federer1959]. Fleming ve Rishel, formülü sınırlı değişimli fonksiyonlar için 1960'ta ispatladı [@flemingrishel1960]. @sec:fper-gauss-green kısmındaki esas sınır üzerine teorem Federer'e aittir ve onun kitabında eksiksiz bir anlatım vardır [@federer1969].

1992'de Rudin, Osher ve Fatemi, görüntülerden gürültüyü gidermek için toplam değişimi kullandı [@rudinosherfatemi1992]. Bir kenar boyunca sıçrayan bir fonksiyonun değişimi sonludur, bu yüzden yöntem kenarları koruyabilir. @exr:fper-rof en basit durumdur. Boykov ve Kolmogorov, 2003'te en küçük alanlı eğriler ve yüzeyler için çok komşulu minimum kesimleri kullandı [@boykovkolmogorov2003].

## Buradan nereye

Bölüm 7, @eq:fper-isoperimetric eşitsizliğindeki en iyi sabiti bulur ve bu, yuvarın sabitidir. Kısım 8.5'te sonlu çevreli bir küme $n$ boyutlu bir akım olur ve $D1_E$ onun sınırı olur. Daha sonraki bölümler, en küçük çevreli bir kümenin ne kadar pürüzsüz olduğunu sorar.

N33, sonlu çevreli kümeleri serbest sınırlar için kullanır. @alg:fper-min-cut içindeki maksimum akışlar D12'nin bir konusudur ve C6 görüntüleri ele alır.

## Başka kitaplar

[@maggi2012], birçok varyasyonel problem içeren, sonlu çevreli kümeler üzerine bir derstir. [@ambrosiofuscopallara2000], vektör değerli olanlar da içinde olmak üzere, sınırlı değişimli bütün fonksiyonları ele alır. [@evansgariepy2015], alan ve koalan formüllerinin yanında kısa bir anlatım içerir. [@giusti1984], tanımdan minimal yüzeylerin düzenliliğine kadar gider.

Mathlib kütüphanesinde [@mathlib2026] doğru üzerindeki bir fonksiyonun değişimi `eVariationOn` adıyla, ayrıca vektör ölçüleri ve kutular üzerinde diverjans teoremi vardır. Orada sonlu çevreli kümeleri ya da bir indirgenmiş sınırı bulamadık.
