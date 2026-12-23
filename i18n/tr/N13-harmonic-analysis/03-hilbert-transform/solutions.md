---
title: "Çözümler"
source: content/N13-harmonic-analysis/03-hilbert-transform/solutions.md
source_hash: 448785e4
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hht-opening
1. $|x| = |x - 1|$ yalnızca $x = \frac12$ için geçerlidir.
2. $f = 0$. $Hf = f$'den $H^2 f = f$ elde ederiz ve $H^2 f = -f$'dir.
3. Sol tarafın çarpanı $r^{-1 - 1/q}$, sağ tarafınki $r^{-1/p}$'dir. Demek ki $p \ge 1$ olduğundan $1 + \frac1q = \frac1p \le 1$'dir ve yalnızca $p = 1$, $q = \infty$ olanaklıdır. $\int_{-\infty}^x f$ integrali bir örnektir.
:::

::: answer chk:hht-riesz
1. Dualite gereğince $p = \frac43$'te $1 + \sqrt2$. $c = 1 + \sqrt2$ ile $p = 8$'de $c + \sqrt{c^2 + 1} = 5.0273$ elde ederiz.
2. $\lVert f \rVert_{2p} \lVert Hf \rVert_{2p}$'ye böleriz. $X = \infty$ olanaklıysa $X^2 \le 1 + 2cX$ hiçbir şey vermez.
3. $f = -H(Hf)$'dir, dolayısıyla $\lVert f \rVert_p \le N_p \lVert Hf \rVert_p$'dir.
:::

::: answer chk:hht-weak
1. @eq:hht-cancel içinde, $\frac{1}{x - c_j}$'yi çıkarmak için. Bu olmadan $|H b_j|$ yalnızca $\frac{1}{|x|}$ gibi azalır ve bu integrallenebilir değildir.
2. Sonraki kısmın yasası gereğince ya da doğrudan çözerek $\alpha |\{ |H 1_{[0,1]}| > \alpha \}| = \frac{2 \alpha}{\sinh \pi \alpha}$'dır. Bu, $\alpha \to 0$ iken $\frac2\pi$'ye yakınsar.
3. $|f|$'yi görür. $m_j$ ortalamaları $f$'nin kendisinden alınır.
:::

::: answer chk:hht-stein-weiss
1. $\sinh \pi \alpha = 2$, dolayısıyla $\alpha = \frac1\pi \log(2 + \sqrt5) = 0.4595$.
2. $\frac{4}{\sinh \pi \alpha}$, çünkü $1_E + 1_F = 1_{E \cup F}$'dir.
3. $2 \cdot 1_E$ bir gösterge fonksiyonu değildir. $|2 H 1_E| > \alpha$, $|H 1_E| > \frac\alpha2$ demektir, dolayısıyla ölçü $2|E| / \sinh \frac{\pi \alpha}{2}$'dir.
:::

::: answer chk:hht-truncations
1. $0$'dır, çünkü $\{y \in [0, 1] : |y - \frac12| > \varepsilon\}$ kümesi $\frac12$'ye göre simetriktir.
2. $f_1$ yakın parçası için yalnızca $\lVert f_1 \rVert_1 \le 2 \varepsilon Mf(x)$ olduğunu biliriz. $L^p$ üzerindeki bir sınır $\lVert f_1 \rVert_p$'yi gerektirir ve $Mf$ yerine $(M(|f|^p))^{1/p}$ verir.
3. $Hf$, $0$'ın yakınında integrallenebilir değildir ve her nokta, $0$'ı içeren bir aralığın merkezidir. Demek ki her yerde $M(Hf) = \infty$'dur ve ikinci biçim hiçbir şey söylemez. @cor:hht-pointwise sonucunun 1. maddesi ve ispatı gereğince @eq:hht-cotlar eşitsizliğinin sağ tarafı hemen her yerde sonludur.
:::

