---
title: Çözümler
source: content/P8-high-dimensional-probability/05-entropy-method/solutions.md
source_hash: "3eb8a5ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lsi-opening
1. Çarpım bir rastgele işarettir, dolayısıyla $\operatorname{Var} f(X) = 1$. Çarpanlardan birinin sabit bir değeri için çarpım yine bir rastgele işarettir, dolayısıyla toplam $1 + 1 = 2$ olur.
2. Birden fazla en büyük zincir olabilir ve $i$ noktasının bunların hepsinde bulunması gerekmez.
:::

::: answer chk:lsi-poincare
1. $\operatorname{Var} g^2 = \mathbb{E}g^4 - 1 = 2$ ve $\mathbb{E}(2g)^2 = 4$.
2. Norm $1$-Lipschitz'tir, dolayısıyla her boyutta $\operatorname{Var} \lvert g \rvert \le 1$ olur. $\mathbb{E}\lvert g \rvert^2 = n$ olduğundan bu, $\sqrt{n - 1} \le \mathbb{E}\lvert g \rvert \le \sqrt n$ verir.
:::

::: answer chk:lsi-entropy
1. $F(\lambda) = \mathbb{E}e^{\lambda g_1} = e^{\lambda^2/2}$ ile $\mathbb{E}[\lambda g_1 e^{\lambda g_1}] = \lambda F'(\lambda) = \lambda^2 F(\lambda)$ olur. Dolayısıyla entropi $\frac{\lambda^2}2 e^{\lambda^2/2}$'dir.
2. Burada sınırlı olan $T = \log(Y / \mathbb{E}Y)$ için.
:::

::: answer chk:lsi-relative
1. $\nu$, $0$'daki nokta kütlesi ve $\mu$ hilesiz para olsun. O zaman $D(\nu \Vert \mu) = \log 2$ olur ve $\mu$'nün $\nu$'ye göre yoğunluğu yoktur.
2. $f = c$ için her iki taraf $c$'dir. $c - D(\nu \Vert \mu)$ ifadesinin supremumuna $\nu = \mu$'de ulaşılır.
:::

::: answer chk:lsi-gross
1. $\mathbf{1}_A$'nın ortalaması $k 2^{-n}$'dir ve $\operatorname{Ent}(\mathbf{1}_A) = k2^{-n} \log(2^n/k)$ olur. $e$ bu ayrıtların sayısı olsun. Bunların her biri iki ucunda da sayılır, dolayısıyla @eq:lsi-cube eşitsizliğinin sağ tarafı $\frac12 \cdot 2e \cdot 2^{-n}$'dir. Dolayısıyla $e \ge k \log(2^n/k)$ olur.
2. Dağılımda yakınsama, ortalamaların limitlerini yalnızca sınırlı sürekli fonksiyonlar için verir. Ayrıca $C'$ sabiti sınırlı türevler gerektirir.
:::

::: answer chk:lsi-herbst
1. Sınır her $n$ için $e^{-t^2/2}$'dir. $t > \sqrt{2 \log 100} = 3.03$ için $0.01$'in altındadır.
2. $F(\lambda) = \infty$ ise varsayımın sağ tarafı $\infty$'dur, dolayısıyla varsayım hiçbir şey söylemez. Ayrıca $F'$ türevine de ihtiyacımız vardır.
:::

::: answer chk:lsi-self-bounding
1. $f_i$, $x_i$ olmadan alınan toplam olsun. O zaman $f - f_i = x_i \in [0, 1]$ olur ve bu farkların toplamı $f$'dir. Dolayısıyla @eq:lsi-self-bounding-tails, $m = \sum \mathbb{E}X_i$ ile sağlanır.
2. Evet. $f_i$ diğer sayıların en büyüğü, $n = 1$ için de $0$ olsun. En çok bir $f - f_i$ farkı pozitiftir ve bu fark en çok $f \le 1$'dir.
:::

::: answer chk:lsi-transport
1. Yalnız bir bağlaşım vardır, o da $(x, y)$'deki nokta kütlesidir; dolayısıyla $W_1 = d(x, y)$ olur.
2. Her $\pi$ bağlaşımı için Cauchy-Schwarz eşitsizliği $\big( \int \lvert x - y \rvert \, d\pi \big)^2 \le \int \lvert x - y \rvert^2 d\pi$ verir. İnfimumu alın.
:::

