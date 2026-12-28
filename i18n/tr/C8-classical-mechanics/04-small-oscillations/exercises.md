---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/04-small-oscillations/exercises.md
source_hash: "dbf17fdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sosc-two-masses {level=1}
İki eşit $m$ kütlesi iki duvar arasındadır ve sertliği $k$ olan üç eş yayla birleştirilmiştir. Doğru boyunca hareketler için normal frekansları ve modların biçimlerini bulun.
:::

::: exercise exr:sosc-free-chain {level=1}
Bir doğru üzerindeki üç eşit $m$ kütlesi, sertliği $k$ olan iki yayla birleştirilmiştir ve onları başka hiçbir şey tutmaz. Üç $\lambda$ kökünü ve biçimlerini bulun. Hangisi bir sıfır moddur?
:::

::: exercise exr:sosc-peak {level=1}
$y'' + 0.1y' + y = \cos\Omega t$ için, $\Omega = 0.9$, $1$, $1.1$ ve $2$'de periyodik çözümün genliğini bulun. En büyük genlik nerededir ve ne kadardır?
:::

::: exercise exr:sosc-well {level=1}
$L = \frac12v^2 - \frac12q^2 - \frac1q$'nun $q > 0$ üzerindeki denge noktasını bulun. Kararlı mıdır? Küçük salınımların frekansını bulun.
:::

::: exercise exr:sosc-equilibria {level=2}
@prop:sosc-equilibria önermesini ispatlayın.
:::

::: exercise exr:sosc-double {level=2}
İki @eq:lagm-double-equations denkleminden başlayın. Onları $\theta_1 = \theta_2 = 0$'da doğrusallaştırın ve $\nu^2 = 2 \mp \sqrt2$'yi bulun. Sonra aynısını $\theta_1 = 0$, $\theta_2 = \pi$'de yapın ve doğrusallaştırılmış sistemin oradaki hareketlerini betimleyin.
:::

::: exercise exr:sosc-beat-period {level=2}
@ex:sosc-beats örneğinde, @eq:sosc-beats içindeki her iki genlikte de frekansı $\frac12(\nu_2 - \nu_1)$ olan yavaş çarpan vardır. Vurunun periyodunun neden bu sürenin iki katı değil de $2\pi/(\nu_2 - \nu_1)$ olduğunu açıklayın. Zayıf bir yay için bunun $2\pi\sqrt{g/\ell}/\eta$'ya yakın olduğunu gösterin.
:::

::: exercise exr:sosc-co2-modes {level=2}
@ex:sosc-co2 örneğinin köklerini ve biçimlerini herhangi bir $r > 0$ oranı için türetin. $r \to \infty$ iken üç moda ne olur?
:::

::: exercise exr:sosc-stiffer {level=2}
@prop:sosc-stiffer önermesini ispatlayın. $n = 1$ olan, 2. maddenin $U_0$ üzerindeki koşulu olmadan bozulduğu bir örnek verin.
:::

::: exercise exr:sosc-two-forms {level=2}
$\mathbb{R}^2$'nin hiçbir tabanının $\frac12(x^2 - y^2)$ ve $xy$'nin ikisini birden köşegen yapmadığını gösterin.
:::

::: exercise exr:sosc-normal-modes {level=3}
@thm:sosc-normal-modes teoremini @eq:sosc-reduced içindeki $A$ matrisiyle ispatlayın.
:::

::: exercise exr:sosc-lagrange-dirichlet {level=3}
@thm:sosc-lagrange-dirichlet teoremini ispatlayın. Minimumun kesin olduğunu nerede kullandığınızı ve bir komşuluğun neden yettiğini söyleyin.
:::

::: exercise exr:sosc-chain {level=3}
@prop:sosc-chain önermesini ispatlayın. $n$ biçimin ortogonal olduğunu da gösterin.
:::

::: exercise exr:sosc-interlace {level=3}
@prop:sosc-interlace önermesini ispatlayın. Sonra, $\lambda_k$'lerin hepsi farklıysa ve hiçbir $s_k$ biçimi $H$'de bulunmuyorsa, bütün $k$'ler için $\lambda_k < \lambda_k' < \lambda_{k+1}$ olduğunu gösterin.
:::

