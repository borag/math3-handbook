---
title: "Çözümler"
source: content/P4-stochastic-processes/10-brownian-construction/solutions.md
source_hash: "d3c4d4ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bmc-opening
1. $2^{-8} \approx 0.0039$'dur. En büyük adım olan $0.0179$ bunun yaklaşık $4.6$ katıdır; bu, $\sqrt{2 \ln 65536} \approx 4.7$ büyüklüğündedir.
2. Hayır. Bir doğru parçası üzerinde, adımın iki yarısı üzerindeki artımlar eşittir, bağımsız değildir. Izgara anlarında birleştirilmiş yolun ortak dağılımı doğrudur.
3. Birinci olay, $\{B_q = 0\}$ olaylarının sayılabilir bir kesişimidir. Çarpım σ-cebirinin bir olayını sayılabilir sayıda andaki değerler belirler (@thm:kext-countable-coordinates). İkincisi böyle bir olay olsaydı, sıfır fonksiyonunun başka tek bir anda değiştirilmiş hâli ona ait olurdu, oysa ait değildir.
:::

::: answer chk:bmc-modifications
1. En az bir $t \in T$ için $X_t \ne Y_t$ olan küme, sıfır ölçülü kümelerin sayılabilir bir birleşimidir, dolayısıyla sıfır ölçülü bir kümedir.
2. Sonlu boyutlu dağılımları aynıdır, çünkü $-Z$'nin dağılımı $Z$'ninkidir. $Y$, $X$'in bir modifikasyonu değildir, çünkü $t \ne 0$ için $\mathbb{P}(tZ = -tZ) = \mathbb{P}(Z = 0) = 0$'dır.
3. Hayır. $\frac13$ anında iki süreç $\frac12$ olasılıkla farklıdır.
:::

::: answer chk:bmc-chentsov
1. Burada $\alpha = 6$ ve $\beta = 1$'dir, dolayısıyla $\frac16$'nın altındaki mertebeler için.
2. $\gamma < \beta/\alpha$, Adım 1'deki toplamı sonlu yapar ve böyle bir $\gamma > 0$ yalnızca $\beta > 0$ için vardır.
3. $s$'nin yanında zincir $\frac{8}{64}$'ten $\frac{12}{64}$'e, $\frac{14}{64}$'e ve $\frac{15}{64}$'e, $4$, $5$ ve $6$ düzeylerinin her birinde bir adımla gider. $t$'nin yanında $4$ düzeyinde $\frac{16}{64}$'ten $\frac{20}{64}$'e gider, $5$ düzeyinde orada kalır ve $6$ düzeyinde $\frac{21}{64}$'e gider.
:::

::: answer chk:bmc-existence
1. $15 \lvert t - s \rvert^3$'tür. Dolayısıyla $\alpha = 6$ ve $\beta = 2$'dir ve mertebeler $\frac13$'ün altındakilerdir.
2. $2m$ momenti $\frac12 - \frac1{2m}$'nin altındaki mertebeleri verir. Bu, $m > 10$ için $0.45$'in üstündedir, dolayısıyla $22$ mertebeli moment yeter.
3. Teorem her seferinde tek bir sonlu $\alpha$ ile işler ve $(2m - 1)!!$ sabiti sınırsız büyür. Her $m$'nin kendi sıfır ölçülü kümesi vardır ve bunlar sayılabilir sayıdadır.
:::

::: answer chk:bmc-sharp
1. Her adım en çok $L \, 2^{-3n/4}$'tür. Dolayısıyla toplam en çok $2^n L^2 2^{-3n/2} = L^2 2^{-n/2}$'dir.
2. $[a, b]$ üzerinde sürekli türevlenebilir bir fonksiyon orada Lipschitz'tir, dolayısıyla mertebesi $1 > \frac12$'dir.
3. $2^n$ sınırın hepsinin geçerli olma olasılığı, bağımsızlık gereğince $q^{2^n}$ çarpımıdır.
:::

::: answer chk:bmc-wiener-series
1. $k$ teriminin supremumu $\sqrt2 \, \lvert \xi_k \rvert / (k \pi)$'dir. Güçlü yasa gereğince $\lvert \xi_k \rvert$'nin $2^n \le k < 2^{n+1}$ üzerinden ortalaması hemen hemen kesin olarak $\mathbb{E} \lvert \xi_1 \rvert > 0$'a yakınsar. Dolayısıyla bu supremumların blok toplamları $0$'a yakınsamaz ve supremumların serisi ıraksar.
2. $t = 1$'de bütün sinüsler sıfırdır, dolayısıyla varyans her $n$ için $1$'dir. $\xi_0 t$'den gelir.
3. $\frac14 + 2 \sum_{k \text{ tek sayı}} \frac{1}{k^2 \pi^2} = \frac12$, dolayısıyla $\sum_{k \text{ tek sayı}} \frac{1}{k^2} = \frac{\pi^2}{8}$'dir.
:::

