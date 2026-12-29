---
title: "Çözümler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/solutions.md
source_hash: "f5c50f94"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hske-opening
1. $(n - \frac12)^2 \pi^2 > 1000$, yani $n - \frac12 > 10.07$ gerekir. Böyle ilk $n$ 11'dir.
2. $f$'deki hata $10^{-6} / s_4 = 10^{-6} / (3.69 \cdot 10^{-4}) = 0.0027$'dir.
3. $(K f)(x) = x \int_0^1 y f(y) \, dy$'dir, dolayısıyla bütün $K f$ fonksiyonları $x$'in katlarıdır. $f = x$ için integral $\frac13$'tür. Demek ki sıfırdan farklı tek özdeğer $\frac13$'tür.
:::

::: answer chk:hske-expansion
1. Çekirdek $1 \cdot 1$'dir ve 1 sabitinin normu 1'dir. Demek ki $e_1 = \tilde e_1 = 1$ ile yalnızca bir tekil değer vardır: $s_1 = 1$.
2. $K e = -2 e = 2 \cdot (-e)$ olduğundan $s = 2$, $e_n = e$ ve $\tilde e_n = -e$'dir.
3. $\min q = \max q = c$ olduğundan ikisi de. Demek ki $\lambda_n = n^2 \pi^2 + c$'dir.
:::

::: answer chk:hske-schmidt
1. $L^2$'de hata $\big( \sum_{n \ge 2} s_n^2 \big)^{1/2} = 0.0491$'dir. Bütün $s_n^2$'lerin toplamı $\lVert k \rVert^2 = \frac16$'dır, dolayısıyla hata aynı zamanda $\big( \frac16 - \frac{16}{\pi^4} \big)^{1/2}$'dir. Operatör normunda hata $s_2 = \frac{4}{9 \pi^2} = 0.0450$'dir.
2. Madde 3'ü $A = B = T$ ve $m = n$ ile kullanın.
3. $A = K_1$, $B = K_2$, $m = 3$ ve $n$ yerine $n - 1$ ile madde 2, $s_{n+3}(K) \le s_4(K_1) + s_n(K_2) = s_n(K_2)$ verir.
:::

::: answer chk:hske-smooth
1. Sabit bir $y$ için $\min(x, y)$ fonksiyonu $x$'e göre mutlak süreklidir ve türevi $x < y$ için 1, $x > y$ için 0'dır. Demek ki $r = 1$ mümkündür ve $n^{3/2} s_n \to 0$'dır. Bu türev sıçrar, dolayısıyla $r = 2$ mümkün değildir. $\frac{1}{(n - \frac12)^2 \pi^2}$ kesin değerleri daha hızlı, $n^{-2}$ gibi azalır.
2. $x$'e göre $r$. mertebeden her türev modülce en çok $|b(y)|$'dir, dolayısıyla $L^2$'dedir. Demek ki her $r$ için $n^r s_n \to 0$'dır. $b$'nin pürüzsüz olmaması önemli değildir.
3. $P$'nin rankı en çok $r$'dir, dolayısıyla $s_{r+1}(P) = 0$'dır. O zaman @lem:hske-approximation-numbers lemmasının 2. maddesi $s_{r+j}(K) \le s_j(V^r D)$ verir.
:::

::: answer chk:hske-analytic
1. Yarı eksenler $\frac12 (2 + \frac12) = 1.25$ ve $\frac12 (2 - \frac12) = 0.75$'tir. Demek ki $1.2$, $E_2$'dedir, $1.3$ ve $0.8 i$ değildir.
2. $x$'e göre kutup $y + 2 \in [2, 3]$'tedir. $\frac12 (\rho + \frac1\rho)$ yarı ekseni 2'den küçükse, yani $\rho < 2 + \sqrt3 = 3.73$ ise, çekirdek $E_\rho$ üzerinde bütün $y$'ler için ortak bir sabitle sınırlıdır ve teorem uygulanabilir. $\rho = 2 + \sqrt3$ için 2 noktası $E_\rho$'nun kenarındadır. Demek ki $M(y) \ge \frac1y$'dir ve $M$, $L^2[0, 1]$'de değildir. Daha büyük $\rho$ için kutup, küçük $y$'lerde $E_\rho$'nun içindedir. Demek ki cevap $\rho < 2 + \sqrt3$'tür.
3. Çekirdek 6 tane $x^j b_j(y)$ çarpımının toplamıdır. Demek ki rankı en çok 6'dır ve $n \ge 7$ için $s_n = 0$'dır.
:::

::: answer chk:hske-weyl
1. Bir $\mu \ne 0$ özdeğeri varsa $|\mu_1|$ spektral yarıçaptır, çünkü spektrumun sıfırdan farklı bütün noktaları özdeğerdir. Ayrıca $s_1 = \lVert T \rVert$'dir.
2. $r = 2$ ile @thm:hske-smooth gereğince $n^{5/2} s_n \to 0$'dır. Demek ki $s_n \le C n^{-5/2}$'dir ve @cor:hske-weyl-sums, $|\mu_n| \le C e^{5/2} n^{-5/2}$ verir.
3. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ için $\mu_1 = \mu_2 = 1$ ve $s_1 s_2 = |\det A| = 1$'dir. $s_1^2 + s_2^2 = 3$ olduğundan iki tekil değer farklıdır. Demek ki $s_1 > 1 > s_2$'dir.
:::

::: answer chk:hske-picard
1. $(K f)(x) = x \int_0^1 y f(y) \, dy$'dir. Demek ki ancak ve ancak $g = c x$ ise bir çözüm vardır. $N(K)^\perp$ uzayı $y$'nin katlarından oluşur ve $\int_0^1 y \cdot 3 c y \, dy = c$ olduğundan $f^\dagger(y) = 3 c y$'dir.
2. Hata, $\sum |\delta_n|^2 \le 10^{-6}$ ile $\sum_{n \le 5} \frac{\delta_n}{s_n} e_n$'dir. Normu en çok $\frac{10^{-3}}{s_5} = 0.032$'dir ve $\tilde e_5$ yönündeki bir hata bu değere ulaşır.
3. İkisi de yanlıştır. @eq:hske-picard ifadesindeki toplam sonludur, dolayısıyla her $g \perp N(K^*)$ için bir çözüm vardır. $s_N$ son tekil değer ise bütün $f \in N(K)^\perp$ için $\lVert f \rVert \le \frac{1}{s_N} \lVert K f \rVert$'dir.
:::

