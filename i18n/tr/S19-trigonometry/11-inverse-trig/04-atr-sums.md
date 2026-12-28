---
title: Arktanjant toplamları
source: content/S19-trigonometry/11-inverse-trig/04-atr-sums.md
source_hash: "ab61d8b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir toplamın tanjantı için Bölüm 9'daki @eq:afm-tan-sum formülü vardır:
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
$a = \arctan x$ ve $b = \arctan y$ alırsak, iki arktanjantın toplamı için bir kural elde ederiz. Bir şeyi kontrol etmeliyiz: arktanjant, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında bir açı verir ama $a + b$ bu aralığın dışında olabilir.

## Toplam için kural

::: theorem thm:atr-arctan-sum (Arktanjantların toplamı)
$x$ ve $y$, $xy < 1$ olan gerçek sayılar olsun. O zaman şu eşitlik geçerlidir:
$$ \arctan x + \arctan y = \arctan\frac{x + y}{1 - xy} . $$ {#eq:atr-arctan-sum}
:::

::: proof
$a = \arctan x$ ve $b = \arctan y$ olsun. O zaman $-\pi < a + b < \pi$ ve $\cos a > 0$, $\cos b > 0$ olur. Bölüm 9'daki toplam formülüne göre şunu buluruz:
$$ \cos(a + b) = \cos a \cos b - \sin a \sin b = \cos a \cos b \,(1 - \tan a \tan b) = \cos a \cos b \,(1 - xy) . $$
$xy < 1$ olduğu için bu değer pozitiftir. Kosinüsü pozitif olan ve $(-\pi, \pi)$ aralığında bulunan bir açı, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığındadır. @thm:afm-tangent uyarınca $\tan(a + b) = \frac{x + y}{1 - xy}$ olur. Yani $a + b$, $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığında tanjantı bu değer olan açıdır. Bu da o değerin arktanjantıdır.
:::

::: example ex:atr-grid (Kareli kâğıtta bir toplam)
$xy = \frac16 < 1$ olduğundan @thm:atr-arctan-sum uyarınca şunu buluruz:
$$ \arctan\frac12 + \arctan\frac13 = \arctan\frac{\frac12 + \frac13}{1 - \frac16} = \arctan 1 = \frac{\pi}{4} . $$
@fig:atr-grid içindeki resim bunu kareli kâğıtta gösterir. $O$ noktasında, $P = (6, 2)$ noktasına giden $a$ açısı $\arctan\frac13$ olur. $P$ noktasında dik açıyla dönerek $Q = (5, 5)$ noktasına varırız. O zaman $PQ = \frac12 OP$ olur, bu yüzden $O$ noktasında $OP$ ile $OQ$ arasındaki $b$ açısı $\arctan\frac12$'dir. $Q$ noktası $y = x$ doğrusu üzerinde olduğundan $a + b = \frac{\pi}{4}$ olur.
:::

::: figure fig:atr-grid {fig=s19-atr-grid width=0.55}
$O$ noktasındaki $a = \arctan\frac13$ ve $b = \arctan\frac12$ açıları. $OPQ$ üçgeninin $P$ köşesindeki açı diktir ve $Q$ noktası $y = x$ doğrusu üzerindedir. Yani $a + b = \frac{\pi}{4}$.
:::

::: pitfall pit:atr-sum-branch (Koşulu kontrol edin)
Formül $\arctan 2 + \arctan 3 = \arctan\frac{5}{1 - 6} = \arctan(-1) = -\frac{\pi}{4}$ sonucunu verir. Bu yanlıştır: iki arktanjant da pozitiftir, bu yüzden toplam pozitiftir. Burada $xy = 6 > 1$ olduğundan teorem uygulanmaz. @exr:atr-arctan-sum-cases ile gösterildiği gibi gerçek toplam $\pi - \frac{\pi}{4} = \frac{3\pi}{4}$ olur.
:::

## Machin formülü

1706'da John Machin, $\pi$ sayısının 100 basamağını hesaplamak için arktanjant toplamlarını kullandı. Formülü şudur:
$$ \frac{\pi}{4} = 4\arctan\frac15 - \arctan\frac{1}{239} . $$ {#eq:atr-machin}
Bölüm 10'daki @exr:dha-double-tan alıştırmasında ana adımı bulmuştuk. $a = \arctan\frac15$ olsun. O zaman $\tan 2a = \frac{5}{12}$, $\tan 4a = \frac{120}{119}$ ve $\tan\left(4a - \frac{\pi}{4}\right) = \frac{1}{239}$ olur.

Tanjanttan açıyı ancak açı $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ aralığındaysa buluruz. $0 < a < \arctan 1 = \frac{\pi}{4}$ olduğundan $0 < 4a < \pi$ olur, dolayısıyla $-\frac{\pi}{4} < 4a - \frac{\pi}{4} < \frac{3\pi}{4}$ elde ederiz. $4a - \frac{\pi}{4}$ açısının tanjantı pozitiftir ve açı $-\frac{\pi}{4}$ sayısından büyüktür, bu yüzden açı $\left(0, \frac{\pi}{2}\right)$ aralığındadır. Böylece $4a - \frac{\pi}{4} = \arctan\frac{1}{239}$ olur ve formül çıkar. Bir hesap makinesi $4a - \frac{\pi}{4} \approx 0.00418$ verir.

Bu neden işe yarar? Küçük $x$ için $x$'in arktanjantı $x$'e yakındır ve N1 onu hesaplayan bir seri verir. Seri, $\frac15$ ve $\frac{1}{239}$ gibi küçük $x$ değerlerinde hızlıdır. Bu türden formüller, bilgisayarlar gelene kadar $\pi$ sayısını hesaplamanın ana yöntemiydi [@maor1998].

::: check chk:atr-sums
1. $\arctan\frac14 + \arctan\frac35 = \frac{\pi}{4}$ olduğunu gösterin.
2. $\arctan\frac{1}{2} + \arctan\frac{1}{4}$ toplamını tek bir arktanjant olarak bulun.
3. @thm:atr-arctan-sum, $\arctan(-2) + \arctan(-3)$ toplamına uygulanır mı? Toplamı bulun.
:::
