---
title: "Çözümler"
source: content/N13-harmonic-analysis/04-singular-integrals/solutions.md
source_hash: "514abc39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hcz-opening
1. $i \ne j$ için $|\xi_i \xi_j| \le \frac12 (\xi_i^2 + \xi_j^2) \le \frac12 |\xi|^2$'dir. Demek ki çarpan en çok $\frac12$'dir.
2. $v, w \ne 0$ ve $s \to 0$ ile $u(x) = v(x_1) w(s x_2)$ olsun. O zaman $\Delta u = \partial_1^2 u + s^2 v(x_1) w''(s x_2)$'dir. $\partial_1^2 u$'nun normu $s^{-1/2} \lVert v'' \rVert_2 \lVert w \rVert_2$'dir ve son terimin normu bundan $s^2$ mertebesinde bir çarpanla daha küçüktür. Demek ki normların oranı $1$'e yakınsar.
3. Yalnızca $a = n$. Kuvvet $0$'ın yakınında $a < n$ için, $0$'dan uzakta $a > n$ için integrallenebilirdir. Demek ki $a = n$ iki uçta da integrallenemez.
:::

::: answer chk:hcz-decomposition
1. $\alpha = 3$ için biricik durma küpü, ortalaması $4$ olan $[0, \frac14)$'tür. Demek ki orada $g = 4$'tür ve $b$, $[0, \frac18)$ üzerinde $4$, $[\frac18, \frac14)$ üzerinde $-4$'tür. $\alpha = 9$ için durma küpü yoktur, dolayısıyla $g = f$ ve $b = 0$'dır.
2. Hiçbir ortalama $\alpha$'nın üstünde değildir, dolayısıyla $g = f$ ve $b = 0$'dır.
3. Evet, $g$'nin değerleri $f$'nin değerleri ve $f$'nin ortalamalarıdır. Hayır: $Q_k$ üzerinde $f = 0$ olan yerde $b = -m_k$'dir. Ama $Q_k$ üzerinde $|b| \le \max(f, m_k)$'dir.
:::

::: answer chk:hcz-weak
1. $K(x, z_k) \int b_k \, dy = 0$'ın çıkarıldığı @eq:hcz-bad-part içinde. Onsuz yalnızca $|K(x, y)| \le A |x - y|^{-n}$'yi kullanabilirdik ve bu, $Q_k$'den uzakta integrallenebilir değildir. $k$ üzerinden hiçbir toplam alınamazdı.
2. $K = 0$. İddia, $C = \sup |a|$ ile $|\{|af| > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$'dir ve bu, Markov eşitsizliğidir.
3. Başlangıçta $T$ yalnızca $L^2$ üzerinde tanımlıdır. $f \in L^1 \cap L^2$ için bütün $b_k$'ler ve $g$, $L^2$'dedir ve $\sum_k Tb_k$, $L^2$'de $Tb$'ye yakınsar. Başka $f \in L^1$ için $Tf$ simgesinin @lem:hcz-extension lemmasından önce bir anlamı yoktur.
:::

::: answer chk:hcz-main
1. $|x|^{-n}$ için @eq:hcz-cancel sağlanmaz. $|x|^{-n} \sin |x|$ için $n\omega_n \int_r^R \frac{\sin t}{t} dt$ integralleri sınırlıdır, ama @eq:hcz-smooth sağlanmaz. $|y| = 1$ ise sinüsün değişimi büyük $|x|$ için küçülmez, dolayısıyla integral $\int \frac{dt}{t}$ gibi ıraksar.
2. $|K_t(x)| \le A t^{-n} |x/t|^{-n} = A |x|^{-n}$'dir. İki integralde $x = tx'$ ve $y = ty'$ koyun.
3. $x \mapsto -x$ dönüşümü $\int_{r < |x| < R} K \, dx$'in işaretini değiştirir, dolayısıyla bu integral bütün $r < R$ için $0$'dır.
:::

::: answer chk:hcz-homogeneous
1. $\log 1 = 0$ olduğundan $\theta = \pm 1$, $-\frac{i\pi}{2} \big( \frac1\pi \operatorname{sgn} \omega + \frac1\pi \operatorname{sgn} \omega \big) = -i \operatorname{sgn} \xi$ verir.
2. $\int m(\omega) \, d\sigma(\omega) = \int \Omega(\theta) c \, d\sigma(\theta) = 0$'dır, çünkü parantezin $\omega$ üzerinden $c$ integrali $\theta$'ya bağlı değildir. Sembolü $1$ olan, birim operatördür. Böyle bir çekirdeğin tekil integrali değildir.
3. $T_\varepsilon f$'nin ikinci biçiminde; orada $\Omega(-\theta) = -\Omega(\theta)$ eksi işaretini verir.
:::

::: answer chk:hcz-riesz
1. Çarpan $\overline{-i \xi_j / |\xi|} = i \xi_j / |\xi|$'yi sağlar, dolayısıyla Plancherel teoremi özdeşliği verir. Çekirdek gerçektir, dolayısıyla gerçek bir $f$'nin kesilmeleri gerçektir.
2. $\partial_j$'nin çarpanı $2\pi i \xi_j = -(-i \xi_j / |\xi|) \, 2\pi |\xi|$'dir. Ayrıca $\sum_j (-i \xi_j / |\xi|) (2\pi i \xi_j) = 2\pi |\xi|$'dir.
3. Plancherel teoremi gereğince $\int \sum_j \frac{\xi_j^2}{|\xi|^2} |\hat f|^2 \, d\xi = \lVert f \rVert_2^2$'dir.
:::

::: answer chk:hcz-truncations
1. $K = 0$'dır, dolayısıyla bütün $\varepsilon$ için $T_\varepsilon = 0$ ve $T^* f = 0$'dır, oysa $Tf = f$'dir.
2. $\frac{1}{1 - r}$ sabiti sonsuz olan Kolmogorov eşitsizliği. Zayıf $L^1$'deki bir fonksiyonun $B$ üzerinde integrallenebilir olması gerekmez.
3. Hemen her $x$ için $|Tf(x)| = \lim |T_\varepsilon f(x)| \le \sup_\varepsilon |T_\varepsilon f(x)|$'tir.
:::

::: answer chk:hcz-vector
1. @chk:hcz-riesz içindeki 3. soru gereğince $1$'dir. Çekirdek, uzunluğu $c_n |x|^{-n}$ olan $c_n x |x|^{-n-1}$ vektörüdür, dolayısıyla $\big\lVert (\sum_j |R_j f|^2)^{1/2} \big\rVert_p \le C_n \max(p, p') \lVert f \rVert_p$'dir.
2. Sol taraf en çok $\sum_j \lVert T f_j \rVert_p \le C \sum_j \lVert f_j \rVert_p$'dir ve bu, sağdaki normun en çok $CN$ katıdır. Demek ki sabit $N$ ile büyürdü.
3. $\partial_1 \partial_2 (x_1 x_2 u) = u + x_1 \partial_1 u + x_2 \partial_2 u + x_1 x_2 \partial_1 \partial_2 u$'dur. $0$'da bu, $u_\varepsilon(0) = \log \varepsilon^2$'dir.
:::

