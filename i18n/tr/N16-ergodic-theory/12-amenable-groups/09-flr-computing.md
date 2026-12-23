---
title: Hesaplama
source: content/N16-ergodic-theory/12-amenable-groups/09-flr-computing.md
source_hash: "d02397cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yuvarların sınırları

$S$, elemanlarının her birinin tersini de içeren sonlu bir üreteç listesi olsun. $B_n$ yuvarı, $S$'nin en çok $n$ elemanının bütün çarpımlarının kümesidir. $x$'in uzunluğu $n$ ise, yani $x \in B_n \setminus B_{n-1}$ ise, $sx$'in uzunluğu en çok $n + 1$'dir. Demek ki $s$ ile çarpma, $B_n$'den yalnızca uzunluğu $n$ olan elemanları çıkarır.

::: algorithm alg:flr-ball-growth (Yuvarların büyüklükleri ve sınırları)
*Girdi:* $\Gamma$'nın çarpımı, $S$ listesi ve bir $R$ yarıçapı. *Çıktı:* $n \le R$ için $\lvert B_n \rvert$ sayısı ve her $s \in S$ için $\lvert sB_n \setminus B_n \rvert$.

1. Birim elemana $0$ uzunluğunu verin. $n = 0, \dots, R$ için Adım 2 ve 3'ü yapın.
2. Uzunluğu olan bütün elemanların sayısı $\lvert B_n \rvert$'dir.
3. Uzunluğu $n$ olan her $x$ ve her $s \in S$ için $y = sx$'i hesaplayın. $y$'nin henüz uzunluğu yoksa ona $n + 1$ uzunluğunu verin. $y$'nin uzunluğu şimdi $n + 1$ ise $s$ için tutulan sayıyı $1$ artırın.
:::

```go file=examples/N16/groups/groups.go region=growth
// BallGrowth returns the number size[n] of the elements of the ball of
// radius n, for n from 0 to max, and the number out[n][i] of the x in this
// ball for which gens[i] times x is outside. The list gens must contain the
// inverse of each of its elements.
func BallGrowth[G comparable](one G, mul func(a, b G) G, gens []G, max int) (size []int, out [][]int) {
    length := map[G]int{one: 0}
    sphere := []G{one}
    for n := 0; n <= max; n++ {
        size = append(size, len(length))
        count := make([]int, len(gens))
        var next []G
        for _, x := range sphere {
            for i, g := range gens {
                y := mul(g, x)
                d, seen := length[y]
                if !seen {
                    length[y] = n + 1
                    next = append(next, y)
                }
                if !seen || d == n+1 {
                    count[i]++
                }
            }
        }
        out = append(out, count)
        sphere = next
    }
    return size, out
}
```

$sB_n$ ve $B_n$ aynı büyüklükte olduğundan değişen oran $2\lvert sB_n \setminus B_n \rvert / \lvert B_n \rvert$'dir. @fig:flr-shares bunu dört grup için gösterir. $\mathbb{Z}^2$'de iki birim vektör ve tersleri için yuvarın $2n^2 + 2n + 1$ noktası vardır. Lambacı grubu için $t$, $t^{-1}$ ve $a$'yı alın. Üçü de aynı sayıyı verir:

| Yarıçap $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Noktalar | $1$ | $4$ | $10$ | $22$ | $44$ | $84$ | $155$ |
| Oran | $2$ | $1$ | $\frac45$ | $\frac8{11}$ | $\frac7{11}$ | $\frac{13}{21}$ | $\frac{18}{31}$ |

::: figure fig:flr-shares {fig=n16-flr-shares width=0.8}
Dört grup için, tek bir adımın yuvarda değiştirdiği oran, yarıçapa göre. $\mathbb{Z}$ ve $\mathbb{Z}^2$ için $0$'a yakınsar. Serbest grup için $1$'e yakınsar. Lambacı grubu amenabl olduğu hâlde yuvarları bir Følner dizisi değildir.
:::

Lambacı grubu ve $12$ yarıçapı için oran $0.5073$'tür. Hiçbir sonlu tablo bize sonsuz bir grubun amenabl olduğunu söyleyemez. Burada bunu @eq:flr-lamp-folner içindeki kümeler gösterir.

## Ledrappier sisteminin bir noktası

::: algorithm alg:flr-ledrappier (Bir noktanın bir karesi)
*Girdi:* en alt satır için $n$ bit ve sağ sütunun geri kalanı için $n - 1$ bit. *Çıktı:* bu bitleri taşıyan ve her küçük üçgenin toplamının çift sayı olduğu biricik $n \times n$ kare.

1. $j = 1, \dots, n - 1$ için $j$ satırını hesaplayın: $i < n - 1$ için $2$ modülünde $x_{i,j} = x_{i,j-1} + x_{i+1,j-1}$ koyun ve $x_{n-1,j}$'yi girdiden alın.
:::

```go file=examples/N16/groups/groups.go region=ledrappier
// Ledrappier returns the only square x[j][i] with 0 <= i, j < n of a point
// of Ledrappier's system that has the row bottom for j = 0 and the entries
// right[j-1] at the end of the rows j = 1, ..., n-1.
func Ledrappier(bottom, right []int) [][]int {
    n := len(bottom)
    x := [][]int{bottom}
    for j := 1; j < n; j++ {
        row := make([]int, n)
        for i := 0; i < n-1; i++ {
            row[i] = x[j-1][i] ^ x[j-1][i+1]
        }
        row[n-1] = right[j-1]
        x = append(x, row)
    }
    return x
}
```

Girdi bitleri bağımsız ve hilesizse karenin dağılımı $\mu$'nün verdiği dağılımdır. Çünkü $x$'in $(i, 0)$ ve $(n - 1, j)$ yerlerindeki bitleri bağımsız ve hilesizdir (@exr:flr-ledrappier-patterns). @fig:flr-ledrappier içindeki resmi böyle yaptık. Bir test, kenarı $65$ olan bir karede kenarları $1, 2, 4, \dots, 64$ olan üçgenleri kontrol eder.

::: check chk:flr-computing
1. Birinci algoritmanın adımlarını lambacı grubu ve $n \le 1$ için elle yapın ve tablodaki $1$, $4$ ve $10$ sayılarını kontrol edin.
2. Birinci algoritma neden listede her üretecin tersine ihtiyaç duyar?
:::
