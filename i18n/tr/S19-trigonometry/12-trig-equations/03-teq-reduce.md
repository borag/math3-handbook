---
title: Temel denklemlere indirgeme
source: content/S19-trigonometry/12-trig-equations/03-teq-reduce.md
source_hash: "127ec75f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok trigonometrik denklem, biraz cebirden sonra temel denklemlere dönüşür. Amaç hep aynıdır: $\sin u = a$, $\cos u = a$ ya da $\tan u = a$ biçiminde bir ya da daha fazla denkleme ulaşmak. Bu kısımda üç araç kullanırız: bir yerine koyma, bir özdeşlik ve bir çarpanlara ayırma.

## İkinci dereceden denklemler

::: example ex:teq-quadratic (Sinüste ikinci dereceden bir denklem)
$2\sin^2 x - \sin x - 1 = 0$ denklemini çözün.

$s = \sin x$ olsun. O zaman $2s^2 - s - 1 = 0$ olur, buradan $(2s + 1)(s - 1) = 0$ ve $s = 1$ ya da $s = -\frac12$ bulunur. Şimdi iki temel denklemi çözeriz. $\sin x = 1$ denkleminden $x = \frac{\pi}{2} + 2k\pi$ bulunur. $\sin x = -\frac12$ denkleminden $x = -\frac{\pi}{6} + 2k\pi$ ya da $x = \frac{7\pi}{6} + 2k\pi$ bulunur. $[0, 2\pi)$ aralığındaki çözümler şunlardır: $\frac{\pi}{2}$, $\frac{7\pi}{6}$ ve $\frac{11\pi}{6}$.
:::

İkinci dereceden denklemin bir $s$ kökü, yalnızca $-1 \le s \le 1$ ise $x$ çözümleri verir. Örneğin $\sin^2 x + \sin x - 2 = 0$ denkleminden $(s + 2)(s - 1) = 0$ bulunur. $s = -2$ kökü hiçbir çözüm vermez ve çözümler $x = \frac{\pi}{2} + 2k\pi$ olur.

Bir denklem iki fonksiyon içeriyorsa, bir özdeşlik bunlardan birini yok edebilir. Bölüm 8, bu türden bir denklemi @ex:idn-equation ile çözdü. $\cos^2 x = 1 - \sin^2 x$ kuralı ve @eq:dha-double içindeki $\cos 2x$'in üç biçimi en sık kullanılan araçlardır.

::: example ex:teq-cos2x ($\cos 2x = \sin x$ denklemi)
$\cos 2x = 1 - 2\sin^2 x$ yazın. $s = \sin x$ ile denklem $1 - 2s^2 = s$ olur, yani $2s^2 + s - 1 = 0$. Buradan $(2s - 1)(s + 1) = 0$, yani $s = \frac12$ ya da $s = -1$ bulunur. Genel çözüm şudur:
$$ x = \frac{\pi}{6} + 2k\pi , \qquad x = \frac{5\pi}{6} + 2k\pi \qquad \text{ya da} \qquad x = -\frac{\pi}{2} + 2k\pi . $$
:::

## Çarpanlara ayırma ve bölmenin tehlikesi

::: example ex:teq-factor ($\sin 2x = \sin x$ denklemi)
İki kat açı formülüne göre $2\sin x\cos x = \sin x$ olur. Bütün terimleri bir tarafa alın ve ortak çarpanı dışarı çıkarın:
$$ \sin x\,(2\cos x - 1) = 0 . $$
Bir çarpım, ancak ve ancak çarpanlarından biri 0 ise 0'dır. Yani $\sin x = 0$ ya da $\cos x = \frac12$. Genel çözüm $x = k\pi$ ya da $x = \pm\frac{\pi}{3} + 2k\pi$'dir. $[0, 2\pi)$ aralığında dört çözüm vardır: $0$, $\frac{\pi}{3}$, $\pi$ ve $\frac{5\pi}{3}$.
:::

::: pitfall pit:teq-divide (Bölme çözüm kaybettirebilir)
@ex:teq-factor içinde $2\sin x\cos x = \sin x$ denklemini $\sin x$'e bölmek cazip gelir. Bu, $\cos x = \frac12$ verir ve $\sin x = 0$ olan $x = k\pi$ çözümleri kaybolur. Bir ifadeye yalnızca 0 olmadığını biliyorsanız bölün ya da 0 olduğu durumu ayrıca ele alın.
:::

Bazen bölmeye bir kontrolden sonra izin verilir.

::: example ex:teq-homogeneous ($\cos^2 x$'e bölme)
$\sin^2 x - 3\sin x\cos x + 2\cos^2 x = 0$ denklemini çözün.

$\cos x = 0$ ise $\sin^2 x = 1$ olur ve sol taraf 0 değil, 1'dir. Bu yüzden hiçbir çözümde $\cos x = 0$ değildir ve $\cos^2 x$'e bölebiliriz. Bu, $\tan^2 x - 3\tan x + 2 = 0$ verir, yani $(\tan x - 1)(\tan x - 2) = 0$. Genel çözüm $x = \frac{\pi}{4} + k\pi$ ya da $x = \arctan 2 + k\pi$'dir.
:::

## Karesini almak çözüm ekleyebilir

Bir denklemin iki tarafının karesini almak serbesttir, ama yeni denklemin eski denklemden daha fazla çözümü olabilir. Bu durumda her çözüm eski denklemde denenmelidir.

::: example ex:teq-square (Karesini alma ve deneme)
$\sin x + \cos x = 1$ denklemini çözün.

İki tarafın karesini alın: $\sin^2 x + 2\sin x\cos x + \cos^2 x = 1$, yani $1 + \sin 2x = 1$ ve $\sin 2x = 0$. Buradan $2x = k\pi$, yani $x = \frac{k\pi}{2}$ bulunur. $[0, 2\pi)$ aralığında bunlar $0$, $\frac{\pi}{2}$, $\pi$ ve $\frac{3\pi}{2}$'dir. Bunları eski denklemde deneyin. $0$ ve $\frac{\pi}{2}$ için sol taraf 1'dir, ama $\pi$ ve $\frac{3\pi}{2}$ için $-1$'dir. Yani çözümler $x = 2k\pi$ ve $x = \frac{\pi}{2} + 2k\pi$'dir.
:::

::: pitfall pit:teq-square (Karesi alınmış denklemin daha çok çözümü vardır)
$u = 1$ ve $u = -1$ denklemlerinin karesi aynıdır. Karesini aldıktan sonra her çözümü, başladığınız denklemde deneyin.
:::

::: check chk:teq-reduce
1. $2\cos^2 x + \cos x - 1 = 0$ denklemini çözün.
2. $\sin 2x = \cos x$ denklemini çözün. $\cos x$'e bölmeyin.
3. $2\sin^2 x = 3\cos x$ denklemini çözün. $\sin^2 x = 1 - \cos^2 x$ özdeşliğini kullanın.
:::
