---
title: "Alıştırmalar"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/exercises.md
source_hash: "02232d66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dzet-gauss-ten {level=1}
$K = \mathbb{Q}(i)$ için $\zeta_K(s)$'nin ilk on katsayısını yazın ve ortaya çıkan her norm için bir ideal belirtin.
:::

::: exercise exr:dzet-eisenstein {level=1}
$K = \mathbb{Q}(\sqrt{-3})$ için $\zeta_K(s)$'nin $s = 1$'deki rezidüsünü hesaplayın.
:::

::: exercise exr:dzet-minus-seven {level=1}
$h(-7)$'yi @thm:dzet-finite-formula ile hesaplayın.
:::

::: exercise exr:dzet-euler-five {level=1}
$K = \mathbb{Q}(\sqrt[3]2)$ için $\zeta_K(s)$'nin $p = 5$'teki çarpanını bulun. Sonra $2$'deki ve $7$'deki çarpanları bulun.
:::

::: exercise exr:dzet-half-plane {level=2}
@prop:dzet-half-plane önermesini ispatlayın.

1. $\sigma = \operatorname{Re} s > 0$ olsun. $\lvert m^{-s} - (m+1)^{-s}\rvert \leq \lvert s\rvert\int_m^{m+1}x^{-\sigma-1}\,dx$ olduğunu gösterin.
2. $\sum_{m=M+1}^{N}a_mm^{-s}$'yi $A(m)$ sayılarıyla yazın, onu $\sigma > b$ için sınırlayın ve 1. maddeyi ispatlayın.
3. Madde 2'yi ispatlamak için 1. maddeyi $a_mm^{-s_0}$ katsayılarına uygulayın.
:::

::: exercise exr:dzet-euler {level=2}
@prop:dzet-euler önermesini ispatlayın. Normu en çok $X$ olan asal idealler üzerinden çarpımı, normu en çok $X$ olan idealler üzerinden toplamla karşılaştırın.
:::

::: exercise exr:dzet-minus-163 {level=2}
$K = \mathbb{Q}(\sqrt{-163})$ olsun. Her $p < 41$ asalı $K$'de atıldır ve $h_K = 1$'dir. $L(1, \chi_{-163})$ serisinin ilk on iki terimini yazın ve toplamını bulun. $\zeta_K$'nin rezidüsü neden bu kadar küçüktür?
:::

::: exercise exr:dzet-quadratic {level=2}
$K$, diskriminantı $d$ olan bir kuadratik cisim olsun. $\operatorname{Re} s > 1$ için $\zeta_K(s) = \zeta(s)L(s, \chi_d)$ olduğunu ispatlayın.
:::

::: exercise exr:dzet-disc {level=2}
$N(t)$, $\mathbb{Z}^2$'nin $x^2 + y^2 \leq t^2$ diskindeki noktalarının sayısı olsun. $t \geq 1$ için $\lvert N(t) - \pi t^2\rvert \leq 7t$ olduğunu gösterin. Her noktaya, merkezi o noktada olan bir birim kare koyun.
:::

::: exercise exr:dzet-zeta-eight {level=2}
$\mathbb{Q}(\zeta_8)$'de hangi asallar tam parçalanır? En küçük beşini ve yoğunluğu verin. Tek sayı olan öteki her asalın $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt2)$, $\mathbb{Q}(\sqrt{-2})$ cisimlerinden tam olarak birinde parçalandığını gösterin.
:::

::: exercise exr:dzet-half-sum {level=3}
Bir $d < -4$ temel diskriminantı için @eq:dzet-half-sum eşitliğini ispatlayın. Tek sayı olan $d$ için bütün $a\chi_d(a)$'ların toplamını iki yolla yazın: $a$, $\lvert d\rvert - a$ çiftleriyle ve $2a$, $\lvert d\rvert - 2a$ çiftleriyle. Çift $d$ için önce, tek sayı olan $a$ için $\chi_d(a + \lvert d\rvert/2) = -\chi_d(a)$ olduğunu gösterin.
:::

