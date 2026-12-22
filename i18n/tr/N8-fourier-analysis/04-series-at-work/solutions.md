---
title: "Çözümler"
source: content/N8-fourier-analysis/04-series-at-work/solutions.md
source_hash: "d1f0648d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fwrk-examples
1. $\frac{\pi}{3} \cot \frac{\pi}{3} = \frac{\pi}{3\sqrt3} = 0.60460$. Kenarı $s$ olan bir üçgen için $L = 3s$ ve $A = \frac{\sqrt3}{4} s^2$'dir, dolayısıyla yine $4\pi A/L^2 = \frac{\pi\sqrt3}{9} = 0.60460$ olur.
2. Üçü: $0.41421$, $0.24264$ ve $0.07107$.
3. Yalnızca $\hat f(\pm 1) = \frac12$ sıfırdan farklıdır, dolayısıyla $u(\theta, t) = e^{-t} \cos\theta$ olur.
:::

::: answer chk:fwrk-wirtinger
1. $\lVert \sin 2\theta \rVert_2^2 = \frac12$'dir ve $f' = 2 \cos 2\theta$ için $\lVert f' \rVert_2^2 = 2$'dir. Demek ki $\frac12 \le 2$'dir ve normların oranı $\frac12$'dir.
2. Ortalaması $0$ değil, $1$'dir. Gerçekten $\lVert f \rVert_2^2 = 1 + \frac12$, $\lVert f' \rVert_2^2 = \frac12$'den büyüktür.
3. $\ell = 1$ ile sabit $\frac{1}{4\pi^2}$'dir.
:::

::: answer chk:fwrk-isoperimetric
1. Yalnızca $c_{-1} = 1$ sıfırdan farklıdır, dolayısıyla $\mathcal{A}(z) = \pi \cdot (-1) \cdot 1 = -\pi$ olur. Eğri, saat yönünde dolaşılan birim çemberdir ve işaret, dolaşma yönünü kaydeder.
2. $z = (1 + \varepsilon) \cos\theta + i (1 - \varepsilon) \sin\theta$'dır ve yarı eksenler $1 + \varepsilon$ ve $1 - \varepsilon$'dur. @eq:fwrk-area, yarı eksenlerin çarpımının $\pi$ katı olan $\pi (1 - \varepsilon^2)$'yi verir.
3. $n(n - 1) \ge 0$ adımında. $0 < n < 1$ için çarpım negatif olurdu. Hiçbir tam sayı kesin olarak $0$ ile $1$ arasında değildir.
:::

::: answer chk:fwrk-weyl
1. Terimler $1$ modülünde yalnızca on değer alır: $0, 0.1, \dots, 0.9$. $[0.01, 0.1)$ aralığının uzunluğu $0.09$'dur ama hiç terim almaz, dolayısıyla oran $0$'dır.
2. @thm:fwrk-weyl-criterion teoreminin (3) koşulunu kullanın. $x_n + c$ için ortalamalar, $x_n$ için olanların, mutlak değeri $1$ olan $e^{2\pi i k c}$ ile çarpımıdır, dolayısıyla yine $0$'a yakınsar.
3. $\log_{10} 3 = 0.47712 \le 0.50515 < 0.60206 = \log_{10} 4$, dolayısıyla rakam $3$'tür. Gerçekten $2^5 = 32$'dir.
:::

::: answer chk:fwrk-heat
1. Burada $\hat f(0) = 2$ ve $\hat f(\pm 1) = \pm \frac{1}{2i}$'dir, dolayısıyla $u = 2 + e^{-t} \sin\theta$ olur. Bu, $2$ ortalamasına yakınsar.
2. $u$'nun kendisinin bir iç maksimumunda yalnızca $u_t \ge 0$ ve $u_{\theta\theta} \le 0$ olduğunu öğreniriz. İkisi de sıfır olduğunda bu, $u_t = u_{\theta\theta}$ ile uyuşur, dolayısıyla çelişki yoktur. $-\varepsilon t$ terimi $v_t - v_{\theta\theta} = -\varepsilon$'u kesin negatif yapar.
:::

