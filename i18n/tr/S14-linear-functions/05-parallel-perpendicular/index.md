---
title: "Paralel ve dik doğrular"
source: content/S14-linear-functions/05-parallel-perpendicular/index.md
source_hash: "ab59b6f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir şehir plancısı, kentin yeni bir mahallesini bir ızgara üzerinde çiziyor. @fig:ppl-opening içinde bu mahallenin üç sokağı görülüyor. İki uzun sokak yan yana uzanıyor ve hiçbir zaman kesişmemeli. Kısa bir sokak bu ikisini de dik açıyla kesiyor, böylece blokların köşeleri dik oluyor. Plancı her sokağın denklemini yazıyor: uzun sokaklar için $y = \tfrac{1}{2}x + 1$ ve $y = \tfrac{1}{2}x - 4$, kısa sokak için $y = -2x + 6$. Planın doğru olduğunu denklemlerden görebilir mi?

::: figure fig:ppl-opening {fig=s14-ppl-opening width=0.6}
Bir ızgara üzerinde üç sokak. $y = \tfrac{1}{2}x + 1$ ve $y = \tfrac{1}{2}x - 4$ uzun sokakları hiç kesişmez. $y = -2x + 6$ kısa sokağı her ikisini de $(2, 2)$ ve $(4, -2)$ noktalarında dik açıyla keser.
:::

Görebilir. İki uzun sokağın eğimi aynıdır, $\tfrac{1}{2}$. Bu bölüm, eğimleri aynı olan iki farklı doğrunun hiçbir zaman kesişmediğini ispatlar. Kısa sokağın eğimi $-2$'dir. $\tfrac{1}{2}$ ile $-2$'nin çarpımı $-1$'dir ve bu bölüm, eğimlerinin çarpımı $-1$ olan iki doğrunun dik açıyla kesiştiğini ispatlar. Demek ki eğimler, doğruların ne zaman paralel ve ne zaman dik olduğunu söyler. Bu iki olguyla paralel ve dik doğruların denklemlerini yazabilir, ızgara üzerindeki dikdörtgen ve dik üçgen gibi şekilleri sayılarla kontrol edebiliriz.

::: note {for=teachers}
Bölüm, düşey olmayan iki farklı doğrunun, ancak ve ancak eğimleri aynı olduğunda paralel olduğunu ispatlar. İspat $m_1 x + b_1 = m_2 x + b_2$ denklemini çözer. Sonra S12'deki gibi bir eğim üçgenini bir nokta etrafında dik açı kadar döndürür ve dönen doğrunun eğiminin $-\tfrac{1}{m}$ olduğunu gösterir. Bu, düşey olmayan iki doğrunun ancak ve ancak eğimlerinin çarpımı $-1$ olduğunda dik olduğu teoremini verir. Son iki kısım, verilen bir doğruya bir noktadan geçen paralel ya da dik doğruyu, bir doğru parçasının orta dikmesini yazar ve ızgara üzerindeki şekilleri sınar. Sık yapılan hatalar, işareti korunmuş bir dik eğim (2 ve $\tfrac{1}{2}$ gibi) ya da işareti değiştirilmiş ama ters çevrilmemiş bir dik eğimdir (2 ve $-2$ gibi). Öğrenciler ayrıca eğimlerinin çarpımı alınamayan düşey ve yatay doğruları unutur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki doğrunun paralel olup olmadığına denklemlerinden karar vermek ve nedenini açıklamak;
- bir sayının çarpmaya göre tersinin ters işaretlisini bulmak;
- iki doğrunun dik olup olmadığına eğimlerinden karar vermek ve eğimlerin çarpımının neden $-1$ olduğunu açıklamak;
- verilen bir doğruya bir noktadan geçen paralel ya da dik doğrunun denklemini yazmak;
- bir doğru parçasının orta dikmesini bulmak;
- ızgara üzerindeki bir şeklin paralelkenar, dikdörtgen ya da dik üçgen olup olmadığını eğimlerle kontrol etmek.

## Başlamadan önce

Bölüm 2, 3 ve 4'ten bir doğrunun [[slope-of-line|eğimini]], $y = mx + b$ [[slope-intercept-form|eğim-kesişim biçimini]] ve $y - y_1 = m(x - x_1)$ [[point-slope-form|nokta-eğim biçimini]] bilmeniz gerekir. S5'ten bir kesrin çarpmaya göre tersini bilmeniz gerekir. S12'den üç geometri olgusuna ihtiyacınız var ve bunları sözle hatırlatıyoruz. Bir düzlemde iki doğru hiç kesişmiyorsa paraleldir, dik açıyla kesişiyorsa diktir (S12, Bölüm 1). Bir nokta etrafındaki dönme uzunlukları ve açıları korur ve bir şekli kendisine eş bir şekle götürür (S12, Bölüm 4 ve 5). Bir noktadan, verilen bir doğruya dik olan tam olarak bir doğru geçer (S12, Bölüm 1 ve 2).
