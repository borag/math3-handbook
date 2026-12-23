---
title: "Birden çok değişkende bölme"
source: content/A7-commutative-algebra/13-groebner-bases/03-grob-division.md
source_hash: "4f2f0f56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$P$ üzerinde bir tek terimli sıralamasını sabit tutun. Açılıştaki örnek bir teoreme ve bir algoritmaya dönüşür.

::: theorem thm:grob-division (Birden çok değişkende bölme)
$f \in P$ ve $f_1, \dots, f_s$, $s \ge 0$ olmak üzere $P$'nin sıfırdan farklı polinomları olsun. Aşağıdaki iki koşulu sağlayan ve
$$ f = q_1 f_1 + \dots + q_s f_s + r $$ {#eq:grob-division}
olan $q_1, \dots, q_s, r \in P$ vardır:

1. $r$'nin hiçbir terimi $\mathrm{LM}(f_1), \dots, \mathrm{LM}(f_s)$'nin herhangi birine bölünmez;
2. $q_i \ne 0$ olan her $i$ için $\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$'dir ve $r \ne 0$ ise $\mathrm{LM}(r) \le \mathrm{LM}(f)$'dir.
:::

::: proof
Şu eşitliği sağlayan $p, q_1, \dots, q_s, r$ polinomlarını tutarız:
$$ f = p + q_1 f_1 + \dots + q_s f_s + r . $$ {#eq:grob-invariant}
Başlangıçta $p = f$'dir ve ötekiler $0$'dır. $p \ne 0$ olduğu sürece bir adım atarız.

- Bir $\mathrm{LM}(f_i)$, $\mathrm{LM}(p)$'yi bölüyorsa böyle ilk $i$'yi alın ve $t = \mathrm{LT}(p)/\mathrm{LT}(f_i)$ olsun. $p$ yerine $p - t f_i$, $q_i$ yerine $q_i + t$ koyun.
- Yoksa $p$ yerine $p - \mathrm{LT}(p)$, $r$ yerine $r + \mathrm{LT}(p)$ koyun.

İki adım da @eq:grob-invariant eşitliğini korur. Birincisinde $\mathrm{LT}(t f_i) = \mathrm{LT}(p)$'dir, dolayısıyla baş terimler birbirini götürür. Demek ki iki durumda da yeni $p$, $0$'dır ya da baş tek terimlisi daha küçüktür. @prop:grob-well-ordered gereğince iniş durur ve yalnızca $p = 0$ iken durur. Bu, @eq:grob-division eşitliğini verir.

1\. özellik geçerlidir, çünkü $r$'ye giren her terim testi geçmiştir. 2. özellik için, her zaman $\mathrm{LM}(p) \le \mathrm{LM}(f)$'dir. Demek ki $r$'nin her teriminin tek terimlisi en çok $\mathrm{LM}(f)$'dir. Ayrıca $q_i f_i$, $p$ o adımdaki $p$ olmak üzere, $\mathrm{LM}(t f_i) = \mathrm{LM}(p) \le \mathrm{LM}(f)$ olan $t f_i$ polinomlarının bir toplamıdır.
:::

::: lean thm:grob-division
:::

İspattaki işleme **çok değişkenli bölme algoritması** (division algorithm in several variables) denir. $q_1, \dots, q_s$'ye onun, $f_1, \dots, f_s$ listesine bölmedeki bölümleri, $r$'ye *kalanı* deriz. $f = 0$ ise adım yoktur ve bütün bölümler ile kalan $0$'dır. $n = 1$ ve $s = 1$ için bu, alışılmış bölmedir.

Örnek olarak, lex'te $f = x^3 + 2xy + y$'yi $f_1 = x^2 - y$ ve $f_2 = xy - 1$'e bölün. @fig:grob-division dört adımı gösterir. Sonuç şudur:
$$ x^3 + 2xy + y = x(x^2 - y) + 3(xy - 1) + (y + 3) . $$ {#eq:grob-division-run}

::: figure fig:grob-division {fig=a7-grob-division width=0.9}
Lex'te $x^3 + 2xy + y$'nin $x^2 - y$ ve $xy - 1$'e bölünüşü. Her satır geriye kalanı, ok ise baş teriminin nereye gittiğini gösterir: birinci bölüme, ikinci bölüme ya da kalana.
:::

::: algorithm alg:grob-divide (Birden çok değişkende bölme)
Girdi: rasyonel katsayılı bir `f` polinomu ve rasyonel katsayılı, sıfırdan farklı polinomların bir `fs` listesi; her biri `o` sıralamasında en büyük tek terimli önce gelecek biçimde sıralanmıştır. Çıktı: @thm:grob-division teoremindeki bölümler ve kalan.

```go file=examples/A7/groebner/groebner.go region=divide
// Divide returns the quotients and the remainder of f on division by fs.
// It tries the divisors in the order of the list, and none of them is 0.
func (o Order) Divide(f Poly, fs []Poly) (q []Poly, r Poly) {
    q = make([]Poly, len(fs))
    for len(f) > 0 {
        lead, i := f[0], 0
        for i < len(fs) && !divides(fs[i][0].E, lead.E) {
            i++
        }
        if i == len(fs) {
            r, f = append(r, lead), f[1:]
            continue
        }
        t := quo(lead, fs[i][0])
        q[i] = append(q[i], t)
        f = o.sub(f, t, fs[i])
    }
    return q, r
}
```
:::

@eq:grob-first ve @eq:grob-second eşitliklerinin gösterdiği gibi, kalan bölenlerin sırasına bağlıdır. Üyelik için bir test de değildir: $x - y$, $(xy - 1, y^2 - 1)$ içindedir ve kendi kalanıdır. Yalnızca bir yön geçerlidir. Kalan $0$ ise @eq:grob-division, $f$'yi $(f_1, \dots, f_s)$ içine koyar. Hatta daha fazlasını, yani çarpımlar üzerinde bir sınır verir.

$f \ne 0$'ın sıfırdan farklı $g_1, \dots, g_s$ ile bir *standart gösterimi*, $h_i \ne 0$ olan her durumda $\mathrm{LM}(h_i g_i) \le \mathrm{LM}(f)$ olan bir $f = h_1 g_1 + \dots + h_s g_s$ denklemidir. $f = 0$ için bütün $h_i = 0$ alırız. Demek ki $0$ kalanı bir standart gösterim verir. @eq:grob-hidden içinde çarpımların baş tek terimlisi $xy^2 > x$'tir, dolayısıyla o denklem $x - y$'nin bir standart gösterimi değildir.

::: check chk:grob-division
1. Lex'te $x^3 + 2xy + y$'yi $xy - 1$ ve $x^2 - y$'ye, bu sırayla bölün.
2. Lex'te $x^2$'yi $x - y$ ve $x - z$'ye, listenin iki sırasıyla da bölün.
3. @thm:grob-division, $s = 0$ için ve bir $f_i$ sabit iken ne söyler?
:::
