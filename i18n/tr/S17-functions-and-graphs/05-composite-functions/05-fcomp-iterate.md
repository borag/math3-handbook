---
title: "Yinelemeler ve sabit noktalar"
source: content/S17-functions-and-graphs/05-composite-functions/05-fcomp-iterate.md
source_hash: "2cbcef88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine, kendisinin kopyalarıyla bir sıra oluşturabilir. O zaman her kopyanın çıktısı bir sonraki kopyaya girer. Bir hesap makinesi bunu gösterir: bir sayı yazın ve karekök düğmesine tekrar tekrar basın. Bu kısımda böyle sıraları inceliyoruz.

## Yinelemeler

::: definition def:fcomp-iterate (Yinelemeler)
$f$ bir fonksiyon olsun. $f^1 = f$ alalım ve her $n \ge 1$ için $f^{n + 1} = f \circ f^n$ olsun. $f^n$ fonksiyonuna $f$'nin $n$. yinelemesi denir. Ayrıca $f^0 = \mathrm{id}$ alırız.
:::

Böylece $f^2 = f \circ f$ ve $f^3 = f \circ f \circ f$ olur. $f^n(x)$, $f$ makinesinin $x$ girdisi üzerinde $n$ kez çalıştırılmasının sonucudur. $f$'nin $x_0$ başlangıç değerindeki **yineleme**leri, $x_{n + 1} = f(x_n)$ olacak biçimde $x_0, x_1, x_2, \dots$ listesini oluşturur. O zaman $x_n = f^n(x_0)$ olur.

::: example ex:fcomp-iterates (Doğrusal bir fonksiyonun yinelemeleri)
$f(x) = 2x + 1$ olsun. O zaman $f^2(x) = 2(2x + 1) + 1 = 4x + 3$ ve $f^3(x) = 2(4x + 3) + 1 = 8x + 7$ olur. $x_0 = 0$ için yinelemeler $0, 1, 3, 7, 15, \dots$ biçimindedir. Bunların her biri 2'nin bir kuvvetinden bir eksiktir: $f^n(0) = 2^n - 1$.
:::

::: pitfall pit:fcomp-iterate-power (Yineleme kuvvet değildir)
Bu kitapta $f^2(x)$, $f(f(x))$ demektir. $\big(f(x)\big)^2$ demek değildir. $f(x) = 2x + 1$ için $f^2(x) = 4x + 3$ olur, ama $\big(f(x)\big)^2 = 4x^2 + 4x + 1$ olur. $x = 1$ iken birincisi 7, ikincisi 9'dur. Dikkat: lise ders kitaplarında $f^2(x)$ çoğu zaman $\big(f(x)\big)^2$ demektir. Biz kareyi her zaman parantezle yazarız.
:::

## Sabit noktalar

::: definition def:fcomp-fixed (Sabit nokta)
$f$'nin tanım kümesindeki bir $p$ sayısı, $f(p) = p$ olduğunda $f$'nin bir sabit noktasıdır.
:::

$f$'nin **sabit nokta**ları, makinenin değiştirmediği girdilerdir. $p$ bir sabit noktaysa $f^2(p) = f(f(p)) = f(p) = p$ olur ve aynı biçimde her $n$ için $f^n(p) = p$ olur. Yani bir sabit noktadan başlayan yinelemeler orada kalır.

::: proposition prop:fcomp-fixed-graph (Grafikte sabit noktalar)
Bir $p$ sayısı, ancak ve ancak $(p, p)$ noktası $f$'nin grafiği üzerindeyse $f$'nin sabit noktasıdır. Yani $f$'nin sabit noktaları, $f$'nin grafiğinin $y = x$ doğrusuyla kesiştiği noktaların birinci koordinatlarıdır.
:::

