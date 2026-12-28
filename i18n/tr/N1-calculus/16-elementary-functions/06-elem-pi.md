---
title: Pi sayısı
source: content/N1-calculus/16-elementary-functions/06-elem-pi.md
source_hash: "e33ab05a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Okulda $\pi$, bir çemberin çevresinin çapına oranıdır. Bunun için bir eğrinin uzunluğu gerekir ve bizde henüz yok. Ama $\pi$ sinüs ve kosinüste de ortaya çıkar: okulda $\cos(\pi/2) = 0$ olur ve $\pi/2$, kosinüsün ilk pozitif sıfırıdır. Biz bunu tersine çevirip tanım olarak kullanırız. Önce kosinüsün bir ilk pozitif sıfırı olduğunu göstermeliyiz.

::: theorem thm:pi-well-defined (cos fonksiyonunun ilk sıfırı)
Kosinüsün $[0, 2]$ aralığında tek bir $z$ sıfırı vardır ve $0 \le x < z$ için $\cos x > 0$ olur. Ayrıca $\sqrt 2 < z < 1.5925$ olur.
:::

::: proof
@eq:elem-sin-cos-bounds gereğince $\cos 2 \le 1 - 2 + \tfrac{16}{24} = -\tfrac13 < 0$ olur, oysa $\cos 0 = 1 > 0$'dır. Kosinüs süreklidir, bu yüzden @thm:intermediate-value, $(0, 2)$ aralığında bir sıfır verir.

$0 < x \le 2$ için @eq:elem-sin-cos-bounds, $\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x(1 - \tfrac46) > 0$ sonucunu verir. Böylece $(0, 2]$ üzerinde $\cos' = -\sin < 0$ olur ve @prop:derivative-sign-monotone ile kosinüs $[0, 2]$ üzerinde kesin azalandır. Bu yüzden orada tek bir $z$ sıfırı vardır ve kosinüs $[0, z)$ üzerinde pozitiftir.

Sınırlar için, $\cos \sqrt 2 \ge 1 - \tfrac22 = 0$ ve aslında $\cos \sqrt 2 > 0$ olur, çünkü alterne seride $x^4/24$ terimi bir sonrakinden büyüktür. Kosinüs azalandır, bu yüzden $z > \sqrt 2$. $1 - x^2/2 + x^4/24$ dördüncü dereceden polinomunun $[0, 2]$ içindeki sıfırı $x^2 = 6 - 2\sqrt 3$ noktasındadır, yani $x = 1.59245$ noktasındadır ve bu polinom $\cos$ için bir üst sınırdır. Bu yüzden $\cos 1.5925 < 0$ ve $z < 1.5925$.
:::

::: lean thm:pi-well-defined
:::

::: definition def:pi (Pi sayısı)
$z$, @thm:pi-well-defined teoremindeki gibi kosinüsün $[0, 2]$ aralığındaki sıfırı olmak üzere $\pi = 2z$ sayısına **pi sayısı** (pi) denir. Böylece $\cos(\pi/2) = 0$ ve $2.828 < \pi < 3.185$ olur.
:::

::: lean def:pi
:::

@fig:elem-first-zero-cos ispatı gösteriyor: kosinüs serisinin iki kısmi toplamı onun sıfırını sıkıştırır. Serinin iki terimi daha, aynı yolla $1.56990 < \pi/2 < 1.57083$ verir, yani $3.1398 < \pi < 3.1417$. Gerçek değer $\pi = 3.14159265\dots$ sayısıdır.

::: figure fig:elem-first-zero-cos {fig=n1-first-zero-cos width=0.8}
$[0, 2]$ üzerinde kosinüs (renkli), serisinin $1 - x^2/2$ (kesikli) ve $1 - x^2/2 + x^4/24$ (noktalı) kısmi toplamları arasında kalır. Bu toplamların sıfırları $\sqrt 2 = 1.41421$ ve $1.59245$, kosinüsün $\pi/2 = 1.57080$ sıfırını sıkıştırır.
:::

## Periyodiklik

