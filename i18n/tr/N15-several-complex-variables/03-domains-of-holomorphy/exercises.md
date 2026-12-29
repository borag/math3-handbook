---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/exercises.md
source_hash: "3b7e3b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dhol-two-points {level=1}
$K = \{a, b\}$, bir $\Omega \subseteq \mathbb{C}^n$ açık kümesinde iki noktalı bir küme olsun. $\hat K_\Omega = K$ olduğunu gösteren, iki afin fonksiyonun bir çarpımını bulun. Sonlu bir kümenin örtüsü nedir?
:::

::: exercise exr:dhol-shell {level=1}
$n \ge 2$ olsun, $\Omega = \{ z \in \mathbb{C}^n : \frac12 < \lvert z \rvert < 1 \}$ olsun ve $K$, yarıçapı $\frac34$ olan küre olsun. $\hat K_\Omega$'yı bulun. $\Omega$ kabuğu bir holomorfluk bölgesi midir?
:::

::: exercise exr:dhol-annulus {level=1}
$C$, $\mathbb{C}$'deki birim çember ve $A = \{ 1 \le \lvert z \rvert \le 2 \}$ olsun. $C$ ve $A$'nın $\mathbb{C}$ içindeki ve $\mathbb{C} \setminus \{0\}$ içindeki örtülerini bulun.
:::

::: exercise exr:dhol-ball-log {level=1}
$\log \lvert B_2 \rvert$'yi, $s < 0$ ile bir $t < \psi(s)$ eşitsizliğiyle betimleyin. $\psi''$ ile bu kümenin dışbükey olduğunu gösterin. $t = \psi(s)$ eğrisinin $s = t$ olan noktasını ve oradaki eğimi bulun.
:::

::: exercise exr:dhol-hull-twice {level=2}
Boş olmayan bir $A \subseteq \Omega$ kümesi için $\hat A$, her $f \in \mathcal{O}(\Omega)$ için $\lvert f(z) \rvert \le \sup_A \lvert f \rvert$ olan bütün $z \in \Omega$'ların kümesi olsun. Supremum için $\infty$ değerine izin vardır.

1. $\hat A$'nın örtüsünün $\hat A$ olduğunu gösterin.
2. $\hat K_\Omega \cup \hat L_\Omega$'nın $K \cup L$'nin örtüsünün içinde olduğunu gösterin. $S_1, S_2, S_3$, $\mathbb{C}$'de bir üçgenin kenarları olsun. $S_1 \cup S_2 \cup S_3$'ün $\mathbb{C}$ içindeki örtüsünün üç örtünün birleşiminden daha büyük olduğunu gösterin.
:::

::: exercise exr:dhol-two-domains {level=2}
$\Omega_1 \subseteq \Omega_2 \subseteq \mathbb{C}^n$ açık ve $K \subset \Omega_1$ kompakt olsun.

1. $\hat K_{\Omega_1} \subseteq \hat K_{\Omega_2}$ olduğunu gösterin.
2. Her $f \in \mathcal{O}(\Omega_1)$'in, $\Omega_1$ üzerinde $\mathcal{O}(\Omega_2)$'deki fonksiyonların yerel düzgün bir limiti olduğunu varsayın. $\hat K_{\Omega_1} = \hat K_{\Omega_2} \cap \Omega_1$ olduğunu gösterin.
3. 2\. maddedeki eşitliğin yanlış olduğu bir örnek verin.
:::

::: exercise exr:dhol-hyperplane {level=2}
$(a_1, \ldots, a_n) \ne 0$ olmak üzere $\ell(z) = a_1 z_1 + \cdots + a_n z_n - b$ ve $\Omega = \{ z \in \mathbb{C}^n : \ell(z) \ne 0 \}$ olsun. $\Omega$'nın holomorf dışbükey olduğunu doğrudan @def:dhol-hull tanımından gösterin. $\Omega$'nın $\frac1\ell$'nin varlık bölgesi olduğunu gösterin.
:::

::: exercise exr:dhol-real-line {level=2}
$L = \{ (x, 0) : x \in \mathbb{R} \} \subset \mathbb{C}^2$ olsun. $\mathbb{C}^2 \setminus L$ üzerindeki her holomorf fonksiyonun $\mathbb{C}^2$'ye genişlediğini gösterin. $w = 0$ karmaşık doğrusuyla karşılaştırın.
:::

::: exercise exr:dhol-increasing {level=2}
1. $\Omega_1 \subseteq \Omega_2 \subseteq \cdots$, $\mathbb{C}^n$'de dışbükey açık kümeler olsun. Birleşimlerinin bir holomorfluk bölgesi olduğunu gösterin.
2. $\mathbb{C}^2$'de, birleşimi bağlantılı olan ve bir holomorfluk bölgesi olmayan iki dışbükey bölge bulun.
:::

::: exercise exr:dhol-preimage {level=2}
$\Omega \subseteq \mathbb{C}^n$ bir holomorfluk bölgesi ve $f \in \mathcal{O}(\Omega)$ olsun.