::: answer chk:hcz-computing
1. $|a_j|$'nin hepsi üzerindeki ortalaması $1$'dir. İlk ikisi üzerinde $2 > \frac32$'dir, dolayısıyla bunlar $g = 1$ olan bir durma küpü oluşturur. Son ikisi üzerinde $0$'dır. Demek ki $g = (1, 1, 0, 0)$ ve $b = (2, -2, 0, 0)$'dır.
2. $1$, $4$ ve $16$ sayı üzerindeki ortalamalar $1$, $\frac14$ ve $\frac{1}{16}$'dır. Demek ki tablo $16$ sayılık olur ve durma küpü $[0, 2)^2$ karesidir.
3. Burada $k = \pm(3, 4)$ ve $|k| = 5$'tir, dolayısıyla $R_1 f = \frac35 \sin 2\pi (3x_1 + 4x_2)$'dir.
:::

## Çözümler

::: solution exr:hcz-block
$[0, 1)$, $[0, 2)$, $[0, 4)$, $[0, 8)$ üzerindeki ortalamalar $1$, $\frac12$, $\frac14$, $\frac18$'dir. Sonuncusu $\alpha$'nın üstünde değildir, dolayısıyla biricik durma küpü $[0, 4)$'tür. Orada $g = \frac14 = 2\alpha$'dır ve $b$, $[0, 1)$ üzerinde $\frac34$, $[1, 4)$ üzerinde $-\frac14$'tür.
:::

::: solution exr:hcz-mean-zero
Birinci ve üçüncü tek fonksiyondur, dolayısıyla ortalamaları $0$'dır. $x_1^4 - x_2^4 = (x_1^2 - x_2^2)|x|^2$ olduğundan dördüncü $\frac{x_1^2 - x_2^2}{|x|^4}$'tür ve onun da ortalaması $0$'dır. Çember üzerinde ikincisi, ortalaması $\frac12$ olan $\cos^2 \varphi$'dir. Demek ki $\frac{x_1^2}{|x|^4} - \frac{1}{2|x|^2}$'nin ortalaması $0$'dır.
:::

::: solution exr:hcz-r1r2
Sembol $(-i)^2 \frac{\xi_1 \xi_2}{|\xi|^2} = -\frac{\xi_1 \xi_2}{|\xi|^2}$'dir. @ex:hcz-symbol gereğince düzlemdeki çekirdek $\frac{x_1 x_2}{\pi |x|^4}$'tür.
:::

