---
title: Açgözlü algoritma ve Δ + 1 sınırı
source: content/D1-discrete-mathematics/13-colorings-planar/02-greedy-coloring.md
source_hash: "f991b6e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki alt sınırlar, bütün boyamalar hakkında bir akıl yürütme ister. Bir üst sınır ise tek bir boyama ister. Bir boyama bulmanın en kolay yolu, köşeleri tek tek boyamak ve geriye dönüp bakmamaktır. Bu, **açgözlü boyama** (greedy coloring) yöntemidir: her köşe sırası geldiğinde, boyanmış komşularından hiçbirinde bulunmayan en küçük rengi alır.

## Algoritma

$G$ çizgesinin köşelerinin en büyük derecesini $\Delta(G)$ ile gösteririz. Köşeler önceden belirlediğimiz bir $v_1, v_2, \dots, v_n$ sırasıyla alınır ve renkler pozitif tam sayılardır.

::: algorithm alg:greedy-coloring (Açgözlü boyama)
Girdi: bir $G$ çizgesi ve köşelerinin bir $v_1, \dots, v_n$ sırası.

1. $i = 1, \dots, n$ için:
2. $\quad$ $U$, $v_i$ köşesinin $v_1, \dots, v_{i-1}$ arasındaki komşularının renklerinin kümesi olsun
3. $\quad$ $c(v_i) \gets$ $U$ içinde olmayan en küçük pozitif tam sayı
4. $c$'yi döndürün
:::

Aşağıdaki Go sürümü köşeleri ve renkleri 0'dan numaralandırır, bu yüzden renkleri $1, 2, \dots$ değil, $0, 1, \dots$ olur. Derecesi $d$ olan bir köşenin en çok $d$ tane boyanmış komşusu vardır. Bu yüzden $0, \dots, d$ renklerinden biri boştur ve `used` diliminin $d + 1$ yeri vardır.

```go file=examples/D1/coloring/coloring.go region=greedy
c := make([]int, g.N())
for v := range c {
    c[v] = -1 // not colored yet
}
for _, v := range order {
    used := make([]bool, g.Degree(v)+1) // colors 0..deg(v) suffice
    for _, u := range g.Neighbors(v) {
        if c[u] >= 0 && c[u] < len(used) {
            used[c[u]] = true
        }
    }
    k := 0
    for used[k] { // the least free color
        k++
    }
    c[v] = k
}
return c
```

Her köşe komşularına bir kez bakar, bu yüzden iş, $m$ ayrıt sayısı olmak üzere $n + m$'nin sabit bir katıdır. Bölüm 16 bu adım sayımını kesinleştirir.

::: theorem thm:greedy-bound (Açgözlü sınır)
Köşelerin her sırası için @alg:greedy-coloring, $G$ çizgesinin en çok $\Delta(G) + 1$ renkli bir boyamasını döndürür. Özel olarak $\chi(G) \le \Delta(G) + 1$.
:::

::: proof
Algoritma $v_i$ köşesini boyarken, ona önceki komşularından hiçbirinde bulunmayan bir renk verir. $i < j$ olan bir $v_i v_j$ ayrıtı alın. $v_j$ boyanırken $v_i$ önceki bir komşudur, bu yüzden $c(v_j) \ne c(v_i)$ olur. Demek ki $c$ bir boyamadır. 2. adımdaki $U$ kümesinin en çok $\deg(v_i) \le \Delta(G)$ elemanı vardır. Bu yüzden $1, \dots, \Delta(G) + 1$ sayılarından biri $U$ içinde değildir ve en küçük boş renk en çok $\Delta(G) + 1$ olur.
:::

::: lean thm:greedy-bound
:::

Bu sınıra ulaşılır. $K_n$ tam çizgesinde $\Delta = n - 1$ ve $\chi = n$ olur. Tek uzunlukta döngülerde $\Delta = 2$ olur ve Kısım 3'ün göstereceği gibi $\chi = 3$ olur. Birçok çizge için ise sınır gerçek değerden çok uzaktır: $n - 1$ yapraklı bir yıldızda $\Delta = n - 1$ ve $\chi = 2$ olur.

## Sıra önemlidir

Açgözlü algoritma bir ve aynı çizgede iyi de kötü de sonuç verebilir; @fig:greedy-order içindeki resim bunu gösteriyor.

::: figure fig:greedy-order {fig=d1-greedy-order width=1.0}
Sekiz köşeli taç çizgesi: $i \ne j$ olduğunda $a_i$ köşesi $b_j$ köşesine bağlıdır. Küçük gri sayılar köşelerin sırasını verir. (a) $a_1, b_1, a_2, b_2, \dots$ sırasında her $a_i, b_i$ ikilisi yeni bir renk alır ve açgözlü yöntem 4 renk kullanır. (b) $a_1, \dots, a_4, b_1, \dots, b_4$ sırasında açgözlü yöntem 2 renk kullanır.
:::

::: example ex:col-crown (Taç çizgesi)
$2m$ köşeli taç çizgesinin köşeleri $a_1, \dots, a_m$ ve $b_1, \dots, b_m$ olur ve her $i \ne j$ için bir $a_i b_j$ ayrıtı vardır. Bu çizge iki parçalıdır, bu yüzden kromatik sayısı 2'dir. $a_1, b_1, a_2, b_2, \dots, a_m, b_m$ sırasında açgözlü algoritma $a_i$ ve $b_i$ köşelerine $i$ rengini verir. Bunu görmek için, $i$'den önceki ikililer için doğru olduğunu varsayın. O zaman $a_i$ köşesi $b_1, \dots, b_{i-1}$ üzerinde $1, \dots, i - 1$ renklerini görür ve $i$ rengini alır. $b_i$ köşesi de $a_1, \dots, a_{i-1}$ üzerinde aynı renkleri görür ve o da $i$ rengini alır. Böylece 2 renk yeterken açgözlü yöntem $m$ renk kullanır.
:::

