---
title: Çözümler
source: content/C3-numerical-linear-algebra/01-norms-conditioning/solutions.md
source_hash: "1f8b510e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cond-opening
1. $\delta = 1$ için $\kappa_\infty(A) = (2 + 1)^2/1 = 9$. Sağ taraf $b = (2, 3)$ için $x = (1, 1)$, $b = (2, 4)$ için $x = (0, 2)$ bulunur.
2. $(2 + \delta)^2 \le 10 \delta$ eşitsizliği $\delta^2 - 6\delta + 4 \le 0$ demektir. Buradan $3 - \sqrt5 \le \delta \le 3 + \sqrt5$ bulunur, yani yaklaşık $0.76 \le \delta \le 5.24$.
3. Saklanan verilerin bağıl hataları en çok $u \approx 1.1 \cdot 10^{-16}$ olur ve $\kappa_\infty(A) u \approx 1.1 \cdot 10^{-4}$ eder. Bu yüzden bir yöntem yaklaşık 4 doğru basamak vaat edebilir, hiçbir yöntem daha fazlasını vaat edemez.
:::

::: answer chk:cond-vector-norms
1. $\lVert x \rVert_1 = 5$, $\lVert x \rVert_2 = 3$, $\lVert x \rVert_4 = 33^{1/4} \approx 2.397$ ve $\lVert x \rVert_\infty = 2$.
2. 1-normu için $y = (1, -1, 1)$: $\lVert y \rVert_\infty = 1$ ve $y^{\mathsf T} x = 5$. $\infty$-normu için $y = (0, -1, 0)$ ya da $y = (0, 0, 1)$ ya da $0 \le t \le 1$ olan herhangi bir $(0, -t, 1 - t)$: $\lVert y \rVert_1 = 1$ ve $y^{\mathsf T} x = 2$.
3. Norm yalnızca $|x_1|$ ve $|x_2|$ değerlerine bağlıdır, bu yüzden mutlaktır. Birim yuvarı, köşeleri $(\pm\frac12, 0)$ ve $(0, \pm 1)$ olan eşkenar dörtgendir ve $|y_1 x_1 + y_2 x_2|$ ifadesinin bu dörtgen üzerindeki en büyük değeri bir köşededir. Bu yüzden dual norm $\max(|y_1|/2, |y_2|)$ olur.
:::

::: answer chk:cond-matrix-norms
1. $\lVert A \rVert_1 = 4$, $\lVert A \rVert_\infty = 3$ ve $\lVert A \rVert_F = \sqrt{14}$. $A^{\mathsf T} A$ matrisinin satırları $(4, -2)$ ve $(-2, 10)$'dur, bu yüzden $\lVert A \rVert_2^2 = 7 + \sqrt{13} \approx 10.6 \le 12$.
2. 1-normunun dualinin $\infty$-normu olduğunu kullanarak @lem:cond-rank-one ile $\lVert ab^{\mathsf T} \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty = 3 \cdot 3 = 9$ bulunur.
3. $\lVert A \rVert_{S_1} = 7$, $\lVert A \rVert_{S_2} = 5$ ve $\lVert A \rVert_{S_\infty} = 4$.
:::

::: answer chk:cond-problems
1. $A^{-1}$ matrisinin satırları $(-2, 1)$ ve $(\frac32, -\frac12)$'dir. Böylece $\lVert A \rVert_1 = 6$, $\lVert A^{-1} \rVert_1 = \frac72$ ve $\kappa_1(A) = 21$ olur, bu $\kappa_\infty(A)$ ile aynıdır.
2. $\lVert A^{-1} \rVert_\infty = 10^6$. $b = (1, 0)$ için $A^{-1} b = (1, 0)$ ve koşul sayısı $10^6 \cdot 1/1 = 10^6$'dır. $b = (0, 1)$ için $A^{-1} b = (0, 10^6)$ ve koşul sayısı $10^6 \cdot 1/10^6 = 1$'dir.
3. $\varepsilon \kappa(A) = 10^{-4}$, bu yüzden ikinci sınır $2 \cdot 10^{-4}/(1 - 10^{-4}) \approx 2.0002 \cdot 10^{-4}$ verir.
:::

