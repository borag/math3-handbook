---
title: Çözümler
source: content/C3-numerical-linear-algebra/11-gmres/solutions.md
source_hash: "991d1c69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmr-opening
1. $A_\beta$, köşegeni $d_1, \dots, d_{100}$ olan bir üst üçgen matristir ve bir üçgen matrisin özdeğerleri köşegen elemanlarıdır.
2. $x_0 = 0$ ile başlayarak $x \in \mathcal{K}_k(A, b)$ üzerinde $\lVert b - A x \rVert$ normu.
3. Simetri ya da daha genel olarak normallik: özvektörler ortonormaldir, bu yüzden $\kappa(X) = 1$.
:::

::: answer chk:gmr-algorithm
1. @eq:gmr-residual gereğince $b - A x = V_{k + 1} (\beta e_1 - \tilde{H}_k y)$ ve $V_{k + 1}$'in sütunları ortonormaldir.
2. O zaman $c_k = 0$ ve $\lVert r_k \rVert = \lvert s_k \rvert \lVert r_{k - 1} \rVert = \lVert r_{k - 1} \rVert$: adım hiç ilerleme sağlamaz.
3. O zaman $\mathcal{K}_k$ değişmezdir, $H_k$ tersinir olmak üzere $A V_k = V_k H_k$ olur ve $s_k = 0$ olur (@prop:gmr-breakdown).
:::

::: answer chk:gmr-polynomial
1. $\deg q < k$ olmak üzere $x - x_0 = q(A) r_0$ olur, bu yüzden $p(z) = 1 - z q(z)$ için $b - A x = r_0 - A q(A) r_0 = p(A) r_0$ elde edilir.
2. Maksimum ilkesi gereğince, 0'ı içeren bir disk üzerinde $\max \lvert p \rvert$ değeri en az $\lvert p(0) \rvert = 1$'dir.
3. $L / (2 \pi \varepsilon)$ sabiti sınırsız büyür, $\Gamma$ ise özdeğerlerin çevresindeki küçük eğrilere büzülür.
:::

::: answer chk:gmr-any-curve
1. $A x$, $w_1, \dots, w_k$ vektörlerinin gerdiği uzay üzerinde dolaşır, bu yüzden en iyi $r_k$, $b$ eksi onun izdüşümüdür, yani normu $f_k$ olan $\sum_{j > k} g_j w_j$.
2. $g_n = f_{n - 1} \ne 0$ olmak üzere $b = \sum_j g_j w_j$ olur, bu yüzden $w_n$, $b, w_1, \dots, w_{n - 1}$ vektörlerinin gerdiği uzaydadır.
3. Yalnızca özdeğerlerden gelen hiçbir sınır her matris için geçerli olamaz. Bir sınır ayrıca özvektörleri ya da normal olmama durumunu da kullanmalıdır.
:::

::: answer chk:gmr-restart
1. Her döngü $x_m = 0$ ile biter (@prop:gmr-stagnation), bu yüzden sonraki döngü aynı noktadan başlar.
2. $c_k = 0$ olur, $H_k$ tekildir ve FOM'un yaklaşık çözümü yoktur.
3. Öklid iç çarpımında $A^{\mathsf T} = q(A)$ olması $A$'nın normal olmasını gerektirir. Bu yüzden normal olmayan bir matris için, $d(A) \le s + 2$ olmadıkça, hatanın Öklid normunu en küçük yapan hiçbir yöntemin $s + 2$ terimli bir indirgeme bağıntısı yoktur.
:::

::: answer chk:gmr-minres
1. $H_k = V_k^{\mathsf T} A V_k$ simetrik ve üst Hessenberg matrisidir.
2. Lanczos vektörleri ve $d_j$ vektörleri üç terimli indirgeme bağıntılarını sağlar ve $x_k = x_{k - 1} + g_k d_k$ olur.
3. Polinom 0'da 1'e eşit olmalı ve 0'ın iki yanında küçük olmalıdır. $x \mapsto x^2$ dönüşümüyle bunun bedeli, $\kappa^2$ koşul sayısı kadardır.
:::

::: answer chk:gmr-bicg
1. $w_i^{\mathsf T} A v_j = (A^{\mathsf T} w_i)^{\mathsf T} v_j$ olur ve $A^{\mathsf T} w_i$, $w_1, \dots, w_{i + 1}$ vektörlerinin gerdiği uzaydadır; bu uzay $i + 1 < j$ için $v_j$ ile biortogonaldir.
2. $\tilde{r}_k^{\mathsf T} r_k = 0$ olması biortogonalleştirmenin çökmesidir; $\tilde{p}_k^{\mathsf T} A p_k = 0$ olduğunda ise $T_{k + 1}$ tekildir ve Galerkin yaklaşık çözümü $x_{k + 1}$ yoktur.
3. Artığı $\psi_k(A) \varphi_k(A) r_0$ yalnızca $A$'yı kullanır. Katsayılar, sabit $\hat{r}$ vektörüyle alınan iç çarpımlardan gelir.
:::