1. $\{ z \in \Omega : \operatorname{Re} f(z) > 0 \}$ ve $\{ (z, w) \in \Omega \times \mathbb{C} : \lvert w \rvert \lvert f(z) \rvert < 1 \}$'in holomorfluk bölgeleri olduğunu gösterin.
2. @prop:dhol-operations önermesinin 4. maddesinin, $\Omega$ hakkındaki varsayım olmadan yanlış olduğunu bir örnekle gösterin.
:::

::: exercise exr:dhol-zero-set {level=2}
$\Omega$ bir holomorfluk bölgesi, $f_1, \ldots, f_m \in \mathcal{O}(\Omega)$ ve $Z = \{ z \in \Omega : f_1(z) = \cdots = f_m(z) = 0 \}$ olsun. Kompakt bir $K \subset Z$ için $\hat K_Z$, $\mathcal{O}(\Omega)$'daki fonksiyonların $Z$'ye kısıtlamaları olan bütün $g$'ler için $\lvert g(z) \rvert \le \max_K \lvert g \rvert$ olan bütün $z \in Z$'lerin kümesi olsun. $\hat K_Z = \hat K_\Omega$ olduğunu ve bu kümenin kompakt olduğunu gösterin. Onu $\Omega = \mathbb{C}^2$, $Z = \{ zw = 1 \}$ ve $K = \{ (z, w) \in Z : \lvert z \rvert = 1 \}$ için bulun.
:::

::: exercise exr:dhol-times-c {level=2}
$\Omega \subseteq \mathbb{C}^n$ açık olsun. $\Omega \times \mathbb{C}$'nin, ancak ve ancak $\Omega$ bir holomorfluk bölgesiyse bir holomorfluk bölgesi olduğunu gösterin.
:::

