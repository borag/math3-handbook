---
title: "Çözümler"
source: content/P4-stochastic-processes/09-gaussian-processes/solutions.md
source_hash: "3ba108d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gpr-opening
1. Varyanslar $1$'dir ve $\operatorname{Cov}(X_0, X_1) = 1$'dir. Dolayısıyla $\operatorname{Var}(X_0 - X_1) = 0$'dır ve aynı biçimde $\operatorname{Var}(X_1 - X_2) = 0$'dır. O zaman $\operatorname{Var}(X_0 - X_2) = 0$'dır, ama $\operatorname{Cov}(X_0, X_2) = 0$, varyans olarak $2$ verir.
2. Model bu veriyle uyuşsun diye seçildi. Gördüğü değerlerdeki hatası, yeni değerlerdeki hatası hakkında çok az şey söyler.
:::

::: answer chk:gpr-covariance
1. Hayır. Bütün $t$'ler için $K(t, t) = 0$ varyansı, bütün kovaryansları $0$ yapardı.
2. Pozitif anlardan oluşan kümeler için. $0$ anı sıfırlardan oluşan bir satır verir. Pozitif anlar için @exr:gpr-min alıştırmasına bakın.
3. Varyansı $1$ olan tek bir $Z$ değişkeniyle, bütün $t$'ler için $X_t = Z$.
:::

::: answer chk:gpr-stationary
1. Hayır, çünkü $\operatorname{Var} B_t = t$'dir.
2. Bütün $h$'ler için $r(h) = 3$'tür, dolayısıyla $\operatorname{Var}(X_t - X_0) = 0$'dır. Her bir $t$ için hemen hemen kesin olarak $X_t = X_0$'dır ve varyans $3$'tür.
3. Evet: $r(t - s) = \int \mathbf{1}_{[s, s+1]}(u) \mathbf{1}_{[t, t+1]}(u) \, du$'dur ve $\sum a_i a_j r(t_i - t_j)$ bir karenin integralidir. Yoğunluk, $x \ne 0$ için $f(x) = \frac1\pi \int_0^1 (1 - t) \cos(tx) \, dt = \frac{1 - \cos x}{\pi x^2}$ ve $f(0) = \frac{1}{2\pi}$'dir.
:::

::: answer chk:gpr-ou
1. $e^{-\lambda} = \frac12$, dolayısıyla $\lambda = \ln 2$'dir. Markov özelliği gereğince $X_0 = 5$ değerinin önemi yoktur: dağılım $\mathcal{N}(\frac12, \frac34)$'tür.
2. @ex:gpr-four-covariances ve @prop:gpr-closure önermesinin 1. maddesi gereğince bir kovaryanstır. $\sigma^2 e^{-\lambda |h|}$ biçiminde değildir, çünkü karenin kesin dışbükeyliği gereğince $r(2) > r(1)^2$'dir, oysa $r(0) = 1$'dir. $r$ sürekli olduğundan süreç olasılıkta süreklidir, dolayısıyla @prop:gpr-doob gereğince Markov değildir.
:::

::: answer chk:gpr-bridge
1. $X_{1/2} + \frac32$'nin dağılımı, yani $\mathcal{N}(\frac32, \frac14)$.
2. Evet. Kovaryansı $\min(1 - s, 1 - t) - (1 - s)(1 - t) = s + t - \max(s, t) - st = \min(s, t) - st$'dir ve yollar sürekli kalır.
3. Hayır, hiçbir $H$ için değildir: $t^{2H}$ varyansı $t$'ye bağlıdır. Durağan olan, sabit uzunluktaki aralıklar üzerindeki artımlardır.
:::

::: answer chk:gpr-karhunen
1. Tek bir terim: $\lambda_1 = 1$ ve $e_1 = 1$.
2. Yolların sürekliliği. Bu, her integrali sonlu yapar ve integral Riemann toplamlarının bir limitidir, dolayısıyla ölçülebilirdir.
3. $t, \sin(\pi t), \sin(2 \pi t), \ldots$ fonksiyonları $L^2$'de ortogonal değildir. Dolayısıyla @eq:gpr-wiener-series, katsayıları bağımsız olan bir seridir, ama $\min(s, t)$'nin özfonksiyonlarıyla açılım değildir.
:::