::: answer chk:lsi-computing
Entropi yalnızca $f^2$'ye bağlıdır ve iki fonksiyonun kareleri aynıdır.
:::

## Alıştırmalar

::: solution exr:lsi-two-values
1. $\mathbb{E}[Y \log Y] = pa \log a$ ve $\mathbb{E}Y = pa$, dolayısıyla $\operatorname{Ent}(Y) = pa \log a - pa \log(pa) = pa \log \frac1p$ olur.
2. $m \log \frac1p$ entropisi $\infty$'a gider. $\sqrt Y$'nin varyansı $pa - p^2a = m(1 - p) \le m$'dir. Demek ki bir karenin entropisi seyrek görülen büyük değerleri görür, varyans ise görmez.
:::

::: solution exr:lsi-sum
Bağımsız değişkenlerin varyansları toplanır, dolayısıyla $\operatorname{Var} f(X) = \sum \operatorname{Var} u_i(X_i)$ olur. $X_i$ dışındaki bütün koordinatlar sabit tutulursa diğer terimler sabittir ve $\operatorname{Var}^{(i)} f(X) = \operatorname{Var} u_i(X_i)$ olur.
:::

::: solution exr:lsi-normal-laws
$\nu$'nün $\mu$'ye göre yoğunluğunun logaritması $(a - b)x - \frac12(a^2 - b^2)$'dir. Bunun $N(a, 1)$ için ortalaması $(a - b)a - \frac12(a^2 - b^2) = \frac12(a - b)^2$'dir. $(g_1 + a, g_1 + b)$ ikilisi, maliyeti $\lvert a - b \rvert$ olan bir bağlaşımdır. Hiçbir bağlaşım daha ucuz değildir, çünkü $\mathbb{E}\lvert X - Y \rvert \ge \lvert \mathbb{E}X - \mathbb{E}Y \rvert$. Aynı iki argüman $W_2(\nu, \mu)^2 = (a - b)^2 = 2D(\nu \Vert \mu)$ verir, dolayısıyla @eq:lsi-otto-villani eşitsizliğinde eşitlik vardır.
:::

::: solution exr:lsi-quadratic
$\operatorname{Var} g = 1$, $\operatorname{Var} g^2 = 2$ ve $\mathbb{E}g^3 = 0$ olduğundan varyans $\alpha^2 + 2\beta^2$'dir. Sağ taraf $\mathbb{E}(\alpha + 2\beta g)^2 = \alpha^2 + 4\beta^2$'dir. Bunlar yalnızca $\beta = 0$ için eşittir.
:::

::: solution exr:lsi-two-points
1. Sol taraf yalnızca $\lvert a \rvert$ ve $\lvert b \rvert$'ye bağlıdır ve $\lvert \lvert a \rvert - \lvert b \rvert \rvert \le \lvert a - b \rvert$ olur. Her iki taraf $a$ ve $b$'ye göre simetriktir ve süreklidir, dolayısıyla $b = 0$ durumu $b > 0$ durumundan çıkar.
2. $q = \frac12(a^2 + b^2)$ olsun. O zaman $\operatorname{Ent} = \frac12(a^2 \log a^2 + b^2 \log b^2) - q \log q$ ve $\frac{dq}{da} = a$ olur. Dolayısıyla entropinin türevi, $u = a^2/q$ ile $a \log a^2 + a - a \log q - a = a \log u$'dur. Buna göre $h'(a) = a - b - a \log u$ olur ve $\frac{du}{da} = \frac{2a}q - \frac{a^3}{q^2} = \frac ua(2 - u)$ ile şunu buluruz:
$$ h''(a) = 1 - \log u - (2 - u) = u - 1 - \log u \ge 0 . $$
$a = b$ için $u = 1$ ve $h = h' = 0$ olur. Dolayısıyla $h$, $[b, \infty)$ üzerinde dışbükeydir ve $h \ge 0$'dır.
3. $a > b > 0$ için $u > 1$ ve $h'' > 0$ olur, dolayısıyla $h(a) > 0$'dır. $a > b = 0$ için iki taraf $\frac12a^2 \log 2$ ve $\frac12a^2$'dir. Genel olarak eşitlik için $\lvert a \rvert = \lvert b \rvert$ ve $\lvert a - b \rvert = 0$ gerekir.
:::

