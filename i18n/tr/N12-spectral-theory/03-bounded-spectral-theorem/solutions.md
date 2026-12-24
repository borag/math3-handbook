---
title: "Çözümler"
source: content/N12-spectral-theory/03-bounded-spectral-theorem/solutions.md
source_hash: "923a1a3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spbd-opening
1. $A \delta_0 = 2 \delta_0 - \delta_1 - \delta_{-1}$'dir, dolayısıyla $\langle \delta_0, A^2 \delta_0 \rangle = \lVert A \delta_0 \rVert^2 = 4 + 1 + 1 = 6$ olur. $\cos \theta$'nın ortalaması $0$, $\cos^2 \theta$'nınki $\frac12$ olduğundan integral $\int (2 - 2 \cos \theta)^2 \frac{d\theta}{2\pi} = 4 + 4 \cdot \frac12 = 6$'dır.
2. $U \delta_1 = e^{i\theta}$'dır. $|e^{i\theta}|^2 = 1$ olduğundan $\langle \delta_1, p(A) \delta_1 \rangle = \int p(2 - 2\cos\theta) \frac{d\theta}{2\pi}$ olur, dolayısıyla ölçü aynıdır.
:::

::: answer chk:spbd-borel
1. Her polinom için $\langle x, p(A) x \rangle = p(3) \lVert x \rVert^2 = 4 p(3)$'tür, dolayısıyla $\mu_x = 4 \delta_3$ olur. Aynı biçimde her $y$ için $\mu_{y, x} = \langle y, x \rangle \delta_3$'tür, dolayısıyla $\langle y, f(A) x \rangle = f(3) \langle y, x \rangle$ ve $f(A) x = f(3) x$ olur.
2. @thm:spbd-borel-calculus teoreminin 2. maddesi gereğince her $x$ için $\lVert (f - g)(A) x \rVert^2 = \int_N |f - g|^2 \, d\mu_x = 0$ olur.
:::

::: answer chk:spbd-pvm
1. $\mathbb{R}$, $\Omega$ ile $\mathbb{R} \setminus \Omega$'nın ayrık birleşimidir, dolayısıyla $I = E(\Omega) + E(\mathbb{R} \setminus \Omega)$ olur. $\Omega \subseteq \Omega'$ ise $E(\Omega') = E(\Omega) + E(\Omega' \setminus \Omega)$ ve $\langle x, E(\Omega' \setminus \Omega) x \rangle = \lVert E(\Omega' \setminus \Omega) x \rVert^2 \ge 0$ olur.
2. $E((-\infty, \lambda])$, $\lambda < 0$ için $0$, $0 \le \lambda < 1$ için $\mathbb{C} e_1$ üzerine izdüşüm, $\lambda \ge 1$ için $I$'dır. Demek ki değer bu üç aralıkta sırasıyla $0$, $1$ ve $3$'tür.
:::

::: answer chk:spbd-theorem
1. $n = 1, 2$ için $\frac1n \in (\frac13, 1]$'dir, dolayısıyla $E((\frac13, 1]) = P_1 + P_2$ olur. $n \ge 11$ için $\frac1n < \frac1{10}$'dur ve $0$ bir şey eklemez, dolayısıyla $E([0, \frac1{10}))$, $n \ge 11$ olan $e_n$'lerin kapalı gereni üzerine izdüşümdür.
2. $\mathbb{Q}$'nun Lebesgue ölçüsü $0$ olduğundan $E(\mathbb{Q}) = M_{\chi_{\mathbb{Q}}} = 0$ olur.
:::

::: answer chk:spbd-multiplication
1. $p(A) x = (p(1), p(2), p(3))$'tür ve derecesi $2$ olan polinomlarla interpolasyon gereğince (Vandermonde matrisi tersinirdir) $\mathbb{C}^3$'ün her vektörü bu biçimdedir. $\mu_x = \delta_1 + \delta_2 + \delta_3$ olur.
2. $A x = \lambda x$ ise $p(A) x = p(\lambda) x$'tir, dolayısıyla devirli alt uzay $\mathbb{C} x$'tir. $e_1 + e_2$ vektörü $1$ özdeğerinin bir özvektörüdür, dolayısıyla devirli alt uzayı $\mathbb{C} (e_1 + e_2)$'dir.
:::

::: answer chk:spbd-types
1. $A x = \lambda x$ ise @chk:spbd-borel içindeki gibi $\mu_x = \lVert x \rVert^2 \delta_\lambda$'dır ve bu ölçü saf noktadır.
2. $(v, u)$ için spektral ölçü $|v_1|^2 \delta_1 + |v_2|^2 \delta_2 + |u(t)|^2 \, dt$'dir. Demek ki $\mathcal{H}_{pp} = \mathbb{C}^2 \oplus 0$, $\mathcal{H}_{ac} = 0 \oplus L^2[0, 1]$ ve $\mathcal{H}_{sc} = 0$ olur.
:::

