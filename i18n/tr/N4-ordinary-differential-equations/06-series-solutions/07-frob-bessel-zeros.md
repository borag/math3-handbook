---
title: Bessel fonksiyonlarının sıfırları ve büyüklüğü
source: content/N4-ordinary-differential-equations/06-series-solutions/07-frob-bessel-zeros.md
source_hash: "a636ad01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$J_\nu$ fonksiyonunun pozitif sıfırları, bir davulun seslerini ve bir borudaki dalgaların modlarını belirler. Bu kısım, bu sıfırların sonsuz tane olduğunu, komşu mertebelerin sıfırlarının sırayla geldiğini ve sıfırların birbirinden ne kadar uzak olduğunu gösterir. Ayrıca $J_\nu$ fonksiyonunun büyük $x$ için biçimini verir ve bunu davul için kullanır.

## Sonsuz tane sıfır

Bessel denklemindeki $x y'$ terimi yok edilebilir. @exr:lvar-normal-form gereğince $u = \sqrt{x} \, J_\nu(x)$ fonksiyonu şu denklemi çözer:
$$ u'' + \Big( 1 + \frac{\frac14 - \nu^2}{x^2} \Big) u = 0 , \qquad x > 0 . $$ {#eq:frob-bessel-normal}
$\sqrt{x}$ çarpanının sıfırı yoktur, bu yüzden $u$ ile $J_\nu$ aynı pozitif sıfırlara sahiptir. Büyük $x$ için katsayı $1$'e yakındır ve denklem, çözümleri $\sin(x - \varphi)$ olan $u'' + u = 0$ denklemine yakındır. Bu çözümlerin sıfırları arasındaki uzaklık $\pi$'dir. Bölüm 8'de ispatlanan Sturm karşılaştırma teoremi bunu kesinleştirir:

> $u'' + Q_1 u = 0$ ve $v'' + Q_2 v = 0$ denklemleri bir aralıkta verilsin; $Q_1$ ile $Q_2$ sürekli ve $Q_2 \ge Q_1$ olsun ve $u$, $a < b$ noktalarında sıfırı olan, $0$ olmayan bir çözüm olsun. O zaman her $v$ çözümünün $[a, b]$ içinde bir sıfırı vardır.

Demek ki daha büyük bir katsayı daha çok salınım demektir. @eq:frob-bessel-normal için $0 < \kappa < 1$ olsun ve $X$'i, $x \ge X$ için $1 + (\frac14 - \nu^2)/x^2 \ge \kappa^2$ olacak kadar büyük seçin. $\sin(\kappa(x - a))$ fonksiyonu $v'' + \kappa^2 v = 0$ denklemini çözer ve $a$ ile $a + \pi/\kappa$ sıfırlarına sahiptir. Her $a \ge X$ için $Q_1 = \kappa^2$ ile karşılaştırma teoremi, $u$'nun $[a, a + \pi/\kappa]$ içinde bir sıfırını verir. Dolayısıyla $J_\nu$ fonksiyonunun sonsuz tane pozitif sıfırı vardır: $j_{\nu,1} < j_{\nu,2} < \cdots$. Büyük $k$ için bunlar arasındaki uzaklık, her $\kappa < 1$ için en çok $\pi/\kappa$'dır.

Karşılaştırmayı öbür yönde yapmak bir alt sınır verir. $\nu > \frac12$ ise @eq:frob-bessel-normal denkleminin katsayısı $1$'den küçüktür ve $u$'nun iki sıfırı arasında, her $a$ için $\sin(x - a)$ fonksiyonunun bir sıfırı vardır. Yani $J_\nu$ fonksiyonunun ardışık sıfırları birbirinden en az $\pi$ uzaktadır. $0 \le \nu < \frac12$ ise rolleri değiştirilmiş aynı akıl yürütme, bunların birbirinden en çok $\pi$ uzakta olduğunu gösterir. $\nu = \frac12$ için uzaklık, @prop:frob-bessel-half gereğince tam olarak $\pi$'dir. Her durumda uzaklık $\pi$'ye yakınsar.

## Sıfırlar sırayla gelir

::: example ex:frob-interlace (Sıfırların iç içe geçmesi)
$\nu \ge 0$ için $J_\nu$ fonksiyonunun ardışık iki pozitif sıfırı arasında $J_{\nu + 1}$ fonksiyonunun tek bir sıfırı vardır. @eq:frob-bessel-derivative gereğince $(x^{-\nu} J_\nu)' = -x^{-\nu} J_{\nu+1}$ olur. $a < b$, $J_\nu$ fonksiyonunun ardışık sıfırları ise bunlar $x^{-\nu} J_\nu$ fonksiyonunun da sıfırlarıdır. Rolle teoremi gereğince türevinin $(a, b)$ içinde bir sıfırı vardır ve bu, $J_{\nu + 1}$ fonksiyonunun bir sıfırıdır. Aynı şekilde $(x^{\nu+1} J_{\nu+1})' = x^{\nu+1} J_\nu$ eşitliği, $J_{\nu + 1}$ fonksiyonunun iki sıfırı arasında $J_\nu$ fonksiyonunun bir sıfırını verir. $J_{\nu+1}$ fonksiyonunun $(a, b)$ içinde iki sıfırı olsaydı, bunların arasında $J_\nu$ fonksiyonunun bir sıfırı olurdu, ama böyle bir sıfır yoktur. Son olarak $J_{\nu+1}$ fonksiyonunun $(0, j_{\nu,1})$ içinde sıfırı yoktur: böyle bir $c$ sıfırı, $x^{\nu+1} J_{\nu+1}$ fonksiyonuna $[0, c]$ üzerinde uygulanan Rolle teoremiyle, $J_\nu$ fonksiyonunun $(0, c)$ içinde bir sıfırını verirdi.
:::

İlk sıfırlar, @alg:frob-bessel içindeki `BesselJ` fonksiyonuyla ikiye bölme yöntemi kullanılarak hesaplanmıştır ve tabloda verilmiştir. Örneğin ispatladığı gibi, her sütunun sayıları bir sonraki sütununkilerle sırayla gelir.

| $k$ | $j_{0,k}$ | $j_{1,k}$ | $j_{2,k}$ | $j_{3,k}$ |
|---|---|---|---|---|
| 1 | 2.40483 | 3.83171 | 5.13562 | 6.38016 |
| 2 | 5.52008 | 7.01559 | 8.41724 | 9.76102 |
| 3 | 8.65373 | 10.17347 | 11.61984 | 13.01520 |
| 4 | 11.79153 | 13.32369 | 14.79595 | 16.22347 |

## Büyük $x$ için büyüklük

Karşılaştırma teoremi sıfırların aralığını verir ama konumlarını vermez. Konum için büyük $x$'te $J_\nu$ fonksiyonunun fazı gerekir. Bu faz, $J_\nu$ için bir integral formülünden ve N23'teki yöntemlerden gelir. Sonucu olduğu gibi yazıyoruz [@olver2026, 10.17.3]: $x \to \infty$ iken
$$ J_\nu(x) = \sqrt{\frac{2}{\pi x}} \Big( \cos\Big( x - \frac{\nu\pi}{2} - \frac{\pi}{4} \Big) + O\Big( \frac1x \Big) \Big) , $$ {#eq:frob-bessel-asymptotic}
ve $Y_\nu$ aynı biçime sahiptir, yalnız $\cos$ yerine $\sin$ gelir. $\nu = \frac12$ için bu eşitlik, @prop:frob-bessel-half gereğince kesindir. $\sqrt{2/(\pi x)}$ genliği, @eq:frob-bessel-normal denkleminin öngördüğü genliktir: $u = \sqrt{x} J_\nu$, sabit genlikli olarak $u'' + u = 0$ denkleminin bir çözümüne yakındır. @fig:frob-bessel-asymptotic, $J_0$ fonksiyonunu bu biçimle karşılaştırır.

::: figure fig:frob-bessel-asymptotic {fig=n4-frob-bessel-asymptotic width=1.0}
Solda: $0 < x \le 12$ için $J_0$ (sürekli çizgi) ve $\sqrt{2/(\pi x)} \cos(x - \pi/4)$ (kesikli çizgi). İki eğri yalnızca $x < 3$ için gözle görülür biçimde ayrılır. Sağda: $3 \le x \le 30$ için ikisinin farkı. Fark $x \ge 10$ için en çok $0.0025$, $x \ge 25$ için en çok $0.0007$'dir ve $x^{-3/2}$ gibi azalır. Bu, @eq:frob-bessel-asymptotic içindeki $O(1/x)$ teriminin $\sqrt{2/(\pi x)}$ ile çarpımının büyüklüğüdür.
:::

@eq:frob-bessel-asymptotic içindeki kosinüsün sıfırları şu yaklaşımı verir:
$$ j_{\nu,k} \approx \Big( k + \frac{\nu}{2} - \frac14 \Big) \pi . $$
$\nu = 0$ için bu yaklaşım $2.356$, $5.498$, $8.639$, $11.781$ değerlerini verir. Tablodaki değerler ise $2.405$, $5.520$, $8.654$, $11.792$'dir. Hata $1/k$ gibi azalır.

## Titreşen davul

Davul, yarıçapı $a$ olan bir daire üzerine gerilmiş ve kenarından sabitlenmiş bir zardır. Kutupsal koordinatlarda yer değiştirmesi $w(r, \theta, t)$, $w_{tt} = c^2 \Delta w$ dalga denklemini sağlar. Burada
$$ \Delta w = w_{rr} + \frac{1}{r} w_r + \frac{1}{r^2} w_{\theta\theta} $$
kutupsal koordinatlarda Laplace operatörüdür ve $r = a$ için $w = 0$ olur. Tek bir $\omega$ frekansına sahip, bir $n \ge 0$ tam sayısı için $w = R(r) \cos(n\theta) \cos(\omega t)$ biçiminde titreşimler arıyoruz. O zaman dalga denklemi şuna dönüşür:
$$ R'' + \frac{1}{r} R' + \Big( \frac{\omega^2}{c^2} - \frac{n^2}{r^2} \Big) R = 0 . $$
$x = \omega r / c$ ile bu, $n$ mertebeli Bessel denklemidir. Çözümün merkezde sınırlı olması gerekir, bu da $Y_n$ fonksiyonunu dışarıda bırakır. Bu yüzden bir çarpan farkıyla $R(r) = J_n(\omega r/c)$ olur. Kenar koşulu $J_n(\omega a/c) = 0$ yalnızca şu frekanslara izin verir:
$$ \omega_{n,k} = \frac{c}{a} \, j_{n,k} , \qquad n \ge 0 , \quad k \ge 1 . $$
Bir telde frekanslar, en düşük frekansın $1, 2, 3, \dots$ katıdır ve sesin belirli bir perdesi vardır. Davulda ise en düşük frekansın $j_{n,k}/j_{0,1}$ katıdır, yani $1$, $1.593$, $2.136$, $2.295$, $2.653$, $2.917$ ve böyle devam eder. Bunlar tam sayı değildir. Bir davulun sesinin bir telden farklı olmasının nedeni budur. Zarın durgun kaldığı düğüm çizgileri, $l < k$ olmak üzere $r = a \, j_{n,l}/j_{n,k}$ çemberleri ve $\cos(n\theta) = 0$ olan $2n$ ışındır. @fig:frob-opening modlardan üçünü gösteriyor.

::: check chk:frob-bessel-zeros
1. $J_1$ fonksiyonunun ardışık sıfırlarının birbirinden en az $\pi$ uzak olduğunu gösterin ve bunu tabloda kontrol edin.
2. @eq:frob-bessel-asymptotic ile $J_0(100)$ değerini ve $j_{1,10}$ sıfırını tahmin edin.
3. Bir davulun en düşük frekansı $100$ Hz'dir. $(1, 1)$ ve $(0, 2)$ modlarının frekanslarını bulun.
:::