::: solution exr:hcz-scaling
$T_\varepsilon$ içinde $y = \frac{y'}{r}$ değişken değiştirmesi, $f_r(x) = f(rx)$ için $T(f_r) = (Tf)_r$ verir. $\lVert f_r \rVert_p = r^{-n/p} \lVert f \rVert_p$ olduğundan $f_r$ için sınır, bütün $r > 0$ için $\lVert Tf \rVert_q \le C r^{n/q - n/p} \lVert f \rVert_p$ olduğunu söyler. $p \ne q$ ise $r \to 0$ ya da $r \to \infty$'u, sağ taraf $0$'a yakınsayacak biçimde alın. O zaman bütün bu $f$'ler için $Tf = 0$'dır ve bunlar $L^2$'de yoğundur.
:::

::: solution exr:hcz-gradient
$|x - z| > 2|y - z|$ olsun. $x - z$'den $x - y$'ye doğru parçasının uzunluğu $|y - z| < \frac12 |x - z|$'dir, dolayısıyla noktalarının $0$'a uzaklığı en az $\frac12 |x - z|$'dir. $\nabla k$'nin doğru parçası boyunca integrali şunu verir:
$$ |k(x - y) - k(x - z)| \le |y - z| \, A \Big( \frac{|x - z|}{2} \Big)^{-n-1} = 2^{n+1} A \, \frac{|y - z|}{|x - z|^{n+1}} . $$
Bu, 2. koşuldur ve 3. koşul $k(x - y) - k(w - y)$ için aynı sınırdır. Şimdi @eq:hcz-kernel-hormander kullanılır.
:::

::: solution exr:hcz-riesz-lower
@eq:hcz-riesz-squares gereğince $f = -\sum_j R_j (R_j f)$'dir. Demek ki @cor:hcz-riesz-norm gereğince $\lVert f \rVert_p \le \lVert H \rVert_p \sum_j \lVert R_j f \rVert_p$'dir.
:::

::: solution exr:hcz-ball
$0 < h < \frac1{10}$ ile $x = (1 + h, 0)$ olsun. Bu nokta kapalı yuvarın dışındadır, dolayısıyla $R_1 1_B(x) = \frac{1}{2\pi} \int_B \frac{x_1 - y_1}{|x - y|^3} dy$'dir ve integrand pozitiftir. $|\varphi| \le \frac\pi4$ ve $5h \le r \le \frac45$ ile $y = x - r(\cos \varphi, \sin \varphi)$ olsun. O zaman $2(1 + h) r \cos \varphi \ge 1.4 \, r \ge 3h + r^2$'dir, dolayısıyla $|y|^2 = (1 + h)^2 - 2(1 + h) r \cos \varphi + r^2 \le 1$'dir. Buna göre $y \in B$'dir ve
$$ R_1 1_B(x) \ge \frac{1}{2\pi} \int_{-\pi/4}^{\pi/4} \cos \varphi \, d\varphi \int_{5h}^{4/5} \frac{dr}{r} = \frac{\sqrt2}{2\pi} \log \frac{4}{25h} . $$
Bu, $h \to 0$ için $\infty$'a gider. Kapalı yuvarın dışında $R_1 1_B$ süreklidir, dolayısıyla pozitif ölçülü kümeler üzerinde sınırsızdır.
:::

::: solution exr:hcz-not-l1
$m = \int f \, dx$ ve $s > 0$ olsun. $\rho$'yu, $f_2 = f 1_{\{|x| > \rho\}}$ için $\lVert f_2 \rVert_1 \le \min(s, \frac m2)$ olacak biçimde seçin ve $f_1 = f - f_2$ olsun. $R \ge 4\rho$ için $E_R$, $R < |x| < 2R$ ve $x_1 \ge \frac12 |x|$ olan küme olsun. Ölçüsü $\kappa > 0$ ile $\kappa R^n$'dir. $x \in E_R$ ve $|y| \le \rho$ için $x_1 - y_1 \ge \frac14 |x|$ ve $|x - y| \le 2|x|$'tir. Demek ki @prop:hcz-kernel-formula gereğince $E_R$ üzerinde hemen her yerde
$$ R_1 f_1(x) \ge c_n \frac{|x| / 4}{(2|x|)^{n+1}} \int f_1 \, dy \ge 2 c' m R^{-n} $$
burada $c' > 0$ yalnızca $n$'ye bağlıdır. Zayıf sınır gereğince $|R_1 f_2| > c' m R^{-n}$, ölçüsü en çok $\frac{C s}{c' m} R^n$ olan bir küme üzerinde geçerlidir. $s$'yi, bu en çok $\frac\kappa2 R^n$ olacak kadar küçük seçin. O zaman $E_R$'nin ölçüsü en az $\frac\kappa2 R^n$ olan bir parçası üzerinde $R_1 f \ge c' m R^{-n}$'dir, dolayısıyla $\int_{E_R} |R_1 f| \, dx \ge \frac12 \kappa c' m$'dir. $R = 4\rho, 8\rho, 16\rho, \dots$ için $E_R$ kümeleri ayrıktır, dolayısıyla $|R_1 f|$'nin integrali sonsuzdur.
:::