::: answer chk:fwrk-heat-kernel
1. $\hat H_t(n) = e^{-n^2 t}$. @thm:fser-convolution gereğince $H_s * H_t$'nin katsayıları $e^{-n^2 s} e^{-n^2 t} = e^{-n^2 (s + t)}$'dir. İki taraf da süreklidir ve katsayıları aynıdır, dolayısıyla @thm:fser-uniqueness gereğince eşittir.
2. İspat, kuyrukta $1 - \cos\theta \ge 1 - \cos\delta$ eşitsizliğini kullanır ve $|\theta| < \delta$ üzerindeki integrali atar. İki adım da negatif olmayan bir integrand gerektirir. Ayrıca bu adımlar, @def:fejr-good-kernel tanımının istediği gibi $|H_t|$'nin kuyruğunu, yalnızca $|H_t| = H_t$ olduğu için verir.
3. $\cos 2\theta$'nın $\pm 2$'deki katsayıları $\frac12$'dir, dolayısıyla $H_t * f = e^{-4t} \cos 2\theta$ olur.
:::

::: answer chk:fwrk-nowhere
1. $N = 2$ ile @eq:fwrk-vallee-poussin gereğince $\hat T_2(n)$, $|n| \le 3$ için $1$, sonra $|n| = 4, 5, 6$ için $\frac23$, $\frac13$ ve $0$, ötesinde $0$'dır. Demek ki $T_2(0) = \sum_n \hat T_2(n) = 7 + 2 = 9$ olur. @prop:fejr-fejer-formula gereğince $F_N(0) = N + 1$'dir ve $2 F_5(0) - F_2(0) = 12 - 3 = 9$ olur.
2. $b^n < |m| < 2b^n$ olan $m$ frekanslarındaki katsayıları. $b^{n+1} \ge 2b^n$ olduğundan $g$'nin serisinin orada hiçbir frekansı yoktur. Demek ki çarpanlar yalnızca sıfır olan katsayılarla karşılaşır.
3. $C_1 (1 + b) n (ab)^{-n}$ ve $2 C_1 n (ab)^{-n}$ sınırları büyür ve çelişki vermez. N3, o zaman türevler serisinin düzgün yakınsadığını ve $W$'nin her noktada türevlenebilir olduğunu gösterir.
:::

## Çözümler

