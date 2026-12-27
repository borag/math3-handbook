---
title: Hesaplama
source: content/N20-geometric-measure-theory/08-currents/09-curr-computing.md
source_hash: "33a1037b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karelerden oluşan bir ızgara üzerinde bir eğrinin düz normu sonlu bir problemdir. Karelerin kenarı $h = \frac1N$ olsun. Bir $T$ zinciri her $e$ ayrıtına bir $T_e$ tam sayısı, bir $B$ zinciri de her $s$ karesine bir $B_s$ sayısı verir. $B$'nin bedeli şudur:
$$ h \sum_e |T_e - (\partial B)_e| + h^2 \sum_s |B_s| , \qquad (\partial B)_e = B_{\text{sol taraf: } e} - B_{\text{sağ taraf: } e} . $$ {#eq:curr-grid-price}
Izgaranın dışında $B = 0$ olur. Bütün $B$'ler üzerinden minimum, $T$'nin düz normu için bir üst sınırdır. Bu minimum $\mathbf{F}(T)$'den büyük olabilir, çünkü ızgara üzerindeki eğriler başka açılarla dönemez.

$B_s$ tam sayıları yeterlidir. $B$ gerçek değerli ve $t \in [0, 1)$ olsun; $B^t_s$ de en çok $B_s + t$ olan en büyük tam sayı olsun. $B^t_s$'nin $t$ üzerinden ortalaması $B_s$'dir. $B^t_s - B^t_{s'}$ farkının iki değeri, her tam sayının bir tarafında ya da üzerinde bulunur. Bu yüzden $|T_e - (\partial B^t)_e|$ ifadesinin $t$ üzerinden ortalaması $|T_e - (\partial B)_e|$ olur ve aynısı $|B^t_s|$ için de doğrudur. O hâlde en az bir $B^t$'nin bedeli $B$'nin bedelinden büyük değildir.

Bir alt sınır, bir ızgara formundan gelir. $w_e$ sayıları $|w_e| \le N$ koşulunu sağlasın ve her karenin çevresindeki işaretli toplamları mutlak değerce en çok $1$ olsun. O zaman $\sum_e T_e w_e$, her $B$'nin bedelinin en çok $N^2$ katıdır. Bu, @eq:curr-flat-bound sınırının ızgara üzerindeki hâlidir. $w_e$'yi, $e$ üzerinden sol kareden sağ kareye geçen bir akış olarak okuruz.

::: algorithm alg:curr-flat-norm (Izgara üzerinde düz norm)
Girdi: kenarı $\frac1N$ olan karelerden oluşan bir ızgaranın ayrıtları üzerinde $T_e$ tam sayıları. Çıktı: en küçük bedelli bir $B$ zinciri ve bunu ispatlayan bir $w$ formu.

1. Bir ağ kurun. Düğümler şunlardır: kareler ve dışarısı için bir düğüm. Her $e$ ayrıtı, sol karesinden sağ karesine giden, akışı $-N$ ile $N$ arasında olan ve birim başına kazancı $T_e$ olan bir yaydır. Dışarıdan her kareye, akışı $-1$ ile $1$ arasında ve kazancı $0$ olan bir yay gider. $0$ akışıyla başlayın.
2. Daha fazla akış için yeri olan yaylardan oluşan ve toplam kazancı pozitif olan bir döngü arayın. Varsa, çevresinden sığdığı kadar akış gönderin ve bu adımı tekrarlayın.
3. Yoksa, düğümlerde öyle $p$ sayıları vardır ki $u$'dan $v$'ye giden ve yeri olan her yay için $p(v) \ge p(u) + \text{kazanç}$ olur. $B_s = p(\text{dış}) - p(s)$ değerlerini ve $w$ akışını döndürün.
:::

Kazanç her turda en az $1$ artar ve sınırlıdır, bu yüzden algoritma durur. Sonda $c = T_e - (\partial B)_e = T_e + p(\text{sol}) - p(\text{sağ})$ olsun. $c > 0$ ise yayın yeri yoktur, dolayısıyla $w_e = N$ olur. $c < 0$ ise $w_e = -N$ olur. Aynı şekilde, $B_s \ne 0$ ise $s$'ye giren akış $B_s$'nin işaretidir. Bu yüzden $w$'nin kazancı, $B$'nin bedelinin $N^2$ katıdır. Alt sınır gereğince her ikisi de optimaldir. Adım 2, Bellman ve Ford'un yöntemini kullanır:

```go file=examples/N20/currents/currents.go region=flat
// Improve looks for a cycle of arcs with room and with positive gain, and
// sends as much flow around it as fits. If there is no such cycle, it returns
// false and potentials p with p[v] >= p[u] + gain for each arc with room.
func Improve(a []Arc, nodes int) (p []int, found bool) {
    p = make([]int, nodes)
    last := make([]int, nodes) // the arc into the node, or its reverse
    for round := 0; ; round++ {
        changed := -1
        for k := range a {
            for _, d := range []int{1, -1} {
                u, v := a[k].From, a[k].To
                if d < 0 {
                    u, v = v, u
                }
                if d*a[k].Flow < a[k].Cap && p[u]+d*a[k].Gain > p[v] {
                    p[v], last[v], changed = p[u]+d*a[k].Gain, d*(k+1), v
                }
            }
        }
        if changed < 0 {
            return p, false
        }
        if round == nodes {
            push(a, last, changed)
            return nil, true
        }
    }
}
```

$N = 8$ ve @ex:curr-parallel içindeki, aralarındaki uzaklık $d$ olan iki birim doğru parçası için program şu değerleri bulur.

| $d$ | $\frac18$ | $\frac14$ | $\frac38$ | $\frac12$ | $\frac58$ | $\frac34$ | $\frac78$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ızgara üzerinde minimum | $\frac38$ | $\frac34$ | $\frac98$ | $\frac32$ | $\frac{15}8$ | $2$ | $2$ |

Bunlar $\min(3d, 2)$ sayılarıdır. Izgara, çember yaylarını bulmaz. @exr:curr-grid-loops alıştırmasında böyle bir değeri elle ispatlarsınız.

::: check chk:curr-computing
1. Bir ızgarada $N = 1$ olsun. Bir karenin sınırı için en küçük bedeli hesaplayın ve bunu ispatlayan $w$ formunu verin.
2. Izgara üzerindeki minimum neden $\mathbf{F}(T)$'den küçük değildir?
3. Adım 3'te, dışarıdan gelen akışı $0$ olan bir $s$ karesi için neden $B_s = 0$ olur?
:::
