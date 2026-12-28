---
title: Dört formül
source: content/S19-trigonometry/09-addition-formulas/02-afm-sum.md
source_hash: "279296e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\cos(a - b)$ formülü elimizdeyken diğer formüllerin her biri yalnızca birkaç satır ister. $b$ yerine $-b$ yazarız ya da bir açıyı tümleriyle değiştiririz ve @prop:afm-even-complement içindeki simetrileri kullanırız.

## Sinüs tek fonksiyondur

Önce $\sin(-x)$ için kurala ihtiyacımız var. Bölüm 5 bunu $x$ eksenine göre simetriden buldu. Burada formülden çıkar.

::: proposition prop:afm-sine-odd (Sinüs tek fonksiyondur)
Her $x$ açısı için $\sin(-x) = -\sin x$.
:::

::: proof
@prop:afm-even-complement (b) içinde $x$ yerine $-x$ yazarsak $\sin(-x) = \cos\left(\frac{\pi}{2} + x\right) = \cos\left(x - \left(-\frac{\pi}{2}\right)\right)$ olur. @eq:afm-cos-difference ile bu, $\cos x \cos\left(-\frac{\pi}{2}\right) + \sin x \sin\left(-\frac{\pi}{2}\right)$ eder. $-\frac{\pi}{2}$ açısının noktası $(0, -1)$'dir, bu yüzden $\cos\left(-\frac{\pi}{2}\right) = 0$ ve $\sin\left(-\frac{\pi}{2}\right) = -1$ olur. Böylece $\sin(-x) = -\sin x$.
:::

## Formüller