::: answer chk:hske-tikhonov
1. Burada $s_1 = 1$ ve $e_1 = \tilde e_1 = 1$'dir. Demek ki $f_\alpha = \frac{1}{1 + \alpha}$'dır ve bu 1'e yakınsar.
2. Evet: $\delta^{1/2} \to 0$ ve $\delta^2 / \alpha = \delta^{3/2} \to 0$'dır. Sınır $\frac12 \delta^{3/4} + \frac12 \lVert w \rVert \, \delta^{1/4}$'tür. Demek ki hız $\delta^{1/4}$'tür; bu, $\alpha = \delta$ için olan $\delta^{1/2}$'den yavaştır.
3. Hayır. $(V^* w)(y) = \int_y^1 w(x) \, dx$ fonksiyonu süreklidir ve $y = 1$'de 0'dır.
:::

::: answer chk:hske-jentzsch
1. $f = 1$ için $1 \le (K 1)(x) \le 2$'dir. Demek ki @prop:hske-iteration önermesinin 1. maddesi $1 \le \rho \le 2$ verir.
2. Operatör öz-eşleniktir, dolayısıyla $\mu$ gerçektir ve bir özfonksiyonun gerçek ve sanal kısımları aynı denklemi sağlar. $w \ne 0$ gerçek değerli bir özfonksiyon olsun. $w \ge 0$ ya da $-w \ge 0$ ise @thm:hske-jentzsch teoreminin 3. maddesi gereğince $\mu = \rho$ olur. Demek ki $w$'nin hem pozitif hem negatif değerleri vardır.
3. İki yerde. Negatif olmayan ve integrali 0 olan sürekli bir fonksiyon her yerde 0'dır. Bu, $K |w| = \rho |w|$ verir. Ayrıca hemen her yerde eşit olan iki sürekli fonksiyon her yerde eşittir. Bu, her noktada $w = \zeta |w|$ verir.
:::

## Alıştırmalar

::: solution exr:hske-sum
1. $(K f)(x) = x \int f + \int y f(y) \, dy$'dir, dolayısıyla $\mu \ne 0$'a ait bir özfonksiyon $u = a + bx$ biçimindedir. O zaman $\int u = a + \frac b2$ ve $\int y u = \frac a2 + \frac b3$'tür ve $K u = \mu u$ şunu söyler:
$$ \mu a = \frac a2 + \frac b3 , \qquad \mu b = a + \frac b2 . $$
$(\mu - \frac12)^2 = \frac13$ ise 0'dan başka bir çözüm vardır. Demek ki $\mu = \frac12 \pm \frac{1}{\sqrt3}$, yani $1.0774$ ve $-0.0774$'tür. Çekirdek simetriktir, dolayısıyla tekil değerler bunların modülleridir: $s_1 = \frac{1}{\sqrt3} + \frac12 = 1.0774$ ve $s_2 = \frac{1}{\sqrt3} - \frac12 = 0.0774$.
2. $s_1^2 + s_2^2 = 2 \big( \frac14 + \frac13 \big) = \frac76$ ve $\int_0^1 \int_0^1 (x^2 + 2xy + y^2) \, dx \, dy = \frac13 + \frac12 + \frac13 = \frac76$'dır.
:::

::: solution exr:hske-bridge
1. @prop:hske-potential önermesinin ispatının 2. adımı gereğince, bu çekirdekli $G$ operatörü, $u(0) = u(1) = 0$ ile $u \mapsto -u''$'nün tersidir. Demek ki özfonksiyonları $e_n = \sqrt2 \sin n \pi x$, özdeğerleri $\frac{1}{n^2 \pi^2}$'dir ve şu geçerlidir:
$$ \min(x, y) - xy = \sum_{n=1}^\infty \frac{2}{n^2 \pi^2} \sin n\pi x \, \sin n\pi y . $$
Bu, @eq:hske-hermitian gereğince $L^2([0, 1]^2)$ içinde geçerlidir. Terimler mutlak değerce en çok $\frac{2}{n^2 \pi^2}$'dir, dolayısıyla seri düzgün yakınsar ve toplamı süreklidir. Hemen her yerde eşit olan iki sürekli fonksiyon her noktada eşittir.
2. Sol yan $\frac12 - \frac14 = \frac14$'tür. Sağda $\sin^2 \frac{n\pi}{2}$, $n$ tek sayı ise 1, çift sayı ise 0'dır. Demek ki $\frac14 = \frac{2}{\pi^2} \sum_{n \text{ tek sayı}} \frac{1}{n^2}$ ve $\sum_{m \ge 1} \frac{1}{(2m - 1)^2} = \frac{\pi^2}{8}$'dir.
:::

::: solution exr:hske-cosine
1. $\cos(x - y) = \cos x \cos y + \sin x \sin y$'dir. $\cos$ ve $\sin$ fonksiyonları, uzunluğu pozitif olan her aralıkta doğrusal bağımsızdır, dolayısıyla rank 2'dir.
2. $[0, 2\pi]$ üzerinde $\frac{\cos x}{\sqrt\pi}$ ve $\frac{\sin x}{\sqrt\pi}$ fonksiyonları ortonormaldir. Demek ki 1. maddedeki formül, $s_1 = s_2 = \pi$ ile, bir tekil değer açılımıdır (@prop:hske-kernel-expansion önermesinin 2. maddesi).
3. Her $\theta \in [0, \pi)$ için
$$ \cos(x - y) = \cos(x - \theta) \cos(y - \theta) + \sin(x - \theta) \sin(y - \theta) , $$
olur ve iki çarpımın normu $\pi$'dir. Demek ki birinci çarpım, rankı 1 ve hatası $\pi = s_2$ olan bir çekirdektir ve @thm:hske-schmidt gereğince rankı 1 olan hiçbir çekirdek daha iyi değildir. Farklı $\theta$'lar farklı çekirdekler verir. Bu, teoremdeki teklikle çelişmez, çünkü $s_1 = s_2$'dir.
:::

