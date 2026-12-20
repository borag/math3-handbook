---
title: Çözümler
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/solutions.md
source_hash: "2b63e708"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:arn-opening
1. Her çarpım yaklaşık $2 \cdot 49\,600$ flop tutar, bu yüzden 30 çarpım $2\,976\,000$ flop eder, yani yaklaşık $3 \cdot 10^{6}$. Bu, $1.3 \cdot 10^{12}$'den yaklaşık $4.4 \cdot 10^{5}$ kat azdır.
2. @thm:man-courant-fischer gereğince $\lambda_{\max}$, $x \ne 0$ üzerinde $x^{\mathsf T} A x / x^{\mathsf T} x$ ifadesinin en büyük değeridir.
3. $\mathcal{K}_{30}$ üzerindeki en iyi Rayleigh bölümü, $x_{29}$'u içeren bir küme üzerinde alınan bir maksimumdur.
:::

::: answer chk:arn-arnoldi
1. $A e_1 = e_2$ olduğundan $h_{11} = 0$, $w = e_2$, $h_{21} = 1$ ve $v_2 = e_2$ olur.
2. $A v_j$, $v_1, \dots, v_{j + 1}$ tarafından gerilen $\mathcal{K}_{j + 1}$ içinde yer alır ve $i > j + 1$ için $v_i$ bunların hepsine ortogonaldir.
3. $V_{51}$'in 51 vektörü $51 \cdot 8 \cdot 10^{6}$ bayt yer tutar, yani 408 megabayt.
:::

::: answer chk:arn-ritz
1. Artıklar $9 \cdot 10^{-4}$, $10^{-4}$ ve $10^{-9}$'dur. Yalnızca üçüncü çiftin artığı küçüktür.
2. Her Ritz değeri bir $y$ birim vektörü için $y^{\mathsf T} A y$ biçimindedir ve böyle sayılar @thm:man-courant-fischer gereğince $[\lambda_{\min}, \lambda_{\max}]$ aralığında yer alır.
3. @thm:arn-minimal gereğince $\lVert p_4(A) v_1 \rVert$, kökleri $[1, 20]$ aralığının Chebyshev noktalarında olan monik $p$ polinomu için $\lVert p(A) v_1 \rVert$ değerini aşmaz. Bu değer 751.1'dir.
:::

::: answer chk:arn-lanczos
1. $v_1 = (1, 1)^{\mathsf T} / \sqrt{2}$ için $\alpha_1 = 2$, $w = (-1, 1)^{\mathsf T} / \sqrt{2}$, $\beta_1 = 1$ ve $\alpha_2 = 2$ bulunur. $T_2 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ matrisinin Ritz değerleri 1 ve 3'tür, bunlar $A$'nın özdeğerleridir.
2. $i \le j - 2$ için $v_i^{\mathsf T} A v_j = (A v_i)^{\mathsf T} v_j = 0$ olur, çünkü $A v_i \in \mathcal{K}_{i + 1} \subseteq \mathcal{K}_{j - 1}$ ve $v_j \perp \mathcal{K}_{j - 1}$.
3. Derece $2 \cdot 10 - 1 = 19$.
:::

::: answer chk:arn-convergence
1. $A$'nın en küçük özdeğeri $-A$'nın en büyük özdeğeridir. Aralık 1, yayılım $98$ olduğundan $\gamma = 1/98$ ve $\rho = 0.668$ bulunur, tıpkı $\lambda_1$'de olduğu gibi.
2. $v_1 \in \mathcal{K}_k$ olduğundan @eq:arn-theta-max gereğince $\theta_1 \ge v_1^{\mathsf T} A v_1$ olur.
3. Kesin aritmetikte $\mathcal{K}_k$, $u_1$'e ortogonal kalır. Bu yüzden $\theta_1$, $u_j^{\mathsf T} v_1 \ne 0$ olan en büyük $\lambda_j$ özdeğerine yaklaşır. $u_2^{\mathsf T} v_1 \ne 0$ ise bu $\lambda_2$'dir. Kayan noktada yuvarlama hataları bir süre sonra $u_1$'i devreye sokar.
:::

