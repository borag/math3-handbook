---
title: "Kökler arasındaki işaretler"
source: content/S17-functions-and-graphs/10-polynomial-graphs/03-pgr-signs.md
source_hash: "6a44ef5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kökler $x$ eksenini aralıklara böler. Bu kısımda çarpanlarına ayrılmış bir polinomun bu aralıkların her birinde işaretini koruduğunu ispatlayacağız. Sonra bir işaret tablosu, grafiğin eksenin nerede yukarısında, nerede altında kaldığını bize söyler. Bütün bunların dayandığı teoremle de tanışacağız: bir polinom, kök olmadan işaret değiştiremez.

## Kökü olmayan ikinci dereceden çarpanlar

Bazı polinomların, $x^2 + 1$ ya da $x^2 - 2x + 5$ gibi, gerçek kökü olmayan ikinci dereceden çarpanları vardır. Bu çarpanlar hiçbir zaman işaret değiştirmez.

::: proposition prop:pgr-quadratic-positive (Kökü olmayan ikinci dereceden ifade)
$b^2 - 4c < 0$ olsun. O zaman her gerçek $x$ için $x^2 + bx + c > 0$ olur.
:::

::: proof
@prop:cs-general-form içindeki gibi tam kareye tamamlayın:
$$ x^2 + bx + c = \left(x + \frac b2\right)^2 + \frac{4c - b^2}{4}. $$
Kare en az 0'dır ve son kesir pozitiftir. Bu yüzden toplam pozitiftir.
:::

Diskriminantı negatif olan bir $ax^2 + bx + c$ ifadesi bu yüzden her $x$ için $a$'nın işaretini taşır: bu ifade, önermedeki biçimde bir ikinci dereceden ifadenin $a$ katıdır.

## Her aralıktaki işaret

::: theorem thm:pgr-sign-between (Komşu kökler arasındaki işaret)
$c \ne 0$, gerçek kökler $r_1 < r_2 < \dots < r_m$ ve $Q$, $b^2 - 4d < 0$ koşulunu sağlayan $x^2 + bx + d$ biçimindeki ikinci dereceden ifadelerin çarpımı ya da $Q = 1$ olmak üzere $p$ şöyle olsun:
$$ p(x) = c\,(x - r_1)^{k_1} (x - r_2)^{k_2} \cdots (x - r_m)^{k_m} \, Q(x) $$
O zaman $p$, şu aralıkların her birinde sabit işaretlidir:
$$ (-\infty, r_1), \; (r_1, r_2), \; \dots, \; (r_{m - 1}, r_m), \; (r_m, \infty). $$
$(r_m, \infty)$ aralığında işaret $c$'nin işaretidir. Sola doğru $r_i$'yi geçtiğimizde, $k_i$ tekse işaret değişir, $k_i$ çiftse aynı kalır.
:::

::: proof
@prop:pgr-quadratic-positive gereği $Q(x)$ her $x$ için pozitiftir. Aralıklardan birini, $I$'yı, sabitleyin. Her $r_i$ kökü $I$'nın dışında kalır, bu yüzden her $x - r_i$ çarpanı $I$'nın tamamında pozitif ya da tamamında negatiftir. İşaretleri sabit olan sayıların çarpımı da sabit işaretlidir. Bu yüzden $p$, $I$ üzerinde sabit işaretlidir.

$x > r_m$ için her $x - r_i$ çarpanı pozitiftir, bu yüzden $p(x)$, $c$'nin işaretini taşır. Şimdi bir $r_i$ köküne ve yanındaki iki aralığa bakın. $(x - r_i)^{k_i}$ dışındaki her çarpan bu iki aralıkta aynı işaretlidir, çünkü kökü bu aralıkların arasında değildir. $(x - r_i)^{k_i}$ çarpanı $r_i$'nin sağında pozitiftir. Solunda ise $k_i$ tekken negatif, $k_i$ çiftken pozitiftir. Bu, son ifadeyi ispatlar.
:::

Teorem hızlı bir yöntem verir. Sağ uçta baş katsayının işaretiyle başlayın. Sola doğru yürüyün ve katlılığı tek sayı olan her kökte işareti çevirin. Sonucu bir işaret tablosu olarak yazarız: kökleri işaretlenmiş $x$ ekseni ve her aralığın üstünde bir işaret.

::: example ex:pgr-chart (Bir işaret tablosu)
$p(x) = (x + 2)(x - 1)^2 (x - 3)$ için bir işaret tablosu yapın ve grafiğini kabaca çizin.

Kökler $-2$, 1 ve 3'tür ve katlılıkları 1, 2 ve 1'dir. Baş katsayı 1'dir. $(3, \infty)$ üzerinde işaret $+$'dır. 3'te (tek) çevrilir: $(1, 3)$ üzerinde $-$. 1'de (çift) aynı kalır: $(-2, 1)$ üzerinde $-$. $-2$'de (tek) çevrilir: $(-\infty, -2)$ üzerinde $+$.

| $x$ | $x < -2$ | $-2 < x < 1$ | $1 < x < 3$ | $x > 3$ |
|---|---|---|---|---|
| $p(x)$'in işareti | $+$ | $-$ | $-$ | $+$ |

$y$-keseni $p(0) = 2 \cdot 1 \cdot (-3) = -6$'dır. @fig:pgr-signs grafiği tablonun üstünde gösteriyor. Grafik $-2$ ve 3'te ekseni keser, 1'de eksene alttan değer.
:::

