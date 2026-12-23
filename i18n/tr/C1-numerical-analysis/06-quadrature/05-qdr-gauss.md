---
title: Gauss kuadratürü
source: content/C1-numerical-analysis/06-quadrature/05-qdr-gauss.md
source_hash: "09194210"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ düğümlü, interpolasyona dayalı bir kuralın, düğümler ne olursa olsun, kesinlik derecesi en az $n - 1$'dir. Newton-Cotes kuralları düğümleri sabitler ve yalnızca ağırlıkları seçer. Düğümler de serbest olursa seçilecek $2n$ sayı vardır ve $2n$ tane $1, x, \dots, x^{2n - 1}$ tek terimlisi için kesinlik umulabilir. $[-1, 1]$ üzerinde $n = 1$ için $2 f(0)$ orta nokta kuralı $1$ ve $x$ için kesindir. $n = 2$ için $w_1 + w_2 = 2$, $w_1 x_1 + w_2 x_2 = 0$, $w_1 x_1^{2} + w_2 x_2^{2} = \frac{2}{3}$, $w_1 x_1^{3} + w_2 x_2^{3} = 0$ denklemlerinin çözümü $w_1 = w_2 = 1$, $x_{1,2} = \mp 1/\sqrt{3}$'tür. Gauss 1814'te düğümlerin her zaman bir ortogonal polinomun kökleri olduğunu gördü.

## Kural

$\omega \ge 0$, $[a, b]$ üzerinde $\int_a^b \omega > 0$ olan bir ağırlık fonksiyonu olsun ve $I(f) = \int_a^b \omega f$ olsun. $w_j$ sayıları kuralın ağırlıklarıdır. $\langle f, g \rangle = \int_a^b \omega f g$ iç çarpımının, @def:bap-orthogonal-polynomials içindeki monik ortogonal polinomları $p_0, p_1, \dots$ vardır. @prop:bap-zeros-real gereğince $p_n$'nin kökleri gerçek ve basittir, ayrıca $(a, b)$ içinde yer alır.

::: definition def:qdr-gauss (Gauss kuralı)
$\omega$ ağırlığı için $n$ düğümlü Gauss kuralı, düğümleri $x_1, \dots, x_n$, $p_n$'nin kökleri olan interpolasyona dayalı kuraldır (@prop:qdr-interpolatory). Gauss kurallarıyla integral almaya **Gauss kuadratürü** (Gaussian quadrature) denir. $[-1, 1]$ üzerinde $\omega = 1$ için, yani $p_n$ Legendre polinomu $P_n$'nin bir katı olduğunda, buna Gauss-Legendre kuadratürü denir.
:::

::: lean def:qdr-gauss
:::

::: theorem thm:qdr-gauss-exact (Gauss kurallarının kesinliği)
$n$ düğümlü Gauss kuralı, derecesi en çok $2n - 1$ olan her polinom için kesindir.
:::

::: proof
$\deg q \le 2n - 1$ olsun. $p_n$'ye bölün: $q = s \, p_n + r$, burada $\deg s \le n - 1$ ve $\deg r \le n - 1$. O zaman $\int \omega s p_n = \langle s, p_n \rangle = 0$ olur, çünkü $p_n$ daha düşük dereceli bütün polinomlara ortogonaldir. Böylece $I(q) = I(r)$ bulunur. Düğümlerde $p_n(x_j) = 0$ olduğundan $Q_n(q) = Q_n(r)$ olur. Kural $n$ düğümlü, interpolasyona dayalı bir kuraldır, bu yüzden $r$ için kesindir ve $Q_n(q) = Q_n(r) = I(r) = I(q)$ olur.
:::

::: lean thm:qdr-gauss-exact
:::

$n$ düğümlü hiçbir kural derecesi $2n$ olan bütün polinomlar için kesin değildir: kuralı $\prod_j (x - x_j)^{2}$ üzerine uygulayın; bu, @exr:qdr-no-degree-2n alıştırmasında yapılır. Yani Gauss kurallarının derecesi mümkün olan en yüksek derecedir.

::: proposition prop:qdr-gauss-weights-positive (Pozitif ağırlıklar)
Bir Gauss kuralının ağırlıkları pozitiftir ve $\sum_j w_j = \int_a^b \omega$ olur.
:::

::: proof
$\ell_j^{2}$ polinomunun derecesi $2n - 2$'dir, bu yüzden kural onun için kesindir: $\int \omega \ell_j^{2} = \sum_i w_i \ell_j(x_i)^{2} = w_j$. Sol taraf pozitiftir, çünkü $\ell_j^{2} \ge 0$ ve hiçbir aralıkta sıfır değildir. Toplam, kuralın $f = 1$ üzerine uygulanmasıdır.
:::