::: exercise exr:dhol-compute {level=2 compute=true}
$j, k \ge 0$ için $E = \{ (z, w) : \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ ve $M_{jk} = \sup_E \lvert z^j w^k \rvert$ olsun.

1. $(j, k) \ne (0, 0)$ için $M_{jk} = \bigl( \frac{2j}{2j + k} \bigr)^{j/2} \bigl( \frac{k}{2j + k} \bigr)^{k/4}$ olduğunu gösterin; burada üssü 0 olan bir çarpan 1'dir.
2. $E$'nin $\sum_{j,k} \frac{z^j w^k}{M_{jk}}$'nin yakınsaklık bölgesi olduğunu gösterin.
3. $d = 10, 20, 40, 80$ için, $\lvert z \rvert = 0.6$'da $j + k = d$ olan en büyük $\frac{\lvert z^j w^k \rvert}{M_{jk}}$ terimini $\lvert w \rvert = 0.88$ için ve $\lvert w \rvert = 0.91$ için hesaplayın. $\lvert z \rvert = 0.6$ için $E$'nin sınırı nerededir?
:::

::: exercise exr:dhol-triangle-smooth {level=3}
$T$, @eq:dhol-triangle Hartogs üçgeni olsun ve $f \in \mathcal{O}(T)$ olsun. Bütün $\partial^\nu f$ kısmi türevlerinin $T$ üzerinde sınırlı olduğunu varsayın. $f$'nin $\Delta^2$'ye genişlediğini gösterin. Demek ki varlık bölgesi $T$ olan hiçbir fonksiyon bu özelliği taşımaz. İpucu: @exr:hart-triangle içindeki Laurent katsayılarını kullanın ve $\partial_z^j f(0, w)$'ye bakın.
:::

::: exercise exr:dhol-powers {level=3}
$p, q \ge 1$, 1'den büyük ortak böleni olmayan tam sayılar olsun.

1. $\{ (\zeta, \bar\zeta^2) : \lvert \zeta \rvert = 1 \}$'in polinomlara göre dışbükey olduğunu gösterin.
2. $\{ (\zeta^p, \bar\zeta^q) : \lvert \zeta \rvert = 1 \}$'in polinomlara göre dışbükey olduğunu gösterin.
3. $\{ (\zeta^p, \zeta^q) : \lvert \zeta \rvert = 1 \}$'in polinom örtüsünü bulun.
:::

::: exercise exr:dhol-tube {level=3}
Bir $\omega \subseteq \mathbb{R}^2$ açık kümesi için $T_\omega = \{ z \in \mathbb{C}^2 : \operatorname{Re} z \in \omega \}$, $\omega$ üzerindeki *tüp* olsun. $\omega$, 0'dan $e_1 = (1, 0)$'a ve 0'dan $e_2 = (0, 1)$'e giden doğru parçalarını içersin ve $L$ bunların birleşimi olsun. $T_\omega$ bir holomorfluk bölgesi olsun. $\omega$'nın, köşeleri $0, e_1, e_2$ olan $\Theta$ kapalı üçgenini içerdiğini gösteriyoruz. $0 < \varepsilon \le 1$ olsun ve $0 \le \lambda \le 1$ için $M_\lambda$, $\operatorname{Re} z \in \Theta$ olan ve şunu sağlayan bütün $z$'lerin kümesi olsun:
$$ z_1 + z_2 - \frac\varepsilon2 (z_1^2 + z_2^2) = \lambda \Bigl( 1 - \frac\varepsilon2 \Bigr) . $$ {#eq:dhol-tube}

1. $z \in M_\lambda$ olsun. $\lvert \operatorname{Im} z \rvert^2 \le \frac2\varepsilon$ olduğunu gösterin. $\operatorname{Re} z$'nin ya $L$'de ya da $\Theta$'nın bir iç noktası olduğunu gösterin. $M_0 = \{0\}$ olduğunu gösterin.
2. $K = \{ z : \operatorname{Re} z \in L, \lvert \operatorname{Im} z \rvert^2 \le \frac2\varepsilon \}$ ve $M_\lambda \subset T_\omega$ olsun. Maksimum ilkesiyle, $M_\lambda$'nın $K$'nin $T_\omega$ içindeki örtüsünün içinde olduğunu gösterin.
3. @cor:dhol-radius ile her $\lambda \in [0, 1]$ için $M_\lambda \subset T_\omega$ olduğunu gösterin. İpucu: bu $\lambda$'ların kümesi $[0, 1]$ içinde açık ve kapalıdır.
4. $\Theta \subseteq \omega$ olduğunu gösterin. İpucu: $\varepsilon$ serbesttir ve $\delta_r(K)$ ona bağlı değildir.
:::

::: exercise exr:dhol-sheets {level=4}
$1 < \rho < 2$ ile $z = \rho e^{i\theta}$ yazın ve $\mathbb{C}^2$'de üç açık küme tanımlayın:

- $A_0$: burada $-\pi < \theta < 0$ ve $\lvert w \rvert < 3$'tür;
- $A_1$: burada $-\frac{7\pi}4 < \theta < 0$ ve $\lvert w \rvert < 1$'dir;
- $A_2$: burada $-\pi < \theta < \frac{3\pi}4$ ve $2 < \lvert w \rvert < 3$'tür.

$\Omega = A_0 \cup A_1 \cup A_2$ olsun.

1. $\Omega$'nın bağlantılı olduğunu ve $\theta$ üç kümenin tanımındaki açı olmak üzere $f(z, w) = \rho^{1/2} e^{i\theta/2}$'nin $\Omega$ üzerinde holomorf bir fonksiyon olduğunu gösterin.
2. $V$, $-\pi < \theta < \frac{3\pi}4$ ve $\lvert w \rvert < 3$ olan küme olsun. Her $h \in \mathcal{O}(\Omega)$ için, $A_0 \cup A_2$ üzerinde $\tilde h = h$ olan bir $\tilde h \in \mathcal{O}(V)$ bulunduğunu gösterin.
3. $V \cap A_1$'de, üzerinde $\tilde f = -f$ olan bir açık küme bulun.
4. $\Omega \subseteq \Omega'$ olan hiçbir $\Omega' \subseteq \mathbb{C}^2$ holomorfluk bölgesinin, $\mathcal{O}(\Omega)$'daki her fonksiyonun $\Omega'$'ya genişlemesi özelliğini taşımadığını gösterin. $\Omega'$'nın yerini hangi nesne alabilir?
:::

::: exercise exr:dhol-lean {level=2 lean=true}
@prop:dhol-hull önermesinin 2. maddesini $\Omega = \mathbb{C}^n$ için Lean'de ispatlayın. Varsayım: her $f$ tam fonksiyonu için $\lvert f(z) \rvert \le \lvert f(w) \rvert$ olan bir $w \in K$ noktası vardır. İddia: $z$, $K$'nin kapalı dışbükey örtüsündedir. $E$ uzayı herhangi bir karmaşık normlu uzaydır ve $K$ herhangi bir kümedir. Mathlib'in `RCLike.geometric_hahn_banach_closed_point` teoremi, gerçek kısmı ayıran bir karmaşık doğrusal fonksiyon verir.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.LocallyConvex.Separation
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

theorem mem_closure_convexHull_of_norm_le {E : Type*} [NormedAddCommGroup E]
    [NormedSpace ℂ E] {K : Set E} {z : E}
    (hz : ∀ f : E → ℂ, Differentiable ℂ f → ∃ w ∈ K, ‖f z‖ ≤ ‖f w‖) :
    z ∈ closure (convexHull ℝ K) := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Holomorfluk bölgesi, üzerindeki bir fonksiyon için her sınır noktasının bir tekil nokta olduğu bölgedir, dolayısıyla $V$ ve $W$ gerekli değildir.” Yarıklı disk ne söylüyor?
- Daha çok fonksiyon varsa örtü küçülür. Gerçek afin fonksiyonları, polinomları ve $\mathcal{O}(\Omega)$'yı karşılaştırın. Her anlamda hangi kümeler dışbükeydir?
- @thm:dhol-cartan-thullen içinde (3) ifadesi $\Omega$'nın içindeki kompakt kümelerden, (5) ise sınırdaki bir fonksiyondan söz eder. Bir kümenin holomorfluk bölgesi olduğunun ispatı için hangisini, olmadığının ispatı için hangisini kullanırdınız?