::: answer chk:cond-distance
1. En küçük tekil değer $0.01$'dir, bu yüzden uzaklık $0.01$'dir ve $\operatorname{diag}(3, 0)$ en yakın tekil matrislerden biridir.
2. $A^{-1}$ matrisinin satırları $(2, -1)$ ve $(-1, 1)$'dir, bu yüzden $\lVert A^{-1} \rVert_\infty = 3$ ve $\operatorname{dist}_\infty(A) = \frac13$.
3. Hayır. Bir tekil matrise bağıl uzaklık $10^{-20}$'dir ve bu, $u \approx 1.1 \cdot 10^{-16}$'nın çok altındadır. Elemanları yuvarlamak saklanan matrisi tekil yapabilir de yapmayabilir de, bu yüzden veriler soruya karar vermez.
:::

::: answer chk:cond-componentwise
1. $|A^{-1}| \, |A| = I$, bu yüzden $\operatorname{cond}(A) = 1$ olur, oysa $\kappa_\infty(A) = 10^8$'dir. Köşegen bir sistem, eleman eleman tam doğrulukla çözülür.
2. $|A^{-1}| \, |A|$ matrisinin satırları $(5, 8)$ ve $(3, 5)$'tir, bu yüzden $|A^{-1}| \, |A| \, |x| = (5, 3)$ ve $\operatorname{cond}(A, x) = 5$.
3. $|A|$ matrisinin satır toplamları 3 ve 7'dir, bu yüzden $D = \operatorname{diag}(\frac13, \frac17)$. O zaman $\lVert DA \rVert_\infty = 1$ olur. $(DA)^{-1} = A^{-1} D^{-1}$ matrisinin satırları $(-6, 7)$ ve $(\frac92, -\frac72)$'dir ve $\lVert (DA)^{-1} \rVert_\infty = 13$.
:::

::: answer chk:cond-pictures
1. $x = H_2^{-1}(1, 0) = (4, -6)$ ve $x = H_2^{-1}(1, 1) = (-2, 6)$.
2. $\kappa_\infty(H_8) u \approx 3.8 \cdot 10^{-6}$, bu yüzden pratik kural yaklaşık 5 doğru basamak vaat eder. `norms` paketinin `TestHilbertSolve` testi $4.2 \cdot 10^{-7}$ hatasını bulur, yani biraz daha iyidir.
3. $V$ matrisinin satırları $(1, 0)$ ve $(1, 1)$'dir, $V^{-1}$ matrisinin satırları $(1, 0)$ ve $(-1, 1)$'dir. Böylece $\kappa_\infty(V) = 2 \cdot 2 = 4$.
:::

## Alıştırmalar

::: solution exr:cond-norms-by-hand
1. $\lVert x \rVert_1 = 11$, $\lVert x \rVert_2 = \sqrt{49} = 7$ ve $\lVert x \rVert_\infty = 6$.
2. 1-normu için $y = (1, -1, 1)$, $\lVert y \rVert_\infty = 1$ ve $y^{\mathsf T} x = 11$. 2-normu için $y = x/7$, $y^{\mathsf T} x = 49/7 = 7$. $\infty$-normu için $y = (0, -1, 0)$, $\lVert y \rVert_1 = 1$ ve $y^{\mathsf T} x = 6$.
3. 1-normu için $y^{\mathsf T} x = \sum_i y_i x_i = \sum_i |x_i|$ ve $|y_i| \le 1$ koşulları, $x_i \ne 0$ olan her yerde $y_i = \operatorname{sign} x_i$ olmasını gerektirir. Burada hiçbir eleman 0 değildir. $\infty$-normu için $|y^{\mathsf T} x| \le 6 \sum_i |y_i|$ olur ve eşitlik yalnızca $y$, $|x_i| < 6$ olan yerlerde sıfırsa sağlanır, yani $y = (0, -1, 0)$. 2-normu için Cauchy-Schwarz eşitsizliğinde eşitlik, $y$'nin $x$'in bir katı olmasını gerektirir. $x = (0, -6, 3)$ ile $|s| \le 1$ olan her $y = (s, -1, 1)$, 1-normu için bir dual vektördür. $x = (2, -6, 6)$ ile $0 \le t \le 1$ olan her $y = (0, -t, 1 - t)$, $\infty$-normu için bir dual vektördür.
:::