::: answer chk:spbd-normal
1. $E(\{i\})$, $e_2$ ve $e_3$'ün gereni üzerine izdüşümdür ve $(1, 1, 1)$'in spektral ölçüsü $\delta_1 + 2 \delta_i$'dir.
2. $\mathcal{F}^m e_1 = (-i)^m e_1$'dir, dolayısıyla $P_1 e_1 = \frac14 \sum_m i^m (-i)^m e_1 = e_1$ olur. $\mathcal{F}^m e_2 = (-1)^m e_2$'dir, dolayısıyla $P_1 e_2 = \frac14 \sum_m (-i)^m e_2 = 0$ olur.
:::

::: answer chk:spbd-computing
1. $\alpha_1 = \langle x, A x \rangle = \frac13 (1 + 2 + 3) = 2$'dir. O zaman $A x - 2 x = \frac{1}{\sqrt 3} (-1, 0, 1)$ olur, dolayısıyla $\beta_1 = \sqrt{2/3}$'tür.
2. $(1, 1, 1)$'in devirli alt uzayını $(1, 1, 0)$ ve $(0, 0, 1)$ gerer ve boyutu $2$'dir. Demek ki $q_1$ ve $q_2$ vardır ve $\beta_2 = 0$'dır: süreç $2$ numaralı adımda çöker.
:::

::: solution exr:spbd-diagonal-matrix
$p(D) x$'in elemanları $p(d_j) x_j$'dir, dolayısıyla $\langle x, p(D) x \rangle = \sum_j |x_j|^2 p(d_j)$ ve @sec:spbd-borel kısmındaki teklik ilkesi gereğince $\mu_x = \sum_j |x_j|^2 \delta_{d_j}$ olur. $D = \operatorname{diag}(0, 1, 1, 3)$ için bu, $|x_1|^2 \delta_0 + (|x_2|^2 + |x_3|^2) \delta_1 + |x_4|^2 \delta_3$'tür. Demek ki, ancak ve ancak $x_1 = 0$, $|x_2|^2 + |x_3|^2 = \frac12$ ve $|x_4|^2 = \frac12$ ise $\mu_x = \frac12 (\delta_1 + \delta_3)$ olur. O zaman $E([1, 2]) = \chi_{[1, 2]}(D) = \operatorname{diag}(0, 1, 1, 0)$ ve $E([1, 2]) x = (0, x_2, x_3, 0)$ olur.
:::

::: solution exr:spbd-reflection
$\lambda \ne \pm 1$ için $(R - \lambda)(R + \lambda) = (1 - \lambda^2) I$'dır, dolayısıyla $R - \lambda$ tersinirdir. $1 \notin \sigma(R)$ ise $R - I$ tersinirdir ve $(R - I)(R + I) = 0$, $R = -I$ verir. Demek ki $1 \in \sigma(R)$ ve aynı biçimde $-1 \in \sigma(R)$ olur. $\{-1, 1\}$ üzerinde $\{1\}$'in gösterge fonksiyonu $\frac12 (1 + t)$'ye eşittir, dolayısıyla $E(\{1\}) = \frac12 (I + R)$ ve $E(\{-1\}) = \frac12 (I - R)$ olur. $u = \chi_{[0, 1]}$ için $E(\{1\}) u = \frac12 \chi_{[-1, 1]}$ ve $E(\{-1\}) u = \frac12 (\chi_{[0, 1]} - \chi_{[-1, 0]})$'dır; ikisinin de normunun karesi $\frac12$'dir. Demek ki $\mu_u = \frac12 (\delta_1 + \delta_{-1})$ olur.
:::

::: solution exr:spbd-square-root
$\lambda < 0$ için $\lVert (A - \lambda) x \rVert \lVert x \rVert \ge \langle x, (A - \lambda) x \rangle \ge |\lambda| \lVert x \rVert^2$'dir, dolayısıyla $A - \lambda$ alttan sınırlıdır. Görüntüsü kapalıdır ve bunun ortogonal tümleyeni $\ker (A - \lambda) = 0$'dır. Demek ki $\sigma(A) \subseteq [0, \infty)$'dur ve $f(t) = \sqrt t$ orada gerçek, sınırlı bir Borel fonksiyonudur. @thm:spbd-borel-calculus teoreminin 1. maddesi gereğince $f(A)^* = \overline{f}(A) = f(A)$ ve $f(A)^2 = (f^2)(A) = A$ olur; ayrıca $\langle x, f(A) x \rangle = \int \sqrt t \, d\mu_x \ge 0$'dır. $f$ sürekli olduğundan $f(A)$, @thm:gelf-functional-calculus teoremindeki operatördür, yani @prop:gelf-square-root önermesindeki kareköktür.

Bir $p$ polinomu için 1. madde gereğince $p(\sqrt A) = (p \circ f)(A)$'dır, dolayısıyla $x$'in $\sqrt A$ için $\nu_x$ spektral ölçüsü $\int p \, d\nu_x = \int p(\sqrt t) \, d\mu_x(t)$ eşitliğini sağlar. Buradan $\nu_x(\Omega) = \mu_x(\{ t : \sqrt t \in \Omega \})$ olur; bu, $\mu_x$'in $t \mapsto \sqrt t$ altındaki görüntüsüdür.
:::

