---
title: Çözümler
source: content/A2-advanced-linear-algebra/13-matrix-analysis/solutions.md
source_hash: "613e2baf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:man-norms
1. $\lVert x \rVert_1 = 7$, $\lVert x \rVert_2 = 5$ ve $\lVert x \rVert_\infty = 4$.
2. Sütun toplamları $4$ ve $6$'dır, bu yüzden $\lVert A \rVert_1 = 6$. Satır toplamları $3$ ve $7$'dir, bu yüzden $\lVert A \rVert_\infty = 7$. Ayrıca $\lVert A \rVert_F = \sqrt{1 + 4 + 9 + 16} = \sqrt{30}$.
3. $\lVert A \rVert = \lVert A^2 \rVert \le \lVert A \rVert^2$ ve $\lVert A \rVert > 0$ olduğundan $\lVert A \rVert \ge 1$.
:::

::: answer chk:man-spectral-radius
1. Birincisi üçgendir ve $1$ özdeğerini iki kez taşır, bu yüzden $\rho = 1$. İkincisinin özdeğerleri $\pm 2$'dir, bu yüzden $\rho = 2$.
2. Evet. Tek özdeğer $0.5$'tir, bu yüzden $\rho(A) = 0.5 < 1$ ve $\lVert A \rVert_\infty = 100.5$ olmasına karşın @thm:man-gelfand gereğince $A^k \to 0$ olur.
3. $\rho(A) = 0.5$ olduğundan toplam $(I - A)^{-1} = \frac{1}{0.75} \begin{bmatrix} 1 & 0.5 \\ 0.5 & 1 \end{bmatrix} = \begin{bmatrix} 4/3 & 2/3 \\ 2/3 & 4/3 \end{bmatrix}$.
:::

::: answer chk:man-perturbation
1. $\det A = 0.01$ ve $A^{-1} = \begin{bmatrix} 101 & -100 \\ -100 & 100 \end{bmatrix}$. Böylece $\lVert A \rVert_\infty = 2.01$, $\lVert A^{-1} \rVert_\infty = 201$ ve $\kappa_\infty(A) = 404.01$.
2. @eq:man-residual-bound gereğince bağıl hata en çok $10^8 \cdot 10^{-15} = 10^{-7}$'dir, bu yüzden yaklaşık yedi basamak doğrudur.
3. $r = b - y = (0, 1)$ ve $\lVert y \rVert_2 = 1$ olduğundan $E = r y^{\mathsf T} = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ ve $\lVert E \rVert_2 = 1$.
:::

::: answer chk:man-gershgorin
1. Disklerin merkezleri $4$, $0$ ve $-4$, yarıçapları $1$, $2$ ve $1$'dir. Gerçek ekseni $[3, 5]$, $[-2, 2]$ ve $[-5, -3]$ aralıklarında keserler ve ayrıktırlar. Bu yüzden her biri bir özdeğer içerir ve matris simetrik olduğundan bu özdeğer gerçektir.
2. Evet. Kesin olarak köşegen baskındır: $3 > 2$, $4 > 3$ ve $2 > 1$.
3. $\kappa_2(V) = 1$ ile @prop:man-bauer-fike gereğince her özdeğerin $1$, $2$ ya da $3$'e uzaklığı en çok $0.1$'dir. Üç disk ayrıktır ve $A + tE$ için @thm:man-gershgorin ispatındaki akıl yürütme her birine bir özdeğer yerleştirir.
:::

::: answer chk:man-min-max
1. @cor:man-interlacing gereğince $5 \ge \mu_1 \ge 2 \ge \mu_2 \ge -1$.
2. $E$ simetriktir, bu yüzden $\lVert E \rVert_2 = \rho(E) \le \lVert E \rVert_\infty \le 10 \cdot 0.01 = 0.1$. @cor:man-weyl gereğince her özdeğer en çok $0.1$ kayar.
3. $k = 1$ için @thm:man-courant-fischer gereğince $a_{ii} = R_A(e_i) \le \lambda_1(A)$.
:::