## Alıştırmalar

::: solution exr:gmr-2x2
1. $v_1 = b$, $A v_1 = (2, 1)^{\mathsf T}$, $h_{11} = 1$, $A v_1 - v_1 = (2, 0)^{\mathsf T}$, $h_{21} = 2$, $v_2 = e_1$. Böylece $\tilde{H}_1 = (1, 2)^{\mathsf T}$.
2. $c_1 = 1 / \sqrt{5}$, $s_1 = 2 / \sqrt{5}$, $\lVert r_1 \rVert = 2 / \sqrt{5} \approx 0.894$. $R_1 = \sqrt{5}$ ve $g_1 = 1 / \sqrt{5}$, yani $y = 1/5$ ve $x_1 = (0, 1/5)^{\mathsf T}$. Sonra $r_1 = (-2/5, 4/5)^{\mathsf T}$, normu $2 / \sqrt{5}$.
3. $p_1(z) = 1 - z / 5$ ve $p_1(1) = 0.8$. Ama $b$ bir özvektör değildir: $p_1(A) = \begin{pmatrix} 0.8 & -0.4 \\ 0 & 0.8 \end{pmatrix}$ ve $-0.4$ elemanı normal olmayan kısımdan gelir.
:::

::: solution exr:gmr-rotation-update
1. İki elemana uygulanan bir dönme 4 çarpma ve 2 toplamaya mal olur, bu yüzden $G_1, \dots, G_{k - 1}$ dönmeleri $6 (k - 1)$ flop eder. $G_k$ için $\rho^2 + h_{k + 1, k}^2$, bir karekök ve iki bölme gerekir; $g_k$ ve $\gamma_{k + 1}$ için 2 flop daha harcanır.
2. $\lVert r_k \rVert = \lvert s_k \rvert \lVert r_{k - 1} \rVert$ ve $c_k^2 + s_k^2 = 1$ olduğundan, $c_k = 0$ ancak ve ancak $\lvert s_k \rvert = 1$ ise geçerlidir.
3. $k = 1$ için daha önceki bir dönme yoktur, bu yüzden $\rho = h_{11}$ ve $s_1 = h_{21} / (h_{11}^2 + h_{21}^2)^{1/2}$ olur. @eq:gmr-sines eşitliğini kullanın.
:::

::: solution exr:gmr-shift
1. $v_j = e_j$ olur ve $k \le 3$ için $\tilde{H}_k$, $(j + 1, j)$ yerlerinde birler, başka yerlerde sıfırlar içerir. $k = 4$ için $S e_4 = e_1$ olduğundan $h_{14} = 1$ ve $h_{54} = 0$ elde edilir, yani $H_4 = S$.
2. $k \le 3$ için $\rho$ elemanı 0'dır, bu yüzden $c_k = 0$, $s_k = 1$ ve $\gamma_k = (-1)^{k - 1}$ olur. $k = 4$ için döndürülmüş sütunda 4. satırda $\rho = -1$, 5. satırda 0 vardır, bu yüzden $c_4 = -1$, $s_4 = 0$ ve $\gamma_5 = 0$ olur.
3. Özdeğerler $1, i, -1, -i$'dir. $S^4 = I$ olduğundan 4. adımın artık polinomu $1 - z^4$'tür.
:::

::: solution exr:gmr-disc
1. $p(z) = (1 - z / c)^k$ ile $\lvert p(\lambda_i) \rvert = (\lvert c - \lambda_i \rvert / \lvert c \rvert)^k \le (\rho / \lvert c \rvert)^k$ olur. @eq:gmr-eigbound eşitsizliğini kullanın. $c$ gerçek değilse $\operatorname{Re} p$ alın; bu, $p$'nin katsayılarının gerçek kısımlarından oluşan polinomdur. Bu polinom $\mathcal{P}_k^0$ içindedir ve $A$ ile $r_0$ gerçek olduğundan $(\operatorname{Re} p)(A) r_0 = \operatorname{Re} \bigl( p(A) r_0 \bigr)$ olur; bunun normu en çok $\lVert p(A) r_0 \rVert$'dir.
2. $u(z) = p(z) \bigl( \rho / (z - c) \bigr)^k$ olsun. $\deg p \le k$ olduğundan $u$, $\lvert z - c \rvert > \rho$ için analitiktir ve sonsuzda sınırlıdır; çember üzerinde $\lvert u \rvert = \lvert p \rvert$ olur. 0 noktası diskin dışındadır, bu yüzden maksimum ilkesi gereğince $(\rho / \lvert c \rvert)^k = \lvert u(0) \rvert \le \max_{\lvert z - c \rvert = \rho} \lvert p(z) \rvert$.
:::

