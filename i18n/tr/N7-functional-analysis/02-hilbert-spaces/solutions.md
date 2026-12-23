---
title: "Çözümler"
source: content/N7-functional-analysis/02-hilbert-spaces/solutions.md
source_hash: "fbf9e7d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hilb-examples
1. $\lVert x \rVert^2 = \sum_{k \ge 1} 4^{-k} = \frac13$, dolayısıyla $\lVert x \rVert = \frac{1}{\sqrt3}$. Ayrıca $\langle x, y \rangle = \overline{x_1} \cdot 1 = \frac12$.
2. $(0, \frac12)$ üzerinde $f' = 1$ ve $(\frac12, 1)$ üzerinde $f' = -1$ olur, dolayısıyla $\lVert f \rVert^2 = 1$. Sınır $|f(\frac12)| \le \sqrt{\frac14} \cdot 1 = \frac12$ verir ve $f(\frac12) = \frac12$'dir, dolayısıyla eşitlik sağlanır. Hatta @ex:hilb-green örneğindeki $G_{1/2}$ ile $f = 2 G_{1/2}$ olur.
3. $f(1) = 1 \ne 0$.
:::

::: answer chk:hilb-parallelogram
1. $x + y = (4, 1)$ ve $x - y = (-2, 3)$, dolayısıyla sol taraf $17 + 13 = 30$'dur. Sağ taraf $2 (5 + 10) = 30$'dur.
2. $\langle x, y \rangle = \frac14 (25 - 9) = 4$.
3. Hayır, birim küresi bir karedir. $e_1, e_2$ çifti yasada $2 + 2$'ye karşı $1 + 1$ verir, dolayısıyla @thm:hilb-jordan-von-neumann gereğince norm hiçbir iç çarpımdan gelmez.
:::

::: answer chk:hilb-projection
1. Koordinatların ortalaması $\frac13$'tür, dolayısıyla $P x = (\frac23, -\frac13, -\frac13)$ ve $x - P x = (\frac13, \frac13, \frac13)$ olur. Uzaklık $\frac{1}{\sqrt3}$'tür.
2. $P f = \mathbf{1}_{(1/2, 1]}$ ve uzaklık $\lVert \mathbf{1}_{[0, 1/2]} \rVert = \frac{1}{\sqrt2}$'dir.
3. Hayır. @prop:hilb-perp-perp gereğince $M$ yoğundur, ama kapalı olmak zorunda değildir. @ex:hilb-l2-hyperplanes örneğindeki $D$ alt uzayı için $D^\perp = \{0\}$ ve $D \ne \ell^2$ olur. $M$ kapalı ise $M = \overline M = H$ olur.
:::

::: answer chk:hilb-riesz
1. $y = (2, -1, 2)$ ve $\lVert f \rVert = \lVert y \rVert = 3$.
2. $\langle y, z \rangle = z_1 + \overline{(1 - i)} z_2$ olduğundan $y = (1, 1 - i)$. Ayrıca $\lVert f \rVert = \sqrt{1 + 2} = \sqrt3$.
3. $\lVert \delta_{1/3} \rVert = \sqrt{\frac13 \cdot \frac23} = \frac{\sqrt2}{3} \approx 0.471$. Cauchy-Schwarz eşitsizliğinin eşitlik durumu gereğince en iyi $f$, $f(\frac13) = \frac{\sqrt2}{3}$ olan $G_{1/3} / \lVert G_{1/3} \rVert = \frac{3}{\sqrt2} G_{1/3}$ fonksiyonudur.
:::

::: answer chk:hilb-orthonormal
1. Birincisi yakınsar, çünkü $\sum 1/k^2 < \infty$ (@lem:hilb-series). İkincisi yakınsamaz, çünkü $\sum 1/k = \infty$.
2. $a_1 = \frac32 \int_{-1}^{1} x e^x \, dx = \frac32 \cdot \frac2e = \frac3e \approx 1.104$.
3. $x - y$ için Parseval özdeşliği gereğince $\lVert x - y \rVert^2 = \sum_k |c_k - d_k|^2$.
:::

::: answer chk:hilb-fourier
1. $c_0 = \frac12$ ve $n \ne 0$ için $c_n = \frac{1}{2\pi} \int_0^\pi e^{-i n x} \, dx = \frac{1 - (-1)^n}{2 \pi i n}$. Bu, çift $n$ için $0$ ve tek $n$ için $\frac{1}{\pi i n}$'dir. Parseval özdeşliği $\frac12 = \frac14 + 2 \sum_{n \text{ tek}, \, n > 0} \frac{1}{\pi^2 n^2}$ verir, dolayısıyla toplam $\frac{\pi^2}{8}$'dir.
2. $\langle 1, f \rangle = \frac14$, $\langle \psi_{0,0}, f \rangle = \frac14$, $\langle \psi_{1,0}, f \rangle = \sqrt2 \cdot \frac14$ olur ve $f$, $V_2$ içinde olduğundan öteki bütün katsayılar $0$'dır. Parseval: $\frac{1}{16} + \frac{1}{16} + \frac{2}{16} = \frac14 = \lVert f \rVert^2$.
3. $L^2$'de yakınsaklık, ölçüsü $0$ olan tek bir noktayı görmez. $S_N(\pi)$ hakkında hiçbir bilgi vermez.
:::

