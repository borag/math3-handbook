---
title: "Çözümler"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/solutions.md
source_hash: "ac2048b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hip-opening
1. $(\frac12, \frac16)$ ile $(\frac14, \frac14)$'ün orta noktası $(\frac38, \frac{5}{24})$'tür. Demek ki $p = \frac83$ ve $q = \frac{24}{5}$'tir.
2. $p = \frac43$, $p_0 = 1$ ve $p_1 = 2$ için $\frac34 = 1 - \frac{\theta}{2}$'dir, dolayısıyla $\theta = \frac12$'dir. Buna göre $\lVert f \rVert_{4/3} \le 4^{1/2} \cdot 1^{1/2} = 2$'dir.
:::

::: answer chk:hip-three-lines
1. $\operatorname{Re} z = x$ doğrusu üzerinde $|1 + z|$ sayısı $y = 0$'da en küçüktür. Demek ki $M_x = \frac{1}{1 + x}$'tir ve $\log M_x = -\log(1 + x)$'in ikinci türevi $\frac{1}{(1 + x)^2} > 0$'dır.
2. @eq:hip-three-lines gereğince $0 < x < 1$ için $M_x = 0$'dır. Süreklilik gereğince $S$ üzerinde $F = 0$'dır.
3. $S$ üzerinde $|e^{z^2}| = e^{x^2 - y^2} \le e$'dir, dolayısıyla $e^{z^2}$ sınırlıdır. $e^{-z^2}$ fonksiyonunun modülü $e^{y^2 - x^2}$'dir. @eq:hip-growth büyüme koşulunu sağlar, ama iki kenarda sınırsızdır. Demek ki $M_0$ ve $M_1$ sayıları yoktur ve önerme hiçbir şey söylemez.
:::

::: answer chk:hip-riesz-thorin
1. $\frac1p = \frac23 + \frac13 \cdot \frac13 = \frac79$ ve $\frac1q = \frac23 \cdot \frac12 + \frac13 \cdot \frac16 = \frac{7}{18}$'dir. Demek ki $T$, normu en çok $8^{2/3} \cdot 1^{1/3} = 4$ olmak üzere $L^{9/7}$'yi $L^{18/7}$'ye götürür.
2. $F(z)$ için formülde. Orada $T f_z$, sabit tutulan $T 1_{A_k}$ fonksiyonlarının, katsayıları $z$'ye göre analitik olan bir bileşimidir. Son adım onu $T s_n = T g_n + T h_n$'de bir kez daha kullanır.
3. Matrisin simetrileri gereğince $0 \le a \le 1$ ile $x = (1, a)$ almak yeter. Oran $R(a) = \big( (1 + a)^{4/3} + (1 - a)^{4/3} \big)^{3/4} (1 + a^4)^{-1/4}$'tür. $u = (1 + a)^{1/3}$ ve $v = (1 - a)^{1/3}$ olsun. $0 < a < 1$ için $\log R$'nin türevi yalnızca $(u - v)(1 + a^4) = a^3 (u^4 + v^4)$ ise sıfırdır. $u^4 + v^4 = (1 + a) u + (1 - a) v$ olduğundan bu, $u - v = a^3 (u + v)$ der. $r = \frac vu$ koyun, dolayısıyla $a = \frac{1 - r^3}{1 + r^3}$'tür. O zaman $(1 - r)(1 + r^3)^3 = (1 + r)(1 - r^3)^3$'tür. $(1 - r)(1 + r) r^4$'e böler ve $s = r + \frac1r$ koyarız. Sonuç $(s + 2)(s - 1)^3 = (s - 2)(s + 1)^3$, yani $s^2 = 5$'tir. Demek ki $s = \sqrt5 = \varphi + \frac1\varphi$'dir ve $0 < r < 1$ olduğundan $r = \frac1\varphi$'dir. Yalnız bir kritik nokta vardır ve o, $a = \frac1\varphi$'dir, çünkü orada $1 + a = \varphi$ ve $1 - a = \varphi^{-2}$, dolayısıyla $r^3 = \varphi^{-3}$'tür. @ex:hip-real-complex gereğince bu noktada $R = \sqrt3$'tür. $a = 0$ ve $a = 1$'de oran $2^{3/4} < \sqrt3$'tür. Demek ki maksimum $\sqrt3$'tür.
:::

::: answer chk:hip-kernels
1. $\frac1q = \frac23 + \frac56 - 1 = \frac12$'dir, dolayısıyla $q = 2$'dir.
2. Norm en çok $2^{2/3} \cdot 8^{1/3} = 2^{5/3} = 3.1748$'dir.
3. $\frac{\pi}{\sin(\pi/4)} = \pi \sqrt2 = 4.4429$'dur.
:::

::: answer chk:hip-marcinkiewicz
1. $1 < p < 3$ için.
2. $\frac1p = \frac12 + \frac14 = \frac34$ ve $\frac1q = \frac14$'tür, dolayısıyla $p = \frac43$ ve $q = 4$'tür. Burada $r_0 = 2$'dir ve $q_1 = \infty$'un terimi atılır. Demek ki $C = 2 \big( \frac{4 \cdot 2}{4 - 2} \big)^{1/4} = 2\sqrt2$'dir.
3. $s' \le p < \infty$ ve $\frac1r = \frac1p + \frac1s$ olsun, dolayısıyla $r \ge 1$'dir, ve $\lVert f \rVert_p = 1$ olsun. $x^{-1/s} |f(x)| > \alpha$ ise $x^{-1/s} > t$ ya da $|f(x)| > \frac{\alpha}{t}$'dir. Demek ki bu kümenin ölçüsü her $t > 0$ için en çok $t^{-s} + t^p \alpha^{-p}$'dir. $t^{s+p} = \alpha^p$ seçimi $2 \alpha^{-r}$ verir. Demek ki $T$ zayıf $(p, r)$ tiplidir. $f(x) = x^{-1/p} (\log x)^{-1/r} 1_{\{x > e\}}$ fonksiyonu, $\frac pr > 1$ olduğundan, $L^p$'dedir. Ama $x > e$ için $|Tf|^r = \frac{1}{x \log x}$ integrallenebilir değildir. Demek ki $T$, $(p, r)$ tipli değildir.
:::

