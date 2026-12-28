---
title: Pisagor üçlüleri
source: content/T1-elementary-number-theory/09-diophantine/02-dio-pythagoras.md
source_hash: "84c666f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:dio-pythagorean-triple (Pisagor üçlüsü)
$a^2 + b^2 = c^2$ eşitliğini sağlayan pozitif tam sayılardan oluşan bir $(a, b, c)$ üçlüsüne Pisagor üçlüsü denir. Pisagor teoremi gereğince bunlar, kenarları tam sayı olan dik üçgenlerdir.
:::

::: lean def:dio-pythagorean-triple
:::

$(a, b, c)$ bir üçlü ise her $k \geq 1$ için $(ka, kb, kc)$ de bir üçlüdür. Tersine, $d$ sayısı $a$, $b$, $c$ sayılarından ikisini bölüyorsa $d^2$ üçüncünün karesini böler, dolayısıyla $d$ üçüncüyü de böler. Bu yüzden ortak çarpana bölebilir ve aşağıdaki duruma indirgeyebiliriz.

::: definition def:dio-primitive (İlkel üçlü)
$\gcd(a, b) = 1$ ise $(a, b, c)$ Pisagor üçlüsüne **ilkel Pisagor üçlüsü** (primitive Pythagorean triple) denir. O zaman $\gcd(a, c) = \gcd(b, c) = 1$ de olur.
:::

::: lean def:dio-primitive
:::

İlkel bir üçlüde $a$ ve $b$ birlikte çift olamaz. İkisi birden tek sayı da olamaz, çünkü o zaman $a^2 + b^2 \equiv 2 \pmod 4$ bir kare olurdu. Demek ki dik kenarlardan tam olarak biri çift sayı, $c$ ise tek sayıdır. Uzunluğu tek sayı olan dik kenarı başa yazarız.

::: theorem thm:dio-pythagorean (İlkel üçlüler)
$b$ çift olan $(a, b, c)$ ilkel Pisagor üçlülerinin tamamı şunlardır:
$$
a = m^2 - n^2, \qquad b = 2mn, \qquad c = m^2 + n^2,
$$
burada $m > n > 0$, aralarında asal ve zıt pariteli tam sayılardır. Farklı $(m, n)$ ikilileri farklı üçlüler verir.
:::

::: proof
$(a, b, c)$, $b$ çift olan ilkel bir üçlü olsun. O zaman $c - a$ ve $c + a$ çifttir ve
$$
\left(\frac b2\right)^2 = \frac{c + a}{2} \cdot \frac{c - a}{2} .
$$
$u = (c + a)/2$ ve $v = (c - a)/2$ olsun. $u$ ile $v$'nin bir ortak böleni $u + v = c$ sayısını ve $u - v = a$ sayısını böler, dolayısıyla $\gcd(u, v) = 1$ olur. Çarpımı bir kare olan aralarında asal iki pozitif tam sayı, asal çarpanlara ayırmanın tekliği gereğince birer karedir. Yani $m > n > 0$ ve $\gcd(m, n) = 1$ olmak üzere $u = m^2$ ve $v = n^2$ olur. Buradan $c = m^2 + n^2$, $a = m^2 - n^2$ ve $b = 2mn$ bulunur. $c$ tek sayı olduğu için $m$ ve $n$ zıt paritelidir.

Tersine, $m$ ve $n$ belirtildiği gibi olsun. $(m^2 - n^2)^2 + (2mn)^2 = (m^2 + n^2)^2$ özdeşliği bir üçlü verir ve $a$ tek sayıdır. Bir $p$ asalı $a$ ve $c$'yi bölüyorsa $p$ tek sayıdır ve $2m^2 = c + a$ ile $2n^2 = c - a$ sayılarını böler, dolayısıyla $p$ hem $m$'yi hem $n$'yi böler. Bu olanaksızdır, yani üçlü ilkeldir. Son olarak $m^2 = (c + a)/2$ ve $n^2 = (c - a)/2$ eşitlikleri $m$ ile $n$'yi üçlüden geri elde ettirir.
:::

::: lean thm:dio-pythagorean
:::

$(2, 1)$, $(3, 2)$, $(4, 1)$, $(4, 3)$, $(5, 2)$ ikilileri sırasıyla $(3, 4, 5)$, $(5, 12, 13)$, $(15, 8, 17)$, $(7, 24, 25)$ ve $(21, 20, 29)$ üçlülerini verir. $(3, 1)$ ikilisi dışarıda kalır: $(8, 6, 10)$ verir, bu da $(4, 3, 5)$'in iki katıdır.

