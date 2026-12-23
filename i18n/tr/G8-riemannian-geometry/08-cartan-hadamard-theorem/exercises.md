---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/exercises.md
source_hash: "440544b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chad-which {level=1}
$S^3$, $T^3$ ve $\mathbb{R}P^3$ manifoldlarından hangilerinin $K \le 0$ olan bir metriği vardır? Hangilerinin $K < 0$ olan bir metriği vardır?
:::

::: exercise exr:chad-hinge {level=1}
$\mathbb{H}^2$'de uzunluğu $2$ olan iki kenar bir dik açı oluşturuyor. Üçüncü kenarı dört basamakla bulun ve düzlemle karşılaştırın.
:::

::: exercise exr:chad-mobius {level=1}
Satırları $(2, 1)$ ve $(1, 1)$ olan matris, üst yarı düzlem üzerinde $\varphi(z) = \frac{2z + 1}{z + 1}$ ile etki eder. Eksenini ve en küçük yer değiştirmesini bulun. $i$ noktasının yer değiştirmesini denetleyin.
:::

::: exercise exr:chad-plane-rays {level=1}
1. $\mathbb{R}^n$'nin $t \mapsto x + tu$ ve $t \mapsto x' + tu'$ ışınlarının ancak ve ancak $u = u'$ ise asimptotik olduğunu gösterin.
2. Üst yarı düzlemde $c_0(t) = ie^t$ ve $c_1(t) = 1 + ie^t$ olsun. $d(c_0(t), c_1(t))$'yi hesaplayın. $t \ge 0$ için sınırlı mıdır, $t \le 0$ için sınırlı mıdır?
:::

::: exercise exr:chad-sphere-square {level=2}
$p \in S^2$, $r = d(p, \cdot)$ ve $f = \frac{1}{2} r^2$ olsun. $0 < r < \pi$ için $\operatorname{Hess} f$'nin özdeğerlerini bulun. $p$ çevresindeki hangi yuvarlar üzerinde $\operatorname{Hess} f \ge 0$'dır? Hangi $r$ için en az metrik kadardır?
:::

::: exercise exr:chad-product {level=2}
İki Hadamard manifoldunun çarpımının bir Hadamard manifoldu olduğunu gösterin. Çarpanlarının boyutu pozitif olan bir çarpım metriği için hiçbir zaman $K < 0$ olmadığını gösterin.
:::

::: exercise exr:chad-ideal {level=2}
$\alpha(a)$, $\mathbb{H}^2$'de üç kenarı da $a$ olan üçgenin açısı olsun. $\tan^2 \frac{\alpha(a)}{2} = \frac{1}{1 + 2\cosh a}$ olduğunu gösterin. $a \to 0$ ve $a \to \infty$ için açı toplamının limitlerini ve $a \to \infty$ için alanın limitini bulun.
:::

::: exercise exr:chad-no-closed {level=2}
1. Bir Hadamard manifoldunun kapalı jeodeziği olmadığını gösterin.
2. $f \colon \mathbb{R} \to (0, \infty)$ pürüzsüz olsun. $f' > 0$ ise $\mathbb{R} \times S^1$ üzerindeki $dr^2 + f(r)^2 d\theta^2$'nin kapalı jeodeziği olmadığını gösterin. $f = \cosh$ için $r = 0$ çemberinin, parametresi farkıyla, biricik kapalı jeodezik olduğunu gösterin.
:::

::: exercise exr:chad-finite-motions {level=2}
1. $\mathbb{R}^n$'nin sonlu bir izometri grubunun bir sabit noktası olduğunu gösterin. Bir ispatı bir yörüngenin merkeziyle, bir ispatı da ortalamasıyla verin.
2. $\mathbb{R}$'deki $\{0, \frac{1}{4}, 1\}$ kümesinin merkezini ve ortalamasını bulun.
:::

::: exercise exr:chad-projection {level=3}
$C \subseteq H$ kapalı ve dışbükey olsun ve boş olmasın. Bütün $x, y \in H$ için $d(\pi_C(x), \pi_C(y)) \le d(x, y)$ olduğunu gösterin.
:::

::: exercise exr:chad-quadrilateral {level=3}
$x_1, x_2, x_3, x_4 \in H$ olsun ve bunların hiçbir üçü aynı jeodezik üzerinde olmasın. $x_i$'deki açı, devirli sıradaki iki komşusuna giden jeodezikler arasındaki açıdır. Dört açının toplamının en çok $2\pi$ olduğunu gösterin. Eşitlik durumunda, düzlemde dışbükey bir $Q$ dörtgeninin ve köşeleri $x_i$ noktalarına götüren, $d(\Phi(u), \Phi(v)) = |u - v|$ olan bir $\Phi \colon Q \to H$ dönüşümünün var olduğunu gösterin.
:::

