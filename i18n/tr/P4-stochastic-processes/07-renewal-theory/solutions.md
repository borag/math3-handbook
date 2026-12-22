---
title: "Çözümler"
source: content/P4-stochastic-processes/07-renewal-theory/solutions.md
source_hash: "a7099724"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:renw-opening
1. Her boşluk 10 dakikadır, dolayısıyla denk geldiğiniz boşluğun uzunluğu 10'dur. Bekleme $[0, 10]$ üzerinde düzgün dağılımlıdır ve ortalaması 5 dakikadır.
2. 15 dakikalık boşluğa $\frac34$ olasılıkla denk gelirsiniz. Denk geldiğiniz ortalama boşluk $\frac34 \cdot 15 + \frac14 \cdot 5 = 12.5$ dakikadır. Ortalama boşluk 10 olduğu hâlde ortalama bekleme bunun yarısı, yani $6.25$ dakikadır.
3. Çarpım $87.12$'dir. $87.6$'ya kadarki bozulmalar hâlâ yanan ampulü dışarıda bırakır ve bu ampul tipik değildir. Kısım 7.2 kesin bağıntıyı verir: $2 \cdot (43.56 + 1) = 89.12$, şimdiki ampulün bozulduğu ortalama zamandır, yaklaşık $87.6 + 1.5$.
:::

::: answer chk:renw-process
1. $N_t = n$, $n$'nin $S_n \le t$ olan son indis olması demektir. $S_k$'ler arttığından bu, $S_n \le t < S_{n+1}$'dir. Olayı $X_1, \ldots, X_{n+1}$ belirler.
2. $N_t = U(t) = \lfloor t/c \rfloor$ ve $R_t = c (\lfloor t/c \rfloor + 1) - t$'dir. @eq:renw-count-residual eşitliğinin sağ tarafı $\frac tc - 1 + \lfloor \frac tc \rfloor + 1 - \frac tc = \lfloor \frac tc \rfloor$'dir.
3. $\mathbb{E}[R_t] = 2 (U(t) + 1) - t = \frac32 + \frac12 e^{-2t}$'dir. $t = 0$'da ampul yeni olduğundan $2$'dir, yani ortalama ömürdür.
:::

::: answer chk:renw-elementary
1. $Y = X_1 + X_2$ olsun. $Y > t$ ise $N_t$, $0$ ya da $1$'dir ve $X_1 > t$ ise çift sayıdır. $Y \le t$ ise iki yenileme geride kalmıştır ve parite yeniden başlar. Dolayısıyla $Z(t) = \mathbb{P}(X_1 > t) + \mathbb{E}[Z(t - Y) \mathbf{1}_{\{Y \le t\}}]$'dir.
2. İspat $\mathbb{E}[S_{N_t + 1}] - t$ için, yani ortalama kalan ömür için, bir üst sınıra ihtiyaç duyar. $\mathbb{E}[X^2] = \infty$ olan bir dağılım için bu ortalama $t$'ye göre sınırlı değildir.
3. $t \le 1$ için denklem $U(t) = t + \int_0^t U(s) \, ds$'dir. Dolayısıyla $U(0) = 0$ ile $U' = 1 + U$'dur ve $U(t) = e^t - 1$'dir.
:::

::: answer chk:renw-key
1. $\frac12 = \frac36$ ve $\frac13 = \frac26$ olduğundan adımlar $2$ ve $\frac16$'dır. $\sqrt 2$ irrasyonel olduğundan üçüncü dağılım aritmetik değildir.
2. Boşlukların ortalaması $7$'dir ve $2$ ile $3$'ün ikisi de olanaklı olduğundan dağılımın adımı $1$'dir. Dolayısıyla olasılık $\frac17$'ye yakınsar.
3. Birincisi, @lem:renw-dri-monotone gereğince, öyledir. İkincisi değildir, çünkü integrali sonsuzdur.
:::

