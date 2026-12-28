---
title: "İlk uygulamalar"
source: content/G5-algebraic-topology/02-fundamental-group/06-fgrp-applications.md
source_hash: "58e3ed37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi_1(S^1) \cong \mathbb{Z}$ grubu ve indüklenmiş homomorfizmaların kuralları, birkaç eski soruyu şimdiden karara bağlar. Bu kısım, diskin sınırı üzerine retraksiyonu olmadığını, düzlemde Brouwer'in sabit nokta teoremini ve cebirin temel teoremini ispatlar. $n \ge 2$ için $S^n$ kürelerinin basit bağlantılı olduğunu gösterir; bu, düzlemi uzaydan ayırır. Ayrıca $S^2$ için Borsuk-Ulam teoremini ispatlar.

## Retraksiyon yoktur

::: corollary cor:fgrp-no-retraction (Diskin retraksiyonu yoktur)
$D^2$'nin $S^1$ sınır çemberi üzerine bir retraksiyonu yoktur.
:::

::: proof
$i \colon S^1 \to D^2$ içerme dönüşümü olsun ve $r \colon D^2 \to S^1$'in bir retraksiyon olduğunu varsayın. O zaman @sec:fgrp-functor gereğince $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$ üzerinde $r_* i_* = \mathrm{id}$ olur. Ama $i_*$, @ex:fgrp-convex gereğince aşikâr olan $\pi_1(D^2, (1, 0))$'a gider. Demek ki $r_* i_*$ aşikârdır, oysa $\mathbb{Z}$ aşikâr grup değildir.
:::

::: lean cor:fgrp-no-retraction
:::

Bu, önceki ciltlerin üç iddiasını karara bağlar. G1, Tietze teoreminden (@thm:ury-tietze) sonra, $S^1$'in birim dönüşümünün $D^2$'den $S^1$ üzerine bir dönüşüme genişletilemediğini belirtir. F6, $S^1 \to D^2$ içerme dönüşümünün $\mathsf{Top}$'un parçalanmayan bir monomorfizması olduğunu belirtir. Bölüm 1, $S^1$'in $D^2$'nin bir retraktı olmadığını belirtir. @prop:htpy-nullhomotopic-extends gereğince $S^1$'in birim dönüşümü sıfıra homotop değildir; bunu @thm:fgrp-circle de vermişti.

## Sabit noktalar

::: theorem thm:fgrp-brouwer (Düzlemde Brouwer sabit nokta teoremi) {lean="none: the proof needs the retraction of the disc onto its boundary along rays, and it is long"}
Her $g \colon D^2 \to D^2$ dönüşümünün bir sabit noktası, yani $g(x) = x$ olan bir $x$ noktası vardır.
:::

::: proof
Her $x$ için $g(x) \ne x$ olduğunu varsayın. $x \in D^2$ için $u(x) = (x - g(x)) / |x - g(x)|$ olsun ve $r(x)$, $g(x)$'ten çıkıp $x$'ten geçen ışının diskten çıktığı nokta olsun (@fig:fgrp-brouwer). Yani $r(x) = x + \lambda u(x)$'tir; burada $\lambda \ge 0$, $|x + \lambda u(x)|^2 = 1$ denklemini, yani $\lambda^2 + 2 \lambda \, x \cdot u(x) + |x|^2 - 1 = 0$ denklemini sağlar. $|x| \le 1$ olduğundan bu ikinci dereceden denklemin şu kökü vardır:
$$ \lambda(x) = -x \cdot u(x) + \sqrt{(x \cdot u(x))^2 + 1 - |x|^2} \ \ge 0 , $$
bu kök $x$'e sürekli bağlıdır. Demek ki $r \colon D^2 \to S^1$ süreklidir. $|x| = 1$ olsun. O zaman $|g(x)| \le 1$ olduğundan $x \cdot (x - g(x)) = 1 - x \cdot g(x) \ge 0$ olur, dolayısıyla $x \cdot u(x) \ge 0$ ve $\lambda(x) = 0$ olur. Böylece $S^1$ üzerinde $r(x) = x$ olur ve $r$ bir retraksiyondur; bu, @cor:fgrp-no-retraction ile çelişir.
:::

