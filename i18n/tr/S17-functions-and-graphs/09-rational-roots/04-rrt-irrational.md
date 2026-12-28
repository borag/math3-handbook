---
title: İrrasyonellik ispatları
source: content/S17-functions-and-graphs/09-rational-roots/04-rrt-irrational.md
source_hash: "90329d6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de $\sqrt{2}$ sayısının irrasyonel olduğunu ispatlamıştık (@thm:no-rational-square-two). İspat çift ve tek sayıları kullandı ve yalnızca 2 sayısı için işe yarar. Şimdi $\sqrt{2}$ sayısına başka bir gözle bakın. Bu sayı, tam sayı katsayılı monik $x^2 - 2$ polinomunun bir köküdür. @cor:rrt-monic sonucuna göre $x^2 - 2$ polinomunun rasyonel bir kökü, 2'yi bölen bir tam sayıdır. Yani $\pm 1$ ya da $\pm 2$ olur. Bu sayıların kareleri 1 ve 4'tür, 2 değildir. O hâlde $x^2 - 2$ polinomunun rasyonel kökü yoktur ve $\sqrt{2}$ irrasyoneldir.

Bu ispat üç satırdır ve pek çok sayı için işe yarar. Bir sayının irrasyonel olduğunu göstermek için, bu sayıyı kök olarak alan tam sayı katsayılı bir polinom buluruz. Sonra hiçbir aday kökün gerçekten kök olmadığını kontrol ederiz.

## Cebirsel sayılar

::: definition def:rrt-algebraic (Cebirsel sayı)
Bir $\alpha$ gerçek sayısı, sıfır polinomu olmayan ve tam sayı katsayılı bir polinomun kökü ise ona **cebirsel sayı** denir.
:::

$\alpha$ harfi Yunan alfabesindeki alfa harfidir. Her $\frac{p}{q}$ rasyonel sayısı cebirseldir, çünkü $qx - p$ polinomunun köküdür. $\sqrt{2}$ ve $\sqrt[3]{5}$ sayıları da $x^2 - 2$ ve $x^3 - 5$ polinomlarının kökleri olarak cebirseldir. Sonraki örneklerde $\sqrt{2} + \sqrt{3}$ ve $1 + \sqrt{2}$ sayılarının da cebirsel olduğunu göreceğiz. Cebirsel olmayan gerçek sayılar vardır. Örneğin $\pi$ sayısının cebirsel olmadığı bir teoremdir, ama ispatı bu kitabın çok ötesindedir.

Böylece cebirsel bir sayı için bir yöntemimiz olur: tam sayı katsayılı bir polinomun kökü o sayıysa ve bu polinomun hiçbir aday kökü kök değilse, sayı irrasyoneldir.

## Doğal sayıların kökleri

::: theorem thm:rrt-roots (Doğal sayıların kökleri)
$m \ge 2$ ve $n \ge 1$ birer doğal sayı olsun. O zaman pozitif $\sqrt[m]{n}$ sayısı ya bir tam sayıdır ya da irrasyoneldir.
:::

::: proof
$\alpha = \sqrt[m]{n}$ sayısı için $\alpha^m = n$ olur, yani $\alpha$, $x^m - n$ polinomunun köküdür. Bu polinom tam sayı katsayılı ve moniktir. $\alpha$ rasyonel ise @cor:rrt-monic sonucuna göre bir tam sayıdır. Demek ki $\alpha$ ya tam sayıdır ya da rasyonel değildir.
:::

Böylece $\sqrt[m]{n}$ sayısının rasyonel olup olmadığına karar vermek için yalnızca $n$ sayısının bir doğal sayının $m$. kuvveti olup olmadığına bakarız.

::: example ex:rrt-roots-examples (Karekökler ve küpkökler)
(a) $\sqrt{5}$ irrasyoneldir. $2^2 = 4 < 5 < 9 = 3^2$ olduğundan $2 < \sqrt{5} < 3$ olur ve $\sqrt{5}$ bir tam sayı değildir. @thm:rrt-roots teoremine göre irrasyoneldir.

(b) $2^3 = 8 < 10 < 27 = 3^3$ olduğundan $\sqrt[3]{10}$ irrasyoneldir.

(c) $\sqrt{49} = 7$ ve $\sqrt[3]{64} = 4$ tam sayıdır, dolayısıyla rasyoneldir.

(d) $\sqrt{4} = 2$, $\sqrt{9} = 3$ ve $\sqrt{16} = 4$ dışında $\sqrt{2}, \sqrt{3}, \ldots, \sqrt{17}$ kareköklerinin hepsi irrasyoneldir. 2 ile 17 arasında yalnızca üç tam kare vardır.
:::

@fig:rrt-roots fikri grafiklerle gösteriyor. $y = x^2 - n$ parabolü, $x$ eksenini ancak $n$ bir tam kare olduğunda tam sayılarda keser. $x^3 - 2$ grafiği ekseni bir kez keser, 1 ve 2 adayları arasında.

::: figure fig:rrt-roots {fig=s17-rrt-roots width=1}
(a) $n = 2, 3, 4, 5$ için $y = x^2 - n$ parabolleri. Yalnızca $n = 4$ parabolü $x$ eksenini tam sayılarda, $\pm 2$ noktalarında keser. (b) $y = x^3 - 2$ grafiği ve $\pm 1$, $\pm 2$ aday kökleri için değerler. Hiçbiri 0 değildir ve tek gerçek kök olan $\sqrt[3]{2}$ irrasyoneldir.
:::