::: solution exr:lsi-poincare-from-log
Bir sabit çıkarırsak gradyan ve varyans değişmez, bu yüzden $\mathbb{E}f(Y) = 0$ olsun. Küçük $x$ için $(1 + x)^2 \log (1 + x)^2 = 2x + 3x^2 + O(\lvert x \rvert^3)$ olur. $x = sf(Y)$ ve sınırlı $f$ ile bunun ortalaması $3s^2 \, \mathbb{E}f(Y)^2 + O(s^3)$'tür. $(1 + sf(Y))^2$'nin ortalaması $1 + s^2 \, \mathbb{E}f(Y)^2$'dir ve $y = 1$ yakınında $y \log y = (y - 1) + O((y - 1)^2)$ olur. Dolayısıyla şunu elde ederiz:
$$ \operatorname{Ent}\big( (1 + sf(Y))^2 \big) = 2s^2 \, \mathbb{E}f(Y)^2 + O(s^3) \le 2v s^2 \, \mathbb{E}\lvert \nabla f(Y) \rvert^2 . $$
$2s^2$'ye bölün ve $s \to 0$ alın.
:::

::: solution exr:lsi-variational
$\ell = \log \int e^f d\mu$ ve $T = f - \ell$ olsun. O zaman $T$ sınırlıdır ve $\int e^T d\mu = 1$ olur. $D(\nu \Vert \mu) = \infty$ ise ifade $-\infty$'dur. Aksi hâlde $\nu$'nün bir $h$ yoğunluğu vardır ve @thm:lsi-entropy-dual şunu verir: $\int f \, d\nu - \ell = \int hT \, d\mu \le \operatorname{Ent}_\mu(h) = D(\nu \Vert \mu)$. $h = e^T$ için $D(\nu \Vert \mu) = \int T \, d\nu = \int f \, d\nu - \ell$ olur, dolayısıyla eşitlik vardır.
:::

::: solution exr:lsi-different-values
1. $N_i$, $X_i$ olmadan farklı değerlerin sayısı olsun. O zaman $N - N_i$, $X_i$ değeri yalnızca bir kez geçiyorsa $1$, aksi hâlde $0$'dır. Dolayısıyla $\sum (N - N_i)^2$, bir kez geçen değerlerin sayısıdır. @eq:lsi-leave-out eşitsizliğini kullanın.
2. Bir değer $(1 - \frac1m)^n$ olasılıkla eksiktir, dolayısıyla $\mathbb{E}N = m - m(1 - \frac1m)^n$ olur. Sınır $n(1 - \frac1m)^{n-1}$'dir, çünkü her $X_i$, $(1 - \frac1m)^{n-1}$ olasılıkla kendi değerini alan biricik değişkendir. $m = n = 100$ için bunlar $63.4$ ve $37.0$'dır.
:::

::: solution exr:lsi-covariance
1. $A = \Sigma^{1/2}$ ve $h(x) = f(Ax)$ olsun. O zaman $\nabla h(x) = A^{\mathsf T} \nabla f(Ax)$ ve $\lvert \nabla h(x) \rvert^2 = \langle AA^{\mathsf T} \nabla f(Ax), \nabla f(Ax) \rangle$ olur. @thm:lsi-gauss teoremini $h$ için kullanın.
2. $h$ fonksiyonunun Lipschitz sabiti $L \lVert A \rVert$'dir ve $\lVert A \rVert^2 = \lVert \Sigma \rVert$ olur. @thm:lsi-herbst gereğince $f(Y) - \mathbb{E}f(Y) \ge t$ olasılığı en çok $\exp\big( -\frac{t^2}{2L^2 \lVert \Sigma \rVert} \big)$'dir.
:::

::: solution exr:lsi-lean-sign
Bir işaretin dağılımına göre integral, iki değerin toplamının yarısıdır. O zaman iddia, iki gerçek sayı için bir özdeşliktir.