::: lean prop:qdr-gauss-weights-positive
:::

Böylece $\sum_j \lvert w_j \rvert = \int \omega$ olur ve kural, @sec:qdr-interpolatory içindeki Newton-Cotes kurallarının aksine, $f$ değerlerindeki hataları hiçbir zaman büyütmez. $n = 3$ için Gauss-Legendre düğümleri $0, \pm \sqrt{3/5}$ ve ağırlıkları $\frac{8}{9}, \frac{5}{9}, \frac{5}{9}$'dur. $\int_{-1}^{1} e^{x}$ için $n = 2$ ve $3$ olan kuralların hataları $7.7 \cdot 10^{-3}$ ve $6.5 \cdot 10^{-5}$'tir. Üç değerli Simpson kuralının hatası ise $1.2 \cdot 10^{-2}$'dir.

İkinci bir örnek: $[-1, 1]$ üzerinde $\omega(x) = (1 - x^{2})^{-1/2}$ için ortogonal polinomlar, @def:bap-chebyshev-t içindeki Chebyshev polinomları $T_n$'dir. Düğümler $\cos((2j - 1)\pi/(2n))$ ve bütün ağırlıklar $\pi/n$'dir. Bu Gauss-Chebyshev kuralı, $x = \cos \theta$ değişken değiştirmesinden sonra $\int_0^\pi F(\theta) \, d\theta$ için orta nokta kuralıdır.

## Hata ve yakınsama