::: figure fig:fgrp-brouwer {fig=g5-fgrp-brouwer width=0.6}
Diskin sabit noktası olmayan bir $g$ dönüşümünden kurulan retraksiyon. $g(x)$'ten çıkıp $x$'ten geçen ışın, sınır çemberiyle $r(x)$'te kesişir. Çember üzerindeki bir $y$ noktası kendi görüntüsü $r(y)$'dir, bu yüzden $r$, diskin çember üzerine bir retraksiyonu olurdu.
:::

Teorem, $D^2$'ye homeomorf olan her uzay için geçerlidir. $Q = [-1, 1]^2$ karesi için $\mu(x) = \max(|x_1|, |x_2|)$ yazın ve $\varphi(0) = 0$ olmak üzere $x \ne 0$ için $\varphi(x) = (|x| / \mu(x)) \, x$ alın. O zaman $\varphi$, $D^2$'yi $Q$ üzerine gönderir ve tersi $\psi(y) = (\mu(y) / |y|) \, y$'dir. $|\varphi(x)| \le \sqrt{2} \, |x|$ ve $|\psi(y)| \le |y|$ olduğundan iki dönüşüm de $0$'da süreklidir. Bir $g \colon Q \to Q$ dönüşümü için, $D^2$'nin $\psi \circ g \circ \varphi$ dönüşümünün bir $x$ sabit noktası vardır ve o zaman $\varphi(x)$, $g$'nin bir sabit noktasıdır. Bir fincan kahveyi karıştırın ve durulmasını bekleyin: yüzeyin her noktası sürekli biçimde yüzeyin bir noktasına gidiyorsa, bir nokta eski yerindedir. $1$ boyutta bir $g \colon [0, 1] \to [0, 1]$ dönüşümünün, $0$'da $\ge 0$ ve $1$'de $\le 0$ olan $g(x) - x$'e uygulanan ara değer teoremi gereğince bir sabit noktası vardır. Bölüm 7, teoremi $D^n$ için homolojiyle ispatlar.

Bir retrakt için homeomorfizma gerekmez. $C \subseteq \mathbb{R}^2$ kompakt, dışbükey ve boş olmayan bir küme olsun. $C$ kompakt olduğundan her $x \in \mathbb{R}^2$'nin $C$'de bir $\nu(x)$ en yakın noktası vardır. Bu nokta tektir: $C$'deki $y \ne y'$ noktalarının ikisi de $x$'ten en küçük $d$ uzaklığındaysa, $m$ orta noktaları $C$'dedir ve $|x - m|^2 = d^2 - \frac14 |y - y'|^2 < d^2$ olur. Her $k \in C$ için $(x - \nu(x)) \cdot (k - \nu(x)) \le 0$ olur, çünkü öyle olmasaydı $C$'nin küçük $t > 0$ için $\nu(x) + t (k - \nu(x))$ noktaları $x$'e daha yakın olurdu. Bunu $x$'e $k = \nu(y)$ ile ve $y$'ye $k = \nu(x)$ ile uygulayın ve iki sonucu toplayın. Bu, $|\nu(x) - \nu(y)|^2 \le (x - y) \cdot (\nu(x) - \nu(y)) \le |x - y| \, |\nu(x) - \nu(y)|$ verir, dolayısıyla $|\nu(x) - \nu(y)| \le |x - y|$ olur ve $\nu$ süreklidir. Şimdi $g \colon C \to C$ bir dönüşüm olsun ve $D$, $C$'yi içeren kapalı bir disk olsun. $D$, $D^2$'ye homeomorf olduğundan $g \circ \nu \colon D \to D$ dönüşümünün teorem gereğince bir $x$ sabit noktası vardır. $x = g(\nu(x))$ noktası $C$'dedir, bu yüzden $\nu(x) = x$ ve $g(x) = x$ olur. Demek ki düzlemdeki kompakt dışbükey bir kümenin kendisine giden her dönüşümünün bir sabit noktası vardır.