::: solution exr:spbd-multiplication-measure
$\langle u, p(M_g) u \rangle = \int_0^1 p(t^2) |u(t)|^2 \, dt$'dir. $\lambda = t^2$, $dt = d\lambda / (2 \sqrt \lambda)$ koyun. $u = 1$ için spektral ölçünün $(0, 1]$ üzerindeki yoğunluğu $\frac{1}{2 \sqrt \lambda}$, $u(t) = t$ için ise $\lambda \cdot \frac{1}{2 \sqrt \lambda} = \frac{\sqrt \lambda}{2}$'dir. $\Omega \mapsto M_{\chi_\Omega \circ g}$ dönüşümü, $\int \lambda \, dE = M_g$ olan izdüşüm değerli bir ölçüdür, dolayısıyla @thm:spbd-spectral teoremindeki teklik gereğince $M_g$'nin ölçüsüdür. Demek ki $E([0, \frac14]) = M_{\chi_{[0, 1/4]} \circ g} = M_{\chi_{[0, 1/2]}}$ olur.
:::

::: solution exr:spbd-pvm-integral
Karmaşık bir ölçü olarak $\mu^E_{x, y}(\Omega) = \langle x, E(\Omega) y \rangle$ yazalım. Basit bir $s$ fonksiyonunun iki gösteriminin ortak bir inceltmesi, yani her birinin üzerinde $s$'nin sabit olduğu $\Omega_i$ Borel kümelerine sonlu bir bölüntü vardır. $E$'nin sonlu toplamsallığı gereğince iki toplam da $\sum_i s(\Omega_i) E(\Omega_i)$'ye eşittir, dolayısıyla $\int s \, dE$ iyi tanımlıdır ve doğrusaldır. Ortak bir bölüntüyle $s = \sum a_i \chi_{\Omega_i}$ ve $r = \sum b_i \chi_{\Omega_i}$ olur ve $E(\Omega_i) E(\Omega_k) = E(\Omega_i \cap \Omega_k)$, $i \ne k$ için $0$'dır. Demek ki $(\int s \, dE)(\int r \, dE) = \sum a_i b_i E(\Omega_i) = \int s r \, dE$ olur; her $E(\Omega_i)$ öz-eşlenik olduğundan $(\int s \, dE)^* = \int \overline{s} \, dE$'dir. $E(\Omega_i) x$ vektörleri ortogonaldir, dolayısıyla
$$ \Big\lVert \sum_i a_i E(\Omega_i) x \Big\rVert^2 = \sum_i |a_i|^2 \lVert E(\Omega_i) x \rVert^2 = \int |s|^2 \, d\mu^E_x , $$
ve $\lVert \int s \, dE \rVert \le \sup |s|$ olur. Ayrıca $\langle x, (\int s \, dE) y \rangle = \sum_i a_i \mu^E_{x, y}(\Omega_i) = \int s \, d\mu^E_{x, y}$'dir.

Sınırlı bir $f$ Borel fonksiyonu, basit $s_n$ fonksiyonlarının düzgün limitidir: $f$'nin görüntüsünü kenarı $\frac1n$ olan karelere bölün. O zaman $\lVert \int s_n \, dE - \int s_m \, dE \rVert \le \sup |s_n - s_m| \to 0$ olur, dolayısıyla operatörler normda yakınsar; iki dizi iç içe geçirilebildiğinden limit diziye bağlı değildir. İki taraf da düzgün yakınsaklık altında sürekli olduğundan yukarıdaki her özdeşlik limite geçer. Operatör biriciktir, çünkü bütün $x, y$ için $\langle x, T y \rangle$, $T$'yi belirler.
:::

::: solution exr:spbd-support
Madde 1. $\lambda$ desteğin dışında olsun, yani bir $I = (\lambda - \varepsilon, \lambda + \varepsilon)$ aralığı için $E(I) = 0$ olsun. $I$'nın dışında $h(t) = (\lambda - t)^{-1}$, $I$ üzerinde $h = 0$ olsun, dolayısıyla $|h| \le \frac1\varepsilon$ olur. @prop:spbd-pvm-integral gereğince $(\int h \, dE)(\lambda - A) = \int h(t) (\lambda - t) \, dE = E(\mathbb{R} \setminus I) = I$'dır ve öbür taraftan da aynısı geçerlidir. Demek ki $\lambda \notin \sigma(A)$'dır. Tersine, $\lambda$ destekte ve $I_n = (\lambda - \frac1n, \lambda + \frac1n)$ olsun. O zaman $E(I_n) \ne 0$'dır; görüntüsünden bir $x_n$ birim vektörü seçin. O zaman $\mu^E_{x_n}(\mathbb{R} \setminus I_n) = \lVert E(\mathbb{R} \setminus I_n) E(I_n) x_n \rVert^2 = 0$ ve @eq:spbd-pvm-norm gereğince şu geçerlidir:
$$ \lVert (A - \lambda) x_n \rVert^2 = \int_{I_n} |t - \lambda|^2 \, d\mu^E_{x_n} \le \frac{1}{n^2} . $$
Demek ki $\lambda$ yaklaşık bir özdeğerdir ve $\sigma(A)$ içindedir.

