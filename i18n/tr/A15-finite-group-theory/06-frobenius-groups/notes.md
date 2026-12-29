---
title: "Notlar"
source: content/A15-finite-group-theory/06-frobenius-groups/notes.md
source_hash: "6d577e35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Burnside, iki noktayı yalnızca 1'in sabit bıraktığı geçişli grupları 1897 tarihli kitabında inceledi [@burnside1897, Kısım 105]. Tümleyenin mertebesi çift sayı ise çekirdeğin bir alt grup olduğunu karakterler olmadan ispatladı. Frobenius genel teoremi 1901'de ispatladı [@frobenius1901]. Kısım 6.3'teki genelleştirme, 1958'de sonlu grupların normal alt grupları üzerine yayın yapan Wielandt'ın da adını taşır [@wielandt1958].

Burnside'ın kitabının ikinci baskısı, bir tümleyenin Sylow alt gruplarının devirli olduğunu ya da mertebesi 2 olan bir tek elemanı bulunduğunu gösterir [@burnside1911, Kısım 248]. Sonra, mertebesi tek sayı olan bir tümleyenin devirli olduğu sonucuna varır. @ex:frbg-order-63 örneğindeki mertebesi 63 olan grubun gösterdiği gibi bu yanlıştır. Zassenhaus tümleyenleri ve sonlu yakın cisimleri 1935'te betimledi [@zassenhaus1935]. Allcock, bu makalede bir hata bulunduğunu ve ilk doğru ispatın Passman'a ait olduğunu bildirir [@allcock2018].

Neumann 1956'da, mertebesi 3 olan sabit noktasız bir otomorfizması bulunan sonlu bir grubun nilpotentlik sınıfının en çok 2 olduğunu ispatladı [@neumann1956]. Bu, @exr:frbg-order-three alıştırmasıdır. Thompson teoremi 1959'da geldi [@thompson1959a]. Suzuki'nin makalesi 1957'den [@suzuki1957], tek mertebeli gruplar teoremi 1963'tendir [@feitthompson1963].

Frobenius teoreminin karakter kullanmayan bir ispatı var mıdır? Böyle bir ispat verdiğini öne süren iki yeni metin biliyoruz. He ve Xu'nun bir ön baskısı 20 Kasım 2020'de, bir lemmanın ispatının yanlış olduğu notuyla geri çekildi [@hexu2020]. Zhang'ın 23 Aralık 2026 tarihli bir ön baskısı, Frobenius-Wielandt teoreminin bir ispatını verdiğini öne sürer [@zhang2026]. 28 Aralık 2026'da hakem incelemesinden geçmemişti ve biz onu doğrulamadık.

## Buradan nereye

Bölüm 7, sonlu bir grubun en büyük nilpotent normal alt grubunu inceler. Bir Frobenius grubu için bu, çekirdektir (@exr:frbg-fitting). Bölüm 11, tek mertebeli gruplar teoreminin sonlu basit grupların sınıflandırılmasını nasıl başlattığını açıklar.

## Başka kitaplar

Frobenius tümleyenlerini ve Thompson teoremini [@isaacs2008, Bölüm 6 ve 7] ele alır. İstisnai karakterler [@isaacs1976, Bölüm 7] içindedir. [@huppert1967, Bölüm V] içinde Frobenius grupları üzerine uzun bir kısım vardır. [@dixon1996, Bölüm 3 ve 7] onları permütasyon gruplarıyla ve yakın cisimlerle ilişkilendirir.

Mathlib'de Kısım 6.5'in birebir örten dönüşüm ve mertebesi 2 olan otomorfizmalar üzerine parçaları `MonoidHom.FixedPointFree` olarak vardır [@mathlib2026]. Frobenius grupları ve yakın cisimler orada yoktur.