::: answer chk:hht-fourier
1. $k \ge 0$ frekanslarına izdüşüm: çarpan $k > 0$ için $1$, $k < 0$ için $0$ ve $k = 0$ için $1$'dir. @prop:hht-conjugate gereğince $L^p(\mathbb{T})$ üzerinde sınırlıdır.
2. Küçük $R$ için değildir: $\hat f$ süreklidir ve $\hat f(0) = 1$'dir, dolayısıyla küçük $R > 0$ için $\hat f(R) \ne 0$'dır. $[-1, 1]$ dışında $\hat f = 0$ ise $R \ge 1$ için $S_R f = f$'dir ve bu integrallenebilirdir.
3. Evet: $\sum \frac{1}{k \log^4 k} (1 + \log_2 k)^2$, $\sum \frac{1}{k \log^2 k}$ gibi yakınsar.
:::

::: answer chk:hht-characterization
1. Yalnızca $aI$, çünkü $H$ yansımayla ters değişmelidir.
2. Genleşmelerle değişmeli değildir: $f(rx - 1)$ ve $f(r(x - 1))$ farklıdır.
:::

::: answer chk:hht-discrete
1. $n \ne 0$ için $(H_d a)_n = \frac1n$ ve $(H_d a)_0 = 0$'dır. Normun karesi $2 \sum \frac{1}{n^2} = \frac{\pi^2}{3}$'tür ve $\int_0^1 \pi^2 (1 - 2x)^2 \, dx = \frac{\pi^2}{3}$'tür.
2. Hayır. $H_d^2$, $f$'yi sabit olmayan $-\pi^2 (1 - 2x)^2$ ile çarpar.
3. Hayır. 1. maddedeki dizi $\ell^1$'de değildir.
:::

::: answer chk:hht-computing
1. $\frac{2}{\pi L} \int f$ terimi yok olur. O zaman $Hf$ en az $\frac{1}{x^2}$ kadar hızlı azalır ve uçtaki hatanın mertebesi $L^{-2}$'dir.
2. $|p_j|$'si büyük olan $p_j$ uç noktaları. $p_j$ çevresindeki aralığın uzunluğu $e^{-\pi \alpha}$ mertebesindedir ve $p_j$'ye yakın bir sayı yaklaşık $10^{-16} |p_j|$ hatayla saklanır. Hata uzunluktan büyükse aralık kaybolur. $x - p_j$ ile hesaplamak daha iyidir.
:::

## Alıştırmalar

::: solution exr:hht-two-blocks
Doğrusallık gereğince $H 1_E(x) = \frac1\pi \log \big| \frac{x (x - 2)}{(x - 1)(x - 3)} \big|$'tür. $x = \frac32$'de kesir $\frac{(3/2)(-1/2)}{(1/2)(-3/2)} = 1$'dir. Demek ki değer $0$'dır.
:::

::: solution exr:hht-scaling
$f(rx)$'in dönüşümü $\frac1r \hat f(\frac\xi r)$'dir. $-i \operatorname{sgn} \xi = -i \operatorname{sgn} \frac\xi r$ ile çarpar ve $(Hf)(rx)$'in dönüşümünü elde ederiz. $f(-x)$'in dönüşümü $\hat f(-\xi)$'dir ve $-i \operatorname{sgn} \xi \, \hat f(-\xi) = - \widehat{Hf}(-\xi)$'dir. Bir öteleme dönüşümü $e^{-2 \pi i h \xi}$ ile çarpar ve çarpmalar değişmelidir.
:::

::: solution exr:hht-even
@eq:hht-symmetry gereğince $f(-x) = f(x)$, $Hf(x) = -Hf(-x)$ verir. $f$ tek fonksiyonsa $-Hf(x) = H(f(- \, \cdot))(x) = -Hf(-x)$'tir, dolayısıyla $Hf$ çift fonksiyondur.
:::

::: solution exr:hht-sine
$b = \frac{1}{2 \pi}$ olsun. $\cos x$'in dönüşümü $\frac12 (\delta_b + \delta_{-b})$'dir. $-i \operatorname{sgn} \xi$ ile çarpımı $\frac{1}{2i} (\delta_b - \delta_{-b})$'dir ve bu, $\sin x$'in dönüşümüdür. Demek ki $H \cos = \sin$'dir. $\sin x$'in $\frac{1}{2i}(\delta_b - \delta_{-b})$ dönüşümü $-\frac12 (\delta_b + \delta_{-b})$'ye gider, dolayısıyla $H \sin = -\cos$'tur. Bu, @exr:plch-hilbert-cos ile uyuşur.
:::

