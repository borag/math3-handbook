---
title: "Bir nokta ve bir doğruyla parabol"
source: content/S24-precalculus/05-focus-directrix/01-fdx-parabola.md
source_hash: "845e4c2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15'te parabol, $y = ax^2$ grafiği ve onun ötelemeleriydi. Bölüm 4'te ise bir koninin kesiti ve bir elips ailesinin limitiydi. Bu iki tanım da bir çanağın odağının nerede olduğunu ve neden var olması gerektiğini söylemez. Bu kısım parabole üçüncü bir tanım verir: bir nokta ve bir doğruyla yapılan tanım. Çanağın ihtiyaç duyduğu tanım budur.

## Bir doğruya uzaklık

$P$ noktasının $\ell$ doğrusuna uzaklığı, $P$'den $\ell$ üzerindeki noktalara olan en kısa uzaklıktır. S16'ya göre bu uzaklık $PD$ uzunluğudur. Burada $D$, $P$'den $\ell$'ye indirilen [[foot-of-perpendicular|dikme ayağıdır]]. $\ell$ üzerindeki her başka $E$ noktası daha uzaktır, çünkü $PE$, $PDE$ dik üçgeninin hipotenüsüdür. Bu uzaklığı $d(P, \ell)$ ile gösteririz.

Yatay bir doğru için uzaklığı hesaplamak kolaydır. $P = (x, y)$ noktasının $y = c$ doğrusuna uzaklığı yüksekliklerin farkı olan $|y - c|$'dir, çünkü dikme ayağı $(x, c)$ noktasıdır. Aynı biçimde $(x, y)$ noktasının dik duran $x = c$ doğrusuna uzaklığı $|x - c|$'dir.

::: pitfall pit:fdx-distance-line (Dik açıyla uzaklık)
Bir noktanın bir doğruya uzaklığı dikme boyunca ölçülür, eğik bir doğru parçası boyunca asla ölçülmez. $(3, 4)$ noktası, $x$ ekseninin $(0, 0)$ noktasına 5 uzaklıktadır ama $x$ eksenine 4 uzaklıktadır.
:::

## Odak ve doğrultman

::: definition def:fdx-parabola (Odak ve doğrultmanla parabol)
$F$ bir nokta, $\ell$ de $F$'den geçmeyen bir doğru olsun. Odağı $F$, **doğrultman**ı $\ell$ olan parabol, şu koşulu sağlayan $P$ noktalarının kümesidir:
$$ PF = d(P, \ell). $$
:::

Demek ki bir nokta, odağa ne kadar uzaksa doğrultmana da o kadar uzaksa parabol üzerindedir. @fig:fdx-definition böyle bir $P$ noktasını ve onun $\ell$ üzerindeki dikme ayağı $D$'yi gösteriyor, böylece $PF = PD$ olur. Parabolün $\ell$'ye en yakın noktası, $F$ ile $F$'den $\ell$'ye indirilen dikmenin ayağının orta noktası olan $V$ noktasıdır. Buna tepe noktası denir. $F$'den geçen ve $\ell$'ye dik olan doğru bir simetri doğrusudur, çünkü bu doğruya göre yansıma $F$'yi ve $\ell$'yi sabit bırakır ve bütün uzaklıkları korur.

::: figure fig:fdx-definition {fig=s24-fdx-definition width=0.7}
Odağı $F = (0, 1)$ ve doğrultmanı $\ell$, yani $y = -1$ doğrusu olan $x^2 = 4y$ parabolü. $P = (2.5, 1.5625)$ noktası için $PF = PD = 2.5625$ olur. Burada $D$, $P$'den $\ell$'ye indirilen dikmenin ayağıdır. Tepe noktası $V$, $F$ ile $\ell$'nin tam ortasındadır.
:::

Denklemi bulmak için tepe noktasını orijine, odağı $y$ eksenine koyun. Odak $F = (0, f)$ ise doğrultman, $V$'nin öbür tarafında aynı uzaklıktaki $y = -f$ doğrusudur.

::: theorem thm:fdx-parabola-equation (Parabolün denklemi)
$f \neq 0$ olsun. Odağı $(0, f)$ ve doğrultmanı $y = -f$ olan parabol şu eğridir:
$$ x^2 = 4fy, \qquad \text{yani} \qquad y = \frac{x^2}{4f}. $$
:::

::: proof
$P = (x, y)$ için [[distance-formula|uzaklık formülü]] $PF = \sqrt{x^2 + (y - f)^2}$ verir ve $d(P, \ell) = |y + f|$ olur. İkisi de en az 0'dır, bu yüzden ancak ve ancak kareleri eşitse eşittirler:
$$ x^2 + (y - f)^2 = (y + f)^2. $$
İki kareyi açın: $x^2 + y^2 - 2fy + f^2 = y^2 + 2fy + f^2$. İki tarafta $y^2$ ve $f^2$ sadeleşir ve denklem $x^2 = 4fy$ olur. Her adım geri çevrilebilir, bu yüzden $PF = d(P, \ell)$ olan noktalar tam olarak $x^2 = 4fy$ eğrisinin noktalarıdır.
:::

$f > 0$ için parabol yukarı doğru, odağa doğru açılır. $f < 0$ için odak tepe noktasının altındadır ve parabol aşağı doğru açılır. $|f|$ sayısı, tepe noktasından odağa ve tepe noktasından doğrultmana olan uzaklıktır. Ona odak uzaklığı diyoruz.

