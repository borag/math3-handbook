---
title: Hesaplama
source: content/D7-extremal-combinatorics/05-counting-removal/09-rmvl-computing.md
source_hash: "14bd5da1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$r_3(n)$ sayısı için bilinen bir formül yoktur. Küçük $n$ için bu sayıyı bir arama bulur. En basit arama $2^n$ alt kümenin hepsine, yani $\{1, \dots, n\}$ kümesinin bütün alt kümelerine bakar ve yaklaşık $n = 30$ değerine kadar işe yarar. Daha küçük $n$ için bulunan değerler daha erken durmamıza yardım eder.

$r_3(1), r_3(2), \dots$ değerlerini bu sırayla hesaplarız. $r_3(m)$ sayısı $r_3(m - 1)$ ya da $r_3(m - 1) + 1$ olduğundan, her $m$ için yalnız bir soru vardır: $r_3(m - 1) + 1$ elemanlı bir küme var mıdır? Böyle bir küme $m$'yi içermek zorundadır.

::: algorithm alg:rmvl-progression-free (Dizi içermeyen en büyük kümeler)
Girdi: bir $N \ge 1$ tam sayısı. Çıktı: $r_3(0), \dots, r_3(N)$ ve her biri için bir en büyük küme.

1. $r_3(0) = 0$ olsun
2. $m = 1, \dots, N$ için: $w = r_3(m - 1) + 1$ olsun ve $\text{search}(\{m\}, m - 1)$ çağrısını yapın. Çağrı bir küme döndürürse $r_3(m) = w$, döndürmezse $r_3(m) = w - 1$ olur

$\text{search}(S, j)$ fonksiyonu, $w$ elemanlı olan ve $S$ ile en çok $j$ olan bazı sayılardan oluşan bir küme arar:

1. $\lvert S \rvert = w$ ise $S$'yi döndürün
2. $\lvert S \rvert + r_3(j) < w$ ise hiçbir şey döndürmeyin
3. $j + d \in S$ ve $j + 2d \in S$ olacak şekilde bir $d > 0$ yoksa ve $\text{search}(S \cup \{j\}, j - 1)$ bir küme döndürürse, bu kümeyi döndürün
4. $\text{search}(S, j - 1)$ çağrısının sonucunu döndürün
:::

Algoritma doğrudur. Sayılar azalan sırada eklenir, bu yüzden yeni bir $j$ sayısı bir dizinin yalnızca en küçük terimi olabilir ve adım 3 bunu test eder. En çok $j$ olan ve henüz eklenecek olan elemanlar kendi aralarında bir dizi içermez, bu yüzden bunların sayısı en çok $r_3(j)$'dir. Demek ki adım 2 yalnızca başarılı olamayacak bir aramayı durdurur. Arama sona erer: $r_3(0) = 0$ olduğundan, $j = 0$ için adım 1 ya da adım 2 uygulanır.

```go file=examples/D7/removal/removal.go region=progression
best := []uint64{0}
for m := 1; m <= n; m++ {
    want := bits.OnesCount64(best[m-1]) + 1
    var search func(set uint64, size, j int) uint64
    search = func(set uint64, size, j int) uint64 {
        if size == want {
            return set
        } else if size+bits.OnesCount64(best[j]) < want {
            return 0 // the numbers 1, ..., j cannot add enough
        }
        if !startsProgression(set, j) {
            if s := search(set|1<<(j-1), size+1, j-1); s != 0 {
                return s
            }
        }
        return search(set, size, j-1)
    }
    if s := search(1<<(m-1), 1, m-1); s != 0 {
        best = append(best, s)
    } else {
        best = append(best, best[m-1])
    }
}
```

Bir küme 64 bitlik bir kelimedir; burada $i - 1$ numaralı bit $i$ sayısının yerine geçer. `startsProgression` fonksiyonu adım 3'teki testtir. Program şu değerleri bulur. Testler bunların ilk 20 tanesini bütün alt kümeler üzerinde yapılan bir aramayla karşılaştırır.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $r_3(n)$ | 1 | 2 | 2 | 3 | 4 | 4 | 4 | 4 | 5 | 5 | 6 | 6 |

| $n$ | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $r_3(n)$ | 7 | 8 | 8 | 8 | 8 | 8 | 8 | 9 | 9 | 9 | 9 | 10 |

