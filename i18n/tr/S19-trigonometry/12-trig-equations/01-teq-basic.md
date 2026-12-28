---
title: Temel denklemler
source: content/S19-trigonometry/12-trig-equations/01-teq-basic.md
source_hash: "48ec2da8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilinmeyenin sinüsün, kosinüsün ya da tanjantın içinde göründüğü bir denkleme **trigonometrik denklem** denir. $\sin x = 0.3$ ve $\cos 2x = \sin x$ birer trigonometrik denklemdir. Bu kısımda üç temel denklemi çözeceğiz:
$$ \sin x = a , \qquad \cos x = a , \qquad \tan x = a . $$
Bu bölümde $x$ radyan cinsindendir ve $k$ her zaman bir tam sayıyı gösterir: $k = 0, \pm1, \pm2, \ldots$

## Sinüs

Birim çember üzerinde, sinüsü $a$ olan açılar, noktaları $y = a$ doğrusu üzerinde bulunan açılardır. $-1 < a < 1$ için bu doğru çemberi, $y$ eksenine göre birbirinin yansıması olan iki noktada keser. Bunlardan biri $\alpha = \arcsin a$ açısının noktasıdır, öbürü $\pi - \alpha$ açısının noktasıdır. @fig:teq-circle içindeki (a) resmi bu iki noktayı gösterir.

::: figure fig:teq-circle {fig=s19-teq-circle width=0.9}
(a) $y = a$ doğrusu birim çemberi $\alpha$ ve $\pi - \alpha$ açılarının noktalarında keser. (b) $x = a$ doğrusu onu $\beta$ ve $-\beta$ açılarının noktalarında keser.
:::