::: example ex:fgrp-positive-matrix (Pozitif bir özvektör)
$M$, elemanları pozitif olan $3 \times 3$ bir matris olsun. $\Delta = \{ x \in \mathbb{R}^3 : x_1, x_2, x_3 \ge 0, \ x_1 + x_2 + x_3 = 1 \}$ üçgeni kompakt ve dışbükeydir ve $\mathbb{R}^2$'nin bir kopyası olan bir düzlemde yer alır. $x \in \Delta$ için $M x$ vektörünün bileşenleri pozitiftir. Demek ki $g(x) = M x / ((M x)_1 + (M x)_2 + (M x)_3)$, $\Delta$'dan $\Delta$'ya bir dönüşümdür ve bir $x$ sabit noktası vardır. O zaman $\kappa = (M x)_1 + (M x)_2 + (M x)_3 > 0$ ile $M x = \kappa x$ olur ve $x = M x / \kappa$'nın bileşenleri pozitiftir. Demek ki $M$'nin, bileşenlerinin hepsi pozitif olan bir özvektörle birlikte pozitif bir özdeğeri vardır. Bu, Perron ve Frobenius teoreminin bir parçasıdır; A2 bu teoremi $n \times n$ matrisler için doğrusal cebirle ispatlar (@thm:man-perron-frobenius).
:::

::: example ex:fgrp-vector-field (Dışarıyı gösteren bir vektör alanı)
$v \colon D^2 \to \mathbb{R}^2$, her $x \in S^1$ için $x \cdot v(x) > 0$ olan bir dönüşüm olsun; yani $v$ sınırda dışarıyı göstersin. O zaman bir $x \in D^2$ için $v(x) = 0$ olur. Öyle olmadığını varsayın. O zaman $u = v / |v|$, $D^2$'yi $S^1$'e gönderir. Bu yüzden $S^1$'e kısıtlaması $D^2$'ye genişler ve @prop:htpy-nullhomotopic-extends gereğince sıfıra homotoptur. $x \in S^1$ ve $t \in I$ için $x \cdot ((1 - t) x + t u(x)) = (1 - t) + t \, x \cdot u(x) > 0$ olur, dolayısıyla $(1 - t) x + t u(x) \ne 0$ olur. Böylece
$$ H(x, t) = \frac{(1 - t) x + t u(x)}{|(1 - t) x + t u(x)|} $$
$S^1$ üzerinde birim dönüşümden $u$'ya bir homotopidir. Demek ki $S^1$'in birim dönüşümü sıfıra homotoptur, oysa @thm:fgrp-circle bunu dışlar. $v$ içeriyi gösterdiğinde de, $-v$'ye uygulanarak, aynısı geçerlidir. Bölüm 8, kürelerin dönüşümlerinin derecesiyle, boyutu çift sayı olan bir küre üzerinde sıfırdan farklı teğet vektörlerden oluşan bir alan olmadığını ispatlar.
:::

## Cebirin temel teoremi

::: corollary cor:fgrp-algebra (Cebirin temel teoremi)
Karmaşık katsayılı ve $n \ge 1$ olan her $g(z) = z^n + c_{n-1} z^{n-1} + \dots + c_1 z + c_0$ polinomunun $\mathbb{C}$'de bir kökü vardır.
:::

::: proof
$g$'nin kökü olmadığını varsayın. $\rho \ge 0$ için $\gamma_\rho(s) = g(\rho e^{2\pi i s})$ olsun; bu, $\mathbb{C} \setminus \{ 0 \}$'da bir ilmektir. $R > 1$ ve $R > |c_0| + \dots + |c_{n-1}|$ olsun. $(s, t) \mapsto \gamma_{tR}(s) / |\gamma_{tR}(s)|$ dönüşümü @lem:fgrp-degree-homotopy lemmasının koşulunu sağlar. $\gamma_0$ sabit olduğundan $\deg \gamma_R = \deg \gamma_0 = 0$ olur. Şimdi $t \in I$ için $g_t(z) = z^n + t (c_{n-1} z^{n-1} + \dots + c_0)$ alın. $|z| = R$ için şu geçerlidir:
$$ |c_{n-1} z^{n-1} + \dots + c_0| \le (|c_{n-1}| + \dots + |c_0|) R^{n-1} < R^n = |z^n| , $$
dolayısıyla $g_t$'nin $|z| = R$ çemberi üzerinde kökü yoktur. Yine @lem:fgrp-degree-homotopy gereğince $\gamma_R = g_1(R e^{2\pi i s})$ ilmeğinin derecesi, $g_0(R e^{2\pi i s}) = R^n e^{2\pi i n s}$ ilmeğinin derecesidir ve bu $\deg \omega_n = n$'dir. Demek ki $n = 0$ olur, bu bir çelişkidir.
:::

::: lean cor:fgrp-algebra
:::

