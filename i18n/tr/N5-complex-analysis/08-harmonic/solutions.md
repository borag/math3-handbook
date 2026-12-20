---
title: Çözümler
source: content/N5-complex-analysis/08-harmonic/solutions.md
source_hash: "00f1d608"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:harm-conjugates
1. $e^z = e^x \cos y + i e^x \sin y$ fonksiyonu tamdır, bu yüzden $v = e^x \sin y$ bir harmonik eşleniktir.
2. Hayır. $x^2 + y^2$ fonksiyonunun [[laplacian]] değeri $4$'tür, yani fonksiyon harmonik değildir. Holomorf bir fonksiyonun gerçek kısmı ise harmoniktir.
3. $w = (z - 1)/(z + 1)$ olsun. Gerçek bir $w = t \le 0$ değeri $z = (1 + t)/(1 - t) \in (-1, 1]$ verir ve $z = -1$ kümede değildir. Bu yüzden $\mathbb{C} \setminus [-1, 1]$ üzerinde $w$ değeri $(-\infty, 0]$ içinde değildir ve $\operatorname{Log} w$ orada holomorftur. Gerçek kısmı verilen fonksiyondur ve $\operatorname{Arg} w$ bir harmonik eşleniktir.
:::

::: answer chk:harm-mean-value
1. Çember üzerinde $u(re^{it}) = r^2 \cos 2t$ olur ve $\cos 2t$ fonksiyonunun ortalaması $0$'dır. Yani ortalama $0 = u(0)$'dır.
2. Ortalama değer özelliğine göre $u(0) = 3$'tür. $3$ sabiti ve $u$, $D(0, 1)$ üzerinde aynı Dirichlet problemini çözer. Bu yüzden @cor:harm-uniqueness ile $D(0, 1)$ üzerinde $u = 3$ olur.
3. Hayır. Böyle bir nokta $u$'nun yerel maksimumudur, bu yüzden @thm:harm-maximum teoreminin 1. maddesi $u$'yu sabit yapar.
:::

::: answer chk:harm-poisson
1. $r = 0.5$ için $1 - r^2 = 0.75$ olur. Yani $P_{0.5}(0) = 0.75/0.25 = 3$, $P_{0.5}(\pi/2) = 0.75/1.25 = 0.6$ ve $P_{0.5}(\pi) = 0.75/2.25 = \frac{1}{3}$.
2. $u = 1$ sabiti harmoniktir ve @eq:harm-poisson, $1 = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) \, dt$ verir. $2\pi$ periyodu ile bu 2. maddedir.
3. @thm:harm-maximum teoreminin 2. maddesi gereğince $u$'nun $\bar{\mathbb{D}}$ üzerindeki maksimumu ve minimumu çember üzerinde alınır, yani $[0, 1]$ içindedir. Poisson formülüne göre $u(z)$, $u(e^{it}) \in [0, 1]$ değerlerinin, ortalaması $1$ olan pozitif $P_r(\theta - t)$ ağırlığıyla alınmış bir ortalamasıdır. Yani $u(z) \in [0, 1]$.
:::

::: answer chk:harm-dirichlet
1. $\sin^2 \theta = \frac{1}{2} - \frac{1}{2} \cos 2\theta$ yazın. $\cos 2\theta$ terimi çember üzerinde $\operatorname{Re} z^2$'dir, bu yüzden $u = \frac{1}{2} - \frac{1}{2}(x^2 - y^2)$ olur.
2. Çember üzerinde $\cos 2\theta = \operatorname{Re} z^2$ ve $\sin \theta = \operatorname{Re}(-iz)$'dir. Yani $f(z) = z^2 - iz$.
3. $r = 0$ için arktanjant $0$'dır, bu yüzden $u(0) = \frac{1}{2}$ olur. $z = ir$ için $2r/(1 - r^2)$ oranı $+\infty$'a ıraksar, bu yüzden $u(ir) \to \frac{1}{2} + \frac{1}{2} = 1$ olur. Bu, $i$ noktasındaki sınır değeridir.
:::