::: exercise exr:sosc-rayleigh1877 {level=4 source=rayleigh1877}
Rayleigh, The Theory of Sound'da, bir telin en düşük frekansını, telin biçiminin bir tahmininden bulur. Uzunluğu $l$, yoğunluğu $\rho$ ve gerilimi $F$ olan bir telin enerjileri $\frac12\rho\int y_t^2\,dx$ ve $\frac12F\int y_x^2\,dx$'tir. $x = \pm l/2$ uçları sabittir. $n \ge 1$ olmak üzere $y = 1 - \lvert 2x/l\rvert^n$ biçimini alın.

1. Enerjilerin oranının $\nu^2 = \frac{2(n + 1)(2n + 1)}{2n - 1}\,\frac{F}{\rho l^2}$ verdiğini gösterin.
2. En iyi $n$'yi ve çarpanın oradaki değerini bulun. $n = 1$ ve $n = 2$ için olan çarpanlarla ve gerçek $\pi^2$ çarpanıyla karşılaştırın.
3. $y(\pm l/2) = 0$ olan her biçimin en az $\pi^2$ olan bir çarpan verdiğini ispatlayın. $y = \cos(\pi x/l)\,w$ koyun.
:::

::: exercise exr:sosc-kapitza1951 {level=4 source=kapitza1951}
Kapitza, kararlı dik duran sarkacı, bir dikiş makinesinin motoruyla sürülen, $15$ ile $30$ cm arasında bir çubukla gösterdi. Motor dakikada $2000$ ile $7000$ arasında devir yapıyordu ve genlik birkaç milimetreydi. Olayı, açıyı yavaş ve hızlı birer kısma ayırarak açıkladı. $q'' = -\frac1\ell(g - d\,\Omega^2\cos\Omega t)\sin q$ için onu izleyin.

1. $\xi$ küçük ve hızlı olmak üzere $q = \bar{q} + \xi$ olsun. Yalnızca en büyük hızlı terimleri, $\bar{q}$ sabit tutularak $\xi'' = \frac{d\,\Omega^2}{\ell}\cos\Omega t\sin\bar{q}$'yu, tutun ve $\xi$'yi bulun.
2. $\sin q$'yu $\xi$'ye göre birinci mertebeye kadar açın ve bir periyot üzerinden ortalama alın. $\bar{q}'' = -\frac{g}{\ell}\sin\bar{q} - \frac{d^2\Omega^2}{2\ell^2}\sin\bar{q}\cos\bar{q}$ olduğunu gösterin.
3. Bunu $\bar{q}'' = -V'(\bar{q})$ olarak yazın. Bütün denge noktalarını ve kararlılıklarını bulun. Dik konum ne zaman kararlıdır ve çubuk düşmeden ne kadar eğilebilir?
4. Hangi adımlar ispatlanmamıştır?
:::

::: exercise exr:sosc-compute {level=2 compute=true}
$d/\ell = 0.1$ ve $g/\ell = 1$ olan ters sarkacın izini $\Omega = 10, 10.5, \dots, 20$ için hesaplamak üzere `Inverted`'ı kullanın. Bu frekanslardan $\lvert\operatorname{tr}M\rvert < 2$ olan ilki hangisidir? Değerleri $2 - 4\pi^2(\frac12\alpha^2 - 1/\Omega^2)$ ile karşılaştırın.
:::

::: exercise exr:sosc-lean {level=2 lean=true}
Pozitif tanımlı bir matrisin özdeğerlerinin pozitif olduğunu ve $T_0$ ve $U_0$ pozitif tanımlı olduğunda $U_0x = \lambda T_0x$, $x \ne 0$ olan bütün $\lambda$'ların pozitif olduğunu Lean'de ispatlayın. Yararlı olgular `Matrix.PosDef.eigenvalues_pos` ve `Matrix.PosDef.dotProduct_mulVec_pos`'tur.

```lean
import Mathlib.Analysis.Matrix.PosDef

open Matrix

example {n : Type*} [Fintype n] [DecidableEq n] (A : Matrix n n ℝ) (hA : A.PosDef) (i : n) :
    0 < hA.isHermitian.eigenvalues i := by
  sorry

example {n : Type*} [Fintype n] (T U : Matrix n n ℝ) (hT : T.PosDef) (hU : U.PosDef)
    (x : n → ℝ) (hx : x ≠ 0) (c : ℝ) (h : U *ᵥ x = c • (T *ᵥ x)) : 0 < c := by
  sorry
```
:::

::: lean exr:sosc-lean
:::
