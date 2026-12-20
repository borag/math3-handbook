---
title: Çözümler
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/solutions.md
source_hash: "12f17452"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nla-floating
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$ ve $u = 2^{-24} \approx 6.0 \cdot 10^{-8}$.
2. $\gamma_3 = 3u / (1 - 3u) \approx 3.3 \cdot 10^{-16}$.
3. Burada $s = 2^{-52}$ ve $\sum \lvert x_i y_i \rvert \approx 2$ olduğundan sınır $\lvert \hat{s} - s \rvert \le 2 \gamma_2 \approx 2^{-51} = 2s$ olur. Bu sınır 2'ye kadar bir bağıl hataya izin verir, yani hiçbir doğru basamak vaat etmez. Bu örnekte hesaplanan toplam aslında kesindir, ama terimlerin birbirini götürmesi genel olarak bağıl doğruluğu yok eder.
:::

::: answer chk:nla-stability
1. @eq:nla-rule gereğince bağıl hata en çok yaklaşık $10^{8} \cdot 10 \cdot 1.1 \cdot 10^{-16} \approx 10^{-7}$ olur, yani yaklaşık 7 doğru basamak elde edilir.
2. Birinci adım 1. satırı 2. ve 3. satırlara, ikinci adım ise 2. satırı 3. satıra ekler. Böylece $U = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 4 \end{bmatrix}$ ve $\rho_3 = 4$ bulunur.
3. $Q(v + e) - Qv = Qe$ ve $\lVert Qe \rVert_2^2 = e^{\mathsf T} Q^{\mathsf T} Q e = \lVert e \rVert_2^2$.
:::

::: answer chk:nla-qr-algorithm
1. $i > j + 1$ koşulunu sağlayan altı $(i, j)$ elemanı: $(3, 1)$, $(4, 1)$, $(5, 1)$, $(4, 2)$, $(5, 2)$ ve $(5, 3)$.
2. @eq:nla-qr-step gereğince yeni matris, $Q$ ortogonal olmak üzere $Q^{\mathsf T} H Q$ olur; bu bir benzerliktir.
3. $(2, 1)$ elemanı; bu eleman her adımda $9.9 / 10 = 0.99$ çarpanıyla küçülür. $(3, 2)$ elemanı ise $1 / 9.9$ çarpanıyla küçülür.
:::

::: answer chk:nla-krylov
1. $A e_1 = e_2$ ve $A^2 e_1 = e_3$ olduğundan $\mathcal{K}_3(A, e_1) = \operatorname{span}\{e_1, e_2, e_3\}$.
2. $H_k = Q_k^{\mathsf T} A Q_k$ simetriktir. Alt köşegenin altındaki elemanları sıfır olan simetrik bir matrisin üst köşegeninin üstündeki elemanları da sıfırdır.
3. Çarpan $99/101 \approx 0.980$'dir. $2 \cdot 0.980^k \le 10^{-10}$ olmalıdır, buradan $k \approx \ln(2 \cdot 10^{10}) / 0.0198 \approx 1200$ bulunur.
:::

::: answer chk:nla-randomized
1. 1 olasılıkla 30 örnek.
2. $QQ^{\mathsf T} A$ matrisinin rankı en çok $\ell$'dir ve @thm:eckart-young gereğince rankı en çok $\ell$ olan her $B$ matrisi için $\lVert A - B \rVert_2 \ge \sigma_{\ell + 1}$ olur.
3. Beşinci kuvvetler: $1$, $0.9^5 \approx 0.590$ ve $0.8^5 \approx 0.328$.
:::

## Alıştırmalar

::: solution exr:nla-epsilon
1. `float32` için $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.2 \cdot 10^{-7}$ ve $u = 2^{-24} \approx 6.0 \cdot 10^{-8}$ olur, bu da yaklaşık 7 ondalık basamaktır. `bfloat16` için $\varepsilon_{\mathrm{mach}} = 2^{-7} \approx 7.8 \cdot 10^{-3}$ ve $u \approx 3.9 \cdot 10^{-3}$ olur, bu da 2 ile 3 basamak arasındadır.
2. $1 + 2^{-53}$ sayısı $1$ ile $1 + 2^{-52}$ sayılarının tam ortasındadır. Tam ortada kalma durumunda son basamağı çift olan sayı seçilir; bu sayı $1$'dir. Yani $\operatorname{fl}(1 + u) = 1$.
3. Hayır. $u < x \le \varepsilon_{\mathrm{mach}}$ koşulunu sağlayan her $x$ için $1 + x$ sayısı $1$'e göre $1 + \varepsilon_{\mathrm{mach}}$'e daha yakındır, dolayısıyla $\operatorname{fl}(1 + x) > 1$ olur. Bu $x$ değerlerinin kümesinin en küçük elemanı yoktur. En büyük alt sınırı $u$'dur.
:::

