---
title: "Buchberger algoritması"
source: content/A7-commutative-algebra/13-groebner-bases/05-grob-buchberger.md
source_hash: "c46032c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{in}(I)$, $I$'nın sonsuz sayıda elemanını işe katarken bir Gröbner tabanını nasıl test edebiliriz? Üreteçlerin bir bileşiminin beklenmedik bir baş tek terimlisi yalnızca baş terimler birbirini götürürse olur. Buchberger, her üreteç çifti için tek bir götürmeyi test etmenin yettiğini gösterdi.

## S-polinomları

::: definition def:grob-s-polynomial (S-polinomu)
Bir tek terimli sıralamasını sabit tutun. $f, g \in P$ sıfırdan farklı olsun ve $L$, $\mathrm{LM}(f)$ ile $\mathrm{LM}(g)$'nin en küçük ortak katı olsun. Aşağıdaki polinoma $f$ ve $g$'nin **S-polinomu** (S-polynomial) denir:
$$ S(f, g) = \frac{L}{\mathrm{LT}(f)}\, f - \frac{L}{\mathrm{LT}(g)}\, g . $$ {#eq:grob-s-polynomial}
:::

::: lean def:grob-s-polynomial
:::

İki çarpımın da baş terimi, katsayısı $1$ olan $L$'dir. Demek ki $S(f, g)$, $0$'dır ya da baş tek terimlisi $L$'den küçüktür. $(f, g)$ içindedir ve $S(g, f) = -S(f, g)$'dir. Grlex'te $f = x^3 - y^2$ ve $g = xy^2 - x$ için $L = x^3y^2$'dir ve şu elde edilir:
$$ S(f, g) = y^2(x^3 - y^2) - x^2(xy^2 - x) = x^3 - y^4 , $$
@fig:grob-s-polynomial bunu gösterir.

::: figure fig:grob-s-polynomial {fig=a7-grob-s-polynomial width=0.7}
$f = x^3 - y^2$ ve $g = xy^2 - x$'in S-polinomu; $x^ay^b$, $(a, b)$'dedir. $y^2$ ile çarpma $f$'nin iki terimini yukarı, $x^2$ ile çarpma $g$'nin iki terimini sağa taşır. Baş terimler $L = x^3y^2$'de buluşur ve birbirini götürür. Çember içine alınmış $y^4$ ve $x^3$ noktaları kalır. $x^3$ noktası $f$'nin de bir terimidir.
:::

::: lemma lem:grob-cancellation (Birbirini götürme)
Bir tek terimli sıralamasını sabit tutun ve $x^\delta$ bir tek terimli olsun.

1. $p_1, \dots, p_e \in P$ sıfırdan farklı ve her $j$ için $\mathrm{LM}(p_j) = x^\delta$ olsun, ayrıca $c_1, \dots, c_e \in k$ olsun. $\sum_j c_j p_j$'nin $0$ olduğunu ya da baş tek terimlisinin $x^\delta$'dan küçük olduğunu varsayın. O zaman $\sum_j c_j p_j$, $S(p_1, p_e), \dots, S(p_{e - 1}, p_e)$'nin $k$ üzerinde bir doğrusal bileşimidir. Bunların her biri $0$'dır ya da baş tek terimlisi $x^\delta$'dan küçüktür.
2. $f, g \in P$ sıfırdan farklı ve $u, v$, $u\,\mathrm{LM}(f) = v\,\mathrm{LM}(g) = x^\delta$ olan tek terimliler olsun. O zaman $\mathrm{LM}(f)$ ile $\mathrm{LM}(g)$'nin $L$ en küçük ortak katı $x^\delta$'yı böler ve $S(uf, vg) = (x^\delta/L)\, S(f, g)$ olur.
:::

::: proof
*Madde 1.* $x^\delta$ ile $x^\delta$'nın en küçük ortak katı $x^\delta$'dır. Demek ki $S(p_j, p_e) = p_j/\mathrm{LC}(p_j) - p_e/\mathrm{LC}(p_e)$'dir ve $x^\delta$'lar birbirini götürür. $d_j = c_j\,\mathrm{LC}(p_j)$ koyun. $\sum_j c_j p_j$'de $x^\delta$'nın katsayısı $d_1 + \dots + d_e$'dir ve varsayım gereğince $0$'dır. O hâlde şu geçerlidir:
$$ \sum_{j < e} d_j\, S(p_j, p_e) = \sum_{j < e} c_j p_j - \Bigl(\sum_{j < e} d_j\Bigr) \frac{p_e}{\mathrm{LC}(p_e)} = \sum_{j < e} c_j p_j + \frac{d_e}{\mathrm{LC}(p_e)}\, p_e = \sum_{j \le e} c_j p_j . $$

*Madde 2.* $x^\delta$ tek terimlisi $\mathrm{LM}(f)$ ile $\mathrm{LM}(g)$'nin bir ortak katıdır, dolayısıyla $L$ onu böler. $\mathrm{LT}(uf) = u\,\mathrm{LT}(f)$ ve $\mathrm{LT}(vg) = v\,\mathrm{LT}(g)$ olduğundan şu elde edilir:
$$ S(uf, vg) = \frac{x^\delta}{\mathrm{LT}(f)}\, f - \frac{x^\delta}{\mathrm{LT}(g)}\, g = \frac{x^\delta}{L}\, S(f, g) . $$
:::

::: lean lem:grob-cancellation
:::

## Ölçüt

::: theorem thm:grob-criterion (Buchberger ölçütü)
Bir tek terimli sıralamasını sabit tutun. $g_1, \dots, g_s \in P$ sıfırdan farklı ve $I = (g_1, \dots, g_s)$ olsun. Aşağıdakiler denktir.

1. $\{g_1, \dots, g_s\}$ kümesi $I$'nın bir Gröbner tabanıdır.
2. Her $i < j$ için $S(g_i, g_j)$'nin $g_1, \dots, g_s$ listesine bölünmesinden kalan $0$'dır.
3. Her $i < j$ için $S(g_i, g_j)$ polinomunun $g_1, \dots, g_s$ ile bir standart gösterimi vardır.
:::

::: proof
*(1), (2)'yi gerektirir.* $S(g_i, g_j) \in I$ olduğundan bu, @cor:grob-membership sonucudur.

*(2), (3)'ü gerektirir.* Kalanı $0$ olan bir bölme, @thm:grob-division teoreminin 2. özelliği gereğince bir standart gösterim verir.

*(3), (1)'i gerektirir.* $f \in I$ sıfırdan farklı olsun. Bir $\mathrm{LM}(g_i)$'nin $\mathrm{LM}(f)$'yi böldüğünü gösteririz. Şunu yazın:
$$ f = h_1 g_1 + \dots + h_s g_s , $$ {#eq:grob-representation}
ve $x^\delta$, $h_i \ne 0$ olmak üzere $\mathrm{LM}(h_i g_i)$ tek terimlilerinin en büyüğü olsun. Böyle birçok denklem vardır. @prop:grob-well-ordered gereğince $x^\delta$'nın en küçük olduğu birini seçebiliriz. O zaman $\mathrm{LM}(f) \le x^\delta$'dır. Eşitseler bir $i$ için $\mathrm{LM}(f) = \mathrm{LM}(h_i)\,\mathrm{LM}(g_i)$ olur ve iş biter.

$\mathrm{LM}(f) < x^\delta$ olduğunu varsayın. En büyük tek terimlisi daha küçük olan bir denklem buluruz; bu bir çelişkidir. $J$, $\mathrm{LM}(h_i g_i) = x^\delta$ olan $i$'lerin kümesi olsun. $i \in J$ için, $c_i \in k$ ve $u_i$ bir tek terimli olmak üzere $\mathrm{LT}(h_i) = c_i u_i$ yazın ve $p_i = u_i g_i$ koyun. O zaman $\mathrm{LM}(p_i) = x^\delta$'dır ve şu geçerlidir:
$$ f = \sum_{i \in J} c_i p_i + \sum_{i \in J} \bigl(h_i - \mathrm{LT}(h_i)\bigr) g_i + \sum_{i \notin J} h_i g_i . $$ {#eq:grob-split}
Son iki toplamdaki bütün çarpımlar $0$'dır ya da baş tek terimlileri $x^\delta$'dan küçüktür. Aynısı $f$ için, dolayısıyla $\sum_{i \in J} c_i p_i$ için de geçerlidir. $e$, $J$'deki en büyük indis olsun. @lem:grob-cancellation lemmasının 1. maddesi gereğince şu eşitliği sağlayan $b_j \in k$ vardır:
$$ \sum_{i \in J} c_i p_i = \sum_{j \in J,\ j \ne e} b_j\, S(p_j, p_e) . $$
2\. madde gereğince, bir $v_j$ tek terimlisi için $S(p_j, p_e) = v_j\, S(g_j, g_e)$'dir. (3) gereğince $S(g_j, g_e) = \sum_l a_{jl}\, g_l$ bir standart gösterimdir. Demek ki $a_{jl} \ne 0$ için şu geçerlidir:
$$ \mathrm{LM}(v_j a_{jl} g_l) \le v_j\,\mathrm{LM}\bigl(S(g_j, g_e)\bigr) = \mathrm{LM}\bigl(S(p_j, p_e)\bigr) < x^\delta . $$
@eq:grob-split içindeki birinci toplamın yerine $\sum_j \sum_l b_j v_j a_{jl}\, g_l$ koyun ve her $g_l$'nin katlarını bir araya toplayın. Sonuç, her çarpımın $0$ olduğu ya da baş tek terimlisinin $x^\delta$'dan küçük olduğu, @eq:grob-representation biçiminde bir denklemdir. Bu, $x^\delta$'nın seçimiyle çelişir.
:::

::: lean thm:grob-criterion
:::

Bu teoreme **Buchberger ölçütü** (Buchberger's criterion) denir. Sonsuz bir testi sonlu bir teste dönüştürür. 3. koşul ispatlarda daha kolay kullanılır, çünkü liste büyüdüğünde bir standart gösterim standart gösterim olarak kalır.

İlk kullanım olarak merdivenle ilgili iddiayı ispatlarız. Grlex'te $g_1 = x^3 - y^2$, $g_2 = xy^2 - x$ ve $g_3 = y^4 - y^2$ olsun. O zaman şunlar geçerlidir:
$$ S(g_1, g_2) = x^3 - y^4 = g_1 - g_3 , \qquad S(g_1, g_3) = x^3y^2 - y^6 = y^2 g_1 - y^2 g_3 , \qquad S(g_2, g_3) = 0 . $$
İlk iki denklemde hiçbir çarpımın baş tek terimlisi sol tarafınkinin üstünde değildir. Demek ki bunlar standart gösterimlerdir ve $\{g_1, g_2, g_3\}$ bir Gröbner tabanıdır.

## Algoritma

Bir kalan $0$ değilse onu listeye ekleriz. Bu, @fig:grob-flow içindeki algoritmadır.

::: figure fig:grob-flow {fig=a7-grob-flow width=0.75}
Buchberger algoritması. Bir $r \ne 0$ kalanı $G$ listesine katılır ve yeni çiftler getirir. Algoritma, çift kalmadığında biter.
:::

::: theorem thm:grob-algorithm (Buchberger algoritması)
Bir tek terimli sıralamasını sabit tutun ve $f_1, \dots, f_s \in P$ olsun. $G$, $0$ olmayan $f_i$'lerin listesi olsun. $G$'nin elemanlarının bütün çiftlerini herhangi bir sırayla dolaşın. Her çift için, onun S-polinomunun $G$'ye bölünmesinden kalan $r$'yi hesaplayın. $r \ne 0$ ise $r$'yi $G$'nin sonuna ekleyin; böylece $r$'nin önceki elemanlarla oluşturduğu çiftlerin de ele alınması gerekir. Bu işlem durur ve sonunda $G$, $(f_1, \dots, f_s)$'nin bir Gröbner tabanıdır.
:::

::: proof
*Durur.* $r \ne 0$, $G$'nin sonuna eklensin. $g \in G$ olmak üzere hiçbir $\mathrm{LM}(g)$, $\mathrm{LM}(r)$'yi bölmez, dolayısıyla $\mathrm{LM}(r)$, bu $\mathrm{LM}(g)$'lerin ürettiği idealin içinde değildir. Demek ki bu tek terimli ideal her yeni elemanla kesin olarak büyür. $P$ halkası bir Noether halkasıdır (A4, @cor:noeth-polynomials), dolayısıyla $P$'nin idealleri artan zincir koşulunu sağlar. O hâlde yalnızca sonlu sayıda eleman eklenir ve yalnızca sonlu sayıda çift vardır.

*Doğrudur.* Her S-polinomu ve her kalan $I = (f_1, \dots, f_s)$'nin içindedir, dolayısıyla $G$ her zaman $I$'yı üretir. $g, g'$ son listedeki bir çift olsun. Ele alındığında bölme, $g_i$'ler o andaki listenin elemanları olmak üzere $S(g, g') = \sum_i q_i g_i + r$ verdi. $r = 0$ ise bu bir standart gösterimdir. $r \ne 0$ ise $r$ son listededir ve $\mathrm{LM}(r) \le \mathrm{LM}(S(g, g'))$'dür, dolayısıyla bu da bir standart gösterimdir. @thm:grob-criterion gereğince $G$, $I$'nın bir Gröbner tabanıdır.
:::

::: lean thm:grob-algorithm
:::

Bu biçimiyle **Buchberger algoritması** (Buchberger's algorithm) her çifti ele alır. Bazı çiftler, örneğin $\mathrm{LM}(g)$ ile $\mathrm{LM}(g')$'nün ortak değişkeni yoksa, atlanabilir (@exr:grob-buchberger-thesis).

## İndirgenmiş tabanlar

Bir Gröbner tabanı biricik değildir, çünkü $I$'nın sıfırdan farklı başka herhangi bir elemanı eklenebilir. Bunlardan birini $I$ ve sıralama belirler.

::: definition def:grob-reduced (İndirgenmiş Gröbner tabanı)
$G$ bir Gröbner tabanı olsun. Her $g \in G$ için $\mathrm{LC}(g) = 1$ ise ve $g' \ne g$ olan hiçbir $g' \in G$ için $g$'nin hiçbir terimi $\mathrm{LM}(g')$'ye bölünmüyorsa $G$'ye **indirgenmiş Gröbner tabanı** (reduced Gröbner basis) denir.
:::

::: lean def:grob-reduced
:::

::: theorem thm:grob-reduced (İndirgenmiş tabanın varlığı ve biricikliği)
Bir tek terimli sıralamasını sabit tutun. $P$'nin her $I$ idealinin yalnız bir indirgenmiş Gröbner tabanı vardır.
:::

::: proof
$M$, $\operatorname{in}(I)$'nın, $\operatorname{in}(I)$'daki başka hiçbir tek terimlinin bölmediği tek terimlilerinin kümesi olsun. $\operatorname{in}(I)$'nın her tek terimlisinin $M$ içinde bir böleni, yani $\operatorname{in}(I)$ içindeki en küçük dereceli bir böleni vardır. Demek ki $M$, $\operatorname{in}(I)$'yı üretir. Tersine, $\operatorname{in}(I)$'yı üreten bir tek terimliler kümesi, A4, @lem:noeth-monomial-membership gereğince $M$'yi içerir. Demek ki $M$, Dickson lemması gereğince sonludur. $M = \{m_1, \dots, m_s\}$ yazın.

*Varlık.* $r_i$, $m_i$'nin $I$ modülünde kalanı ve $g_i = m_i - r_i \in I$ olsun. $r_i$'nin hiçbir terimi $\operatorname{in}(I)$ içinde değildir, ama $m_i$ içindedir. Demek ki $m_i$, $g_i$'de $1$ katsayısıyla bulunur ve $g_i \ne 0$'dır. $g_i$'nin baş tek terimlisi $\operatorname{in}(I)$ içindedir ve $m_i$, $g_i$'nin orada olan biricik tek terimlisidir. Demek ki $\mathrm{LT}(g_i) = m_i$'dir ve $\{g_1, \dots, g_s\}$ bir Gröbner tabanıdır. İndirgenmiştir, çünkü hiçbir $m_j$, $r_i$'nin bir terimini bölmez ve $j \ne i$ olan hiçbir $m_j$, $m_i$'yi bölmez.

*Biriciklik.* $G$, $I$'nın indirgenmiş bir Gröbner tabanı olsun. Baş tek terimlileri $\operatorname{in}(I)$'yı üretir, dolayısıyla $m_1, \dots, m_s$ bunların arasındadır. $G$'nin her baş tek terimlisi bir $m_i$'nin katıdır. Tanım gereğince hiçbir $\mathrm{LM}(g)$, ondan farklı bir $g' \in G$ için $\mathrm{LM}(g')$'ye bölünmez. Demek ki $G$'nin tam $s$ elemanı vardır ve baş terimleri $m_1, \dots, m_s$'dir. $g \in G$'nin baş terimi $m_i$ olsun ve $g = m_i - r$ yazın. $r$'nin terimleri $m_i$'den küçüktür, dolayısıyla $m_i$ bunların hiçbirini bölmez. $G$ indirgenmiş olduğundan öteki $m_j$'ler de bunların hiçbirini bölmez. Demek ki $r$'nin hiçbir terimi $\operatorname{in}(I)$ içinde değildir ve $m_i - r = g \in I$'dır. @prop:grob-unique-remainder gereğince $r = r_i$ ve $g = g_i$ olur.
:::

::: lean thm:grob-reduced
:::

Demek ki iki ideal ancak ve ancak aynı sıralamadaki indirgenmiş Gröbner tabanları eşit ise eşittir. Özel olarak, ancak ve ancak indirgenmiş taban $\{1\}$ ise $I = P$'dir.

::: algorithm alg:grob-buchberger (İndirgenmiş Gröbner tabanı)
Girdi: rasyonel katsayılı, her birinin terimleri herhangi bir sırada olan polinomların bir `fs` listesi. `Buchberger`'in çıktısı: @thm:grob-algorithm teoremindeki Gröbner tabanı. `Reduced`'un çıktısı: @thm:grob-reduced teoreminin varlık ispatı gereğince, en büyük baş tek terimli önce olmak üzere indirgenmiş taban. `minimal` fonksiyonu, $\mathrm{LM}(g_i)$'nin $m_j$'lerden biri olup olmadığını test eder ve her $m_j$ için bir eleman seçer.

```go file=examples/A7/groebner/groebner.go region=buchberger
// sorted returns a copy of f with its terms sorted by o.
func (o Order) sorted(f Poly) Poly {
    g := slices.Clone(f)
    slices.SortFunc(g, func(s, t Term) int { return o(t.E, s.E) })
    return g
}

// Buchberger returns a Gröbner basis of the ideal generated by fs. It sorts
// a copy of each generator, so the terms of fs may come in any order.
func (o Order) Buchberger(fs []Poly) []Poly {
    var g []Poly
    for _, f := range fs {
        if len(f) > 0 {
            g = append(g, o.sorted(f))
        }
    }
    for j := 1; j < len(g); j++ {
        for i := 0; i < j; i++ {
            if _, r := o.Divide(o.SPoly(g[i], g[j]), g); len(r) > 0 {
                g = append(g, r)
            }
        }
    }
    return g
}

// Reduced returns the reduced Gröbner basis of the ideal generated by fs.
func (o Order) Reduced(fs []Poly) []Poly {
    g := o.Buchberger(fs)
    var out []Poly
    for i := range g {
        if !minimal(g, i) {
            continue
        }
        m := Poly{{big.NewRat(1, 1), g[i][0].E}}
        _, r := o.Divide(m, g)
        out = append(out, o.sub(m, Term{m[0].C, make([]int, len(m[0].E))}, r))
    }
    slices.SortFunc(out, func(f, h Poly) int { return o(h[0].E, f[0].E) })
    return out
}
```
:::

## Elle bir çalıştırma

$k[x, y, z]$ içinde lex, $x > y > z$ ile $I = (y - x^2, z - x^3)$ olsun. Üreteçleri, baş katsayıları $1$ olacak biçimde, $g_1 = x^2 - y$ ve $g_2 = x^3 - z$ olarak yazarız. İlk S-polinomu şudur:
$$ S(g_1, g_2) = x(x^2 - y) - (x^3 - z) = -xy + z . $$
Hiçbir baş tek terimli $xy$'yi ya da $z$'yi bölmez, dolayısıyla kalan yenidir ve işaret farkıyla $g_3 = xy - z$'dir. Çiftlerin listesi birden üçe çıkar. @fig:grob-buchberger çalıştırmanın tamamını gösterir. Yeni elemanlar $g_4 = xz - y^2$ ve $g_5 = y^3 - z^2$'dir ve $g_5$ ile olan bütün çiftler $0$ kalanını verir.

::: figure fig:grob-buchberger {fig=a7-grob-buchberger width=0.9}
Lex'te $g_1 = x^2 - y$ ve $g_2 = x^3 - z$ için Buchberger algoritması. S-polinomları ve kalanlarıyla on çift. Vurgulu satırlar bir eleman ekler; bu eleman, işareti baş katsayı $1$ olacak biçimde seçilen kalandır.
:::

Baş tek terimliler $x^2, x^3, xy, xz, y^3$'tür. $x^2$, $x^3$'ü böldüğünden $g_2$'yi atarız. Öteki elemanlar @def:grob-reduced tanımını sağlar, dolayısıyla indirgenmiş Gröbner tabanı şudur:
$$ x^2 - y, \qquad xy - z, \qquad xz - y^2, \qquad y^3 - z^2 . $$ {#eq:grob-cubic-lex}

::: check chk:grob-buchberger
1. Lex'te $f = 2x^2y - z$ ve $g = 3xy^2 + 1$ için $S(f, g)$'yi hesaplayın.
2. @fig:grob-buchberger içindeki $(2, 4)$ ve $(3, 4)$ satırlarını elle kontrol edin.
3. $(2x + 4y,\ x + y)$'nin lex'teki indirgenmiş Gröbner tabanını bulun. Algoritma, derecesi $1$ olan polinomlar için ne yapar?
:::
