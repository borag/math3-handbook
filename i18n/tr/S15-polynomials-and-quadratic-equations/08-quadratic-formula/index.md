---
title: "Kök formülü ve diskriminant"
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/index.md
source_hash: "cb3c8d20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu denklemi çözün:
$$ 2x^2 + 3x - 1 = 0. $$
Bölüm 5, bu denklemin tam sayılarla çarpanlarına ayrılmadığını söyler: çarpımı $ac = -2$ olan çiftler $1, -2$ ve $-1, 2$'dir, toplamları $-1$ ve $1$'dir ve hiçbir toplam 3 değildir. Bölüm 7 yine de bu denklemi çözer. 2'ye bölün, tam kareye tamamlayın ve karekök alın:
$$ \left(x + \frac{3}{4}\right)^2 = \frac{17}{16}, \quad\text{yani}\quad x = \frac{-3 \pm \sqrt{17}}{4}. $$
$y = 2x^2 + 3x - 1$ grafiği, $x$ eksenini 0.28 ve $-1.78$ sayılarına yakın bu iki sayıda keser (@fig:qf-opening).

::: figure fig:qf-opening {fig=s15-qf-opening width=0.75}
$y = 2x^2 + 3x - 1$ grafiği. $x$ eksenini $x = \frac{-3 + \sqrt{17}}{4} \approx 0.28$ ve $x = \frac{-3 - \sqrt{17}}{4} \approx -1.78$ noktalarında keser. Köklerin hiçbiri bir kesir değildir.
:::

Her yeni denklem aynı adımları yeniden ister: bölme, taşıma, köşeyi ekleme, kök alma. Bu bölümde bu adımları bir kez atıyoruz ve sayıların yerine $a$, $b$ ve $c$ harflerini kullanıyoruz. Sonuç, her ikinci dereceden denklemin köklerini üç katsayısından veren bir formüldür. Formülün içinde $b^2 - 4ac$ sayısı bulunur. Bu sayının işareti, başka hiçbir iş yapmadan önce, iki kök mü, tek kök mü olduğunu ya da hiç kök olmadığını söyler.

::: note {for=teachers}
Kısım 1 formülü, Bölüm 7'deki @prop:cs-equivalent ile elde eder ve kökün altındaki $a$'nın işaretine özen gösterir. Kısım 2 diskriminantı adlandırır ve köklerin sayısına ilişkin teoremi ispatlar. Kısım 3, orta katsayısı çift olan denklemler için sayıları küçük tutan indirgenmiş diskriminantı verir. Kısım 4 yöntemleri karşılaştırır ve tam sayı katsayılı bir denklemin köklerinin, ancak ve ancak diskriminant tam kare olduğunda rasyonel olduğunu ispatlar. Bu, Bölüm 5'te söz verilen çarpanlara ayırma testidir. Kısım 5 bir yerine koymadan sonra ikinci dereceden olan denklemleri çözer ve karesini almanın ve paydalardan kurtulmanın yanlış kökler ekleyebileceğini gösterir. Öğrencilerin formülü bir kez kendi başlarına, adımların yer aldığı bir çalışma kâğıdıyla elde etmesine izin verin. Tipik hatalar şunlardır: $b$'nin işareti, negatif bir $c$ ile $4ac$ çarpımı ve kesir çizgisinin payın yalnızca bir kısmının altında olması.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. kök formülünü tam kareye tamamlayarak elde etmek ve onunla her ikinci dereceden denklemi çözmek;
2. diskriminantı hesaplamak ve denklemi çözmeden, işaretinden denklemin kaç kökü olduğunu söylemek;
3. $x$'in katsayısı çift olduğunda indirgenmiş diskriminantı kullanmak;
4. verilen bir denklem için hızlı bir yöntem seçmek ve diskriminanttan köklerin rasyonel olup olmadığını söylemek;
5. $ax^4 + bx^2 + c = 0$ biçimindeki denklemleri ve ikinci dereceden denkleme dönüşen diğer denklemleri çözmek ve yanlış kökleri kontrol etmek.

## Başlamadan önce

Bölüm 7'den tam kareye tamamlamayı ve $ax^2 + bx + c = 0$ denkleminin $\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$ denklemine denkliğini (@prop:cs-equivalent) bilmeniz gerekir. Bölüm 2'den karekök kurallarını ve bir kareköklü ifadenin en sade kök biçimini bilmeniz gerekir. Bölüm 6'dan sıfır çarpım özelliğini ve kök kaybettiren ya da kök ekleyen adımları bilmeniz gerekir.
