---
title: Cisim üzerinde polinomlar
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/01-minp-polynomials.md
source_hash: "cfe4d2d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$ bir cisim olsun. $F$ üzerinde bir polinom, katsayıları $F$ içinde olan $p(x) = a_0 + a_1 x + \dots + a_m x^m$ ifadesidir. İki polinom, katsayıları eşit olduğunda eşittir. $F$ üzerindeki polinomlar, olağan toplama ve çarpmayla birlikte $F[x]$ kümesini oluşturur. $a_m \neq 0$ ise $p$'nin derecesi $m$'dir ve $a_m$ onun baş katsayısıdır. Sıfır polinomunun derecesi yoktur ve ona $-\infty$ derecesini veririz. Baş katsayısı $1$ olan polinoma monik denir.

Sonlu bir cisim üzerinde bir polinom, verdiği fonksiyonla aynı şey değildir. $\mathbb{F}_2$ üzerinde $x^2 + x$ polinomu sıfır değildir ama $0$ ve $1$ noktalarındaki değeri $0$'dır. Bu yüzden değerleri değil, katsayıları karşılaştırırız.

$pq$'nun baş katsayısı, $p$ ve $q$'nun baş katsayılarının çarpımıdır. Bir cismin sıfırdan farklı elemanlarının çarpımı sıfır değildir, bu yüzden
$$ \deg(pq) = \deg p + \deg q. $$
Özellikle $p \neq 0$ ve $q \neq 0$ iken $pq \neq 0$ olur ve sadeleştirme yapabiliriz: $pq = pr$ ve $p \neq 0$ ise $q = r$.

## Kalanlı bölme

::: proposition prop:minp-division (Kalanlı bölme)
$a$ ve $b$, $F$ üzerinde polinomlar olsun ve $b \neq 0$ olsun. Şu koşulu sağlayan $q$ ve $r$ polinomları vardır ve bunlar tektir:
$$ a = qb + r, \qquad \deg r < \deg b. $$
:::

::: proof
Varlık, $a$'nın derecesi üzerinden tümevarımla gösterilir. $\deg a < \deg b$ ise $q = 0$ ve $r = a$ alın. Değilse $a$'nın derecesi $m$, baş katsayısı $\alpha$ olsun; $b$'nin derecesi $n \leq m$, baş katsayısı $\beta$ olsun. $a_1 = a - (\alpha / \beta) x^{m - n} b$ polinomunun derecesi $m$'den küçüktür, çünkü $m$ dereceli terimler birbirini götürür. Tümevarım varsayımından $a_1 = q_1 b + r$ ve $\deg r < \deg b$ olur. O zaman $a = (q_1 + (\alpha / \beta) x^{m-n}) b + r$ bulunur.