Bu, daha önce bulduğumuzla uyuşur. S15'te @exr:par-focus, $y = x^2$ için $\left(0, \frac{1}{4}\right)$ noktasını ve $y = -\frac{1}{4}$ doğrusunu buldu. Bölüm 4 de @ex:con-parabola-family örneğinde $y^2 = 4fx$ parabolünün $(f, 0)$ odağını, bir elips ailesinin ucu olarak buldu. Çeyrek dönüşle çevrildiğinde @thm:fdx-parabola-equation aynı şeyi söyler: $y^2 = 4fx$ parabolünün odağı $(f, 0)$, doğrultmanı $x = -f$ doğrusudur. Bölüm 4'teki odağın artık elipslere hiç başvurmadan kendi anlamı vardır.

::: example ex:fdx-x-squared ($y = x^2$ parabolü)
Burada $4f = 1$ olduğundan $f = \frac{1}{4}$ olur. Odak $\left(0, \frac{1}{4}\right)$, doğrultman $y = -\frac{1}{4}$ doğrusudur. Bir noktayı kontrol edin, $P = (1, 1)$: $PF = \sqrt{1 + \frac{9}{16}} = \frac{5}{4}$ ve $d(P, \ell) = 1 + \frac{1}{4} = \frac{5}{4}$.
:::

## Her tepe noktası, her açılış yönü

[[vertex-form|Tepe noktası biçimindeki]] bir parabol, $y = ax^2$ parabolünün bir ötelemesidir. Öteleme, odağı ve doğrultmanı eğriyle birlikte taşır.

::: proposition prop:fdx-vertex-form (Tepe noktası biçiminden odak)
$a \neq 0$ olmak üzere $y - k = a(x - h)^2$ parabolünün odağı $\left(h, k + \frac{1}{4a}\right)$, doğrultmanı $y = k - \frac{1}{4a}$ doğrusudur. Odak uzaklığı $\frac{1}{4|a|}$'dir.
:::

::: proof
$y = ax^2$ denklemi, $f = \frac{1}{4a}$ için $x^2 = \frac{1}{a}y = 4fy$ olur. Bu yüzden @thm:fdx-parabola-equation gereğince odağı $(0, f)$, doğrultmanı $y = -f$ doğrusudur. $h$ kadar sağa ve $k$ kadar yukarı öteleme, $y = ax^2$ eğrisini $y - k = a(x - h)^2$ eğrisine götürür. Odağı $(h, k + f)$ noktasına, doğrultmanı $y = k - f$ doğrusuna götürür ve uzaklıkları korur. Bu yüzden ötelenmiş eğrinin odağı ve doğrultmanı da ötelenmiştir.
:::

::: example ex:fdx-complete (Önce tam kareye tamamlayın)
$y = 2x^2 - 8x + 5$ parabolünün odağını ve doğrultmanını bulun. Tam kareye tamamlayın: $y = 2(x^2 - 4x + 4) - 8 + 5 = 2(x - 2)^2 - 3$. Böylece $h = 2$, $k = -3$ ve $a = 2$ olur, $\frac{1}{4a} = \frac{1}{8}$ eder. Odak $\left(2, -\frac{23}{8}\right)$, doğrultman $y = -\frac{25}{8}$ doğrusudur. Odak tepe noktasının yalnızca $\frac{1}{8}$ yukarısındadır: dar bir parabolün odağı tepe noktasına yakındır.
:::

::: example ex:fdx-from-focus (Odaktan ve doğrultmandan)
Odağı $(1, 2)$ ve doğrultmanı $y = -2$ olan parabolü bulun. Tepe noktası ikisinin tam ortasında, $(1, 0)$ noktasındadır ve odak onun $f = 2$ yukarısındadır. Böylece parabol $(x - 1)^2 = 8y$ olur. Ya da doğrudan: $(x - 1)^2 + (y - 2)^2 = (y + 2)^2$ denkleminde $y$'nin kareleri sadeleşince $(x - 1)^2 = 8y$ çıkar.
:::

Odaktan geçen ve doğrultmana paralel olan kirişin uzunluğu basittir. $f > 0$ için $x^2 = 4fy$ üzerinde $y = f$ alın: o zaman $x^2 = 4f^2$ ve $x = \pm 2f$ olur. Demek ki bu kirişin uzunluğu $4f$'tir, yani odağın doğrultmana uzaklığının iki katıdır. Bu kiriş, hızlı bir çizim için iki nokta daha verir: tepe noktasını, odakla aynı hizadaki $(\pm 2f, f)$ noktalarını çizin ve eğriyi bu üç noktadan geçirin.

::: pitfall pit:fdx-focal-distance (Odak uzaklığı $a$ değildir)
$y = ax^2$ için odak uzaklığı $\frac{1}{4a}$'dir, $a$ değil. Büyük bir $a$, odağı tepe noktasının yakınında olan dar bir parabol verir. Küçük bir $a$ ise odağı uzakta olan geniş bir parabol verir. $y = \frac{x^2}{100}$ için odak tepe noktasının 25 birim yukarısındadır.
:::

::: check chk:fdx-parabola
1. $x^2 = 20y$ ve $y^2 = 6x$ parabollerinin odağını ve doğrultmanını bulun.
2. Odağı $(0, -2)$ ve doğrultmanı $y = 2$ olan parabolü bulun.
3. $y = -x^2 + 2x$ parabolünün odağını ve doğrultmanını bulun.
4. $x^2 = 4y$ parabolünün $(6, 9)$ noktasının odağa ve doğrultmana eşit uzaklıkta olduğunu kontrol edin.
:::
