---
title: "Koniklerin arasında parabol"
source: content/S24-precalculus/04-conic-sections/04-con-parabola.md
source_hash: "b9374d73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15, parabolü $y = ax^2$ grafiği ve onun ötelemeleri olarak tanımıştı. @ex:con-three-cuts örneği, bir koninin bir ana doğruya paralel bir düzlemle kesitinde parabolü yeniden buldu. Bu kısım iki parabolün aynı eğri olduğunu kontrol eder, bütün parabollerin tek bir biçimde olduğunu gösterir ve parabolü bir elips ailesinin sonunda bulur.

## Bir ana doğruya paralel kesit

::: proposition prop:con-parabola-cut (Paralel kesit bir paraboldür)
Düzlemin eğimi $\theta = 90^\circ - \alpha$ ise kesit, düzlemin $(u, v)$ koordinatlarında şu paraboldür:
$$ u = p\,v^2 - \frac{d}{2\sin\theta}, \qquad p = \frac{1}{2k^2 d \sin\theta}, $$
ve bu parabolün tepe noktası $u = -\frac{d}{2\sin\theta}$, $v = 0$ noktası, simetri ekseni ise $u$ eksenidir.
:::

::: proof
@prop:con-cut önermesi gereğince $A = 0$ olduğundan kesit, $B = 2k^2 d\sin\theta > 0$ ve $C = k^2d^2$ olmak üzere $v^2 = Bu + C$ denklemidir. $u$ için çözelim: $u = \frac{v^2 - C}{B} = \frac{v^2}{B} - \frac{C}{B}$ ve $\frac{C}{B} = \frac{d}{2\sin\theta}$.
:::

Demek ki kesit, S15 anlamında bir paraboldür. Yalnız iki eksenin rolleri yer değiştirmiştir: $u$, $v$'nin ikinci dereceden bir fonksiyonudur. Parabol, düzlemin eğimi boyunca koninin tepe noktasından uzağa doğru açılır. Onun [[axis-of-symmetry|simetri ekseni]], $D$ noktasından geçen en dik eğimli doğru olan $u$ eksenidir.

## Bütün parabollerin biçimi aynıdır

İki çember her zaman aynı biçimdedir: biri ötekinin büyütmesidir. İki elips öyle olmak zorunda değildir. $\frac{x^2}{4} + y^2 = 1$ elipsi eninin iki katı kadar uzundur, $\frac{x^2}{100} + y^2 = 1$ elipsi ise eninin on katı kadar uzundur ve hiçbir büyütme bu oranı değiştirmez. Paraboller ise çemberler gibi davranır.

::: proposition prop:con-parabolas-similar (Bütün paraboller benzerdir)
Her $a > 0$ için, orijin merkezli ve ölçek çarpanı $a$ olan $(x, y) \mapsto (ax, ay)$ büyütmesi, $y = ax^2$ parabolünü $y = x^2$ parabolünün üzerine taşır. Bu yüzden herhangi iki parabol benzer şekillerdir.
:::

::: proof
$(x, y)$, $y = ax^2$ üzerinde olsun ve $X = ax$, $Y = ay$ olsun. O zaman $Y = a \cdot ax^2 = (ax)^2 = X^2$ olur, yani $(X, Y)$ noktası $Y = X^2$ üzerindedir. Tersine, $Y = X^2$ olan bir $(X, Y)$ noktası, $\frac{Y}{a} = a\left(\frac{X}{a}\right)^2$ eşitliğini sağlayan $\left(\frac{X}{a}, \frac{Y}{a}\right)$ noktasından gelir. $a < 0$ için önce $x$ eksenine göre yansıtın. Diğer her parabol, bir $y = ax^2$ parabolünün ötelenmişi ya da döndürülmüşüdür ve bu biçimi değiştirmez.
:::

@fig:con-parabolas-similar, $y = x^2$ parabolünden $y = \frac{x^2}{2}$ parabolüne giden, çarpanı 2 olan büyütmeyi gösteriyor. Daha geniş olan parabol, dar olanın bir büyüteçle görünüşüdür. Bir grafikte yassı görünen parabol, yalnızca küçük bir ölçekte çizilmiş bir paraboldür: uzaklaştırırsanız daralır. Bu yüzden, farklı büyüklükteki parabollerden kesilen bir uydu çanağı ile bir araba farı aynı biçimde olabilir.

::: figure fig:con-parabolas-similar {fig=s24-con-parabolas-similar width=0.75}
$y = x^2$ ve $y = \frac{x^2}{2}$ parabolleri. Merkezi $(0, 0)$ ve ölçek çarpanı 2 olan büyütme, birincinin her noktasını kesikli ışınlar boyunca ikincinin bir noktasına taşır.
:::