::: solution exr:nla-hessenberg-3
$v = (3, 4) - (-5, 0) = (8, 4)$ ya da ölçekledikten sonra $(2, 1)$ alın. O zaman $P = I - 2 vv^{\mathsf T} / v^{\mathsf T} v = \begin{bmatrix} -3/5 & -4/5 \\ -4/5 & 3/5 \end{bmatrix}$ ve $P(3, 4) = (-5, 0)$ olur. $A$'nın 2. ve 3. satırlarını $P$ ile çarpmak $(-5, -3/5, -11/5)$ ve $(0, -4/5, 2/5)$ satırlarını verir. Sonra 2. ve 3. sütunlar $P$ ile karıştırılır:
$$ H = \begin{bmatrix} 1 & -2 & -1 \\ -5 & 53/25 & -21/25 \\ 0 & 4/25 & 22/25 \end{bmatrix} . $$
$(3, 1)$ elemanı 0'dır, dolayısıyla $H$ üst Hessenberg matrisidir ve izi $1 + 53/25 + 22/25 = 4$ olup $A$'nın izine eşittir.
:::

::: solution exr:nla-wilkinson-matrix
Pivot adaylarının hepsinin mutlak değeri 1'dir, bu yüzden hiçbir satır yer değiştirmez. Birinci adım 1. satırı 2., 3. ve 4. satırlara ekler ve son sütun $(1, 2, 2, 2)$ olur. İkinci adım 2. satırı 3. ve 4. satırlara ekler ve son sütun $(1, 2, 4, 4)$ olur. Üçüncü adım 3. satırı 4. satıra ekler. Böylece
$$ U = \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 8 \end{bmatrix} , $$
$L$'nin köşegeninin altındaki her elemanı $-1$'dir ve $\rho_4 = 8 = 2^3$ olur.
:::

::: solution exr:nla-krylov-dim
$\mathcal{K}_1 = \operatorname{span}\{(1, 1, 0)\}$. $Ab = (1, 2, 0)$ olduğundan $\mathcal{K}_2$, $z = 0$ düzlemidir. $A^2 b = (1, 4, 0)$ bu düzlemde yer aldığından $\mathcal{K}_3 = \mathcal{K}_2$ olur. $b$ vektörü yalnızca $e_1$ ve $e_2$ özvektörlerinin bir doğrusal bileşimidir ve bunların germesi $A$ altında değişmezdir. $x = (1, \frac{1}{2}, 0)$ çözümü $\mathcal{K}_2$ içindedir ve @thm:nla-cg-optimal gereğince $x_2$, hatayı $\mathcal{K}_2$ üzerinde en küçük yapar, dolayısıyla $x_2 = x$.
:::

::: solution exr:nla-qr-by-hand
1. $H = QR$ olur; burada $Q = \frac{1}{\sqrt{5}} \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}$ ve $R = \frac{1}{\sqrt{5}} \begin{bmatrix} 5 & 4 \\ 0 & -3 \end{bmatrix}$. Sonra $H' = RQ = \frac{1}{5} \begin{bmatrix} 13 & -6 \\ -6 & -3 \end{bmatrix}$ olur. $(2, 1)$ elemanı $2$'den $-1.2$'ye geçti. Uzun vadede her adım onu yaklaşık $\lvert -1 / 3 \rvert$ ile çarpar.
2. $H - I = \begin{bmatrix} 0 & 2 \\ 2 & 0 \end{bmatrix} = QR$ olur; burada $Q = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $R = 2I$. Sonra $RQ + I = H$ olur. $1$ kaydırması $3$ ile $-1$ arasında tam ortadadır, bu yüzden $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ çarpanı 1'dir.
3. $H - 3I = \begin{bmatrix} -2 & 2 \\ 2 & -2 \end{bmatrix} = QR$ olur; burada $Q = \frac{1}{\sqrt{2}} \begin{bmatrix} -1 & 1 \\ 1 & 1 \end{bmatrix}$ ve $R = \begin{bmatrix} 2\sqrt{2} & -2\sqrt{2} \\ 0 & 0 \end{bmatrix}$. Sonra $RQ = \begin{bmatrix} -4 & 0 \\ 0 & 0 \end{bmatrix}$ ve $H' = \begin{bmatrix} -1 & 0 \\ 0 & 3 \end{bmatrix}$ olur. Yani $h'_{21} = 0$ ve $h'_{22} = 3$: tek adım özdeğeri bulur.
:::