Madde 2. $\lVert (A - \lambda) x \rVert^2 = \int |t - \lambda|^2 \, d\mu^E_x$, ancak ve ancak $\mu^E_x(\mathbb{R} \setminus \{\lambda\}) = 0$, yani $E(\{\lambda\}) x = x$ ise $0$'dır. Demek ki $\ker(A - \lambda)$, $E(\{\lambda\})$'nın görüntüsüdür.
:::

::: solution exr:spbd-semicircle
$\int_0^\pi 2 \sin n\theta \sin m\theta \, \frac{d\theta}{\pi} = \delta_{nm}$ olduğundan $\sqrt 2 \sin n\theta$ fonksiyonları ortonormaldir. Tamdırlar: $f \in L^2(0, \pi)$'yi $(-\pi, \pi)$ üzerinde tek olan bir fonksiyona genişletin; onun Fourier serisinde (@thm:hilb-parseval) yalnızca $n \ge 1$ olan $\sin n\theta$ terimleri vardır. Demek ki $U$ üniterdir. İndisi kaydırıp $u(0) = 0$'ı kullanmak
$$ \sum_n \big( u(n + 1) + u(n - 1) \big) \sin n\theta = \sum_m u(m) \big( \sin (m - 1)\theta + \sin (m + 1)\theta \big) = 2 \cos \theta \sum_m u(m) \sin m\theta , $$
verir; bu da $U A U^{-1} = M_{2 - 2\cos\theta}$ sonucunu verir. $U \delta_1 = \sqrt 2 \sin \theta$ olduğundan, $\lambda = 2 - 2 \cos \theta$, $d\lambda = 2 \sin \theta \, d\theta$ ve $\sin \theta = \frac12 \sqrt{\lambda (4 - \lambda)}$ ile
$$ \langle \delta_1, p(A) \delta_1 \rangle = \int_0^\pi p(2 - 2 \cos \theta) \, \frac{2 \sin^2 \theta \, d\theta}{\pi} = \int_0^4 p(\lambda) \frac{\sqrt{\lambda (4 - \lambda)}}{2\pi} \, d\lambda , $$
olur. $A$ tarafında: $A \delta_1 = 2 \delta_1 - \delta_2$ ve $A^2 \delta_1 = 5 \delta_1 - 4 \delta_2 + \delta_3$'tür, dolayısıyla momentler $1$, $\langle \delta_1, A \delta_1 \rangle = 2$, $\lVert A \delta_1 \rVert^2 = 5$ ve $\langle A \delta_1, A^2 \delta_1 \rangle = 10 + 4 = 14$'tür. Ölçü tarafında $s = -2 \cos \theta$ ile $\lambda = 2 + s$ yazın. $2 \sin^2 \theta \, d\theta / \pi$ altında $s$'nin $1, 2, 3$ mertebeli momentleri $0, 1, 0$'dır, dolayısıyla $\lambda$'nın momentleri $1$, $2$, $4 + 1 = 5$ ve $8 + 3 \cdot 2 = 14$'tür.
:::

::: solution exr:spbd-arcsine-moments
$\varphi \in (0, \frac\pi2)$ olmak üzere $\lambda = 4 \sin^2 \varphi$ ile $d\lambda = 8 \sin \varphi \cos \varphi \, d\varphi$ ve $\sqrt{\lambda (4 - \lambda)} = 4 \sin \varphi \cos \varphi$ elde ederiz, dolayısıyla yoğunluk $\frac{2}{\pi} \, d\varphi$ olur. Buradan şu çıkar:
$$ \int_0^4 \lambda^k \frac{d\lambda}{\pi \sqrt{\lambda (4 - \lambda)}} = \frac{2}{\pi} 4^k \int_0^{\pi/2} \sin^{2k} \varphi \, d\varphi = \frac2\pi 4^k \cdot \frac\pi2 \binom{2k}{k} 4^{-k} = \binom{2k}{k} . $$
$k = 0$ için bu, toplam kütlenin $1$ olduğunu söyler.
:::

::: solution exr:spbd-multiplicity
$p(M_x) 1 = p$'dir ve polinomlar düzgün normda $C[0, 1]$ içinde, dolayısıyla $L^2[0, 1]$ içinde yoğundur. Demek ki $1$ devirlidir. $A = M_x \oplus M_x$ için $p(A)(f, g) = (p f, p g)$'dir ve şu geçerlidir:
$$ \langle (\overline{g}, -\overline{f}), (p f, p g) \rangle = \int_0^1 g p f \, dt - \int_0^1 f p g \, dt = 0 . $$
$(f, g) \ne 0$ ise $(\overline{g}, -\overline{f}) \ne 0$'dır, dolayısıyla $(f, g)$'nin devirli alt uzayı uzayın tamamı değildir. İki operatörün de spektrumu $[0, 1]$'dir ve $(f, g)$'nin spektral ölçüsü $(|f|^2 + |g|^2) \, dt$ olduğundan ikisi de saf mutlak süreklidir. $V M_x V^{-1} = A$ olan üniter bir $V$, $p(A) V 1 = V p(M_x) 1$ eşitliğini sağlardı, dolayısıyla $V 1$, $A$ için devirli olurdu.
:::