::: solution exr:fwrk-ellipse
1. $2 \cos\theta + i \sin\theta = \frac32 e^{i\theta} + \frac12 e^{-i\theta}$, dolayısıyla $c_1 = \frac32$, $c_{-1} = \frac12$'dir ve öbür katsayılar $0$'dır. O zaman $A = \pi (\frac94 - \frac14) = 2\pi$ olur.
2. $\frac{1}{2\pi} \int |z'|^2 = \frac94 + \frac14 = \frac52$. Cauchy-Schwarz eşitsizliği gereğince $L = \int |z'| \le \sqrt{2\pi} \big( \int |z'|^2 \big)^{1/2} = 2\pi \sqrt{5/2} = 9.93459$ olur. Eşitlik sabit bir hız gerektirirdi, ama $|z'|^2 = 4 \sin^2\theta + \cos^2\theta$ değişir.
3. $4\pi A/L^2 = 8\pi^2/9.68845^2 = 0.84117$'dir ve bu, @thm:fwrk-isoperimetric teoreminin söylediği gibi $1$'in altındadır.
:::

::: solution exr:fwrk-third
$e^{2\pi i k n/3}$ sayıları $n$'ye göre $3$ periyoduyla yinelenir. $3$, $k$'yi bölüyorsa bunların hepsi $1$'dir ve ortalamalar $1$'dir. Bölmüyorsa bir periyot üzerindeki toplamları, $\omega = e^{2\pi i k/3} \ne 1$ ile $1 + \omega + \omega^2 = 0$'dır, dolayısıyla $N = 3, 6, 9, \dots$ için ortalamalar $0$'dır. (3) koşulu, ancak ve ancak $k$, $3$'ün sıfırdan farklı bir katı ise bozulur. Kesir kısımları $0$, $\frac13$ ve $\frac23$'tür ve $[0.1, 0.3)$ aralığı bunların hiçbirini içermez.
:::

::: solution exr:fwrk-cos3
Yalnızca $\hat f(\pm 3) = \frac12$ sıfırdan farklıdır, dolayısıyla $u = e^{-9t} \cos 3\theta$'dır ve en büyük değeri $e^{-9t}$'dir. Bu, $t > \frac{\log 100}{9} = 0.51169$ için $0.01$'in altındadır. $\cos\theta$ için çözüm $e^{-t} \cos\theta$'dır; bunun için $t > \log 100 = 4.60517$ gerekir, bu, ilk sürenin dokuz katıdır. Hızlı dalgalar hızlı söner.
:::

::: solution exr:fwrk-digit-seven
@cor:fwrk-benford ispatındaki gibi $2^n$, ancak ve ancak $n \log_{10} 2$'nin kesir kısmı $[\log_{10} 7, \log_{10} 8)$ içindeyse $7$ ile başlar. @thm:fwrk-equidistribution gereğince oran $\log_{10} \frac87 = 0.05799$'a yakınsar. $n \ge 4$ için $2^n$, ancak ve ancak $1.2 \le y < 1.3$ ile $2^n = y \cdot 10^m$ ise $12$ ile başlar. Bu, kesir kısmı $[\log_{10} 1.2, \log_{10} 1.3)$ içinde olduğunda gerçekleşir ve limit $\log_{10} \frac{13}{12} = 0.03476$'dır.
:::

::: solution exr:fwrk-deltoid
1. $c_1 = 2$ ve $c_{-2} = 1$, dolayısıyla $A = \pi (1 \cdot 4 + (-2) \cdot 1) = 2\pi$ olur.
2. $z' = 2i (e^{i\theta} - e^{-2i\theta}) = 2i e^{-i\theta/2} (e^{3i\theta/2} - e^{-3i\theta/2}) = -4 e^{-i\theta/2} \sin \frac{3\theta}{2}$, dolayısıyla $|z'| = 4 |\sin \frac{3\theta}{2}|$ olur. $|\sin \frac{3\theta}{2}|$ fonksiyonunun periyodu $\frac{2\pi}{3}$'tür ve bir periyot üzerindeki integrali $\frac23 \int_0^\pi \sin u \, du = \frac43$'tür. Demek ki $L = 4 \cdot 3 \cdot \frac43 = 16$ olur.
3. $4\pi A/L^2 = 8\pi^2/256 = \frac{\pi^2}{32} = 0.30843$. İspat, $\gamma$ yay uzunluğu parametrizasyonunun $C^1$ sınıfından olması için sıfırdan farklı hız vektörünü gerektirir. Bir sivri uçta birim teğet ters döner, dolayısıyla burada $\gamma$ yalnızca sürekli ve parçalı $C^1$'dir. Bu yeter. @prop:fwrk-area ve @eq:fwrk-deficit ispatları, alan için N2'deki Green teoremiyle (@thm:green-general), sürekli ve parçalı $C^1$ olan $z$ için geçerlidir.
:::

::: solution exr:fwrk-wirtinger-neumann
$[-\pi, \pi]$ üzerinde $F(x) = f(|x|)$ koyun ve $2\pi$ periyoduyla genişletin. İki yarı $0$'da uyuşur ve $\pm\pi$'deki değerlerin ikisi de $f(\pi)$'dir. Demek ki $F$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$'dir; $0$'da ve $\pi$'de birer köşesi olabilir. Ortalaması $\frac1\pi \int_0^\pi f = 0$'dır. $F^2$ ve $(F')^2$'nin $[-\pi, \pi]$ üzerindeki integralleri, $f^2$ ve $(f')^2$'nin $[0, \pi]$ üzerindeki integrallerinin iki katıdır ve @thm:fwrk-wirtinger eşitsizliği verir. Eşitlik durumunda $F = a \cos x + b \sin x$'tir ve $F$ çifttir, dolayısıyla $b = 0$ ve $f = a \cos x$ olur. Uçlarda sıfır koşuluyla da sabit $1$'dir, ama ekstremal fonksiyon $\sin x$'tir. $[0, \pi]$ üzerinde $\cos nx$ fonksiyonları $f'(0) = f'(\pi) = 0$ koşulları için özfonksiyonlardır ve ortalama koşulu $\cos 0x$'i dışarıda bırakır.
:::

