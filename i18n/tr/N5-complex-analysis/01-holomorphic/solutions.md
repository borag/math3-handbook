---
title: Çözümler
source: content/N5-complex-analysis/01-holomorphic/solutions.md
source_hash: "0dfe85f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hol-complex-field
1. $(1 + 2i)(3 - i) = 3 - i + 6i - 2i^2 = 5 + 5i$. Sonra $(1 + i)^2 = 2i$, bu yüzden $(1 + i)^4 = (2i)^2 = -4$. @eq:hol-inverse ile $1/(3 + 4i) = (3 - 4i)/25$.
2. $z \neq 0$ için $z \bar z = |z|^2$ olur, bu yüzden $1/z = \bar z / |z|^2$. Bu, ancak ve ancak $|z|^2 = 1$ ise $\bar z$'ye eşittir. $0$ sayısının tersi yoktur ve modülü $0$'dır, bu yüzden iki kümenin hiçbirinde değildir.
3. @thm:hol-triangle ispatı $|z + w|^2 = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2$ verir. Bu yüzden eşitlik ancak ve ancak $\operatorname{Re}(z \bar w) = |z \bar w|$ ise, yani $z \bar w$ sayısı $\ge 0$ bir gerçek sayı olduğunda geçerlidir. $z, w \neq 0$ için bu, @exr:hol-parallelogram içindeki gibi, gerçek bir $t > 0$ ile $w = tz$ demektir.
:::

::: answer chk:hol-polar
1. $-\sqrt3 + i = 2(\cos\frac{5\pi}{6} + i \sin\frac{5\pi}{6})$ ve $\operatorname{Arg} = \frac{5\pi}{6}$. $-2i = 2(\cos(-\frac\pi2) + i \sin(-\frac\pi2))$ ve $\operatorname{Arg} = -\frac\pi2$. $-1 - i = \sqrt2 (\cos(-\frac{3\pi}{4}) + i \sin(-\frac{3\pi}{4}))$ ve $\operatorname{Arg} = -\frac{3\pi}{4}$.
2. $-8 = 8(\cos\pi + i \sin\pi)$ olduğundan @eq:hol-roots, $k = 0, 1, 2$ için $2(\cos\frac{\pi + 2\pi k}{3} + i \sin\frac{\pi + 2\pi k}{3})$ verir. Bunlar $1 + \sqrt3 i$, $-2$ ve $1 - \sqrt3 i$'dir.
3. Toplam $S$ ve $e_1 = \cos\frac{2\pi}{n} + i \sin\frac{2\pi}{n}$ olsun. $e_1 e_k = e_{k + 1}$ ve $e_1 e_{n - 1} = e_0$ olduğundan $e_1$ ile çarpma, $n$. dereceden birim kökleri kendi aralarında permüte eder. Bu yüzden $e_1 S = S$. $n \ge 2$ için $e_1 \neq 1$ olduğundan $S = 0$ bulunur.
:::

::: answer chk:hol-plane-topology
1. Delinmiş disk açık ve yol bağlantılıdır, bu yüzden bir bölgedir. Şerit açık ve dışbükeydir, bu yüzden bir bölgedir. Üçüncü küme açıktır ama açık birinci ve üçüncü çeyrek düzlemlerin birleşimidir ve bağlantılı değildir. Kümenin içinde $1 + i$ noktasından $-1 - i$ noktasına giden bir yol olsaydı, bu yol üzerinde gerçek kısım işaret değiştirirdi, bu yüzden ara değer teoremi gereğince bir noktada sıfır olurdu. O nokta kümede değildir. $\mathbb{Z}$ kapalı olduğundan $\mathbb{C} \setminus \mathbb{Z}$ kümesi açıktır ve her nokta, $\operatorname{Im} z = 1$ doğrusunun bir noktasına bir doğru parçasıyla birleştirilebilir. Bu yüzden yol bağlantılıdır ve bir bölgedir.
2. Serinin gerçek kısmı $\sum_{m \ge 1} (-1)^m / (2m)$, sanal kısmı $\sum_{m \ge 0} (-1)^m / (2m + 1)$'dir. İkisi de alterne seri testiyle yakınsar, bu yüzden seri yakınsar. $|i^n / n| = 1/n$ ve harmonik seri ıraksak olduğundan seri mutlak yakınsak değildir.
3. @thm:hol-triangle ile $\big| |z_n| - |z| \big| \le |z_n - z|$ ve $|\bar z_n - \bar z| = |\overline{z_n - z}| = |z_n - z|$.
:::

