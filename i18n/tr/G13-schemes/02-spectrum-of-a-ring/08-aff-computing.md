---
title: "Kesirleri programla yapıştırma"
source: content/G13-schemes/02-spectrum-of-a-ring/08-aff-computing.md
source_hash: "39d0db90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birçok kesirden tek bir eleman

@thm:aff-exact ispatı bir algoritmadır. İçinde hesap yapabildiğimiz, bir elemanın $0$ olup olmadığına karar verebildiğimiz ve $1$'i verilen elemanların bir birleşimi olarak yazabildiğimiz bir halka gerektirir. $R$, $\mathbb{Z}$ ya da $\mathbb{F}_p[x]$ ise $R$ ve $R/(m)$ halkaları bu türdendir, çünkü birleşimi Öklid algoritması verir.

::: algorithm alg:aff-glue (Uyuşan kesirlerden tek bir eleman)
Girdi: yukarıdaki gibi $A = R/(m)$ ve $i = 1, \dots, n$ için $a_i, f_i \in A$. Çıktı: bütün $i$'ler için $A_{f_i}$'de $b = a_i/f_i$ olan $b \in A$ elemanı ya da iki kesrin bir ortak kısımda farklı olduğu ya da $D(f_i)$ kümelerinin $\operatorname{Spec} A$'yı örtmediği cevabı.

1. Bütün $i, j$ için $A$'da $(f_if_j)^N(a_if_j - a_jf_i) = 0$ olan en küçük $N \ge 0$'ı bulun. Hiç yoksa iki kesir farklıdır.
2. $A$'da $c_1f_1^{N + 1} + \dots + c_nf_n^{N + 1} = 1$ olan $c_1, \dots, c_n$'yi bulun. Yoksa kümeler örtmez.
3. $b = \sum_i c_ia_if_i^N$'yi döndürün.
:::

Bu, $r = 1$ ile @eq:aff-glued formülüdür. 1. adımda arama sonludur. $m = 0$ için halka bir tamlık bölgesidir, dolayısıyla $N \le 1$ yeter ve $N = 1$ yalnızca bir $f_i$, $0$ ise gerekir. $m \ne 0$ için $e$, $m$'nin çarpanlara ayrılışındaki en büyük üs olsun. $m$'deki her $q^s$ asal kuvveti için $f^e$ elemanı $q^s$ modülünde, $q$, $f$'yi bölüyorsa $0$'dır, bölmüyorsa tersinirdir. Demek ki $f$'nin bir kuvveti $A$'nın bir elemanını sıfırlıyorsa $f^e$ de onu sıfırlar ve $N \le e$ yeter. Program $m$'yi çarpanlara ayırmaz. Sabit bir `limit` sınırında durur; bu, $m = 0$ için $1$, $m \ne 0$ için $62$'dir. $2^{63}$'ten küçük tam sayılar için ve derecesi en çok $62$ olan polinomlar için $e \le 62$'dir. Programda $d$, $m$ ile $f_i^{N + 1}$ kuvvetlerinin en büyük ortak bölenidir.

```go file=examples/G13/spec/spec.go region=glue
for N = 0; !A.agree(a, f, N); N++ { // (f_i f_j)^N (a_i f_j - a_j f_i) = 0 for all i, j
    if N == limit {
        return b, N, ErrAgree
    }
}
d, c := m, make([]E, len(f)) // d = c_0 f_0^(N+1) + ... in A
for i := range f {
    var s, t E
    d, s, t = Gcd(R, d, A.pow(f[i], N+1))
    for j := range i {
        c[j] = A.mul(s, c[j])
    }
    c[i] = A.mod(t)
}
if R.IsZero(d) {
    return b, N, ErrCover
}
u, r := R.DivMod(R.Const(1), d)
if !R.IsZero(r) {
    return b, N, ErrCover // d is not a unit
}
b = R.Const(0)
for i := range f { // b is the sum of the c_i a_i f_i^N
    b = A.mod(R.Add(b, A.mul(A.mul(u, c[i]), A.mul(a[i], A.pow(f[i], N)))))
}
return b, N, nil
```

::: example ex:aff-glue-z12 (İki nokta üzerinde yapıştırma)
$\operatorname{Spec}\mathbb{Z}/12$ üzerinde, $D(2)$ üzerinde $1/2$'yi ve $D(3)$ üzerinde $1/3$'ü alın. Ortak kısım $D(6) = \varnothing$'dir, dolayısıyla kesirler orada uyuşur. Ama $a_1f_2 - a_2f_1 = 3 - 2 = 1$, $\mathbb{Z}/12$'de $0$ değildir. $6^2 = 0$ onu sıfırlar, $6$ sıfırlamaz, dolayısıyla $N = 2$'dir. Üçüncü kuvvetler için bir bağıntı $2 \cdot 2^3 + 7 \cdot 3^3 = 205 = 1$'dir. Demek ki
$$ b = 2 \cdot 1 \cdot 2^2 + 7 \cdot 1 \cdot 3^2 = 71 = 11 . $$
Kontrol: $\mathbb{Z}/3 = A_2$'de $11 \cdot 2 = 22 = 1$ ve $\mathbb{Z}/4 = A_3$'te $11 \cdot 3 = 33 = 1$'dir. Sonlu ayrık bir spektrum üzerinde yapıştırma, Çin kalan teoremidir.
:::

