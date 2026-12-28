---
title: Düzgün çokgenler
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/04-polygons.md
source_hash: "1ae87cd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim kökler, merkezi $0$ olan ve bir köşesi $1$ noktasında bulunan düzgün çokgenleri verir. Bir çizimdeki düzgün çokgenin merkezi herhangi bir yerde olabilir ve çokgen istenen yönde döndürülmüş olabilir. Karmaşık sayılar bu durumu bir çıkarma ve bir çarpmayla ele alır.

## Merkezi ve bir köşesi verilen çokgen

$n$ kenarlı düzgün bir çokgenin merkezi $c$, bir köşesi $v$ olsun. Düzlemi $-c$ kadar öteleyin: merkez $0$'a, köşe $v - c$'ye gider. Şimdi köşeler $(v - c)^n$ sayısının $n$. dereceden kökleridir ve @thm:uni-nth-roots gereğince bunlar $(v - c)\,\omega^k$ sayılarıdır. $c$ kadar geri öteleyin. Çokgenin köşeleri, saat yönünün tersi sırasıyla, şunlardır:
$$ c + (v - c)\,\omega^k, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-polygon}

::: example ex:uni-square-centre
Bir karenin merkezi $c = 1 + i$ ve bir köşesi $3 + i$ noktasıdır. Öbür köşelerini bulun.

Burada $n = 4$, $\omega = i$ ve $v - c = 2$ olur. @eq:uni-polygon gereğince köşeler $1 + i + 2i^k$ sayılarıdır:
$$ 3 + i, \qquad 1 + 3i, \qquad -1 + i, \qquad 1 - i. $$
Merkezden bir köşeye giden her ok, kendinden önceki okun $90^\circ$ döndürülmüş hâlidir, yani $i$ ile çarpılmış hâlidir (@fig:unity-square-centre).
:::

::: figure fig:unity-square-centre {fig=s23-unity-square-centre width=0.5}
Merkezi $c = 1 + i$ ve bir köşesi $3 + i$ olan kare. $c$ noktasından sonraki köşeye giden ok, $c$ noktasından $3 + i$ noktasına giden okun $i$ ile çarpılmış hâlidir.
:::

## Dönen kenarlar

$n$ kenarlı düzgün bir çokgenin çevresinde saat yönünün tersine yürüyün. Her köşede aynı açıyla sola dönersiniz ve $n$ dönüşten sonra yine ilk yöne bakarsınız. Demek ki her dönüş $\frac{2\pi}{n}$ kadardır ve ok olarak her kenar, kendinden önceki kenarın $\omega$ ile çarpılmış hâlidir. Saat yönünün tersi sırasıyla $a_0, a_1, \dots, a_{n - 1}$ köşeleri için şu eşitlik geçerlidir:
$$ a_{k + 1} - a_k = \omega\,(a_k - a_{k - 1}). $$
Üçgen için bu kural, tek bir denklemle yapılan bir test verir.

