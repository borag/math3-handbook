---
title: "Eksenler"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/06-chad-axes.md
source_hash: "688386f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$'nin sabit noktası olmayan bir izometrisi, düzlemin bir ötelemesinin yaptığı gibi, her noktayı bir doğru boyunca hareket ettirebilir. $H$'nin bir $\varphi$ izometrisi için $\delta_\varphi(x) = d(x, \varphi(x))$ olsun. $c$ bir jeodezikse $\varphi \circ c$ de bir jeodeziktir, dolayısıyla $\delta_\varphi$, @prop:chad-convex, 2 gereğince jeodezik olarak dışbükeydir.

::: definition def:chad-axial (Eksen)
$\varphi$, $H$'nin bir izometrisi olsun. Birim hızlı bir $c \colon \mathbb{R} \to H$ jeodeziği ve bir $\ell > 0$ sayısı, bütün $t$'ler için $\varphi(c(t)) = c(t + \ell)$ olacak biçimde varsa $\varphi$'ye **eksenli izometri** (axial isometry) denir. O zaman $c(\mathbb{R})$ kümesi $\varphi$'nin bir *eksenidir*.
:::

::: proposition prop:chad-axis (En küçük yer değiştirme)
$\varphi$, $H$'nin bir izometrisi olsun.

1. $\delta_\varphi$'nin pozitif bir en küçük değeri varsa ve onu $x$'te alıyorsa, $x$'ten ve $\varphi(x)$'ten geçen jeodezik $\varphi$'nin bir eksenidir.
2. $\varphi$'nin, sayısı $\ell$ olan bir ekseni varsa $H$ üzerinde $\delta_\varphi \ge \ell$'dir ve eşitlik tam olarak eksenler üzerinde sağlanır. Demek ki $\varphi$'nin sabit noktası yoktur ve bütün eksenlerin $\ell$'si aynıdır.
3. $M$, $K \le 0$ ile kompakt ve bağlantılı olsun. Evrensel örtünün $\mathrm{id}$ dışındaki her güverte dönüşümü eksenlidir.
:::

::: proof
1 için, $\ell = \delta_\varphi(x) > 0$ olsun ve $c$, $c(0) = x$ ve $c(\ell) = \varphi(x)$ olan birim hızlı jeodezik olsun. $m = c(\frac{\ell}{2})$ olsun. $c$ boyunca $m$'den $\varphi(x)$'e, sonra $\varphi \circ c$ boyunca $\varphi(x)$'ten $\varphi(m)$'ye giden eğrinin uzunluğu $\frac{\ell}{2} + \frac{\ell}{2} = \ell \le \delta_\varphi(m)$'dir. Demek ki bu bir en kısa eğridir ve @cor:rgeo-shortest-is-geodesic gereğince $\varphi(x)$'te köşesi yoktur. Dolayısıyla $\varphi \circ c$ ve $t \mapsto c(t + \ell)$'nin $t = 0$'daki hız vektörleri aynıdır ve bunlar eşittir.

2 için, $x \in H$ olsun, $c$ eksen olsun ve $D = d(x, c(0))$ olsun. $k \ge 1$ için $\varphi^k$ izometrisi $c(0)$'ı $c(k\ell)$'ye götürür. Dolayısıyla
$$ k\ell = d(c(0), \varphi^k(c(0))) \le D + d(x, \varphi^k(x)) + D \le 2D + k \, \delta_\varphi(x) . $$
$k$'ye bölün ve $k \to \infty$ alın. Bu, $\delta_\varphi(x) \ge \ell$ verir. Her eksen üzerinde $\delta_\varphi$ onun sayısıdır, dolayısıyla bütün sayılar eşittir. $\delta_\varphi(x) = \ell$ ise 1 gereğince $x$'ten geçen bir eksen vardır.

3 için, @exr:hori-deck alıştırmasının çözümü en küçük yer değiştirmenin pozitif olduğunu ve alındığını gösterir. Bu, bir serbest homotopi sınıfındaki en kısa kapalı eğriye karşılık gelir. Şimdi 1'i kullanın.
:::

::: example ex:chad-plane-isometries (Hiperbolik düzlemin üç izometrisi)
$\mathbb{H}^2$, $z = x + iy$ ile üst yarı düzlem olsun. @eq:rmet-half-space-distance gereğince $\sinh^2 \frac{d(z, w)}{2} = \frac{|z - w|^2}{4 \operatorname{Im} z \operatorname{Im} w}$'dir.

