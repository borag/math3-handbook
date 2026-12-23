---
title: "Baş terim ideallerinden Hilbert fonksiyonları"
source: content/A7-commutative-algebra/13-groebner-bases/07-grob-hilbert.md
source_hash: "c235d4b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Gröbner tabanı, $I$ hakkındaki soruların yerine $\operatorname{in}(I)$ tek terimli ideali hakkındaki soruları koyar. Şimdi sayıyoruz.

::: definition def:grob-standard-monomial (Standart tek terimli)
Bir tek terimli sıralamasını sabit tutun ve $I$, $P$'nin bir ideali olsun. $P$'nin $\operatorname{in}(I)$ içinde olmayan bir tek terimlisine, $I$ için, **standart tek terimli** (standard monomial) denir.
:::

::: lean def:grob-standard-monomial
:::

Bir $G$ Gröbner tabanıyla bunlar, $g \in G$ olmak üzere hiçbir $\mathrm{LM}(g)$'nin bölmediği tek terimlilerdir. @prop:grob-unique-remainder gereğince $I$ modülünde her kalan, standart tek terimlilerin bir doğrusal bileşimidir.

Bir ideal, homojen polinomlar onu üretiyorsa ya da, denk olarak, elemanlarının homojen parçalarını içeriyorsa homojendir (@def:hsam-homogeneous). O zaman $P/I$ derecelidir ve $H_{P/I}(d)$ Hilbert fonksiyonu, derecesi $d$ olan parçanın $k$ üzerindeki boyutudur. $n$ değişkenleri saydığından bu kısımda derece $d$'dir. Bölüm 9 derece için $n$ yazar.

::: proposition prop:grob-macaulay (Standart tek terimliler bir taban oluşturur)
Herhangi bir tek terimli sıralamasını sabit tutun ve $I$, $P$'nin bir ideali olsun.

1. $I$'nın standart tek terimlilerinin sınıfları $P/I$ $k$-vektör uzayının bir tabanını oluşturur.
2. $I$ homojen ise her $d \ge 0$ için $H_{P/I}(d) = H_{P/\operatorname{in}(I)}(d)$ olur. İkisi de derecesi $d$ olan standart tek terimlileri sayar.
:::

::: proof
*Madde 1.* $f \in P$'nin $I$ modülünde kalanı $r$ olsun. O zaman $f$ ve $r$'nin sınıfı aynıdır ve $r$, standart tek terimlilerin bir bileşimidir. Demek ki onların sınıfları $P/I$'yı gerer. $h \ne 0$, standart tek terimlilerin katsayıları $k$ içinde olan bir bileşimi olsun. $h \in I$ ise $\mathrm{LM}(h) \in \operatorname{in}(I)$ olur, ama $\mathrm{LM}(h)$ standarttır. Demek ki $h \notin I$'dır ve sınıflar doğrusal bağımsızdır.

*Madde 2.* $f$, derecesi $d$ olan homojen bir polinom, kalanı $r$ ve $r_d$, $r$'nin derecesi $d$ olan parçası olsun. $f - r \in I$'nın derecesi $d$ olan parçası $f - r_d$'dir ve $I$ homojen olduğundan $I$'nın içindedir. $r_d$'nin terimleri $r$'nin terimleridir. @prop:grob-unique-remainder gereğince $r = r_d$ olur. Demek ki derecesi $d$ olan standart tek terimliler $P/I$'nın derecesi $d$ olan parçasını gerer ve 1. madde gereğince bağımsızdır. Sayıları $H_{P/I}(d)$'dir. $\operatorname{in}(I)$ tek terimli idealinin dışındaki tek terimliler $P/\operatorname{in}(I)$'nın bir tabanını verir (A4, @prop:noeth-standard-basis). Demek ki $d$ derecesindeki sayıları aynı zamanda $H_{P/\operatorname{in}(I)}(d)$'dir.
:::

::: lean prop:grob-macaulay
:::

Sıralamanın dereceli olması gerekmez: 2. maddede lex'e izin vardır. @fig:grob-staircase içindeki merdiven için 1. madde $\dim_k P/I = 8$ verir. Bölüm 9'da 2. maddeyi, bir derecedeki terimlerin karşılaştırılması verdi (@sec:hsam-hilbert). $I$ içindeki bütün baş tek terimlileri bilmemiz gerekiyordu. Şimdi onları bir Gröbner tabanı bulur.

$I$ homojen değil ama sıralama dereceli ise daha zayıf bir ifade vardır. Derecesi en çok $d$ olan standart tek terimliler, derecesi en çok $d$ olan polinomların $P/I$ içindeki görüntüsünün bir tabanını verir. Çünkü o zaman $f$'nin kalanının derecesi en çok $\deg f$'dir. Lex'te bu geçersiz olabilir. $k[x, y]$ içinde $I = (x - y^2)$ için derecesi en çok $1$ olan standart tek terimliler $1, y$'dir, ama $1, x, y$'nin sınıfları bağımsızdır.

