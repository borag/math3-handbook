---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/11-gmres/exercises.md
source_hash: "3544d12e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gmr-2x2 {level=1}
$A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$, $b = (0, 1)^{\mathsf T}$ ve $x_0 = 0$ olsun.

1. @alg:arn-arnoldi algoritmasının bir adımını çalıştırın ve $\tilde{H}_1$ matrisini bulun.
2. @eq:gmr-sines ile $c_1$, $s_1$, $\lVert r_1 \rVert$ değerlerini ve $x_1$ vektörünü bulun. $\lVert r_1 \rVert$ değerini doğrudan kontrol edin.
3. $p_1$ artık polinomunu ve onun 1 özdeğerindeki değerini bulun. $\lVert r_1 \rVert$ neden bu değerden büyüktür?
:::

::: exercise exr:gmr-rotation-update {level=1}
@alg:gmr-gmres algoritmasının $k$. adımında $\tilde{H}_k$ matrisinin yeni sütununda $k + 1$ eleman vardır.

1. $G_1, \dots, G_{k - 1}$ dönmelerini bu sütuna uygulamak ve $G_k$ dönmesini oluşturmak için gereken flop sayısını bulun.
2. $c_k = 0$ olmasının ancak ve ancak $\lVert r_k \rVert = \lVert r_{k - 1} \rVert$ ise gerçekleştiğini gösterin.
3. $k = 1$ için $\lVert r_1 \rVert = \beta \, h_{21} / (h_{11}^2 + h_{21}^2)^{1/2}$ olduğunu gösterin.
:::

::: exercise exr:gmr-shift {level=1}
@prop:gmr-stagnation önermesindeki gibi $S$ dördüncü mertebeden devirli kaydırma matrisi ve $b = e_1$ olsun.

1. @alg:arn-arnoldi algoritmasını çalıştırın ve $k = 1, 2, 3$ için $\tilde{H}_k$ matrisini, ayrıca $H_4$ matrisini bulun.
2. @alg:gmr-gmres algoritmasındaki dönmeleri ve $\gamma_k$ sayılarını bulun.
3. $S$ matrisinin özdeğerlerini ve 4. adımın artık polinomunu bulun.
:::

::: exercise exr:gmr-disc {level=2}
1. @prop:gmr-disc önermesini ispatlayın.
2. Her $p \in \mathcal{P}_k^0$ için $\max_{\lvert z - c \rvert = \rho} \lvert p(z) \rvert \ge (\rho / \lvert c \rvert)^k$ olduğunu gösterin. Böylece $p(z) = (1 - z / c)^k$ seçiminin bütün disk için en iyisi olduğunu görün.
:::

::: exercise exr:gmr-fom-singular {level=2}
1. $A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $b = e_1$ olsun. $H_1$ matrisinin tekil olduğunu gösterin ve ilk iki GMRES artığını bulun.
2. Genel olarak $j < k$ için $h_{j + 1, j} \ne 0$ olsun. $H_k$ matrisinin tekil olmasının ancak ve ancak $c_k = 0$ ise gerçekleştiğini gösterin ve bunu @eq:gmr-fom ile ilişkilendirin.
:::

::: exercise exr:gmr-minres-gmres {level=2}
$A$ simetrik olsun. Arnoldi sürecinin ve Lanczos sürecinin aynı $V_{k + 1}$ matrisini ve $\tilde{H}_k = \tilde{T}_k$ matrisini verdiğini gösterin. MINRES ve GMRES yöntemlerinin aynı yaklaşık çözümleri verdiği sonucunu çıkarın ve @eq:gmr-minres-d eşitliğinin $x_k = x_0 + D_k g$ verdiğini kontrol edin.
:::

::: exercise exr:gmr-bicg-bump {level=2}
$A = \operatorname{diag}(1, -2)$, $b = (1, 1)^{\mathsf T}$, $x_0 = 0$ ve $\tilde{r}_0 = r_0$ olsun.

