---
title: "Alıştırmalar"
source: content/G12-lie-groups/02-exponential-map/exercises.md
source_hash: "ae6807d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gexp-axb {level=1}
$G$, $a > 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu olsun. $\exp(x, y)$'yi $\begin{pmatrix} x & y \\ 0 & 0 \end{pmatrix}$ matrisinin kuvvet serisinden hesaplayın. $\exp$'in $\mathfrak{g}$'den $G$ üzerine bir difeomorfizma olduğunu gösterin ve $(x, y) * (x', y')$ için kapalı bir formül bulun.
:::

::: exercise exr:gexp-right-angles {level=1}
$\mathbf{a} = (\frac{\pi}{2}, 0, 0)$ ve $\mathbf{b} = (0, \frac{\pi}{2}, 0)$ için $\exp\hat{\mathbf{b}} \exp\hat{\mathbf{a}}$'nın dönme vektörünü bulun. Bu dönme ile $\exp\hat{\mathbf{a}} \exp\hat{\mathbf{b}}$ arasındaki açı nedir?
:::

::: exercise exr:gexp-degree-two {level=1}
$X$ ve $Y$ matris olsun. $e^X$ ve $e^Y$'nin kuvvet serilerini çarpın ve çarpımı logaritmanın serisinde yerine koyun. $\log(e^X e^Y)$'nin derecesi $2$ olan terimlerinin $\frac{1}{2}(XY - YX)$ olduğunu gösterin.
:::

::: exercise exr:gexp-heisenberg {level=1}
$X$ ve $Y$ kesin üst üçgen $3 \times 3$ matrisler olsun. $e^X e^Y$ ve $e^{X + Y + \frac{1}{2}[X, Y]}$'yi hesaplayın ve karşılaştırın. $\exp$'in bu Lie cebirinden, köşegeninde birler bulunan üst üçgen matrislerin $\mathrm{Heis}$ grubu üzerine birebir örten bir dönüşüm olduğunu gösterin.
:::

::: exercise exr:gexp-unitary {level=2}
$\exp$'in $\mathfrak{u}(n)$'yi $U(n)$ üzerine ve $\mathfrak{su}(n)$'yi $SU(n)$ üzerine götürdüğünü gösterin.
:::

::: exercise exr:gexp-sl2 {level=2}
$\exp \colon \mathfrak{sl}(2, \mathbb{R}) \to SL(2, \mathbb{R})$'nin görüntüsünün $\{ g : \operatorname{tr} g > -2 \} \cup \{-I\}$ olduğunu gösterin.
:::

::: exercise exr:gexp-so3-dexp {level=2}
$\mathbf{a} \in \mathbb{R}^3$ ve $\theta = |\mathbf{a}| > 0$ olsun. $\mathfrak{so}(3)$, $\mathbb{R}^3$ olarak yazılırsa
$$ \beta(\operatorname{ad} \hat{\mathbf{a}}) = I - \frac{1 - \cos\theta}{\theta^2} \, \hat{\mathbf{a}} + \frac{\theta - \sin\theta}{\theta^3} \, \hat{\mathbf{a}}^2 , $$
olduğunu gösterin. Tersini aynı biçimde bulun ve hangi $\theta$ için var olduğunu söyleyin.
:::

::: exercise exr:gexp-su2-singular {level=2}
@ex:gexp-su2 örneğindeki gibi $\theta = |\mathbf{a}| > 0$ olan $X \in \mathfrak{su}(2)$ için $\det \beta(\operatorname{ad} X) = \big( \frac{2}{\theta} \sin\frac{\theta}{2} \big)^2$ olduğunu gösterin. $\exp \colon \mathfrak{su}(2) \to SU(2)$'nin yerel difeomorfizma olmadığı bütün noktaları ve orada $d\exp_X$'in çekirdeğini ve görüntüsünü bulun. $\exp$ böyle bir noktanın yakınında birebir midir?
:::

::: exercise exr:gexp-closed-rn {level=2}
$H$, $\mathbb{R}^n$'nin kapalı bir alt grubu olsun. $H = \mathbb{R} v_1 + \dots + \mathbb{R} v_p + \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$ olan doğrusal bağımsız $v_1, \dots, v_{p + q}$ vektörlerini bulun.
:::

::: exercise exr:gexp-degree-four {level=2}
$Z_3 = \frac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big)$ ve $Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$ eşitliklerini @prop:gexp-recursion önermesinden elde edin.
:::