::: solution exr:gmr-fom-singular
1. $v_1 = e_1$ ve $A e_1 = e_2$ olduğundan $h_{11} = 0$ ve $H_1 = (0)$ olur. $A \mathcal{K}_1$, $b$'ye ortogonal olan $e_2$ ile gerilir, bu yüzden $\lVert r_1 \rVert = 1$ olur. Sonra $A$, 2. mertebeden tersinir olduğundan $r_2 = 0$ olur.
2. $G_1, \dots, G_{k - 1}$ yalnızca 1'den $k$'ye kadar olan satırlara etki eder, bu yüzden $H_k$'yi köşegeni $r_{11}, \dots, r_{k - 1, k - 1}, \rho$ olan bir üst üçgen matrise indirger. Burada $j < k$ için $r_{jj} = (\rho_j^2 + h_{j + 1, j}^2)^{1/2} \ne 0$ olur. Dolayısıyla $H_k$ ancak ve ancak $\rho = 0$ ise, yani $c_k = 0$ ise tekildir. @eq:gmr-fom eşitliğinde bu, FOM'un yaklaşık çözümünün olmadığı $\lVert r_k^{\mathrm{G}} \rVert = \lVert r_{k - 1}^{\mathrm{G}} \rVert$ durumudur.
:::

::: solution exr:gmr-minres-gmres
$H_k = V_k^{\mathsf T} A V_k$ simetrik ve Hessenberg matrisidir, bu yüzden $i < k - 1$ için $h_{ik} = 0$ olur ve Arnoldi adımı $h_{k + 1, k} v_{k + 1} = A v_k - h_{kk} v_k - h_{k - 1, k} v_{k - 1}$, $\alpha_k = h_{kk}$ ve $\beta_{k - 1} = h_{k - 1, k}$ ile Lanczos adımıdır. Tümevarımla ikisi de aynı $V_{k + 1}$'i verir, dolayısıyla $\tilde{H}_k = \tilde{T}_k$ olur. En küçük kareler problemleri eşittir, bu yüzden yaklaşık çözümler de eşittir. $D_k R_k = V_k$ eşitliğinin $j$. sütunu @eq:gmr-minres-d eşitliğidir, çünkü $R_k$'nin $j$. sütununda sıfırdan farklı elemanlar yalnızca $j - 2$, $j - 1$, $j$ satırlarındadır. Sonra $x_k = x_0 + V_k R_k^{-1} g = x_0 + D_k g$ olur.
:::

::: solution exr:gmr-bicg-bump
1. $r_0 = p_0 = (1, 1)^{\mathsf T}$, $A p_0 = (1, -2)^{\mathsf T}$, $\alpha_0 = 2 / (-1) = -2$. Böylece $x_1 = (-2, -2)^{\mathsf T}$ ve $r_1 = (3, -3)^{\mathsf T}$ olur, $\lVert r_1 \rVert = 3 \sqrt{2} = 3 \lVert r_0 \rVert$. $A$ simetrik olduğundan $\tilde{r}_1 = r_1$ olur, bu yüzden $\beta_0 = 18 / 2 = 9$, $p_1 = (12, 6)^{\mathsf T}$, $A p_1 = (12, -12)^{\mathsf T}$, $\alpha_1 = 18 / 72 = 1/4$ ve $r_2 = 0$, $x_2 = (1, -1/2)^{\mathsf T}$.
2. $b - \alpha A b$ içindeki en iyi $\alpha$ değeri $b^{\mathsf T} A b / \lVert A b \rVert^2 = -1/5$'tir. Bu, normu $3 / \sqrt{5} \approx 1.34$ olan $r_1 = (6/5, 3/5)^{\mathsf T}$ verir.
3. $H_1 = r_0^{\mathsf T} A r_0 / \lVert r_0 \rVert^2 = -1/2$ olur, bu yüzden FOM $x_1 = (\lVert r_0 \rVert^2 / r_0^{\mathsf T} A r_0) \, r_0 = -2 r_0$ yaklaşık çözümünü alır; bu, BiCG'nin yaklaşık çözümüdür.
:::

