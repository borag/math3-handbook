---
title: "Çözümler"
source: content/N7-functional-analysis/07-weak-topologies/solutions.md
source_hash: "7c85ded1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wtop-examples
1. $\langle e_n, y \rangle = y_n = (-\frac12)^{n-1}$'dir ve $0$'a yakınsar.
2. $\int_0^{2\pi} \sin(n x) \, dx = 0$ ve $\int_0^{2\pi} \sin(n x)^2 \, dx = \pi$'dir. Demek ki her $n$ için $\lVert \sin(n x) \rVert_2 = \sqrt{\pi}$ olur ve dizi normda $0$'a yakınsamaz.
3. Limit $\sum_k (-1)^{k+1}/k = \log 2$'dir.
:::

::: answer chk:wtop-weak
1. $f \in X^*$ için $f(x_n + t y_n) = f(x_n) + t f(y_n) \to f(x) + t f(y) = f(x + t y)$ olur.
2. $100 \, e_3$ vektöründe $f_1 = f_2 = 0$'dır, dolayısıyla bu vektör her $\varepsilon > 0$ için $U(0; f_1, f_2; \varepsilon)$ içindedir.
3. Hayır. $\sqrt{n}$ normları sınırlı değildir, dolayısıyla @prop:wtop-bounded bir zayıf limiti dışlar.
:::

::: answer chk:wtop-mazur
1. Yarı uzay dışbükey ve normda kapalıdır, dolayısıyla zayıf kapalıdır. Birim küre zayıf kapalı değildir: @prop:wtop-sphere-dense gereğince zayıf kapanışı yuvardır.
2. Evet, çünkü $\frac1n (e_1 + \dots + e_n)$ ortalamalarının normu $1/\sqrt{n}$'dir. Hayır, çünkü sonlu sayıda $e_n$'nin her dışbükey bileşiminin koordinatlarının toplamı $1$'e eşittir.
3. $x_n \rightharpoonup e_1 = x$ olur. O zaman $n \ge 2$ için $\lVert x_n \rVert = \sqrt2$'dir, dolayısıyla normların limiti $\sqrt2$'dir ve $\lVert x \rVert = 1 < \sqrt2$'dir.
:::

::: answer chk:wtop-weak-star
1. Hayır. $x_n = 1/\sqrt{n}$ olan $x \in c_0$ noktası $f_n(x) = \sqrt{n}$ verir ve bu yakınsamaz. $\lVert f_n \rVert_1 = n$ olduğundan dizi sınırlı değildir.
2. $\int u \, d\nu_n = n \int_0^{1/n} u$, $u$'nun $[0, \frac1n]$ üzerindeki en küçük ve en büyük değerleri arasındadır, dolayısıyla $u(0)$'a yakınsar. Zayıf-yıldız limit $\delta_0$'dır.
3. Kutupsal küme $\{ (a, b) : |a| \le 1, |b| \le 1 \}$ karesidir.
:::

::: answer chk:wtop-alaoglu
1. Her $f \in X^*$, $\lVert f \rVert = |a|$ olmak üzere $f(x) = a x$'tir, dolayısıyla $\overline{B}_{X^*}$, $[-1, 1]$'dir. $P$ kümesi $[-1, 1] \times [-2, 2]$ dikdörtgenidir ve yuvar, $|a| \le 1$ olan $(a, 2a)$ noktalarının doğru parçası, yani dikdörtgenin bir köşegenidir.
2. Evet, @thm:wtop-alaoglu gereğince. $n \ne m$ için $\lVert e_n - e_m \rVert_1 = 2$ olduğundan normda kompakt değildir (@cor:nsp-compact-ball).
3. $\tau$, $0$'ı ve $1$'i sabit bırakır. Demek ki $\delta_0$ ve $\delta_1$ değişmez olasılık ölçüleridir.
:::

::: answer chk:wtop-reflexive
1. O zaman iki uzayın boyutu aynı olduğundan $J$, $X^{**}$ üzerine örtendir ve $J(\overline{B}_X) = \overline{B}_{X^{**}}$ olur. Teorem yeni bir şey söylemez.
2. Hayır. Her koordinat $0$'a yakınsadığından bir alt dizinin zayıf limiti $0$ olurdu ve Schur teoremi gereğince alt dizi normda $0$'a yakınsardı. Ama $\lVert e_n \rVert_1 = 1$'dir. @thm:wtop-reflexive-ball ya da @thm:refl-not-reflexive gereğince yuvar zayıf kompakt değildir.
3. $\varphi(x) = \lVert x - e_1 \rVert^2 - 1$'dir. Minimumu, $e_1$ noktasında $-1$'dir.
:::

::: answer chk:wtop-krein-milman
1. Üçgenin uç noktaları üç köşesi, karenin uç noktaları dört köşesidir.
2. Hayır. Açık dairenin her noktası, dairedeki kısa bir doğru parçasının orta noktasıdır, dolayısıyla dairenin hiçbir uç noktası yoktur. Daire kapalı değildir, dolayısıyla kompakt değildir.
3. Yuvar, köşeleri $\pm (1, 0)$ ve $\pm (0, 1)$ olan, $45$ derece döndürülmüş karedir. Köşeleri, @prop:wtop-extreme-ck önermesinin söylediği gibi, $\pm \delta_1$ ve $\pm \delta_2$'dir.
:::