::: proof
$(p, p)$ noktası, ancak ve ancak $p$ sayısı $f$'nin tanım kümesinde ve $f(p) = p$ ise $f$'nin grafiği üzerindedir. $y = x$ doğrusunun noktaları da tam olarak $(p, p)$ noktalarıdır.
:::

Sabit noktaları cebirle bulmak için $f(x) = x$ denklemini çözün. $f(x) = x^2$ için bu $x^2 - x = 0$ verir, yani sabit noktalar 0 ve 1'dir. $f(x) = x + 1$ için sabit nokta yoktur: $y = x + 1$ doğrusu $y = x$ doğrusuna paraleldir.

## Doğrusal bir fonksiyonun yinelemeleri

Doğrusal fonksiyonlarda her yinelemeyi tek bir formülle yazabiliriz. Sabit nokta, formülün merkezidir.

::: theorem thm:fcomp-linear-iterate (Doğrusal bir fonksiyonun yinelemeleri)
$a \ne 1$ olmak üzere $f(x) = ax + b$ olsun ve $p = \frac{b}{1 - a}$ alalım. O zaman $p$, $f$'nin tek sabit noktasıdır ve her $x$ ve her $n \ge 1$ için
$$ f^n(x) - p = a^n (x - p). $$
:::

::: proof
$ax + b = x$ denklemi $(1 - a)x = b$ denklemiyle aynıdır. $a \ne 1$ olduğundan bunun tek bir çözümü vardır: $x = \frac{b}{1 - a} = p$. Yani $p$ tek sabit noktadır ve $ap + b = p$ olur.

Şimdi $f(x) = ax + b$ ifadesinden $p = ap + b$ ifadesini çıkaralım. Bu, her $x$ için $f(x) - p = a(x - p)$ verir. Bu, $n = 1$ için formüldür. Formülün bir $n \ge 1$ için doğru olduğunu varsayalım. $n = 1$ durumunu $f^n(x)$ sayısına uygulayalım:
$$ f^{n + 1}(x) - p = f\big(f^n(x)\big) - p = a\big(f^n(x) - p\big) = a \cdot a^n (x - p) = a^{n + 1}(x - p). $$
Yani formül $n + 1$ için de doğrudur. Tümevarımla her $n \ge 1$ için doğrudur.
:::

Teorem, $f$'nin her çalışmasının $p$'ye olan uzaklığı $|a|$ ile çarptığını söyler. $|a| < 1$ için uzaklık küçülür ve yinelemeler $p$'ye giderek yaklaşır. $|a| > 1$ için uzaklık büyür ve yinelemeler, $p$'den başlamadıkları sürece $p$'den uzaklaşır. $a = -1$ için uzaklık değişmez ve yinelemeler $x_0$ ile $2p - x_0$ arasında gidip gelir. $a < 0$ için $x_n - p$ değerinin işareti her adımda değişir, bu yüzden yinelemeler $p$'nin bir yanından öbür yanına sıçrar. @ex:fcomp-iterates örneğinde $a = 2$ ve $p = -1$'dir ve gerçekten $f^n(0) + 1 = 2^n$ olur.

::: example ex:fcomp-tank (Bir su deposu)
Bir depoda 100 litre su var. Her gün suyun yarısı kullanılıyor, sonra 10 litre ekleniyor. $n$ gün sonra depoda ne kadar su vardır?

Litre cinsinden $w$ miktarı, $f(w) = \frac w2 + 10$ makinesiyle değişir. Burada $a = \frac12$ ve $b = 10$ olduğundan $p = \frac{10}{1/2} = 20$ olur. @thm:fcomp-linear-iterate gereği $f^n(100) - 20 = \frac{80}{2^n}$ olur, yani $n$ gün sonra depoda $20 + \frac{80}{2^n}$ litre su vardır. Miktarlar 60, 40, 30, 25, 22.5 diye gider. Uzun vadede depoda yaklaşık 20 litre su kalır. 20 litre suyu olan bir depo 20'de kalır: 10 litre kullanılır, sonra 10 litre eklenir.
:::