::: answer chk:bmc-dimensions
1. Birincisi, bir $u$ birim vektörü için $\langle u, B_t \rangle$'dir, dolayısıyla dağılımı $N(0, t)$'dir. İkincisinin dağılımı $N(0, 5t)$'dir.
2. $w(t) = t$ için her maksimum $n \ge 1$'dir, dolayısıyla $\rho = \sum_n 2^{-n} = 1$'dir. $w = \frac12$ için $\frac12$'dir.
3. Evet. Süreklilik gereğince bu, rasyonel $q \in [0, 1]$'ler üzerinden $\{w(q) \ge 0\}$ olaylarının kesişimidir. Ayrıca $\rho$ için kapalıdır, çünkü $[0, 1]$ üzerinde düzgün limitler eşitsizliği korur.
:::

::: answer chk:bmc-fields
1. $2m$ momenti $m$ üssünü verir ve $m > 3$ gerekir. Dolayısıyla $m = 4$, yani sekizinci moment.
2. $\operatorname{Var} X_{(1/2, 1/2)} = \frac12 \cdot \frac12 = \frac14$'tür. Kovaryans $\min(\frac12, 1) \cdot \min(1, \frac12) = \frac14$'tür.
3. $s_i$ ve $t_i$ koordinatları en çok $r < 2^{-m}$ farklıdır. Aralarındaki uzaklık bu kadar olan iki sayı, $2^{-m}$'nin katlarına aşağı yuvarlandığında, ya aynı katı ya da iki komşu katı verir.
:::

## Alıştırmalar

::: solution exr:bmc-moments
1. $\sigma^2 = \lvert t - s \rvert$ olsun ve $m_k$'ler momentler olsun. $e^{-\sigma^2 u^2 / 2}$'de $u^4$'ün katsayısı $\frac{\sigma^4}{8}$'dir ve bu, $\frac{i^4 m_4}{4!}$'e eşittir. Dolayısıyla $m_4 = 3 \sigma^4$'tür. $u^6$'nın katsayısı $-\frac{\sigma^6}{48} = \frac{i^6 m_6}{6!}$'dir, dolayısıyla $m_6 = 15 \sigma^6$'dır.
2. $\mathbb{E} \lvert Z \rvert^3 = \frac{2}{\sqrt{2\pi}} \int_0^\infty z^3 e^{-z^2/2} \, dz = \frac{4}{\sqrt{2\pi}} = 2 \sqrt{2/\pi}$'dir ve artım, dağılımda $\lvert t - s \rvert^{1/2} Z$'dir.
3. $c_\alpha = \mathbb{E} \lvert Z \rvert^\alpha < \infty$ ile $\mathbb{E} \lvert B_t - B_s \rvert^\alpha = c_\alpha \lvert t - s \rvert^{\alpha/2}$'dir. Bu, $\beta = \frac\alpha2 - 1$ ile @eq:bmc-moment koşuludur ve $\beta$, $\alpha > 2$ için pozitiftir. Mertebeler $\beta/\alpha = \frac12 - \frac1\alpha$'nın altındakilerdir.
:::

::: solution exr:bmc-rational-shift
1. $\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(V \in t - \mathbb{Q}) = 0$'dır, çünkü $t - \mathbb{Q}$ sayılabilirdir ve $V$'nin bir yoğunluğu vardır.
2. $t \ge 0$ olsun. $t$ yakınında, $p_n - V$ rasyonel olan $p_n \to t$ anları ve $q_n - V$ irrasyonel olan $q_n \to t$ anları vardır. O zaman $B'_{p_n} = B_{p_n} + 1 \to B_t + 1$ ve $B'_{q_n} = B_{q_n} \to B_t$'dir. Dolayısıyla $B'$'nün $t$'de limiti yoktur.
:::

::: solution exr:bmc-planar-angle
1. $\operatorname{Cov}(W^1_s, W^1_t) = (\cos^2 \theta + \sin^2 \theta) \min(s, t) = \min(s, t)$'dir ve $W^2$ için de aynısı geçerlidir. Ayrıca $\operatorname{Cov}(W^1_s, W^2_t) = (\cos \theta \sin \theta - \sin \theta \cos \theta) \min(s, t) = 0$'dır. $W$'nin sonlu sayıda andaki değerleri bir Gauss vektörüne doğrusal bağlıdır, dolayısıyla bir Gauss vektörü oluşturur ve iki grup, @prop:bmc-rotation ispatındaki gibi bağımsızdır. Yollar hemen hemen her $\omega$ için süreklidir.
2. $\operatorname{Cov}(W^1_s, B^1_t) = \cos \theta \, \min(s, t)$'dir. Bütün bu değişkenler birlikte bir Gauss vektörü oluşturur, dolayısıyla bağımsızlık ancak ve ancak $\cos \theta = 0$ ise geçerlidir. O zaman $W^1$, $-B^2$ ya da $B^2$'dir.
3. @ex:bmc-direction gereğince $1 - e^{-1/2} \approx 0.393$'tür.
:::

