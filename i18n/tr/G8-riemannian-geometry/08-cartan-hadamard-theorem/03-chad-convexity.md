---
title: "Dışbükeylik"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/03-chad-convexity.md
source_hash: "19ed0f7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:chad-hadamard-manifold (Hadamard manifoldu)
$K \le 0$ olan tam, bağlantılı ve basit bağlantılı bir Riemann manifolduna **Hadamard manifoldu** (Hadamard manifold) denir.
:::

Bu bölümde $H$, boyutu $n \ge 1$ olan bir Hadamard manifoldudur. Örnekler $\mathbb{R}^n$, $\mathbb{H}^n$, bunların çarpımları (@exr:chad-product) ve $K \le 0$ olan tam ve bağlantılı her $M$'nin evrensel örtüsüdür. @thm:chad-cartan-hadamard gereğince herhangi iki nokta arasında tam olarak bir $[0, 1] \to H$ jeodeziği vardır ve $d(p, \exp_p v) = |v|$'dir. Ona *$x$'ten $y$'ye giden jeodezik* deriz. $x = y$ için sabittir. $TH$'den $H \times H$'ye $(x, v) \mapsto (x, \exp_x v)$ dönüşümü birebir örtendir ve türevi tersinirdir. Demek ki $\exp_x^{-1}(y)$, $x$'e ve $y$'ye pürüzsüz olarak bağlıdır.

::: definition def:chad-convex-function (Dışbükey kümeler ve fonksiyonlar)
Bir $C \subseteq H$ alt kümesi, herhangi iki noktası arasındaki jeodeziği içeriyorsa dışbükeydir. Dışbükey bir küme üzerindeki bir $f \colon C \to \mathbb{R}$ fonksiyonuna, her $c \colon [0, 1] \to C$ jeodeziği için $f \circ c \colon [0, 1] \to \mathbb{R}$ dışbükeyse **jeodezik olarak dışbükey fonksiyon** (geodesically convex function) denir.
:::

$H$'nin her jeodeziği en kısadır, dolayısıyla burada jeodezikler arasında bir seçim yoktur. $H = \mathbb{R}^n$ üzerinde bunlar alışılmış kavramlardır. $(f \circ c)'' = \operatorname{Hess} f(c', c')$ olduğundan, $H$ üzerindeki pürüzsüz bir fonksiyon ancak ve ancak $\operatorname{Hess} f \ge 0$ ise jeodezik olarak dışbükeydir.

::: proposition prop:chad-convex (Uzaklık dışbükeydir)
1. $p \in H$ için $f = \frac{1}{2} d(p, \cdot)^2$ fonksiyonu pürüzsüzdür ve her $w$ teğet vektörü için $\operatorname{Hess} f(w, w) \ge |w|^2$'dir.
2. $c_0, c_1 \colon I \to H$, bir aralık üzerinde her biri sabit hızlı jeodezikler olsun. O zaman $s \mapsto d(c_0(s), c_1(s))$ dışbükeydir.
3. $d(p, \cdot)$ fonksiyonu jeodezik olarak dışbükeydir ve kapalı yuvarlar dışbükeydir.
:::

*Plan:* $c_0(s)$'den $c_1(s)$'ye giden jeodeziği tek bir $F(s, t)$ dönüşümüne koyun ve enerjisinin iki kez türevini alın. Eğrilik tek bir işaretle girer.