::: solution exr:gmr-elman-restart
1. $\lVert r - \alpha A r \rVert^2 = \lVert r \rVert^2 - 2 \alpha \, r^{\mathsf T} A r + \alpha^2 \lVert A r \rVert^2$ ifadesi $\alpha = r^{\mathsf T} A r / \lVert A r \rVert^2$ için en küçüktür ve en küçük değeri alıştırmada verilen değerdir.
2. $x_s$ noktasından başlayan bir döngüde $j - 1$ adımdan sonraki yaklaşık çözüm $x$ olsun. O zaman $x \in x_s + \mathcal{K}_{j - 1}$ ve $r \in \mathcal{K}_j(A, r_s)$ olur, bu yüzden $x + \alpha r \in x_s + \mathcal{K}_j$ olur. Bir döngünün ilk adımı $j = 1$ durumudur. Böylece her çarpım $\lVert r \rVert^2$ değerini en çok $1 - (r^{\mathsf T} A r)^2 / (\lVert r \rVert^2 \lVert A r \rVert^2) \le 1 - \mu^2 / \lVert A \rVert^2$ katına indirir.
:::

::: solution exr:gmr-qmr-bound
1. $\lVert V \rVert \le \lVert V \rVert_F = \sqrt{k + 1}$.
2. $r_0 = \beta v_1$ ve @eq:gmr-two-sided eşitliği $r_k = V_{k + 1} (\beta e_1 - \tilde{T}_k y_k)$ verir, bu yüzden $\lVert r_k \rVert \le \lVert V_{k + 1} \rVert \lVert \beta e_1 - \tilde{T}_k y_k \rVert$ olur.
3. Sütunlar ortonormalse her $z$ için $\lVert V_{k + 1} z \rVert = \lVert z \rVert$ olur.
:::

::: solution exr:gmr-chebyshev-interval
1. $t_0 = (\kappa + 1) / (\kappa - 1)$ olmak üzere $p(z) = C_k \bigl( (b + a - 2 z) / (b - a) \bigr) / C_k(t_0)$ alın. $[a, b]$ üzerinde $\lvert p \rvert \le 1 / C_k(t_0)$ olur ve $t_0 + \sqrt{t_0^2 - 1} = (\sqrt{\kappa} + 1) / (\sqrt{\kappa} - 1)$ olduğundan @eq:bap-chebyshev-outside eşitsizliği, @eq:gmr-eigbound ile birlikte sınırı verir.
2. Özdeğerler $[0.4, 3.6]$ aralığındadır, bu yüzden $\kappa = 9$ ve hız $1/2$'dir. $\kappa(X) \approx 6 \cdot 10^{11}$ ile $2 \kappa(X) \, 2^{-k}$ sınırı, GMRES $k = 40$'ta bittikten sonra, ilk kez $k = 41$'de 1'in altına düşer.
:::

::: solution exr:gmr-any-curve-2x2
$g = (0, 1)^{\mathsf T}$, $b = e_2$, $w_1 = e_1$. $\chi(z) = z^2 - 3 z + 2$, yani $a_0 = 2$ ve $a_1 = -3$. Sonra $A e_2 = e_1$ ve $A e_1 = -2 e_2 + 3 e_1$ olur, bu yüzden $A = \begin{pmatrix} 3 & 1 \\ -2 & 0 \end{pmatrix}$, izi 3 ve determinantı 2'dir. $A b = e_1$, $b$'ye ortogonaldir, bu yüzden $r_1 = b$.
:::

::: solution exr:gmr-pseudo-disc
1. $L = 2 \pi \rho$ ve $\max_\Gamma \lvert 1 - z / 2 \rvert^k = (\rho / 2)^k$.
2. Sınır $193 \cdot 0.965^k$'dir: $k = 30$'da yaklaşık 66'dır ve ilk kez $k = 148$'de 1'in altına düşer.
3. Sınır tek bir polinom ailesini ve konturdan gelen $p(A)$ normunu kullanır. Minimal polinom $p(A) = 0$ verir, ama $\Gamma$ üzerinde büyüktür, bu yüzden sınır $n$. adımdaki sonu göremez.
:::

