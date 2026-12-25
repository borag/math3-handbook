---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/08-hardy-spaces/exercises.md
source_hash: "6c13ac63"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hhs-which {level=1}
Doğru üzerindeki şu fonksiyonlardan hangileri $H^1$ atomudur? $f_1 = 1_{[0, 1)} - 1_{[1, 2)}$, $f_2(x) = \frac x2 \, 1_{[-1, 1]}(x)$, $f_3 = \frac12 \, 1_{[0, 1)}$, $f_4 = \frac14 (1_{[0, 1)} - 1_{[3, 4)})$.
:::

::: exercise exr:hhs-scaling {level=1}
$f \in H^1(\mathbb{R}^n)$, $r > 0$, $h \in \mathbb{R}^n$ ve $g(x) = f(rx - h)$ olsun. $\lVert g \rVert_{H^1} = r^{-n} \lVert f \rVert_{H^1}$ olduğunu ispatlayın.
:::

::: exercise exr:hhs-integral {level=1}
$f \in H^1(\mathbb{R}^n)$ için $\int f \, dx = 0$ olduğunu ispatlayın. Hangi $f \in H^1$ fonksiyonları $f \ge 0$'ı sağlar? $1_{[0, 2]} - c \, 1_{[0, 1]}$ hangi $c$'ler için $H^1(\mathbb{R})$'dedir?
:::

::: exercise exr:hhs-constant {level=1}
$f = 1_{[0, 1)} - 1_{[1, 2)}$ olsun. $cf$ hangi $c \in \mathbb{C}$'ler için bir atomdur? $\lVert f \rVert_{H^1} = 2$ olduğunu gösterin.
:::

::: exercise exr:hhs-bounded {level=2}
$f$ sınırlı, bir $Q$ küpünün dışında $0$ ve $\int f = 0$ olsun. $f \in H^1$ ve $\lVert f \rVert_{H^1} \le |Q| \, \lVert f \rVert_\infty$ olduğunu ispatlayın. $1_{[0, 1)} - 1_{[N, N+1)}$ için bu sınırı @ex:hhs-telescoping ile karşılaştırın.
:::

::: exercise exr:hhs-tail {level=2}
$x > e$ için $f(x) = \frac{1}{x \log^2 x}$, $[0, 1]$ üzerinde $f = -1$, başka yerde $f = 0$ olsun. $f \in L^1(\mathbb{R})$, $\int f = 0$ ve $f \notin H^1(\mathbb{R})$ olduğunu ispatlayın.
:::

::: exercise exr:hhs-fourier {level=2}
$f \in H^1(\mathbb{R}^n)$ için $\hat f$'nin sürekli olduğunu ve $\hat f(0) = 0$ olduğunu ispatlayın. $\xi_0 \ne 0$ için $\hat f(\xi_0) \ne 0$ olan bir $f \in H^1(\mathbb{R}^n)$ bulun.
:::

::: exercise exr:hhs-two-blocks {level=2}
$N \ge 1$ bir gerçek sayı olsun. $\lVert 1_{[0, 1)} - 1_{[N, N+1)} \rVert_{H^1} \le 2 + 2 \log_2 (N + 1)$ olduğunu ispatlayın.
:::

::: exercise exr:hhs-l2-atoms {level=2}
@prop:hhs-l2-atoms önermesini ispatlayın.
:::

::: exercise exr:hhs-hardy-inequality {level=3}
Hardy eşitsizliğini ispatlayın: $f \in H^1(\mathbb{R})$ için $\int_{\mathbb{R}} \frac{|\hat f(\xi)|}{|\xi|} \, d\xi \le (\pi + \sqrt2) \, \lVert f \rVert_{H^1}$'dir.
:::

::: exercise exr:hhs-llogl {level=3}
$f \in L^1(\mathbb{R}^n)$, bir yuvarın dışında $0$ ve $\int f = 0$ olsun ve $|f| \log^+ |f|$ integrallenebilir olsun. $f \in H^1(\mathbb{R}^n)$ olduğunu ispatlayın.
:::