## Burulmuş kübik

$k[x, y, z, w]$ içinde, Bölüm 9'daki gibi,
$$ f_1 = y^2 - xz , \qquad f_2 = yz - xw , \qquad f_3 = z^2 - yw , $$
ile $I = (f_1, f_2, f_3)$ olsun ve $x > y > z > w$ ile grevlex'i alın. $xz$ ve $y^2$'de kuvvetleri farklı olan son değişken $z$'dir ve küçük olan kuvvet $y^2$'dedir. Demek ki $\mathrm{LM}(f_1) = y^2$'dir ve aynı biçimde $\mathrm{LM}(f_2) = yz$ ve $\mathrm{LM}(f_3) = z^2$'dir. S-polinomları şunlardır:
$$ S(f_1, f_2) = -xz^2 + xyw = -x f_3 , \qquad S(f_2, f_3) = y^2w - xzw = w f_1 , $$
$$ S(f_1, f_3) = y^3w - xz^3 = yw f_1 - xz f_3 . $$
Üçü de standart gösterimdir. Sonuncusunda $y^3w$ ve $xz^3$'ün ikisi de en çok $\mathrm{LM}(S(f_1, f_3)) = xz^3$'tür. Demek ki üç üreteç bir Gröbner tabanı oluşturur ve $\operatorname{in}(I) = (y^2, yz, z^2)$ olur.

Standart tek terimliler $x^a w^b$, $x^a y w^b$ ve $x^a z w^b$'dir. $d$ derecesinde birinci türden $d + 1$, öteki türlerin her birinden $d$ tane vardır. Demek ki
$$ H_{P/I}(d) = (d + 1) + d + d = 3d + 1 \qquad \text{şu değerlerin her biri için: } d \ge 0 , $$ {#eq:grob-cubic-count}
olur ve @fig:grob-twisted-cubic bu sayımı gösterir.

::: figure fig:grob-twisted-cubic {fig=a7-grob-twisted-cubic width=0.85}
Solda, $y$ ve $z$'nin kuvvetleri. Gölgeli bölge $(y^2, yz, z^2)$'ye aittir ve yalnızca $1$, $y$ ve $z$ dışarıdadır. Sağda, derecesi $3$ olan standart tek terimliler. Her satırda, $1, y, z$'den biri çarpı $x$ ve $w$'nin tek terimlileri vardır, dolayısıyla $4 + 3 + 3 = 10$ tanedir.
:::

Lex'te aynı üreteçlerin baş tek terimlileri $xz$, $xw$, $yw$'dir ve üreteçler yine bir Gröbner tabanı oluşturur. Çünkü $S(f_2, f_3) = xz^2 - y^2z = -z f_1$ ve $S(f_1, f_3) = xz^3 - y^3w = -z^2 f_1 + y^2 f_3$ standart gösterimlerdir ve @chk:grob-hilbert $f_1, f_2$ çiftini ele alır. Şimdi bir standart tek terimlide yalnızca $x, y$ ya da yalnızca $y, z$ ya da yalnızca $z, w$ bulunur. $d \ge 1$ için her çift $d + 1$ tek terimli verir ve $y^d$ ile $z^d$ iki kez sayılır. Demek ki sayı yine $3(d + 1) - 2 = 3d + 1$'dir. Baş terim ideali sıralamaya bağlıdır, ama Hilbert fonksiyonu bağlı değildir.

::: algorithm alg:grob-hilbert (Bir Gröbner tabanıyla Hilbert fonksiyonu)
Girdi: değişkenlerin $n \ge 1$ sayısı, $I$'yı üreten, terimleri herhangi bir sırada olan, rasyonel katsayılı `fs` homojen polinomları ve bir $d \ge 0$ derecesi. Çıktı: @prop:grob-macaulay önermesinin 2. maddesi ve @alg:hsam-monomial algoritmasındaki sayım gereğince $H_{P/I}(d)$.

```go file=examples/A7/groebner/groebner.go region=hilbert
// Hilbert returns the dimension in degree d >= 0 of the quotient of the
// polynomial ring in n >= 1 variables by the ideal of the forms fs.
func (o Order) Hilbert(n int, fs []Poly, d int) int {
    var lead []hilbert.Monomial
    for _, g := range o.Reduced(fs) {
        lead = append(lead, g[0].E)
    }
    return hilbert.Function(n, lead, d)
}
```
:::

::: check chk:grob-hilbert
1. $\dim_k k[x, y]/(xy - 1, y^2 - 1)$'i lex'teki $\{x - y, y^2 - 1\}$ Gröbner tabanından bulun.
2. $f \ne 0$, $k[x, y]$ içinde derecesi $e$ olan homojen bir polinom olsun. Her $d$ için $H_{P/(f)}(d)$'yi bulmak üzere $\operatorname{in}((f))$'yi kullanın.
3. $f = xz - y^2$ ve $g = xw - yz$ için $S(f, g)$'nin bir standart gösterimi olduğunu lex'te kontrol edin.
:::
