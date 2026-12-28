---
title: Vieta atlaması
source: content/T1-elementary-number-theory/12-olympiad-methods/03-oly-vieta.md
source_hash: "91f55dd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün girişinde, bir denklemin bir çözümünü, ikinci dereceden bir denklemin bir kökünü öbür köküyle değiştirerek daha küçük bir çözüme dönüştürdük. $x^2 - sx + q = 0$ denkleminin iki kökünün toplamı $s$, çarpımı $q$'dur. Bu yüzden bir kök, denklemi çözmeden öbür kökü verir.

::: definition def:oly-vieta-jump (Vieta atlaması)
$F(x, y) = x^2 - B(y) x + C(y)$ olsun. Burada $B$ ve $C$ tam sayı katsayılı polinomlardır. $(x, y)$, $F(x, y) = 0$ denkleminin bir tam sayı çözümü ise
$$
x' = B(y) - x, \qquad \text{ve} \qquad x' = C(y)/x \ \text{ eğer } x \neq 0 ,
$$
öbür köktür ve $(x', y)$ yine bir tam sayı çözümüdür. $(x, y)$ ikilisinden $(x', y)$ ikilisine geçen adıma, ya da aynı adımın $y$ için yapılmasına bir Vieta adımı denir. Bu tür adımları kullanan bir inişe (@prop:dio-descent) **Vieta atlaması** (Vieta jumping) denir.
:::

::: lean def:oly-vieta-jump
:::

$x'$ için birinci biçim, onun bir tam sayı olduğunu gösterir. İkinci biçim ise büyüklüğünü ve işaretini sınırlar. Girişteki problem şudur.

::: proposition prop:oly-imo1988 (IMO 1988, Problem 6)
$a$ ve $b$ pozitif tam sayılar ise ve $k = (a^2 + b^2)/(ab + 1)$ bir tam sayı ise $k$ bir karedir.
:::