## Çember üzerindeki rasyonel noktalar

$a^2 + b^2 = c^2$ eşitliğini $c^2$'ye bölmek, $x^2 + y^2 = 1$ birim çemberi üzerinde koordinatları rasyonel olan bir $(a/c, b/c)$ noktası verir. Yani üçlüler, çemberin rasyonel noktalarına karşılık gelir. Bu noktalar geometriyle bulunabilir. Çemberin $(-1, 0)$ rasyonel noktası vardır. Bu noktadan geçen ve eğimi rasyonel $t$ olan bir doğru çemberi bir noktada daha keser ve bu nokta rasyoneldir (@fig:dio-rational-circle).

::: figure fig:dio-rational-circle {fig=t1-dio-rational-circle width=0.45}
$(-1, 0)$ noktasından geçen ve eğimi $t = 1/2$ olan doğru, birim çemberi $(3/5, 4/5)$ noktasında yeniden keser. Bu nokta $(3, 4, 5)$ üçlüsünü verir.
:::

::: proposition prop:dio-rational-circle (Çemberin rasyonel noktaları)
$x^2 + y^2 = 1$ çemberinin koordinatları rasyonel olan noktaları, $(-1, 0)$ ve şu noktalardır:
$$
\left( \frac{1 - t^2}{1 + t^2}, \frac{2t}{1 + t^2} \right), \qquad t \in \mathbb{Q} .
$$
:::

::: proof
$y = t(x + 1)$ ifadesini $x^2 + y^2 = 1$ içine koyun. O zaman $x^2 - 1 + t^2 (x + 1)^2 = 0$ olur, yani $(x + 1)\bigl((1 + t^2) x - (1 - t^2)\bigr) = 0$. $x = -1$ kökü bilinen noktadır, öbür kök $x = (1 - t^2)/(1 + t^2)$ ve $y = t(x + 1) = 2t/(1 + t^2)$ olur. $t$ rasyonelse bunlar da rasyoneldir. Tersine, $(x, y) \neq (-1, 0)$ rasyonel bir nokta ise $x \neq -1$ olur; $t = y/(x + 1)$ eğimi rasyoneldir ve yeniden $(x, y)$ noktasını verir.
:::

$t = n/m$ ile nokta $\bigl((m^2 - n^2)/(m^2 + n^2), 2mn/(m^2 + n^2)\bigr)$ olur; bu yine @thm:dio-pythagorean içindeki formüldür. Geometrik ispat, rasyonel bir noktası olan her konik için işler; @sec:dio-conics kısmı bunu gösterir.

## Bir Babil tableti

Bilinen en eski Pisagor üçlüsü listesi, şimdi Columbia Üniversitesi'nde bulunan Plimpton 322 kil tabletidir. Tablet, MÖ 1800 dolaylarında Irak'ın güneyindeki Larsa kentinde yazılmıştır [@robson2002]. On beş satırı, dik üçgenlerin kısa kenarı $s$ ile köşegeni $d$'yi altmışlık sayılarla verir. Birkaç değer yanlış kopyalanmıştır; @fig:dio-plimpton içindeki resim satırları bu değerler düzeltilmiş olarak gösteriyor.

::: figure fig:dio-plimpton {fig=t1-dio-plimpton width=0.95}
Plimpton 322 satırları, çağdaş sayılarla: kısa kenar $s$, köşegen $d$ ve tablette bulunmayan uzun kenar $l$. Renkli değerler, [@robson2002] izlenerek kopyalama hatalarının düzeltilmiş hâlleridir.
:::

Üçlüler küçük değildir: 4. satır $(12\,709, 13\,500, 18\,541)$ üçlüsüdür. Bunlar deneme yanılmayla bulunmuş olamaz. Her satır, bir $x$ sayısından ve onun çarpmaya göre tersinden gelir: $s/l = (x - 1/x)/2$ ve $d/l = (x + 1/x)/2$ [@robson2002]. $x = m/n$ ile bunlar, @thm:dio-pythagorean içindeki formüllerin $2mn$'ye bölünmüş hâlidir. $x$ değerleri ilk satırda $12/5$'ten son satırda $9/5$'e düşer. Robson, tabletin bir üçlüler teorisi değil, bir öğretmenin problem listesi olduğunu savunur [@robson2002].

