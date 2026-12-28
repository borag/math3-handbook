---
title: En fazla n kök
source: content/S17-functions-and-graphs/08-remainder-factor/03-rft-at-most-n.md
source_hash: "87cba77b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15, Bölüm 6'da ikinci dereceden bir denklemin en fazla iki kökü olduğunu ispatlamıştık (@prop:zp-at-most-two). Dört kökü olan üçüncü dereceden bir polinom var mı? Altı kökü olan beşinci dereceden bir polinom var mı? Bir tane kurmaya çalışın. @cor:rft-distinct-roots uyarınca, kökleri arasında 1, 2, 3 ve 4 sayıları bulunan bir polinom $(x - 1)(x - 2)(x - 3)(x - 4)$ çarpımının katıdır ve bu çarpımın derecesi zaten 4'tür. 0 olmayan bir katın derecesi 4 ya da daha büyüktür. Yani hiçbir üçüncü dereceden polinomun bu dört kökü olamaz. Bu kısımda bu düşünceyi her derece için bir ispata dönüştüreceğiz.

## Sıfır polinomu

0 polinomu her sayıda 0 değerini alır, bu yüzden her sayı onun köküdür. Onu diğer bütün polinomlardan ayrı tutmalıyız.

::: definition def:rft-zero-polynomial (Sıfır polinomu)
**Sıfır polinomu**, bütün katsayıları 0 olan 0 polinomudur. Derecesi yoktur. Diğer her polinomun bir $n \ge 0$ derecesi vardır, çünkü standart biçiminde 0 olmayan bir katsayısı vardır.
:::

5 gibi sıfırdan farklı bir sayı, derecesi 0 olan bir polinomdur. Hiç kökü yoktur. Sıfır polinomunun ise her sayı köküdür. Yani derecesi 0 olan polinomlar ile sıfır polinomu zıt biçimde davranır ve aşağıdaki teorem “sıfır polinomu değil” sözlerine ihtiyaç duyar.

## Teorem

::: theorem thm:rft-at-most-n (En fazla n kök)
$p$, derecesi $n \ge 0$ olan bir polinom olsun, yani $p$ sıfır polinomu değildir. O zaman $p$'nin en fazla $n$ farklı kökü vardır.
:::

::: proof
$p$'nin $a_1, \ldots, a_k$ gibi $k$ farklı kökü olduğunu varsayalım. $k \le n$ olduğunu gösteririz. @cor:rft-distinct-roots uyarınca öyle bir $s$ polinomu vardır ki
$$ p(x) = (x - a_1)(x - a_2) \cdots (x - a_k)\,s(x). $$
$p$ sıfır olmadığı için $s$ de sıfır değildir. $(x - a_1) \cdots (x - a_k)$ çarpımının derecesi, @prop:poly-degree-product uyarınca $k$'dir. $s$'nin derecesi $m \ge 0$ olsun. @prop:poly-degree-product bir kez daha uygulanırsa $p$'nin derecesi $k + m$ olur. Yani $n = k + m \ge k$.
:::

$n = 2$ için bu, yine S15'teki @prop:zp-at-most-two önermesidir. O ispat, iki çarpan için sıfır çarpım özelliğini kullanmıştı. Yukarıdaki ispat aynı özelliği @cor:rft-distinct-roots aracılığıyla her sayıda çarpan için kullanır.

Teorem bir sınır verir. Kaç kök olduğunu söylemez. @fig:rft-root-counts üçüncü dereceden üç polinomu gösteriyor: birinin üç, birinin iki, birinin bir kökü var. İkinci dereceden $x^2 + 1$ polinomunun ise hiç kökü yoktur.

::: figure fig:rft-root-counts {fig=s17-rft-root-counts width=1}
Üç üçüncü dereceden polinom ve kökleri. (a) $x^3 - x = x(x - 1)(x + 1)$ polinomunun $-1$, 0 ve 1 olmak üzere üç kökü var. (b) $(x - 1)^2(x + 1)$ polinomunun $-1$ ve 1 olmak üzere iki kökü var ve grafik eksene 1'de değer. (c) $x^3 + x = x(x^2 + 1)$ polinomunun tek kökü 0'dır.
:::

::: example ex:rft-count-roots
(a) $x^5 - x$ polinomunun derecesi 5'tir, bu yüzden en fazla beş kökü vardır. Üçünü buluruz: $x^5 - x = x\left(x^4 - 1\right) = x\left(x^2 - 1\right)\left(x^2 + 1\right)$ ve kökler 0, 1 ve $-1$'dir. $x^2 + 1$ çarpanının kökü yoktur, bu yüzden tam üç kök vardır.

(b) $x^4 - 5x^2 + 4 = 0$ denkleminin en fazla dört kökü vardır. $x^2 = t$ dersek $t^2 - 5t + 4 = (t - 1)(t - 4)$ buluruz, yani $x^2 = 1$ ya da $x^2 = 4$. Dört kök $\pm 1$ ve $\pm 2$'dir ve sınıra ulaşılır.
:::

## Yatay doğrular

$p(x) - c$ polinomunun kökleri, $p(x) = c$ olan $x$ sayılarıdır. Bunlar, $y = c$ doğrusunun $p$'nin grafiğiyle kesiştiği noktaların birinci koordinatlarıdır.

::: corollary cor:rft-horizontal (Yatay bir doğru grafikle en fazla n kez kesişir)
$p$, derecesi $n \ge 1$ olan bir polinom ve $c$ bir sayı olsun. O zaman $y = c$ doğrusu $y = p(x)$ grafiğiyle en fazla $n$ kez kesişir.
:::