::: solution exr:cond-kappa-by-hand
1. $\det A = 1$ ve $A^{-1}$ matrisinin satırları $(1, -1)$ ve $(-1, 2)$'dir. $\lVert A \rVert_1$, $\lVert A \rVert_\infty$, $\lVert A^{-1} \rVert_1$ ve $\lVert A^{-1} \rVert_\infty$ normlarının dördü de 3'tür, bu yüzden $\kappa_1(A) = \kappa_\infty(A) = 9$.
2. Özdeğerler $\lambda^2 - 3\lambda + 1$ polinomunun kökleridir, yani $(3 \pm \sqrt5)/2$. Simetrik pozitif tanımlı bir matriste özdeğerler tekil değerlerdir, bu yüzden $\kappa_2(A) = (3 + \sqrt5)/(3 - \sqrt5) = (3 + \sqrt5)^2/4 = (7 + 3\sqrt5)/2 \approx 6.854$.
3. @eq:cond-two-norm-bound ile $\lVert A \rVert_2 \le \sqrt{3 \cdot 3} = 3$ bulunur, $A^{-1}$ için de aynıdır. Böylece $\kappa_2(A) \le 9 = \kappa_\infty(A)$. `TestExerciseNumbers` testi bu sayıları kontrol eder.
:::

::: solution exr:cond-skeel-by-hand
1. $|A^{-1}| \, |A|$ matrisinin satırları $(3, 2)$ ve $(4, 3)$'tür, bu yüzden $\operatorname{cond}(A) = 7 < 9 = \kappa_\infty(A)$.
2. $x = (1, 0)$ için $|A^{-1}| \, |A| \, |x| = (3, 4)$ ve $\operatorname{cond}(A, x) = 4$. $x = (1, -1)$ için $|x| = (1, 1)$ olur, sonuç $(5, 7)$ ve $\operatorname{cond}(A, x) = 7$.
3. $|A|$ matrisinin satır toplamları 3 ve 2'dir, bu yüzden $D = \operatorname{diag}(\frac13, \frac12)$. O zaman $DA$ matrisinin satırları $(\frac23, \frac13)$ ve $(\frac12, \frac12)$'dir ve $\lVert DA \rVert_\infty = 1$. $(DA)^{-1} = A^{-1} D^{-1}$ matrisinin satırları $(3, -2)$ ve $(-3, 4)$'tür, normu 7'dir.
:::

::: solution exr:cond-distance-by-hand
1. $\lVert A^{-1} \rVert_\infty = 3$, bu yüzden $\operatorname{dist}(A) = \frac13$.
2. $\lVert w \rVert_\infty = 1$ olan $w = (-1, 1)$ alın. O zaman $x = A^{-1} w = (-2, 3)$ için $\lVert x \rVert_\infty = 3 = \lVert A^{-1} \rVert_\infty$ olur. $x$'in bir dual vektörü $y = (0, 1)$'dir. Böylece $\Delta A = -w y^{\mathsf T}/3$ matrisinin satırları $(0, \frac13)$ ve $(0, -\frac13)$ olur, $A + \Delta A$ matrisinin satırları ise $(2, \frac43)$ ve $(1, \frac23)$'tür. Determinantı $\frac43 - \frac43 = 0$ ve $(A + \Delta A) x = 0$.
3. 2-normunda uzaklık, en küçük tekil değer olan $(3 - \sqrt5)/2 \approx 0.382$'dir. Bu, $\frac13$'ten biraz büyüktür ve @eq:cond-two-norm-bound ile iki uzaklıktan biri ötekinin en çok $\sqrt2$ katıdır.
:::

::: solution exr:cond-norm-equivalence
1. $\lVert x \rVert_1^2 = \sum_{i, j} |x_i| \, |x_j| \ge \sum_i |x_i|^2 = \lVert x \rVert_2^2$ olur ve eşitlik, en çok bir eleman 0'dan farklıysa sağlanır. Cauchy-Schwarz eşitsizliğiyle $\sum_i 1 \cdot |x_i| \le \sqrt n \, \lVert x \rVert_2$ olur ve eşitlik, bütün $|x_i|$ değerleri eşitse sağlanır.
2. $\lVert Ax \rVert_1 \le \sqrt n \, \lVert Ax \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \lVert x \rVert_2 \le \sqrt n \, \lVert A \rVert_2 \lVert x \rVert_1$ üst sınırı verir. $\lVert Ax \rVert_2 \le \lVert Ax \rVert_1 \le \lVert A \rVert_1 \lVert x \rVert_1 \le \sqrt n \, \lVert A \rVert_1 \lVert x \rVert_2$ alt sınırı verir.
3. 2\. maddeyi $A$ ve $A^{-1}$ için uygulayın ve çarpın: $\kappa_2(A)/n \le \kappa_1(A) \le n \kappa_2(A)$. $m = n$ ile @eq:cond-two-norm-bound aynı yolla $\kappa_\infty(A)/n \le \kappa_2(A) \le n \kappa_\infty(A)$ verir. Birlikte, $\kappa_1(A)$ ile $\kappa_\infty(A)$'dan biri ötekinin en çok $n^2$ katıdır.
:::