::: proof
$t \in [0, 1]$ için $F(s, t) = \exp_{c_0(s)}(t \exp_{c_0(s)}^{-1} c_1(s))$, $T = \partial_t F$ ve $J = \partial_s F$ olsun ve $J' = D_t J$ yazın. $F(s, \cdot)$ eğrileri jeodeziktir, dolayısıyla $D_t T = 0$'dır ve $J$, her biri boyunca bir Jacobi alanıdır. $D(s) = d(c_0(s), c_1(s)) = |T|$ ve $E = \frac{1}{2} D^2$ olsun. Birinci varyasyon (@thm:rgeo-first-variation) gereğince $E' = \langle J, T \rangle |_{t=0}^{1}$'dir. $t = 0$'da ve $t = 1$'de $J$ alanı bir jeodeziğin hız vektörüdür, dolayısıyla orada $D_s J = 0$'dır. $D_s T = J'$ ve Jacobi denklemi ile şunu elde ederiz:
$$ E'' = \langle J, J' \rangle \Big|_{t=0}^{1} = \int_0^1 \big( |J'|^2 - \langle R(J, T)T, J \rangle \big) \, dt . $$ {#eq:chad-second}

1 için, $c_0 = p$ sabit ve $c_1$, $c_1'(0) = w$ olan bir jeodezik olsun. O zaman $f(c_1(s)) = E(s)$'dir ve $f$ pürüzsüzdür. $s = 0$'da $J(0) = 0$ ve $J(1) = w$'dir, dolayısıyla $\operatorname{Hess} f(w, w) = E''(0) = \langle J(1), J'(1) \rangle$'dir. $c_1(0) = p$ ise $J(t) = tw$'dir ve değer $|w|^2$'dir. Değilse @prop:jac-nonpositive gereğince $u = |J|$, $[0, 1]$ üzerinde $u(0) = 0$ ile dışbükeydir. $w \ne 0$ için bu, $u'(1) \ge u(1)$ verir, dolayısıyla $\langle J, J' \rangle(1) = u(1) u'(1) \ge |w|^2$'dir.

2 için, $D(s) > 0$ olsun. $D_t T = 0$ olduğundan $E' = \int_0^1 \langle J', T \rangle \, dt$'dir. Dolayısıyla $|E'| \le D \, (\int_0^1 |J'|^2 dt)^{1/2}$'dir ve $D' = E'/D$ için $D'^2 \le \int_0^1 |J'|^2 dt$'dir. $E'' = D'^2 + D D''$ eşitliğinden şu çıkar:
$$ D D'' \ge - \int_0^1 \langle R(J, T)T, J \rangle \, dt \ge 0 . $$ {#eq:chad-distance}
Demek ki $D$, pozitif olduğu her aralık üzerinde dışbükeydir. $\ell$, $a$'da ve $b$'de $D$'nin değerlerini alan doğrusal fonksiyon olmak üzere, $a$ ile $b$ arasındaki bir noktada $D > \ell$ olduğunu varsayalım. Bu nokta çevresinde $D > \ell$ olan en büyük aralık üzerinde $D > \ell \ge 0$'dır, dolayısıyla $D$ orada dışbükeydir ve uçlarda $\ell$'ye eşittir. Bu, $D \le \ell$ verir; bu bir çelişkidir.

3 için $c_0 = p$'yi sabit alın. $d(p, c(0)) \le r$ ve $d(p, c(1)) \le r$ ise dışbükeylik gereğince $d(p, c(t)) \le r$'dir.
:::

::: example ex:chad-hessian (Sınırın kesin olduğu yer)
$\mathbb{R}^n$'de $\operatorname{Hess} f(w, w) = |w|^2$'dir. $\mathbb{H}^n$'de $\gamma$, $p$'den $r$ uzaklığındaki bir noktaya giden birim hızlı jeodezik olsun. $w \perp \gamma'$ için Jacobi alanının $|J|$ uzunluğu, $[0, 1]$ üzerinde $\sinh(rt)$ ile orantılıdır. Demek ki $\operatorname{Hess} f$'nin $\gamma'$ yönündeki özdeğeri $1$, onun ortogonal tümleyeni üzerindeki özdeğeri $r \coth r \ge 1$'dir. Birim küre üzerinde $\sinh$'nin yerini $\sin$ alır ve $r \cot r$ özdeğeri $1$'den küçüktür. $r > \frac{\pi}{2}$ için negatiftir (@exr:chad-sphere-square).
:::

@fig:chad-convex, $\mathbb{H}^2$'nin iki jeodeziği için 2\. maddeyi gösterir.

::: figure fig:chad-convex {fig=g8-chad-convex width=1.0}
(a) $\mathbb{H}^2$'nin birim hızlı iki $c_0$ ve $c_1$ jeodeziği ve $s = -2, \dots, 2$ için $c_0(s)$ ile $c_1(s)$ arasındaki doğru parçaları. Aralarında $1$ uzaklığıyla başlarlar. (b) $d(c_0(s), c_1(s))$ uzaklığı, düz çizgi, ve düzlemde aynı başlangıç için uzaklık, kesikli çizgi. İki fonksiyon da dışbükeydir. $s = 2$'de değerler $1.333$ ve $0.248$'dir.
:::

## Kosinüs eşitsizliği

Üç $x, y, z$ noktası için *üçgen*, aralarındaki üç jeodezikten oluşur. $x, y \ne z$ ise $z$'deki açı, $z$'den $x$'e ve $y$'ye giden jeodeziklerin başlangıç vektörlerinin açısıdır.

::: theorem thm:chad-cosine (Kosinüs eşitsizliği ve açı toplamı)
$x, y, z \in H$ üç farklı nokta, $a = d(z, x)$, $b = d(z, y)$, $c = d(x, y)$ olsun ve $\gamma$, $z$'deki açı olsun.

1. $c^2 \ge a^2 + b^2 - 2ab \cos \gamma$.
2. Üç açı, düzlemde kenarları $a, b, c$ olan bir üçgenin açılarından büyük değildir. Toplamları en çok $\pi$'dir.
3. Noktalar aynı jeodezik üzerinde değilse ve 1'de eşitlik varsa ya da toplam $\pi$ ise üçgen, düz bir üçgeni sınırlar. Ayrıntılı olarak, $\Delta$, düzlemde kenarları $a, b, c$ olan üçgen olsun. O zaman köşeleri $x, y, z$'ye götüren ve $d(\Phi(u), \Phi(v)) = |u - v|$ olan bir $\Phi \colon \Delta \to H$ dönüşümü vardır. Bu bir gömmedir ve görüntüsü tamamen jeodeziktir.
:::

1'in ispatı tek bir eşitsizlik gerektirir; bu, vektörlerin yerine noktalar için @eq:chad-expand eşitsizliğidir:
$$ |\exp_z^{-1}(x) - \exp_z^{-1}(y)| \le d(x, y) \qquad \text{şu noktaların her biri için: } x, y, z \in H . $$ {#eq:chad-log}
Gerçekten, $c$, $x$'ten $y$'ye giden jeodezik ve $u = \exp_z^{-1} \circ c$ olsun. @eq:chad-expand gereğince $|u'| \le |c'|$'dür, dolayısıyla $u$, uzunluğu en çok $d(x, y)$ olan bir eğridir.

::: proof
1 için, $v = \exp_z^{-1}(x)$ ve $w = \exp_z^{-1}(y)$ vektörlerinin uzunlukları $a$ ve $b$, açısı $\gamma$'dır. Demek ki @eq:chad-log, karesi alındığında, iddiadır.

2 için, kenarlar üçgen eşitsizliklerini sağlar, dolayısıyla düzlemde kenarları $a, b, c$ olan bir üçgen vardır. $\bar{\gamma}$, onun $a$ ile $b$ arasındaki açısı olsun. O zaman $a^2 + b^2 - 2ab \cos \bar{\gamma} = c^2 \ge a^2 + b^2 - 2ab \cos \gamma$'dır, dolayısıyla $\gamma \le \bar{\gamma}$'dır. $x$'te ve $y$'de de aynısı geçerlidir ve $\bar{\alpha} + \bar{\beta} + \bar{\gamma} = \pi$'dir.

3 için, $\pi$ toplamı $\gamma = \bar{\gamma}$ verir, dolayısıyla 1'de eşitlik vardır. $0, v, w$ noktaları aynı doğru üzerinde değildir, çünkü $x, y, z$ noktaları aynı jeodezik üzerinde değildir. $\Delta \subset T_zH$, köşeleri $0, v, w$ olan üçgen olsun. $\Phi = \exp_z|_\Delta$'nın iddia edilen özellikleri taşıdığını gösteriyoruz.

*Üçüncü kenar.* $c$, $x$'ten $y$'ye giden jeodezik ve $u = \exp_z^{-1} \circ c$ olsun. $u$'nun uzunluğu en çok $d(x, y) = |v - w|$'dir. Demek ki $u$, $v$'den $w$'ye doğru parçası boyunca gider ve her $s$ için $|u'(s)| = |c'(s)|$'dir. Hız sabittir, dolayısıyla $u(s) = v + s(w - v)$'dir.

*Öbür noktalar.* Sabit tutulan bir $s$ için $J(t) = \partial_s \exp_z(t u(s))$ olsun. Bu, $t \mapsto \exp_z(tu(s))$ boyunca $J(0) = 0$, $J'(0) = u'$ ve $|J(1)| = |c'(s)| = |u'|$ olan bir Jacobi alanıdır. $|J|$ fonksiyonu dışbükeydir, dolayısıyla $|J(t)| \le t|J(1)| = t|u'|$'dür ve $|J(t)| \ge t|u'|$ her zaman geçerlidir. Demek ki $\exp_z$, $tu(s)$ noktasında $tu'$ vektörünün uzunluğunu korur. Gauss lemması (@thm:rgeo-gauss-lemma) gereğince orada $u(s)$'nin uzunluğunu ve $u(s)$ ile $tu'$'nün iç çarpımını korur. Bu iki vektör $\Delta$'nın düzlemini gerer. Demek ki $\exp_z$, $\Delta$'ya teğet bütün vektörlerin uzunluklarını korur.

*Uzaklıklar.* $\Delta$'nın bir doğru parçasının görüntüsünün uzunluğu, doğru parçasınınkidir. Dolayısıyla $d(\Phi(u_1), \Phi(u_2)) \le |u_1 - u_2|$'dir ve @eq:chad-log ters yöndeki eşitsizliği verir. Demek ki bir doğru parçasının görüntüsü sabit hızlı bir en kısa eğridir ve bu nedenle bir jeodeziktir. Demek ki $\Phi$ birebirdir ve $\Delta$'nın doğrularını $H$'nin jeodeziklerine götürür. Bu, görüntünün tamamen jeodezik olduğunu söyler.
:::

Noktalar aynı jeodezik üzerindeyse, her $H$'de açılar $0$, $0$ ve $\pi$, toplamları $\pi$'dir. Küre üzerinde eşitsizlik ters yöndedir: üç dik açısı olan bir üçgenin toplamı $\frac{3\pi}{2}$'dir.

::: example ex:chad-equilateral (Hiperbolik düzlemde iki üçgen)
Kısım 8.9, $\mathbb{H}^2$ için $\cosh c = \cosh a \cosh b - \sinh a \sinh b \cos \gamma$ verir. $a = b = 1$ ve $\gamma = 60°$ için üçüncü kenar $c = 1.11633$'tür, düzlemde ise $1$'dir. Üç kenarı $1$ olan üçgenin üç açısı da $52.643°$, toplamı $157.93°$'dir.
:::

::: check chk:chad-convexity
1. @prop:chad-convex önermesinin 2\. maddesinin ispatı, buluşan iki jeodezik için neden ek bir akıl yürütme gerektirir?
2. $K = 0$ olan tam bir manifold ve $\frac{1}{2}d(p, \cdot)^2$'nin pürüzsüz olmadığı bir $p$ noktası verin.
3. $\mathbb{H}^2$'de bir üçgenin açıları $90°$, $60°$ ve $30°$ olabilir mi?
:::