::: answer chk:hilb-lax-milgram
1. $\int u' u = 0$ olduğundan $a(u, u) = \lVert u \rVert^2 + 2 \int u' u + \int u^2 = \lVert u \rVert^2 + \int u^2$ olur. Demek ki $\alpha = 1$ ile koersiftir ve $C = 1 + \frac{2}{\sqrt6} + \frac16$ ile sınırlıdır. Simetrik değildir: $u = \sin \pi x$ ve $v = \sin 2 \pi x$ için $a(u, v) - a(v, u) = 2 \int (u' v - v' u) = \frac{16}{3}$ olur.
2. Her $v \in H_0^1$ için $\int_0^1 u' v' = \int_0^1 v$. Form iç çarpımın kendisidir, dolayısıyla $\alpha = C = 1$. Zayıf çözüm, @sec:hilb-riesz kısmındaki $u = \frac12 x (1 - x)$'tir.
3. $h = \frac12$ ile $a(\varphi_1, \varphi_1) = 4$ ve $\ell(\varphi_1) = \frac12$, dolayısıyla $c_1 = \frac18$. Bu, $u(\frac12) = \frac18$ değerinin tam kendisidir.
:::

## Alıştırmalar

::: solution exr:hilb-dist-x2
1. Sabitler $1$'in katlarıdır ve $\lVert 1 \rVert = 1$'dir. Demek ki izdüşüm $\langle 1, x^2 \rangle = \frac13$'tür. Uzaklığın karesi $\lVert x^2 \rVert^2 - \frac19 = \frac15 - \frac19 = \frac{4}{45}$, dolayısıyla uzaklık $\frac{2}{3 \sqrt 5} \approx 0.298$'dir.
2. $1, x$ fonksiyonlarının $[0, 1]$ üzerindeki Gram matrisi $\begin{pmatrix} 1 & 1/2 \\ 1/2 & 1/3 \end{pmatrix}$ ve $b = (\int x^2, \int x^3) = (\frac13, \frac14)$'tür. $a + \frac12 b = \frac13$ ve $\frac12 a + \frac13 b = \frac14$ denklemleri $b = 1$ ve $a = -\frac16$ verir. Demek ki izdüşüm $x - \frac16$'dır. Hata $\int x^4 - \langle x - \frac16, x^2 \rangle = \frac15 - (\frac14 - \frac{1}{18}) = \frac{1}{180}$, dolayısıyla uzaklık $\frac{1}{\sqrt{180}} \approx 0.0745$'tir. Demek ki doğrular, hatanın karesini $\frac{4}{45}$'ten $\frac{1}{180}$'e indirir.
:::

::: solution exr:hilb-exp-line
Burada $b = (\int e^x, \int x e^x) = (e - 1, 1)$'dir. $a + \frac12 b = e - 1$ ve $\frac12 a + \frac13 b = 1$ denklemleri $b = 18 - 6 e$ ve $a = 4 e - 10$ verir. Demek ki $p = (4 e - 10) + (18 - 6 e) x \approx 0.8731 + 1.6903 x$ olur. Hata şudur:
$$ \lVert e^x - p \rVert^2 = \int_0^1 e^{2x} - a (e - 1) - b = \frac{e^2 - 1}{2} - (4 e^2 - 20 e + 28) \approx 0.00394 , $$
dolayısıyla $\lVert e^x - p \rVert \approx 0.0628$ olur. Taylor polinomu için $\int_0^1 (e^x - 1 - x)^2 = \frac{e^2 - 1}{2} - 2 e + \frac73 \approx 0.0913$, dolayısıyla hata yaklaşık $0.302$'dir ve neredeyse beş kat daha büyüktür. Taylor polinomu $0$ yakınında iyi, $1$ yakınında kötüdür.
:::

::: solution exr:hilb-riesz-x
1. $g(x) = x$ olsun. O zaman $g \in L^2[0, 1]$ olur ve $g$ gerçek olduğundan $\ell(f) = \int_0^1 \overline{g} f = \langle g, f \rangle$ olur. @thm:hilb-riesz-frechet teoremindeki teklik gereğince $g$, $\ell$'nin vektörüdür ve $\lVert \ell \rVert = \lVert g \rVert = \big( \int_0^1 x^2 \, dx \big)^{1/2} = \frac{1}{\sqrt 3} \approx 0.577$ olur.
2. $u = \frac16 (x - x^3)$ olsun. O zaman $u(0) = u(1) = 0$ ve $u'' = -x$ olur. $v \in H_0^1$ için kısmi integrasyon $\langle u, v \rangle = \int u' v' = -\int u'' v = \int x v = \ell(v)$ verir. Demek ki $u$, $\ell$'nin vektörüdür ve
$$ \lVert \ell \rVert^2 = \int_0^1 \frac{(1 - 3x^2)^2}{36} \, dx = \frac{1}{36} \Big( 1 - 2 + \frac95 \Big) = \frac{1}{45} , $$
olur, dolayısıyla $\lVert \ell \rVert = \frac{1}{\sqrt{45}} \approx 0.149$'dur. Ayrıca $\int_0^1 (\min(x, t) - x t) t \, dt = \frac{x^3}{3} + \frac{x (1 - x^2)}{2} - \frac{x}{3} = \frac{x - x^3}{6}$ olur.
:::