::: solution exr:cond-weighted-dual
1. $\lVert Wx \rVert_p = 0$ ise $Wx = 0$ olur, $W$ tersinir olduğundan $x = 0$ bulunur. Homojenlik ve üçgen eşitsizliği $p$-normunun özelliklerinden gelir, çünkü $W$ doğrusaldır.
2. @thm:cond-holder ile $|y^* x| = |(W^{-*} y)^* (Wx)| \le \lVert W^{-*} y \rVert_q \lVert Wx \rVert_p$ olur, bu yüzden $\lVert y \rVert_{W, D} \le \lVert W^{-*} y \rVert_q$. Teoremi $p$ ve $q$ yer değiştirmiş olarak uygulamak, $|(W^{-*} y)^* z| = \lVert W^{-*} y \rVert_q \lVert z \rVert_p$ olan bir $z \ne 0$ vektörü verir ve $x = W^{-1} z$ sınıra ulaşır.
3. Norm, satırları $(1, 1)$ ve $(1, -1)$ olan $W$ matrisi için $\lVert Wx \rVert_\infty$'dur. $W^{\mathsf T} = W$ ve $W^2 = 2I$ olduğundan $W^{-*} = W/2$ olur ve dual norm $(|y_1 + y_2| + |y_1 - y_2|)/2 = \max(|y_1|, |y_2|)$ olur. Bu açıktır, çünkü $\max(|x_1 + x_2|, |x_1 - x_2|) = |x_1| + |x_2|$: norm 1-normudur ve duali $\infty$-normudur.
:::

::: solution exr:cond-dual-one-inf
1. $|y^* x| \le \sum_i |y_i| \, |x_i| \le \max_i |y_i| \, \lVert x \rVert_1$, bu yüzden dual norm en çok $\lVert y \rVert_\infty$'dur. $|y_k|$ en büyükse $x = e_k$ için $|y^* x| = |y_k|$ ve $\lVert x \rVert_1 = 1$ olur.
2. $|y^* x| \le \lVert x \rVert_\infty \sum_i |y_i|$. $x_i = y_i/|y_i|$ ve $y_i = 0$ olan yerlerde $x_i = 0$ olan vektör için $y \ne 0$ ise $\lVert x \rVert_\infty = 1$ ve $y^* x = \sum_i \bar y_i y_i/|y_i| = \lVert y \rVert_1$ olur.
3. @lem:cond-rank-one içinde iki uzayda da 1-normunu alın. 1. maddeye göre 1-normunun duali $\infty$-normudur, bu yüzden $\lVert ab^* \rVert_1 = \lVert a \rVert_1 \lVert b \rVert_\infty$.
:::

::: solution exr:cond-frobenius
1. Her operatör normunda $\lVert I \rVert = \max_{x \ne 0} \lVert x \rVert/\lVert x \rVert = 1$ olur, oysa $n \ge 2$ için $\lVert I \rVert_F = \sqrt n > 1$.
2. Cauchy-Schwarz eşitsizliğiyle $|(AB)_{ij}|^2 = |\sum_k a_{ik} b_{kj}|^2 \le \sum_k |a_{ik}|^2 \sum_k |b_{kj}|^2$. $i$ ve $j$ üzerinden toplayın: $\lVert AB \rVert_F^2 \le \lVert A \rVert_F^2 \lVert B \rVert_F^2$.
3. $b_j$ vektörleri $B$'nin sütunları olsun. O zaman $\lVert AB \rVert_F^2 = \sum_j \lVert A b_j \rVert_2^2 \le \lVert A \rVert_2^2 \sum_j \lVert b_j \rVert_2^2 = \lVert A \rVert_2^2 \lVert B \rVert_F^2$. @eq:cond-two-frobenius ile $\lVert A \rVert_2 \le \lVert A \rVert_F$ olduğundan bu, 2. maddeden daha keskindir.
:::