::: theorem thm:teq-sine ($\sin x = a$ denkleminin bütün çözümleri)
$-1 \le a \le 1$ olsun ve $\alpha = \arcsin a$ olsun. O zaman $\sin x = a$ eşitliği, ancak ve ancak bir $k$ tam sayısı için şu eşitliklerden biri doğru ise sağlanır:
$$ x = \alpha + 2k\pi \qquad \text{ya da} \qquad x = \pi - \alpha + 2k\pi $$ {#eq:teq-sine}
$a > 1$ ya da $a < -1$ ise denklemin çözümü yoktur.
:::

::: proof
@eq:teq-sine içindeki sayılar çözümdür, çünkü $\sin(\pi - \alpha) = \sin\alpha = a$ ve sinüsün periyodu $2\pi$'dir.

Şimdi $x$ herhangi bir çözüm olsun. $y = x - 2k\pi$ sayısı $\left[-\frac{\pi}{2}, \frac{3\pi}{2}\right)$ aralığında kalacak şekilde bir $k$ tam sayısı vardır ve $\sin y = a$ olur. $y \le \frac{\pi}{2}$ ise arksinüsün tanımı gereği $y = \alpha$ olur. $y > \frac{\pi}{2}$ ise $\pi - y$ sayısı $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığındadır ve $\sin(\pi - y) = \sin y = a$ olur. Böylece $\pi - y = \alpha$ ve $y = \pi - \alpha$ bulunur. Her iki durumda da $x = y + 2k\pi$, @eq:teq-sine içindeki biçimdedir.
:::

İki çözüm listesi birlikte denklemin **genel çözüm**ünü oluşturur: $k$ bir tam sayı olmak üzere bütün çözümleri, yalnızca çözümleri verir. Bu çözümlerin kümesine denklemin çözüm kümesi denir.

::: example ex:teq-half ($\sin x = \frac12$ denklemi)
Burada $\alpha = \arcsin\frac12 = \frac{\pi}{6}$ olur. Böylece genel çözüm şudur:
$$ x = \frac{\pi}{6} + 2k\pi \qquad \text{ya da} \qquad x = \frac{5\pi}{6} + 2k\pi . $$
$k = 0$ için $[0, 2\pi)$ aralığındaki iki çözüm olan $\frac{\pi}{6}$ ve $\frac{5\pi}{6}$ bulunur. $k = -1$ için $-\frac{11\pi}{6}$ ve $-\frac{7\pi}{6}$ bulunur.
:::

::: example ex:teq-calculator (Hesap makinesinden bir değer)
$\sin x = 0.3$ denklemini çözün. Hesap makinesi $\alpha = \arcsin 0.3 \approx 0.3047$ verir. Böylece $x \approx 0.3047 + 2k\pi$ ya da $x \approx 2.8369 + 2k\pi$ olur. Derece cinsinden $x \approx 17.46^\circ + 360^\circ k$ ya da $x \approx 162.54^\circ + 360^\circ k$ olur.
:::

::: pitfall pit:teq-one-family (İkinci liste)
Hesap makinesi yalnızca $\alpha$ değerini verir. Orada durursanız $\pi - \alpha + 2k\pi$ çözümlerini kaybedersiniz. Sinüsün ve $y = a$ doğrusunun bir çizimi, $a = \pm1$ olmadıkça her periyotta iki çözüm olduğunu gösterir.
:::

$a = 1$, $a = 0$ ve $a = -1$ için iki liste tek bir liste olarak yazılabilir:
$$ \sin x = 1 \iff x = \frac{\pi}{2} + 2k\pi , \qquad \sin x = 0 \iff x = k\pi , \qquad \sin x = -1 \iff x = -\frac{\pi}{2} + 2k\pi . $$

## Kosinüs

Kosinüsü $a$ olan açıların noktaları $x = a$ doğrusu üzerindedir. Bu doğru düşeydir ve çember üzerindeki iki noktası, @fig:teq-circle (b) içindeki gibi, $x$ eksenine göre birbirinin yansımasıdır. Bu yüzden ikinci çözüm $\pi - \beta$ yerine $-\beta$ olur.

::: theorem thm:teq-cosine ($\cos x = a$ denkleminin bütün çözümleri)
$-1 \le a \le 1$ olsun ve $\beta = \arccos a$ olsun. O zaman $\cos x = a$ eşitliği, ancak ve ancak bir $k$ tam sayısı için şu eşitliklerden biri doğru ise sağlanır:
$$ x = \beta + 2k\pi \qquad \text{ya da} \qquad x = -\beta + 2k\pi , $$ {#eq:teq-cosine}
bunu $x = \pm\beta + 2k\pi$ diye yazarız. $a > 1$ ya da $a < -1$ ise denklemin çözümü yoktur.
:::

::: proof
Kosinüs çift fonksiyondur, yani $\cos(-\beta) = \cos\beta = a$ ve periyodu $2\pi$'dir. Bu yüzden @eq:teq-cosine içindeki sayılar çözümdür. $x$ herhangi bir çözüm olsun ve $y = x - 2k\pi$ sayısı $(-\pi, \pi]$ aralığında kalacak şekilde $k$ seçin. $y \ge 0$ ise arkkosinüsün tanımı gereği $y = \beta$ olur. $y < 0$ ise $-y$ sayısı $(0, \pi)$ aralığındadır ve $\cos(-y) = a$ olur, dolayısıyla $-y = \beta$ bulunur.
:::

::: example ex:teq-cos ($\cos x = -\frac12$ denklemi)
Burada $\beta = \arccos\left(-\frac12\right) = \frac{2\pi}{3}$ ve $x = \pm\frac{2\pi}{3} + 2k\pi$ olur. $[0, 2\pi)$ aralığındaki çözümler $\frac{2\pi}{3}$ ve $-\frac{2\pi}{3} + 2\pi = \frac{4\pi}{3}$ olur.
:::

## Tanjant

Tanjantın periyodu $\pi$'dir ve $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında her değeri bir kez alır (@thm:wav-tangent). Bu yüzden tek bir liste yeter.

::: theorem thm:teq-tangent ($\tan x = a$ denkleminin bütün çözümleri)
Her $a$ gerçek sayısı için $\tan x = a$ eşitliği, ancak ve ancak bir $k$ tam sayısı için $x = \arctan a + k\pi$ ise sağlanır.
:::

::: proof
Tanjantın periyodu $\pi$ olduğu için bu sayılar çözümdür. $\tan x = a$ ise $y = x - k\pi$ sayısı $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında kalacak şekilde $k$ seçin. $\tan x$ tanımlı olduğu için $y = \frac{\pi}{2}$ değeri olamaz. Böylece $y$, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığındadır ve $\tan y = a$ olur, dolayısıyla $y = \arctan a$ bulunur.
:::

::: example ex:teq-tan ($\tan x = -1$ denklemi)
Genel çözüm $x = -\frac{\pi}{4} + k\pi$'dir. $[0, 2\pi)$ aralığındaki çözümler $k = 1$ ve $k = 2$ için bulunur: $\frac{3\pi}{4}$ ve $\frac{7\pi}{4}$.
:::

::: check chk:teq-basic
1. $\cos x = \frac{\sqrt2}{2}$ ve $\tan x = \sqrt3$ denklemlerinin genel çözümünü bulun.
2. $\sin x = -\frac{\sqrt3}{2}$ denkleminin genel çözümünü ve $[0, 2\pi)$ aralığındaki çözümlerini bulun.
3. $\cos x = 1.5$ denkleminin neden çözümü yoktur? Bir çizim bunu nasıl gösterir?
:::
