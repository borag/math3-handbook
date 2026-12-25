---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/04-singular-integrals/exercises.md
source_hash: "75b2eb6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hcz-block {level=1}
Doğru üzerinde $f = 1_{[0, 1]}$'in $\alpha = \frac18$ yüksekliğindeki ayrışımını bulun.
:::

::: exercise exr:hcz-mean-zero {level=1}
Düzlemdeki şu çekirdeklerin hangilerinin birim çember üzerindeki ortalaması $0$'dır: $\frac{x_1}{|x|^3}$, $\frac{x_1^2}{|x|^4}$, $\frac{x_1^2 x_2}{|x|^5}$, $\frac{x_1^4 - x_2^4}{|x|^6}$? Ötekileri $\frac{1}{|x|^2}$'nin hangi katı düzeltir?
:::

::: exercise exr:hcz-r1r2 {level=1}
$R_1 R_2$'nin $\mathbb{R}^n$ üzerindeki sembolünü ve düzlemdeki çekirdeğini bulun.
:::

::: exercise exr:hcz-scaling {level=1}
$1 < p, q < \infty$ olsun. $T$, $K(rx) = r^{-n} K(x)$ olan bir çekirdeğin tekil integrali olsun ve kompakt destekli bütün $f \in C^1(\mathbb{R}^n)$ için $\lVert Tf \rVert_q \le C \lVert f \rVert_p$ olduğunu varsayalım. $p = q$ ya da $T = 0$ olduğunu gösterin.
:::

::: exercise exr:hcz-gradient {level=2}
$k \in C^1(\mathbb{R}^n \setminus \{0\})$, $|k(x)| \le A |x|^{-n}$ ve $|\nabla k(x)| \le A |x|^{-n-1}$'i sağlasın. $k(x - y)$'nin $2^{n+1} A$ ve $\delta = 1$ sabitleriyle bir Calderón-Zygmund çekirdeği olduğunu gösterin. Demek ki Hörmander koşulunu sağlar.
:::

::: exercise exr:hcz-riesz-lower {level=2}
$1 < p < \infty$ olsun. $f \in L^p(\mathbb{R}^n)$ için, $n$'ye bağlı olmayan bir sabitle, $\lVert f \rVert_p \le C_p \sum_{j=1}^n \lVert R_j f \rVert_p$ olduğunu gösterin.
:::

::: exercise exr:hcz-ball {level=2}
$B$ düzlemde birim yuvar olsun. $R_1 1_B$'nin sınırlı olmadığını gösterin.
:::

::: exercise exr:hcz-not-l1 {level=2}
$f \in L^1(\mathbb{R}^n)$, $f \ge 0$ ve $\int f \, dx > 0$ olsun. $R_1 f$'nin $L^1(\mathbb{R}^n)$'de olmadığını gösterin. $R_1 f$'yi $0$'dan uzakta, bir koni içinde $|x|^{-n}$ ile karşılaştırın.
:::

::: exercise exr:hcz-cauchy-riemann {level=2}
$1 < p < \infty$ olsun. $u \in \mathcal{S}(\mathbb{R}^2)$ ve $j = 1, 2$ için $\lVert \partial_j u \rVert_p \le C_p \lVert \partial_1 u + i \partial_2 u \rVert_p$ olduğunu gösterin.
:::

::: exercise exr:hcz-l2 {level=3}
@lem:hcz-l2 lemmasını Kısım 4.4'teki yoldan ispatlayın.
:::

::: exercise exr:hcz-riesz-rotation {level=3}
@prop:hcz-riesz-rotation önermesini ispatlayın.
:::

::: exercise exr:hcz-sequence {level=3}
1. $K$, @eq:hcz-size, @eq:hcz-smooth ve @eq:hcz-cancel koşullarını sağlasın. Bütün $f \in L^p$ ve $1 < p < \infty$ için $T_{\varepsilon_k} f$'nin $L^p$'de yakınsadığı bir $\varepsilon_k \to 0$ dizisinin bulunduğunu gösterin.
2. $s > 0$ ile $K(x) = |x|^{-n+is}$ olsun. $\varepsilon_k = e^{-2\pi k/s}$'nin böyle bir dizi olduğunu gösterin. Limitini $\varepsilon_k' = e^{-(2\pi k + \psi)/s}$ için olan limitle karşılaştırın.
:::

::: exercise exr:hcz-holder {level=3}
$T$, @cor:hcz-pointwise sonucundaki gibi, $A$ ve $\delta$ sabitleriyle alınsın ve $0 < a < \delta$ olsun. $f$ kompakt destekli olsun ve bütün $x$ ve $y$ için $|f(x) - f(y)| \le |x - y|^a$ olsun. Sıfır ölçülü bir küme üzerinde bir değişiklikten sonra $|Tf(x) - Tf(w)| \le C |x - w|^a$ olduğunu gösterin; burada $C$ yalnızca $n$, $A$, $\delta$ ve $a$'ya bağlıdır.
:::

