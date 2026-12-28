---
title: Kosinüs ve sinüslerin toplamları
source: content/S23-vectors-and-complex-numbers/09-de-moivre/03-sums.md
source_hash: "a10c61c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\cos\theta + \cos 2\theta + \dots + \cos 10\theta$ toplamı kaça eşittir? Yalnızca gerçek sayılarla bu toplam zordur. Karmaşık sayılarla ise bir geometrik serinin gerçek kısmıdır ve geometrik bir seriyi nasıl toplayacağımızı biliriz.

## Bir geometrik seri

$z = \cos\theta + i\sin\theta$ olsun ve $z \ne 1$ olsun. Her pozitif $n$ tam sayısı için şu eşitlik geçerlidir:
$$ 1 + z + z^2 + \dots + z^{n - 1} = \frac{z^n - 1}{z - 1}. $$ {#eq:moivre-geometric}
Bunu kontrol etmek için iki tarafı $z - 1$ ile çarpın. @thm:moivre-formula gereğince sol taraf şuna eşittir:
$$ \sum_{k = 0}^{n - 1} \cos k\theta + i \sum_{k = 0}^{n - 1} \sin k\theta. $$
Demek ki istediğimiz iki toplam, @eq:moivre-geometric eşitliğinin sağ tarafının gerçek kısmı ve sanal kısmıdır. Bu kısımları bulmak için payı ve paydayı kutupsal biçimde yazarız. Sonraki lemma bunu yapar.

::: lemma lem:moivre-half-angle (Yarım açılar)
Her gerçek $\varphi$ sayısı için şu eşitlik geçerlidir:
$$ 1 - (\cos\varphi + i\sin\varphi) = -2i\sin\frac{\varphi}{2}\left(\cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}\right). $$
:::

::: proof
$u = \cos\frac{\varphi}{2} + i\sin\frac{\varphi}{2}$ olsun. @thm:moivre-formula gereğince $u^2 = \cos\varphi + i\sin\varphi$ olur ve @prop:moivre-z-plus-inverse gereğince $u^{-1} - u = -2i\sin\frac{\varphi}{2}$ olur. Böylece şunu buluruz:
$$ 1 - u^2 = u(u^{-1} - u) = -2i\sin\frac{\varphi}{2} \cdot u. $$
:::

::: lean lem:moivre-half-angle
:::

## Toplam formülü