::: answer chk:renw-age
1. $\frac12 \int_1^\infty (1 + s) e^{-s} \, ds = \frac12 \cdot 3 e^{-1} \approx 0.552$.
2. Yoğunluk $2 (1 + r)^{-3}$'tür, dolayısıyla $\mathbb{P}(R_t > r) \to (1 + r)^{-2}$'dir. Ortalaması $\int_0^\infty (1 + r)^{-2} \, dr = 1$'dir, yani ortalama boşluğun iki katıdır. Bu, $\mathbb{E}[X^2] / (2 \mu) = 1$ ile uyuşur.
3. Tam sayı değerli boşluklar ve bir $t$ doğal sayısı için yaş bir doğal sayıdır, dolayısıyla limit dağılımının yoğunluğu yoktur. Dağılımın adımı $1$ ise, @thm:renw-key teoreminin 2. maddesi gereğince, $\mathbb{P}(A_n = i) \to \mathbb{P}(X > i)/\mu$'dür. Gerçek sayı $t$ için limit yoktur, çünkü $A_t$'nin kesir kısmı $t$'ninkidir.
:::

::: answer chk:renw-reward
1. Zamanın $\frac{9}{10}$'unda çalışır. Bir çalışma süresi ile bir sonraki onarım süresinden oluşan çiftler bağımsız ve aynı dağılımlı olmalıdır, ama bir çiftteki iki süre bağımlı olabilir.
2. $Q_t = A_t$ ve $B = (1, \infty)$ alın. Tek bir döngüde $B$'de geçirilen ortalama süre $\mathbb{E}[(X - 1)^+] = \int_1^\infty \mathbb{P}(X > s) \, ds$'dir ve $\mu$'ye bölünce bu yine $0.552$'dir.
3. Hayır. Saatlik gelir, @thm:renw-reward gereğince, $\mathbb{E}[Y_1] / \mathbb{E}[X_1]$'e yakınsar. Oranların ortalaması kısa yolculuklara fazla ağırlık verir.
:::

::: answer chk:renw-queues
1. $L = \lambda W = 40 \cdot 6 = 240$ yatak.
2. $\mathbb{E}[B] = 1$ ve $\lambda = \frac12$ alın. Sabit hizmetler için $L = 0.5 + \frac{0.25}{2 \cdot 0.5} = 0.75$, üstel hizmetler için $\mathbb{E}[B^2] = 2$ ve $L = 0.5 + 0.5 = 1$'dir.
3. Sunucuda geçirilen süre $B$'dir ve sunucudaki sayı $0$ ya da $1$'dir. Dolayısıyla sunucunun meşgul olduğu zamanın oranı $\lambda \, \mathbb{E}[B] = \rho$'dur. Bu, $\pi(0) = 1 - \rho$ ile uyuşur.
:::

::: answer chk:renw-chain-clt
1. $1 - a = b$ ise $P$'nin iki satırı da $(b, a)$'dır, dolayısıyla bir sonraki durum şimdikine bağlı değildir. O zaman $\lambda = 0$'dır ve $\sigma^2 = \pi_0 \pi_1 = ab$, tek bir bağımsız çekilişin varyansıdır.
2. $\lambda = 0.98$'dir, dolayısıyla $\sigma^2 = \pi_0 \pi_1 \cdot \frac{1.98}{0.02} = 99 \, \pi_0 \pi_1$'dir. Yaklaşık $9900$ adım gerekir.
3. $\lambda = -1$'dir, dolayısıyla $\sigma^2 = 0$'dır. $\bar f(X_k)$ terimleri sırayla $-\frac12$ ve $\frac12$'dir, dolayısıyla bütün $n$'ler için $|T_n| \le \frac12$'dir.
:::

## Alıştırmalar

::: solution exr:renw-exponential
1. $S_n$'nin yoğunluğu $\lambda^n s^{n-1} e^{-\lambda s} / (n - 1)!$'dir. Bu yoğunlukların $n \ge 1$ üzerinden toplamı $\lambda e^{-\lambda s} e^{\lambda s} = \lambda$'dır. Dolayısıyla $U(t) = \int_0^t \lambda \, ds = \lambda t$'dir.
2. $1 - e^{-\lambda t} + \int_0^t \lambda (t - s) \lambda e^{-\lambda s} \, ds = 1 - e^{-\lambda t} + \lambda t - (1 - e^{-\lambda t}) = \lambda t$.
3. $\lambda t = \lambda t - 1 + \lambda \, \mathbb{E}[R_t]$'dir, dolayısıyla her $t$ için $\mathbb{E}[R_t] = 1/\lambda$'dır.
:::