::: solution exr:hske-gram
1. $V$'nin çekirdeği $y < x$ için $v(x, y) = 1$ ve $y > x$ için 0'dır. Demek ki $V^* V$'nin çekirdeği
$$ \int_0^1 v(x, y) v(x, z) \, dx = \int_{\max(y, z)}^1 dx = 1 - \max(y, z) , $$
ve $V V^*$'ın çekirdeği $\int_0^1 v(x, y) v(z, y) \, dy = \min(x, z)$'dir.
2. $\int_0^1 (1 - x) \, dx = \frac12$ ve $\int_0^1 x \, dx = \frac12$'dir. İki sayı da $\int_0^1 \int_0^1 |v(x, y)|^2 \, dx \, dy = \sum s_n^2$'dir. $V^* V$ için önce $x$, $V V^*$ için önce $y$ üzerinden integral alırız.
:::

::: solution exr:hske-min-error
1. @thm:hske-schmidt gereğince $E_N^2 = \frac{1}{\pi^4} \sum_{n > N} (n - \frac12)^{-4}$'tür. $x^{-4}$ fonksiyonu dışbükeydir, dolayısıyla bir aralığın ortasındaki değeri en çok aralık üzerindeki ortalaması kadardır. Buradan şu çıkar:
$$ \sum_{n > N} \Big( n - \frac12 \Big)^{-4} \le \int_N^\infty x^{-4} \, dx = \frac{1}{3 N^3} . $$
Fonksiyon azalır, dolayısıyla $(n - \frac12)^{-4} \ge \int_{n - 1/2}^{n + 1/2} x^{-4} \, dx$'tir ve toplam en az $\int_{N + 1/2}^\infty x^{-4} \, dx = \frac{1}{3 (N + \frac12)^3}$'tür.
2. $N = 1507$ için üst sınır $0.99993 \cdot 10^{-6}$'dır. $N = 1506$ için alt sınır $1.000428 \cdot 10^{-6}$'dır. $E_N$ hatası $N$ büyüdükçe azalır.
:::

::: solution exr:hske-circle
1. $\varphi_n(x) = e^{2\pi i n x}$ olsun. Bu fonksiyonlar $L^2[0, 1]$'in bir tam ortonormal sistemidir ve $\int_0^1 \int_0^1 |c(x - y)|^2 \, dx \, dy = \lVert c \rVert^2$ olduğundan $k \in L^2([0, 1]^2)$'dir. $t = x - y$ ve 1 periyoduyla şu geçerlidir:
$$ (K \varphi_n)(x) = \int_0^1 c(t) e^{2\pi i n (x - t)} \, dt = \hat c(n) \varphi_n(x) . $$
$\mu \ne 0$ ve $f \ne 0$ ile $K f = \mu f$ ise bütün $n$'ler için $(\hat c(n) - \mu) \langle \varphi_n, f \rangle = 0$'dır ve en az bir $\langle \varphi_n, f \rangle$ 0 değildir. Demek ki $\mu$, $\hat c(n)$'lerden biridir. $|\zeta_n| = 1$ ile $\hat c(n) = |\hat c(n)| \zeta_n$ yazın. O zaman $L^2$ içinde
$$ k(x, y) = \sum_{\hat c(n) \ne 0} |\hat c(n)| \cdot \zeta_n \varphi_n(x) \cdot \overline{\varphi_n(y)} $$
olur, çünkü iki yan da aynı operatöre aittir. $\zeta_n \varphi_n$ fonksiyonları ortonormaldir. Demek ki tekil değerleri @prop:hske-kernel-expansion önermesinin 2. maddesi verir.
2. $K$, $(\varphi_n)$ sisteminde köşegendir. Demek ki ancak ve ancak bütün $\hat c(n)$'ler gerçek ise öz-eşleniktir. Bu, hemen her $t$ için $c(-t) = \overline{c(t)}$ demektir.
3. Kısmi integrasyon, $n \ne 0$ için $\hat c(n) = \frac{i}{2\pi n}$ ve $\hat c(0) = 0$ verir. Demek ki $s_{2m-1} = s_{2m} = \frac{1}{2\pi m}$ ve $n s_n \to \frac1\pi$'dir. Karede $y > x$ için $k(x, y) = x - y + \frac12$ ve $y < x$ için $x - y - \frac12$'dir. Demek ki sıçrama $-1$'dir ve $r = 0$, $a = -1$ ve $b = 1$ ile @eq:hske-jump de $\frac1\pi$ verir.
:::

::: solution exr:hske-abs
1. $x = 2x' - 1$ ve $y = 2y' - 1$ alın. $L^2[-1, 1]$'den $L^2[0, 1]$'e $f \mapsto \sqrt2 f(2x' - 1)$ dönüşümü üniterdir ve $K$'yi, $[0, 1]^2$ üzerinde çekirdeği $2 |2x' - 2y'| = 4 |x' - y'|$ olan operatöre götürür. Bunun tekil değerleri aynıdır. Her $y'$ için $x' \mapsto 4|x' - y'|$ fonksiyonu mutlak süreklidir ve türevi $4$ ya da $-4$'tür. Demek ki teorem $r = 1$ ile uygulanabilir.
2. $W^2$'nin çekirdeği $(x - y)_+$'dır. Demek ki $K = 2 W^2 - R$'dir; burada $R$'nin çekirdeği $x - y$, rankı 2'dir. 1\. maddedeki dönüşüm $W$'yi $2V$'ye götürür, dolayısıyla $s_n(W) = \frac{2}{(n - \frac12) \pi}$'dir. Şimdi $2n + 1 = 2 + (2n - 2) + 1$'dir ve $s_3(R) = 0$ ile @lem:hske-approximation-numbers lemmasının 2. maddesi, sonra da iki sayı için de $n - 1$ ile 3. maddesi şunu verir:
$$ s_{2n+1}(K) \le s_{2n-1}(2 W^2) \le 2 s_n(W)^2 = \frac{8}{(n - \frac12)^2 \pi^2} . $$
:::

::: solution exr:hske-equality
1. Normal bir matris, üniter bir $U$ ve köşegen bir $D$ ile $A = U D U^*$ biçimindedir. Demek ki $A^* A = U |D|^2 U^*$'dır ve tekil değerler $|\mu_1| \ge |\mu_2| \ge \cdots$'dir. Çarpımlar eşittir.
2. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ bloğunun tekil değerleri $s^2 + s'^2 = 3$ ve $s s' = 1$'i sağlar, dolayısıyla $s = \frac{\sqrt5 + 1}{2} = 1.618$ ve $s' = \frac{\sqrt5 - 1}{2} = 0.618$'dir. $A$ matrisinin tekil değerleri $s$, $s'$ ve $c$, özdeğerleri 1, 1 ve $c$'dir. $n = 2$ için @eq:hske-weyl ifadesinin sol yanı 1, sağ yanı $s \cdot \max(s', c)$'dir. Bu, ancak ve ancak $c \le \frac{\sqrt5 - 1}{2}$ ise 1'dir. Matris normal değildir: $A A^*$'ın ilk elemanı 2, $A^* A$'nın ilk elemanı 1'dir. Demek ki bir tane $n$ için eşitlik bir matrisi normal yapmaz.
:::