::: solution exr:hilb-legendre-p3
$\langle 1, x^3 \rangle = 0$ ve $\langle v_2, x^3 \rangle = 0$ olduğundan (integrandlar tek fonksiyondur) yalnızca $v_1$ katkı verir: $v_3 = x^3 - \frac{\langle x, x^3 \rangle}{\langle x, x \rangle} x = x^3 - \frac{2/5}{2/3} x = x^3 - \frac35 x$. O zaman $\lVert v_3 \rVert^2 = \frac27 - \frac65 \cdot \frac25 + \frac{9}{25} \cdot \frac23 = \frac{8}{175}$ olur. $v_3(1) = \frac25$ olduğundan $P_3 = \frac12 (5 x^3 - 3 x)$'tir.
:::

::: solution exr:hilb-dense-perp
1. @prop:hilb-legendre ispatının $[0, 1]$ üzerindeki hâli gereğince polinomlar $L^2[0, 1]$ içinde yoğundur. $g \in L^2[0, 1]$, her $n \ge 1$ için $x^n$'ye ortogonal olsun. O zaman $x g \in L^2[0, 1]$, her $m \ge 0$ için $x^m$'ye, dolayısıyla bütün polinomlara ortogonaldir. @prop:hilb-perp-perp gereğince hemen her yerde $x g = 0$, dolayısıyla hemen her yerde $g = 0$ olur. Yine @prop:hilb-perp-perp gereğince $p(0) = 0$ olan polinomlar yoğundur.
2. Böyle her $p$ için $\lVert 1 - p \rVert_\infty \ge |1 - p(0)| = 1$ olur. Demek ki $1$ sabiti, bunların $C[0, 1]$ içindeki kapanışında değildir.
:::

::: solution exr:hilb-basel-four
$n \ne 0$ için iki kez kısmi integrasyon $\int_{-\pi}^{\pi} x^2 e^{-i n x} \, dx = \frac{2}{i n} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{4 \pi (-1)^n}{n^2}$ verir, çünkü sınır terimleri sadeleşir. Demek ki $c_n = \frac{2 (-1)^n}{n^2}$ ve $c_0 = \frac{1}{2\pi} \int x^2 = \frac{\pi^2}{3}$ olur. $\lVert x^2 \rVert^2 = \frac{1}{2\pi} \int x^4 = \frac{\pi^4}{5}$ ile Parseval özdeşliği şunu verir:
$$ \frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \sum_{n \ge 1} \frac{1}{n^4} , \qquad \text{yani} \qquad \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{8} \Big( \frac15 - \frac19 \Big) = \frac{\pi^4}{90} . $$
:::

::: solution exr:hilb-even-odd
1. $R f(x) = f(-x)$ olsun. O zaman $R$ doğrusaldır ve normu korur, dolayısıyla süreklidir ve $E = \{ f : R f = f \}$ kapalıdır. $f \in E$ ve $g \in O$ için $\overline f g$ tek fonksiyondur, dolayısıyla $\langle f, g \rangle = 0$ ve $O \subseteq E^\perp$ olur. Tersine, $g \in E^\perp$ olsun ve $e = \frac12 (g + R g) \in E$ ve $o = \frac12 (g - R g) \in O$ ile $g = e + o$ yazın. O zaman $0 = \langle e, g \rangle = \lVert e \rVert^2$ olur, dolayısıyla $g = o \in O$'dur.
2. $f = \frac12 (f + R f) + \frac12 (f - R f)$ yazılışında birinci parça $E$ içinde, ikincisi $O = E^\perp$ içindedir. @thm:hilb-decomposition gereğince $P_E f = \frac12 (f + R f)$ olur.
3. $P_E e^x = \cosh x$, dolayısıyla uzaklık $\lVert \sinh \rVert = \big( \int_{-1}^1 \sinh^2 x \, dx \big)^{1/2} = \big( \frac{\sinh 2}{2} - 1 \big)^{1/2} \approx 0.902$'dir.
:::

::: solution exr:hilb-weak-minus
1. $u = \frac12 x (1 - x)$ olsun. O zaman $u \in H_0^1$ ve $u' = \frac12 - x$ olur. $v \in H_0^1$ için, $v(0) = v(1) = 0$ olduğundan kısmi integrasyon $\int_0^1 u' v' = \big[ (\tfrac12 - x) v \big]_0^1 + \int_0^1 v = \int_0^1 v$ verir. Teklik gereğince $u$ zayıf çözümdür ve $u(\frac12) = \frac18$ olur.
2. @sec:hilb-riesz gereğince $u = K f$, dolayısıyla $u(x) = \int_0^{1/2} (\min(x, t) - x t) \, dt$ olur. $x \le \frac12$ için bu $\frac{x^2}{2} + x (\frac12 - x) - \frac{x}{8} = -\frac{x^2}{2} + \frac{3x}{8}$, $x \ge \frac12$ için $\frac18 - \frac{x}{8} = \frac{1 - x}{8}$'dir. Demek ki $u(\frac12) = \frac{1}{16}$ olur. Doğrudan bir kontrol: $(0, \frac12)$ üzerinde $u' = \frac38 - x$ ve $(\frac12, 1)$ üzerinde $u' = -\frac18$'dir. Her yarıda kısmi integrasyon şunu verir:
$$ \int_0^1 u' v' = \Big( -\frac18 v(\tfrac12) + \int_0^{1/2} v \Big) + \frac18 v(\tfrac12) = \int_0^1 f v . $$
$u'$ türevi süreklidir ve $\frac12$'deki değeri $-\frac18$'dir, ama $u''$ solda $-1$, sağda $0$'dır. Demek ki $u$'nun $\frac12$'de ikinci türevi yoktur ve problemin iki sürekli türevi olan bir çözümü yoktur.
:::