::: answer chk:arn-finite
1. Bileşen en çok yaklaşık $\varepsilon_{\mathrm{mach}} \lVert A \rVert / 10^{-10} = 2.2 \cdot 10^{-16} \cdot 8 / 10^{-10} \approx 1.8 \cdot 10^{-5}$ kadardır.
2. Kesin aritmetikte $\mathcal{K}_k$, her özuzayın yalnızca bir doğrultusunu içerir. Bu yüzden iç içe geçme gereğince bir özdeğer iki kez bulunamaz.
3. @eq:arn-paige gereğince yeni vektör yalnızca yakınsamış Ritz vektörleri doğrultusunda bileşen kazanır ve bunlar azdır.
:::

::: answer chk:arn-restart
1. Yeniden başlatma 5 uzunluğunda bir ayrışım bırakır ve $p = 10$ Lanczos adımı daha onu 15 uzunluğuna döndürür. Bu yüzden 10 çarpım gerekir.
2. $\sigma$ spektrumun içindeyse $A - \sigma I$ matrisinin pozitif ve negatif özdeğerleri vardır. Cholesky ise pozitif tanımlı bir matris ister.
3. Kaydırmalı QR adımları küçük $H_m$ matrisi üzerinde işler ve $V_m Q$ saklanan vektörleri birleştirir. $A$ ile çarpımlar yalnızca $p$ yeni Arnoldi adımında gelir.
:::

## Alıştırmalar

::: solution exr:arn-ritz-2x2
1. $A v_1 = (2, 1)^{\mathsf T}$ için $\alpha_1 = 2$, $w = e_2$, $\beta_1 = 1$ ve $v_2 = e_2$ bulunur. Sonra $A v_2 - \beta_1 v_1 = (0, 2)^{\mathsf T}$, $\alpha_2 = 2$, $w = 0$ ve $\beta_2 = 0$ olur.
2. $T_1 = (2)$ matrisinin Ritz değeri $s = 1$ ile 2'dir, bu yüzden artık $\beta_1 \cdot 1 = 1$ olur. Bir özdeğer $[1, 3]$ aralığında yer alır ve hem 1 hem 3 bu aralıktadır.
3. $T_2 = A$ olur ve özdeğerleri 1 ve 3'tür.
:::

::: solution exr:arn-arnoldi-cost
1. Çarpımlar: $300 \cdot 10^{7} = 3 \cdot 10^{9}$ flop. Gram-Schmidt: $2 n k (k + 1) = 1.806 \cdot 10^{11}$ flop. Bellek: her biri 8 megabayt olan 301 vektör, yani 2408 megabayt.
2. Her adım $10 n + 9 n$ flop tutar, bu yüzden $300 \cdot 1.9 \cdot 10^{7} = 5.7 \cdot 10^{9}$ flop eder. Süreç üç vektör saklar, yani 24 megabayt.
3. $V_{30}$'un 30 vektörü ve artık, toplam 31 vektör, yaklaşık 248 megabayt yer tutar.
:::

::: solution exr:arn-breakdown
Yapı gereği $h_{j + 1, j} v_{j + 1} = A v_j - \sum_{i \le j} h_{ij} v_i$ olur; bu, $A v_j$'nin $\mathcal{K}_j$'ye ortogonal parçasıdır. Dolayısıyla $h_{j + 1, j} = 0$ olur ancak ve ancak $A v_j \in \mathcal{K}_j$ ise. $i < j$ için $A v_i \in \mathcal{K}_{i + 1} \subseteq \mathcal{K}_j$ olduğundan bu, ancak ve ancak $A \mathcal{K}_j \subseteq \mathcal{K}_j$ ise geçerlidir. $v_j$, sıfırdan farklı bir sayıya bölünmüş $A^{j - 1} v$ ile $\mathcal{K}_{j - 1}$'den bir vektörün toplamıdır. Bu yüzden $A v_j \in \mathcal{K}_j$ olur ancak ve ancak $A^{j} v \in \mathcal{K}_j$ ise. Yani derecesi $j$ olan bir monik $p$ için $p(A) v = 0$ olur. Daha düşük dereceli hiçbir monik polinom bunu sağlamaz, çünkü süreç $j - 1$ adım çalıştı ve $v, \dots, A^{j - 1} v$ bağımsızdır. Demek ki $j$, $v$'nin minimal polinomunun derecesidir. O zaman $A V_j = V_j H_j$ olur ve $H_j s = \theta s$ eşitliği, $V_j s \ne 0$ ile $A (V_j s) = \theta V_j s$ verir.
:::