::: answer chk:harm-harnack
1. Burada $a = 0$, $R = 1$ ve $r = \frac{1}{2}$ olduğundan $\frac{R - r}{R + r} = \frac{1}{3}$ olur. Sonra @eq:harm-harnack, $\frac{2}{3} \le u(1/2) \le 6$ verir.
2. $z \to 0$ iken $\log |z|$ değeri $-\infty$'a, $z \to \infty$ iken $+\infty$'a ıraksar. Sonuç, bütün $\mathbb{C}$ üzerinde harmonik bir fonksiyon ister ve $\log |z|$ fonksiyonu $0$'da tanımlı değildir.
3. Hayır. $u_1 - u_0 = x/2$ farkı $x < 0$ için negatiftir. Toplam, $\mathbb{D}$ üzerinde yerel düzgün biçimde $\operatorname{Re} \frac{1}{1 - z/2} = \operatorname{Re} \frac{2}{2 - z}$ fonksiyonuna yakınsar.
:::

::: answer chk:harm-reflection
1. $\operatorname{Im} z < 0$ için $V(z) = -v(\bar z) = -2x(-y) = 2xy$ olur. Yani $V$, bütün $\mathbb{C}$ üzerinde $2xy$ polinomudur.
2. @thm:harm-schwarz-reflection teoreminin 2. maddesi, $U = \mathbb{D}$ ile $f$'yi $\mathbb{D}$ üzerinde holomorf bir $F$'ye genişletir. $[-\frac{1}{2}, \frac{1}{2}]$ üzerindeki sıfırların $\mathbb{D}$ içinde bir yığılma noktası vardır, bu yüzden [[identity-theorem]] ile $F = 0$ olur. Yani $f = 0$.
3. Başta $V$'nin $I$ noktalarında türevleri olduğunu bilmeyiz. İki taraftaki değerler birleştirilmiştir ve yalnızca süreklilik açıktır. Bu yüzden ispat, yalnızca süreklilik ve ortalamalar isteyen @thm:harm-mean-value-converse teoremini kullanır.
:::

::: answer chk:harm-physics
1. $\Phi'(z) = 1 - 1/z^2$ türevi $z = \pm 1$ için $0$'dır, yani bunlar durgunluk noktalarıdır. $z = 2$ için hız $|\Phi'(2)| = \frac{3}{4}$'tür.
2. Burada $\psi = \operatorname{Im} z^2 = 2xy$ olduğundan akım çizgileri $xy = c$ hiperbolleridir. $\overline{2z} = 2x - 2iy$ hız vektörü $y$ ekseni yakınında aşağıyı, $x$ ekseni yakınında dışarıyı gösterir. Bu, $0$'da bir durgunluk noktası olan, köşeye doğru bir akıştır.
3. Formül $u = \frac{1}{\pi} \int_0^\infty \frac{y \, dt}{(x - t)^2 + y^2} = \frac{1}{\pi} \big( \frac{\pi}{2} + \arctan \frac{x}{y} \big)$ verir. Yani $\arg z \in (0, \pi)$ olmak üzere $u = \frac{1}{2} + \frac{1}{\pi} \arctan \frac{x}{y} = 1 - \frac{\arg z}{\pi}$.
:::

## Alıştırmalar

::: solution exr:harm-conjugates
1. $x^2 - y^2 = \operatorname{Re} z^2$ ve $2xy = \operatorname{Im} z^2 = \operatorname{Re}(-iz^2)$ olduğundan $f = (1 - \frac{3i}{2}) z^2$ alın. Bu durumda $v = \operatorname{Im} f = 2xy - \frac{3}{2}(x^2 - y^2)$ olur.
2. $e^{iz} = e^{-y}(\cos x + i \sin x)$ fonksiyonunun sanal kısmı $u$'dur. Yani $u = \operatorname{Re}(-ie^{iz})$, $f = -ie^{iz}$ ve $v = -e^{-y} \cos x$.
3. $\frac{i}{z} = \frac{i(x - iy)}{x^2 + y^2} = \frac{y + ix}{x^2 + y^2}$ olduğundan $\mathbb{C} \setminus \{0\}$ üzerinde $f = i/z$ alın. Bu durumda $v = \frac{x}{x^2 + y^2}$ olur.
:::