::: exercise exr:hhs-positive {level=3}
$f \in H^1(\mathbb{R}^n)$ olsun ve bir $B_R(z)$ yuvarı üzerinde $f \ge 0$ olsun. Her $R' < R$ için $f \log^+ f$'nin $B_{R'}(z)$ üzerinde integrallenebilir olduğunu ispatlayın. $f$'nin küçük yuvarlar üzerindeki ortalamalarını, $\Phi \ge 0$ ile, $M_\Phi f$ ile sınırlayın.
:::

::: exercise exr:hhs-not-reflexive {level=3}
$a_j = \frac j2 \operatorname{sgn}(x) \, 1_{\{|x| < 1/j\}}$ olsun. $(a_j)$'nin hiçbir alt dizisinin $H^1(\mathbb{R})$'de zayıf yakınsamadığını gösterin. $H^1(\mathbb{R})$'nin refleksif olmadığı sonucunu çıkarın.
:::

::: exercise exr:hhs-poincare-cubes {level=3}
@lem:hhs-poincare lemmasını, yuvarların yerine $Q$ küpleri ve $t$'nin yerine $\ell(Q)$ ile ispatlayın.
:::

::: exercise exr:hhs-riesz-higher {level=4 source=feffermanstein1972}
1. $A$, $n + 1$ satırlı ve izi $0$ olan bir gerçek simetrik matris, $e$ bir birim vektör olsun. $\lVert A \rVert^2$ elemanların karelerinin toplamı olmak üzere $|Ae|^2 \le \frac{n}{n+1} \lVert A \rVert^2$ olduğunu ispatlayın.
2. $h$, $\mathbb{R}^{n+1}$'deki bir açık küme üzerinde gerçek ve harmonik olsun ve $F = \nabla h$ olsun. $q \ge \frac{n-1}{n}$ için, $F \ne 0$ olan yerde $\Delta |F|^q \ge 0$ olduğunu ispatlayın.
3. $n \ge 2$ olsun ve $f \in L^1 \cap L^2(\mathbb{R}^n)$, $R_1 f, \dots, R_n f \in L^1$ olan gerçek bir fonksiyon olsun. @eq:hhs-riesz içindeki birinci eşitsizliği ispatlayın.
:::

::: exercise exr:hhs-latter {level=4 source=latter1978}
$0 < p \le 1$ olsun ve $f \in L^1(\mathbb{R}^n)$, $\mathcal{G} f \in L^p$'yi sağlasın. Distribüsyonlar anlamında $f = \sum_j c_j a_j$ olduğunu ispatlayın; burada $\int a_j = 0$, bir $Q_j$ küpünün dışında $a_j = 0$, $|a_j| \le |Q_j|^{-1/p}$ ve $\sum_j |c_j|^p \le C \lVert \mathcal{G} f \rVert_p^p$'dir. Hangi $p$'ler için $\lVert \mathcal{G} a \rVert_p$, böyle bütün $a$ fonksiyonları için ortak bir sabitle sınırlıdır?
:::

::: exercise exr:hhs-compute {level=2 compute=true}
$N = 1, 10, \dots, 10^6$ için $\lVert Hf_N \rVert_1$'i @alg:hhs-hilbert-l1 ile hesaplayın. $F$'yi kullanarak normun $|x| > 2N$'den gelen parçasını ve onun $N \to \infty$ için limitini bulun. Büyüme nerededir?
:::

::: exercise exr:hhs-lean {level=2 lean=true}
$\mu$ bir ölçü olsun ve $a_1, \dots, a_m$, $\int a_j \, d\mu = 0$ ve $\int |a_j| \, d\mu \le 1$ olan integrallenebilir fonksiyonlar olsun. $\sum_j c_j a_j$'nin integralinin $0$ ve $L^1$'deki normunun en çok $\sum_j |c_j|$ olduğunu Lean'de ispatlayın. Mathlib'de integrallenebilir olmayan bir fonksiyonun integrali $0$'dır. İntegrallenebilir sözcüğü çıkarılabilir mi?
:::

::: lean exr:hhs-lean
:::

## Konuşalım

- $\lVert f_N \rVert_{H^1}$'in neden $N$ gibi değil de $\log N$ gibi büyüdüğünü bir arkadaşınıza açıklayın.
- Bu bölümde atomlar üzerindeki bir sınır nerelerde $H^1$ üzerinde bir sınır verir ve her seferinde hangi ikinci olguyu kullanırız?
- Proje: gri bir resmin bir satırını alın, ortalamasını çıkarın ve dyadik atomlarını @alg:hhs-atoms ile bulun. Hangi atomlar nesnelerin kenarlarındadır?