::: answer chk:hol-riemann-sphere
1. $P(i) = \frac12 (0, 2, 0) = (0, 1, 0)$ ve $P(1 + i) = \frac13 (2, 2, 1)$. @eq:hol-stereographic-inverse ile $P^{-1}(0, -\frac35, \frac45) = (-\frac35 i) / \frac15 = -3i$.
2. @eq:hol-chordal ile $\chi(0, \infty) = 2$, $\chi(1, -1) = 2 \cdot 2 / (\sqrt2 \sqrt2) = 2$ ve $\chi(1, i) = 2\sqrt2 / 2 = \sqrt2$. İlk iki çift, $S$ üzerindeki antipodal noktalardır.
3. $X_3 = 0$ ekvatoru, $|z| = 1$ birim çemberinin görüntüsüdür. $X_1 = 0$ çemberi, sanal eksenin $\infty$ ile birlikte görüntüsüdür.
:::

::: answer chk:hol-complex-derivative
1. @prop:hol-rules ile $\big( (z^2 + 1)^3 \big)' = 3(z^2 + 1)^2 \cdot 2z = 6z(z^2 + 1)^2$ ve $z \neq i$ için $\big( z/(z - i) \big)' = \big( (z - i) - z \big) / (z - i)^2 = -i/(z - i)^2$.
2. $\big( f(h) - f(0) \big) / h = h \bar h / h = \bar h$ ve bu $0$'a yakınsar. Yani $f'(0) = 0$.
3. Hiçbir yerde. $\operatorname{Re} h / h$ bölümü gerçek $h$ için $1$, saf sanal $h$ için $0$'dır, bu yüzden $0$'da limiti yoktur. Aynısı her $a$ noktasında geçerlidir, çünkü $\operatorname{Re}(a + h) - \operatorname{Re} a = \operatorname{Re} h$.
:::

::: answer chk:hol-cauchy-riemann
1. $z^3 = x^3 - 3xy^2 + i(3x^2 y - y^3)$. Bu yüzden $u_x = 3x^2 - 3y^2 = v_y$ ve $u_y = -6xy = -v_x$.
2. Burada $u = x^2 + a y^2$ ve $v = bxy$. $u_x = v_y$ denklemi $2x = bx$ olur, yani $b = 2$. $u_y = -v_x$ denklemi $2ay = -by = -2y$ olur, yani $a = -1$. O zaman fonksiyon $z^2$'dir.
3. @sec:hol-cauchy-riemann kısmındaki çarpım kuralıyla, $\partial z / \partial \bar z = 0$ ve $\partial \bar z / \partial \bar z = 1$ olduğundan $\partial (z^2 \bar z) / \partial \bar z = z^2$ bulunur. Bu yalnızca $0$'da sıfır olur. Fonksiyonun sürekli kısmi türevleri vardır, bu yüzden her yerde tam türevi vardır ve @thm:hol-cauchy-riemann gereğince yalnızca $0$'da karmaşık türevlenebilirdir.
:::

::: answer chk:hol-holomorphic
1. $z^2 + 1 \neq 0$ olan $\mathbb{C} \setminus \{i, -i\}$ kümesinde.
2. $f^2 = c$ olsun. O zaman $|f| = \sqrt{|c|}$ sabittir, bu yüzden @prop:hol-modulus-constant ile $f$ sabittir.
3. Hayır. $f = u + iv$ holomorf olsaydı $v_y = u_x = 2x$ ve $v_x = -u_y = -2y$ olurdu. $v$'nin bu birinci kısmi türevlerinin sürekli kısmi türevleri vardır ve $\partial_x v_y = 2$ iken $\partial_y v_x = -2$'dir. Bu, @thm:schwarz ile çelişir. Ayrıca $\Delta u = 4 \neq 0$, bu yüzden $u$ harmonik değildir.
:::