::: solution exr:hske-picard-volterra
1. $(V^* h)(y) = \int_y^1 h(x) \, dx$'tir. Bu, bütün $y$'ler için 0 ise hemen her yerde $h = 0$'dır. Demek ki $N(V^*) = \{0\}$'dır ve @thm:hske-picard, toplamın ancak ve ancak $V f = g$'nin bir $f \in L^2[0, 1]$ çözümü varsa sonlu olduğunu söyler. Mutlak sürekli fonksiyonlar için temel teorem (@thm:ldiff-ftc) gereğince bu, $g$'nin, $g(0) = 0$ ve $g' = f \in L^2[0, 1]$ olan mutlak sürekli bir fonksiyona hemen her yerde eşit olduğu anlamına gelir. Ayrıca $N(V) = \{0\}$'dır. Demek ki çözüm $f^\dagger = g'$ ve toplam $\lVert f^\dagger \rVert^2 = \int_0^1 |g'|^2$'dir.
2. $g = 1$ için $\langle \tilde e_n, g \rangle = \sqrt2 \, \frac{1 - \cos \omega_n}{\omega_n} = \frac{\sqrt2}{\omega_n}$'dir. Demek ki toplamın her terimi 2'dir ve toplam sonsuzdur: $g(0) \ne 0$'dır. $g = x$ için kısmi integrasyon $\langle \tilde e_n, g \rangle = \sqrt2 \, \frac{\sin \omega_n}{\omega_n^2} = \pm \frac{\sqrt2}{\omega_n^2}$ verir. Terimler $\frac{2}{\omega_n^2}$'dir ve toplamları $\frac{8}{\pi^2} \sum \frac{1}{(2n - 1)^2} = 1 = \int_0^1 |g'|^2$'dir.
:::

::: solution exr:hske-tikhonov-unique
1. Bir Hilbert uzayında paralelkenar yasası $\frac12 \lVert a \rVert^2 + \frac12 \lVert b \rVert^2 - \lVert \frac{a + b}{2} \rVert^2 = \frac14 \lVert a - b \rVert^2$ verir. Bunu $a = Kf - g$, $b = Kh - g$ için ve $a = \sqrt\alpha f$, $b = \sqrt\alpha h$ için kullanın. İki denklemi toplayın.
2. $m = \inf_C \Phi_\alpha \ge 0$ ve $f_j \in C$, $\Phi_\alpha(f_j) \to m$ olsun. $\frac12 (f_i + f_j)$ orta noktası $C$'dedir, dolayısıyla $\Phi_\alpha$ orada en az $m$'dir. Madde 1 gereğince şu geçerlidir:
$$ \frac\alpha4 \lVert f_i - f_j \rVert^2 \le \frac12 \Phi_\alpha(f_i) + \frac12 \Phi_\alpha(f_j) - m \to 0 \qquad (i, j \to \infty) . $$
Demek ki $(f_j)$ bir Cauchy dizisidir. $f$ limiti kapalı $C$ kümesindedir ve $\Phi_\alpha$ sürekli olduğundan $\Phi_\alpha(f) = m$'dir. $h \in C$ ikinci bir minimum noktası ise $f$ ve $h$ için aynı eşitsizlik $\frac\alpha4 \lVert f - h \rVert^2 \le m - m = 0$ verir.
3. $c = \int_0^1 f$ olsun. O zaman $\Phi_\alpha(f) = |c + 1|^2 + \alpha \lVert f \rVert^2$'dir. $L^2[0, 1]$ üzerinde $s_1 = 1$ ile @eq:hske-tikhonov formülü $f = -\frac{1}{1 + \alpha}$ sabitini verir. $f \ge 0$ için $c \ge 0$'dır, dolayısıyla $\Phi_\alpha(f) \ge 1$'dir ve eşitlik yalnızca $f = 0$ için vardır. Demek ki bu küme üzerindeki minimum noktası 0'dır. Burada bu nokta, birinci çözümde negatif değerlerin yerine 0 koyarak da elde edilir. Başka çekirdekler için bu genel olarak doğru değildir.
:::