## Alıştırmalar

::: solution exr:wtop-unit-vectors
1. @thm:bop-dual-ellp gereğince her $f \in (\ell^p)^*$, $b \in \ell^q$ olmak üzere $f(x) = \sum_k b_k x_k$'dir. Demek ki $\sum_k |b_k|^q < \infty$ olduğundan $f(e_n) = b_n \to 0$ olur.
2. Her $f \in c_0^*$, $a \in \ell^1$ olmak üzere $f(x) = \sum_k a_k x_k$'dir, dolayısıyla $f(e_n) = a_n \to 0$ olur.
3. $b$'nin fonksiyoneli $b(e_n) = (-1)^{n+1}$ verir ve bu yakınsamaz. Demek ki $(e_n)$'nin $\ell^1$ içinde zayıf limiti yoktur.
:::

::: solution exr:wtop-operators
1. $T x \in U(T x_0; g_1, \dots, g_n; \varepsilon)$, ancak ve ancak her $i$ için $|g_i(T x) - g_i(T x_0)| < \varepsilon$ ise doğrudur. Demek ki ters görüntü $U(x_0; g_1 \circ T, \dots, g_n \circ T; \varepsilon)$'dur ve $g_i \circ T \in X^*$'dır. Temel kümelerin ters görüntüleri zayıf açıktır, dolayısıyla $T$ süreklidir.
2. $g \in Y^*$ için $g(T x_n) = (g \circ T)(x_n) \to (g \circ T)(x) = g(T x)$ olur.
3. $\lVert T^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$, dolayısıyla hem normda hem zayıf olarak $T^n x \to 0$ olur. Ama her $n$ için $T^n e_{n+1} = e_1$'dir, dolayısıyla limiti $e_1$'dir.
:::

::: solution exr:wtop-dirac-sequence
1. $|u(1/n) - u(0)| \le L/n$ olur. $u(x) = \sqrt{x}$ için fark $1/\sqrt{n}$'dir ve bir sabit çarpı $1/n$ ile sınırlı değildir. Demek ki $\delta_{1/n}(u) \to \delta_0(u)$ yakınsamasının hızı $u$'ya bağlıdır.
2. Türevin tanımı gereğince $\eta_n(u) = \big( u(1/n) - u(0) \big) / (1/n) \to u'(0)$ olur. $u(x) = \sqrt{x}$ için $\eta_n(u) = \sqrt{n}$'dir ve bu yakınsamaz. Demek ki $(\eta_n)$'nin zayıf-yıldız limiti yoktur.
3. $N = \{ \frac1n, \frac2n, \dots, 1 \}$ olsun. O zaman $\mu_n$, $N$ üzerinde yaşar ve $\lambda(N) = 0$'dır. $\{ N, [0, 1] \setminus N \}$ bölüntüsüyle @def:radn-total-variation şunu verir:
$$ |\mu_n - \lambda|([0, 1]) \ge |\mu_n(N) - \lambda(N)| + |\mu_n([0, 1] \setminus N) - \lambda([0, 1] \setminus N)| = 1 + 1 = 2 . $$
Üçgen eşitsizliği $\lVert \mu_n - \lambda \rVert \le 2$ verir. Zayıf-yıldız yakınsama @prop:rmk-riemann-sums gereğince geçerlidir.
:::

::: solution exr:wtop-plane-balls
$\lVert \cdot \rVert_1$'in yuvarı, köşeleri $\pm e_1$, $\pm e_2$ olan bir karedir. $\lVert \cdot \rVert_\infty$'un yuvarı, köşeleri $(\pm 1, \pm 1)$ olan karedir. İki durumda da uç noktalar dört köşedir: bir iç nokta ya da bir kenarın içindeki bir nokta, karedeki kısa bir doğru parçasının orta noktasıdır. $\lVert \cdot \rVert_2$'nin yuvarı dairedir ve çemberin her noktası bir uç noktadır. $\lVert y \rVert, \lVert z \rVert \le 1$ ve $\lVert u \rVert = 1$ olmak üzere $u = \frac12 (y + z)$ ise, paralelkenar yasası $\lVert y - z \rVert^2 = 2 \lVert y \rVert^2 + 2 \lVert z \rVert^2 - 4 \lVert u \rVert^2 \le 0$ verir, dolayısıyla $y = z$ olur. Her kare köşelerinin dışbükey örtüsüdür ve dairenin her noktası, çemberin iki noktası arasındaki bir kirişin üzerindedir.
:::