1. @alg:gmr-bicg algoritmasının iki adımını çalıştırın. $\lVert r_1 \rVert = 3 \lVert r_0 \rVert$ ve $r_2 = 0$ olduğunu gösterin.
2. GMRES için $\lVert r_1 \rVert$ değerini bulun.
3. BiCG yönteminin $x_1$ vektörünün FOM yaklaşık çözümü olduğunu gösterin.
:::

::: exercise exr:gmr-elman-restart {level=2}
1. Artığı $r$ olan bir $x$ noktasından GMRES'in bir adımı $x + \alpha r$ vektörünü alır. En iyi $\alpha$ değerini bulun ve $\lVert r_{\mathrm{new}} \rVert^2 = \lVert r \rVert^2 - (r^{\mathsf T} A r)^2 / \lVert A r \rVert^2$ olduğunu gösterin.
2. @eq:gmr-elman eşitsizliğinin her $m \ge 1$ için GMRES($m$) yönteminde geçerli olduğunu gösterin.
:::

::: exercise exr:gmr-qmr-bound {level=2}
1. $V$ matrisinin normu 1 olan $k + 1$ sütunu olsun. $\lVert V \rVert \le \sqrt{k + 1}$ olduğunu gösterin.
2. @sec:gmr-bicg kısmındaki QMR artığı sınırını ispatlayın.
3. $V_{k + 1}$ matrisinin sütunları ortonormal ise sınırın, $\sqrt{k + 1}$ yerine 1 çarpanıyla bir eşitliğe dönüştüğünü gösterin.
:::

::: exercise exr:gmr-chebyshev-interval {level=2}
$A$ matrisi köşegenleştirilebilir olsun, gerçek özdeğerleri $[a, b]$ aralığında bulunsun, $0 < a$ olsun ve $\kappa = b / a$ olsun.

1. $\lVert r_k \rVert / \lVert r_0 \rVert \le 2 \kappa(X) \bigl( (\sqrt{\kappa} - 1) / (\sqrt{\kappa} + 1) \bigr)^k$ olduğunu gösterin.
2. Bunu @fig:gmr-pseudospectra içindeki matrise uygulayın. Sınır ne zaman 1'in altına düşer?
:::

::: exercise exr:gmr-any-curve-2x2 {level=2}
@thm:gmr-any-curve teoreminin ispatını $n = 2$, $W = I$, $f_0 = f_1 = 1$ ve 1 ile 2 özdeğerleri için izleyin. $g$, $b$ ve $A$ değerlerini bulun ve GMRES'in 1. adımda hiç ilerleme sağlamadığını kontrol edin.
:::

::: exercise exr:gmr-pseudo-disc {level=3}
$\Gamma$, $\lvert z - 2 \rvert = \rho$ çemberi olsun.

1. $p(z) = (1 - z / 2)^k$ ile @eq:gmr-pseudo eşitsizliğinin $\lVert r_k \rVert / \lVert r_0 \rVert \le (\rho / \varepsilon) (\rho / 2)^k$ verdiğini gösterin.
2. @fig:gmr-pseudospectra içindeki matris için $\varepsilon = 10^{-2}$ ve $\rho = 1.93$ alın. $k = 30$ için sınırı ve sınırın 1'in altına düştüğü ilk $k$ değerini bulun.
3. Bu matris için GMRES $r_{40} = 0$ verir. Sınır bunu neden göstermez?
:::

::: exercise exr:gmr-two-sided {level=3}
Lanczos biortogonalleştirmesi çökme olmadan $k$ adım çalışsın ve $W_k$ matrisinin sütunları $w_j$ olsun.

1. $\Delta_k = W_k^{\mathsf T} V_k$ matrisinin köşegen ve tekil olmayan olduğunu, $T_k = \Delta_k^{-1} W_k^{\mathsf T} A V_k$ matrisinin üç köşegenli olduğunu gösterin.
2. $S_k = \Delta_k^{-1} T_k^{\mathsf T} \Delta_k$ için $A^{\mathsf T} W_k = W_{k + 1} \tilde{S}_k$ olduğunu gösterin.
3. $n = 2$ için $w_2^{\mathsf T} v_2 = 0$ çökmesinin $v_2 = 0$ ya da $w_2 = 0$ olmasını zorunlu kıldığını gösterin.
:::

