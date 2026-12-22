---
title: Çözümler
source: content/C3-numerical-linear-algebra/07-qr-algorithm/solutions.md
source_hash: "3d2cc6b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qra-subspace
1. $(3, 2)$ elemanı her adımda $0.5 / 2 = 0.25$ katına, $(2, 1)$ elemanı ise $2 / 3$ katına iner.
2. $Q_k$ ortogonal olmak üzere $A_k = Q_k^{\mathsf T} A_{k - 1} Q_k$ olur. Bu yüzden $\bar Q_k = Q_1 \cdots Q_k$ için $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$ olur.
3. $2 - 2 \cos(\pi / 7) = 0.19806$ ve $2 - 2 \cos(2 \pi / 7) = 0.75302$. Oran $0.26303$'tür.
:::

::: answer chk:qra-hessenberg
1. O zaman $P_1$, 1. koordinatta birim dönüşümdür. Sağdan onunla çarpmak 1. sütunu ya da onun yeni sıfırlarını değiştirmez.
2. $4 n^{3} / 3 \approx 1.3 \cdot 10^{9}$ flop.
3. $i > j + 1$ için $h_{ij} = 0$ olur. Simetriden dolayı $j > i + 1$ için $h_{ij} = h_{ji} = 0$ olur.
:::

::: answer chk:qra-step
1. $6 n^{2} = 6 \cdot 10^{6}$ flop. $Z$ ile birlikte $1.2 \cdot 10^{7}$ flop.
2. Matrisin $h_{21}$ elemanı sıfırdır. Özdeğerler 1 ve 3'tür.
3. $G_1$'den sonra $(3, 1)$ konumunda, $G_2$'den sonra $(4, 2)$ konumunda.
:::

::: answer chk:qra-shifts
1. Bir adımdan sonra $10^{-6}$, iki adımdan sonra $10^{-12}$.
2. Bloğun özdeğerleri $1 \pm \sqrt 2$'dir. 0'a yakın olan $1 - \sqrt 2 = -0.414$'tür.
3. Oran 3'tür ve $-1, -3, -9, -27$ elde edilir.
:::

::: answer chk:qra-francis
1. $M e_1 = (1 + 6, 3 \cdot 5, 3 \cdot 6) = (7, 15, 18)$.
2. $(5, 3)$, $(6, 3)$ ve $(6, 4)$ konumlarında.
3. Kademeli bir matrisin küçük özdeğerleri, küçük elemanlardan oluşan bir köşede bulunur. $\lVert H \rVert$ ile yapılan bir test, komşularına göre büyük olan elemanları atar ve bu özdeğerleri bozar.
:::

::: answer chk:qra-schur
1. $1 \pm \sqrt{-2} = 1 \pm i \sqrt 2$.
2. $S$'nin altındaki blok $Q_2^{\mathsf T} A W$'dur. Bu blok ancak ve ancak $A W$, $W$'nin sütunlarının gerdiği uzayda ise sıfırdır.
3. $C$'nin satırları $(0, 0, 6)$, $(1, 0, -11)$ ve $(0, 1, 6)$'dır. Karakteristik polinomu $(x - 1)(x - 2)(x - 3)$'tür.
:::

::: answer chk:qra-symmetric
1. $f(\lambda) = 1 + 0.5 / (1 - \lambda) + 0.5 / (2 - \lambda) = 0$ denkleminden $\lambda^{2} - 4 \lambda + 3.5 = 0$ bulunur. Buradan $\lambda = 2 \pm \sqrt{0.5}$, yani 1.293 ve 2.707 olur. Sonra $1 < 1.293 < 2 < 2.707 < 3$ olur.
2. $m = 2$ için $T_1'$ matrisinin satırları $(a_1, b_1)$ ve $(b_1, a_2 - b_2)$'dir. $T_2'$ matrisinin satırları $(a_3 - b_2, b_3)$ ve $(b_3, a_4)$'tür. $v = e_2 + e_3$'tür.
3. $4 \cdot 2^{-k} \le 10^{-12}$ için $k = 42$ gerekir.
:::

## Alıştırmalar

