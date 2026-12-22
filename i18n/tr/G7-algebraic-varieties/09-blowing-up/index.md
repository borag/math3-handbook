---
title: "Patlatma"
source: content/G7-algebraic-varieties/09-blowing-up/index.md
source_hash: "72e3e4d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y^2 = x^3 + x^2$ eğrisi orijinde kendisini keser. İki dal farklı yönlere gittikleri hâlde orada buluşur. Bu kesişmeyi, dallar iki farklı noktadan geçecek biçimde, nasıl ayırabiliriz (@fig:blw-opening)? Başka her yerde eğri aynı kalmalıdır.

::: figure fig:blw-opening {fig=g7-blw-opening width=0.95}
$y^2 = x^3 + x^2$ düğümlü eğrisi ve $y_1 = y/x$, $(0, 0)$ ve $(x, y)$'den geçen doğrunun eğimi olmak üzere, $(x, y_1)$ noktalarının eğrisi. Birinci eğrinin orijininin üzerinde, eğimleri $1$ ve $-1$ olan iki nokta vardır.
:::

Yanıt, her noktayla birlikte bir yön kaydetmektir. Orijinden başka bir nokta, orijinden geçen yalnız bir doğrunun üzerindedir ve orada hiçbir şey değişmez. Orijin bu doğruların hepsinin üzerindedir, dolayısıyla onun yerine hepsinin kümesini, bir projektif doğruyu koyarız. Bu, düzlemin orijinde patlatılmasıdır.

Tek bir adım bazen yetmez, ama katlı bileşeni olmayan her düzlem eğrisinin sonlu sayıda patlatmadan sonra pürüzsüz olduğunu ispatlıyoruz. Yoldaki noktaların katlılıkları iki eğrinin bir noktadaki kesişim sayısını verir. Bunlar ayrıca Bölüm 8'in cins formülünü tekil noktaları olan eğriler için düzeltir.

Bölüm 3'ün Cremona dönüşümü üç patlatmadan sonra bir morfizma olur. $r$ noktada patlatılmış bir düzlem üzerinde bir eğrinin bir sınıfı, yani $r + 1$ tam sayıdan oluşan bir satırı vardır ve böyle iki satır ortak noktaların sayısını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir noktanın patlatılmasını haritalarla yazmak ve bir eğrinin öz dönüşüğünü her haritada bulmak;
- bir varyetenin bir noktadaki teğet konisini hesaplamak ve onu istisnai eğri üzerinde görmek;
- bir düzlem eğrisinin tekil noktalarını adım adım çözmek ve sürecin neden durduğunu söylemek;
- bir kesişim sayısını ve tekil bir eğrinin cinsini, sonsuz yakın noktalardaki katlılıklardan bulmak;
- Cremona dönüşümünü ve bir kuadriğin izdüşümünü patlatmalarla betimlemek;
- patlatılmış bir düzlem üzerindeki bir eğrinin sınıfını ve öz kesişim sayısını hesaplamak.

## Ön koşullar

Bu kitaptan çarpımlar, rasyonel dönüşümler ve tam varyeteler (Bölüm 3), boyut (Bölüm 4), yerel parametreler (Bölüm 5) ve tekil noktaların katlılığı ve $A_n$ tipleri (Bölüm 6) gerekir. Kısım 9.5 kesişim sayısını, Kısım 9.8 Bézout teoremini (Bölüm 7) kullanır. Kısım 9.6 bir eğrinin cinsini ve diferansiyellerini (Bölüm 8) kullanır.

A7'den bir tamlık bölgesinin [[integral-closure|tam kapanışı]] ve onun sonluluğu (Bölüm 5), [[artinian-ring|Artin halkaları]] (Bölüm 3) ve [[discrete-valuation-ring|ayrık değerleme halkaları]] (Bölüm 10) gerekir.