::: theorem thm:moivre-cos-sum (Kosinüs ve sinüslerin toplamları)
$\theta$, $2\pi$'nin katı olmayan bir gerçek sayı olsun ve $n$ pozitif bir tam sayı olsun. O zaman şu eşitlikler geçerlidir:
$$ \sum_{k = 0}^{n - 1} \cos k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \cos\frac{(n - 1)\theta}{2}, \qquad \sum_{k = 0}^{n - 1} \sin k\theta = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \sin\frac{(n - 1)\theta}{2}. $$ {#eq:moivre-cos-sum}
:::

::: proof
$z = \cos\theta + i\sin\theta$ olsun. $\theta$, $2\pi$'nin katı olmadığı için $z \ne 1$ ve $\sin(\theta/2) \ne 0$ olur. Bu ispatta $\cos\varphi + i\sin\varphi$ yerine $\operatorname{cis}\varphi$ yazalım. @thm:moivre-formula gereğince $z^n = \operatorname{cis} n\theta$ olur. @lem:moivre-half-angle önce $\varphi = n\theta$ için, sonra $\varphi = \theta$ için uygulanırsa şunu buluruz:
$$ \frac{z^n - 1}{z - 1} = \frac{1 - z^n}{1 - z} = \frac{-2i\sin(n\theta/2)\operatorname{cis}(n\theta/2)}{-2i\sin(\theta/2)\operatorname{cis}(\theta/2)} = \frac{\sin(n\theta/2)}{\sin(\theta/2)} \operatorname{cis}\frac{(n - 1)\theta}{2}. $$
Son adımda @prop:polar-quotient önermesini kullandık. Bu sayının gerçek kısmı ve sanal kısmı, @eq:moivre-cos-sum eşitliğinin iki sağ tarafıdır. @eq:moivre-geometric gereğince bunlar iki toplama eşittir.
:::

::: lean thm:moivre-cos-sum
:::

::: example ex:moivre-sum-30
$n = 6$ ve $\theta = \pi/6$ olsun. O zaman $n\theta/2 = \pi/2$ ve $(n - 1)\theta/2 = 5\pi/12$ olur. Böylece şunu buluruz:
$$ \sum_{k = 0}^{5} \cos\frac{k\pi}{6} = \frac{\cos(5\pi/12)}{\sin(\pi/12)} = 1, \qquad \sum_{k = 0}^{5} \sin\frac{k\pi}{6} = \frac{\sin(5\pi/12)}{\sin(\pi/12)} = 2 + \sqrt{3}. $$
$\cos 75^\circ = \sin 15^\circ$ olduğu için ilk değer $1$'dir. İkincisi için $\sin 75^\circ/\sin 15^\circ = \cot 15^\circ = 2 + \sqrt{3}$ olur. İlk toplamı doğrudan kontrol edin: $1 + \frac{\sqrt{3}}{2} + \frac{1}{2} + 0 - \frac{1}{2} - \frac{\sqrt{3}}{2} = 1$.
:::

@fig:moivre-sum-arc içindeki resim geometriyi gösteriyor. $1, z, \dots, z^{n - 1}$ okları $1$ uzunluğundadır ve her biri bir öncekinden $\theta$ kadar daha fazla döner. Bu oklar uç uca eklenince düzgün bir çokgenin kenarları boyunca ilerler. Kısmi toplamlar $\frac{1 - z^k}{1 - z} = \frac{1}{1 - z} - \frac{z^k}{1 - z}$ olduğu için hepsinin $\frac{1}{1 - z}$ noktasına uzaklığı $\frac{1}{|1 - z|}$'dir. Toplam, $0$'dan son uca giden kiriştir.

::: figure fig:moivre-sum-arc {fig=s23-moivre-sum-arc width=0.95}
$z = \cos 30^\circ + i\sin 30^\circ$ için $1 + z + \dots + z^5$ toplamı. (a) Uç uca eklenen altı birim ok; her biri bir öncekinden $30^\circ$ döner. (b) Uçları merkezi $\frac{1}{1 - z}$ olan bir çember üzerindedir. (c) Toplam, $0$'dan son uca giden, uzunluğu $1/\sin 15^\circ$ olan kiriştir.
:::

## Bir tam dönüş

::: corollary cor:moivre-full-turn (Bir tam dönüş)
$n \ge 2$ olsun ve $\theta = 2\pi/n$ olsun. O zaman şu eşitlikler geçerlidir:
$$ \sum_{k = 0}^{n - 1} \cos\frac{2\pi k}{n} = 0 \quad\text{ve}\quad \sum_{k = 0}^{n - 1} \sin\frac{2\pi k}{n} = 0. $$
:::

::: proof
Burada $\theta$, $2\pi$'nin katı değildir ve $\sin(n\theta/2) = \sin\pi = 0$ olur. Bu yüzden @eq:moivre-cos-sum eşitliğindeki iki toplam da $0$'dır.
:::

::: lean cor:moivre-full-turn
:::

Resimde $n$ ok toplamda bir tam dönüş yapar. Bu yüzden oklar $n$ kenarlı düzgün bir çokgen olarak kapanır ve $0$'a geri döner (@fig:moivre-closed-polygon). Bu, fizikteki kuvvetler için de bir sonuç verir: düzgün bir çokgenin yönlerindeki $n$ eşit kuvvet dengededir.

::: figure fig:moivre-closed-polygon {fig=s23-moivre-closed-polygon width=0.8}
$\theta = 2\pi/n$ için $1, z, \dots, z^{n - 1}$ okları uç uca eklendiğinde düzgün bir çokgen olarak kapanır, bu yüzden toplamları $0$'dır. (a) $n = 5$. (b) $n = 8$.
:::

::: check chk:moivre-sums
1. $1 + i + i^2 + \dots + i^7$ toplamını hesaplayın.
2. @cor:moivre-full-turn sonucunu $n = 5$ ile kullanarak $\cos 72^\circ + \cos 144^\circ = -\frac{1}{2}$ olduğunu gösterin.
3. @thm:moivre-cos-sum teoremi neden $\theta = 2\pi$ durumunu dışarıda bırakır? $\theta = 2\pi$ için iki toplam nedir?
:::