::: solution exr:hht-transpose
@eq:hht-transpose gereğince özdeşlik $f, g \in S(\mathbb{R})$ için geçerlidir. $f_n, g_n \in S(\mathbb{R})$ ile $L^p$'de $f_n \to f$ ve $L^{p'}$'de $g_n \to g$ olsun. O zaman @thm:hht-riesz gereğince $L^p$'de $H f_n \to Hf$ ve $L^{p'}$'de $H g_n \to Hg$'dir. Hölder eşitsizliği gereğince iki integral de yakınsar.
:::

::: solution exr:hht-mean-zero
$I = \int f \ne 0$ olduğunu varsayalım. $R$'yi, $f_1 = f 1_{[-R, R]}$ ve $f_2 = f - f_1$, $\eta = \frac{1}{400}$ ile $\lVert f_2 \rVert_1 \le \eta |I|$'yı sağlayacak kadar büyük seçin. O zaman $|\int f_1| \ge \frac{399}{400} |I|$'dır. $T > 2R$ ve $T < |x| < 2T$ olan hemen her $x$ için @lem:hht-away şunu verir:
$$ \Big| H f_1(x) - \frac{1}{\pi x} \int f_1 \Big| \le \frac1\pi \int_{-R}^R |f(y)| \frac{|y|}{|x - y| |x|} \, dy \le \frac{2R}{\pi T^2} \lVert f \rVert_1 . $$
Demek ki $\frac{399}{800} > \frac14$ olduğundan büyük $T$ için orada $|H f_1(x)| \ge \frac{|I|}{4 \pi T}$'dir. @eq:hht-weak gereğince $|H f_2| > \frac{|I|}{8 \pi T}$ olan kümenin ölçüsü en çok $72 \pi \eta T < T$'dir. $T < |x| < 2T$ kümesinin ölçüsü $2T$'dir. Demek ki ölçüsü en az $T$ olan bir parça üzerinde $|Hf| \ge \frac{|I|}{8 \pi T}$'dir ve $|Hf|$'nin $T < |x| < 2T$ üzerindeki integrali en az $\frac{|I|}{8 \pi}$'dir. Bütün büyük $k$'ler için $T = 2^k$ üzerinden toplar ve $\int |Hf| = \infty$ elde ederiz; bu bir çelişkidir.
:::

::: solution exr:hht-square
$\eta$ ve $\xi - \eta$ aynı $s$ işaretini taşıyorsa $\xi$ de bu işareti taşır. Sol taraf $(-is)^2 = -1$, sağ taraf $1 + (-is)(-2is) = -1$'dir. İşaretleri farklıysa sol taraf $(-i)(i) = 1$'dir ve parantezdeki toplam $0$'dır.

$f$ ve $Hf$, $L^2$'de olduğundan @prop:plch-product, çarpımların dönüşümlerini her $\xi$ için verir. Özdeşlikle, $\xi \ne 0$ için
$$ \widehat{(Hf)^2}(\xi) = \int m(\eta) m(\xi - \eta) \hat f(\eta) \hat f(\xi - \eta) \, d\eta = \widehat{f^2}(\xi) + 2 m(\xi) \, \widehat{f \, Hf}(\xi) , $$
çünkü $m(\eta)$'lı ve $m(\xi - \eta)$'lı iki terim $\eta \to \xi - \eta$ değişken değiştirmesiyle eşittir. $f \, Hf \in L^1 \cap L^2$ olduğundan son terim $2 H(f \, Hf) \in L^2$'nin dönüşümüdür. Demek ki $L^1$'deki $(Hf)^2 - f^2$ fonksiyonunun ve $L^2$'deki $2 H(f \, Hf)$ fonksiyonunun ılımlı distribüsyon olarak dönüşümleri aynıdır ve bu fonksiyonlar hemen her yerde eşittir. Şimdi $f$ sınırlı olduğundan $f^2 \in L^2$'dir. Demek ki $(Hf)^2 \in L^2$'dir.
:::

::: solution exr:hht-dual-norm
@thm:hht-riesz teoreminin ispatının Adım 3'ü, $N_{p'}$ sonlu olunca her $p \in (1, \infty)$ için işler ve $N_p \le N_{p'}$ verir. Bunu $p$'ye ve $p'$'ye uygularız. Teoremin 2. maddesi gereğince uzayların tümü üzerindeki normlar $N_p$ ve $N_{p'}$'dir.
:::

::: solution exr:hht-l1-divergence
$S_N$, $L^1(\mathbb{T})$ üzerinde bir $\lambda_N$ normuyla sınırlıdır. $F_n$'ler Fejér çekirdekleri olsun, dolayısıyla $\lVert F_n \rVert_1 = 1$'dir. $N$ sabit tutulup $n \to \infty$ alındığında $F_n$'nin $|k| \le N$ olan katsayıları $1$'e yakınsar. Demek ki $S_N F_n$ düzgün olarak $D_N$ Dirichlet çekirdeğine yakınsar ve @ex:fejr-lebesgue-bounds gereğince $\lambda_N \ge \lVert D_N \rVert_1 \ge \frac{4}{\pi^2} \log(N + 1)$'dir. $S_N f$ her $f$ için $L^1$'de yakınsasaydı @thm:omap-banach-steinhaus gereğince $\lambda_N$ normları sınırlı olurdu.
:::

::: solution exr:hht-characterization
*$T$ bir çarpmadır.* $f$, $\mathcal{S}(\mathbb{R})$ Schwartz uzayında, $\tau_y g = g(\cdot - y)$ ve $h \in L^2$ olsun. $u \mapsto \langle Tu, h \rangle$ dönüşümü $L^2$ üzerinde süreklidir, dolayısıyla $L^2$'deki bir fonksiyonla iç çarpımdır. Fubini teoremi gereğince $f * g = \int f(y) \, \tau_y g \, dy$ integralinin altına girer ve
$$ \langle T(f * g), h \rangle = \int f(y) \langle T \tau_y g, h \rangle \, dy = \int f(y) \langle \tau_y (Tg), h \rangle \, dy = \langle f * Tg, h \rangle . $$
Demek ki $T(f * g) = f * Tg$'dir ve dönüşümü $\hat f \, \widehat{Tg} = m \hat f \hat g$'dir, burada $\hat g(\xi) = e^{-\pi \xi^2} > 0$'dır. $T$'nin sınırı, bütün $\varphi = \hat f \in \mathcal{S}(\mathbb{R})$ için $\int (|m|^2 - \lVert T \rVert^2) |\varphi|^2 \hat g^2 \, d\xi \le 0$ verir. $\varphi$'yi sınırlı bir aralığın gösterge fonksiyonuna yaklaştırırız. Demek ki $(|m|^2 - \lVert T \rVert^2) \hat g^2$'nin her sınırlı aralık üzerindeki integrali en çok $0$'dır ve hemen her yerde $|m| \le \lVert T \rVert$'dir. $f * g$ fonksiyonları $L^2$'de yoğundur: bütün $f$ için $\int \hat f \hat g \overline{\hat h} = 0$ ise $\hat g \hat h = 0$'dır. Demek ki bütün $f \in L^2$ için $\widehat{Tf} = m \hat f$'dir.

*Genleşmeler.* $T(f(r \, \cdot))$ ve $(Tf)(r \, \cdot)$'nin dönüşümleri $m(\xi) \frac1r \hat f(\frac\xi r)$ ve $\frac1r m(\frac\xi r) \hat f(\frac\xi r)$'dir. Demek ki her $r > 0$ için, hemen her $\xi$ için $m(\xi) = m(\frac\xi r)$'dir. Fubini teoremi gereğince, hemen her $r > 0$ için $m(\xi_0) = m(\frac{\xi_0}{r})$ olan bir $\xi_0 > 0$ vardır. Demek ki $m$, $(0, \infty)$ üzerinde hemen her yerde bir $c_+$ sabitidir ve aynı biçimde $(-\infty, 0)$ üzerinde bir $c_-$ sabitidir. $a = \frac12 (c_+ + c_-)$ ve $b = \frac i2 (c_+ - c_-)$ ile $m = a - i b \operatorname{sgn} \xi$ elde ederiz. Bu, 1. maddedir.

*Yansıma.* $T$ yansımayla ters değişmelidir, dolayısıyla $m(-\xi) = -m(\xi)$'dir. Demek ki $c_- = -c_+$ ve $a = 0$'dır.
:::

::: solution exr:hht-growth
@eq:hmx-power ve @thm:hht-stein-weiss gereğince ve $t > 0$ için $\frac{1}{\sinh t} = 2 \sum_{j \ge 0} e^{-(2j + 1) t}$ ile
$$ \lVert H 1_E \rVert_p^p = 2 p |E| \int_0^\infty \frac{\alpha^{p-1}}{\sinh \pi \alpha} \, d\alpha = 4 p |E| \sum_{j \ge 0} \frac{\Gamma(p)}{((2j + 1) \pi)^p} . $$
Toplam en az $1$'dir ve $\Gamma(p + 1) \ge \int_p^\infty t^p e^{-t} \, dt \ge p^p e^{-p}$'dir. Demek ki $N_p \ge \frac1\pi (4 \Gamma(p + 1))^{1/p} \ge \frac{p}{e \pi}$'dir. $p = 2$ için toplam $\frac{\pi^2}{8}$'dir ve sonuç, olması gerektiği gibi, $|E|$'dir. $p = 4$ için toplam $\frac{\pi^4}{96}$'dır ve $\frac{4 \cdot 24}{\pi^4} \cdot \frac{\pi^4}{96} = 1$'dir. Demek ki $\lVert H 1_E \rVert_4 = \lVert 1_E \rVert_4$ de geçerlidir.
:::

::: solution exr:hht-two-intervals
Burada $R(x) = \frac{x (x - 2)}{(x - 1)(x - 3)}$ ve $k > 1$'dir. $R = k$, $q(x) = (k - 1) x^2 - (4k - 2) x + 3k = 0$'dır. $q(1) = 1$, $q(2) = -k$ ve $q(3) = -3$'tür ve $q(x) \to \infty$'dur. Demek ki $(1, 2)$'de ve $(3, \infty)$'da birer kök vardır:
$$ r_{1,2} = \frac{2k - 1 \mp \sqrt{k^2 - k + 1}}{k - 1} . $$
$R = -k$, $(k + 1) x^2 - (4k + 2) x + 3k = 0$'dır. Sol taraf $x = 0, 1, 2, 3$'te $3k$, $-1$, $-k$, $3$'tür. Demek ki kökler $(0, 1)$'de ve $(2, 3)$'tedir:
$$ s_{1,2} = \frac{2k + 1 \mp \sqrt{k^2 + k + 1}}{k + 1} . $$
Dört aralık $(s_1, 1)$, $(1, r_1)$, $(s_2, 3)$, $(3, r_2)$'dir. ($1$ ve $3$ noktalarının ölçüsü $0$'dır.) Toplam uzunlukları $r_1 + r_2 - s_1 - s_2 = \frac{4k - 2}{k - 1} - \frac{4k + 2}{k + 1} = \frac{4k}{k^2 - 1} = \frac{2}{\sinh \pi \alpha}$'dır. $\{ H 1_E < -\alpha \}$ kümesi $\frac32$'ye göre ayna görüntüsüdür. Demek ki ölçü $\frac{4}{\sinh \pi \alpha}$'dır ve $|E| = 2$'dir. $\alpha = \frac12$ için kökler $r = 1.1086, 3.4163$ ve $s = 0.9019, 2.7539$'dur.
:::

::: solution exr:hht-cotangent
Çekirdek tek fonksiyondur, dolayısıyla $\varepsilon < |y| < \frac12$ üzerindeki integral $\int_\varepsilon^{1/2} (f(x - y) - f(x + y)) \cot(\pi y) \, dy$'dir. Fark en çok $2y \sup |f'|$'dir ve $y \cot \pi y \le \frac1\pi$'dir, dolayısıyla limit $(0, \frac12)$ üzerindeki integraldir.

$k \ge 1$ olmak üzere $f = e_k$ için bu, $-2i e_k(x) \int_0^{1/2} \sin(2 \pi k y) \cot(\pi y) \, dy$'dir. $\sin(2 \pi k y) \cot(\pi y) = 1 + 2 \sum_{j=1}^{k-1} \cos(2 \pi j y) + \cos(2 \pi k y)$ olduğundan son integral $\frac12$'dir ve sonuç $-i e_k(x)$'tir. $k \le -1$ için sonuç $i e_k(x)$, $k = 0$ için $0$'dır.

Genel $f$ için $\sum |k| |c_k(f)| \le \big( \sum_{k \ne 0} k^{-2} \big)^{1/2} \big( \sum k^4 |c_k(f)|^2 \big)^{1/2} < \infty$'dur, çünkü $f'' \in L^2$'dir. İntegrandda $e_k$'nin terimi en çok $4 \pi |k| |c_k(f)| \, y \cot \pi y \le 4 |k| |c_k(f)|$'dir. Demek ki toplam ile integralin yerini değiştirebiliriz ve $\sum_k (-i \operatorname{sgn} k) c_k(f) e_k(x) = \tilde f(x)$ elde ederiz.
:::

::: solution exr:hht-rademacher
$r_j$'ler $(0, 1)$ üzerinde ortonormaldir: $i < j$ için $r_i$ fonksiyonu, $r_j$'nin üzerlerindeki integrali $0$ olan aralıklarda sabittir. Demek ki $\sum a_j r_j$, $L^2(0, 1)$'de bir $f$'ye yakınsar. $I$, uzunluğu $2^{-n}$ olan bir dyadik aralık olsun. $j \le n$ için $r_j$ fonksiyonu $I$'nın içinde sabittir. $j > n$ için $r_j$'nin $2^{1-j}$ periyodu $2^{-n}$'yi böler, dolayısıyla $\int_I r_j = 0$'dır. Buna göre $I$'nın içindeki $x$ için
$$ \sum_{j \le n} a_j r_j(x) = \frac{1}{|I|} \int_I f \, dy . $$
Hemen her $x$ için sağ taraf $n \to \infty$ iken $f(x)$'e yakınsar. Gerçekten de $f(x)$'ten farkı en çok $\frac{1}{|I|} \int_{x - |I|}^{x + |I|} |f - f(x)| \, dy$'dir ve bu, her Lebesgue noktasında $0$'a yakınsar (@thm:ldiff-lebesgue-differentiation). @thm:hht-rademacher-menshov, $\sum |a_j|^2 (1 + \log_2 j)^2 < \infty$ koşulunu gerektirir. Bu sistem için logaritma gerekli değildir.
:::

::: solution exr:hht-best-constants
$1 < p < 2$ ve $0 < a < \frac1p$ olsun. $\operatorname{Im} z > 0$ için $\zeta = \frac{z+1}{z-1}$ sayısında $\operatorname{Im} \zeta < 0$'dır, dolayısıyla $\operatorname{Re}(i \zeta) > 0$'dır ve $G$ analitiktir. $|z| \to \infty$ iken $\zeta \to 1$ olduğundan büyük $|z|$ için $|G(z)| \le \frac{C}{|z|}$'dir. Gerçek $x \ne \pm 1$ için $i \zeta$'nın argümanı $|x| > 1$ ise $\frac\pi2$, $|x| < 1$ ise $-\frac\pi2$'dir. Demek ki sınır değerleri $u + iv$'dir, burada
$$ u = \cos \tfrac{\pi a}{2} \, (|\zeta|^a - 1) , \qquad v = \sin \tfrac{\pi a}{2} \, (\pm |\zeta|^a - 1) . $$

*$Hu = v$.* $t > 0$ olsun, $L^2$'de $G_t(x) = G(x + it) = u_t + i v_t$ olsun ve $\operatorname{Im} w > 0$ olsun. $\frac{G(z + it)}{z - \overline w}$ fonksiyonu $\operatorname{Im} z \ge 0$ için analitiktir ve büyük $|z|$ için en çok $C |z|^{-2}$'dir. Demek ki $\mathbb{R}$ üzerindeki integrali $0$'dır. $\frac{1}{x - \overline w}$'nin dönüşümü $-2 \pi i e^{-2 \pi i \overline w \xi} 1_{(0, \infty)}(\xi)$'dir ve Plancherel teoremi şunu verir:
$$ \int_0^\infty \hat G_t(-\xi) e^{-2 \pi i \overline w \xi} \, d\xi = 0 \qquad (\operatorname{Im} w > 0) . $$
$w = s + i$ için bu, integrallenebilir bir fonksiyonun $s$'deki dönüşümüdür, dolayısıyla $(-\infty, 0)$ üzerinde $\hat G_t = 0$'dır. $u_t$ ve $v_t$ gerçek olduğundan $(0, \infty)$ üzerinde $\hat u_t = \frac12 \hat G_t$ ve $\hat v_t = \frac{1}{2i} \hat G_t = -i \hat u_t$'dir ve $H u_t = v_t$'dir. $0 < t \le 1$ için, $|x| \le 2$ ise $|G_t(x)| \le C (1 + |x - 1|^{-a})$ ve $|x| > 2$ ise $|G_t(x)| \le \frac{C}{|x|}$'tir. $ap < 1$ olduğundan bu majorant $L^p$'dedir. Demek ki $L^p$'de $u_t \to u$ ve $v_t \to v$'dir ve $Hu = v$'dir.

*Oran.* $a \to \frac1p$ iken $|\zeta|^a$'nın $(0, 2)$ üzerindeki $\Lambda$ normu $\infty$'a gider. $(0, 2)$ dışında $u$ ve $v$'nin normları sınırlı kalır ve $(0, 2)$ üzerinde $1$ sayısı onları en çok $2^{1/p}$ kadar değiştirir. Demek ki
$$ N_p \ge \frac{\lVert v \rVert_p}{\lVert u \rVert_p} \ge \frac{\Lambda \sin \frac{\pi a}{2} - C}{\Lambda \cos \frac{\pi a}{2} + C} \longrightarrow \tan \frac{\pi}{2p} . $$
$p > 2$ için $N_p = N_{p'} \ge \tan \frac{\pi}{2p'} = \cot \frac{\pi}{2p}$'dir, çünkü $\frac{1}{p'} = 1 - \frac1p$'dir.
:::

