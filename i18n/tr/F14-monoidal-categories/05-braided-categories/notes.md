---
title: Notlar
source: content/F14-monoidal-categories/05-braided-categories/notes.md
source_hash: "88f74b38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1897'de Moore, $S_n$'nin $n - 1$ üreteçli bir sunumunu verdi [@moore1897]. Artin 1925'te ip örgülerini iki paralel doğru arasındaki ipliklerle tanımladı ve $B_n$'nin üreteçlerini ve bağıntılarını buldu [@artin1925]. İlk ispatları sezgiseldi ve 1947'de onlara geri döndü [@artin1947]. Yang 1967'de bir doğru üzerindeki parçacıklar için @eq:brcr-yang-baxter eşitliğinin parametreli bir biçimiyle karşılaştı [@yang1967]; Baxter ise 1972'de bir kafes üzerindeki bir model için onunla karşılaştı [@baxter1972]. Simetrik monoidal kategoriler örgülü olanlardan daha eskidir. Mac Lane onlar için tutarlılığı 1963'te ele aldı [@maclane1963natural]. Joyal ve Street örgülü kategorileri tanıttı ve onları örgü gruplarıyla ilişkilendirdi [@joyalstreet1993]. Merkez Drinfeld'e aittir; Drinfeld onu yayımlamadı. Merkez, Joyal ve Street'in 1991 tarihli bir makalesinde yer alır [@joyalstreet1991c].

## Buradan nereye

Kısım 6.7, düzlemsel eşlemelerden örgü grubunun temsillerini kurar. Kısım 9.7'de bir Hopf cebirinin modülleri üzerindeki bir örgü tek bir elemandan, bir R-matrisinden gelir.

## Mathlib

Mathlib'de [@mathlib2026] `BraidedCategory`, `SymmetricCategory` ve `Functor.Braided` sınıfları vardır ve @thm:brcr-yang-baxter teoremi `BraidedCategory.yang_baxter` adını taşır. Ayrıca `HalfBraiding`, `Center`, `CommMon` ve `MarkovCategory` vardır. Orada ne örgü grubunu, ne onun kategorisini, ne de Fox teoremini bulduk.

## Başka kitaplar

[@kasselturaev2008, Bölüm 1] uzaydaki ip örgülerini ele alır. [@etingof2015] içinde Kısım 7.13 merkezi tanımlar, Bölüm 8 ise örgülü kategorileri ele alır. Fritz [@fritz2020], Markov kategorileri içinde olasılık teorisinin bir bölümünü kurar.