::: solution exr:arn-field-of-values
1. Bir Ritz değeri $\lVert s \rVert = 1$ için $\theta = s^{*} H_k s$ biçimindedir ve $y = V_k s$ birim vektörü için $s^{*} H_k s = y^{*} A y$ olur.
2. $v_1 = (1, 1)^{\mathsf T} / \sqrt{2}$ ve $A v_1 = (5, 1)^{\mathsf T} / \sqrt{2}$ olduğundan $h_{11} = 3$, $w = (2, -2)^{\mathsf T} / \sqrt{2}$ ve $h_{21} = 2$ bulunur.
3. $x^{*} A x = 1 + 4 \bar{x}_1 x_2$ olur ve $\bar{x}_1 x_2$, modülü en çok $\lvert x_1 \rvert \lvert x_2 \rvert \le 1/2$ olan her değeri alır. Bu yüzden $W(A)$, $\lvert z - 1 \rvert \le 2$ diskidir. Ritz değeri 3, çift katlı özdeğer 1'e 2 uzaklıkta, diskin kenarında yer alır.
:::

::: solution exr:arn-ritz-interlace
$T_k$, simetrik $T_{k + 1}$ matrisinin baştaki $k \times k$ bloğudur, bu yüzden @cor:man-interlacing eşitsizlikleri verir. Tüm $\beta_j > 0$ olsun ve $\theta$ her ikisinin de özdeğeri olsun. Karakteristik polinomlar @eq:arn-pi-recurrence bağıntısını sağlar, bu yüzden $\pi_{k + 1}(\theta) = \pi_k(\theta) = 0$ eşitliği $\pi_{k - 1}(\theta) = 0$ verir. Aşağı inerek $\pi_0(\theta) = 0$ elde ederiz, oysa $\pi_0 = 1$'dir. Demek ki eşitsizlikler kesindir.
:::

::: solution exr:arn-gauss-degree
1. @eq:arn-pi-recurrence sonrasındaki argüman gereğince $\pi_k(A) v_1 = \beta_1 \cdots \beta_k \, v_{k + 1}$ olur, bu yüzden sol taraf $\lVert \pi_k(A) v_1 \rVert^{2} = (\beta_1 \cdots \beta_k)^{2}$ eder. Sağ tarafta her Ritz değeri için $\pi_k(\theta_i) = 0$ olur.
2. $\alpha_1 = 2$ ve $\pi_1(t) = t - 2$ olur. Sol taraf $\frac{1}{3}(1 + 0 + 1) = 2/3 = \beta_1^{2}$, sağ taraf ise $\pi_1(2)^{2} = 0$ eder.
:::

::: solution exr:arn-kaniel-paige-vector
1. $i \ge 2$ için $\lvert p(\lambda_i) \rvert \le 1$ olduğundan $\tan^{2} \angle(y, u_1) = \sum_{i \ge 2} c_i^{2} p(\lambda_i)^{2} / (c_1^{2} p(\lambda_1)^{2}) \le \tan^{2} \phi_1 / C_{k - 1}(1 + 2 \gamma)^{2}$ olur.
2. $\tan \phi_1 = \sqrt{99}$ ve $C_{29}(1 + 2/98) = 173.44$ olduğundan sınır $0.0574$ çıkar.
3. Bu, @thm:arn-kaniel-paige ispatındaki hesaptır. 1. maddeyle birlikte örnek için $99 \cdot 0.0574^{2} = 0.33$ sınırını verir.
:::

::: solution exr:arn-restart-exact-shift
1. $H_m - \mu I$ tekildir ve $H_m$ indirgenmemiş olduğundan ilk $m - 1$ sütunu bağımsızdır. Bu yüzden $r_{mm} = 0$ olur, $R Q$'nun son satırı 0'dır ve $R Q + \mu I$'nin son satırı $\mu e_m^{\mathsf T}$ olur.
2. İlk adımdan sonra $H$, baştaki $(m - 1) \times (m - 1)$ bloğu $H'$ ve son satırı $\mu_1 e_m^{\mathsf T}$ olan blok biçimini alır ve $H'$'nin özdeğerleri $H_m$'nin diğer özdeğerleridir. Sonraki QR adımında $(m, m - 1)$ elemanı zaten sıfırdır, bu yüzden son dönmesi birim dönmedir. Adım, $H'$ üzerinde kesin kaydırmalı bir QR adımı olarak işler. Tümevarımla $p$ adımdan sonra $j = k, \dots, m - 1$ için $h^{+}_{j + 1, j}$ elemanları sıfırdır.
3. $H^{+}$ blok üst üçgendir; baştaki bloğunda $H_k^{+}$, sondaki bloğunun köşegeninde kaydırmalar yer alır. Özdeğerleri $H_m$'nin özdeğerleridir, bu yüzden $H_k^{+}$'nın özdeğerleri kaydırma olmayan özdeğerlerdir.
:::

