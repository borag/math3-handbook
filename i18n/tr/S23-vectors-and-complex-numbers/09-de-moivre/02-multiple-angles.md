---
title: Katlı açılar
source: content/S23-vectors-and-complex-numbers/09-de-moivre/02-multiple-angles.md
source_hash: "1adce967"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

De Moivre formülü aynı sayıyı iki yolla verir. $c = \cos\theta$ ve $s = \sin\theta$ yazın. O zaman şu eşitlik geçerlidir:
$$ \cos n\theta + i\sin n\theta = (c + is)^n. $$
Sol taraf $a + bi$ biçimindedir. Sağ tarafı binom teoremiyle açarız ve gerçek kısımları ile sanal kısımları karşılaştırırız. Bu, $\cos n\theta$ ve $\sin n\theta$ için $c$ ve $s$ cinsinden formüller verir.

## $3\theta$ için kosinüs ve sinüs

::: proposition prop:moivre-triple (Üç kat açılar)
Her gerçek $\theta$ sayısı için şu eşitlikler geçerlidir:
$$ \cos 3\theta = 4\cos^3\theta - 3\cos\theta, $$ {#eq:moivre-cos3}
$$ \sin 3\theta = 3\sin\theta - 4\sin^3\theta. $$ {#eq:moivre-sin3}
:::

::: proof
$i^2 = -1$ ve $i^3 = -i$ olduğundan, @thm:moivre-formula ve binom teoremi şunu verir:
$$ \cos 3\theta + i\sin 3\theta = (c + is)^3 = c^3 + 3c^2(is) + 3c(is)^2 + (is)^3 = (c^3 - 3cs^2) + i(3c^2 s - s^3). $$
İki karmaşık sayının gerçek kısımları ile sanal kısımları eşitse bu sayılar eşittir. Böylece $\cos 3\theta = c^3 - 3cs^2$ ve $\sin 3\theta = 3c^2 s - s^3$ olur. $s^2 = 1 - c^2$ ile birincisi $c^3 - 3c(1 - c^2) = 4c^3 - 3c$ verir. $c^2 = 1 - s^2$ ile ikincisi $3(1 - s^2)s - s^3 = 3s - 4s^3$ verir.
:::

::: lean prop:moivre-triple
:::

Aynı yöntem her $n$ için işe yarar. $(c + is)^n$ açılımında $n + 1$ terim vardır ve $i$'nin çift kuvvetlerini içeren terimler gerçektir.

::: example ex:moivre-cos4
$n = 4$ için şunu buluruz:
$$ (c + is)^4 = c^4 + 4ic^3 s - 6c^2 s^2 - 4ics^3 + s^4. $$
Gerçek kısım $\cos 4\theta = c^4 - 6c^2 s^2 + s^4$ olur. $s^2 = 1 - c^2$ yazınca bu ifade şuna eşit olur:
$$ c^4 - 6c^2(1 - c^2) + (1 - c^2)^2 = 8c^4 - 8c^2 + 1. $$
$\theta = 0$ için kontrol edin: iki taraf da $1$'dir. $\theta = \pi/4$ için kontrol edin: $\cos\pi = -1$ ve $8 \cdot \frac{1}{4} - 8 \cdot \frac{1}{2} + 1 = -1$.
:::

## Üçüncü dereceden bir denklem

@eq:moivre-cos3 eşitliği, açılar hakkındaki bir soruyu üçüncü dereceden bir denkleme çevirir.

::: example ex:moivre-cos20
$x = \cos 20^\circ$ olsun. $\cos 60^\circ = \frac{1}{2}$ olduğundan, $\theta = 20^\circ$ için @eq:moivre-cos3 eşitliği $4x^3 - 3x = \frac{1}{2}$ verir. Yani şu denklemi elde ederiz:
$$ 8x^3 - 6x - 1 = 0. $$
$100^\circ$ ve $140^\circ$ açıları da $\cos 3\theta = \frac{1}{2}$ eşitliğini sağlar, çünkü $300^\circ$ ve $420^\circ$ sırasıyla $-60^\circ$ ve $60^\circ$ ile aynı yönü gösterir. Böylece bu üçüncü dereceden denklemin üç kökü $\cos 20^\circ$, $\cos 100^\circ$ ve $\cos 140^\circ$ olur (@fig:moivre-triple-angle). Bunlar üç farklı gerçek sayıdır.
:::

::: figure fig:moivre-triple-angle {fig=s23-moivre-triple-angle width=0.7}
$y = 4x^3 - 3x$ eğrisi ve $y = \frac{1}{2}$ doğrusu. $x = \cos 20^\circ$, $\cos 100^\circ$ ve $\cos 140^\circ$ noktalarında kesişirler. Bunlar $8x^3 - 6x - 1 = 0$ denkleminin üç gerçek köküdür.
:::

Bu üçüncü dereceden denklemin üç gerçek kökü vardır. Bölüm 6, üçüncü dereceden denklemlerin formülünün bu tür gerçek kökleri yalnızca karmaşık sayılar üzerinden dolambaçlı bir yolla verdiğini anlattı. Burada kökleri bir kosinüsle bulduk.

## Kosinüslerin kuvvetleri

Ters yöne de gidebilir ve $\cos^n\theta$ ifadesini $n\theta$, $(n - 2)\theta$ ve benzeri açıların kosinüsleriyle yazabiliriz. Bu tür formüller, analizde $\cos^n\theta$ ifadesinin integralini almaya yardım eder. Araç, sonraki önermedir.

::: proposition prop:moivre-z-plus-inverse (Tersiyle toplamlar)
$z = \cos\theta + i\sin\theta$ olsun. Her $n$ tam sayısı için şu eşitlikler geçerlidir:
$$ z^n + \frac{1}{z^n} = 2\cos n\theta \quad\text{ve}\quad z^n - \frac{1}{z^n} = 2i\sin n\theta. $$ {#eq:moivre-z-plus-inverse}
:::

::: proof
@thm:moivre-formula gereğince $z^n = \cos n\theta + i\sin n\theta$ ve $z^{-n} = \cos(-n\theta) + i\sin(-n\theta) = \cos n\theta - i\sin n\theta$ olur. Bu iki eşitliği toplayın ve çıkarın.
:::

::: lean prop:moivre-z-plus-inverse
:::

Demek ki $z^n$ ve $z^{-n}$, gerçek eksene göre birbirinin yansımasıdır ve toplamları gerçek bir sayıdır (@fig:moivre-z-plus-inverse).

::: figure fig:moivre-z-plus-inverse {fig=s23-moivre-z-plus-inverse width=0.55}
$|z| = 1$ için $z$ ve $1/z = \bar z$ noktaları gerçek eksene göre birbirinin yansımasıdır. Toplamları bir eşkenar dörtgenin dördüncü köşesi, yani $2\cos\theta$ gerçek sayısıdır.
:::

::: example ex:moivre-cos-cubed
$z = \cos\theta + i\sin\theta$ olsun, yani $2\cos\theta = z + z^{-1}$. Binom teoremi şunu verir:
$$ (z + z^{-1})^3 = z^3 + 3z + 3z^{-1} + z^{-3} = (z^3 + z^{-3}) + 3(z + z^{-1}). $$
@eq:moivre-z-plus-inverse eşitliğine göre bu, $8\cos^3\theta = 2\cos 3\theta + 6\cos\theta$ olduğunu söyler. Buradan şu çıkar:
$$ \cos^3\theta = \tfrac{1}{4}(\cos 3\theta + 3\cos\theta). $$
Aynı biçimde, $(z + z^{-1})^4 = (z^4 + z^{-4}) + 4(z^2 + z^{-2}) + 6$ eşitliği şunu verir:
$$ \cos^4\theta = \tfrac{1}{8}(\cos 4\theta + 4\cos 2\theta + 3). $$
:::

::: check chk:moivre-multiple
1. $\cos\theta = \frac{1}{3}$ ise $\cos 3\theta$ kaçtır?
2. @eq:moivre-sin3 ile $\theta = \pi/6$ için $\sin 3\theta$ değerini hesaplayın ve $\sin(\pi/2)$ ile karşılaştırın.
3. $\sin^3\theta = \frac{1}{4}(3\sin\theta - \sin 3\theta)$ eşitliğini göstermek için $(z - z^{-1})^3$ ifadesini açın.
:::