İspat, büyük bir çemberin görüntüsünün $0$ etrafında kaç kez dolandığını sayar. S23 teoremi aynı yoldan açıklar ama adımların hepsini ispatlamaz (@thm:fta-fundamental). N5 onu Liouville teoremiyle ispatlar.

## Küreler ve uzayın boyutu

::: proposition prop:fgrp-sphere (Küreler basit bağlantılıdır) {lean="none: this library has not stated it yet"}
$n \ge 2$ için $S^n$ küresi basit bağlantılıdır.
:::

İspat @exr:fgrp-sphere alıştırmasıdır. $S^n$'nin bir $N$ noktasından geçmeyen bir ilmek $S^n \setminus \{ N \}$ içindedir; bu uzay, @prop:tcpt-sphere ispatındaki stereografik izdüşümle $\mathbb{R}^n$'ye homeomorftur. Bu yüzden ilmek @ex:fgrp-convex gereğince bir sabite yol homotoptur. Ama $S^2$'nin her noktasından geçen ilmekler, yani burada kurmadığımız uzay dolduran eğriler vardır. Demek ki ilmek önce bir noktadan uzağa itilmelidir. @thm:cpt-lebesgue-number ile $I$'yı, her biri açık bir yarım küreye giden parçalara bölün. Bir yarım kürede her parçanın yerine, uçları aynı olan büyük çember yayını koyun. Yarım kürenin bir teğet düzleme merkezî izdüşümü bu yayları doğru parçalarına gönderir, dolayısıyla her değiştirme bir yol homotopisidir. Yeni ilmek sonlu sayıda büyük çember üzerindedir. $n \ge 2$ için bunlar $S^n$'yi örtmez, bu yüzden yeni ilmek bir noktadan geçmez (@fig:fgrp-sphere-loop). Önermeyle birlikte $S^2$ küresinin, simidin ve çemberin grupları $1$, $\mathbb{Z}^2$ ve $\mathbb{Z}$ olur. Dolayısıyla @thm:fgrp-homotopy-invariance gereğince bunlardan hiçbir ikisi homotopi denk değildir.

::: figure fig:fgrp-sphere-loop {fig=g5-fgrp-sphere-loop width=0.85}
$S^2$ üzerinde, bir noktadan uzağa itilen bir ilmek. (a) $x_0$'da, $N$ noktasından geçen bir ilmek. (b) Her kısa parçanın yerine bir büyük çember yayı konduktan sonra ilmek. Yeni ilmek $N$'den geçmez ve düzleme homeomorf olan $S^2 \setminus \{ N \}$'de $x_0$'a büzülür.
:::

::: corollary cor:fgrp-plane-not-space (Düzlem uzay değildir) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
$n \ge 3$ için $\mathbb{R}^2$ düzlemi $\mathbb{R}^n$'ye homeomorf değildir.
:::

::: proof
$h \colon \mathbb{R}^2 \to \mathbb{R}^n$ bir homeomorfizma olsun ve $y = h(0)$ alın. O zaman $h$'nin kısıtlaması, $\mathbb{R}^2 \setminus \{ 0 \}$'dan $\mathbb{R}^n \setminus \{ y \}$ üzerine bir homeomorfizmadır. @prop:htpy-punctured-space ve @thm:fgrp-homotopy-invariance gereğince birinci uzayın grubu $\pi_1(S^1) \cong \mathbb{Z}$'dir. İkincinin grubu ise $\pi_1(S^{n-1})$'dir ve $n - 1 \ge 2$ olduğundan bu grup @prop:fgrp-sphere gereğince aşikârdır. @sec:fgrp-functor gereğince homeomorf uzayların grupları izomorftur, dolayısıyla bu olamaz.
:::

Bu, G1'in @prop:tcon-r-r2 önermesinden sonra ve N3'ün @ex:mcon-line-plane örneğinden sonra verdiği sözü tutar: kesim noktaları $\mathbb{R}$'yi $\mathbb{R}^2$'den, delinmiş uzayın temel grubu da $\mathbb{R}^2$'yi $\mathbb{R}^n$'den ayırır. $3 \le m < n$ olmak üzere $\mathbb{R}^m$ ve $\mathbb{R}^n$'den bir nokta çıkarmak iki durumda da basit bağlantılı uzaylar bırakır. Bölüm 7 bunları homolojiyle birbirinden ayırır.