::: exercise exr:dzet-residues {level=3}
$p > 3$, $p \equiv 3 \pmod 4$ olan bir asal olsun. $0$ ile $p/2$ arasında karesel kalanların, kalan olmayanlardan daha çok olduğunu gösterin. $p \equiv 3 \pmod 8$ ise farkın $3$'e bölündüğünü gösterin.
:::

::: exercise exr:dzet-bauer {level=3}
@cor:dzet-bauer sonucunu ispatlayın. Önce, bir asalın ancak ve ancak $K$'de ve $L$'de tam parçalanıyorsa $KL$ bileşik cisminde tam parçalandığını gösterin.
:::

::: exercise exr:dzet-no-root {level=3}
$f \in \mathbb{Z}[x]$ monik, indirgenemez ve derecesi en az $2$ olsun. Sonsuz sayıda $p$ asalı için $f$ polinomunun $p$ modülünde hiçbir kökü olmadığını gösterin. @lem:dzet-degree-one lemmasını ve tam parçalanan asalları kullanın.
:::

::: exercise exr:dzet-cube-coefficients {level=3}
$a_m$, $\mathbb{Z}[\sqrt[3]2]$'de normu $m$ olan ideallerin sayısı olsun. Her $p$ asalı ve $k \geq 0$ için $a_{p^k}$'yi bulun. Sonra $a_1, \dots, a_{12}$'yi ve $a_{775}$'i hesaplayın ve $I_K(10) = 9$ olduğunu kontrol edin.
:::

::: exercise exr:dzet-perlis {level=4 source=perlis1977}
$\alpha = \sqrt[8]3$ ve $\beta = \sqrt[8]{48} = \sqrt2\,\alpha$ pozitif gerçek sayılar ve $K = \mathbb{Q}(\alpha)$ ve $L = \mathbb{Q}(\beta)$ olsun.

1. $16$'nın, tek sayı olan her asal modülünde bir sekizinci kuvvet olduğunu gösterin. $p \nmid 6$ için $K$'de ve $L$'de $p$'nin üstündeki asalların kalan sınıfı derecelerinin aynı olduğu sonucunu çıkarın.
2. $K$ ve $L$'nin $3$'ün üstünde tek bir asalı ve $2$'nin üstünde tek bir asalı olduğunu ve hepsinin kalan sınıfı derecesinin $1$ olduğunu gösterin. $2$ ve $L$ için $b = \sqrt[4]3$, $M = \mathbb{Q}(b)$ ve $\pi = b - 1$ olsun ve $u = 2b/\pi^4 \equiv 1 + \pi \pmod{\pi^2}$ ile $L = M(\sqrt u)$ olduğunu gösterin.
3. $\zeta_K = \zeta_L$ olduğunu ve $K$ ile $L$'nin izomorf olmadığını gösterin.
:::

::: exercise exr:dzet-compute-hr {level=2 compute=true}
$x^3 - 2$, $x^3 - x - 1$, $x^3 + x^2 - 2x - 1$ ve $x^3 - x^2 - 3x - 3$'ün köklerinin cisimleri için $I_K(10^5)$'i ve ondan $h_KR_K$'nin bir yaklaşık değerini bulan bir program yazın. Diskriminantları $-108$, $-23$, $49$ ve $-300$'dür ve her seferinde $\mathbb{Z}[a]$ tam sayılar halkasıdır. Son cisim, @ex:nrmd-cube-root-10 örneğindeki $\mathbb{Q}(\sqrt[3]{10})$'dur. Bölüm 7'nin regülatörleriyle karşılaştırın.
:::

::: exercise exr:dzet-lean {level=2 lean=true}
Mathlib'de `riemannZeta_residue_one` teoremi, $s \to 1$ için $(s - 1)\zeta(s) \to 1$ olduğunu söyler. Demek ki $\zeta(s)$'nin $1$'deki rezidüsü $1$'dir. Bunu kullanarak Lean'de $\zeta(s)^2$'nin orada mertebesi $2$ olan bir kutbu olduğunu gösterin.

```lean
import Mathlib.NumberTheory.LSeries.RiemannZeta

open Filter Topology in
example : Tendsto (fun s : ℂ => (s - 1) ^ 2 * riemannZeta s ^ 2)
    (𝓝[≠] 1) (𝓝 1) := by
  sorry
```
:::
