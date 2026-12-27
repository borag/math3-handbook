---
title: Markov denklemi
source: content/T8-diophantine-approximation/02-continued-fractions-revisited/04-dcfr-markov.md
source_hash: "a1f2a5f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Spektrumun ilk üç değeri aynı biçimdedir:
$$ \sqrt5 = \sqrt{9 - \tfrac{4}{1^2}}, \qquad \sqrt8 = \sqrt{9 - \tfrac{4}{2^2}}, \qquad \frac{\sqrt{221}}{5} = \sqrt{9 - \tfrac{4}{5^2}} . $$
$1, 2, 5$ sayılarından sonra hangi sayılar gelir? Markov cevabı şu denklemde buldu:
$$ x^2 + y^2 + z^2 = 3xyz . $$ {#eq:dcfr-markov}

::: definition def:dcfr-markov-number (Markov sayısı)
@eq:dcfr-markov denkleminin pozitif tam sayılardaki bir çözümünün bir elemanına **Markov sayısı** (Markov number) denir.
:::

Pozitif tam sayılardaki bir çözüm bir [[markov-triple|Markov üçlüsü]] olur. Elemanlarını $x \leq y \leq z$ sırasıyla yazarız. Denklem simetriktir, bu yüzden bununla bir şey kaybetmeyiz.

## Çözümlerin ağacı

İki elemanı, örneğin $x$ ve $y$'yi sabit tutalım. O zaman $z$, $X^2 - 3xyX + x^2 + y^2$ polinomunun bir köküdür ve öbür kök $3xy - z$'dir. Böylece her $(x, y, z)$ üçlüsünün üç komşusu vardır: bir elemanın yerine, onun ikinci dereceden denkleminin öbür kökünü koyun. T1 küçük komşuyu kullandı. Bizim üçüne de ihtiyacımız var.

::: theorem thm:dcfr-markov-tree (Markov üçlülerinin ağacı) {lean="none: Mathlib has no Markov equation; an exercise proves the descent step"}
$x \leq y \leq z$, ne $(1, 1, 1)$ ne de $(1, 1, 2)$ olan bir Markov üçlüsü olsun.

1. $x < y < z$ olur. $z$'nin yerine $3xy - z$ konan komşunun en büyük elemanı $y$'dir. $y$'nin yerine $3xz - y$ konan ve $x$'in yerine $3yz - x$ konan komşuların en büyük elemanları bu sayılardır ve $z < 3xz - y < 3yz - x$ olur.
2. Komşu olan iki üçlü arasına bir ayrıt çizin. O zaman bütün Markov üçlüleri, kökü $(1, 1, 1)$ olan bir ağaç oluşturur. Ağacın ilk üçlüleri $(1,1,1)$, $(1,1,2)$, $(1,2,5)$ üçlüleridir ve $(1, 2, 5)$ üçlüsünden başlayarak her üçlünün, en büyük elemanı daha büyük olan tam iki komşusu vardır.
:::

İspatın planı bir iniştir. Yalnız bir komşunun en büyük elemanı daha küçüktür, bu yüzden her üçlüden aşağıya tek bir yol vardır ve bu yol kökte bitmek zorundadır.

::: proof
@thm:oly-markov-tree gereğince $x < y < z$ olur ve $(x, y, 3xy - z)$, en büyük elemanı $y$ olan bir üçlüdür. Öbür iki komşu için $3xz - y \geq 3z - y > 2z$ ve $(3yz - x) - (3xz - y) = (y - x)(3z + 1) > 0$ olur. Bu, birinci maddeyi ispatlar.

İkinci madde için bir üçlünün en büyük elemanına onun yüksekliği diyelim. $(1, 1, 1)$ üçlüsünün üç komşusu $(1, 1, 2)$ üçlüsüdür, yani üçü de aynı üçlüdür. $(1, 1, 2)$ üçlüsünün komşuları $(1, 1, 1)$ ve iki kez $(1, 2, 5)$ üçlüsüdür, çünkü $3\cdot1\cdot2 - 1 = 5$. Birinci maddeye göre diğer her üçlünün, yüksekliği daha küçük olan tek bir komşusu ve yüksekliği daha büyük olan iki komşusu vardır.

Herhangi bir üçlüden başlayın ve tekrar tekrar alçak komşuya gidin. Yükseklik bir pozitif tam sayıdır ve azalır, bu yüzden yol biter ve yalnızca $(1, 1, 1)$ üçlüsünde bitebilir. Demek ki çizge bağlantılıdır. Çizgenin bir döngüsü olduğunu varsayalım. Döngü üzerinde yüksekliği en büyük olan bir üçlü alın. Birbirinden farklı iki komşu üçlünün yükseklikleri hiçbir zaman aynı değildir, bu yüzden bu üçlünün döngü üzerindeki her iki komşusu da daha alçaktır ve bu komşular birbirinden farklıdır. Ama hiçbir üçlünün kendisinden daha alçak iki komşusu yoktur. Demek ki döngü yoktur ve çizge bir ağaçtır.
:::

@fig:dcfr-markov-tree ağacın beş düzeyini gösteriyor.

::: figure fig:dcfr-markov-tree {fig=t8-dcfr-markov-tree width=1.0}
$(1, 2, 5)$ üçlüsünden başlayarak Markov üçlülerinin ağacı. Çocuklardan biri en küçük elemanı, öbürü ortadaki elemanı değiştirir. Yeni en büyük eleman koyu yazılmıştır. Daha kalın iki yol, $1$ elemanını içeren üçlüleri (üstte) ve $2$ elemanını içeren üçlüleri (altta) taşır.
:::

Üstteki kalın yol $1$ elemanını içeren üçlüleri taşır: $1, 2, 5, 13, 34, 89, \dots$ Markov sayıları, birer atlanarak alınan Fibonacci sayılarıdır. Alttaki kalın yol $2$ elemanını içeren üçlüleri taşır ve $1, 5, 29, 169, 985, \dots$ sayıları, birer atlanarak alınan Pell sayılarıdır (@exr:dcfr-edges).

Her üçlü bir kez ortaya çıktığı için bir programın, gördüğü üçlülerin bir listesini tutması gerekmez. En büyük eleman her adımda büyür, bu yüzden bir dalı, bir sınırı geçtiğinde durdurabiliriz.

```go file=examples/T8/spectrum/spectrum.go region=tree
// Triple is a solution x <= y <= z of x^2 + y^2 + z^2 = 3xyz.
type Triple struct{ X, Y, Z int64 }

// Children returns the two neighbors of t with a larger largest entry. The
// triple t must be (1, 2, 5) or a triple above it in the tree.
func (t Triple) Children() [2]Triple {
    return [2]Triple{
        {t.X, t.Z, 3*t.X*t.Z - t.Y},
        {t.Y, t.Z, 3*t.Y*t.Z - t.X},
    }
}

// Triples returns the triples with largest entry at most bound, each once.
func Triples(bound int64) []Triple {
    var out []Triple
    for _, t := range []Triple{{1, 1, 1}, {1, 1, 2}} {
        if t.Z <= bound {
            out = append(out, t)
        }
    }
    stack := []Triple{{1, 2, 5}}
    for len(stack) > 0 {
        t := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if t.Z > bound {
            continue
        }
        c := t.Children()
        out, stack = append(out, t), append(stack, c[0], c[1])
    }
    return out
}
```

::: example ex:dcfr-markov-numbers (1000'e kadar olan Markov sayıları)
Program, en büyük elemanı en çok $1000$ olan $13$ üçlü bulur. Markov sayıları şunlardır:
$$ 1, 2, 5, 13, 29, 34, 89, 169, 194, 233, 433, 610, 985 . $$
$\sqrt{9 - 4/m^2}$ sayıları $m = 1, 2, 5, 13, 29$ için $2.2361$, $2.8284$, $2.9732$, $2.9961$, $2.9992$ olur. Bir sonraki, yani $m = 34$ için olan sayı $2.9994$'tür.
:::

## Markov teoremi

::: theorem thm:dcfr-markov (Markov, ispatsız) {lean="none: Mathlib has no Lagrange spectrum"}
Lagrange spektrumunun $3$'ten küçük sayıları, $m$ bir Markov sayısı olmak üzere, tam olarak $\sqrt{9 - 4/m^2}$ sayılarıdır. Markov spektrumunun $3$'ün altındaki elemanları da aynı sayılardır. $1/k(\xi) < 3$ olan her $\xi$ bir karesel irrasyoneldir.
:::

Bu teoreme **Markov spektrum teoremi** (Markov's theorem on the spectrum) denir. Markov onu belirsiz kuadratik formlar üzerine iki makalede ispatladı [@markov1879; @markov1880]. Tam bir ispat [@aigner2013, Bölüm 9] kaynağındadır. @prop:dcfr-period gereğince $2, 2, 1, 1, 1, 1$ periyodu $m = 13$ için olan değeri, $2, 2, 2, 2, 1, 1$ periyodu da $m = 29$ için olan değeri verir. Teoremi yalnızca resmi betimlemek için kullanıyoruz.

Sonsuz sayıda Markov sayısı vardır, bu yüzden sonsuz sayıda değer $3$'ün altında kalır ve $3$'e yakınsar. $3$'ün kendisinde yeni bir şey olur: sayılamaz sayıda sayı için $1/k(\xi) = 3$ olur (@exr:dcfr-uncountable).

## Çözülmemiş bir soru

Her $m > 2$ Markov sayısı bir üçlünün en büyük elemanıdır: $m$, daha büyük bir elemanı olan bir üçlüde geçiyorsa, $m$ en büyük eleman olana kadar aşağı inin. Peki $m$ üçlüyü belirler mi? $m \leq 1000$ için liste $13$ sayı ve $13$ üçlü gösterir, yani belirler. Bunun bütün $m$'ler için geçerli olduğu sanısına biriciklik sanısı denir ve Aigner onu Frobenius'un 1913 tarihli bir makalesine dayandırır [@aigner2013]. 2026-12-24 itibarıyla bu sanı çözülmemiştir. Bir asalın kuvveti için ispatlanmıştır [@langtan2007] ve @exr:dcfr-prime-power bir ispat verir.

::: check chk:dcfr-markov
1. $(2, 5, 29)$ üçlüsünün üç komşusunu bulun.
2. $(5, 29, 433)$ üçlüsünden $(1, 1, 1)$ üçlüsüne inin.
3. $m = 5$ için $\sqrt{9 - 4/m^2}$ sayısını kareköklü bir kesir olarak hesaplayın ve @ex:dcfr-constants ile karşılaştırın.
4. Döngü olmadığının ispatında, hiçbir iki komşunun aynı yükseklikte olmamasına neden ihtiyaç vardır?
:::