::: solution exr:fwrk-squares
1. $x_n = n^2 \alpha$ ve $h \ge 1$ olsun. O zaman $x_{n+h} - x_n = 2h\alpha \, n + h^2 \alpha$ olur. $2h\alpha$ sayısı irrasyoneldir, dolayısıyla @thm:fwrk-equidistribution gereğince $2h\alpha \, n$, $1$ modülünde düzgün dağılımlıdır. @chk:fwrk-weyl içindeki 2. madde gereğince, onun $h^2 \alpha$ kadar kaydırılmışı da öyledir. Van der Corput teoremi iddiayı verir.
2. $P(d)$ şunu söylesin: başkatsayısı irrasyonel olan $d$ dereceli her gerçek $p$ polinomu için $p(n)$, $1$ modülünde düzgün dağılımlıdır. Başlangıç durumu $d = 1$: $p(n) = \alpha n + \beta$, 1. maddedeki gibi, @thm:fwrk-equidistribution ve @chk:fwrk-weyl içindeki 2. madde gereğince düzgün dağılımlıdır. Adım: $P(d)$'yi varsayın ve $p$'nin derecesi $d + 1$, başkatsayısı $\alpha$ olsun. $h \ge 1$ için $p(n + h) - p(n)$, $n$'ye göre, derecesi $d$ ve başkatsayısı $(d + 1) h \alpha$ olan bir polinomdur; bu başkatsayı irrasyoneldir. $P(d)$ gereğince bu farklar düzgün dağılımlıdır ve van der Corput teoremi $P(d + 1)$'i verir.
:::

::: solution exr:fwrk-log
$\log n$'nin kesir kısmı, ancak ve ancak bir $j \ge 0$ tam sayısı için $e^j \le n < e^{j + 1/2}$ ise $[0, \frac12)$ içindedir. Bu aralık, $|r_j| \le 1$ olmak üzere $e^{j + 1/2} - e^j + r_j$ tam sayı içerir.

1. $N = \lfloor e^M \rfloor$ için, $N < e^M$ olduğundan $j = 0, \dots, M - 1$ aralıkları sayılır. Demek ki $c(N) = (\sqrt e - 1) \frac{e^M - 1}{e - 1} + O(M)$ ve $N = e^M + O(1)$ olur. Böylece $c(N)/N \to \frac{\sqrt e - 1}{e - 1} = \frac{1}{1 + \sqrt e} = 0.37754$ olur.
2. $N = \lfloor e^{M + 1/2} \rfloor$ için $j = 0, \dots, M$ aralıkları sayılır; sonuncusu bir $O(1)$ hatası farkıyla sayılır. Demek ki $c(N) = (\sqrt e - 1) \frac{e^{M+1} - 1}{e - 1} + O(M)$ ve $c(N)/N \to \frac{(\sqrt e - 1) \sqrt e}{e - 1} = \frac{\sqrt e}{1 + \sqrt e} = 0.62246$ olur. İki limit farklıdır, dolayısıyla $c(N)/N$'nin limiti yoktur, özellikle limiti $\frac12$ değildir.
:::