::: proof
$k$'nin kare olmadığını varsayalım. $x^2 + y^2 = k(xy + 1)$ denkleminin, $(a, b)$ ikilisini de içeren pozitif tam sayı çözümleri arasından $x + y$ toplamı en küçük olanı seçelim ve simetri nedeniyle $x \geq y$ alalım. $t^2 - ky \cdot t + (y^2 - k) = 0$ denkleminin öbür kökü şudur:
$$
x' = ky - x = \frac{y^2 - k}{x} .
$$
$y^2 \neq k$ olduğundan $x'$ sıfır değildir. $x' < 0$ ise $x'^2 + y^2 = k(x'y + 1) \leq 0$ olur ve bu yanlıştır. Bu yüzden $x' \geq 1$ ve $x' < y^2/x \leq x$ bulunur. O zaman $(x', y)$ pozitif tam sayılardan oluşan bir çözümdür ve $x' + y < x + y$ olur. Bu, $(x, y)$ seçimine aykırıdır.
:::

Engel, Avustralya problem komitesinin altı üyesinden hiçbirinin bu problemi çözemediğini ve olimpiyatta on bir öğrencinin tam çözüm verdiğini aktarır [@engel1998]. Bölümü $k = m^2$ olan bir çözümden başlayan aynı iniş, @fig:oly-vieta-descent içindeki resimde görüldüğü gibi $(m, 0)$ ya da $(0, m)$ ikilisinde biter. Geriye doğru okunduğunda bütün çözümler $x_0 = 0$, $x_1 = m$ ve $x_{i+1} = m^2 x_i - x_{i-1}$ ile elde edilir.

::: figure fig:oly-vieta-descent {fig=t1-oly-vieta-descent width=0.55}
$k = 4$ ve $k = 9$ için $x^2 - kxy + y^2 = k$ denkleminin inişi, logaritmik ölçeklerle. Her atlama büyük bileşeni öbür kökle değiştirir, bu yüzden yol her adımda $x = y$ köşegenini keser. $k = 4$ için yol $(21\,728, 5822)$ ikilisinden $(8, 2)$ ikilisine, $k = 9$ için $(18\,957, 2133)$ ikilisinden $(3, 27)$ ikilisine iner. Bir atlama daha yapılırsa bir bileşen 0 olur.
:::

## Markov üçlüleri

1879'da Markov, kuadratik formlar üzerine çalışmasında
$$
x^2 + y^2 + z^2 = 3xyz
$$
denklemini inceledi [@markov1879; @markov1880]. Pozitif tam sayılardan oluşan bir çözüme **Markov üçlüsü** (Markov triple) denir ve bileşenlerine Markov sayıları denir. $x$ ve $y$ sabit tutulduğunda denklem $z$ için ikinci dereceden bir denklemdir ve kökler toplamı $3xy$'dir. Bu yüzden $z \mapsto 3xy - z$ bir Vieta adımıdır; $x$ ve $y$ için de aynısı geçerlidir. $(1, 1, 1)$ üçlüsünden başlayan atlamalar önce $(1, 1, 2)$, sonra $(1, 2, 5)$, sonra $(1, 5, 13)$ ve $(2, 5, 29)$ üçlülerini verir.

::: theorem thm:oly-markov-tree (Markov ağacı)
Bir Markov üçlüsünü $x \leq y \leq z$ olarak yazın. Üçlü $(1, 1, 1)$ ya da $(1, 1, 2)$ değilse $x < y < z$ olur ve $z \mapsto 3xy - z$ atlaması, en büyük bileşeni $y < z$ olan bir Markov üçlüsü verir. Böylece her Markov üçlüsü, bir Vieta adımları zinciriyle $(1, 1, 1)$ üçlüsünden elde edilir.
:::

::: proof
$x = y$ ise $z^2 = x^2(3z - 2)$ olur, dolayısıyla $x \mid z$ bulunur. $z = xw$ yazılırsa $w^2 = 3xw - 2$ olur, yani $w \mid 2$ bulunur. O zaman $w = 1$ için $(1, 1, 1)$, $w = 2$ için $(1, 1, 2)$ elde edilir. $x < y = z$ ise $x^2 = y^2(3x - 2) \geq y^2$ olur ve bu yanlıştır. Demek ki $x < y < z$ olur.

$f(t) = t^2 - 3xy \cdot t + x^2 + y^2$ polinomunun kökleri $z$ ve $z' = 3xy - z = (x^2 + y^2)/z > 0$ sayılarıdır. Şimdi $f(y) = x^2 - y^2(3x - 2) \leq x^2 - y^2 < 0$ olur, dolayısıyla $y$ iki kökün kesin olarak arasındadır: $z' < y < z$. Yeni $x, z', y$ üçlüsünün en büyük bileşeni $y$'dir. İşlemi tekrarlarsak en büyük bileşen küçülür ve $(1, 1, 2)$ ya da $(1, 1, 1)$ üçlüsüne ulaşırız. $(1, 1, 2)$ ise $(1, 1, 1)$ üçlüsüne atlar. Zinciri tersine çevirmek son iddiayı ispatlar.
:::

$x < y < z$ iken $x$ ve $y$ için yapılan atlamalar $3yz - x > z$ ve $3xz - y > z$ verir. Bu yüzden ilk üçü dışındaki her üçlünün bir küçük komşusu ve iki büyük komşusu vardır ve üçlüler @fig:oly-markov-tree içindeki resimdeki ağacı oluşturur. 1000'in altındaki Markov sayıları 1, 2, 5, 13, 29, 34, 89, 169, 194, 233, 433, 610 ve 985'tir. $(1, 5, 13), (1, 13, 34), \dots$ dalı Fibonacci sayılarından, $(2, 5, 29), (2, 29, 169), \dots$ dalı Pell sayılarından oluşur.

::: figure fig:oly-markov-tree {fig=t1-oly-markov-tree width=1.0}
5\. derinliğe kadar Markov ağacı. $(1, 1, 1)$, $(1, 1, 2)$ ve $(1, 2, 5)$ üçlülerinden sonra her $(x, y, z)$ üçlüsünün iki çocuğu vardır: $(x, z, 3xz - y)$ ve $(y, z, 3yz - x)$. En alttaki dal $x = 1$ değerini korur ve indeksi tek sayı olan Fibonacci sayılarını içerir.
:::

Frobenius 1913'te her Markov sayısının yalnızca bir üçlünün en büyük bileşeni olduğu sanısını ortaya attı. Bu teklik sanısı hâlâ açıktır [@aigner2013]. @alg:oly-markov algoritması ağacı atlamalarla listeler ve test, sonucu 200'e kadar bütün üçlülerin aranmasıyla karşılaştırır.

::: algorithm alg:oly-markov (Bir sınıra kadar Markov üçlüleri)
1. girdi: bir $L$ sınırı; kuyruğu $(1, 1, 1)$ ile başlatın
2. kuyruk boş olmadığı sürece ondan bir $(x, y, z)$ üçlüsü alın
3. | $(3yz - x, y, z)$, $(x, 3xz - y, z)$, $(x, y, 3xy - z)$ atlamalarının her biri için:
4. | | yeni üçlüyü sıralayın; en büyük bileşeni en çok $L$ ise ve üçlü yeniyse kuyruğa ekleyin
5. görülen üçlüleri döndürün
:::

```go file=examples/T1/olympiad/olympiad.go region=markov
// Triple is a solution x <= y <= z of x^2 + y^2 + z^2 = 3xyz.
type Triple [3]int64

// Markov returns the Markov triples with largest entry at most limit. It
// starts at (1, 1, 1) and jumps each entry to its other root:
// z -> 3xy - z, and likewise for x and y. A jump that makes the largest
// entry larger leads to a child in the tree.
func Markov(limit int64) []Triple {
    sorted := func(x, y, z int64) Triple {
        t := Triple{x, y, z}
        slices.Sort(t[:])
        return t
    }
    seen := map[Triple]bool{{1, 1, 1}: true}
    queue := []Triple{{1, 1, 1}}
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        x, y, z := t[0], t[1], t[2]
        for _, u := range []Triple{
            sorted(3*y*z-x, y, z), sorted(x, 3*x*z-y, z), sorted(x, y, 3*x*y-z),
        } {
            if u[2] <= limit && !seen[u] {
                seen[u] = true
                queue = append(queue, u)
            }
        }
    }
    out := make([]Triple, 0, len(seen))
    for t := range seen {
        out = append(out, t)
    }
    slices.SortFunc(out, func(s, t Triple) int {
        return cmp.Or(cmp.Compare(s[2], t[2]), cmp.Compare(s[1], t[1]), cmp.Compare(s[0], t[0]))
    })
    return out
}
```

::: check chk:oly-vieta
1. $(27, 240)$ ikilisinin bir tam sayı $k$ için $x^2 + y^2 = k(xy + 1)$ denklemini sağladığını kontrol edin ve bir bileşen 0 olana kadar aşağı atlayın.
2. Markov ağacında $(5, 29, 433)$ üçlüsünün çocuklarını bulun.
3. $x \leq y \leq z$ olan bir Markov üçlüsü $(x, y, z)$ için $\gcd(x, y) = 1$ olduğunu gösterin.
:::