::: answer chk:hol-pictures
1. Gerçek $t$ ile $z = t(1 + i)$ için $z^2 = 2t^2 i$ olur, bu yüzden $z^2$ altındaki görüntü, iki kez örtülen $\{ si : s \ge 0 \}$ ışınıdır. $t \neq 0$ için $1/z = (1 - i)/(2t)$ olur, bu yüzden $1/z$ altındaki görüntü, $0$ noktası çıkarılmış $y = -x$ doğrusudur. Doğrunun $0$ noktası $\infty$'a gider.
2. $1/z = (x - iy)/(x^2 + y^2)$. $c \neq 0$ için $x/(x^2 + y^2) = c$ eğrisi, merkezi $\frac{1}{2c}$ ve yarıçapı $\frac{1}{2|c|}$ olan, $0$ noktası çıkarılmış çemberdir. $d \neq 0$ için $-y/(x^2 + y^2) = d$ eğrisi, merkezi $-\frac{i}{2d}$ ve yarıçapı $\frac{1}{2|d|}$ olan, $0$ noktası çıkarılmış çemberdir. $0$ seviyeleri, $0$ noktası çıkarılmış iki eksendir. Merkezleri gerçek eksende $p$ ve sanal eksende $q$, yarıçapları $|p|$ ve $|q|$ olan iki çember $|p - q|^2 = |p|^2 + |q|^2$ eşitliğini sağlar. Bu yüzden her ortak noktada yarıçaplar ortogonaldir ve çemberler de öyledir. $(1/z)' = -1/z^2 \neq 0$ olduğundan bu, @cor:hol-orthogonal-levels ile uyumludur.
3. $k = n/2$ adımı, $1/z$'nin sonlu olmadığı $z = 0$ noktasını verir. Program parçayı orada kapatır ve gerçek eksenin $[-\frac n2, -1]$ ve $[1, \frac n2]$ doğru parçaları üzerinde iki parça çizer. $0$'a en yakın noktalar görüntüde uzun adımlar verir ve bir adım $J$'den uzun olduğunda orada da bir parça kapatılır, tek noktalı parçalar atılır. Program iki parçayı hiçbir zaman $\infty$ üzerinden birleştirmez.
:::

## Alıştırmalar

::: solution exr:hol-arithmetic
1. $(1 + 5i)(2 - i) = 2 - i + 10i - 5i^2 = 7 + 9i$ ve toplam $10 + 7i$'dir.
2. $\dfrac{1 + i}{2 - 3i} = \dfrac{(1 + i)(2 + 3i)}{13} = \dfrac{-1 + 5i}{13}$.
3. $2027 = 4 \cdot 506 + 3$, bu yüzden $i^{2027} = i^3 = -i$. Sonra $(1 - i)^2 = -2i$, bu yüzden $(1 - i)^{10} = (-2i)^5 = -32 i^5 = -32 i$.
:::

::: solution exr:hol-moduli
1. $|3 + 4i| = 5$, $|(1 + i)^7| = (\sqrt2)^7 = 8\sqrt2$ ve üçüncü modül $|2 + i|^3 / |1 - 2i|^2 = 5^{3/2} / 5 = \sqrt5$'tir.
2. Eşlenik alma çarpımları ve $\bar 1 = 1$ eşitliğini korur, bu yüzden $\bar z \cdot \overline{1/z} = \overline{z \cdot (1/z)} = 1$ ve $\overline{1/z} = 1/\bar z$. $n \ge 0$ için $|z^n| = |z|^n$, tümevarımla $|zw| = |z||w|$ eşitliğinden çıkar. Ayrıca $|z| \cdot |1/z| = 1$, bu yüzden $|z^{-n}| = |1/z^n| = 1/|z|^n$.
3. Birinci küme, $1$ ve $-1$ noktalarına eşit uzaklıktaki noktaların kümesi, yani sanal eksendir. $|z - i|^2 - |z + i|^2 = -4 \operatorname{Im} z$ olduğundan ikinci küme, $\operatorname{Im} z > 0$ üst yarı düzlemidir.
:::