::: solution exr:fwrk-energy
1. @thm:fser-convolution gereğince $u(\cdot, t)$'nin katsayıları $e^{-n^2 t} \hat f(n)$'dir. Parseval özdeşliği gereğince $\lVert u(\cdot, t) - \hat f(0) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 t} |\hat f(n)|^2 \le e^{-2t} \sum_{n \ne 0} |\hat f(n)|^2 = e^{-2t} \lVert f - \hat f(0) \rVert_2^2$ olur.
2. $\lVert u(\cdot, t) \rVert_2^2 = \sum_n e^{-2n^2 t} |\hat f(n)|^2$. $t \ge t_0 > 0$ için $-2n^2 e^{-2n^2 t} |\hat f(n)|^2$ türevleri, toplanabilir olan $2n^2 e^{-2n^2 t_0} \lVert f \rVert_2^2$ ile sınırlıdır. Demek ki @thm:weierstrass-m-test gereğince türevler serisi düzgün yakınsar, @thm:uniform-limit-derivative terim terim türev almaya izin verir ve türev $-2 \sum n^2 e^{-2n^2 t} |\hat f(n)|^2 = -2 \lVert u_\theta \rVert_2^2$'dir. $v = u - \hat f(0)$ olsun. Ortalaması $0$'dır ve $v_\theta = u_\theta$'dır; ayrıca $\lVert v \rVert_2^2 = \lVert u \rVert_2^2 - |\hat f(0)|^2$'dir. Wirtinger eşitsizliği $\frac{d}{dt} \lVert v \rVert_2^2 = -2 \lVert v_\theta \rVert_2^2 \le -2 \lVert v \rVert_2^2$ verir. Demek ki $e^{2t} \lVert v(\cdot, t) \rVert_2^2$, $(0, \infty)$ üzerinde azalır. $s \to 0$ iken monoton yakınsaklık gereğince $\lVert v(\cdot, s) \rVert_2^2 = \sum_{n \ne 0} e^{-2n^2 s} |\hat f(n)|^2 \to \lVert f - \hat f(0) \rVert_2^2$ olur ve bu 1. maddeyi verir.
:::

::: solution exr:fwrk-block
@thm:fwrk-nowhere teoreminin ispatı her $n \ge 0$ için $T_{b^n - 1} * g = s_n$ olduğunu gösterir. $n \ge 1$ için fark $s_n - s_{n-1} = a^n \cos(b^n \theta)$'dır. Genel olarak, evrişim terim terim alınınca $T_N * g = \sum_k a^k \hat T_N(b^k) \cos(b^k \theta)$ olur. @eq:fwrk-vallee-poussin gereğince $\hat T_N(b^k)$, $b^k \le N + 1$ için $1$'dir, $b^k \ge 2N + 2$ için $0$'dır ve $N + 1 < b^k < 2N + 2$ için kesin olarak $0$ ile $1$ arasındadır. $b$'nin hiçbir kuvveti $(N + 1, 2N + 2)$ içinde değilse, $b^m \le N + 1 < b^{m+1}$ ile $T_N * g = s_m$ olur. $b^k$ orada ise $T_N * g$'nin $b^k$'deki katsayısı $\frac12 a^k \hat T_N(b^k)$'dir. Bu, ne $0$ ne de $\frac12 a^k$'dir, dolayısıyla @thm:fser-uniqueness gereğince $T_N * g$ bir kısmi toplam değildir.
:::

::: solution exr:fwrk-discrete-wirtinger
1. $\omega = e^{2\pi i/n}$ ve $m = 0, \dots, n - 1$ için $X_m = \sum_{k} x_k \omega^{-km}$ olsun. Ayrık Parseval özdeşliği $\sum_k |x_k|^2 = \frac1n \sum_m |X_m|^2$ der ve $X_0 = \sum_k x_k = 0$'dır. $y_k = x_{k+1} - x_k$ farkları için $Y_m = (\omega^m - 1) X_m$ ve $|\omega^m - 1|^2 = 4 \sin^2 \frac{\pi m}{n}$'dir. $1 \le m \le n - 1$ için bu en az $4 \sin^2 \frac{\pi}{n}$'dir, dolayısıyla $\sum_k y_k^2 = \frac1n \sum_{m \ge 1} 4 \sin^2 \frac{\pi m}{n} |X_m|^2 \ge 4 \sin^2 \frac{\pi}{n} \sum_k x_k^2$ olur. Eşitlik, ancak ve ancak $m \ne 1, n - 1$ için $X_m = 0$, yani $x_k = a \cos \frac{2\pi k}{n} + b \sin \frac{2\pi k}{n}$ ise sağlanır.
2. $h = \frac{2\pi}{n}$ koyun ve $x_k$'lerin, $f$'nin $0$ olan ortalamasına yakınsayan $\bar x$ ortalamasını çıkarın. O zaman $\sum (x_{k+1} - x_k)^2$, $h \int f'^2$'ye; $4 \sin^2 \frac{\pi}{n} \sum (x_k - \bar x)^2$ ise $h^2 \cdot \frac1h \int f^2$'ye yakındır. $h$'ye bölün ve $n \to \infty$ alın: $4 \sin^2(\pi/n)/h^2 \to 1$ olduğundan $\int f'^2 \ge \int f^2$ olur.
:::

