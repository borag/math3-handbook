---
title: Yuvarları hesaplamak
source: content/G17-geometric-group-theory/01-cayley-graphs/09-wmet-computing.md
source_hash: "360529ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar, iki kelimenin ne zaman aynı elemanı adlandırdığına karar verebiliyorsa bir yuvarı listeleyebilir. Bu yüzden her elemanı bir normal biçimde saklarız. @sec:wmet-gallery kısmındaki gruplar için bu, tam sayılardan oluşan kısa bir listedir.

::: algorithm alg:wmet-ball (n yarıçaplı yuvar)
Girdi: sonlu bir $S$ üreteç kümesi, elemanlar için bir normal biçim, $g s^{\pm 1}$ çarpımları için bir program ve $n$. Çıktı: $B(n)$'nin her elemanının uzunluğu.

1. $1$'e $0$ uzunluğunu verin. $S_0$ listesi yalnızca $1$'i içersin.
2. $k = 1, \dots, n$ için boş bir $S_k$ listesi başlatın. $S_{k-1}$ içindeki her $g$ ve her $s \in S$ için $h = gs$ ve $h = gs^{-1}$ çarpımlarını hesaplayın. $h$'nin henüz bir uzunluğu yoksa ona $k$ uzunluğunu verin ve onu $S_k$ listesine koyun.
:::

Bu, Cayley çizgesinde bir genişlik öncelikli aramadır. Uzunluğu $k$ olan her eleman, uzunluğu $k - 1$ olan bir $g$ için $gs^{\pm 1}$ biçimindedir. Bu yüzden tümevarımla $S_k$, $k$ yarıçaplı küredir. Çarpımların sayısı en çok $2|S| \, b(n - 1)$ olur.

```go file=examples/G17/cayley/cayley.go region=ball
// Ball returns the length of each element of length at most n. The elements
// are normal forms, so equal elements are equal values. The list gens holds
// the generators and their inverses.
func Ball[E comparable](one E, gens []E, mul func(g, s E) E, n int) map[E]int {
    length := map[E]int{one: 0}
    sphere := []E{one}
    for k := 1; k <= n; k++ {
        var next []E
        for _, g := range sphere {
            for _, s := range gens {
                h := mul(g, s)
                if _, seen := length[h]; !seen {
                    length[h] = k
                    next = append(next, h)
                }
            }
        }
        sphere = next
    }
    return length
}
```

Heisenberg grubu için normal biçim $(p, q, r)$'dir. $BS(1, 2)$ için normal biçim $(k, d)$'dir ve program, $j$ olabildiğince küçük olmak üzere $d = m/2^j$ yazar. Lambacı grubu için normal biçim, bir makine sözcüğünün bitlerinde saklanan $A$ kümesi ile $p$ yeridir. Tablo, @sec:wmet-gallery kısmındaki üreteçler için $b(n)$'yi gösterir.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 1 | 5 | 13 | 25 | 41 | 61 | 85 |
| $F_2$ | 1 | 5 | 17 | 53 | 161 | 485 | 1457 |
| $H(\mathbb{Z})$ | 1 | 5 | 17 | 53 | 135 | 299 | 593 |
| $L_2$ | 1 | 4 | 10 | 22 | 44 | 84 | 155 |
| $BS(1, 2)$ | 1 | 5 | 17 | 43 | 93 | 191 | 375 |

$n = 3$ dâhil olmak üzere bu değere kadar $H(\mathbb{Z})$ ve $F_2$ yuvarlarının büyüklükleri aynıdır. Bu yüzden harf sayısı $1$ ile $6$ arasında olan hiçbir indirgenmiş kelime $H(\mathbb{Z})$ içinde $1$ değildir. $8$ harfli $yxyx^{-1}y^{-1}xy^{-1}x^{-1}$ kelimesi, $[y, [x, y]]$ komütatörünün indirgenmiş biçimidir, bu yüzden $1$'dir. $n = 4$ için yuvarlar farklıdır.

$L_2$'nin $20$ yanan lambalı bir elemanı, bir arama için fazla uzaktadır, ama @prop:wmet-lamplighter-length onun uzunluğunu hemen verir. `examples/G17/cayley/lamp.go` dosyasında bu formül vardır ve dosyanın testi, uzunluğu en çok $11$ olan bütün elemanlar için formülü aramayla karşılaştırır.

::: algorithm alg:wmet-lamplighter (Lambacı grubunda uzunluk)
Girdi: yanan lambaların sonlu bir $A$ kümesi ve adamın $p$ yeri. Çıktı: $|(A, p)|$.

1. $l = \min(A \cup \{ 0, p \})$ ve $r = \max(A \cup \{ 0, p \})$ değerlerini hesaplayın.
2. $|A| + (r - l) + \min(r - l - p, \ r - l + p)$ değerini döndürün.
:::

::: check chk:wmet-computing
1. @alg:wmet-ball, $F_2$ ve $n = 3$ için kaç çarpım hesaplar?
2. Normal biçimlerin yerine kelimeleri saklamak neden yeterli değildir?
3. @alg:wmet-lamplighter ile verilen algoritmayı $A = \{ -1, 0, 5 \}$ ve $p = -2$ için kullanın.
:::
