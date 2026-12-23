---
title: "Limitsiz bir türev"
source: content/G13-schemes/10-smooth-morphisms/01-smo-opening.md
source_hash: "1c6214f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karesi sıfır olan bir sayı

$A$ bir halka olsun. $A[\varepsilon]$ dual sayılarında $\varepsilon^2 = 0$'dır (@def:aff-thickening). Demek ki $(a + \varepsilon)^m = a^m + ma^{m - 1}\varepsilon$'dur, çünkü binom teoreminin öteki bütün terimleri $\varepsilon^2$ içerir. Bir $f \in A[x]$ polinomu için $f'$, her $x^m$'nin yerinde $mx^{m - 1}$ olan polinom olsun. Toplamlar alarak şunu elde ederiz:
$$ f(a + b\varepsilon) = f(a) + f'(a)\,b\,\varepsilon \qquad (a, b \in A) . $$ {#eq:smo-dual}
Bu, Taylor formülüdür ve burada kesindir. Her halka üzerinde, $A$'da $m = 0$ olduğu yerde de, geçerlidir.

::: algorithm alg:smo-dual (Dual sayılarla türev)
*Girdi:* $\mathbb{Z}/m$ üzerinde bir $f = c_0 + c_1x + \dots + c_dx^d$ polinomu ve $a \in \mathbb{Z}/m$. *Çıktı:* $f(a)$ ve $f'(a)$.

1. $(\mathbb{Z}/m)[\varepsilon]$'da $r = 0$ koyun.
2. $i = d, d - 1, \dots, 0$ için $r$'nin yerine $r \cdot (a + \varepsilon) + c_i$ koyun.
3. $r = f(a) + f'(a)\varepsilon$'un iki kısmını döndürün.
:::

*Neden doğrudur.* 1\. ve 2. adımlar $f(a + \varepsilon)$ için Horner kuralıdır ve sonucu @eq:smo-dual verir. Programda türev için hiçbir formül geçmez.

```go file=examples/G13/smooth/smooth.go region=dual
// Dual is the number A + B e over Z/m, where e^2 = 0.
type Dual struct{ A, B int }

// Taylor returns f(a + e) for f = c[0] + c[1] x + c[2] x^2 + ... over Z/m. The numbers a and c[i] lie between 0 and m-1.
func Taylor(c []int, a, m int) Dual {
    var r Dual
    for i := len(c) - 1; i >= 0; i-- {
        r = Dual{(r.A*a + c[i]) % m, (r.A + r.B*a) % m} // r (a + e) + c[i]
    }
    return r
}
```

@fig:smo-opening içindeki grafik için program $\mathbb{F}_5$ üzerinde $f(2 + \varepsilon) = 3 + 4\varepsilon$ döndürür.

## Bir eğrinin teğet vektörleri

$k$ bir cisim, $g \in k[x, y]$ ve $(a, b)$, $g = 0$ eğrisi üzerinde, koordinatları $k$'de olan bir nokta olsun. $\operatorname{Spec} k[\varepsilon]$'dan eğriye giden ve $(a, b)$'de başlayan bir morfizma, $g = 0$'ın bir $(a + u\varepsilon, b + v\varepsilon)$ çözümüdür. Her değişken için @eq:smo-dual gereğince bu şu demektir:
$$ \frac{\partial g}{\partial x}(a, b)\,u + \frac{\partial g}{\partial y}(a, b)\,v = 0 . $$ {#eq:smo-tangent}
Demek ki bir noktadaki teğet vektörler, boyutu $1$ ya da $2$ olan bir vektör uzayıdır. Boyut, ancak ve ancak iki türev de noktada sıfır oluyorsa $2$'dir.

::: example ex:smo-tangent-line (Her noktasında bir teğet doğrusu olan bir eğri)
$g = y^2 - x^3 + x$ olsun. Türevler $1 - 3x^2$ ve $2y$'dir. $k$'nin karakteristiği $2$'den farklı olsun ve ikisinin de $(a, b)$'de sıfır olduğunu varsayın. O zaman $b = 0$, dolayısıyla $a \in \{0, 1, -1\}$'dir. Ama $1 - 3a^2$ orada $1$ ya da $-2$'dir ve $0$ değildir. Demek ki $y^2 = x^3 - x$ eğrisinin, koordinatları $k$'de olan her noktasında bir teğet doğrusu vardır.

Karakteristik $2$'de türevler $1 + x^2 = (1 + x)^2$ ve $0$'dır. $(1, 0)$'da sıfır olurlar ve bu nokta eğrinin üzerindedir. Orada her $(u, v)$ vektörü bir teğet vektördür.
:::

Koordinatlar tam sayıdır, dolayısıyla eğri $\mathbb{Z}$ üzerinde yaşar ve her asal üzerinde bir eğrimiz vardır. $2$ asalı ötekilerden farklıdır. Amacımız, bunun tek bir $X \to \operatorname{Spec}\mathbb{Z}$ morfizması hakkında bir ifade olduğu bir dildir. Bunun için, bir nokta seçmeden önce bir fonksiyonun türevlerine ihtiyacımız vardır.

::: check chk:smo-opening
1. $\mathbb{Z}/6$ üzerinde $f = x^4 + x$ için $f(1 + \varepsilon)$'u hesaplayın. $f'(1)$ nedir?
2. $k$'nin karakteristiği $p$ olsun. Hangi $u$'lar için $(a + u\varepsilon)^p = a^p$'dir?
3. $xy = 0$'ın $(0, 0)$'daki ve $(1, 0)$'daki teğet vektörlerini bulun.
4. $x^5 - x$ ve $0$ polinomlarının $\mathbb{F}_5$ üzerindeki değerleri aynıdır. Türevleri de aynı mıdır?
:::