::: pitfall pit:con-parabola-not-hyperbola (Bir kol parabol değildir)
Bir hiperbolün bir kolu, tepe noktasının yakınında bir parabole çok benzer, ama parabol değildir. Uzakta kol, doğrusal asimptotları boyunca gider. Parabolün ise asimptotu yoktur: eğimi sürekli büyür. $y = x^2$ için $(n, n^2)$ noktasından $(n + 1, (n + 1)^2)$ noktasına giden kirişin eğimi $2n + 1$'dir ve sınırsız büyür.
:::

## Elipslerin sonundaki parabol

Tepe noktasını $(0, 0)$ ve odağı $(1, 0)$ olarak sabitleyin ve bu uçla gitgide daha uzun elipsler çizin. Yarı asal ekseni $a$ olan ve sol tepe noktası orijinde bulunan bir elipsin merkezi $(a, 0)$'dır. Sol odağı $(a - c, 0)$ noktasındadır, yani $a - c = 1$ ve $c = a - 1$. O zaman $b^2 = a^2 - (a - 1)^2 = 2a - 1$ olur ve elipsin denklemi şudur:
$$ \frac{(x - a)^2}{a^2} + \frac{y^2}{2a - 1} = 1. $$

::: proposition prop:con-ellipse-limit (Elipslerin limiti olarak parabol)
Tepe noktası $(0, 0)$, odağı $(1, 0)$ ve yarı asal ekseni $a$ olan elips şu eğridir:
$$ y^2 = \left(2 - \frac{1}{a}\right)\left(2x - \frac{x^2}{a}\right). $$
Sabit her $x$ için, $a$ sınırsız büyürken sağ taraf $4x$'e yaklaşır.
:::

::: proof
$(x - a)^2 = x^2 - 2ax + a^2$ ifadesini açın ve $a^2$'ye bölün: ilk kesir $\frac{x^2}{a^2} - \frac{2x}{a} + 1$ olur. 1, sağ taraftakiyle sadeleşir ve şu eşitlik kalır:
$$ \frac{y^2}{2a - 1} = \frac{2x}{a} - \frac{x^2}{a^2} = \frac{1}{a}\left(2x - \frac{x^2}{a}\right). $$
$2a - 1$ ile çarpın ve $\frac{2a - 1}{a} = 2 - \frac{1}{a}$ eşitliğini kullanın. Sabit bir $x$ için $a$ büyüdükçe $\frac{1}{a}$ ve $\frac{x^2}{a}$ sıfıra yaklaşır, bu yüzden çarpım $2 \cdot 2x = 4x$'e yaklaşır.
:::

@fig:con-family aileyi gösteriyor. Tablo, odağın üstündeki nokta olan $x = 1$ için $y^2$ değerini veriyor.

| $a$ | 1.5 | 3 | 6 | 100 | parabol |
|---|---|---|---|---|---|
| $x = 1$ için $y^2$ | 1.78 | 2.78 | 3.36 | 3.96 | 4 |

::: figure fig:con-family {fig=s24-con-family width=0.45}
$a = 1.5$, 3 ve 6 için tepe noktası $(0, 0)$ ve odağı $F = (1, 0)$ olan elipsler ile $y^2 = 4x$ parabolü (kalın). Elips ne kadar uzunsa orijinin yakınında parabole o kadar sıkı sarılır.
:::

$y^2 = 4x$ parabolü, tepe noktası $(0, 0)$ ve odağı $(1, 0)$ olan, öbür ucu sonsuza giden elipstir. İkinci odağı da onunla birlikte gitmiştir. Bu anlamda $(1, 0)$ noktası $y^2 = 4x$ parabolünün bir odağıdır ve Bölüm 5, bu odağın doğrultman denen bir doğruyla birlikte kendi başına bir anlamı olduğunu gösterir.

::: example ex:con-parabola-family (Aileyi ölçeklemek)
$(1, 0)$ odağını, $f > 0$ olmak üzere $(f, 0)$ ile değiştirin. Her uzunluk $f$ ile çarpılır ve limit, $\frac{y^2}{f^2} = 4\frac{x}{f}$, yani $y^2 = 4fx$ parabolüdür. Örneğin $y^2 = 12x$ parabolünün odağı $(3, 0)$'dır ve $x^2 = 4fy$, yukarı doğru açılacak biçimde döndürülmüş aynı paraboldür: $y = \frac{x^2}{4f}$. Bu yüzden $y = x^2$ parabolünün odağı $\left(0, \frac{1}{4}\right)$'tür.
:::

::: check chk:con-parabola
1. $y = 3x^2$ parabolü hangi büyütmeyle $y = x^2$ olur? $(1, 3)$ noktasında kontrol edin.
2. $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsi $\frac{x^2}{36} + \frac{y^2}{16} = 1$ elipsine benzer mi? $\frac{x^2}{4} + \frac{y^2}{1} = 1$ elipsine?
3. Tepe noktası $(0, 0)$, odağı $(1, 0)$ ve $a = 5$ olan elipsi bulun, ayrıca $x = 1$ için $y^2$ değerini bulun.
4. $y^2 = 8x$ ve $y = \frac{x^2}{8}$ parabollerinin odağını bulun.
:::
