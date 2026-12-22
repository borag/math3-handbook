---
title: Sırt çantası ve alt küme toplamı
source: content/D12-algorithms/08-dynamic-programming/04-dyp-knapsack.md
source_hash: "a5a1e959"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## 0-1 sırt çantası

Bölüm 7, 0-1 sırt çantası için ağırlık başına değere göre açgözlü seçimin işe yaramadığını ve hiçbir değiştirme adımının bunu düzeltmediğini gösterdi (@sec:grd-failures). Ağırlıklar tam sayı olduğunda, öğeler ve ağırlıklar üzerine kurulan bir tablo problemi çözer.

::: definition def:dyp-knapsack (Sırt çantası problemi)
Aşağıdaki probleme **sırt çantası problemi** (knapsack problem) denir. Girdi $n$ öğedir: $i$ öğesinin tam sayı ağırlığı $w_i \ge 1$, değeri $v_i \ge 0$'dır. Ayrıca tam sayı bir kapasite $W \ge 0$ verilir. Bir $S$ öğe kümesi, $\sum_{i \in S} w_i \le W$ ise *uygun* olur. Amaç, $\sum_{i \in S} v_i$ değeri en büyük olan uygun bir küme bulmaktır.
:::

::: lean def:dyp-knapsack
:::

Alt problemler ilk $i$ öğeyi ve daha küçük bir kapasiteyi kullanır. $0 \le i \le n$ ve $0 \le w \le W$ için $K(i, w)$, $1, \dots, i$ öğeleri arasından seçilen ve toplam ağırlığı en çok $w$ olan bir öğe kümesinin en büyük değeri olsun.

::: theorem thm:dyp-knapsack (Sırt çantası tablosu)
Her $w$ için $K(0, w) = 0$'dır. $i \ge 1$ için $w_i > w$ ise $K(i, w) = K(i - 1, w)$, aksi durumda
$$
K(i, w) = \max\bigl(K(i - 1, w),\ v_i + K(i - 1, w - w_i)\bigr).
$$
Böylece @alg:dyp-knapsack, en iyi değer $K(n, W)$'yi ve en iyi bir kümeyi $O(nW)$ adımda bulur.
:::

::: proof
Öğe yoksa yalnızca boş küme kalır ve değeri 0'dır. $i \ge 1$ olsun ve $S$, $w$ kapasitesi için $1, \dots, i$ arasındaki en iyi bir küme olsun. $i \notin S$ ise $S$, $w$ kapasitesi için $1, \dots, i - 1$ arasındaki bir kümedir, bu yüzden değeri en çok $K(i-1, w)$ olur. $i \in S$ ise $w_i \le w$ olur ve $S \setminus \{i\}$, ağırlığı en çok $w - w_i$ olan ve $1, \dots, i - 1$ arasındaki bir kümedir. Bu yüzden $S$'nin değeri en çok $v_i + K(i - 1, w - w_i)$ olur. Tersine, $(i - 1, w)$ için en iyi bir küme $(i, w)$ için de uygundur. $w_i \le w$ ise $(i - 1, w - w_i)$ için en iyi bir küme ile $i$ öğesi birlikte yine uygundur. Dolayısıyla $K(i, w)$, izin verilen terimlerin maksimumudur. Tabloda $(n + 1)(W + 1)$ eleman vardır ve her biri bir üstteki satırın iki elemanından $O(1)$ adımda bulunur.
:::

::: lean thm:dyp-knapsack
:::

::: algorithm alg:dyp-knapsack (0-1 sırt çantası)
Girdi: $w_1, \dots, w_n \ge 1$ ağırlıkları, $v_1, \dots, v_n \ge 0$ değerleri ve bir $W$ kapasitesi; hepsi tam sayıdır.

1. $w = 0, \dots, W$ için $K(0, w) = 0$ olsun
2. $i = 1, \dots, n$ için ve $w = 0, \dots, W$ için: $K(i, w)$ değerini @thm:dyp-knapsack ile hesaplayın
3. $w = W$ ve $S = \emptyset$ olsun; $i = n, n - 1, \dots, 1$ için:
4. $\quad$ eğer $K(i, w) \ne K(i - 1, w)$ ise: $i$'yi $S$'ye ekleyin ve $w = w - w_i$ olsun
5. $K(n, W)$ ve $S$'yi döndürün
:::

Algoritmanın 4. adımında, $i - 1$ satırından $i$ satırına değerin değişmesi, $(i, w)$ için her en iyi kümenin $i$ öğesini aldığı anlamına gelir. Bu yüzden geriye doğru yürüyüş bir en iyi kümeyi izler ve $O(n)$ adım sürer.

@fig:dyp-knapsack beş öğe için tabloyu gösteriyor. Son satır $0, 4, 9, 13, 13, 13, 14, 18, 18, 19, 19$ olur. Ağırlık başına değere göre açgözlü seçim 2, 1 ve 3 numaralı öğeleri alır, toplam ağırlıkları 7'dir. Sonra ne 4 ne de 5 numaralı öğe sığar, bu yüzden seçim 18 değerinde durur. Tablo 19'u bulur. Go dilindeki `Knapsack` fonksiyonu aynı tabloyu doldurur.

