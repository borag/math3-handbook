---
title: "Yok etme"
source: content/A7-commutative-algebra/13-groebner-bases/06-grob-elimination.md
source_hash: "9c11782a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:grob-cubic-lex tabanında $y^3 - z^2$, yani $x$ içermeyen bir denklem vardır. Lex'te bir Gröbner tabanının böyle bütün denklemleri bulduğunu gösteririz.

::: definition def:grob-elimination-ideal (Yok etme ideali)
$I$, $P = k[x_1, \dots, x_n]$'nin bir ideali ve $0 \le l < n$ olsun. $I_l = I \cap k[x_{l + 1}, \dots, x_n]$'ye $I$'nın $l$'inci **yok etme ideali** (elimination ideal) denir. Bu, $k[x_{l + 1}, \dots, x_n]$'nin bir idealidir ve $I_0 = I$'dır.
:::

::: lean def:grob-elimination-ideal
:::

::: theorem thm:grob-elimination (Yok etme)
$G$, $I$'nın, $x_1 > x_2 > \dots > x_n$ ile lex'te bir Gröbner tabanı ve $0 \le l < n$ olsun. O zaman $G_l = G \cap k[x_{l + 1}, \dots, x_n]$, $I_l$'nin, $x_{l + 1} > \dots > x_n$ ile lex'te bir Gröbner tabanıdır. $G$ indirgenmiş ise $G_l$ de indirgenmiştir.
:::

::: proof
$x_{l + 1}, \dots, x_n$'ye son değişkenler diyelim. Lex'te, $x_1, \dots, x_l$'den birini içeren bir tek terimli, son değişkenlerin her tek terimlisinden büyüktür. Demek ki $\mathrm{LM}(g)$'de yalnızca son değişkenler varsa $g$'nin bütün terimlerinde yalnızca son değişkenler vardır ve $g \in k[x_{l + 1}, \dots, x_n]$ olur.

$G_l$ kümesi sonludur ve $I_l$'nin sıfırdan farklı elemanlarından oluşur. $f \in I_l$ sıfırdan farklı olsun. $f \in I$ olduğundan, $g \in G$ olmak üzere bir $\mathrm{LM}(g)$, $\mathrm{LM}(f)$'yi böler. Demek ki $\mathrm{LM}(g)$'de yalnızca son değişkenler vardır ve $g \in G_l$ olur. Bu, $G_l$'nin $I_l$'nin bir Gröbner tabanı olduğunu gösterir. @def:grob-reduced tanımının koşulları $G$ için geçerlidir, dolayısıyla $G_l$ alt kümesi için de geçerlidir.
:::

::: lean thm:grob-elimination
:::

İspat lex'in yalnızca bir özelliğini kullanır ve @exr:grob-elimination bu özelliği taşıyan başka sıralamaları inceler. Dereceli bir sıralama genel olarak bu özelliği taşımaz.

::: algorithm alg:grob-eliminate (Yok etme)
Girdi: $0 \le l < n$ olan bir `l` tam sayısı ve $k = \mathbb{Q}$ olmak üzere $k[x_1, \dots, x_n]$'nin polinomlarının bir `fs` listesi. Çıktı: $I$, `fs` ile üretilen ideal olmak üzere $I_l$'nin lex'teki indirgenmiş Gröbner tabanı.

```go file=examples/A7/groebner/groebner.go region=eliminate
// Eliminate returns the reduced lex Gröbner basis of the elimination ideal
// of the polynomials without the first l variables.
func Eliminate(l int, fs []Poly) []Poly {
    var out []Poly
    for _, g := range Order(Lex).Reduced(fs) {
        if degree(g[0].E[:l]) == 0 {
            out = append(out, g)
        }
    }
    return out
}
```
:::

## Bir parametrelemeden denklemler