::: solution exr:bmc-small-index
1. $2m$ momentinin üssü $2mH = 0.2 m$'dir. Bu, $m \ge 6$ için $1$'in üstündedir, dolayısıyla ilki on ikinci momenttir. O zaman $\beta = 0.2$ ve $\alpha = 12$'dir ve mertebeler $\frac1{60}$'ın altındakilerdir.
2. $H - \frac1{2m} > 0.05$, yani $m > 10$ gerekir. Dolayısıyla ilki $22$ mertebeli momenttir.
3. Şimdi $0.2 m > 2$ gerekir, dolayısıyla $m = 11$ ve $22$ mertebeli moment. O zaman $\beta = 0.2$'dir ve mertebeler $\frac{0.2}{22} = \frac1{110}$'un altındakilerdir. Daha yüksek momentler $0.1$'in altındaki bütün mertebeleri verir.
:::

::: solution exr:bmc-left-limits
1. $t > 0$ ve $0 < h < t$ için $\mathbb{P}(N_t \ne N_{t-}) \le \mathbb{P}(N_t - N_{t-h} \ge 1) = 1 - e^{-h}$'dir ve $h \downarrow 0$, $0$ verir. $t = 0$'da ikisi eşittir. Her yolda ilk sıçrama zamanı, $N_t \ne N_{t-}$ olan bir $t$'dir. Dolayısıyla bütün değerlerin uyuşması olayı boştur.
2. Olasılığı $1$ olan ve üzerinde $X_0 = Y_0$, bütün rasyonel $q > 0$ için $X_q = Y_q$ ve iki yolun da $(0, \infty)$ üzerinde soldan sürekli olduğu bir olay alın. $t > 0$ için $0 < q_n < t$ olan rasyonel $q_n \uparrow t$ alın ve limite geçin. $0$ anının solunda hiçbir an yoktur, dolayısıyla orada $\mathbb{P}(X_0 = Y_0) = 1$'i doğrudan kullanırız.
:::

::: solution exr:bmc-scaling
1. $W_t = T^{-1/2} B_{Tt}$ bir Brown hareketidir (@thm:brown-invariance). $s = T s'$ ve $t = T t'$ ile oran $T^{1/2 - \gamma} \lvert W_{t'} - W_{s'} \rvert / \lvert t' - s' \rvert^\gamma$'dır. Süreklilik gereğince supremumlar rasyonel $s', t'$ ikilileri üzerinden alınabilir, dolayısıyla dağılımları yalnızca sonlu boyutlu dağılımlara bağlıdır. Demek ki $L_T$'nin dağılımı $T^{1/2 - \gamma} L_1$'inkidir.
2. $B$, $[0, \infty)$ üzerinde $c$ sabitiyle $\gamma$ mertebesindense bütün $T$'ler için $L_T \le c$'dir. $L_1 \ge \lvert B_1 \rvert$ olduğundan
$$ \mathbb{P}(L_T \le c) = \mathbb{P}(L_1 \le c \, T^{\gamma - 1/2}) \le \mathbb{P}(\lvert B_1 \rvert \le c \, T^{\gamma - 1/2}) \to 0 \quad (T \to \infty) . $$
Dolayısıyla olayın olasılığı her $c = 1, 2, \ldots$ için $0$'dır ve birleşimin olasılığı da öyledir.
:::

::: solution exr:bmc-linear-image
1. $B$'nin ayrık aralıklar üzerindeki artımları bağımsızdır ve $A$ bunların her birine etki eder. $A(B_t - B_s)$'nin kovaryans matrisi $(t - s) A A^{\mathsf T}$'dir. $A A^{\mathsf T}$ birim matrisse @prop:bmc-rotation ispatı uygulanır, çünkü o ispat yalnızca $Q Q^{\mathsf T} = I$'yı kullanır. Tersine, $k$ boyutlu bir Brown hareketinin $1$ anındaki kovaryans matrisi $I$'dır. Dolayısıyla koşul $A A^{\mathsf T} = I$'dır: $A$'nın satırları ortonormaldir.
2. $d = 2$, $X = B^1$ ve $Y = \rho B^1 + \sqrt{1 - \rho^2} \, B^2$ olsun. O zaman bir $u$ birim vektörü için $Y = \langle u, B \rangle$'dir, dolayısıyla $Y$ bir Brown hareketidir ve $\operatorname{Cov}(X_s, Y_t) = \rho \min(s, t)$'dir.
3. $\lvert x \rvert = \lvert y \rvert$ olsun. $Qx = y$ olan ortogonal bir $Q$ vardır. O zaman bütün $t$'ler için $\lvert x + B_t \rvert = \lvert Qx + Q B_t \rvert = \lvert y + Q B_t \rvert$'dir ve $QB$'nin dağılımı $B$'ninkidir.
:::

