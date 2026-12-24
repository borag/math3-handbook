---
title: Spektral ölçüleri hesaplama
source: content/N12-spectral-theory/03-bounded-spectral-theorem/08-spbd-computing.md
source_hash: "3e3056e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir vektörün spektral ölçüsü, $m_k = \langle x, A^k x \rangle = \int \lambda^k \, d\mu_x$ momentleriyle belirlenir, çünkü polinomlar $C(\sigma(A))$ içinde yoğundur. Momentler için yalnızca $A v$ çarpımları gerekir. $-\Delta$ ve $\delta_0$ için bunlar tam sayıdır.

::: algorithm alg:spbd-moments (Spektral bir ölçünün momentleri)
1. girdi: $A v$'yi hesaplamanın bir yolu, bir $x$ vektörü ve $k$ sayısı
2. $v = x$ alın
3. $j = 0, \dots, k$ için: $m_j = \langle x, v \rangle$ ve $v = A v$ alın
4. $m_0, \dots, m_k$ değerlerini döndürün
:::

```go file=examples/N12/spectralmeasure/spectralmeasure.go region=moments
for j := 0; j <= k; j++ {
    m[j] = u[l] // <delta_0, A^j delta_0>
    for i := 1; i < 2*l; i++ {
        v[i] = 2*u[i] - u[i-1] - u[i+1] // (A u)(n) = 2u(n) - u(n-1) - u(n+1)
    }
    u, v = v, u
}
```

