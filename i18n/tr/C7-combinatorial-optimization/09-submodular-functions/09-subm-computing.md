---
title: "Hesaplama"
source: content/C7-combinatorial-optimization/09-submodular-functions/09-subm-computing.md
source_hash: "229358ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^n$ değeri olan bir fonksiyonu bir programa nasıl veririz? Ona bir soruyu cevaplayan bir yordam veririz. `examples/C7/submodular` paketinde bir fonksiyon, $n$ sayısı ile bu yordamdan oluşur ve bütün değerleri tam sayıdır.

```go file=examples/C7/submodular/function.go region=function
// Function gives an integer for each set of the elements 0, ..., N-1. The set has the elements e with in[e] = true.
type Function struct {
    N     int
    Value func(in []bool) int
}
```

Bir sıranın açgözlü vektörü, $\emptyset$ için olan sorunun dışında eleman başına bir soru gerektirir.

```go file=examples/C7/submodular/base.go region=corner
// Corner gives each element of the order its extra value: the greedy vector of f.
func Corner(f Function, order []int) []int {
    in, x := make([]bool, f.N), make([]int, f.N)
    before := f.Value(in)
    for _, e := range order {
        in[e] = true
        after := f.Value(in)
        x[e], before = after-before, after
    }
    return x
}
```

## Sertifikalı bir en küçük küme

Kısım 9.6'daki yöntemin durmak için bir kurala ihtiyacı vardır. Her turdan sonra iki sayımız olur: o ana kadar görülen en küçük değer ve o andaki $x$ noktasının $x^-(E)$ sınırı. Aralarındaki fark 1'den küçükse ve bütün değerler tam sayıysa görülen en küçük değer $f$'nin en küçük değeridir.

Yöntemin noktalarında kesirler vardır. Ama tam sayılarla yazılabilirler. $\gamma_k = 2/(k + 2)$ ile $x_k$ noktası, ilk $k$ açgözlü vektörün $1, 2, \dots, k$ çarpanlarıyla ağırlıklı ortalamasıdır. $k = 1$ için bu doğrudur. $z_k$ bu katların toplamı ve $T_k = k (k + 1)/2$ çarpanların toplamıysa
$$ \frac{z_k + (k + 1) s_k}{T_{k+1}} = \frac{k}{k + 2} \cdot \frac{z_k}{T_k} + \frac{2}{k + 2} \, s_k . $$
Demek ki $z$ tam sayı vektörünü ve $T$ tam sayısını tutar ve hatasız hesaplarız.

::: algorithm alg:subm-minimum-norm (Sertifikalı bir en küçük küme) {lean="none: checked by the Go tests"}
Girdi: $E$'nin alt kümeleri üzerinde, değerleri tam sayı ve $f(\emptyset) = 0$ olan alt modüler bir $f$, $\lvert E \rvert = n \ge 1$ ve bir $N$ üst sınırı.

Çıktı: değeri en küçük olan bir $S$ kümesi ve $B(f)$'nin bunu ispatlayan bir $z/T$ noktası ya da “bitmedi”.

1. $z = 0$, $T = 0$ ve $S = \emptyset$ koyun ve $E$'nin herhangi bir sırasını alın
2. $j = 1, \dots, N$ için:
3. | sıranın baştaki kümelerinin değerleri olan $f(E_1), \dots, f(E_n)$'yi sorun ve $s$ açgözlü vektör olsun
4. | bir $f(E_i) < f(S)$ ise $S$'yi, değeri en küçük olan bir $E_i$ kümesi yapın
5. | $z$'ye $j \cdot s$, $T$'ye $j$ ekleyin
6. | $f(S) \cdot T - z^-(E) < T$ ise $S$ ve $z/T$'yi döndürün
7. | $E$'yi, $z$'nin elemanları artacak biçimde sıralayın
8. “bitmedi” döndürün
:::

::: proposition prop:subm-rounds (Yöntem doğrudur ve durur) {lean="none: checked by the Go tests"}
$F \ge 1$ bir tam sayı ve bütün $S$'ler için $\lvert f(S) \rvert \le F$ olsun.

