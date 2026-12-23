---
title: "Notlar"
source: content/G13-schemes/10-smooth-morphisms/notes.md
source_hash: "47c5635f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kähler bir cebirin diferansiyeller modülünü 1953 tarihli uzun bir makalede tanımladı [@kahler1953]. Illusie'ye göre bu modül, Grothendieck onu yaygın olarak kullanana kadar pek ilgi çekmedi [@illusie2025].

Zariski'nin 1947 makalesi, soyut bir cebirsel varyetenin basit noktası kavramı üzerinedir [@zariski1947]. SGA 1 semineri bir cisim üzerindeki Jacobi ölçütü için onun adını anar ve ölçütü herhangi bir taban üzerinde ifade eder (Exposé II, Açıklama 4.14) [@grothendieck1971]. Bu seminer 1960 ve 1961'de yapıldı. Bir étale morfizmayı düz ve dallanmamış olarak tanımlar. Pürüzsüz morfizma tanımı @thm:smo-etale-local teoreminin 2. maddesidir ve Exposé III'ünün Teorem 3.1'i kaldırma ölçütüdür. Seminerin ilk notlarında pürüzsüz morfizmalara “basit” deniyordu. Bu sözden, örneğin basit gruplarla, karışıklığa yol açtığı için vazgeçildi.

Éléments kaldırma özelliğini tanım olarak alır (17.3.1) [@grothendieck1967]. Oradaki Sonuç 17.5.2, düz morfizmalarla ve geometrik olarak düzenli liflerle olan biçimi verir. @exr:smo-minkowski alıştırmasındaki sayı teorisi teoremi Minkowski'nindir [@minkowski1891].

## Buradan nereye

Bölüm 11 pürüzsüz morfizmaların düz olduğunu ispatlar. @sec:smo-etale kısmının étale morfizmaları étale kohomolojinin (G19) açık kümeleridir. $\Omega_{X/S}$'nin kuvvetleri ve bunlar arasındaki $d$ dönüşümleri bir şemanın de Rham kohomolojisini verir. Kanonik demetin kohomolojisi Serre dualitesinin konusudur.

Mathlib'de [@mathlib2026] $\Omega_{B/A}$ modülü `KaehlerDifferential`'dır; `KaehlerDifferential.exact_mapBaseChange_map` ve `KaehlerDifferential.exact_kerCotangentToTensor_mapBaseChange`, @thm:smo-sequences teoreminin dizileridir. `Algebra.IsStandardSmooth` standart biçimdir. Şemaların morfizmaları `AlgebraicGeometry.Smooth`, `AlgebraicGeometry.SmoothOfRelativeDimension` ve `AlgebraicGeometry.Etale`'dir. Şemaların bir morfizmasının $\Omega_{X/S}$ demetini, Euler dizisini ve adjunksiyon formülünü orada bulamadık.

## Başka kitaplar

Hartshorne diferansiyelleri Bölüm II, Kısım 8'de, pürüzsüz morfizmaları ise pürüzsüzün düzü içerdiği Bölüm III, Kısım 10'da ele alır [@hartshorne1977]. Görtz ve Wedhorn pürüzsüz morfizmaları, bizim gibi, Jacobi matrisiyle, Bölüm 6'da tanımlar [@gortzwedhorn2010]. Matsumura'nın Bölüm 9'u türetmeler üzerinedir [@matsumura1986]. Vakil'de diferansiyeller üzerine birçok örneği olan bir bölüm vardır [@vakil2025]. En genel ifadeler Stacks Project'tedir [@stacksproject2026].
