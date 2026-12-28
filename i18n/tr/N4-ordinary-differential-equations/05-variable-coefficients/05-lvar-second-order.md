---
title: İkinci mertebeden denklemler
source: content/N4-ordinary-differential-equations/05-variable-coefficients/05-lvar-second-order.md
source_hash: "f3f6b9c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y'' + p(t) y' + q(t) y = 0$ biçimindeki ikinci mertebeden denklemler, değişken katsayılı doğrusal denklemlerin en sık karşılaşılanlarıdır. Bunları çözmek için genel bir yöntem yoktur. Bu kısım işe yarayan iki araç verir: birinci çözümden ikinci bir çözüm bulmak ve Euler ile Cauchy'nin, değişken değiştirmeyle sabit katsayılı denklemlere dönüşen denklemleri.

## Mertebe düşürme

$y_1$ çözümü biliniyorsa, Abel formülü $y_1$ ile herhangi bir ikinci $y_2$ çözümünün Wronskiyenini bir sabit farkıyla verir. $y_1 \ne 0$ olan yerlerde bu Wronskiyen $W = y_1 y_2' - y_1' y_2 = y_1^2 (y_2 / y_1)'$ olur. Bu, $y_2/y_1$ oranı için birinci mertebeden bir denklemdir.

::: proposition prop:lvar-reduction (Mertebe düşürme)
$y_1$, $y'' + p y' + q y = 0$ denkleminin bir çözümü olsun ve $I \subset J$ aralığında sıfırı bulunmasın. $t_0 \in I$ seçin ve $w(t) = \exp\big(-\int_{t_0}^t p\big)$ olsun. O zaman
$$ y_2(t) = y_1(t) \int_{t_0}^t \frac{w(s)}{y_1(s)^2} \, ds $$ {#eq:lvar-reduction}
$I$ üzerinde bir çözümdür ve $W(y_1, y_2) = w$ olur. Bu yüzden $y_1$, $y_2$ ikilisi $I$ üzerinde bir temel sistemdir.
:::

::: proof
$v(t) = \int_{t_0}^t w/y_1^2$ olsun. Bu durumda $y_2 = y_1 v$ ve $v' = w/y_1^2$ olur. $w' = -pw$ olduğundan
$$ v'' = -\frac{p w}{y_1^2} - \frac{2 y_1' w}{y_1^3} = -\Big( p + \frac{2 y_1'}{y_1} \Big) v' . $$
$y_2' = y_1' v + y_1 v'$ ve $y_2'' = y_1'' v + 2 y_1' v' + y_1 v''$ eşitliklerinden şu bulunur:
$$ y_2'' + p y_2' + q y_2 = v \, (y_1'' + p y_1' + q y_1) + y_1 v'' + (2 y_1' + p y_1) v' = 0 . $$
Wronskiyen $y_1 y_2' - y_1' y_2 = y_1^2 v' = w$ olur ve bunun sıfırı yoktur.
:::

$y_1$'den $y_2$'yi bulan bu yola **mertebe düşürme** (reduction of order) diyoruz. Ad, yöntemin başka bir biçiminden gelir: $y = y_1 v$ yerine koyması $v$ için, $v$ terimi içermeyen bir denklem, yani $v'$ için birinci mertebeden bir denklem verir. Sonuç aynıdır.

::: example ex:lvar-legendre-q (Legendre denkleminin ikinci çözümü)
$(0, 1)$ üzerinde $(1 - t^2) y'' - 2t y' + 2y = 0$ denklemi için $y_1 = t$ çözümünü biliyoruz. Burada $p = -2t/(1 - t^2)$ olduğundan $\int p = \ln(1 - t^2)$ olur ve bir sabit çarpan farkıyla $w = 1/(1 - t^2)$ bulunur. O zaman
$$ v' = \frac{1}{t^2 (1 - t^2)} = \frac{1}{t^2} + \frac{1}{1 - t^2} , \qquad v = -\frac1t + \frac12 \ln \frac{1 + t}{1 - t} , $$
ve $y_2 = t v = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1$ olur. Bu, @ex:lvar-legendre örneğindeki $Q_1$ fonksiyonudur. Formül, $y_1 \ne 0$ olan $(0, 1)$ aralığında bulundu, ama $Q_1$ denklemi $(-1, 1)$ aralığının tamamında çözer.
:::

@eq:lvar-reduction içindeki integral burada olduğu gibi çoğu zaman kapalı biçimde bulunabilir, ama her zaman değil. Her durumda yöntem, ikinci çözümün $\int w/y_1^2$ ile aynı türden bir davranış gösterdiğini ortaya koyar. $y_1$'in hızla azaldığı yerde $y_2$ büyür.

## Euler-Cauchy denklemi

$a$ ve $b$ gerçek sabitler olmak üzere şu biçimdeki bir denkleme **Euler-Cauchy denklemi** (Euler-Cauchy equation) denir:
$$ t^2 y'' + a t y' + b y = 0 , \qquad t > 0 , $$ {#eq:lvar-euler-cauchy}
$t \mapsto ct$ ölçeklemesi altında her terim biçimini korur, çünkü $t^k \frac{d^k}{dt^k}$ değişmez. Bu, $y = t^r$ kuvvetini akla getirir. Bu fonksiyon $t^r \big( r(r - 1) + a r + b \big)$ değerini verir. Dolayısıyla $t^r$ ancak ve ancak şu eşitlik sağlanırsa bir çözümdür:
$$ r(r - 1) + a r + b = 0 . $$ {#eq:lvar-indicial}

::: proposition prop:lvar-euler-cauchy (Euler-Cauchy denkleminin çözümleri) {lean="none: the proof needs the solutions for a double root and for complex roots of the characteristic equation, and their linear independence, which this library has not stated yet"}
$r_1$, $r_2$, @eq:lvar-indicial denkleminin kökleri olsun. @eq:lvar-euler-cauchy denkleminin $(0, \infty)$ üzerindeki bir temel sistemi şudur:

1. $r_1 \ne r_2$ gerçek ise $t^{r_1}$, $t^{r_2}$;
2. $r_1 = r_2 = r$ ise $t^{r}$, $t^{r} \ln t$;
3. $r_{1,2} = \alpha \pm i\beta$ ve $\beta \ne 0$ ise $t^{\alpha} \cos(\beta \ln t)$, $t^{\alpha} \sin(\beta \ln t)$.
:::

::: proof
$t = e^s$ ve $u(s) = y(e^s)$ alın. O zaman $u'(s) = t y'(t)$ ve $u''(s) = t^2 y''(t) + t y'(t)$ olur. Bu yüzden $t^2 y'' = u'' - u'$ ve @eq:lvar-euler-cauchy denklemi şu biçime gelir:
$$ u'' + (a - 1) u' + b u = 0 . $$
Karakteristik polinomu $\lambda^2 + (a - 1)\lambda + b$, @eq:lvar-indicial denkleminin polinomudur. @thm:lsys-order-n-basis gereğince üç durumda bir temel sistem sırasıyla $e^{r_1 s}, e^{r_2 s}$, ya da $e^{rs}, s e^{rs}$, ya da $e^{\alpha s}\cos \beta s, e^{\alpha s} \sin \beta s$ olur. $s = \ln t$ ile bunlar listedeki fonksiyonlardır. $u \mapsto y = u \circ \ln$ dönüşümü çözüm uzayları arasında doğrusal ve birebir örten bir dönüşümdür, bu yüzden bağımsız fonksiyonlar bağımsız kalır.
:::

$(-\infty, 0)$ üzerinde $t$ yerine $|t|$ alınarak aynı sonuç geçerlidir. $t = 0$ noktasında baş katsayı $t^2$ sıfırlanır ve çözümler böyle bir noktada neler olabileceğini gösterir. Orada pürüzsüz olabilirler: $t^2 y'' - 2ty' + 2y = 0$ için $t$ ve $t^2$ gibi. Sonsuza ıraksayabilirler: $t^{-1}$ gibi. Ya da sonsuz kez salınabilirler: üçüncü durumdaki gibi. Bölüm 6, düzgün tekil bir noktanın yakınında her denklemin bir Euler-Cauchy denklemine benzediğini gösterir.

::: example ex:lvar-euler-double (Çift kök)
$t^2 y'' - t y' + y = 0$ için @eq:lvar-indicial denklemi $r^2 - 2r + 1 = 0$ olur ve çift katlı kökü $1$'dir. Çözümler $c_1 t + c_2 t \ln t$'dir. $y_1 = t$'den mertebe düşürme aynı sonucu verir: $p = -1/t$, $w = t$, $v' = t / t^2 = 1/t$ ve $y_2 = t \ln t$.
:::

$t^2 y'' + t y' + y = 0$ için kökler $\pm i$'dir. $\cos(\ln t)$ ve $\sin(\ln t)$ çözümleri $\ln t$ cinsinden $2\pi$ periyoduyla salınır. @fig:lvar-euler-cauchy bunları $t$'ye ve $\ln t$'ye göre gösteriyor.

::: figure fig:lvar-euler-cauchy {fig=n4-lvar-euler-cauchy width=0.95}
$t^2 y'' + t y' + y = 0$ denkleminin $\cos(\ln t)$ (sürekli çizgi) ve $\sin(\ln t)$ (kesikli çizgi) çözümleri. Solda: $t \in (0, 1.5]$ üzerinde; $e^{-k\pi}$ ve $e^{-k\pi - \pi/2}$ noktalarındaki sıfırlar $t = 0$'da yığılır. Sağda: aynı fonksiyonlar $\ln t \in [-12, 0.5]$ üzerinde; burada $\cos s$ ve $\sin s$ olurlar. Her iki panelde de iki fonksiyonun sıfırları sırayla gelir.
:::

## İki çözümün sıfırları sırayla gelir

Resim genel bir olguyu gösteriyor. $y_1$, $y_2$, $J$ üzerinde $y'' + p y' + q y = 0$ denkleminin bir temel sistemi olsun. O zaman $J$ içinde $y_1$'in ardışık iki sıfırı arasında $y_2$'nin tek bir sıfırı vardır. $y_1$ ile $y_2$'nin sıfırları iç içe geçer deriz. Bölüm 8 bunu, iki farklı denklemin çözümlerinin sıfırlarını da karşılaştıran Sturm teoremleriyle ispatlar. $\cos$ ve $\sin$ fonksiyonları için bu, sıfırlarının sırayla geldiği bilinen olgudur. @fig:lvar-basis içindeki $\mathrm{Ai}$ ve $\mathrm{Bi}$ için de negatif eksendeki sıfırlar aynı biçimde sırayla gelir.

::: check chk:lvar-second-order
1. $t^2 y'' + 3t y' + y = 0$ denkleminin $(0, \infty)$ üzerindeki bir temel sistemini @prop:lvar-euler-cauchy ile bulun.
2. $y'' - 2y' + y = 0$ denkleminin bir çözümü $e^t$'dir. İkinci bir çözümü mertebe düşürmeyle bulun.
3. Hangi Euler-Cauchy denklemlerinin çözümleri $t^2$ ve $t^3$'tür?
:::