::: solution exr:harm-poisson-trig
$\cos^3 t = \frac{3}{4} \cos t + \frac{1}{4} \cos 3t$ özdeşliği ve @eq:harm-poisson-series, $\cos 3t$ terimi $\operatorname{Re} z^3$'e dönüştüğü için $P[g] = \frac{3}{4} x + \frac{1}{4}(x^3 - 3xy^2)$ verir. $x^3 - 3xy^2$ fonksiyonunun [[laplacian]] değeri $6x - 6x = 0$'dır. $\sin t \cos t = \frac{1}{2} \sin 2t$ özdeşliği $P[g] = \frac{1}{2} \operatorname{Im} z^2 = xy$ verir ve $xy$ harmoniktir.
:::

::: solution exr:harm-mean-x2y2
Çember üzerinde $x = \alpha + r \cos t$ ve $y = \beta + r \sin t$ olur. Yani
$$ x^2 - y^2 = \alpha^2 - \beta^2 + 2r(\alpha \cos t - \beta \sin t) + r^2 \cos 2t . $$
$\cos t$, $\sin t$ ve $\cos 2t$ fonksiyonlarının $[0, 2\pi]$ üzerindeki ortalaması $0$'dır. Yani her $r > 0$ için ortalama $\alpha^2 - \beta^2 = u(a)$ olur.
:::

::: solution exr:harm-abs-cos
@eq:harm-poisson-series ile her $\cos 2kt$ terimi $r^{2k} \cos 2k\theta$ olur, bu yüzden
$$ u(re^{i\theta}) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k + 1}}{4k^2 - 1} r^{2k} \cos 2k\theta . $$
$0$ noktasında $u(0) = 2/\pi \approx 0.637$ buluruz, bu $g$'nin ortalamasıdır. $z = 1/2$ için toplam $\frac{1}{12} - \frac{1}{240} + \frac{1}{2240} - \frac{1}{16128} + \cdots \approx 0.07956$'dır. Yani $u(1/2) \approx 0.6366 + 1.2732 \cdot 0.07956 \approx 0.738$.
:::

::: solution exr:harm-unbounded
1. $\operatorname{Im} z = y$ fonksiyonu harmoniktir ve $\mathbb{R}$ üzerinde $0$'dır. Ayrıca $-1/z = -\bar z/|z|^2$ olduğundan $\operatorname{Im}(-1/z) = y/(x^2 + y^2)$ olur. Bu, $\mathbb{H}$ üzerinde holomorf bir fonksiyonun sanal kısmıdır, $\bar{\mathbb{H}} \setminus \{0\}$ üzerinde süreklidir ve $\mathbb{R} \setminus \{0\}$ üzerinde $0$'dır. $u = 0$ ile birlikte bunlar, $0$ sınır değerleri için üç çözümdür.
2. $U = \mathbb{C}$ alın, yani $U^+ = \mathbb{H}$ ve $I = \mathbb{R}$. @thm:harm-schwarz-reflection teoreminin 1. maddesi, eksenin altında $V(z) = -u(\bar z)$ olan, $\mathbb{C}$ üzerinde harmonik bir $V$ verir. $V$ sınırlıdır, bu yüzden @cor:harm-liouville onu sabit yapar. $\mathbb{R}$ üzerinde $0$ olduğundan $u = 0$ olur.
:::

