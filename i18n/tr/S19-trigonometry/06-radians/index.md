---
title: "Radyan: yaylarla ölçülen açılar"
source: content/S19-trigonometry/06-radians/index.md
source_hash: "b6b06f2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sarkacın ipi 1 m uzunluğunda. Sarkaç, @fig:rad-opening içindeki gibi, düşeyin sağına doğru $20^\circ$ sallanıyor. Ağırlık yolu boyunca ne kadar yol alır? Yol, yarıçapı 1 m olan bir çemberin yayıdır ve açı, bir tam dönüşün $\frac{20}{360}$ kadarıdır. Yani yay, çevre uzunluğu $2\pi$ m'nin $\frac{20}{360}$ kadarıdır. Bu da $\frac{\pi}{9} \approx 0.349$ m eder.

::: figure fig:rad-opening {fig=s19-rad-opening width=0.4}
Uzunluğu 1 m olan bir sarkaç $20^\circ$ sallanıyor. Ağırlık, merkezi askı noktasında olan bir çemberin $s$ yayı boyunca hareket eder.
:::

Cevapta gereksiz görünen bir $\frac{2\pi}{360}$ çarpanı var. Bu çarpan, bir tam dönüşün 360 derece olmasından gelir. Bu eski bir seçimdir ve geometride bir nedeni yoktur. Bu bölümde bir açıyı, yarıçapı 1 olan bir çemberden kestiği yayla ölçeriz. Bu ölçüyle, uzunluğu 1 m olan sarkaç 0.349 açısı kadar sallanır ve ağırlık 0.349 m yol alır. Yeni birim radyandır. Radyan; yayların, daire dilimlerinin ve dönme hızlarının formüllerini basitleştirir. Ayrıca sinüsü ve kosinüsü, Bölüm 7'de çizebileceğimiz gerçek sayı fonksiyonlarına dönüştürür.

::: note {for=teachers}
Kısım 1, bir açının radyan ölçüsünü, Bölüm 5'teki işaret ve dönüş sayısıyla birlikte, birim çember üzerindeki yay olarak tanımlar. $180^\circ = \pi$ radyan kuralını verir. Kısım 2, $r\theta$ yayını, $\frac12 r^2\theta$ daire dilimini ve dönen bir tekerlek üzerindeki bir noktanın $r\omega$ hızını verir. Kısım 3, sayı doğrusunu birim çemberin çevresine sarar ve her $t$ gerçek sayısı için $\sin t$ ile $\cos t$'yi tanımlar. Kısım 4, $0 < x < \frac{\pi}{2}$ için $\sin x < x < \tan x$ eşitsizliğini alanlarla ispatlar ve küçük $x$ için neden $\sin x \approx x$ olduğunu açıklar. En sık görülen hata, hesap makinesinin yanlış kipte olmasıdır. Öğrencilerden tuşa basmadan önce her değerin işaretini ve büyüklüğünü tahmin etmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. 1 radyanlık bir açının ne olduğunu açıklamak ve dereceyle radyan arasında dönüşüm yapmak;
2. yarıçaptan ve radyan cinsinden açıdan bir yayın uzunluğunu ve bir daire diliminin alanını bulmak;
3. dönen bir tekerleğin açısal hızını kullanarak üzerindeki bir noktanın hızını bulmak;
4. $\frac{5\pi}{6}$, $-\frac{\pi}{4}$ ve $7\pi$ gibi $t$ gerçek sayıları için $\sin t$, $\cos t$ ve $\tan t$ değerlerini bulmak;
5. $0 < x < \frac{\pi}{2}$ için $\sin x < x < \tan x$ eşitsizliğini ispatlamak ve küçük açılar için $\sin x \approx x$ yaklaşımını kullanmak.

## Başlamadan önce

Bölüm 5'ten [[unit-circle|birim çemberi]], standart konumdaki bir açının $P(\theta) = (\cos\theta, \sin\theta)$ noktasını (@def:uci-sin-cos), esas ölçüleri eşit açıları ve @thm:uci-symmetry içindeki kuralları bilmeniz gerekir. S7'den bir dairenin $2\pi r$ çevre uzunluğunu (@prop:circum-formula) ve bir daire diliminin alanını (@prop:disc-sector) bilmeniz gerekir.