::: proposition prop:uni-equilateral (Eşkenar üçgenler)
$a$ ve $b$ farklı karmaşık sayılar, $c$ bir karmaşık sayı olsun ve $\omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}$ olsun. Köşeleri saat yönünün tersi sırasıyla $a$, $b$, $c$ olan üçgen, ancak ve ancak şu eşitlik sağlanırsa eşkenardır:
$$ a + \omega b + \omega^2 c = 0. $$ {#eq:uni-equilateral}
:::

::: proof
Önce ancak ve ancak $c - b = \omega\,(b - a)$ ise üçgenin eşkenar ve saat yönünün tersi sıralı olduğunu gösterelim. Üçgen eşkenar ve saat yönünün tersi sıralıysa, $b$ köşesinde $a$ noktasından gelen yürüyüş $\frac{2\pi}{3}$ kadar sola döner (@fig:unity-equilateral) ve kenarların uzunlukları eşittir. Bu yüzden $c - b$, $b - a$ okunun $\frac{2\pi}{3}$ döndürülmüş hâlidir, yani $\omega\,(b - a)$ olur. Tersine, $c - b = \omega\,(b - a)$ olsun. O zaman $|c - b| = |b - a|$ olur ve yürüyüş $b$ köşesinde sola döner. @thm:uni-sum-zero gereğince $1 + \omega = -\omega^2$ olduğundan şunu buluruz:
$$ a - c = -(b - a) - (c - b) = -(1 + \omega)(b - a) = \omega^2\,(b - a), $$
ve $|a - c| = |b - a|$ eşitliği de sağlanır. Böylece üç kenar da eşittir.

İkinci olarak, $c - b = \omega\,(b - a)$ eşitliği $\omega a - (1 + \omega)\,b + c = 0$ ile aynıdır, yani $\omega a + \omega^2 b + c = 0$ olur. $\omega^2 \ne 0$ ile çarpın ve $\omega^3 = 1$ ile $\omega^4 = \omega$ eşitliklerini kullanın: bu, $a + \omega b + \omega^2 c = 0$ olur.
:::

::: lean prop:uni-equilateral
:::

::: figure fig:unity-equilateral {fig=s23-unity-equilateral width=0.55}
Köşeleri saat yönünün tersi sırasıyla $a$, $b$, $c$ olan bir eşkenar üçgen. Her köşede yürüyüş $\frac{2\pi}{3}$ kadar sola döner, bu yüzden her kenar, kendinden önceki kenarın $\omega$ ile çarpılmış hâlidir.
:::

::: example ex:uni-third-vertex
$0$, $2$, $c$ noktaları saat yönünün tersi sırasıyla bir eşkenar üçgen olacak biçimde $c$ noktasını bulun.

@prop:uni-equilateral önermesinin ispatına göre $c = b + \omega\,(b - a)$ olur ve burada $a = 0$, $b = 2$ alınır. Böylece şunu buluruz:
$$ c = 2 + 2\omega = 2 + 2\left(-\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right) = 1 + \sqrt{3}\,i. $$
Kenarı $2$ olan bir eşkenar üçgenin yüksekliği $\sqrt{3}$ olduğundan sonuç uyuyor.
:::

::: pitfall pit:uni-orientation (Bir kenarın iki yanında iki üçgen)
$a$ noktasından $b$ noktasına giden kenarı olan iki eşkenar üçgen vardır: $ab$ doğrusunun iki yanında birer tane. $c = b + \omega\,(b - a)$ formülü, $a$ noktasından $b$ noktasına giden okun solundaki üçgeni verir ve bu üçgende $a$, $b$, $c$ saat yönünün tersi sıralıdır. Öbürü $c' = b + \overline{\omega}\,(b - a)$ olur. @eq:uni-equilateral ile yapılan bir test köşeleri saat yönünün tersi sırasıyla almalıdır. Köşeler saat yönünde sıralanmışsa $a + \omega c + \omega^2 b = 0$ denklemini kullanın.
:::

## Düzgün beşgen

@eq:uni-cos72 eşitliğindeki $\cos 72^\circ$ değeri, birim çembere çizilmiş düzgün beşgenin kenarını verir.

::: example ex:uni-pentagon-side
$\omega = \cos 72^\circ + i\sin 72^\circ$ olsun ve $s = |1 - \omega|$, beşinci dereceden birim köklerin oluşturduğu düzgün beşgenin kenarı olsun. O zaman şu eşitlik geçerlidir:
$$ s^2 = (1 - \omega)(1 - \overline{\omega}) = 1 - (\omega + \overline{\omega}) + \omega\overline{\omega} = 2 - 2\cos 72^\circ = 2 - \frac{\sqrt{5} - 1}{2} = \frac{5 - \sqrt{5}}{2}. $$
Böylece $s = \sqrt{\frac{5 - \sqrt{5}}{2}} \approx 1.176$ olur (@fig:unity-pentagon).
:::

::: figure fig:unity-pentagon {fig=s23-unity-pentagon width=0.5}
Beşinci dereceden birim köklerin oluşturduğu düzgün beşgen. $\omega$ noktasından gerçek eksene indirilen dikmenin ayağı $\cos 72^\circ = \frac{\sqrt{5} - 1}{4}$ noktasındadır ve kenar $s = \sqrt{(5 - \sqrt{5})/2}$ olur.
:::

::: remark rem:uni-construct (Cetvel ve pergel)
$\frac{\sqrt{5} - 1}{4}$ sayısı, doğal sayılardan dört işlem ve bir karekökle elde edilir. Bu türden uzunluklar bir cetvel ve bir pergelle çizilebilir. Bu yüzden düzgün beşgen bu araçlarla çizilebilir: gerçek eksen üzerinde $\cos 72^\circ$ noktasını işaretleyin ve birim çembere kadar yukarı çıkın. Gauss öğrenciyken, 1798'den önce, $\cos\frac{2\pi}{17}$ değerinin de yalnızca karekök gerektirdiğini buldu. Böylece 17 kenarlı düzgün çokgen de çizilebilir [@oconnor1996b]. 7 gibi başka kenar sayıları için bu yapılamaz [@stillwell2010]. Bunun ispatı, sonraki bir cildin cebirini gerektirir.
:::

::: check chk:uni-polygons
1. Bir karenin merkezi $0$ ve bir köşesi $1 + 2i$ noktasıdır. Öbür köşelerini bulun.
2. $0$, $2$, $1 + \sqrt{3}\,i$ noktalarının eşkenar üçgen oluşturup oluşturmadığını @eq:uni-equilateral ile test edin.
3. Bir eşkenar üçgenin merkezi $0$ ve bir köşesi $2i$ noktasıdır. Öbür köşelerini bulun.
:::
