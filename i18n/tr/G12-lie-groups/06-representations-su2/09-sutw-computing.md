---
title: "Hesaplama"
source: content/G12-lie-groups/06-representations-su2/09-sutw-computing.md
source_hash: "ae725faa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Wigner matrisleri

@eq:sutw-wigner-formula içinde terimlerin hem pozitif hem negatif olanları vardır ve büyük $m$ için terimler toplamdan çok daha büyüktür. $m = 40$ ve $\beta = 90^\circ$ için ortadaki eleman $P_{20}(0) \approx 0.176$'dır, ama toplamının en büyük terimi $\binom{20}{10}^2/2^{20} \approx 32553$'tür. Demek ki basamaklar kaybolur. Dereceye göre bir özyineleme bunu önler.

::: proposition prop:sutw-recursion ($m - 1$. dereceden $m$. dereceye) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
$m \ge 1$ için
$$ Wp_k = \sqrt{\tfrac{m-k}{m}} \; p_k \otimes p_0 + \sqrt{\tfrac km} \; p_{k-1} \otimes p_1 $$ {#eq:sutw-lift}
ile verilen $W \colon V_m \to V_{m-1} \otimes V_1$ doğrusal dönüşümü, iç çarpımı koruyan bir $G$-dönüşümüdür. Demek ki $D^m(g) = W^*\big( D^{m-1}(g) \otimes g \big)W$'dir.
:::

::: proof
@eq:sutw-basis gereğince $W$, $z$'nin polinomlarından $z$ ve $w$'nin polinomlarına $p \mapsto \frac{1}{\sqrt m}\big( w_1\frac{\partial p}{\partial z_1} + w_2\frac{\partial p}{\partial z_2} \big)$ dönüşümüdür. Bu, $p$'nin $w$ yönündeki türevidir, dolayısıyla $W$, $g^{-1}z$ ve $g^{-1}w$'nin yerine konmasıyla değişmelidir. İki çarpanın karelerinin toplamı $1$ olduğundan $Wp_k$ vektörleri ortonormaldir. Demek ki $W^*W = 1$ ve $W^*(D^{m-1}(g) \otimes g)W = W^*WD^m(g) = D^m(g)$'dir.
:::

::: algorithm alg:sutw-wigner-d (Özyinelemeyle Wigner matrisi)
Girdi: $m \ge 0$ ve elemanları @eq:sutw-element içindeki $a$, $b$ olan $g$. Çıktı: $D^m(g)$.

1. $D$, $1 \times 1$ boyutlu $(1)$ matrisi olsun.
2. $n = 1, \dots, m$ için $D'$, $(n+1) \times (n+1)$ boyutlu $0$ matrisi olsun. Her $D_{jk}$ elemanı için $x = D_{jk}/n$ alın ve şunları ekleyin:
$$ \begin{aligned} & \sqrt{(n-j)(n-k)}\,ax \text{ şuraya: } D'_{j,k} , & & \sqrt{(n-j)(k+1)}\,bx \text{ şuraya: } D'_{j,k+1} , \\ & -\sqrt{(j+1)(n-k)}\,\bar bx \text{ şuraya: } D'_{j+1,k} , & & \sqrt{(j+1)(k+1)}\,\bar ax \text{ şuraya: } D'_{j+1,k+1} . \end{aligned} $$
Sonra $D$ yerine $D'$ koyun.
3. $D$'yi döndürün.
:::

```go file=examples/G12/su2/wigner.go region=wigner
func Wigner(m int, g Element) [][]complex128 {
    a, b := g.A, g.B
    d := [][]complex128{{1}}
    for n := 1; n <= m; n++ {
        e := make([][]complex128, n+1)
        for j := range e {
            e[j] = make([]complex128, n+1)
        }
        for j, row := range d {
            for k, x := range row {
                x /= complex(float64(n), 0)
                p, q := root(n-j), root(j+1)
                u, v := root(n-k), root(k+1)
                e[j][k] += p * u * a * x
                e[j][k+1] += p * v * b * x
                e[j+1][k] -= q * u * cmplx.Conj(b) * x
                e[j+1][k+1] += q * v * cmplx.Conj(a) * x
            }
        }
        d = e
    }
    return d
}
```

İşlemlerin sayısı $m^3$ mertebesindedir. $W$, $W^*$ ve $D^{n-1} \mapsto D^{n-1} \otimes g$ dönüşümleri normları büyütmez. Demek ki bir adımdaki bir hata sonraki adımlarda büyümez. $m = 40$ ve $90^\circ$ açılı dönme için $D^{\mathsf{T}}D - 1$'in elemanları $10^{-14}$'ün altındadır; faktöriyelleri gama fonksiyonunun logaritmasından alınan sonlu toplamın hatası ise $10^{-10}$'dan büyüktür.

## Bir tensör çarpımının katsayıları

Burada $a$ ve $b$ derecelerdir. $0 \le r \le \min(a, b)$ olmak üzere $M = a + b - 2r$ olsun. $V_a \otimes V_b$'nin $V_M$ alt uzayının, $E$ ve $F$'nin @eq:sutw-ladder içindeki gibi hareket ettirdiği bir $q_0, \dots, q_M$ ortonormal tabanı vardır. Ağırlıklar gereğince $q_j$'de yalnızca $i + k = j + r$ olan $p_i \otimes p_k$ çarpımları bulunur. $q_0 = \sum_i c_i \, p_i \otimes p_{r-i}$ vektörü için $Eq_0 = 0$'dır ve @eq:sutw-ladder gereğince bu şu demektir:
$$ \sqrt{(i+1)(a-i)} \; c_{i+1} = -\sqrt{(r-i)(b-r+i+1)} \; c_i , \qquad 0 \le i < r . $$ {#eq:sutw-highest}
Demek ki $q_0$ bir çarpan farkıyla biriciktir. $c_0 > 0$ seçeriz.

::: algorithm alg:sutw-cg-coefficient (Merdiven dönüşümleriyle katsayılar)
Girdi: $a$, $b$, $r$. Çıktı: $q_0, \dots, q_M$'nin katsayıları.

1. $c_0 = 1$ koyun, $c_1, \dots, c_r$'yi @eq:sutw-highest ile hesaplayın ve norma bölün. Bu $q_0$'dır.
2. $j = 0, \dots, M - 1$ için, $F(p_i \otimes p_k) = Fp_i \otimes p_k + p_i \otimes Fp_k$ olmak üzere $q_{j+1} = Fq_j/\sqrt{(j+1)(M-j)}$ koyun.
:::

```go file=examples/G12/su2/couple.go region=couple
func Couple(a, b, r int) [][]float64 {
    // step is the factor in F p_i = step(m, i) p_{i+1}.
    step := func(m, i int) float64 { return math.Sqrt(float64((i + 1) * (m - i))) }
    m := a + b - 2*r
    c := make([][]float64, m+1)
    for j := range c {
        c[j] = make([]float64, a+1)
    }
    c[0][0] = 1
    norm := 1.0
    for i := range r {
        c[0][i+1] = -c[0][i] * step(b, r-i-1) / step(a, i)
        norm += c[0][i+1] * c[0][i+1]
    }
    for i := range r + 1 {
        c[0][i] /= math.Sqrt(norm)
    }
    for j := range m {
        for i, x := range c[j] {
            k := j + r - i
            if k < 0 || k > b {
                continue
            }
            if i < a {
                c[j+1][i+1] += x * step(a, i) / step(m, j)
            }
            if k < b {
                c[j+1][i] += x * step(b, k) / step(m, j)
            }
        }
    }
    return c
}
```

$a = b = 1$ için bu, @ex:sutw-one-one örneğindeki gibi $1$ ve $\frac{1}{\sqrt2}$ verir. $a = 2$, $b = 1$, $r = 1$ için $q_0 = \sqrt{\frac23}\,p_0 \otimes p_1 - \frac{1}{\sqrt3}\,p_1 \otimes p_0$ elde ederiz. $a, b \le 6$ için $q_j$ vektörleri $10^{-14}$ hatayla ortonormaldir. Uzun bir merdiven basamak kaybettirir: $a = b = 20$ için hata yaklaşık $10^{-9}$'dur. @exr:sutw-coefficients alıştırmasında kapalı bir formül vardır.

::: check chk:sutw-computing
1. @alg:sutw-wigner-d algoritmasının 2. adımını $n = 1$ için yapın. $D^1(g)$ nedir?
2. $a = b = 2$ ve $r = 2$ için $q_0$'ı bulun.
3. $V_a \otimes V_b$ için bir katsayı tablosunun tam ve ortonormal olduğunu hangi test gösterir?
:::
