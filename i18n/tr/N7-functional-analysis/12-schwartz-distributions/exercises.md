---
title: "Alıştırmalar"
source: content/N7-functional-analysis/12-schwartz-distributions/exercises.md
source_hash: "ec95494b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcvx-seminorm-examples {level=1}
Bunlardan hangileri $C^1[0, 1]$ üzerinde yarı normdur? Yarı normlardan hangileri normdur?

1. $|f(0)| + |f'(0)|$.
2. $\sup |f'|$.
3. $|f(0)|^2$.
4. $\big| \int_0^1 f(x) \, dx \big|$.
:::

::: exercise exr:lcvx-jump {level=1}
$a_1 < \dots < a_k$ olsun; $a_0 = -\infty$ ve $a_{k+1} = \infty$ diyelim. $g$, $\mathbb{R}$ üzerinde, her $(a_i, a_{i+1})$ açık aralığına kısıtlaması aralığın kapanışı (iki uçta kapalı bir yarı doğru) üzerinde bir $C^1$ fonksiyonuna genişleyen bir fonksiyon olsun. $\{ g' \}$, $x \ne a_i$ için tanımlanan noktasal türev olsun. Şunu gösterin:
$$ g' = \{ g' \} + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \delta_{a_i} . $$
$g(x) = (x + 1) \, \mathbf{1}_{[0, 1]}(x)$'in türevini hesaplayın.
:::

::: exercise exr:lcvx-max {level=1}
$\mathbb{R}$ üzerinde $\max(x, 0)$'ın birinci, ikinci ve üçüncü türevlerini distribüsyon olarak hesaplayın.
:::

::: exercise exr:lcvx-delta-support {level=1}
1. $\delta_a$'nın, $\delta'$'nün ve $H$'nin desteklerini bulun.
2. $x \delta' = - \delta$ olduğunu gösterin. Demek ki $u$'nun desteği üzerinde sıfır olan pürüzsüz bir $a$ fonksiyonu $a u = 0$ vermek zorunda değildir.
:::

::: exercise exr:lcvx-pv-derivative {level=2}
$\mathbb{R}$ üzerindeki her $\varphi$ test fonksiyonu için şunu gösterin:
$$ \Big\langle \Big( \operatorname{pv} \frac1x \Big)' , \varphi \Big\rangle = - \lim_{\varepsilon \to 0} \Big( \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{2 \varphi(0)}{\varepsilon} \Big) = - \int_0^\infty \frac{\varphi(x) + \varphi(-x) - 2 \varphi(0)}{x^2} \, dx . $$
:::

::: exercise exr:lcvx-x-pv {level=2}
$x \operatorname{pv} \frac1x = 1$ olduğunu gösterin. Her $c$ sabiti için $u = \operatorname{pv} \frac1x + c \, \delta$'nın da $x u = 1$'i çözdüğünü gösterin.
:::

::: exercise exr:lcvx-delta-prime-order {level=2}
$\delta'$'nün mertebesinin tam olarak $1$ olduğunu gösterin.
:::

::: exercise exr:lcvx-approx-identity {level=2}
1. $\int g = 1$ olan bir $g \in L^1(\mathbb{R})$ alın ve $g_\varepsilon(x) = g(x/\varepsilon)/\varepsilon$ olsun. $\varepsilon \to 0$ iken $g_\varepsilon \to \delta$ olduğunu gösterin. Buradan @fig:lcvx-delta içindeki Gauss fonksiyonlarının limitini çıkarın.
2. $n^2 \big( \mathbf{1}_{[-1/n, 0]} - \mathbf{1}_{[0, 1/n]} \big) \to \delta'$ olduğunu gösterin.
:::

::: exercise exr:lcvx-smooth-no-norm {level=2}
$C^\infty[0, 1]$ üzerinde hiçbir normun, Kısım 12.1'in $q_k$ normlarının topolojisini vermediğini gösterin.
:::

::: exercise exr:lcvx-constant {level=2}
$u \in \mathcal{D}'(\mathbb{R})$ ve $u' = 0$ olsun. $u$'nun sabit bir fonksiyon olduğunu gösterin. İpucu: $\int \theta = 1$ olan bir $\theta$ test fonksiyonunu sabitleyin ve integrali $0$ olan bir test fonksiyonunun, bir test fonksiyonunun türevi olduğunu gösterin.
:::