::: solution exr:renw-cost
1. Bir döngünün ortalama uzunluğu $2$'dir ve bir döngü $15$'e mal olur. @thm:renw-reward gereğince maliyet bin saat başına $7.5$, yani yılda $7.5 \cdot 8.76 = 65.7$'dir.
2. Daha iyi ampul bin saat başına $20 / 3 \approx 6.67$'ye, yani yılda $58.4$'e mal olur. Ziyaretlerden tasarruf ettirdiği için daha ucuzdur.
:::

::: solution exr:renw-uniform
Burada $\mu = 1$'dir ve $[0, 2]$ üzerinde $\mathbb{P}(X > s) = 1 - \frac s2$'dir. $R_t$'nin yoğunluğu $[0, 2]$ üzerinde $1 - \frac r2$'ye yakınsar; bunun ortalaması $\int_0^2 r (1 - \frac r2) \, dr = 2 - \frac43 = \frac23$'tür. $L_t$'nin yoğunluğu $[0, 2]$ üzerinde $x \cdot \frac12$'ye yakınsar; bunun ortalaması $\mathbb{E}[X^2]/\mu = \frac43$'tür. Dolayısıyla, bütün ampullerin yarısı en çok 1 yaşadığı hâlde, $\mathbb{P}(L_t \le 1) \to \frac14$'tür. @eq:renw-mean-residual gereğince $U(t) - t \to \frac23 - 1 = -\frac13$'tür.
:::

::: solution exr:renw-stock
Ortalama $t / \mu = 43.8$, standart sapma $\sqrt{t/4} = \sqrt{21.9} = 4.68$'dir.

1. $\mathbb{P}(N_t \le 52) \approx \Phi\big( \frac{52.5 - 43.8}{4.68} \big) = \Phi(1.86) \approx 0.968$'dir. Kesin değer $0.969$'dur: @ex:renw-gamma gereğince bu, ortalaması $87.6$ olan bir Poisson değişkeninin en çok $105$ olma olasılığıdır.
2. $\frac{n + 0.5 - 43.8}{4.68} \ge 2.326$, dolayısıyla $n \ge 54.2$ gerekir ve normal dağılım $55$ ampul ister. Kesin olasılıklar $54$ için $0.988$, $55$ için $0.993$'tür.
:::

::: solution exr:renw-finite-zero
1. $X \ge 0$ ve $\mathbb{P}(X = 0) < 1$ olduğundan $e^{-X} \le 1$'dir ve bu eşitsizlik pozitif olasılıkla kesindir, dolayısıyla $q < 1$'dir. İspatın geri kalanı $X > 0$'ı kullanmadı.
2. $N_0 \ge n$, $S_n = 0$, yani $X_1 = \cdots = X_n = 0$ demektir ve bunun olasılığı $r^n$'dir. Dolayısıyla $U(0) = \sum_{n \ge 1} r^n = \frac{r}{1 - r}$'dir.
:::

::: solution exr:renw-replace-exponential
1. $\mathbb{P}(X > c) = e^{-c/2}$ ve $\mathbb{E}[\min(X, c)] = 2 (1 - e^{-c/2})$'dir. $v = e^{-c/2}$ ile zaman başına maliyet $\frac{5 - 4v}{2 (1 - v)} = 2 + \frac{1}{2 (1 - v)}$'dir. $c$ büyüdükçe, $c = \infty$ için $\frac52$'ye doğru, azalır.
2. $c \le 2$ için $\mathbb{P}(X \le c) = \frac c2$ ve $\mathbb{E}[\min(X, c)] = \int_0^c (1 - \frac s2) \, ds = c - \frac{c^2}{4}$'tür. Zaman başına maliyet $\frac{1 + 2c}{c - c^2/4}$'tür. Türevi $2 (c - \frac{c^2}{4}) = (1 + 2c)(1 - \frac c2)$ için, yani $c^2 + c - 2 = 0$ için sıfırdır, dolayısıyla $c = 1$'dir. Maliyet $\frac{3}{3/4} = 4$'tür. $c = 2$ için $5$'tir, dolayısıyla plan yüzde 20 tasarruf sağlar.
:::