::: solution exr:hske-landweber
1. $K^*$'ın görüntü kümesi $e_n$'lerin kapalı germesindedir, dolayısıyla bütün $f_m$'ler bu germededir. $x_m = \langle e_n, f_m \rangle$, $s = s_n$ ve $c = \langle \tilde e_n, g \rangle$ olsun. O zaman $x_0 = 0$ ve $x_{m+1} = (1 - s^2) x_m + s c$'dir. Tümevarımla $x_m = \frac{1 - (1 - s^2)^m}{s} \, c$'dir.
2. @thm:hske-picard teoreminin ispatı gereğince $\langle \tilde e_n, g \rangle = s_n \langle e_n, f^\dagger \rangle$'dir. Demek ki şu geçerlidir:
$$ f^\dagger - f_m = \sum_n (1 - s_n^2)^m \langle e_n, f^\dagger \rangle \, e_n . $$
$0 < s_n \le \lVert K \rVert < 1$ olduğundan her çarpan $[0, 1)$'dedir ve 0'a yakınsar. Toplamlar için baskın yakınsaklık gereğince $\lVert f^\dagger - f_m \rVert \to 0$'dır.
3. $f_m^\delta - f_m$ fonksiyonunun katsayıları, $\varphi(s) = \frac{1 - (1 - s^2)^m}{s}$ ile, $\varphi(s_n) \langle \tilde e_n, g^\delta - g \rangle$'dir. Bernoulli eşitsizliği gereğince $(1 - s^2)^m \ge 1 - m s^2$'dir. Demek ki $\varphi(s) \le \min(\frac1s, ms) \le \sqrt m$'dir ve Bessel eşitsizliği sınırı verir. Toplam hata en çok $\sqrt m \, \delta + \lVert f_m - f^\dagger \rVert$'dir. $m(\delta) \to \infty$ ve $m(\delta) \, \delta^2 \to 0$ ise, örneğin $\frac1\delta$'ya yakın $m$ için, hata 0'a yakınsar. Adım sayısı $\frac1\alpha$'nın işini görür.
:::

::: solution exr:hske-one-plus-xy
1. $K u = \int u + x \int y u$'dur, dolayısıyla $u = a + bx$ ve $\mu a = a + \frac b2$, $\mu b = \frac a2 + \frac b3$'tür. Bu, $(\mu - 1)(\mu - \frac13) = \frac14$ verir, dolayısıyla $\mu = \frac{4 \pm \sqrt{13}}{6}$, yani $1.26759$ ve $0.06574$'tür. $a = 1$ için $b = 2 (\mu - 1)$'dir. Özfonksiyonlar $1 + 0.5352 x$ ve $1 - 1.8685 x$'tir. Birincisi $[0, 1]$ üzerinde pozitiftir. İkincisi $x = 0.5352$'de işaret değiştirir.
2. $f_0 = 1$ için $f_1 = K 1 = 1 + \frac x2$ elde ederiz ve oran $m_0 = 1$ ile $M_0 = \frac32$ arasındadır. Sonra şu gelir:
$$ (K f_1)(x) = \int_0^1 \Big( 1 + \frac y2 \Big) dy + x \int_0^1 \Big( y + \frac{y^2}{2} \Big) dy = \frac54 + \frac23 x . $$
$\big( \frac54 + \frac23 x \big) / \big( 1 + \frac x2 \big)$ oranı $x$'e göre monotondur. Demek ki $m_1 = \frac54 = 1.25$ ve $M_1 = \frac{23}{18} = 1.2778$'dir.
:::

::: solution exr:hske-hoelder
1. Bölmenin $Z$ aralığındaki $x$'ler için $d_N(x, y) = N \int_Z d(x', y) \, dx'$ olsun. Bu, bir $Z$ aralığının gösterge fonksiyonu ile $y$'nin bir fonksiyonunun $N$ çarpımının toplamıdır. $y$'nin fonksiyonları, Cauchy-Schwarz eşitsizliği ve Fubini teoremi gereğince $L^2(I)$'dadır. Demek ki $D_N$ operatörünün rankı en çok $N$'dir. $Z$'nin iki noktası arasındaki uzaklık en çok $\frac1N$'dir, dolayısıyla $|d(x, y) - d_N(x, y)| \le L(y) N^{-\alpha}$ ve $\lVert d - d_N \rVert \le \lVert L \rVert N^{-\alpha}$'dır. $s_{N+1}(D_N) = 0$ ile @lem:hske-approximation-numbers lemmasının 2. maddesi gereğince
$$ s_{2N}(D) \le s_N(D - D_N) \le \frac{\lVert d - d_N \rVert}{\sqrt N} \le \lVert L \rVert \, N^{-1/2 - \alpha} , $$
olur, çünkü $N s_N(T)^2 \le \sum_j s_j(T)^2$'dir.
2. @thm:hske-smooth teoreminin ispatındaki $K = P + V^r D$'yi alır ve lemmanın 3. maddesini $r$ kez kullanırız. $(r + 2) n = r + r (n - 1) + 2n$ olduğundan şu geçerlidir:
$$ s_{(r + 2) n}(K) \le s_{r(n - 1) + 2n}(V^r D) \le s_n(V)^r \, s_{2n}(D) \le \Big( \frac{2}{\pi n} \Big)^r \lVert L \rVert \, n^{-1/2 - \alpha} . $$
$m \ge r + 2$ için $(r + 2) n \le m < (r + 2)(n + 1) \le 2 (r + 2) n$ olan $n$'yi alın. O zaman $s_m(K) \le s_{(r+2)n}(K) \le C n^{-r - 1/2 - \alpha} \le C' m^{-r - 1/2 - \alpha}$'dır.
:::

::: solution exr:hske-tikhonov-order
$f^\dagger \ne 0$ olduğunu varsayın.

1. $\alpha f_\alpha + K^* K f_\alpha = K^* g = K^* K f^\dagger$'den $(\alpha I + K^* K)(f^\dagger - f_\alpha) = \alpha f^\dagger$ elde ederiz. Demek ki $\alpha \lVert f^\dagger \rVert \le (\alpha + \lVert K \rVert^2) \lVert f_\alpha - f^\dagger \rVert$'dir. $g^\delta = g$ seçimine izin vardır, dolayısıyla $\lVert f_{\alpha(\delta)} - f^\dagger \rVert = o(\delta^{2/3})$'tür. Buradan $\frac{\alpha(\delta)}{\alpha(\delta) + \lVert K \rVert^2} = o(\delta^{2/3})$ çıkar. Demek ki $\alpha(\delta) \to 0$'dır ve o zaman $\alpha(\delta) = o(\delta^{2/3})$'tür.
2. Sonsuz sayıda tekil değer vardır, dolayısıyla $j \to \infty$ için $\delta = s_j^3 \to 0$'dır. $g^\delta = g + \delta \tilde e_j$ için @eq:hske-tikhonov şunu verir:
$$ f_\alpha^\delta - f_\alpha = \frac{s_j \delta}{s_j^2 + \alpha} \, e_j . $$
Burada $\alpha = o(\delta^{2/3}) = o(s_j^2)$'dir. Demek ki bütün büyük $j$'ler için $\alpha \le s_j^2$'dir ve norm en az $\frac{\delta}{2 s_j} = \frac12 s_j^2 = \frac12 \delta^{2/3}$'tür. Ama hipotez gereğince hem $f_\alpha^\delta$'nın hem $f_\alpha$'nın $f^\dagger$'ye uzaklığı $o(\delta^{2/3})$'tür. Bu bir çelişkidir.

