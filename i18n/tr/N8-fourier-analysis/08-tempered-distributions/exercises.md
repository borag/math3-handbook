---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/08-tempered-distributions/exercises.md
source_hash: "94361a2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tdis-delta-pairs {level=1}
$a > 0$ olsun. $\mathbb{R}$ üzerinde $\frac12(\delta_a + \delta_{-a})$, $\delta_a - \delta_{-a}$ ve $\delta_a'$'nün dönüşümlerini bulun.
:::

::: exercise exr:tdis-square {level=1}
$\mathbb{R}$ üzerinde $(x - 1)^2$'nin dönüşümünü bulun. Onu $e^{-\pi x^2}$ test fonksiyonunda kontrol edin.
:::

::: exercise exr:tdis-sign {level=1}
Tanımdan, $\mathcal{S}'(\mathbb{R})$'de $|x|' = \operatorname{sgn}$ ve $|x|'' = 2\delta$ olduğunu gösterin. $|x|$'in $U$ dönüşümünün $\xi^2 U = -\frac{1}{2\pi^2}$ eşitliğini sağladığını çıkarın.
:::

::: exercise exr:tdis-not-tempered {level=2}
1. $e^x \cos(e^x)$'in, sınırlı bir fonksiyonun türevi olarak, $\mathbb{R}$ üzerinde bir ılımlı distribüsyon tanımladığını gösterin.
2. $\sum_{k \ge 1} k^5 \delta_k$'nin ılımlı olduğunu, $\sum_{k \ge 1} e^k \delta_k$ distribüsyonunun ise ılımlı olmadığını gösterin.
:::

::: exercise exr:tdis-cos {level=2}
$a > 0$ olsun. $\mathbb{R}$ üzerinde $\cos 2\pi a x$, $\cos^2 2\pi a x$ ve $\operatorname{sgn}(x) \cos 2\pi a x$'in dönüşümlerini bulun.
:::

::: exercise exr:tdis-pv {level=2}
$\operatorname{pv} \frac1x$'in dönüşümünü işaret fonksiyonunu kullanmadan bulun. $0 < \varepsilon < R$ için $\int_{\varepsilon \le |x| \le R} \frac{\hat \varphi(x)}{x} \, dx$'i $\int m_{\varepsilon, R}(\xi) \varphi(\xi) \, d\xi$ olarak yazın ve Dirichlet integralini (@prop:res-dirichlet-integral) kullanın.
:::

::: exercise exr:tdis-delta-h {level=2}
$m \ge 0$ olmak üzere $\delta^{(m)}$ ve $\operatorname{pv} \frac1x$ hangi $s$'ler için $H^s(\mathbb{R})$'dedir? $\operatorname{sgn}$'nin hiçbir $H^s(\mathbb{R})$'de olmadığını gösterin.
:::

::: exercise exr:tdis-division {level=2}
1. $T \in \mathcal{S}'(\mathbb{R})$ ve $xT = 0$ olsun. Bir $c$ sabiti için $T = c \, \delta$ olduğunu gösterin.
2. $xT = 1$ olan bütün $T \in \mathcal{S}'(\mathbb{R})$'leri bulun. Bunların hangileri tek distribüsyondur?
3. $\operatorname{sgn}$'nin dönüşümünü $\operatorname{sgn}' = 2\delta$'dan çıkarın.
:::

::: exercise exr:tdis-chirp {level=2}
$\operatorname{Re} z > 0$ için $e^{-\pi z x^2}$'nin dönüşümü, gerçek kısmı pozitif olan kökle, $z^{-1/2} e^{-\pi \xi^2 / z}$'dir. Bunu $z > 0$ durumundan ispatlayın ve $z \to -i$ alarak $e^{i\pi x^2}$'nin dönüşümünün $e^{i\pi/4} e^{-i\pi \xi^2}$ olduğunu gösterin.
:::

::: exercise exr:tdis-isomorphism {level=3}
1. $T \in \mathcal{S}'(\mathbb{R}^n)$ olsun. $\mathcal{S}'(\mathbb{R}^n)$'de $f_j \to T$ olan $f_j \in C_c^\infty(\mathbb{R}^n)$ fonksiyonları bulun.
2. $\mathcal{S}'(\mathbb{R}^n)$'den kendi içine, $C_c^\infty(\mathbb{R}^n)$ üzerinde integralle verilen biricik zayıf-yıldız sürekli dönüşümün $T \mapsto \hat T$ olduğunu gösterin.
:::

::: exercise exr:tdis-l2-restriction {level=3}
@thm:tdis-l2-restriction teoreminin, @thm:plch-schwartz teoremini kullanan, ama @thm:plch-plancherel teoremini kullanmayan ikinci bir ispatını verin. Önce $T \in \mathcal{S}'(\mathbb{R}^n)$'nin ancak ve ancak bütün $\varphi \in \mathcal{S}(\mathbb{R}^n)$'ler için $|T(\varphi)| \le C \lVert \varphi \rVert_2$ ise bir $f \in L^2(\mathbb{R}^n)$ fonksiyonu olduğunu ve en küçük $C$'nin $\lVert f \rVert_2$ olduğunu gösterin.
:::

