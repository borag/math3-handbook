---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/11-symmetric-spaces/exercises.md
source_hash: "5ffbabf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rsym-cylinder {level=1}
$S^1 \times \mathbb{R}$'nin $(e^{ia}, b)$ noktasındaki simetrisini ve bunun bütün sabit noktalarını bulun.
:::

::: exercise exr:rsym-diagonal {level=1}
$\mathcal{P}_3$'te $d(\operatorname{diag}(1, 2, 4), \operatorname{diag}(2, 2, 1))$'i ve aralarındaki jeodeziğin orta noktasını hesaplayın.
:::

::: exercise exr:rsym-rank-products {level=1}
$S^2 \times S^2$'nin ve $T^2$'nin rankını bulun. Her birinde bir maksimal düz altmanifold söyleyin.
:::

::: exercise exr:rsym-h2-brackets {level=1}
$E_1 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, $E_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $U = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ olsun. Üç parantezi hesaplayın ve $\mathbb{H}^2$'nin çifti için @eq:rsym-brackets bağıntılarını kontrol edin.
:::

::: exercise exr:rsym-product {level=2}
$M$ ve $N$ bağlantılı Riemann manifoldları olsun. $M \times N$'nin ancak ve ancak $M$ ve $N$'nin ikisi de simetrikse simetrik olduğunu gösterin.
:::

::: exercise exr:rsym-transport {level=2}
$M$ bir simetrik uzay ve $c$, $p$'den $q$'ya bir kırık jeodezik olsun. $c$ boyunca paralel taşımanın, $M$'nin bir izometrisinin $p$'deki türevi olduğunu gösterin. Demek ki $q = p$ için bu, $p$'yi sabit bırakan bir izometrinin türevidir. $S^2$ üzerinde, üç dik açısı olan bir üçgen için bu hangi izometridir?
:::

::: exercise exr:rsym-invariance {level=2}
$A, B \in \mathcal{P}_n$ ve $C \in \mathrm{GL}(n, \mathbb{R})$ için $d(A, B) = d(A^{-1}, B^{-1}) = d(CAC^{\mathsf{T}}, CBC^{\mathsf{T}})$ olduğunu gösterin. $\mathcal{P}_n$'nin, $A$ ile $B$'nin yerini değiştiren bir izometrisini bulun.
:::

::: exercise exr:rsym-closed-geodesics {level=2}
$M$, rankı $1$ olan kompakt bir simetrik uzay olsun. Bütün jeodeziklerinin kapalı olduğunu ve birim hızda hepsinin en küçük periyodunun aynı olduğunu gösterin. $\{\exp(tX)\}$'in $G$'deki kapanışını ele alın.
:::

::: exercise exr:rsym-determinant {level=2}
$\gamma$, $\mathcal{P}_n$'nin $A$'dan $B$'ye jeodeziği olsun. $\det \gamma(t) = (\det A)^{1 - t}(\det B)^t$ olduğunu gösterin. $0 \le t \le 1$ için $\det((1 - t)A + tB)$'nin en az bu kadar büyük olduğunu gösterin. Ne zaman eşittirler?
:::

::: exercise exr:rsym-abelian {level=3}
Bir simetrik uzayın temel grubunun değişmeli olduğunu gösterin. Önce $p$'deki simetrinin $p$'deki bir jeodezik ilmeğe ne yaptığını bulun.
:::

::: exercise exr:rsym-cpn-dual {level=3}
$n \ge 2$ olsun ve $\mathfrak{p}$, $(\mathrm{SU}(n + 1), \mathrm{S}(\mathrm{U}(1) \times \mathrm{U}(n)))$ çifti için, $v \in \mathbb{C}^n$ ve $|X_v| = |v|$ ile $X_v = \begin{pmatrix} 0 & -v^* \\ v & 0 \end{pmatrix}$ matrislerinin uzayı olsun.

1. Ortonormal $v, w$ için $K(X_v, X_w)$'yi parantezlerle hesaplayın ve @eq:rcur-cpn ile karşılaştırın.
2. Dual uzayın eğrilikleri hangileridir? Hangi tamamen jeodezik yüzeylerin eğrilikleri uç değerlerdir?
:::