::: solution exr:hcz-cauchy-riemann
$f = \partial_1 u + i \partial_2 u$ olsun, dolayısıyla $\hat f = 2\pi i (\xi_1 + i \xi_2) \hat u$'dur. O zaman
$$ \widehat{\partial_j u} = \frac{\xi_j}{\xi_1 + i\xi_2} \hat f = \frac{\xi_j (\xi_1 - i \xi_2)}{|\xi|^2} \hat f , \qquad \partial_j u = -R_j (R_1 - i R_2) f . $$
Demek ki $C_p = 2 \lVert H \rVert_p^2$ olanaklı bir sabittir.
:::

::: solution exr:hcz-l2
$\xi = 0$ için @eq:hcz-cancel kullanılır. $\xi \ne 0$ ve $\rho = \frac{1}{|\xi|}$ olsun.

*Küçük $|x|$.* İntegralin $\varepsilon < |x| < \min(\rho, R)$ üzerindeki parçası $0$'dır ya da en çok şudur:
$$ \Big| \int K(x) \, dx \Big| + \int_{|x| < \rho} \frac{A}{|x|^n} \, 2\pi |x| |\xi| \, dx \le A + 2\pi n \omega_n A , $$
çünkü $|e^{-2\pi i x \cdot \xi} - 1| \le 2\pi |x| |\xi|$'dir.

*Büyük $|x|$.* $a = \max(\varepsilon, \rho)$ olsun. $a \ge R$ ise geriye bir şey kalmaz. Değilse $\kappa = K 1_{\{a < |x| < R\}}$ ve $I = \int \kappa(x) e^{-2\pi i x \cdot \xi} dx$ olsun. $z = \frac{\xi}{2|\xi|^2}$ olsun, dolayısıyla $|z| = \frac\rho2$ ve $z \cdot \xi = \frac12$'dir. $x$'in yerine $x - z$ koyarsak $I = -\int \kappa(x - z) e^{-2\pi i x \cdot \xi} dx$ elde ederiz. İki biçimin ortalaması şunu verir:
$$ 2|I| \le \int_{|x| > 2|z|} |\kappa(x) - \kappa(x - z)| \, dx + \int_{|x| \le \rho} |\kappa(x - z)| \, dx , $$
çünkü $|x| \le \rho \le a$ için $\kappa(x) = 0$'dır. Birinci integral @lem:hcz-truncated gereğince en çok $(1 + 2n\omega_n \log 3) A$'dır. İkincisinde, integrandın $0$ olmadığı yerde $\rho \le a < |x - z| \le \frac32 \rho$'dur, dolayısıyla integral en çok $A n\omega_n \log \frac32$'dir.

Sınırların toplamı $C_n A$'dır. Young eşitsizliği ve evrişim teoremi gereğince $T_{\varepsilon,R}$'nin çarpanı @eq:hcz-l2 içindeki integraldir ve Plancherel teoremi iddiayı verir.
:::

::: solution exr:hcz-riesz-rotation
*Çarpanlar.* $m_j$, $T_j$'nin çarpanı olsun. $f_\rho$'nun dönüşümü $\hat f(\rho\xi)$'dir. Demek ki @eq:hcz-covariance eşitliğinin iki tarafının dönüşümleri $m_j(\xi) \hat f(\rho\xi)$ ve $\sum_k \rho_{kj} m_k(\rho\xi) \hat f(\rho\xi)$'dir. Bir Gauss fonksiyonu olan $f$ için bu, hemen her $\xi$ için $m(\rho\xi) = \rho \, m(\xi)$ verir. Aynı biçimde her $r > 0$ ve hemen her $\xi$ için $m(r\xi) = m(\xi)$'dir. $m(\xi) = -i \xi / |\xi|$ için ikisi de geçerlidir, dolayısıyla $R_j$'ler koşulları sağlar.