1. @alg:subm-minimum-norm $S$ ve $x = z/T$ döndürürse $x \in B(f)$'dir ve $f(S)$, $f$'nin en küçük değeridir.
2. $N$ üst sınırı izin veriyorsa en çok $288 n F^2$ tur sonra bunları döndürür. Bir tam sayıyla yapılan bir işlem bir adım sayılırsa her tur $n$ soru sorar ve $O(n \log n)$ başka adım yapar.
:::

::: proof
*Madde 1.* $x$ vektörü $B(f)$'nin noktalarının bir ortalamasıdır, dolayısıyla $B(f)$'dedir. Test $f(S) - x^-(E) < 1$ der. @eq:subm-easy-half gereğince en küçük değer $x^-(E)$ ile $f(S)$ arasındadır. Bir tam sayıdır, dolayısıyla $f(S)$'dir.

*Noktaların büyüklüğü.* $x \in B(f)$ ve her $S$ için $x(S) \le F$ ve $x(S) = f(E) - x(E \setminus S) \ge -2F$'dir. Demek ki pozitif elemanların toplamı en çok $F$, negatif olanlarınki en az $-2F$'dir. O hâlde $\lVert x \rVert \le 3F$'dir ve $B(f)$'nin iki noktasının uzaklığı en çok $D = 6F$'dir.

*Küçük bir boşluk.* $x_k = z_k/T_k$ noktaları Kısım 9.6'daki adımları izler, ama $x_1$ keyfî bir sıranın açgözlü vektörüdür. $\varepsilon_k$, $x_k$'deki @eq:subm-gap boşluğu ve $h_k = \tfrac12 \lVert x_k \rVert^2 - \tfrac12 \lVert x^* \rVert^2$ olsun. $\lVert s_k - x_k \rVert \le D$ olduğundan bir adım şunu sağlar:
$$ h_{k+1} \le h_k - \gamma_k \varepsilon_k + \tfrac12 \gamma_k^2 D^2 . $$
$k = 1$ için $h_1 \le \tfrac12 \lVert x_1 \rVert^2 \le \tfrac18 D^2$'dir. Demek ki @prop:gdes-frank-wolfe önermesinin ispatındaki tümevarım bütün $k \ge 1$ için $h_k \le \frac{2D^2}{k + 2}$ verir. $m \ge 1$ olsun ve bir adımın eşitsizliğini $k = m, \dots, 2m - 1$ için toplayın. $\gamma_k$'lerin toplamı en az $\frac{2m}{2m + 1}$'dir. $\gamma_k^2$'lerin toplamı en çok $\sum_k \frac{4}{(k+1)(k+2)} = \frac{4m}{(m+1)(2m+1)}$'dir. $h_m \le \frac{2D^2}{m + 1}$ de geçerlidir. Demek ki bu aralıktaki en küçük $\varepsilon_k$ en çok şudur:
$$ \frac{2m + 1}{2m} \Bigl( \frac{2D^2}{m + 1} + \frac{2m D^2}{(m + 1)(2m + 1)} \Bigr) = \frac{(3m + 1) D^2}{m (m + 1)} \le \frac{4D^2}{m + 1} . $$

$m = 72 n F^2$ için bu aralıktaki en küçük boşluk en çok $144 F^2/(m + 1) < 2/n$'dir.

*Madde 2.* @prop:subm-rounding gereğince bu $x_k$'nin artan sırasının bir kümesinin değeri en küçüktür. $k + 1 \le 2m$ numaralı tur onu sorar. Şimdi $k$ için $2m$'den $4m - 1$'e kadar olan aralığı alın. Orada da boşluğu $2/n$'nin altında olan bir $x_k$ vardır. Aynı önerme gereğince $\min f - x_k^-(E) < 1$'dir. $k$ numaralı turda $S$ kümesi zaten bir en küçük kümedir, dolayısıyla satır 6'daki test başarılı olur. Bu, en geç $4m - 1 < 288 n F^2$ numaralı turdur.
:::

Sınır $F$'nin basamak sayısıyla değil, $F^2$ ile büyür. Demek ki yöntem, @prop:subm-polynomial önermesindekinin aksine, polinom zamanlı bir algoritma değildir. $F$ en çok $n$'nin bir kuvvetiyse sınır $n$'ye göre polinomdur. Birçok durumda çok daha az tur yeter. Atölye için sınır $288 \cdot 3 \cdot 36 = 31\,104$ turdur, yönteme ise 4 tur yeter. Yordam şudur.