Kötü bir sıra, açgözlü yöntemin gerekenden çok daha fazla renk kullanmasına yol açabilir, ama her zaman iyi bir sıra vardır.

::: proposition prop:col-good-order (İyi bir sıra vardır)
Her $G$ çizgesinin, @alg:greedy-coloring algoritmasının tam $\chi(G)$ renk kullandığı bir köşe sırası vardır.
:::

::: proof
$k = \chi(G)$ olsun ve $k$ renkli bir $c$ boyaması seçin. Köşeleri öyle sıralayın ki $c$ altında 1 renkli bütün köşeler önce, sonra 2 renkli olanlar gelsin ve böyle sürsün. Açgözlü yöntemin her $v$ köşesine en çok $c(v)$ olan bir renk verdiğini ispatlıyoruz. Bunun $v$'den önceki bütün köşeler için doğru olduğunu varsayın ve $c(v) = j$ olsun. $v$'nin sınıfı bağımsız bir küme olduğundan, $v$'den önce boyanan komşularının $c$-renkleri $j$'den küçüktür. Varsayıma göre açgözlü yöntem onlara $\{1, \dots, j - 1\}$ içinden renkler vermiştir. Böylece $v$ için en çok $j - 1$ renk engellenmiştir ve en küçük boş renk en çok $j$ olur. Demek ki açgözlü yöntem en çok $k$ renk kullanır ve $k = \chi(G)$ olduğundan daha azını kullanamaz.
:::

Bu ispat uygulamada yardımcı olmaz, çünkü en iyi bir boyamadan yola çıkar. Her çizgenin kromatik sayısını bulan hızlı bir yöntem bilinmiyor ve Bölüm 16 bu tür zor problemlerin sınıfını adlandırır. Yapabileceğimiz şey, iyi sonuç verme eğiliminde olan sıraları denemektir.

## Welsh-Powell sırası

Derecesi büyük bir köşeyi geç boyamak zordur, çünkü o zaman komşularının çoğu zaten renk almıştır. D. Welsh ve M. Powell 1967'de köşeleri azalan derece sırasıyla boyamayı önerdi [@welsh1967].

```go file=examples/D1/coloring/coloring.go region=welshpowell
order := make([]int, g.N())
for v := range order {
    order[v] = v
}
slices.SortStableFunc(order, func(u, v int) int {
    return g.Degree(v) - g.Degree(u) // larger degree first
})
return order
```

::: proposition prop:col-welsh-powell (Welsh-Powell sınırı)
Köşeler $\deg(v_1) \ge \deg(v_2) \ge \dots \ge \deg(v_n)$ olacak biçimde sıralansın. O zaman bu sırayla açgözlü yöntem en çok
$$ \max_{1 \le i \le n} \min\bigl(\deg(v_i) + 1, \; i\bigr) $$ {#eq:col-welsh-powell}
renk kullanır. Dolayısıyla $\chi(G)$ en çok bu sayıdır.
:::

::: proof
$v_i$ boyanırken 2. adımdaki $U$ kümesinin en çok $\deg(v_i)$ elemanı vardır. Ayrıca $v_i$'den önce yalnızca $i - 1$ köşe geldiği için en çok $i - 1$ elemanı vardır. Böylece $c(v_i) \le \min(\deg(v_i), i - 1) + 1$ olur ve bu, @eq:col-welsh-powell içindeki $i$ terimidir.
:::

Bu sınır $\Delta(G) + 1$'den hiçbir zaman kötü değildir ve derecesi büyük köşe sayısı az olduğunda daha iyidir. $n - 1$ yapraklı bir yıldız $\max(\min(n, 1), \min(2, 2), \dots) = 2$ verir. $W_5$ tekerleği için dereceler $5, 3, 3, 3, 3, 3$, terimler $1, 2, 3, 4, 4, 4$ ve sınır 4'tür; bu da $\chi(W_5)$ değeridir. @exr:col-random-orders alıştırması birçok rastgele sırayı dener.

::: pitfall pit:col-greedy-optimal (Açgözlü yöntem bir üst sınır verir, cevabı değil)
Açgözlü yöntemin kullandığı renk sayısı $\chi(G)$ için bir üst sınırdır, daha fazlası değildir. Açgözlü yöntem bir sırayla 5 renk kullandığında $\chi(G) = 5$ sonucu çıkmaz. $\chi(G) \ge 5$ olduğunu ispatlamak için, 5 elemanlı bir klik gibi ayrı bir akıl yürütme gerekir.
:::

::: check chk:col-greedy
1. $1, 2, 3, 4$ köşeli yolda (ayrıtlar $12, 23, 34$) açgözlü yöntemi $1, 4, 2, 3$ sırasıyla çalıştırın. Kaç renk kullanır? 2 renk kullanan bir sıra verin.
2. Her köşesinin derecesi 3 olan Petersen çizgesi için @thm:greedy-bound ne verir?
3. Bir çizgenin dereceleri $6, 6, 2, 2, 2, 2, 2, 2$'dir. @eq:col-welsh-powell hangi sınırı verir?
:::