::: solution exr:wtop-norms
1. $x_n \rightharpoonup x$ olduğundan $\langle x_n, x \rangle \to \langle x, x \rangle = \lVert x \rVert^2$ olur. Demek ki şu geçerlidir:
$$ \lVert x_n - x \rVert^2 = \lVert x_n \rVert^2 - 2 \langle x_n, x \rangle + \lVert x \rVert^2 \to \lVert x \rVert^2 - 2 \lVert x \rVert^2 + \lVert x \rVert^2 = 0 . $$
2. $y \in \ell^2$ olsun. O zaman $\langle x_n, y \rangle = y_1 + t_n y_n$ olur. $(t_n)$ sınırlı ise $t_n y_n \to 0$ ve $x_n \rightharpoonup e_1$ olur. $x_n \rightharpoonup e_1$ ise $\lVert x_n \rVert = \sqrt{1 + t_n^2}$ normları @prop:wtop-bounded gereğince sınırlıdır. Demek ki $x_n \rightharpoonup e_1$, ancak ve ancak $(t_n)$ sınırlı ise geçerlidir. $\lVert x_n \rVert \to 1$ ve $\lVert x_n - e_1 \rVert = |t_n| \to 0$ koşullarının her biri, 1. maddenin öngördüğü gibi, ancak ve ancak $t_n \to 0$ ise geçerlidir.
3. $f \in c_0^*$, $a \in \ell^1$ ile verilsin. O zaman $f(x_n) = a_1 + a_n \to a_1 = f(e_1)$, dolayısıyla $x_n \rightharpoonup e_1$ olur. $n \ge 2$ için $\lVert x_n \rVert_\infty = 1$'dir. Ama $\lVert x_n - e_1 \rVert_\infty = \lVert e_n \rVert_\infty = 1$'dir.
:::

::: solution exr:wtop-ball-c
1. $\lVert x \rVert_\infty \le 1$ olsun. Bir $N$ için $|x_N| < 1$ ise $\varepsilon = 1 - |x_N|$ olsun. O zaman $x \pm \varepsilon e_N$, $\overline{B}_c$ içindedir ve orta noktaları $x$'tir, dolayısıyla $x$ bir uç nokta değildir. Her $k$ için $|x_k| = 1$ ise $|x_k - x_m|$, $0$ ya da $2$'dir ve $x$ bir Cauchy dizisidir, dolayısıyla yeterince büyük bütün $k$ ve $m$ için $x_k = x_m$ olur. Tersine, her $k$ için $x_k \in \{ -1, 1 \}$ olsun ve yuvarda $x = \frac12 (y + z)$ olsun. O zaman $|y_k|, |z_k| \le 1$ ve $\frac12 (y_k + z_k) = x_k = \pm 1$, $y_k = z_k = x_k$ verir. Demek ki $x$ bir uç noktadır. İzometrik bir izomorfizma, yuvarın uç noktalarını yuvarın uç noktaları üzerine gönderir. $c$'nin yuvarının $(1, 1, \ldots)$ gibi uç noktaları vardır, $c_0$'ın yuvarının ise hiç yoktur (@prop:wtop-c0-not-dual).
2. Aynı akıl yürütme, $\overline{B}_{\ell^\infty}$'un uç noktalarının, her $k$ için $x_k \in \{ -1, 1 \}$ olan bütün diziler olduğunu gösterir.
3. $\lVert x \rVert_1 \le 1$ olsun. $\lVert x \rVert_1 < 1$ ise $x$, $\varepsilon = 1 - \lVert x \rVert_1$ ile $x \pm \varepsilon e_1$'in orta noktasıdır. $\lVert x \rVert_1 = 1$ olsun ve $j \ne k$ olmak üzere $x_j \ne 0$ ve $x_k \ne 0$ olsun. $\varepsilon = \min(|x_j|, |x_k|)$ ve $d = \varepsilon (\operatorname{sign}(x_j) \, e_j - \operatorname{sign}(x_k) \, e_k)$ olsun. O zaman $\lVert x + d \rVert_1 = \lVert x - d \rVert_1 = 1$ olur ve $x$, $x \pm d$'nin orta noktasıdır. Demek ki bir uç noktanın $0$'dan farklı tek bir koordinatı vardır ve bu nokta $\pm e_n$'dir. Tersine, yuvarda $e_n = \frac12 (y + z)$ olsun. O zaman $y_n = z_n = 1$'dir, dolayısıyla $y$ ve $z$'nin öteki koordinatları $0$'dır ve $y = z = e_n$ olur. Aynısı $-e_n$ için de geçerlidir. $0$'dan farklı sonlu sayıda koordinatı olan ve $\lVert x \rVert_1 \le 1$ olan bir $x$ noktası, $\pm e_k$'lerin $\sum_k |x_k| \operatorname{sign}(x_k) \, e_k + (1 - \lVert x \rVert_1) \big( \frac12 e_1 + \frac12 (-e_1) \big)$ dışbükey bileşimidir. Bu noktalar yuvarda yoğundur. Bu, @thm:wtop-krein-milman ile uyumludur, çünkü $\ell^1 = c_0^*$'ın yuvarı zayıf-yıldız kompakttır ve zayıf-yıldız kapanış normdaki kapanışı içerir.
:::