::: solution exr:fwrk-stability
1. Bir $n \ge 2$ tam sayısı için $n(n - 1) \ge 2 \cdot 1$ olur. $n \le -1$ için $n(n - 1) = |n| (|n| + 1) \ge 2$ olur. @eq:fwrk-deficit gereğince $\sum_{n \ne 0, 1} |c_n|^2 \le \frac12 \sum_n (n^2 - n) |c_n|^2 = \frac{L^2 - 4\pi A}{8\pi^2}$'dir.
2. $\frac{1}{n(n - 1)} = \frac{1}{n - 1} - \frac1n$'dir ve $n \ge 2$ üzerinden toplam teleskopik olarak $1$'e iner. $n = -m \le -1$ için $\frac{1}{n(n - 1)} = \frac{1}{m(m + 1)}$'dir ve $m \ge 1$ üzerinden toplam da $1$'dir.
3. Cauchy-Schwarz eşitsizliği ile 1. ve 2. maddeler gereğince
$$ \sum_{n \ne 0, 1} |c_n| \le \Big( \sum_{n \ne 0, 1} (n^2 - n) |c_n|^2 \Big)^{1/2} \Big( \sum_{n \ne 0, 1} \frac{1}{n^2 - n} \Big)^{1/2} = \Big( \frac{L^2 - 4\pi A}{4\pi^2} \Big)^{1/2} \sqrt2 . $$
Demek ki $z$'nin katsayıları toplanabilirdir ve @thm:fser-absolute-convergence gereğince $z$ kendi serisinin toplamıdır. Böylece $|z(\theta) - c_0 - c_1 e^{i\theta}| \le \sum_{n \ne 0, 1} |c_n| \le \frac{1}{2\pi} \sqrt{2 (L^2 - 4\pi A)}$ olur.
:::

::: solution exr:fwrk-two-dimensions
1. @thm:fwrk-weyl-criterion ispatı buraya taşınır. Düzgün süreklilik ve bir kutu ızgarası üzerindeki basamak fonksiyonlarıyla, kutular için olan koşuldan, her değişkende periyodu $1$ olan sürekli fonksiyonlar için olan koşul çıkar. Sürekli fonksiyonlar için olandan dalgalar için olan çıkar. Dalgalardan sürekli fonksiyonlara geçmek için: $K_N(x, y) = F_N(2\pi x) F_N(2\pi y)$ çarpımları negatif değildir, $[0, 1)^2$ üzerindeki ortalamaları $1$'dir ve $(0, 0)$'ın bir komşuluğunun dışındaki kütleleri $0$'a yakınsar. Demek ki @thm:fejr-good-kernel ispatındaki gibi $K_N * f \to f$ düzgün yakınsar ve $K_N * f$ iki değişkenli bir trigonometrik polinomdur. Sürekli fonksiyonlardan kutulara geçmek için, $[a, b) \times [c, d)$'nin gösterge fonksiyonunu, ispattaki tek değişkenli ve hepsi $[0, 1]$ içinde değer alan fonksiyonların $g_-(x) h_-(y)$ ve $g_+(x) h_+(y)$ çarpımları arasında sıkıştırın.
2. $(k, l) \ne (0, 0)$ ise $k\alpha + l\beta$ irrasyoneldir, çünkü öyle olmasaydı $1$, $\alpha$, $\beta$ bağımlı olurdu. $e^{2\pi i n (k\alpha + l\beta)}$'lerin ortalamaları geometriktir ve @eq:fwrk-geometric gereğince $0$'a yakınsar.
3. $k = 1$ ve $l = -1$ ile $n\sqrt2 - n(\sqrt2 + 1) = -n$ bir tam sayıdır, dolayısıyla her terim $1$'dir ve ortalamalar $1$'dir. Noktalar, $1$ modülünde $y = x$ doğrusu üzerindedir.
:::