::: solution exr:harm-half-plane
$z \in \mathbb{H}$ için $|z + i| \ge 1$ olduğundan $f = \frac{i}{z + i}$ fonksiyonu $\bar{\mathbb{H}}$'nin bir komşuluğunda holomorftur ve $|f| \le 1$ olur. $z = x + iy$ ile
$$ \operatorname{Re} \frac{i}{z + i} = \frac{y + 1}{x^2 + (y + 1)^2} , $$
ve $y = 0$ için bu $g(x)$'tir. @prop:harm-half-plane önermesindeki fonksiyon ile $\operatorname{Re} f$ ikisi de sınırlıdır, $\mathbb{H}$ üzerinde harmoniktir ve $\mathbb{R}$'ye kadar sürekli olup $g$ değerlerini alır. @exr:harm-unbounded alıştırmasının 2. maddesi farklarını $0$ yapar. Yani $u = \frac{y + 1}{x^2 + (y + 1)^2}$.
:::

::: solution exr:harm-source-vortex
1. Burada $\Phi'(z) = 1/z$ olduğundan $v = \overline{1/z} = 1/\bar z = z/|z|^2$ olur ve bu formül $\mathbb{C} \setminus \{0\}$ üzerinde geçerlidir. $\psi = \operatorname{Arg} z$ akım fonksiyonu $0$'dan çıkan ışınlar üzerinde sabittir, bu yüzden akım çizgileri ışınlardır. $|z| = r$ üzerinde birim normal $z/r$'dir ve $v \cdot (z/r) = |z|^2/(r^2 \cdot r) = 1/r$ olur. Akı $2\pi r \cdot \frac{1}{r} = 2\pi$'dir.
2. Burada $\Phi'(z) = -i/z$ olduğundan $v = \overline{-i/z} = i/\bar z = iz/|z|^2$ olur. $\psi = -\log |z|$ akım fonksiyonu $|z| = r$ çemberleri üzerinde sabittir. Çemberin pozitif yöndeki birim teğeti $T = iz/r$'dir ve $v \cdot T = 1/r$ olur. Dolaşım $2\pi r \cdot \frac{1}{r} = 2\pi$'dir.
:::

::: solution exr:harm-step
@eq:harm-poisson-series içinde her $\sin kt$ terimi $r^k \sin k\theta = \operatorname{Im} z^k$ olur. Yani
$$ P[g](z) = \frac{1}{2} + \frac{2}{\pi} \operatorname{Im} \sum_{k \text{ tek}} \frac{z^k}{k} = \frac{1}{2} + \frac{1}{\pi} \operatorname{Im} \operatorname{Log} \frac{1 + z}{1 - z} . $$
Logaritma serisi, $\operatorname{Log}(1 + z) = \sum_k (-1)^{k + 1} z^k/k$ ile $\operatorname{Log}(1 - z) = -\sum_k z^k/k$ fonksiyonlarının farkıdır. Oran şöyle yazılır:
$$ \frac{1 + z}{1 - z} = \frac{(1 + z)(1 - \bar z)}{|1 - z|^2} = \frac{1 - r^2 + 2ir \sin\theta}{|1 - z|^2} . $$
Gerçek kısmı pozitiftir, bu yüzden argümanı $\arctan \frac{2r \sin\theta}{1 - r^2}$'dir. Bu, @eq:harm-step eşitliğini verir.
:::

::: solution exr:harm-schwarz-example
@eq:harm-kernel ile $P_{1/2}(t) = \frac{3/4}{5/4 - \cos t} = \frac{3}{5 - 4\cos t}$ olur, yani $g = \frac{1}{3} P_{1/2}$. Fourier serisi $g(t) = \frac{1}{3} \sum_n 2^{-|n|} e^{int}$'dir. $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ ile @prop:harm-schwarz-formula önermesindeki integral şudur:
$$ f(z) = \frac{1}{3} \Big( 1 + 2 \sum_{n \ge 1} \frac{z^n}{2^n} \Big) = \frac{1}{3} \Big( 1 + \frac{2z}{2 - z} \Big) = \frac{2 + z}{3(2 - z)} . $$
İkinci yol için, @eq:harm-kernel-complex arkasındaki hesap $\operatorname{Re} \frac{A + B}{A - B} = \frac{|A|^2 - |B|^2}{|A - B|^2}$ verir. $A = 2$ ve $B = e^{it}$ ile bu $\frac{3}{5 - 4\cos t}$ olur. Yani çember üzerinde $\operatorname{Re} \frac{2 + z}{2 - z} = 3g$ olur ve aynı $f$'yi buluruz. $f$, $D(0, 2)$ üzerinde holomorftur ve $f(0) = \frac{1}{3}$ gerçektir.
:::