::: solution exr:spbd-spectrum-supports
$S$, desteklerin birleşiminin kapanışı olsun. Açık bir $U$ için $E(U) = 0$ ise $\mu_x(U) = \lVert E(U) x \rVert^2 = 0$'dır, dolayısıyla @prop:spbd-support gereğince her destek $\sigma(A)$ içindedir ve $S \subseteq \sigma(A)$ olur. Tersine, $\lambda \in \sigma(A)$ olsun ve $I$, $\lambda$ çevresinde açık bir aralık olsun. O zaman $E(I) \ne 0$'dır, dolayısıyla bir $x$ için $\mu_x(I) > 0$ olur ve $\mu_x$'in desteği $I$ ile kesişir. Demek ki $\lambda \in S$'dir.

$\mathcal{H}$ ayrılabilir olsun ve @lem:spbd-cyclic-decomposition lemmasındaki $x_n$'lerle, $\lVert x_n \rVert = 2^{-n}$ olmak üzere, $x = \sum_n x_n$ alın. $\mathcal{H}_{x_n}$ alt uzayları ortogonaldir ve $A$'yı indirger, dolayısıyla $\mu_x = \sum_n \mu_{x_n}$ olur. Açık bir $I$ için $\mu_x(I) = 0$ ise her $n$ için $E(I) x_n = 0$'dır. $E(I)$, $A$ ile değişmeli olduğundan $E(I) p(A) x_n = p(A) E(I) x_n = 0$ olur, dolayısıyla $E(I)$ her $\mathcal{H}_{x_n}$ üzerinde sıfırdır ve $E(I) = 0$ olur. Buradan, $\mu_x$'in desteği $E$'nin desteğidir, bu da $\sigma(A)$'dır. $\mathbb{C}^2$ üzerindeki birim dönüşüm için $p(I) x = p(1) x$'tir, dolayısıyla hiçbir vektör devirli değildir.
:::

::: solution exr:spbd-cantor-singular
$F$ sürekli olduğundan $\mu_c(\{a\}) = F(a) - F(a^-) = 0$'dır. $F$, $C$ Cantor kümesinin yapımında çıkarılan her $J$ açık aralığında sabittir, dolayısıyla $\mu_c(J) = 0$ ve sayılabilir toplamsallık gereğince $\mu_c([0, 1] \setminus C) = 0$ olur. $\mu_c([0, 1]) = F(1) - F(0) = 1$ olduğundan $\mu_c(C) = 1$'dir. Çıkarılan aralıkların toplam uzunluğu $\sum_{k \ge 1} 2^{k-1} 3^{-k} = 1$'dir, dolayısıyla $C$'nin Lebesgue ölçüsü $0$'dır. Böylece $\mu_c$ sürekli ve tekildir.

$L^2(\mu_c)$ üzerinde $x$ ile çarpma için $u$'nun spektral ölçüsü $|u|^2 \mu_c$'dir. Atomu yoktur ve Lebesgue ölçüsü sıfır olan $C$ kümesi üzerinde yoğunlaşmıştır, dolayısıyla her vektör $\mathcal{H}_{sc}$ içindedir. $1$ vektörü devirlidir, çünkü polinomlar $C[0, 1]$ içinde, $C[0, 1]$ de $L^2(\mu_c)$ içinde yoğundur. @exr:spbd-spectrum-supports çözümündeki akıl yürütme o zaman spektrumun $\mu_1 = \mu_c$'nin desteği olduğunu gösterir. Bu destek $C$'dir: $C$'nin her noktası, her $k$ için, $k$-inci aşamanın $3^{-k}$ uzunluklu $2^k$ aralığından birindedir ve bu aralığın kütlesi $2^{-k}$'dir.
:::

::: solution exr:spbd-rank-one
$c$ gerçek olduğundan $\langle v, B_c u \rangle = \langle v, x u \rangle + c \langle 1, u \rangle \langle v, 1 \rangle = \langle B_c v, u \rangle$'dir; $c \langle 1, \cdot \rangle 1$'in rankı bir olduğundan $B_c$ sınırlıdır. $B_c u = \lambda u$ ise şu geçerlidir:
$$ (\lambda - x) u(x) = c \langle 1, u \rangle . $$
$\lambda \in [0, 1]$ ve $\langle 1, u \rangle \ne 0$ için bu, $L^2[0, 1]$ içinde olmayan $u = c \langle 1, u \rangle / (\lambda - x)$'i verir. Demek ki $\langle 1, u \rangle = 0$'dır, o zaman hemen her yerde $(\lambda - x) u = 0$ ve $u = 0$ olur.