::: solution exr:cond-kappa-two
1. @thm:norm-sigma ile $\lVert A \rVert_2 = \sigma_1$. $A = U \Sigma V^*$ olduğundan $A^{-1} = V \Sigma^{-1} U^*$ matrisinin tekil değerleri $1/\sigma_i$'dir, bu yüzden $\lVert A^{-1} \rVert_2 = 1/\sigma_n$. $UAV$ matrisi $A$ ile aynı tekil değerlere sahiptir.
2. $A^* A = V \Sigma^2 V^*$, tekil değerleri $\sigma_i^2$ olan bir tekil değer ayrışımıdır, bu yüzden $\kappa_2(A^* A) = \sigma_1^2/\sigma_n^2$.
3. $\sigma_1^2$ ve $\sigma_2^2$ değerleri $t^2 - 30t + 4$ polinomunun kökleridir, yani $15 \pm \sqrt{221}$. Böylece $\sigma_1 \approx 5.4650$, $\sigma_2 \approx 0.36597$, $\kappa_2(A) \approx 14.933$ ve $\kappa_2(A^* A) = (15 + \sqrt{221})^2/4 \approx 222.996$. `TestExerciseNumbers` testi bunları kontrol eder.
:::

::: solution exr:cond-schatten-two
1. $\sum_i \sigma_i^2 = \operatorname{tr}(A^* A) = \lVert A \rVert_F^2$ olduğundan $p = 2$ bulunur. @thm:norm-sigma ile $\lVert A \rVert_{S_\infty} = \sigma_1 = \lVert A \rVert_2$. Ky Fan $\nu$-normu, $\lVert A \rVert_{S_1}$ gibi bütün tekil değerleri toplar.
2. $(\sigma_1 + \sigma_2)^2 = \sigma_1^2 + \sigma_2^2 + 2 \sigma_1 \sigma_2$ ve $|\det U| = |\det V| = 1$ olduğundan $\sigma_1 \sigma_2 = |\det \Sigma| = |\det A|$.
3. $\lVert A \rVert_F^2 = 30$ ve $|\det A| = 2$, bu yüzden $\lVert A \rVert_{S_1} = \sqrt{34} \approx 5.831$, $\lVert A \rVert_{S_2} = \sqrt{30} \approx 5.477$ ve $\lVert A \rVert_{S_\infty} \approx 5.465$. @fig:cond-schatten içindeki gibi sıralama geçerlidir.
:::

::: solution exr:cond-column-scaling
1. $(A D_t)^{-1} = D_t^{-1} A^{-1}$, bu yüzden $M = |A^{-1}| \, |A|$ olmak üzere $|(A D_t)^{-1}| \, |A D_t| = D_t^{-1} M D_t$ olur. $M$, @exr:cond-skeel-by-hand içindeki satırları $(3, 2)$ ve $(4, 3)$ olan matristir. $D_t^{-1} M D_t$ matrisinin satırları $(3, 2t)$ ve $(4/t, 3)$'tür, toplamları $3 + 2t$ ve $3 + 4/t$'dir.
2. Birinci toplam $t \to \infty$ için, ikincisi $t \to 0$ için sonsuza ıraksar. Birincisi büyür, ikincisi küçülür, bu yüzden ikisinin büyüğü en küçük değerini eşit oldukları yerde, yani $2t = 4/t$ iken, $t = \sqrt2$ noktasında alır ve değer $3 + 2\sqrt2$'dir.
3. $x = D_t z$ ile $A D_t z = b$ sisteminin çözümü $z = D_t^{-1} x$ olur, yani yeni birimlerle yazılmış $x$ vektörü. O zaman $\operatorname{cond}(A D_t, z)$ değeri $\lVert D_t^{-1} |A^{-1}| \, |A| \, |x| \rVert_\infty / \lVert D_t^{-1} x \rVert_\infty$ olur. Bu, yeni birimlerin ağırlıklarıyla ölçülen hata için bir sınırdır. `TestExerciseNumbers` testi 1. maddenin formülünü kontrol eder.
:::

::: solution exr:cond-residual
1. $A(\hat x - x) = -r$, bu yüzden $\lVert \hat x - x \rVert \le \lVert A^{-1} \rVert \, \lVert r \rVert$. $\lVert x \rVert \ge \lVert b \rVert / \lVert A \rVert$ ile bölün.
2. $A \hat x = (2, 2)$, bu yüzden $r = (0, \delta)$ ve $\lVert r \rVert_\infty / \lVert b \rVert_\infty = \delta/(2 + \delta)$. Çözüm $x = (1, 1)$'dir, bu yüzden bağıl hata $\lVert (1, -1) \rVert_\infty / 1 = 1$'dir. 1. maddenin sınırı $\kappa_\infty(A) \delta/(2 + \delta) = 2 + \delta$ olur, yani burada sınır neredeyse keskindir.
3. Küçük bir artık, $\hat x$'in yakın bir problemi çözdüğünü söyler: Bölüm 2'nin kesinleştirdiği gibi, bir geri hatayı ölçer. $\hat x$ içindeki hata yine de bunun $\kappa(A)$ katına çıkabilir.
:::

