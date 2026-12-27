---
title: "Alıştırmalar"
source: content/G12-lie-groups/05-haar-measure/exercises.md
source_hash: "b9e4d542"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lhaa-real-complex {level=1}
$\mathbb{R} \setminus \{0\}$ ve $\mathbb{C} \setminus \{0\}$ çarpımsal gruplarının birer Haar ölçüsünü bulun.
:::

::: exercise exr:lhaa-other-coordinates {level=1}
$a \ne 0$ olan $ax + b$ dönüşümlerini $x \mapsto a(x + s)$ olarak yazın. $(a, s)$ koordinatlarında bir sol ve bir sağ Haar ölçüsü bulun.
:::

::: exercise exr:lhaa-gl {level=1}
$n = 2$ için, $x \mapsto gx$ ve $x \mapsto xg$'nin $4 \times 4$ matrisleriyle, $|\det x|^{-2} \, dx$'in iki yanlı değişmez olduğunu gösterin. $GL(n, \mathbb{C})$ için üs nedir?
:::

::: exercise exr:lhaa-traces {level=1}
Açının yoğunluğundan, $\operatorname{tr} g$ ve $(\operatorname{tr} g)^2$'nin $SO(3)$ üzerindeki ortalamalarını bulun.
:::

::: exercise exr:lhaa-triangular {level=2}
$G$, köşegeni pozitif $t_1, \dots, t_n$ olan $n \times n$ üst üçgen matrislerin grubu olsun. $\Delta_G$'yi, bir sol ve bir sağ Haar ölçüsünü bulun.
:::

::: exercise exr:lhaa-small-angle {level=2}
Rastgele bir dönmenin açısının en çok $t$ olma olasılığını bulun. Küçük $t$ için bunun yaklaşık $t^3/(6\pi)$ olduğunu gösterin ve bu sayıyı @eq:lhaa-exp-density ile açıklayın. Açının ortancasını bulun.
:::

::: exercise exr:lhaa-line-measure {level=2}
$\mathbb{R}^2$'nin doğrularının kümesi üzerindeki her değişmez Radon ölçüsünün $dp \, d\varphi$'nin bir katı olduğunu gösterin. $|p| \, dp \, d\varphi$ değişmez midir?
:::

::: exercise exr:lhaa-perfect {level=2}
Komütatörler $G$ Lie grubunu üretsin. $G$'nin unimodüler olduğunu gösterin. Aynısını $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$ olan bağlantılı bir $G$ için gösterin.
:::

::: exercise exr:lhaa-unique-product {level=2}
$\mathfrak{g} \ne 0$, idealleri yalnızca $0$ ve $\mathfrak{g}$ olan kompakt bir Lie cebiri olsun. Değişmez iç çarpımın bir çarpan farkıyla biricik olduğunu gösterin. $\mathfrak{su}(2)$ üzerinde $-\kappa(X, Y)$ ile $-\operatorname{tr}(XY)$ arasındaki çarpanı bulun.
:::

::: exercise exr:lhaa-su2-mass {level=2}
$SU(2)$'nin $S^3$ metriğindeki $2\pi^2$ toplam kütlesini @prop:lhaa-exp-density önermesinden bulun. Bu, @ex:lhaa-so3-exp örneğindeki $8\pi^2$ sayısıyla nasıl uyuşur?
:::

::: exercise exr:lhaa-first-coordinate {level=2}
$u$, $\mathbb{R}^n$'de rastgele bir birim vektör olsun. $n = 2, 3, 4$ için $u_1$'in yoğunluğunu bulun. Bunların hangisi için $u_1$ düzgün dağılır?
:::

::: exercise exr:lhaa-fixed-point {level=3}
Kompakt bir $G$ Lie grubu, boş olmayan kompakt dışbükey bir $C \subseteq \mathbb{R}^N$ kümesi üzerinde, $0 \le s \le 1$ için $g(sx + (1 - s)y) = s\,gx + (1 - s)\,gy$ olacak biçimde sürekli etki etsin. $G$'nin $C$'de bir sabit noktası olduğunu gösterin. Buradan @thm:lhaa-averaging teoremini yeniden elde edin.
:::

