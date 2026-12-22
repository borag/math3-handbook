---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/exercises.md
source_hash: "286b4713"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:divl-rational {level=1}
$\mathbb{P}^1$ üzerinde $f = (z^2 - 1)/z$ olsun.

1. $\operatorname{div} f$'yi bulun ve derecesinin $0$ olduğunu kontrol edin.
2. $\operatorname{div}(df)$'yi bulun ve derecesinin $-2$ olduğunu kontrol edin.
:::

::: exercise exr:divl-equivalence {level=1}
1. $\sim$'nin $\operatorname{Div}(X)$ üzerinde bir denklik bağıntısı olduğunu ve $D \sim D'$ ile $E \sim E'$'nin $D + E \sim D' + E'$'yi gerektirdiğini gösterin.
2. $D \geq 0$ ve $\deg D = 0$'ın $D = 0$'ı gerektirdiğini gösterin.
:::

::: exercise exr:divl-sphere-space {level=1}
$\mathbb{P}^1$ üzerinde aşağıdakiler için $L(D)$'nin bir tabanını bulun ve $l(D) = \deg D + 1$ olduğunu kontrol edin:

1. $D = 2 \infty$;
2. $D = [0] + [1]$;
3. $D = 3 \infty - 2 [1]$.
:::

::: exercise exr:divl-base-points {level=1}
$X$, $y^2 = x^5 - 1$ yüzeyi olsun. $0 \leq n \leq 6$ olan her $n$ için $\infty$'un $|n \infty|$'un bir taban noktası olup olmadığına @eq:divl-genus-two-dimensions eşitliğini kullanarak karar verin. Başka hiçbir noktanın $|n \infty|$'un bir taban noktası olmadığını gösterin.
:::

::: exercise exr:divl-sphere-bundle {level=1}
$\mathbb{P}^1$'in $U_0 = \mathbb{C}$, $U_1 = \mathbb{P}^1 \setminus \{ 0 \}$ örtüsünü ve $w = 1/z$'yi kullanın.

1. $f_0 = z (z - 1)$ ve $f_1 = 1 - w$'nin $[0] + [1]$'in yerel denklemleri olduğunu ve $O(2)$'nin geçiş fonksiyonunu verdiklerini gösterin.
2. $O(2)$'nin $s_0 = z^2 + 1$, $s_0 = z$ ve $s_0 = 1$ olan kesitlerinin bölenlerini bulun.
:::

::: exercise exr:divl-torsion {level=2}
$X$, $y^2 = x^5 - 1$ yüzeyi ve $P_+ = (0, i)$ olsun.

1. $\operatorname{div}(y - i) = 5 P_+ - 5 \infty$ olduğunu gösterin.
2. $\operatorname{Cl}^0(X)$ içinde $P_+ - \infty$ sınıfının mertebesinin $5$ olduğunu gösterin.
3. $x - 1$'in ve $dy$'nin bölenlerini bulun.
:::

::: exercise exr:divl-degree-zero {level=2}
$D$, kompakt bir $X$ Riemann yüzeyi üzerinde derecesi $0$ olan bir bölen olsun.

1. $D$ esas ise $l(D) = 1$, aksi hâlde $l(D) = 0$ olduğunu gösterin.
2. $K$, cinsi $1$ olan bir $X$ yüzeyi üzerinde bir kanonik bölen olsun. $K$'nin ancak ve ancak $X$'in sıfırdan farklı holomorf bir diferansiyeli varsa esas olduğu ve bu durumda bu diferansiyelin sıfırı olmadığı sonucunu çıkarın.
:::

::: exercise exr:divl-tensor {level=2}
$D$ ve $E$, kompakt bir Riemann yüzeyi üzerinde bölenler olsun.

1. Ortak bir örtü üzerindeki yerel denklemlerle $O(D) \otimes O(E) \cong O(D + E)$ olduğunu ispatlayın.
2. Kesitlerin çarpımı hangi $L(D) \times L(E) \to L(D + E)$ bilineer dönüşümünü verir? $\deg D < 0$ olduğunda çarpımların $L(D + E)$'yi germek zorunda olmadığını $\mathbb{P}^1$ üzerinde bir örnekle gösterin.
:::

::: exercise exr:divl-torus-functions {level=2}
$X = \mathbb{C}/\Lambda$ olsun.