::: solution exr:hilb-projection-char
1. $y = Q z$ ise $Q y = Q^2 z = y$ olur. Demek ki $M = \{ y : Q y = y \}$, sürekli $I - Q$ dönüşümünün çekirdeğidir ve $M$ kapalıdır. $x \in H$ için $x = Q x + (x - Q x)$ yazın. Burada $Q x \in M$'dir ve $m \in M$ için şu olur:
$$ \langle m, x - Q x \rangle = \langle Q m, x - Q x \rangle = \langle m, Q x - Q^2 x \rangle = 0 . $$
Demek ki $x - Q x \in M^\perp$ olur ve @thm:hilb-decomposition teoremindeki teklik gereğince $Q x = P_M x$'tir.
2. $Q^2 (a, b) = Q(a + b, 0) = (a + b, 0)$. Cauchy-Schwarz eşitsizliği gereğince $|a + b| \le \sqrt2 \, \lVert (a, b) \rVert$ olur ve $a = b$ için eşitlik sağlanır, dolayısıyla $Q$'nun normu $\sqrt2$'dir. Bir ortogonal izdüşümün normu @prop:hilb-projection-operator gereğince $1$'dir. Ayrıca $\langle Q e_2, e_1 \rangle = 1$ ve $\langle e_2, Q e_1 \rangle = 0$ olur. Demek ki $Q^2 = Q$ yeterli değildir.
:::

::: solution exr:hilb-perp-perp
Her $u \in M$, $M^\perp$'nin her vektörüne ortogonaldir, dolayısıyla $M \subseteq (M^\perp)^\perp$ olur. Sağ taraf kapalıdır, dolayısıyla $\overline M \subseteq (M^\perp)^\perp$ olur. $N = \overline M$ kapanışı kapalı bir alt uzaydır ve $z \mapsto \langle z, x \rangle$ sürekli olduğundan $N^\perp = M^\perp$ olur. $x \in (M^\perp)^\perp$ olsun ve $z \in N^\perp = M^\perp$ ile $x = P_N x + z$ yazın. O zaman $\langle z, x \rangle = 0$ ve $\langle z, P_N x \rangle = 0$, dolayısıyla $\lVert z \rVert^2 = \langle z, x - P_N x \rangle = 0$ olur. Demek ki $x = P_N x \in N$'dir.

$M$ yoğun ise $\overline M = H$ ve $M^\perp = H^\perp = \{0\}$ olur. $M^\perp = \{0\}$ ise $\overline M = \{0\}^\perp = H$ olur.
:::

::: solution exr:hilb-galerkin-two
$h = \frac13$ ile $d = 6 + \frac29 = \frac{56}{9}$ ve $e = -3 + \frac{1}{18} = -\frac{53}{18}$, ayrıca $b_1 = b_2 = \frac13$ olur. Simetri gereğince $c_1 = c_2 = c$'dir ve $(d + e) c = \frac13$, $\frac{59}{18} c = \frac13$ verir, dolayısıyla $c = \frac{6}{59} \approx 0.101695$ olur. Düğümlerdeki hata yaklaşık $8.6 \cdot 10^{-4}$'tür; bir şapka için $\frac12$'deki hata ise $2.2 \cdot 10^{-3}$'tür.
:::

::: solution exr:hilb-cosine
1. $\int_0^1 2 \cos n \pi x \cos m \pi x \, dx = \int_0^1 (\cos (n - m) \pi x + \cos (n + m) \pi x) \, dx$ olur; bu, $n = m \ge 1$ için $1$ ve $n \ne m$ için $0$'dır. Ayrıca $\int_0^1 \sqrt2 \cos n \pi x \, dx = 0$'dır. Demek ki sistem ortonormaldir. $f$, sistemin bütün fonksiyonlarına ortogonal olsun ve $F$, $f$'nin $[-1, 1]$ aralığına çift genişlemesi olsun. O zaman $n \ge 0$ için $\int_{-1}^1 F \cos n \pi x = 2 \int_0^1 f \cos n \pi x = 0$ olur; integrand tek fonksiyon olduğundan $\int_{-1}^1 F \sin n \pi x = 0$ olur. $[-\pi, \pi]$ üzerinde $G(t) = F(t / \pi)$ olsun. O zaman $G$, $\cos n t$ ve $\sin n t$ fonksiyonlarına, dolayısıyla her $e^{i n t}$'ye ortogonaldir. @thm:hilb-trig-complete gereğince hemen her yerde $G = 0$, dolayısıyla $f = 0$ olur.
2. Ortonormallik, $\cos (n - m) \pi x - \cos (n + m) \pi x$ ile aynı hesaptır. Tamlık için $f$'nin tek fonksiyon olan genişlemesini kullanın: bu genişleme varsayım gereğince sinüslere, integrandlar tek fonksiyon olduğundan kosinüslere ve sabitlere ortogonaldir.
:::

