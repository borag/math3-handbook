---
title: Notlar
source: content/G2-classical-geometry/04-wallpaper-groups/notes.md
source_hash: "b3374c91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Evgraf Fedorov, 1891'de on yedi düzlem grubunun ilk eksiksiz listesini verdi [@fedorov1891]. Aynı yıllarda o ve Arthur Schoenflies, uzaydaki kristallerin 230 grubunu buldular. Düzlem listesi 1924'te George Pólya ve Paul Niggli tarafından yeniden bulundu. Pólya'nın makalesinde her grup için bir desen çizilmişti [@polya1924] ve makalenin levhalarını sonradan sanatçı M. C. Escher inceledi [@schattschneider1987]. Bir düzlem kafesinin tabanının indirgenmesi, Lagrange ve Gauss'un ikili kuadratik formları indirgemesine dayanır [@gauss1801]. Doris Schattschneider uluslararası adları açıkladı ve grupları tanımak için bir şema verdi [@schattschneider1978]. John Conway orbifold imzasını ortaya koydu ve [@conway2008] kitabı bu imzayı, düzlemin, kürenin ve hiperbolik düzlemin gruplarını tek bir kuralla saymak için kullanır.

## Buradan nereye

Bölüm 5 bütün afin dönüşümleri inceler; duvar kâğıdı gruplarını karşılaştırmak için bunları kullanmıştık. Bölüm 7 küreyi inceler. Orada $O(3)$'ün sonlu grupları nokta gruplarının rolünü oynar. Bölüm 11 hiperbolik düzlemi kurar. Orada ayrık gruplar, $1/p + 1/q + 1/r < 1$ koşulunda $\pi/p$, $\pi/q$ ve $\pi/r$ açılı üçgenlerle döşemelere sahiptir. Bu grupların orbifold imzalarının bedeli $2$'den büyüktür. Uzayda, bir kafes ve bir nokta grubundan oluşan aynı yöntem 230 kristalografik grubu verir. Bieberbach'ın bir teoremi, her boyutta bunların afin denklik farkıyla yalnızca sonlu sayıda olduğunu söyler.

## Başka kitaplar

[@armstrong1988], kristalografik kısıtlamayı ispatlar ve duvar kâğıdı gruplarını grup teorisiyle sınıflandırır. Bu yaklaşım @sec:wpg-seventeen kısmındakine yakındır. [@conway2008], orbifold imzalarını geliştirir ve @thm:wpg-cost teoremini birçok resimle ispatlar. [@schattschneider1978], desenleri tanımak için kısa bir kılavuzdur. Mathlib'de [@mathlib2026] gerçek bir vektör uzayındaki ayrık bir kafes `IsZLattice` ile, bir grup etkisinin temel bölgesi ise `MeasureTheory.IsFundamentalDomain` ile gösterilir.