```lean
open MeasureTheory

example (f : ℝ → ℝ) (hf : Measurable f) :
    ProbabilityTheory.variance f
        ((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (f 1 - f (-1)) ^ 2 / 4 := by
  have h : ∀ (u : ℝ → ℝ) (a : ℝ), Integrable u ((1 / 2 : ENNReal) • Measure.dirac a) :=
    fun u a => (integrable_dirac (by simp)).smul_measure (by simp)
  have key : ∀ u : ℝ → ℝ, ∫ x, u x
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = (u 1 + u (-1)) / 2 := by
    intro u
    rw [integral_add_measure (h u 1) (h u (-1)), integral_smul_measure,
      integral_smul_measure, integral_dirac, integral_dirac]
    simp
    ring
  rw [ProbabilityTheory.variance_eq_integral hf.aemeasurable, key, key]
  ring
```
:::

::: solution exr:lsi-best-constant
1. Gösterge fonksiyonu için oran $\frac14 \log 4 = 0.347$'dir. $s$'nin üç değeri için oran $0.389$, $0.496$ ve $0.49996$'dır.
2. Bir köşede değeri $1$ olan, diğer köşelerde $[-1, 1]$ içinde bağımsız düzgün dağılımlı değerler alan $200\,000$ rastgele fonksiyon alın. En iyisinin oranı $0.4998$ idi. Dört değeri $1$, $0.968$, $0.942$ ve $0.911$ idi. Büyük değerler, neredeyse sabit olan fonksiyonlarda ortaya çıkar.
3. @thm:lsi-cube gereğince oran en çok $\frac12$'dir. $\mathbb{E}f = 0$ olmak üzere $1 + sf$ için @exr:lsi-poincare-from-log alıştırmasının çözümü $\operatorname{Ent} = 2s^2 \operatorname{Var} f + O(s^3)$ verir. $f = x_1 + x_2$ için $\operatorname{Var} f = 2$ ve $\Delta = 8s^2$ olur, dolayısıyla oran $\frac12$'ye gider. Supremum $\frac12$'dir. Bu bir maksimum değildir, çünkü @lem:lsi-two-points içinde yalnızca eşit değerler için eşitlik vardır.
:::

::: solution exr:lsi-subadditivity
1. $N_i$, $S_i$'nin eleman sayısı ve $N = N_1 \cdots N_n$ olsun. $p$'nin düzgün dağılıma göre yoğunluğu, ortalaması $1$ olan $Y = Np$'dir ve $\operatorname{Ent}(Y) = \sum_x p(x) \log (Np(x)) = \log N - H(X)$ olur. $Y$'nin $i$ koordinatı üzerinden ortalaması, $X^{(-i)}$'nin diğer çarpanlar üzerindeki düzgün dağılıma göre yoğunluğudur. Dolayısıyla şunu elde ederiz:
$$ \mathbb{E} \operatorname{Ent}^{(i)}(Y) = \big( \log N - H(X) \big) - \big( \log \tfrac N{N_i} - H(X^{(-i)}) \big) = \log N_i - \big( H(X) - H(X^{(-i)}) \big) . $$
$i$ üzerinden toplayın. Teorem $\log N - H(X) \le \log N - \sum_i (H(X) - H(X^{(-i)}))$ verir.
2. $n = 2$ için bu, $2H(X) - H(X_2) - H(X_1) \le H(X)$'tir. Daha büyük $n$ için $(X_1, \ldots, X_{n-1})$'i bir koordinat olarak ele alın ve tümevarım kullanın.
:::

::: solution exr:lsi-transport-product
$D(\nu \Vert \mu) < \infty$ olsun. @thm:lsi-marton teoreminin ispatındaki gibi, $\nu_k$, verilen $x_1, \ldots, x_{k-1}$ için $x_k$'nin $\nu$ altındaki dağılımı ve $D_k = D(\nu_k \Vert \mu_k)$ olsun. Sonlu kümeler üzerindeki iki dağılımın bağlaşımları kompakt bir küme oluşturur, dolayısıyla maliyeti en az olan bir bağlaşım vardır. $(X, Y)$'yi adım adım kurun: verilen bir geçmiş için $(X_k, Y_k)$'nin dağılımı, $\nu_k$ ile $\mu_k$'nin maliyeti en az olan bir bağlaşımının dağılımıdır. O zaman $X$'in dağılımı $\nu$, $Y$'nin dağılımı $\mu$ olur ve $\mathbb{E}d_k(X_k, Y_k) \le \mathbb{E}\sqrt{2vD_k}$ sağlanır. Cauchy-Schwarz eşitsizliği gereğince şu sağlanır:
$$ \mathbb{E} \sum_{k=1}^n d_k(X_k, Y_k) \le \sum_{k=1}^n \big( 2v \, \mathbb{E}D_k \big)^{1/2} \le \Big( 2nv \sum_{k=1}^n \mathbb{E}D_k \Big)^{1/2} = \big( 2nv \, D(\nu \Vert \mu) \big)^{1/2} . $$
:::