::: proof
$p(x) - c$ polinomu $p$'den yalnızca sabit terimde ayrılır. $n \ge 1$ olduğu için sabit terim baş terim değildir, bu yüzden $p(x) - c$'nin derecesi de $n$'dir ve bu polinom sıfır değildir. Doğru, grafikle $p(x) = c$ olan $(x, c)$ noktalarında, yani $p(x) - c$ polinomunun köklerinde kesişir. @thm:rft-at-most-n uyarınca bunlardan en fazla $n$ tane vardır.
:::

::: example ex:rft-horizontal
$p(x) = x^4 - 5x^2 + 4$ polinomunun derecesi 4'tür (@fig:rft-horizontal). $y = 2$ doğrusu grafikle dört kez kesişir: $x^4 - 5x^2 + 2 = 0$ denkleminden $x^2 = \frac{5 \pm \sqrt{17}}{2}$ bulunur ve iki değer de pozitiftir. $y = 5$ doğrusu grafikle iki kez kesişir: $x^4 - 5x^2 - 1 = 0$ denkleminden $x^2 = \frac{5 + \sqrt{29}}{2}$ bulunur, çünkü öbür değer negatiftir. $y = -3$ doğrusu grafikle kesişmez: $p(x) = \left(x^2 - \frac{5}{2}\right)^2 - \frac{9}{4} \ge -\frac{9}{4}$.
:::

::: figure fig:rft-horizontal {fig=s17-rft-horizontal width=0.8}
$y = x^4 - 5x^2 + 4$ grafiği ve üç yatay doğru. Her doğrunun sağındaki sayı kesişme noktalarını sayar: $y = 2$ için 4, $y = 5$ için 2, $y = -3$ için 0. Hiçbir yatay doğru bu grafikle 4'ten fazla kesişmez.
:::

Sonuç, bir grafiğin küçük dereceli bir polinoma ait olmadığını göstermenin bir yolunu verir. $x$ ekseniyle yirmi kez kesişen bir dalga, 10. dereceden bir polinomun grafiği olamaz.

## Çok fazla kök

Bazen bir polinomun çok sayıda kökü olduğunu biliriz ama derecesini tam olarak bilmeyiz. Yalnızca bir sınır biliriz. O zaman teorem, polinomun 0 olduğunu söyler.

::: corollary cor:rft-zero (Çok fazla kök sıfır polinomunu verir)
$p$, 0 olan ya da derecesi en fazla $n$ olan bir polinom olsun. $p$'nin $n$'den fazla farklı kökü varsa $p$ sıfır polinomudur: bütün katsayıları 0'dır.
:::

::: proof
$p$'nin sıfır polinomu olmadığını varsayalım. O zaman $p$'nin $m \le n$ gibi bir derecesi vardır ve @thm:rft-at-most-n uyarınca en fazla $m \le n$ farklı kökü vardır. Bu, varsayımla çelişir. Demek ki $p$ sıfır polinomudur.
:::

::: example ex:rft-zero-test
$(x + 1)^2 - (x - 1)^2 - 4x$ ifadesinin, açmadan, sıfır polinomu olduğunu gösterin. Bu polinom 0'dır ya da derecesi en fazla 2'dir. 0, 1 ve 2'deki değerleri $1 - 1 - 0 = 0$, $4 - 0 - 4 = 0$ ve $9 - 1 - 8 = 0$'dır. Yani en az üç kökü vardır, bu da 2'den fazladır ve @cor:rft-zero uyarınca polinom 0'dır. Böylece her $x$ için $(x + 1)^2 - (x - 1)^2 = 4x$ olur.
:::

Bu, değerlerle yapılan bir ispattır ve doğrudur. S15, Bölüm 3, değerlerle yapılan bir kontrolün bir açılımı ispatlayamayacağı konusunda uyarmıştı. Fark, denediğimiz sayıların çokluğundadır: burada, polinomun olabilecek en büyük derecesinden daha çok sayı için kontrol ettik.

::: example ex:rft-hundred-roots
Bu sonuç burada kullanılamaz. $(x - 1)(x - 2)(x - 3) \cdots (x - 100)$ polinomunun $1, 2, \ldots, 100$ olmak üzere 100 kökü vardır ve sıfır polinomu değildir: 0'daki değeri $100 \cdot 99 \cdots 1$'dir ve bu 0 değildir. Çelişki yoktur, çünkü derecesi 100'dür. Çok sayıda kök tek başına hiçbir şey ispatlamaz: dereceden daha fazla köke ihtiyacımız vardır.
:::

::: pitfall pit:rft-exactly-n
Teorem “en fazla $n$ kök” der, “tam $n$ kök” demez. $x^3 + x$ üçüncü dereceden polinomunun tek bir gerçek kökü vardır, $x^2 + 1$ ikinci dereceden polinomunun hiç kökü yoktur. Derecesi $n$ olan bir polinomun $n$'den az kökü olabilir, bu yüzden $n$'den az kök içeren bir liste eksiksiz olabilir. Ama $n$ kök bulduğunuzda başka kök yoktur.
:::

::: check chk:rft-at-most-n
1. Derecesi 6 olan bir polinomun kaç kökü olabilir? Derecesi 6 olan ve hiç kökü olmayan bir polinom verin.
2. $x^3 - 4x$ polinomunun bütün köklerini bulun. Neden başka kök yoktur?
3. $p$ polinomu 0'dır ya da derecesi en fazla 3'tür ve $p(1) = p(2) = p(3) = p(4) = 0$. $p$ nedir?
4. $y = 7$ doğrusu üçüncü dereceden bir polinomun grafiğiyle dört kez kesişebilir mi? Açıklayın.
:::