::: solution exr:harm-poisson-proof
1. Burada $|z^*| = 1/|z| > 1$ olur. $\zeta \mapsto f(\zeta)/(\zeta - z^*)$ fonksiyonu, kapalı birim diski içeren $D(0, \min(R, |z^*|))$ diski üzerinde holomorftur. Bu yüzden integral @thm:cint-cauchy-disc ile $0$'dır.
2. $z - z^* = (|z|^2 - 1)/\bar z$ ve $\zeta - z^* = (\zeta \bar z - 1)/\bar z$ olur. Yani fark şudur:
$$ \frac{z - z^*}{(\zeta - z)(\zeta - z^*)} = \frac{1 - |z|^2}{(\zeta - z)(1 - \zeta \bar z)} . $$
$|\zeta| = 1$ için $1 - \zeta \bar z = \zeta (\bar\zeta - \bar z)$ olduğundan payda $\zeta |\zeta - z|^2$'dir.
3. [[cauchy-integral-formula]] ve 1. maddeye göre $f(z) = \frac{1}{2\pi i} \oint f(\zeta) \big( \frac{1}{\zeta - z} - \frac{1}{\zeta - z^*} \big) d\zeta$ olur. $\zeta = e^{it}$ koyun, yani $d\zeta = i\zeta \, dt$, ve 2. maddeyi kullanın. Bu, $f$ için formülü verir; $z = 0$ için ortalama değer özelliğidir. Çekirdek gerçektir, bu yüzden gerçek kısımlar $u = \operatorname{Re} f$ için @eq:harm-poisson eşitliğini verir. $\bar{\mathbb{D}}$'nin bir komşuluğunda harmonik olan $u$, @thm:harm-conjugate-exists ile bir $D(0, R)$ diski üzerinde $\operatorname{Re} f$'dir.
:::

::: solution exr:harm-dirichlet-proof
1. $|g| \le M$ olsun ve $c_n$, $g$'nin Fourier katsayıları olsun, yani $|c_n| \le M$. $|z| \le \rho < 1$ için $\frac{e^{it} + z}{e^{it} - z} = 1 + 2 \sum_{n \ge 1} z^n e^{-int}$ serisi $t$'ye göre düzgün yakınsar. Terim terim integral alırız ve $H[g](z) = c_0 + 2 \sum_{n \ge 1} c_n z^n$ buluruz. Bu kuvvet serisi $\mathbb{D}$ üzerinde yakınsar, bu yüzden $H[g]$ holomorftur ve $P[g] = \operatorname{Re} H[g]$ harmoniktir.
2. @thm:harm-dirichlet-disc ispatı, $g$'nin sürekliliğini yalnızca $\theta_0$ yakınında, sınırlılığını ise başka yerlerde kullanır. $P[g](z) - g(\theta_0) = \frac{1}{2\pi} \int P_r(\theta - t)(g(t) - g(\theta_0)) \, dt$ yazın. $|t - \theta_0| < \delta$ için $|g(t) - g(\theta_0)| < \varepsilon$ olacak biçimde $\delta$ seçin. İntegralin bu kısmı $\varepsilon$'dan küçüktür. $|\theta - \theta_0| < \delta/2$ için geri kalan en fazla $2M \max_{\delta/2 \le |s| \le \pi} P_r(s)$'dir ve bu, @prop:harm-kernel-properties gereğince $0$'a yakınsar.
3. Diski $\theta_0 = 0$ olacak biçimde döndürün. $s$, @eq:harm-step içindeki basamak fonksiyonu olsun; $(-\pi, 0)$ üzerinde $s = 0$ ve $(0, \pi)$ üzerinde $s = 1$ olur. $d = g(0^+) - g(0^-)$ ve $h = g - ds$ koyun. $h$'nin $0$'daki iki tek yönlü limiti de $g(0^-)$'dir, bu yüzden bir değeri değiştirirsek $h$, $0$'da sürekli olur. 2. maddeyle $P[h](r) \to g(0^-)$. @eq:harm-step ile her $r$ için $P[s](r) = \frac{1}{2}$ olur. Yani $P[g](r) = P[h](r) + \frac{d}{2} \to \frac{1}{2}(g(0^-) + g(0^+))$.
:::