::: answer chk:gpr-regression
1. $A$'nın iki eşit satırı vardır, dolayısıyla $A$ tekildir. İki değer hemen hemen kesin olarak eşittir. Veri eşitse birini dışarıda bırakın. Değilse gürültüsüz model yanlıştır.
2. $k(100)$ pratikte $0$'dır, dolayısıyla ortalama $0$ ve standart sapma $1$'dir.
3. $\hat K$ yalnızca anlara bağlıdır. Bir aykırı değer, olabilirlikte ya da $y_i$ öteki değerlerden öngörüldüğündeki hatada görünür.
:::

## Alıştırmalar

::: solution exr:gpr-min
1. $\min(t_i, t_j) = \sum_{k \le \min(i, j)} (t_k - t_{k-1})$'dir. Toplamların sırasını değiştirin: $k$ aralığı $\sum_{i, j \ge k} a_i a_j = (a_k + \cdots + a_n)^2$ çarpanıyla görünür. Her terim $\ge 0$'dır. Bir $0$ anı, sıfırlardan oluşan bir satır ve bir sütun ekler ve eşit anlar birleştirilebilir, dolayısıyla $\min(s, t)$ bir kovaryans fonksiyonudur. Toplam $0$ ise bütün $a_k + \cdots + a_n$'ler $0$'dır, dolayısıyla $a_n = 0$, sonra $a_{n-1} = 0$ ve böyle devam eder.
2. Madde 1 gereğince $M = U D U^{\mathsf T}$'dir; burada $D$, köşegen elemanları $t_k - t_{k-1}$ olan köşegen matris, $U$ ise köşegen üzerindeki ve köşegenin altındaki bütün elemanları $1$ olan alt üçgensel matristir. Dolayısıyla $\det M = \prod_k (t_k - t_{k-1})$'dir.
3. Hayır. $0$'daki varyans $0$ olurdu, ama $0$ ve $1$'deki değerlerin kovaryansı $1$ olurdu.
:::

::: solution exr:gpr-bridge-numbers
1. Varyans $t - 2t \cdot t + t^2 = t(1 - t)$'dir. $\frac14, \frac34$'teki kovaryans $\frac14 - \frac{3}{16} = \frac{1}{16}$'dır ve iki varyans da $\frac{3}{16}$'dır. Korelasyon $\frac13$'tür.
2. $X_{1/2}$'nin standart sapması $\frac12$'dir, dolayısıyla olasılık $\mathbb{P}(|Z| > 2) \approx 0.0455$'tir. $B_{1/2}$ için $\mathbb{P}(|Z| > \sqrt2) \approx 0.157$'dir. Uçtaki koşul $\frac12$'deki varyansı yarıya indirir.
:::

::: solution exr:gpr-cosine
1. Bağımsız standart normal $A$ ve $B$ ile $X_t = A \cos t + B \sin t$. Kovaryansı $\cos s \cos t + \sin s \sin t = \cos(t - s)$'dir.
2. $D = X_t - X_0 \cos t - X_{\pi/2} \sin t$ olsun. Burada $\operatorname{Cov}(X_0, X_{\pi/2}) = 0$, $\operatorname{Cov}(X_t, X_0) = \cos t$ ve $\operatorname{Cov}(X_t, X_{\pi/2}) = \sin t$'dir. Dolayısıyla $\operatorname{Var} D = 1 + \cos^2 t + \sin^2 t - 2 \cos^2 t - 2 \sin^2 t = 0$'dır.
3. $t$ üzerinden maksimum $\sqrt{A^2 + B^2}$'dir ve $A^2 + B^2$, ortalaması $2$ olan üstel bir değişkendir. Olasılık $e^{-x^2/2}$'dir.
:::

::: solution exr:gpr-closure
1. Bu, $f(t) = K(t, t)^{-1/2}$ ile @prop:gpr-closure önermesinin 4. maddesidir.
2. $K^n$ kuvvetleri 2. madde gereğince kovaryans fonksiyonlarıdır ve $K^0 = 1$ de öyledir. $\sum_{n \ge 0} K^n$ ve $\sum_{n \ge 1} K^n/n$ serilerinin kısmi toplamları da öyledir. $|K| < 1$ için bunlar her noktada iki fonksiyona yakınsar ve 3. madde uygulanır.
3. $0, u, 2u$ anlarını ve $a_1 = a_2 = a_3 = 1$ alın. @eq:gpr-psd içindeki toplam $3 + 4e^{-u} + 2 e^{-2u} - \frac92$'dir ve bu, büyük $u$ için negatiftir.
:::