::: theorem thm:qdr-gauss-error (Gauss kurallarının hatası) {lean="none: the proof needs Hermite interpolation and its error, which Mathlib does not have"}
$f \in C^{2n}[a, b]$ olsun ve $\ell(x) = \prod_{j = 1}^{n} (x - x_j)$ olsun. Öyle bir $\xi \in [a, b]$ vardır ki
$$ I(f) - Q_n(f) = \frac{f^{(2n)}(\xi)}{(2n)!} \int_a^b \omega(x) \, \ell(x)^{2} \, dx . $$ {#eq:qdr-gauss-error}
:::

::: proof
$H$, @thm:itp-hermite içindeki, derecesi en çok $2n - 1$ olan ve $H(x_j) = f(x_j)$, $H'(x_j) = f'(x_j)$ koşullarını sağlayan Hermite interpolasyon polinomu olsun. Kural yalnızca düğümlerdeki değerleri kullanır, bu yüzden $Q_n(f) = Q_n(H)$ olur ve @thm:qdr-gauss-exact gereğince $Q_n(H) = I(H)$ olur. Böylece $I(f) - Q_n(f) = \int \omega (f - H)$ bulunur. @eq:itp-hermite-error gereğince, $n + 1$ yerine $n$ düğüm alınarak, $g(x) = f^{(2n)}(\xi_x)/(2n)!$ için $f(x) - H(x) = g(x) \ell(x)^{2}$ olur. Yani $g$, $m = \min f^{(2n)}/(2n)!$ ile $M = \max f^{(2n)}/(2n)!$ arasındadır. $\omega \ell^{2} \ge 0$ olduğundan hata $m \int \omega \ell^{2}$ ile $M \int \omega \ell^{2}$ arasındadır. Sürekli $f^{(2n)}$ için ara değer teoremine göre hata, bir $\xi$ için $f^{(2n)}(\xi)/(2n)! \cdot \int \omega \ell^{2}$'ye eşittir.
:::

Gauss-Legendre için $\int_{-1}^{1} \ell^{2} = \frac{2^{2n + 1} (n!)^{4}}{(2n + 1) ((2n)!)^{2}}$ olur [@davis1984]. Bu değer $n = 1$ için $\frac{2}{3}$, $n = 2$ için $\frac{8}{45}$'tir. Yani iki noktalı kuralın hatası $f^{(4)}(\xi)/135$'tir. Bu, Simpson kuralının $f^{(4)}(\xi)/90$ hatasından küçüktür ve bir değer daha az kullanır.

Hata formülü $2n$ türev ister. Pozitiflik ise hiç türev istemeden yakınsama verir.

::: theorem thm:qdr-gauss-convergence (Gauss kurallarının yakınsaması) {lean="none: the proof needs the best uniform approximation by polynomials, which Mathlib does not have"}
$[a, b]$ sınırlı olsun ve $f$ bu aralıkta sürekli olsun. O zaman
$$ \lvert I(f) - Q_n(f) \rvert \le 2 \Bigl( \int_a^b \omega \Bigr) E_{2n - 1}(f) , $$ {#eq:qdr-gauss-convergence}
Burada $E_{2n - 1}(f)$, derecesi en çok $2n - 1$ olan polinomlarla yapılan en iyi düzgün yaklaşımın hatasıdır. Dolayısıyla $n \to \infty$ iken $Q_n(f) \to I(f)$ olur.
:::

::: proof
$q$, derecesi en çok $2n - 1$ olan bir en iyi yaklaşım olsun. @thm:qdr-gauss-exact gereğince $I(f) - Q_n(f) = I(f - q) - Q_n(f - q)$ olur. Burada $\lvert I(f - q) \rvert \le \int \omega \cdot E_{2n - 1}(f)$ ve @prop:qdr-gauss-weights-positive gereğince $\lvert Q_n(f - q) \rvert \le \sum_j w_j E_{2n - 1}(f) = \int \omega \cdot E_{2n - 1}(f)$ olur. Weierstrass yaklaşım teoremine göre $E_{2n - 1}(f) \to 0$ olur.
:::

Bölüm 4 ile birlikte bu, yakınsama hızlarını verir. $f$, $E_\rho$ Bernstein elipsinin içinde analitikse ve orada $\lvert f \rvert \le M$ ise, @thm:bap-analytic-decay $E_{2n - 1}(f)$ için $2M \rho^{1 - 2n}/(\rho - 1)$ sınırını verir. Bu yüzden Gauss-Legendre hatası en çok $8 M \rho^{1 - 2n}/(\rho - 1)$'dir. $2n$ üssü, $2n - 1$ derecesinin ödülüdür. Kutupları $\pm i/4$ olan ve bu yüzden $\rho = 1.28$ olan $1/(1 + 16x^{2})$ için hata, eklenen her düğümde yaklaşık $\rho^{2} = 1.64$ sayısına bölünür.

## Düğümlerin ve ağırlıkların hesaplanması

@fig:qdr-gauss-nodes, $n = 2$ ile $10$ arasındaki Gauss-Legendre düğümlerini gösterir. Düğümler, Chebyshev noktaları gibi uçlara yakın yerde toplanır.

::: figure fig:qdr-gauss-nodes {fig=c1-qdr-gauss-nodes width=0.95}
$[-1, 1]$ üzerinde $n = 2$ (üstte) ile $n = 10$ (altta) için Gauss-Legendre kurallarının düğümleri; $n = 5$ vurgu renginde. Ardışık kuralların düğümleri iç içe geçer ve $\pm 1$'e doğru yığılır, buradaki aralık $n^{-2}$ mertebesindedir.
:::

Birkaç yüz düğüm için $P_n$ üzerinde Newton yöntemi basit ve hızlıdır. Go fonksiyonu, $i$. kök için $\cos(\pi(i + \frac{3}{4})/(n + \frac{1}{2}))$ yaklaşımından başlar, $P_n$'yi @eq:bap-legendre indirgeme bağıntısıyla hesaplar ve $P_n'$ değerini $P_n'(z) = n(z P_n(z) - P_{n - 1}(z))/(z^{2} - 1)$ eşitliğinden alır. Ağırlıklar $w_i = 2/((1 - x_i^{2}) P_n'(x_i)^{2})$'dir [@davis1984].

```go file=examples/C1/quad/quad.go region=gauss-legendre
x, w = make([]float64, n), make([]float64, n)
for i := 0; i < (n+1)/2; i++ {
    z := math.Cos(math.Pi * (float64(i) + 0.75) / (float64(n) + 0.5))
    var dp float64
    for it := 0; it < 100; it++ {
        p0, p1 := 1.0, z // P_0 and P_1 at z
        for k := 1; k < n; k++ {
            p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
        }
        dp = float64(n) * (z*p1 - p0) / (z*z - 1) // P_n'(z) from P_n and P_(n-1)
        dz := p1 / dp
        z -= dz
        if math.Abs(dz) < 1e-16 {
            break
        }
    }
    p0, p1 := 1.0, z // evaluate once more at the final z for the weight
    for k := 1; k < n; k++ {
        p0, p1 = p1, (float64(2*k+1)*z*p1-float64(k)*p0)/float64(k+1)
    }
    dp = float64(n) * (z*p1 - p0) / (z*z - 1)
    x[i], x[n-1-i] = z, -z
    w[i] = 2 / ((1 - z*z) * dp * dp)
    w[n-1-i] = w[i]
}
return x, w
```

Go testi, $n = 5$ için düğümleri tablolarla $10^{-15}$ hassasiyetle karşılaştırır. Genel ağırlıklar için üç terimli indirgeme bağıntısı daha temiz bir yöntem verir.

::: proposition prop:qdr-golub-welsch (Golub-Welsch) {lean="none: Mathlib has no orthogonal polynomials for a general weight and no Gauss rules"}
Monik ortogonal polinomlar, $\alpha_k$ ve $\beta_k > 0$ sayılarıyla @eq:bap-three-term bağıntısını sağlasın. $J_n$, köşegeni $\alpha_0, \dots, \alpha_{n - 1}$ ve köşegen dışı elemanları $\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$ olan simetrik üç köşegenli matris olsun. O zaman $n$ düğümlü Gauss kuralının düğümleri $J_n$'nin özdeğerleridir. $v^{(j)}$, $x_j$ için birim özvektörse ağırlık $w_j = \bigl( \int \omega \bigr) (v^{(j)}_1)^{2}$ olur.
:::

::: proof
Düğümlerle ilgili ifadeyi ispatlıyoruz, ağırlıkları @exr:qdr-golub-welsch-weights ispatlar. $\pi_k = p_k/\lVert p_k \rVert$ ortonormal polinomlar olsun. @eq:bap-three-term ve $\lVert p_k \rVert^{2} = \beta_k \lVert p_{k - 1} \rVert^{2}$ eşitliğinden şunu buluruz:
$$ x \pi_k(x) = \sqrt{\beta_{k + 1}} \, \pi_{k + 1}(x) + \alpha_k \pi_k(x) + \sqrt{\beta_k} \, \pi_{k - 1}(x) , $$
Burada $\pi_{-1} = 0$'dır. $k = 0, \dots, n - 1$ için bu denklemler, $\pi(x) = (\pi_0(x), \dots, \pi_{n - 1}(x))^{T}$ olmak üzere $x \pi(x) = J_n \pi(x) + \sqrt{\beta_n} \, \pi_n(x) e_n$ der. $\pi_n$'nin bir $x_j$ kökünde son terim düşer ve $J_n \pi(x_j) = x_j \pi(x_j)$ olur. $\pi(x_j)$ vektörü sıfır değildir, çünkü ilk elemanı $\pi_0 \ne 0$ sabitidir. Böylece birbirinden farklı $n$ düğümün her biri $n \times n$ boyutlu $J_n$ matrisinin bir özdeğeridir ve bunlar onun bütün özdeğerleridir.
:::

Legendre için $\alpha_k = 0$ ve $\beta_k = k^{2}/(4k^{2} - 1)$ olur. Bu yüzden $n = 2$ için matrisin elemanları $0$ ve $1/\sqrt{3}$'tür ve özdeğerleri $\pm 1/\sqrt{3}$'tür. Simetrik üç köşegenli özdeğer problemi, Bölüm 9'daki yöntemlerle $O(n^{2})$ işleme mal olur ve indirgeme bağıntısı bilinen her ağırlık için çalışır.

Yakınsama teoremi için bir karşı örnek: $[0, 1]$ üzerinde $f(x) = x^{-1/2} \cos x$ fonksiyonu $0$'da sürekli değildir ve Gauss-Legendre yalnızca $1/n$ gibi yakınsar (@fig:qdr-singular). $x = t^{2}$ değişken değiştirmesiyle $\int_0^1 2 \cos t^{2} \, dt$ elde edilir ve bu durumda 8 düğüm 14 basamak verir.

::: figure fig:qdr-singular {fig=c1-qdr-singular width=0.95}
$\int_0^1 x^{-1/2} \cos x \, dx = 1.8090484758$ için $n$ düğümlü Gauss-Legendre hatası (siyah); $1/n$ gibi azalır, $n = 2$'de $0.35$'ten $n = 128$'de $6.8 \cdot 10^{-3}$'e iner. $x = t^{2}$ değişken değiştirmesinden sonra aynı integral $\int_0^1 2 \cos t^{2} \, dt$ olur (vurgulu) ve hata $n = 8$'de $4.4 \cdot 10^{-14}$'tür.
:::

::: pitfall pit:qdr-gauss-not-nested
$n$ ve $2n$ düğümlü Gauss kurallarının düğümlerinin, belki $0$ dışında, ortak noktası yoktur. Hatasını $Q_n$ ile $Q_{2n}$'yi karşılaştırarak kestiren bir program, ilk kuralın $n$ değerini çöpe atar. @sec:qdr-adaptive içindeki Gauss-Kronrod kuralları ya da @sec:qdr-clenshaw-curtis içindeki Clenshaw-Curtis kuralları gibi iç içe aileler bu değerleri yeniden kullanır.
:::

::: check chk:qdr-gauss
1. Gauss-Legendre kuralını $[-1, 1]$ aralığından $[a, b]$ aralığına dönüştürün: düğümler ve ağırlıklar nedir?
2. Bir Gauss kuralının düğümleri neden $(a, b)$ içinde olmalıdır ve bu, $f(x) = x^{-1/2} \cos x$ için neden önemlidir?
3. $\beta_1 = \frac{1}{3}$ ve $\beta_2 = \frac{4}{15}$ kullanarak $n = 3$ için Legendre Jacobi matrisinin özdeğerlerini bulun.
:::