1. $0 \leq n \leq 4$ için $l(n [0])$'ı, @prop:divl-torus-spaces önermesini kullanmadan, $[0]$'daki kutupların mümkün olan mertebelerinden bulun.
2. $\wp^2$'yi $L(4 [0])$'ın $1, \wp, \wp', \wp''$ tabanında ifade edin.
3. $a \neq b$, $0$'dan farklı ve $a + b \neq 0$ olan noktalar olsun. $L(3 [0])$ içinde $a$, $b$ ve $-(a + b)$'de basit sıfırları ya da çift katlı bir sıfırı olan bir fonksiyonu $\wp$ ve $\wp'$ cinsinden bir determinant olarak yazın.
:::

::: exercise exr:divl-degree-two {level=2}
$X = \mathbb{C}/\Lambda$ olsun ve $D$, $X$ üzerinde derecesi $2$ olan bir bölen olsun.

1. $|D|$'nin, $p + q = S(D)$ olan $[p] + [q]$ bölenlerinden oluştuğunu gösterin.
2. $|D|$'nin taban noktasız olduğunu ve $\varphi_D \colon X \to \mathbb{P}^1$'in derecesinin $2$ olduğunu gösterin.
3. $\varphi_D$'nin dallanma noktalarını bulun.
:::

::: exercise exr:divl-dimension-equality {level=3}
$X$ kompakt bir Riemann yüzeyi ve $D$, derecesi $d \geq 1$ ve $l(D) = d + 1$ olan bir bölen olsun. $X$'in $\mathbb{P}^1$'e biholomorf olduğunu ispatlayın. Önce dereceyi $1$'e düşürün.
:::

::: exercise exr:divl-trivial-bundle {level=3}
$L$, kompakt bir $X$ Riemann yüzeyi üzerinde holomorf bir doğru demeti olsun. @thm:divl-meromorphic-section teoremini kullanmayın.

1. $L$'nin ancak ve ancak sıfırı olmayan holomorf bir kesiti varsa aşikâr olduğunu gösterin.
2. $L$'nin ancak ve ancak hem $L$'nin hem de $L^{-1}$ dualinin sıfırdan farklı holomorf kesitleri varsa aşikâr olduğunu gösterin.
3. $L$'den kendisine her izomorfizmanın bir sabitle çarpma olduğunu gösterin.
:::

::: exercise exr:divl-canonical-metric {level=3}
$\mathbb{P}^1$ üzerinde kanonik demet üzerinde $|dz|^2 = (1 + |z|^2)^2$ ile bir metrik tanımlayın.

1. Bunun $\infty$'un üzerinde de bir metriğe genişlediğini gösterin.
2. Bu metrik için @eq:divl-degree-curvature integralini doğrudan hesaplayın ve $2g - 2$ ile karşılaştırın.
3. $O(1)$ üzerindeki $h_0$ metriği için $\frac{i}{2 \pi} \int_{|z| < R} \Theta$'yı, @eq:divl-fs-disc integralini kullanmadan, disk üzerinde Stokes teoremiyle hesaplayın.
:::

::: exercise exr:divl-quartic {level=3}
$X = \mathbb{C}/\Lambda$ olsun.