::: solution exr:renw-pk-wait
1. Little yasası ve @eq:renw-pk gereğince $W = L / \lambda = \mathbb{E}[B] + \frac{\lambda \mathbb{E}[B^2]}{2(1 - \rho)}$'dir. İkinci biçim $\lambda = \rho / \mathbb{E}[B]$'den çıkar. $\mathbb{E}[B^2] / (2 \mathbb{E}[B])$ çarpanı, @eq:renw-mean-residual içindeki, süren hizmet için ortalama kalan ömürdür.
2. $B = m$ için $\lambda^2 \mathbb{E}[B^2] = \rho^2$'dir. Üstel hizmetler için $\mathbb{E}[B^2] = 2 m^2$'dir, dolayısıyla $W_q$ iki katına çıkar.
3. $\mathbb{E}[B] = 1$ alın. Üstel hizmetler $W_q = \frac{0.8}{0.2} = 4$ verir. Eşit uzunluklar $2$ verir. Yüzde 10 daha kısa hizmetlerin yükü $0.72$'dir ve $W_q = \frac{0.72}{0.28} \cdot 0.9 = 2.31$'dir. Eşit uzunluklar biraz daha iyidir.
:::

::: solution exr:renw-last-first
1. Sunucu bir sonraki hizmet süresini alır ve bu süre müşterinin seçiminden bağımsızdır. Dolayısıyla iki kural için de aynı varışları ve aynı hizmet süreleri dizisini kullanabiliriz. O zaman ayrılışlar aynı zamanlardadır ve $(Q_t)$ yolu ve bir döngünün $(X_1, \nu_1)$ çifti aynıdır. $V_1 = \int_0^{X_1} Q_t \, dt$ olduğundan @thm:renw-little aynı $W$'yi verir.
2. Varış sırasında müşteriler $3$, $4$ ve $6$'da ayrılır ve $3$, $3$ ve $4$ süreyle kalır. Yeni kuralla üçüncü müşteri $4$'te, ikincisi $6$'da ayrılır, dolayısıyla $3$, $5$ ve $2$ süreyle kalırlar. İki toplam da $10$'dur.
:::

::: solution exr:renw-on-off
1. Makine $t$'de, birinci döngüde, ancak ve ancak $Y_1 > t$ ise çalışır. $X_1 = x \le t$ verildiğinde makine $x$'te yeniden başlar, dolayısıyla $t$'de $p(t - x)$ olasılıkla çalışır. Dolayısıyla $p$, $z(t) = \mathbb{P}(Y_1 > t)$ ile @eq:renw-equation denklemini sağlar.
2. $z$, $z(0) \le 1$ olan azalan bir fonksiyondur ve integrali $\mathbb{E}[Y_1] \le \mu < \infty$'dur. @lem:renw-dri-monotone ve @thm:renw-key gereğince $p(t) \to \mathbb{E}[Y_1] / \mu$'dür.
3. O zaman $X = 2$'dir ve bu aritmetik bir dağılımdır. Makine $[0, 1)$'de çalışır, $[1, 2)$'de durur ve böyle devam eder. Dolayısıyla $p(t)$ sırayla $1$ ve $0$'dır ve limiti yoktur. Çalıştığı zamanın oranı yine $\frac12$'ye yakınsar (@thm:renw-reward).
:::