$\lambda \notin [0, 1]$ için aynı denklem, her özvektörün $u = 1/(\lambda - x)$'in bir katı olduğunu ve $u$'nun, ancak ve ancak $c \langle 1, u \rangle = 1$, yani $c \log \frac{\lambda}{\lambda - 1} = 1$ ise bir özvektör olduğunu gösterir; bu, $\lambda = 1/(1 - e^{-1/c})$ verir. $h(\lambda) = \log \frac{\lambda}{\lambda - 1}$ fonksiyonu $(1, \infty)$ üzerinde $+\infty$'dan $0$'a, $(-\infty, 0)$ üzerinde $0$'dan $-\infty$'a azalır. Demek ki $c > 0$ için, $(1, \infty)$ içinde tek bir çözüm, $c < 0$ için $(-\infty, 0)$ içinde tek bir çözüm vardır.

@prop:spbd-support gereğince $E(\{\lambda\})$, $\mathbb{C} u$ üzerine izdüşümdür, dolayısıyla $\mu_1(\{\lambda\}) = |\langle u, 1 \rangle|^2 / \lVert u \rVert^2$ olur. Burada $\langle u, 1 \rangle = \frac1c$ ve $\lVert u \rVert^2 = \int_0^1 \frac{dx}{(\lambda - x)^2} = \frac{1}{\lambda - 1} - \frac{1}{\lambda} = \frac{1}{\lambda (\lambda - 1)}$'dir. Demek ki atomun kütlesi $\lambda (\lambda - 1) / c^2$'dir.
:::

::: solution exr:spbd-normal-parts
$T^* T - T T^* = 2 i (B C - C B)$'dir, dolayısıyla $B C = C B$ olur. $K = \sigma(B) \times \sigma(C) \subseteq \mathbb{C}$ olsun.