Demek ki $f^\dagger = 0$'dır. Başka her çözüm için hiçbir $\alpha$ kuralı $\delta^{2/3}$'ten iyi bir hız vermez. @prop:hske-rates önermesinin 2. maddesindeki sınır, bu yöntemin yapabileceğinin en iyisidir.
:::

::: solution exr:hske-schur
1. Listeyi, eşit özdeğerler yan yana duracak biçimde düzenleriz. Her $E(\nu)$ uzayı sonlu boyutludur ve değişmezdir. @thm:spec-schur gereğince, $T$'nin, köşegeninde $\nu$ ile, üst üçgensel olduğu bir tabanı vardır. Bu tabanları listenin sırasıyla art arda koyarız. Sonuç, $T x_n - \mu_n x_n$, $x_1, \dots, x_{n-1}$'in $M_{n-1}$ germesinde olacak biçimde, doğrusal bağımsız vektörlerin bir $x_1, x_2, \dots$ dizisidir (@thm:jor-decomposition). Gram-Schmidt yöntemi, aynı $M_n$ germeleriyle ortonormal $\varphi_n$'ler verir ve bir $c_n$ sayısı için $\varphi_n - c_n x_n \in M_{n-1}$'dir. Germeler değişmezdir. Demek ki $T \varphi_n - \mu_n \varphi_n \in M_{n-1}$ ve $\langle \varphi_n, T \varphi_n \rangle = \mu_n$'dir.
2. $(\varphi_n)$'yi bir $(z_m)$ ortonormal sistemiyle tam bir sisteme tamamlayın. O zaman şu geçerlidir:
$$ \lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \lVert T \varphi_n \rVert^2 + \sum_m \lVert T z_m \rVert^2 \ge \sum_n |\langle \varphi_n, T \varphi_n \rangle|^2 = \sum_n |\mu_n|^2 . $$
3. Eşitlik olduğunu varsayın. O zaman bütün $m$'ler için $T z_m = 0$'dır. Ayrıca $\lVert T \varphi_n \rVert = |\mu_n|$'dir. $T \varphi_n - \mu_n \varphi_n$ vektörü $\varphi_n$'ye ortogonaldir, dolayısıyla $\lVert T \varphi_n \rVert^2 = |\mu_n|^2 + \lVert T \varphi_n - \mu_n \varphi_n \rVert^2$ ve $T \varphi_n = \mu_n \varphi_n$'dir. Demek ki $T$, bir tam ortonormal sistemde köşegendir ve $T T^* = T^* T$'dir.

Şimdi $T$ normal olsun. O zaman $T - \mu$ normaldir ve bütün $x$'ler için $\lVert (T - \mu) x \rVert = \lVert (T^* - \bar\mu) x \rVert$'dir. Demek ki $T x = \mu x$, $T^* x = \bar\mu x$'i gerektirir. Tümevarımla $T \varphi_n = \mu_n \varphi_n$ olduğunu gösteririz. $j < n$ için $T^* \varphi_j = \bar\mu_j \varphi_j$ olduğunu biliyoruz, dolayısıyla $\langle \varphi_j, T \varphi_n \rangle = \langle T^* \varphi_j, \varphi_n \rangle = \mu_j \langle \varphi_j, \varphi_n \rangle = 0$'dır. Ama $T \varphi_n - \mu_n \varphi_n$ bu $\varphi_j$'lerin germesindedir, dolayısıyla 0'dır.

Geriye, bütün $\varphi_n$'lere ortogonal olan vektörlerin $Z$ uzayında $T = 0$ olduğunu göstermek kalır. Önceki gibi, $T$ ve $T^*$, $Z$'yi $Z$'nin içine gönderir. $S$, $T$'nin $Z$'ye kısıtlanışı olsun. $S$ kompakttır ve $E(\nu)$, $\varphi_n$'lerin germesinde olduğundan hiçbir $\nu \ne 0$ özdeğeri yoktur. $S \ne 0$ ise $S^* S$'nin bir $s^2 > 0$ özdeğeri vardır ve $F$ özuzayı sonlu boyutludur. $S$, $S^* S$ ile değişmeli olduğundan $F$'yi $F$'nin içine gönderir. Demek ki $S$'nin $F$'de, bir $\nu$ özdeğerine ait bir özvektörü vardır. $F$ üzerinde $\lVert S z \rVert = s \lVert z \rVert$ olduğundan $|\nu| = s \ne 0$'dır; bu bir çelişkidir. Demek ki $S = 0$'dır ve eşitlik vardır.
:::