## Bir eğrinin liflerdeki noktaları

İkinci program, $V(I) \subseteq \operatorname{Spec}\mathbb{Z}[x]$'in bir $p$ asalı üzerindeki noktalarını bulur. A7 bunu tek bir polinom için deneme bölmesiyle yaptı (@alg:prsp-fibre-zx). Birkaç polinomla eğrileri kesiştiririz.

::: algorithm alg:aff-arithmetic-plane ($\mathbb{Z}$ üzerindeki bir eğrinin noktaları)
Girdi: $F_1, \dots, F_n \in \mathbb{Z}[x]$ polinomları ve bir $p$ asalı. Çıktı: $V(F_1, \dots, F_n)$'nin $p$ üzerindeki $(p, g)$ noktaları, her biri $\deg g$ derecesi ve katlılığıyla, ya da bütün lifin bu kümede olduğu cevabı.

1. $\bar F_1, \dots, \bar F_n$'nin $\mathbb{F}_p[x]$'teki en büyük ortak böleni $h$'yi hesaplayın. $h = 0$ ise bütün lif kümededir.
2. $h$'yi çarpanlara ayırın. Her indirgenemez $\bar g$ çarpanı tek bir nokta verir ve $h$'deki üssü katlılıktır.
:::

```go file=examples/G13/spec/spec.go region=fibre
R := Poly{p}
var h []int // a generator of the image of I in F_p[x]
for _, f := range eqs {
    h, _, _ = Gcd(R, h, R.Reduce(f))
}
factors, ok := zx.FibreZx(h, p) // the irreducible factors of h, by trial division
var out []Point
for _, g := range factors {
    out = append(out, Point{P: p, G: g.G, Deg: g.G.Deg(), Mult: g.Mult})
}
return out, ok
```

$x^2 + 1$ ve $29$'u geçmeyen asallar için çıktının üç biçimi vardır.

| $p$ | $V(x^2 + 1)$'in $p$ üzerindeki noktaları | derece | katlılık |
| --- | --- | --- | --- |
| $2$ | bir: $(2, x + 1)$ | $1$ | $2$ |
| $5$, $13$, $17$, $29$ | iki, $p = 13$ için: $(13, x + 5)$ ve $(13, x + 8)$ | $1$ | $1$ |
| $3$, $7$, $11$, $19$, $23$ | bir: $(p, x^2 + 1)$ | $2$ | $1$ |

Bütün $p < 100$'ler için derece çarpı katlılıkların toplamı, @prop:aff-fibre-degree önermesinin söylediği gibi $2$'dir ve durumlar, @sec:aff-fibres kısmında Gauss asallarının verdikleridir.

$x^2 + 1$ ve $2x - 1$ birlikte alındığında program $(5, x - 3)$ noktasını bulur ve başka hiçbir $p < 200$ üzerinde nokta bulmaz. Bu, @sec:aff-nilpotents kısmındaki $\mathbb{Z}/5$ halkasıyla uyuşur. $x^2 + 1$ ve $x - 7$ için $2$ ve $5$ üzerinde, ikisinin de katlılığı $1$ olan noktalar bulur. $7^2 + 1 = 50$ olduğundan burada halka $\mathbb{Z}[x]/(x^2 + 1, x - 7) = \mathbb{Z}/50$'dir. $5$ üzerindeki noktadaki sap $\mathbb{Z}/25$'tir. Demek ki eğriler orada birbirine değer ve program bunu görmez: kalınlaştırma lifin yönünde değil, $\mathbb{Z}$'nin yönündedir.

::: check chk:aff-computing
1. $\operatorname{Spec}\mathbb{Z}/6$ üzerinde, $D(2)$ üzerindeki $1/2$ ile $D(3)$ üzerindeki $1/3$'ü yapıştırın. Algoritma hangi $N$'yi kullanır?
2. @alg:aff-glue, $\operatorname{Spec}\mathbb{Z}$ üzerinde $a_1/4$ ve $a_2/6$'yı, eşit olduklarında da neden reddeder?
3. $V(x^2 - 2)$'nin $2$, $3$ ve $7$ üzerindeki noktalarını derece ve katlılıklarıyla bulun.
4. $x^2 + 1 = 0$ ile $x = 3$'ün kesişiminin halkasını bulun. Eğriler hangi asallar üzerinde kesişir?
:::
