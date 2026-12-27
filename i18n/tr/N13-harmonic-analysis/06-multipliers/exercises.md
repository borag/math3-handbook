---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/06-multipliers/exercises.md
source_hash: "3026d19e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hml-symbols {level=1}
Düzlemdeki şu sembollerin hangileri Mikhlin'in @eq:hml-mikhlin koşulunu sağlar: $\frac{\xi_1}{|\xi|}$, $\frac{1}{1 + |\xi|^2}$, $\sin \xi_1$, $\operatorname{sgn} \xi_1$, $\cos(\log |\xi|)$? Hangileri bütün $1 < p < \infty$ için $L^p$ çarpanıdır?
:::

::: exercise exr:hml-translation {level=1}
$a \in \mathbb{R}^n$, $a \ne 0$ olsun. $e^{2\pi i a \cdot \xi}$, $\cos(2\pi a \cdot \xi)$ ve $\sin(2\pi a \cdot \xi)$'nin $1 \le p \le \infty$ için $\mathcal{M}_p(\mathbb{R}^n)$'deki normlarını bulun.
:::

::: exercise exr:hml-fejer {level=1}
$S_N$, çember üzerindeki bir Fourier serisinin $N$ mertebeli kısmi toplamı ve $\sigma_N$, $S_0, \dots, S_{N-1}$'in ortalaması olsun. $\mathbb{R}$ üzerinde, tam sayılarda sürekli olan ve oradaki değerleri $S_N$ ve $\sigma_N$'nin çarpanları olan fonksiyonlar bulun. $L^p(\mathbb{T})$ üzerinde hangi sınırlar çıkar?
:::

::: exercise exr:hml-resolvent {level=1}
$n \ge 2$ olan $\mathbb{R}^n$ üzerinde $\partial_1 \partial_2 (I - \Delta)^{-1}$'in sembolünü ve $p = 2$ için normunu bulun. Hangi $p$'ler için bir çarpandır?
:::

::: exercise exr:hml-rules {level=2}
@prop:hml-rules önermesinin 1, 2, 4 ve 5 numaralı kurallarını ispatlayın.
:::

::: exercise exr:hml-between {level=2}
$1 \le p \le \infty$, $p \ne 2$ olsun ve $q$, $p$ ile $2$ arasında olsun. Şunu gösterin:
$$ \lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_\infty^{1 - \theta} \lVert m \rVert_{\mathcal{M}_p}^\theta , \qquad \theta = \frac{|\frac1q - \frac12|}{|\frac1p - \frac12|} , $$
ve @prop:hml-rules önermesinin 3. kuralını ispatlayın.
:::

::: exercise exr:hml-one {level=2}
@prop:hml-one önermesini ispatlayın.
:::

::: exercise exr:hml-mixed {level=2}
$1 < p < \infty$ ve $n \ge 2$ olsun. $u \in \mathcal{S}(\mathbb{R}^n)$ için, $C_p$, $n$'ye bağlı olmamak üzere, $\lVert \partial_1 \partial_2 u \rVert_p \le C_p (\lVert \partial_1^2 u \rVert_p + \lVert \partial_2^2 u \rVert_p)$ olduğunu gösterin.
:::

::: exercise exr:hml-homogeneous {level=2}
$m$, $\mathbb{R}^n \setminus \{0\}$ üzerinde pürüzsüz olsun ve $t > 0$ için $m(t\xi) = m(\xi)$ olsun. $1 < p < \infty$ için $m \in \mathcal{M}_p$ olduğunu gösterin. $m \in \mathcal{M}_1$ olmasının yalnızca $m$ sabitse mümkün olduğunu gösterin.
:::

::: exercise exr:hml-chirp {level=3}
@prop:hml-chirp önermesini ispatlayın.
:::

::: exercise exr:hml-imaginary {level=3}
1. @eq:hml-imaginary eşitsizliğini ispatlayın.
2. $k = [\frac n2] + 1$, $1 < p < \infty$ ve $\varepsilon > 0$ olsun. $C$, $s$'ye bağlı olmamak üzere, $\lVert \, |\xi|^{is} \rVert_{\mathcal{M}_p} \le C (1 + |s|)^{2k |\frac1p - \frac12| + \varepsilon}$ olduğunu gösterin.
:::

::: exercise exr:hml-l1 {level=3}
$n \ge 2$ olsun. Bütün $u \in \mathcal{S}(\mathbb{R}^n)$'ler için $\lVert \partial_1^2 u \rVert_1 \le C \lVert \Delta u \rVert_1$ olan hiçbir $C$ sabitinin bulunmadığını gösterin.
:::

