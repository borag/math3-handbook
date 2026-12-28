---
title: "Köklerin işaretleri ve hızlı kontroller"
source: content/S15-polynomials-and-quadratic-equations/11-sum-product/04-vieta-signs.md
source_hash: "fee0fd88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3x^2 + 100x - 1 = 0$ denkleminin pozitif bir kökü var mı? Kök formülü bunu biraz işlemle cevaplar. Vieta formülleri ise hemen cevaplar: köklerin çarpımı $-\frac13 < 0$ olduğu için köklerden biri pozitif, öteki negatiftir. Bu kısımda köklerin işaretlerini katsayılardan okuyacağız ve çözümleri hızlıca kontrol edeceğiz.

## Toplamdan ve çarpımdan işaretler

::: proposition prop:vieta-signs (Köklerin işaretleri)
$a \ne 0$ olsun ve $ax^2 + bx + c = 0$ denklemini $D = b^2 - 4ac$, $S = -\frac{b}{a}$ ve $P = \frac{c}{a}$ ile ele alalım.

1. $P < 0$ ise $D > 0$ olur ve denklemin işaretleri zıt iki kökü vardır.
2. Denklemin ancak ve ancak $D \ge 0$, $S > 0$ ve $P > 0$ ise iki pozitif kökü (eşit de olabilir) vardır.
3. Denklemin ancak ve ancak $D \ge 0$, $S < 0$ ve $P > 0$ ise iki negatif kökü (eşit de olabilir) vardır.
4. $P = 0$ ise köklerden biri 0'dır, öteki $S$'dir.
:::

::: proof
1. $P = \frac{c}{a} < 0$, $a$ ile $c$'nin işaretlerinin zıt olduğu anlamına gelir, yani $ac < 0$ olur. O zaman $D = b^2 - 4ac > b^2 \ge 0$ olur ve $r$ ile $s$ diye iki kök vardır. Bunların çarpımı $rs = P$ negatiftir, bu yüzden biri pozitif, öteki negatiftir.

2. İki kökün de pozitif olduğunu varsayalım. O zaman kökler vardır, yani $D \ge 0$ olur, ayrıca $S = r + s > 0$ ve $P = rs > 0$ olur. Tersine, $D \ge 0$, $S > 0$ ve $P > 0$ olsun. O zaman $r$ ve $s$ kökleri vardır. $rs > 0$ olduğu için köklerden hiçbiri 0 değildir ve aynı işaretlidirler. İkisi de negatif olsaydı $r + s < 0$ olurdu, oysa $S > 0$'dır. Demek ki ikisi de pozitiftir.

3. İspat, toplamın işareti değiştirilerek 2. maddedeki gibi yapılır.

4. $P = 0$ ise $c = 0$ olur ve $ax^2 + bx = x(ax + b)$ yazılır. Kökler $0$ ve $-\frac{b}{a} = S$'dir.
:::

1\. madde diskriminanta ihtiyaç duymaz: $a$ ile $c$ zıt işaretliyse kökler her zaman vardır. 2. ve 3. maddeler ona ihtiyaç duyar. $x^2 + x + 1 = 0$ denkleminde $S = -1 < 0$ ve $P = 1 > 0$ olur, ama denklemin hiç kökü yoktur.