::: solution exr:wtop-not-norm
1. Kısmi integrasyon şunu verir:
$$ \nu_n(u) = \frac{u(0) - u(1)}{2 \pi n} + \frac{1}{2 \pi n} \int_0^1 u'(x) \cos(2 \pi n x) \, dx , $$
dolayısıyla $|\nu_n(u)| \le (2 \lVert u \rVert_\infty + \lVert u' \rVert_\infty) / (2 \pi n) \to 0$ olur.
2. @prop:radn-density-parts gereğince $|\nu_n|$'nin yoğunluğu $|\sin(2 \pi n x)|$'tir. $y = n x$ değişken değiştirmesi ve $1$ periyodu $\int_0^1 |\sin(2 \pi n x)| \, dx = \int_0^1 |\sin(2 \pi y)| \, dy = 2 \int_0^{1/2} \sin(2 \pi y) \, dy = \frac{2}{\pi}$ verir.
3. $u \in C[0, 1]$ ve $\varepsilon > 0$ olsun. @thm:sw-weierstrass gereğince $\lVert u - p \rVert_\infty < \varepsilon$ olan bir $p$ polinomu vardır. O zaman $|\nu_n(u)| \le \lVert \nu_n \rVert \, \varepsilon + |\nu_n(p)| < \varepsilon + |\nu_n(p)|$ olur ve 1. madde gereğince $\nu_n(p) \to 0$'dır. Demek ki $\nu_n \to 0$ zayıf-yıldız yakınsar. Normdaki bir limit aynı zamanda bir zayıf-yıldız limit olurdu, dolayısıyla $0$ olurdu. Ama $\lVert \nu_n \rVert = 2/\pi$'dir.
:::

::: solution exr:wtop-sphere-l2
1. @thm:hahn-norming gereğince $\lVert x \rVert = \sup \{ |f(x)| : f \in X^*, \lVert f \rVert \le 1 \}$'dir. Demek ki $\overline{B}_X$, zayıf kapalı $\{ x : |f(x)| \le 1 \}$ kümelerinin kesişimidir ve zayıf kapalıdır. $S$'yi içerir, dolayısıyla $S$'nin zayıf kapanışını içerir. Tersine, $\lVert x_0 \rVert < 1$ ve $U = U(x_0; f_1, \dots, f_n; \varepsilon)$ olsun. Kısım 7.2'deki gibi, her $i$ için $f_i(y) = 0$ olan bir $y \ne 0$ vardır, dolayısıyla her $t \in \mathbb{R}$ için $x_0 + t y \in U$ olur. $t \mapsto \lVert x_0 + t y \rVert$ fonksiyonu süreklidir, $t = 0$'da $1$'den küçüktür ve en az $t \lVert y \rVert - \lVert x_0 \rVert$'dir. Demek ki bir $t > 0$ için $1$ değerini alır ve $x_0 + t y \in U \cap S$ olur. Buradan, $x_0$'ın her zayıf komşuluğunun $S$ ile kesiştiği ve $S$'nin zayıf kapanışının $\overline{B}_X$ olduğu çıkar. $B_X$ zayıf açık olsaydı, $0$'ın $S$ ile kesişmeyen zayıf bir komşuluğu olurdu.
2. $\lVert x + t e_n \rVert^2 = \lVert x \rVert^2 + 2 t x_n + t^2$'dir, dolayısıyla $t_n = -x_n + \sqrt{x_n^2 + 1 - \lVert x \rVert^2}$ pozitif bir köktür. $x_n \to 0$ olduğundan $t_n \to \sqrt{1 - \lVert x \rVert^2}$ olur ve $(t_n)$ sınırlıdır. $y \in \ell^2$ için $\langle t_n e_n, y \rangle = t_n y_n \to 0$ olur. Demek ki $x + t_n e_n \rightharpoonup x$'tir.
3. Schur teoremi gereğince $x_n \to x$ normda yakınsar, dolayısıyla $\lVert x \rVert = \lim_n \lVert x_n \rVert = 1$ olur. $\ell^1$ içinde, $S$'deki dizilerin zayıf limitleri $S$'dedir, ama $S$'nin zayıf kapanışı yuvarın tamamıdır. Demek ki bir kümenin zayıf kapanışı, dizilerinin zayıf limitlerinin kümesinden büyük olabilir. Onu betimlemek için ağlar gerekir.
:::

::: solution exr:wtop-direct-nearest
1. $\lVert (1, t) \rVert_\infty = \max(1, |t|) \ge 1$'dir ve eşitlik, ancak ve ancak $|t| \le 1$ ise geçerlidir. Demek ki $|t| \le 1$ olan her $(1, t)$ noktası $0$'a en yakındır.
2. $g(f) = \int_0^1 t f(t) \, dt$ olsun; bu, $L^1[0, 1]$ üzerinde $|g(f)| \le \lVert f \rVert_1$ olan sınırlı bir fonksiyoneldir. O zaman $A = \{ g = 1 \}$ kapalı ve dışbükeydir. $f \in A$ ise $1 = g(f) \le \int_0^1 t |f(t)| \, dt \le \lVert f \rVert_1$ olur. İkinci adımda eşitlik $\int_0^1 (1 - t) |f(t)| \, dt = 0$ olmasını gerektirir, dolayısıyla hemen her yerde $f = 0$ olur; bu, $f \in A$ için yanlıştır. Demek ki $A$'nın her noktasının normu $1$'den büyüktür. $a_m = (1 - \frac{1}{2m})^{-1}$ ile $f_m = a_m m \mathbb{1}_{[1 - 1/m, 1]}$ olsun. O zaman $g(f_m) = a_m (1 - \frac{1}{2m}) = 1$ ve $\lVert f_m \rVert_1 = a_m \to 1$ olur. Demek ki uzaklık $1$'dir.
3. $\ell^1$ üzerinde $g(x) = \sum_k (1 - 2^{-k}) x_k$ olsun. $g(x) = 1$ ise, $x \ne 0$ olduğundan $1 \le \sum_k (1 - 2^{-k}) |x_k| < \lVert x \rVert_1$ olur. $e_k / (1 - 2^{-k})$ noktaları $A$'dadır ve normları $1$'e yakınsar. Demek ki uzaklık $1$'dir ve ona ulaşılmaz. Ne $L^1[0, 1]$ ne de $\ell^1$ refleksiftir ve @prop:wtop-direct-method uygulanmaz.
:::

::: solution exr:wtop-mazur
1. $C_n = \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$ olsun. Dışbükeydir ve normda kapalıdır, dolayısıyla 1. madde gereğince zayıf kapalıdır. $x \notin C_n$ ise $C_n$'nin tümleyeni $x$'in zayıf bir komşuluğudur, dolayısıyla yeterince büyük bütün $m$ için $x_m$'yi içerir; bu yanlıştır. Demek ki $x \in C_n$ olur ve $\lVert y_n - x \rVert < \frac1n$ olan bir $y_n \in \operatorname{conv} \{ x_n, x_{n+1}, \ldots \}$ vardır.
2. $|u_n| \le M$ olsun. @thm:rmk-dual gereğince her $f \in C[0, 1]^*$, bir $\nu = \nu^+ - \nu^-$ işaretli Radon ölçüsü için $f(u) = \int u \, d\nu$'dür. $M$ sabiti sonlu $\nu^\pm$ ölçülerine göre integrallenebilirdir, dolayısıyla baskın yakınsaklık $\int u_n \, d\nu^\pm \to 0$ verir. Demek ki $f(u_n) \to 0$ olur.
3. $u_n$ çadırları $[\frac{1}{n+1}, \frac1n]$ dışında $0$'dır ve bu aralıklar yalnızca uçlarında kesişir; orada çadırlar $0$'dır. Demek ki $y_n = \frac1n (u_n + u_{n+1} + \dots + u_{2n-1})$ için $\lVert y_n \rVert_\infty = \frac1n \to 0$ olur. 2\. madde gereğince $u_n \rightharpoonup 0$'dır ve $y_n$, $u_n, u_{n+1}, \ldots$'nin bir dışbükey bileşimidir.
4. Her $\{ \varphi \le c \}$ kümesi dışbükeydir ve normda kapalıdır, dolayısıyla @thm:wtop-mazur gereğince zayıf kapalıdır. $x_n \rightharpoonup x$ olsun ve bir $c \in \mathbb{R}$ için $\varphi(x) > c > \liminf_n \varphi(x_n)$ olduğunu varsayın. Sonsuz çoklukta $x_n$, $\{ \varphi \le c \}$ kümesindedir ve bunlar $x$'e zayıf yakınsayan bir alt dizi oluşturur, dolayısıyla $\varphi(x) \le c$ olur; bu yanlıştır. $\varphi(x) = \sum_k k x_k^2$ için her $\varphi_N(x) = \sum_{k \le N} k x_k^2$ kısmi toplamı dışbükey ve süreklidir ve terimler en az $0$ olduğundan $\varphi = \sup_N \varphi_N$'dir. Demek ki $\varphi$ dışbükeydir ve $\{ \varphi \le c \} = \bigcap_N \{ \varphi_N \le c \}$ kapalıdır. $e_n / \sqrt{n}$ noktaları normda $0$'a yakınsar ve her $n$ için $\varphi(e_n / \sqrt{n}) = 1$'dir, oysa $\varphi(0) = 0$'dır. Demek ki $\varphi$, $0$'da sürekli değildir ve @cor:wtop-lower-semicontinuous uygulanmaz. $x_n \rightharpoonup x$ ve $\varphi(x_n) \le C$ ise $\varphi(x) \le \liminf_n \varphi(x_n) \le C$ olur.
:::

::: solution exr:wtop-polar-compact
1. $f \in U^\circ$ olsun. $\lVert x \rVert < r$ ise $x \in U$ ve $|f(x)| \le 1$ olur. Demek ki $\lVert f \rVert \le 1/r$'dir. Kısım 7.4'teki gibi, $U^\circ$ zayıf-yıldız kapalıdır. @thm:wtop-alaoglu gereğince zayıf-yıldız kompakt olan $\frac1r \overline{B}_{X^*}$'ın zayıf-yıldız kapalı bir alt kümesidir, dolayısıyla zayıf-yıldız kompakttır.
2. Her $x$ için $f \mapsto f(x)$ dönüşümü kompakt $C$ kümesi üzerinde zayıf-yıldız süreklidir, dolayısıyla $\sup_{f \in C} |f(x)| < \infty$ olur. @thm:baire-uniform-boundedness gereğince $\sup_{f \in C} \lVert f \rVert < \infty$'dur.
3. $M$, $x_1, \dots, x_n$'nin gerdiği uzay olsun. Sonlu boyutludur, dolayısıyla kapalıdır (@cor:nsp-finite-dim) ve $M \ne X$'tir. $x \notin M$ alın. @cor:hahn-closed-convex gereğince $\sup_M f < f(x)$ olan bir $f \in X^*$ vardır. $M$ bir alt uzay olduğundan $M$ üzerinde $f = 0$'dır. Demek ki her $t \in \mathbb{R}$ için $t f$, $\{ x_1, \dots, x_n \}$'nin kutupsal kümesindedir. Zayıf-yıldız sürekli $g \mapsto g(x)$ dönüşümü kutupsal küme üzerinde $t f(x)$ değerlerini alır ve bunlar sınırlı değildir. Demek ki kutupsal küme zayıf-yıldız kompakt değildir.
4. $X^*$ bir Banach uzayıdır (@prop:bop-dual-complete). $X^*$'a uygulanan @thm:wtop-reflexive-ball gereğince $X^*$'ın yuvarı, ancak ve ancak $X^*$ refleksif ise zayıf kompakttır. @thm:refl-dual-reflexive gereğince bu, ancak ve ancak $X$ refleksif ise geçerlidir.
:::

::: solution exr:wtop-sequential
1. Serinin her terimi en çok $2^{-k} \cdot 2$'dir, dolayısıyla $d$ sonludur. Simetriktir ve terim terim üçgen eşitsizliğini sağlar. $d(f, g) = 0$ ise $x_k$'lerin $\overline{B}_X$ içindeki yoğun kümesi üzerinde $f = g$'dir, dolayısıyla süreklilikten $\overline{B}_X$ üzerinde ve doğrusallıktan $X$ üzerinde $f = g$ olur.
2. $g$'yi sabitleyin. Her $\sum_{k \le N} 2^{-k} |f(x_k) - g(x_k)|$ sonlu toplamı $f$'ye göre zayıf-yıldız süreklidir ve serinin geri kalanı en çok $2^{1-N}$'dir. Demek ki $f \mapsto d(f, g)$, zayıf-yıldız sürekli fonksiyonların düzgün bir limitidir ve zayıf-yıldız süreklidir. Demek ki $d$'nin her yuvarı zayıf-yıldız açıktır ve özdeşlik dönüşümü süreklidir. Tanım kümesi @thm:wtop-alaoglu gereğince kompakttır ve değer kümesi, Hausdorff olan bir metrik uzaydır. @thm:tcpt-homeomorphism gereğince bir homeomorfizmadır.
3. Sınırlı bir dizi bir $r \overline{B}_{X^*}$ içindedir ve bu küme, $\overline{B}_{X^*}$'ın $f \mapsto r f$ zayıf-yıldız homeomorfizması altındaki görüntüsüdür. Demek ki dizi kompakt bir metrik uzaydadır ve @thm:cpt-sequential-equivalence yakınsak bir alt dizi verir.
:::

::: solution exr:wtop-minkowski
1. $n = 1$ durumu, iki ucunun örtüsü olan bir doğru parçasıdır. $n \ge 2$ ve $p \in A$ olsun. $p$, $A$'nın sınırında ise $q_j \to p$ olan $q_j \notin A$ alın. @thm:hahn-separation-strict gereğince, normu $1$ olan ve $\psi_j(q_j) > \max_A \psi_j$ koşulunu sağlayan doğrusal $\psi_j$'ler vardır. $(\psi_j)$'nin bir alt dizisi normu $1$ olan bir $\psi$'ye yakınsar ve $\psi(p) \ge \max_A \psi$ olur. $A_\psi$ yüzü kompakt ve dışbükeydir ve $\mathbb{R}^{n-1}$'in bir kopyası olan $\{ \psi = \psi(p) \}$ hiperdüzleminin içindedir. Tümevarımla $p \in \operatorname{conv}(\operatorname{ext} A_\psi)$ olur ve @thm:wtop-krein-milman ispatının 3. adımındaki gibi $\operatorname{ext} A_\psi \subseteq \operatorname{ext} A$'dır. $p$ bir iç nokta ise, $p$'den geçen bir doğru $A$ ile, iki $a$, $b$ ucu sınır noktaları olan bir doğru parçasında kesişir ve $p \in \operatorname{conv} \{ a, b \}$ olur. $a$ ve $b$'nin her biri uç noktaların bir dışbükey bileşimidir.
2. $(0, 0, \pm 1)$ noktaları ve çemberin $0$'dan farklı noktaları uç noktalardır. Çemberin bir $c$ noktası için, $c \ne 0$ olduğunda, $\psi(x, y, z) = (c_1 - 1) x + c_2 y$ fonksiyoneli $A$ üzerindeki maksimumuna yalnızca $c$'de ulaşır. Ama $0$, $(0, 0, 1)$ ile $(0, 0, -1)$'in orta noktasıdır, dolayısıyla bir uç nokta değildir ve çemberin noktalarının bir limitidir.
3. $E$, @thm:wtop-krein-milman ispatındaki gibi, topolojisiyle uzay olsun ve $u \in \operatorname{ext} A \setminus F$ olsun. Kısım 7.2 ve 7.4'ün temel kümeleri, $<$ yerine $\le$ ile, $0$'ın kapalı dışbükey komşuluklarıdır. $F$ kapalı olduğundan bunlardan biri, $V$, $(u + V) \cap F = \emptyset$ koşulunu sağlar ve $V = -V$'dir. O zaman $u \notin F + V$ olur: $x \in F$ ve $v \in V$ olmak üzere $u = x + v$ ise $x = u - v \in u + V$ olur. $F$ kümesi kompakttır, dolayısıyla $x_i \in F$, $i = 1, \dots, m$ olmak üzere sonlu sayıda $x_i + V$ kümesinin birleşiminin içindedir. $A_i$, $\operatorname{conv}(F \cap (x_i + V))$'nin kapanışı olsun. Dışbükey ve kompakttır ve $x_i + V$ kapalı ve dışbükey olduğundan $A_i \subseteq A \cap (x_i + V)$ olur. $A_1 \cup \dots \cup A_m$'nin dışbükey örtüsü, $a_i \in A_i$, $t_i \ge 0$ ve $\sum_i t_i = 1$ olan $(a_1, \dots, a_m, t_1, \dots, t_m)$ noktalarının kompakt kümesinin, $\sum_i t_i a_i$'ye giden sürekli dönüşüm altındaki görüntüsüdür. Demek ki kompakttır ve kapalıdır. Dışbükeydir, $F$'yi içerir ve $A$'nın içindedir, dolayısıyla $A$'dır. Buradan, $a_i \in A_i$ olmak üzere $u = \sum_i t_i a_i$ çıkar. $u$ bir uç nokta olduğundan, $t_i > 0$ olan $i$'lerin sayısı üzerinde tümevarımla, bu $i$'lerin her biri için $u = a_i$ olur. Demek ki $u \in A_i \subseteq x_i + V \subseteq F + V$ olur; bu yanlıştır.
:::

::: solution exr:wtop-not-metrizable
1. $Q x = (f_1(x), \dots, f_n(x))$ olsun. $Q$'nun çekirdeği $f$'nin çekirdeğinin içindedir, dolayısıyla $Q(X) \subseteq \mathbb{R}^n$ üzerinde doğrusal bir $g$ için $f = g \circ Q$ olur. $g$'yi $\mathbb{R}^n$'ye doğrusal olarak genişletin; böylece $g(y) = \sum_i c_i y_i$ ve $f = \sum_i c_i f_i$ olur.
2. $f \in X^*$ olsun. $\{ |f| < 1 \}$ kümesi $0$'ın zayıf bir komşuluğudur, dolayısıyla $0$ çevresinde $\frac1m$ yarıçaplı bir yuvarı ve onun içindeki $U_m = U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$ temel kümesini içerir. Her $i$ için $f_{m, i}(x) = 0$ ise her $t \in \mathbb{R}$ için $t x \in U_m$'dir, dolayısıyla her $t$ için $|t f(x)| < 1$ ve $f(x) = 0$ olur. 1\. madde gereğince $f$, $f_{m, i}$'lerin bir doğrusal bileşimidir.
3. Demek ki $X^*$, $f_{m, 1}, \dots, f_{m, k_m}$'nin gerdiği $F_m$ uzaylarının birleşimidir. Her $F_m$ kapalıdır (@cor:nsp-finite-dim) ve $X^*$ tamdır (@prop:bop-dual-complete). @thm:baire-category gereğince bir $F_m$ bir yuvar içerir ve yuvar içeren bir alt uzay uzayın tamamıdır. Demek ki $X^*$'ın sonlu bir $d$ boyutu vardır. $g_1, \dots, g_d$ bir taban ise $x \mapsto (g_1(x), \dots, g_d(x))$ dönüşümü @cor:hahn-separates-points gereğince birebirdir, dolayısıyla $X$'in boyutu en çok $d$'dir. Bu, varsayımla çelişir.
:::

::: solution exr:wtop-alaoglu-1940
1. @prop:fil-image-ultrafilter gereğince $\mathcal{U}$'nun görüntüsü, kompakt $I_x = [-\lVert x \rVert, \lVert x \rVert]$ aralığı üzerinde bir ultrafiltredir. @thm:fil-compact-ultrafilters gereğince yakınsar ve $I_x$ Hausdorff olduğundan limiti tektir.
2. $z = x, y, x + y$ için $\{ g : |g(z) - f(z)| < \varepsilon \}$ kümelerinin her biri 1. madde gereğince $\mathcal{U}$'dadır. Kesişimleri $\mathcal{U}$'dadır, dolayısıyla bir $g$ içerir. $g$ doğrusal olduğundan $|f(x + y) - f(x) - f(y)| < 3 \varepsilon$ olur. Demek ki $f$ toplamsaldır ve aynı biçimde $f(t x) = t f(x)$'tir. Ayrıca $f(x) \in I_x$ olduğundan $|f(x)| \le \lVert x \rVert$'tir.
3. Bir $V(f; x_1, \dots, x_n; \varepsilon)$ temel kümesi $\mathcal{U}$'nun $n$ kümesinin kesişimidir, dolayısıyla $\mathcal{U}$'dadır. Demek ki $\mathcal{U}$, $f$'ye yakınsar. $\overline{B}_{X^*}$ üzerindeki her ultrafiltre yakınsar ve $\overline{B}_{X^*}$, @thm:fil-compact-ultrafilters gereğince kompakttır. İspat, Tychonoff teoreminin yerine ultrafiltreler kullanır. İkisi de seçim aksiyomuna dayanır.
:::

::: solution exr:wtop-de-branges-1959
1. @thm:wtop-de-branges ispatındaki gibi $|\mu|(K) = 1$'dir ve $\lVert h \rVert_\infty \le 1$ olan her $h \in \mathcal{A}$ için $|\mu|$ ölçüsü $\{ h \ne r_h \}$ üzerinde $0$'dır. O ispatın $P$ kümesi için $|\mu|(K \setminus P) = 0$ olur ve $h$'nin bir katının normu en çok $1$ olduğundan her $h \in \mathcal{A}$, $P$ üzerinde sabittir. Demek ki hiçbir $h \in \mathcal{A}$, $P$'nin iki noktasını ayırmaz ve $u$, $P$ üzerinde bir $b$ değeriyle sabittir. O zaman $1 \in \mathcal{A}$ olduğundan $\int u \, d\mu = b \, \mu(P) = b \int 1 \, d\mu = 0$ olur.
2. $\nu \mapsto \int u \, d\nu$ dönüşümü $C(K)^*$ üzerinde doğrusal ve zayıf-yıldız süreklidir. 1\. madde gereğince $\operatorname{ext} W$ üzerinde $0$'dır, dolayısıyla $\operatorname{conv}(\operatorname{ext} W)$ üzerinde ve onun, @thm:wtop-krein-milman gereğince $W$ olan zayıf-yıldız kapanışı üzerinde $0$'dır.
3. $u \notin \overline{\mathcal{A}}$ ise @thm:wtop-de-branges ispatı $\int u \, d\nu \ne 0$ olan bir $\nu \in W$ noktası verir; bu, 2. maddeye aykırıdır. Demek ki $\overline{\mathcal{A}}$, her $\{ s : h(s) = h(t) \text{ şu fonksiyonların her biri için: } h \in \mathcal{A} \}$ kümesi üzerinde sabit olan bütün $u \in C(K)$'ların kümesidir. Böyle fonksiyonların düzgün bir limiti yine böyle bir fonksiyondur, dolayısıyla bu küme tam olarak kapanıştır. $\mathcal{A}$ noktaları ayırıyorsa bu kümeler tek noktalardır ve $\overline{\mathcal{A}} = C(K)$ olur.
:::

::: solution exr:wtop-empirical-compute
1. Program, @eq:wtop-geometric sınırları parantez içinde olmak üzere, şu değerleri verir.

| $n$ | $c_1$ | $c_2$ | $c_3$ | $c_4$ | $c_5$ |
| --- | --- | --- | --- | --- | --- |
| $10^2$ | $0.01006$ $(0.01037)$ | $0.00923$ $(0.01948)$ | $0.01066$ $(0.01448)$ | $0.00944$ $(0.01135)$ | $0.01477$ $(0.04516)$ |
| $10^3$ | $0.00052$ $(0.00104)$ | $0.00058$ $(0.00195)$ | $0.00041$ $(0.00145)$ | $0.00041$ $(0.00114)$ | $0.00095$ $(0.00452)$ |
| $10^4$ | $0.00003$ $(0.00010)$ | $-0.00003$ $(0.00019)$ | $0.00012$ $(0.00014)$ | $0.00011$ $(0.00011)$ | $-0.00013$ $(0.00045)$ |

Her değer sınırının içindedir ve sınırlar $1/n$ gibi azalır.
2. $[0, 1]$'in uçlarını bir çember olacak biçimde yapıştırın. @prop:wtop-sequential gereğince ampirik ölçülerin her alt dizisinin, bir $\mu$ olasılık ölçüsüne zayıf-yıldız yakınsayan bir alt dizisi vardır. $\mu$'ye göre $\cos(2 \pi k x)$ ve $\sin(2 \pi k x)$ integralleri, $\lambda$ Lebesgue ölçüsündeki gibi, $k \ge 1$ için $0$'dır. Trigonometrik polinomlar, sabitleri içeren ve çemberin noktalarını ayıran bir cebir oluşturur, dolayısıyla @thm:sw-stone-weierstrass gereğince çember üzerindeki sürekli fonksiyonlar içinde yoğundur. Demek ki $\mu = \lambda$'dır. Her alt dizinin $\lambda$'ya yakınsayan bir alt dizisi vardır, dolayısıyla dizinin tamamı @prop:wtop-sequential önermesinin metriğinde $\lambda$'ya yakınsar.
3. Yörünge, periyodu $5$ olan $0, \frac25, \frac45, \frac15, \frac35$'tir. Kesin değerler $c_1 = c_2 = c_3 = c_4 = 0$ ve $c_5 = 1$'dir, çünkü $k = 1, \dots, 4$ için $e^{2 \pi i k x_j}$ noktaları birimin beşinci köklerini birer kez dolaşır. Program $c_1$ ve $c_2$ için $0.00000$, yuvarlamanın çok küçük negatif bir değer bıraktığı $c_3$ ve $c_4$ için $-0.00000$ ve $c_5$ için $1.00000$ yazar. Ampirik ölçüler $\frac15 (\delta_0 + \delta_{1/5} + \delta_{2/5} + \delta_{3/5} + \delta_{4/5})$ ölçüsüne yakınsar.
:::

::: solution exr:wtop-lean
```lean
import Mathlib.Analysis.Normed.Module.WeakDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example : IsCompact (WeakDual.toStrongDual ⁻¹' Metric.closedBall (0 : StrongDual ℝ E) 1) :=
  WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1
```

`WeakDual ℝ E`, zayıf-yıldız topolojisiyle dualdir ve `WeakDual.toStrongDual`, normla duale özdeşlik dönüşümüdür. Demek ki küme, zayıf-yıldız topolojisinde görülen, dualin kapalı birim yuvarıdır. Mathlib teoremi, Kısım 7.5'teki gibi, Tychonoff teoremiyle ispatlar.
:::