::: solution exr:hilb-separable-converse
1. Ortonormal bir ailenin iki vektörü arasındaki uzaklık $\sqrt2$'dir. Demek ki bu vektörlerin merkez olduğu, yarıçapı $\frac{\sqrt2}{2}$ olan açık yuvarlar ayrıktır. Sayılabilir yoğun bir $D$ kümesi her yuvarla kesişir. Her yuvarda $D$'nin bir noktasını seçmek, aileden $D$'ye birebir bir dönüşüm verir, dolayısıyla aile sayılabilirdir.
2. $s_n' = \sqrt2 \cos n \pi x$, dolayısıyla @exr:hilb-cosine gereğince $\langle s_n, s_m \rangle = \int_0^1 2 \cos n \pi x \cos m \pi x = \delta_{nm}$ olur. $\langle s_n, f \rangle = 0$ eşitliğini her $n$ için sağlayan bir $f \in H_0^1$ alın. O zaman $f'$, $n \ge 1$ için $\cos n \pi x$'e ortogonaldir ve $\int_0^1 f' = f(1) - f(0) = 0$ olur. Demek ki $f'$, @exr:hilb-cosine alıştırmasındaki tam sisteme ortogonaldir ve $f' = 0$ olur. O zaman $f(x) = \int_0^x f' = 0$ olur.
:::

::: solution exr:hilb-lax-milgram-second
1. $u \in H_0^1$ ve $c_n = \langle s_n, u \rangle$ olsun. @thm:hilb-parseval gereğince $H_0^1$ içinde $u = \sum c_n s_n$ ve $\lVert u \rVert^2 = \sum c_n^2$ olur. @prop:hilb-h01 önermesinin 2. maddesi gereğince seri $L^2$ içinde de yakınsar. $L^2$ içinde $s_n$'ler ortogonaldir ve $\int s_n^2 = \frac{1}{n^2 \pi^2}$ olur. Demek ki
$$ \int_0^1 u^2 = \sum_n \frac{c_n^2}{n^2 \pi^2} \le \frac{1}{\pi^2} \sum_n c_n^2 = \frac{\lVert u \rVert^2}{\pi^2} , $$
olur ve eşitlik ancak ve ancak $n \ge 2$ için $c_n = 0$ ise sağlanır; $u = \sin \pi x$ böyledir.
2. Madde 1 gereğince $|\int u v| \le \pi^{-2} \lVert u \rVert \lVert v \rVert$, dolayısıyla $a_c$, $C = 1 + |c| / \pi^2$ ile sınırlıdır. $0 \le c < \pi^2$ için $a_c(u, u) = \lVert u \rVert^2 - c \int u^2 \ge (1 - c / \pi^2) \lVert u \rVert^2$ olur. $c < 0$ için $a_c(u, u) \ge \lVert u \rVert^2$ olur. Demek ki $a_c$ koersiftir. $v \mapsto \int f v$ fonksiyoneli, @ex:hilb-lax-milgram-one örneğindeki gibi sınırlıdır ve @thm:hilb-lax-milgram tek bir zayıf çözüm verir.
:::

::: solution exr:hilb-lax-milgram-proof
Adım 1. Sabit bir $u$ için $v \mapsto a(u, v)$ dönüşümü doğrusal ve sınırlıdır, normu en çok $C \lVert u \rVert$'dir. @thm:hilb-riesz-frechet gereğince öyle tek bir $A u \in H$ vektörü vardır ki her $v$ için $a(u, v) = \langle A u, v \rangle$ olur ve $\lVert A u \rVert \le C \lVert u \rVert$ olur. Teklik gereğince $A$ doğrusaldır. Aynı biçimde $w$, $\ell$'nin vektörü olsun, yani $\ell(v) = \langle w, v \rangle$ ve $\lVert w \rVert = \lVert \ell \rVert$ olsun. Her $v$ için $a(u, v) = \ell(v)$ denklemi $A u = w$ demektir.

Adım 2. $\rho > 0$ sabitleyin ve $T u = u - \rho (A u - w)$ olsun. O zaman $T u = u$ ancak ve ancak $A u = w$ ise geçerlidir.

Adım 3. $u, u' \in H$ ve $z = u - u'$ olsun. O zaman $T u - T u' = z - \rho A z$ olur ve şu geçerlidir:
$$ \lVert z - \rho A z \rVert^2 = \lVert z \rVert^2 - 2 \rho \, a(z, z) + \rho^2 \lVert A z \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert z \rVert^2 . $$
$\rho = \alpha / C^2$ alın. O zaman çarpan $1 - \alpha^2 / C^2$'dir; $\alpha \lVert u \rVert^2 \le a(u, u) \le C \lVert u \rVert^2$ eşitsizliğinden $\alpha \le C$ çıktığı için bu çarpan $[0, 1)$ içindedir. Demek ki $T$, tam $H$ uzayının bir büzülme dönüşümüdür ve @thm:cmap-banach gereğince tek bir sabit noktası vardır.

Sınır için $\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$ olur.
:::

::: solution exr:hilb-separable
$H$'nin sayılabilir yoğun bir $d_1, d_2, \ldots$ kümesi olduğunu varsayalım. $d_1, \dots, d_{k-1}$ vektörlerinin bir bileşimi olan her $d_k$'yi çıkarın. Geriye, germesi aynı olan sonlu ya da sonsuz bir doğrusal bağımsız vektörler dizisi kalır, dolayısıyla germe yoğundur. @prop:hilb-zorn sonrasında anlatıldığı gibi, Gram-Schmidt yöntemi bunu sayılabilir bir tam ortonormal sisteme çevirir.