## Küre için Borsuk-Ulam

Her $z$ için $h(-z) = -h(z)$ ise bir $h \colon S^1 \to S^1$ dönüşümüne tek dönüşüm denir.

::: lemma lem:fgrp-odd-degree (Çemberin tek dönüşümleri) {lean="none: the statement uses the degree of a map of the circle, which this library has not defined yet"}
Bir $h \colon S^1 \to S^1$ tek dönüşümünün derecesi tek sayıdır.
:::

::: proof
$\tilde{f}$, $h \circ \omega_1$'in bir yükseltmesi olsun. $s \in [0, \frac12]$ için $\omega_1(s + \frac12) = -\omega_1(s)$ olur, dolayısıyla $p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = -h(\omega_1(s)) = p(\tilde{f}(s) + \frac12)$ olur. Böylece her $s \in [0, \frac12]$ için $\tilde{f}(s + \frac12) - \tilde{f}(s) - \frac12$ bir tam sayıdır. $s$'ye sürekli bağlıdır, bu yüzden @lem:fgrp-unique-lift ispatındaki argüman gereğince bir $k$ sabitidir. O zaman
$$ \deg h = \bigl( \tilde{f}(1) - \tilde{f}(\tfrac12) \bigr) + \bigl( \tilde{f}(\tfrac12) - \tilde{f}(0) \bigr) = (k + \tfrac12) + (k + \tfrac12) = 2k + 1 . $$
:::

::: theorem thm:fgrp-borsuk-ulam-two (Küre için Borsuk-Ulam teoremi) {lean="none: the proof needs that an odd map of the circle has odd degree, which this library has not stated yet"}
Her $f \colon S^2 \to \mathbb{R}^2$ dönüşümü için $f(x) = f(-x)$ olan bir $x$ noktası vardır.
:::

::: proof
Her $x$ için $f(x) \ne f(-x)$ olduğunu varsayın. O zaman $g(x) = (f(x) - f(-x)) / |f(x) - f(-x)|$, $g(-x) = -g(x)$ olan bir $S^2 \to S^1$ dönüşümüdür. $g$'nin, $S^1$'in bir kopyası olan $\{ (x_1, x_2, 0) \}$ ekvatoruna $h$ kısıtlaması tek dönüşümdür, bu yüzden $\deg h$, @lem:fgrp-odd-degree gereğince tek sayıdır. Ama $h$ üst yarım küreye genişler ve $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ izdüşümü üst yarım küreyi $D^2$ üzerine homeomorf olarak gönderir. Demek ki $h$, @prop:htpy-nullhomotopic-extends gereğince sıfıra homotoptur ve derecesi @lem:fgrp-degree-homotopy gereğince $0$'dır. Sıfır çifttir, bu bir çelişkidir.
:::

Yeryüzündeki sıcaklık ve hava basıncı noktaya sürekli bağlı olsun. O zaman $x \mapsto (\text{sıcaklık}, \text{basınç})$ dönüşümü $S^2$'den $\mathbb{R}^2$'ye gider. Bu yüzden sıcaklığı ve basıncı aynı olan iki antipodal nokta vardır. $1$ boyutta aynısı ara değer teoremiyle elde edilir. Bir $f \colon S^1 \to \mathbb{R}$ dönüşümü için $d(z) = f(z) - f(-z)$ fonksiyonu $d(-z) = -d(z)$ koşulunu sağlar. Bu yüzden bir yarım çember üzerinde işaret değiştirir ya da $0$ olur ve orada bir sıfırı vardır. Demek ki ekvatorda sıcaklığı aynı olan iki antipodal nokta vardır. Teorem, düzlemin hiçbir alt kümesinin $S^2$'ye homeomorf olmadığını da gösterir: birebir bir $S^2 \to \mathbb{R}^2$ dönüşümü için her $x$'te $f(x) \ne f(-x)$ olurdu.

::: check chk:fgrp-applications
1. $1 \le |x| \le 2$ dairesel halkasından kendisine giden her dönüşümün bir sabit noktası var mıdır?
2. @cor:fgrp-algebra ispatında $g(z) = z^2 + 1$ için hangi $R$ değeri işe yarar?
3. @cor:fgrp-plane-not-space ispatının hangi adımı $\mathbb{R}^3$ ve $\mathbb{R}^4$ için bozulur?
:::
