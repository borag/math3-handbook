---
title: Notlar
source: content/N20-geometric-measure-theory/02-lipschitz-functions/notes.md
source_hash: "fca77212"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rademacher, teoremini 1919'da, çok değişkenli fonksiyonlar ve çift katlı integrallerin dönüşümü üzerine bir makalede ispatladı [@rademacher1919]. Stepanoff'un tam diferansiyeller üzerine 1923 tarihli makalesinde, her seferinde bir noktayı ele alan biçim yer alır [@stepanoff1923]. @sec:lipf-stepanov kısmındaki kısa ispat Malý'den alınmıştır [@maly1999].

1934 yılında genişleme üzerine üç makale vardır. McShane bir fonksiyonun tanım kümesini genişletir [@mcshane1934], Whitney ise türevlenebilir fonksiyonları kapalı kümelerden genişletir [@whitney1934]. Kirszbraun, Öklid uzayları arasındaki büzen dönüşümleri ve Lipschitz dönüşümlerini ele alır [@kirszbraun1934]. Valentine 1945'te bu soruya geri döndü [@valentine1945].

Sıfır ölçülü kümeler üzerine soru daha yenidir. Preiss 1990'da Lipschitz fonksiyonlarının türevlenebilir olduğu noktaları inceledi [@preiss1990]. Preiss ve Speight, daha küçük boyutlu uzaylara giden dönüşümler durumunu sonuca bağladı [@preisspeight2015]. De Philippis ve Rindler, Rademacher teoreminin karşıtını, doğrusal bir diferansiyel denklemi sağlayan ölçüler üzerine bir teoremden elde etti [@dephilippisrindler2016].

## Buradan nereye

Kısım 3.3, alan formülünü ispatlamak için bir Lipschitz dönüşümünü @sec:lipf-linearization kısmındaki parçalara ayırır. Kısım 4.2, doğrultulabilir kümeleri $C^1$ sınıfından yüzeylerle örtmek için @sec:lipf-lusin kısmını kullanır.

## Başka kitaplar

[@federer1969] bu teoremleri ve bunlardan alanlar için çıkan sonuçları içerir. [@evansgariepy2015] Rademacher ve Whitney teoremlerini ve $C^1$ dönüşümlerle yaklaşımı içerir. [@mattila1995] Lipschitz dönüşümlerini herhangi bir boyuttaki kümelerin geometrisinde kullanır. [@stein1970, Bölüm VI] kapalı kümelerden ve bölgelerden genişlemeyi ele alır.

Mathlib kütüphanesi [@mathlib2026], Rademacher teoremini `LipschitzWith.ae_differentiableAt` adıyla, gerçek fonksiyonların genişlemesini de `LipschitzOnWith.extend_real` adıyla içerir.