::: example ex:vieta-signs
(a) $2x^2 - 9x + 4 = 0$. Burada $D = 81 - 32 = 49 > 0$, $S = \frac92 > 0$ ve $P = 2 > 0$ olur. İki kök de pozitiftir. (Kökler 4 ve $\frac12$'dir.)

(b) $x^2 + 7x + 11 = 0$. Burada $D = 49 - 44 = 5 > 0$, $S = -7 < 0$ ve $P = 11 > 0$ olur. İki kök de negatiftir.

(c) $3x^2 + 100x - 1 = 0$. Burada $P = -\frac13 < 0$ olur. Köklerin işaretleri zıttır. $S = -\frac{100}{3}$ toplamı negatif olduğu için negatif kök, 0'a pozitif kökten daha uzaktadır.
:::

$a > 0$ iken $y = ax^2 + bx + c$ parabolü yukarı doğru açılır ve $y$ ekseniyle $c$ yüksekliğinde kesişir. @fig:vieta-signs-graphs üç durumu gösteriyor. $c < 0$ ise grafik $x = 0$ noktasında $x$ ekseninin altındadır, çok soldaki ve çok sağdaki noktalarda ise yukarısındadır. Bu yüzden $x$ eksenini 0'ın her iki yanında birer kez keser. Bu, önermenin 1. maddesinin resimle gösterilişidir.

::: figure fig:vieta-signs-graphs {fig=s15-vieta-signs-graphs width=1}
Yukarı açılan üç parabol ve kökleri. (a) $y = x^2 - 5x + 4$: $S = 5$, $P = 4$, iki pozitif kök. (b) $y = x^2 + 5x + 4$: $S = -5$, $P = 4$, iki negatif kök. (c) $y = x^2 - 2x - 3$: $P = -3$, işaretleri zıt kökler ve grafik $y$ ekseniyle 0'ın altında kesişir.
:::

@fig:vieta-sign-regions bütün durumları Kısım 2'deki $S$ ve $P$ düzlemine yerleştirir. $S$ ekseninin altında köklerin işaretleri zıttır. $S$ ekseni ile parabol arasında kökler $S$'nin işaretini taşır. Parabolün yukarısında kök yoktur.

::: figure fig:vieta-sign-regions {fig=s15-vieta-sign-regions width=0.8}
Her $(S, P)$ noktası için köklerin işaretleri. $P = \frac{S^2}{4}$ parabolünün yukarısında: kök yok. Parabol ile $S$ ekseni arasında: sağda iki pozitif kök, solda iki negatif kök. $S$ ekseninin altında: işaretleri zıt kökler.
:::

## 1 ve $-1$ kökleri

İki hızlı test, hiçbir formül kullanmadan bir kök bulur.

::: proposition prop:vieta-one-root (1 ya da $-1$ kök olduğunda)
$a \ne 0$ olsun.

1. $a + b + c = 0$ ise $ax^2 + bx + c = 0$ denkleminin kökleri $1$ ve $\frac{c}{a}$'dır.
2. $a - b + c = 0$ ise $ax^2 + bx + c = 0$ denkleminin kökleri $-1$ ve $-\frac{c}{a}$'dır.
:::

::: proof
1. $x = 1$ için polinomun değeri $a + b + c = 0$ olur, yani $1$ bir köktür. O zaman $D \ge 0$ olur ve @thm:vieta-formulas uyarınca köklerin çarpımı $\frac{c}{a}$'dır. Demek ki öteki kök $\frac{c}{a} \div 1 = \frac{c}{a}$'dır.

2. $x = -1$ için değer $a - b + c = 0$ olur, yani $-1$ bir köktür ve öteki kök $\frac{c}{a} \div (-1) = -\frac{c}{a}$'dır.
:::

::: example ex:vieta-one-root
(a) $5x^2 - 3x - 2 = 0$. Burada $5 - 3 - 2 = 0$ olur, yani kökler $1$ ve $-\frac25$'tir.

(b) $2023x^2 + 2024x + 1 = 0$. Burada $2023 - 2024 + 1 = 0$ olur, yani kökler $-1$ ve $-\frac{1}{2023}$'tür. Kök formülü büyük sayılarla işlem gerektirirdi.
:::

## Bir çözümü kontrol etmek

Bir denklemi çözdükten sonra Vieta formülleri hızlı bir kontrol sağlar. Kökleri toplayın ve çarpın, sonuçları $-\frac{b}{a}$ ve $\frac{c}{a}$ ile karşılaştırın.

::: example ex:vieta-check-solution
Bir öğrenci $2x^2 + 3x - 5 = 0$ denklemini çözdü ve kökleri $1$ ve $\frac52$ yazdı. Kontrol edin: toplam $-\frac32$ olmalıydı, ama $1 + \frac52 = \frac72$ çıkıyor. Cevap yanlıştır. $\frac52$ çarpımının da işareti yanlıştır: $-\frac52$ olmalıydı. $2 + 3 - 5 = 0$ olduğu için 1 kökü doğrudur, öteki kök $\frac{c}{a} = -\frac52$'dir. Şimdi toplam $1 - \frac52 = -\frac32$ olur ve cevap kontrolden geçer.
:::

::: pitfall pit:vieta-check-not-proof (Kontrol bir çözüm değildir)
Toplam ve çarpım kontrolünden geçen iki sayı, @prop:vieta-converse uyarınca köklerdir. Ama yalnızca toplamı ya da yalnızca çarpımı kontrol etmek hiçbir şeyi ispatlamaz. $2$ ve $3$ sayılarının çarpımı, $x^2 - 7x + 6 = 0$ denkleminin kökleri gibi 6'dır, ama o denklemin kökleri 1 ve 6'dır. İkisini de kontrol edin.
:::

::: check chk:vieta-signs
1. Çözmeden köklerin işaretlerini bulun: (a) $x^2 - 8x + 5 = 0$ (b) $4x^2 + 9x + 2 = 0$ (c) $2x^2 - x - 7 = 0$ (d) $x^2 - 3x + 4 = 0$.
2. @prop:vieta-one-root ile çözün: (a) $3x^2 - 7x + 4 = 0$ (b) $4x^2 + 3x - 1 = 0$.
3. Bir öğrenci $x^2 - 2x - 15 = 0$ denkleminin köklerinin $-5$ ve $3$ olduğunu söylüyor. Cevabı kontrol edin ve düzeltin.
:::