::: solution exr:cond-dual-operator
1. @eq:cond-dual-holder ile $|y^* A x| \le \lVert y \rVert_D \lVert Ax \rVert \le \lVert y \rVert_D \lVert A \rVert \, \lVert x \rVert$.
2. 1\. madde $\le$ verir. $\lVert Ax \rVert = \lVert A \rVert$ olan bir birim vektör $x$ seçin. $A \ne 0$ ise @prop:cond-dual-dual ile $Ax$ için bir dual vektör $y$ vardır ve $\lVert y \rVert_D = 1$, $y^* A x = \lVert Ax \rVert = \lVert A \rVert$ olur.
3. @def:cond-dual-norm ile $\lVert A^* y \rVert_D = \max_{\lVert x \rVert = 1} |(A^* y)^* x| = \max_{\lVert x \rVert = 1} |y^* A x|$. $\lVert y \rVert_D = 1$ üzerindeki en büyük değer, 2. maddeyle $\lVert A \rVert$'dır. İki uzayda da $\infty$-normu alınırsa dual normlar, @exr:cond-dual-one-inf ile 1-normlarıdır ve bu, $\lVert A^* \rVert_1 = \lVert A \rVert_\infty$ demektir.
:::

::: solution exr:cond-unitarily-bounds
1. $A = U \Sigma V^*$ yazın. O zaman $\lVert A \rVert = \lVert \Sigma \rVert$ olur ve köşegeni $s \in F^\nu$ olan $m \times n$ matris için $g(s) = \lVert \operatorname{diag}(s) \rVert$, $F^\nu$ üzerinde bir normdur. Elemanları $s_i/|s_i|$ olan üniter bir köşegen matris $\operatorname{diag}(s)$'i $\operatorname{diag}(|s|)$'e taşır, bu yüzden $g$ mutlaktır. Satırların bir permütasyonu ve sütunların aynı permütasyonu köşegeni permüte eder, bu yüzden $g$ simetriktir.
2. @prop:cond-absolute-monotone ile $g$ monotondur. $|\sigma_1 e_1| \le |\sigma|$ eleman eleman sağlandığından $\lVert A \rVert = g(\sigma) \ge g(\sigma_1 e_1) = \sigma_1 \lVert E_{11} \rVert = \sigma_1$.
3. $\Sigma = \sum_i \sigma_i E_{ii}$ ve 1. maddeyle $\lVert E_{ii} \rVert = \lVert E_{11} \rVert = 1$. Üçgen eşitsizliği $\lVert A \rVert \le \sum_i \sigma_i$ verir.
:::

::: solution exr:cond-p-monotone
1. $\lVert x \rVert_p = 1$ olsun. O zaman $|x_i| \le 1$, bu yüzden $|x_i|^r \le |x_i|^p$ ve $\sum_i |x_i|^r \le 1$, yani $\lVert x \rVert_r \le 1$. $r = \infty$ durumu $\max_i |x_i| \le 1$'dir. Homojenlik genel durumu verir.
2. $r < \infty$ olsun ve $s = r/p$ alın, eşlenik üs $s'$ için $1/s' = 1 - p/r$. @thm:cond-holder ile $\sum_i |x_i|^p \cdot 1 \le (\sum_i |x_i|^r)^{p/r} n^{1 - p/r}$. $1/p$ kuvvetini alın. $r = \infty$ için $\lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$ sınırı doğrudandır.
3. 1\. ve 2. maddeler $\lVert x \rVert_\infty \le \lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$ verir ve $n^{1/p} \to 1$. 1. maddeye göre $p$-normunun birim yuvarı $r$-normununkinin içinde kalır, bu yüzden @fig:cond-unit-balls içindeki yuvarlar $p$ ile birlikte kareye doğru büyür.
:::

