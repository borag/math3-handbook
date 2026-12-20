---
title: "Simetri: çift ve tek fonksiyonlar"
source: content/S17-functions-and-graphs/03-symmetry/index.md
source_hash: "31fe5c34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok grafiğin bir simetrisi vardır. $y = x^2$ parabolünün bir ayna doğrusu vardır: $y$ ekseni. $y = x^3$ eğrisinin bir merkezi vardır: orijin. Orijin etrafında yarım dönüş eğriyi kendi üzerine götürür. @fig:eo-opening ikisini de gösteriyor. Grafiğin bir simetrisi, formülle ilgili bir gerçektir. $(-x)^2 = x^2$ kuralı ayna doğrusunu verir, $(-x)^3 = -x^3$ kuralı da merkezi verir.

::: figure fig:eo-opening {fig=s17-eo-opening width=1}
(a) $y = x^2$ parabolü ve ayna çifti $(-2, 4)$ ile $(2, 4)$. (b) $y = x^3$ eğrisi ve orijine göre simetrik olan $(-1.5, -3.375)$ ile $(1.5, 3.375)$ çifti.
:::

Bölüm 2'de grafikleri $y$ eksenine göre yansıma ve orijin etrafında yarım dönüşle hareket ettirdik. Bu bölümde bu hareketlerde değişmeyen grafikleri inceliyoruz. Bunların fonksiyonları çift fonksiyonlar ve tek fonksiyonlardır. Bir simetri işi yarıya indirir: grafiğin yarısını çizeriz, diğer yarısını simetri verir. Simetri aynı zamanda hatalar için hızlı kontroller de sağlar.

Ayrıca, tanım kümesi simetrik olan her fonksiyonun, çift fonksiyon ile tek fonksiyonun toplamı olduğunu buluyoruz. Sonunda, ayna doğrusu başka bir düşey doğru olan ve merkezi başka bir nokta olan grafikleri buluyoruz. Her kübik fonksiyonun bir merkezi olduğunu ispatlıyoruz.

::: note {for=teachers}
Kısım 1, simetrik tanım kümelerini ve çift fonksiyonları tanımlar ve çift olmanın grafiğin ayna simetrisi olduğunu ispatlar. Kısım 2, tek fonksiyonlar ve yarım dönüş için aynısını yapar ve $f(0) = 0$ olduğunu ispatlar. Kısım 3, toplamlar ve çarpımlar için işaret kurallarını ve polinomların çift ya da tek olmasını verir; polinomlar için bunun karşıtı Bölüm 8'e bırakılır. Kısım 4, çift ve tek kısımlara ayırmayı, bu ayırmanın tek biçimde olduğuyla birlikte ispatlar; teoremden önceki türetme, “cevabı bul, sonra ispatla” için iyi bir örnektir. Kısım 5, ayna doğrusunu ve merkezi Bölüm 2 ile birlikte hareket ettirir ve her kübiğin bir merkezi olduğunu ispatlar. İspatların rastgele seçilmiş bir $x$ ile yapılması konusunda ısrarcı olun; bir nokta çifti hiçbir şeyi ispatlamaz.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir fonksiyonun çift mi, tek mi, yoksa ikisi de değil mi olduğuna bir ispatla ya da tek bir karşı örnekle karar vermek;
2. çift fonksiyonun ve tek fonksiyonun grafiğinin simetrisini açıklamak ve bunu grafik çizmek için kullanmak;
3. toplamlar, çarpımlar ve bölümler için kuralları ve bir polinomun üslerinin çift ya da tek olmasını kullanmak;
4. tanım kümesi simetrik olan bir fonksiyonu çift kısmına ve tek kısmına ayırmak;
5. bir grafiğin düşey ayna doğrusunu ya da simetri merkezini ve her kübiğin merkezini bulmak.

## Başlamadan önce

Bölüm 1'den fonksiyonları, tanım kümelerini ve grafikleri bilmeniz gerekir. Bölüm 2'den $y$ eksenine göre yansımayı (@thm:tr-mirror-y), $-f(-x)$ ile verilen yarım dönüşü ve ötelemeleri (@thm:tr-horizontal ve @prop:tr-shifts-commute) bilmeniz gerekir. S15'ten bir parabolün eksenini (@thm:par-vertex) ve $(a + b)^3$ açılımını bilmeniz gerekir.