::: exercise exr:gexp-symmetric {level=3}
$\log\big( \exp(\frac{1}{2} X) \exp(Y) \exp(\frac{1}{2} X) \big)$'in derecesi çift sayı olan hiçbir terimi olmadığını gösterin. Derecesi $3$ olan terimi hesaplayın.
:::

::: exercise exr:gexp-unipotent {level=3}
$N$, köşegeninde birler bulunan gerçek üst üçgen $n \times n$ matrislerin grubu ve $\mathfrak{n}$ onun Lie cebiri olsun. $\exp \colon \mathfrak{n} \to N$'nin bir difeomorfizma olduğunu ve $\exp$ ile $\log$'un polinom dönüşümler olduğunu gösterin. Bundan, her $\mathfrak{h} \subseteq \mathfrak{n}$ alt cebiri için $\exp \mathfrak{h}$'nin kapalı bir alt grup olduğunu çıkarın.
:::

::: exercise exr:gexp-borel {level=3}
$F \colon G \to H$, Lie gruplarının Borel ölçülebilir olan ve sürekli olduğu varsayılmayan bir homomorfizması olsun. $F$'nin sürekli, dolayısıyla pürüzsüz olduğunu gösterin. Önce $G = \mathbb{R}$ alın ve Lebesgue ölçüsü pozitif olan bir $E \subset \mathbb{R}$ [[borel-set|Borel kümesi]] için $s, t \in E$ olan $s - t$ farklarının kümesinin $0$ çevresinde bir aralık içerdiğini kullanın (@exr:omeas-steinhaus).
:::

::: exercise exr:gexp-sl2c {level=3}
$\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})$'nin örten olmadığını, $\exp \colon \mathfrak{sl}(2, \mathbb{C}) \to SL(2, \mathbb{C})/\{I, -I\}$'nin ise örten olduğunu gösterin.
:::

::: exercise exr:gexp-goldberg {level=4 source=goldberg1956}
$\log(e^x e^y) = \sum_w c_w w$'yi, birbiriyle değişmeli olmayan iki harfin kelimeleri üzerinden bir toplam olarak yazın. $\gamma_1 = 1$ ve $s \ge 2$ için $s \gamma_s(t) = \frac{d}{dt} \big( t(1 - t) \gamma_{s - 1}(t) \big)$ olsun. $w$, uzunlukları $s_1, \dots, s_m$ olan, eşit harflerden oluşan $m$ bloktan oluşsun ve $w$, $x$ ile başlasın. Şunu gösterin:
$$ c_w = \int_0^1 a_m(t) \, \gamma_{s_1}(t) \cdots \gamma_{s_m}(t) \, dt , \qquad a_{2k + 1} = t^k (t - 1)^k , \quad a_{2k} = -t^{k - 1} (t - 1)^k . $$
$w$, $y$ ile başlarsa ne değişir? $xy$, $xxy$, $xyx$ ve $xyxy$ için $c_w$'yi bulun. İpucu: $\log(1 + u) = \int_0^1 \frac{u}{1 + tu} \, dt$.
:::

::: exercise exr:gexp-zassenhaus {level=4 source=zassenhaus1938}
Her $G$ Lie grubunda $e$'nin şu özelliği taşıyan bir $U$ komşuluğu olduğunu gösterin: $G$'nin ayrık bir $\Gamma$ alt grubu $U$'nun elemanlarıyla üretiliyorsa $\Gamma$ nilpotenttir. İpucu: $e$'nin yakınında iki elemanın komütatörü her birinden çok daha kısadır.
:::

::: exercise exr:gexp-radius {level=2 compute=true}
$X = \theta\hat{\mathbf{e}}_1$ ve $Y = \theta\hat{\mathbf{e}}_2$, $\mathfrak{so}(3)$'te olsun; öyle ki $e^X$ ve $e^Y$, $x$ ekseni ve $y$ ekseni çevresinde aynı $\theta$ açısıyla dönmelerdir. $Z_n(\theta) = \theta^n Z_n(1)$, $X * Y$'nin kısımları olsun. $\sum Z_n(\theta)$'nın yakınsadığı en büyük $\theta$'yı, $n = 60$'a kadar $|Z_n(1)|^{-1/n}$ sayılarından tahmin edin. Sonra bu yarıçapı tam olarak bulmak için karmaşık $\theta$ ile @eq:gexp-quaternion eşitliğini kullanın.
:::

::: exercise exr:gexp-lean {level=2 lean=true}
Birbiriyle değişmeli iki karmaşık $n \times n$ matris için $e^{A + B} = e^A e^B$ olduğunu gösterin. Bunu Mathlib ile Lean'de ispatlayın.

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B := by
  sorry
```
:::

::: lean exr:gexp-lean
:::