::: exercise exr:rsym-conjugate {level=3}
$X \in \mathfrak{p}$ bir birim vektör ve $\gamma(t) = \exp(tX)o$ olsun. $(\operatorname{ad} X)^2$'nin $\mathfrak{p}$'nin simetrik bir dönüşümü olduğunu ve $o$'nun $\gamma$ boyunca eşlenik noktalarının, bu dönüşümün $-\lambda^2 < 0$ özdeğerleri için $m = 1, 2, \dots$ ile $\gamma(\frac{\pi m}{\lambda})$'lar olduğunu gösterin. Katlılıkları nedir? $S^n$'yi, $\mathbb{C}P^n$'yi ve kompakt olmayan tipi kontrol edin.
:::

::: exercise exr:rsym-polar {level=3}
$g \in \mathrm{GL}(n, \mathbb{R})$ olsun. $\mathcal{P}_n$'nin $1$'den $gg^{\mathsf{T}}$'ye jeodeziğini kullanarak, tam olarak bir $p \in \mathcal{P}_n$ ve tam olarak bir $k \in \mathrm{O}(n)$ ile $g = pk$ olduğunu gösterin. $(p, k) \mapsto pk$'nin, $\mathcal{P}_n \times \mathrm{O}(n)$'den $\mathrm{GL}(n, \mathbb{R})$ üzerine bir difeomorfizma olduğunu gösterin.
:::

::: exercise exr:rsym-sl3 {level=3}
$V, W$, $\mathcal{P}_3^1$'in $1$'deki ortonormal teğet vektörleri olsun. $-\frac{1}{2} \le K(V, W) \le 0$ olduğunu gösterin. Hangi düzlemler için $K = 0$'dır? $e^{tV}$ jeodeziğini kaç maksimal düz altmanifold içerir?
:::

::: exercise exr:rsym-tori {level=4 source=hunt1956b}
$U$, Lie cebiri $\mathfrak{u}$ olan ve iki yanlı değişmez bir metriği olan kompakt bağlantılı bir matris grubu olsun.

1. $\mathfrak{t} \subseteq \mathfrak{u}$ maksimal değişmeli bir alt uzay olsun. Yalnızca $\mathfrak{t}$'nin elemanlarıyla değişmeli olan bir $H \in \mathfrak{t}$ bulunduğunu gösterin.
2. Her $X \in \mathfrak{u}$ için $\mathrm{Ad}(u)X \in \mathfrak{t}$ olan bir $u \in U$ bulunduğunu gösterin.
3. $U$'nun bütün maksimal simitlerinin eşlenik olduğunu ve $U$'nun her elemanının bunlardan birinin içinde olduğunu gösterin.
:::

::: exercise exr:rsym-negative {level=4 source=helgason2001}
$M$, $K < 0$ ve $\dim M \ge 2$ ile kompakt ve yerel simetrik olsun. $\tilde{M}$ evrensel örtüsünün, kompakt olmayan tipten ve rankı $1$ olan bir simetrik uzay olduğunu ve $\tilde{M}$'nin izometrilerinin birim teğet vektörler üzerinde geçişli olduğunu gösterin. Sonra bu uzayların listesini kaynakta bulun.
:::

::: exercise exr:rsym-newton {level=2 compute=true}
On rastgele pozitif tanımlı $3 \times 3$ matris alın ve kütle merkezlerini Newton adımlarıyla hesaplayın. $\frac{1}{2}d(\cdot, A)^2$'nin $X$'teki Hesse formu, $S$'nin $L = \log(X^{-1/2}AX^{-1/2})$'nin özvektörlerinden oluşan bir tabandaki $(a, b)$ elemanını $\kappa\coth\kappa$ ile çarpar; burada $L$'nin $\mu_a, \mu_b$ özdeğerleri için $\kappa = \frac{1}{2}|\mu_a - \mu_b|$'dir ($\kappa = 0$ için çarpan $1$'dir). Adım sayısını @alg:rsym-mean algoritmasınınkiyle karşılaştırın ve $A \mapsto CAC^{\mathsf{T}}$ altındaki değişmezliği kontrol edin.
:::

::: exercise exr:rsym-lean {level=2 lean=true}
@eq:rsym-brackets içindeki üçüncü kuralı Lean'de ispatlayın.

```lean
example {L : Type*} [LieRing L] [LieAlgebra ℝ L] (θ : L →ₗ⁅ℝ⁆ L) {X Y : L}
    (hX : θ X = -X) (hY : θ Y = -Y) : θ ⁅X, Y⁆ = ⁅X, Y⁆ := by
  sorry
```
:::