::: solution exr:fwrk-backward
1. $-u_{\theta\theta}$'nın katsayıları $n^2 a_n$ olduğundan, $u(\cdot, t)$'nin $a_n(t)$ katsayıları $a_n' = n^2 a_n$ denklemini sağlamalıdır. $a_n(0) = \hat f(n)$ ile bu, $a_n(t) = e^{n^2 t} \hat f(n)$ verir.
2. $|f_N| \le \frac1N$, dolayısıyla $f_N \to 0$ düzgün yakınsar. Geri yönlü çözüm $\frac1N e^{N^2 t} \cos N\theta$'dır ve $t = 1$'deki en büyük değeri $\frac1N e^{N^2}$'dir. Verilerdeki küçük değişiklikler, çözümde çok büyük değişikliklere yol açar.
3. $g = u(\cdot, T)$ olsun. 1. madde gereğince $\hat g(n) = e^{n^2 T} \hat f(n)$ ve Bessel eşitsizliği gereğince $|\hat g(n)| \le \lVert g \rVert_2$ olur. Demek ki $|\hat f(n)| \le \lVert g \rVert_2 e^{-n^2 T}$ olur. O zaman her $k$ için $\sum |n|^k |\hat f(n)| < \infty$ olur. Demek ki sürekli bir başlangıç sıcaklığı olan $f$, @thm:fser-absolute-convergence gereğince kendi serisinin toplamıdır ve @thm:uniform-limit-derivative gereğince serinin terim terim türevi istenildiği kadar çok kez alınabilir. $|\theta|$ için, tek sayı olan $n$'lerdeki $-\frac{2}{\pi n^2}$ katsayıları $O(e^{-n^2 T})$ değildir ve gerçekten $|\theta|$'nın $0$'da türevi yoktur.
:::