::: exercise exr:tdis-comb {level=3}
$\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$ olduğunu Poisson toplama formülü olmadan ispatlayın.

1. $T \in \mathcal{S}'(\mathbb{R})$ için $T(\cdot - 1) = T$ ve $e^{2\pi i x} T = T$ olsun. $T = c \, \delta_{\mathbb{Z}}$ olduğunu gösterin.
2. $\hat \delta_{\mathbb{Z}}$'nin iki özelliği de taşıdığını gösterin ve $c$'yi bir Gauss fonksiyonuyla bulun.
:::

::: exercise exr:tdis-sobolev-embedding {level=3}
1. $0 < \sigma < 1$ ve $s = \frac n2 + \sigma$ olsun. $f \in H^s(\mathbb{R}^n)$ için $|f(x) - f(y)| \le C |x - y|^\sigma \lVert f \rVert_{H^s}$ olduğunu gösterin.
2. $\hat T(\xi) = \frac{(1 + |\xi|^2)^{-n/2}}{\log(2 + |\xi|^2)}$ olsun. $T \in H^{n/2}(\mathbb{R}^n)$ olduğunu ve $T$'nin sınırlı bir fonksiyon olmadığını gösterin.
:::

::: exercise exr:tdis-liouville {level=3}
$T \in \mathcal{S}'(\mathbb{R}^n)$ ve $\Delta T = 0$ olsun. $T$'nin bir polinom olduğunu gösterin. $\mathbb{R}^n$ üzerinde sınırlı bir harmonik fonksiyonun sabit olduğunu çıkarın.
:::

::: exercise exr:tdis-schwartz-structure {level=4 source=schwartz1950}
@thm:tdis-structure teoremini $\mathbb{R}$ üzerinde ispatlayın. $|T(\varphi)| \le C q_N(\varphi)$ olsun.

1. $|T(\varphi)| \le C' \sum_{j \le N + 1} \int (1 + |x|)^N |\varphi^{(j)}(x)| \, dx$ olduğunu gösterin.
2. $|g_j(x)| \le C''(1 + |x|)^N$ olan ölçülebilir $g_j$'lerle $T = \sum_{j \le N + 1} g_j^{(j)}$ olduğunu çıkarın.
3. $T$'yi, polinom hızıyla büyüyen sürekli bir fonksiyonun tek bir türevi olarak yazın.
:::

::: exercise exr:tdis-bochner {level=4 source=bochner1932}
Bochner, distribüsyonlardan önce, polinom hızıyla büyüyen fonksiyonlara dönüşümler verdi. $\int_{\mathbb{R}} \frac{|f(x)|}{1 + x^2} \, dx < \infty$ olsun ve $E$ şöyle tanımlansın:
$$ E(\xi) = \int_{\mathbb{R}} f(x) \, \frac{e^{-2\pi i x \xi} - \ell(x, \xi)}{(-2\pi i x)^2} \, dx , \qquad \ell(x, \xi) = \begin{cases} 1 - 2\pi i x \xi , & |x| \le 1 , \\ 0 , & |x| > 1 . \end{cases} $$
$E$'nin, $|E(\xi)| \le C(1 + \xi^2)$ olan sürekli bir fonksiyon olduğunu ve $\mathcal{S}'(\mathbb{R})$'de $\hat f = E''$ olduğunu gösterin. $f = 1$ için $E$'yi, derecesi $1$ olan bir polinom farkıyla bulun.
:::

::: exercise exr:tdis-delta-compute {level=2 compute=true}
$|x| < 1$ için $b(x) = e^{1 - 1/(1 - x^2)}$, başka yerlerde $b(x) = 0$ olsun. $N = 4, 8, 16, 32$ için $\sum_{|k| \le N} e^{2\pi i k x}$'in $b$ ile eşleşmesini hesaplayın. Limit nedir ve büyük $N$ için hata neden $\frac1N$'nin her kuvvetinden daha küçüktür?
:::

::: exercise exr:tdis-lean {level=2 lean=true}
$\mathbb{R}$ üzerinde $0$'daki deltanın dönüşümünün, ılımlı distribüsyon olarak, Lebesgue ölçüsü olduğunu Lean'de ifade edin. Bunu Mathlib'den ispatlayın.
:::

## Konuşalım

- Bir arkadaşınıza, test fonksiyonlarının sınıfı büyüdüğünde fonksiyonellerin sınıfının neden küçüldüğünü açıklayın. $e^x$'i ve Gauss fonksiyonunu kullanın.
- Grubunuzla tartışın: saf bir dalganın tek bir frekansı vardır, bir delta ise bütün frekansları eşit miktarda içerir. Hangi ılımlı distribüsyonlar bu ikisinin arasındadır?
- Ana düşünceyi kendi sözlerinizle öğretin: bir nesneyi, yalnızca onu test ettiğimiz fonksiyonu değiştirerek nasıl dönüştürebiliriz?
- Proje: $\sum_{|k| \le N} e^{2\pi i k x}$ kısmi toplamlarını ve bunların $N$ üzerinden ortalamalarını, yani Bölüm 2'nin Fejér çekirdeklerini çizin. İkisini de gösterin ve her resmin hangi yakınsamayı gösterdiğini açıklayın.