*Birbiriyle değişmeli izdüşümler.* $C$, $B$ ile değişmelidir, dolayısıyla @thm:spbd-borel-calculus teoreminin 4. maddesi gereğince her $E_B(\Omega)$ ile değişmelidir. Aynı madde $C$'ye uygulanınca $E_B(\Omega)$'nın her $E_C(\Omega')$ ile değişmeli olduğunu gösterir.

*$K$ üzerinde sürekli bir hesap.* $P_{ij} = E_B(\Omega_i) E_C(\Omega'_j)$ çarpımları ortogonal izdüşümlerdir, $(i, j) \ne (k, l)$ için $P_{ij} P_{kl} = 0$'dır ve $\sum_{i, j} P_{ij} = I$'dır. Demek ki $\lVert \sum c_{ij} P_{ij} x \rVert^2 = \sum |c_{ij}|^2 \lVert P_{ij} x \rVert^2$ olduğundan $\lVert \sum_{i, j} c_{ij} P_{ij} \rVert \le \max_{i, j} |c_{ij}|$ olur. $f \in C(K)$ ve $\delta$ inceliği için $S_\delta(f) = \sum_{i, j} f(s_i, t_j) P_{ij}$ olsun. Böyle iki toplam, ortak bir inceltme üzerindeki bir toplamdan en çok $f$'nin çapı $2\delta$ olan kümelerdeki salınımı kadar farklıdır; bu da düzgün süreklilik gereğince $0$'a yakınsar. Demek ki $\delta \to 0$ iken $S_\delta(f)$'nin, seçimlerden bağımsız bir $\Phi(f)$ norm limiti vardır. Ortak bir bölüntü üzerinde toplamlar eleman eleman toplanır ve çarpılır, dolayısıyla $\Phi$ doğrusal ve çarpımsaldır; $\Phi(\overline{f}) = \Phi(f)^*$, $\Phi(1) = I$ ve $\lVert \Phi(f) \rVert \le \lVert f \rVert_\infty$ olur. $f(z) = \operatorname{Re} z$ için @eq:spbd-riemann gereğince $S_\delta(f) = \sum_i s_i E_B(\Omega_i) \to B$ ve benzer biçimde $\Phi(\operatorname{Im} z) = C$ olur, dolayısıyla $\Phi(z) = T$'dir.

*Ölçü.* @thm:spbd-borel-calculus teoreminden sonraki açıklama gereğince $\Phi$, $B_b(K)$'ye 1-3. maddeleri sağlayarak genişler. @thm:spbd-spectral teoreminin ispatındaki gibi $E(\Omega) = \Phi(\chi_{\Omega \cap K})$, $\mathbb{C}$ üzerinde izdüşüm değerli bir ölçüdür ve $T = \int z \, dE$ olur.

*Destek.* $z_0 \notin \sigma(T)$ olsun, $r \lVert (T - z_0)^{-1} \rVert < 1$ olsun ve $D$, $z_0$ merkezli $r$ yarıçaplı açık disk olsun. $E(D)$'nin görüntüsündeki $x$ için @eq:spbd-pvm-norm, $\lVert (T - z_0) x \rVert^2 = \int_D |z - z_0|^2 \, d\mu^E_x \le r^2 \lVert x \rVert^2$ verir, dolayısıyla $\lVert x \rVert \le \lVert (T - z_0)^{-1} \rVert \, r \lVert x \rVert$ ve $x = 0$ olur. Demek ki $E(D) = 0$'dır. Böyle sayılabilir çoklukta disk $\mathbb{C} \setminus \sigma(T)$'yi örter, dolayısıyla $E(\mathbb{C} \setminus \sigma(T)) = 0$ olur. Destek üzerine geri kalan ve teklik, @sec:spbd-normal kısmındaki, yalnızca $E$ ölçüsünü kullanan ispattaki gibi çıkar.
:::

::: solution exr:spbd-powers
$f_n(t) = t^n$, $|f_n| \le 1$ ile, $[0, 1]$ üzerinde noktasal olarak $\chi_{\{1\}}$'e yakınsar, dolayısıyla @thm:spbd-borel-calculus teoreminin 3. maddesi gereğince her $x$ için $A^n x \to E(\{1\}) x$ olur. $1$, $\sigma(A)$'nın bir limit noktası değilse $r < 1$ olmak üzere $\sigma(A) \setminus \{1\} \subseteq [0, r]$'dir ve @eq:spbd-pvm-norm, $\lVert A^n - E(\{1\}) \rVert \le r^n$ verir. $1$ bir limit noktasıysa her $n$ için $\lambda^n > \frac12$ olan bir $\lambda \in \sigma(A)$, $\lambda \ne 1$ ve $1$'i içermeyen, üzerinde $t^n > \frac12$ olan açık bir $I \ni \lambda$ aralığı vardır. $E(I) \ne 0$ olduğundan (@prop:spbd-support), görüntüsündeki bir $x$ birim vektörü için $\lVert (A^n - E(\{1\})) x \rVert^2 = \int_I t^{2n} \, d\mu_x \ge \frac14$ olur. Demek ki yakınsama normda değildir. $M_x$ için $E(\{1\}) = 0$'dır: güçlü olarak $M_x^n \to 0$'dır, oysa $\lVert M_x^n \rVert = 1$'dir. Bir $P$ izdüşümü için $P^n = P = E(\{1\})$'dir.
:::

::: solution exr:spbd-von-neumann
@prop:spbd-support önermesinin 2. maddesindeki akıl yürütmenin normal $V$ operatörüne uygulanmasıyla $F(\{1\})$, $\ker(V - 1)$ üzerine izdüşümdür ve $1 - V$ birebir olduğundan bu çekirdek $0$'dır. $0 < \theta < 2\pi$ olmak üzere $z = e^{i\theta}$ için $h(z) = i (1 + z)/(1 - z) = -\cot \frac\theta2$'dir, dolayısıyla $h$, $\mathbb{T} \setminus \{1\}$'den $\mathbb{R}$ üzerine bir homeomorfizmadır. Ayrık Borel kümelerinin $h$ altındaki ters görüntüleri ayrık Borel kümeleridir, dolayısıyla $E$, @eq:spbd-pvm eşitliğini $F$'den devralır ve $E(\mathbb{R}) = F(\mathbb{T} \setminus \{1\}) = I - F(\{1\}) = I$ olur.

$x \in D(A)$ olsun, yani $x = (1 - V) y$ ve $A x = i (1 + V) y$ olsun. @prop:spbd-pvm-integral gereğince
$$ \langle x, A x \rangle = \int \overline{(1 - z)} \, i (1 + z) \, d\mu^F_y = \int |1 - z|^2 h(z) \, d\mu^F_y , $$
olur; $\chi_\Omega (1 - z)$'ye uygulanan @eq:spbd-pvm-norm gereğince de $d\mu^F_x = |1 - z|^2 \, d\mu^F_y$'dir. $\mu^E_x$, $\mu^F_x$'in $h$ altındaki görüntüsü olduğundan $\langle x, A x \rangle = \int h \, d\mu^F_x = \int \lambda \, d\mu^E_x$ olur. $|1 - z|^2 |h(z)| = |1 - z| |1 + z| \le 2$ olduğundan integral mutlak yakınsar.
:::

::: solution exr:spbd-riesz-monotone
Her $x$ için $\langle x, S_n x \rangle$ azalır ve $\ge 0$'dır, dolayısıyla yakınsar. $m \ge n$ için $D = S_n - S_m$ olsun, dolayısıyla $0 \le D \le S_1$ olur. $\langle u, D v \rangle$ formu için Cauchy-Schwarz eşitsizliği
$$ \lVert D x \rVert^4 = \langle D x, D x \rangle^2 \le \langle x, D x \rangle \langle D x, D^2 x \rangle \le \langle x, D x \rangle \lVert S_1 \rVert^3 \lVert x \rVert^2 , $$
verir ve bu $0$'a yakınsar. Demek ki $S_n x$ bir Cauchy dizisidir ve $S_n$ güçlü yakınsar.

$p_n$ polinomları $\sigma(A)$ üzerinde azalır ve orada $\ge 0$'dır, dolayısıyla @thm:gelf-functional-calculus gereğince $p_n(A)$ azalır ve $\ge 0$'dır; böylece $E(t)$ vardır. @thm:spbd-borel-calculus teoreminin 3. maddesi gereğince güçlü olarak $p_n(A) \to \chi_{(-\infty, t]}(A)$ olur. Demek ki $A$'nın $E$ izdüşüm değerli ölçüsü için $E(t) = E((-\infty, t])$'dir: bir izdüşümdür ve seçime bağlı değildir. $t$'ye göre artar; $t_k \downarrow t$ için @eq:spbd-pvm gereğince $E((t, t_k]) x \to 0$ olduğundan sağdan süreklidir. $t_0 < \min \sigma(A)$, $t_m \ge \max \sigma(A)$ ve $\lambda_j \in [t_{j-1}, t_j]$ olan bir $t_0 < \dots < t_m$ bölüntüsü için $s = \sum_j \lambda_j \chi_{(t_{j-1}, t_j]}$ alın. O zaman $\sum_j \lambda_j (E(t_j) - E(t_{j-1})) = \int s \, dE$ ve @eq:spbd-pvm-norm gereğince şu geçerlidir:
$$ \Big\lVert A - \int s \, dE \Big\rVert \le \sup_{\sigma(A)} |\lambda - s(\lambda)| \le \max_j (t_j - t_{j-1}) . $$
Riesz ölçülerden kaçındı: $\sigma(A)$ üzerinde $f \le g$ olmak üzere $p_n \downarrow f$ ve $q_m \downarrow g$ ise Dini teoremi gereğince büyük $n$ için $\sigma(A)$ üzerinde $p_n \le q_m + \varepsilon$ olur, dolayısıyla $\lim p_n(A) \le \lim q_m(A)$'dır. Bu, bağımsızlığı ve monotonluğu doğrudan, $E(t)^2 = E(t)$'yi de $p_n^2 \downarrow \chi_{(-\infty, t]}$'den verir.
:::

::: solution exr:spbd-moments-compute
$A^k = (-1)^k S^{-k} (1 - S)^{2k}$'yi @sec:spbd-computing kısmındaki gibi açmak $v_k(j) = (-1)^j \binom{2k}{k + j}$ verir, dolayısıyla $v_k(0) = \binom{2k}{k}$ olur. $v_k$ vektörü $|j| > k$ için sıfırdır, dolayısıyla $\{-31, \dots, 31\}$ penceresi $k \le 30$ için bir şeyi değiştirmez ve en büyük eleman olan $\binom{60}{30} \approx 1.18 \cdot 10^{17}$ 64 bitlik tam sayılara sığar. Tam sayı hesabı @alg:spbd-moments içindeki hesaptır.

Kayan nokta vektörü ilk kez $k = 29$'da, $\pm 3$ ve $\pm 5$ yerlerinde yanlıştır. $k \le 28$ için $v_{k-1}(j)$ girdileri, mutlak değeri en çok $\binom{54}{27} < 2^{51}$ olan tam sayılardır. Adım $2 v(j) - v(j - 1) - v(j + 1)$'i hangi sırayla oluşturursa oluştursun her kısmi sonuç, mutlak değeri en çok $4 \cdot 2^{51} = 2^{53}$ olan bir tam sayıdır ve böyle tam sayılar çift duyarlıklı sayılardır, dolayısıyla her işlem kesindir. $k = 29$'da girdiler hâlâ kesindir, ama $\binom{58}{26}$, $55$ bitlik bir tek sayı, $\binom{58}{24}$ ise $54$ bitlik bir tek sayıdır. Hiçbir çift duyarlıklı sayı bunlara eşit değildir, dolayısıyla toplamaların her sırası yanlış bir değer verir. Merkezdeki $\binom{58}{29}$'un $51$ anlamlı biti vardır ve doğru kalır; $k = 30$'da merkez sıraya bağlıdır, çünkü kısmi bir toplam $2^{53}$'ü aşabilir ve yuvarlanabilir. $(2 v(0) - v(-1)) - v(1)$ sırasıyla $16$ eksik çıkar.
:::

::: solution exr:spbd-lean-real-spectrum
`H →L[ℂ] H`, `Mathlib.Analysis.CStarAlgebra.ContinuousLinearMap` dosyasındaki bir örnekle, Mathlib'de bir C*-cebiridir, dolayısıyla lemma ona doğrudan uygulanır. $z = \operatorname{Re} z$'nin sanal kısımlarını almak $\operatorname{Im} z = 0$ verir.

```lean
import Mathlib.Analysis.CStarAlgebra.Spectrum
import Mathlib.Analysis.CStarAlgebra.ContinuousLinearMap

variable {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]

/-- A point of the spectrum of a self-adjoint operator equals its real part. -/
theorem spectrum_eq_re_of_selfAdjoint {A : H →L[ℂ] H} (hA : IsSelfAdjoint A) {z : ℂ}
    (hz : z ∈ spectrum ℂ A) : z = (z.re : ℂ) :=
  hA.mem_spectrum_eq_re hz

/-- So its imaginary part is zero. -/
theorem spectrum_im_eq_zero_of_selfAdjoint {A : H →L[ℂ] H} (hA : IsSelfAdjoint A) {z : ℂ}
    (hz : z ∈ spectrum ℂ A) : z.im = 0 := by
  have h := congrArg Complex.im (hA.mem_spectrum_eq_re hz)
  simpa using h
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
