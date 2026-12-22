---
title: "Çözümler"
source: content/C6-signal-processing/07-wavelets/solutions.md
source_hash: "73e61f7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wvlt-opening
1. $8 \cdot 7 = 56$.
2. $J$, her adımda en çok bir tane.
3. $j < 0$ ve $k = 0$ olanlar. O zaman $\mathbf{1}_{[0, 1)}$, $\psi_{j, 0}$'ın aralığının sol yarısındadır ve katsayı $2^{j/2}$'dir. Karelerin toplamı $\frac12 + \frac14 + \dots = 1 = \lVert f \rVert^2$'dir.
:::

::: answer chk:wvlt-mra
1. $j \ge 2$ için.
2. $|\omega| < \frac\pi2$ için $m_0(\omega) = 1$ ve $\frac\pi2 < |\omega| \le \pi$ için $0$'dır. Demek ki $h[n] = \sqrt2 \cdot \frac{1}{2\pi} \int_{-\pi/2}^{\pi/2} e^{in\omega} \, d\omega = \frac{1}{\sqrt2} \operatorname{sinc} \frac n2$'dir.
3. Evet: karelerin toplamı $1$'dir ve $h[0] h[2] + h[1] h[3] = \frac14 - \frac14 = 0$'dır. Ama katsayıların toplamı $1$'dir, dolayısıyla $\hat\varphi(0) \ne 0$ olan hiçbir ölçekleme fonksiyonu ona ait değildir.
:::

::: answer chk:wvlt-basis
1. $-2 \le n \le 1$ için $g[n]$. $\varphi(2x - n)$ fonksiyonları $[\frac n2, \frac{n + 3}{2}]$ üzerinde yaşar, dolayısıyla $\psi$, $[-1, 2]$ üzerinde yaşar.
2. $\int \psi = \hat\psi(0) = m_1(0) \, \hat\varphi(0)$'dır ve @eq:wvlt-sum gereğince $m_1(0) = -\overline{m_0(\pi)} = 0$'dır.
3. $4 < |\xi| \le 8$.
:::

::: answer chk:wvlt-fast
1. $4LN = 4 \cdot 8 \cdot 1024 = 32\,768$'den az.
2. $a[k] = h[-2k]$'dir, dolayısıyla $a[0] = h[0] = 0.4830$ ve $a[-1] = h[2] = 0.2241$'dir. $d[k] = g[-2k]$'dir, dolayısıyla $d[0] = g[0] = 0.8365$ ve $d[1] = g[-2] = -0.1294$'tür. Öbürlerinin hepsi $0$'dır.
3. $\tilde h$'nin tek bir katsayısı, $\tilde h[0] = 1$, $\tilde g$'nin de tek bir katsayısı, $\tilde g[1] = 1$ vardır. Dönüş yolu aynı filtreleri kullanır: $h[0] = 1$ ve $g[1] = 1$.
:::

::: answer chk:wvlt-cascade
1. Kutu inceltme denklemini sağlar ve dönüşümü süreklidir, $0$'daki değeri $1$'dir. Demek ki @eq:wvlt-iterate gereğince çarpım $\hat{\mathbf{1}}_{[0, 1)}(\xi) = \frac{1 - e^{-2\pi i\xi}}{2\pi i\xi}$'dir.
2. $\varphi$, $[0, 5]$ üzerinde. $g[n]$ katsayıları $-4 \le n \le 1$'e aittir, dolayısıyla $\psi$, $[-2, 3]$ üzerinde yaşar.
3. $(1, 0, 0, 1)$ listesini, yani $[0, \frac12)$ ve $[\frac32, 2)$ üzerinde $1$ değerini.
:::

::: answer chk:wvlt-moments
1. İki. @eq:wvlt-factor içindeki $m_0$'ın $r$ çarpanı $\pi$'de $0$ değildir, dolayısıyla sıfırın mertebesi tam $2$'dir.
2. İki moment nedeniyle burada $\alpha = 2$'dir. Çarpan $2^{-5/2} = 0.177$'dir.
3. $\psi$, uzunluğu $7$ olan bir aralık üzerinde yaşadığından en çok $7$.
:::

