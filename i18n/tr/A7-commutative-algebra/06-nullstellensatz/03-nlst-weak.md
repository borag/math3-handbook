---
title: "Zayıf Nullstellensatz"
source: content/A7-commutative-algebra/06-nullstellensatz/03-nlst-weak.md
source_hash: "bfc83d64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$P = k[x_1, \dots, x_n]$ olsun. Bir $a = (a_1, \dots, a_n) \in k^n$ noktası için şunu yazalım:
$$ \mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n) . $$ {#eq:nlst-point-ideal}
Bu, $a$'da sıfır olan bütün polinomların idealidir. Gerçekten de $f$'yi, $x_i - a_i$ farklarının bir polinomu olarak yeniden yazın. Sabit terimi $f(a)$'dır, öteki terimler ise $\mathfrak{m}_a$ içindedir. Demek ki $\mathfrak{m}_a$, $a$'daki $P \to k$ değerlendirme homomorfizmasının çekirdeğidir ve kalan sınıfı cismi $k$ olan bir maksimal idealdir. Bu, her cisim üzerinde geçerlidir. Nokta idealden geri bulunabilir, çünkü $V(\mathfrak{m}_a) = \{a\}$'dır.

Zayıf biçimiyle **Hilbert Nullstellensatz'ı** (Hilbert's Nullstellensatz), cebirsel kapalı bir cisim üzerinde başka maksimal ideal olmadığını söyler.

::: theorem thm:nlst-weak (Zayıf Nullstellensatz)
$k$ cebirsel kapalı bir cisim ve $P = k[x_1, \dots, x_n]$ olsun.

1. $a \mapsto \mathfrak{m}_a$ dönüşümü, $k^n$'den $P$'nin maksimal ideallerinin kümesine bir birebir eşlemedir.
2. $P$'nin her $J$ has idealinin bir sıfırı vardır, yani $V(J) \neq \emptyset$'dir.
3. $f_1, \dots, f_m \in P$ polinomlarının $k^n$ içinde ortak sıfırı ancak ve ancak $1 = g_1 f_1 + \dots + g_m f_m$ olan $g_1, \dots, g_m \in P$ varsa yoktur.
:::

::: proof
1. $\mathfrak{m}$, $P$'nin bir maksimal ideali olsun. @prop:nlst-residue-fields önermesinin 1. maddesi gereğince $k \to P/\mathfrak{m}$ dönüşümü bir izomorfizmadır. Demek ki her $i$ için $x_i - a_i \in \mathfrak{m}$ olan bir $a_i \in k$ vardır. O hâlde $\mathfrak{m}_a \subseteq \mathfrak{m}$ olur ve $\mathfrak{m}_a$ maksimal olduğundan ikisi eşittir. $V(\mathfrak{m}_a) = \{a\}$ olduğundan $a$ noktası biriciktir.
2. $J$ has ideali bir maksimal idealin içindedir ve bu maksimal ideal bir $a$ için $\mathfrak{m}_a$'dır. Her $f \in J$, $\mathfrak{m}_a$ içindedir, dolayısıyla $f(a) = 0$ ve $a \in V(J)$ olur.
3. @sec:nlst-opening kısmının gösterdiği gibi, bir sertifika ortak sıfırları dışlar. Ortak sıfır yoksa $J = (f_1, \dots, f_m)$ ideali için $V(J) = \emptyset$ olur. 2. madde gereğince $J$ has değildir, dolayısıyla $1 \in J$ olur.
:::

::: lean thm:nlst-weak
:::

@fig:nlst-maximal bu birebir eşlemeyi düzlem için gösterir.

::: figure fig:nlst-maximal {fig=a7-nlst-maximal width=0.85}
Cebirsel kapalı bir $k$ cismi için $k[x, y]$'nin noktaları ve maksimal idealleri. Solda, düzlemin her $(a, b)$ noktası, sağda, orada sıfır olan polinomların $(x - a, y - b)$ idealiyle eşlenir. Başka maksimal ideal yoktur.
:::

Teorem, A4, @sec:noeth-varieties kısmındaki, hangi ideallerin bir sıfırı olduğu sorusunu yanıtlar.

## Başka cisimler

Cebirsel kapalı olmayan bir $k$ cismi için sıfırlar $\overline{k}$ cebirsel kapanışında ortaya çıkar (A5, @thm:aclo-existence).

::: corollary cor:nlst-any-field (Cebirsel kapanış üzerindeki sıfırlar)
$k$ herhangi bir cisim, $\overline{k}$, $k$'nin bir cebirsel kapanışı ve $P = k[x_1, \dots, x_n]$ olsun.

1. $P$'nin her maksimal ideali, bir $a \in \overline{k}^n$ noktası için $f(a) = 0$ olan bütün $f \in P$ polinomlarının kümesidir. Tersine, her $a \in \overline{k}^n$ için bu küme bir maksimal idealdir.
2. $P$'nin her has idealinin $\overline{k}^n$ içinde bir sıfırı vardır.
3. $f_1, \dots, f_m \in P$ polinomlarının $\overline{k}^n$ içinde ortak sıfırı yoksa $g_i \in P$ olmak üzere $1 = g_1 f_1 + \dots + g_m f_m$ olur.
:::

