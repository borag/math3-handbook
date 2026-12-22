---
title: Çözümler
source: content/P3-probability-theory/09-conditional-expectations/solutions.md
source_hash: "3c52f2b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cexp-partition
1. Tek sonuçlarda $\frac13(1 + 9 + 25) = \frac{35}{3}$, çift sonuçlarda $\frac13(4 + 16 + 36) = \frac{56}{3}$.
2. $\omega$'nın $[j 2^{-k}, (j + 1) 2^{-k})$ üzerindeki ortalaması orta nokta $(j + \frac12) 2^{-k}$'dır.
3. $Z$ değerleri $0, 1, 2$ alır ve $\mathbb{E}[X \mid Z]$ bu değerlerde sırasıyla $0$, $\frac12$ ve $1$'dir. Yani $\mathbb{E}[X \mid Z] = Z/2$.
:::

::: answer chk:cexp-projection
1. $\mathbf{1}_A/\sqrt{\mathbb{P}(A)}$ ve $\mathbf{1}_{A^c}/\sqrt{\mathbb{P}(A^c)}$ vektörleri ortonormaldir ve $L^2(\mathcal{G})$ uzayını gerer. İzdüşüm, @prop:cexp-partition içindeki gibi $\frac{\mathbb{E}[X \mathbf{1}_A]}{\mathbb{P}(A)} \mathbf{1}_A + \frac{\mathbb{E}[X \mathbf{1}_{A^c}]}{\mathbb{P}(A^c)} \mathbf{1}_{A^c}$ olur.
2. $Z = 0$ alın: $\mathbb{E}[X^2] = \mathbb{E}[(X - Y)^2] + \mathbb{E}[Y^2] \ge \mathbb{E}[Y^2]$.
3. $N = \{Y_1 < 0\} \cup \bigcup_n \{Y_n > Y_{n+1}\}$ ve her küme $\mathcal{G}$ içindedir, çünkü $Y_n$ değişkenleri $\mathcal{G}$-ölçülebilirdir.
:::

::: answer chk:cexp-properties
1. Doğrusallık, @prop:cexp-independent ve @thm:cexp-properties içindeki 4. madde gereğince $\mathbb{E}[X + Z \mid Z] = \mathbb{E}[X] + Z$. @prop:indep-mean-product gereğince $XZ$ çarpımı integrallenebilirdir ve 4. madde $\mathbb{E}[XZ \mid Z] = Z \, \mathbb{E}[X]$ verir.
2. Jensen eşitsizliği $\mathbb{E}[X \mid \mathcal{G}]^2 \le \mathbb{E}[X^2 \mid \mathcal{G}]$ verir.
3. $\mathbb{E}[X]$ ve $X$ (@exr:cexp-extremes).
:::

::: answer chk:cexp-probability
1. $\{1, 2\}$ üzerinde $0$, $\{3, 4, 5, 6\}$ üzerinde $\frac34$.
2. @thm:cexp-properties içindeki 3. madde, $X = \mathbf{1}_A$ ile.
3. @prop:cexp-independent gereğince $\mathbb{P}(A)$.
:::

::: answer chk:cexp-conditional-independence
1. $\mathbb{P}(A \cap B \mid \mathcal{F}) = \mathbf{1}_{A \cap B} = \mathbf{1}_A \mathbf{1}_B$.
2. @prop:cexp-random-bias içindeki 1. madde gereğince $\mathbb{P}(S_3 = 3) = \frac14$ ve 3. madde gereğince $\mathbb{P}(X_4 = 1 \mid S_3 = 3) = \frac45$.
3. $\frac{n + 1}{n + 2} \to 1$.
:::

::: answer chk:cexp-regular
1. $\kappa(y, dx) = \frac1y \mathbf{1}_{(0, y)}(x) \, dx$ ve $\mathbb{E}[X] = \int_0^1 \frac{y}{2} \, dy = \frac14$.
2. $\mathbb{P}(X \in B, Y \in A) = \mathbb{P}_X(B) \mathbb{P}_Y(A) = \int_A \mathbb{P}_X(B) \, \mathbb{P}_Y(dy)$ olur ve bu @eq:cexp-regular eşitliğidir.
3. $e^{-Y}$.
:::