::: solution exr:hske-heat
1. Çekirdeği $k(x, y) = \frac2\pi \sum_{n \ge 1} e^{-n^2 T} \sin nx \, \sin ny$ olmak üzere $g = K f$'dir. $e_n$'ler ortonormaldir, dolayısıyla bu, $s_n = e^{-n^2 T}$ ve $\tilde e_n = e_n$ ile tekil değer açılımıdır.
2. $e_n$'ler $L^2(0, \pi)$'nin bir tam ortonormal sistemidir, dolayısıyla $N(K^*) = \{0\}$'dır. Picard ölçütü gereğince ancak ve ancak $\sum_n e^{2 n^2 T} |\langle e_n, g \rangle|^2 < \infty$ olan $g$'ler için bir $f$ vardır. Bu, $g$ üzerine güçlü bir koşuldur: her $m$ için $n^m \langle e_n, g \rangle \to 0$ verir.
3. Çarpan $\frac{1}{s_{10}} = e^{100 \cdot 0.1} = e^{10} = 22026$'dır. $e_n$ yönünde hata en çok $10^{-3} e^{n^2 T}$'dir. $0.1 \, n^2 \le \ln 100$, dolayısıyla $n \le 6.79$ ise bu en çok $0.1$'dir. 6 terim alabiliriz. Altıncı terim en çok $0.0366$'lık bir hata verir, yedincisi ise $0.134$'lük bir hata verebilirdi.
4. $K$ öz-eşleniktir. $f = K^* w = K w$ koşulu, $f$'nin kendisinin, bir $w \in L^2$ başlangıcı için $T$ süresinden sonraki sıcaklık olduğunu söyler. Katsayılarla, $\sum e^{2 n^2 T} |\langle e_n, f \rangle|^2 < \infty$'dur. $f = K^* K w$ koşulu, $f$'nin $2T$ süresinden sonraki sıcaklık olduğunu söyler. Demek ki çubuğun, 0 anından önce $T$ ya da $2T$ süresince zaten soğumakta olması gerekir. Sıçraması olan bir $f$ başlangıcı iki koşulun hiçbirini sağlamaz.
:::

::: solution exr:hske-power
1. $k_p$ çekirdeği süreklidir ve $(K^{\mathsf T})^p$'nin çekirdeği $k_p$'nin devrik çekirdeğidir. Demek ki @thm:hske-jentzsch, $K^p$ için geçerlidir. Teorem, $K^p u = \rho_p u$ ve $(K^{\mathsf T})^p v = \rho_p v$ olan $\rho_p > 0$, $u > 0$ ve $v > 0$ verir.

*Varlık.* $K^p (K u) = K (K^p u) = \rho_p K u$'dur. $\rho_p$, $K^p$'nin basit bir özdeğeri olduğundan bir $\rho \in \mathbb{C}$ ile $K u = \rho u$'dur. $k \ge 0$ ve $u > 0$'dan $\rho \ge 0$ elde ederiz ve $\rho^p = \rho_p > 0$'dır. Demek ki $\rho > 0$'dır. Aynı biçimde $\rho' > 0$ ile $K^{\mathsf T} v = \rho' v$ ve $\rho'^p = \rho_p$'dir. Demek ki $\rho' = \rho$'dur.

*İfade 1.* $(\rho - K)^m w = 0$ ise $(\rho^p - K^p)^m w = 0$'dır, çünkü $\rho^p - K^p$, $\rho - K$ ile $K$'nin bir polinomunun çarpımıdır. Demek ki $w$, $u$'nun bir katıdır.

*İfade 2.* $w \ne 0$ ile $K w = \mu w$ olsun. O zaman $K^p w = \mu^p w$ ve $|\mu|^p \le \rho^p$'dir. $|\mu| = \rho$ ise $\mu^p$, $K^p$'nin modülü $\rho_p$ olan bir özdeğeridir. Demek ki $\mu^p = \rho_p$'dir ve $w$, $u$'nun bir katıdır. O zaman $\mu = \rho$'dur.

*İfade 3.* $w \ge 0$ ve $w \ne 0$ ise $K^p w = \mu^p w$, $\mu^p = \rho_p$ ve $w = tu$ verir. Demek ki $\mu = \rho$'dur.

2. $k_2(x, y) = \int_{-1}^1 |x - z| \, |z - y| \, dz > 0$'dır, çünkü integralin altındaki fonksiyon süreklidir, negatif değildir ve $z$'nin en çok iki değeri için 0'dır. Demek ki madde 1, $p = 2$ ile uygulanabilir.

$\rho u = \int_{-1}^1 |x - y| u(y) \, dy$ ise $\rho u'' = 2u$'dur. Bu yüzden $\kappa^2 = \frac2\rho$ ile $u(x) = \cosh \kappa x$'i deneriz. $w = K u$ olsun. Bu fonksiyon çift fonksiyondur ve $w'' = 2 \cosh \kappa x$'tir. Demek ki $w = \frac{2}{\kappa^2} \cosh \kappa x + C$'dir ve ancak ve ancak $C = 0$ ise $K u = \rho u$ geçerlidir. $x = 1$'de $w(1) = \int_{-1}^1 (1 - y) \cosh \kappa y \, dy = \frac{2 \sinh \kappa}{\kappa}$'dır. Demek ki $C = 0$, $\kappa \tanh \kappa = 1$ demektir. Sol yan 0'dan $\infty$'a büyür, dolayısıyla tam olarak bir çözüm vardır: $\kappa = 1.19968$ ve $\rho = \frac{2}{\kappa^2} = 1.3896$. $u = \cosh \kappa x$ fonksiyonu pozitiftir. İfade 3 gereğince özdeğeri en büyük özdeğerdir.
:::

::: solution exr:hske-blur
Kuralı `Midpoint(100, 0, 1)`, tekil değerleri ve tekil fonksiyonları `Singular` verir. $f_\alpha^\delta$'yı `System.Tikhonov` hesaplar. Program `TestBlur` ve `TestBestAlpha` testlerindedir.

1. Tekil değerler $s_1 = 0.989$, $s_5 = 0.760$, $s_{10} = 0.335$, $s_{15} = 0.0866$, $s_{20} = 0.0135$, $s_{25} = 0.0013$ ve $s_{30} = 0.000078$'dir. $g$'nin normu $0.494$'tür. $\varepsilon$'un üç değeri için $\delta / \lVert g \rVert$ bağıl hatası $0.11$, $0.011$ ve $0.0011$'dir. Bunun üstünde sırasıyla 14, 20 ve 25 tekil değer vardır.
2. Paketteki rastgele sayılar şu $\lVert f_\alpha^\delta - f \rVert$ hatalarını verir. $f$'nin normu $0.548$'dir.

| $\varepsilon$ | $\delta$ | $\alpha = \delta$ | $\alpha = \delta^2$ | $\alpha = 10^{-8}$ | en küçük hata ve $\alpha$'sı |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 0.0550 | 0.142 | 0.169 | 22.8 | 0.137, 0.032 |
| 0.01 | 0.00550 | 0.116 | 0.112 | 2.30 | 0.104, 0.00018 |
| 0.001 | 0.000550 | 0.103 | 0.129 | 0.257 | 0.096, 0.00001 |

