---
title: "Pertürbe edilmiş operatörlerin özdeğerlerini hesaplamak"
source: content/N12-spectral-theory/07-perturbation-theory/09-krel-computing.md
source_hash: "0f233a38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:sadj-oscillator örneğindeki $g_n$ Hermite tabanında, $a g_n = \sqrt n \, g_{n-1}$ ile $x = (a + a^*)/\sqrt2$'dir, dolayısıyla $x$ üç köşegenlidir ve $\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$'dir. O zaman $x^2 g_i$, $g_{i-2}, \ldots, g_{i+2}$'nin gergisinde, $x^4 g_i$ ise $g_{i-4}, \ldots, g_{i+4}$'ün gergisinde yatar. Demek ki $x$'in $(n + 4) \times (n + 4)$ matrisinin kuvvetlerinin $n \times n$ blokları kesindir. $-\frac{d^2}{dx^2} = H_{osc} - x^2$ ve $H_{osc} g_i = (2i + 1) g_i$ olduğundan $-\frac{d^2}{dx^2} + c_2 x^2 + c_4 x^4$'ün matrisi bundan çıkar.

::: algorithm alg:krel-hermite-matrix (Hermite tabanında anharmonik salınıcı)
1. girdi: $n$ boyutu ve $c_2$, $c_4$ katsayıları
2. $X$, $X_{m-1, m} = X_{m, m-1} = \sqrt{m/2}$ olan $(n + 4) \times (n + 4)$ matris olsun ve $X_2 = X X$, $X_4 = X_2 X_2$ olsun
3. $0 \le i, j < n$ için $h_{ij} = (c_2 - 1) (X_2)_{ij} + c_4 (X_4)_{ij} + (2i + 1) \delta_{ij}$ olsun
4. $h$'nin, döngüsel Jacobi yöntemiyle hesaplanan özdeğerlerini döndürün
:::

```go file=examples/N12/perturbation/perturbation.go region=hermite-matrix
x := XMatrix(n + 4)
x2 := mul(x, x)
x4 := mul(x2, x2)
h := make([][]float64, n)
for i := range h {
    h[i] = make([]float64, n)
    for j := range h[i] {
        h[i][j] = (c2-1)*x2[i][j] + c4*x4[i][j]
    }
    h[i][i] += float64(2*i + 1)
}
```

$h$'nin en küçük özdeğeri, formun $g_0, \ldots, g_{n-1}$'in gergisindeki birim vektörler üzerinde aldığı en küçük değerdir. Demek ki temel durum için bir üst sınırdır ve $n$ büyürken artmaz. Tek fonksiyon olan bir $g_{2j+1}$ eklemek hiçbir şeyi değiştirmez, çünkü matris çift ve tek fonksiyonların bloklarına ayrılır.

| $n$ | $-\frac{d^2}{dx^2} + x^2 + x^4$ | $-\frac{d^2}{dx^2} + x^4$ |
| --- | --- | --- |
| $4$ | $1.412602834411$ | $1.071091654200$ |
| $8$ | $1.394907011271$ | $1.065027659535$ |
| $12$ | $1.392566045772$ | $1.060452950654$ |
| $16$ | $1.392355491642$ | $1.060387843121$ |
| $20$ | $1.392353919521$ | $1.060365527703$ |
| $60$ | $1.392351641530$ | $1.060362090484$ |

İki hata da ortalama olarak yaklaşık aynı hızla düşer: her dört ya da beş yeni taban fonksiyonunda onda birine iner (@fig:krel-x4).

::: figure fig:krel-x4 {fig=n12-krel-x4 width=0.95}
(a) $-\frac{d^2}{dx^2} + x^4$ için @alg:krel-hermite-matrix algoritmasının $n \times n$ matrisinin en küçük özdeğeri, $n$'ye göre; $1.0603620905$'e azalır (kesikli). (b) Hatası, logaritmik ölçekte $n$'ye göre, $-\frac{d^2}{dx^2} + x^2 + x^4$ için olan hatayla birlikte.
:::

## Seri