::: answer chk:man-perron-frobenius
1. Birincisi indirgenemezdir ama ilkel değildir. İkincisi indirgenemez değildir: $a_{21} = 0$ olduğundan çizgede 1'den 2'ye giden bir yol yoktur. Üçüncüsü ilkeldir, çünkü karesi $\begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ pozitiftir.
2. Çizgede $1 \to 3 \to 2 \to 1$ döngüsü vardır, bu yüzden matris indirgenemezdir. Satır toplamları $3$, $4$ ve $3$'tür, bu yüzden @cor:man-collatz-wielandt gereğince $3 \le r \le 4$.
3. Özdeğerler $0$ ve $3$'tür, bu yüzden $r = 3$. $x_1 + x_2 = 3x_1$ eşitliğinden $x_2 = 2x_1$ bulunur ve Perron vektörü $(1, 2)/3$'tür.
:::

::: answer chk:man-markov
1. Özdeğerler $1$ ve $0.7$'dir ve @exr:man-two-state-rate alıştırmasındaki gibi $P^k x - q = 0.7^k (x - q)$. $0.7^k \le 10^{-6}$ olmalıdır, yani $k \ge 6 / \log_{10}(1/0.7) \approx 38.7$ ve $39$ adım yeter.
2. $\gamma = (1 + \cos(\pi/2))/2 = 1/2$. Özdeğerler $1$, $1/2$, $0$ ve $1/2$'dir.
3. Matrisinin $\cos \pi = -1$ özdeğeri vardır. 1. durumdan başlayan yürüyüş, çift sayıda adımdan sonra tek numaralı bir durumda, tek sayıda adımdan sonra çift numaralı bir durumdadır, bu yüzden $P^k e_1$ iki vektör arasında gidip gelir.
:::

## Alıştırmalar

::: solution exr:man-norms-compute
1. $\lVert x \rVert_1 = 5$, $\lVert x \rVert_2 = 3$ ve $\lVert x \rVert_\infty = 2$ ve $2 \le 3 \le 5 \le 3 \cdot 2$.
2. Sütun toplamlarının ve satır toplamlarının hepsi $3$'tür, bu yüzden $\lVert A \rVert_1 = \lVert A \rVert_\infty = 3$. $A$ simetriktir ve özdeğerleri $3$ ve $1$'dir, bu yüzden $\lVert A \rVert_2 = 3$. Ayrıca $\lVert A \rVert_F = \sqrt{4 + 1 + 1 + 4} = \sqrt{10} \approx 3.16$.
3. $\rho(A) = 3$. Bu değer, @prop:man-rho-norm önermesinin izin verdiği gibi üç operatör normuna eşittir ve $\lVert A \rVert_F$'den küçüktür.
:::

::: solution exr:man-gershgorin-compute
1. Satır disklerinin merkezleri $4$, $1$ ve $0.5$, yarıçapları $2$, $0.2$ ve $0.2$'dir. Ayrıktırlar, bu yüzden her biri tek bir özdeğer içerir. Sütun disklerinin yarıçapları $0.1$, $2.2$ ve $0.1$'dir. İkincisi üçüncüyü içerir, bu yüzden sütun diskleri merkezi $4$ ve yarıçapı $0.1$ olan diskte bir özdeğer, diğerlerinin birleşiminde iki özdeğer verir.
2. Matris gerçektir, bu yüzden gerçek olmayan özdeğerleri $\lambda$ ve $\overline{\lambda}$ çiftleri hâlinde gelir. Merkezi gerçek olan bir disk gerçek eksene göre simetriktir. Gerçek olmayan bir $\lambda$ içerseydi $\overline{\lambda}$'yı da içerirdi, bu da iki özdeğer eder.
3. $S^{-1} A S$ matrisinin $(i, j)$ elemanı $a_{ij} s_j / s_i$'dir. Yarıçaplar $2/10 = 0.2$, $0.1 \cdot 10 + 0.1 = 1.1$ ve $0.2$ olur. Merkezi $4$ ve yarıçapı $0.2$ olan ilk disk, ikincisi $2.1$'de bittiği için başka hiçbir diski kesmez. Bu yüzden en büyük özdeğer $[3.8, 4.2]$ içindedir. Değeri $4.065$'tir.
:::

