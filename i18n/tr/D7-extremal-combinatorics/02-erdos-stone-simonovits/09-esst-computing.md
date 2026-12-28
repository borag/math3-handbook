---
title: Küçük durumları hesaplamak
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/09-esst-computing.md
source_hash: "b2b3f72c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:esst-density-exists gereğince bir $\operatorname{ex}(m, \mathcal{H})$ değeri, daha büyük bütün $n$ değerleri için bir sınır verir. Ayrıt sayısı bir tam sayıdır, bu yüzden $n - 1$'den $n$'ye geçen her adımdan sonra aşağı yuvarlayabiliriz. Bu, sınırı iyileştirir.

::: algorithm alg:esst-average (Ortalama alarak üst sınırlar)
girdi: en az bir ayrıtı olan $k$-düzgün bir $\mathcal{H}$ hiperçizgesi ve $k \le m \le N$ koşulunu sağlayan tam sayılar.

1. bir aramayla $U_m = \operatorname{ex}(m, \mathcal{H})$ değerini hesaplayın
2. $n = m + 1, \dots, N$ için: $U_n = \left\lfloor \dfrac{n \, U_{n-1}}{n - k} \right\rfloor$ olsun
3. $U_m, \dots, U_N$ değerlerini ve $U_N / \binom{N}{k}$ sayısını döndürün
:::

O hâlde @eq:esst-average ile tümevarım yapılırsa $\operatorname{ex}(n, \mathcal{H}) \le U_n$ eşitsizliği $m \le n \le N$ için geçerlidir. Son sayı, $\pi(\mathcal{H})$ için bir üst sınırdır.

```go file=examples/D7/density/density.go region=average
bound := []int{ex}
for n := m + 1; n <= last; n++ {
    ex = n * ex / (n - k)
    bound = append(bound, ex)
}
```

::: example ex:esst-chain (İki zincir)
$K_4$ için $\operatorname{ex}(4, K_4) = 5$ ile başlayın. Zincir şudur:
$$ 5, \quad \left\lfloor \tfrac{5 \cdot 5}{3} \right\rfloor = 8, \quad \left\lfloor \tfrac{6 \cdot 8}{4} \right\rfloor = 12, \quad \left\lfloor \tfrac{7 \cdot 12}{5} \right\rfloor = 16, \quad \left\lfloor \tfrac{8 \cdot 16}{6} \right\rfloor = 21, \quad \left\lfloor \tfrac{9 \cdot 21}{7} \right\rfloor = 27 . $$
Bunlar $t_3(4), \dots, t_3(9)$ sayılarıdır, yani burada yuvarlama hiçbir şey kaybettirmez.

$K_4^{(3)}$ için, $n = 4$ durumunda 3 ile başlayın. Zincir $3, 7, 14, 24, 38, 57$ olur; burada $n = 4, \dots, 9$. $n = 5$ ve $n = 6$ için zincir Turán'ın inşasına ulaşır, dolayısıyla $\operatorname{ex}(6, K_4^{(3)}) = 14$. $n = 7$ için inşanın yalnızca 23 ayrıtı vardır. Bir arama, gerçek değerin 23 olduğunu gösterir. $\operatorname{ex}(7, K_4^{(3)}) = 23$ değerinden yeniden başlarsak zincir $23, 36, 54, 77$ olur; burada $n = 7, \dots, 10$. Bu zincir $n = 8$ ve $n = 9$ için inşaya ulaşır. $n = 10$ için inşanın 75 ayrıtı vardır.
:::

23 ile başlayan zincir, Turán yoğunluğu için de bir sınır verir. $N = 1000$ için program $U_N/\binom{N}{3} < 0.6260$ sonucunu döndürür. Böylece 35 üçlüsü olan 7 köşe üzerinde bir arama ve doğal sayılarla aritmetik, $\pi(K_4^{(3)}) < 0.6260$ olduğunu ispatlar. Bu, de Caen'in $\frac{2}{3}$ sınırından küçüktür. 3 ile başlayan zincir, 10 000'e kadar bütün $n$ değerleri için $\frac{2}{3}$'nin üzerinde kalır.

## Arama