*Yön.* Sıfır ölçülü kümeler $\rho$'ya bağlıdır, bu yüzden $m$'yi pürüzsüzleştiririz. İntegrali $1$ olan radyal bir $\varphi \in C_c^\infty(\mathbb{R}^n)$ ve $\varphi_t(x) = t^{-n} \varphi(x/t)$ ile $m^t = m * \varphi_t$ olsun. O zaman $m^t$ süreklidir ve bütün $\xi$ ve $\rho$ için $m^t(\rho\xi) = \rho \, m^t(\xi)$'dir. $\xi \ne 0$ olsun ve $e$, $\xi$'ye dik bir birim vektör olsun. $x \mapsto x - 2(x \cdot e)e$ yansıması $\xi$'yi sabit bırakır, dolayısıyla $m^t(\xi)$'yi de sabit bırakır ve $m^t(\xi) \cdot e = 0$'dır. Buna göre $m^t(\xi) = c_t(\xi) \, \xi / |\xi|$'dir. $|\xi'| = |\xi|$ ise $\rho\xi = \xi'$ olan bir $\rho$ vardır, dolayısıyla $c_t(\xi') = c_t(\xi)$'dir. Şimdi $t \to 0$ olsun. Hemen her $\xi$'de $m^t(\xi) \to m(\xi)$'dir (@thm:ldiff-lebesgue-differentiation). Demek ki $(0, \infty)$ üzerinde sınırlı bir $c$ Borel fonksiyonuyla hemen her yerde $m(\xi) = c(|\xi|) \, \xi / |\xi|$'dir.

*Uzunluk.* Kutupsal koordinatlar gereğince her $r > 0$ için, hemen her $s$ için $c(rs) = c(s)$'dir. Tonelli teoremi gereğince, hemen her $r$ için $c(rs) = c(s)$ olan bir $s$ vardır. Demek ki $c$ hemen her yerde sabittir ve $m_j(\xi) = c \, \xi_j / |\xi|$'dir. Bu, $ic R_j$'nin çarpanıdır.
:::

::: solution exr:hcz-sequence
1. $\int_{\varepsilon < |x| < 1} K \, dx$ sayıları $A$ ile sınırlıdır, dolayısıyla bir $\varepsilon_k \to 0$ dizisi için yakınsarlar. @thm:hcz-main teoreminin 2. maddesinin ispatında limit yalnızca @eq:hcz-three-parts içinde kullanılır. Demek ki ispat bu dizi için geçerlidir.
2. @eq:hcz-imaginary gereğince @eq:hcz-three-parts içindeki son terim $\frac{n\omega_n}{is}(1 - \varepsilon^{is}) f(x)$'tir. $\varepsilon_k$ için $\varepsilon_k^{is} = e^{-2\pi i k} = 1$'dir, dolayısıyla bu terim $0$'dır. $\varepsilon_k'$ için $\frac{n\omega_n}{is}(1 - e^{-i\psi}) f(x)$'tir. Öteki terimlerin limitleri aynıdır. Demek ki ikinci limit, birincisi ile birim operatörün $\frac{n\omega_n}{is}(1 - e^{-i\psi})$ katının toplamıdır.
:::

::: solution exr:hcz-holder
$h = |x - w| > 0$ olsun. $B_{R/2}(x)$ ve $B_{R/2}(w)$ dışında $f = 0$ olacak kadar büyük $R$ için
$$ Tf(x) = \int_{|x - y| < R} K(x - y) \big( f(y) - f(x) \big) \, dy + f(x) L_R , \qquad L_R = \lim_{\varepsilon \to 0} \int_{\varepsilon < |y| < R} K \, dy . $$
$|y|^{a-n}$, $0$'ın yakınında integrallenebilir olduğundan integral yakınsar. Demek ki kesilmeler her $x$'te yakınsar ve $Tf(x)$ olarak bu limiti alırız. @eq:hcz-cancel gereğince $|f(x) - f(w)| |L_R| \le A h^a$'dır. İki integrali karşılaştırırız.

*$x$'in yakını.* $|x - y| < 3h$ üzerindeki parçalar, $x$ için de $w$ için de en çok $A \int_{|y| < 4h} |y|^{a-n} dy = C h^a$'dır.

*$x$'ten uzak.* $3h \le |x - y| < R$ olsun. İntegrandların farkı şudur:
$$ \big( K(x - y) - K(w - y) \big) \big( f(y) - f(x) \big) + K(w - y) \big( f(w) - f(x) \big) . $$
@def:hcz-kernel tanımının 3. koşulu gereğince birinci terim en çok $A h^\delta |x - y|^{a - n - \delta}$'dır ve $a < \delta$ olduğundan integrali en çok $C h^a$'dır. İkinci terimde $K(w - y)$'nin $3h \le |x - y| < R$ üzerindeki integrali, $3h \le |w - y| < R$ üzerindekinden yalnızca, $|w - y|$'nin $2h$ ile $4h$ arasında ya da $R - h$ ile $R + h$ arasında olduğu kabuklarda ayrılır. Demek ki en çok $CA$'dır ve ikinci terim en çok $C h^a$ verir. $w$ için olan integralin $|w - y| < R$ bölgesini de $|x - y| < R$ ile değiştirirsek hata en çok, $|f(w)|$ ile $A |w - y|^{-n}$'nin son kabuk üzerindeki integralinin çarpımıdır. Bu, $R \to \infty$ için $0$'a yakınsar.
:::

::: solution exr:hcz-doubling
*Küpler.* Tek bir küp için bile $\mu(Q) = 0$ ise bütün $k$ için $\mu(2^k Q) = 0$ ve $\mu = 0$'dır. Demek ki bütün küpler için $\mu(Q) > 0$'dır. $Q \in \mathcal{D}$'nin öncülü $\widehat{Q}$ olsun. $\widehat{Q} \subseteq 4Q$ olduğundan $\mu(\widehat{Q}) \le A^2 \mu(Q)$'dur. $Q' \ne Q$, $\widehat{Q}$'nun başka bir alt küpü olsun. Aynı biçimde $\mu(Q) \le A^2 \mu(Q')$'dür, dolayısıyla $\mu(\widehat{Q}) \ge (1 + A^{-2}) \mu(Q)$'dur. Buna göre büyüyen her dyadik küp zinciri boyunca $\mu \to \infty$'dur ve $|f|$'nin bunlar üzerindeki ortalamaları $0$'a yakınsar. Demek ki $|f|$'nin ortalaması $\alpha$'nın üstünde olan her dyadik küp bir en büyüğünün içindedir. $Q_1, Q_2, \dots$ bu en büyük küpler olsun. Bunlar ayrıktır.

*Parçalar.* $g$, $Q_k$ üzerinde $f$'nin $\mu$ için $m_k$ ortalaması, dışarıda $g = f$ olsun ve $b_k = (f - m_k) 1_{Q_k}$ olsun. $Q_k$'nin öncülünün ortalaması en çok $\alpha$'dır, dolayısıyla $|m_k| \le \frac{\mu(\widehat{Q_k})}{\mu(Q_k)} \alpha \le A^2 \alpha$'dır. $x$ bütün $Q_k$'lerin dışında olsun. Kenarı $\ell$ olan bir $Q \ni x$ dyadik küpü, $x$ çevresindeki $\sqrt n \, \ell$ yarıçaplı $B$ yuvarının içindedir ve $B$ bir $2^i Q$ küpünün içindedir, burada $i$ yalnızca $n$'ye bağlıdır. Demek ki $|f - f(x)|$'in $Q$ üzerindeki ortalaması, $B$ üzerindeki ortalamasının en çok $A^i$ katıdır ve @cor:hmx-differentiation gereğince $\ell \to 0$ için $\mu$-hemen her $x$'te $0$'a yakınsar. $|f|$'nin $Q$'lar üzerindeki ortalamaları en çok $\alpha$'dır, dolayısıyla $|f(x)| \le \alpha$'dır.

Gerisi Lebesgue ölçüsü için olduğu gibidir: $\int b_k \, d\mu = 0$, $\int |b_k| \, d\mu \le 2 \int_{Q_k} |f| \, d\mu$, $\sum_k \mu(Q_k) \le \frac1\alpha \lVert f \rVert_1$, $\lVert g \rVert_1 \le \lVert f \rVert_1$ ve $\lVert g \rVert_2^2 \le A^2 \alpha \lVert f \rVert_1$'dir. Demek ki $2^n$'nin yerini $A^2$ alır.
:::

::: solution exr:hcz-dini
@thm:hcz-main teoreminin koşullarını kontrol ederiz. $M = \sup |\Omega|$ olsun. O zaman @eq:hcz-size, $M$ ile sağlanır ve @eq:hcz-cancel içindeki integral $0$'dır. $|x| > 2|y|$ ve $z = x - y$ olsun, dolayısıyla $|z| \ge \frac12 |x|$'tir. O zaman
$$ \bigg| \frac{x}{|x|} - \frac{z}{|z|} \bigg| \le \frac{|x - z|}{|x|} + |z| \, \bigg| \frac{1}{|x|} - \frac{1}{|z|} \bigg| \le \frac{2|y|}{|x|} . $$
$t \ge \frac12 |x|$ üzerinde $t^{-n}$ için ortalama değer teoremi gereğince
$$ |K(z) - K(x)| \le w\Big( \frac{2|y|}{|x|} \Big) \frac{1}{|z|^n} + M \, \bigg| \frac{1}{|z|^n} - \frac{1}{|x|^n} \bigg| \le 2^n w\Big( \frac{2|y|}{|x|} \Big) \frac{1}{|x|^n} + 2^{n+1} n M \frac{|y|}{|x|^{n+1}} . $$
Kutupsal koordinatlarda birinci terimin $|x| > 2|y|$ üzerindeki integrali $2^n n\omega_n \int_{2|y|}^\infty w\big( \frac{2|y|}{r} \big) \frac{dr}{r} = 2^n n \omega_n \int_0^1 w(t) \frac{dt}{t}$, ikincininki $2^n n^2 \omega_n M$'dir. İkisi de sonludur ve $y$'ye bağlı değildir. Demek ki @eq:hcz-smooth sağlanır ve @thm:hcz-main iki sınırı verir. Hemen her yerde yakınsaklık için makaleye gönderme yapıyoruz.
:::

::: solution exr:hcz-llogl
*Madde 1.* @prop:hcz-symbol önermesinin ispatı gereğince kesilmiş integraller en çok $\int |\Omega(\theta)| \big( 2 \log \frac{1}{|\omega \cdot \theta|} + C \big) d\sigma$'dır. $a \ge 0$ ve $b \ge 0$ için $ab \le a \log(1 + a) + e^b$'dir. Bunu görmek için, sabit tutulan $a > 0$ için $ab - e^b$'nin $b$ üzerinden maksimumunun $b = \log a$'da olduğuna ve $a \log a - a$ olduğuna dikkat edin. $a = 4|\Omega|$ ve $b = \frac12 \log \frac{1}{|\omega \cdot \theta|}$ ile integral en çok şudur:
$$ \int 4|\Omega| \log(1 + 4|\Omega|) \, d\sigma + \int |\omega \cdot \theta|^{-1/2} \, d\sigma + C \int |\Omega| \, d\sigma . $$
İkinci integral $\omega$'ya bağlı değildir. Sonludur, çünkü $|x_1|^{-1/2}$ birim yuvar üzerinde integrallenebilirdir. Demek ki kesilmiş integrallerin $\varepsilon$, $R$ ve $\xi$'ye bağlı olmayan bir sınırı vardır. Limit ve $L^2$ üzerindeki yakınsaklık, önermedeki gibi baskın yakınsaklıktan çıkar.

*Madde 2.* $1 < p < \infty$ ve $f \in L^2 \cap L^p$ olsun. @thm:hcz-rotations gereğince $\lVert R_j T f \rVert_p \le \frac\pi2 \lVert H \rVert_p \lVert \Omega_j \rVert_1 \lVert f \rVert_p$'dir. $L^2$ üzerinde $T = -\sum_j R_j (R_j T)$'dir. Demek ki @cor:hcz-riesz-norm ve yoğunluk gereğince
$$ \lVert Tf \rVert_p \le \frac\pi2 \, \lVert H \rVert_p^2 \sum_{j=1}^n \lVert \Omega_j \rVert_1 \, \lVert f \rVert_p . $$
:::

::: solution exr:hcz-compute
Paketin `Ratios` fonksiyonu $\partial_1 \partial_2 u = -R_1 R_2 \Delta u$'yu $256^2$ noktalı bir ızgara üzerinde hesaplar. $128^2$ noktalı bir ızgara, $0.003$'e varan bir farkla aynı sayıları verir.

| $\varepsilon$ | $f_\varepsilon$: $p = 1.1$ | $p = 2$ | $p = 8$ | $h_\varepsilon$: $p = 1.1$ | $p = 2$ | $p = 8$ |
| --- | --- | --- | --- | --- | --- | --- |
| $0.4$ | $0.406$ | $0.310$ | $0.158$ | $0.486$ | $0.487$ | $0.625$ |
| $0.2$ | $0.567$ | $0.342$ | $0.157$ | $0.477$ | $0.481$ | $0.732$ |
| $0.1$ | $0.728$ | $0.351$ | $0.157$ | $0.470$ | $0.477$ | $0.838$ |

$p = 2$ için her oran en çok $\frac12$'dir, çünkü $|\xi_1 \xi_2| \le \frac12 |\xi|^2$'dir. $f_\varepsilon$ fonksiyonu $0$'ın yakınında @ex:hcz-endpoints örneğindeki $\Delta u_\varepsilon$ gibidir, yüksek bir tepedir, ve oranı $1$'e yakın $p$ için büyür. $h_\varepsilon$ fonksiyonu $\Delta v_\varepsilon$ gibidir, köşesi olan sınırlı bir fonksiyondur, ve oranı büyük $p$ için büyür. $1 < p < \infty$ olan, sabit tutulan her $p$ için oranlar sınırlı kalır. Bölüm 6 böyle sınırları $\mathbb{R}^n$'den simide taşır.
:::

::: solution exr:hcz-lean
Numarası $k$ ve uzunluğu $2^m$ olan blok, $2^m k \le j < 2^m (k + 1)$ olan $a_j$'leri içerir. Ortalamaları değil toplamları karşılaştırırız. $2\alpha$ sınırı ağaçta aşağıya iner: bir blok üzerindeki toplam en çok $\alpha 2^{m+1}$ ve bütün $a_j \ge 0$ ise her yarı üzerindeki toplam en çok $2\alpha \cdot 2^m$'dir.

```lean
import Mathlib.Data.Rat.Defs
import Mathlib.Tactic

variable (a : ℕ → ℚ) (α : ℚ)

/-- The sum of `a` over the `k`-th block of length `2 ^ m`. -/
def S : ℕ → ℕ → ℚ
  | 0, k => a k
  | m + 1, k => S m (2 * k) + S m (2 * k + 1)

/-- The largest blocks in the `k`-th block of length `2 ^ m` with a mean above `α`. -/
def cut : ℕ → ℕ → List (ℕ × ℕ)
  | 0, k => if α < a k then [(0, k)] else []
  | m + 1, k => if α * 2 ^ (m + 1) < S a (m + 1) k then [(m + 1, k)]
      else cut m (2 * k) ++ cut m (2 * k + 1)

theorem lt_of_mem {m k : ℕ} {q : ℕ × ℕ} (h : q ∈ cut a α m k) : α * 2 ^ q.1 < S a q.1 q.2 := by
  induction m generalizing k with
  | zero => by_cases c : α < a k <;> simp_all [cut, S]
  | succ m ih =>
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact c
    · simp only [cut, ite_eq_right c, List.mem_append] at h
      exact h.elim ih ih

theorem S_nonneg (ha : ∀ j, 0 ≤ a j) (m k : ℕ) : 0 ≤ S a m k := by
  induction m generalizing k with
  | zero => exact ha k
  | succ m ih => exact add_nonneg (ih _) (ih _)

theorem le_of_mem (ha : ∀ j, 0 ≤ a j) {m k : ℕ} {q : ℕ × ℕ} (h : q ∈ cut a α m k)
    (hr : S a m k ≤ α * 2 ^ m) : S a q.1 q.2 ≤ 2 * α * 2 ^ q.1 := by
  suffices H : ∀ m k, q ∈ cut a α m k → S a m k ≤ 2 * α * 2 ^ m → S a q.1 q.2 ≤ 2 * α * 2 ^ q.1 by
    refine H m k h (hr.trans ?_)
    have := (S_nonneg a ha m k).trans hr
    linarith
  intro m
  induction m with
  | zero =>
    intro k h hk
    by_cases c : α < a k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact hk
    · simp [cut, ite_eq_right c] at h
  | succ m ih =>
    intro k h hk
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · simp only [cut, ite_eq_left c, List.mem_singleton] at h; subst h; exact hk
    · simp only [cut, ite_eq_right c, List.mem_append] at h
      have h1 := S_nonneg a ha m (2 * k)
      have h2 := S_nonneg a ha m (2 * k + 1)
      have h3 : S a m (2 * k) + S a m (2 * k + 1) ≤ α * 2 ^ (m + 1) := not_lt.mp c
      rw [pow_succ] at h3
      exact h.elim (fun h => ih _ h (by linarith)) (fun h => ih _ h (by linarith))

theorem le_or_mem {m k j : ℕ} (hj : j / 2 ^ m = k) :
    a j ≤ α ∨ ∃ q ∈ cut a α m k, j / 2 ^ q.1 = q.2 := by
  induction m generalizing k with
  | zero =>
    simp only [pow_zero, Nat.div_one] at hj; subst hj
    by_cases c : α < a j
    · exact Or.inr ⟨(0, j), by simp [cut, c], by simp⟩
    · exact Or.inl (not_lt.mp c)
  | succ m ih =>
    by_cases c : α * 2 ^ (m + 1) < S a (m + 1) k
    · exact Or.inr ⟨(m + 1, k), by simp [cut, c], hj⟩
    · rw [pow_succ, ← Nat.div_div_eq_div_mul] at hj
      have h : j / 2 ^ m = 2 * k ∨ j / 2 ^ m = 2 * k + 1 := by omega
      simp only [cut, ite_eq_right c, List.mem_append]
      rcases h with h | h
      · exact (ih h).imp_right fun ⟨q, hq, e⟩ => ⟨q, Or.inl hq, e⟩
      · exact (ih h).imp_right fun ⟨q, hq, e⟩ => ⟨q, Or.inr hq, e⟩

example : cut (fun j => if j = 0 then 8 else 0) 1 3 0 = [(2, 0)] := by decide +kernel
```

Son satır, uzunluğu $\frac18$ olan hücrelerle @ex:hcz-one-cube örneğidir: en büyük bloğun $2^2$ hücresi vardır, dolayısıyla blok $[0, \frac12)$'dir.
:::