Tersine, $(e_k)$ sayılabilir bir tam ortonormal sistem olsun. $D$, $c_k$'leri $\mathbb{Q}$ içinde ya da $\mathbb{K} = \mathbb{C}$ için $\mathbb{Q} + i \mathbb{Q}$ içinde olan $\sum_{k \le n} c_k e_k$ sonlu bileşimlerinin kümesi olsun. O zaman $D$ sayılabilirdir. $x \in H$ ve $\varepsilon > 0$ olsun. @thm:hilb-parseval gereğince $\lVert x - \sum_{k \le n} \langle e_k, x \rangle e_k \rVert < \varepsilon$ olan bir $n$ vardır. Her $\langle e_k, x \rangle$ yerine $|c_k - \langle e_k, x \rangle| < \varepsilon / n$ olan rasyonel bir $c_k$ koyun. Bu, toplamı $\varepsilon$'dan az değiştirir. Demek ki $D$ yoğundur.

Son iddia için $n$, $e_k$'lerin sonlu ya da sonsuz sayısı olsun. $x \mapsto (\langle e_k, x \rangle)_k$ dönüşümü, @thm:hilb-parseval sonrasında gösterdiğimiz gibi, $H$'den $\mathbb{K}^n$ ya da $\ell^2$ üzerine üniterdir.
:::

::: solution exr:hilb-trig-complete
$m \ne n$ için $\langle e_m, e_n \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (n - m) x} \, dx = 0$ olur, çünkü $e^{i (n - m) x}$ fonksiyonunun $2 \pi$ periyotlu bir ters türevi vardır. Ayrıca $\langle e_n, e_n \rangle = 1$'dir.

@prop:hilb-perp-perp gereğince $\sum_{|n| \le N} a_n e_n$ trigonometrik polinomlarının yoğun olduğunu göstermek yeter. $f \in L^2[-\pi, \pi]$ ve $\varepsilon > 0$ olsun.

1. $f$'yi $0$ ile $\mathbb{R}$'ye genişletin. @thm:lsp-dense gereğince $\mathbb{R}$ üzerinde, $L^2[-\pi, \pi]$ içinde $\lVert f - g \rVert < \varepsilon$ olan kompakt destekli sürekli bir $g$ vardır.
2. $0 < \delta < \pi$ olsun ve $\varphi$, $[-\pi, \pi]$ üzerinde, $[-\pi + \delta, \pi - \delta]$ üzerinde $1$, $\pm \pi$ noktalarında $0$ ve arada doğrusal olan sürekli fonksiyon olsun. O zaman uzunluğu $\delta$ olan iki aralıkta $|g - \varphi g| \le \sup |g|$ olur ve başka her yerde $g - \varphi g$ farkı $0$'dır. Demek ki küçük bir $\delta$ için $\lVert g - \varphi g \rVert^2 \le \frac{\delta}{\pi} (\sup |g|)^2 < \varepsilon^2$ olur.
3. $h = \varphi g$ fonksiyonu süreklidir ve $h(-\pi) = h(\pi) = 0$ olur, dolayısıyla $\mathbb{R}$ üzerinde $2\pi$ periyotlu sürekli bir fonksiyona genişler. @cor:sw-trigonometric gereğince $[-\pi, \pi]$ üzerinde $|h - T| < \varepsilon$ olan bir $T$ trigonometrik polinomu vardır, dolayısıyla $\lVert h - T \rVert \le \varepsilon$ olur.

Birlikte $\lVert f - T \rVert < 3 \varepsilon$ elde edilir.
:::

::: solution exr:hilb-haar-complete
$0 \le m < 2^n$ için $I_m = [m 2^{-n}, (m + 1) 2^{-n})$ yazın. $V_n$ uzayının boyutu $2^n$'dir. $1$ ve $j < n$ olan $\psi_{j,k}$ fonksiyonları $V_n$ içindedir, ortonormaldir ve sayıları $1 + (1 + 2 + \dots + 2^{n - 1}) = 2^n$'dir. Demek ki $V_n$'yi gererler. $A f$, her $I_m$ üzerinde $f$'nin ortalama değerini alsın. O zaman $A f \in V_n$ olur ve $f - A f$'nin her $I_m$ üzerindeki integrali $0$'dır, dolayısıyla $V_n$'ye ortogonaldir. @thm:hilb-decomposition gereğince $A f = P_{V_n} f$ olur.

@thm:lsp-dense gereğince basamak fonksiyonları $L^2[0, 1]$ içinde yoğundur. Her basamak fonksiyonu, $\mathbf{1}_{[a, b)}$ gösterge fonksiyonlarının sonlu bir bileşimidir. $a$ ve $b$'yi en yakın $m 2^{-n}$ noktalarına kaydırın. Gösterge fonksiyonu, ölçüsü en çok $2^{-n}$ olan bir kümede değişir, dolayısıyla $L^2$ içinde $V_n$'ye uzaklığı en çok $2^{-n/2}$'dir. Demek ki $V_n$'lerin birleşimi yoğundur ve Haar sistemi tamdır.
:::