::: theorem thm:afm-addition (Toplam ve fark formülleri)
Bütün $a$ ve $b$ açıları için şu eşitlikler geçerlidir:
$$ \begin{aligned} \cos(a + b) &= \cos a \cos b - \sin a \sin b , \\ \cos(a - b) &= \cos a \cos b + \sin a \sin b , \\ \sin(a + b) &= \sin a \cos b + \cos a \sin b , \\ \sin(a - b) &= \sin a \cos b - \cos a \sin b . \end{aligned} $$ {#eq:afm-addition}
:::

::: proof
İkinci satır @thm:afm-cos-difference ile aynıdır. Birinci satır için $a + b = a - (-b)$ yazın ve ikinci satırı $-b$ ile kullanın. Şunu buluruz:
$$ \cos(a + b) = \cos a \cos(-b) + \sin a \sin(-b) = \cos a \cos b - \sin a \sin b , $$
burada @prop:afm-even-complement (a) ve @prop:afm-sine-odd kullanıldı. Üçüncü satır için @prop:afm-even-complement (b) iki kez kullanılır:
$$ \sin(a + b) = \cos\left(\left(\tfrac{\pi}{2} - a\right) - b\right) = \cos\left(\tfrac{\pi}{2} - a\right)\cos b + \sin\left(\tfrac{\pi}{2} - a\right)\sin b = \sin a \cos b + \cos a \sin b . $$
Son satır için üçüncü satırı $b$ yerine $-b$ yazarak kullanın ve iki simetriyi yine uygulayın.
:::

Bu dört formüle **toplam ve fark formülleri**, kısaca toplam formülleri denir. Onları ikişer ikişer öğrenin. Kosinüs formüllerinde kosinüsler bir arada, sinüsler bir arada durur ve ortadaki işaret, açıdaki işaretin tersidir. Sinüs formüllerinde bir sinüs bir kosinüsle karışır ve ortadaki işaret, açıdaki işaretle aynıdır.

::: example ex:afm-sin-75 ($75^\circ$'nin sinüsü)
Üçüncü formül şunu verir:
$$ \sin 75^\circ = \sin 45^\circ \cos 30^\circ + \cos 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} \approx 0.966 . $$
Bu, @ex:afm-cos-15 içindeki $\cos 15^\circ$ ile aynı sayıdır. Öyle olması gerekir, çünkü $75^\circ$ ve $15^\circ$ tümler açılardır. Girişteki sorunun cevabı bulundu.
:::

::: example ex:afm-shift-pi ($\pi$ ve $\frac{\pi}{2}$ kadar ötelemeler)
Her $x$ için şu eşitlikler geçerlidir:
$$ \sin(x + \pi) = \sin x \cos\pi + \cos x \sin\pi = -\sin x , \qquad \cos\left(x + \tfrac{\pi}{2}\right) = \cos x \cdot 0 - \sin x \cdot 1 = -\sin x . $$
İkinci kural şunu söyler: kosinüsün grafiği $\frac{\pi}{2}$ kadar sola ötelenirse, sinüsün grafiğinin $x$ eksenine göre yansıması olur. Bunu Bölüm 7'deki grafiklerde kontrol edebilirsiniz.
:::

::: example ex:afm-from-values (Verilen değerlerden bir toplam)
$a$ ve $b$ dar açılar olsun ve $\sin a = \frac35$, $\cos b = \frac{5}{13}$ olsun. $\sin(a + b)$ ve $\cos(a + b)$ değerlerini bulun.

Dar bir açının sinüsü ve kosinüsü pozitiftir. Bu yüzden $\cos a = \sqrt{1 - \frac{9}{25}} = \frac45$ ve $\sin b = \sqrt{1 - \frac{25}{169}} = \frac{12}{13}$ olur. Buradan şunlar bulunur:
$$ \sin(a + b) = \frac35 \cdot \frac{5}{13} + \frac45 \cdot \frac{12}{13} = \frac{63}{65} , \qquad \cos(a + b) = \frac45 \cdot \frac{5}{13} - \frac35 \cdot \frac{12}{13} = -\frac{16}{65} . $$
Kosinüs negatiftir, yani $a + b$ açısı $90^\circ$'den büyüktür. Kontrol: $\left(\frac{63}{65}\right)^2 + \left(\frac{16}{65}\right)^2 = \frac{3969 + 256}{4225} = 1$.
:::

## Dar açılar için bir resim

Yukarıdaki ispat bütün açılar için geçerlidir. Toplamı da dar olan iki dar açı için, $\sin(a + b)$ formülünü bir bakışta gösteren bir resim de vardır. Resim @fig:afm-rectangle içindedir.

::: figure fig:afm-rectangle {fig=s19-afm-rectangle width=0.8}
Hipotenüsü $OQ = 1$ ve $O$ köşesindeki açısı $b$ olan bir $OPQ$ dik üçgeni, $O$ köşesindeki açısı $a$ olan bir $ORP$ dik üçgeninin üzerinde durur. O zaman $OP = \cos b$ ve $PQ = \sin b$ olur. $Q$'nun yüksekliği $\sin(a + b)$'dir ve bu, $\sin a \cos b$ ve $\cos a \sin b$ yüksekliklerinin toplamıdır.
:::

$OPQ$ üçgeninde $OP = \cos b$ ve $PQ = \sin b$'dir. $P$ noktasının yüksekliği $OP \sin a = \sin a \cos b$ olur. $PQ$ doğru parçası düşeyle $a$ açısı yapar, çünkü $PQ$, $OP$'ye diktir ve düşey de $x$ eksenine diktir. Bu yüzden $Q$, $P$'den $PQ \cos a = \cos a \sin b$ kadar yüksektir. $OQ = 1$ olduğundan ve $OQ$, $x$ ekseniyle $a + b$ açısı yaptığından $Q$'nun yüksekliği $\sin(a + b)$'dir. Bu, formülü bir kez daha verir.

::: check chk:afm-sum
1. $\cos 75^\circ$ ve $\sin 15^\circ$ değerlerini tam olarak bulun.
2. $\sin 50^\circ \cos 10^\circ + \cos 50^\circ \sin 10^\circ$ ve $\cos 80^\circ \cos 20^\circ + \sin 80^\circ \sin 20^\circ$ ifadelerini sadeleştirin.
3. $\sin\left(x + \frac{\pi}{2}\right) = \cos x$ ve $\cos(x + \pi) = -\cos x$ olduğunu gösterin.
:::