::: answer chk:cexp-gaussian
1. $a = 1$, yani $\mathbb{E}[X \mid Y] = Y$ ve $v = 4 - 1 = 3$.
2. $g_k \to 1$ ve $m_k \to Y_k$, $p_k \to 0$ ile: limitte kesin bir ölçüm cevabın kendisidir.
3. $p_k = p_k^- r/(p_k^- + r) \le r$.
:::

## Alıştırmalar

::: solution exr:cexp-die
1. $\mathbb{E}[X \mid \mathcal{G}]$, $\{1, 2\}$ üzerinde $1.5$, $\{3, 4, 5, 6\}$ üzerinde $4.5$'tir. $\mathbb{E}[X^2 \mid \mathcal{G}]$ ise $\frac{1 + 4}{2} = 2.5$ ve $\frac{9 + 16 + 25 + 36}{4} = 21.5$'tir.
2. $\frac13 \cdot 1.5 + \frac23 \cdot 4.5 = 0.5 + 3 = 3.5$.
3. $2.5 - 2.25 = 0.25$ ve $21.5 - 20.25 = 1.25$.
:::

::: solution exr:cexp-extremes
1. $\{\emptyset, \Omega\}$-ölçülebilir tek değişkenler sabitlerdir ve $G = \Omega$ için @eq:cexp-defining sabiti $\mathbb{E}[X]$ olmaya zorlar. $\{\emptyset, \Omega\}$ içindeki sıfır ölçülü tek küme $\emptyset$'tir, bu yüzden sürüm her yerde tektir.
2. $X$, $\mathcal{F}$-ölçülebilir ve integrallenebilirdir ve @eq:cexp-defining eşitliğini sağlar.
3. $\mathbb{E}[X]$ sabiti $\mathcal{G}$-ölçülebilirdir. $\mathbb{P}(G) = 0$ olan $G \in \mathcal{G}$ için @eq:cexp-defining eşitliğinin iki tarafı da $0$'dır, $\mathbb{P}(G) = 1$ için ikisi de $\mathbb{E}[X]$'tir. Yani $\mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X]$.
:::

::: solution exr:cexp-tower-partitions
$C$, $\mathcal{Q}$ bölüntüsünün bir hücresi olsun; $C$, $\mathcal{P}$'nin $C$ içinde yer alan $B_i$ hücrelerinin birleşimidir. $C$ üzerinde
$$ \mathbb{E}\big[\mathbb{E}[X \mid \sigma(\mathcal{P})] \bigm| \sigma(\mathcal{Q})\big] = \frac{1}{\mathbb{P}(C)} \sum_{B_i \subseteq C} \frac{\mathbb{E}[X \mathbf{1}_{B_i}]}{\mathbb{P}(B_i)} \, \mathbb{P}(B_i) = \frac{\mathbb{E}[X \mathbf{1}_C]}{\mathbb{P}(C)} , $$
olur ve bu, $C$ üzerinde $\mathbb{E}[X \mid \sigma(\mathcal{Q})]$ değeridir. Ortalamaların kütlelerle ağırlıklandırılmış ortalaması, ortalamanın kendisidir.
:::

::: solution exr:cexp-triangle
1. Yoğunluk üçgen üzerinde $2$'dir. $Y = y$ verildiğinde $X$, $(y, 1)$ üzerinde düzgündür; $X = x$ verildiğinde $Y$, $(0, x)$ üzerinde düzgündür. Yani $\mathbb{E}[X \mid Y] = \frac{1 + Y}{2}$ ve $\mathbb{E}[Y \mid X] = \frac{X}{2}$.
2. $\mathbb{E}[X] = \int_0^1 2x \cdot x \, dx = \frac23$ ve $\mathbb{E}[Y] = \int_0^1 2y(1 - y) \, dy = \frac13$. Sonra $\mathbb{E}\big[\frac{1 + Y}{2}\big] = \frac23$ ve $\mathbb{E}\big[\frac X2\big] = \frac13$.
3. $0 < y < 1$ için $\kappa(y, dx) = \frac{1}{1 - y} \mathbf{1}_{(y, 1)}(x) \, dx$, diğer $y$ değerleri için sabit bir dağılım.
:::