## Köklerin toplamları

$\sqrt{2} + \sqrt{3}$ gibi bir toplam için önce bir polinom gerekir. Terimleri taşıyıp kare alarak kareköklerden birer birer kurtuluruz.

::: example ex:rrt-sqrt-sum (İki karekökün toplamı)
$\alpha = \sqrt{2} + \sqrt{3}$ olsun. O zaman
$$ \alpha^2 = 2 + 2\sqrt{6} + 3 = 5 + 2\sqrt{6}, \qquad \text{yani} \qquad \alpha^2 - 5 = 2\sqrt{6}. $$
Yeniden kare alalım: $\left(\alpha^2 - 5\right)^2 = 24$, yani $\alpha^4 - 10\alpha^2 + 25 = 24$. Böylece $\alpha$ şu polinomun köküdür:
$$ f(x) = x^4 - 10x^2 + 1. $$
Bu polinom tam sayı katsayılı ve moniktir. Aday kökleri $\pm 1$'dir ve $f(\pm 1) = 1 - 10 + 1 = -8$ olur. Demek ki $f$ polinomunun rasyonel kökü yoktur ve $\sqrt{2} + \sqrt{3}$ irrasyoneldir. @fig:rrt-sqrt-sum grafiği gösteriyor. Öbür kökler $\sqrt{2} - \sqrt{3}$, $-\sqrt{2} + \sqrt{3}$ ve $-\sqrt{2} - \sqrt{3}$ sayılarıdır ve aynı akıl yürütme onların da irrasyonel olduğunu gösterir.
:::

::: figure fig:rrt-sqrt-sum {fig=s17-rrt-sqrt-sum width=0.8}
$f(x) = x^4 - 10x^2 + 1$ grafiği. $x$ eksenini $\pm\sqrt{2} \pm \sqrt{3}$ olan dört sayıda keser; bunlar yaklaşık $\pm 0.32$ ve $\pm 3.15$'tir. En büyük kök $\sqrt{2} + \sqrt{3}$ sayısıdır. Tek aday kökler $\pm 1$'dir ve oradaki değer $-8$'dir.
:::

Örnekteki kare alma işlemi kök ekleyebilir ama kök kaybettirmez. $\alpha$, ilk denklemin kökü ise kare alınmış denklemin de köküdür. İspat için bu yeter: yalnızca $\alpha$ sayısını kök olarak alan bir polinom bulmamız gerekir.

Bir rasyonel ile bir irrasyonel sayının toplamı için polinoma gerek yoktur.

::: proposition prop:rrt-sum-rational (Rasyonel ve irrasyonel birlikte)
$\alpha$ irrasyonel, $c$ rasyonel olsun. O zaman $\alpha + c$ irrasyoneldir ve $c \ne 0$ ise $c\alpha$ da irrasyoneldir.
:::

::: proof
$\alpha + c = d$ sayısının rasyonel olduğunu varsayalım. O zaman $\alpha = d - c$, iki rasyonel sayının farkıdır ve rasyoneldir. Bu bir çelişkidir. Aynı biçimde $c\alpha = d$ rasyonel olsaydı, $\alpha = \frac{d}{c}$ rasyonel olurdu.
:::

Örneğin $3 - \sqrt{5}$ ve $\frac{\sqrt{2}}{7}$ irrasyoneldir.

::: example ex:rrt-product-rational (Karşı örnek: iki irrasyonel sayı)
İki irrasyonel sayının toplamı ve çarpımı rasyonel olabilir. Örneğin
$$ \sqrt{2} \cdot \sqrt{2} = 2, \qquad \sqrt{2} + \left(-\sqrt{2}\right) = 0, \qquad \sqrt{8} \cdot \sqrt{2} = \sqrt{16} = 4. $$
Bu yüzden $\sqrt{2}$ ve $\sqrt{3}$ sayılarının irrasyonel olması, $\sqrt{2} + \sqrt{3}$ sayısının irrasyonel olduğunu ispatlamaz. @ex:rrt-sqrt-sum örneğindeki polinoma ihtiyaç duyduk. @prop:rrt-sum-rational önermesinde iki sayıdan biri rasyonel olmak zorundadır.
:::

::: pitfall pit:rrt-integer-coeffs (Test tam sayı katsayı ister)
$\sqrt{2}$ sayısı $x - \sqrt{2}$ polinomunun köküdür ve ne 1 ne de $-1$ bu polinomun kökü değildir. Bu hiçbir şey ispatlamaz, çünkü $-\sqrt{2}$ katsayısı bir tam sayı değildir. Rasyonel kök teoremi tam sayı katsayı ister. Ayrıca her aday kökün denenmesini de ister. Sabit terim $-9$ ise yalnızca $\pm 1$ denemek yetmez: $\pm 3$ ve $\pm 9$ adayları da denenmelidir.
:::

::: check chk:rrt-irrational
1. $\sqrt{12}$, $\sqrt[3]{27}$, $\sqrt[3]{30}$ ve $\sqrt[4]{16}$ sayılarından hangileri irrasyoneldir?
2. $1 + \sqrt{3}$ sayısını kök olarak alan, tam sayı katsayılı bir polinom bulun. $1 + \sqrt{3}$ sayısının irrasyonel olduğunu iki yolla ispatlayın.
3. $\sqrt{3} \cdot \sqrt{12}$ rasyonel midir? $\sqrt{3} + \sqrt{12}$ rasyonel midir?
:::