::: solution exr:hht-kolmogorov-proof
$z = x + it$ için, $P_t(x) = \frac{1}{\pi} \frac{t}{x^2 + t^2}$ ve $Q_t(x) = \frac1\pi \frac{x}{x^2 + t^2}$ ile $F = P_t * f + i Q_t * f$'dir. Demek ki $\operatorname{Re} F \ge 0$'dır. $D = |F + \alpha|^2 = |F|^2 + 2 \alpha \operatorname{Re} F + \alpha^2$ olsun. O zaman $\operatorname{Re} \Phi = 1 - \frac{\alpha (\operatorname{Re} F + \alpha)}{D}$'dir. $D \ge \alpha (\operatorname{Re} F + \alpha)$ olduğundan $\operatorname{Re} \Phi \ge 0$'dır. $|F| \ge \alpha$ ise $D \ge 2 \alpha (\operatorname{Re} F + \alpha)$ ve $\operatorname{Re} \Phi \ge \frac12$'dir.

*İntegral.* $I = \lVert f \rVert_1$ olsun. $f$ kompakt destekli olduğundan $|z| \to \infty$ iken $F(z) = \frac{i I}{\pi z} + O(|z|^{-2})$ ve dolayısıyla $\Phi(z) = \frac{i I}{\pi \alpha z} + O(|z|^{-2})$'dir. Cauchy teoremi gereğince $\Phi$'nin $-\rho + it$'den $\rho + it$'ye integrali, bu doğru parçası üzerindeki üst yarım çember üzerinde alınan integralin negatifidir. $\rho \to \infty$ iken bu, $- \frac{i I}{\pi \alpha} \cdot i \pi = \frac I\alpha$'ya yakınsar. Demek ki $\int \operatorname{Re} \Phi(x + it) \, dx = \frac I\alpha$'dır ve
$$ |\{ x : |F(x + it)| \ge \alpha \}| \le \frac{2I}{\alpha} . $$