## İlkel üçlülerin ağacı

$a$'sı tek sayı olan her ilkel $(a, b, c)$ üçlüsünün, $(3, 4, 5)$ dışında, bir ebeveyni vardır. Bu yüzden bu üçlüler bir ağaç oluşturur. B. Berggren bunu 1934'te tanımladı [@berggren1934]. Şu üç dönüşüm, $a$'sı tek sayı olan bir ilkel üçlüyü yine $a$'sı tek sayı olan ve hipotenüsü daha büyük başka bir ilkel üçlüye gönderir:
$$
\begin{aligned} A(a, b, c) &= (a - 2b + 2c,\ 2a - b + 2c,\ 2a - 2b + 3c), \\ B(a, b, c) &= (a + 2b + 2c,\ 2a + b + 2c,\ 2a + 2b + 3c), \\ C(a, b, c) &= (-a + 2b + 2c,\ -2a + b + 2c,\ -2a + 2b + 3c) \end{aligned}
$$
@fig:dio-berggren-tree içindeki resim ilk üç düzeyi gösteriyor. Her dönüşüm $a^2 + b^2 - c^2$ değerini korur. $a$'sı tek sayı olan ve $(3, 4, 5)$'ten farklı bir ilkel üçlü için üç ters dönüşümden tam olarak biri pozitif bileşenler verir ve $c$'yi küçültür. @exr:dio-berggren alıştırması, $a$'sı tek sayı olan her ilkel üçlünün ağaçta tam olarak bir kez göründüğünü ispatlar.

::: figure fig:dio-berggren-tree {fig=t1-dio-berggren-tree width=0.95}
İlkel Pisagor üçlüleri ağacının ilk üç düzeyi. $A$, $B$ ve $C$ dönüşümleri her üçlüyü soldan sağa üç çocuğuna gönderir. Her üçlüde uzunluğu tek sayı olan dik kenar başta yer alır.
:::

::: algorithm alg:dio-triples (Ağaçla ilkel üçlüler)
1. girdi: bir $M$ sınırı
2. $(3, 4, 5)$ üçlüsünü bir yığına koyun
3. yığın boş olmadığı sürece:
4. | yığından bir $(a, b, c)$ üçlüsü alın
5. | $c \leq M$ ise:
6. | | üçlüyü yazdırın
7. | | $A(a, b, c)$, $B(a, b, c)$ ve $C(a, b, c)$ üçlülerini yığına koyun
:::

Go dilindeki `Triples` fonksiyonu algoritmayı izler ve sonucu $c$'ye göre sıralar. Testleri onu $c \leq 10^4$ için @thm:dio-pythagorean ile karşılaştırır:

```go file=examples/T1/dio/dio.go region=triples
// Triples returns every primitive Pythagorean triple (a, b, c) with a odd and
// c <= max. It starts at (3, 4, 5) and applies the three maps of Berggren's
// tree. Each map sends a primitive triple with a odd to another one with a
// larger c, and every such triple other than (3, 4, 5) has exactly one
// parent, so each triple appears once.
func Triples(max int64) []Triple {
    var out []Triple
    stack := []Triple{{3, 4, 5}}
    for len(stack) > 0 {
        t := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if t.C > max {
            continue
        }
        out = append(out, t)
        a, b, c := t.A, t.B, t.C
        stack = append(stack,
            Triple{a - 2*b + 2*c, 2*a - b + 2*c, 2*a - 2*b + 3*c},
            Triple{a + 2*b + 2*c, 2*a + b + 2*c, 2*a + 2*b + 3*c},
            Triple{-a + 2*b + 2*c, -2*a + b + 2*c, -2*a + 2*b + 3*c})
    }
    sort.Slice(out, func(i, j int) bool {
        if out[i].C != out[j].C {
            return out[i].C < out[j].C
        }
        return out[i].A < out[j].A
    })
    return out
}
```

::: check chk:dio-pythagoras
1. Hangi $(m, n)$ ikilisi $(20, 21, 29)$ üçlüsünü verir?
2. $c < 50$ olan ilkel üçlüleri listeleyin.
3. @prop:dio-rational-circle önermesinde $t$'nin hangi değeri $(5/13, 12/13)$ noktasını verir?
:::
