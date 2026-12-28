---
title: Alıştırmalar
source: content/C4-optimization/03-optimality-kkt/exercises.md
source_hash: "117166aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:kkt-disc-linear {level=1}
“$x^2 + y^2 \le 1$ kısıtıyla $x + y$'yi minimize edin” probleminin bütün KKT noktalarını bulun. Hangisi minimum noktasıdır? $(1, 1)/\sqrt2$ neden bir KKT noktası değildir?
:::

::: exercise exr:kkt-half-disc-active {level=1}
$S$, $x^2 + y^2 \le 1$, $y \ge 0$ ile verilen yarım disk olsun. $(1, 0)$, $(0, 1)$ ve $(0, 0)$ noktalarındaki aktif kısıtları bulun ve her noktada LICQ koşulunu kontrol edin.
:::

::: exercise exr:kkt-saddle-line {level=1}
$(0, 0)$, $y = 0$ kısıtıyla $x^2 - y^2$ fonksiyonunun bir minimum noktası mıdır? $f$ fonksiyonunun Hesse matrisini @thm:kkt-second-order testiyle karşılaştırın.
:::

::: exercise exr:kkt-triangle {level=2}
$x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeninin $(2, 1)$ noktasına en yakın noktasını KKT koşullarıyla bulun. Hangi kısıt sıfır çarpanla aktiftir?
:::

::: exercise exr:kkt-water-three {level=2}
Tabanları $1, 2, 4$ ve toplam gücü $3$ olan kanallar için $\nu = 3$ ve $p = (2, 1, 0)$ değerlerinin bütün çarpanlarla birlikte KKT koşullarını sağladığını kontrol edin. Üçüncü kanalın güç alması için toplam gücün ne kadar büyük olması gerekir?
:::

::: exercise exr:kkt-price {level=2}
Açılış probleminde kesmeyi $y \le 1 + \varepsilon$ ile değiştirin. Yeni köşeyi ve yeni minimumu kesin olarak bulun ve türevinin $\varepsilon = 0$ noktasında $-\frac32 = -\lambda_2$ olduğunu kontrol edin.
:::

::: exercise exr:kkt-no-multiplier {level=2}
$(x - 1)^2 + y^2 \le 1$ ve $(x + 1)^2 + y^2 \le 1$ kısıtlarıyla $x + y$'yi minimize edin. Bu dışbükey programın minimum noktasının $(0, 0)$ olduğunu, Slater koşulunun bozulduğunu ve hiçbir çarpanın var olmadığını gösterin.
:::

::: exercise exr:kkt-mfcq-not-licq {level=2}
$-x \le 0$, $-y \le 0$ ve $-x - y \le 0$ kısıtlarını ve $(0, 0)$ noktasını alın. LICQ'nun bozulduğunu ve MFCQ'nun sağlandığını gösterin. $f(x, y) = x + 2y$ için $(0, 0)$ noktasındaki bütün çarpanları bulun.
:::

::: exercise exr:kkt-entropy {level=2}
$a_1, \dots, a_n$ en az ikisi birbirinden farklı sayılar olsun ve $\min a_i < m < \max a_i$ olsun. $p > 0$ açık kümesinde $\sum_i p_i = 1$ ve $\sum_i a_i p_i = m$ kısıtlarıyla $\sum_i p_i \log p_i$'yi minimize edin. Minimum noktasının, tek bir $\beta$ için, $Z(\beta) = \sum_k e^{-\beta a_k}$ olmak üzere $p_i = e^{-\beta a_i} / Z(\beta)$ Gibbs dağılımı olduğunu gösterin.
:::

::: exercise exr:kkt-portfolio-compute {level=2 compute=true}
@sec:kkt-worked kısmındaki üç varlık için $w \ge 0$ ve $r = 0.13$ alın. İşaret kısıtlarının aktif kümesi için 8 tahminin her biri için KKT sistemini yazın. Her sistemi çözün ve olurlu olup çarpanları negatif olmayanı tutun. Sonucu `Portfolio` ile karşılaştırın.
:::

::: exercise exr:kkt-frontier-compute {level=2 compute=true}
@fig:kkt-markowitz içindeki iki sınırı $[0.06, 0.14]$ aralığındaki 50 getiri için `Portfolio` ile çizin. İki sınırın nerede ayrıldığını bulun ve $0.0661$ ile $0.1223$ değerleriyle karşılaştırın.
:::

::: exercise exr:kkt-lean-fermat {level=2 lean=true}
Mathlib, `f` fonksiyonunun `a` noktasındaki yerel minimumu için `IsLocalMin f a` yazar. Türev için `deriv f a` yazar; bu değer, `f` fonksiyonu `a` noktasında türevlenebilir değilse $0$'dır. Fermat kuralını tek değişkende `IsLocalMin.deriv_eq_zero` ile ispatlayın.