::: solution exr:man-cond-compute
1. $\det A = -1$ ve $A^{-1} = \begin{bmatrix} -7 & 10 \\ 5 & -7 \end{bmatrix}$. İkisinin de en büyük satır toplamı $17$'dir, bu yüzden $\kappa_\infty(A) = 289$.
2. $x = (0, 0.1)$ ve $x' = (-0.17, 0.22)$.
3. $x$'in değişimi $(-0.17, 0.12)$'dir, maksimum normu $0.17$'dir ve bağıl değişim $0.17 / 0.1 = 1.7$'dir. $b$'nin bağıl değişimi $0.01$'dir. $170$ oranı $\kappa_\infty(A) = 289$'un altındadır ve $2.89$ sınırı sağlanır.
:::

::: solution exr:man-interlacing-check
1. $A$'nın özdeğerleri $2 + \sqrt{2} \approx 3.414$, $2$ ve $2 - \sqrt{2} \approx 0.586$'dır. Baştaki $2 \times 2$ alt matrisin özdeğerleri $3$ ve $1$, baştaki $1 \times 1$ alt matrisin özdeğeri $2$'dir.
2. $3.414 \ge 3 \ge 2 \ge 1 \ge 0.586$ ve $3 \ge 2 \ge 1$.
3. Alt matris $2I$'dir, özdeğerleri $2$ ve $2$'dir ve $3.414 \ge 2 \ge 2 \ge 2 \ge 0.586$.
:::

::: solution exr:man-irreducible-check
İlk matrisin $2 \to 1$, $3 \to 2$ ve $1 \to 3$ ayrıtları vardır. Bu, bütün köşelerden geçen bir döngüdür, bu yüzden matris indirgenemezdir. Kuvvetleri permütasyon matrisleridir, bu yüzden ilkel değildir. İkincisinde fazladan $2 \to 3$ ayrıtı vardır, bu yüzden uzunlukları 3 ve 2 olan döngüleri vardır. İlkeldir ve en küçük $m$ değeri $5$'tir. Satır toplamları $1$, $1$ ve $2$'dir, bu yüzden $1 \le r \le 2$; gerçekte $r \approx 1.325$, $x^3 = x + 1$ denkleminin gerçek köküdür. Üçüncüsü üst üçgendir, bu yüzden çizgesinde küçük indisten büyük indise giden ayrıt yoktur ve indirgenemez değildir.
:::

::: solution exr:man-two-state-rate
1. İz $2 - a - b$'dir, bu yüzden özdeğerler $1$ ve $1 - a - b$'dir. Durağan durum $q = (b, a)/(a + b)$'dir.
2. $x - q$ vektörünün elemanlarının toplamı $0$'dır, bu yüzden $x - q = c(1, -1)$. Ayrıca $P(1, -1) = (1 - a - b)(1, -1)$. Böylece $P^k x - q = P^k (x - q) = (1 - a - b)^k (x - q)$.
3. $a = b = 1$ olmadıkça $P$ ilkeldir. $a, b < 1$ ise $P > 0$; biri $1$ ise $P^2 > 0$. $a = b = 1$ için $P$, $-1$ özdeğerli devirli kaydırmadır ve $x = q$ olmadıkça $P^k x$ gidip gelir.
:::

::: solution exr:man-one-norm
Her $x$ için $\lVert Ax \rVert_1 = \sum_i |\sum_j a_{ij} x_j| \le \sum_j |x_j| \sum_i |a_{ij}|$ ve bu değer en büyük sütun toplamı çarpı $\lVert x \rVert_1$'i aşmaz. $j$. sütunun toplamı en büyükse $x = e_j$ sınıra ulaşır. $A^*$'ın elemanları olan $|a_{ji}|$ değerlerinin sütun toplamları, $|a_{ij}|$ değerlerinin satır toplamlarıdır, bu yüzden $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$.
:::