$\varphi(z) = 4z$ için $\sinh \frac{\delta(z)}{2} = \frac{3}{4} \cdot \frac{|z|}{y}$ elde ederiz. En küçük değer olan $\log 4 \approx 1.386$, tam olarak $x = 0$ doğrusu üzerinde alınır; bu biricik eksendir.

$\varphi(z) = z + 1$ için $\sinh \frac{\delta(z)}{2} = \frac{1}{2y}$ elde ederiz. Yer değiştirme pozitiftir, ama $y \to \infty$ iken $0$'a gider. Sabit nokta yoktur ve eksen yoktur.

$\varphi(z) = -1/z$ izometrisinin $i$ sabit noktası vardır, dolayısıyla ekseni yoktur.
:::

@fig:chad-axis içindeki gibi, eksenin yanında yer değiştirme daha büyüktür.

::: figure fig:chad-axis {fig=g8-chad-axis width=0.8}
$\mathbb{H}^2$'nin $\ell = 0.9$ olan eksenli bir izometrisi. Eksenin $y$ noktalarının yer değiştirmesi $0.9$, eksene uzaklığı $1$ olan $x$ noktasınınki $1.335$'tir. $\varphi^k(x)$ noktaları, eksene uzaklığı sabit olan ve jeodezik olmayan bir eğri üzerindedir.
:::

İlk ikisinin bölüm uzayları aynı farkı gösterir. $\mathbb{R} \times S^1$ üzerindeki $dr^2 + \cosh^2(r) \, d\theta^2$ metriği için $K = -1$'dir ve parametresi farkıyla tam olarak bir kapalı jeodezik, $r = 0$ çemberi vardır. $dr^2 + e^{2r} d\theta^2$ metriği için $K = -1$'dir ve kapalı jeodezik yoktur (@exr:chad-no-closed). İki uzay da tamdır, grupları $\mathbb{Z}$'dir ve ikisi de kompakt değildir.

## İki eksen

Düzlemin bir ötelemesinin sonsuz sayıda ekseni vardır ve bunlar paraleldir. Bir sonraki lemma, paralel jeodeziklerin eğriliği $0$ olmaya zorladığını gösterir.

