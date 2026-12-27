---
title: Hesaplama
source: content/D7-extremal-combinatorics/03-bipartite-turan/09-zara-computing.md
source_hash: "542b2433"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:zara-reiman içindeki küçük $z(n, n; 2, 2)$ değerlerini bir bilgisayar araması bulabilir. 8 satırı ve 8 sütunu olan, 0 ve 1'lerden oluşan $2^{64}$ matris vardır. Bu yüzden bir aramanın iki fikre ihtiyacı vardır: simetriyi kullanmak ve erken durmak.

## Arama

*Simetri.* Satırların ya da sütunların yeni bir sırası hiçbir şeyi değiştirmez. Bu yüzden satırlardaki 1 sayılarının yukarıdan aşağıya doğru artmadığını varsayabiliriz. Şimdiye kadarki bütün satırlarda eşit olan sütunlar bir sınıf oluşturur ve bir sınıfın içindeki sütunların yerlerini değiştirebiliriz. Bu yüzden bir sonraki satırın 1'lerinin her sınıfın başında olduğunu varsayabiliriz. Bu satır da her sınıfı en çok iki daha küçük sınıfa böler.

*Bir sınır.* Hâlâ $r$ satırın eksik olduğunu varsayalım. İçinde $c$ tane 1 olan bir satır $\binom{c}{2}$ sütun ikilisi kullanır ve hiçbir ikili iki kez kullanılamaz. Şimdiye kadar hiçbir satırın kullanmadığı ikililerin sayısı $P$, son satırdaki 1'lerin sayısı $c$ olsun. Eksik satırların her birinde en çok $c$ tane 1 vardır ve bu satırların $\binom{c_i}{2}$ sayılarının toplamı en çok $P$'dir. Olabilecek en büyük $\sum c_i$ toplamını hesaplarız. Bu, şimdiye kadarki en iyi matrisi geçmeye yetmiyorsa dururuz.

Bu en büyük toplamı bulmak için boş satırlarla başlayın ve 1'ler ekleyin. Bir satırda $c - 1$ tane 1'den $c$ tane 1'e geçme adımı $c - 1$ yeni ikiliye mal olur. Maliyetler $c$ ile birlikte büyür, bu yüzden en iyisi bütün satırları aynı yüksekliğe kadar, düzey düzey doldurmaktır. Aşağıdaki satırlar bunu yapar. Burada `top` $c$'dir, `pairs` ise $P$'dir.

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=rest
sum := 0
for c := 1; c <= top; c++ {
    // a row with c-1 ones gets one more and uses c-1 new pairs of columns
    k := r
    if c > 1 && pairs/(c-1) < k {
        k = pairs / (c - 1)
    }
    sum += k
    pairs -= k * (c - 1)
    if k < r {
        break
    }
}
return sum
```

::: algorithm alg:zara-search (Dikdörtgen içermeyen en iyi matris)
Girdi: $m, n \ge 1$ sayıları. Durum; bir satır listesi, eşit sütunların sınıfları, serbest ikililerin sayısı $P$ ve 1'lerin sayısıdır. En iyi matris başlangıçta boştur.

1. Listede $m$ satır varsa onu en iyi matris olarak kaydedin ve geri dönün.
2. Daha önceki her satırla, 1'lerin bulunduğu en çok bir sütunu paylaşan satırların üzerinden geçin. Yalnızca 1'leri sınıfların başında olan ve en çok son satırdaki kadar 1 içeren satırları alın. Bunların her biri için 3 ve 4 numaralı adımları yapın, sonra geri dönün.
3. Bu satırdan sonra hâlâ eksik olan satırlar için sınırı hesaplayın.
4. Şimdiye kadarki 1'ler, bu satırın 1'leri ve sınır birlikte en iyi matrisi geçiyorsa satırı ekleyin, sınıfları bölün, 1 numaralı adıma gidin ve ardından satırı çıkarın.
5. En iyi matrisi döndürün.
:::

Algoritma doğrudur: sıra üzerine yapılan iki varsayım, simetri farkıyla hiçbir matrisi kaybettirmez ve duran bir dalda daha iyi bir matris yoktur. Algoritma sona erer, çünkü sonlu sayıda satır vardır. Ana adımın Go dilindeki hâli şudur.

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=search
s.Nodes++
r := s.M - len(s.rows)
if r == 0 {
    s.Ones, s.Best = ones, append([]uint32(nil), s.rows...)
    return
}
s.eachRow(cut, func(row uint32, next []int) {
    c := bits.OnesCount32(row)
    p := pairs - c*(c-1)/2
    if c <= top && p >= 0 && ones+c+rest(r-1, p, c) > s.Ones {
        s.rows = append(s.rows, row)
        s.place(ones+c, c, p, next)
        s.rows = s.rows[:len(s.rows)-1]
    }
})
```

::: example ex:zara-search-run (Aramanın bulduğu)
Tablo sonuçları gösteriyor. Bir düğüm, `place` fonksiyonunun bir çağrısıdır.

