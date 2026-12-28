---
title: Çözümler
source: content/P7-mathematical-statistics/04-optimal-tests/solutions.md
source_hash: "5415e24a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:umpt-opening
1. Bu, $0.0551 - 0.0251 = 0.0300$ farkıdır.
2. Eşit koşullarda ikinci ortalama birincinin iki katıdır, dolayısıyla $p = \frac{\lambda}{\lambda + 2 \lambda} = \frac13$'tür.
3. Tek kuyruktan gelen $0.0251$ değerini. Soru, veriyi görmeden önce seçilmelidir. Yoksa bildirdiğiniz her zaman küçük kuyruk olur.
:::

::: answer chk:umpt-generalized
1. @eq:umpt-gnp-identity içindeki $k_2 \big( c_2 - \int \phi f_2 \, d\mu \big)$ terimi en az $0$ olmalıdır. $k_2 < 0$ için bu, $\int \phi f_2 \, d\mu \ge c_2$ ise geçerlidir. $f_1$ için eşitsizlik $\int \phi f_1 \, d\mu \le c_1$'dir.
2. $f > 0$ olan yerde $\phi = 1$, $f < 0$ olan yerde $\phi = 0$ olan test. Bu, teoremin $m = 0$ durumudur.
3. Burada $q/p_\Pi = e^{x - 1/2}$ artandır, dolayısıyla $x > z_\alpha$ için reddeden test, $k = e^{z_\alpha - 1/2}$ ile teoremdeki biçimdedir. $p_\Pi$ altındaki büyüklüğü $\alpha$'dır. $\theta \le 0$ için ret olasılığı $1 - \Phi(z_\alpha - \theta) \le \alpha$'dır. Demek ki $\Pi$ en elverişsizdir.
:::

::: answer chk:umpt-one-sided
1. $0, 1, 2$ blokları $(0, 0.2)$, $(0.2, 0.7)$ ve $(0.7, 1)$'dir. $a = 0$ için pencere $(0, 0.4)$'tür, dolayısıyla $\psi_a(0) = 1$, $\psi_a(1) = \frac{0.2}{0.5} = 0.4$ ve $\psi_a(2) = 0$'dır. $a = 0.3$ için pencere $(0.3, 0.7)$'dir, dolayısıyla $\psi_a(0) = 0$, $\psi_a(1) = 0.8$ ve $\psi_a(2) = 0$'dır.
2. $\bar X$'in dağılımı $\theta = 0.2$ için olan dağılımsa $-\bar X$'in dağılımı $\theta = -0.2$ için olandır. $(-c, c)$ aralığı simetriktir, bu yüzden iki olasılık eşittir.
3. Hayır. Test, eşit iki tablet için bile yalnızca $0.329$ olasılıkla reddeder. Demek ki tabletler farklı olsun ya da olmasın, olağan sonuç reddetmemektir.
:::

::: answer chk:umpt-unbiased
1. Düzeyi $\alpha$'dır ve gücü her yerde $\alpha$'dır. Bir UMP testin gücü, alternatifin her noktasında en az bu kadardır.
2. $\sigma_0 = 1$ için $E \, S \phi = \int s \, \phi(s) f_r(s) \, ds = r \int \phi(s) f_{r + 2}(s) \, ds$ ve $E \, S = r$'dir. Demek ki $E \, S \phi = \alpha E \, S$ koşulu, $\phi$'nin $\chi^2_{r + 2}$ altındaki ortalamasının $\alpha$ olduğunu ve kesim noktaları arasındaki aralığın olasılığının $1 - \alpha$ olduğunu söyler.
3. Dağılım $16$ etrafında simetriktir, bu yüzden simetrik bir test ikinci koşulu sağlar. Her yana $0.025$ düşer. Test $X \le 9$ ve $X \ge 23$ için, $10$ ve $22$ için ise $\frac{0.025 - 0.0100}{0.0150}$ olasılıkla reddeder. Bu, yuvarlanmış sayılarla $1.00$, kesin sayılarla $0.997$'dir.
:::

::: answer chk:umpt-nuisance
1. Test küçük $u$ için reddeder ve $P(X = 0 \mid t) = 2^{-t}$'dir. $u = 0$ noktasında çekilişsiz olarak yalnızca $2^{-t} \le 0.05$ ise, yani $t \ge 5$ için reddeder. $t \le 4$ için çekilişsiz hiçbir zaman reddetmez.
2. Adım 1'de her sınır noktası, hipotezin noktalarının da alternatifin noktalarının da bir limitidir; (d) probleminde ise $\theta_0$ noktasındaki eğim vardır ve $0$'dır. Adım 2'de sınırdaki $\zeta$'ların kümesi açıktır, dolayısıyla $T$ orada tamdır.
3. Hayır. $(0, \sigma)$ noktasındaki ret olasılığı $1 - \Phi(1.645/\sigma)$'dır ve bu $\sigma$'ya bağlıdır.
:::

::: answer chk:umpt-conditional
1. $n = 1$ için $s^2$ sayısı tanımlı değildir. Ayrıca $W = U/\sqrt T$, $\pm 1$'dir, dolayısıyla $T$ verildiğinde $U$'nun yalnızca iki değeri mümkündür.
2. $\gamma = \frac{0.05 - 0.0268}{0.0734} = 0.316$. Kesin olasılıklar $0.3165$ verir.
3. $p = \frac{\lambda_1}{\lambda_1 + \lambda_2} = \frac{2}{3}$.
:::