::: figure fig:pgr-signs {fig=s17-pgr-signs width=0.8}
$y = (x + 2)(x - 1)^2 (x - 3)$ grafiği ve işaret tablosu. Grafik, $+$ ile işaretlenen aralıklarda $x$ ekseninin yukarısında, $-$ ile işaretlenen aralıklarda altındadır. 1 iki katlı kökünde işaret değişmez.
:::

Yürümek yerine her aralıkta bir sayı da deneyebiliriz. $(x + 2)(x - 1)^2 (x - 3)$ için, $(1, 3)$ içindeki 2 sayısı $4 \cdot 1 \cdot (-1) = -4$ verir. Teoreme göre tek bir deneme sayısı, bütün aralığın işaretini belirler.

::: example ex:pgr-chart-quadratic (Kökü olmayan bir çarpan)
$p(x) = (x^2 + x + 1)(x - 2)(4 - x)$ ifadesinin nerede pozitif olduğunu bulun.

$x^2 + x + 1$ ifadesinin diskriminantı $1 - 4 = -3 < 0$'dır, bu yüzden bu çarpan her zaman pozitiftir. $4 - x = -(x - 4)$ yazın. O zaman $p(x) = -(x^2 + x + 1)(x - 2)(x - 4)$ olur; burada $c = -1$ ve basit kökler 2 ile 4'tür. Sağdan başlayan işaretler: $(4, \infty)$ üzerinde $-$, $(2, 4)$ üzerinde $+$, $(-\infty, 2)$ üzerinde $-$. Demek ki ancak ve ancak $2 < x < 4$ ise $p(x) > 0$ olur.
:::

## Kök olmadan işaret değişmez

@thm:pgr-sign-between çarpanlarına ayrılmış bir polinom ister. Çarpanlarına ayıramazsak ne olur? Aşağıdaki teorem her polinom için geçerlidir. Bu, N1'in ara değer teoreminin (@thm:intermediate-value) bir durumudur ve ispatı o kitaptaki gerçek sayılarla ilgili fikirlere dayanır.

::: theorem thm:pgr-ivt (İşaret değişimi bir kök verir)
$p$ bir polinom ve $a < b$ olsun. $p(a)$ ile $p(b)$ zıt işaretliyse, $p$'nin $a$ ile $b$ arasında bir kökü vardır.
:::

Bu teoremi ispatsız kullanıyoruz. @thm:pgr-sign-between içindeki gibi çarpanlarına ayrılan bir polinom için teorem, o teoremden çıkar. $a$ ile $b$ arasında kök olmasaydı, $a$ ve $b$ aynı aralıkta bulunurdu ve işaretler aynı olurdu. S23, cebirin temel teoreminden (@thm:fta-fundamental) yola çıkarak gerçek katsayılı her polinomun bu biçimde, birinci dereceden çarpanlara ve gerçek kökü olmayan ikinci dereceden ifadelere ayrıldığını ispatlar.

::: example ex:pgr-ivt (Bir kökü bulmak)
$p(x) = x^3 - 2x - 5$ polinomunun 2 ile 3 arasında bir kökü olduğunu gösterin ve bu kökü onda birler basamağına yuvarlayarak bulun.

Rasyonel kök teoremine (@thm:rrt-rational-root) göre aday kökler yalnızca $\pm 1$ ve $\pm 5$'tir ve hiçbiri kök değildir. Bu yüzden $p$'yi rasyonel köklerle çarpanlarına ayıramayız. Ama $p(2) = 8 - 4 - 5 = -1 < 0$ ve $p(3) = 27 - 6 - 5 = 16 > 0$'dır. @thm:pgr-ivt gereği 2 ile 3 arasında bir kök vardır. Şimdi aralığı daraltın. $p(2)$ değeri 0'a çok daha yakın olduğu için 2'ye yakın bir sayı deneyin: $p(2.1) = 9.261 - 4.2 - 5 = 0.061 > 0$. Böylece kök 2 ile 2.1 arasındadır ve $p(2.09) \approx -0.051 < 0$ onu 2.09 ile 2.1 arasına yerleştirir. Onda birler basamağına yuvarlanınca kök 2.1'dir. @fig:pgr-ivt grafiği gösteriyor.
:::

::: figure fig:pgr-ivt {fig=s17-pgr-ivt width=0.6}
$y = x^3 - 2x - 5$ grafiği $x = 2$'de $x$ ekseninin altında, $x = 3$'te yukarısındadır. Bu yüzden ekseni arada, $x = 2.09$ yakınında keser.
:::

Bir aralığı tekrar tekrar yarılamak ikiye bölme yöntemidir. Her adım kökü içeren aralığın uzunluğunu 2'ye böler, bu yüzden on adım sonra aralığın uzunluğu yaklaşık binde birine iner.

::: pitfall pit:pgr-no-change (İşaret değişmemesi kök olmadığı anlamına gelmez)
$p(a)$ ile $p(b)$ aynı işaretliyse, aralarında yine de kökler olabilir. $p(x) = (x - 1)(x - 2)$ için $p(0) = 2$ ve $p(3) = 2$'dir, ikisi de pozitiftir, ama 1 ve 2 kökleri 0 ile 3 arasındadır. $(x - 1)^2$ için 1 gibi iki katlı bir kök, hiçbir zaman işaret değişimi olarak görünmez.
:::

::: check chk:pgr-signs
1. $x(x + 1)^2 (2 - x)$ için bir işaret tablosu yapın.
2. $(x^2 + 4)(x - 1)(x + 5) < 0$ olacak şekilde bütün $x$ değerlerini bulun.
3. $x^5 + x - 1$ polinomunun 0 ile 1 arasında bir kökü olduğunu gösterin. Başka gerçek kökü neden yoktur? İpucu: onu @ex:finv-sum-increasing ile karşılaştırın.
:::