::: solution exr:bmc-path-functions
1. $\varepsilon < 1$ ile $\rho(v, w) < \varepsilon/2$ ise toplamın ilk terimi $\max_{[0, 1]} \lvert v - w \rvert < \varepsilon$ verir. O zaman $\lvert m(v) - m(w) \rvert < \varepsilon$'dur.
2. $w(0) = 0 < a$ olsun. Ara değer teoremi gereğince $T_a(w) \le t$, ancak ve ancak $\max_{[0, t]} w \ge a$ ise geçerlidir. Bu maksimum, $[0, t]$'deki rasyonel anlar üzerinden supremumdur, dolayısıyla $\mathcal{C}$-ölçülebilirdir. İkinci iddia için $w(t) = a \min(t, 1)$ ve $w_k = (1 - \frac1k) w$ olsun. O zaman $w_k \to w$ düzgündür ve $T_a(w) = 1$'dir, ama bütün $k$'ler için $T_a(w_k) = \infty$'dur.
3. $H_\gamma$, bütün $s, t \in [0, 1]$ için $\lvert w(t) - w(s) \rvert \le L \lvert t - s \rvert^\gamma$ olan $w$'lerin kümelerinin $L = 1, 2, \ldots$ üzerinden birleşimidir. Bunların her biri kapalıdır, çünkü bir limit her eşitsizliği korur. Dolayısıyla $H_\gamma \in \mathcal{C}$'dir. @cor:bmc-holder, @prop:bmc-half ve @prop:bmc-not-holder gereğince $\mathbb{W}(H_\gamma)$, $\gamma < \frac12$ için $1$, $\gamma \ge \frac12$ için $0$'dır.
:::