```lean
import Mathlib

theorem deriv_zero_of_isLocalMin (f : ℝ → ℝ) (a : ℝ) (h : IsLocalMin f a) :
    deriv f a = 0 := by
  sorry
```
:::

::: lean exr:kkt-lean-fermat
:::

::: exercise exr:kkt-variational-proof {level=3}
@thm:kkt-variational teoreminin 1. maddesini ispatlayın. $x_k = x^* + t_k d_k \in S$ olacak biçimde bir $d \in T_S(x^*)$ alın ve $f(x_k) - f(x^*) \ge 0$ ifadesini birinci mertebeye kadar açın.
:::

::: exercise exr:kkt-licq-proof {level=3}
@prop:kkt-tangent-linearized önermesinin ikinci iddiasını ispatlayın. $d \in \mathcal{F}(x)$ olsun. $i \in \mathcal{A}(x)$ için $\langle \nabla g_i(x), u \rangle = -1$ ve $\langle \nabla h_j(x), u \rangle = 0$ olacak biçimde bir $u$ seçin. $\varepsilon > 0$ için $h_j = 0$ denklemlerine ve $d + \varepsilon u$ hız vektörüne @lem:lag-tangent-curves lemmasını uygulayın. $T_S(x)$ kapalı olduğundan sonra $\varepsilon \to 0$ alın.
:::

::: exercise exr:kkt-second-order-proof {level=3}
@thm:kkt-second-order teoreminin 1. maddesini ispatlayın. $d \in \mathcal{C}(x^*, \lambda^*)$ için @lem:lag-tangent-curves lemmasıyla, $\gamma(0) = x^*$ ve $\gamma'(0) = d$ olan ve üzerinde bütün $h_j$ fonksiyonlarının ile $\langle \nabla g_i(x^*), d \rangle = 0$ olan aktif $g_i$ fonksiyonlarının sıfır kaldığı bir $\gamma$ eğrisi kurun. Küçük $t \ge 0$ için $\gamma(t) \in S$ ve $f(\gamma(t)) = \mathcal{L}(\gamma(t), \lambda^*, \nu^*)$ olduğunu gösterin. Sonra $\mathcal{L}$ fonksiyonunu $x^*$ noktasında ikinci mertebeye kadar açın.
:::

::: exercise exr:kkt-slater-equality {level=3}
@thm:kkt-convex-slater teoremini $g_i(x) \le 0$ ve $Ax = b$ kısıtlarına genişletin. Burada $p^*$ sonludur, $A$ matrisinin satırları doğrusal bağımsızdır ve $Ax = b$ olan bir $x$ için bütün $g_i(x) < 0$ sağlanır. Bir $x$ için $g(x) \le u$, $Ax - b = v$ ve $f(x) \le t$ olan $(u, v, t)$ üçlülerinin kümesini, $t < p^*$ olan $(0, 0, t)$ noktalarından ayırın.
:::

::: exercise exr:kkt-karush {level=4 source=karush1939}
W. Karush, 1939 tarihli tezinde, her $d \in \mathcal{F}(x^*)$ vektörünün, küçük $t \ge 0$ için $S$ içinde kalan bir eğrinin $t = 0$ noktasındaki hız vektörü olduğunu varsaydı.

1. Bu varsayımın $\mathcal{F}(x^*) = T_S(x^*)$ eşitliğini verdiğini, dolayısıyla @thm:kkt-licq teoreminin ispatının yürüdüğünü gösterin.
2. $0 \le y \le x^3$ kümesinin orijindeki sivri noktasının bu varsayımı bozduğunu gösterin.
:::

::: exercise exr:kkt-kuhn-tucker {level=4 source=kuhn1951}
H. Kuhn ve A. Tucker, $\varphi(x, u) = g(x) + \sum_k u_k F_k(x)$ olmak üzere, “her $k$ için $F_k(x) \ge 0$ ve $x \ge 0$ kısıtlarıyla $g(x)$'i maksimize edin” problemini ele aldılar. $x \ge 0$ kısıtlarının çarpanlarını yok ederek onların koşullarını @eq:kkt-conditions koşullarından çıkarın:
$$ \nabla_x \varphi \le 0 , \quad \langle x, \nabla_x \varphi \rangle = 0 , \quad x \ge 0 , \qquad \nabla_u \varphi \ge 0 , \quad \langle u, \nabla_u \varphi \rangle = 0 , \quad u \ge 0 . $$
:::