::: answer chk:hip-lorentz
1. $(0, 1)$ üzerinde $f^* = 3$, $[1, 3)$ üzerinde $f^* = 1$ ve ondan sonra $f^* = 0$'dır. Demek ki $\lVert f \rVert_{1,\infty} = \max(3 \cdot 1, 1 \cdot 3) = 3$ ve $\lVert f \rVert_1 = 3 + 2 = 5$'tir.
2. Burada $f^* = f$'dir ve $(0, 1)$ üzerinde $t^{1/2} f^*(t) = 1$'dir. Demek ki yalnızca $q = \infty$ olanaklıdır.
3. $2 < p < 4$ için, $q_j = p_j$ ile @thm:hip-restricted gereğince.
:::

::: answer chk:hip-fractional
1. $1 < p < 2$ için. $p = \frac32$ için $\frac1q = \frac23 - \frac12 = \frac16$'dır, dolayısıyla $q = 6$'dır.
2. Uzak parçada. Koşul $(n - a) p' > n$ olduğunu söyler ve o olmadan $|y| \ge r$ üzerindeki integral ıraksar.
3. Hayır. @ex:hip-scaling gereğince bir sınır $\frac1q = \frac1p - \frac an$ gerektirir ve bu, $\frac1p$'den küçüktür.
:::

::: answer chk:hip-stein
1. $z = iy$ için çarpanın modülü $e^{-y^2} \le 1$, $z = 1 + iy$ için $e^{1 - y^2} \le e$'dir. Demek ki $M_0 = 1$ ve $M_1 = e$'dir. Teorem $e^\theta$ sınırını verir ve $T_\theta$'nın normu $e^{\theta^2} < e^\theta$'dır.
2. @eq:hip-bad-growth gereğince çarpanın modülü şeridin iki kenarında $1$'dir, ama $z = \frac12$'de $e$'dir. Büyüme koşulu geçerli değildir, çünkü $a < \pi$ gerektirir ve burada $a = \pi$'dir.
:::

::: answer chk:hip-computing
1. Sütunların $\ell^2$ normları $\sqrt{10}$ ve $\sqrt{20}$'dir, dolayısıyla birinci norm $\sqrt{20} = 4.4721$'dir. Satırların $\ell^2$ normları $\sqrt5$ ve $5$'tir, dolayısıyla ikinci norm $5$'tir.
2. Norm en az $5$'tir. Bundan fazlası çıkmaz.
3. Sonuncusu: $\sum_j x_j^p (f_j / x_j)^q \le \big( \sum_j x_j^p (f_j / x_j)^p \big)^{q/p}$, $q \le p$ gerektirir.
:::

## Çözümler

::: solution exr:hip-diagram
@eq:hip-log-convex gereğince $1 \le r \le 2$ için $g \in L^r$'dir. Young eşitsizliği, $\frac1q = \frac1p + \frac1r - 1$ ve $\frac12 \le \frac1r \le 1$ olan noktaları verir. Bu, karenin $\frac1p - \frac12 \le \frac1q \le \frac1p$ bölgesidir. Köşeleri $(0, 0)$, $(1, 1)$, $(1, \frac12)$ ve $(\frac12, 0)$'dır.
:::

::: solution exr:hip-identity
$p \le q$ ve $\lVert x \rVert_p = 1$ olsun. O zaman $|x_j| \le 1$'dir, dolayısıyla $q < \infty$ için $\sum |x_j|^q \le \sum |x_j|^p = 1$ ve $q = \infty$ için $\lVert x \rVert_\infty \le 1$'dir. Demek ki norm en çok $1$'dir ve bir birim vektör $1$ verir.

$p > q$ olsun. $|x_j|^q \cdot 1$ için $\frac pq$ üssüyle Hölder eşitsizliği $\lVert x \rVert_q \le n^{\frac1q - \frac1p} \lVert x \rVert_p$ verir. $(1, \dots, 1)$ vektörü eşitlik verir. Demek ki norm $n^{\frac1q - \frac1p}$'dir.
:::

::: solution exr:hip-three-values
$[0, 1)$ üzerinde $d_f = 6$, $[1, 2)$ üzerinde $d_f = 4$, $[2, 5)$ üzerinde $d_f = 1$ ve $[5, \infty)$ üzerinde $d_f = 0$'dır. Demek ki $(0, 1)$ üzerinde $f^* = 5$, $[1, 4)$ üzerinde $f^* = 2$, $[4, 6)$ üzerinde $f^* = 1$ ve ondan sonra $f^* = 0$'dır. Normlar $\lVert f \rVert_1 = 5 + 6 + 2 = 13$ ve $\lVert f \rVert_{1,\infty} = \sup_t t f^*(t) = \max(5, 8, 6) = 8$'dir.
:::