::: solution exr:nla-cg-two-steps
$r_0 = p_0 = (1, 2)$ ile başlayın. Sonra $A p_0 = (6, 7)$, $\alpha_0 = 5/20 = 1/4$, $x_1 = (1/4, 1/2)$ ve $r_1 = (-1/2, 1/4)$ olur ve $r_1^{\mathsf T} r_0 = 0$'dır. Ardından $\beta_0 = (5/16)/5 = 1/16$ ve $p_1 = (-7/16, 3/8)$ olur ve $p_1^{\mathsf T} A p_0 = -42/16 + 21/8 = 0$'dır. Sonra $A p_1 = (-11/8, 11/16)$, $\alpha_1 = (5/16)/(110/128) = 4/11$ ve
$$ x_2 = \left( \tfrac{1}{4}, \tfrac{1}{2} \right) + \tfrac{4}{11} \left( -\tfrac{7}{16}, \tfrac{3}{8} \right) = \left( \tfrac{1}{11}, \tfrac{7}{11} \right) . $$
Gerçekten de $A x_2 = (11/11, 22/11) = b$ ve $r_2 = 0$.
:::

::: solution exr:nla-outer-product
$1 \cdot 1 = 1$ ve $1 \cdot (1 + \varepsilon) = 1 + \varepsilon$ çarpımları kesindir. $(1 + \varepsilon)^2 = 1 + 2\varepsilon + \varepsilon^2$ çarpımı $1 + 2\varepsilon$'e yuvarlanır, çünkü 1 yakınında ardışık sayılar arasındaki uzaklık $\varepsilon$'dur ve $\varepsilon^2 < \varepsilon / 2$'dir. Böylece
$$ \operatorname{fl}(x y^{\mathsf T}) = \begin{bmatrix} 1 & 1 + \varepsilon \\ 1 + \varepsilon & 1 + 2\varepsilon \end{bmatrix} , \qquad \det = 1 + 2\varepsilon - (1 + \varepsilon)^2 = -\varepsilon^2 \neq 0 . $$
@eq:nla-model gereğince her elemanın bağıl hatası en çok $u$'dur. Ama bir $\hat{x} \hat{y}^{\mathsf T}$ matrisinin rankı en çok 1'dir, bu yüzden hesaplanan matris, $x$ ve $y$'ye yakın olsun ya da olmasın, hiçbir iki vektörün kesin dış çarpımı değildir.
:::

::: solution exr:nla-ritz-bounds
Kesin aritmetikte $T_k = Q_k^{\mathsf T} A Q_k$, $T_{k + 1}$'in sol üst köşesindeki $k \times k$ bloktur. @cor:man-interlacing gereğince $T_k$'nin özdeğerleri $T_{k + 1}$'in özdeğerleriyle iç içe geçer, dolayısıyla $\theta^{(k)}_{\max} \le \theta^{(k + 1)}_{\max}$. İkinci eşitsizlik için, @thm:rayleigh gereğince $\theta^{(k)}_{\max}$, $y^{\mathsf T} T_k y / y^{\mathsf T} y$ değerinin en büyüğüdür. $x = Q_k y$ ile $x^{\mathsf T} x = y^{\mathsf T} y$ ve $x^{\mathsf T} A x = y^{\mathsf T} T_k y$ olur. Yani $\theta^{(k)}_{\max}$, $A$'nın Rayleigh bölümünün bir değeridir ve bu değer en çok $\lambda_{\max}(A)$ olabilir.
:::