::: solution exr:hol-polar-roots
1. $1 - \sqrt3 i = 2(\cos(-\frac\pi3) + i \sin(-\frac\pi3))$ ve $\operatorname{Arg} = -\frac\pi3$. $-5 = 5(\cos\pi + i \sin\pi)$ ve $\operatorname{Arg} = \pi$.
2. $(1 - \sqrt3 i)^6 = 2^6 (\cos(-2\pi) + i \sin(-2\pi)) = 64$.
3. $i = \cos\frac\pi2 + i \sin\frac\pi2$, bu yüzden küp köklerin argümanları $\frac\pi6$, $\frac{5\pi}{6}$ ve $\frac{3\pi}{2}$'dir. Bunlar $\frac{\sqrt3}{2} + \frac i2$, $-\frac{\sqrt3}{2} + \frac i2$ ve $-i$'dir. Sonra $-16 = 16(\cos\pi + i \sin\pi)$, bu yüzden dördüncü dereceden kökler $2(\cos(\frac\pi4 + \frac{k\pi}{2}) + i \sin(\frac\pi4 + \frac{k\pi}{2}))$'dir. Bunlar $\pm\sqrt2 \pm \sqrt2 i$ olan dört sayıdır.
:::

::: solution exr:hol-cr-check
1. $u = x^3 - 3xy^2 - 2x$ ve $v = 3x^2 y - y^3 - 2y$. O zaman $u_x = 3x^2 - 3y^2 - 2 = v_y$ ve $u_y = -6xy = -v_x$. Kısmi türevler süreklidir, bu yüzden @thm:hol-cr-sufficient ile $f$, $\mathbb{C}$ üzerinde holomorftur ve $f' = 3z^2 - 2$.
2. $r^2 = x^2 + y^2$ ile $u = x/r^2$ ve $v = -y/r^2$. O zaman $u_x = (y^2 - x^2)/r^4 = v_y$ ve $u_y = -2xy/r^4 = -v_x$ olur ve bunlar $\mathbb{C} \setminus \{0\}$ üzerinde süreklidir. Bu yüzden $f$ orada holomorftur ve $f' = u_x + i v_x = -(x - iy)^2 / r^4 = -\bar z^2 / |z|^4 = -1/z^2$.
3. $u = x^2$ ve $v = y^2$, bu yüzden $u_y = 0 = -v_x$ ve $u_x = v_y$ denklemi $2x = 2y$ olur. Kısmi türevler süreklidir, bu yüzden $f$'nin her noktada tam türevi vardır (@thm:c1-implies-differentiable). @thm:hol-cauchy-riemann ile $f$ yalnızca $y = x$ doğrusu üzerinde karmaşık türevlenebilirdir ve $f'(x + ix) = 2x$. Doğru hiçbir disk içermez, bu yüzden $f$ hiçbir açık kümede holomorf değildir.
:::

::: solution exr:hol-parallelogram
1. $|z \pm w|^2 = |z|^2 \pm 2 \operatorname{Re}(z \bar w) + |w|^2$. İki denklemi toplayın. $0$, $z$, $z + w$ ve $w$ noktaları, köşegenleri $z + w$ ve $z - w$ olan bir paralelkenarın köşeleridir. Yani yasa, iki köşegenin karelerinin toplamının dört kenarın karelerinin toplamına eşit olduğunu söyler.
2. Madde 1 gereğince eşitlik ancak ve ancak $\operatorname{Re}(z \bar w) = |z||w| = |z \bar w|$, yani $z \bar w = s$ sayısı $> 0$ olan bir gerçek sayı ise geçerlidir. O zaman $w = s / \bar z = (s / |z|^2) z$. Tersine, $t > 0$ ile $w = tz$ için $|z + w| = (1 + t)|z| = |z| + |w|$.
3. $|1 - \bar w z|^2 = 1 - 2 \operatorname{Re}(\bar w z) + |w|^2 |z|^2$ ve $|z - w|^2 = |z|^2 - 2 \operatorname{Re}(z \bar w) + |w|^2$. Ortadaki terimler eşittir, bu yüzden fark $1 + |z|^2 |w|^2 - |z|^2 - |w|^2 = (1 - |z|^2)(1 - |w|^2) > 0$ olur. $|\bar w z| < 1$ olduğundan $1 - \bar w z$ sayısı $0$ değildir ve $|1 - \bar w z|^2$'ye bölmek eşitsizliği verir.
:::