::: solution exr:hip-hls-exponent
$\frac1q = \frac56 - \frac23 = \frac16$'dır, dolayısıyla $q = 6$'dır. Çift integral $\int |f| \, T_2 |f| \, dx$'tir. $\frac65$ ve $6$ üsleri eşleniktir, dolayısıyla Hölder eşitsizliği ve @thm:hip-hls, $\lVert f \rVert_{6/5} \lVert T_2 |f| \rVert_6 \le C \lVert f \rVert_{6/5}^2$ sınırını verir.
:::

::: solution exr:hip-log-convex
$p_0 = p_1$ için ispatlanacak bir şey yoktur. $p_0 < p_1$ olsun; değilse uç noktaların yerlerini değiştirin.

*Hölder.* $p_1 = \infty$ ise $1 - \theta = \frac{p_0}{p}$'dir. $|f|^p \le \lVert f \rVert_\infty^{p - p_0} |f|^{p_0}$'dan $\lVert f \rVert_p \le \lVert f \rVert_{p_0}^{p_0/p} \lVert f \rVert_\infty^{1 - p_0/p}$ elde ederiz ve iddia budur. $p_1 < \infty$ ise $|f|^p = |f|^{(1-\theta) p} \cdot |f|^{\theta p}$ yazın. $\frac{p_0}{(1 - \theta) p}$ ve $\frac{p_1}{\theta p}$ üsleri @eq:hip-theta gereğince eşleniktir. Hölder eşitsizliği şunu verir:
$$ \int |f|^p \, d\mu \le \Big( \int |f|^{p_0} \, d\mu \Big)^{\frac{(1-\theta) p}{p_0}} \Big( \int |f|^{p_1} \, d\mu \Big)^{\frac{\theta p}{p_1}} , $$
ve bunun $p$'inci kökü @eq:hip-log-convex eşitsizliğidir.

*Üç doğru.* $\lVert f \rVert_{p_0} > 0$ olduğunu varsayabiliriz. $z \in S$ için $F(z) = \int_{\{f \ne 0\}} |f|^{(1-z) p_0 + z p_1} \, d\mu$ olsun. İntegrali alınan fonksiyonun modülü $|f|^{(1-x) p_0 + x p_1} \le |f|^{p_0} + |f|^{p_1}$'dir. Demek ki $F$ sınırlıdır ve baskın yakınsaklık gereğince süreklidir. Fubini teoremi ve @thm:cif-morera gereğince $S$'nin içinde holomorftur. ($\{f \ne 0\}$ kümesi, ölçüsü sonlu olan kümelerin sayılabilir bir birleşimidir, dolayısıyla Fubini teoremi uygulanır.) Burada $M_x = F(x)$'tir. Demek ki @thm:hip-three-lines, $0 < \lambda < 1$ için $F(\lambda) \le F(0)^{1-\lambda} F(1)^\lambda$ verir. $\lambda = \frac{\theta p}{p_1}$ alın. @eq:hip-theta gereğince $1 - \lambda = \frac{(1-\theta) p}{p_0}$'dır, dolayısıyla $(1 - \lambda) p_0 + \lambda p_1 = p$'dir. Bu, öncekiyle aynı eşitsizliktir.
:::