::: exercise exr:hml-heat {level=3}
$1 < p < \infty$ ve $\kappa > 0$ olsun. $u \in \mathcal{S}(\mathbb{R}^n \times \mathbb{R})$ ve $1 \le i, j \le n$ için şunu gösterin:
$$ \lVert \partial_t u \rVert_p + \kappa \lVert \partial_i \partial_j u \rVert_p \le C \lVert \partial_t u - \kappa \Delta u \rVert_p , $$
burada $C$ yalnızca $p$ ve $n$'ye bağlıdır.
:::

::: exercise exr:hml-boxes {level=3}
$1 < p < \infty$ ve $f \in L^p(\mathbb{T}^n)$ olsun.

1. $N \in \mathbb{N}^n$ için $S_N f$, $\hat f(k) e_k$'nin, bütün $i$'ler için $|k_i| \le N_i$ olan bütün $k$'ler üzerinden toplamı olsun. $\min_i N_i \to \infty$ iken $L^p$'de $S_N f \to f$ olduğunu gösterin.
2. $P$, düzlemde, $0$'ın bir iç noktası olduğu, kompakt ve dışbükey bir çokgen olsun ve $n = 2$ olsun. $k \in RP$ üzerinden toplamların $R \to \infty$ iken $L^p$'de $f$'ye yakınsadığını gösterin.
:::

::: exercise exr:hml-sharp {level=4 source=hormander1960}
$\chi \ne 0$, $\mathbb{R}^n \setminus \{0\}$'da kompakt destekli, pürüzsüz bir fonksiyon olsun ve $t \ge 1$ için $m_t(\xi) = e^{it|\xi|^2} \chi(\xi)$ olsun.

1. $t$'den bağımsız bir $c > 0$ ile $\lVert m_t \rVert_{\mathcal{M}_p} \ge c \, t^{n |\frac1p - \frac12|}$ olduğunu gösterin.
2. Bütün $|\beta| \le k$ için @eq:hml-mikhlin koşulunun, bütün $1 < p < \infty$ için $\lVert m \rVert_{\mathcal{M}_p} \le C_{p,n} A$ olmasını gerektirdiğini varsayın. $k \ge \frac n2$ olduğunu gösterin. Bu, $[\frac n2] + 1$ sayısının olabilecek en iyi sayı olduğunu hangi $n$'ler için gösterir?
:::

::: exercise exr:hml-subspace {level=4 source=deleeuw1965}
$1 < p < \infty$ olsun ve $m \in \mathcal{M}_p(\mathbb{R}^n \times \mathbb{R}^l)$ sınırlı ve hemen her $\xi \in \mathbb{R}^n$ için $(\xi, 0)$'da sürekli olsun.

1. $m_0(\xi) = m(\xi, 0)$'ın, $\lVert m_0 \rVert_{\mathcal{M}_p} \le \lVert m \rVert_{\mathcal{M}_p}$ ile, $\mathcal{M}_p(\mathbb{R}^n)$'de olduğunu gösterin.
2. Bir $p$ için birim diskin gösterge fonksiyonunun $\mathcal{M}_p(\mathbb{R}^2)$'de olmadığını varsayın. $\mathbb{R}^n$, $n \ge 3$, uzayının birim yuvarı için ne çıkar?
:::

::: exercise exr:hml-compute {level=2 compute=true}
@alg:hml-lower-bound algoritmasını düzlemdeki kare ve disk için, $p = 4$, $6$, $8$ ve $N = 2$, $4$, $8$ için $20$ adımla çalıştırın. $M > 2pN$ seçin. Kare için hangi üst sınırları biliyorsunuz? Sonuçların hangileri birim diskin gösterge fonksiyonunun normu için alt sınırlardır?
:::

::: exercise exr:hml-lean {level=2 lean=true}
Mathlib'de Schwartz fonksiyonları üzerindeki $T_g$ operatörü `SchwartzMap.fourierMultiplierCLM` olarak vardır. Yavaş artan iki sembol için $T_g T_h = T_{gh}$ olduğunu ve $T_g$ ile $T_h$'nin birbiriyle değişmeli olduğunu Lean'de ispatlayın.
:::

::: lean exr:hml-lean
:::

## Konuşalım

- Bir arkadaşınıza $e^{i\xi^2}$'nin, pürüzsüz olduğu hâlde, neden bir sıçramadan daha kötü olduğunu açıklayın.
- Tartışın: Mikhlin teoreminin ispatında türev sayısı hangi yerlerde kullanılır?
- Gerçek sayı doğrusundan çembere giden yolu $1$ mertebeli kısmi toplamla öğretin. Kesim neden tam sayılardan kaçınmalıdır?
- Proje: programı, $k$ kenarlı düzgün bir çokgenle kesecek biçimde değiştirin ve büyüyen $k$ için sonuçları diskinkilerle karşılaştırın.