::: example ex:rmvl-ternary (Değerlerin arkasındaki kümeler)
$n = 5$ için $\{1, 2, 4, 5\}$ kümesinin 4 elemanı vardır ve $n = 14$ için program 8 elemanlı $\{1, 2, 4, 5, 10, 11, 13, 14\}$ kümesini bulur. Bunlar $1 + x$ sayılarıdır; burada $x$'in 3 tabanında yalnızca 0 ve 1 basamakları vardır. Böyle bir kümede $x + y = 2z$ eşitliği $x = y$ olmasını zorunlu kılar: $2z$ sayısının yalnızca 0 ve 2 basamakları vardır ve $x + y$ toplamı elde olmadan yapılır. Böylece en çok $\frac{3^k + 1}{2}$ olan sayılar böyle bir kümenin $2^k$ elemanını içerir. $n = 9$ için optimal küme $\{1, 2, 6, 8, 9\}$ bu biçimde değildir ve büyük $n$ için Behrend'in kümeleri çok daha büyüktür.
:::

## Üçlü sistemleri

Bir $m$ tek sayısı modülünde kalanlardan oluşan ve $m$ modülünde dizi içermeyen bir $A$ kümesi, $3m$ nokta üzerinde $m \lvert A \rvert$ üçlü verir (@prop:rmvl-construction). Program üçlülerin listesini oluşturur.

```go file=examples/D7/removal/removal.go region=triples
var t []Triple
for x := 0; x < m; x++ {
    for _, a := range set {
        t = append(t, Triple{x, m + (x+a)%m, 2*m + (x+2*a)%m})
    }
}
return t
```

`SixPoints` fonksiyonu üç üçlünün bütün seçimlerine bakar ve bunların örttüğü noktaları sayar. @ex:rmvl-mod-nine içindeki 36 üçlü için bu, $\binom{36}{3} = 7140$ seçim demektir. Tablo, $m$ modülünde en büyük kümeleri ve bunların verdiği sistemleri gösterir. Bu sistemlerin hepsi testi geçer.

| $m$ | Nokta sayısı $3m$ | $m$ modülünde bir en büyük küme | Üçlü sayısı | Üçlü sayısının $(3m)^2$ ile bölümü |
| --- | --- | --- | --- | --- |
| 3 | 9 | $\{0, 1\}$ | 6 | 0.074 |
| 5 | 15 | $\{0, 1\}$ | 10 | 0.044 |
| 7 | 21 | $\{0, 1, 3\}$ | 21 | 0.048 |
| 9 | 27 | $\{0, 1, 3, 4\}$ | 36 | 0.049 |
| 11 | 33 | $\{0, 1, 3, 4\}$ | 44 | 0.040 |
| 13 | 39 | $\{0, 1, 3, 4\}$ | 52 | 0.034 |
| 15 | 45 | $\{0, 1, 3, 4\}$ | 60 | 0.030 |
| 17 | 51 | $\{0, 1, 3, 7, 8\}$ | 85 | 0.033 |
| 19 | 57 | $\{0, 1, 3, 12, 14, 15\}$ | 114 | 0.035 |

@thm:rmvl-ruzsa-szemeredi gereğince son sütun 0'a yakınsar, ama bunu tablodan hiç kimse göremez. Sayı yavaş azalır, üstelik her adımda değil. Doğrudan bir arama küçük $n$ için $f(n; 6, 3)$ değerini verir: $n = 3, \dots, 9$ için değerler $1, 2, 2, 2, 3, 4, 6$ olur. $n = 9$ için $m = 3$ ile yapılan inşa optimaldir.

## Test

@alg:rmvl-tester ile verilen test birkaç satırdır. Çizge, iki köşenin komşu olup olmadığını yanıtlayan bir `Adj` fonksiyonuyla verilir, bu yüzden program çizgeyi hiçbir zaman saklamaz.

```go file=examples/D7/removal/removal.go region=accept
v := make([]int, q)
for i := range v {
    v[i] = rnd.Intn(g.N)
}
for i := range v {
    for j := range v[:i] {
        for k := range v[:j] {
            if g.Adj(v[i], v[j]) && g.Adj(v[j], v[k]) && g.Adj(v[i], v[k]) {
                return false
            }
        }
    }
}
return true
```

@ex:rmvl-test içindeki çizge için, $n = 10^6$ iken test, $q = 11$ ise en çok 55 farklı ikiliye ihtiyaç duyar; oysa çizgenin yaklaşık $2.9 \cdot 10^{11}$ ayrıtı vardır.

::: check chk:rmvl-computing
1. @alg:rmvl-progression-free algoritmasını $m = 5$ için elle çalıştırın: arama, bir küme bulana kadar hangi kümelere bakar?
2. $r_3(m - 1) + 1$ büyüklüğünde olan ve $\{1, \dots, m\}$ içinde bulunan bir küme neden $m$'yi içermek zorundadır?
3. Tabloda $m = 17$ için 5 değeri vardır. Bu, $f(51; 6, 3)$ için hangi alt sınırı verir?
:::
