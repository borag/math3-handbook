---
title: Bir aralıktaki çözümler
source: content/S19-trigonometry/12-trig-equations/02-teq-interval.md
source_hash: "4426958f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu problem, $[0, 2\pi)$ gibi bir aralıkta ya da bir günün saatlerinde çözümleri ister. Yöntemin üç adımı vardır:

1. grafiği ve doğruyu çizin, kesiştikleri noktaları sayın;
2. genel çözümü bulun;
3. $k = 0, \pm1, \pm2, \ldots$ değerlerini deneyin ve aralıktaki çözümleri tutun.

Üçüncü adımdan çıkan çözüm sayısı, birinci adımdaki sayıyla uyuşmalıdır.

## $kx$ ya da $x + c$ içeren denklemler

Bilinmeyen $2x$ ya da $x - \frac{\pi}{4}$ biçiminde geçiyorsa önce bu ifade için, sonra $x$ için çözeriz.

::: example ex:teq-double ($\sin 2x = \frac{\sqrt3}{2}$ denklemi)
$[0, 2\pi)$ aralığındaki çözümleri bulun.

$\sin 2x$ fonksiyonunun periyodu $\pi$'dir, bu yüzden $[0, 2\pi)$ üzerinde iki dalga yapar. Her dalga, @fig:teq-interval içindeki gibi $y = \frac{\sqrt3}{2}$ doğrusunu iki kez keser. Dört çözüm bekleriz.

@thm:teq-sine ile $u = 2x$ alınca $2x = \frac{\pi}{3} + 2k\pi$ ya da $2x = \frac{2\pi}{3} + 2k\pi$ olur. Buradan şunu buluruz:
$$ x = \frac{\pi}{6} + k\pi \qquad \text{ya da} \qquad x = \frac{\pi}{3} + k\pi . $$
$k = 0$ ve $k = 1$ değerleri $\frac{\pi}{6}$, $\frac{\pi}{3}$, $\frac{7\pi}{6}$ ve $\frac{4\pi}{3}$ sayılarını verir. $k$'nin diğer değerleri $[0, 2\pi)$ dışında kalan sayılar verir.
:::

::: figure fig:teq-interval {fig=s19-teq-interval width=0.85}
$y = \sin 2x$ fonksiyonunun $[0, 2\pi]$ üzerindeki grafiği ve $y = \frac{\sqrt3}{2}$ doğrusu. Dört noktada kesişirler.
:::

::: pitfall pit:teq-divide-late (Periyodu da bölün)
@ex:teq-double içinde $2k\pi$ terimi, 2'ye bölünce $k\pi$ olur. $x = \frac{\pi}{6} + 2k\pi$ yazarsanız $[0, 2\pi)$ içindeki dört çözümden yalnızca ikisini bulursunuz.
:::

## Gelgit

Şimdi girişteki soruyu cevaplayalım.

::: example ex:teq-tide (Tekne ne zaman girebilir?)
$u = \frac{2\pi(t - 3)}{12.4}$ olsun. Denklem $\cos u = -\frac{0.7}{1.9}$ olur ve hesap makinesi $\beta = \arccos\left(-\frac{0.7}{1.9}\right) \approx 1.9481$ verir. @thm:teq-cosine gereğince $u = \pm\beta + 2k\pi$ olur. $\frac{12.4}{2\pi}$ ile çarpın ve 3 ekleyin:
$$ t \approx 3 \pm 3.8446 + 12.4k . $$
$[0, 24]$ aralığında bu, $t \approx 6.84$, $11.56$, $19.24$ ve $23.96$ değerlerini verir. Bunlar @fig:teq-tide içindeki dört noktayla uyuşur. Derinlik, yaklaşık 6:51 ile 11:33 arasında ve yaklaşık 19:15 ile 23:57 arasında 2 m'den azdır. Tekne günün diğer bütün saatlerinde girebilir.
:::

## Eşit değerler

Çoğu zaman bir denklemin iki tarafı da sinüsün değeridir, $\sin 3x = \sin x$ gibi. O zaman arksinüse ihtiyacımız olmaz.

::: proposition prop:teq-equal (Eşit sinüsler ve eşit kosinüsler)
Her $u$ ve $v$ gerçek sayısı için:

(a) $\sin u = \sin v$ eşitliği, ancak ve ancak bir $k$ tam sayısı için $u = v + 2k\pi$ ya da $u = \pi - v + 2k\pi$ ise sağlanır;

(b) $\cos u = \cos v$ eşitliği, ancak ve ancak bir $k$ tam sayısı için $u = \pm v + 2k\pi$ ise sağlanır.
:::

::: proof
(a) $a = \sin v$ ve $\alpha = \arcsin a$ olsun. @thm:teq-sine ile $v$, @eq:teq-sine içindeki iki listeden birindedir. $v = \alpha + 2m\pi$ ise $v$ için listeler $\alpha$ için listelerdir. $v = \pi - \alpha + 2m\pi$ ise $\alpha = \pi - v + 2m\pi$ olur ve iki liste yer değiştirir. Her iki durumda da @thm:teq-sine, (a) maddesini verir. (b) maddesinin ispatı aynıdır, yalnız @thm:teq-cosine kullanılır.
:::

::: example ex:teq-equal ($\sin 3x = \sin x$ denklemi)
@prop:teq-equal ile $3x = x + 2k\pi$ ya da $3x = \pi - x + 2k\pi$ olur. Birincisi $x = k\pi$ verir, ikincisi $4x = \pi + 2k\pi$, yani $x = \frac{\pi}{4} + \frac{k\pi}{2}$ verir. $[0, 2\pi)$ içinde altı çözüm vardır: $0$, $\pi$, $\frac{\pi}{4}$, $\frac{3\pi}{4}$, $\frac{5\pi}{4}$ ve $\frac{7\pi}{4}$.
:::

$\sin x = \cos 2x$ gibi bir denklem de buna uyar, çünkü $\cos 2x = \sin\left(\frac{\pi}{2} - 2x\right)$. Kısım 3 bunu başka bir yolla çözer.

## Bir üçgenin açıları

Bir üçgende her açı $(0, \pi)$ içindedir. Bu aralıkta, $0 < a < 1$ olmak üzere $\sin A = a$ denkleminin iki çözümü vardır: $\alpha$ ve $\pi - \alpha$. Örneğin $\sin A = 0.6$ denkleminden $A \approx 36.87^\circ$ ya da $A \approx 143.13^\circ$ bulunur. Bu yüzden iki kenar ve bunlardan birinin karşısındaki bir açı iki üçgen verebilir (@prop:law-ssa). $\cos A = a$ denkleminin $(0, \pi)$ içinde yalnızca bir çözümü vardır: $\arccos a$.

::: check chk:teq-interval
1. $\cos 2x = \frac12$ denkleminin $[0, 2\pi)$ içindeki çözümlerini bulun. Çizimden kaç çözüm beklersiniz?
2. $\tan\left(x - \frac{\pi}{4}\right) = 1$ denkleminin $[0, 2\pi)$ içindeki çözümlerini bulun.
3. $\cos 3x = \cos x$ denklemini çözün.
:::