::: solution exr:cexp-total-variance
1. $Y = \mathbb{E}[X \mid \mathcal{G}] \in L^2$ olsun. $(X - Y)^2$ ifadesini açın ve @thm:cexp-properties içindeki 4. maddeyi kullanın: $\mathbb{E}[XY \mid \mathcal{G}] = Y^2$ ve $\mathbb{E}[Y^2 \mid \mathcal{G}] = Y^2$. Yani $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - 2Y^2 + Y^2$.
2. 1\. madde ve @thm:cexp-properties içindeki 3. madde gereğince $\mathbb{E}[\operatorname{Var}(X \mid \mathcal{G})] = \mathbb{E}[X^2] - \mathbb{E}[Y^2]$ ve $\operatorname{Var} Y = \mathbb{E}[Y^2] - \mathbb{E}[X]^2$. Toplayın.
3. $\operatorname{Var} X = \frac{35}{12} = 2.9167$. $\mathbb{E}[\operatorname{Var}(X \mid \mathcal{G})] = \frac13 \cdot 0.25 + \frac23 \cdot 1.25 = 0.9167$ ve $\operatorname{Var}(\mathbb{E}[X \mid \mathcal{G}]) = \frac13 (1.5 - 3.5)^2 + \frac23 (4.5 - 3.5)^2 = 2$.
:::

::: solution exr:cexp-exchangeable
1. @prop:cexp-random-bias içindeki 1. madde gereğince ikisi de $\frac{1! \, 1!}{3!} = \frac16$'dir.
2. 1\. madde gereğince bir dizinin olasılığı yalnızca birlerin sayısına bağlıdır ve bir permütasyon bu sayıyı değiştirmez.
3. $\operatorname{Cov}(X_1, X_2) = \frac13 - \frac14 = \frac{1}{12}$. 2. madde gereğince bütün çiftlerin kovaryansı budur, bu yüzden $\operatorname{Var}(S_n) = \frac n4 + \frac{n(n - 1)}{12} = \frac{n(n + 2)}{12}$. Bu, $\{0, \ldots, n\}$ üzerindeki düzgün dağılımın varyansıdır; @prop:cexp-random-bias içindeki 1. maddenin söylediği gibi olmak zorundadır. Varyans $n/4$ gibi değil, $n^2/12$ gibi büyür.
:::

