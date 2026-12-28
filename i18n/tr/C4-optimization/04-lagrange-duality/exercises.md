---
title: Alıştırmalar
source: content/C4-optimization/04-lagrange-duality/exercises.md
source_hash: "c8c8c733"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ldual-one-constraint {level=1}
“$x^2 \le 1$ kısıtıyla $x$'i minimize edin” probleminin dual fonksiyonunu hesaplayın. Dual problemi çözün ve $d^* = p^*$ olduğunu kontrol edin.
:::

::: exercise exr:ldual-weak-disc {level=1}
“$x^2 + y^2 \le 2$ kısıtıyla $x + y$'yi minimize edin” probleminin dual fonksiyonunu hesaplayın ve dual optimal $\lambda^*$ değerini bulun. Boşluk olmadığını göstermek için $(-1, -1)$ noktasını kullanın.
:::

::: exercise exr:ldual-lp-inequality {level=1}
“$Ax \le b$ kısıtıyla $\langle c, x \rangle$ fonksiyonunu minimize edin” probleminin dualinin “$A^{\mathsf T} \lambda + c = 0$ ve $\lambda \ge 0$ kısıtlarıyla $-\langle b, \lambda \rangle$ fonksiyonunu maksimize edin” problemi olduğunu gösterin. Bu duali bir minimizasyon problemi olarak yazın ve onun dualinin başladığınız problem olduğunu gösterin.
:::

::: exercise exr:ldual-least-norm {level=2}
$A$ matrisinin satırları doğrusal bağımsız olsun. “$Ax = b$ kısıtıyla $\lVert x \rVert^2$ fonksiyonunu minimize edin” probleminin @eq:ldual-least-norm dual fonksiyonunu maksimize edin. $\nu^* = -2 (A A^{\mathsf T})^{-1} b$ olduğunu gösterin, $x^* = A^{\mathsf T} (A A^{\mathsf T})^{-1} b$ çözümünü geri elde edin ve $d^* = \lVert x^* \rVert^2$ olduğunu kontrol edin.
:::

::: exercise exr:ldual-partition-ones {level=2}
$W = J - I$ olsun; burada $J$ birlerden oluşan matristir. $x \in \{ -1, 1 \}^n$ için $\langle x, Wx \rangle = (\sum_i x_i)^2 - n$ olduğunu gösterin. $n = 3$ ve $n = 4$ için $p^*$ değerini, @prop:ldual-partition-bound ile verilen özdeğer sınırını ve $d^*$ değerini bulun. Hangi $n$ için boşluk vardır?
:::

::: exercise exr:ldual-game {level=2}
Bir oyunun ödeme matrisinin satırları $(3, -1)$ ve $(-2, 1)$ olsun. Saf stratejilerle bir eyer noktası olmadığını gösterin. İki oyuncunun da optimal karma stratejilerini ve oyunun değerini bulun.
:::

::: exercise exr:ldual-five-points {level=2}
$(0, 0)$, $(1, 0)$, $(0, 1)$ noktalarının etiketi $-1$, $(2, 2)$ ve $(3, 3)$ noktalarının etiketi $+1$ olsun. Destek vektörlerini tahmin edin, diğer çarpanları $0$ alarak @eq:ldual-svm-dual dualini çözün ve $w^*$, $\beta^*$ değerlerini ve şeridin genişliğini bulun. Beş kısıtın hepsinin sağlandığını kontrol edin.
:::

::: exercise exr:ldual-die {level=2}
1. @eq:ldual-max-entropy problemindeki Lagrange fonksiyonunu, ortalamalar için $-\theta$ çarpanını ve $\sum_k p_k = 1$ için $\nu$ çarpanını kullanarak $-H$ değerinin minimizasyonu olarak yazın. Bu fonksiyonun $p > 0$ üzerinden infimumunun $\langle \theta, m \rangle - e^{-1-\nu} Z(\theta) - \nu$ olduğunu ve bunun $\nu$ üzerinden maksimumunun $\langle \theta, m \rangle - \log Z(\theta)$ olduğunu gösterin.
2. Ortalaması $3.5$ olan zarlar arasında entropisi en büyük olanın düzgün zar olduğunu gösterin.
3. Ortalama $4.5$ için cevabın $p_k = r^k / \sum_l r^l$ olduğunu gösterin; burada $r > 1$, $\sum_{k=1}^6 (k - 4.5) r^k = 0$ denkleminin çözümüdür. $r$ değerini ikiye bölme yöntemiyle bulun.
:::

::: exercise exr:ldual-diet-range {level=2}
@sec:ldual-sensitivity kısmındaki diyet probleminde $\varepsilon \ge 0$ olmak üzere $N_1$ gereksinimi $4 + \varepsilon$ olsun. En düşük maliyetin, $\varepsilon \le \frac12$ için $7 + \varepsilon$ ve $\frac12 \le \varepsilon \le 8$ için $(34 + 7\varepsilon)/5$ olduğunu gösterin. Her aralıkta dual çözümü ve $\varepsilon \ge 8$ için maliyeti bulun. Maliyet, $\varepsilon$'un dışbükey bir fonksiyonu mudur?
:::

::: exercise exr:ldual-lasso-scalar {level=2}
Bir $b$ sayısı ve $\tau > 0$ için “$\frac12 (x - b)^2 + \tau \lvert x \rvert$ fonksiyonunu minimize edin” problemini çözün ve $A = 1$ alarak onun @eq:ldual-lasso-dual dualini çözün. $y^* = b - x^*$ olduğunu ve ancak ve ancak $\lvert b \rvert \le \tau$ ise $x^* = 0$ olduğunu kontrol edin.
:::