$A^j \delta_0$ vektörünün desteği $[-j, j]$ içindedir, dolayısıyla $2k + 3$ elemanlı bir pencere kesindir; elemanları en çok $4^j$'dir, dolayısıyla $k \le 30$ için 64 bitlik tam sayılar kesindir. Çıktı $1, 2, 6, 20, 70, 252, \dots$, yani $\binom{2k}{k}$ merkezî binom sayılarıdır. Nedenini görmek için, $S$ kaydırmasıyla $A = 2 - S - S^{-1} = -S^{-1} (1 - S)^2$ yazın. O zaman $A^k = (-1)^k S^{-k} (1 - S)^{2k}$ olur ve $S^0$'ın katsayısı, $S^k$'nin $(1 - S)^{2k}$ içindeki $(-1)^k \binom{2k}{k}$ katsayısının $(-1)^k$ ile çarpımıdır. Demek ki şu geçerlidir:
$$ \int_0^4 \lambda^k \, \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} = \binom{2k}{k} . $$ {#eq:spbd-central-binomial}
Testler bunu $k \le 30$ için kontrol eder. Yine de momentler, bir ölçüyü geri bulmanın kötü bir yoludur: bir ölçüyü momentlerine götüren dönüşüm kötü koşulludur ve $(m_{i+j})$ Hankel matrislerinin koşul sayıları üstel olarak büyür. Lanczos süreci bunun yerine ortonormal vektörlerle çalışır.

## Lanczos süreci

$x, A x, A^2 x, \dots$ vektörlerine uygulanan Gram-Schmidt, ilk $j$ tanesi $\operatorname{span} \{x, \dots, A^{j-1} x\}$ Krylov alt uzayını geren $q_1, q_2, \dots$ ortonormal vektörlerini verir. $A$ öz-eşlenik olduğundan $i + 1 < j$ için $\langle q_i, A q_j \rangle = \langle A q_i, q_j \rangle = 0$'dır, çünkü $A q_i$, $q_1, \dots, q_{i+1}$'in gereni içindedir. Demek ki $A q_j$, yalnızca $q_{j-1}, q_j, q_{j+1}$'in bir bileşimidir:
$$ A q_j = \beta_{j-1} q_{j-1} + \alpha_j q_j + \beta_j q_{j+1} , $$ {#eq:spbd-three-term}
burada $\alpha_j = \langle q_j, A q_j \rangle$ gerçektir ve $\beta_j > 0$'dır. $Q_N = (q_1, \dots, q_N)$ ve köşegeninde $\alpha_1, \dots, \alpha_N$, köşegenin yanlarında $\beta_1, \dots, \beta_{N-1}$ olan üç köşegenli $J_N$ Jacobi matrisiyle bu şöyle yazılır:
$$ A Q_N = Q_N J_N + \beta_N q_{N+1} e_N^T . $$ {#eq:spbd-lanczos-matrix}
$q_j$'ler, @sec:spbd-multiplication kısmındaki $\mathcal{H}_x$ devirli alt uzayının ortonormal bir tabanıdır ve $A$'nın $\mathcal{H}_x$'e kısıtlaması bu tabanda sonsuz Jacobi matrisidir.

::: algorithm alg:spbd-lanczos (Tam yeniden ortogonalleştirmeyle Lanczos süreci)
1. girdi: $A v$'yi hesaplamanın bir yolu, bir $x \ne 0$ vektörü ve $N$ adım sayısı
2. $q_1 = x / \lVert x \rVert$ alın
3. $j = 1, \dots, N$ için: $w = A q_j$ ve $\alpha_j = \langle q_j, w \rangle$ alın; $w$'den $q_1, \dots, q_j$ boyunca bileşenlerini iki kez çıkarın; $j < N$ ise $\beta_j = \lVert w \rVert$ alın, $\beta_j = 0$ ise çöküşle durun ve $q_{j+1} = w / \beta_j$ alın
4. $\alpha_1, \dots, \alpha_N$ ve $\beta_1, \dots, \beta_{N-1}$ değerlerini döndürün
:::

```go file=examples/N12/spectralmeasure/spectralmeasure.go region=lanczos
for j := 0; j < n; j++ {
    q = append(q, append([]float64(nil), v...))
    a(v, w) // w = A q_j
    alpha = append(alpha, dot(v, w))
    // subtract from w its components along q_1, ..., q_j, twice (full Gram-Schmidt);
    // in exact arithmetic this leaves A q_j - alpha_j q_j - beta_{j-1} q_{j-1}
    for pass := 0; pass < 2; pass++ {
        for _, p := range q {
            c := dot(p, w)
            for i := range w {
                w[i] -= c * p[i]
            }
        }
    }
    if j == n-1 {
        break
    }
    b := norm(w)
    if b < 1e-13*math.Max(1, math.Abs(alpha[j])) {
        return alpha, beta, ErrBreakdown
    }
    beta = append(beta, b)
    for i := range v {
        v[i] = w[i] / b
    }
}
```

Kesin aritmetikte yalnızca $q_{j-1}$ ve $q_j$'nin çıkarılması gerekir. Kayan noktada $q_j$'ler o zaman ortogonalliklerini yitirir ve $J_N$'de, zaten yakınsamış özdeğerlerin kopyaları ortaya çıkar. Önceki bütün vektörleri iki kez çıkarmak $O(N^2)$ iç çarpıma mal olur ve onları yuvarlama hatası düzeyinde ortonormal tutar. Çöküş, $\mathcal{H}_x$'in boyutunun $j$ olması, dolayısıyla $\mu_x$'in $j$ atomu olması demektir.

::: proposition prop:spbd-gauss-quadrature (Lanczos süreci Gauss kuralını verir)
$\lVert x \rVert = 1$ olsun ve $N$ adım çöküş olmadan çalışsın. O zaman derecesi en çok $2N - 1$ olan her $p$ polinomu için
$$ \langle x, p(A) x \rangle = \langle e_1, p(J_N) e_1 \rangle = \sum_{k=1}^{N} w_k \, p(\theta_k) $$ {#eq:spbd-gauss}
olur. Burada $\theta_k$, $J_N$'nin özdeğerleri ve $w_k = |v_k(1)|^2$, onun $v_k$ birim özvektörlerinin birinci bileşenlerinin kareleridir.
:::

::: proof
$r_N = A q_N - \alpha_N q_N - \beta_{N-1} q_{N-1}$ olsun. O zaman $A Q_N = Q_N J_N + r_N e_N^T$ olur ve $r_N$, $q_1, \dots, q_N$'ye ortogonaldir. $r_N \ne 0$ ise bu, $\beta_N q_{N+1}$'dir. $r_N = 0$ ise Krylov alt uzayı $A$ altında değişmezdir ve aşağıdaki akıl yürütme olduğu gibi geçerlidir. Önce, $j \le N - 1$ için $A^j x = Q_N J_N^j e_1$'dir. $x = q_1$ olduğundan bu $j = 0$ için geçerlidir. $j \le N - 2$ için geçerliyse $A^{j+1} x = Q_N J_N^{j+1} e_1 + r_N e_N^T J_N^j e_1$ olur ve $e_N^T J_N^j e_1 = 0$'dır, çünkü $J_N^j$'nin köşegene $j$'den daha uzak yerlerde sıfırdan farklı elemanı yoktur. $j = N - 1$ ile aynı hesap, bir $c$ sayısı için $A^N x = Q_N J_N^N e_1 + c \, r_N$ verir. Şimdi $a \le N - 1$ ve $b \le N$ olsun. $Q_N^* Q_N = I$ ve $r_N$, $Q_N$'nin görüntüsüne ortogonal olduğundan şu geçerlidir:
$$ \langle x, A^{a+b} x \rangle = \langle A^a x, A^b x \rangle = \langle Q_N J_N^a e_1, Q_N J_N^b e_1 \rangle = \langle e_1, J_N^{a+b} e_1 \rangle . $$
$2N - 1$'den büyük olmayan her derece böyle bir $a + b$'dir. @eq:spbd-gauss içindeki ikinci eşitlik $J_N = \sum_k \theta_k v_k v_k^T$'dir.
:::

Demek ki $\theta_k$ düğümleri ve $w_k$ ağırlıkları, Golub ve Welsch'in önerdiği gibi $J_N$'den hesaplanan, $\mu_x$'in Gauss kuralıdır [@golub1969]. Kural, ilk $2N$ momenti $\mu_x$'inkilerle aynı olan $N$ atomlu ayrık bir ölçüdür; spektral ölçünün sonlu bir biçimidir.

::: example ex:spbd-lanczos-laplacian
$-\Delta$ ve $\delta_0$ için $q_1 = \delta_0$ ve $A q_1 = 2 \delta_0 - (\delta_1 + \delta_{-1})$'dir, dolayısıyla $\alpha_1 = 2$, $\beta_1 = \sqrt 2$ ve $q_2 = -(\delta_1 + \delta_{-1}) / \sqrt 2$ olur. Böyle sürdürülürse $j \ge 2$ için $q_j = (-1)^{j-1} (\delta_{j-1} + \delta_{1-j}) / \sqrt 2$, $\alpha_j = 2$ ve $\beta_j = 1$ olur. $J_N$'nin özdeğerleri, ağırlıkları $\frac1N$ olan $2 - 2 \cos \frac{(2k - 1)\pi}{2N}$ düğümleridir; bu, arksinüs yasası için Gauss-Chebyshev kuralıdır (@fig:spbd-quadrature). Testler $N = 5, 10, 20$ için bu düğümleri ve ağırlıkları $10^{-12}$ yakınlıkla ve kuralın $k < 2N$ için $\binom{2k}{k}$'yi $10^{-12}$ göreli hatayla verdiğini kontrol eder.
:::

::: figure fig:spbd-quadrature {fig=n12-spbd-quadrature width=0.95}
$-\Delta$ ve $\delta_0$ için Lanczos sürecinin $N = 5$, $10$ ve $20$ adımdan sonraki Gauss düğümleri, arksinüs yoğunluğunun altında üç satırda. Her düğüm $\frac1N$ ağırlığını taşır ve düğümler, yoğunluğun yaptığı gibi, $0$ ve $4$'e doğru sıkışır.
:::

::: pitfall
$w_k$ ağırlıkları, $\mu_x$'in birtakım kümelere verdiği kütleler değildir. Kural, $\mu_x$'in dağılım fonksiyonunun değerleriyle değil, $2N - 1$ dereceye kadar momentleriyle uyuşur. Arksinüs yasası için kuralın $\lambda \mapsto \mu_x((-\infty, \lambda])$ fonksiyonu, basamaklarının yüksekliği $\frac1N$ olan bir merdivendir ve gerçek fonksiyona ancak $O(\frac1N)$ farkıyla yakındır.
:::

::: check chk:spbd-computing
1. $A = \operatorname{diag}(1, 2, 3)$ ve $x = (1, 1, 1) / \sqrt 3$ için $\alpha_1$ ve $\beta_1$'i bulun.
2. $A = \operatorname{diag}(1, 1, 2)$ ve $x = (1, 1, 1)$ için Lanczos süreci kaç adımdan sonra çöker?
:::