::: answer chk:wvlt-daubechies
1. $B_3(y) = 1 + 3y + 6y^2$. $y = \frac12$'de bu $4$'tür ve $\frac18 \cdot 4 + \frac18 \cdot 4 = 1$'dir.
2. $10$ katsayı; o zaman $\psi$, uzunluğu $9$ olan bir aralık üzerinde yaşar.
3. $m_0$'ının $\pi$'deki sıfırının mertebesi $1$'dir. 2\. madde, $2p$ katsayılı iyi bir filtrenin var olduğunu söyler. Her filtrenin iyi olduğunu söylemez.
:::

::: answer chk:wvlt-lifting
1. $M = 1$ için. Hayır: iki yerin toplamı $M$'dir ve ispat gereğince aralarındaki uzaklık tek sayıdır, dolayısıyla $M$ tek sayıdır.
2. $d = o - e$ ve $s = \frac12 (e + o)$. Bu, başka çarpanlarla Haar dönüşümüdür.
3. Düzeltmeler $\lfloor \frac64 \rfloor = 1$ ve $\lfloor \frac44 \rfloor = 1$'dir, dolayısıyla çift numaralı örnekler $3$ ve $4$'tür. Kestirimler $\lfloor \frac72 \rfloor = 3$ ve $4$'tür, dolayısıyla $x = (3, 5, 4, 4)$'tür.
:::

::: answer chk:wvlt-image
1. İkinci ve üçüncü, çünkü ikisinin de $\psi_{j, k}(x)$ çarpanı vardır.
2. $\frac{N}{64}$.
:::

## Çözümler

::: solution exr:wvlt-haar-four
İlk adım $a = \frac{1}{\sqrt2} (8, 6)$ ve $d = \frac{1}{\sqrt2} (-4, 4) = (-2\sqrt2, 2\sqrt2)$ verir. İkincisi $\frac{8 + 6}{2} = 7$ ortalamasını ve $\frac{8 - 6}{2} = 1$ farkını verir. Enerjiler $49 + 1 + 8 + 8 = 66 = 4 + 36 + 25 + 1$'dir.
:::

::: solution exr:wvlt-rebuild
İlk adımın ortalamaları $\frac{6 - 2}{\sqrt2} = 2\sqrt2$ ve $\frac{6 + 2}{\sqrt2} = 4\sqrt2$'dir. $\sqrt2$ ve $0$ farklarıyla kayıt $(2 + 1, 2 - 1, 4, 4) = (3, 1, 4, 4)$'tür. Enerjisi $42 = 36 + 4 + 2$'dir.
:::

::: solution exr:wvlt-count
$\int \psi = 0$ olduğundan, $x_0$ sıçraması $\psi_{j, k}$'nin desteğinin içinde değilse katsayı $0$'dır. $\psi$'nin desteğinin uzunluğu $L - 1$'dir, dolayısıyla $2^j x_0 - k$, uzunluğu $L - 1$ olan bir açık aralıkta olmalıdır. Bu, en çok $L - 1$ tane $k$ tam sayısı için geçerlidir. Demek ki en çok $10(L - 1)$ katsayı vardır; bunlar $10$, $30$ ve $70$'tir.
:::

::: solution exr:wvlt-haar-step
Bir çift için $\frac{(u + v)^2}{2} + \frac{(u - v)^2}{2} = u^2 + v^2$'dir ve $|\cdot|^2$ ile aynısı karmaşık sayılar için geçerlidir. Bütün çiftler üzerinden toplam enerjiyi verir. @eq:wvlt-haar-step içindeki iki formülün toplamı ve farkı @eq:wvlt-haar-back formüllerini verir. Demek ki doğrusal dönüşüm normu korur ve birebirdir. Örtendir: verilen $a, d \in \ell^2(\mathbb{Z})$ için $x$'i @eq:wvlt-haar-back ile tanımlayın. O zaman aynı özdeşlik gereğince $x \in \ell^2(\mathbb{Z})$'dir ve @eq:wvlt-haar-step onu $(a, d)$'ye gönderir.
:::