::: solution exr:man-frobenius
1. $\lVert A \rVert_F^2 = \operatorname{tr}(A^* A)$, $A^* A$ matrisinin $\sigma_i^2$ özdeğerlerinin toplamıdır ve bunlardan $r$ tanesi sıfırdan farklıdır. Böylece $\sigma_1^2 \le \lVert A \rVert_F^2 \le r \sigma_1^2$ ve $\lVert A \rVert_2 = \sigma_1$.
2. $b_j$, $B$'nin sütunları olsun. O zaman $\lVert AB \rVert_F^2 = \sum_j \lVert A b_j \rVert_2^2 \le \lVert A \rVert_2^2 \sum_j \lVert b_j \rVert_2^2 = \lVert A \rVert_2^2 \lVert B \rVert_F^2$.
3. Her operatör normu için $\lVert I \rVert = 1$'dir, ama $\lVert I \rVert_F = \sqrt{n}$.
:::

::: solution exr:man-normal-powers
1. @thm:spec-complex gereğince, $U$ üniter olmak üzere $A = U \Lambda U^*$ olur. O zaman $\lVert A \rVert_2 = \lVert \Lambda \rVert_2 = \max |\lambda_i| = \rho(A)$. $A^k = U \Lambda^k U^*$ kuvveti de normaldir, bu yüzden $\lVert A^k \rVert_2 = \rho(A^k) = \rho(A)^k$.
2. $\lVert A \rVert_2 \approx 2.31$ ve $A^2 = \begin{bmatrix} 0.81 & 3.4 \\ 0 & 0.64 \end{bmatrix}$ için $\lVert A^2 \rVert_2 \approx 3.55$, oysa $\rho(A) = 0.9$. Matris normal değildir: $A A^*$ matrisinin $(1, 1)$ elemanı $4.81$, $A^* A$ matrisinin ise $0.81$'dir.
:::

::: solution exr:man-iteration
1. $D x_{k+1} = b - R x_k$ eşitliğinden $x_{k+1} = -D^{-1} R x_k + D^{-1} b$ bulunur, bu yüzden $B = -D^{-1} R$ ve $c = D^{-1} b$. Bir sabit nokta için $Dx + Rx = b$ olur, bu da $Ax = b$ demektir.
2. $B$'nin $i$. satırının elemanları $j \ne i$ için $-a_{ij}/a_{ii}$, köşegende ise $0$'dır, bu yüzden büyüklüklerinin toplamı $R_i / |a_{ii}| < 1$'dir. Böylece @prop:man-rho-norm gereğince $\rho(B) \le \lVert B \rVert_\infty < 1$.
3. Çözüm $(1, 1)$'dir ve $\lVert B \rVert_\infty = 1/3$. Adımlar $x_1 = (1.25, 1.333)$, $x_2 = (0.917, 0.917)$ ve $x_3 = (1.021, 1.028)$ verir.
:::

::: solution exr:man-diag-dominant
Özdeğerler @thm:cip-self-adjoint-real gereğince gerçektir. @thm:man-gershgorin gereğince her biri $R_i < a_{ii}$ olan bir $|z - a_{ii}| \le R_i$ diskinde yer alır, bu yüzden her biri pozitiftir ve $A$ pozitif tanımlıdır. Karşıtı yanlıştır: $\begin{bmatrix} 2 & 2 \\ 2 & 3 \end{bmatrix}$ matrisinin özdeğerleri $(5 \pm \sqrt{17})/2 > 0$'dır, ama ilk satırı baskın değildir.
:::