::: solution exr:qra-unshifted-2x2
$(2, 1)$ ilk sütunu, satırları $\sqrt 5$ üzerinden $(2, -1)$ ve $(1, 2)$ olan $Q$'yu ve satırları $(\sqrt 5, 4 / \sqrt 5)$ ve $(0, 3 / \sqrt 5)$ olan $R$'yi verir. O zaman $R Q$'nun satırları $(2.8, 0.6)$ ve $(0.6, 1.2)$ olur. Eleman, $\lambda_2 / \lambda_1 = 1/3$ katına değil, 0.6 katına indi. Eleman $(\lambda_1 - \lambda_2) \sin\theta \cos\theta$'dır ve $\tan\theta$, 1'den $1/3$'e, yani $1/3$ katına iner. $\theta \to 0$ iken bu çarpan $1/3$'e yaklaşır.
:::

::: solution exr:qra-hessenberg-cost
1\. adımda $m = 3$ olur: soldan $4 \cdot 3 \cdot 4 = 48$ flop, sağdan 48 flop. 2. adımda $m = 2$ olur: $4 \cdot 2 \cdot 3 = 24$ ve $4 \cdot 2 \cdot 4 = 32$. Toplam 152 ($H$'nin yalnızca güncellemeleri; $Q$ biriktirilmiyor), $10 \cdot 64 / 3 \approx 213$ değerinin altındadır, çünkü küçük $n$ için düşük mertebeden terimler önem taşır.
:::

::: solution exr:qra-block-complex
$(a - \lambda)^{2} = b c$ olduğundan $\lambda = a \pm i \sqrt{-b c}$ olur.
:::

::: solution exr:qra-tridiagonal-kept
$H' = Q^{\mathsf T} T Q$ simetriktir ve @prop:qra-step-cost gereğince Hessenberg'dir. Simetrik bir Hessenberg matrisi üç köşegenlidir.
:::

::: solution exr:qra-rayleigh-fails
Önerme için ispatına bakın. $H$'nin satırları $b \ne 0$ olmak üzere $(0, b)$ ve $(b, 0)$ ise kaydırma 0'dır. $H^{2} = b^{2} I$ olduğundan $H = (H / \lvert b \rvert) \cdot \lvert b \rvert I$ bir QR ayrışımıdır. O zaman $R Q = H$ olur.
:::

::: solution exr:qra-first-column
$H e_1$'in sıfırdan farklı iki elemanı vardır. $H (H e_1)$'in ise böyle üç elemanı vardır, çünkü $H$ sıfırdan farklı elemanları en çok bir yer aşağı taşır. Bu, @eq:qra-first-column eşitliğini verir. $\sigma_2 = \bar\sigma_1$ için $s = 2 \operatorname{Re} \sigma_1$ ve $t = \lvert \sigma_1 \rvert^{2}$ olur. İkisi de gerçektir.
:::

::: solution exr:qra-interlace
Karakteristik polinom $g(\lambda) = (d_1 + \rho z_1^{2} - \lambda)(d_2 + \rho z_2^{2} - \lambda) - \rho^{2} z_1^{2} z_2^{2}$'dir. Buradan $g(d_1) = \rho z_1^{2} (d_2 - d_1) > 0$ ve $g(d_2) = \rho z_2^{2} (d_1 - d_2) < 0$ olur. Her iki uçta $g \to +\infty$'dur. Bu yüzden bir kök $(d_1, d_2)$ aralığında, bir kök de $d_2$'nin üstündedir. $\rho < 0$ için işaretler değişir ve $\lambda_1 < d_1 < \lambda_2 < d_2$ olur.
:::

::: solution exr:qra-cuppen-cost
@prop:qra-cuppen-cost ispatına bakın. Her birleştirme için $r^{2}$ maliyetle, $j$ düzeyinin maliyeti $2^{j} (n / 2^{j})^{2} = n^{2} / 2^{j}$ olur ve toplam $2 n^{2}$'nin altındadır.
:::

::: solution exr:qra-exact-shift
@eq:qra-step eşitliğinde $k < n$ için her $r_{kk}$ elemanının büyüklüğü en az $\lvert h_{k + 1, k} \rvert > 0$'dır. $H - \lambda I$ tekil olduğundan $r_{nn} = 0$ olur. Bu yüzden $R Q$'nun son satırı sıfırdır ve $H'$'nin son satırı $\lambda e_n^{\mathsf T}$'dir.
:::

::: solution exr:qra-cyclic
Sondaki bloğun satırları $(0, 0)$ ve $(1, 0)$'dır, bu yüzden $s = t = 0$ ve $M = H^{2}$ olur. Bu bir permütasyon matrisidir, dolayısıyla $M = M \cdot I$ bir QR ayrışımıdır. $M$, $H$ ile değişmeli olduğundan $M^{\mathsf T} H M = H$ olur. Sonuç indirgenmemiştir, bu yüzden @thm:qra-implicit-q gereğince Francis adımı $D H D$'yi verir.
:::

::: solution exr:qra-implicit-q-proof
Teoremin ispatına bakın. Örnek için $Q = I$ ve $V = [e_1, e_3, e_2]$ alın. İkisi de köşegen matris verir: $\operatorname{diag}(1, 1, 2)$ ve $\operatorname{diag}(1, 2, 1)$. İlk sütunları aynıdır ve $e_1$'dir. Sonuçlar indirgenmiş olduğundan teorem uygulanmaz.
:::

::: solution exr:qra-rayleigh-quadratic-proof
Teoremin ispatına bakın. $s = h_{nn} + \eta$ kaydırması için son satır $(\dots, h_{n, n - 1}, -\eta)$ olur ve aynı hesap $\lvert h'_{n, n - 1} \rvert \le \varepsilon (\varepsilon \lvert y \rvert + \lvert x \eta \rvert) / x^{2}$ eşitsizliğini verir. Sondaki bloğun $d = h_{nn}$'e yakın özdeğeri $d + b c / (d - a) + O(\varepsilon^{2})$'dir, dolayısıyla $\eta = O(\varepsilon)$ olur. Bu, $O(\varepsilon^{2})$ verir. $b = c = \varepsilon$ ise $O(\varepsilon^{3})$ verir.
:::

::: solution exr:qra-real-schur-proof
Teoremin ispatına bakın. Tümevarımın her aşamasında, bir sonraki ayrılacak özdeğeri ya da çifti seçin. Bu özdeğer ya da çift baştaki bloğa yerleşir, bu yüzden her sıraya ulaşılabilir.
:::

::: solution exr:qra-secular-proof
Teoremin ispatına bakın. Formül için $\det (D + \rho z z^{\mathsf T} - \lambda I) = \prod_i (d_i - \lambda) + \rho \sum_j z_j^{2} \prod_{i \ne j} (d_i - \lambda)$ olur ve bu $\prod_i (\lambda_i - \lambda)$'ya eşittir. $\lambda = d_j$ alın.
:::

::: solution exr:qra-francis-kublanovskaya
Francis, Rutishauser'in LR algoritmasından yola çıktı ve kararlılık için üçgensel çarpanların yerine ortogonal çarpanları koydu [@francis1961]. İkinci makale kapalı çift kaydırmayı ve pratik algoritmayı verdi [@francis1962]. Kublanovskaya aynı ayrışımı bağımsız olarak önerdi ve modülleri farklı özdeğerler için yakınsamasını inceledi [@kublanovskaya1962].
:::

::: solution exr:qra-wilkinson-global
Wilkinson, son iki köşegen dışı elemandan oluşturulan bir niceliği izler ve bu niceliğin her adımda azaldığını ve sıfıra yaklaştığını gösterir [@wilkinson1968]. Rayleigh kaydırmasının @prop:qra-rayleigh-fails önermesindeki matris gibi sabit noktaları vardır, bu yüzden böyle bir argüman onun için işe yaramaz.
:::

::: solution exr:qra-laplacian
Program şu hataları bulur: 137 çift kaydırma adımından sonra `Francis` için $2.2 \cdot 10^{-14}$, 210 adımdan sonra `SymmetricQR` için $1.0 \cdot 10^{-14}$ ve `DivideConquer` için $6.7 \cdot 10^{-16}$.
:::

::: solution exr:qra-lean-trace
`Matrix.trace_mul_comm` ile $Q$'yu öne alın ve kare matrisler için $Q^{\mathsf T} Q = I$'dan çıkan $Q Q^{\mathsf T} = I$'yı kullanın.

```lean
import Mathlib

open Matrix

theorem qra_trace {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix n n ℝ) (Q : Matrix.orthogonalGroup n ℝ) :
    ((Q : Matrix n n ℝ)ᵀ * A * Q).trace = A.trace := by
  have h : (Q : Matrix n n ℝ) * (Q : Matrix n n ℝ)ᵀ = 1 := by
    have h' : (Q : Matrix n n ℝ)ᵀ * (Q : Matrix n n ℝ) = 1 := by
      simpa [Matrix.star_eq_conjTranspose] using (Matrix.mem_orthogonalGroup_iff' n ℝ).1 Q.2
    exact mul_eq_one_comm.1 h'
  rw [Matrix.trace_mul_comm, ← Matrix.mul_assoc, h, Matrix.one_mul]
```
:::