## Örümcek ağı şemaları

Örümcek ağı şeması, yinelemeleri grafik üzerinde gösterir. $f$'nin grafiğini ve $y = x$ doğrusunu çizin. Doğru üzerindeki $(x_0, x_0)$ noktasından başlayın. Düşey olarak $f$'nin grafiğine gidin. $x_1 = f(x_0)$ olduğundan bu, $(x_0, x_1)$ noktasını verir. Yatay olarak $y = x$ doğrusuna gidin. Bu, $(x_1, x_1)$ noktasını verir. Tekrarlayın: düşey olarak grafiğe, yatay olarak doğruya. @fig:fcomp-cobweb içinde iki böyle yol görülüyor.

::: figure fig:fcomp-cobweb {fig=s17-fcomp-cobweb width=0.7}
$f(x) = \frac x2 + 1$ fonksiyonunun örümcek ağı şeması ve $y = x$ doğrusu (noktalı). $x_0 = 6$ için yinelemeler $6, 4, 3, 2.5, \dots$, $x_0 = -2$ için $-2, 0, 1, 1.5, \dots$ biçimindedir. İki yol da $(2, 2)$ sabit noktasına yaklaşır.
:::

Orada fonksiyon $f(x) = \frac x2 + 1$ ve sabit nokta $p = 2$'dir. Yolun adımları giderek kısalır, çünkü her adım 2'ye olan uzaklığı $\frac12$ ile çarpar. @fig:fcomp-away iki başka durumu gösteriyor. (a) resminde $f(x) = 2x - 2$ fonksiyonunun sabit noktası 2'dir ve 2.5'ten başlayan yol uzaklaşır. (b) resminde $f(x) = -\frac x2 + 3$ fonksiyonunun sabit noktası 2'dir ve 4'ten başlayan yol bir yandan öbür yana sıçrar ve kare biçimli bir spiralle 2'ye yaklaşır.

::: figure fig:fcomp-away {fig=s17-fcomp-away width=1}
(a) $f(x) = 2x - 2$: $x_0 = 2.5$ için $2.5, 3, 4, 6$ yinelemeleri 2 sabit noktasından uzaklaşır. (b) $f(x) = -\frac x2 + 3$: $x_0 = 4$ için $4, 1, 2.5, 1.75, 2.125, \dots$ yinelemeleri 2 sabit noktasının iki yanında dönüşümlü olarak yer alır ve ona yaklaşır.
:::

## Kök bulan bir makine

Yinelemeler sayıları hesaplayabilir. $x > 0$ için $f(x) = \frac12\left(x + \frac2x\right)$ alın. Bir sabit nokta $x = \frac12\left(x + \frac2x\right)$ eşitliğini sağlar, yani $2x = x + \frac2x$, $x = \frac2x$ ve $x^2 = 2$ olur. Tek pozitif sabit nokta $\sqrt 2$'dir. $x_0 = 1$ için yinelemeler şöyledir:
$$ 1, \quad 1.5, \quad 1.41666\dots, \quad 1.4142156\dots, \quad 1.41421356\dots $$
Bunların sonuncusu, gösterilen bütün rakamlarda $\sqrt 2 = 1.41421356\dots$ ile uyuşur. Burada $f$ doğrusal değildir, ama yinelemeler sabit noktaya hızla yaklaşır. @exr:fcomp-heron alıştırmasında bunun nedenini açıklayacaksınız.

::: check chk:fcomp-iterate
1. $f(x) = 3 - x$ olsun. $f^2(x)$ ve $f^{100}(5)$ değerlerini bulun.
2. $f(x) = x^2 - 6$ ve $f(x) = \frac x4 + 3$ fonksiyonlarının sabit noktalarını bulun.
3. $f(x) = \frac x3 + 2$ olsun. $p$ sabit noktasını ve $f^n(0)$ için bir formül bulun.
:::
