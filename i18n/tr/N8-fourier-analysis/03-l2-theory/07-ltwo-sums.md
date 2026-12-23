---
title: "Bernoulli polinomları ve çift sayılardaki zeta değerleri"
source: content/N8-fourier-analysis/03-l2-theory/07-ltwo-sums.md
source_hash: "6efd68d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Parseval özdeşliği Kısım 3.1'de $\zeta(2)$'yi, @cor:ltwo-zeta-four içinde $\zeta(4)$'ü verdi. Her adım yeni bir fonksiyon gerektirdi. Bir polinom ailesi, noktasal yakınsak bir Fourier serisi yoluyla, bütün $\zeta(2k)$ değerlerini bir kerede verir.

Bernoulli polinomları $B_0(x) = 1$ ve $k \ge 1$ için şu koşullarla tanımlanır:
$$ B_k'(x) = k B_{k-1}(x) , \qquad \int_0^1 B_k(x) \, dx = 0 . $$ {#eq:ltwo-bernoulli-polynomials}
Türev $B_k$'yi bir sabit farkıyla, integral ise bu sabiti belirler. İlk dördü şunlardır:
$$ B_1(x) = x - \tfrac12 , \quad B_2(x) = x^2 - x + \tfrac16 , \quad B_3(x) = x^3 - \tfrac32 x^2 + \tfrac12 x , \quad B_4(x) = x^4 - 2x^3 + x^2 - \tfrac{1}{30} . $$
$k \ge 2$ için $B_k(1) - B_k(0) = k \int_0^1 B_{k-1} = 0$ olur. $z e^{xz} / (e^z - 1)$ fonksiyonunun açılımı $\sum_k B_k(x) z^k / k!$'dir. $x$'e göre türevi kendisinin $z$ katıdır ve $[0, 1]$ üzerindeki integrali $1$'dir, dolayısıyla katsayıları @eq:ltwo-bernoulli-polynomials koşullarını sağlar. $x = 0$'da bu, @prop:laur-bernoulli önermesindeki seridir. Demek ki $B_k(0)$, $B_k$ Bernoulli sayısıdır.