::: solution exr:hilb-haar-step
1. $P_{V_n} f$, uzunluğu $h = 2^{-n}$ olan her $I$ aralığında $f$'nin ortalama değerini alır. $[0, a)$ içinde ya da $[a, 1]$ içinde kalan bir aralıkta $f$'ye eşittir. $a$'yı içinde bulunduran en çok bir $I$ aralığı vardır. $I$'nın $t h$ uzunluğundaki bir parçasında $f = 1$ ise $I$ üzerinde $P_{V_n} f = t$ olur ve $I$ üzerindeki hata $h (t (1 - t)^2 + (1 - t) t^2) = h t (1 - t) \le \frac h4$'tür.
2. $a = m / 2^n$ ise $f \in V_n$ olur ve $V_n$, $j \ge n$ olan $\psi_{j,k}$'lere ortogonaldir. Yalnızca sonlu sayıda katsayı sıfırdan farklı ise bir $N$ için $f \in V_N$ olur, dolayısıyla $f$, $N$ düzeyindeki aralıklarda sabittir ve $a$ bir $m / 2^N$ noktasıdır. $a = \frac13$ için $j$ düzeyinde yalnızca $\frac13$'ü içeren aralık sıfırdan farklı bir katsayı verir. $\frac13$'ün ikili basamakları $0.0101\ldots$'dir, dolayısıyla $\frac13$, $h = 2^{-j}$ olmak üzere bu aralığın bir ucundan $\frac{h}{3}$ uzaklıktadır. Katsayı her $j$ için $2^{j/2} \cdot \frac h3 = \frac{2^{-j/2}}{3}$'tür. Parseval özdeşliği bunu kontrol eder: $\frac19 + \sum_j \frac{2^{-j}}{9} = \frac13 = \lVert f \rVert^2$.
:::