::: solution exr:harm-harnack-proof
1. @eq:harm-harnack ve $r = h$ ile
$$ -\frac{2h}{R + h} u(a) \le u(a + he) - u(a) \le \frac{2h}{R - h} u(a) . $$
$h$'ye bölün ve $h \to 0$ için limite geçin. O zaman $|\nabla u(a) \cdot e| \le \frac{2}{R} u(a)$ olur. $e$'yi $\nabla u(a)$ doğrultusunda alın.
2. $u = \operatorname{Re} \frac{1 + z}{1 - z} = \frac{1 - |z|^2}{|1 - z|^2}$ fonksiyonu $\mathbb{D}$ üzerinde pozitiftir ve $u(0) = 1$'dir. $\frac{1 + z}{1 - z} = 1 + 2z + 2z^2 + \cdots$ olduğundan $u = 1 + 2x + \cdots$ olur, yani $R = 1$ ile $|\nabla u(0)| = 2 = \frac{2}{R} u(0)$.
3. $\mathbb{C}$ üzerinde pozitif harmonik bir $u$ için 1. madde her $D(a, R)$ diskinde geçerlidir. Yani her $R > 0$ için $|\nabla u(a)| \le 2u(a)/R$ olur ve $\nabla u(a) = 0$ çıkar. $\mathbb{C}$ üzerinde gradyanı $0$ olan bir fonksiyon sabittir.
:::

::: solution exr:harm-reflection-proof
1. $g(z) = \overline{f(\bar z)}$ koyun. $W^*$ içindeki $z$ ve $z + h$ için, $h \to 0$ iken şu yakınsama geçerlidir:
$$ \frac{g(z + h) - g(z)}{h} = \overline{\Big( \frac{f(\bar z + \bar h) - f(\bar z)}{\bar h} \Big)} \to \overline{f'(\bar z)} $$
Yani $g$, $W^*$ üzerinde holomorftur ve $g'(z) = \overline{f'(\bar z)}$.
2. Birinci madde gereğince $F$, $U^+$ ve $U^-$ üzerinde holomorftur. $f$ fonksiyonu $I$ üzerinde gerçek olduğundan orada $\overline{f(x)} = f(x)$ olur, bu yüzden $F$, $U$ üzerinde süreklidir. $I$'nın bir noktası çevresinde bir $D \subseteq U$ diski alın. [[morera-theorem]] ile her $T \subseteq D$ üçgeni için $\oint_{\partial T} F \, dz = 0$ olduğunu göstermek yeter. $T$'yi gerçek eksenle, tek bir tarafta kalan ve bir kenarı ya da köşesi $I$ üzerinde olan üçgenlere kesin. $T$ eksenin üstünde böyle bir üçgen olsun ve $T_\varepsilon$, onun $\operatorname{Im} z \ge \varepsilon$ olan kısmı olsun. O zaman dışbükey $D \cap \mathbb{H}$ kümesinde @thm:cint-cauchy-disc gereğince $\oint_{\partial T_\varepsilon} F \, dz = 0$ olur. $\varepsilon \to 0$ iken $\partial T_\varepsilon$ yolları $\partial T$'ye yakınsar. $F$, $T$ üzerinde düzgün süreklidir, bu yüzden integraller $\oint_{\partial T} F \, dz$ değerine yakınsar ve bu değer $0$'dır.
:::

