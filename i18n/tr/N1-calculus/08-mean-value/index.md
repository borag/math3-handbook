---
title: Ortalama değer teoremi
source: content/N1-calculus/08-mean-value/index.md
source_hash: "22b46222"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir araba 2 saatte 150 kilometre yol alıyor, yani ortalama hızı saatte 75 kilometre. Hız göstergesinin tam 75'i gösterdiği bir an oldu mu? Cevap evet. Hız her zaman 75'in altında kalsaydı araba 2 saatte 150 kilometre gidemezdi. Hız hep 75'in üstünde kalsaydı da aynı sonuç çıkardı. Ortalama değer teoremi bu akıl yürütmeyi kesin hâle getirir. $[a, b]$ üzerinde türevlenebilir bir $f$ fonksiyonu için, $a$ ile $b$ arasındaki bir $c$ noktasında teğet doğru, $(a, f(a))$ noktasından $(b, f(b))$ noktasına çizilen kirişe paraleldir. @fig:mvt-slope bunu gösteriyor.

::: figure fig:mvt-slope {fig=n1-mvt-slope width=0.8}
$\sqrt x$ fonksiyonunun $[0, 4]$ üzerindeki grafiği ve $(0, 0)$ noktasından $(4, 2)$ noktasına çizilen, eğimi $\tfrac12$ olan kirişi. $c = 1$ noktasında $1/(2\sqrt c)$ türevi de $\tfrac12$ olur. Bu yüzden renkli çizilen, $(1, 1)$ noktasındaki teğet doğru kirişe paraleldir.
:::

Bölüm 7'de fonksiyonlardan türevleri hesapladık. Bu bölüm ters yönde gider: türevden fonksiyon hakkında sonuçlar çıkarır. Araç, üç sonuçtan oluşan bir zincirdir. Fermat kuralı, bir yerel maksimumda teğet doğrunun yatay olduğunu söyler. Rolle teoremi bu kuralı ve Bölüm 6'daki uç değer teoremini kullanarak, iki eşit değer arasında yatay bir teğet doğru bulur. Ortalama değer teoremi Rolle'ün resmini eğer. Ondan şu sonuçlar çıkar: bir aralıkta türevi 0 olan fonksiyon sabittir ve türevi pozitif olan fonksiyon artar. Bölüm sonra, bir türevin sıçrayamayacağını söyleyen Darboux teoremini ve oranların limitleri için L'Hôpital kuralını ispatlar. Dışbükey fonksiyonlarla, Jensen eşitsizliğiyle ve $f'$ ile $f''$ işaretlerinden bir grafiğin çizilmesiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kapalı bir aralıkta türevlenebilir bir fonksiyonun en büyük ve en küçük değerini bulmak;
- Rolle teoremini ve ortalama değer teoremini ifade edip ispatlamak, kökleri saymak ve eşitsizlikleri ispatlamak için kullanmak;
- $f'$ işaretinden fonksiyonun nerede arttığına karar vermek ve oranların limitlerini L'Hôpital kuralıyla hesaplamak;
- $f''$ işaretinden fonksiyonun nerede dışbükey olduğuna karar vermek, Jensen eşitsizliğini uygulamak ve türevlerinden bir fonksiyonun grafiğini çizmek.

## Ön koşullar

Bölüm 7'deki türevi ve kurallarını bilmeniz gerekir: @def:derivative, @def:differentiable-on, @thm:derivative-rules, @thm:chain-rule ve @def:higher-derivative. Bölüm 6'dan uç değer teoremini (@thm:extreme-value), @def:int-extremum içindeki maksimum ve minimumlarla birlikte, ve ara değer teoremini (@thm:intermediate-value) bilmeniz gerekir. Bölüm 5'ten tek yönlü limitleri (@def:one-sided-limit) ve sonsuzda limiti (@def:limit-at-infinity) bilmeniz gerekir. Limitlerin zayıf eşitsizlikleri koruduğu bilgisi, Bölüm 2'deki @prop:limit-preserves-le önermesidir. Dizisel ölçütle (@thm:sequential-criterion) birlikte bu bilgi fonksiyonların limitleri için de geçerlidir.