::: solution exr:hol-inversion-sphere
1. $1/z = \bar z / |z|^2 = (x - iy)/|z|^2$ ve $|1/z|^2 = 1/|z|^2$. Önceki çözümdeki gibi pay ve paydayı $|z|^2$ ile çarpın:
$$ P(1/z) = \frac{(2x, \; -2y, \; 1 - |z|^2)}{|z|^2 + 1} = R(P(z)) . $$
Ayrıca $R(0, 0, -1) = (0, 0, 1)$, bu yüzden $R$, $P(0)$ ile $P(\infty) = N$ noktalarının yerini değiştirir.
2. $J$, $\hat{\mathbb{C}}$ üzerindeki $z \mapsto 1/z$ dönüşümü olsun. Madde 1, $P \circ J = R \circ P$ verir. $R$ dönmesi uzaklıkları korur, bu yüzden $\chi(Jz, Jw) = |R P(z) - R P(w)| = |P(z) - P(w)| = \chi(z, w)$.
3. $C$, $\mathbb{C}$ içinde bir çember ya da $\infty$ ile birlikte bir doğru olsun. @thm:hol-stereographic-circles ile $P(C)$, $S$ üzerinde bir çemberdir, yani bir $\Pi$ düzleminin kesitidir. O zaman $R(P(C))$, $S$'nin $R(\Pi)$ düzlemiyle kesitidir, yine bir çemberdir. Teoremi yeniden kullanırsak $J(C) = P^{-1}(R(P(C)))$, $\mathbb{C}$ içinde bir çember ya da $\infty$ ile birlikte bir doğrudur. $J(C)$, ancak ve ancak $\infty = J(0)$ noktasını içeriyorsa, yani $C$, $0$'dan geçiyorsa bir doğrudur.
:::

::: solution exr:hol-where-differentiable
1. $u = x^2 + y^2$ ve $v = 0$, bu yüzden @eq:hol-cauchy-riemann denklemleri $2x = 0$ ve $2y = 0$ olur. Kısmi türevler süreklidir, bu yüzden $f$'nin her yerde tam türevi vardır ve @thm:hol-cauchy-riemann ile yalnızca $f'(0) = 0$ olan $0$'da karmaşık türevlenebilirdir.
2. $z \operatorname{Re} z = x^2 + ixy$, bu yüzden $u_x = 2x$, $v_y = x$, $u_y = 0$ ve $v_x = y$. Denklemler $x = 0$ ve $y = 0$ verir. Yani $f$ yalnızca $0$'da karmaşık türevlenebilirdir, $f'(0) = 0$ olur ve hiçbir açık kümede holomorf değildir.
3. $f$ iki eksende de sıfırdır, bu yüzden $0$'da $u_x = u_y = 0$ ve $v = 0$. Yani denklemler $0$'da sağlanır. Gerçek $t > 0$ ve $h = t(1 + i)$ için $\big( f(h) - f(0) \big)/h = t / (t(1 + i)) = (1 - i)/2$ bulunur, gerçek $h$ için bölüm $0$'dır. Bu yüzden bölümün $0$'da limiti yoktur. @thm:hol-cauchy-riemann ile $f$'nin $0$'da tam türevi yoktur.
:::

::: solution exr:hol-harmonic-conjugate
1. $u_{xx} + u_{yy} = 6x - 6x = 0$. Denklemler $v_y = u_x = 3x^2 - 3y^2$ ister, bu yüzden $v = 3x^2 y - y^3 + \varphi(x)$. O zaman $v_x = 6xy + \varphi'(x)$, $-u_y = 6xy$ değerine eşit olmalıdır, yani $\varphi$ bir $c$ sabitidir. Bu yüzden $v = 3x^2 y - y^3 + c$ ve $u + iv = z^3 + ic$.
2. $\Delta u = e^x \cos y - e^x \cos y - 0 = 0$. Sonra $v_y = u_x = e^x \cos y - 2y$ eşitliği $v = e^x \sin y - y^2 + \varphi(x)$ verir ve $v_x = e^x \sin y + \varphi'(x) = -u_y = e^x \sin y + 2x$ eşitliği $\varphi = x^2 + c$ verir. Bu yüzden $u + iv = E(z) + iz^2 + ic$, burada $E$, @ex:hol-exponential-cr içindeki fonksiyondur.
3. $\Delta u = 2 + 4 = 6 \neq 0$. @chk:hol-holomorphic cevabındaki gibi, $v_y = u_x = 2x$ ve $v_x = -u_y = -4y$ olan bir $v$ fonksiyonu için $\partial_x v_y = 2$ ve $\partial_y v_x = -4$ olurdu, bu da @thm:schwarz ile çelişir.
:::