::: hint exr:gmr-two-sided
1. $i > j + 1$ için $A v_j$, $v_1, \dots, v_{j + 1}$ vektörlerinin gerdiği uzayda olduğundan $w_i^{\mathsf T} A v_j = 0$ olur; $j > i + 1$ için de aynı sav devrik alınarak uygulanır. @eq:gmr-two-sided eşitliğini $W_k^{\mathsf T}$ ile çarpın.
2. $V_k^{\mathsf T} A^{\mathsf T} W_k = (W_k^{\mathsf T} A V_k)^{\mathsf T} = T_k^{\mathsf T} \Delta_k$ eşitliğini kullanın.
3. $w_2$, $v_1$'e ortogonaldir ve $w_2^{\mathsf T} v_2 = 0$ ise $v_2$'ye de ortogonaldir. $v_2 \ne 0$ ise $v_1$ ve $v_2$, $\mathbb{R}^2$'yi gerer, çünkü $v_2 \perp w_1$ iken $w_1^{\mathsf T} v_1 \ne 0$'dır.
:::

::: hint exr:gmr-bicgstab-poly
İkinci madde için $\hat{r}^{\mathsf T} \psi_k(A) \varphi_k(A) r_0$ ifadesinin $(\omega_1 \cdots \omega_k / \alpha_0 \cdots \alpha_{k - 1}) \, \tilde{r}_k^{\mathsf T} r_k$ değerine eşit olduğunu gösterin: biortogonalliğe göre yalnızca $\psi_k$ polinomunun ve $\tilde{r}_k$ polinomunun baş terimleri hesaba katılır. Böylece @alg:gmr-bicgstab içindeki $\alpha$ ve $\beta$, BiCG'deki değerlerdir. Sonra $s = \psi_k(A) \varphi_{k + 1}(A) r_0$, $r_{k + 1} = (I - \omega A) s$ ve $p_{k + 1} = \psi_{k + 1}(A) (\varphi_{k + 1} + \beta_k \pi_k)(A) r_0$ olur.
:::

::: hint exr:gmr-faber-manteuffel
1. $h_{ij} = \langle A v_j, v_i \rangle = \langle v_j, q(A) v_i \rangle$ olur ve $q(A) v_i \in \mathcal{K}_{i + s}$, $j > i + s$ için $v_j$'ye ortogonaldir.
2. Liesen ve Strakoš [@liesen2013] bu yönün tam ispatını verir.
:::

::: hint exr:gmr-mgs-stable
İspat [@paige2006], Björck ve Paige'in bir sonucunu kullanır: $B$ üzerinde MGS, $\begin{pmatrix} 0 \\ B \end{pmatrix}$ üzerinde Householder QR ile sayısal olarak denktir. Paige, Rozložník ve Strakoš bunu, ortogonallik kaybının, ölçeklenmiş $[r_0, A V_k]$ matrisinin en küçük tekil değeriyle sınırlanmasıyla birleştirir; bu değer, en küçük kareler artığı küçülmeden küçük olmaz.
:::

::: solution exr:gmr-compute
1. Tam GMRES, GMRES(20) ve GMRES(10) için $10^{-6}$ değerine kadar gereken çarpımlar $w = 0$ için 47, 136, 291; $w = 10$ için 75, 129, 104; $w = 50$ için 61, 119, 101; $w = 200$ için 76, 145, 130'dur. Daha küçük bir $m$ bazen daha hızlıdır.
2. Konveksiyon kısmı çarpık simetriktir, bu yüzden $M$ 5 noktalı matristir ve $\mu = 8 \sin^2 (\pi h / 2) = 0.0205$ olur. $\lVert A \rVert$ değeri $w \le 50$ için 7.98, $w = 200$ için 13.5'tir, bu yüzden Elman hızı her durumda $0.99999$'un üstündedir ve hiçbir şey söylemez.
3. $w = 200$ için $w h / 2 > 1$ olur; burada $w h / 2 = 3.2$'dir. $-1 + w h / 2$ köşegen dışı elemanları işaret değiştirir, $A$ artık bir M-matris değildir ve ayrık çözüm salınım yapar.
:::

::: solution exr:gmr-lean
```lean
example (z : ℂ) (hz : ‖z - 2‖ ≤ 1) (k : ℕ) : ‖(1 - z / 2) ^ k‖ ≤ (1 / 2 : ℝ) ^ k := by
  have h1 : (1 : ℂ) - z / 2 = (z - 2) / (-2) := by ring
  have h2 : ‖(1 : ℂ) - z / 2‖ ≤ 1 / 2 := by
    rw [h1, Complex.norm_div]
    have h3 : ‖(-2 : ℂ)‖ = 2 := by simp
    rw [h3]
    linarith
  rw [norm_pow]
  exact pow_le_pow_left₀ (norm_nonneg _) h2 k
```
:::