::: solution exr:hilb-hilbert-forms
1. $j$ ve $n$ sabitleyin. $x = e_j$ alın ve $k \le n$ için $y_k = b_{jk}$, $k > n$ için $y_k = 0$ olsun. Varsayım $\sum_{k \le n} b_{jk}^2 \le M \big( \sum_{k \le n} b_{jk}^2 \big)^{1/2}$ verir, dolayısıyla her $n$ için $\big( \sum_{k \le n} b_{jk}^2 \big)^{1/2} \le M$ olur. Aynı akıl yürütme sütunlar için de geçerlidir.
2. $B_n(x, y) = \sum_{j, k \le n} b_{jk} x_j y_k$ olsun. Bu form çift doğrusaldır ve $|B_n(x, y)| \le M \lVert x \rVert \lVert y \rVert$ olur. $x$ ve $y$'nin yalnızca sonlu sayıda terimi sıfırdan farklı ise $B_n(x, y)$ büyük $n$ için sabittir. Genel durumda $\varepsilon > 0$ olsun ve $x$ ile $y$'yi keserek, $\lVert x - x' \rVert < \varepsilon$ ve $\lVert y - y' \rVert < \varepsilon$ olan $x'$ ve $y'$ sonlu dizilerini elde edin. O zaman her $n$ için şu olur:
$$ |B_n(x, y) - B_n(x', y')| \le |B_n(x - x', y)| + |B_n(x', y - y')| \le M \varepsilon (\lVert y \rVert + \lVert x \rVert) $$
Demek ki $(B_n(x, y))$ bir Cauchy dizisidir ve bir $B(x, y)$ limiti vardır. Limit çift doğrusaldır ve sınırı korur.
3. Sabit bir $x$ için $y \mapsto B(x, y)$ dönüşümü, normu en çok $M \lVert x \rVert$ olan sınırlı bir doğrusal fonksiyoneldir. @thm:hilb-riesz-frechet gereğince $B(x, y) = \langle A x, y \rangle$ olan tek bir $A x$ vektörü vardır ve $\lVert A x \rVert \le M \lVert x \rVert$ olur. Teklik gereğince $A$ doğrusaldır. O zaman $(A x)_k = \langle A x, e_k \rangle = B(x, e_k) = \lim_n \sum_{j \le n} b_{jk} x_j$ olur ve $k$-inci sütun $\ell^2$ içinde olduğundan bu seri yakınsar. Böyle iki dönüşüm her $y$ için aynı $\langle A x, y \rangle$ değerini verir, dolayısıyla eşittir. Hilbert'in kendi örneği $b_{jk} = 1/(j + k - 1)$'dir ve bunun için $M = \pi$ işe yarar. Bunu ispatlamak daha zordur.
:::

::: solution exr:hilb-gram-determinants
1. $p = \sum c_i u_i$, $x$'in germe üzerine izdüşümü ve $d = x - p$ olsun. $x$ yerine $d$ koymak, Gram matrisinin son sütunundan $i$ sütununun $c_i$ katlarının toplamını, son satırından da $i$ satırının $\overline{c_i}$ katlarının toplamını çıkarır. Bu, determinantı değiştirmez. $d \perp u_i$ olduğundan $u_1, \dots, u_n, d$ vektörlerinin Gram matrisi $\begin{pmatrix} G & 0 \\ 0 & \lVert d \rVert^2 \end{pmatrix}$ blok biçimindedir. Demek ki $\Gamma(u_1, \dots, u_n, x) = \Gamma(u_1, \dots, u_n) \lVert d \rVert^2$ olur.
2. $P$, $u_1, \dots, u_{n-1}$ vektörlerinin germesi üzerine izdüşüm olmak üzere $v_n = u_n - P u_n$'dir. Demek ki $\lVert v_n \rVert^2$, $x$ yerine $u_n$ konduğunda madde 1'deki uzaklığın karesidir.
3. $\Gamma(1) = 2$, $\Gamma(1, x) = \det \begin{pmatrix} 2 & 0 \\ 0 & 2/3 \end{pmatrix} = \frac43$ ve $\Gamma(1, x, x^2) = \frac23 \det \begin{pmatrix} 2 & 2/3 \\ 2/3 & 2/5 \end{pmatrix} = \frac23 \cdot \frac{16}{45} = \frac{32}{135}$. Demek ki $\lVert v_1 \rVert^2 = \frac{4/3}{2} = \frac23$ ve $\lVert v_2 \rVert^2 = \frac{32/135}{4/3} = \frac{8}{45}$ olur. Doğrudan hesap $\int_{-1}^1 (x^2 - \frac13)^2 = \frac25 - \frac49 + \frac29 = \frac{8}{45}$ verir.
4. $M_n = \operatorname{span}\{u_1, \dots, u_n\}$ ve $m > n$ olsun. O zaman $p_m - p_n \in M_m$ ve $x - p_m \perp M_m$ olur. Demek ki $x - p_n = (x - p_m) + (p_m - p_n)$ iki ortogonal vektörün toplamıdır ve $d_n^2 = d_m^2 + \lVert p_m - p_n \rVert^2$ olur. Demek ki $(d_n^2)$ azalandır. Alttan $0$ ile sınırlıdır, dolayısıyla yakınsar ve $(p_n)$ bir Cauchy dizisidir. Bunun $p$ limiti kapalı $M$ alt uzayındadır. Her $k$ ve $n \ge k$ için $\langle u_k, x - p_n \rangle = 0$, dolayısıyla süreklilik gereğince $\langle u_k, x - p \rangle = 0$ olur. Demek ki $x - p$, $u_k$'lerin germesine ve süreklilik gereğince $M$'ye ortogonaldir. @thm:hilb-decomposition teoremindeki teklik gereğince $p = P_M x$ olur. O zaman $d_n \to \lVert x - p \rVert = \operatorname{dist}(x, M)$ olur ve madde 1, $d_n^2$ için formülü verir.
:::

::: solution exr:hilb-legendre-errors
1. `examples/N7/hilbert` içindeki `GramSchmidt(10)` ve `Legendre(10)` bunu kesin kesirlerle yapar. Şunu verirler:
$$ P_{10}(x) = \frac{1}{256} \big( 46189 x^{10} - 109395 x^8 + 90090 x^6 - 30030 x^4 + 3465 x^2 - 63 \big) , $$
ve test, $\frac{46189}{256}$ baş katsayısını kontrol eder. Katsayıların toplamı $256$'dır, dolayısıyla $P_{10}(1) = 1$ olur. Çift $i$ için $\langle x^i, x^8 \rangle = \frac{2}{i + 9}$ ile $\frac{46189}{19} - \frac{109395}{17} + \frac{90090}{15} - \frac{30030}{13} + \frac{3465}{11} - \frac{63}{9}$ toplamı $0$'dır.
2. `Legendre(n)` ve `Inner` ile katsayı $a_n = \frac{2n + 1}{2} \langle P_n, |x| \rangle$'dir; burada $\langle x^i, |x| \rangle$, çift $i$ için $\frac{2}{i + 2}$'dir. Hata $\frac23 - \sum_{k \le n} a_k^2 \frac{2}{2k + 1}$'dir. Aynı hatalar `Best(MonomialGram(n), AbsMoments(n))` çağrısından $\frac23 - \sum_i b_i c_i$ olarak gelir. Sonuçlar şöyledir.

| $n$ | $a_n$ | $\lVert \lvert x \rvert - p_n \rVert^2$ | $\lVert \lvert x \rvert - p_n \rVert$ | hatanın $n^{3/2}$ katı |
|---|---|---|---|---|
| 0 | $1/2$ | $1/6$ | $0.4082$ | |
| 2 | $5/8$ | $1/96$ | $0.1021$ | $0.289$ |
| 4 | $-3/16$ | $1/384$ | $0.0510$ | $0.408$ |
| 6 | $13/128$ | $25/24576$ | $0.0319$ | $0.469$ |
| 8 | $-17/256$ | $49/98304$ | $0.0223$ | $0.505$ |
| 10 | $49/1024$ | $147/524288$ | $0.0167$ | $0.530$ |
| 12 | $-75/2048$ | $363/2097152$ | $0.0132$ | $0.547$ |
| 14 | $957/32768$ | $61347/536870912$ | $0.0107$ | $0.560$ |
| 16 | $-1573/65536$ | $511225/6442450944$ | $0.00891$ | $0.570$ |
| 18 | $5291/262144$ | $5909761/103079215104$ | $0.00757$ | $0.578$ |
| 20 | $-9061/524288$ | $17631601/412316860416$ | $0.00654$ | $0.585$ |

$n = 10$ için hata, testteki $\frac{147}{524288}$'dir. Son sütun giderek daha yavaş büyür, dolayısıyla hata yaklaşık $n^{-3/2}$ gibi azalır. Bu yavaştır: $|x|$'in $0$'daki köşesi, katsayıların yalnızca $n^{-3/2}$ gibi küçülmesine yol açar.
:::

::: solution exr:hilb-lean
Mathlib, gerçek bir iç çarpım uzayı için yasayı, `ℝ` cismini açık argüman olarak alan `parallelogram_law_with_norm` ile ifade eder.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] (x y : E) :
    ‖x + y‖ ^ 2 + ‖x - y‖ ^ 2 = 2 * (‖x‖ ^ 2 + ‖y‖ ^ 2) :=
  parallelogram_law_with_norm ℝ x y
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