::: solution exr:hol-grid-compute
1. Dönüşüm, kutbu $-1$ olan $f(z) = 1 - 2/(z + 1)$ dönüşümüdür ve $f(-1) = \infty$, $f(\infty) = 1$. $x = -1$ ve $y = 0$ doğruları kutuptan geçer. Bu doğrular üzerinde program sonlu olmayan değerlerle ya da kutba yakın uzun adımlarla karşılaşır ve orada bir parçayı kapatır, böylece her görüntüyü iki parça olarak çizer. Örneğin $f(-1 + iy) = 1 + 2i/y$, bu yüzden $x = -1$ doğrusu $\operatorname{Re} w = 1$ doğrusuna gider ve program $\operatorname{Im} w \ge \frac12$ ve $\operatorname{Im} w \le -\frac12$ olan iki parçayı çizer. Gerçek eksen gerçek eksene gider. Diğer doğrular, @exr:hol-inversion-sphere ve $f$'nin biçimi gereğince $1$'den geçen çemberlere gider.
2. Sanal eksen, $1$ noktası çıkarılmış birim çembere, sağ yarı düzlem ise açık birim diske gider. Gerçekten de ancak ve ancak $|z - 1| < |z + 1|$, yani $\operatorname{Re} z > 0$ ise $|f(z)| < 1$ olur ve ancak ve ancak $\operatorname{Re} z = 0$ ise $|f(z)| = 1$ olur. Tersine, $w \neq 1$ için $z = (1 + w)/(1 - w)$ sayısı için $f(z) = w$ ve $\operatorname{Re} z = (1 - |w|^2)/|1 - w|^2$ olur. Bu gerçek kısım $|w| < 1$ için pozitif, $|w| = 1$ için $0$'dır.
3. Burada $f'(z) = 2/(z + 1)^2$ ve $f'(2 + i) = 2/(8 + 6i) = 0.16 - 0.12i$. Program yaklaşık $5.0 \cdot 10^{-6}$, $5.0 \cdot 10^{-10}$ ve $4.2 \cdot 10^{-11}$ sapmalarını verir. Merkezî fark bölümünün Taylor formülünden gelen hatası $h^2$ mertebesindedir, bu yüzden $h$ $10^{-2}$ katına inince sapma önce $10^{-4}$ katına iner. Küçük $h$ için $10^{-16}/h$ mertebesindeki yuvarlama hatası daha büyüktür ve $h = 10^{-8}$ için sapma yeniden yaklaşık $7 \cdot 10^{-9}$'a çıkar.
:::

::: solution exr:hol-lean
Mathlib'deki norm, modüldür ve normlu cisimler ve iç çarpım uzayları için olan lemmalar $\mathbb{C}$ için de geçerlidir. `Complex.mul_conj` lemması $z \bar z$ değerini `Complex.normSq z` gerçek sayısı olarak verir ve `Complex.normSq_eq_norm_sq` bunu `‖z‖ ^ 2` biçimine çevirir. Paralelkenar yasası, $\mathbb{R}$ üzerindeki her iç çarpım uzayında geçerlidir ve $\mathbb{C}$ de bunlardan biridir.

```lean
import Mathlib
open ComplexConjugate

example (z w : ℂ) : ‖z * w‖ = ‖z‖ * ‖w‖ := norm_mul z w

example (z w : ℂ) : ‖z + w‖ ≤ ‖z‖ + ‖w‖ := norm_add_le z w

example (z : ℂ) : z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ) := by
  rw [Complex.mul_conj, Complex.normSq_eq_norm_sq]

example (z w : ℂ) : ‖z + w‖ ^ 2 + ‖z - w‖ ^ 2 = 2 * ‖z‖ ^ 2 + 2 * ‖w‖ ^ 2 := by
  have := parallelogram_law_with_norm ℝ z w
  nlinarith [this]
```

`parallelogram_law_with_norm` lemması yasayı `‖z + w‖ * ‖z + w‖` gibi çarpımlarla ifade eder ve `nlinarith` bunları karelere çevirir.
:::