::: solution exr:cexp-symmetric-sum
1. $S = X + X'$ olsun. $(X, X')$ ve $(X', X)$ çiftleri aynı dağılıma sahiptir, bu yüzden her Borel $B$ için $\mathbb{E}[X \mathbf{1}\{S \in B\}] = \mathbb{E}[X' \mathbf{1}\{S \in B\}]$ olur. Yani $\mathbb{E}[X \mid S]$ için bir sürüm, @eq:cexp-defining eşitliğini $X'$ için de sağlar.
2. 1\. madde ve doğrusallık gereğince $2 \, \mathbb{E}[X \mid S] = \mathbb{E}[X + X' \mid S] = S$.
3. Aynı argüman bütün çiftler için her $i$ için $\mathbb{E}[X_i \mid S_n] = \mathbb{E}[X_1 \mid S_n]$ verir ve toplam $S_n$'dir. Yani $\mathbb{E}[X_1 \mid S_n] = S_n/n$.
:::

::: solution exr:cexp-ci-examples
1. $\{X + Z = 1\}$ hücresinin olasılığı $\frac12$'dir. Bu hücrede $\mathbb{P}(X = 1 \mid X + Z) = \mathbb{P}(Z = 1 \mid X + Z) = \frac12$ olur, ama $\mathbb{P}(X = 1, Z = 1 \mid X + Z) = 0 \ne \frac14$.
2. $U$ verildiğinde @eq:cexp-bias-model, iki koşullu dağılımın çarpımı olan $U^{x_1 + x_2}(1 - U)^{2 - x_1 - x_2}$ ifadesini verir. @prop:cexp-random-bias içindeki 2. madde $X_1$ ve $X_2$'nin bağımsız olmadığını gösterir.
3. 1\. madde, koşullu bağımsız olmayan bağımsız değişkenler verir; 2. madde ise tersini verir.
:::

::: solution exr:cexp-poisson-mixture
1. $\kappa(y, \{k\}) = e^{-y} y^k/k!$. @thm:cexp-disintegration gereğince
$$ \mathbb{P}(N = k) = \int_0^\infty e^{-y} \frac{y^k}{k!} \, e^{-y} \, dy = \frac{1}{k!} \int_0^\infty y^k e^{-2y} \, dy = \frac{1}{2^{k + 1}} , $$
yani $\{0, 1, 2, \ldots\}$ üzerinde geometrik bir dağılım.
2. $\mathbb{E}[N \mid Y] = Y$, yani $\mathbb{E}[N] = 1$. @exr:cexp-total-variance gereğince $\operatorname{Var} N = \mathbb{E}[Y] + \operatorname{Var} Y = 2$.
3. $\mathbb{P}(Y \in A, N = k) = \int_A e^{-2y} y^k/k! \, dy$. $2^{-k - 1}$'e bölün: $N = k$ verildiğinde $Y$'nin yoğunluğu $2^{k + 1} y^k e^{-2y}/k!$ olur; bu, şekil parametresi $k + 1$ ve hızı $2$ olan gama dağılımıdır.
:::

::: solution exr:cexp-self-adjoint
1. $Z - PZ$, $L^2(\mathcal{G})$ uzayına ortogonaldir ve bu uzay $PX$'i içerir. Yani $\mathbb{E}[Z \, PX] = \mathbb{E}[PZ \, PX]$. $X$ ile $Z$'nin rollerini birbiriyle değiştirin.
2. Doğrusallık, @thm:cexp-properties içindeki 1. maddedir. $PX$, $\mathcal{G}$-ölçülebilirdir, bu yüzden $P(PX) = PX$. Sınır, @prop:cexp-best-predictor ve $Z = 0$ ile çıkar.
3. $RX$, $\mathcal{H}$-ölçülebilirdir, dolayısıyla $\mathcal{G}$-ölçülebilirdir ve $P R X = R X$. Kule kuralı $R P X = R X$ verir. $L^2$ içinde $L^2(\mathcal{H}) \subseteq L^2(\mathcal{G})$. Küçük alt uzaya izdüşüm, büyük alt uzaya izdüşümün ardından küçük alt uzaya izdüşümle aynıdır.
:::

::: solution exr:cexp-gaussian-vector
1. $A = \Sigma_{XY} \Sigma_{YY}^{-1}$ ve $W = X - \mu_X - A(Y - \mu_Y)$ olsun. $(W, Y)$ vektörü, @prop:lind-gaussian-linear gereğince Gauss'tur ve $W$ ile $Y$'nin kovaryansı $\Sigma_{XY} - A \Sigma_{YY} = 0$'dır. @prop:lind-uncorrelated-independent gereğince $W$, $Y$'den bağımsızdır. Kovaryans matrisi şudur:
$$ \Sigma_{XX} - A \Sigma_{YX} - \Sigma_{XY} A^{\mathsf T} + A \Sigma_{YY} A^{\mathsf T} = \Sigma_{XX} - \Sigma_{XY} \Sigma_{YY}^{-1} \Sigma_{YX} . $$
2. @prop:cexp-gaussian içindeki gibi koordinat koordinat, $\mathbb{E}[X \mid Y] = \mu_X + A(Y - \mu_Y)$. $N\big(\mu_X + A(y - \mu_Y), \Sigma_{XX} - \Sigma_{XY} \Sigma_{YY}^{-1} \Sigma_{YX}\big)$ dağılımı, Tonelli teoreminin aynı kullanımıyla bir düzenli koşullu dağılımdır.
:::

::: solution exr:cexp-kalman-steady
1. $f(p) = r - \frac{r^2}{p + q + r}$, yani $f'(p) = \frac{r^2}{(p + q + r)^2}$ ve bu, $q > 0$ olduğundan $p \ge 0$ için $(0, 1)$ aralığındadır.
2. $f$, $[0, \infty)$ kümesini $[0, r)$ içine gönderir ve $\lvert f(p) - f(p') \rvert \le \frac{r^2}{(q + r)^2} \lvert p - p' \rvert$ olur; bu bir büzülme dönüşümüdür. Yani $p_k$ sabit noktaya yakınsar. $f(p) = p$ demek $p(p + q + r) = (p + q) r$, yani $p^2 + qp - qr = 0$ demektir ve tek bir pozitif kökü vardır. $f$ artan olduğundan $p_1 \ge p_0$ ise $p_2 \ge p_1$ ve böyle devam eder; $p_1 \le p_0$ ise dizi artmayandır.
3. $p_\infty = \frac{-1 + \sqrt{17}}{2} = 1.5616$. Kazanç $\frac{p_\infty + q}{p_\infty + q + r} = \frac{p_\infty}{r} = 0.3904$ değerine yakınsar.
:::

::: solution exr:cexp-markov-ci
1. Pozitif olasılıklı her $\{X_0 = i_0, \ldots, X_n = i\}$ hücresinde @eq:markov-property, $\mathbb{P}(X_{n+1} = j \mid \mathcal{F}_n) = P(i, j)$ verir. $f(j)$ ile çarpın ve $j$ üzerinden toplayın; seri için koşullu baskın yakınsaklık kullanın.
2. Kule kuralı ve @thm:cexp-properties içindeki 4. madde gereğince
$$ \mathbb{P}(X_{n+1} = j, X_{n+2} = l \mid \mathcal{F}_n) = \mathbb{E}\big[\mathbf{1}\{X_{n+1} = j\} \, \mathbb{P}(X_{n+2} = l \mid \mathcal{F}_{n+1}) \bigm| \mathcal{F}_n\big] = P(X_n, j) P(j, l) . $$
3. 2\. maddenin sağ tarafı $\sigma(X_n)$-ölçülebilirdir, bu yüzden kule kuralı gereğince $X_n$ verildiğinde de koşullu olasılıktır. $\sigma(X_{n+1}, X_{n+2})$ içindeki her olay, $\{X_{n+1} = j, X_{n+2} = l\}$ olaylarının sayılabilir ayrık birleşimidir ve koşullu monoton yakınsaklık bunları toplar. $\sigma(\sigma(X_n), \mathcal{F}_{n-1}) = \mathcal{F}_n$ olduğundan @prop:cexp-ci-forms iddiayı verir.
:::

::: solution exr:cexp-borel-limits
1. $f_Y(y) = y + \frac12$ ve $[0, 1]$ üzerinde $\kappa(y, dx) = \frac{x + y}{y + 1/2} \, dx$. Bu, $y$'ye göre süreklidir.
2. @prop:cexp-borel-kolmogorov içindeki 2. madde gereğince limit $\kappa(\frac12, [0, \frac12]) = \int_0^{1/2} (x + \frac12) \, dx = \frac18 + \frac14 = \frac38$ olur.
3. Hemen hemen kesin olarak $X > 0$'dır ve o zaman ancak ve ancak $Y = \frac12$ ise $Z = 0$ olur. $\{\lvert Z \rvert < \varepsilon\}$ olayı $\{\lvert Y - \frac12 \rvert < \varepsilon X\}$ olayıdır; $X$'in büyük olduğu yerde geniş bir kamadır. $x + y$, $y$'ye göre doğrusal olduğundan $\varepsilon \le \frac12$ için
$$ \mathbb{P}\big(X \le \tfrac12, \lvert Z \rvert < \varepsilon\big) = \int_0^{1/2} 2\varepsilon x \big(x + \tfrac12\big) \, dx = 2\varepsilon \cdot \frac{5}{48} , $$
ve aynı yolla $\mathbb{P}(\lvert Z \rvert < \varepsilon) = 2\varepsilon \cdot \frac{7}{12}$. Yani limit $\frac38$ değil, $\frac{5}{28} = 0.1786$'dır. $Y$ ve $Z$ değişkenlerinin olasılığı sıfır olan olayı aynıdır ama ona farklı olaylar üzerinden yaklaşırlar; @rem:ce-borel-kolmogorov içindeki küre örneğinde olduğu gibi.
:::

::: solution exr:cexp-kolmogorov1933
1. Kolmogorov, sonuçlar uzayında bir $u$ fonksiyonu seçer ve $\mathbf{P}_u(B)$ değerini $u$'nun değerinin bir fonksiyonu olarak tanımlar. Değer kümeleri $A$ için $\mathbb{P}(B \cap \{u \in A\}) = \int_A \mathbf{P}_u(B) \, \mathbb{P}^{(u)}(du)$ eşitliğini sağlar; burada $\mathbb{P}^{(u)}$, $u$'nun dağılımıdır. Bizim gösterimimizde $u = Y(\omega)$ noktasındaki $\mathbf{P}_u(B)$, $\mathbb{P}(B \mid Y)$ için bir sürümdür ve formül, tek bir $B$ kümesi için @eq:cexp-regular eşitliğidir. Varlık, Nikodym teoreminden gelir [@nikodym1930].
2. Kolmogorov, aksiyomları $\mathbf{P}_u$ için, ilgili olaylara bağlı sıfır ölçülü bir kümenin dışında ispatlar. Bu, @ex:cexp-bad-versions örneğinden önceki ifadedir. Örnek, bütün dizilerin sıfır ölçülü kümelerinin birlikte bütün uzayı örtebileceğini, dolayısıyla hiçbir $u$ için $\mathbf{P}_u$'nun olasılık olmak zorunda olmadığını gösterir.
3. Kolmogorov, Borel paradoksunu açıklar. Bir büyük çember üzerinde olma koşulu olasılığı sıfır olan bir olaydır. Bu olay verildiğinde bir koşullu olasılığın kendi başına anlamı yoktur; yalnızca bir $u$ fonksiyonu için $\mathbf{P}_u$ ailesinin parçası olarak anlamı vardır. Bu, @prop:cexp-borel-kolmogorov içindeki 1. maddedir. 2. madde, küçülen olaylar üzerinden limiti ekler; çekirdek sürekli olduğunda bu limit tek bir değer seçer.
:::

::: solution exr:cexp-doob1953
1. Doob, bir Borel cismine göre koşullu beklenen değeri @eq:cexp-defining tanımlayıcı özelliğiyle tanımlar ve varlığı Radon-Nikodym teoremiyle ispatlar. Bu, N6, @def:radn-conditional tanımıdır.
2. Geniş anlamda koşullu beklenen değer, sabitlerin ve koşullayıcı değişkenlerin kapalı doğrusal germesi üzerine ortogonal izdüşümdür. Genelde, bütün $L^2(\mathcal{G})$ üzerine izdüşüm alan @thm:cexp-l2-projection teoreminden daha kötü bir tahmindir. Bir Gauss vektörü için @prop:cexp-gaussian içindeki 1. madde $\mathbb{E}[X \mid Y]$ ifadesinin $Y$'ye göre afin olduğunu gösterir; yani doğrusal germenin içindedir ve iki izdüşüm aynıdır.
3. Doob, varlığı, @thm:cexp-regular-exists içindeki gibi bir koşullu dağılım fonksiyonunun rasyonel değerleri üzerinden ispatlar. Monoton limitler diğer değerleri doldurur ve istisnai sıfır ölçülü küme sayılabilir bir birleşimdir. Doob sonucu ayrıca, doğrunun bir Borel kümesiyle ölçülebilir ve tersi ölçülebilir bir birebir örten eşlemesi olan bir uzaydaki değerlere de genişletir.
:::

::: solution exr:cexp-binned
1. Çalıştırma şunu verir:

| $Y$ kutusu | sayı | $Y$ ortalaması | $X$ ortalaması | $0.8 \times$ $Y$ ortalaması |
| --- | --- | --- | --- | --- |
| $[-2.5, -2)$ | $1708$ | $-2.2145$ | $-1.7659$ | $-1.7716$ |
| $[-2, -1.5)$ | $4341$ | $-1.7143$ | $-1.3891$ | $-1.3715$ |
| $[-1.5, -1)$ | $9086$ | $-1.2248$ | $-0.9813$ | $-0.9799$ |
| $[-1, -0.5)$ | $14998$ | $-0.7341$ | $-0.5920$ | $-0.5873$ |
| $[-0.5, 0)$ | $19276$ | $-0.2456$ | $-0.1968$ | $-0.1965$ |
| $[0, 0.5)$ | $19247$ | $0.2470$ | $0.1943$ | $0.1976$ |
| $[0.5, 1)$ | $14842$ | $0.7351$ | $0.5883$ | $0.5881$ |
| $[1, 1.5)$ | $9025$ | $1.2226$ | $0.9680$ | $0.9781$ |
| $[1.5, 2)$ | $4493$ | $1.7139$ | $1.3764$ | $1.3711$ |
| $[2, 2.5)$ | $1668$ | $2.2049$ | $1.7775$ | $1.7639$ |

Son iki sütundaki farklar, $0.6/\sqrt{\text{sayı}}$ olan standart hatanın yaklaşık iki katı içindedir.

2. @prop:cexp-gaussian gereğince $X = \rho Y + W$ olur; burada $W$, $Y$'den bağımsızdır ve $\operatorname{Var} W = 1 - \rho^2$. $Y \in J$ verildiğinde $W$'nin dağılımı değişmez ve $\operatorname{Var}(X \mid Y \in J) = \rho^2 \operatorname{Var}(Y \mid Y \in J) + 1 - \rho^2$ olur. $Y$'nin yoğunluğunun neredeyse düz olduğu $0.5$ genişliğindeki bir kutuda $\operatorname{Var}(Y \mid Y \in J)$, $0.5^2/12 = 0.0208$ değerine yakındır, bu yüzden örneklem varyansı $0.36 + 0.64 \cdot 0.0208 = 0.373$ civarındadır.
3. Şimdi $\operatorname{Var}(X \mid Y \in J)$ yaklaşık $0.75$'tir, bu yüzden $n_J$ çiftli bir kutunun standart hatası yaklaşık $\sqrt{0.75/n_J}$ olur ve $n_J \ge 30\,000$ gerekir. $[-1, 1]$ içindeki en az kütleli kutular $[-1, -0.9)$ ve $[0.9, 1)$'dir ve kütleleri $\Phi(1) - \Phi(0.9) = 0.0254$'tür. Yani yaklaşık $30\,000/0.0254 \approx 1.2 \times 10^6$ çift gerekir.
:::

::: solution exr:cexp-lean-independent
$X$'in σ-cebiri `mΩ` içindedir, çünkü $X$ ölçülebilirdir ve $X$, kendi σ-cebiri için güçlü ölçülebilirdir. Teorem, ölçünün `𝒢` üzerinde σ-sonlu olmasını ister; bu, bir olasılık için geçerlidir.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} {𝒢 : MeasurableSpace Ω} [mΩ : MeasurableSpace Ω] {μ : Measure Ω}
    [IsProbabilityMeasure μ] {X : Ω → ℝ} (hX : Measurable X) (h𝒢 : 𝒢 ≤ mΩ)
    (hind : Indep (MeasurableSpace.comap X inferInstance) 𝒢 μ) :
    μ[X | 𝒢] =ᵐ[μ] fun _ => μ[X] := by
  have : SigmaFinite (μ.trim h𝒢) := by infer_instance
  exact condExp_indep_eq hX.comap_le h𝒢 (comap_measurable X).stronglyMeasurable hind
```
:::