::: solution exr:arn-paige-identity
1. $(T R)_{ij} = \sum_l t_{il} r_{lj}$ için $\lvert i - l \rvert \le 1$ ve $l < j$ gerekir, bu yüzden $i \le j$ olur. $i = j$ için yalnızca $l = j - 1$ kalır ve bu $\beta_{j - 1} r_{j - 1, j}$ verir. Aynı biçimde $(R T)_{ij} = \sum_l r_{il} t_{lj}$ için $l > i$ ve $\lvert l - j \rvert \le 1$ gerekir, bu yüzden $i \le j$ olur. $i = j$ için yalnızca $l = j + 1$ kalır ve terim $r_{j, j + 1} \beta_j$ olur.
2. $T$ simetrik olduğundan $T R^{\mathsf T} - R^{\mathsf T} T = (R T)^{\mathsf T} - (T R)^{\mathsf T} = -X^{\mathsf T}$ olur.
3. $s^{\mathsf T} T R s = \theta s^{\mathsf T} R s = s^{\mathsf T} R T s$.
:::

::: solution exr:arn-compute-laplacian
1. Özdeğerler $4 - 2 \cos(i \pi / 31) - 2 \cos(j \pi / 31)$ ifadesiyle verilir. En büyük on farklı değer 7.979477, 7.948799, 7.918120, 7.898017, 7.867338, 7.827654, 7.816557, 7.796976, 7.746194 ve 7.738432'dir. $i \ne j$ olanlar çift katlıdır.
2. `krylov_test.go` içindeki `lcg(900, 1)` başlangıç vektörüyle iki kip de aynı sayıları verir: $k = 80$'de 2, $k = 100$'de 4, $k = 120$'de 6 ve $k = 150$'de 10. $k = 150$'ye kadar ortogonallik kaybı, önemli olan Ritz değerlerini değiştirmez.
3. Yeniden ortogonalleştirme olmadan 7.979477'nin 2 kopyası ve 7.948799'un 2 kopyası vardır. Tam yeniden ortogonalleştirmeyle 7.979477'nin 1 kopyası ve 7.948799'un 2 kopyası vardır. 7.979477 özdeğeri basittir, bu yüzden ikinci kopyası bir hayalettir. 7.948799 özdeğeri çift katlıdır ve yuvarlama hataları onun özuzayının ikinci özvektörünü devreye sokar. Tam çalıştırma olmadan iki durumu ayırt edemezdik. `TestComputeExercise` Go testi bu sayıları kontrol eder.
:::

::: solution exr:arn-lean-det
$2 \times 2$ matrisin determinantını açın ve her değeri kontrol edin:

```lean
example (θ : ℝ) (h : θ = 1 ∨ θ = 3) :
    (!![(2 : ℝ), 1; 1, 2] - θ • (1 : Matrix (Fin 2) (Fin 2) ℝ)).det = 0 := by
  rcases h with rfl | rfl <;>
  · rw [Matrix.det_fin_two]
    simp
    norm_num
```
:::

::: hint exr:arn-kaniel-paige-vector
$y$'yi $A$'nın özvektörleriyle yazın ve $i \ge 2$ için $\lvert p(\lambda_i) \rvert \le 1$ sınırını kullanın.
:::

::: hint exr:arn-restart-exact-shift
İndirgenmemiş bir üst Hessenberg matrisinden bir özdeğer çıkarılırsa rank $m - 1$ olur.
:::

::: hint exr:arn-paige-identity
Hangi $t_{il} r_{lj}$ çarpımlarının sıfırdan farklı olabileceğini sayın.
:::

::: hint exr:arn-lanczos-paper
Yeni sağ ve sol vektörler ortogonal olduğunda ilk adım başarısız olur. Sol başlangıç vektörünü bunu sağlayacak biçimde seçin.
:::