::: proposition prop:ltwo-bernoulli (Bernoulli polinomlarının Fourier serileri)
$k \ge 1$ olsun ve $g_k$, $0 \le \theta < 2\pi$ için $g_k(\theta) = B_k(\theta / 2\pi)$ olan $2\pi$ periyotlu fonksiyon olsun. O zaman $\hat g_k(0) = 0$ ve şu olur:
$$ \hat g_k(n) = -\frac{k!}{(2\pi i n)^k} \qquad (n \ne 0) . $$
$k \ge 2$ ve $0 \le x \le 1$ için
$$ B_k(x) = -\frac{k!}{(2\pi i)^k} \sum_{n \ne 0} \frac{e^{2\pi i n x}}{n^k} $$ {#eq:ltwo-bernoulli-series}
serisi mutlak ve düzgün yakınsar.
:::

::: proof
$\theta = 2\pi x$ değişken değiştirmesi $\hat g_k(n) = \int_0^1 B_k(x) e^{-2\pi i n x} \, dx$ verir ve @eq:ltwo-bernoulli-polynomials gereğince $\hat g_k(0) = 0$'dır. $n \ne 0$ olsun ve kısmi integrasyon yapın:
$$ \hat g_k(n) = \Big[ \frac{B_k(x) e^{-2\pi i n x}}{-2\pi i n} \Big]_0^1 + \frac{k}{2\pi i n} \, \hat g_{k-1}(n) . $$
$k = 1$ için köşeli parantez $\frac{-1}{2\pi i n}$'dir ve $\hat g_0(n) = 0$'dır, dolayısıyla $\hat g_1(n) = -\frac{1}{2\pi i n}$ olur. $k \ge 2$ için $B_k(1) = B_k(0)$ olduğundan köşeli parantez sıfırdır ve $\hat g_k(n) = \frac{k}{2\pi i n} \hat g_{k-1}(n)$ olur. Tümevarım formülü verir. $k \ge 2$ için $g_k$ süreklidir ve $\sum_n |\hat g_k(n)| < \infty$'dur, dolayısıyla @thm:fser-absolute-convergence, @eq:ltwo-bernoulli-series eşitliğini verir.
:::

::: lean prop:ltwo-bernoulli
:::

@eq:ltwo-bernoulli-series içinde $x = 0$ koyun. $k \ge 3$ tek sayı ise $n$ ve $-n$ terimleri birbirini götürür, dolayısıyla @prop:laur-bernoulli önermesinin 3. maddesindeki gibi $B_k = 0$ olur. $k = 2m$ için $(2\pi i n)^{2m} = (-1)^m (2\pi n)^{2m}$'dir ve $\pm n$ terimleri eşittir. Demek ki şu olur:
$$ B_{2m} = (-1)^{m+1} \frac{2 \, (2m)!}{(2\pi)^{2m}} \, \zeta(2m) , \qquad \zeta(2m) = (-1)^{m+1} \frac{2^{2m-1} \pi^{2m}}{(2m)!} \, B_{2m} . $$
Bu, N5'in $\pi \cot \pi z$'nin basit kesirlerinden elde ettiği @eq:gz-zeta-even eşitliğidir. Orada @prop:gz-zeta-bernoulli, $\zeta(-n) = (-1)^n B_{n+1} / (n+1)$ değerlerini de verir. Burada çift sayılardaki değerler bir polinomun Fourier serisinden gelir. @fig:ltwo-bernoulli içindeki resim $g_k$ fonksiyonlarını gösteriyor. $k \ge 2$ için bunlar süreklidir ve katsayıları küçüktür; $g_1$ ise sıçraması olan bir testere dişidir.

::: figure fig:ltwo-bernoulli {fig=n8-ltwo-bernoulli width=0.8}
$k = 1, 2, 3, 4$ için, $[0, 2\pi)$ üzerinde $B_k(\theta / 2\pi)$'ye eşit olan $2\pi$ periyotlu $g_k$ Bernoulli fonksiyonları, $[-2\pi, 2\pi]$ üzerinde. $g_1$ fonksiyonu $2\pi$'nin katlarında $1$ kadar sıçrar. Öbürleri süreklidir; $g_2(0) = \frac16$ değeri $\frac{\zeta(2)}{\pi^2}$'ye, $g_4(0) = -\frac{1}{30}$ değeri $-\frac{3 \zeta(4)}{\pi^4}$'e eşittir.
:::

Formül, rasyonel sayılarla kesin aritmetiğe ve sonda $\pi$'nin bir kuvvetiyle tek bir çarpmaya dönüşür.

::: algorithm alg:ltwo-zeta (Bernoulli sayılarından çift sayılardaki zeta değerleri)
1. girdi: $k \ge 1$
2. $B_0, \dots, B_{2k}$ sayılarını, $B_0 = 1$ ve $m \ge 1$ için $\sum_{j=0}^{m} \binom{m+1}{j} B_j = 0$ eşitliklerinden kesin kesirler olarak hesaplayın
3. $(-1)^{k+1} 2^{2k-1} \pi^{2k} B_{2k} / (2k)!$ değerini döndürün
:::

```go file=examples/N8/parseval/parseval.go region=bernoulli
B := make([]*big.Rat, n+1)
B[0] = big.NewRat(1, 1)
for m := 1; m <= n; m++ {
    // binom(m+1, m) B_m = -sum_{j<m} binom(m+1, j) B_j, and binom(m+1, m) = m+1
    s := new(big.Rat)
    for j := 0; j < m; j++ {
        b := new(big.Rat).SetInt(new(big.Int).Binomial(int64(m+1), int64(j)))
        s.Add(s, b.Mul(b, B[j]))
    }
    B[m] = s.Quo(s.Neg(s), big.NewRat(int64(m+1), 1))
}
```

Program $B_6 = \frac{1}{42}$ ve $B_8 = -\frac{1}{30}$, sonra $\zeta(2) = 1.6449341$, $\zeta(4) = 1.0823232$, $\zeta(6) = \frac{\pi^6}{945} = 1.0173431$ ve $\zeta(8) = \frac{\pi^8}{9450}$ döndürür. Doğrudan toplamlar yavaş yakınsar. $\frac{\pi^2}{6} - \sum_{n \le N} \frac{1}{n^2}$ kuyruğu, integral testi gereğince (@eq:tech-tail-bounds) $\frac{1}{N+1}$ ile $\frac{1}{N}$ arasındadır. $N = 10$'da, @fig:res-basel içindeki gibi, $0.0952$'dir. N5, $\zeta(2)$'yi rezidülerle (@prop:res-basel) ve ayrıca $\sum_n \frac{1}{1 + n^2} = \pi \coth \pi \approx 3.1533$ toplamını ($b = 1$ ile @eq:res-sum-b) buldu. Bölüm 7 bu toplamı Poisson toplama formülüyle yeniden bulur.

::: check chk:ltwo-sums
1. $\zeta(6)$'yı $B_6 = \frac{1}{42}$'den hesaplayın.
2. @eq:ltwo-bernoulli-series eşitliğinin ispatı neden $k \ge 2$ olmasını gerektirir? $g_1$'in Fourier serisi $x = 0$'da ne verir?
3. $\sum_{n \ge 1} \frac{(-1)^n}{n^2}$ toplamını bulmak için @eq:ltwo-bernoulli-series içinde $x = \frac12$ ve $k = 2$ koyun.
:::