::: solution exr:man-row-sums
1. $\mathbf{1} > 0$ olmak üzere $A \mathbf{1} = c \mathbf{1}$ olur ve @thm:man-perron-frobenius teoreminin 3. maddesi gereğince $\mathbf{1}$, Perron vektörünün bir katıdır ve $c = r$. Perron vektörü $\mathbf{1}/n$'dir.
2. $P^{\mathsf T}$'nin satır toplamları $P$'nin sütun toplamlarıdır, hepsi $1$'dir ve $P^{\mathsf T}$ indirgenemezdir. Böylece $\rho(P) = \rho(P^{\mathsf T}) = 1$.
3. Çizgenin $2 \to 1$, $1 \to 2$, $3 \to 2$ ve $2 \to 3$ ayrıtları vardır, bu yüzden matris indirgenemezdir. Bütün satır toplamları $4$'tür, bu yüzden $r = 4$.
:::

::: solution exr:man-steady-exists
1. @exr:man-row-sums alıştırmasından $\rho(P) = 1$ olur ve @thm:man-perron-frobenius, $1$ için bir $x > 0$ özvektörü verir. Bunu toplamı $1$ olacak biçimde ölçeklerseniz $q > 0$ durağan durumunu elde edersiniz. Her durağan durum, $1$ için bir $y \ge 0$ özvektörüdür, bu yüzden madde 3 gereğince $x$'in bir katıdır ve toplamın $1$ olması katı belirler.
2. $q = (1, 1, 1, 1)/4$. Sonra $P e_1 = (e_2 + e_4)/2$ ve $P^2 e_1 = (e_1 + e_3)/2$ olur ve buradan sonra iki vektör sırayla tekrarlanır.
:::

::: solution exr:man-hilbert-digits
Bir deneme makinesinde tahminler $2.84 \times 10^4$, $3.39 \times 10^{10}$ ve $3.9 \times 10^{16}$ çıktı. En büyük hatalar $5 \times 10^{-13}$, $7 \times 10^{-7}$ ve $2.5 \times 10^{-2}$ idi; $\kappa_1 u$ değerleri ise yaklaşık $3 \times 10^{-12}$, $4 \times 10^{-6}$ ve $4$ idi. Böylece $y$'de yaklaşık 12, 6 ve 1 basamak doğrudur. $n = 12$ için sınır hiçbir şey vaat etmez ve sonuç yine de @fig:man-error-bound içindeki resimde olduğu gibi sınırdan biraz daha iyidir. Son basamaklar başka bir makinede farklı olabilir.
:::

::: hint exr:man-weyl-general
$A$'nın $\lambda_i, \dots, \lambda_n$ özdeğerlerine ait özvektörlerinin gerdiği uzayı, $B$'nin $\lambda_j, \dots, \lambda_n$ özdeğerlerine ait özvektörlerinin gerdiği uzayı ve $A + B$'nin $\lambda_1, \dots, \lambda_{i+j-1}$ özdeğerlerine ait özvektörlerinin gerdiği uzayı alın. Üçünde de bulunan bir $x \ne 0$ vektörü bulmak için boyutları sayın ve $x$ noktasında Rayleigh bölümlerini karşılaştırın.
:::

::: hint exr:man-jordan-split
$(1, \lambda, \dots, \lambda^{n-1})$ vektörü, $\varepsilon$'un her $n$. dereceden $\lambda$ kökü için bir özvektördür. Böylece $V = DF$ olur; burada $D = \operatorname{diag}(1, \delta, \dots, \delta^{n-1})$, $\delta = |\varepsilon|^{1/n}$ ve $F$'nin sütunları ortogonal ve eşit uzunluktadır. Madde 2'de sınır $\kappa_2(V) |\varepsilon|$'dur.
:::

::: hint exr:man-periodic
$Aw = \lambda w$ olsun. @thm:man-perron-frobenius ispatının 5. adımı, ölçeklemeden sonra $|w| = x > 0$ verir, yani $w = Dx$ olur; burada $D$ köşegendir ve $|d_{ii}| = 1$. $C = e^{-i\theta} D^{-1} A D$ olsun. O zaman $Cx = rx$ ve $|c_{ij}| = a_{ij}$; $C = A$ olduğunu gösterin. Bu durumda $e^{i\theta}$ sayıları çarpma altında sonlu bir grup oluşturur.
:::