::: lemma lem:chad-flat-strip (Düz şerit)
$c_0, c_1 \colon \mathbb{R} \to H$, $s \in \mathbb{R}$ için $d(c_0(s), c_1(s))$ sınırlı olan birim hızlı jeodezikler olsun. O zaman $c_1$'in parametresinin bir kaydırılmasıyla, her $s$ için $c_1(s)$, $c_1(\mathbb{R})$'nin $c_0(s)$'ye en yakın noktası olur ve $a = d(c_0(s), c_1(s))$ uzaklığı sabittir. $a > 0$ ise $F(s, 0) = c_0(s)$ ve $F(s, a) = c_1(s)$ olan ve şunu sağlayan bir $F \colon \mathbb{R} \times [0, a] \to H$ dönüşümü vardır:
$$ d(F(u), F(v)) = |u - v| \qquad \text{şu noktaların her biri için: } u, v \in \mathbb{R} \times [0, a] . $$ {#eq:chad-strip}
Demek ki görüntü gömülü, tamamen jeodezik, düz bir şerittir.
:::

Bu, **düz şerit lemması**dır (flat strip lemma). *Plan:* $\mathbb{R}$ üzerinde sınırlı ve dışbükey bir fonksiyon sabittir. Dolayısıyla @eq:chad-second içinde $E'' = 0$'dır ve integralin iki terimi de sıfır olur.

::: proof
*Kaydırma.* $b \in \mathbb{R}$ için $D_b(s) = d(c_0(s), c_1(s + b))$ fonksiyonu dışbükeydir ve $|D_b - D_0| \le |b|$'dir. Demek ki $\mathbb{R}$ üzerinde sınırlıdır ve bu nedenle sabittir. $D_b$ sayısı $b$'ye sürekli olarak bağlıdır ve $D_b \ge |b| - D_0$'dır. Dolayısıyla bir en küçük $a$ değeri alır. $c_1$'in parametresini, bu $b = 0$'da olacak biçimde kaydırıyoruz. O zaman bütün $s, s'$ için $d(c_0(s), c_1(s')) = D_{s' - s} \ge a = d(c_0(s), c_1(s))$'dir. Demek ki $c_1(s)$, $c_1(\mathbb{R})$'nin $c_0(s)$'ye en yakın noktasıdır ve $c_0(s)$, $c_0(\mathbb{R})$'nin $c_1(s)$'ye en yakın noktasıdır. $a = 0$ ise jeodezikler eşittir. $a > 0$ olsun.

*Şerit.* $F(s, \cdot) \colon [0, a] \to H$, $c_0(s)$'den $c_1(s)$'ye giden birim hızlı jeodezik olsun; $T = \partial_t F$ ve $J = \partial_s F$ olsun. @cor:rgeo-perpendicular gereğince $t = 0$'da ve $t = a$'da $\langle J, T \rangle = 0$'dır. Uzaklık sabittir, dolayısıyla $F(s, at)$'ye uygulanan @eq:chad-second içinde $E'' = 0$'dır. İntegralin altındaki iki terim de en az $0$'dır, dolayısıyla $D_t J = 0$ ve $\langle R(J, T)T, J \rangle = 0$'dır. $D_t J = 0$ ve $D_t T = 0$'dan $|J|$ ile $\langle J, T \rangle$'nin $t$'ye bağlı olmadığını elde ederiz. Demek ki $J, T$ her noktada ortonormaldir.

*Doğrular jeodeziklere gider.* $D_t T = 0$ ve $D_s T = D_t J = 0$'dır. $D_s J = 0$ olduğunu göstermek kalır. Sabit tutulan bir nokta için $w \mapsto \langle R(w, J)J, w \rangle$ formu simetriktir, $K \le 0$ olduğundan en çok $0$'dır ve $w = T$'de $0$'dır. Böyle bir formun $0$ olduğu bir vektör formun çekirdeğindedir, dolayısıyla $R(T, J)J = 0$'dır. @eq:jac-commute gereğince
$$ D_t D_s J = D_s D_t J + R(T, J)J = 0 . $$
Demek ki $D_s J$, $F(s, \cdot)$ boyunca paraleldir. $t = 0$'da $D_s c_0' = 0$'dır, dolayısıyla her yerde $0$'dır. Şimdi $u(\tau) = (s_0 + \alpha\tau, t_0 + \beta\tau)$ şeritte bir doğru olsun. $F \circ u$'nun hız vektörü, sabit $|(\alpha, \beta)|$ uzunluğuyla $\alpha J + \beta T$'dir ve kovaryant türevi $0$'dır. Demek ki $F \circ u$ bir jeodeziktir ve $H$'nin her jeodeziği en kısadır. Bu, @eq:chad-strip eşitliğidir.
:::

@fig:chad-strip bir silindirden gelen bir şerit gösterir.

::: figure fig:chad-strip {fig=g8-chad-strip width=1.0}
(a) $K \le 0$ olan bir dönel yüzey. İki kalın çember kapalı jeodeziktir ve aralarındaki parça düz bir silindirdir. (b) Evrensel örtüde çemberlerin iki $c_0$ ve $c_1$ yükseltmesi arasındaki şerit. İkisi de aynı güverte dönüşümünün eksenidir. Şeridin dışında $K < 0$'dır. Oradaki ince çizgilerin şeride uzaklığı sabittir. Bunlar jeodezik değildir.
:::

::: corollary cor:chad-one-axis (İki eksen)
$H$'nin bir izometrisinin farklı iki ekseni düz bir şeridi sınırlar. $H$ üzerinde $K < 0$ ise her eksenli izometrinin tam olarak bir ekseni vardır.
:::

::: proof
$i = 0, 1$ için, @prop:chad-axis gereğince aynı $\ell$ ile, $\varphi(c_i(t)) = c_i(t + \ell)$ olsun. O zaman $d(c_0(s), c_1(s))$'nin $s$'ye göre periyodu $\ell$'dir. Süreklidir, dolayısıyla sınırlıdır ve @lem:chad-flat-strip uygulanır. Genişliği $a > 0$ olan bir şeridin her noktasında $K = \langle R(J, T)T, J \rangle = 0$ olan bir düzlem vardır.
:::

::: check chk:chad-axes
1. $\mathbb{R}^2$'nin hangi ötelemelerinin bir ekseni $x$ eksenidir? Bütün eksenleri nelerdir?
2. $K \le 0$ olan kompakt bir $M$'nin evrensel örtüsünün bir güverte dönüşümünün yer değiştirmesi, $z \mapsto z + 1$'in $\delta(z)$ yer değiştirmesi olabilir mi?
3. Düz şerit lemmasının ispatı, $c_0$ ve $c_1$'in $\mathbb{R}$'nin tamamı üzerinde tanımlı olduğunu nerede kullanır?
:::
