---
title: Sınırlı bellek
source: content/C4-optimization/08-newton-quasi-newton/05-qnwt-lbfgs.md
source_hash: "96af52f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ değeri $10^4$ ile $10^8$ arasında olduğunda, BFGS yönteminin yoğun $H_k$ matrisi belleğe sığmaz ya da adım başına $O(n^2)$ işi fazla gelir. Sınırlı bellekli yöntem bunun yerine birkaç vektör tutar.

::: definition def:qnwt-lbfgs (L-BFGS)
$m \ge 1$ bellek olsun. Son $m$ tane $(s_i, y_i)$, $i = k-m, \dots, k-1$ çiftini tutan ve $p_k = -H_k \nabla f(x_k)$ adımını atan yönteme **L-BFGS** denir. Burada $H_k$, $H_k^0 = \gamma_k I$ matrisine bu çiftlerle, en eskiden başlayarak uygulanan BFGS güncellemelerinin @eq:qnwt-bfgs-h sonucudur ve
$$ \gamma_k = \frac{s_{k-1}^{\mathsf T} y_{k-1}}{y_{k-1}^{\mathsf T} y_{k-1}} . $$ {#eq:qnwt-gamma}
$H_k$ matrisi hiçbir zaman oluşturulmaz.
:::

::: lean def:qnwt-lbfgs
:::

Yöntem Nocedal'a aittir [@nocedal1980]. $\gamma_k$ sayısı, son adım boyunca ters eğriliği kestirir [@nocedal2006, denklem (7.20)]. Her $H_k$ yeniden $\gamma_k I$ matrisinden başlar, bu yüzden $m$ adımdan eski çiftlerin bilgisi kaybolur.

## İki döngülü indirgeme

::: proposition prop:qnwt-two-loop (İki döngülü indirgeme) {lean="none: the proof that the two loops give the product needs a long induction on the stored pairs"}
$s_i^{\mathsf T} y_i > 0$ olan, en eskiden başlayarak sıralanmış $(s_i, y_i)$, $i = 1, \dots, m$ çiftleri verilsin. $\sigma_i = 1/(y_i^{\mathsf T} s_i)$ olsun ve $H$, $\gamma I$ matrisine bu çiftlerle bu sırada uygulanan güncellemelerin @eq:qnwt-bfgs-h sonucu olsun. $g \in \mathbb{R}^n$ için $q_m = g$ alın ve $i = m, \dots, 1$ için şunları hesaplayın:
$$ a_i = \sigma_i s_i^{\mathsf T} q_i , \qquad q_{i-1} = q_i - a_i y_i . $$
Sonra $r_0 = \gamma q_0$ alın ve $i = 1, \dots, m$ için $r_i = r_{i-1} + (a_i - \sigma_i y_i^{\mathsf T} r_{i-1}) s_i$ hesaplayın. Bu durumda $r_m = H g$ olur. $\sigma_i$ sayıları saklanırsa özyineleme $4mn + n + 2m$ çarpma yapar.
:::

İspatın planı şöyledir. $V_i = I - \sigma_i y_i s_i^{\mathsf T}$ yazalım. Böylece $i$ çiftiyle güncelleme $H \mapsto V_i^{\mathsf T} H V_i + \sigma_i s_i s_i^{\mathsf T}$ olur. $m$ güncellemeyi açalım:
$$ H = V_m^{\mathsf T} \cdots V_1^{\mathsf T} (\gamma I) V_1 \cdots V_m + \sum_{i=1}^m \sigma_i V_m^{\mathsf T} \cdots V_{i+1}^{\mathsf T} s_i s_i^{\mathsf T} V_{i+1} \cdots V_m . $$
$V_i q = q - (\sigma_i s_i^{\mathsf T} q) y_i$ olduğundan ilk döngü $q_{i-1} = V_i \cdots V_m g$ değerini hesaplar ve $a_i$, $i$ numaralı terimin $\sigma_i s_i^{\mathsf T} V_{i+1} \cdots V_m g$ çarpanıdır. $V_i^{\mathsf T} r = r - (\sigma_i y_i^{\mathsf T} r) s_i$ olduğundan ikinci döngü $r_i = V_i^{\mathsf T} r_{i-1} + a_i s_i$ değerini oluşturur. Çarpanları içten dışa doğru uygular ve her terimi sırası gelince ekler. Her döngü adımı $2n + 1$ çarpma, ölçekleme ise $n$ çarpma yapar. Ayrıntılar için @exr:qnwt-two-loop-proof alıştırmasına bakın. `TestTwoLoop`, özyinelemeyi $\mathbb{R}^3$ içinde $\gamma I$ matrisinin üç açık güncellemesiyle karşılaştırır ve $10^{-12}$ düzeyinde uyum bulur.

::: algorithm alg:qnwt-lbfgs (L-BFGS) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, bir başlangıç noktası $x_0$, bellek $m$ ve bir tolerans $\varepsilon$.
1. $x = x_0$ ve $g = \nabla f(x)$ olsun; henüz saklanan çift yoktur
2. $\lVert g \rVert \ge \varepsilon$ olduğu sürece:
3. | $r = H g$ değerini @prop:qnwt-two-loop ile hesaplayın, $\gamma$ için @eq:qnwt-gamma kullanın (çift yoksa $\gamma = 1$), sonra $p = -r$ olsun
4. | $t$ değerini $c_1 = 10^{-4}$ ve $c_2 = 0.9$ ile @alg:qnwt-wolfe-search kullanarak bulun
5. | $s = tp$, $x = x + s$, $y = \nabla f(x) - g$ ve $g = \nabla f(x)$ olsun
6. | $(s, y)$ çiftini saklayın; $m$ çiftten çok saklanıyorsa en eskisini atın
7. $x$ değerini döndürün
:::

Algoritmanın 3. satırını `TwoLoop` fonksiyonu yapar. $\sigma_i$ değerini saklamak yerine $y_i^{\mathsf T} s_i$ değerini her döngüde yeniden hesaplar:

```go file=examples/C4/newton/newton.go region=two-loop
q := append([]float64(nil), g...)
m := len(S)
a := make([]float64, m)
for i := m - 1; i >= 0; i-- { // newest pair first
    a[i] = convex.Dot(S[i], q) / convex.Dot(Y[i], S[i])
    q = axpy(q, -a[i], Y[i])
}
gamma := 1.0
if m > 0 {
    gamma = convex.Dot(S[m-1], Y[m-1]) / convex.Dot(Y[m-1], Y[m-1])
}
r := axpy(make([]float64, len(q)), gamma, q) // r = H_0 q
// oldest pair first
for i := 0; i < m; i++ {
    b := convex.Dot(Y[i], r) / convex.Dot(Y[i], S[i])
    r = axpy(r, a[i]-b, S[i])
}
return r
```

Wolfe koşulları gereğince her yeni çift için $s^{\mathsf T} y > 0$ olur. Bu yüzden @prop:qnwt-bfgs-positive gereğince her $H_k$ pozitif tanımlıdır ve her $p_k$ bir [[descent-direction|iniş yönü]] olur.

## Büyük bir problem

Ridge düzenlileştirmeli lojistik regresyonu ele alın:
$$ f(w) = \frac{1}{N} \sum_{i=1}^N \log \big( 1 + e^{-b_i a_i^{\mathsf T} w} \big) + \frac{\lambda}{2} \lVert w \rVert^2 $$
Burada $N = 2000$ tane $a_i \in \mathbb{R}^n$ örneği, $n = 10\,000$ özellik, her örnekte $20$ sıfırdan farklı eleman, $b_i = \pm 1$ etiketleri ve $\lambda = 10^{-3}$ vardır. $w = 0$ noktasından $\lVert \nabla f \rVert < 10^{-6}$ olana kadar, $m = 3$, $10$ ve $30$ belleğiyle L-BFGS sırasıyla $74$, $59$ ve $49$ adım, ayrıca $151$, $124$ ve $103$ kez $f$ ve $\nabla f$ değeri ister. Üçü de $f = 0.3039082522$ değerine ulaşır. Geri izlemeli gradyan inişi $6988$ adım ister (`TestLBFGSLogistic`).

$m = 30$ ile L-BFGS, $2mn = 600\,000$ sayı saklar. BFGS yönteminin yoğun $H$ matrisi için bu sayı $10^8$'dir. Daha büyük bellek adımları azaltır ama her adım daha pahalıdır. Olağan seçim, $m$'nin $3$ ile $20$ arasında olmasıdır [@nocedal2006, Kısım 7.2].

L-BFGS, orta ve büyük boyutlu pürüzsüz problemler için varsayılan yöntemdir. Yalnızca $f$ ve $\nabla f$ ister, adım başına $O(mn)$ maliyetlidir ve adımını doğru araması ile uyarlar. Nesterov yöntemi (@alg:nest-agd) $L$ sabitini ister ve doğru araması yoktur. L-BFGS için yalnızca doğrusal yakınsama ispatlanmıştır [@liu1989], ama uygulamada çoğu zaman çok daha hızlıdır (@fig:qnwt-rates). Pürüzsüz olmayan $f$ için ve kötü koşullanmış problemlerde başarısız olabilir.

::: figure fig:qnwt-rates {fig=c4-qnwt-rates width=0.8}
Rosenbrock fonksiyonunda $(-1.2, 1)$ noktasından başlayarak $\lVert \nabla f(x_k) \rVert$ değerinin $k$'ye göre grafiği, logaritmik ölçekte. Sönümlü Newton yöntemi $10^{-8}$ değerine $21$ adımda, BFGS $33$ adımda, $m = 5$ ile L-BFGS $36$ adımda ulaşır. Gradyan inişi $2435$. adıma kadar $10^{-2}$ üzerinde kalır.
:::

::: check chk:qnwt-lbfgs
@prop:qnwt-two-loop önermesini $m = 1$, $s_1 = (1, 0)$, $y_1 = (2, 1)$ ve $g = (1, 1)$ ile çalıştırın. $r_1 = H g$ olduğunu kontrol edin. Burada $H$, @eq:qnwt-gamma ile verilen $\gamma$ için @eq:qnwt-bfgs-h güncellemesinin $\gamma I$ matrisine uygulanmasıyla elde edilir.
:::