```go file=examples/C7/submodular/minimize.go region=minimize
// Minimize finds a set with the smallest value of a submodular f with f(empty) = 0. It stops when the certificate is
// complete, or after the given number of rounds.
func Minimize(f Function, limit int) (a Answer, proved bool) {
    order := Falling(make([]int, f.N))
    a = Answer{Set: make([]bool, f.N), Sum: make([]int, f.N)}
    for a.Rounds < limit {
        a.Rounds++
        a.Weight += a.Rounds
        in, before := make([]bool, f.N), 0
        for _, e := range order {
            in[e] = true
            after := f.Value(in)
            if after < a.Value {
                a.Value, a.Set = after, slices.Clone(in)
            }
            a.Sum[e] += a.Rounds * (after - before)
            before = after
        }
        if a.Value*a.Weight-Negative(a.Sum) < a.Weight {
            return a, true
        }
        slices.SortStableFunc(order, func(d, e int) int { return a.Sum[d] - a.Sum[e] })
    }
    return a, false
}
```

Testler onu, on ikiye kadar eleman için eksiksiz bir aramayla, daha büyük kesimler için ise akışlarla karşılaştırır (@exr:subm-random-cuts).

## Dükkânlar için yerler

Bir kasabada ona on blok vardır. Satırları ve sütunları 0'dan 9'a kadar numaralarız. Bir dükkân, çevresindeki beşe beşlik blok karesinin kasabanın içinde kalan bölümüne hizmet eder. On boş yer vardır:

| Yer | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sütun | 0 | 1 | 4 | 4 | 4 | 5 | 6 | 7 | 8 | 9 |
| Satır | 4 | 4 | 0 | 4 | 7 | 0 | 2 | 9 | 5 | 3 |

Hangi yerler en çok bloka hizmet eder? Açgözlü seçim kısadır.

```go file=examples/C7/submodular/maximize.go region=choose
// Choose takes k times an element with the largest extra value. It returns the elements and the value after each step.
func Choose(f Function, k int) (chosen, values []int) {
    in, value := make([]bool, f.N), 0
    for range min(k, f.N) {
        best, top := -1, 0
        for e := range f.N {
            if in[e] {
                continue
            }
            in[e] = true
            if v := f.Value(in); best < 0 || v > top {
                best, top = e, v
            }
            in[e] = false
        }
        in[best], value = true, top
        chosen, values = append(chosen, best), append(values, value)
    }
    return chosen, values
}
```

Birbiri ardına 3, 6, 4, 8, 0, 7 numaralı yerleri alır. Eksiksiz bir arama, karşılaştırma için en iyi değerleri verir:

| Dükkân sayısı | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Açgözlü seçim | 25 | 41 | 56 | 67 | 77 | 83 |
| En iyi seçim | 25 | 50 | 66 | 77 | 83 | 87 |

İki dükkân için 4 ve 6 numaralı yerler, örtüşme olmadan 50 bloka hizmet eder. Açgözlü seçim önce ortadaki 3 numaralı yeri alır ve o zaman bu çifti hiçbir zaman elde edemez. Altı dükkân için optimumun $83/87$'sine, yani $\%95$'inden fazlasına ulaşır. $10 + 9 + 8 + 7 + 6 + 5 = 45$ soru sorar; altı yerden oluşan 210 küme vardır.

::: check chk:subm-computing
1. Satır 6'daki test neden oranı değil de $z$ ile $T$'yi kullanır?
2. Bir fonksiyonun $0, \tfrac12, \tfrac13, \dots$ gibi kesirli değerleri var. @alg:subm-minimum-norm algoritmasını nasıl kullanabilirsiniz?
3. $\emptyset$, 1, 2, 12 üzerinde $0, 1, -1, -1$ değerlerini alan fonksiyon ve ilk sıra 1, 2 için algoritmanın 1 ve 2 numaralı turlarını hesaplayın. Ne zaman durur?
4. Kasabada $k = 2$ için açgözlü seçimi @thm:subm-greedy-max teoreminin sınırıyla karşılaştırın.
:::