| $n$ | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $z(n, n; 2, 2)$ | 6 | 9 | 12 | 16 | 21 | 24 | 29 | 34 |
| @thm:zara-reiman ile verilen sınır | 6 | 9 | 12 | 16 | 21 | 25 | 30 | 35 |
| düğümler | 7 | 10 | 14 | 27 | 43 | 322 | 486 | 12 297 |

$n = 7$ için arama bir Fano düzlemi bulur ve sınır, daha iyi bir şey olmadığını hemen gösterir. $n = 8, 9, 10$ için sınır gerçek değerden bir fazladır, bu yüzden arama 25, 30 ve 35 tane 1 içeren bir matrisi de çürütmek zorundadır. $n = 8$ için düğümlerin çoğu buna gider, çünkü en iyi matris 59 numaralı düğümdür. $n = 9$ ve $n = 10$ için düğümlerin çoğu en iyi matristen önce gelir. En iyi matris bu durumlarda 467 ve 12 292 numaralı düğümdür.
:::

Daha büyük $n$ değerleri daha iyi sınırlar ve simetrinin daha iyi kullanılmasını gerektirir. @fig:zara-reiman içindeki $n = 21$'e kadar olan değerler, tasarımlar teorisini de kullanan birkaç yazarın çalışmasıdır [@oeisa072567].

## Norm çizgesi ile noktalar ve doğrular

Norm çizgesi için arama gerekmez. Bir $(x + y \sqrt d, a)$ köşesi $(xp + y)(p - 1) + a - 1$ numarasını alır ve program her köşe ikilisini test eder.

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=norm
for u := 0; u < g.N; u++ {
    A, a := u/(p-1), u%(p-1)+1
    for v := u + 1; v < g.N; v++ {
        B, b := v/(p-1), v%(p-1)+1
        x, y := A/p+B/p, A%p+B%p
        if Norm(x, y, d, p) == a*b%p {
            g.Join(u, v)
        }
    }
}
```

@thm:zara-norm-graph sonucunu test etmek için her köşenin komşuluğunu bir bit satırı olarak saklarız. O zaman üç köşenin ortak komşularının sayısı bir bit sayımıdır.

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=triples
both := make([]uint64, len(g.Adj[0]))
for u := 0; u < g.N; u++ {
    for v := u + 1; v < g.N; v++ {
        for i := range both {
            both[i] = g.Adj[u][i] & g.Adj[v][i]
        }
        for w := v + 1; w < g.N; w++ {
            c := 0
            for i, x := range both {
                c += bits.OnesCount64(x & g.Adj[w][i])
            }
            count[c]++
        }
    }
}
```

::: example ex:zara-triples (Üçlülerin ortak komşuları)
$p = 3$ için $\binom{18}{3} = 816$ üçlü vardır. Bunların 232'sinin hiç ortak komşusu yoktur, 328'inin bir, 256'sının iki ortak komşusu vardır. Bu sayıları, bir köşe ile onun üç komşusundan oluşan ikilileri sayarak kontrol edebiliriz. @ex:zara-norm-three gereğince bunların sayısı $8 \binom{7}{3} + 10 \binom{8}{3} = 280 + 560 = 840$'tır ve ayrıca $328 + 2 \cdot 256 = 840$ olur. $p = 7$ için 4 192 244 üçlü vardır. Bunların 1 337 252'sinin hiç ortak komşusu yoktur, 676 848'inin bir, 2 178 144'ünün iki ortak komşusu vardır. Hiçbir üçlünün üç ortak komşusu yoktur.
:::

$W_k(p)$ çizgesi, her doğru boyunca bir yürüyüşle kurulur. `step` fonksiyonu bir noktaya $\gamma(z)$ yönünü ekler.

```go file=examples/D7/zarankiewicz/zarankiewicz.go region=lines
next := q
for z := 0; z < p; z++ {
    seen := make([]bool, q)
    for start := 0; start < q; start++ {
        if seen[start] {
            continue
        }
        for x := start; !seen[x]; x = step(x, z, k, p) {
            seen[x] = true
            g.Join(x, next)
        }
        next++
    }
}
```

Paketin testleri bu çizgelerde döngüler arar. @thm:zara-wenger ile yasaklanan yerlerde hiçbir $C_4$, $C_6$ ya da $C_{10}$ bulmazlar, her durumda ise bir $C_8$ bulurlar. Ayrıca @lem:zara-ab-paths ifadesini, en çok 9 köşeli, bir kirişi olan bütün döngülerin bütün boyamaları için kontrol ederler.

::: check chk:zara-computing
1. $n = 3$ için arama 111 satırını yerleştirdi. Sütunların sınıfları nelerdir ve bundan sonra hangi satırlar gelebilir?
2. $r = 2$ eksik satır, $c = 3$ ve $P = 4$ için sınırı hesaplayın.
3. Program $p = 5$ için kaç üçlüyü test eder?
:::