3. Tekil değerler hızlı azalır. Demek ki 100 kat daha iyi veri yalnızca 11 tekil fonksiyon daha verir. Ama $f$'nin iki sıçraması vardır ve katsayıları yavaş azalır. $f$'nin, $n > 25$ olan $s_n$'lere ait parçasının normu hâlâ $0.089$'dur. Hata, pürüzsüz bir toplamın $f$'yi izleyemediği iki sıçramanın yakınındadır. Her $K^* w$ fonksiyonu pürüzsüz olduğundan burada bir kaynak koşulu sağlanmaz.
:::

::: solution exr:hske-lean-diagonal
Madde 1'in ispatı @lem:hske-approximation-numbers lemmasınınkidir. $P$ doğrusal dönüşümü $x$'i, $i > N$ olan $x_i$ bileşenlerine götürür. $x \mapsto (F x, P x)$ dönüşümü, $n$ boyutlu bir uzaydan, boyutu en çok $N + (n - 1 - N) < n$ olan bir uzaya gider. Demek ki $F x = 0$ olan ve $i > N$ için $x_i = 0$ olan bir $x \ne 0$ vardır. Öteki bileşenler için $d_N |x_i| \le |d_i x_i|$'dir. İndis 0'dan başlar, dolayısıyla $d_N$, $s_{N+1}$'dir. Birinci lemma iki normu bileşen bileşen karşılaştırır ve onu iki madde de kullanır.

```lean
import Mathlib.Analysis.InnerProductSpace.PiL2
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

abbrev E (n : ℕ) := EuclideanSpace ℝ (Fin n)

/-- The operator `x ↦ (d i * x i)`. -/
def diag {n : ℕ} (d : Fin n → ℝ) (x : E n) : E n :=
  WithLp.toLp 2 fun i => d i * x i

theorem norm_le_of_abs_le {n : ℕ} {a b : E n} (h : ∀ i, |a i| ≤ |b i|) : ‖a‖ ≤ ‖b‖ := by
  rw [EuclideanSpace.norm_eq, EuclideanSpace.norm_eq]
  refine Real.sqrt_le_sqrt (Finset.sum_le_sum fun i _ => ?_)
  simpa [sq_abs] using pow_le_pow_left₀ (abs_nonneg _) (h i) 2

/-- Part 1: no map of rank at most `N` is closer to `diag d` than `d N`. -/
theorem le_norm_diag_sub {n N : ℕ} (d : Fin n → ℝ) (hd : Antitone d) (h0 : ∀ i, 0 ≤ d i)
    (hN : N < n) (F : E n →ₗ[ℝ] E n) (hF : finrank ℝ (LinearMap.range F) ≤ N) :
    ∃ x : E n, x ≠ 0 ∧ d ⟨N, hN⟩ * ‖x‖ ≤ ‖diag d x - F x‖ := by
  -- the coordinates with an index larger than `N`
  let P : E n →ₗ[ℝ] (Set.Ioi (⟨N, hN⟩ : Fin n) → ℝ) :=
    { toFun := fun x i => x i
      map_add' := fun _ _ => rfl
      map_smul' := fun _ _ => rfl }
  have hlt : finrank ℝ (LinearMap.range F × (Set.Ioi (⟨N, hN⟩ : Fin n) → ℝ))
      < finrank ℝ (E n) := by
    rw [finrank_prod, finrank_fintype_fun_eq_card, finrank_euclideanSpace_fin,
      Fintype.card_ofFinset, Fin.card_Ioi]
    simp only
    omega
  obtain ⟨x, hx, hx0⟩ := Submodule.exists_mem_ne_zero_of_ne_bot
    (LinearMap.ker_ne_bot_of_finrank_lt (f := F.rangeRestrict.prod P) hlt)
  have hpair := LinearMap.mem_ker.mp hx
  have hFx : F x = 0 := congrArg Subtype.val (congrArg Prod.fst hpair)
  have hPx : ∀ i, (⟨N, hN⟩ : Fin n) < i → x i = 0 := fun i hi =>
    congrFun (congrArg Prod.snd hpair) ⟨i, hi⟩
  refine ⟨x, hx0, ?_⟩
  rw [hFx, sub_zero, ← abs_of_nonneg (h0 ⟨N, hN⟩), ← Real.norm_eq_abs, ← norm_smul]
  refine norm_le_of_abs_le fun i => ?_
  rcases lt_or_ge (⟨N, hN⟩ : Fin n) i with hi | hi
  · simp [diag, hPx i hi]
  · simp only [diag, PiLp.smul_apply, smul_eq_mul, abs_mul]
    exact mul_le_mul_of_nonneg_right (abs_le_abs_of_nonneg (h0 _) (hd hi)) (abs_nonneg _)

/-- Part 2: the first `N` entries of `diag d` reach this distance. -/
theorem norm_diag_sub_le {n N : ℕ} (d : Fin n → ℝ) (hd : Antitone d) (h0 : ∀ i, 0 ≤ d i)
    (hN : N < n) (x : E n) :
    ‖diag d x - diag (fun i => if i.1 < N then d i else 0) x‖ ≤ d ⟨N, hN⟩ * ‖x‖ := by
  rw [← abs_of_nonneg (h0 ⟨N, hN⟩), ← Real.norm_eq_abs, ← norm_smul]
  refine norm_le_of_abs_le fun i => ?_
  by_cases hi : i.1 < N
  · simp only [diag, hi, ite_true, PiLp.sub_apply, sub_self, abs_zero]
    exact abs_nonneg _
  · have hle : (⟨N, hN⟩ : Fin n) ≤ i := not_lt.mp hi
    simp only [diag, hi, ite_false, zero_mul, PiLp.sub_apply, sub_zero, PiLp.smul_apply,
      smul_eq_mul, abs_mul]
    exact mul_le_mul_of_nonneg_right (abs_le_abs_of_nonneg (h0 _) (hd hle)) (abs_nonneg _)
```
:::