::: exercise exr:lhaa-spheres {level=3}
$S^n$'nin yalnızca $n = 0, 1, 3$ için bir Lie grubu yapısı olduğunu gösterin. $n \ge 2$ olsun.

1. $\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$ olduğunu gösterin. İpucu: bütün parantezler üzerinde $0$ olan bir sol değişmez $1$-form kapalıdır.
2. Değişmez bir iç çarpımla $\langle [X, Y], Z \rangle$'nin, iki yanlı değişmez bir $\varphi \ne 0$ $3$-formu verdiğini gösterin.
3. İki yanlı değişmez bir formun kapalı olduğunu gösterin. İpucu: $g \mapsto g^{-1}$'i kullanın.
4. $\varphi$'nin tam olmadığını gösterin ve sonucu çıkarın.
:::

::: exercise exr:lhaa-finite-quotient {level=3}
$H$, $G$'nin kapalı unimodüler bir alt grubu olsun ve $G/H$'nin $0 < \lambda(G/H) < \infty$ olan bir $\lambda$ değişmez Radon ölçüsü bulunsun. $G$'nin unimodüler olduğunu gösterin. Bu, $ax + b$ dönüşümlerinin grubunun ayrık alt grupları için ne söyler?
:::

::: exercise exr:lhaa-crofton {level=4 source=crofton1868}
$c \colon [0, L] \to \mathbb{R}^2$, $|c'| = 1$ olan sürekli türevlenebilir bir eğri ve $n(p, \varphi)$, $c(s) \in \ell(p, \varphi)$ olan $s$'lerin sayısı olsun.

1. $\int_0^\pi\int_{\mathbb{R}} n(p, \varphi) \, dp \, d\varphi = 2L$ olduğunu gösterin.
2. $B$, iç noktaları olan ve sınırı böyle, çift noktası olmayan kapalı bir eğri olan kompakt dışbükey bir küme olsun. $B$ ile kesişen doğruların ölçüsünün $L$ olduğunu gösterin.
3. $B_1 \subseteq B_2$ böyle iki küme olsun. $L_1 \le L_2$ olduğunu gösterin.
:::

::: exercise exr:lhaa-unitary-moments {level=4 source=collinssniady2006}
$u$, $U(n)$'de $\mu_{U(n)}$ dağılımıyla rastgele olsun. Şu çarpımların ortalamalarını bulun.

1. $u_{ij}$ ve $u_{ij}\overline{u_{kl}}$.
2. $|u_{11}|^4$ ve $n \ge 2$ için $|u_{11}|^2|u_{12}|^2$. İpucu: ilk iki sütunu $45^\circ$ döndürün.
3. $n \ge 2$ için $|u_{11}|^2|u_{22}|^2$ ve $u_{11}u_{22}\overline{u_{12}u_{21}}$.
:::

::: exercise exr:lhaa-two-laws {level=2 compute=true}
Kısım 5.1'deki iki dağılımın her birinden 100 000 rastgele dönme alın ve açının ortalamasını bulun. Sonra her dönmeyi, düşey eksen çevresinde $90^\circ$ açılı $h$ dönmesiyle çarpın ve açının ortalamasını yeniden bulun.
:::

::: exercise exr:lhaa-lean {level=1 lean=true}
Pozitif sayılar üzerindeki $dx/x$'in $c > 0$ ile çarpma altında değişmez olduğunu Lean'de ispatlayın.

```lean
import Mathlib.MeasureTheory.Integral.IntegralEqImproper

open MeasureTheory Set

example (f : ℝ → ℝ) {c : ℝ} (hc : 0 < c) :
    ∫ x in Ioi 0, f (c * x) * x⁻¹ = ∫ x in Ioi 0, f x * x⁻¹ := by
  sorry
```
:::

::: lean exr:lhaa-lean
:::