::: solution exr:gpr-stationary
1. Her $h$ için $2\pi$ modülünde $U + h$ değişkeni $[0, 2\pi)$ üzerinde düzgündür, dolayısıyla $(X_{t_i + h})_i$ ve $(X_{t_i})_i$'nin dağılımı aynıdır. Ortalama $0$'dır ve $\mathbb{E}[X_s X_t] = \mathbb{E}[\cos(s - t) + \cos(s + t + 2U)] = \cos(s - t)$'dir. $X_0$ değişkeni $\sqrt2$ ile sınırlıdır ve varyansı $1$'dir, dolayısıyla normal değildir.
2. $(X_{t_1 + h}, \ldots, X_{t_n + h})$, dağılımı aynı olan kaydırılmış $(\xi_{n + h})$ dizisinin aynı fonksiyonudur. $r(0) = 1 + c^2$, $r(\pm 1) = c$ ve $|h| \ge 2$ için $r(h) = 0$'dır.
3. Madde 2'de oran $c/(1 + c^2)$'dir. $1 + c^2 \ge 2|c|$ olduğundan bu oran tam olarak $[-\frac12, \frac12]$'deki değerleri alır. Genel olarak, $a_1, \ldots, a_n = \pm 1$, $r(1) < 0$ için aynı işaretli, $r(1) > 0$ için işareti sırayla değişen sayılar olsun. O zaman @eq:gpr-psd her $n$ için $n \, r(0) - 2(n - 1) |r(1)| \ge 0$ verir, dolayısıyla $|r(1)| \le \frac12 r(0)$'dır. İki küme eşittir.
:::

::: solution exr:gpr-ou-inverse
$W$'nin sonlu sayıda değeri bir Gauss vektörünün doğrusal bir görüntüsüdür, dolayısıyla $W$ merkezlenmiş bir Gauss sürecidir. $0 < s \le t$ için kovaryansı $\sqrt{st} \, e^{-(\ln t - \ln s)/2} = \sqrt{st} \sqrt{s/t} = s$'dir. $W_0 = 0$ ile bu, bütün $s, t \ge 0$ için $\min(s, t)$'dir. Yollar hemen hemen kesin olarak $(0, \infty)$ üzerinde süreklidir. $B$ bir Brown hareketi olsun. Rasyonel $q \ge 0$'larla sayılabilir $(W_q)$ ve $(B_q)$ ailelerinin dağılımı aynıdır (@prop:kext-fdd-determine). Rasyonel sayılar boyunca $q \to 0$ iken $x_q \to 0$ olması olayı ölçülebilirdir ve $B$ için olasılığı $1$'dir, dolayısıyla $W$ için de $1$'dir. $(0, \infty)$ üzerindeki süreklilik gereğince o zaman $t$ bütün gerçek sayılardan geçerek $0$'a giderken $W_t \to 0$'dır.
:::

::: solution exr:gpr-bridge-time
$Y$ merkezlenmiş bir Gauss sürecidir. $s \le t < 1$ için $\frac{s}{1-s} \le \frac{t}{1-t}$'dir, dolayısıyla kovaryans $(1 - s)(1 - t) \frac{s}{1 - s} = s - st$'dir. $t = 1$ için iki taraf da $0$'dır. $B$'nin yollarının sürekli olduğu yerde yollar $[0, 1)$ üzerinde süreklidir. $u = t/(1-t)$ ile $1 - t = 1/(1 + u)$'dur ve @prop:brown-lln gereğince, $t \to 1$ iken, hemen hemen kesin olarak $Y_t = B_u/(1 + u) \to 0$'dır.