::: exercise exr:chad-centre-trivial {level=3}
$M$, $K < 0$ olan, $n \ge 2$ boyutlu, kompakt ve bağlantılı bir manifold olsun. $\pi_1(M)$'nin bütün elemanlarıyla yalnızca birim elemanın değişmeli olduğunu gösterin.
:::

::: exercise exr:chad-normal {level=3}
$M$, @exr:chad-centre-trivial alıştırmasındaki gibi olsun. $\pi_1(M)$'nin her değişmeli normal alt grubunun aşikâr olduğunu gösterin.
:::

::: exercise exr:chad-join {level=3}
$H$, $K \le -1$ olan bir Hadamard manifoldu olsun.

1. @thm:chad-cosine içindeki gibi bir üçgen için $\cosh c \ge \cosh a \cosh b - \sinh a \sinh b \cos \gamma$ olduğunu gösterin.
2. $\sigma$ ve $\rho$, $p$'den çıkan ve aralarındaki açı $\theta > 0$ olan ışınlar olsun. Her $s > 0$ için, $p$'nin $\sigma(s)$ ile $\rho(s)$ arasındaki jeodeziğe $h$ uzaklığının $\tanh h \le \cos \frac{\theta}{2}$ eşitsizliğini sağladığını gösterin.
3. $\xi, \eta \in H(\infty)$ farklı olsun. $t \to \infty$ iken $c(t) \to \xi$ ve $t \to -\infty$ iken $c(t) \to \eta$ olan birim hızlı bir $c \colon \mathbb{R} \to H$ jeodeziğinin var olduğunu gösterin. Bu, iki yarısının bu sınıflardaki ışınlar olduğu anlamına gelir. $c$'nin, parametrenin kaydırılması farkıyla, biricik olduğunu gösterin.
:::

::: exercise exr:chad-byers {level=4 source=byers1970}
$M$, $K < 0$ ile kompakt ve bağlantılı olsun. $\pi_1(M)$'nin birden çok elemanı olan her çözülebilir alt grubunun sonsuz devirli olduğunu gösterin.
:::

::: exercise exr:chad-milnor {level=4 source=milnor1968}
$M$, $K < 0$ olan, $n \ge 2$ boyutlu, kompakt ve bağlantılı bir manifold olsun. $p$, $H$ evrensel örtüsünün bir noktası olsun ve $N(r)$, $d(p, \gamma p) \le r$ olan $\gamma$ güverte dönüşümlerinin sayısı olsun.

1. Öyle $C, \lambda > 0$ sayılarının var olduğunu gösterin ki bütün $r \ge 0$ için $N(r) \ge Ce^{\lambda r}$ olsun.
2. $S$, $\pi_1(M)$'nin sonlu bir üreteç kümesi olsun. $S \cup S^{-1}$'den en çok $k$ çarpanın çarpımı olan elemanların sayısının $k$'ye göre en az üstel olarak büyüdüğünü gösterin.
:::

::: exercise exr:chad-hundred-centres {level=2 compute=true}
$\mathbb{H}^2$'nin, sabit bir noktaya uzaklığı en çok $2$ olan on rastgele noktasından oluşan $100$ küme alın. Her kümenin merkezini paketin `Ball` fonksiyonuyla hesaplayın.

1. Yuvarların kaçını iki nokta belirler? `Ball` kaç tur gerektirir?
2. Merkeze uzaklık en çok $0.01$ kalana kadar @alg:chad-centre kaç adım gerektirir? @prop:chad-rate önermesinin istediği adım sayısıyla karşılaştırın.
:::

::: exercise exr:chad-lean {level=2 lean=true}
$m$, bir iç çarpım uzayında $x$ ile $y$'nin orta noktası olsun. @eq:chad-cat0 eşitsizliğinin $t = \frac{1}{2}$ için eşitlik durumunu Lean'de ispatlayın.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (x y z : V) :
    ‖z - (1 / 2 : ℝ) • (x + y)‖ ^ 2 =
      1 / 2 * ‖z - x‖ ^ 2 + 1 / 2 * ‖z - y‖ ^ 2 - 1 / 4 * ‖x - y‖ ^ 2 := by
  sorry
```
:::