::: solution exr:harm-perron
İspatın adımlarını veririz. Her adım yalnızca bu bölümün araçlarını kullanır.

1. $v$'nin $U$ üzerindeki maksimumu $M$ olsun ve bir noktada alınsın. $\{v = M\}$ kümesi $U$ içinde kapalıdır. Bu kümenin bir $b$ noktasında $v$'nin küçük çemberler üzerindeki ortalaması en az $M$'dir ve $v \le M$ olduğundan bu çemberler üzerinde $v = M$ olur. Yani küme aynı zamanda açıktır ve $U$'dur. Aynı biçimde, her sınır noktasında $\limsup v \le 0$ olan alt harmonik bir $v$ için $U$ üzerinde $v \le 0$ olur. $w(a) = v_1(a)$ olan $w = \max(v_1, v_2)$ için $v_1$'in ortalaması en az $v_1(a)$'dır ve $w$'nin ortalaması $v_1$'in ortalamasından küçük değildir.
2. Yeni fonksiyona $V$ deyin. $V$, @thm:harm-dirichlet-disc ile süreklidir. $D(a, r)$ üzerinde $v - V$ alt harmoniktir ve sınır değerleri $0$'dır, bu yüzden 1. maddeyle $v \le V$ olur. $D(a, r)$ noktalarında $V$'nin ortalama değer özelliği eşitlikle geçerlidir. $\bar D(a, r)$ dışındaki noktalar yakınında $V = v$ olur. Çemberin bir $b$ noktasında $V(b) = v(b)$ değeri, $v$'nin ortalamasından büyük değildir ve bu da $V$'nin ortalamasından büyük değildir.
3. $\min g$ sabiti $\mathcal{P}$ içindedir ve 1. madde her $v \in \mathcal{P}$ için $v \le \max g$ verir. Yani $u$ sonludur. $\bar D(a, r) \subseteq U$ ve $b \in D(a, r)$ sabitleyin. $v_n(b) \to u(b)$ olan $v_n \in \mathcal{P}$ alın. $v_n$ yerine $\max(v_1, \dots, v_n)$ ve sonra 2. maddedeki fonksiyonu koyun. Bu, $\mathcal{P}$ içinde, $D(a, r)$ üzerinde harmonik ve üstten sınırlı fonksiyonlardan oluşan artan bir dizi verir. @thm:harm-harnack-principle, $D(a, r)$ üzerinde $W \le u$ ve $W(b) = u(b)$ olan harmonik bir limit verir. İkinci bir $c$ noktası için aynısını, $w_n(c) \to u(c)$ olan $w_n$ ile $\max(v_n, w_n)$ değerlerini de alan bir dizi ile yapın. Yeni $W'$ limiti $W \le W' \le u$ ve $W'(b) = W(b)$ sağlar. Yani $W' - W \le 0$ fonksiyonunun maksimumu $b$'de $0$'dır ve @thm:harm-maximum teoreminin 1. maddesi $W' = W$ verir. Yani $u(c) = W(c)$ olur ve $u = W$, $D(a, r)$ üzerinde harmoniktir.
4. $v \in \mathcal{P}$ ve $\varepsilon > 0$ olsun. $v + \varepsilon \log |z|$ fonksiyonu $D'(0, 1)$ üzerinde alt harmoniktir. Üst limiti çemberde en fazla $0$'dır ve $0$'da $-\infty$'dur, çünkü $v$, $0$ yakınında üstten sınırlıdır. 1. maddeyle bu en fazla $0$'dır, yani $v \le -\varepsilon \log |z|$. $\varepsilon \to 0$ alın. O zaman $v \le 0$ olur ve $0 \in \mathcal{P}$ olduğundan $u = 0$ buluruz. Dirichlet probleminin bir çözümü $\mathcal{P}$ içinde olurdu, yani en fazla $0$ olurdu ve $0$'da $1$'e yakınsayamazdı.
:::