Sürekli yollar için soldaki olay sayılabilir sayıda rasyonel $t$ ile verilir, dolayısıyla bütün köprüler için olasılığı aynıdır ve $X = Y$ alabiliriz. $Y_t \le a(1 - t) + bt$ eşitsizliğini $1 - t$'ye bölün. Eşitsizlik $B_u \le a + bu$ olur ve $t$, $[0, 1)$'i dolaşırken $u$, $[0, \infty)$'u dolaşır. $t = 1$'de koşul $0 \le b$'dir.
:::

::: solution exr:gpr-eigenvalues
Sürekli $f$ için $u(s) = \int_0^1 \min(s, t) f(t) \, dt = \int_0^s t f(t) \, dt + s \int_s^1 f(t) \, dt$ olsun. O zaman $u'(s) = \int_s^1 f(t) \, dt$ ve $u'' = -f$'dir; ayrıca $u(0) = 0$ ve $u'(1) = 0$'dır. $\lambda > 0$ ile $u = \lambda f$ ise $\lambda f'' = -f$, $f(0) = 0$ ve $f'(1) = 0$'dır. Dolayısıyla $f$, $\omega > 0$, $\lambda = 1/\omega^2$ ve $\cos \omega = 0$, yani $\omega = (k - \frac12)\pi$ olmak üzere, $\sin(\omega t)$'nin bir katıdır. Tersine, böyle bir $f$ için $u$ ve $f/\omega^2$ fonksiyonlarının ikinci türevleri ve sınır koşulları aynıdır, dolayısıyla eşittirler. @ex:gpr-bridge-expansion örneğindeki gibi, @prop:gpr-mercer önermesinin listesi bunların her birini içerir. Ayrıca $\int_0^1 \sin^2(\omega t) \, dt = \frac12 - \frac{\sin 2\omega}{4 \omega} = \frac12$'dir ve bu, $\sqrt2$ çarpanını verir. @eq:gpr-trace eşitliği $\frac12 = \sum_k \frac{4}{(2k-1)^2 \pi^2}$, yani $\sum_k \frac{1}{(2k-1)^2} = \frac{\pi^2}{8}$'dir.
:::

::: solution exr:gpr-hurst
1. $K_1(s, t) = \frac12 (s^2 + t^2 - (s - t)^2) = st$'dir. $X_t = tZ$ sürecinin kovaryansı budur. Yolları, eğimi rastgele olan düz doğrulardır.
2. Kovaryansı $K_H$ olan bir süreç için $\operatorname{Var}(X_2 - 2 X_1) = 2^{2H} - 4 \cdot \frac12 (2^{2H} + 1 - 1) + 4 = 4 - 2^{2H}$ olurdu. Bu, $H > 1$ için negatiftir.
3. $0$ yakınında $(1 - \cos x)|x|^{-1-2H}$ fonksiyonu $\frac12 |x|^{1 - 2H}$ gibi davranır ve bu, $H \ge 1$ için integrallenebilir değildir. Dolayısıyla $C_H = \infty$'dur.
:::

