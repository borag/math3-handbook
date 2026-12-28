---
title: Polinomların bölünmesi
source: content/S17-functions-and-graphs/07-dividing-polynomials/index.md
source_hash: "dbd2125c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

91 sayısı 7'ye tam bölünür, çünkü $91 = 7 \cdot 13$. 93 sayısı 7'ye tam bölünmez: $93 = 7 \cdot 13 + 2$ ve geriye 2 kalır. Polinomlar da aynı biçimde davranır.
$$ p(x) = x^3 - 2x^2 - 5x + 6 $$
polinomu $x - 3$'e tam bölünür mü? Başka bir deyişle, $p(x) = (x - 3)\,q(x)$ olacak şekilde bir $q(x)$ polinomu var mı? $p(x)$ polinomu $x - 2$ gibi bir polinoma tam bölünmüyorsa geriye ne kalır?

@fig:pdiv-opening bu soruların cevaplarını veriyor. $p(x)$ polinomunu $x - 3$ ile ve $x - 2$ ile, doğal sayıları kâğıt kalemle böldüğümüz gibi bölüyor. İlk bölmede geriye bir şey kalmaz, ikincisinde $-4$ kalır:
$$ p(x) = (x - 3)\left(x^2 + x - 2\right), \qquad p(x) = (x - 2)\left(x^2 - 5\right) - 4. $$

::: figure fig:pdiv-opening {fig=s17-pdiv-opening width=1}
$p(x) = x^3 - 2x^2 - 5x + 6$ polinomunun yazılı bölmeyle bölünmesi. (a) $x - 3$ ile: $x^2 + x - 2$ bölümü üstte durur ve son satır, yani kalan, 0'dır. (b) $x - 2$ ile: bölüm $x^2 - 5$, kalan $-4$'tür.
:::

Bu bölümde bu yöntemi, yani polinomlarda yazılı bölmeyi öğreniyoruz ve bölümün de kalanın da her zaman yalnızca bir tane olduğunu ispatlıyoruz. $x - a$ biçimindeki bir bölen için kısa bir yazım yalnızca katsayıları kullanır. Sonra payı ve paydası polinom olan bir kesri, bir polinom ile bir basit kesrin toplamı olarak yazıyoruz. Sonunda iki polinomun en büyük ortak bölenini ve ortak köklerini buluyoruz.

::: note {for=teachers}
Bu bölüm, kalanlı bölmeyi doğal sayılardan tek harfli polinomlara taşır. Ana sonuç bölme teoremidir (@thm:pdiv-division): her zaman bir bölüm ve bir kalan vardır ve bunlardan yalnızca birer tane vardır. Varlık Kısım 1'deki yazılı bölmeden, teklik ise S15, Bölüm 3'teki derece bilgilerinden gelir. Kısım 3, Horner yöntemiyle bölmenin, S15'te polinomun değerini hesaplayan Horner şemasıyla aynı adımlardan oluştuğunu gösterir ve Bölüm 8'e hazırlar. Kısım 4, Bölüm 11'deki eğik asimptotlara hazırlar. Sık görülen hatalar @pit:pdiv-zero-terms ve @pit:pdiv-synthetic-sign içindedir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir polinomu başka bir polinoma yazılı bölmeyle bölmek ve sonucu çarpmayla kontrol etmek;
2. bölme teoremini ifade etmek ve bölüm ile kalanın tek olduğunu ispatlamak;
3. $x - a$'ya Horner yöntemiyle bölmek ve bunun neden yazılı bölmeyle aynı sayıları verdiğini açıklamak;
4. bir cebirsel kesri, bir polinom ile bir basit kesrin toplamı olarak yazmak ve bu biçimi $x$'in büyük değerleri için kullanmak;
5. iki polinomun en büyük ortak bölenini Öklid algoritmasıyla bulmak ve bunu ortak köklerini bulmak için kullanmak.

## Başlamadan önce

S15, Bölüm 3'ün dilini bilmeniz gerekir: standart biçimdeki [[polynomial|polinomlar]], [[polynomial-degree|derece]] ve [[leading-coefficient|baş katsayı]], ayrıca polinomların çarpımları. Oradan iki bilgi bu bölümün ispatlarını taşır: bir toplamın derecesi en çok büyük olan derece kadardır (@prop:poly-degree-sum) ve bir çarpımın derecesi derecelerin toplamıdır (@prop:poly-degree-product). Kısım 3 Horner şemasını kullanır (@ex:poly-value). Ayrıca S15, Bölüm 6'daki bir polinomun [[root-of-polynomial|köklerini]], doğal sayılarda kalanlı bölmeyi ve en büyük ortak böleni bilmeniz gerekir.