::: exercise exr:lcvx-smooth-complete {level=3}
$q_k$ normlarıyla $C^\infty[0, 1]$'in tam olduğunu, dolayısıyla bir Fréchet uzayı olduğunu gösterin.
:::

::: exercise exr:lcvx-density-c1 {level=3}
$C^1_0(\mathbb{R})$, $|x| \to \infty$ iken $g(x) \to 0$ ve $g'(x) \to 0$ olan $C^1$ fonksiyonları $g$'lerin, $\sup |g| + \sup |g'|$ normuyla alınan uzayı olsun. $C_c^\infty(\mathbb{R})$'nin $C^1_0(\mathbb{R})$ içinde yoğun olduğunu gösterin.
:::

::: exercise exr:lcvx-heat {level=3}
Noktaları $(t, x)$ olan $\mathbb{R}^2$ üzerinde $E(t, x) = H(t) \, (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$ olsun. $E$'nin yerel integrallenebilir olduğunu ve $(\partial_t - \partial_x^2) E = \delta$ olduğunu gösterin.
:::

::: exercise exr:lcvx-x-power {level=3}
$k \ge 1$ olsun. $u \in \mathcal{D}'(\mathbb{R})$'nin $x^k u = 0$ eşitliğini, ancak ve ancak bazı $c_j$ sabitleri için $u = \sum_{j < k} c_j \, \delta^{(j)}$ ise sağladığını gösterin.
:::

::: exercise exr:lcvx-schwartz1950 {level=4 source=schwartz1950}
$u \in \mathcal{D}'(\mathbb{R})$ olsun ve $I$ sınırlı bir açık aralık olsun. $\mathbb{R}$ üzerinde sürekli bir $G$ fonksiyonu ve bir $N$ tam sayısı bulunduğunu ve bunlarla $I$ üzerinde $u = G^{(N)}$, yani desteği $I$ içinde olan her $\varphi$ için $\langle u, \varphi \rangle = (-1)^N \int G \varphi^{(N)} \, dx$ olduğunu gösterin. İpucu: $p_m(\varphi)$'yi $\int |\varphi^{(m+1)}|$ ile sınırlayın ve Hahn-Banach teoremini ve $L^1$'in dualini kullanın.
:::

::: exercise exr:lcvx-malgrange1956 {level=4 source=malgrange1956}
$a_j$'ler karmaşık olmak üzere $P(z) = z^k + a_{k-1} z^{k-1} + \dots + a_0$ ve $D = d/dx$ olsun.

1. $\lambda \in \mathbb{C}$ için $(D - \lambda)(H e^{\lambda x}) = \delta$ olduğunu gösterin.
2. $y$, $y(0) = \dots = y^{(k-2)}(0) = 0$ ve $y^{(k-1)}(0) = 1$ ile $P(D) y = 0$'ın çözümü olsun. $P(D)(H y) = \delta$ olduğunu gösterin.
3. $P$'nin $\lambda_1, \dots, \lambda_k$ kökleri birbirinden farklıysa $y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$ olduğunu gösterin.
4. $D^2 + 1$'in bir temel çözümünü bulun.
:::

::: exercise exr:lcvx-rates {level=2 compute=true}
$\psi$, $\mathbb{R}$ üzerindeki tümsek, $a_n = n \int_0^{1/n} \psi(x) \, dx$ ve $b_n = \int x \psi(x) \sin(n x) \, dx$ olsun.

1. $n = 10$, $100$ ve $1000$ için $a_n - 1/e$'yi hesaplayın. $n^2 (a_n - 1/e)$'nin bir sabite yakın olduğunu gösterin, sabiti Taylor formülünden bulun ve $\log |a_n - 1/e|$'nin $\log n$'ye göre eğimini bulun.
2. $b_n$'de neden $\psi$ değil de $x \psi(x)$ kullanılıyor? $n = 20, 40, \dots, 640$ için $b_n$'yi ve $k_n = \log_2 |b_n / b_{2n}|$ sayılarını hesaplayın. $i \ge 0$ olmak üzere $n = 20 \cdot 2^i$ için $k_n$'lerin neden sınırlı olmadığını açıklayın.
:::

::: exercise exr:lcvx-lean {level=1 lean=true}
Mathlib ile Lean'de `p : Seminorm ℝ E`, gerçek bir `E` vektör uzayı üzerinde olsun. `p (x + y) ≤ p x + p y`'yi `map_add_le_add p x y` ile ispatlayın ve `p 0 = 0`'ı ispatlayın.
:::

::: lean exr:lcvx-lean
:::
