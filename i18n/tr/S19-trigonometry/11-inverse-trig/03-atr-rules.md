---
title: Ters fonksiyonlar için kurallar
source: content/S19-trigonometry/11-inverse-trig/03-atr-rules.md
source_hash: "47aff970"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ters fonksiyonlar, sinüsün, kosinüsün ve tanjantın kurallarından gelen kurallara uyar. Bu kısımda bunlardan ikisini ispatlayacağız ve $\cos(\arcsin x)$ gibi ifadeleri sadeleştirmeyi öğreneceğiz.

## Arksinüs ve arkkosinüs birlikte

$x = \frac12$ için $\arcsin\frac12 = \frac{\pi}{6}$ ve $\arccos\frac12 = \frac{\pi}{3}$ olur. Toplamları $\frac{\pi}{2}$'dir. Bu, her $x$ için doğrudur.

::: theorem thm:atr-complement (Tümler açılar)
$[-1, 1]$ aralığındaki her $x$ için şu eşitlik geçerlidir:
$$ \arcsin x + \arccos x = \frac{\pi}{2} . $$ {#eq:atr-complement}
:::

::: proof
$a = \arcsin x$ olsun. O zaman $-\frac{\pi}{2} \le a \le \frac{\pi}{2}$ ve $\sin a = x$ olur. Buradan $0 \le \frac{\pi}{2} - a \le \pi$ bulunur ve @thm:uci-symmetry gereği $\cos\left(\frac{\pi}{2} - a\right) = \sin a = x$ olur. Demek ki $\frac{\pi}{2} - a$, $[0, \pi]$ aralığında kosinüsü $x$ olan açıdır. Yani $\arccos x = \frac{\pi}{2} - a$.
:::

$0 < x < 1$ için kuralın bir resmi vardır. Bir dik üçgende iki dar açının toplamı $\frac{\pi}{2}$'dir. Birinin sinüsü, ötekinin kosinüsüdür.

## Bileşkeler için bir üçgen

$\cos(\arcsin x)$ nasıl bulunur? $\theta = \arcsin x$ olsun, yani $\sin\theta = x$. $0 < x < 1$ için, @fig:atr-triangle içindeki gibi hipotenüsü 1 olan ve $\theta$ açısının karşısındaki dik kenarı $x$ olan bir dik üçgen çizin. Pisagor bağıntısına göre öbür dik kenar $\sqrt{1 - x^2}$'dir.

::: figure fig:atr-triangle {fig=s19-atr-triangle width=0.5}
Hipotenüsü 1 olan bir dik üçgende $\theta = \arcsin x$ açısı. Karşı dik kenar $x$, komşu dik kenar $\sqrt{1 - x^2}$'dir.
:::

Üçgenden şunları okuruz:
$$ \cos(\arcsin x) = \sqrt{1 - x^2} , \qquad \tan(\arcsin x) = \frac{x}{\sqrt{1 - x^2}} . $$ {#eq:atr-cos-arcsin}

Üçgen yalnızca $0 < x < 1$ durumunu gösterir. Birinci kural $[-1, 1]$ aralığındaki her $x$ için geçerlidir. İspatı şöyledir: Bölüm 8'deki $\sin^2\theta + \cos^2\theta = 1$ kuralından $\cos^2\theta = 1 - \sin^2\theta = 1 - x^2$ olur. $\theta$, $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ aralığında olduğu için $\cos\theta \ge 0$ olur ve pozitif kökü alırız. İkinci kural $-1 < x < 1$ için geçerlidir.

::: proposition prop:atr-compositions (Bileşkeler)
$$ \begin{aligned} \sin(\arccos x) &= \sqrt{1 - x^2} \quad (-1 \le x \le 1), \\ \cos(\arctan x) &= \frac{1}{\sqrt{1 + x^2}} , \\ \sin(\arctan x) &= \frac{x}{\sqrt{1 + x^2}} . \end{aligned} $$
:::

::: proof
$\phi = \arccos x$ olsun. O zaman $\sin^2\phi = 1 - x^2$ olur ve $0 \le \phi \le \pi$ olduğu için $\sin\phi \ge 0$ olur. Bu, birinci kuralı verir.

$\theta = \arctan x$ olsun; $-\frac{\pi}{2} < \theta < \frac{\pi}{2}$ olduğundan $\cos\theta > 0$ olur. $\sin^2\theta + \cos^2\theta = 1$ eşitliğini $\cos^2\theta$'ya bölün: $\tan^2\theta + 1 = \frac{1}{\cos^2\theta}$ bulunur. Böylece $\cos^2\theta = \frac{1}{1 + x^2}$ ve $\cos\theta = \frac{1}{\sqrt{1 + x^2}}$ olur. Son olarak $\sin\theta = \tan\theta \cos\theta = \frac{x}{\sqrt{1 + x^2}}$ olur.
:::

::: example ex:atr-compose (İki bileşke)
$\sin\left(\arccos\frac35\right)$ ve $\cos\left(2\arcsin\frac13\right)$ değerlerini bulun.

@prop:atr-compositions gereği $\sin\left(\arccos\frac35\right) = \sqrt{1 - \frac{9}{25}} = \frac45$ olur. Bu, kenarları 3, 4 ve 5 olan üçgendir.

İkincisi için $a = \arcsin\frac13$ olsun. Bölüm 10'daki iki kat açı formülü (@eq:dha-double) $\cos 2a = 1 - 2\sin^2 a = 1 - \frac29 = \frac79$ verir. Burada $\cos a$'ya ihtiyacımız yok.
:::

::: pitfall pit:atr-sign (Kökün işareti)
$\sin(\arccos x) = \sqrt{1 - x^2}$ eşitliğinde kök, $x$ negatif olduğunda da pozitiftir. Örneğin $\sin\left(\arccos\left(-\frac35\right)\right) = \frac45$ olur, çünkü $\arccos\left(-\frac35\right)$ ikinci bölgedeki bir açıdır. Negatif bir kenarla çizilen üçgen bize işareti söylemez. İşareti ters fonksiyonun görüntü kümesi söyler.
:::

## Bir sayının çarpmaya göre tersinin arktanjantı

$x > 0$ için dik kenarları 1 ve $x$ olan bir dik üçgen çizin. Dar açıları $\arctan x$ ve $\arctan\frac1x$ olur ve toplamları $\frac{\pi}{2}$'dir. Böylece şu eşitlik geçerlidir:
$$ \arctan x + \arctan\frac1x = \frac{\pi}{2} \qquad (x > 0) . $$ {#eq:atr-reciprocal}
$x < 0$ için toplam $-\frac{\pi}{2}$'dir, çünkü arktanjant tek fonksiyondur. @exr:atr-reciprocal-pair, üçgen kullanmadan bir ispat ister.

::: check chk:atr-rules
1. $\arcsin\frac{2}{7} + \arccos\frac{2}{7}$ değerini hesap makinesi kullanmadan bulun.
2. $\tan\left(\arccos\frac{5}{13}\right)$ ve $\cos\left(\arctan\frac{3}{4}\right)$ ifadelerini sadeleştirin.
3. $\cos(2\arctan x) = \frac{1 - x^2}{1 + x^2}$ olduğunu gösterin.
:::