::: solution exr:renw-two-state-check
1. $1$'den bir gezinti $1$'dir ve sonra, $b$ olasılıkla, parametresi $a$ olan geometrik dağılımlı $H'$ sayıda sıfırdır. Dolayısıyla $Y = 1 - \pi_1 (1 + I' H') = \pi_0 - \pi_1 I' H'$ ve, örnekteki gibi ama $a$ ile $b$ yer değiştirmiş olarak, $s^2 = \pi_1^2 \, b (1 + \lambda) / a^2$'dir. Ortalama dönüş zamanı $1 / \pi_1$'dir, dolayısıyla $\sigma^2 = \pi_1^3 b (1 + \lambda) / a^2$'dir. $b \pi_1 = a \pi_0$ ve $a = \pi_1 (1 - \lambda)$ ile bu $\pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda}$'dır.
2. $\bar f$ fonksiyonunun değeri $0$'da $-\pi_1$, $1$'de $\pi_0$'dır. $b = \pi_0 (1 - \lambda)$ olduğundan $P \bar f(1) = (1 - b) \pi_0 - b \pi_1 = \pi_0 - b = \pi_0 \lambda$'dır. Aynı şekilde $P \bar f(0) = -\pi_1 \lambda$'dır. Dolayısıyla $P^k \bar f = \lambda^k \bar f$'dir ve kovaryans $\pi(\bar f \, P^k \bar f) = \lambda^k \pi(\bar f^2) = \lambda^k \pi_0 \pi_1$'dir. Toplamın varyansı $\pi_0 \pi_1 \big( n + 2 \sum_{k=1}^{n-1} (n - k) \lambda^k \big)$'dır ve $\sum_{k=1}^{n-1} (n - k) \lambda^k = \frac{n \lambda}{1 - \lambda} - \frac{\lambda (1 - \lambda^n)}{(1 - \lambda)^2}$'dir.
3. İkinci terim $2 \cdot 0.1602 \cdot \frac{0.3748}{0.6252^2} = 0.307$'dir. Varyans $31.70$'ten $31.39$'a, standart sapma $5.63$'ten $5.60$'a iner.
:::

::: solution exr:renw-clt-infinite
Zincir $0$'dan her duruma tek adımda gider ve $0$'a geri iner, dolayısıyla indirgenemezdir. $0$'a dönüş zamanının dağılımı, ortalaması sonlu olan $X$'in dağılımıdır, dolayısıyla zincir, $\pi(0) = 1/\mu$ ile, pozitif kalıcıdır. $x = 0$ ile blok toplamı $1 - X/\mu$'dür, dolayısıyla $s^2 = \operatorname{Var}(X) / \mu^2$ ve $\sigma^2 = \operatorname{Var}(X) / \mu^3$'tür. Ancak ve ancak $\mathbb{E}[X^2] = \infty$ ise sonsuzdur. $T_n$ toplamı, tek bir terim dışında, $N_n - n/\mu$'dür ve $\sigma^2$, @cor:renw-clt-counts sonucundaki varyanstır.
:::

