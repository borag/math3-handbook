---
title: "Alıştırmalar"
source: content/G12-lie-groups/06-representations-su2/exercises.md
source_hash: "5226342b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sutw-small-products {level=1}
$V_2 \otimes V_2$ ve $V_1 \otimes V_1 \otimes V_1$'i indirgenemez temsillere ayırın. Boyutları kontrol edin.
:::

::: exercise exr:sutw-character-value {level=1}
$V_3$'ün $d(t)$ üzerindeki karakterini $t = \pi/4$'te, @eq:sutw-character ile ve ağırlıklardan hesaplayın.
:::

::: exercise exr:sutw-descend {level=1}
Hangi $V_m$'ler $SO(3)$'ün bir temsilini verir? $V_1 \otimes V_1$ ve $V_1 \otimes V_2$ verir mi?
:::

::: exercise exr:sutw-trace {level=1}
$\begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 3 \\ 0 & 3 & 4 \end{pmatrix}$ matrisini, $I$'nın bir katı artı izi $0$ olan bir matris olarak yazın. İki parçanın kuadratik formları hangi $\mathcal{H}_l$'lerdedir?
:::

::: exercise exr:sutw-squares {level=2}
$\operatorname{Sym}^2 V_m = V_{2m} \oplus V_{2m-4} \oplus \cdots$ ve $\Lambda^2 V_m = V_{2m-2} \oplus V_{2m-6} \oplus \cdots$ olduğunu $T_r$ dönüşümleriyle gösterin.
:::

::: exercise exr:sutw-cubic {level=2}
$x^2y$ ve $xyz$'yi @ex:sutw-cubic örneğindeki gibi parçalarına ayırın. $\mathcal{H}_3$'ün gerçek polinomlardan oluşan öyle bir tabanını bulun ki bir koordinat ekseni çevresinde $90^\circ$ açılı her dönme onları işaret farkıyla permüte etsin.
:::

::: exercise exr:sutw-elastic-law {level=2}
@ex:sutw-elastic örneğindeki esneklik yasasının $21$ katsayısını parçalarına ayırın. Simetrik matrisler üzerinde, bütün dönmelerin koruduğu bağımsız iki kuadratik form bulun.
:::

::: exercise exr:sutw-y-turn {level=2}
$D^2(r(\beta))$ matrisini $x$, $y$, $z$ fonksiyonlarının dönmesinden ve @eq:sutw-linear-functions eşitliğinden bulun.
:::

::: exercise exr:sutw-casimir-polynomials {level=2}
$p \in \mathcal{H}_l$ için $Cp = -l(l + 1)p$'yi doğrudan ispatlayın: polinomlar üzerinde $\sum_k Y_k^2$'yi $|v|^2$, $L$ ve $\mathcal{E} = x\frac{\partial}{\partial x} + y\frac{\partial}{\partial y} + z\frac{\partial}{\partial z}$ ile ifade edin.
:::

::: exercise exr:sutw-u2 {level=2}
$U(2)$'nin sonlu boyutlu bütün indirgenemez temsillerini bulun.
:::

::: exercise exr:sutw-catalan {level=2}
$\int_{SU(2)} \chi_1^{2n} \, dg = \frac{1}{n+1}\binom{2n}{n}$ olduğunu, yani bunun bir Catalan sayısı olduğunu gösterin. Bu sayı $V_1^{\otimes 2n}$'de neyi sayar? Düzgün dağılımlı $t$ için $(2\cos t)^{2n}$'nin ortalaması nedir?
:::

::: exercise exr:sutw-so4 {level=3}
1. $SU(2) \times SU(2)$'nin $V_m \otimes V_n$ üzerinde $(g, h)(v \otimes w) = gv \otimes hw$ ile indirgenemez olarak etki ettiğini ve bunların, onun sonlu boyutlu bütün indirgenemez temsilleri olduğunu gösterin.
2. Bunların hangileri $SO(4)$'ün temsilleridir (@thm:lcor-low-rank)? $\mathbb{C}^4$ hangisidir?
3. $\Lambda^2\,\mathbb{C}^4$'ün, boyutu $3$ olan iki indirgenemez temsilin toplamı olduğunu gösterin.
:::

::: exercise exr:sutw-curvature {level=3}
$\mathbb{R}^3$ üzerinde bir eğrilik tensörü, her vektöre göre doğrusal olan ve $R(y, x, z, w) = -R(x, y, z, w)$, $R(z, w, x, y) = R(x, y, z, w)$ ve $R(x, y, z, w) + R(y, z, x, w) + R(z, x, y, w) = 0$ eşitliklerini sağlayan bir $R(x, y, z, w)$ formudur. Bu formların boyutu $6$ olan bir uzay oluşturduğunu ve bu uzayın $SO(3)$ altında $1 + 5$ olarak parçalandığını gösterin.
:::

::: exercise exr:sutw-triple {level=3}
Hangi $a, b, c$ için $V_a \otimes V_b \otimes V_c$'nin değişmez bir $v \ne 0$ vektörü vardır? Bunun bir çarpan farkıyla biricik olduğunu gösterin ve onu $z, w, u \in \mathbb{C}^2$'nin bir polinomu olarak yazın.
:::

::: exercise exr:sutw-hermite {level=4 source=hermite1854}
$\operatorname{Sym}^n V_m \cong \operatorname{Sym}^m V_n$ olduğunu gösterin. Bu, Hermite karşılıklılık yasasıdır.
:::

::: exercise exr:sutw-coefficients {level=4 source=racah1942}
$M = a + b - 2r$ ve $k = j + r - i$ olsun. @alg:sutw-cg-coefficient içindeki $q_j$ vektöründe $p_i \otimes p_k$'nin katsayısının şu olduğunu gösterin:
$$ \begin{gathered} \frac{\sqrt{(M-j)!\,j!\,(a-i)!\,i!\,(b-k)!\,k!}}{M!\,\nu} \sum_s (-1)^s \binom rs \binom{a-r}{i-s} \binom{b-r}{j-i+s} , \\ \nu^2 = \frac{(r!)^2(a-r)!\,(b-r)!}{M!}\binom{a+b-r+1}{r} . \end{gathered} $$
İpucu: her $\ell$ doğrusal formu için $\ell(z)^M$'yi $(z_1w_2 - z_2w_1)^r\,\ell(z)^{a-r}\ell(w)^{b-r}$'ye götüren bir $V_M \to V_a \otimes V_b$ $G$-dönüşümü bulun.
:::

::: exercise exr:sutw-forms-table {level=2 compute=true}
$\mathbb{R}^3$ üzerindeki $d$ dereceli formların indirgenemez parçalarını ağırlıkları sayarak bulan bir program yazın. Onu $d = 1, \dots, 10$ için çalıştırın ve @thm:sutw-harmonics ile karşılaştırın.
:::

::: exercise exr:sutw-lean {level=1 lean=true}
$\sin t \ne 0$ için karakterlerin değerleri $\chi_1\chi_m = \chi_{m+1} + \chi_{m-1}$ eşitliğini sağlar. Bunu Lean'de bir sinüs özdeşliği olarak ispatlayın. $m = 0$ için son terim $0$'dır.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic

open Real

example (m : ℕ) (t : ℝ) (ht : sin t ≠ 0) :
    sin (2 * t) / sin t * (sin ((m + 1) * t) / sin t) =
      sin ((m + 2) * t) / sin t + sin (m * t) / sin t := by
  sorry
```
:::

::: lean exr:sutw-lean
:::
