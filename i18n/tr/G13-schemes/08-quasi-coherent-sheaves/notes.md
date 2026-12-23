---
title: "Notlar"
source: content/G13-schemes/08-quasi-coherent-sheaves/notes.md
source_hash: "109749d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Koherentlik, çok karmaşık değişkenli fonksiyonlardan gelir. Oka [@oka1950] ve Cartan [@cartan1950], holomorf fonksiyonların ideallerini ve modüllerini ve yerel bağıntılardan her noktanın yakınındaki bağıntılara geçişi incelediler. Cartan, Oka'nın makalesini 1948'de, Cartan'ın 1944 makalesini bilmeden yazdığını söyler. Cartan Oka'nın el yazmasını okumuştu ve onun teoreminin daha yalın bir ispatını, sonra da ikinci bir teorem verir. Onların teoremlerini ispatlamıyoruz. Serre koherent demetleri Zariski topolojisiyle cebirsel varyetelere getirdi [@serre1955]. Bir afin varyete üzerinde bunlar koordinat halkası üzerindeki sonlu üreteçli modüllerdir (No. 49, Teorem 1). No. 55'teki Teorem 1'i @thm:qcoh-serre teoreminin kökenidir ve No. 60'ta dereceli modüller vardır. Grothendieck, üzerinde bir halka demeti olan herhangi bir uzay üzerindeki modül demetlerini bir Abel kategorisi olarak kullandı [@grothendieck1957]. Herhangi bir halkanın spektrumu için @thm:qcoh-affine, Éléments'ın Teorem 1.4.1'idir [@grothendieck1960]. Orada Kısım 9.4'te kuazi koherent demetlerin genişletilmesi vardır. @exr:qcoh-line-bundles-sum içindeki teoremin temel bir ispatı Hazewinkel ve Martin'indir [@hazewinkelmartin1982].

## Buradan nereye

Bölüm 9, rankı $1$ olan yerel serbest demetleri ve bunların verdiği, projektif uzaya giden dönüşümleri inceler. Bölüm 10 diferansiyelleri bir kuazi koherent demet yapar ve Bölüm 11 bir demetin taban üzerinde ne zaman düz olduğunu sorar. A10'da, global kesitlerin ne kaybettiğini ölçen demet kohomolojisi vardır.

Mathlib'de [@mathlib2026] bir modülün demeti `AlgebraicGeometry.tilde`'dir ve `tilde.adjunction` onun global kesitlerle eşlenikliğidir. `SheafOfModules.IsQuasicoherent` sınıfı @def:qcoh-quasi-coherent tanımıdır ve `isQuasicoherent_iff_isIso_fromTildeΓ`, @thm:qcoh-affine teoreminin bir parçasıdır. @thm:qcoh-closed teoreminin idealleri, her afin açık küme için bir ideal olarak, `AlgebraicGeometry.Scheme.IdealSheafData` içindedir. @thm:qcoh-constant-rank ve @thm:qcoh-serre teoremlerini orada bulamadık.

## Başka kitaplar

Hartshorne'da ana sonuçlar Bölüm II, Kısım 5'tedir ve yerel olanların birçoğu alıştırmadır [@hartshorne1977]. Görtz ve Wedhorn kuazi koherent demetleri Bölüm 7'de, bağıl spektrumları Bölüm 11'de ve projektif şemaları Bölüm 13'te ele alır [@gortzwedhorn2010]. Vakil kuazi koherent demetleri afin açık kümeler üzerindeki modüllerle tanımlar ve birçok örnek verir [@vakil2025]. Stacks Project'te halkalı uzaylar için genel ifadeler vardır [@stacksproject2026].