::: proof
1. $\mathfrak{m}$ maksimal olsun. @prop:nlst-residue-fields gereğince $P/\mathfrak{m}$, $k$'nin sonlu bir genişlemesidir. A5, @thm:aclo-uniqueness gereğince $k$ üzerinde bir $\tau : P/\mathfrak{m} \to \overline{k}$ homomorfizması vardır. $a_i$, $x_i$'nin sınıfının $\tau$ altındaki görüntüsü olsun. O zaman $f(a_1, \dots, a_n)$, $f$'nin sınıfının görüntüsüdür. $\tau$ birebir olduğundan bu, ancak ve ancak $f \in \mathfrak{m}$ ise $0$'dır. Tersine, $f \mapsto f(a)$ değerlendirme homomorfizmasının görüntüsü $k[a_1, \dots, a_n]$'dir. Bu, $k$ üzerinde tam olan bir tamlık bölgesidir, dolayısıyla @prop:intx-field gereğince bir cisimdir ve çekirdek maksimaldir.
2. Bir has ideal bir maksimal idealin içindedir, dolayısıyla 1. madde bir sıfır verir.
3. 2\. madde gereğince $P$'nin $(f_1, \dots, f_m)$ ideali has değildir.
:::

::: lean cor:nlst-any-field
:::

Rasyonel polinomların karmaşık ortak sıfırı yoksa 3. madde rasyonel katsayılı bir sertifika verir.

::: example ex:nlst-real-plane ($\mathbb{R}[x, y]$'nin maksimal idealleri)
Sonuç gereğince $\mathbb{R}[x, y]$'nin bir $\mathfrak{m}$ maksimal ideali, bir $a \in \mathbb{C}^2$ noktasında sıfır olan gerçek polinomların kümesidir. $a$'da sıfır olan bir gerçek polinom, $\bar{a}$ eşlenik noktasında da sıfır olur. Demek ki $a$ ile $\bar{a}$ aynı ideali verir.

Tersine, $a$ ile $b$ aynı $\mathfrak{m}$ idealini versin. O zaman $x \mapsto a_1$, $y \mapsto a_2$ ile $x \mapsto b_1$, $y \mapsto b_2$, $\mathbb{R}$ üzerinde iki $\mathbb{R}[x, y]/\mathfrak{m} \to \mathbb{C}$ homomorfizması tanımlar. Kalan sınıfı cismi $\mathbb{R}$ ise bunlar aynıdır. Aksi hâlde kalan sınıfı cismi $\mathbb{C}$'ye izomorftur ve $\mathbb{C}$'nin $\mathbb{R}$ üzerindeki otomorfizmaları yalnızca birim dönüşüm ile eşlenik almadır. Demek ki $b = a$ ya da $b = \bar{a}$ olur.

O hâlde $\mathbb{R}[x, y]$'nin maksimal idealleri, gerçek noktalar ile eşlenik karmaşık noktaların $\{a, \bar{a}\}$ çiftleridir. $x^2 + y^2 + 1 = 0$ eğrisinin birinci türden noktası yoktur. $\{(i, 0), (-i, 0)\}$ çifti eğrinin üzerindedir ve $x^2 + y^2 + 1$'i içeren $(x^2 + 1, y)$ maksimal idealini verir.
:::

## Bir sertifika aramak

$g_i$'lerin derecesi en çok $N$ ise @eq:nlst-certificate, katsayıları için bir doğrusal denklem sistemidir. Demek ki sırayla $N = 0, 1, 2, \dots$ değerlerini deneyebiliriz.

::: algorithm alg:nlst-certificate (Derecesi sınırlı bir sertifika)
Girdi: $n \leq 4$ olmak üzere $f, g, h \in \mathbb{Q}[x_1, \dots, x_n]$ polinomları ve bir $N$ sınırı. Çıktı: toplam derecesi en çok $N$ olan ve $h = uf + vg$ eşitliğini sağlayan $u, v$ polinomları ya da böyle polinomların olmadığı cevabı. $h = 1$ için bu, $f$ ile $g$'nin ortak sıfırı olmadığını gösteren bir sertifikadır.

```go file=examples/A7/nullstellensatz/nullstellensatz.go region=certificate
mons := Monomials(vars(f, g, h), N) // the monomials of total degree at most N
var cols []Poly                     // the products (monomial)*f, then (monomial)*g
for _, p := range []Poly{f, g} {
    for _, m := range mons {
        cols = append(cols, p.Shift(m))
    }
}
c, ok := solve(cols, h) // one linear equation for each monomial that occurs
if !ok {
    return nil, nil, false // no u and v of degree at most N
}
u, v = make(Poly), make(Poly)
for i, m := range mons {
    u.add(m, c[i])
    v.add(m, c[len(mons)+i])
}
return u, v, true
```
:::

`examples/A7/nullstellensatz` içindeki testler, $xy - 1$ ve $x$ için $N = 1$ ile $u = -1$ ve $v = y$'yi bulur, $N = 0$ ile ise hiçbir şey bulmaz. Sonucun 3. maddesi gereğince arama, $\overline{\mathbb{Q}}^n$ içinde ortak sıfırı olmayan her çift için sona erer. Öteki çiftler için, $N$ için bir sınır bilinmiyorsa, sonsuza kadar sürer (@sec:nlst-effective).

::: check chk:nlst-weak
1. $\mathbb{C}[x, y]$'nin $(x + y - 3, x - y - 1)$ maksimal idealine $\mathbb{C}^2$'nin hangi noktası karşılık gelir?
2. $\mathbb{C}^2$'nin hangi noktaları $\mathbb{Q}[x, y]$'nin $(x^2 - 2, y^2 - 3)$ maksimal idealini verir?
3. $\mathbb{R}[x, y]$'nin, $(1 + i, i)$, $(1 - i, -i)$ çiftine karşılık gelen maksimal idealinin üreteçlerini bulun.
:::