::: figure fig:dyp-knapsack {fig=d12-dyp-knapsack width=0.9}
Ağırlık ve değerleri $(1, 4)$, $(2, 9)$, $(4, 5)$, $(5, 3)$, $(6, 6)$ olan beş öğe ve 10 kapasitesi için $K(i, w)$ tablosu. Koyu hücreler daha büyük değerleri gösterir. $(5, 10)$ hücresinden geriye doğru yürüyüş, vurgu renkli hücrelerde bir öğe alır. Böylece en iyi küme 1, 2 ve 5 numaralı öğelerden oluşur; ağırlığı 9, değeri 19'dur.
:::

```go file=examples/D12/dynprog/knapsack.go region=knapsack
k := make([][]int, n+1) // k[i][w] is the best value of the first i items within weight w
for i := range k {
    k[i] = make([]int, c+1)
}
for i := 1; i <= n; i++ {
    it := items[i-1]
    for w := 0; w <= c; w++ {
        k[i][w] = k[i-1][w] // leave item i out
        if it.W <= w {
            k[i][w] = max(k[i][w], k[i-1][w-it.W]+it.V) // or take it
        }
    }
}
```

## Alt küme toplamı

Pozitif $a_1, \dots, a_n$ tam sayıları ve bir $t$ hedefi için, $a_i$'lerin bir alt kümesinin toplamının $t$ olup olmadığını soran probleme **alt küme toplamı problemi** (subset sum problem) denir. Bu, $w_i = v_i = a_i$ ve $W = t$ olan sırt çantası problemidir. Yanıt ancak ve ancak $K(n, t) = t$ ise evettir. Doğruluk değerlerinden oluşan bir tablo yeterlidir. $R_i$, $a_1, \dots, a_i$ sayılarının alt kümelerinin toplamlarından en çok $t$ olanların kümesi olsun. O zaman $R_0 = \{0\}$ ve $R_i = R_{i-1} \cup \{s + a_i : s \in R_{i-1}\}$ olur; burada $t$'den büyük toplamlar atılır. $s$ üzerindeki döngü aşağı doğru çalışırsa, $t + 1$ doğruluk değerinden oluşan tek bir dizi $R_i$'yi tutar: o zaman döngünün okuduğu her $s - a_i$ elemanı hâlâ $R_{i-1}$'e aittir.

```go file=examples/D12/dynprog/knapsack.go region=subset-sum
reach := make([]bool, t+1) // reach[s] is true when some subset of the items so far sums to s
reach[0] = true
for _, x := range a {
    for s := t; s >= x; s-- { // downwards, so that each item is used once
        reach[s] = reach[s] || reach[s-x]
    }
}
```

$3, 5, 7$ için 15'e kadar olan toplamlar $0, 3, 5, 7, 8, 10, 12, 15$ olur. Bu yüzden 11 hedefinin yanıtı hayırdır.

## Sözde polinom zaman

$O(nW)$ sınırı bir polinom gibi görünür ama girdinin büyüklüğüne göre bir polinom değildir. $W$ kapasitesi yaklaşık $\log_2 W$ bitle yazılır. Bu yüzden ağırlıkları $W$'nin altında olan $n$ öğeli bir örneğin uzunluğu yaklaşık $n \log_2 W$ bittir ve $W$ bu uzunluğa göre üstel olabilir. 50 öğe ve 60 bitlik ağırlıklarla girdi birkaç bin bittir, ama tabloda yaklaşık $50 \cdot 2^{60}$ eleman vardır.

::: definition def:dyp-pseudo-polynomial (Sözde polinom zaman)
Bir algoritmanın girdisi tam sayılar içersin ve $U$ bu tam sayıların mutlak değerlerinin en büyüğü olsun. Algoritmanın adım sayısı, $U$ ile girdi uzunluğunun bir polinomunu aşmıyorsa algoritmanın **sözde polinom zaman**da (pseudo-polynomial time) çalıştığı söylenir.
:::

::: lean def:dyp-pseudo-polynomial
:::

Sırt çantası tablosu ve alt küme toplamı tablosu sözde polinom zamanda çalışır. Sayılar küçük olduğunda, örneğin $W \le n^2$ olduğunda ya da sayılar birli düzende yazıldığında polinom zamanda çalışırlar. Bölüm 12, alt küme toplamının NP-tam olduğunu ispatlar. Bu yüzden girdinin ikili uzunluğuna göre polinom olan bir alt küme toplamı algoritması, NP'deki her problem için polinom zamanlı bir algoritma verirdi. Tablo bununla çelişmez, çünkü süresi $t$ değeriyle büyür, bit sayısıyla değil (@exr:dyp-subset-sum-pseudo).

::: check chk:dyp-knapsack
1. $(2, 3)$, $(3, 4)$, $(4, 5)$ öğeleri ve 5 kapasitesi için $K(i, w)$ tablosunu doldurun.
2. Alt küme toplamı dizisinde, $s$ üzerindeki döngü yukarı doğru çalışırsa ne ters gider? $a_1 = 2$ ve $t = 4$ ile deneyin.
3. @sec:dyp-subproblems içindeki Fibonacci sayıları tablosu, girdi $n$'nin uzunluğuna göre polinom mudur?
:::