::: solution exr:hol-cr-polar
1. $\omega = \cos\theta_0 + i \sin\theta_0$ olsun, yani $a = r_0 \omega$. $\gamma$, $\gamma(t_0) = a$ olan türevlenebilir bir eğri olsun. @eq:hol-linear-approximation ile $f(\gamma(t)) - f(a) = \big( f'(a) + r(\gamma(t) - a) \big) (\gamma(t) - a)$. $t - t_0$'a bölün ve $t \to t_0$ alın: o zaman $(f \circ \gamma)'(t_0) = f'(a) \gamma'(t_0)$. $\gamma(r) = r\omega$ ışını için bu, $U_r + i V_r = f'(a) \omega$ verir. $\gamma(\theta) = r_0(\cos\theta + i \sin\theta)$ çemberi için $\gamma'(\theta_0) = i r_0 \omega$, bu yüzden $U_\theta + i V_\theta = i r_0 f'(a) \omega = i r_0 (U_r + i V_r)$. Gerçek ve sanal kısımları karşılaştırın: $U_\theta = -r_0 V_r$ ve $V_\theta = r_0 U_r$.
2. $U_r + i V_r = f'(a) \omega$ ve $\bar\omega \omega = 1$ eşitliklerinden.
3. $U = \ln r$ ve $V = \theta$ için $U_r = 1/r = V_\theta / r$ ve $V_r = 0 = -U_\theta / r$. $\theta = \operatorname{Arg} z \in (-\pi, \pi)$ için $\tan(\theta/2) = \sin\theta / (1 + \cos\theta) = y/(|z| + x)$ formülü, $(-\infty, 0]$ dışında $|z| + x > 0$ olduğundan $\operatorname{Arg} z = 2\arctan\big( y/(|z| + x) \big)$ verir. Bir hesap $v_x = -y/|z|^2$ ve $v_y = x/|z|^2$ verir, $u = \frac12 \ln(x^2 + y^2)$ ise $u_x = x/|z|^2$ ve $u_y = y/|z|^2$ verir. Bunlar süreklidir ve @eq:hol-cauchy-riemann denklemlerini sağlar, bu yüzden @thm:hol-cr-sufficient ile $f$ holomorftur. Madde 2 ile $f'(a) = \bar\omega \cdot \frac{1}{r_0} = 1/a$.
:::

::: solution exr:hol-line-constant
1. $g = (f - c)/w$ fonksiyonu $U$ üzerinde gerçek değerli bir holomorf fonksiyondur, bu yüzden $\operatorname{Im} g = 0$ sabittir. @prop:hol-modulus-constant ile $g$ sabittir ve $f = c + wg$ de öyledir.
2. $f = u + iv$ için $(a - ib)(u + iv) = (au + bv) + i(av - bu)$. Bu yüzden $\operatorname{Re}\big( (a - ib) f \big) = 0$ olur ve @prop:hol-modulus-constant ile $(a - ib) f$ sabittir. $a - ib \neq 0$ olduğundan $f$ sabittir.
3. O zaman $(f + \bar f)/2 = \operatorname{Re} f$ fonksiyonu gerçek değerli holomorf bir fonksiyondur. Madde 1 ile sabittir ve @prop:hol-modulus-constant ile $f$ de sabittir.
:::

::: solution exr:hol-angles
1. @exr:hol-cr-polar çözümündeki gibi $(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$ ve bu hız vektörleri $0$ değildir. Yeni hız vektörlerinin bölümü $f'(a) \gamma_2'(0) / \big( f'(a) \gamma_1'(0) \big) = \gamma_2'(0) / \gamma_1'(0)$ olur, bu yüzden açı aynıdır.
2. $\bar\gamma_j$ eğrilerinin hız vektörleri $\overline{\gamma_j'(0)}$'dir ve bölümleri $\overline{\gamma_2'(0) / \gamma_1'(0)}$ olur. Eşlenik alma her argümanın işaretini değiştirir (@def:hol-argument).
3. Doğrular $|v_j| = 1$ ve $v_2 / v_1 = \cos\alpha + i \sin\alpha$ olmak üzere $\{ t v_j : t \in \mathbb{R} \}$ olsun. Görüntüleri $\{ s v_j^2 : s \ge 0 \}$ ışınlarıdır ve @prop:hol-polar-product ile $v_2^2 / v_1^2 = \cos 2\alpha + i \sin 2\alpha$. @fig:hol-level-curves içinde $u = 0$ kümesi köşegen çiftidir ve $z^2$ onu sanal eksene gönderir, $v = 0$ kümesi eksen çiftidir ve $z^2$ onu gerçek eksene gönderir. Görüntüdeki ışınlar $\pi/2$ açısıyla kesişir, bu yüzden $0$'daki doğrular $\pi/4$ açısıyla kesişir. $f'(0) = 0$ olduğundan madde 1 uygulanmaz.
:::

::: solution exr:hol-looman
1. Kısmi türevler sürekli ise @thm:hol-cr-sufficient uygulanır. Genel durumda dört kısmi türev sürekli olmayabilir ve kısmi türevleri olan bir fonksiyonun tam türevi olmayabilir. Bu yüzden ispat @thm:hol-cauchy-riemann teoremini kullanamaz. Looman ve Menchoff ispatı Baire kategori teoremini kullanır.
2. $E$, @ex:hol-exponential-cr içindeki fonksiyon olsun. O zaman $g(w) = E(-w)$, bu yüzden @prop:hol-rules ile $g$ tam fonksiyondur. $z \mapsto 1/z^4$ dönüşümü $\mathbb{C} \setminus \{0\}$ üzerinde holomorftur ve @prop:hol-rules içindeki zincir kuralıyla $f$ de öyledir.
3. Gerçek $t \neq 0$ için $t^4$ ve $(it)^4$ ikisi de gerçek $t^4$ sayısıdır, bu yüzden $f(t) = f(it) = g(t^{-4}) = e^{-1/t^4}$. $s > 0$ için $e^s \ge s$ olduğundan $0 < e^{-1/t^4} \le t^4$. Bu yüzden $f(t)/t$ ve $f(it)/t$ oranları $0$'a yakınsar ve $0$'da $u_x = v_x = u_y = v_y = 0$ olur. Diğer noktalarda @eq:hol-cauchy-riemann, madde 2 ve @thm:hol-cauchy-riemann ile sağlanır.
4. $z = t(1 + i)/\sqrt2$ için $z^2 = t^2 i$ ve $z^4 = -t^4$. Bu yüzden $f(z) = g(-t^{-4}) = e^{1/t^4}$ ve bu, $t \to 0$ iken $\infty$'a gider. Yani $f$, $0$'da sürekli değildir ve @prop:hol-linear-approximation ile orada karmaşık türevlenebilir değildir.
:::

::: solution exr:hol-no-three
1. Her $y$ için $|L_x y|^2 = |x|^2 |y|^2$ olması, her $y$ için $\langle (L_x^{\mathsf T} L_x - |x|^2 I) y, y \rangle = 0$ demektir. $L_x^{\mathsf T} L_x - |x|^2 I$ matrisi simetriktir ve her $y$ için $\langle By, y \rangle = 0$ olan simetrik bir $B$ matrisi, $\langle B(y + y'), y + y' \rangle = 0$ eşitliğinden dolayı $0$'dır.
2. Çift doğrusallıktan $L_{u + tv} = L_u + t L_v$ ve $|u + tv|^2 = 1 + t^2$. Madde 1, $L_u^{\mathsf T} L_u + t (L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) + t^2 L_v^{\mathsf T} L_v = (1 + t^2) I$ verir. $L_u^{\mathsf T} L_u = L_v^{\mathsf T} L_v = I$ ile geriye her $t$ için $t(L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u) = 0$ kalır.
3. Madde 2 ile $A^{\mathsf T} = L_v^{\mathsf T} L_u = -A$. Kare matris $L_u$, $L_u^{\mathsf T} L_u = I$ eşitliğini sağlar, bu yüzden ortogonaldir ve $L_u L_u^{\mathsf T} = I$ de olur. O zaman $A^{\mathsf T} A = L_v^{\mathsf T} L_u L_u^{\mathsf T} L_v = L_v^{\mathsf T} L_v = I$. Yani $A^2 = -A^{\mathsf T} A = -I$.
4. $(\det A)^2 = \det(-I) = (-1)^3 = -1$ ve bu, gerçek sayı $\det A$ için olanaksızdır. $\mathbb{R}^2$ içinde $\det(-I) = 1$ olur ve bir çelişki yoktur: $u = 1$ ve $v = i$ için $A$ matrisi $\pi/2$ dönmesidir, yani $i$ ile çarpmadır.
:::
