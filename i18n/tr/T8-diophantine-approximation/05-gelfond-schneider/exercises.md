---
title: Alıştırmalar
source: content/T8-diophantine-approximation/05-gelfond-schneider/exercises.md
source_hash: "58668f47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dgsc-i-to-i {level=1}
$i^i$ ifadesinin bütün değerlerinin gerçek ve aşkın olduğunu gösterin.
:::

::: exercise exr:dgsc-house-sum {level=1}
$\sqrt2 + \sqrt3$ sayısının ve $(1 + \sqrt2) - \sqrt2$ sayısının evini bulun. Sonra bir sayı cisminin elemanları için $\operatorname{house}(x + y) \geq \operatorname{house}(x) - \operatorname{house}(y)$ olduğunu gösterin.
:::

::: exercise exr:dgsc-siegel-sharp {level=1}
$A \geq 2$ olsun. $Ax_1 - (A-1)x_2 = 0$ denkleminin sıfırdan farklı her tam sayı çözümü için $\lvert x\rvert_\infty \geq A$ olduğunu gösterin. Bunu @lem:dgsc-siegel ile karşılaştırın.
:::

::: exercise exr:dgsc-tower {level=1}
$\bigl(\sqrt2^{\sqrt2}\bigr)^{\sqrt2}$ değerini hesaplayın. Bu, @thm:dgsc-main ile çelişir mi?
:::

::: exercise exr:dgsc-log-elementary {level=2}
$\log3/\log2$ sayısının irrasyonel olduğunu bu bölümün teoremlerini kullanmadan gösterin. Hangi $a, b \geq 2$ tam sayıları için $\log a/\log b$ rasyoneldir?
:::

::: exercise exr:dgsc-two-logarithms {level=2}
$e^{\lambda_1}$ ve $e^{\lambda_2}$ cebirsel olsun, $\lambda_1$, $\lambda_2$ de $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. @thm:dgsc-main yardımıyla bunların $\overline{\mathbb{Q}}$ üzerinde doğrusal bağımsız olduğu sonucunu çıkarın. Bu önermenin de @thm:dgsc-main sonucunu geri verdiğini gösterin.
:::

::: exercise exr:dgsc-integer-triangle {level=2}
Kenar uzunlukları tam sayı olan bir üçgenin bir $\theta$ açısı, $\pi$ sayısının rasyonel bir katıdır. Bu açının $60$, $90$ ya da $120$ derece olduğunu gösterin.
:::

::: exercise exr:dgsc-three-terms {level=2}
$3^x - 2 \cdot 2^x + 1$ fonksiyonunun bütün gerçek sıfırlarını bulun. Sonra $x + 1 - 2^x$ fonksiyonunun tam olarak iki gerçek sıfırı olduğunu gösterin.
:::

::: exercise exr:dgsc-siegel-minkowski {level=2}
@lem:dgsc-siegel içindeki $(a_{ij})$ matrisinin rankı $M$ olsun ve $D$, $M \times M$ boyutundaki minörlerden mutlak değeri en büyük olan biri olsun. @prop:geon-linear-forms yardımıyla, $\lvert x\rvert_\infty \leq (N - M)\lvert D\rvert^{1/(N-M)}$ koşulunu sağlayan bir $x \neq 0$ çözümünün var olduğu sonucunu çıkarın.
:::

::: exercise exr:dgsc-gaussian {level=2}
$M < N$ olsun, $A \geq 1$ bir tam sayı olsun ve $a_{ij} \in \mathbb{Z}[i]$ için $\lvert a_{ij}\rvert \leq A$ olsun. $M$ denklemin, $\lvert x_j\rvert \leq \sqrt2(2NA)^{M/(N-M)}$ koşulunu sağlayan bir $x \in \mathbb{Z}[i]^N$, $x \neq 0$ çözümü olduğunu gösterin.
:::

::: exercise exr:dgsc-ramanujan {level=2}
Bir hesap $e^{\pi\sqrt{163}} = 262537412640768743.99999999999925\ldots$ sonucunu verir. Bu sayının aşkın olduğunu gösterin. En yakın tam sayıya uzaklığı neden daha azını ispatlar?
:::