::: exercise exr:gmr-bicgstab-poly {level=3}
@alg:gmr-bicg algoritmasında $r_k = \varphi_k(A) r_0$ ve $p_k = \pi_k(A) r_0$ olacak şekilde $\varphi_k$ ve $\pi_k$ BiCG polinomları olsun.

1. $\varphi_{k + 1}(z) = \varphi_k(z) - \alpha_k z \pi_k(z)$ ve $\pi_{k + 1} = \varphi_{k + 1} + \beta_k \pi_k$ olduğunu gösterin.
2. @alg:gmr-bicgstab algoritmasının $r_k = \psi_k(A) \varphi_k(A) r_0$ ve $p_k = \psi_k(A) \pi_k(A) r_0$ verdiğini tümevarımla gösterin.
:::

::: exercise exr:gmr-faber-manteuffel {level=4 source=faber1984}
1. $\deg q \le s$ olmak üzere $A^{\dagger} = q(A)$ olsun. $\langle \cdot , \cdot \rangle$ iç çarpımında Arnoldi sürecinde $i < j - s$ için $h_{ij} = 0$ olduğunu gösterin. Böylece tabanın $s + 2$ terimli bir indirgeme bağıntısını sağladığını görün.
2. @thm:gmr-faber-manteuffel teoreminin diğer yönünü [@liesen2013] kaynağını izleyerek ispatlayın.
:::

::: exercise exr:gmr-mgs-stable {level=4 source=paige2006}
@thm:gmr-mgs-stable teoremini ispatlayın. [@paige2006] kaynağını izleyin: önce $[r_0, A V_k]$ matrisine kayan noktalı aritmetikte uygulanan değiştirilmiş Gram-Schmidt işleminin, bu matrisin üstüne sıfır bloğu eklenmiş hâlinin geriye doğru kararlı bir Householder QR ayrışımı olduğunu gösterin. Sonra $V_{k + 1}$ matrisinin ortogonallik kaybını, ölçeklenmiş $[r_0, A V_k]$ matrisinin koşul sayısıyla sınırlayın ve bu kaybın, geri hata yuvarlama düzeyine ulaşmadan büyümediğini gösterin.
:::

::: exercise exr:gmr-compute {level=2 compute=true}
`examples/C3/gmres` paketini ya da kendi programınızı kullanın. $A$, $30 \times 30$ ızgarasında `ConvDiff` konveksiyon-difüzyon matrisi olsun ve $b$ vektörünün her elemanı $1/30$ olsun.

1. $w = 0, 10, 50, 200$ için tam GMRES, GMRES(20) ve GMRES(10) yöntemlerinin artığı $10^{-6}$ katına indirmesi için gereken çarpım sayısını sayın.
2. $A$ matrisinin simetrik kısmının $w$'ye bağlı olmadığını gösterin ve her $w$ için $\mu$ değerini ve Elman hızını bulun.
3. Hangi $w$ değerleri için $w h / 2 > 1$ olur? Sonuçlarda ne değişir?
:::

::: exercise exr:gmr-lean {level=2 lean=true}
Lean'de Mathlib ile, $\lVert z - 2 \rVert \le 1$ koşulunu sağlayan her karmaşık $z$ için ve her $k \in \mathbb{N}$ için $\lVert (1 - z / 2)^k \rVert \le (1/2)^k$ olduğunu ispatlayın. Bu, @prop:gmr-disc önermesinin $c = 2$ ve $\rho = 1$ için adımıdır.
:::

::: lean exr:gmr-lean
:::

## Konuşalım

- Eşlenik gradyan yönteminin hızını özdeğerler belirler, ama GMRES'in hızını belirlemez. Normal olmayan bir matris hakkında önce hangi bilgiyi hesaplardınız ve maliyeti nedir?
- GMRES optimaldir ama maliyeti $k$ ile artar. BiCGSTAB ucuzdur ama bir minimumu yoktur. Optimallik için ne zaman bedel öderdiniz?