::: solution exr:nla-qr-power
$k = 1$ için $A = Q_1 R_1$ ve $H_1 = R_1 Q_1 = Q_1^{\mathsf T} A Q_1$. İki iddianın da $k - 1$ için doğru olduğunu varsayın. Bu durumda $H_k = R_k Q_k = Q_k^{\mathsf T} H_{k - 1} Q_k = Q_k^{\mathsf T} \bar{Q}_{k - 1}^{\mathsf T} A \bar{Q}_{k - 1} Q_k = \bar{Q}_k^{\mathsf T} A \bar{Q}_k$. Kuvvetler için $A \bar{Q}_{k - 1} = \bar{Q}_{k - 1} H_{k - 1} = \bar{Q}_{k - 1} Q_k R_k$ olur. Böylece
$$ A^k = A \bar{Q}_{k - 1} \bar{R}_{k - 1} = \bar{Q}_{k - 1} Q_k R_k \bar{R}_{k - 1} = \bar{Q}_k \bar{R}_k . $$
:::

::: solution exr:nla-rsvd-exact
Bir çalıştırmada $\ell = 4$ için $0.158$, $\ell = 5$ için $2.0 \cdot 10^{-15}$ ve $\ell = 8$ için $1.5 \cdot 10^{-15}$ yazdırıldı. $\ell = 4$ için $QQ^{\mathsf T} A$ matrisinin rankı en çok 4'tür, bu yüzden @thm:eckart-young gereğince hata en az $\sigma_5 = 1/16$ olur. Dört rastgele örnek en iyi 4 boyutlu alt uzayı bulmaz, bu yüzden hata daha büyüktür. $\ell = 5$ için @prop:nla-range-exact, örneklerin $A$'nın görüntüsünü gerdiğini söyler ve hata yuvarlamadan ibarettir. $\ell = 8$ için fazladan örnekler görüntüye bir şey eklemez ve hata yuvarlama düzeyinde kalır.
:::

::: hint exr:nla-tridiagonal
$A$ simetrikse $Q^{\mathsf T} A Q$ de simetriktir ve simetrik bir Hessenberg matrisi üç köşegenlidir. QR adımı için @eq:nla-qr-step eşitliğini ve @thm:nla-qr-step teoremini birlikte kullanın. Yalnızca köşegeni ve alt köşegeni saklayın ve her dönmenin değiştirdiği elemanları sayın.
:::

::: hint exr:nla-shift-exact
$H - sI$ matrisinin ilk $n - 1$ sütunu doğrusal bağımsızdır, çünkü alt köşegen elemanları sıfırdan farklıdır. Bu yüzden dönmeler, ilk $n - 1$ köşegen elemanı sıfırdan farklı olan bir $R$ verir ve $\det R = 0$ olduğundan $r_{nn} = 0$ olmak zorundadır. O zaman $R$'nin ve $RQ$'nun son satırı 0'dır.
:::

::: hint exr:nla-lanczos-from-arnoldi
Arnoldi yönteminde $h_{ij} = q_i^{\mathsf T} A q_j$ olur. $H_k$ simetrik ve üç köşegenli olduğundan $i < j - 1$ için $h_{ij} = 0$ ve $h_{j - 1, j} = h_{j, j - 1} = \beta_{j - 1}$ olur.
:::

::: hint exr:nla-cg-chebyshev
$\lambda \mapsto (\lambda_{\max} + \lambda_{\min} - 2\lambda)/(\lambda_{\max} - \lambda_{\min})$ dönüşümü $[\lambda_{\min}, \lambda_{\max}]$ aralığını, üzerinde $\lvert T_k \rvert \le 1$ olan $[-1, 1]$ aralığına, 0'ı da $z = (\kappa + 1)/(\kappa - 1)$ noktasına götürür. $z > 1$ için $T_k(z) = \frac{1}{2}\bigl((z + \sqrt{z^2 - 1})^k + (z - \sqrt{z^2 - 1})^k\bigr)$ ve $z + \sqrt{z^2 - 1} = (\sqrt{\kappa} + 1)/(\sqrt{\kappa} - 1)$ olur.
:::