Kosinüsün sıfırından bütün tanıdık değerleri elde ederiz. @prop:sin-sq-add-cos-sq ile $\sin^2(\pi/2) = 1$ olur ve yukarıdaki ispata göre $\sin(\pi/2) > 0$ olduğundan $\sin(\pi/2) = 1$. $y = \pi/2$ ile toplam formülleri şunu verir:
$$ \sin\Bigl(x + \frac\pi2\Bigr) = \cos x , \qquad \cos\Bigl(x + \frac\pi2\Bigr) = -\sin x . $$ {#eq:elem-quarter-turn}
Bunu iki kez ve dört kez uygulayın:
$$ \sin(x + \pi) = -\sin x , \quad \cos(x + \pi) = -\cos x , \quad \sin(x + 2\pi) = \sin x , \quad \cos(x + 2\pi) = \cos x . $$ {#eq:elem-periodic}

::: proposition prop:elem-periodic (Periyotlar ve sıfırlar)
1. $\sin$ ve $\cos$ fonksiyonlarının periyodu $2\pi$'dir ve bundan küçük pozitif bir periyotları yoktur.
2. $\sin x = 0$ eşitliği ancak ve ancak bir $k$ tam sayısı için $x = k\pi$ ise sağlanır. $\cos x = 0$ eşitliği ancak ve ancak $x = \pi/2 + k\pi$ ise sağlanır.
3. $\sin \pi = 0$, $\cos \pi = -1$, $\sin(3\pi/2) = -1$ ve $\cos(3\pi/2) = 0$.
:::

::: proof
Madde 3, @eq:elem-quarter-turn ile $x = \pi/2$ ve $x = \pi$ alınarak çıkar. Madde 2 için: kosinüs çifttir ve $[0, \pi/2)$ üzerinde pozitiftir, bu yüzden $(-\pi/2, \pi/2)$ üzerinde pozitiftir. @eq:elem-quarter-turn ile $\sin x = \cos(x - \pi/2)$ olduğundan sinüs $(0, \pi)$ üzerinde pozitiftir. $\sin(x + \pi) = -\sin x$ olduğundan $(\pi, 2\pi)$ üzerinde negatiftir. Böylece $[0, 2\pi)$ içinde sinüs yalnızca 0 ve $\pi$ noktalarında sıfırdır ve periyodiklikten dolayı sıfırları $k\pi$ noktalarıdır. $\cos x = \sin(x + \pi/2)$ olduğundan kosinüsün sıfırları da buradan çıkar. Madde 1 için $2\pi$ periyodu @eq:elem-periodic içindedir. $p > 0$, $\sin$ için bir periyotsa $\sin p = \sin 0 = 0$ olur, bu yüzden bir $k \ge 1$ tam sayısı için $p = k\pi$ olur. $p = \pi$ için $\sin(x + \pi) = -\sin x$ ifadesi $x = \pi/2$ noktasında $\sin x$'ten farklıdır, bu yüzden $p \ge 2\pi$ olur. Kosinüs için de aynıdır.
:::

::: lean prop:elem-periodic
:::

@fig:elem-sin-cos iki fonksiyonu iki periyot boyunca gösteriyor. $\cos$ grafiği, $\sin$ grafiğinin $\pi/2$ kadar sola kaydırılmış hâlidir. Bu da @eq:elem-quarter-turn ile söylenenin aynısıdır.

::: figure fig:elem-sin-cos {fig=n1-sin-cos width=1}
$[-2\pi, 2\pi]$ üzerinde $\sin x$ (renkli) ve $\cos x$ (kesikli), serilerinden hesaplanmıştır. Sinüsün sıfırları $\pi$'nin katlarıdır, kosinüsün sıfırları ise $\pi/2$'nin tek sayı katlarıdır.
:::

## Çember

$(\cos t, \sin t)$ noktası, @prop:sin-sq-add-cos-sq ile $x^2 + y^2 = 1$ birim çemberi üzerindedir. $t$, 0'dan $2\pi$'ye kadar giderken nokta çemberin çevresinde bir kez dolaşır.

::: proposition prop:elem-circle (Birim çember)
$a^2 + b^2 = 1$ olan her $(a, b)$ noktası için $(\cos t, \sin t) = (a, b)$ olacak şekilde $[0, 2\pi)$ içinde tek bir $t$ vardır.
:::

::: proof
$[0, \pi]$ üzerinde kosinüs süreklidir ve $(0, \pi)$ üzerinde $\cos' = -\sin < 0$ olduğundan kesin azalandır; $\cos 0 = 1$ değerinden $\cos \pi = -1$ değerine iner. Bu yüzden $\cos s = a$ olan $[0, \pi]$ içinde tek bir $s$ vardır ve $\sin s \ge 0$ olduğundan $\sin s = \sqrt{1 - a^2} = |b|$ olur. $b \ge 0$ ise $t = s$ alın. $b < 0$ ise $s \ne 0, \pi$ olur. $t = 2\pi - s \in (\pi, 2\pi)$ alın; orada $\cos t = \cos s = a$ ve $\sin t = -\sin s = b$ olur. Teklik için: $[0, \pi]$ içindeki bir $t$ için $\sin t \ge 0$ olur ve $t$, $\cos t = a$ ile belirlenir. $(\pi, 2\pi)$ içindeki bir $t$ için $\sin t < 0$ olur ve $2\pi - t \in (0, \pi)$, $\cos(2\pi - t) = a$ ile belirlenir.
:::

::: lean prop:elem-circle
:::

@fig:elem-unit-circle, $t = 1$ için $(\cos 1, \sin 1) = (0.5403, 0.8415)$ noktasını gösteriyor. N2'de çemberin $(1, 0)$ noktasından $(\cos t, \sin t)$ noktasına kadar olan yayının uzunluğunu hesaplar ve bunun $t$ olduğunu buluruz. O zaman $t$ radyan cinsinden açıdır, birim çemberin çevresi $2\pi$'dir ve okuldaki $\pi$ tanımı bizimkiyle uyuşur. O zamana kadar açı, @prop:elem-circle içindeki $t$ sayısıdır.

::: figure fig:elem-unit-circle {fig=n1-unit-circle width=0.5}
Birim çember üzerinde $t = k\pi/6$, $k = 0, \dots, 11$ için $(\cos t, \sin t)$ noktaları ve $t = 1$ için nokta. Yatay kenarının uzunluğu $\cos 1$, dikey kenarının uzunluğu $\sin 1$'dir.
:::

## Sinüsü hesaplamak

@alg:exp-series yöntemi sinüs için de işler; yalnızca $\ln 2$ yerine periyot kullanılır. $x = k\pi/2 + r$ yazın; burada $k$ bir tam sayıdır ve $|r| \le \pi/4$. O zaman @eq:elem-quarter-turn, $k$ kez uygulanınca $\sin x$ değerini $\sin r$, $\cos r$, $-\sin r$, $-\cos r$ değerlerinden biri olarak verir; hangisi olduğu $k$'nin 4'e bölümünden kalana bağlıdır.

::: algorithm alg:sin-series (Aralık indirgemesi ve seriyle sin)
1. girdi: bir gerçek $x$
2. $k$ = $x/(\pi/2)$ sayısına en yakın tam sayı olsun ve $r = x - k\pi/2$ olsun, böylece $|r| \le \pi/4$
3. $\sin r$ ve $\cos r$ değerlerini serilerinin 12 teriminden hesaplayın, terimleri en küçükten en büyüğe doğru toplayın
4. $k$'nin 4'e bölümünden kalana göre $\sin r$, $\cos r$, $-\sin r$ ya da $-\cos r$ değerini döndürün
:::

::: lean alg:sin-series
:::

$|r| \le \pi/4$ için dışarıda bırakılan ilk terim en çok $(\pi/4)^{24}/24! = 4.9 \times 10^{-27}$ olur. Go fonksiyonu `Sin`, $\ln 2$ için verilen nedenle $\pi/2$ sayısını üç `float64` sayının toplamı olarak saklar.

```go file=examples/N1/elementary/elementary.go region=sin
k := math.Round(x / (math.Pi / 2)) // x = k pi/2 + r with |r| <= pi/4
r := ((x - k*pio2A) - k*pio2B) - k*pio2C
s, c := sinCosSeries(r)
switch int(math.Mod(k, 4)+4) % 4 {
case 0:
    return s // sin(r)
case 1:
    return c // sin(r + pi/2) = cos r
case 2:
    return -s // sin(r + pi) = -sin r
default:
    return -c // sin(r + 3pi/2) = -cos r
}
```

Testler `Sin` fonksiyonunu, $[-10^5, 10^5]$ aralığındaki yaklaşık 200 000 noktada `math.Sin` ile karşılaştırır ve en büyük hata son basamakta 1 birimdir. Bazı değerler:

| $x$ | $k$ | $k \bmod 4$ | `Sin(x)` | `math.Sin`'den fark (birim) |
| ------ | ------ | -------- | ------------------------- | -------------- |
| 1 | 1 | 1 | $0.8414709848078965$ | 0 |
| 2 | 1 | 1 | $0.90929742682568171$ | 1 |
| 10 | 6 | 2 | $-0.54402111088936989$ | 0 |
| 100 | 64 | 0 | $-0.50636564110975879$ | 0 |
| 1000 | 637 | 1 | $0.82687954053200263$ | 0 |

::: check chk:elem-pi
1. @eq:elem-quarter-turn ile $\sin(5\pi/2)$ ve $\cos(7\pi/2)$ değerlerini bulun.
2. $0 < x \le 2$ için $\sin x > 0$ olması neden doğrudur? İspattaki hangi eşitsizlik bunu gösterir?
3. $x = 10$ için @alg:sin-series içindeki $r$ değerini bulun ve $\sin 10 = -\sin r$ olduğunu kontrol edin.
:::