::: solution exr:bmc-sheet-boxes
1. $X_s$ ve $X_t$'nin kovaryansı $\int \mathbf{1}_{R_s} \mathbf{1}_{R_t}$'dir. Göstergelerin $\Delta$'daki gibi alınan aynı bileşimi, $S = (x, x'] \times (y, y']$ kutusunun göstergesidir. Kovaryanslar iki doğrusaldır, dolayısıyla iki kutu için $\operatorname{Cov}(\Delta, \Delta') = \int \mathbf{1}_S \mathbf{1}_{S'} = \lvert S \cap S' \rvert$'dir. $S = S'$ için bu, alandır. Ortak iç noktası olmayan kutular için $0$'dır. Sonlu sayıda $\Delta$ birlikte, ortalaması $0$ olan bir Gauss vektörü oluşturur, dolayısıyla ilişkisiz olanlar bağımsızdır (@prop:lind-uncorrelated-independent).
2. İki süreç de ortalaması $0$ olan ve yolları sürekli olan Gauss süreçleridir. Kovaryanslar $\min(u, v)^2$ ve $\min(u^2, v^2)$'dir ve bunlar eşittir. Dolayısıyla sonlu boyutlu dağılımlar uyuşur.
:::

::: solution exr:bmc-coefficients
1. İntegrali alınan fonksiyon $t$'ye göre süreklidir, dolayısıyla her $\xi_k$, her yolda Riemann toplamlarının limitidir. Bu toplamlar ve $B_1$, $B$'nin değerlerine doğrusal bağlıdır. Dolayısıyla her $n$ için $(\xi_0, \ldots, \xi_n)$ vektörü, merkezlenmiş Gauss vektörlerinin bir limitidir ve bir Gauss vektörüdür. Fubini gereğince, $\operatorname{Cov}(B_s - s B_1, B_t - t B_1) = \min(s, t) - st$ ve @lem:bmc-sine-covariance ispatındaki integralle,
$$ \mathbb{E}[\xi_j \xi_k] = 2 j k \pi^2 \int_0^1 \sin(j \pi s) \, \frac{\sin(k \pi s)}{k^2 \pi^2} \, ds = \begin{cases} 1 & j = k , \\ 0 & j \ne k , \end{cases} \qquad j, k \ge 1 . $$
$B_1$ değişkeninin varyansı $1$'dir ve $\operatorname{Cov}(B_1, B_t - t B_1) = t - t = 0$'dır, dolayısıyla $\mathbb{E}[\xi_0 \xi_k] = 0$'dır. İlişkisiz bir Gauss vektörünün koordinatları bağımsızdır.
2. @thm:bmc-wiener-series gereğince seri hemen hemen kesin olarak düzgün yakınsar; toplamına $W$ diyelim. O zaman $f(t) = (B_t - t B_1) - (W_t - t \xi_0)$ süreklidir ve $f(0) = f(1) = 0$'dır. Düzgün yakınsak seri terim terim integrallenebilir. Dolayısıyla $\int_0^1 (W_t - t \xi_0) \sin(k \pi t) \, dt = \frac{\sqrt2 \, \xi_k}{k \pi} \cdot \frac12 = \frac{\xi_k}{\sqrt2 \, k \pi}$'dir ve bu, $\int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$'dir de. @lem:bmc-sine-complete gereğince $f = 0$'dır ve $\xi_0 = B_1$ olduğundan $B = W$'dir.
:::

::: solution exr:bmc-holder-moments
1. $N = 1$ ile $K = \sup_n 2^{n\gamma} M_n$ olsun. Bir supremum en çok toplam kadardır, dolayısıyla @eq:bmc-max-step şunu verir:
$$ \mathbb{E}[K^\alpha] \le \sum_{n \ge 0} 2^{n \alpha \gamma} \, \mathbb{E}[M_n^\alpha] \le C \sum_{n \ge 0} 2^{-n(\beta - \alpha\gamma)} = \frac{C}{1 - 2^{-(\beta - \alpha\gamma)}} . $$
@eq:bmc-chain gereğince, $\lvert t - s \rvert < 1$ olan dyadik $s, t \in [0, 1]$ için $\lvert X_t - X_s \rvert \le \frac{2^{1 + \gamma} K}{1 - 2^{-\gamma}} \lvert t - s \rvert^\gamma$'dır. Süreklilik gereğince bu, hemen hemen kesin olarak, $\tilde X$ ve bütün $s, t \in [0, 1]$ için geçerlidir. Dolayısıyla hemen hemen kesin olarak $L \le \frac{2^{1 + \gamma}}{1 - 2^{-\gamma}} K$'dir ve $A = \big(\frac{2^{1+\gamma}}{1 - 2^{-\gamma}}\big)^\alpha \, \frac{1}{1 - 2^{-(\beta - \alpha\gamma)}}$ işe yarar. $L$ bir rastgele değişkendir, çünkü süreklilik gereğince rasyonel ikililer üzerinden bir supremumdur.
2. $2m \ge p$ ve $\gamma < \frac12 - \frac1{2m}$ olan bir $m$ seçin ve $\alpha = 2m$, $\beta = m - 1$ kullanın. $B$'nin hemen hemen her yolu süreklidir, dolayısıyla $B$, $\tilde B$'den ayırt edilemez ve hemen hemen kesin olarak $L$'si aynıdır. Dolayısıyla $\mathbb{E}[L^{2m}] < \infty$ ve $\mathbb{E}[L^p] < \infty$'dur. Son olarak $[0, 1]$ üzerinde $\lvert B_t \rvert = \lvert B_t - B_0 \rvert \le L t^\gamma \le L$'dir.
:::

::: solution exr:bmc-fbm-rough
1. Artımın dağılımı, $Z \sim N(0, 1)$ ile, $h^H Z$'ninkidir. Dolayısıyla olasılık $\mathbb{P}(\lvert Z \rvert \le L h^{\gamma - H}) \le \frac{2}{\sqrt{2\pi}} L h^{\gamma - H} \to 0$'dır.
2. Rasyonel $a \ge 0$ ve $\gamma' > H$ ile $L, j \ge 1$ doğal sayıları için $E$, bütün $h \in (0, \frac1j]$ için $\lvert X_{a+h} - X_a \rvert \le L h^{\gamma'}$ olması olayı olsun. Madde 1 gereğince $\mathbb{P}(E) = 0$'dır ve böyle olaylar sayılabilir sayıdadır. Bir yolun, $a' < b'$ olan bir $[a', b']$ aralığı üzerinde $\gamma > H$ mertebesinden olduğunu varsayın. Rasyonel bir $a \in [a', b')$ ve rasyonel bir $\gamma' \in (H, \gamma)$ seçin. $h \le 1$ için $h^\gamma \le h^{\gamma'}$'dür, dolayısıyla yol $E$ olaylarından birindedir. $H = \frac12$ için bu, @prop:bmc-not-holder önermesini karesel değişim ve bağımsız artımlar olmadan yeniden ispatlar.
3. $\mathbb{E}[Q_n] = 2^n \cdot 2^{-2nH} = 2^{n(1 - 2H)}$'dir. Bu, $H < \frac12$ için $\infty$'a ıraksar, $H = \frac12$ için $1$'dir ve $H > \frac12$ için $0$'a yakınsar. Dolayısıyla $H > \frac12$ için kareler toplamı yolların pürüzlü olduğunu gösteremez.
:::

::: solution exr:bmc-series-speed
1. $\gamma < \delta < \frac12$ olsun. Adım 2'de $2^{-n\delta}$ düzeyini kullanın. $\sigma \le 2^{-n/2}/2$ olduğundan bu düzey en az $2 \cdot 2^{n(1/2 - \delta)}$ standart sapmadır, dolayısıyla @eq:bmc-block-tail içindeki olasılık bu düzeyle en çok $2^n (4^n + 1) \exp(-2 \cdot 2^{n(1 - 2\delta)})$'dır. $n$ üzerinden toplam sonludur. Markov eşitsizliği gereğince $\mathbb{P}(4^{-n} R_n \ge 2^{-n\delta}) \le \sqrt2 \cdot 2^{-n(1 - \delta)}$'dır ve bunun toplamı da sonludur. Dolayısıyla hemen hemen kesin olarak, bütün büyük $n$'ler ve $n$ bloğunun bütün $m$'leri için $\lVert P_{n,m} \rVert \le 2 \cdot 2^{-n\delta}$'dır. $2^n \le m < 2^{n+1}$ olsun. O zaman yalnızca $\delta$'ya bağlı bir $c$ sabitiyle
$$ \lVert B - S_m \rVert \le \lVert P_{n, 2^{n+1} - 1} \rVert + \lVert P_{n,m} \rVert + \sum_{j > n} \lVert P_{j, 2^{j+1} - 1} \rVert \le c \, 2^{-n\delta} \le c \, 2^\delta m^{-\delta} , $$
Bu, büyük $m$ için en çok $m^{-\gamma}$'dır.
2. $B_{1/2} - S_m(\frac12)$ değişkeni normaldir, ortalaması $0$'dır ve varyansı için
$$ v_m = 2 \sum_{k > m, \, k \text{ tek sayı}} \frac{1}{k^2 \pi^2} \ge \frac{1}{\pi^2} \int_{m+2}^\infty \frac{dx}{x^2} = \frac{1}{\pi^2 (m + 2)} , $$
çünkü $k > m$ olan ilk tek sayı en çok $m + 2$'dir ve $\frac{2}{k^2} \ge \int_k^{k+2} x^{-2} \, dx$'tir. Dolayısıyla $\gamma > \frac12$ olduğundan, $A_m = \{\lVert B - S_m \rVert \le m^{-\gamma}\}$ olayı için $\mathbb{P}(A_m) \le \mathbb{P}(\lvert Z \rvert \le m^{-\gamma} v_m^{-1/2}) \to 0$'dır. $A_m$'nin bütün büyük $m$'ler için geçerli olma olasılığı en çok $\liminf_m \mathbb{P}(A_m) = 0$'dır.
:::

::: solution exr:bmc-log-field
1. $\varphi'(r) = -1 / \big(r (1 + \ln(\sqrt d / r))\big)$'dir. $r (1 + \ln(\sqrt d / r))$ fonksiyonunun türevi $\ln(\sqrt d / r) \ge 0$'dır, dolayısıyla $\lvert \varphi' \rvert$ azalır. Olay üzerinde $\lvert t - U \rvert \ge R - h \ge R/2$'dir ve iki yarıçap en çok $h$ farklıdır. Ortalama değer teoremi gereğince $\lvert X_t - X_s \rvert \le h \lvert \varphi'(R/2) \rvert = 2h / \big(R (1 + \ln(2 \sqrt d / R))\big)$'dir ve bu, en çok iddia edilen sınır kadardır.
2. İki yarıçap da $3h$'nin altındadır ve en çok $\sqrt d$'dir, dolayısıyla en çok $r$'dir. $\varphi$ azaldığından iki değer de en az $\varphi(r)$ ve en çok $\varphi(r')$'dür. $y = \ln(\sqrt d / r) \ge 0$ ile
$$ \varphi(r') - \varphi(r) = \ln \frac{1 + y + \ln(r/r')}{1 + y} \le \ln\big(1 + \ln(r/r')\big) \le \ln(r/r') . $$
3. $\omega_d$, birim kürenin alanı olsun. $U$'nun yoğunluğu en çok $1$'dir. $v = \ln(\sqrt d / R)$ ile madde 1 şunu verir:
$$ \begin{aligned} \mathbb{E}\big[\lvert X_t - X_s \rvert^d ; \lvert s - U \rvert \ge 2h\big] &\le (2h)^d \int_0^{\sqrt d} \frac{\omega_d R^{d-1} \, dR}{R^d (1 + \ln(\sqrt d / R))^d} \\ &= (2h)^d \omega_d \int_0^\infty \frac{dv}{(1 + v)^d} = \frac{\omega_d (2h)^d}{d - 1} . \end{aligned} $$
$d \ge 2$ olduğundan bu sonludur. Madde 2 gereğince öteki kısım en çok, $\omega_d \int_0^r \ln(r/R)^d R^{d-1} \, dR = \omega_d r^d \int_0^1 \ln(1/u)^d u^{d-1} \, du$'nun iki yarıçap üzerinden toplamıdır ve $r \le 3h$'dir. Dolayısıyla sınır $\alpha = d$ ve $\beta = 0$ ile geçerlidir. $Y$, $X$'in bir modifikasyonu olsun. Hemen hemen kesin olarak, koordinatları rasyonel olan bütün $q$'lar için $Y_q = X_q$'dur ve $U$ bunlardan biri değildir. Bu noktalar boyunca $q \to U$ iken $Y_q = \varphi(\lvert q - U \rvert) \to \infty$'dur. Dolayısıyla $Y$ kompakt küp üzerinde sınırsızdır ve yolu sürekli değildir.
:::

::: solution exr:bmc-chentsov1956
1. $\gamma \in (0, \beta/\alpha)$'yı sabitleyin ve $L^n$, $X^n$'nin $[0, 1]$ üzerinde $\gamma$ mertebesinden en küçük Hölder sabiti olsun. $X^n$'nin yolları süreklidir, dolayısıyla @exr:bmc-holder-moments bütün $n$'ler için $\mathbb{E}[(L^n)^\alpha] \le AC$ verir. Markov eşitsizliği gereğince öyle bir $R$ vardır ki bütün $n$'ler için $\mathbb{P}(L^n > R) \le \varepsilon/2$ olur. $X^n_0$'ın dağılımları $\mathbb{R}$ üzerinde zayıf yakınsar, dolayısıyla sıkıdır ve $R$'yi, bütün $n$'ler için $\mathbb{P}(\lvert X^n_0 \rvert > R) \le \varepsilon/2$ olacak kadar büyük alabiliriz. $F$, $\lvert f(0) \rvert \le R$ ve bütün $s, t$ için $\lvert f(t) - f(s) \rvert \le R \lvert t - s \rvert^\gamma$ olan $f$'lerin kümesi olsun. $F$ kapalıdır, $2R$ ile sınırlıdır ve eşsüreklidir. Dolayısıyla Arzelà ve Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince kompakttır.
2. Madde 1 gereğince $X^n$'nin $P_n$ dağılımları sıkıdır. Dolayısıyla her alt dizinin, bir $\nu$ dağılımına zayıf yakınsayan bir alt dizisi vardır (@thm:wconv-prokhorov). Sonlu sayıda anda değer alma $C[0, 1]$ üzerinde süreklidir. Dolayısıyla @thm:wconv-mapping gereğince $\nu$'nün sonlu boyutlu dağılımları $X$'inkilerdir. Bunlar, @prop:bmc-borel-cylinder ispatı gereğince koordinatların ürettiği, $C[0, 1]$'in Borel kümeleri üzerinde bir dağılımı belirler. Demek ki böyle her alt dizi için $\nu$, $X$'in dağılımıdır. Sınırlı ve sürekli bir $f$ için $\int f \, dP_n$, $\int f \, d\nu$'ye yakınsamasaydı bir alt dizi limitten uzak kalırdı; bu bir çelişkidir.
3. *Sonlu boyutlu dağılımlar.* $S_k = \zeta_1 + \cdots + \zeta_k$ ve $0 \le t_1 < \cdots < t_l \le 1$ olsun. $X^n_t$'nin $n^{-1/2} S_{\lfloor nt \rfloor}$'den farkı en çok $n^{-1/2} \lvert \zeta_{\lfloor nt \rfloor + 1} \rvert$'dir ve bu, olasılıkta $0$'a yakınsar. $S$'nin ayrık bloklar üzerindeki artımları bağımsızdır. Merkezî limit teoremi (@thm:chf-clt) gereğince $\lfloor n t_{i-1} \rfloor$ ile $\lfloor n t_i \rfloor$ arasındakiler, $\sqrt n$'ye bölündüğünde, $N(0, t_i - t_{i-1})$'e yakınsar. Dolayısıyla sonlu boyutlu dağılımlar $B$'ninkilere yakınsar.
*Momentler.* $\kappa \ge (\mathbb{E} \zeta_1^2)^2 = 1$ olduğuna dikkat edin. Kuvvet açıldığında $\mathbb{E}[S_k^4] = k \kappa + 3 k (k - 1) \le 3 \kappa k^2$'dir. Dolayısıyla ızgara anları için $\mathbb{E} \lvert X^n_t - X^n_s \rvert^4 \le 3 \kappa (t - s)^2$'dir. Aynı hücredeki $s, t$ için $X^n_t - X^n_s = \sqrt n \, (t - s) \zeta_k$'dir ve dördüncü momenti $n^2 (t - s)^4 \kappa \le \kappa (t - s)^2$'dir. Genel $s < t$ için $[s, t]$'yi içindeki ilk ve son ızgara anında kesin ve $(x + y + z)^4 \le 27 (x^4 + y^4 + z^4)$'ü kullanın. Bu, $\mathbb{E} \lvert X^n_t - X^n_s \rvert^4 \le 81 \kappa (t - s)^2$ verir. Dolayısıyla madde 2, $\alpha = 4$ ve $\beta = 1$ ile uygulanır.
:::

::: solution exr:bmc-paley1933
1. $n$, $(m + 1)/n \le \delta$ olacak kadar büyük olsun ve $k = \lceil tn \rceil \le n$ olsun. $\frac kn, \ldots, \frac{k+m}{n}$ anları $[t, t + \frac{m+1}{n}]$'dedir. $i = 1, \ldots, m$ için, $B_t$ üzerinden üçgen eşitsizliği gereğince, $\lvert B_{(k+i)/n} - B_{(k+i-1)/n} \rvert \le 2L \big(\frac{m+1}{n}\big)^\gamma$'dır. İlk adım $\frac kn \in [0, 1]$'de başlar.
2. $E_n$, böyle bir $k \in \{0, \ldots, n\}$ indisinin var olması olayı olsun. Sabit tutulan bir $k$ için $m$ adım bağımsızdır ve her birinin dağılımı $n^{-1/2} Z$'ninkidir. Dolayısıyla tek bir $k$ için olasılık şudur:
$$ \mathbb{P}\big(\lvert Z \rvert \le 2L (m+1)^\gamma \, n^{1/2 - \gamma}\big)^m \le \big(c \, n^{1/2 - \gamma}\big)^m , \qquad c = \tfrac{4}{\sqrt{2\pi}} L (m+1)^\gamma . $$
Demek ki $m(\gamma - \frac12) > 1$ olduğundan $\mathbb{P}(E_n) \le (n + 1) \, c^m \, n^{-m(\gamma - 1/2)} \to 0$'dır.
3. $L$ ve $\delta$'yı sabitleyin. Madde 1'deki gibi bir yol bütün büyük $n$'ler için $E_n$'dedir. $E_n$'nin bütün büyük $n$'ler için geçerli olması olayının olasılığı en çok $\liminf_n \mathbb{P}(E_n) = 0$'dır, dolayısıyla bu yollar sıfır ölçülü bir kümededir. $L = 1, 2, \ldots$ üzerinden, $\delta = 1, \frac12, \frac13, \ldots$ üzerinden ve rasyonel $\gamma > \frac12$'ler üzerinden birleşimi alın. $\gamma$ mertebesiyle bir sınır, $\lvert s - t \rvert \le 1$ için, daha küçük her mertebeyle bir sınır verir, dolayısıyla bütün gerçek $\gamma > \frac12$'ler kapsanır. $t \in [j, j + 1]$ için sonucu $B_{j + u} - B_j$ Brown hareketine uygulayın. $B$'nin $t$'de bir türevi varsa, bir $L$ için, $t$ yakınında $\lvert B_s - B_t \rvert \le L \lvert s - t \rvert$'dir. Bu, $m = 3$ ile $\gamma = 1$ durumudur.
:::

::: solution exr:bmc-compute
1. @alg:bmc-levy algoritmasından $4$ tohumuyla elde edilen yol için program şunları bulur:

| $\gamma$ | $n = 4$ | $n = 8$ | $n = 12$ | $n = 16$ | $n = 20$ |
| --- | --- | --- | --- | --- | --- |
| $0.3$ | $1.719$ | $1.719$ | $1.719$ | $1.719$ | $1.719$ |
| $0.4$ | $1.988$ | $1.996$ | $1.996$ | $1.996$ | $1.996$ |
| $0.5$ | $2.623$ | $3.026$ | $4.006$ | $4.337$ | $5.362$ |
| $0.6$ | $3.461$ | $4.921$ | $8.587$ | $13.148$ | $21.448$ |
| $0.7$ | $4.567$ | $8.568$ | $19.702$ | $39.858$ | $85.791$ |

$5$ ve $6$ tohumları $n = 20$'de $1.554$, $2.050$, $4.984$, $19.936$, $79.743$ ve $1.600$, $2.263$, $5.039$, $18.949$, $75.796$ değerlerini verir.

2. $\gamma = 0.3$ ve $0.4$ için maksimuma $n \le 8$ olan kaba bir ızgarada ulaşılır ve sonraki ızgaralar onu değiştirmez. $\gamma \ge \frac12$ için büyür. $n = 20$'de $\sqrt{40 \ln 2} \approx 5.27$'dir ve $\gamma = 0.5$, $0.6$ ve $0.7$ için karşılaştırma değerleri $5.27$, $21.1$ ve $84.2$'dir. Simüle edilen değerlerin bunlardan sapması en çok $\%11$'dir. $\gamma = \frac12$ için büyüme $\sqrt n$ mertebesindedir ve böyle bir tabloda zor görülür.
:::

::: solution exr:bmc-lean
Mathlib'in teoremi kovaryansı yalnızca, minimumun $s$ olduğu $s \le t$ için ister. İkinci ifade kütüphanenin bir lemmasıdır. Orada `nndist s t`, $\lvert s - t \rvert$ uzaklığının `ℝ≥0`'ın bir elemanı olarak hâlidir; bu, `gaussianReal`'in bir varyans için gerektirdiği tiptir.

```lean
import Mathlib.Probability.BrownianMotion.Basic
open MeasureTheory ProbabilityTheory
open scoped NNReal

variable {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω}

example (X : ℝ≥0 → Ω → ℝ) (hX : IsGaussianProcess X P)
    (hmean : ∀ t, ∫ ω, X t ω ∂P = 0) (hcov : ∀ s t, cov[X s, X t; P] = min s t) :
    IsPreBrownianReal X P := by
  refine hX.isPreBrownianReal_of_covariance hmean fun s t hst => ?_
  rw [hcov, min_eq_left (by exact_mod_cast hst)]

example (X : ℝ≥0 → Ω → ℝ) (hX : IsPreBrownianReal X P) (s t : ℝ≥0) :
    HasLaw (X s - X t) (gaussianReal 0 (nndist s t)) P :=
  hX.hasLaw_sub s t
```
:::