::: exercise exr:dgsc-beta-rational {level=2}
$\alpha = 2$ ve $\beta = \frac12$ olsun; böylece $\gamma = \sqrt2$ cebirseldir. @prop:dgsc-real-case ispatındaki ve @thm:dgsc-main ispatındaki ilk yanlış adımı bulun.
:::

::: exercise exr:dgsc-rational-power {level=2}
$u^v = 3$ olacak şekilde irrasyonel $u > 0$ ve $v$ gerçek sayıları verin. İrrasyonelliği @thm:dgsc-main kullanmadan ispatlayın. $u$ ve $v$ sayılarının her ikisi de cebirsel olabilir mi?
:::

::: exercise exr:dgsc-integer-power {level=2}
$2^t$ sayısının tam sayı olduğu bütün gerçek $t$ sayılarını bulun. Bunların hangileri rasyonel, hangileri cebirsel ve irrasyonel, hangileri aşkındır?
:::

::: exercise exr:dgsc-derivatives {level=3}
$L = nK$ olsun, $f_1, \dots, f_L$ tam fonksiyonlar olsun ve $\xi_1, \dots, \xi_n \in \mathbb{C}$ olsun. Satırları $\nu \leq L$, sütunları da $\mu \leq n$ ve $0 \leq k < K$ için $(\mu, k)$ olan $f_\nu^{(k)}(\xi_\mu)$ sayılarının $\Delta$ determinantını ele alın.

1. $\Psi(z) = \det\bigl(z^kf_\nu^{(k)}(z\xi_\mu)\bigr)$ fonksiyonunun $0$ noktasında mertebesi en az $L(L-1)/2$ olan bir sıfırı olduğunu ya da her yerde sıfır olduğunu gösterin.
2. @eq:dgsc-functions ile verilen fonksiyonlar ve birbirinden farklı gerçek $\xi_\mu$ noktaları için $\Delta \neq 0$ olduğunu gösterin.
3. Hangi $T_0$ değerleri için $\log\alpha$ sayısının kuvvetleri, geri kalanı @sec:dgsc-real içindeki noktalarda cebirsel olacak şekilde sütunlardan dışarı alınabilir?
:::

::: exercise exr:dgsc-six-proof {level=3}
@thm:dgsc-six için bir ispat verin. Altı sayının hepsinin bir $K$ sayı cisminde olduğunu varsayın. $F(z) = \sum_{0 \leq a, b < q}p_{ab}e^{(ax_1 + bx_2)z}$ fonksiyonunu ve $k_1y_1 + k_2y_2 + k_3y_3$ noktalarını kullanın.
:::

::: exercise exr:dgsc-lower-bound {level=4 source=laurent1994}
$\beta$, derecesi $d$ olan gerçek, irrasyonel bir cebirsel sayı olsun. $\mathbb{Z}$ üzerindeki ilkel minimal polinomunun katsayılarının mutlak değeri en çok $H$ olsun; burada $H \geq 3$. Yalnızca $d$ sayısına bağlı bir $C$ sabiti ile şunu gösterin:
$$ \Bigl\lvert\beta - \frac{\log2}{\log3}\Bigr\rvert \geq \exp\bigl(-C(\log H)^4\bigr) $$
($H^{-C}$ sınırı bilinmektedir ve daha güçlüdür [@baker1975b, Bölüm 3].)
:::

::: exercise exr:dgsc-lean {level=2 lean=true}
$n \geq 2$ bilinmeyenli bir denklem için Siegel lemmasını Lean'de ispatlayın. Mathlib'in matrisler için olan lemmasını kullanabilirsiniz. Norm, koordinatların mutlak değerlerinin en büyüğüdür.

```lean
import Mathlib.NumberTheory.SiegelsLemma

open Matrix

example {n : ℕ} (hn : 2 ≤ n) (a : Fin n → ℤ) :
    ∃ x : Fin n → ℤ, x ≠ 0 ∧ ∑ j, a j * x j = 0 ∧
      ‖x‖ ≤ (n * max 1 ‖a‖) ^ ((1 : ℝ) / (n - 1)) := by
  sorry
```
:::
