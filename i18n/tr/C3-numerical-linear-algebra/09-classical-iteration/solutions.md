---
title: Çözümler
source: content/C3-numerical-linear-algebra/09-classical-iteration/solutions.md
source_hash: "f977edae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cit-opening
1. Burada $h = 1/4$ olduğundan en büyük özdeğer $\cos(\pi/4) = 0.7071$, en küçük özdeğer $-0.7071$'dir.
2. $\rho_J = \cos(\pi/64)$ ve $6 \ln 10 / (-\ln \cos(\pi/64)) \approx 11\,463$ adım gerekir. Bu, $m = 31$ için gereken 2863 adımın yaklaşık 4 katıdır.
3. $\rho(G_{GS}) = \rho(G_J)^{2}$ olduğundan $-\ln \rho$ Jacobi'dekinin iki katıdır.
:::

::: answer chk:cit-m-matrices
1. Evet. Bu bir Z-matristir, $s = 3$, $B = \begin{pmatrix} 0 & 1 \\ 2 & 0 \end{pmatrix}$ ve $\rho(B) = \sqrt{2} < 3$.
2. $a_{ii} = s - b_{ii}$ ve @lem:cit-nonnegative gereğince $b_{ii} \le \rho(B) < s$ olur, çünkü $B \ge b_{ii} E_{ii}$ ve $E_{ii}$, $(i, i)$ konumunda 1, başka her yerde 0 olan matristir.
3. Hayır. Birim matris bir M-matristir ve tersinde sıfırlar vardır. $B$ indirgenemez ise ters matris pozitiftir.
:::

::: answer chk:cit-regular
1. $A^{-1} N = \frac{1}{3} \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ olduğundan $\tau = 1$ ve $\tau/(1 + \tau) = 1/2 = \rho(G_J)$.
2. $G = 0$, $\tau = 0$ ve $\rho(G) = 0$: tek adım çözümü verir.
3. $A$'nın köşegeni dışındaki pozitif bir eleman, $L$ ya da $U$'nun negatif bir elemanıdır, bu yüzden $L, U \ge 0$ koşulu sağlanmaz.
:::

::: answer chk:cit-young
1. $\sqrt{1 - 0.36} = 0.8$ olduğundan $\omega_{\mathrm{opt}} = 2/1.8 = 1.111$ ve $\rho = 0.111$.
2. A özelliği yalnızca çizgeye bağlıdır, bu yüzden matris A özelliği taşır. Rastgele bir sıralama genel olarak tutarlı sıralı değildir ve o zaman @thm:cit-young geçerli olmayabilir.
3. $1.9 > \omega_{\mathrm{opt}} = 1.446$ olduğundan $\rho(G_{1.9}) = 0.9$.
:::

::: answer chk:cit-chebyshev
1. $\alpha = 2/12 = 1/6$, $\kappa = 5$ ve hız $4/6 = 2/3$.
2. $\sigma = 3/2$ ve hız $1/(\sigma + \sqrt{\sigma^{2} - 1}) = (\sqrt{5} - 1)/(\sqrt{5} + 1) = 0.382$.
3. Chebyshev polinomları üç terimli bir indirgeme bağıntısını sağlar ve $p_k$ tek bir polinomun kuvveti değildir.
:::

::: answer chk:cit-ssor
1. $\omega = 1$ için.
2. $U = L^{\mathsf T}$ olduğunda $M = (D - \omega L) D^{-1} (D - \omega U) / (\omega(2 - \omega))$ simetriktir.
3. Pürüzsüz kısım, yani hatanın $k$ ve $l$ değerleri küçük olan özvektörler boyunca kısmı.
:::

## Alıştırmalar

::: solution exr:cit-omega-08
1. $\rho(G_{GS}) = 0.64$. $\sqrt{1 - 0.64} = 0.6$ olduğundan $\omega_{\mathrm{opt}} = 2/1.6 = 1.25$ ve $\rho = 0.25$.
2. $6 \ln 10 / (-\ln \rho)$ ifadesi 62, 31 ve 10 adım verir. $\omega_{\mathrm{opt}}$ değerindeki Jordan bloğu SOR'a birkaç adım ekler.
:::