::: exercise exr:hcz-doubling {level=3}
$\mu \ne 0$, $\mathbb{R}^n$ üzerinde, bütün $Q$ küpleri için $\mu(2Q) \le A \mu(Q)$ olan bir Radon ölçüsü olsun; burada $2Q$'nun merkezi aynıdır ve kenarı iki katıdır. $f \in L^1(\mu)$ ve $\alpha > 0$ olsun. $\mu$ ölçüsü için, @thm:hcz-decomposition teoreminin 1-3. maddelerindeki gibi bir $f = g + \sum_k b_k$ ayrışımı bulun. $2^n$'nin yerini hangi sabit alır?
:::

::: exercise exr:hcz-dini {level=4 source=calderonzygmund1952}
$\Omega$, $S^{n-1}$ üzerinde sürekli ve ortalaması $0$ olsun, $w(t)$, $|\theta - \theta'| \le t$ için $|\Omega(\theta) - \Omega(\theta')|$'nün en büyük değeri olsun ve $\int_0^1 w(t) \frac{dt}{t} < \infty$ olduğunu varsayalım. Calderón ve Zygmund bu çekirdekler için $L^p$ üzerinde sınırları, zayıf sınırı ve hemen her yerde yakınsaklığı ispatladı. İki sınırı ispatlayın.
:::

::: exercise exr:hcz-llogl {level=4 source=calderonzygmund1956}
$n \ge 2$ olsun. $\Omega$ çift fonksiyon olsun, ortalaması $0$ olsun ve $\int |\Omega| \log(2 + |\Omega|) \, d\sigma < \infty$ olsun. Hiçbir pürüzsüzlük verilmiyor.

1. @eq:hcz-symbol formülünün sınırlı bir $m$ verdiğini ve $T_{\varepsilon,R} f$ kesilmelerinin $L^2$'de, çarpanı $m$ olan $T$ operatörüne yakınsadığını gösterin.
2. Makale, $R_j T$'nin, $\Omega_j$ tek fonksiyon ve integrallenebilir olmak üzere bir $\Omega_j(x / |x|) |x|^{-n}$ çekirdeği olduğunu gösterir. Bunu $1 < p < \infty$ için $T$'yi $L^p$ üzerinde sınırlamak için kullanın.
:::

::: exercise exr:hcz-compute {level=2 compute=true}
Simit üzerinde $s = \sin^2 \pi x_1 + \sin^2 \pi x_2$ olsun. $f_\varepsilon$, $(\varepsilon^2 + s)^{-2}$'den ortalaması çıkarılarak elde edilen fonksiyon ve $h_\varepsilon = \frac{\sin 2\pi x_1 \, \sin 2\pi x_2}{\varepsilon^2 + s}$ olsun. $\Delta u = f_\varepsilon$ ya da $\Delta u = h_\varepsilon$ olsun. $p = 1.1$, $2$, $8$ ve $\varepsilon = 0.4$, $0.2$, $0.1$ için $\lVert \partial_1 \partial_2 u \rVert_p / \lVert \Delta u \rVert_p$'yi hesaplayın. $p = 2$ için hangi sınır geçerlidir? @ex:hcz-endpoints ile karşılaştırın.
:::

::: exercise exr:hcz-lean {level=3 lean=true}
$a_j \ge 0$ rasyonel sayılarından bir tablo verilmiştir. Lean'de, uzunluğu $2^m$ olan bir bloğun içinde, ortalaması $\alpha$'nın üstünde olan en büyük dyadik blokları bulan özyinelemeli bir fonksiyon yazın. Her ortalamanın $\alpha$'nın üstünde olduğunu, bloğun tümü üzerindeki ortalama en çok $\alpha$ ise en çok $2\alpha$ olduğunu ve blokların dışında $a_j \le \alpha$ olduğunu ispatlayın. Onu @ex:hcz-one-cube üzerinde test edin.
:::

::: lean exr:hcz-lean
:::

## Konuşalım

- İntegrali $0$ olan bir kötü parçanın $T$ için neden mutlak değerinden daha kolay olduğunu bir arkadaşınıza açıklayın.
- Tartışın: $K$ üzerindeki üç koşulun her biri nerede devreye girer ve onsuz ne bozulur?
- Dönmeler yöntemini düzlemdeki doğruların bir çizimiyle öğretin. Neden tek fonksiyon olan bir çekirdek gerektirir?
- Proje: Kısım 4.9'un programını, simit üzerinde $\Delta u = f$'yi çözecek biçimde değiştirin ve sıçraması olan bir $f$ fonksiyonu için $u$'yu ve ikinci türevlerini çizin.