::: solution exr:harm-harnack-removable
1. $|u| \le M$ olsun. O zaman @thm:harm-maximum ile $|w| \le M$ olur, yani $|h| \le 2M$ ve $|z| = \frac{1}{2}$ üzerinde $h = 0$'dır. $\phi = h + \varepsilon \log(2|z|)$ fonksiyonu $\delta < |z| < \frac{1}{2}$ üzerinde harmoniktir. Dış çember üzerinde $0$'dır. İç çember üzerinde en fazla $2M + \varepsilon \log(2\delta)$'dır ve bu küçük $\delta$ için negatiftir. @thm:harm-maximum ile halka üzerinde $\phi \le 0$ olur. $0 < |z| < \frac{1}{2}$ olan her $z$ böyle bir halkada yer alır.
2. $\varepsilon \to 0$ iken $h \le 0$ buluruz. $-h$ için aynı argüman $h \ge 0$ verir. Yani $0 < |z| < \frac{1}{2}$ üzerinde $u = w$ olur. $u(0) = w(0)$ koyun. O zaman $u$, $0$ yakınında ve dolayısıyla $D(0, 1)$ üzerinde harmoniktir.
3. Harmonik bir genişleme $0$'da sürekli, yani $0$ yakınında sınırlı olurdu. Ama $z \to 0$ iken $\log |z| \to -\infty$. Sağlanmayan varsayım sınırlılıktır.
:::

::: solution exr:harm-compute
1. Tam değer $0.7379180882$'dir. Program $N = 16$ ile $0.7330827781$, $N = 64$ ile $0.7376114319$ ve $N = 256$ ile $0.7378989140$ verir. Hatalar $4.8 \cdot 10^{-3}$, $3.1 \cdot 10^{-4}$ ve $1.9 \cdot 10^{-5}$'tir. Her adım $N$'yi $4$ ile çarpar ve hatayı $16$'ya böler, yani hata $N^{-2}$ gibi azalır. $N$ noktalı yamuk kuralı, integrandın $N$'nin katlarındaki Fourier katsayılarını ortalamasına ekler. $|\cos t|$ için bu katsayılar $1/N^2$ büyüklüğündedir. $d$ dereceli bir trigonometrik polinom için $r^{N - d}$ büyüklüğündedir, bu yüzden hata geometrik olarak azalır.
2. $(0.5, 0)$ düğümündeki değer $m = 20$ ile $0.731818$ (1377 tarama), $m = 40$ ile $0.734475$ (4971 tarama) ve $m = 80$ ile $0.736057$ (18062 tarama) olur. Hatalar $6.1 \cdot 10^{-3}$, $3.4 \cdot 10^{-3}$ ve $1.9 \cdot 10^{-3}$'tür, yani $h$ gibi azalırlar. Sınır değerleri çemberin üzerinde değil, yakınındaki ızgara düğümlerinde durur ve bu, $h$ büyüklüğünde bir hataya mal olur. $N = 256$ ile Poisson integrali en ince ızgaradan daha doğrudur ve milyonlarca güncelleme yerine $256$ terime mal olur.
:::

::: solution exr:harm-lean
İki varsayım, `HarmonicOnNhd.sub` ile harmonik bir fark verir. Bunun için ortalama değer özelliği ortalamayı $(u - w)(c)$ yapar ve bu, tanım gereğince $u(c) - w(c)$'dir.

```lean
import Mathlib

open InnerProductSpace Metric

/-- The mean value property for one harmonic function. -/
example (u : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|)) :
    Real.circleAverage u c R = u c :=
  hu.circleAverage_eq

/-- The mean of a difference of two harmonic functions. -/
example (u w : ℂ → ℝ) (c : ℂ) (R : ℝ) (hu : HarmonicOnNhd u (closedBall c |R|))
    (hw : HarmonicOnNhd w (closedBall c |R|)) :
    Real.circleAverage (u - w) c R = u c - w c := by
  rw [(hu.sub hw).circleAverage_eq]
  rfl
```
:::