::: solution exr:fwrk-weyl-differencing
1. $\big| \sum_n u_n \big|^2 = \sum_{n, m} u_n \overline{u_m}$ biçiminde açın. $n = m$ olan terimler $\sum |u_n|^2 \le N$ verir. $n - m = h \ne 0$ olan terimler $\sum_{h=1}^{N-1} 2 \operatorname{Re} \sum_{m=1}^{N-h} u_{m+h} \overline{u_m}$ verir ve her gerçek kısım en çok mutlak değer kadardır.
2. $r = e^{4\pi i k h \alpha}$ ile $u_{n+h} \overline{u_n} = e^{2\pi i k ((n + h)^2 - n^2) \alpha} = e^{2\pi i k h^2 \alpha} r^n$ olur. İç toplamın, mutlak değeri $1$ olan en çok $N$ terimi vardır. $r \ne 1$ olduğundan toplam en çok $\frac{2}{|1 - r|} = \frac{1}{|\sin 2\pi k h \alpha|}$'dır.
3. $0 < \delta \le 1$ ve $c = \frac1\pi \arcsin \delta$ olsun. O zaman $|\sin 2\pi k h \alpha| < \delta$ olması, uç noktalar farkıyla, ancak ve ancak $2kh\alpha$'nın kesir kısmı $[0, c) \cup (1 - c, 1)$ içindeyse gerçekleşir. İrrasyonel $2k\alpha$ için @thm:fwrk-equidistribution gereğince, böyle $h \le N$ sayılarının oranı $2c$'ye yakınsar ve $2c$, $\delta$ ile birlikte $0$'a yakınsar. Kötü $h$'leri $N$ ile, öbürlerini $\frac1\delta$ ile sınırlayın. 1. madde $\frac{1}{N^2} \big| \sum_{n \le N} u_n \big|^2 \le \frac1N + 2 \cdot \frac{\#\{\text{kötü } h\}}{N} + \frac{2}{N\delta}$ verir. Üst limit her $\delta$ için en çok $4c$'dir, dolayısıyla ortalamalar $0$'a yakınsar ve @thm:fwrk-weyl-criterion uygulanır.
:::

::: solution exr:fwrk-hurwitz
1. Hız $\frac{L}{2\pi}$'dir, dolayısıyla $\frac{1}{2\pi} \int (x'^2 + y'^2) = \frac{L^2}{4\pi^2}$ olur. Gerçek seriler için Parseval özdeşliği $\frac{1}{2\pi} \int x'^2 = \frac12 \sum n^2 (a_n^2 + b_n^2)$ ve $y'$ için aynısını verir. Alan için, @prop:area-line-integral gereğince $A = \int x y' \, d\theta$'dır. $y'$ fonksiyonunda $\cos n\theta$'nın katsayıları $n d_n$, $\sin n\theta$'nın katsayıları $-n c_n$'dir ve kutuplanmış özdeşlik $\frac{1}{2\pi} \int x y' = \frac12 \sum n (a_n d_n - b_n c_n)$ verir.
2. Sağ tarafı açın. Kareler $n^2 (a_n^2 + b_n^2) - 2n (a_n d_n - b_n c_n) + c_n^2 + d_n^2$ verir ve son terim $(n^2 - 1)(c_n^2 + d_n^2)$ ekler. Toplam $n^2 (a_n^2 + b_n^2 + c_n^2 + d_n^2) - 2n (a_n d_n - b_n c_n)$'dir ve 1. madde $L^2 - 4\pi A$ verir.
3. Eşitlik, $n \ge 2$ için $c_n = d_n = 0$, sonra $n \ge 2$ için $a_n = b_n = 0$, ayrıca $d_1 = a_1$, $c_1 = -b_1$ olmasını zorunlu kılar. O zaman $x = \frac{a_0}{2} + a_1 \cos\theta + b_1 \sin\theta$ ve $y = \frac{c_0}{2} - b_1 \cos\theta + a_1 \sin\theta$ olur; bu bir çemberdir. @eq:fwrk-deficit içinde aynı koşullar $n \ne 0, 1$ için $c_n = 0$ biçimindedir. Karmaşık biçim her $n$ için bir terim, gerçek biçim üç kare gerektirir.
:::

::: solution exr:fwrk-counts-compute
1. Bulunan sayılar $501$ ve $500\,002$'dir. Kısım 4.4'teki tam sayı testi, $\lfloor 2n\sqrt2 \rfloor = \lfloor \sqrt{8n^2} \rfloor$ çift sayı olan $n$'leri kesin bir tam sayı karekökü ile sayar ve aynı sayıları verir.
2. Sapmalar $0.0147186$, $0.0016944$, $0.000264698$, $3.17697 \cdot 10^{-5}$ ve $3.76123 \cdot 10^{-6}$'dır. $N D_N / \log N$ değerleri $0.3196$, $0.2453$, $0.2874$, $0.2759$ ve $0.2722$'dir. Bunlar sınırlı kalır: sürekli kesri $[1; 2, 2, \dots]$ olan $\sqrt2$ için sapma $\log N / N$ mertebesindedir [@kuipers1974, Bölüm 2].
:::

::: solution exr:fwrk-lean
Mathlib'in lemması $f$'nin katsayısını $f(b) - f(a)$ sınır terimiyle verir. $f(b) = f(a)$ varsayımı bu terimi kaldırır ve `field_simp`, $n \ne 0$ ve $\pi \ne 0$'ı kullanarak paydaları temizler.

```lean
import Mathlib.Analysis.Fourier.AddCircle

open Complex Real Set MeasureTheory
open scoped Interval

example {a b : ℝ} (hab : a < b) {f f' : ℝ → ℂ} {n : ℤ} (hn : n ≠ 0)
    (hf : ∀ x, x ∈ [[a, b]] → HasDerivAt f (f' x) x)
    (hf' : IntervalIntegrable f' volume a b) (hper : f b = f a) :
    fourierCoeffOn hab f n = (b - a) / (2 * π * I * n) * fourierCoeffOn hab f' n := by
  have hn' : (n : ℂ) ≠ 0 := Int.cast_ne_zero.mpr hn
  have hpi : (π : ℂ) ≠ 0 := ofReal_ne_zero.mpr pi_ne_zero
  rw [fourierCoeffOn_of_hasDerivAt hab hn hf hf', hper, sub_self, mul_zero, zero_sub]
  field_simp
```

$b - a = 2\pi$ için çarpan $\frac{1}{in}$'dir; bu, $\widehat{f'}(n) = in \hat f(n)$ kuralının $\hat f(n)$ için çözülmüş hâlidir. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