::: solution exr:cit-m-2x2
1. $A = 2I - B$, $B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $\rho(B) = 1 < 2$. $A^{-1} = \frac{1}{3} \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} \ge 0$. $x = (1, 1)^{\mathsf T}$ için $Ax = (1, 1)^{\mathsf T} > 0$.
2. Burada $\rho(B) = a$ olduğundan matris ancak ve ancak $0 \le a < 2$ ise bir M-matristir. $a = 2$ için tekildir.
:::

::: solution exr:cit-richardson-19
1. $\alpha = 2/10 = 0.2$ ve $\rho = 8/10 = 0.8$, dolayısıyla $6 \ln 10 / (-\ln 0.8) \approx 62$ adım gerekir.
2. $1 - 0.25 \cdot 9 = -1.25$ olduğundan $\rho = 1.25$. 9 özdeğerinin özvektörü boyunca bileşen her adımda 1.25 çarpanıyla büyür ve yineleme ıraksar.
:::

::: solution exr:cit-line-numbers
$c = \cos(\pi/16)$ için:

| Yöntem | $\rho$ | değer | adım |
| --- | --- | --- | --- |
| Jacobi | $c$ | 0.98079 | 713 |
| Gauss-Seidel | $c^{2}$ | 0.96194 | 357 |
| satır Jacobi | $c/(2 - c)$ | 0.96230 | 360 |
| satır Gauss-Seidel | $(c/(2 - c))^{2}$ | 0.92601 | 180 |
:::

::: solution exr:cit-gs-square-2x2
1. $G_J = \begin{pmatrix} 0 & -a \\ -b & 0 \end{pmatrix}$ matrisinin özdeğerleri $\pm \sqrt{ab}$'dir, yani $\rho(G_J) = \sqrt{\lvert ab \rvert}$. $(D - L)^{-1} = \begin{pmatrix} 1 & 0 \\ -b & 1 \end{pmatrix}$ ve $G_{GS} = \begin{pmatrix} 0 & -a \\ 0 & ab \end{pmatrix}$ olduğundan $\rho(G_{GS}) = \lvert ab \rvert$.
2. $u$ ve $l$, sırasıyla $D^{-1} U$ ve $D^{-1} L$ matrislerinin köşegen dışındaki elemanları olsun. O zaman $J(\alpha) = \begin{pmatrix} 0 & \alpha^{-1} u \\ \alpha l & 0 \end{pmatrix}$ matrisinin karakteristik polinomu $\lambda^{2} - ul$'dir ve $\alpha$'ya bağlı değildir.
:::

::: solution exr:cit-tridiagonal
$(S G_J S^{-1})_{ij} = \alpha^{i - j} (G_J)_{ij}$. Köşegen dışındaki tek elemanlar $j = i - 1$ konumunda ($\alpha$ ile çarpılmış) ve $j = i + 1$ konumundadır ($\alpha^{-1}$ ile çarpılmış). Bu, $J(\alpha)$'dır. Blok durumda $S = \operatorname{diag}(I, \alpha I, \alpha^{2} I, \dots)$ alın.
:::

::: solution exr:cit-property-a
1. $i + j + k$ çift olduğunda $(i, j, k)$ noktasını $S_1$ içine koyun. Bir komşu bir koordinatı 1 değiştirir, bu yüzden eşliği değiştirir.
2. $(i, j)$, $(i + 1, j)$ ve $(i + 1, j + 1)$ noktaları ikişer ikişer komşudur. Bunlardan ikisi aynı kümede kalır ve buna izin verilmez.
:::

::: solution exr:cit-dominant-m
$x = e$ için $(Ae)_i = a_{ii} - \sum_{j \ne i} \lvert a_{ij} \rvert > 0$ olur, dolayısıyla @thm:cit-m-matrix teoreminin 3. maddesi sağlanır ve $A^{-1} \ge 0$. Jacobi ve Gauss-Seidel düzenli parçalanışlardır, bu yüzden @thm:cit-regular-splitting gereğince yakınsar.
:::