Teklik. $qb + r = q'b + r'$ ise $(q - q')b = r' - r$ olur. Sağ tarafın derecesi $\deg b$'den küçüktür. $q \neq q'$ ise sol tarafın derecesi en az $\deg b$ olur. Yani $q = q'$ ve sonra $r = r'$ bulunur.
:::

::: lean prop:minp-division
:::

İspat uzun bölmedir ve her cisim üzerinde çalışır, çünkü yalnızca $b$'nin sıfırdan farklı baş katsayısı $\beta$'ya böler. $q$'ya [bölüm]{.idx}, $r$'ye [kalan]{.idx} deriz. Kalan $0$ olduğunda $b$'nin $a$'yı böldüğünü söyler ve $b \mid a$ yazarız.

::: algorithm alg:minp-divmod (Kalanlı bölme)
1. $q = 0$ ve $r = a$ alın
2. $\deg r \geq \deg b$ olduğu sürece:
3. | $k = \deg r - \deg b$ ve $c = (r\text{'nin baş katsayısı}) / (b\text{'nin baş katsayısı})$ olsun
4. | $q$'ya $c x^k$ ekleyin ve $r$'den $c x^k b$ çıkarın
5. $q$ ve $r$'yi döndürün
:::

```go file=examples/A2/poly/poly.go region=divmod
r = FromRats(a)
n := b.Degree()
q = make(Poly, max(r.Degree()-n+1, 0))
for i := range q {
    q[i] = new(big.Rat)
}
inv := new(big.Rat).Inv(b[n])
for r.Degree() >= n {
    k := r.Degree() - n                  // the next term of q is c x^k
    c := new(big.Rat).Mul(r.Lead(), inv) // it cancels the leading term of r
    q[k] = c
    for i := 0; i <= n; i++ {
        r[i+k].Sub(r[i+k], new(big.Rat).Mul(c, b[i]))
    }
    r = r.trim()
}
return q.trim(), r
```

`examples/A2/poly` paketi bir polinomu rasyonel katsayılarının listesi olarak saklar, bu yüzden aritmetik kesindir. Örneğin $x^4 + 1$ polinomunu $x^2 + x + 1$'e böler ve şunu bulur:
$$ x^4 + 1 = (x^2 - x)(x^2 + x + 1) + (x + 1). $$
$b = x - c$ iken kalan bir sabittir ve $x = c$ yazmak bunun $a(c)$ olduğunu gösterir. Yani $x - c$ polinomu ancak ve ancak $a(c) = 0$ ise $a$'yı böler: bu, artık herhangi bir cisim üzerinde, çarpan teoremidir. $m$ dereceli sıfırdan farklı bir polinomun $F$ içinde en çok $m$ kökü vardır, çünkü her kök $1$ dereceli bir çarpan ayırır.

## En büyük ortak bölenler

::: definition def:minp-gcd (En büyük ortak bölen)
$a$ ve $b$, ikisi birden sıfır olmayan, $F$ üzerinde polinomlar olsun. $a$ ile $b$'nin bir [en büyük ortak bölen]{.idx}i, $a$'yı ve $b$'yi bölen ve $a$ ile $b$'nin her ortak böleni tarafından bölünen monik bir $g$ polinomudur. $g = \gcd(a, b)$ yazarız. $\gcd(a, b) = 1$ olduğunda $a$ ve $b$ polinomları aralarında asaldır.
:::

::: lean def:minp-gcd
:::

Birbirini bölen iki monik polinom eşittir. Dolayısıyla en çok bir EBOB vardır. Sonraki önerme EBOB'un var olduğunu ve $a$ ile $b$'nin bir bileşimi olduğunu gösterir.

::: proposition prop:minp-bezout (Bézout)
$a$ ve $b$, ikisi birden sıfır olmayan, $F$ üzerinde polinomlar olsun. O zaman $\gcd(a, b)$ vardır ve şu koşulu sağlayan $s$ ve $t$ polinomları bulunur:
$$ sa + tb = \gcd(a, b). $$
Bu, $sa + tb$ biçimindeki polinomlar arasında derecesi en küçük olan monik polinomdur.
:::

::: proof
$I = \{sa + tb : s, t \in F[x]\}$ kümesi sıfırdan farklı bir polinom içerir. $g$, $I \setminus \{0\}$ içinde derecesi en küçük olan bir polinom olsun ve onu baş katsayısına bölün; böylece $g$ monik olur ve hâlâ $I$ içindedir. $a$'yı $g$'ye bölün: $a = qg + r$ ve $\deg r < \deg g$. O zaman $r = a - qg$ polinomu $I$ içindedir ve derecesi $g$'nin derecesinden küçüktür, yani $r = 0$. Böylece $g \mid a$ olur ve aynı biçimde $g \mid b$ olur. $d$, $a$ ve $b$'yi bölüyorsa $d$, $sa + tb = g$'yi de böler. Yani $g$, EBOB'dur.
:::

::: lean prop:minp-bezout
:::

İspat, $s$ ve $t$'yi bulmak için bir yöntem vermez. [[euclidean-algorithm|Öklid algoritması]] verir. $a$'yı $b$'ye, sonra $b$'yi kalana bölün ve kalan $0$ olana kadar sürdürün:
$$ r_0 = a, \quad r_1 = b, \quad r_{i-1} = q_i r_i + r_{i+1}. $$
$r_{i-1}$ ve $r_i$'nin bir ortak böleni $r_{i+1}$'i böler; $r_i$ ve $r_{i+1}$'in bir ortak böleni de $r_{i-1}$'i böler. Yani bütün $(r_{i-1}, r_i)$ ikililerinin ortak bölenleri aynıdır ve sıfırdan farklı son kalan, monik yapıldığında EBOB'dur. Dereceler her adımda düşer, bu yüzden algoritma en çok $\deg b + 1$ bölmeden sonra durur (@fig:minp-euclid-steps). Her kalan için $r_i = s_i a + t_i b$ eşitliğini tutarsak sonunda $s$ ve $t$'yi elde ederiz.

::: algorithm alg:minp-gcd (Genişletilmiş Öklid algoritması)
1. $(r_0, s_0, t_0) = (a, 1, 0)$ ve $(r_1, s_1, t_1) = (b, 0, 1)$ alın
2. $r_1 \neq 0$ olduğu sürece:
3. | bölün: $r_0 = q r_1 + r$
4. | $(r_0, r_1)$ yerine $(r_1, r)$, $(s_0, s_1)$ yerine $(s_1, s_0 - q s_1)$ ve $(t_0, t_1)$ yerine $(t_1, t_0 - q t_1)$ koyun
5. $c$, $r_0$'ın baş katsayısı olsun
6. $g = r_0 / c$, $s = s_0 / c$ ve $t = t_0 / c$'yi döndürün
:::

```go file=examples/A2/poly/poly.go region=gcd
r0, r1 := FromRats(a), FromRats(b)
s0, s1 := New(1), Poly{} // invariant: r0 = s0 a + t0 b
t0, t1 := Poly{}, New(1) // and r1 = s1 a + t1 b
for !r1.IsZero() {
    q, r := DivMod(r0, r1)
    r0, r1 = r1, r
    s0, s1 = s1, Sub(s0, Mul(q, s1))
    t0, t1 = t1, Sub(t0, Mul(q, t1))
}
if r0.IsZero() {
    return Poly{}, Poly{}, Poly{}
}
c := new(big.Rat).Inv(r0.Lead()) // make the gcd monic
return Scale(c, r0), Scale(c, s0), Scale(c, t0)
```

::: figure fig:minp-euclid-steps {fig=a2-minp-euclid-steps width=0.85}
Öklid algoritmasında kalanların dereceleri. $\mathbb{Q}$ üzerinde $x^6 + 1$ ve $x^5 + 2x^3 + x + 1$ için her adım dereceyi bir azaltır ve EBOB $1$'dir. $x^3 - 1$ ve $x^2 - 1$ için ikinci kalan $0$'dır ve EBOB $x - 1$'dir.
:::

::: example ex:minp-gcd (Bir EBOB ve Bézout katsayıları)
$\mathbb{Q}$ üzerinde $a = x^3 - 1$ ve $b = x^2 - 1$ olsun. İlk bölme $x^3 - 1 = x(x^2 - 1) + (x - 1)$ verir. İkinci bölme $x^2 - 1 = (x + 1)(x - 1) + 0$ verir. Yani $\gcd(a, b) = x - 1$ olur ve ilk satır $x - 1 = 1 \cdot a - x \cdot b$ verir: burada $s = 1$ ve $t = -x$'tir.
:::

## İndirgenemez polinomlar ve çarpanlara ayırma

::: definition def:minp-irreducible (İndirgenemez polinom)
$F$ üzerinde derecesi en az $1$ olan bir $p$ polinomu, $F$ üzerinde daha küçük dereceli iki polinomun çarpımı değilse, $p$'ye $F$ üzerinde **indirgenemez polinom** (irreducible polynomial) denir.
:::

::: lean def:minp-irreducible
:::

İndirgenemezlik cisme bağlıdır. $1$ dereceli her polinom indirgenemezdir. İndirgenemez olmayan $2$ ya da $3$ dereceli bir polinomun $1$ dereceli bir çarpanı vardır; bu yüzden bu derecelerdeki bir polinom ancak ve ancak $F$ içinde kökü yoksa $F$ üzerinde indirgenemezdir.

::: example ex:minp-irreducible (Aynı polinom, dört cisim)
1. $\mathbb{Q}$ üzerinde $x^2 - 2$ indirgenemezdir, çünkü $\sqrt{2}$ rasyonel değildir. $\mathbb{R}$ üzerinde $(x - \sqrt{2})(x + \sqrt{2})$ olur.
2. $\mathbb{R}$ üzerinde $x^2 + 1$ indirgenemezdir, çünkü gerçek kökü yoktur. $\mathbb{C}$ üzerinde $(x - i)(x + i)$ olur.
3. $\mathbb{F}_2$ üzerinde $x^2 + 1 = (x + 1)^2$ olur, çünkü $2x = 0$'dır. $x^2 + x + 1$ ise $\mathbb{F}_2$ üzerinde indirgenemezdir: $0$ ve $1$ noktalarındaki değerlerinin ikisi de $1$'dir.
4. Cebirin temel teoremi gereğince $\mathbb{C}$ üzerinde indirgenemez polinomlar $1$ dereceli olanlardır. $\mathbb{R}$ üzerinde ise $1$ dereceli olanlar ve gerçek kökü olmayan $2$ dereceli olanlardır (@exr:minp-irreducible).
:::

İndirgenemez polinomlar, F1'deki asal sayıların rolünü oynar. Temel adım tam sayılardakiyle aynıdır.

::: lemma lem:minp-euclid (Öklid lemması)
$p$ indirgenemez olsun. $p$, $ab$'yi bölüyorsa $p$, $a$'yı böler ya da $p$, $b$'yi böler.
:::

::: proof
$p$'nin monik bölenleri $1$ ve $p$'nin baş katsayısına bölünmüş hâlidir. $p$, $a$'yı bölmüyorsa $\gcd(p, a) = 1$ olur, yani bir $s$ ve $t$ için $sp + ta = 1$ olur. $b$ ile çarpın: $b = spb + tab$. $p$ polinomu iki terimi de böler, dolayısıyla $b$'yi böler.
:::

::: lean lem:minp-euclid
:::

::: proposition prop:minp-unique-factorization (Tek türlü çarpanlara ayırma)
$F$ üzerinde derecesi en az $1$ olan her monik $a$ polinomu, monik indirgenemez polinomların bir $a = p_1 p_2 \cdots p_k$ çarpımıdır. Çarpanlar, sıraları farkıyla tektir.
:::

::: proof
Varlık, derece üzerinden tümevarımla gösterilir. $a$ indirgenemezse $k = 1$ alın. Değilse $a = bc$ olur; burada $b$ ve $c$ daha küçük derecelidir ve monik alınabilir. $b$ ve $c$'yi çarpanlarına ayırın ve listeleri birleştirin.

Teklik, $k$ üzerinden tümevarımla gösterilir. $p_1 \cdots p_k = p'_1 \cdots p'_l$ olsun. @lem:minp-euclid tekrar tekrar uygulanırsa $p_1$ bir $p'_j$ polinomunu böler. İkisi de monik ve indirgenemezdir, yani $p_1 = p'_j$ olur. Onu sadeleştirin ve tümevarımı daha kısa iki çarpıma uygulayın.
:::

::: lean prop:minp-unique-factorization
:::

Eşit çarpanları gruplayıp, farklı monik indirgenemez $p_i$'ler için $a = p_1^{e_1} \cdots p_k^{e_k}$ yazarız. O zaman $a$'nın monik bölenleri, $0 \leq d_i \leq e_i$ olmak üzere $p_1^{d_1} \cdots p_k^{d_k}$ çarpımlarıdır ve $\gcd(a, b)$ her $p_i$ için küçük olan üssü alır. Bir polinom $1$ dereceli çarpanların çarpımı olduğunda, onun $F$ üzerinde [parçalandığını]{.idx} söyleriz. Her polinom $\mathbb{C}$ üzerinde parçalanır.

::: check chk:minp-polynomials
$\mathbb{Q}$ üzerinde $\gcd(x^4 - 1, x^3 + x^2 + x + 1)$ değerini Öklid algoritmasıyla bulun. $x^3 + x + 1$ polinomu $\mathbb{F}_2$ üzerinde indirgenemez mi?
:::