*Limit.* $P_t * f$ ve $Q_t * f$'nin dönüşümleri $e^{-2 \pi t |\xi|} \hat f$ ve $-i \operatorname{sgn} \xi \, e^{-2 \pi t |\xi|} \hat f$'dir. Demek ki $t \to 0$ iken $L^2$'de $F(\cdot + it) \to f + i Hf$'dir ve bir $t_n \to 0$ dizisi için bu yakınsaklık hemen her yerdedir. $|Hf(x)| > \alpha$ ise büyük $n$ için $|F(x + i t_n)| > \alpha$'dır. Fatou lemması $|\{ |Hf| > \alpha \}| \le \frac2\alpha \lVert f \rVert_1$ verir.

*Gerçek $f$.* $f^+$ ve $f^-$, normları $\beta, \gamma > 0$ olan pozitif ve negatif kısımlar olsun. $|Hf| > \alpha$ ise $|H f^+| > \frac{\beta \alpha}{\beta + \gamma}$ ya da $|H f^-| > \frac{\gamma \alpha}{\beta + \gamma}$'dır. Her kümenin ölçüsü en çok $\frac{2 (\beta + \gamma)}{\alpha}$'dır. Demek ki sabit $4$'tür.
:::

::: solution exr:hht-compute
```go file=examples/N13/hilbert/hilbert.go region=maximal
s, p, top := complex128(0), complex128(1), 0.0
for _, v := range c {
    p *= z
    s += v * p
    top = math.Max(top, cmplx.Abs(s))
}
```