::: solution exr:cond-componentwise-sharp
1. $|D_1| \le I$ ve $|D_2| \le I$, bu yüzden $|\Delta A| \le \varepsilon |D_1| \, |A| \, |D_2| \le \varepsilon |A|$.
2. $(A + \Delta A)(x + \Delta x) = b$ ifadesinden, @lem:man-near-invertible ile $\Delta x = -(A + \Delta A)^{-1} \Delta A \, x = -A^{-1} \Delta A \, x + O(\varepsilon^2)$ bulunur. $-A^{-1} \Delta A \, x$ vektörünün $i$ numaralı elemanı $\varepsilon \sum_j \xi_{ij} \operatorname{sign} \xi_{ij} \sum_k |a_{jk}| \operatorname{sign} x_k \, x_k = \varepsilon \sum_j |\xi_{ij}| \sum_k |a_{jk}| \, |x_k|$ olur.
3. $\lVert \Delta x \rVert_\infty \ge |\Delta x_i| = \varepsilon \lVert\, |A^{-1}| \, |A| \, |x| \,\rVert_\infty - O(\varepsilon^2)$. $\lVert x \rVert_\infty$ ile bölün. Böylece @eq:cond-componentwise-bound, $\Delta b$'den gelen 2 çarpanı farkıyla keskindir.
:::

::: solution exr:cond-dual-unique
1. Logaritma kesin içbükeydir, bu yüzden @thm:cond-holder ispatındaki eşitsizlik, $a^p = b^q$ olmadıkça kesindir.
2. $y$ bir dual vektör olsun, yani $y^* x = \lVert x \rVert_p$ ve $\lVert y \rVert_q = 1$. @eq:cond-holder içindeki ilk eşitsizlikte eşitlik, bütün $i$ için $\bar y_i x_i \ge 0$ olmasını gerektirir. İkincisinde eşitlik, 1. maddeyle bütün $i$ için $|y_i|^q = |x_i|^p/\lVert x \rVert_p^p$ olmasını gerektirir. $p/q = p - 1$ olduğundan bu, $y_i = x_i |x_i|^{p - 2}/\lVert x \rVert_p^{p - 1}$ verir ve $x_i = 0$ olan yerde $y_i = 0$ olur.
3. $\infty$-normunda $x = (1, 1)$ için $y_1 + y_2 = 1$ ve $|y_1| + |y_2| = 1$ koşulları $0 \le t \le 1$ olmak üzere $y = (t, 1 - t)$ verir. 1-normunda $x = (1, 0)$ için $|s| \le 1$ olmak üzere $y = (1, s)$ bulunur. İki nokta da kendi birim yuvarlarının köşeleridir ve bir köşeden geçen ve yuvarı kesmeyen her doğru bir dual vektör verir.
:::

::: solution exr:cond-trace-inequality
$A = U \Sigma_A V^*$ ve $B = X \Sigma_B Y^*$ yazın ve bütün matrisler kare olsun diye sıfırlarla tamamlayın. O zaman $W = U^* X$ ve $Z = Y^* V$ üniter matrisleriyle $\operatorname{tr}(A^* B) = \operatorname{tr}(\Sigma_A W \Sigma_B Z)$ olur, bu yüzden
$$ |\operatorname{tr}(A^* B)| \le \sum_{i, j} \sigma_i(A) \sigma_j(B) \, |w_{ij}| \, |z_{ji}| \le \sum_{i, j} \sigma_i(A) \sigma_j(B) \, \tfrac12 \big( |w_{ij}|^2 + |z_{ji}|^2 \big) . $$
Elemanları $|w_{ij}|^2$ ve $|z_{ji}|^2$ olan matrisler çift stokastiktir. Çift stokastik matrisler üzerindeki doğrusal bir fonksiyon, Birkhoff teoremine göre bir permütasyon matrisinde en büyüktür. Permütasyonlar arasında en büyük toplamı birim permütasyon verir, çünkü iki tekil değer dizisi de azalandır. Bu, @eq:cond-trace-inequality eşitsizliğini verir [@hornjohnson2013]. Üçgen eşitsizliği için iz eşitsizliği ve @thm:cond-holder, $\lVert A \rVert_{S_p} = \max \{ |\operatorname{tr}(A^* B)| : \lVert B \rVert_{S_q} \le 1 \}$ verir. $z$ tekil değerlerin bir dual vektörü olmak üzere $B = U \operatorname{diag}(z) V^*$ maksimuma ulaşır. Üçgen eşitsizliğini sağlayan fonksiyonların maksimumu da onu sağlar.
:::