::: solution exr:hip-schur
$f \in L^p(\mu)$ olsun. Hölder eşitsizliği ve birinci koşul gereğince hemen her $y$ için
$$ \int |K(y, x)| |f(x)| \, d\mu(x) = \int |K|^{1/p'} u \cdot |K|^{1/p} u^{-1} |f| \, d\mu \le A \, v(y) \Big( \int |K(y, x)| \, u(x)^{-p} |f(x)|^p \, d\mu(x) \Big)^{1/p} . $$
Bunun $p$'inci kuvvetini alır ve $y$ üzerinden integralleriz. Tonelli teoremi ve ikinci koşul gereğince sonuç en çok şudur:
$$ A^p \int u(x)^{-p} |f(x)|^p \int |K(y, x)| \, v(y)^p \, d\nu(y) \, d\mu(x) \le A^p B^p \int |f|^p \, d\mu . $$
Demek ki ilk formülün sol tarafı hemen her $y$ için sonludur. En az $|Tf(y)|$'dir ve iddia bundan çıkar.
:::

::: solution exr:hip-hardy
Çekirdek $K(y, x) = \frac1y 1_{\{x < y\}}$'dir. $u(x) = x^{-1/(pp')}$ ve $v(y) = y^{-1/(pp')}$ olsun. O zaman
$$ \int_0^y \frac1y \, x^{-1/p} \, dx = p' \, y^{-1/p} , \qquad \int_x^\infty \frac1y \, y^{-1/p'} \, dy = p' \, x^{-1/p'} . $$
Demek ki $A^{p'} = B^p = p'$ ve $AB = (p')^{1/p' + 1/p} = p'$'dür.

Alt sınır için $f(x) = x^{-1/p} 1_{(1,N)}(x)$ olsun, dolayısıyla $\lVert f \rVert_p^p = \log N$'dir. $1 < y < N$ için $Hf(y) = \frac1y \, p' (y^{1/p'} - 1) = p' y^{-1/p} (1 - y^{-1/p'})$'dür. Buna göre
$$ \frac{\lVert Hf \rVert_p^p}{\lVert f \rVert_p^p} \ge \frac{(p')^p}{\log N} \int_1^N (1 - y^{-1/p'})^p \, \frac{dy}{y} . $$
$(1 - y^{-1/p'})^p$ çarpanı $y \to \infty$ için $1$'e gider, dolayısıyla sağ taraf $N \to \infty$ için $(p')^p$'ye gider.
:::

::: solution exr:hip-maximal
$|f| > \lambda\alpha$ olan yerde $g = f$, başka yerlerde $g = 0$ ve $h = f - g$ olsun. O zaman $Mh \le \lambda\alpha$'dır, dolayısıyla $Mf > \alpha$, $Mg > (1 - \lambda)\alpha$'yı gerektirir. Zayıf sınır gereğince $\{Mf > \alpha\}$ kümesinin ölçüsü en çok $\frac{3^n}{(1-\lambda)\alpha} \int_{\{|f| > \lambda\alpha\}} |f| \, dx$'tir. Katmanlı pasta formülü ve Tonelli teoremi şunu verir:
$$ \lVert Mf \rVert_p^p \le \frac{3^n p}{1 - \lambda} \int |f| \int_0^{|f|/\lambda} \alpha^{p-2} \, d\alpha \, dx = \frac{3^n p}{(p - 1)(1 - \lambda) \lambda^{p-1}} \lVert f \rVert_p^p . $$
$(1 - \lambda) \lambda^{p-1}$ çarpımı $\lambda = \frac{p-1}{p} = \frac{1}{p'}$'de en büyüktür ve orada $\frac1p (p')^{1-p}$'dir. $\frac{p}{p-1} = p'$ olduğundan sabit $3^n p \, (p')^p$, bunun $p$'inci kökü $p' (3^n p)^{1/p}$'dir.

$p \to 1$ için bu, $\frac{3^n}{p - 1}$ gibi büyür ve @ex:hip-maximal içindeki $2 (3^n p')^{1/p}$ sabiti $\frac{2 \cdot 3^n}{p - 1}$ gibi büyür. Demek ki mertebe aynıdır. $p \to \infty$ için yeni sabit $1$'e, eskisi $2$'ye gider. $1$ limiti en iyisidir, çünkü hemen her yerde $Mf \ge |f|$'dir.
:::

::: solution exr:hip-finite
*Sınır.* @eq:uncp-dft eşitliğinden $\lVert \hat f \rVert_\infty \le \frac1N \lVert f \rVert_1$ okuruz. Plancherel teoremi $\lVert \hat f \rVert_2 = N^{-1/2} \lVert f \rVert_2$ olduğunu söyler. $\frac1p = 1 - \frac\theta2$ ile @thm:hip-riesz-thorin, $N^{-(1-\theta)} N^{-\theta/2} = N^{-1/p}$ sabitini verir.

*Listedeki fonksiyonlar.* $f = c \, e^{2\pi i jm/N} 1_{a+H}$ olsun. @prop:uncp-subgroups önermesinin ispatı gereğince $|\hat f|$, $\frac{N}{|H|}$ noktada $\frac{|c| |H|}{N}$, başka yerlerde $0$'dır. Demek ki $\lVert \hat f \rVert_{p'} = |c| \frac{|H|}{N} \big( \frac{N}{|H|} \big)^{1/p'} = |c| \big( \frac{|H|}{N} \big)^{1/p} = N^{-1/p} \lVert f \rVert_p$'dir.

*Başkası yoktur.* $\lVert f \rVert_p = 1$ ve $\lVert \hat f \rVert_{p'} = N^{-1/p}$ olsun. Hölder eşitsizliğinin eşitlik durumu gereğince $\lVert h \rVert_p = 1$ ve $\sum_k \hat f(k) h(k) = N^{-1/p}$ olan bir $h$ vardır. @thm:hip-riesz-thorin teoreminin ispatında şimdi $P(z) = Q(z) = p(1 - \frac z2)$'dir. $f_z, h_z$ ve $F$ oradaki gibi olsun ve $G(z) = N^{1 - z/2} F(z)$ olsun. O zaman iki kenarda $|G| \le 1$'dir, dolayısıyla $S$ üzerinde $|G| \le 1$'dir ve $G(\theta) = 1$'dir. Maksimum modül ilkesi gereğince $S$ üzerinde $G = 1$'dir.

$A = \operatorname{supp} f$ ve $B = \operatorname{supp} h$ olsun. Bunlar aynı zamanda $f_0, f_1$'in ve $h_0, h_1$'in destekleridir. $G(0) = 1$'den $\sum_k \widehat{f_0}(k) h_0(k) = \frac1N$ elde ederiz; burada $\lVert f_0 \rVert_1 = \lVert h_0 \rVert_1 = 1$ ve $|\widehat{f_0}| \le \frac1N$'dir. Demek ki her $k \in B$ için $|\widehat{f_0}(k)| = \frac1N$'dir. Bu, $k \in B$ için $f_0(j) e^{-2\pi i jk/N}$, $j \in A$ sayılarının argümanının aynı olduğu anlamına gelir. $k$'yi $k' \in B$ ile karşılaştırırız: $e^{-2\pi i j (k - k')/N}$ sayısı bütün $j \in A$ için aynıdır. Demek ki $j, j' \in A$ ve $k, k' \in B$ için $N$, $(j - j')(k - k')$'yü böler.

$H$, $j - j'$ farklarının ürettiği alt grup olsun. O zaman her $a \in A$ için $A \subseteq a + H$'dir. $b \in B$ ise bütün $h \in H$ ve $k \in B$ için $e^{2\pi i h (k - b)/N} = 1$'dir.

$G(1) = 1$'den $\sum_k \widehat{f_1}(k) h_1(k) = N^{-1/2}$ elde ederiz; burada $\lVert h_1 \rVert_2 = 1$ ve $\lVert \widehat{f_1} \rVert_2 = N^{-1/2}$'dir. Bu, Cauchy ve Schwarz eşitsizliğinde eşitliktir, dolayısıyla $\widehat{f_1} = N^{-1/2} \, \overline{h_1}$'dir ve desteği $B$'dir. Evirme formülü gereğince $h \in H$ için
$$ f_1(j + h) = \sum_{k \in B} \widehat{f_1}(k) \, e^{2\pi i (j + h) k/N} = e^{2\pi i h b/N} f_1(j) . $$
Demek ki $A = a + H$'dir ve $A$ üzerinde $f_1(j) = c_1 e^{2\pi i j b/N}$'dir. $f$'nin argümanı $f_1$'inki ve $|f| = |f_1|^{2/p}$ olduğundan $f$ aynı biçimdedir.
:::

::: solution exr:hip-hls-ends
1. $B_R(0)$'ın dışında $f = 0$ olsun. $|x| \ge R$ ve $|y| \le R$ için $|x - y| \le 2|x|$'tir, dolayısıyla $T_a f(x) \ge (2|x|)^{a-n} \int f \, dy$'dir. Buna göre $c > 0$ ile $|x| \ge R$ için $(T_a f)^{n/(n-a)} \ge c |x|^{-n}$'dir. Kutupsal koordinatlarda $\int_{\{|x| > R\}} |x|^{-n} \, dx = n \omega_n \int_R^\infty \frac{dr}{r} = \infty$'dur.

2. Kutupsal koordinatlarda $\int |f|^{n/a} \, dx = n \omega_n \int_0^{1/2} (\log \frac1r)^{-n/a} \frac{dr}{r}$'dir. $s = \log \frac1r$ ile bu, $n \omega_n \int_{\log 2}^\infty s^{-n/a} \, ds$'dir ve $\frac na > 1$ olduğundan sonludur. $0 < |x| < \frac12$ olsun. $|y| \ge |x|$ ise $|x - y| \le 2|y|$'dir. Demek ki
$$ T_a f(x) \ge 2^{a-n} \int_{\{|x| < |y| < 1/2\}} \frac{|y|^{a-n} |y|^{-a}}{\log(1/|y|)} \, dy = 2^{a-n} n \omega_n \int_{\log 2}^{\log(1/|x|)} \frac{ds}{s} , $$
ve bu, $x \to 0$ için $\infty$'a gider.
:::

::: solution exr:hip-paley
$p = 2$ için bu, Plancherel teoremidir. $Y = \mathbb{R}^n \setminus \{0\}$ üzerinde $d\nu = |\xi|^{-2n} \, d\xi$ olsun, bu $\sigma$-sonlu bir ölçüdür, ve $Tf(\xi) = |\xi|^n \hat f(\xi)$ olsun. Bu operatör $L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$ üzerinde doğrusaldır ve
$$ \int_Y |Tf|^p \, d\nu = \int_{\mathbb{R}^n} |\hat f(\xi)|^p \, |\xi|^{n(p-2)} \, d\xi . $$
$p = 2$ için sağ taraf $\lVert f \rVert_2^2$'dir, dolayısıyla $T$, $1$ sabitiyle $(2, 2)$ tiplidir. $f \in L^1$, $f \ne 0$ ve $\alpha > 0$ olsun. $|Tf(\xi)| > \alpha$ ise $s = \alpha / \lVert f \rVert_1$ ile $|\xi|^n > s$'dir. Demek ki
$$ \nu\{ |Tf| > \alpha \} \le n \omega_n \int_{s^{1/n}}^\infty r^{-2n + n - 1} \, dr = \frac{\omega_n}{s} = \frac{\omega_n \lVert f \rVert_1}{\alpha} . $$
Demek ki $T$ zayıf $(1, 1)$ tiplidir. $p_j = q_j$ ile @thm:hip-marcinkiewicz, $1 < p < 2$ için iddiayı ispatlar.
:::

::: solution exr:hip-dual
*Eşitsizlik.* @prop:hip-rearrangement önermesinin 4. maddesi ve $g^*(t) \le t^{-1/p'} \lVert g \rVert_{p',\infty}$ gereğince
$$ \int |fg| \, d\mu \le \int_0^\infty f^* g^* \, dt \le \lVert g \rVert_{p',\infty} \int_0^\infty t^{1/p - 1} f^*(t) \, dt = \lVert g \rVert_{p',\infty} \lVert f \rVert_{p,1} . $$

*$g$ fonksiyonu.* $X_1 \subseteq X_2 \subseteq \cdots$, birleşimi $X$ olan sonlu ölçülü kümeler olsun. @prop:hip-lorentz gereğince $E \subseteq X_n$ için $|\ell(1_E)| \le K p \, \mu(E)^{1/p}$'dir. $E$, $E_1, E_2, \dots$'nin ayrık birleşimiyse $\mu(E \setminus (E_1 \cup \dots \cup E_m)) \to 0$'dır. Demek ki $E \mapsto \ell(1_E)$, $X_n$'nin alt kümeleri üzerinde sayılabilir toplamsaldır ve sıfır ölçülü kümelerde sıfırdır. @thm:radn-radon-nikodym teoremini onun gerçek ve sanal kısmına uygularız. Bu, $X_n$ üzerinde integrallenebilir bir fonksiyon verir ve biriciklik gereğince bu fonksiyonlar birbirine uyarak $X$ üzerinde tek bir $g$ fonksiyonu oluşturur. Demek ki bir $X_n$'nin dışında sıfır olan her basit $f$ için $\ell(f) = \int fg \, d\mu$'dür. $X_n$'nin dışında sıfır olan sınırlı ölçülebilir bir $f$, böyle $s_k$ fonksiyonlarının düzgün limitidir ve $\lVert f - s_k \rVert_{p,1} \le p \, \mu(X_n)^{1/p} \sup |f - s_k|$'dir. Demek ki formül $f$ için de geçerlidir.

*$g$'nin normu.* $\alpha > 0$ ve $E = X_n \cap \{ |g| > \alpha \}$ olsun. $f = \overline{\operatorname{sgn} g} \, 1_E$ için $\alpha \mu(E) \le \int_E |g| \, d\mu = \ell(f) \le K p \, \mu(E)^{1/p}$ elde ederiz, dolayısıyla $\alpha \mu(E)^{1/p'} \le pK$'dir. $n \to \infty$ olsun. O zaman $\lVert g \rVert_{p',\infty} \le pK$'dir.

*Bütün $f$'ler.* $f \in L^{p,1}$ ve $X_n \cap \{ |f| \le n \}$ üzerinde $f_n = f$, başka yerlerde $f_n = 0$ olsun. O zaman $|f - f_n| \le |f|$, hemen her yerde azalarak $0$'a gider. $\alpha > 0$ için $d_f(\alpha) < \infty$ olduğundan $f - f_n$'nin dağılım fonksiyonu her $\alpha > 0$'da $0$'a gider, dolayısıyla $(0, \infty)$ üzerinde $(f - f_n)^* \to 0$'dır. Baskın yakınsaklık gereğince $\lVert f - f_n \rVert_{p,1} \to 0$'dır. Demek ki $\ell(f_n) \to \ell(f)$'dir ve birinci parça gereğince $\int f_n g \, d\mu \to \int fg \, d\mu$'dür.
:::

::: solution exr:hip-fourier-lorentz
$t > 0$, $A = f^*(\frac1t)$, $g = f 1_{\{|f| > A\}}$ ve $h = f - g$ olsun. @prop:hip-rearrangement önermesinin 1. maddesi gereğince $d_f(A) \le \frac1t$'dir. Demek ki $g^* \le f^*$'dır ve $[\frac1t, \infty)$ üzerinde $g^* = 0$'dır, oysa $h^* \le \min(f^*, A)$'dır. Buna göre
$$ \lVert \hat g \rVert_\infty \le \int_0^{1/t} f^* \, ds , \qquad \lVert \hat h \rVert_2^2 = \lVert h \rVert_2^2 \le \frac{A^2}{t} + \int_{1/t}^\infty (f^*)^2 \, ds . $$
$|\hat f| \le \lVert \hat g \rVert_\infty + |\hat h|$ ve $(\hat h)^*(t) \le t^{-1/2} \lVert \hat h \rVert_2$'den $(\hat f)^*(t) \le \lVert \hat g \rVert_\infty + t^{-1/2} \lVert h \rVert_2$ elde ederiz. $t = \frac1s$ koyun ve $s$'ye bölün. $\sqrt{a + b} \le \sqrt a + \sqrt b$ ile bu şunu verir:
$$ \frac1s (\hat f)^*\Big( \frac1s \Big) \le \frac1s \int_0^s f^* \, dr + f^*(s) + \Big( \frac1s \int_s^\infty (f^*)^2 \, dr \Big)^{1/2} . $$
$t = \frac1s$ değişken değiştirmesi, $\lVert \hat f \rVert_{p',p}^p = \int_0^\infty t^{p-2} (\hat f)^*(t)^p \, dt$'nin, sol tarafın $p$'inci kuvvetinin integrali olduğunu gösterir. Demek ki üç terimi $L^p(0, \infty)$'da sınırlamak yeter. Birincinin normu @ex:hip-hardy gereğince en çok $p' \lVert f \rVert_p$'dir ve ikincinin normu $\lVert f \rVert_p$'dir. Üçüncü için $\int_s^\infty (f^*)^2 \, dr \le \sum_{k \ge 0} 2^k s \, f^*(2^k s)^2$'dir. $\frac p2 < 1$ olduğundan bir toplamın $\frac p2$ kuvveti, kuvvetlerin toplamından büyük değildir. Demek ki üçüncü terimin $p$'inci kuvveti en çok $\sum_{k \ge 0} 2^{kp/2} f^*(2^k s)^p$'dir. $s$ üzerinden integral şudur:
$$ \sum_{k \ge 0} 2^{kp/2} \, 2^{-k} \, \lVert f \rVert_p^p = \frac{\lVert f \rVert_p^p}{1 - 2^{p/2 - 1}} . $$
Bu, $\lVert \hat f \rVert_{p'}$'nün sınırından daha iyidir: burada $p < p'$'dür, dolayısıyla @prop:hip-lorentz önermesinin 2. maddesi gereğince $L^{p',p}$, $L^{p',p'} = L^{p'}$'nün içindedir ve o madde normu da sınırlar.
:::

::: solution exr:hip-lorentz-holder
$t > 0$ olsun. Bir noktada $|f| \le f^*(t)$ ve $|g| \le g^*(t)$ ise orada $|fg| \le f^*(t) g^*(t)$'dir. @prop:hip-rearrangement önermesinin 1. maddesi gereğince iki koşulun her biri, ölçüsü en çok $t$ olan bir küme üzerinde bozulur. Demek ki $d_{fg}(f^*(t) g^*(t)) \le 2t$, yani $(fg)^*(2t) \le f^*(t) g^*(t)$'dir. Normun tanımında $t \mapsto 2t$ koyarız. $q < \infty$ için
$$ \lVert fg \rVert_{p,q} = 2^{1/p} \Big( \int_0^\infty \big( t^{1/p} (fg)^*(2t) \big)^q \frac{dt}{t} \Big)^{1/q} \le 2^{1/p} \Big( \int_0^\infty \big( t^{1/p_1} f^*(t) \cdot t^{1/p_2} g^*(t) \big)^q \frac{dt}{t} \Big)^{1/q} . $$
$\frac1q = \frac{1}{q_1} + \frac{1}{q_2}$ ile $\frac{dt}{t}$ ölçüsü için Hölder eşitsizliği iddiayı verir. $q = \infty$ için supremumlar onu hemen verir.
:::

::: solution exr:hip-beckner
*En az.* $f \in L^p(\mathbb{R}^m)$ ve $g \in L^p(\mathbb{R}^n)$ için $f(x) g(y)$ fonksiyonunun dönüşümü $\hat f(\xi) \hat g(\eta)$'dır. Böyle çarpımların normları normların çarpımlarıdır. Demek ki $A_p(m + n) \ge A_p(m) A_p(n)$'dir.

*Minkowski'nin integral eşitsizliği.* $r \ge 1$ olsun ve $\varphi(\xi, y) \ge 0$ ölçülebilir olsun. O zaman
$$ \Big( \int \Big( \int \varphi(\xi, y) \, dy \Big)^r d\xi \Big)^{1/r} \le \int \Big( \int \varphi(\xi, y)^r \, d\xi \Big)^{1/r} dy . $$
Gerçekten, $\lVert k \rVert_{r'} \le 1$ olan $k \ge 0$ olsun. Tonelli teoremi ve Hölder eşitsizliği gereğince $\iint \varphi(\xi, y) k(\xi) \, dy \, d\xi$ en çok sağ taraftır. @lem:hip-converse lemmasının ispatındaki $k$ fonksiyonları, $k$ üzerinden supremumun sol taraf olduğunu gösterir.

*En çok.* $\mathbb{R}^{m+n}$ üzerinde $f \in L^1 \cap L^p$ almak yeter, çünkü bu fonksiyonlar $L^p$'de yoğundur. $G(\xi, y) = \int f(x, y) e^{-2\pi i x \cdot \xi} \, dx$, yani birinci değişkendeki dönüşüm olsun. O zaman $\hat f(\xi, \cdot)$, $G(\xi, \cdot)$'nin dönüşümüdür ve $|G(\xi, y)| \le \int |f(x, y)| \, dx$ olduğundan $G(\xi, \cdot)$, $L^1(\mathbb{R}^n)$'dedir. Demek ki $\lVert \hat f(\xi, \cdot) \rVert_{p'} \le A_p(n) \lVert G(\xi, \cdot) \rVert_p$'dir. $\xi$'ye göre $L^{p'}$ normunu alır ve $r = \frac{p'}{p} \ge 1$ ile $\varphi = |G|^p$ için Minkowski'nin integral eşitsizliğini kullanırız:
$$ \lVert \hat f \rVert_{p'} \le A_p(n) \Big( \int \Big( \int |G|^p \, dy \Big)^{p'/p} d\xi \Big)^{1/p'} \le A_p(n) \Big( \int \lVert G(\cdot, y) \rVert_{p'}^p \, dy \Big)^{1/p} . $$
$\lVert G(\cdot, y) \rVert_{p'} \le A_p(m) \lVert f(\cdot, y) \rVert_p$ olduğundan sağ taraf en çok $A_p(n) A_p(m) \lVert f \rVert_p$'dir.

*Beckner teoremi.* Doğru üzerinde norma Gauss fonksiyonlarının ulaştığını söyler: $A_p(1) = \big( p^{1/p} (p')^{-1/p'} \big)^{1/2}$ [@beckner1975]. Aşağıdan sınır @ex:hip-gaussian örneğidir ve yukarıdan sınırı ispatlamıyoruz. Birinci parça gereğince $A_p(n) = A_p(1)^n = \big( p^{1/p} (p')^{-1/p'} \big)^{n/2}$'dir. Bu, $\mathbb{R}^n$ üzerindeki Gauss fonksiyonunun oranıdır.
:::

::: solution exr:hip-zygmund
$\int |f| \, d\mu$ ve $\int |f| \log^+ |f| \, d\mu$'nün sonlu olduğunu varsayabiliriz. Katmanlı pasta formülü, $2\alpha$ konarak, şunu verir:
$$ \int_Y |Tf| \, d\nu = 2 \int_0^\infty d_{Tf}(2\alpha) \, d\alpha \le 2 \nu(Y) + 2 \int_1^\infty d_{Tf}(2\alpha) \, d\alpha . $$
$\alpha > 1$ için $g = f 1_{\{|f| > \alpha\}}$ ve $h = f - g$ olsun. O zaman $g \in L^1$'dir ve $|h|^r \le \alpha^{r-1} |f|$ olduğundan $h \in L^r$'dir. @eq:hip-split içindeki gibi
$$ d_{Tf}(2\alpha) \le \frac{M_0}{\alpha} \int_{\{|f| > \alpha\}} |f| \, d\mu + \frac{M_1^r}{\alpha^r} \int_{\{|f| \le \alpha\}} |f|^r \, d\mu . $$
$\alpha > 1$ üzerinden integralleriz ve Tonelli teoremini kullanırız. Birinci terim $M_0 \int |f| \int_1^{\max(1, |f|)} \frac{d\alpha}{\alpha} \, d\mu = M_0 \int |f| \log^+ |f| \, d\mu$ verir. İkinci terim şunu verir:
$$ M_1^r \int |f|^r \int_{\max(1, |f|)}^\infty \alpha^{-r} \, d\alpha \, d\mu = \frac{M_1^r}{r - 1} \int |f|^r \max(1, |f|)^{1 - r} \, d\mu \le \frac{M_1^r}{r - 1} \int |f| \, d\mu . $$
Son integralin içindeki fonksiyon $|f| \ge 1$ için $|f|$, $|f| < 1$ için $|f|^r \le |f|$'dir. İki terimin toplamının iki katı iddiayı verir. Zygmund'un makalesi, bu türden iki zayıf sınırı olan operatörler hakkındadır [@zygmund1956].
:::

::: solution exr:hip-hilbert-compute
1. $K$, elemanları en az $0$ ve $\lVert x \rVert_p = 1$ olan $x$'lerin kompakt kümesi olsun. $x \in K$ için $Ax$'in bütün elemanları pozitiftir, dolayısıyla $x \mapsto x^+$ adımı, $K$'dan elemanları pozitif olan vektörlere sürekli bir dönüşümdür. $x^{(k)}$, yöntemin vektörleri olsun. Değerleri büyüyerek bir $\lambda$ limitine gider. $(x^{(k)})_{k \ge 1}$'in bir alt dizisi, $K$'nın kompakt görüntüsündeki bir $x$'e yakınsar, dolayısıyla $x$'in elemanları pozitiftir. Süreklilik gereğince $\lVert Ax \rVert_q = \lambda = \lVert Ax^+ \rVert_q$'dur. Demek ki @eq:hip-power içindeki bütün terimler eşittir ve $\sum_j x_j z_j = \lVert z \rVert_{p'}$'dür. Hölder eşitsizliğindeki biriciklik gereğince $x = D_{p'}(z)$'dir. Buna göre $x^{p-1}$, $z$'nin, dolayısıyla $A^{T} (Ax)^{q-1}$'in bir katıdır. $x$ ile çarpım ve $j$ üzerinden bir toplam, $A^T (Ax)^{q-1} = \lambda^q x^{p-1}$ olduğunu gösterir. 2. madde gereğince $\lambda = \lVert A \rVert$'dır.

2. Paketin `TestHilbert` testi $(1, \dots, 1)$ vektöründen başlar ve 40 adım atar.

| $N$ | $p = 2$ | $p = 3$ |
| --- | --- | --- |
| $10$ | $1.7519$ | $1.8337$ |
| $100$ | $2.1827$ | $2.3538$ |
| $300$ | $2.3220$ | $2.5287$ |
| limit | $3.1416$ | $3.6276$ |

3. $c = \frac{\pi}{\sin(\pi/p)}$ olsun. Boyutu $N$ olan matris, boyutu $N + 1$ olan matrisin bir bloğudur, dolayısıyla normlar büyür. $a_j, b_i \ge 0$ olsun ve $f = \sum_j a_j 1_{(j-1, j]}$ ve $h = \sum_i b_i 1_{(i-1, i]}$ koyun. $(x, y) \mapsto \frac{1}{x + y}$ fonksiyonu dışbükeydir, dolayısıyla Jensen eşitsizliği gereğince bir birim kare üzerindeki ortalaması en az merkezdeki değeridir. $(j-1, j] \times (i-1, i]$ karesi için bu değer $\frac{1}{i + j - 1}$'dir. Demek ki
$$ \sum_{i, j} \frac{a_j b_i}{i + j - 1} \le \int_0^\infty \! \int_0^\infty \frac{f(x) h(y)}{x + y} \, dx \, dy \le c \, \lVert a \rVert_p \lVert b \rVert_{p'} $$
eşitsizliği @prop:hip-hilbert-kernel gereğince geçerlidir ve bütün normlar en çok $c$'dir. Öteki yön için $i, j \le N$ için $a_j = j^{-1/p}$ ve $b_i = i^{-1/p'}$ olsun. O zaman $\lVert a \rVert_p \lVert b \rVert_{p'} = \sum_{j \le N} \frac1j \le 1 + \log N$'dir. $\frac{x^{-1/p} y^{-1/p'}}{x + y}$ fonksiyonu $x$'e göre ve $y$'ye göre azalır, dolayısıyla
$$ \sum_{i, j \le N} \frac{a_j b_i}{i + j - 1} \ge \int_1^N \! \int_1^N \frac{x^{-1/p} y^{-1/p'}}{x + y} \, dx \, dy . $$
@prop:hip-hilbert-kernel önermesinin ispatı gereğince sağ tarafın $\log N$'ye bölümü $c$'ye gider. Demek ki normlar $c$'ye gider. Tablonun gösterdiği gibi, yakınsama yavaştır.
:::

::: solution exr:hip-lean
Bu, iki sayının ağırlıklı aritmetik ve geometrik ortalamaları eşitsizliğidir.

```lean
import Mathlib.Analysis.MeanInequalities

example (a b θ : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) (h0 : 0 ≤ θ) (h1 : θ ≤ 1) :
    a ^ (1 - θ) * b ^ θ ≤ (1 - θ) * a + θ * b :=
  Real.geom_mean_le_arith_mean2_weighted (by linarith) h0 ha hb (by ring)
```

Bölüm onu, ispatı bu eşitsizliği bütün noktalar üzerinden toplayan Hölder eşitsizliği aracılığıyla kullanır. Ayrıca, @thm:hip-riesz-thorin teoremindeki $M_0^{1-\theta} M_1^\theta$ sınırının hiçbir zaman $(1 - \theta) M_0 + \theta M_1$'den büyük olmadığını gösterir.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