Kod, $4n$ noktalı bir ızgaranın her $e^{2 \pi i x}$ noktası için bir kez çalışır ve `top` bu noktadaki maksimumdur. $f$'nin normu $1$'dir. $10$ seçim üzerinden ortalamalar şunlardır:

| $n$ | maksimumun normu | $\log_2 n + 1$ sınırı |
|---|---|---|
| $16$ | $1.17$ | $5$ |
| $64$ | $1.20$ | $7$ |
| $256$ | $1.22$ | $9$ |

Normlar $1.2$'ye yakın kalır, sınırın çok altındadır. Bu, $\mathcal{C}$ için $n$'ye bağlı olmayan bir sınır veren, $p = 2$ için Hunt teoremiyle uyumludur. Bütün $a_k$'ler eşitse norm, bu $n$'lerin her biri için $1.08$ ile $1.09$ arasındadır.
:::

::: solution exr:hht-lean
```lean
import Mathlib.Tactic.FieldSimp
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

example (x y z : ℝ) (h1 : x ≠ y) (h2 : y ≠ z) (h3 : z ≠ x) :
    1 / ((x - y) * (y - z)) + 1 / ((y - z) * (z - x)) + 1 / ((z - x) * (x - y)) = 0 := by
  have a := sub_ne_zero.mpr h1
  have b := sub_ne_zero.mpr h2
  have c := sub_ne_zero.mpr h3
  field_simp
  ring
```

Özdeşlik $\frac{1}{(x - y)(x - z)} = \frac{1}{(x - y)(y - z)} + \frac{1}{(x - z)(z - y)}$ olduğunu söyler. $\frac{1}{\pi^2} f(y) f(z)$ ile çarpar ve yakınsaklığa bakmadan $y$ ve $z$ üzerinden integral alırız. Sol taraf $(Hf(x))^2$ verir. Sağdaki her terim $H(f \, Hf)(x)$ verir. $f^2$ terimi bu biçimde görünmez, çünkü $y = z = x$ yakınındaki noktalardan gelir. Demek ki özdeşlik lemmayı açıklar ama ispatlamaz.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