::: solution exr:gpr-existence
1. $K_n$, ilk $n$ anın matrisi olsun ve alt üçgensel bir $L_n$ ile $K_n = L_n L_n^{\mathsf T}$ olduğunu varsayın. $c = (K(t_i, t_{n+1}))_{i \le n}$ ve $\kappa = K(t_{n+1}, t_{n+1})$ olsun. $K_n a = 0$ ise $(xa, 1)$ vektörü için @eq:gpr-psd, bütün gerçek $x$'ler için $2x \langle a, c \rangle + \kappa \ge 0$'dır, dolayısıyla $\langle a, c \rangle = 0$'dır. Demek ki $c$, simetrik $K_n$ matrisinin çekirdeğine ortogonaldir ve bir $b$ için $c = K_n b$'dir. Yeni satır, $l = L_n^{\mathsf T} b$ olmak üzere $(l, d)$'dir. Bu, $L_n l = K_n b = c$ ve $|l|^2 = \langle b, K_n b \rangle = \langle b, c \rangle$ eşitliklerini sağlar. $(-b, 1)$ için @eq:gpr-psd gereğince $\kappa - \langle b, c \rangle \ge 0$'dır ve $d = \sqrt{\kappa - |l|^2}$ alırız. Başlangıç $L_{11} = \sqrt{K(t_1, t_1)}$'dir. $X_{t_n} = \sum_{j \le n} L_{nj} Z_j$ süreci, kovaryansı $K$ olan bir Gauss sürecidir.
2. Rasyonel $q, q' \to t$ için $\mathbb{E}[(X_q - X_{q'})^2] = K(q, q) - 2 K(q, q') + K(q', q') \to 0$'dır. Dolayısıyla $X_q$'nun kareler ortalamasında bir $X_t$ limiti vardır ve rasyonel $t$ için bu, hemen hemen kesin olarak eski $X_t$'dir. $X_t$ değerlerinin doğrusal bileşimleri, merkezlenmiş normal değişkenlerin ya da sıfırların kareler ortalamasında limitleridir, dolayısıyla normal ya da sabittirler. $K$'nin sürekliliği gereğince limitlerin kovaryansı $K$'dir.
:::

::: solution exr:gpr-herglotz
$r$'nin integral biçimi varsa $\sum a_j a_k r(j - k) = \int |\sum a_j e^{ijx}|^2 \mu_s(dx) \ge 0$'dır; burada $\mu_s(A) = \frac12(\mu(A) + \mu(-A))$, kosinüslerin integralleri aynı olan, $\mu$'nün simetrik biçimidir. $r$ çift fonksiyon olduğundan süreci @thm:gpr-existence verir.

Tersine, $r$ böyle bir kovaryans olsun. $r(0) = 0$ ise $r = 0$'dır ve $\mu = 0$ integral biçimi sağlar. Şimdi $r(0) > 0$ olsun. @thm:gpr-spectral ispatındaki gibi, karmaşık $z_j$'ler için $\sum r(j - k) z_j \overline{z_k} \ge 0$'dır ve $z_j = e^{-ijx}$, $f_N \ge 0$'ı verir. $(j, k)$ ikililerinden $N - |n|$ tanesinde $j - k = n$'dir, dolayısıyla
$$ \int_{-\pi}^{\pi} e^{inx} f_N(x) \, dx = \Big( 1 - \frac{|n|}{N} \Big) r(n) \qquad (|n| < N) . $$
$n = 0$ için integral $r(0)$'dır. Dolayısıyla $f_N(x) \, dx / r(0)$'lar kompakt $[-\pi, \pi]$ kümesi üzerinde dağılımlardır ve sıkıdırlar. @thm:wconv-prokhorov gereğince bir alt dizi bir $\nu$ dağılımına zayıf yakınsar. $e^{inx}$ fonksiyonu sınırlı ve süreklidir, dolayısıyla $\int e^{inx} \nu(dx) = r(n)/r(0)$'dır. $\mu = r(0) \nu$ ile gerçek kısım, iddianın kendisidir.
:::

::: solution exr:gpr-markov
1. Eşitlik geçerli olsun ve $t < u$ olsun. $W = X_u - \frac{K(t, u)}{K(t, t)} X_t$ koyun. $s \le t$ için $\operatorname{Cov}(W, X_s) = K(s, u) - K(t, u) K(s, t)/K(t, t) = 0$'dır. @prop:gpr-ou-time-change ispatındaki gibi $W$, $\mathcal{F}_t$'den bağımsızdır ve $\mathcal{F}_t$ verildiğinde $X_u$'nun koşullu dağılımı yalnızca $X_t$'ye bağlıdır. Tersine, $X$ Markov ise $\mathbb{E}[X_u \mid \mathcal{F}_t] = \mathbb{E}[X_u \mid X_t] = \frac{K(t, u)}{K(t, t)} X_t$'dir. $X_s$ ile çarpın ve ortalama alın.
2. Brown hareketi için iki taraf da $st$'dir. Köprü için ikisi de $s(1 - u) t (1 - t)$'dir. Sürekli durağan bir kovaryans için eşitlik $r(a + b) r(0) = r(a) r(b)$'dir ve @prop:gpr-doob ispatının son adımı onu çözer.
3. $a = 2H$ olsun. O zaman $K(1, 3) = \frac12(1 + 3^a - 2^a)$, $K(2, 2) = 2^a$, $K(1, 2) = \frac12 2^a$ ve $K(2, 3) = \frac12(2^a + 3^a - 1)$'dir. Eşitlik $g(a) = 3^a - 3 \cdot 2^a + 3 = 0$ olur. $a = 1$ ve $a = 2$ için geçerlidir. $g'(a) = 2^a \big( (\frac32)^a \ln 3 - 3 \ln 2 \big)$ türevinin yalnız bir sıfırı vardır, dolayısıyla $g$'nin en çok iki sıfırı vardır. $0 < a < 2$'de biricik sıfır $a = 1$'dir, yani $H = \frac12$'dir. Orada süreç madde 2 gereğince Markov'dur.
:::

::: solution exr:gpr-posterior
1. $Aa = 0$ olsun. O zaman $\operatorname{Var}(\sum_i a_i X_{t_i}) = \langle a, Aa \rangle = 0$'dır, dolayısıyla $\langle a, k(s) \rangle = \operatorname{Cov}(X_s, \sum_i a_i X_{t_i}) = 0$'dır. Dolayısıyla $k(s)$, simetrik $A$ matrisinin çekirdeğine ortogonaldir ve onun görüntüsünde bulunur.
2. İki çözümün farkı, $Aa = 0$ olan bir $a$'dır ve $\langle a, Y - m_n \rangle$'nin ortalaması $0$ ve varyansı $0$'dır. $R_s = X_s - \hat m(s)$ olsun. $R_s$'nin $Y$ ile kovaryansları $k(s) - A w(s) = 0$'dır. Teoremin ispatının geri kalanı değişmez: $R$, $Y$'den bağımsızdır ve $\operatorname{Cov}(R_s, R_t) = \operatorname{Cov}(R_s, X_t) = K(s, t) - \langle w(s), k(t) \rangle$'dir.
3. Burada $k(s) = (\cos s, \sin s, -\cos s)$'dir ve $A$'nın üçüncü satırı birincinin eksi işaretlisidir. Bir çözüm $w(s) = (\cos s, \sin s, 0)$'dır. Dolayısıyla $\hat m(s) = X_0 \cos s + X_{\pi/2} \sin s$ ve $\hat K(s, t) = \cos(s - t) - \cos s \cos t - \sin s \sin t = 0$'dır. @exr:gpr-cosine alıştırmasındaki gibi, iki değer yolu belirler.
:::

::: solution exr:gpr-bridge-square
1. $L^2$'nin $\|\cdot\|$ normuyla, $S_n(t) = \sum_{k \le n} \sqrt{\lambda_k} Z_k e_k(t)$ olsun. @eq:gpr-kl gereğince $\mathbb{E}\|X - S_n\|^2 \to 0$'dır, dolayısıyla $\|S_n\| \to \|X\|$ yakınsaması kareler ortalamasında ve bir alt dizi boyunca hemen hemen kesin olarak geçerlidir. $e_k$'ler ortonormal olduğundan $\|S_n\|^2 = \sum_{k \le n} \lambda_k Z_k^2$'dir ve bu, $n$ ile artar. Dolayısıyla hemen hemen kesin olarak $\|X\|^2 = U$'ya yakınsar.
2. Monoton yakınsaklık gereğince $\mathbb{E}[U] = \sum \lambda_k = \frac16$'dır. Kısmi toplamların varyansı $2 \sum_{k \le n} \lambda_k^2$'dir ve ikinci momentler için monoton yakınsaklık gereğince $\operatorname{Var} U = 2 \sum_k \frac{1}{k^4 \pi^4} = \frac{2}{90} = \frac{1}{45}$'tir.
3. $v \ge 0$ için $\mathbb{E}[e^{-v Z_1^2}] = \frac{1}{\sqrt{2\pi}} \int e^{-(1 + 2v) z^2/2} \, dz = (1 + 2v)^{-1/2}$'dir. Bağımsızlık kısmi toplamlar için çarpımı, baskın yakınsaklık ise limiti verir.
:::

::: solution exr:gpr-displacement
1. $D_t$, merkezlenmiş ve normal olan Riemann toplamlarının limitidir ve bunların varyansları yakınsar. Dolayısıyla $D_t$ normaldir ve varyansı şudur:
$$ \int_0^t \!\! \int_0^t \sigma^2 e^{-\lambda |s - u|} \, ds \, du = 2 \sigma^2 \int_0^t (t - h) e^{-\lambda h} \, dh = \frac{2 \sigma^2}{\lambda^2} (\lambda t - 1 + e^{-\lambda t}) =: v(t) . $$
Küçük $t$ için bu, sabit bir hızdaki gibi, $\sigma^2 t^2$'ye yakındır. Büyük $t$ için, Brown hareketindeki gibi, $2 \sigma^2 t/\lambda$'ya yakındır.
2. $D$ merkezlenmiş bir Gauss sürecidir ve $V$ durağan olduğu için $s \le t$ için $\mathbb{E}[(D_t - D_s)^2] = v(t - s)$'dir. Dolayısıyla $\operatorname{Cov}(D_s, D_t) = \frac12 (v(s) + v(t) - v(t - s))$'dir. $2\sigma^2/\lambda = c$ ile $v(t) = c \big( t - (1 - e^{-\lambda t})/\lambda \big) \to ct$'dir. Dolayısıyla kovaryans $cs = c \min(s, t)$'ye yakınsar. $(D_{t_1}, \ldots, D_{t_n})$ vektörlerinin karakteristik fonksiyonları ve onlarla birlikte bütün doğrusal bileşimlerininkiler yakınsar. @thm:chf-cramer-wold gereğince dağılımlar yakınsar.
3. İki durumun formülleri farklıdır. Makalenin özeti, verilen bir $u_0$ başlangıç hızını alır ve $s$ yer değiştirme, $\beta$ ise bizim $\lambda$'mız olmak üzere, $s - \frac{u_0}{\beta}(1 - e^{-\beta t})$'nin normal olduğunu gösterir. Dolayısıyla orada başlangıç sabittir. $V_0 = v_0$ sabitse $D_t$'nin ortalaması $v_0 (1 - e^{-\lambda t})/\lambda$, varyansı $\frac{\sigma^2}{\lambda^2} (2 \lambda t - 3 + 4 e^{-\lambda t} - e^{-2 \lambda t})$'dir. $D_t$'nin karesinin ortalaması, $v_0 \sim \mathcal{N}(0, \sigma^2)$ üzerinden ortalandığında, yine $v(t)$'dir.
:::

::: solution exr:gpr-mercer
1. Sürekli $f$ için $\langle \mathcal{K} f, f \rangle = \iint K(s, t) f(s) f(t) \, ds \, dt$, $m^{-2} \sum_{i,j} K(\frac im, \frac jm) f(\frac im) f(\frac jm) \ge 0$ toplamlarının limitidir. Sürekli fonksiyonlar $L^2$'de yoğundur, dolayısıyla eşitsizlik bütün $f$'ler için geçerlidir. Demek ki $\lambda_k = \langle \mathcal{K} e_k, e_k \rangle \ge 0$'dır ve $\lambda_k \ne 0$'dır. $K$ düzgün sürekli olduğundan $\mathcal{K} e_k$ fonksiyonu süreklidir. Dolayısıyla $e_k = \mathcal{K} e_k/\lambda_k$'nin sürekli bir versiyonu vardır.
2. $K_n = K - \sum_{k \le n} \lambda_k e_k(s) e_k(t)$ olsun ve $\mathcal{K}_n$ onun operatörü olsun. O zaman $\langle \mathcal{K}_n f, f \rangle = \sum_{k > n} \lambda_k \langle f, e_k \rangle^2 \ge 0$'dır. $K_n(t_0, t_0) < 0$ ise $t_0$ çevresindeki kısa bir $J$ aralığı için $J \times J$ üzerinde $K_n < 0$'dır ve $f = \mathbf{1}_J$ negatif bir değer verir. Dolayısıyla $K_n(t, t) \ge 0$'dır ve sınır $n \to \infty$ iken çıkar.
3. Cauchy-Schwarz eşitsizliği gereğince
$$ \sum_{m < k \le n} \lambda_k |e_k(s) e_k(t)| \le \Big( \sum_{m < k \le n} \lambda_k e_k(s)^2 \Big)^{1/2} K(t, t)^{1/2} . $$
Birinci çarpan büyük $m$ için küçüktür ve $K(t, t)$ sınırlıdır. Dolayısıyla seri, $t$'ye göre düzgün olarak, sürekli bir $q_s(t)$ fonksiyonuna yakınsar. $f \in L^2$ olsun. O zaman $\int q_s f = \sum_k \lambda_k e_k(s) \langle f, e_k \rangle$'dir. Aynı eşitsizlik gereğince bu seri $s$'ye göre düzgün yakınsar, çünkü $\sum_k \lambda_k^2 e_k(s)^2 \le \lambda_1 K(s, s)$ ve $\sum_k \langle f, e_k \rangle^2 \le \|f\|^2$'dir. $L^2$'de toplamı $\mathcal{K} f$'dir. İkisi de $s$'ye göre süreklidir, dolayısıyla her $s$ ve $f$ için $\int q_s f = \int K(s, t) f(t) \, dt$'dir ve $q_s = K(s, \cdot)$'dir.
4. $t = s$ için $\sum_k \lambda_k e_k(s)^2$'nin kısmi toplamları süreklidir ve artarak sürekli $K(s, s)$ limitine yakınsar. Dini teoremi gereğince düzgün yakınsarlar. O zaman madde 3'ün eşitsizliği $[0, 1]^2$ üzerinde düzgün ve mutlak yakınsaklık verir.
5. Bu madde makaleyi gerektirir [@mercer1909]. Onun $K$ üzerine varsayımını burada kullanılan iki biçimle, yani noktalar üzerinden toplamlarla ve sürekli bir fonksiyonlu çift integrallerle karşılaştırın. Adım 1 ve adım 2'nin fikri, sürekli bir $K$ için bunların denk olduğunu gösterir.
:::

::: solution exr:gpr-fit
Madde 1 ve 2, $30$ başlangıç ve $1$ tohumuyla `FitMaunaLoa` fonksiyonundan elde edilen, Kısım 9.7'deki tablonun iki sütunudur. $\theta_1, \ldots, \theta_{11}$ parametreleri şunlardır:

- $195.2$, $127.4$, $2.816$, $145.8$, $1.506$, $0.6870$, $1.213$, $1$, $0.1990$, $0.1293$, $0.1975$; log-olabilirlik $-162.09$, ortalama hata $2.30$ ppm, $120$ aydan $50$'si bantta,
- $60.29$, $35.65$, $2.804$, $143.8$, $1.504$, $0.5869$, $1.057$, $1$, $0.1956$, $0.1267$, $0.1971$; log-olabilirlik $-162.27$, ortalama hata $0.98$ ppm, $120$ aydan $117$'si.

Madde 3. Kural metindeki kuraldır: en yüksek log-olabilirliği alın. Aralık 2005'e kadar $574$ ay vardır. $30$ başlangıç üç maksimumda biter. $19$ başlangıçtan ulaşılan en iyisinin log-olabilirliği $-128.22$'dir, $\theta_1 = 81.95$ ve $\theta_2 = 76.89$'dur. 2006-2015 için ortalama hatası $1.84$ ppm'dir ve $120$ aydan $94$'ü banttadır. Aralık 2015'te hata $4.63$ ppm, yarı genişlik $3.53$ ppm'dir. Dolayısıyla kural yine fazla dar olan bir bant verir.

$9$ başlangıçtan ulaşılan ikinci maksimumun log-olabilirliği $-130.16$'dır, $\theta_1 = 37.03$ ve $\theta_2 = 20.08$'dir. Ortalama hatası $-0.72$ ppm'dir ve $120$ ayın hepsi banttadır, ama Aralık 2015'teki yarı genişlik $9.84$ ppm'dir. İki testte de eğilim uzunluğu daha kısa olan maksimum daha iyi sonuç verir. Bu, yeni bir on yılda başka bir kuralı denemek için bir gerekçedir, kuralın doğru olduğunun ispatı değildir: kuralı düşündüren iki on yıl onu test edemez.
:::

::: solution exr:gpr-lean-min
Matris pozitif yarı tanımlıdır ve bu, onun kuadratik formu için eşitsizliktir.

```lean
import Mathlib.Probability.BrownianMotion.GaussianProjectiveFamily

open ProbabilityTheory

example (I : Finset NNReal) (a : I → ℝ) :
    0 ≤ a ⬝ᵥ (BrownianReal.covMatrix I).mulVec a := by
  simpa using (BrownianReal.posSemidef_covMatrix I).dotProduct_mulVec_nonneg a
```
:::