::: solution exr:cond-turing
1. $\lVert A \rVert_2 \le \lVert A \rVert_F \le \sqrt n \lVert A \rVert_2$ ve aynısı $B$ için, $\kappa_2(A) \le \lVert A \rVert_F \lVert B \rVert_F \le n \kappa_2(A)$ verir, bu yüzden $\kappa_2(A)/n \le N \le \kappa_2(A)$. Ayrıca $\max |a_{ij}| \le \lVert A \rVert_2 \le \lVert A \rVert_F \le n \max |a_{ij}|$ olur ve bu, $\kappa_2(A)/n \le M \le n \kappa_2(A)$ verir.
2. $\lVert H_2 \rVert_F = \sqrt{58}/6 \approx 1.269$ ve $\lVert H_2^{-1} \rVert_F = \sqrt{232} \approx 15.23$, bu yüzden $N \approx 9.667$ olur, $\kappa_2(H_2)/2 \approx 9.64$'ün biraz üstündedir. $M = 2 \cdot 1 \cdot 12 = 24$. `TestExerciseNumbers` testi üç sayıyı kontrol eder.
3. Cauchy-Schwarz eşitsizliğiyle $n = \operatorname{tr}(AB) \le \lVert A \rVert_F \lVert B \rVert_F$, bu yüzden $N \ge 1$ ve $I$ için $N = 1$. $AB = I$ matrisinin her köşegen elemanı $1 = \sum_k a_{ik} b_{ki} \le n \max |a_{ij}| \max |b_{ij}|$ olduğundan $M \ge 1$. Turing bu sayıları yok etmenin hatalarını sınırlamak için kullandı ve makalesi “koşul sayısı” adının bilinen en eski kaynağıdır [@turing1948].
:::

::: solution exr:cond-hilbert-compute
`norms` paketinin `TestHilbertSolve` testi 1. maddeyi yapar. Bağıl artık her $n$ için $3 \cdot 10^{-16}$'nın altında kalır. Hata $n = 8$ için $4.2 \cdot 10^{-7}$, $n = 10$ için $3.2 \cdot 10^{-4}$, $n = 12$ için $0.36$ ve $n = 13$ için $4.2$'dir ve $u \kappa_\infty(H_n)$'nin altında kalır. 2. madde için `TestHilbertDouble` testi bağıl hataları $n = 4$ için $9.2 \cdot 10^{-14}$, $n = 10$ için $1.0 \cdot 10^{-4}$ ve $n = 12$ için $6.9 \cdot 10^{-2}$ olarak verir. 3. madde için kısmi pivotlamalı LU ayrışımı, Bölüm 3'ün açıkladığı gibi, pratikte geriye doğru kararlıdır, bu yüzden artık her $n$ için $u$ büyüklüğündedir. @thm:cond-perturbation ile hata bu durumda artığın $\kappa_\infty(H_n)$ katına kadar çıkabilir. $n = 12$'den itibaren $\hat x$'in hiçbir basamağı doğru değildir.
:::

::: solution exr:cond-lean-hilbert
```lean
import Mathlib

open Matrix

def H₂ : Matrix (Fin 2) (Fin 2) ℚ := !![1, 1/2; 1/2, 1/3]

def K₂ : Matrix (Fin 2) (Fin 2) ℚ := !![4, -6; -6, 12]

theorem K₂_mul_H₂ : K₂ * H₂ = 1 := by
  ext i j
  fin_cases i <;> fin_cases j <;> simp [K₂, H₂, Matrix.mul_apply, Fin.sum_univ_two] <;> norm_num

theorem inv_H₂ : H₂⁻¹ = K₂ := Matrix.inv_eq_left_inv K₂_mul_H₂

theorem kappa_inf_H₂ :
    max (|(1 : ℚ)| + |1/2|) (|(1/2 : ℚ)| + |1/3|) * max (|(4 : ℚ)| + |-6|) (|(-6 : ℚ)| + |12|) = 27 := by
  norm_num [abs_of_pos]
```
İlk ispat, $K_2 H_2$ çarpımının dört elemanını kontrol eder. Kare bir matris için sol ters, tersin kendisidir ve `Matrix.inv_eq_left_inv`, $K_2 H_2 = I$ eşitliğini $H_2^{-1} = K_2$ eşitliğine çevirir. Son önerme $\frac32 \cdot 18 = 27$'dir ve `norm_num` bunu hesaplar.
:::