::: solution exr:renw-stationary
1. $V(t) = \sum_{n \ge 0} \mathbb{P}(S'_0 + S_n \le t)$'dir. $n = 0$ terimi $G(t)$'dir. $n \ge 1$ teriminde $X_1 = x$'e göre koşullayın. Bu, $t - x$'teki $n - 1$ terimidir, dolayısıyla $n \ge 1$ üzerinden toplam $\mathbb{E}[V(t - X) \mathbf{1}_{\{X \le t\}}]$'dir. Ayrıca $V(t) \le 1 + U(t)$'dir, dolayısıyla $V$ yerel sınırlıdır.
2. @prop:renw-equation gereğince $t / \mu$'nün bir çözüm olması yeter. $G(t) = \frac1\mu \int_0^t \mathbb{P}(X > s) \, ds$ ve $\mathbb{E}[(t - X)^+] = \int_0^t \mathbb{P}(X \le s) \, ds$'dir. Dolayısıyla $G(t) + \frac1\mu \mathbb{E}[(t - X)^+] = \frac1\mu \int_0^t 1 \, ds = \frac t\mu$'dür.
3. Son $S'_n \le t$'ye göre ayırın. 2. madde gereğince, zamanların bir Borel kümesindeki $S'_n$'lerin ortalama sayısı, kümenin uzunluğunun $\mu$'ye oranıdır. Dolayısıyla
$$ \begin{aligned} \mathbb{P}(R'_t > r) &= \mathbb{P}(S'_0 > t + r) + \frac1\mu \int_0^t \mathbb{P}(X > t + r - s) \, ds \\ &= \frac1\mu \int_{t + r}^\infty \mathbb{P}(X > v) \, dv + \frac1\mu \int_r^{t + r} \mathbb{P}(X > v) \, dv . \end{aligned} $$
Toplam $\frac1\mu \int_r^\infty \mathbb{P}(X > v) \, dv = \mathbb{P}(S'_0 > r)$'dir.
:::

::: solution exr:renw-blackwell-infinite
1. $p_k > 0$ olsun ve $\liminf_i u_{n_i - k} < \alpha$ olduğunu varsayın. $u_{n_i - k} \to \beta < \alpha$ olan bir alt diziye geçin. Her $\varepsilon > 0$ için, $m$'si büyük olan bütün $u_m$'ler en çok $\alpha + \varepsilon$'dur ve $j$'si büyük olan $p_j u_{n - j}$ terimlerinin toplamı en çok $\varepsilon$'dur. Dolayısıyla $\alpha = \lim u_{n_i} \le p_k \beta + (1 - p_k)(\alpha + \varepsilon) + \varepsilon$'dur. Küçük $\varepsilon$ için bu, $\alpha$'dan küçüktür; çelişki. $\limsup u_{n_i - k} \le \alpha$ olduğundan limit $\alpha$'dır.
2. Kaydırılmış $n_i - k$ dizisi aynı özelliğe sahiptir, dolayısıyla 1. madde tekrarlanabilir. Dolayısıyla $p_k > 0$ olan $k$ sayılarının bir toplamı olan her $j$ için $u_{n_i - j} \to \alpha$'dır. Dağılımın adımı $1$ olduğundan bu $k$'lerin en büyük ortak böleni $1$'dir. Dolayısıyla bütün büyük $j$'ler böyle toplamlardır (@lem:markov-aperiodic-power).
3. $j = 0, \ldots, n$ için $n - j$'nin $n$'ye kadarki son yenileme zamanı olduğu olaylar bir parçalanış oluşturur ve olasılıkları $u_{n-j} \, \mathbb{P}(X > j)$'dir. Bunu $n = n_i - j_0$'da uygulayın. Her $M$ için $j \le M$ olan terimler $\sum_{j \le M} \mathbb{P}(X > j) \, u_{n_i - j_0 - j} \le 1$ ve, $i \to \infty$ iken, $\alpha \sum_{j \le M} \mathbb{P}(X > j) \le 1$ verir. $M \to \infty$ iken toplam $\mu = \infty$'a gider, dolayısıyla $\alpha = 0$'dır.
:::

::: solution exr:renw-uniform-split
1. @eq:renw-age-z içinde, $a \le u y$ ve $y \le x$ ise $g(a, y) = 1$, aksi hâlde $0$ alın. $s \le uX$ koşulu $X > s$'yi gerektirir, dolayısıyla $z(s) = \mathbb{P}(\frac su \le X \le x)$'tir. Bu, $s$'ye göre azalandır ve integrali sonlu olan $\mathbb{E}[u X \mathbf{1}_{\{X \le x\}}]$'dir. Dolayısıyla @lem:renw-dri-monotone ve @thm:renw-key limiti verir.
2. $(V, L)$'nin dağılımı limit dağılım olsun: $V$, $[0, 1]$ üzerinde düzgün dağılımlıdır ve dağılımı büyüklük yanlı dağılım olan $L$'den bağımsızdır. $(A_t / L_t, L_t)$ dağılımda yakınsadığından $(A_t, R_t)$'nin limiti $(VL, (1 - V) L)$'nin dağılımıdır. $L = y$ verildiğinde $VL > a$, $(1 - V) L > r$ olayının olasılığı $(y - a - r)^+ / y$'dir. Dolayısıyla toplam $\frac1\mu \mathbb{E}\big[X \cdot \frac{(X - a - r)^+}{X}\big] = \frac1\mu \int_{a + r}^\infty \mathbb{P}(X > s) \, ds$'dir. Limit dağılımın olayın sınırında kütlesi yoktur, dolayısıyla olasılıklar yakınsar.
:::

::: solution exr:renw-blackwell-coupling
1. $X_n - X'_n$ adımları bağımsız ve aynı dağılımlıdır, ortalamaları $0$'dır. Dağılımlarının bir yoğunluğu vardır, dolayısıyla onları hiçbir ayrık sayı grubu taşımaz ve en küçük kapalı grup $\mathbb{R}$'dir. İki olgu, $S_n^\circ = X'_1 + \cdots + X'_n$ olmak üzere, $D_n = S_n - S_n^\circ$'nin her gerçek sayıya sonsuz kez yaklaştığını söyler. Şimdi $S_n - S'_n = D_n - S'_0$'dır ve $S'_0$, $(D_n)$'den bağımsızdır. Dolayısıyla hemen hemen kesin olarak $K < \infty$'dur.
2. $K$, $S'_0$'ın ve ilk $n$ tane $(X_i, X'_i)$ çiftinin $\mathcal{G}_n$ $\sigma$-cebirleri için bir durma zamanıdır. $\mathcal{G}_K$ verildiğinde $X_{K+1}, X_{K+2}, \ldots$ ve $X'_{K+1}, X'_{K+2}, \ldots$ boşluklarının ikisi de bağımsız ve aynı dağılımlıdır, dağılımları $X$'in dağılımıdır. Dolayısıyla $K$'den sonra ikinci listeden birinciye geçmek dağılımı değiştirmez.
3. $M = N_t + 1$, $S$'nin $t$'den sonraki ilk yenilemesinin indisi olsun. $S_n \in J$ olan $n < K$'lerin sayısı, $\mathcal{G}_M$'deki bir olay olan $M < K$ geçerli olmadıkça, $0$'dır. $\mathcal{G}_M$ verildiğinde, $S$'nin $J$'deki bütün yenilemelerinin ortalama sayısı en çok $1 + U(h)$'dir. Dolayısıyla söz konusu ortalama en çok $(1 + U(h)) \, \mathbb{P}(K > N_t + 1)$'dir ve bu, $N_t \to \infty$ olduğundan $0$'a yakınsar. Aynı ispat $S''$ ve $n < K$ indisleri için de işler, çünkü orada $S''_n = S'_n$'dir.
4. $n \ge K$ için $S_n - S''_n = S_K - S'_K$'dir, dolayısıyla $|S_n - S''_n| < \varepsilon$'dur. Dolayısıyla, $0$'a yakınsayan hatalar dışında, $(t, t + h]$'deki $S_n$'lerin ortalama sayısı en çok $(t - \varepsilon, t + h + \varepsilon]$'deki $S''_n$'lerin ortalama sayısıdır; bu da 2. madde ve @exr:renw-stationary gereğince $(h + 2 \varepsilon)/\mu$'dür. Aynı şekilde, $(t + \varepsilon, t + h - \varepsilon]$ penceresinden, en az $(h - 2 \varepsilon)/\mu$'dür. Dolayısıyla $U(t + h) - U(t)$'nin bütün limit noktaları, her $\varepsilon > 0$ için, $[\frac{h - 2 \varepsilon}{\mu}, \frac{h + 2 \varepsilon}{\mu}]$'dedir.

Aritmetik olmayan genel bir dağılım için 1. madde daha çok özen ister, çünkü $X$ aritmetik değilken $X - X'$ aritmetik olabilir.
:::

::: solution exr:renw-smith
1. $|z|$'nin üst toplamları en çok $g$'ninkiler kadardır ve bunlar @lem:renw-dri-monotone gereğince sonludur. $\varepsilon > 0$ olsun ve $\int_{b - 1}^\infty g(s) \, ds \le \varepsilon$ olan bir $b$ seçin. $\delta \le 1$ için $b$'den sonra başlayan aralıklar @eq:renw-dri içindeki toplama en çok $2 \delta \sum_{k \delta \ge b} g(k \delta) \le 2 \int_{b - 1}^\infty g(s) \, ds \le 2 \varepsilon$ ekler. Öteki aralıklar $[0, b + 1]$'dedir. Orada $z$ sınırlıdır ve hemen hemen her noktada süreklidir, dolayısıyla Riemann integrallenebilirdir ve onların payı $\delta \to 0$ iken $0$'a yakınsar.
2. @eq:renw-age-z içindeki gibi, $Q_s$ birinci döngüdeki yol olmak üzere $z(s) = \mathbb{P}(X_1 > s, \, Q_s = y)$ ile $\mathbb{P}(Q_t = y) = \mathbb{E}\big[\sum_{n \le N_t} z(t - S_n)\big]$'dir. $z(s) \le g(s) = \mathbb{P}(X > s)$ ve $\int_0^\infty g(s) \, ds = \mu$'dür. $\mathbf{1}_{\{X_1 > s, \, Q_s = y\}}$ fonksiyonu, yol $s$'de sıçramadıkça ya da $X_1 = s$ olmadıkça, $s$'de süreklidir. Her yolun böyle sayılabilir sayıda $s$'si vardır. Dolayısıyla Fubini gereğince hemen hemen her $s$ için $s$'de bir sıçramanın olasılığı $0$'dır ve baskın yakınsaklık gereğince $z$ böyle $s$'lerde süreklidir. 1. madde ve @thm:renw-key, $\frac1\mu \int_0^\infty z(s) \, ds$ limitini verir; iddia budur.
3. Sistemdeki sayı, Kısım 7.7'nin döngüleriyle, kendini yenileyen bir süreçtir. Bir döngü, üstel bir boşta kalma süresi ile bağımsız bir meşgul sürenin toplamıdır, dolayısıyla dağılımının bir yoğunluğu vardır ve aritmetik değildir. Ortalaması $\mu = \frac{1}{\lambda (1 - \rho)}$'dur ve tek bir döngüde $0$ durumunda geçirilen ortalama süre $\frac1\lambda$'dır. Dolayısıyla limit $\frac{1/\lambda}{\mu} = 1 - \rho$'dur. $\pi(0) = 1 - \rho$'nun ve bu ortalamanın ispatları yalnızca $\mathbb{E}[B] < \infty$'u kullanır.
:::

::: solution exr:renw-compute
1. Program $U(1) = 0.1956$, $U(2) = 0.6646$ ve $U(10) = 4.6667$ verir.
2. Her zaman için 2 tohumundan simüle edilen ortalamalar $0.1951$, $0.6639$ ve $4.6651$'dir. $N_{10}$'un varyansı $\sigma^2 t / \mu^3 = \frac43 \cdot \frac{10}{8} \approx 1.7$'ye yakındır, dolayısıyla üçüncü ortalamanın standart hatası yaklaşık $0.0013$'tür. $0.0016$ farkı bu büyüklüktedir. İlk iki standart hata yaklaşık $0.0004$ ve $0.0006$'dır ve $0.0005$ ile $0.0007$ farkları da tipiktir.
3. $\mathbb{E}[X^2] = \mu^2 + \sigma^2 = 4 + \frac43 = \frac{16}{3}$'tür, dolayısıyla doğru $\frac t2 + \frac23 - 1 = \frac t2 - \frac13$'tür. $t = 10$'da bu $4.6667$'dir. $U(10)$'dan farkı simülasyonun hatasının çok altındadır.
:::

::: solution exr:renw-lean-slln
Bütün ailenin bağımsızlığı, teoremin istediği çiftlerin bağımsızlığını verir. İkinci önerme için $n > 0$ iken $S_n = (S_n / n) \cdot n$ yazarız. Birinci çarpan $\mu > 0$'a yakınsar, ikincisi sonsuza gider.

```lean
import Mathlib.Probability.StrongLaw
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} (X : ℕ → Ω → ℝ)
    (hint : Integrable (X 0) P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ Finset.range n, X i ω) / n) atTop
      (𝓝 (∫ ω, X 0 ω ∂P)) :=
  strong_law_ae_real X hint (fun _ _ hij => hindep.indepFun hij) hident

example (S : ℕ → ℝ) (μ : ℝ) (hμ : 0 < μ)
    (h : Tendsto (fun n : ℕ => S n / n) atTop (𝓝 μ)) : Tendsto S atTop atTop := by
  have h2 : Tendsto (fun n : ℕ => S n / n * n) atTop atTop :=
    h.pos_mul_atTop hμ tendsto_natCast_atTop_atTop
  refine h2.congr' ?_
  filter_upwards [eventually_gt_atTop 0] with n hn
  have : (n : ℝ) ≠ 0 := by positivity
  field_simp
```
:::