1. $1, \wp, \wp', \wp^2$'nin $L(4 [0])$'ın bir tabanı olduğunu gösterin.
2. $\varphi = (1 : \wp : \wp' : \wp^2)$'nin $X$'in $\mathbb{P}^3$'e bir gömmesi olduğunu gösterin ve $\varphi(0)$'ı bulun.
3. Görüntünün, $X_0 X_3 = X_1^2$ ve $X_2^2 = 4 X_1 X_3 - g_2 X_0 X_1 - g_3 X_0^2$ olan iki kuadriğin kesişimi olduğunu gösterin.
:::

::: exercise exr:divl-dedekind-weber {level=4 source=dedekindweber1882}
Dedekind ve Weber bir yüzeyin noktalarını, fonksiyonlarının cisminden geri elde etti. $X$, $h$'nin derecesi $2g + 1$, $g \geq 1$ ve kökleri birbirinden farklı olmak üzere $y^2 = h(x)$ yüzeyi olsun ve $M$, $X$ üzerindeki meromorf fonksiyonların cismi olsun. $M$'nin bir ayrık değerlemesi, $M \setminus \{ 0 \}$'dan $\mathbb{Z}$ üzerine, $v(fg) = v(f) + v(g)$, $f + g \neq 0$ ise $v(f + g) \geq \min(v(f), v(g))$ ve $c \neq 0$ sabitleri için $v(c) = 0$ olan bir $v$ dönüşümüdür. Her $\operatorname{ord}_p$ böyle bir değerlemedir.

1. $v$, $v(x) \geq 0$ olan bir ayrık değerleme olsun. $v(y) \geq 0$ olduğunu ve $I = \{ f \in \mathbb{C}[x, y] : f = 0 \text{ ya da } v(f) > 0 \}$'ın, $\mathbb{C}[x, y]$'nin bir $P \in X$, $P \neq \infty$ noktasında sıfır olan fonksiyonlarının kümesi olduğunu gösterin.
2. $\operatorname{ord}_P f = 0$ olan her $f \in M$'nin, $q_1, q_2 \in \mathbb{C}[x, y]$ ve $q_1(P) \neq 0$, $q_2(P) \neq 0$ olan bir $q_1/q_2$ oranı olduğunu gösterin. Buradan $v = \operatorname{ord}_P$ sonucunu çıkarın.
3. $v(x) < 0$'ın $v = \operatorname{ord}_\infty$ verdiğini gösterin. Demek ki $X$'in noktaları $M$'nin ayrık değerlemelerine karşılık gelir.
:::

::: exercise exr:divl-brill-noether {level=4 source=brillnoether1874}
Brill ve Noether, beklenenden daha büyük aileler içinde hareket eden nokta gruplarını inceledi. $X$ kompakt bir Riemann yüzeyi ve $d \geq 1$ farklı nokta için $D = p_1 + \dots + p_d$ olsun. $\omega_1, \dots, \omega_m$, $\Omega(X)$'in bir tabanı ve $z_k$, $p_k$ merkezli bir harita olsun. $p_k$ yakınında $\omega_i = w_i \, dz_k$ ve $B_{ik} = w_i(p_k)$ yazın.

1. $f \in L(D)$'nin $p_k$ yakınında $1/z_k$'daki katsayısı $c_k$ olsun. Her $i$ için $\sum_k B_{ik} c_k = 0$ olduğunu gösterin.
2. $l(D) \leq d + 1 - \operatorname{rank} B$ sonucunu çıkarın.
3. $X$, $y^2 = x^5 - 1$ yüzeyi olsun ve $p \neq q$, ikisi de $\infty$'dan farklı olmak üzere $D = p + q$ olsun. $x(p) = x(q)$ ise $l(D) = 2$, aksi hâlde $l(D) = 1$ olduğunu gösterin.
:::

::: exercise exr:divl-compute {level=2 compute=true}
$y^2 = x^5 - 1$ için `divisors` paketini ya da kendi yazdığınız bir programı kullanın.

1. $0 \leq n \leq 10$ için $L(n \infty)$'un bir tabanını yazdırın ve $g = 2$ olmak üzere $l(n \infty)$'u $n + 1 - g$ ile karşılaştırın. Sayılar hangi $n$'ler için farklıdır?
2. $x$, $y$ ve $x - 1 + y$'nin bölenlerini yazdırın ve derecelerinin $0$ olduğunu kontrol edin.
:::

::: exercise exr:divl-lean {level=2 lean=true}
Mathlib'de bir $f \colon \mathbb{C} \to \mathbb{C}$ fonksiyonunun bir $U$ kümesi üzerindeki böleni `MeromorphicOn.divisor f U`'dur. Bir sabitin böleninin $0$ olduğunu ve bir $c \neq 0$ sabit çarpanının böleni değiştirmediğini Lean'de ispatlayın. `MeromorphicOn.divisor_const` ve `MeromorphicOn.divisor_const_smul` teoremleri yardımcı olur.

```lean
import Mathlib.Analysis.Complex.Basic
import Mathlib.Analysis.Meromorphic.Divisor

open MeromorphicOn

example (c : ℂ) (U : Set ℂ) : divisor (fun _ : ℂ => c) U = 0 := by
  sorry

example (c : ℂ) (hc : c ≠ 0) (f : ℂ → ℂ) (U : Set ℂ) :
    divisor (c • f) U = divisor f U := by
  sorry
```
:::