::: solution exr:cit-chebyshev-omegas
1. $4\sigma^{2} = 25/4$. $\omega_2 = 1/(1 - 8/25) = 25/17$, $\omega_3 = 1/(1 - 4/17) = 17/13$ ve $\omega_4 = 1/(1 - 68/325) = 325/257 \approx 1.265$. Limit $1.25$'tir.
2. $f(\omega) = 1/(1 - \omega/(4\sigma^{2}))$ olsun; bu fonksiyon $[0, 4\sigma^{2})$ üzerinde artandır. Sabit noktaları $\omega^{2} - 4\sigma^{2} \omega + 4\sigma^{2} = 0$ denkleminin kökleridir: $\omega_\pm = 2/(1 \mp \sqrt{1 - \sigma^{-2}})$ ve $\omega_- < 2 < \omega_+$. İkisinin arasında $f(\omega) < \omega$ olur. Şimdi $\omega_2 = f(2)$ değeri $(\omega_-, 2)$ aralığındadır. Tümevarımla $\omega_- < \omega_{k+1} = f(\omega_k) < \omega_k$ olur ve limit bir sabit noktadır, yani $\omega_-$'dir.
:::

::: solution exr:cit-ssor-2x2
1. $M = (D - L) D^{-1} (D - L^{\mathsf T}) = \begin{pmatrix} 2 & -1 \\ -1 & 5/2 \end{pmatrix}$ ve $N = L D^{-1} L^{\mathsf T} = \begin{pmatrix} 0 & 0 \\ 0 & 1/2 \end{pmatrix}$.
2. $M^{-1} N = \begin{pmatrix} 0 & 1/8 \\ 0 & 1/4 \end{pmatrix}$ matrisinin özdeğerleri 0 ve $1/4$'tür, dolayısıyla $M^{-1} A$ matrisinin özdeğerleri 1 ve $3/4$'tür. $1/4$ yarıçapı $\rho(G_{GS}) = \rho(G_J)^{2}$ değerine eşittir.
:::

::: solution exr:cit-block-young
1. @thm:cit-young teoreminin ispatı bloklarla da çalışır. $L_B = D^{-1} L$ kesin alt blok üçgendir, dolayısıyla $\det(I - \omega L_B) = 1$ ve @exr:cit-tridiagonal gereğince $J(\alpha)$, $G_J$'ye benzerdir.
2. $c = \cos(\pi/16)$ için $\rho_J = c/(2 - c) = 0.96230$, dolayısıyla $\omega_{\mathrm{opt}} = 1.5723$ ve $\rho = 0.5723$. Nokta SOR için $\omega_{\mathrm{opt}} = 1.6735$ ve $\rho = 0.6735$. $-\ln \rho$ değerlerinin oranı 1.41'dir, yani yaklaşık $\sqrt{2}$.
:::

::: solution exr:cit-stein-rosenberg-pf
$L_B = D^{-1} L$ ve $U_B = D^{-1} U$ olsun; ikisi de $\ge 0$'dır. @thm:cit-young teoreminin ispatındaki gibi, $s > 0$ sayısı $s L_B + U_B$'nin bir özdeğeri ise $G_{GS}$'nin de bir özdeğeridir. $s > 0$ için $\psi(s) = \rho(L_B + s^{-1} U_B)$ olsun. Bu fonksiyon sürekli ve @lem:cit-nonnegative gereğince azalandır, $\psi(1) = \rho_J \ge 1$ ve $\psi(s) \to \rho(L_B) = 0$. Dolayısıyla $\psi(s^{*}) = 1$ olacak şekilde bir $s^{*} \ge 1$ vardır. O zaman $\rho(s^{*} L_B + U_B) = s^{*}$ olur ve @lem:cit-nonnegative gereğince $s^{*}$, $s^{*} L_B + U_B$'nin, yani $G_{GS}$'nin bir özdeğeridir. $s^{*} L_B + U_B \ge L_B + U_B$ olduğundan $s^{*} \ge \rho_J$ elde ederiz. Böylece $\rho(G_{GS}) \ge s^{*} \ge \rho_J$.
:::

::: solution exr:cit-m-real-eigenvalues
$A = sI - B$ ve $\rho(B) < s$ ise $A$'nın gerçek bir özdeğeri, $B$'nin gerçek bir $\beta$ özdeğeri için $s - \beta$ biçimindedir ve $\beta \le \rho(B) < s$. Karşıt yönde, $s$ en büyük köşegen eleman ve $B = sI - A \ge 0$ olsun. @lem:cit-nonnegative gereğince $\rho(B)$, $B$'nin bir özdeğeridir, dolayısıyla $s - \rho(B)$, $A$'nın gerçek bir özdeğeridir. Bu özdeğer pozitiftir, yani $\rho(B) < s$.
:::