::: solution exr:lsi-convex-potential
1. $s \ge 0$ için Taylor formülü $V(y + s) \ge V(y) + \sqrt\kappa \, bs + \frac\kappa2 s^2$ verir. $r = \sqrt\kappa \, s$ ile şunu elde ederiz:
$$ 1 - F(y) \le \frac{p(y)}{\sqrt\kappa} \int_0^\infty e^{-br - r^2/2} \, dr = \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(b)}{\varphi(b)} . $$
Aynı şekilde $V(y - s) \ge V(y) - \sqrt\kappa \, bs + \frac\kappa2 s^2$ ikinci sınırı verir.
2. Yukarıdaki integral, $\frac{1 - \Phi(b)}{\varphi(b)}$'nin $b$'ye göre azaldığını gösterir; simetri gereğince $\Phi/\varphi$ artar. $y = T(x)$ olsun, dolayısıyla $F(y) = \Phi(x)$ ve $T'(x) = \varphi(x)/p(y)$ olur. $b \ge x$ ise birinci sınır $1 - \Phi(x) \le \frac{p(y)}{\sqrt\kappa} \cdot \frac{1 - \Phi(x)}{\varphi(x)}$ verir, dolayısıyla $\varphi(x) \le p(y)/\sqrt\kappa$ olur. $b \le x$ ise ikinci sınır aynısını verir.
3. @thm:lsi-gauss teoremini doğru üzerinde $f \circ T$ için kullanın. Bunun $g_1$'deki türevinin karesi $f'(T(g_1))^2 \, T'(g_1)^2 \le \frac1\kappa f'(T(g_1))^2$'dir.
:::

::: solution exr:lsi-exponential-law
$\int e^{ax} d\mu = \frac1{1 - a}$ ve $\int ax \, e^{ax} d\mu = \frac a{(1 - a)^2}$ olur. Dolayısıyla $\operatorname{Ent}_\mu(f^2) = \frac{1}{1 - a} \big( \frac a{1 - a} + \log(1 - a) \big)$ ve $\int f'^2 d\mu = \frac{a^2}{4(1 - a)}$ olur. $\frac4{a^2} \big( \frac a{1 - a} + \log(1 - a) \big)$ oranı, $a \to 1$ için $\infty$'a gider.
:::

::: solution exr:lsi-hypercontractive
1. $\lvert P_s f \rvert \le P_s \lvert f \rvert$ olduğundan $f \ge 0$ alabiliriz ve $\delta \to 0$ olmak üzere $f + \delta$, $f > 0$'ın yeterli olduğunu gösterir. O zaman $P_sf > 0$ olur. $P_sf$ fonksiyonu $f$'ye göre doğrusaldır, dolayısıyla denklemi, bütün fonksiyonları geren $f(x) = \prod_{i \in I} x_i$ çarpımları için kontrol etmek yeterlidir. Bunlar için $P_s f = e^{-s \lvert I \rvert} f$ olur ve sağ taraf $-\lvert I \rvert P_s f$'dir.
2. $a > b$ olsun. O zaman $a^{q/2} - b^{q/2} = \frac q2 \int_b^a t^{q/2 - 1} dt$ olur. Cauchy-Schwarz eşitsizliği gereğince bunun karesi en çok $\frac{q^2}4 (a - b) \int_b^a t^{q-2} dt$'dir ve bu, sağ taraftır.
3. $\psi = \mathbb{E}u^q$, $s$'nin bir fonksiyonu olsun. O zaman $\psi' = q' \, \mathbb{E}[u^q \log u] + q \, \mathbb{E}[u^{q-1} \frac{du}{ds}]$ olur. $\log \lVert u \rVert_q = \frac1q \log \psi$ olduğundan, bunun türevinin $q^2 \psi$ ile çarpımı $q\psi' - q' \psi \log \psi$'dir ve bu, formüldür. $i$ işaretini çevirmek $\varepsilon$'un dağılımını değiştirmez. Dolayısıyla $u = u(\varepsilon)$ ve $u_i = u(\varepsilon^{(i)})$ ile şu sağlanır:
$$ \mathbb{E}\Big[ u^{q-1} \frac{du}{ds} \Big] = -\frac14 \Theta , \qquad \Theta = \sum_{i=1}^n \mathbb{E}\big[ (u^{q-1} - u_i^{q-1})(u - u_i) \big] . $$
$u^{q/2}$ için @thm:lsi-cube ve madde 2 gereğince $\operatorname{Ent}(u^q) \le \frac{q^2}{8(q - 1)} \Theta$ olur. $q' = 2(q - 1)$ olduğundan toplam en çok $\frac{q^2}4 \Theta - \frac{q^2}4 \Theta = 0$'dır. Dolayısıyla $\lVert P_sf \rVert_{q(s)}$ artmaz ve $s = 0$'da $\lVert f \rVert_p$'dir.
:::