::: answer chk:umpt-invariance
1. $M(x) = \lvert x \rvert$ uzunluğu, çünkü uzunlukları aynı olan iki vektör birbirinden bir dönmeyle ayrılır. Bir $s$ dönüşümü, $r \ge 0$ için, sabit bir $e_1$ birim vektörüyle $s(r) = r e_1$'dir.
2. $n \ge 2$ olsun. Burada $Z_1 = \bar Y \mathbf{1}$ ve $Z_2 = 0$'dır, dolayısıyla $\lvert Z_1 \rvert^2 = n \bar Y^2$ ve $\lvert Z_3 \rvert^2 = (n - 1) s^2$'dir. Demek ki $F = \frac{n \bar Y^2}{s^2}$, $m_0 = 0$ için $t$ istatistiğinin karesidir.
3. $y \mapsto c y$ dönüşümleri $G$'dedir ve $\lvert Z_1 \rvert$'i $c \lvert Z_1 \rvert$'e dönüştürür. $Z_1 \ne 0$ için bu, büyük $c$ için her kesim noktasının üstünde, küçük $c$ için altındadır.
:::

::: answer chk:umpt-confidence
1. Bu, $P(\lvert \bar X - \gamma' \rvert \le 1.96/\sqrt n)$'dir. $m$ yakınında $0.95$'e, $m$'den uzakta $0$'a yakındır. İntegral $2 \cdot 1.96/\sqrt n$ uzunluğudur ve bu uzunluk burada rastgele değildir.
2. $\lvert m - m_0 \rvert > 1$ için gerçek değeri $1 - \alpha$ değil, $0$ olasılıkla kapsar.
3. $\theta_0 > 0$ için testler aynıdır. $\theta_0 = 0$ için test hiçbir zaman reddetmez.
:::

::: answer chk:umpt-hellinger
1. $P = Q$ için $1$, $0$ ve $0$'dır. Ayrık kümelerde yaşayan dağılımlar için $pq = 0$'dır, dolayısıyla değerler $0$, $\sqrt 2$ ve $1$'dir.
2. Şimdi $\rho = 1$, $d_{TV} = 0$ ve $D = 0$'dır. Madde 2'de birinci eşitsizlik $\frac12 \le 1$'dir ve eşitlik değildir, öteki ikisi $1 = 1$ eşitlikleridir. $\rho^2 \ge e^{-D}$ eşitsizliği de bir eşitliktir.
3. O zaman $P^n(B_n) - \alpha$ çarpanı en çok $0$'dır ve alt sınır hiçbir şey söylemez. Gerçekten de her zaman reddeden test $\beta_n(1) = 0$ verir.
:::

::: answer chk:umpt-computing
1. Simetri gereğince pencere $(0.025, 0.975)$'tir. Her bloğun $\frac{0.475}{0.5} = 0.95$ kadarlık payını kaplar. Demek ki $\phi(0) = \phi(1) = 0.05$'tir; bu, veriyi yok sayan testtir.
2. $u$ bloğunun payı $\frac{1 - \alpha}{p_u}$'dur. Demek ki $\phi(u) = 1 - \frac{1 - \alpha}{p_u}$'dur ve öteki bütün değerlerde $\phi = 1$'dir.
3. Alt kuyruk, çünkü $3$ ortalamanın altındadır. Bu, $P(X \le 3) = 0.0321$'dir ve bu sayının iki katı $0.0642$'dir.
:::

## Alıştırmalar

::: solution exr:umpt-four-points
$Q$ ve $P$ altındaki olasılıkların oranı dört noktada $6$, $2$, $1$ ve $0.2$'dir. En iyi test, oranın büyük olduğu yerde reddeder (@thm:hyt-neyman-pearson). $1$ noktasında reddeder ve bu, büyüklüğün $0.05$'ini kullanır. $2$ noktasının olasılığı $0.15$'tir, bu yüzden test orada $\frac{0.1 - 0.05}{0.15} = \frac13$ olasılıkla reddeder. Güç $0.3 + \frac13 \cdot 0.3 = 0.4$'tür.
:::

::: solution exr:umpt-double-time
Hızlar $\lambda_1$ ve $\lambda_2$ olsun. Ortalamalar $\lambda_1$ ve $2 \lambda_2$'dir ve $15$ toplamı verildiğinde $X$ sayımı $p = \frac{\lambda_1}{\lambda_1 + 2 \lambda_2}$ ile binom dağılımlıdır. $\lambda_1 \ge \lambda_2$ hipotezi $p \ge \frac13$ demektir. @lem:umpt-monotone gereğince $X \le 3$ olasılığı $p = \frac13$ için en büyüktür. Değeri şudur:
$$ \sum_{j = 0}^{3} \binom{15}{j} \Big( \frac13 \Big)^j \Big( \frac23 \Big)^{15 - j} = 0.209 . $$
Demek ki veri, birinci makinenin hızının daha küçük olduğunu göstermez. Birinci makinenin arızaları ikincisininkilerin dörtte biri kadardır, ama ikincisi iki kat uzun çalışmıştır.
:::

::: solution exr:umpt-uniform-errors
İki yoğunluk da $(h, 1)$ üzerinde $1$'dir, başka yerlerde en az biri $0$'dır. @prop:umpt-error-sum gereğince en küçük toplam $\int \min(p, q) \, dx = 1 - h$'dir. $n$ gözlem için yoğunluklar $(0, 1)^n$ ve $(h, 1 + h)^n$ küpleri üzerinde $1$'dir. Ortak parça $(h, 1)^n$ küpüdür, dolayısıyla en küçük toplam $(1 - h)^n$'dir. Bir en iyi test, bir değer $1$'den büyükse $P$'yi reddeder, bir değer $h$'den küçükse $P$'yi kabul eder. Ortak parçada istediği gibi karar verebilir.
:::

::: solution exr:umpt-normal-affinity
$\frac{x^2 + (x - h)^2}{4} = \frac12 \big( x - \frac h2 \big)^2 + \frac{h^2}{8}$'dir. Demek ki
$$ \sqrt{\varphi_0(x) \, \varphi_0(x - h)} = \frac{1}{\sqrt{2 \pi}} \, e^{- (x^2 + (x - h)^2)/4} = e^{-h^2/8} \, \varphi_0 \big( x - \tfrac h2 \big) , $$
ve son yoğunluğun integrali $1$'dir. $H^2 = 2 - 2 e^{-h^2/8}$ sayıları $h = 0.5$ için $0.0615$, $h = 1$ için $0.2350$ ve $h = 2$ için $0.7869$'dur.
:::

::: solution exr:umpt-ignore
$\phi = \alpha$ için her $\theta$'da $E_\theta \phi = \alpha$'dır. Demek ki @def:umpt-unbiased tanımının iki koşulu da eşitlikle sağlanır.

Tek bir atış için $\phi_0$ ve $\phi_1$, yazı ve tura için ret olasılıkları olsun. Güç fonksiyonu $\beta(p) = (1 - p) \phi_0 + p \, \phi_1$'dir, yani doğrusal bir fonksiyondur. $\alpha$ büyüklüğündeki yansız bir test için $\beta(\frac12) = \alpha$ ve her $p \in (0, 1)$ için $\beta(p) \ge \alpha$'dır. Minimumu bir iç noktada olan doğrusal bir fonksiyon sabittir. Demek ki $\phi_0 = \phi_1 = \alpha$'dır.
:::

::: solution exr:umpt-exponential-cuts
Bu, $T = X$ ve $\theta = -\lambda$ ile @eq:umpt-one-parameter modelidir. Test, $a < b$ kesim noktaları arasında kabul eder. $\lambda = 1$ için $E X = 1$'dir, dolayısıyla @eq:umpt-two-sided koşulları şunu söyler:
$$ \begin{aligned} \int_a^b e^{-x} \, dx &= e^{-a} - e^{-b} = 1 - \alpha , \\ \int_a^b x \, e^{-x} \, dx &= (a + 1) e^{-a} - (b + 1) e^{-b} = 1 - \alpha . \end{aligned} $$
İki denklemin farkı $a e^{-a} = b e^{-b}$'dir. $\alpha = 0.05$ için bir ikiye bölme $a = 0.0424$ ve $b = 4.765$ verir. Sol kuyruk $1 - e^{-a} = 0.0415$, sağ kuyruk $e^{-b} = 0.0085$'tir. Demek ki yansız test, büyüklüğünün çoğunu küçük değerlere harcar. (Pakette $2X$'in dağılımı $\lambda = 1$ için $\chi^2_2$'dir ve `VarianceCuts(2, 0.05)`, $2a$ ve $2b$'yi döndürür.)
:::

::: solution exr:umpt-cauchy
$f_\theta$ yoğunluk olsun ve $\phi$'nin UMP olduğunu varsayın. $\theta > 0$ için $\phi_\theta$, $f_0$'ın $f_\theta$ karşısında $\alpha$ büyüklüğünde ve $k \ge 0$ sabitli bir Neyman-Pearson testi olsun. $\theta$ noktasındaki gücü en büyüktür; $\phi$'ninki de öyledir. $\phi^*$ yerine $\phi_\theta$ konunca @eq:umpt-gnp-identity şunu verir:
$$ 0 \le \int (\phi_\theta - \phi)(f_\theta - k f_0) \, dx = 0 - k \Big( \alpha - \int \phi f_0 \, dx \Big) \le 0 . $$
Demek ki $f_\theta \ne k f_0$ olan yerde hemen her yerde $\phi = \phi_\theta$'dır. $f_\theta(x) = k f_0(x)$ denkleminin en çok iki çözümü vardır. Demek ki $\phi$, hemen her yerde
$$ R = \{x : 1 + x^2 > k \, (1 + (x - \theta)^2)\} , $$
kümesinin gösterge fonksiyonudur ve bu, $\theta$'ya bağlı bir $k$ ile her $\theta > 0$ için geçerlidir. $k$ sayısı $0$ değildir, çünkü büyüklük $1$ değildir.

$k = 1$ ise $R = \{x > \frac{\theta}{2}\}$'dir. Bu en çok bir $\theta$ için olabilir, çünkü $R$'nin büyüklüğü $\alpha$'dır. Öteki bütün $\theta$'lar için $R$ kümesi ikinci dereceden bir eşitsizlikle verilir. İki yanı aynı olan ikinci dereceden denklemin iki farklı gerçek $x_1$ ve $x_2$ kökü vardır, çünkü öyle olmasaydı $R$'nin büyüklüğü $0$ ya da $1$ olurdu. Denklem $(1 - k) x^2 + 2 k \theta x + 1 - k - k \theta^2 = 0$'dır, dolayısıyla şunlar geçerlidir:
$$ x_1 + x_2 = - \frac{2 k \theta}{1 - k} \ne 0 , \qquad x_1 x_2 = 1 - \frac{k \theta^2}{1 - k} = 1 + \frac{\theta}{2} (x_1 + x_2) . $$
Kökler $R$'nin uçlarıdır, bu yüzden böyle iki $\theta \ne \theta'$ değeri için aynıdır. İki değer için ikinci denklem $x_1 + x_2 = 0$ verir; bu bir çelişkidir.
:::

::: solution exr:umpt-mcnemar
Ortak olasılığın logaritması, parametrelere bağlı olmayan bir terim farkıyla şudur:
$$ X_{10} \, \theta + (X_{10} + X_{01}) \ln \frac{p_{01}}{p_{00}} + X_{11} \ln \frac{p_{11}}{p_{00}} + n \ln p_{00} , \qquad \theta = \ln \frac{p_{10}}{p_{01}} . $$
Bu, $U = X_{10}$ ve $T = (X_{10} + X_{01}, X_{11})$ ile @eq:umpt-nuisance-model modelidir. Üç parametre herhangi gerçek sayılar olabilir, dolayısıyla $\Omega = \mathbb{R}^3$ açıktır. Hipotez $\theta = 0$'dır. @thm:umpt-umpu-nuisance gereğince UMPU test, (d) satırının koşullu testidir. $X_{10} + X_{01} = s$ ve $X_{11}$ verildiğinde, $X_{11}$ ne olursa olsun, $X_{10}$ sayımı $s$ denemeli ve $\frac{p_{10}}{p_{10} + p_{01}}$ olasılıklı binom dağılımlıdır. $\theta = 0$ için bu olasılık $\frac12$'dir. Demek ki test yalnızca $X_{10}$ ve $s$'yi kullanır.

$5$ ve $15$ için $s = 20$ ve $P(X_{10} \le 5) = 0.0207$'dir. Dağılım simetriktir ve iki yönlü p-değeri $0.0414$'tür. $0.05$ büyüklüğündeki UMPU test $X_{10} \le 5$ ve $X_{10} \ge 15$ için, $6$ ve $14$ için ise $0.116$ olasılıkla reddeder. Demek ki hipotezi burada çekilişsiz reddeder.
:::

::: solution exr:umpt-rate-ratio
$x$ ve $y$ eşit sürelerdeki sayımlar, $n = x + y$ ve $r = \lambda_1/\lambda_2$ olsun. $n$ verildiğinde $X$, $p = \frac{r}{1 + r}$ ile binom dağılımlıdır ve $r = \frac{p}{1 - p}$, $p$'ye göre artandır. Bir $p_0$ değeri, $P_{p_0}(X \ge x) \le 0.025$ ya da $P_{p_0}(X \le x) \le 0.025$ ise reddedilir. $n$ verildiğinde iki testin her birinin büyüklüğü en çok $0.025$'tir. Demek ki kabul edilen değerler gerçek değeri $n$ verildiğinde en az $0.95$ olasılıkla kapsar; koşul olmadan da öyledir.

@lem:umpt-monotone gereğince iki kuyruk, $0 < x < n$ için $p_0$'a göre kesin monotondur. Demek ki kabul edilen değerler, aşağıdaki denklemleri sağlayan $p_L$ ile $p_U$ arasındadır:
$$ P_{p_L}(X \ge x) = 0.025 , \qquad P_{p_U}(X \le x) = 0.025 . $$
$x = 0$ için alt uç $0$'dır, $y = 0$ için $r$'nin üst ucu $\infty$'dur. $10$ ve $22$ arıza için bir ikiye bölme $p_L = 0.1612$ ve $p_U = 0.5001$ verir. $r$ için aralık $(0.192, 1.0003)$'tür. $1$'i içerir, ama ancak ucu ucuna. Bu, açılıştaki $0.0501$ p-değeriyle uyuşur.
:::

::: solution exr:umpt-t-length
Uzunluk $2 \, t_{n - 1, 0.025} \, s/\sqrt n$'dir. $V = (n - 1) s^2/\sigma^2$ değişkeninin dağılımı $\chi^2_{n - 1}$'dir ve yoğunluğunun integrali $E \sqrt V = \sqrt 2 \, \Gamma(\frac n2)/\Gamma(\frac{n - 1}{2})$ verir. Demek ki ortalama uzunluk şudur:
$$ \frac{2 \, t_{n - 1, 0.025}}{\sqrt n} \, \sqrt{\frac{2}{n - 1}} \; \frac{\Gamma(\frac n2)}{\Gamma(\frac{n - 1}{2})} \, \sigma . $$
Bu, $n = 5$ için $2.334 \, \sigma$, $n = 20$ için $0.924 \, \sigma$'dır. Bilinen bir $\sigma$ için uzunluk $2 \cdot 1.96 \, \sigma/\sqrt n$'dir; bu da $1.753 \, \sigma$ ve $0.877 \, \sigma$ eder. Demek ki bilinmeyen varyansın bedeli, beş değer için uzunluğun üçte biri, yirmi değer için $\%5$'tir.
:::

::: solution exr:umpt-correlation
*Model.* Ortalamalar $m$ ve $\nu$, varyanslar $\sigma^2$ ve $\tau^2$ olsun. Bir çiftin ortak yoğunluğunun üssü şudur:
$$ - \frac{1}{2 (1 - \varrho^2)} \Big( \frac{(x - m)^2}{\sigma^2} - \frac{2 \varrho (x - m)(y - \nu)}{\sigma \tau} + \frac{(y - \nu)^2}{\tau^2} \Big) . $$
Çarpımları açın ve çiftler üzerinden toplayın. Şunlarla @eq:umpt-nuisance-model modelini elde ederiz:
$$ U = \sum_i X_i Y_i , \quad \theta = \frac{\varrho}{\sigma \tau (1 - \varrho^2)} , \quad T = \Big( \sum_i X_i , \sum_i Y_i , \sum_i X_i^2 , \sum_i Y_i^2 \Big) . $$
İki kareler toplamının parametreleri $\zeta_3 = - \frac{1}{2 \sigma^2 (1 - \varrho^2)}$ ve $\zeta_4 = - \frac{1}{2 \tau^2 (1 - \varrho^2)}$'dir. Kovaryans matrisinin tersinin elemanları köşegende $-2 \zeta_3$ ve $-2 \zeta_4$, köşegenin dışında $-\theta$'dır. Bu, herhangi bir pozitif tanımlı matris olabilir, dolayısıyla tam olarak $\zeta_3 < 0$, $\zeta_4 < 0$ ve $\theta^2 < 4 \zeta_3 \zeta_4$ olan noktalar ortaya çıkar. Bunların her biri için $(\zeta_1, \zeta_2)$, ters kovaryans matrisi çarpı $(m, \nu)$'dür ve herhangi bir vektör olabilir. Demek ki $\Omega$ açıktır. Hipotez $\theta = 0$'dır.

*$\varrho = 0$ için $r$'nin dağılımı.* $S_X = \sum_i (X_i - \bar X)^2$ olsun, $S_Y$ de aynı biçimde tanımlansın. O zaman
$$ U = n \bar X \bar Y + r \sqrt{S_X S_Y} , $$
olur ve $\bar X$, $\bar Y$, $S_X$, $S_Y$, $T$'nin fonksiyonlarıdır. $X_i$'leri ya da $Y_i$'leri ötelersek ya da pozitif çarpanlarla yeniden ölçeklersek $r$ sayısı değişmez. Demek ki $\varrho = 0$ için dağılımı $(m, \nu, \sigma, \tau)$'ya bağlı değildir. $T$ istatistiği $\varrho = 0$ için @thm:smod-full-rank-complete gereğince yeterli ve tamdır. Basu teoremi (@thm:smod-basu) gereğince $r$ ve $T$ bağımsızdır. Bütün $X_i$'lerin yerine $2m - X_i$ konursa dağılımları aynı kalır ve $r$ işaret değiştirir. Demek ki $r$'nin dağılımı $0$ etrafında simetriktir. Atomu yoktur: $r$, merkezlenmiş iki veri vektörünün skaler çarpımının uzunluklarına bölümüdür. Birincisi, boyutu $n - 1 \ge 2$ olan bir uzayın birim küresi üzerinde, ikincisinden bağımsız, düzgün dağılımlı bir nokta verir. Bir küre üzerinde düzgün dağılımlı bir noktanın sabit bir yönde atomu yoktur.

*Test.* $\varrho = 0$ için $P(\lvert r \rvert > c) = \alpha$ olsun ve $\phi$, $\lvert r \rvert > c$ için reddetsin. $T$ verildiğinde bu, $U$'nun, uçları $T$'ye bağlı bir aralığın dışında olduğu anlamına gelir. Bağımsızlık gereğince $E_0(\phi \mid T) = \alpha$'dır. Simetri gereğince $E_0(r \phi) = 0$ ve $E_0 \, r = 0$'dır, dolayısıyla şu geçerlidir:
$$ E_0(U \phi \mid T) = n \bar X \bar Y \, \alpha + \sqrt{S_X S_Y} \; E_0(r \phi) = n \bar X \bar Y \, \alpha = \alpha \, E_0(U \mid T) . $$
Bunlar (d) satırının biçimi ve koşullarıdır. @thm:umpt-umpu-nuisance gereğince test UMPU'dur.
:::

::: solution exr:umpt-two-samples
*Madde 1.* $S_X = \sum_i (x_i - \bar x)^2 > 0$ olsun. Şunu alın:
$$ M = \Big( \frac{x_i - x_1}{\sqrt{S_X}} \ (2 \le i \le m) , \ \ \frac{y_j - y_1}{\sqrt{S_X}} \ (2 \le j \le n) \Big) . $$
Ötelemeler farklarda, $c$ çarpanları ise oranlarda birbirini götürür. Demek ki $M$ değişmezdir. $(x, y)$ ve $(x', y')$ için $M$'nin değeri aynı olsun ve $c = \sqrt{S_{X}'/S_X}$, $a = x_1' - c x_1$ ve $b = y_1' - c y_1$ olsun. O zaman $x_i' = x_1' + c (x_i - x_1) = c x_i + a$'dır ve aynı biçimde $y_j' = c y_j + b$'dir. Demek ki iki nokta aynı yörünge üzerindedir.

*Madde 2.* $S_Y = 0$ sıfır kümesini de çıkarın. Grup istatistiğe $(\bar x, \bar y, S_X, S_Y) \mapsto (c \bar x + a, c \bar y + b, c^2 S_X, c^2 S_Y)$ ile etki eder. $S_X/S_Y$ oranı değişmezdir. İki noktanın oranı aynıysa $c^2 = S_X'/S_X = S_Y'/S_Y$'dir ve ortalamalara uyan $a$, $b$ ötelemeleri aralarında bir dönüşüm verir. Demek ki $S_X/S_Y$ bir maksimal değişmezdir; şu da öyledir:
$$ F = \frac{S_X/(m - 1)}{S_Y/(n - 1)} . $$
$s(f) = \big( 0, 0, \frac{m - 1}{n - 1} f, 1 \big)$ dönüşümü her yörünge üzerinde bir nokta seçer. @prop:umpt-maximal-invariant gereğince değişmez testler $F$'nin fonksiyonlarıdır.

$\Delta = \sigma^2/\tau^2$, $a = \frac{m - 1}{2}$, $b = \frac{n - 1}{2}$ ve $\kappa = \frac ab$ olsun. O zaman $F/\Delta$'nın dağılımı $F_{m - 1, n - 1}$'dir, dolayısıyla $F$'nin $t > 0$ noktasındaki yoğunluğu bir sabit çarpı $\Delta^{-a} \, t^{a - 1} \, (1 + \kappa t/\Delta)^{-(a + b)}$'dir. $\Delta < \Delta'$ için yoğunlukların oranı bir sabit çarpı
$$ \Big( \frac{1 + \kappa t/\Delta}{1 + \kappa t/\Delta'} \Big)^{a + b} = \Big( \frac{\Delta'}{\Delta} \cdot \frac{\Delta + \kappa t}{\Delta' + \kappa t} \Big)^{a + b} , $$
ifadesidir ve bu $t$'ye göre artandır. Hipotez $\Delta \le 1$'dir. @thm:hyt-karlin-rubin gereğince $F > F_{m - 1, n - 1, \alpha}$ için reddeden test, değişmez testler arasında UMP'dir.
:::

::: solution exr:umpt-stein-slow
$D = D(P \Vert Q)$ ve $l = \ln \frac pq$ olsun. $D < \infty$ olduğundan $l$, $P$ altında hemen hemen kesin olarak sonludur. $0 \le s \le 1$ için şunu yazın:
$$ \Lambda(s) = \ln \int p^{1 - s} q^s \, d\mu = \ln E_P \, e^{-s l} . $$
Hölder eşitsizliği (@thm:lsp-holder) gereğince $\Lambda \le 0$'dır. Ayrıca $\Lambda(0) = 0$'dır ve Jensen eşitsizliği (@prop:lsp-jensen) gereğince $\Lambda(s) \ge -s D$'dir. $s \downarrow 0$ için $\frac{1 - e^{-s l}}{s}$ bölümü artarak $l$'ye gider, çünkü $s \mapsto 1 - e^{-s l}$ içbükeydir ve $0$ noktasında $0$'dır. $s = 1$ için bölüm $1 - e^{-l}$'dir ve $P$ altında integrallenebilirdir. Monoton yakınsaklık gereğince $\frac1s E_P (1 - e^{-s l}) \to D$ olur. Buradan şu çıkar:
$$ \frac{\Lambda(s)}{s} \to -D , \qquad s \downarrow 0 . $$

*Büyüklük $0$'a yavaş giderse.* $\frac1n \ln \alpha_n \to 0$ olsun. Bir $s \in (0, 1)$ sabitleyin ve $L = \sum_{i \le n} l(X_i)$ olsun. $e^{-s L}$ için Markov eşitsizliği gereğince her $c$ için $P^n(L \le c) \le e^{s c + n \Lambda(s)}$'dir. $c = \frac1s (\ln \alpha_n - n \Lambda(s))$ seçin. O zaman $P$'yi $L \le c$ için ve bir $p(x_i) = 0$ olan yerde reddeden testin büyüklüğü en çok $\alpha_n$'dir. Kabul ettiği yerde $Q^n$'nin yoğunluğu en çok $P^n$'ninkinin $e^{-c}$ katıdır. Demek ki $\beta_n(\alpha_n) \le e^{-c}$'dir ve şu geçerlidir:
$$ - \frac1n \ln \beta_n(\alpha_n) \ge \frac cn = \frac{1}{s} \cdot \frac{\ln \alpha_n}{n} - \frac{\Lambda(s)}{s} \to - \frac{\Lambda(s)}{s} . $$
Bu her $s \in (0, 1)$ için geçerlidir. $s \downarrow 0$ için sol yanın alt limiti en az $D$'dir. Öte yandan büyük $n$ için $\alpha_n \le \frac12$'dir, dolayısıyla $\beta_n(\alpha_n) \ge \beta_n(\frac12)$'dir. @thm:umpt-stein gereğince üst limit en çok $D$'dir.

*Büyüklük $0$'a hızlı giderse.* $\frac1n \ln \alpha_n$'nin $0$'a yakınsamadığını varsayın. O zaman bir $\delta > 0$ ve $\alpha_n \le e^{-n \delta}$ olan sonsuz çoklukta $n$ vardır. Yalnızca bu $n$'lere bakıyoruz. $0 < s < 1$ için $R_s$, yoğunluğu $r_s = p^{1 - s} q^s e^{-\Lambda(s)}$ olan dağılım olsun. $0 < s < 1$ için bu dağılımlar, istatistiği $-l$ olan bir üstel ailedir. Demek ki @thm:smod-cumulants gereğince $\Lambda$, $(0, 1)$ üzerinde pürüzsüzdür, $\Lambda'(s)$, $-l$'nin $R_s$ altındaki ortalaması ve $\Lambda''(s)$, $l$'nin $R_s$ altındaki varyansıdır. $\ln \frac{r_s}{p} = - s l - \Lambda(s)$ ve $\ln \frac{r_s}{q} = (1 - s) l - \Lambda(s)$ olduğundan şunları elde ederiz:
$$ D(R_s \Vert P) = s \Lambda'(s) - \Lambda(s) , \qquad D(R_s \Vert Q) = -(1 - s) \Lambda'(s) - \Lambda(s) . $$

$\Lambda$ fonksiyonu dışbükeydir ve $0$ noktasındaki eğimi $-D$'dir. Demek ki $s \downarrow 0$ için $\Lambda'(s) \to -D$ olur. Buradan $D(R_s \Vert P) \to 0$ ve $D(R_s \Vert Q) \to D$ çıkar. $D(R_s \Vert Q)$'nun türevi $-(1 - s) \Lambda''(s)$'dir. Bu negatiftir, çünkü $l$, $P$ altında hemen hemen kesin olarak sabit değildir ve $R_s$ ile $P$'nin sıfır kümeleri aynıdır. Demek ki her $s \in (0, 1)$ için $D(R_s \Vert Q) < D$'dir. $D(R_s \Vert P) < \frac{\delta}{2}$ olan bir $s$ sabitleyin ve $\eta < \frac{\delta}{2}$ ve $D(R_s \Vert Q) + \eta < D$ olan bir $\eta > 0$ seçin.

$B_n$, $R_s^n$'nin yoğunluğunun en çok $P^n$'ninkinin $e^{n (D(R_s \Vert P) + \eta)}$ katı ve en çok $Q^n$'ninkinin $e^{n (D(R_s \Vert Q) + \eta)}$ katı olması olayı olsun. Büyük sayılar yasası gereğince $R_s^n(B_n) \to 1$ olur. $\phi$, $E_{P^n} \phi \le \alpha_n$ olan bir test olsun. O zaman
$$ E_{R_s^n} [\phi \, ; \, B_n] \le e^{n (D(R_s \Vert P) + \eta)} \, e^{-n \delta} \to 0 , $$
olur, çünkü üs negatiftir. Demek ki bütün büyük $n$'ler için $E_{R_s^n} [1 - \phi \, ; \, B_n] \ge \frac12$'dir ve şu geçerlidir:
$$ E_{Q^n} (1 - \phi) \ge e^{-n (D(R_s \Vert Q) + \eta)} \, E_{R_s^n} [1 - \phi \, ; \, B_n] \ge \tfrac12 \, e^{-n (D(R_s \Vert Q) + \eta)} . $$
Bu $n$'ler boyunca $- \frac1n \ln \beta_n(\alpha_n)$'nin üst limiti en çok $D(R_s \Vert Q) + \eta < D$'dir. Demek ki dizi $D$'ye yakınsamaz.

*$l$ üzerindeki koşul.* Bu koşul gereklidir. $P$ ve $Q$, $(0, 1)$ ve $(0, 2)$ üzerindeki düzgün dağılımlar olsun. O zaman $l = \ln 2$ sabittir ve $D = \ln 2$'dir. $(0, 1)^n$'nin hacmi $1 - \alpha_n$ olan bir parçasında kabul eden test en iyidir, dolayısıyla $\beta_n(\alpha_n) = (1 - \alpha_n) 2^{-n}$'dir. Burada her $\alpha_n \to 0$ dizisi için, $\alpha_n = e^{-n}$ için de, $- \frac1n \ln \beta_n(\alpha_n) \to D$ olur.
:::

::: solution exr:umpt-hunt-stein
*Madde 1.* @thm:fub-tonelli gereğince $\phi_N$ ölçülebilirdir ve $0 \le \phi_N \le 1$'dir. @thm:lsp-dense gereğince basamak fonksiyonları $L^1(\mathbb{R}^n)$ içinde yoğundur. Demek ki köşeleri ve değerleri rasyonel olan basamak fonksiyonları da yoğundur ve bunlar sayılabilir çokluktadır: $f_1, f_2, \ldots$. Her $k$ için $\int \phi_N f_k \, dx$ sayıları $\int \lvert f_k \rvert \, dx$ ile sınırlıdır. Bir köşegen seçimi, bu sayıların her $k$ için yakınsadığı tek bir alt dizi verir. $f \in L^1$ için $\lvert \int \phi_N f \, dx - \int \phi_N f_k \, dx \rvert \le \int \lvert f - f_k \rvert \, dx$'tir, dolayısıyla $\int \phi_N f \, dx$ de alt dizi boyunca yakınsar. $\Lambda(f)$ limiti doğrusaldır ve $\lvert \Lambda(f) \rvert \le \int \lvert f \rvert \, dx$'tir. @thm:refl-l1-dual gereğince, her $f \in L^1$ için $\Lambda(f) = \int \phi' f \, dx$ olan sınırlı ve ölçülebilir bir $\phi'$ vardır. $f \ge 0$ için $0 \le \Lambda(f) \le \int f \, dx$'tir, dolayısıyla hemen her yerde $0 \le \phi' \le 1$'dir. Bunun her yerde geçerli olması için $\phi'$'yü bir sıfır kümesi üzerinde değiştirin.

*Madde 2.* $h \in \mathbb{R}$ için $x + h \mathbf{1}$ ve $x$ noktalarındaki ortalamalar yalnızca iki ucun yakınında farklıdır:
$$ \phi_N(x + h \mathbf{1}) - \phi_N(x) = \frac{1}{2N} \Big( \int_N^{N + h} \phi(x + s \mathbf{1}) \, ds - \int_{-N}^{-N + h} \phi(x + s \mathbf{1}) \, ds \Big) , $$
bu yüzden farkın mutlak değeri en çok $\frac{\lvert h \rvert}{N}$'dir. $f \in L^1$ için değişkenin ötelenmesi, alt dizi boyunca, şunu verir:
$$ \begin{aligned} \int \phi'(x + h \mathbf{1}) f(x) \, dx &= \int \phi'(x) f(x - h \mathbf{1}) \, dx = \lim \int \phi_N(x + h \mathbf{1}) f(x) \, dx \\ &= \lim \int \phi_N(x) f(x) \, dx = \int \phi' f \, dx . \end{aligned} $$
Demek ki her $h$ için, hemen her $x$ için $\phi'(x + h \mathbf{1}) = \phi'(x)$'tir. Sıfır kümesi $h$'ye bağlı olabilir.

$u = x_1$ ve $v = (x_2 - x_1, \ldots, x_n - x_1)$ koordinatlarını kullanın. Bu doğrusal dönüşümün determinantı $1$'dir; öteleme $u$'yu $u + h$'ye dönüştürür ve $v$'yi değiştirmez. $\phi'(x) = g(u, v)$ yazın. Tonelli teoremi gereğince şu geçerlidir:
$$ \int \int \int \lvert g(u + h, v) - g(u, v) \rvert \, du \, dv \, dh = 0 . $$
Demek ki hemen her $v$ için öyle bir $u$ vardır ki hemen her $h$ için $g(u + h, v) = g(u, v)$'dir. Bu, $g(\cdot, v)$'nin hemen her yerde sabit olduğunu söyler. Sabit, $\bar g(v) = \int_0^1 g(u, v) \, du$'dur; $v$'ye göre ölçülebilirdir ve $[0, 1]$ içindedir. $\phi''(x) = \bar g(x_2 - x_1, \ldots, x_n - x_1)$ olsun. Tonelli teoremi gereğince hemen her yerde $\phi'' = \phi'$'dür ve bütün $x$ ve $h$ için $\phi''(x + h \mathbf{1}) = \phi''(x)$'tir. $\phi'$'nün yerine $\phi''$'yü koyun.

*Madde 3.* $\theta \in \Theta_i$ olsun. Her $s$ için $X + s \mathbf{1}$'in $P_\theta$ altındaki dağılımı, $\theta' \in \Theta_i$ olan bir $P_{\theta'}$ dağılımıdır. Demek ki $E_\theta \, \phi(X + s \mathbf{1})$, $E_{\theta'} \phi$'nin $\theta' \in \Theta_i$ üzerindeki infimumu ile supremumu arasındadır. Aynısı $s$ üzerinden ortalama için de geçerlidir; bu ortalama @thm:fub-tonelli gereğince $E_\theta \phi_N$'dir. $p_\theta$ yoğunluğu $L^1$'dedir, dolayısıyla $E_\theta \phi' = \lim \int \phi_N p_\theta \, dx$ aynı iki sayı arasındadır. Bu, $\Theta_0$ üzerinde $E_\theta \phi' \le \sup_{\Theta_0} E_{\theta'} \phi$ verir. $\Theta_1$ üzerinde $E_\theta \phi' \ge \inf_{\Theta_1} E_{\theta'} \phi$ verir.
:::

::: solution exr:umpt-fisher-size
`Upper` fonksiyonu her $t$ toplamı için çekilişli testi verir, `Whole` ise çekilişi kaldırır. Demek ki, `test` fonksiyonu `Whole(Upper(law, 0.05))` döndürmek üzere, `TablePower(20, 20, p, p, test)` ret olasılığıdır. Bu, $p = 0.05$ için $0.0010$, $p = 0.1$ için $0.0084$ ve $p = 0.5$ için $0.0213$'tür. Adımı $0.01$ olan bir ızgarada en büyük değer, $p = 0.32$ ve $p = 0.68$ için $0.0266$'dır. Demek ki çekilişsiz Fisher testi burada $0.05$ büyüklüğünün yalnızca yaklaşık yarısını kullanır.
:::

::: solution exr:umpt-lean
`key` toplamı @eq:umpt-gnp-identity özdeşliğinin ilk satırıdır; `zero` ise koşulların ikinci parçayı yok ettiğini söyler.

```lean
example {X ι : Type*} [Fintype X] [Fintype ι] (f₀ : X → ℝ) (f : ι → X → ℝ) (k : ι → ℝ)
    (φ ψ : X → ℝ) (hψ : ∀ x, 0 ≤ ψ x ∧ ψ x ≤ 1)
    (h1 : ∀ x, ∑ i, k i * f i x < f₀ x → φ x = 1)
    (h0 : ∀ x, f₀ x < ∑ i, k i * f i x → φ x = 0)
    (hc : ∀ i, ∑ x, φ x * f i x = ∑ x, ψ x * f i x) :
    ∑ x, ψ x * f₀ x ≤ ∑ x, φ x * f₀ x := by
  have key : 0 ≤ ∑ x, (φ x - ψ x) * (f₀ x - ∑ i, k i * f i x) := by
    refine Finset.sum_nonneg fun x _ => ?_
    rcases lt_trichotomy (∑ i, k i * f i x) (f₀ x) with h | h | h
    · rw [h1 x h]; nlinarith [(hψ x).2]
    · rw [h]; simp
    · rw [h0 x h]; nlinarith [(hψ x).1]
  have zero : ∑ x, (φ x - ψ x) * ∑ i, k i * f i x = 0 := by
    have e : ∀ x, (φ x - ψ x) * ∑ i, k i * f i x
        = ∑ i, k i * (φ x * f i x - ψ x * f i x) := by
      intro x; rw [Finset.mul_sum]; exact Finset.sum_congr rfl fun i _ => by ring
    simp only [e]
    rw [Finset.sum_comm]
    refine Finset.sum_eq_zero fun i _ => ?_
    rw [← Finset.mul_sum, Finset.sum_sub_distrib, hc i, sub_self, mul_zero]
  simp only [mul_sub, sub_mul, Finset.sum_sub_distrib] at key zero
  linarith
```
:::