::: exercise exr:ldual-svm-compute {level=2 compute=true}
`SVM` programını @fig:ldual-svm içindeki $18$ nokta üzerinde $C = +\infty$ ile çalıştırın. $w^* = (120, 50)/91$ ve $\beta^* = -449/91$ olduğunu ve üç destek vektörünün kısıtlarını eşitlikle sağladığını kontrol edin. Sonra destek vektörü olmayan bir noktayı çıkarın ve cevabın değişmediğini kontrol edin.
:::

::: exercise exr:ldual-partition-compute {level=2 compute=true}
$n = 12$ ve $i \ne j$ için $W_{ij} = (ij \bmod 7) - 3$, $W_{ii} = 0$ olsun. $2^{12}$ noktanın hepsini deneyerek $p^* = -142$ değerini bulun. Yaklaşık $-155.07$ olan özdeğer sınırını hesaplayın. Sonra $d^* = \max_\mu \big( n \lambda_{\min}(W + \operatorname{diag} \mu) - \sum_i \mu_i \big)$ olduğunu gösterin ve bu içbükey fonksiyonu üst gradyan adımlarıyla tırmanın; $\lambda_{\min}$ için bir birim özvektör $v$ alın ve üst gradyan olarak $n (v_i^2)_i - \mathbf 1$ kullanın. Sonucu $-143.17$ ile karşılaştırın.
:::

::: exercise exr:ldual-lean-weak {level=2 lean=true}
Tek kısıt için zayıf dualite, Lean ile. `⨅ y, F y` terimi `F` fonksiyonunun değerlerinin infimumudur ve `ciInf_le`, değerler alttan sınırlı olduğunda infimumun her değerden en çok o değer kadar olduğunu söyler. Önermeyi ispatlayın.

```lean
import Mathlib

theorem weak_duality (f g : ℝ → ℝ) (lam x : ℝ) (hlam : 0 ≤ lam) (hx : g x ≤ 0)
    (hb : BddBelow (Set.range fun y => f y + lam * g y)) :
    ⨅ y, (f y + lam * g y) ≤ f x := by
  sorry
```
:::

::: lean exr:ldual-lean-weak
:::

::: exercise exr:ldual-saddle-proof {level=3}
@thm:ldual-saddle teoremindeki karşıt yönü ispatlayın. $x^*$ primal optimal, $(\lambda^*, \nu^*)$ dual optimal ve $p^* = d^*$ olsun. Önce her $i$ için $\lambda^*_i g_i(x^*) = 0$ olduğunu, sonra @eq:ldual-saddle eşitsizliklerinin ikisini de gösterin.
:::

::: exercise exr:ldual-sensitivity-proof {level=3}
@thm:ldual-sensitivity teoremindeki türevlerle ilgili ifadeyi ispatlayın. $p^*(u, v) - p^* + \langle \lambda^*, u \rangle + \langle \nu^*, v \rangle$ fonksiyonunun $(0, 0)$ noktasında minimumu olduğunu gösterin ve Fermat kuralını kullanın. Dışbükeylik gerekmez.
:::

::: exercise exr:ldual-subgradient-dual {level=3}
$p^*$ sonlu olsun. $(\lambda, \nu)$ çiftinin ancak ve ancak $-(\lambda, \nu)$ optimal değer fonksiyonunun $(0, 0)$ noktasında bir alt gradyanı ise, yani her $(u, v)$ için $p^*(u, v) \ge p^* - \langle \lambda, u \rangle - \langle \nu, v \rangle$ ise $q(\lambda, \nu) = p^*$ olan bir dual optimal çift olduğunu gösterin. Karşıt yön için önce $\lambda \ge 0$ olduğunu gösterin, sonra $x \in D$ için $u = g(x)$, $v = h(x)$ alın.
:::

::: exercise exr:ldual-von-neumann {level=4 source=vonneumann1928a}
J. von Neumann, @thm:ldual-von-neumann teoremini 1928'de ispatladı. İşte J. Ville'e dayanan, ayırma yoluyla bir ispat.

1. $A$, $m \times n$ boyutlu bir matris olsun. Ya bir $x \in \Delta_n$ için $Ax \le 0$ olduğunu ya da bir $y \in \Delta_m$ için her $j$ için $\langle y, A e_j \rangle > 0$ olduğunu gösterin. Orijini, $\{ Ax + u : x \in \Delta_n , \ u \ge 0 \}$ kapalı dışbükey kümesinden ayırın.
2. $v$, @thm:ldual-von-neumann teoreminin sağ tarafı olsun ve $t < v$ alın. Madde 1'i $A - tJ$ matrisine uygulayın; burada $J$ birlerden oluşan matristir. Sol tarafın en az $t$ olduğu sonucuna varın.
:::

::: exercise exr:ldual-cortes-vapnik {level=4 source=cortes1995}
C. Cortes ve V. Vapnik, $K(a, b) = (1 + \langle a, b \rangle)^2$ gibi polinom çekirdekler kullandılar. $(\pm 1, \pm 1)$ biçimindeki dört noktayı ve $y = a_1 a_2$ etiketlerini alın. Bu, hiçbir doğrunun ayıramadığı XOR örüntüsüdür.

1. $K(a_k, a_l)$ sayılarından oluşan matrisin köşegeninde $9$, başka yerlerde $1$ bulunduğunu gösterin.
2. Çekirdek dualini çözün ve her $k$ için $\lambda_k = \frac18$ olduğunu gösterin.
3. Sınıflandırıcının $\sum_k \lambda_k y_k K(a_k, a) + \beta = a_1 a_2$ olduğunu ve $\beta = 0$ olduğunu gösterin.
:::