$\operatorname{ex}(m, \mathcal{H})$ değerini bulmak için orada *olmayan* ayrıtlara bakarız. $m$ köşeli tam hiperçizgede $\mathcal{H}$ hiperçizgesinin bütün kopyalarını listeleyin. Bir hiperçizge, ancak ve ancak eksik ayrıtları her kopyayı kesiyorsa $\mathcal{H}$ içermez. Dolayısıyla $\operatorname{ex}(m, \mathcal{H}) = \binom{m}{k} - \tau$ olur; burada $\tau$, her kopyayı kesen $k$ elemanlı kümelerin en küçük sayısıdır. $K_4^{(3)}$ ve $m = 7$ için her birinde 4 üçlü bulunan 35 kopya vardır ve $\tau = 12$.

Arama, kesilmeyen bir kopya alır ve onun ayrıtlarının her birini çıkarmayı dener. Bir ayrıtı denedikten sonra bu ayrıtı döngünün geri kalanı boyunca tutar, bu yüzden hiçbir eksik ayrıt kümesine iki kez bakmaz. Bir alt sınır aramayı budar: kesilmeyen $j$ kopyanın herhangi ikisinin hâlâ çıkarılabilecek ortak bir ayrıtı yoksa, en az $j$ ayrıtın daha çıkması gerekir.

```go file=examples/D7/density/density.go region=search
var search func(gone, kept uint64)
search = func(gone, kept uint64) {
    var copyLeft, taken uint64 // a copy that is not met; the union of disjoint ones
    disjoint, least := 0, 65
    for _, c := range copies {
        if c&gone != 0 {
            continue
        }
        free := c &^ kept
        if n := bits.OnesCount64(free); n < least {
            copyLeft, least = free, n
        }
        if free&taken == 0 {
            taken |= free
            disjoint++
        }
    }
    if missing := bits.OnesCount64(gone); disjoint == 0 {
        best = min(best, missing)
        return
    } else if least == 0 || missing+disjoint >= best {
        return
    }
    for s := copyLeft; s != 0; s &= s - 1 {
        e := s & -s
        search(gone|e, kept)
        kept |= e
    }
}
search(0, 0)
```

Program, Turán'ın inşasını aynı gösterimle listeler; bu gösterimde bir ayrıt, bir bit kümesidir.

```go file=examples/D7/density/density.go region=turan
class := func(v int) int { return v % 3 }
h := Hypergraph{N: n, K: 3}
for x := 0; x < n; x++ {
    for y := x + 1; y < n; y++ {
        for z := y + 1; z < n; z++ {
            var size [3]int
            size[class(x)]++
            size[class(y)]++
            size[class(z)]++
            edge := size[0] == 1 && size[1] == 1
            for i := 0; i < 3; i++ {
                edge = edge || size[i] == 2 && size[(i+1)%3] == 1
            }
            if edge {
                h.Edges = append(h.Edges, 1<<x|1<<y|1<<z)
            }
        }
    }
}
```

Tablo, programın bulduğu değerleri bir araya getirir. Testler bu değerleri metinle karşılaştırır ve Turán'ın inşasında hiçbir $K_4^{(3)}$ bulunmadığını $n \le 12$ için kontrol eder.

| Hiperçizge | $n$ | $\operatorname{ex}(n, \mathcal{H})$ değerleri |
| --- | --- | --- |
| $K_3$ | 3 ile 8 arası | 2, 4, 6, 9, 12, 16 |
| $K_4$ | 4 ile 7 arası | 5, 8, 12, 16 |
| $C_4$ | 4 ile 7 arası | 4, 6, 7, 9 |
| $K_{2,2,2}$ | 6, 7 | 13, 17 |
| $K_4^{(3)}$ | 4 ile 7 arası | 3, 7, 14, 23 |

::: pitfall pit:esst-rounding (Her adımda aşağı yuvarlayın)
Yuvarlama sonda değil, her adımda yapılmalıdır. $K_4^{(3)}$ için $n = 4$'ten $n = 7$'ye yuvarlamadan geçmek $\frac{3}{4} \cdot 35 = 26.25$, yani 26 verir. Her adımda yuvarlayınca 24 elde ederiz.
:::

::: check chk:esst-computing
1. $K_3$ için zinciri $\operatorname{ex}(3, K_3) = 2$ değerinden başlayarak $n = 7$'ye kadar hesaplayın. Onu $\lfloor n^2/4 \rfloor$ ile karşılaştırın.
2. Her kopyayı kesen bir eksik ayrıt kümesi neden $\mathcal{H}$ içermeyen bir hiperçizge verir?
3. 6 köşeli $K_{2,2,2}$ için $K_6$ içinde kaç kopya vardır ve $\tau$ kaçtır?
:::