$H(\beta)$'nın temel durumunu, $P_0 = 1$ ile, $e^{-x^2/2} \sum_k \beta^k P_k$ olarak yazın. $L = -\frac{d^2}{dx^2} + 2x \frac{d}{dx}$ ile $H(\beta) (e^{-x^2/2} P) = e^{-x^2/2} (L P + P + \beta x^4 P)$ olduğundan $\beta^k$ mertebeli terimler şunu verir:
$$ L P_k = \sum_{j=1}^{k} E_j P_{k-j} - x^4 P_{k-1} , \qquad L x^{2m} = 4m \, x^{2m} - 2m(2m - 1) \, x^{2m-2} . $$ {#eq:krel-bender-wu-recursion}
$P_k$ çift fonksiyondur ve derecesi $4k$'dir; onu sabit terimi olmayacak biçimde seçeriz. $P_k = \sum_{m=1}^{2k} c_m x^{2m}$ ve sağ taraf $\sum_m r_m x^{2m} + E_k$ ile, $x^{2m}$'nin katsayısı $4m \, c_m - (2m + 2)(2m + 1) c_{m+1} = r_m$ verir; bu, $m = 2k$'den aşağıya doğru çözülür. Sabit terim de $E_k = -2 c_1 - r_0$ verir.

::: algorithm alg:krel-bender-wu (Bender-Wu indirgeme bağıntısı)
1. girdi: $K$ mertebesi
2. $P_0 = 1$ ve $E_0 = 1$ olsun
3. $k = 1, \ldots, K$ için: $\sum_{j=1}^{k-1} E_j P_{k-j} - x^4 P_{k-1}$'in $r_m$ katsayılarını oluşturun; $c_{2k+1} = 0$ ve $m = 2k, \ldots, 1$ için $c_m = (r_m + (2m + 2)(2m + 1) c_{m+1}) / (4m)$ olsun; $E_k = -2 c_1 - r_0$ ve $P_k = \sum_m c_m x^{2m}$ olsun
4. $E_0, \ldots, E_K$'yi kesin rasyonel sayılar olarak döndürün
:::

```go file=examples/N12/perturbation/perturbation.go region=bender-wu
for m, c := range p[order-1] {
    rhs[m+2].Sub(rhs[m+2], c)
}
// E_order times P_0 is the unknown part; the other terms are known.
for j := 1; j < order; j++ {
    for m, c := range p[order-j] {
        rhs[m].Add(rhs[m], new(big.Rat).Mul(e[j], c))
    }
}
c := make([]*big.Rat, top+2)
for m := range c {
    c[m] = new(big.Rat)
}
for m := top; m >= 1; m-- {
    v := new(big.Rat).Mul(big.NewRat(int64((2*m+2)*(2*m+1)), 1), c[m+1])
    v.Add(v, rhs[m])
    c[m].Quo(v, big.NewRat(int64(4*m), 1))
}
// The constant term: -2 c_1 = rhs_0 + E_order.
eo := new(big.Rat).Mul(big.NewRat(-2, 1), c[1])
eo.Sub(eo, rhs[0])
e = append(e, eo)
p = append(p, c[:top+1])
```

Çıktı, @eq:krel-anharmonic-series serisindeki gibi $1, \frac34, -\frac{21}{16}, \frac{333}{64}, -\frac{30885}{1024}, \frac{916731}{4096}$ ile başlar. Kısmi toplamlar ve onlara karşı $80$ Hermite fonksiyonundan elde edilen kesin $E(\beta)$ şöyledir:

| mertebe | $\beta = 0.01$ | $\beta = 0.1$ | $\beta = 1$ |
| --- | --- | --- | --- |
| $1$ | $1.0075$ | $1.075$ | $1.75$ |
| $2$ | $1.00736875$ | $1.061875$ | $0.4375$ |
| $3$ | $1.00737395313$ | $1.067078125$ | $5.640625$ |
| $4$ | $1.00737365151$ | $1.06406201172$ | $-24.5205078125$ |
| $6$ | $1.0073736719$ | $1.06430066159$ | $-1800.17$ |
| $8$ | $1.00737367208$ | $1.06392147877$ | $-226712.26$ |
| $10$ | $1.00737367208$ | $1.06239645755$ | $-44781121.4$ |
| kesin | $1.00737367208$ | $1.06528550954$ | $1.39235164153$ |