::: solution exr:wvlt-haar-error
$f$'nin ortalama değerinin $m$ olduğu, $\delta = 2^{-j}$ uzunluğundaki bir $I$ aralığında şu geçerlidir:
$$ \int_I |f - m|^2 = \frac{1}{2\delta} \int_I \int_I |f(x) - f(y)|^2 \, dx \, dy \le \frac{K^2}{2\delta} \int_I \int_I |x - y|^2 \, dx \, dy = \frac{K^2}{2\delta} \cdot \frac{\delta^4}{6} = \frac{K^2 \delta^3}{12} . $$
$\frac1\delta$ aralık vardır, dolayısıyla toplam en çok $\frac{K^2 \delta^2}{12}$'dir. $f(x) = Kx$ için eşitsizlik bir eşitliktir. $\frac13$'teki sıçrama için hatanın karesi, $i \ge j$ ölçeklerindeki karelerin toplamıdır, bu da $\frac19 \cdot 2 \cdot 2^{-j}$'dir. Demek ki hata $\frac{\sqrt2}{3} \, 2^{-j/2}$'dir. Tek bir sıçrama, hatanın yalnızca $2^{-j}$'nin karekökü gibi azalmasına yol açar.
:::

::: solution exr:wvlt-spline
Dönüşüm, kutunun dönüşümünün üçüncü kuvvetidir, dolayısıyla $\hat\varphi(\xi) = \big( \frac{1 + e^{-i\pi\xi}}{2} \big)^3 \hat\varphi(\frac\xi2)$ ve $m_0(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^3$'tür. $\pi$'deki sıfırın mertebesi $3$'tür. Filtre $h = \frac{\sqrt2}{8} (1, 3, 3, 1)$'dir ve şu geçerlidir:
$$ \varphi(x) = \tfrac14 \big( \varphi(2x) + 3 \varphi(2x - 1) + 3 \varphi(2x - 2) + \varphi(2x - 3) \big) . $$
Ötelemeler ortonormal değildir, çünkü $\cos^6 \frac\omega2 + \sin^6 \frac\omega2 = 1 - \frac34 \sin^2 \omega$ bazı $\omega$'lar için $1$ değildir.
:::

::: solution exr:wvlt-orthogonal-hat
Burada $F(\xi) = \frac13 (2 + \cos 2\pi\xi)$ pozitiftir ve periyodu $1$'dir. Demek ki
$$ \hat\varphi_\perp(\xi) = \frac{m_0(\pi\xi) \, \hat\varphi(\xi/2)}{\sqrt{F(\xi)}} = m_0(\pi\xi) \, \sqrt{\frac{F(\xi/2)}{F(\xi)}} \, \hat\varphi_\perp\big( \tfrac\xi2 \big) . $$
$\omega = \pi\xi$ ile yeni fonksiyon $m_\perp(\omega) = \big( \frac{1 + e^{-i\omega}}{2} \big)^2 \sqrt{\frac{2 + \cos \omega}{2 + \cos 2\omega}}$'dır. Pürüzsüzdür ve periyodu $2\pi$'dir, dolayısıyla Fourier katsayıları $\ell^2(\mathbb{Z})$'de bir filtre verir. $c = \cos \omega$ ve $2 + \cos 2\omega = 1 + 2c^2$ ile şu geçerlidir:
$$ |m_\perp(\omega)|^2 + |m_\perp(\omega + \pi)|^2 = \frac{(1 + c)^2 (2 + c) + (1 - c)^2 (2 - c)}{4 (1 + 2c^2)} = \frac{4 + 8c^2}{4 + 8c^2} = 1 . $$
:::

::: solution exr:wvlt-check-four
Katsayıların toplamı $\frac{8}{4\sqrt2} = \sqrt2$'dir. Dört parantezin kareleri $4 + 2\sqrt3$, $12 + 6\sqrt3$, $12 - 6\sqrt3$ ve $4 - 2\sqrt3$, toplamları $32$'dir ve $(4\sqrt2)^2 = 32$'dir. $k = 1$ için parantezler $(1 + \sqrt3)(3 - \sqrt3) + (3 + \sqrt3)(1 - \sqrt3) = 2\sqrt3 - 2\sqrt3 = 0$ verir. Daha büyük $k$ için filtre ile kopyası karşılaşmaz. Ayrıca $4\sqrt2 \, g$'nin $n = -2, -1, 0, 1$'deki değerleri $1 - \sqrt3$, $-3 + \sqrt3$, $3 + \sqrt3$, $-1 - \sqrt3$'tür. Toplamları $0$'dır ve şu geçerlidir:
$$ -2 (1 - \sqrt3) - (-3 + \sqrt3) + (-1 - \sqrt3) = 0 . $$
Bir $x[n] = \alpha n + \beta$ rampasında $d[k] = \sum_n g[n] \, (\alpha n + 2\alpha k + \beta) = 0$ elde ederiz.
:::

::: solution exr:wvlt-lifting
$e$ ve $o$ yarılarıyla $x$ verilmiş olsun ve $d = o - P(e)$ ve $s = e + U(d)$ olsun. O zaman $s - U(d) = e$ ve $d + P(e) = o$'dur. Demek ki @eq:wvlt-lifting-back $x$'i geri verir ve dönüşüm birebirdir. Herhangi bir $(s, d)$ çifti için $e = s - U(d)$'yi, sonra $o = d + P(e)$'yi tanımlayın ve $x$, yarıları bunlar olan dizi olsun. O zaman $o - P(e) = d$ ve $e + U(d) = s$'dir, dolayısıyla dönüşüm örtendir. Burada $P$ ve $U$ hakkında, dönüşüm olmalarından başka hiçbir şey kullanılmaz. Tam sayıları tam sayılara gönderiyorlarsa iki yöndeki bütün diziler tam sayılardan oluşur.
:::

::: solution exr:wvlt-lifting-filters
Ayrıntıların katsayıları $v[0] = -\frac12$, $v[1] = 1$, $v[2] = -\frac12$'dir. $s[k]$'de $x[2k]$ örneğinin çarpanı $1 - \frac18 - \frac18 = \frac34$, $x[2k \pm 1]$ örneklerininki $\frac14$, $x[2k \pm 2]$'ninki $-\frac18$'dir. Demek ki $-2 \le n \le 2$ için $u = (-\frac18, \frac14, \frac34, \frac14, -\frac18)$'dir. $x[n] = \alpha n + \beta$ için $x[2k + 1]$'in iki komşusunun ortalaması $x[2k + 1]$'dir, dolayısıyla $d = 0$'dır. O zaman @eq:wvlt-lifting-five-three, $s[k] = x[2k]$ verir.
:::

::: solution exr:wvlt-symmetric
1. $h[N_1]$ ve $h[N_2]$ sıfırdan farklı ilk ve son katsayı olsun. Simetri gereğince $N_1 + N_2 = M$ ve $h[N_1] = h[N_2]$'dir. $N_1 = N_2$ ise biricik katsayı $\sqrt2$'dir ve bu, $\sum_n h[n]^2 = 1$ ile çelişir. $N_2 - N_1 = 2k > 0$ ise bu $k$ için @eq:wvlt-cmf-taps toplamının tek bir terimi vardır: $h[N_1] h[N_2] = h[N_1]^2 \ne 0$; bu bir çelişkidir. Demek ki $N_2 - N_1$ tek sayıdır, $M$ de öyle.
2. $M = 2K + 1$ olsun. O zaman $o[k] = h[2k + 1] = h[2(K - k)] = e[K - k]$'dir. $e$ gerçek olduğundan $\hat o(\omega) = e^{-iK\omega} \, \overline{\hat e(\omega)}$'dır, dolayısıyla $|\hat o| = |\hat e|$'dir. Şimdi $\hat h(\omega) = \hat e(2\omega) + e^{-i\omega} \hat o(2\omega)$'dır ve $\omega + \pi$'de ikinci terim işaret değiştirir. Demek ki
$$ 2 = |\hat h(\omega)|^2 + |\hat h(\omega + \pi)|^2 = 2 |\hat e(2\omega)|^2 + 2 |\hat o(2\omega)|^2 = 4 |\hat e(2\omega)|^2 . $$
3. $e$'nin sıfırdan farklı ilk ve son katsayısı farklı yerlerde olsaydı çarpımları, sabit $|\hat e|^2$ fonksiyonunun sıfırdan farklı bir Fourier katsayısı olurdu. Demek ki $e$'nin sıfırdan farklı yalnız bir katsayısı vardır ve bu $\pm\frac{1}{\sqrt2}$'dir. 2\. madde gereğince $o$'nun, aynı değerde, sıfırdan farklı yalnız bir katsayısı vardır. $h$'nin toplamı $\sqrt2$ olduğundan ikisi de $\frac{1}{\sqrt2}$'dir.
:::

::: solution exr:wvlt-six-taps
$y = \frac12 (1 - \cos \omega)$ ile $B_3(y) = 1 + 3y + 6y^2 = \frac{19}{4} - \frac92 \cos \omega + \frac34 \cos 2\omega$ elde ederiz. $|r(\omega)|^2$ ile karşılaştırın ve $r(0) = 1$'i kullanın:
$$ \alpha^2 + \beta^2 + \gamma^2 = \tfrac{19}{4} , \quad \beta (\alpha + \gamma) = -\tfrac94 , \quad \alpha\gamma = \tfrac38 , \quad \alpha + \beta + \gamma = 1 . $$
$\sigma = \alpha + \gamma$ için ikinci ve son denklem $\sigma (1 - \sigma) = -\frac94$ verir, dolayısıyla $\sigma = \frac{1 + \sqrt{10}}{2}$ ya da $\frac{1 - \sqrt{10}}{2}$'dir. Yalnızca birincisinin, çarpımı $\frac38$ olan gerçek $\alpha$, $\gamma$'sı vardır. $\sigma^2 = \sigma + \frac94$ olduğundan şu geçerlidir:
$$ \alpha, \gamma = \frac{\sigma \pm \sqrt{\sigma^2 - 3/2}}{2} = \frac{1 + \sqrt{10} \pm \sqrt{5 + 2\sqrt{10}}}{4} , \qquad \beta = \frac{1 - \sqrt{10}}{2} . $$
$\sigma^2 - \frac34 + (1 - \sigma)^2 = 2\sigma^2 - 2\sigma + \frac14 = \frac{19}{4}$ olduğundan birinci denklem çıkar. Filtre $h = \frac{\sqrt2}{8} \, (1, 3, 3, 1) * (\alpha, \beta, \gamma)$'dır; örneğin $h[0] = \frac{\sqrt2}{8} \alpha = 0.332671$'dir. Öbür katsayılar @eq:wvlt-longer içindekilerdir.
:::

::: solution exr:wvlt-partition
$m_0(0) = 1$ ve $m_0(\pi) = 0$ denklemleri $\sqrt2 \sum_k h[2k] = \sqrt2 \sum_k h[2k + 1] = 1$ olduğunu söyler. Demek ki
$$ S(x) = \sqrt2 \sum_k \sum_n h[n] \, \varphi(2x - 2k - n) = \sum_m \Big( \sqrt2 \sum_k h[m - 2k] \Big) \varphi(2x - m) = \sum_m \varphi(2x - m) = S(2x) . $$
Bütün toplamlar her $x$'te sonludur. $S$ fonksiyonunun periyodu $1$'dir ve $S$, $[0, 1]$ üzerinde integrallenebilirdir. $c_l$'ler onun Fourier katsayıları olsun. $S(2x)$ fonksiyonunun katsayısı, $l$ çift sayıyken $c_{l/2}$, $l$ tek sayıyken $0$'dır. Demek ki tek sayı olan $l$'ler için $c_l = 0$ ve bütün $l$'ler için $c_{2l} = c_l$'dir. Her $l \ne 0$, $2$'nin bir kuvveti ile bir tek sayının çarpımıdır, dolayısıyla $c_l = 0$'dır. Demek ki $S$, $c_0 = \int_0^1 S = \int_{\mathbb{R}} \varphi = 1$ sabitidir.
:::

::: solution exr:wvlt-two-dimensions
$u, v \in L^2(\mathbb{R})$ için $(u \otimes v)(x, y) = u(x) v(y)$ olsun. Fubini teoremi gereğince $\langle u \otimes v, u' \otimes v' \rangle = \langle u, u' \rangle \langle v, v' \rangle$'dür. Demek ki ortonormal sistemlerin çarpımları ortonormaldir. $U_j$, $u, v \in V_j$ olan bütün $u \otimes v$'lerin kapalı germesi olsun. $B$, $V_j$'nin bir ortonormal tabanıysa elemanlarının çarpımları $U_j$'nin bir ortonormal tabanıdır, çünkü $u \otimes v$ bunların sonlu toplamlarının bir limitidir.

$U_{j + 1}$ için $B = \{\varphi_{j, k}\} \cup \{\psi_{j, k}\}$ alırız. $\varphi_{j, k} \otimes \varphi_{j, l}$ çarpımları $U_j$'nin bir tabanıdır ve öbür üç tür, $j$ ölçeğindeki @eq:wvlt-plane fonksiyonlarıdır. Demek ki bunlar, $U_{j + 1}$'in $U_j$'ye ortogonal olan parçasının bir ortonormal tabanıdır. Özel olarak bütün @eq:wvlt-plane fonksiyonları ortonormaldir.

$Q_j$, $U_j$ üzerine ortogonal izdüşüm olsun. O zaman $Q_j (u \otimes v) = P_j u \otimes P_j v$'dir. $P_j u \to u$ ve $P_j u \to 0$ olduğundan bu, $j \to \infty$ iken $u \otimes v$'ye ve $j \to -\infty$ iken $0$'a yakınsar. Çarpımların sonlu toplamları $L^2(\mathbb{R}^2)$'de yoğundur ve $\lVert Q_j \rVert \le 1$'dir, dolayısıyla aynı limitler her $f \in L^2(\mathbb{R}^2)$ için geçerlidir. Demek ki $f = \lim_J (Q_J f - Q_{-J} f)$'dir ve her fark, $-J \le j < J$ olan @eq:wvlt-plane fonksiyonları üzerinden bir toplamdır.
:::

::: hint exr:wvlt-cohen
1. $K' = \frac{1}{2\pi} K$ ve $2^n K'$ üzerinde $\Phi_n(\xi) = \prod_{j=1}^n m_0(2\pi\xi/2^j)$, başka yerlerde $0$ alın. Çarpımın ve $e^{-2\pi i k\xi}$'nin periyodu $2^n$'dir ve $2^n K'$, $[-2^{n - 1}, 2^{n - 1}]$'in, $2^n$'nin katları kadar ötelenmiş parçalarından oluşur. Demek ki integraller @eq:wvlt-finite-products içindekilerdir. Kompakt $K'$ kümesinde sürekli $\Phi$ fonksiyonunun sıfırı yoktur, dolayısıyla orada $|\Phi| \ge c > 0$'dır ve @eq:wvlt-domination çıkar. $\Phi_n \to \Phi$ limiti için $K$'nin $0$'ın bir komşuluğunu içerdiğini kullanın.
2. $\hat\varphi(\xi + k)$ sayıları, $\sum_l \varphi(x + l) \, e^{-2\pi i(x + l)\xi}$'nin $[0, 1]$ üzerindeki Fourier katsayılarıdır. Parseval özdeşliği gereğince karelerinin toplamı $\xi$'ye göre süreklidir, dolayısıyla her $\xi$ için $1$'dir. Demek ki her $\xi \in [-\frac12, \frac12]$ için $\hat\varphi(\xi + k) \ne 0$ olan bir $k$ vardır ve bu $k$, $\xi$ çevresindeki bir kapalı aralık için de iş görür. $\xi = 0$'da $k = 0$ alın. Bu aralıklardan sonlu sayıda tanesi $[-\frac12, \frac12]$'yi örter. Onları, yalnızca uç noktalarda örtüşecek ve $0$, $k = 0$ olan parçanın içinde kalacak biçimde kesin ve her birini kendi $k$'si kadar öteleyin. $\hat\varphi(\xi) \ne 0$ ise çarpımın hiçbir çarpanı $0$ değildir.
3. $\omega = \frac{2\pi}{3} (1 + 3k)$, $\frac{2\pi}{3}$'e denk herhangi bir nokta olsun. $l$ tek sayı olmak üzere $1 + 3k = 2^a l$ yazın. O zaman $2^{-(a + 1)} \omega = \frac{\pi l}{3}$, $m_0$'ın bir sıfırıdır. Demek ki $K$, $\frac{2\pi}{3}$'e denk hiçbir nokta içermez.
:::

::: hint exr:wvlt-symmetric-pairs
1. @eq:wvlt-two-filters eşitliğinin sol tarafı $(1 - y)^p B_p(y) + y^p B_p(1 - y)$'dir. $y$'nin $D$ dereceli bir polinomu $2D + 1$ katsayı verir, dolayısıyla $2q + 1$ ve $4p - 2q - 1$ katsayı vardır. $1 - y = \cos^2 \frac\omega2$'nin $\pi$'de mertebesi $2$ olan bir sıfırı olduğundan $\psi$'nin, $\tilde h$'den elde edilen $g$ filtresi gereğince, $2(p - q)$ tane, $\tilde\psi$'nin ise $2q$ tane sıfır olan momenti vardır.
2. $x = \pi\xi$ ile $\sin x = 2^n \sin \frac{x}{2^n} \prod_{j=1}^n \cos \frac{x}{2^j}$ eşitliğini kullanın.
3. $(1 + 2y)(1 + 8y - 8y^2)$'nin $[0, 1]$ üzerindeki en büyük değeri, $y = 0.6526$'da, $6.4862$'dir. $y$, $\omega$ açısına aitse $4y(1 - y)$, $2\omega$'ya aittir. Bu yüzden $2^{n - 1} \le |\xi| < 2^n$ için ilk $n$ tane $B_2$ çarpanını çiftler hâlinde alırız. Çarpımları en çok $C \cdot 6.5^{n/2} \le C' |\xi|^{1.351}$'dir ve öbür çarpanların çarpımı sınırlıdır. $1 - y$ çarpanları $(\operatorname{sinc} \xi)^2 \le |\xi|^{-2}$ verir.
4. İki çarpımı da $|\xi| \le 2^{n - 1}$'de kesin. @eq:wvlt-finite-products eşitliğinin tümevarımı, @eq:wvlt-two-filters ile, $\Phi_n \overline{\tilde\Phi_n}$ için işler. $|\eta| \le \frac12$ için iki limit de en az $(\operatorname{sinc} \eta)^2 \ge \frac{4}{\pi^2}$'dir, dolayısıyla $|\Phi_n \tilde\Phi_n| \le \frac{\pi^4}{16} |\Phi \tilde\Phi|$'dir ve bu integrallenebilirdir.
:::

::: solution exr:wvlt-compute
`wavelet` paketi $B_p$'nin sıfırlarını bir iterasyonla bulur. Her $y$ sıfırından, $z + \frac1z = 2 - 4y$'nin $|z| \le 1$ olan çözümünü alır. Çift duyarlıktaki hatalar şunlardır:

| $p$ | $2$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| @eq:wvlt-cmf-taps | $2 \cdot 10^{-16}$ | $4 \cdot 10^{-16}$ | $1 \cdot 10^{-15}$ | $4 \cdot 10^{-15}$ | $9 \cdot 10^{-15}$ |
| momentler | $6 \cdot 10^{-17}$ | $9 \cdot 10^{-16}$ | $7 \cdot 10^{-14}$ | $1 \cdot 10^{-11}$ | $3 \cdot 10^{-9}$ |

Son satırda $n^m$ sayıları $p$ ile hızla büyür. $p = 10$ için en büyük $|n^9 g[n]|$ terimi, toplam $0$ olduğu hâlde, yaklaşık $6 \cdot 10^7$'dir. Her terimin $10^{-16}$ yakınında bir bağıl yuvarlama hatası vardır, dolayısıyla $10^{-9}$ dolayında bir hata kalır.
:::

::: solution exr:wvlt-lean
$\sqrt2$'nin karesi $2$'dir, gerisi bir polinom özdeşliğidir.

```lean
import Mathlib.Analysis.Real.Sqrt
import Mathlib.Tactic.Ring

example (a b : ℝ) :
    ((a + b) / √2) ^ 2 + ((a - b) / √2) ^ 2 = a ^ 2 + b ^ 2 := by
  have h : √2 ^ 2 = (2 : ℝ) := Real.sq_sqrt (by norm_num)
  rw [div_pow, div_pow, h]
  ring
```
:::