$p, q \in k[t]$ olsun. $y = p(t)$, $z = q(t)$ düzlemde bir eğri verir. Hangi $F \in k[y, z]$ polinomları $F(p, q) = 0$ eşitliğini sağlar? Bunlar, $y \mapsto p$ ve $z \mapsto q$ olan $k[y, z] \to k[t]$ halka homomorfizmasının çekirdeğini oluşturur. Bu çekirdeğin bir yok etme ideali olduğunu iddia ediyoruz:
$$ \{F \in k[y, z] : F(p, q) = 0\} = (y - p,\ z - q) \cap k[y, z] , $$ {#eq:grob-implicit}
burada $(y - p, z - q)$, $k[t, y, z]$'nin bir idealidir. Sağ tarafın bir $F$ elemanında $y = p$ ve $z = q$ yerine koyun. Üreteçler $0$ olur, dolayısıyla $F(p, q) = 0$'dır. Tersine, ideal modülünde $y$ yerine $p$, $z$ yerine $q$ koyabiliriz, dolayısıyla her $F \in k[y, z]$ için $F - F(p, q)$ idealin içindedir. $F(p, q) = 0$ ise $F$ onun içindedir. Aynı ispat herhangi sayıda parametre ve koordinat için işler.

*Sivri nokta.* $p = t^2$ ve $q = t^3$ için $(y - t^2, z - t^3)$'ün, $t > y > z$ ile lex'te bir Gröbner tabanı gerekir. Bu, $x$ yerine $t$ konmuş olarak, @fig:grob-buchberger içindeki çalıştırmadır. Demek ki indirgenmiş taban
$$ t^2 - y, \qquad ty - z, \qquad tz - y^2, \qquad y^3 - z^2 , $$
olur ve $I_1 = (y^3 - z^2)$'dir. $(t^2, t^3)$ noktalarında, $t$'ye göre özdeş olarak sıfır olan her polinom $y^3 - z^2$'nin bir katıdır. @fig:grob-elimination geometriyi gösterir: $t$'yi unutmak, $(t, t^2, t^3)$ uzay eğrisini düzleme izdüşürmektir. Burada noktalar eğriyi doldurur. $y^3 - z^2$'nin $a \ne 0$ olan bir $(a, b)$ sıfırı $t = b/a$'dan gelir, çünkü $t^2 = b^2/a^2 = a$ ve $t^3 = ab/a = b$'dir. $a = 0$ ise $b = 0$'dır ve $t = 0$ bu noktayı verir.

::: figure fig:grob-elimination {fig=a7-grob-elimination width=0.65}
Koordinatları $t, y, z$ olan uzayda, $-1 \le t \le 1$ için $(t, t^2, t^3)$ eğrisi. $(y, z)$-düzlemine paralel bir duvardaki gölgesi $y^3 = z^2$ sivri noktasıdır. Kesikli doğrular $t$ yönünde ilerler ve üç noktayı gölgelerine bağlar.
:::

## Denklem çözmek

Yok etme, sonlu sayıda çözümü olan sistemleri de çözer. $\mathbb{Q}$ üzerinde $x^2 + y^2 = 5$ ve $xy = 2$ alın. Lex'te $x^2 + y^2 - 5$ ve $xy - 2$'nin S-polinomu şudur:
$$ y(x^2 + y^2 - 5) - x(xy - 2) = 2x + y^3 - 5y . $$
Onunla birlikte algoritma şu indirgenmiş tabanda biter:
$$ x + \tfrac{1}{2}y^3 - \tfrac{5}{2}y , \qquad y^4 - 5y^2 + 4 . $$ {#eq:grob-triangular}
İkinci elemanda $x$ yoktur ve bu eleman $(y^2 - 1)(y^2 - 4)$ olarak çarpanlarına ayrılır. Demek ki $y \in \{1, -1, 2, -2\}$'dir. Birinci eleman her $y$ için $x = (5y - y^3)/2$, yani sırasıyla $2, -2, 1, -1$ verir. Doğrusal sistemlerdeki gibi, her seferinde bir değişkenle, dört çözümün hepsini buluruz.

## İzdüşümler

$K$, $k$'yi içeren bir cisim olsun. $(a_1, \dots, a_n) \in K^n$, $I$'nın bir ortak sıfırı ise $(a_{l + 1}, \dots, a_n)$, $I_l$'nin bir ortak sıfırıdır. Demek ki $I$'nın sıfır kümesinin izdüşümü $I_l$'nin sıfır kümesinin içindedir. Bunlar eşit olmayabilir. $k[x, y]$ içinde $I = (xy - 1)$ için $\{xy - 1\}$ kümesi bir Gröbner tabanıdır, dolayısıyla @thm:grob-elimination gereğince $I_1 = (0)$'dır. Ama $I_1$'in $y = 0$ sıfırı $I$'nın bir sıfırından gelmez, çünkü $x \cdot 0 = 1$'in çözümü yoktur.

$K = \overline{k}$ üzerinde, izdüşümü içeren daha küçük hiçbir küme $k$ üzerindeki denklemlerin sıfır kümesi değildir. Bunun için $F \in k[x_{l + 1}, \dots, x_n]$ izdüşüm üzerinde sıfır olsun. O zaman $F$, $I$'nın $\overline{k}^n$ içindeki sıfır kümesinde sıfırdır. Güçlü Nullstellensatz'ın herhangi bir cisim için olan biçimi (@sec:nlst-strong) gereğince bir $N \ge 1$ için $F^N \in I$ olur. Demek ki $F^N \in I_l$'dir ve $F$, $I_l$'nin bütün sıfır kümesinde sıfırdır.

::: check chk:grob-elimination
1. $k[x, y]$ içinde $I = (xy - 1, y^2 - 1)$ için $I_1$'i hesaplayın ve ondan $I$'nın bütün sıfırlarını bulun.
2. $x = t + 1$, $y = t^2$'den $t$'yi, önce elle, sonra lex'te bir Gröbner tabanıyla yok edin.
3. $\mathbb{R}[x, y]$ içinde $I = (x^2 - y)$ olsun. $I_1$'i ve $I$'nın gerçek sıfırlarının $y$-eksenine izdüşümünü bulun.
:::