::: solution exr:cit-chebyshev-optimal
$E = 1/T_k(\sigma)$ olsun. $y(\lambda_j) = \cos(j\pi/k)$ olan $k + 1$ noktası $\lambda_j$ üzerinde $p_k$, işaretleri sırayla değişen $\pm E$ değerlerini alır. $q$ polinomunun derecesi en çok $k$, $q(0) = 1$ ve $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ üzerinde $\lvert q \rvert \le E$ olsun. O zaman $d = p_k - q$ için, $p_k(\lambda_j) = E$ olan yerlerde $d(\lambda_j) \ge 0$ ve $p_k(\lambda_j) = -E$ olan yerlerde $d(\lambda_j) \le 0$ olur. @thm:bap-chebyshev-minimal teoreminin ispatındaki gibi, $d$ polinomunun $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ içinde katlılıkla sayılan $k$ sıfırı vardır. $d(0) = 0$ ile birlikte bu $k + 1$ sıfır eder, dolayısıyla $d = 0$.
:::

::: solution exr:cit-compute-omega
Arama en az adımı, 92'yi, $\omega = 1.83$ için verir. Formül $\omega_{\mathrm{opt}} = 1.8215$ ve 94 adım verir. Formül asimptotik hızı en küçük yapar. $\omega_{\mathrm{opt}}$ değerinde $G_\omega$ matrisinin bir Jordan bloğu vardır ve hata $k \rho^{k}$ gibi azalır. Biraz daha büyük bir $\omega$ için yarıçap biraz daha büyüktür ama Jordan bloğu yoktur; altı basamak için bu daha iyi sonuç verir. @fig:cit-omega eğrisi, $\omega_{\mathrm{opt}}$ değerinin sağında yalnızca 1 eğimle yükselir, bu yüzden kayıp küçüktür.
:::

::: solution exr:cit-lean-omega
$\sqrt{1 - \rho^{2}}$ ifadesini 0 ile 1 arasında sınırlayın ve paydayı atın:

```lean
example (ρ : ℝ) (h0 : 0 ≤ ρ) (h1 : ρ < 1) :
    1 ≤ 2 / (1 + Real.sqrt (1 - ρ ^ 2)) ∧ 2 / (1 + Real.sqrt (1 - ρ ^ 2)) < 2 := by
  have hpos : 0 < 1 - ρ ^ 2 := by nlinarith
  have hs : 0 < Real.sqrt (1 - ρ ^ 2) := Real.sqrt_pos.mpr hpos
  have hle : Real.sqrt (1 - ρ ^ 2) ≤ 1 := by
    calc Real.sqrt (1 - ρ ^ 2) ≤ Real.sqrt 1 := Real.sqrt_le_sqrt (by nlinarith)
      _ = 1 := Real.sqrt_one
  constructor
  · rw [le_div_iff₀ (by linarith)]
    linarith
  · rw [div_lt_iff₀ (by linarith)]
    linarith
```

Alt sınır $\sqrt{1 - \rho^{2}} \le 1$ eşitsizliğini kullanır. Kesin üst sınır ise $\rho < 1$ gerektiren $\sqrt{1 - \rho^{2}} > 0$ eşitsizliğini kullanır.
:::

::: hint exr:cit-chebyshev-omegas
$f$ fonksiyonunun grafiğini ve $y = \omega$ doğrusunu çizin.
:::

::: hint exr:cit-block-young
İspatta $L_B$ ve $J(\alpha)$ hakkında yalnızca iki olgu kullanılır.
:::

::: hint exr:cit-stein-rosenberg-pf
$s \mapsto \rho(L_B + s^{-1} U_B)$ fonksiyonunu inceleyin.
:::

::: hint exr:cit-m-real-eigenvalues
Karşıt yön için $B$'nin $\rho(B)$ özdeğerini kullanın.
:::

::: hint exr:cit-chebyshev-optimal
$p_k - q$ polinomunun sıfırlarını sayın ve 0 noktasını unutmayın.
:::

::: hint exr:cit-ordering-vector
$\alpha^{\gamma_i}$ sayılarından oluşan köşegen matrisi kullanın.
:::

::: hint exr:cit-strict-comparison
$A^{-1} N_1 \le A^{-1} N_2$ eşitsizliğini karşılaştırın ve pozitif bir matris için Perron-Frobenius teoremini kullanın.
:::