::: solution exr:lsi-gaussian-matrix
$\frac12n(n + 1)$ koordinatlı bir standart Gauss vektörü $g$ olmak üzere, $i < j$ için $r_{ij} = g_{ij}$ ve $r_{ii} = \sqrt2 \, g_{ii}$ yazın. İki $g$ ve $g'$ vektörü için matrisler şunu sağlar:
$$ \sum_{i,j} (r_{ij} - r_{ij}')^2 = 2 \sum_{i < j} (g_{ij} - g_{ij}')^2 + 2 \sum_i (g_{ii} - g_{ii}')^2 = 2 \lvert g - g' \rvert^2 . $$
$\lambda_1(R)$ için bir $v$ birim özvektörü alındığında $\lambda_1(R) - \lambda_1(R') \le v^{\mathsf T}(R - R')v$ olur. Cauchy-Schwarz eşitsizliği gereğince bu, en çok yukarıdaki toplamın köküdür. Dolayısıyla $\lambda_1$, $g$'nin $\sqrt2$-Lipschitz bir fonksiyonudur. @thm:lsi-poincare ve @thm:lsi-herbst teoremlerini kullanın.
:::

::: solution exr:lsi-superconcentration
1. İşareti çevirmek $S_1$'i $2m^{-1/2}$ kadar oynatır ve bir maksimum en çok bu kadar oynar. Dolayısıyla $\lvert D \rvert \le m^{-1/2}$ olur. $S_1 < \max_{k \ge 2} S_k - 2m^{-1/2}$ ise $S_1$, çevirmeden önce ve sonra maksimumun altındadır ve $D = 0$ olur.
2. $p = \mathbb{P}(D \ne 0) > 0$ olsun. O zaman $\lVert D \rVert_2^2 \le p/m$ olur. Cauchy-Schwarz eşitsizliği gereğince $\lVert D \rVert_1 \le \sqrt p \, \lVert D \rVert_2$, dolayısıyla logaritma en az $\frac12 \log \frac1p$'dir. Terim en çok $\frac pm / (1 + \frac12 \log \frac1p)$'dir ve bu, $p$ ile artar. Simetri gereğince aynısı bütün $nm$ işaret için geçerlidir.
3. Merkezî limit teoremi gereğince $(S_1, \ldots, S_n)$, $g$'ye dağılımda yakınsar. $g_1 - \max_{k \ge 2} g_k$'nin dağılımının nokta kütlesi yoktur, dolayısıyla $p_m \to \mathbb{P}(g_1 \ge \max_{k \ge 2} g_k) = \frac1n$ olur. Ayrıca $M$, $\max_k g_k$'ye dağılımda yakınsar ve $\mathbb{E}M^4 \le \sum_k \mathbb{E}S_k^4 \le 3n$ olur. Dolayısıyla $\mathbb{E}M$ ve $\mathbb{E}M^2$ de yakınsar (@prop:wconv-ui-means). Limit $\operatorname{Var} \max_k g_k \le C / (1 + \frac12 \log n) \le \frac{2C}{\log n}$'dir.
:::
