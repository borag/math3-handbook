---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/02-exponential-map/solutions.md
source_hash: "93f021fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gexp-opening
1. Birinci dönme $\mathbf{e}_1$'i sabit bırakır ve ikincisi onu $-\mathbf{e}_3$'e gönderir. Aynı biçimde $\mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$ ve $\mathbf{e}_3 \mapsto -\mathbf{e}_2 \mapsto -\mathbf{e}_2$'dir. $(1, 1, -1)$ vektörü sabit kalır, dolayısıyla ekseni o verir.
2. $\cos\frac{\theta}{2} = 0$'dır, dolayısıyla $\theta = 180^\circ$'dir. Yalnızca $k$'li terim kalır, dolayısıyla eksen $z$ eksenidir.
3. Birinci düzeltme $\frac{1}{2} \, \mathbf{a} \times \mathbf{b}$'dir. Bu, ancak ve ancak $\mathbf{b}$, $\mathbf{a}$'nın bir katı ise sıfırdır. Böyle $\mathbf{b}$ için iki dönmenin ekseni aynıdır ve açılar toplanır.
:::

::: answer chk:gexp-abelian
1. $v_1 = (1, 1)$ vektörü, uzunluğu $\sqrt{2}$ olan en kısa bir vektördür. $(2, 0)$'ın, $v_1$'e ortogonal doğru üzerine izdüşümü $(1, -1)$'dir ve grubun izdüşümleri onun katlarıdır. Demek ki $(1, 1)$, $(2, 0)$ bir tabandır. Başka bir taban $(1, 1)$, $(1, -1)$'dir.
2. $\mathbb{R}^2$'dir. $(s, t) \mapsto \operatorname{diag}(e^s, e^t)$ dönüşümü bir izomorfizmadır.
3. Evet. Bütün $t$ için $\exp(tY) = \exp(sX) \exp(tY) \exp(-sX) = \exp(t \operatorname{Ad}(\exp sX) Y)$, $\operatorname{Ad}(\exp sX) Y = Y$ verir. $s = 0$'daki türev $[X, Y] = 0$'dır.
:::

::: answer chk:gexp-derivative
1. $Y$'dir, çünkü $[X(t), X'(t)] = [X_0 + tY, Y] = 0$'dır.
2. $[H, E] = 2E$ ve $[H, F] = -2F$'den özdeğerler $0$, $2$ ve $-2$'dir. $\pi(E - F)$ matrisinin özdeğerleri $\pm i\pi$'dir, dolayısıyla $\operatorname{ad} \pi(E - F)$'nin özdeğerleri $0$ ve $\pm 2\pi i$ farklarıdır. Demek ki $\exp$ orada yerel difeomorfizma değildir.
3. @eq:gexp-su2 gereğince görüntü, ancak ve ancak $\sin\frac{\theta}{2} = 0$ ise tek bir noktadır, dolayısıyla $k = 1, 2, \dots$ olmak üzere $\theta = 2\pi k$ için.
:::

::: answer chk:gexp-bch
1. $[E, F] = H$ olduğundan $X * Y = tE + tF + \frac{t^2}{2} H + \cdots$'dır.
2. Birbirine dik vektörler için $\mathbf{a} \times (\mathbf{a} \times \mathbf{b}) = -|\mathbf{a}|^2 \, \mathbf{b}$'dir. O zaman $Y$'nin $[X, [X, Y]]$ ile parantezi $\mathbf{b} \times \mathbf{b} = \mathbf{0}$'ın bir katıdır.
3. $|X| + |Y| < \frac{1}{3} \ln 2 = 0.231$ için.
:::

::: answer chk:gexp-coordinates
1. $x = y = 1$ ve $z = -\frac{1}{2}$ ile sağ taraf $\exp(X + Y)$'dir. Demek ki koordinatları $(1, 1, -\frac{1}{2})$ olmak üzere $\exp(X + Y) = \exp X \exp Y \exp(-\frac{1}{2} Z)$'dir.
2. $y$ ekseni çevresinde $90^\circ$'lik dönme $\mathbf{e}_3$'ü $\mathbf{e}_1$'e gönderir. Demek ki $\exp(x\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3) = \exp((x + z)\hat{\mathbf{e}}_1) \exp(\frac{\pi}{2} \hat{\mathbf{e}}_2)$'dir. Bütün $(x, 90^\circ, -x)$ üçlüleri bu dönmeye aittir. Koordinatlar noktanın yakınında biricik olmalıdır.
:::

::: answer chk:gexp-continuous
1. $H = \mathbb{R}_{>0}$ için Adım 2 gereğince, bunlar $c \in \mathbb{R}$ olan $t \mapsto e^{ct}$ dönüşümleridir.
2. $|t| \le t_0$ için $\gamma(t) \in V$ olan $t_0$'ı bulmak için ve $t_0 k/2^m$ sayılarının yoğun kümesinden bütün $t$'ye geçmek için kullanılır.
3. @thm:gexp-continuous-smooth gereğince evet. Bunlar $a, b \in \mathbb{R}$ olan $(s, t) \mapsto e^{i(as + bt)}$ dönüşümleridir.
:::

::: answer chk:gexp-small
1. Evet, $1$'in, açıları $0^\circ$ ve $\pm 120^\circ$ olan üç küp kökünün grubu.
2. $(-1, 1)$ aralığı $\{0\}$ dışında hiçbir alt grup içermez, dolayısıyla $\mathbb{Q}$, küçük alt grubu olmayan bir gruptur. Yerel kompakt değildir: $0$'ın her komşuluğu, $\mathbb{R}$'de $0$'ın yakınındaki irrasyonel bir sayıya yakınsayan bir dizi içerir. Demek ki @thm:gexp-gleason-yamabe, $\mathbb{Q}$ hakkında hiçbir şey söylemez.
3. $G' = \mathbb{Z}_p$ ve $K = p^m \mathbb{Z}_p$. Bölüm grubu, $p^m$ elemanlı sonlu bir gruptur.
:::

::: answer chk:gexp-computing
1. $T_{1, 1} = [Z_1, X + Y] = 0$ ve $T_{1, 0} = 0$'dır, dolayısıyla $T_{2, 2} = [Z_1, T_{1, 1}] + [Z_2, T_{1, 0}] = 0$'dır. Demek ki $3Z_3 = \frac{1}{2} [X - Y, Z_2] = \frac{1}{4} [X - Y, [X, Y]]$'dir. Bu, @eq:gexp-low içindeki $Z_3$'tür.
2. @lem:gexp-commuting gereğince $A + B$'dir.
3. Birinci yöntemin hatası yaklaşık $57.1^\circ/n$'dir, dolayısıyla $n = 115$ adım gerekir. İkinci yöntemin hatası yaklaşık $17.3^\circ/n^2$'dir, dolayısıyla $6$ adım yeter.
:::

## Alıştırmalar

::: solution exr:gexp-axb
$M$ bu matris olsun. O zaman $M^2 = xM$'dir, dolayısıyla $k \ge 1$ için $M^k = x^{k - 1} M$'dir. $E(0) = 1$ olmak üzere $E(x) = \frac{e^x - 1}{x}$ olsun. O zaman
$$ e^M = I + \sum_{k \ge 1} \frac{x^{k - 1}}{k!} M = I + E(x) M = \begin{pmatrix} e^x & y E(x) \\ 0 & 1 \end{pmatrix} . $$
Demek ki @eq:gexp-axb eşitliğindeki gibi $\exp(x, y) = (e^x, y E(x))$'tir. $E$ fonksiyonu pürüzsüz ve pozitiftir. Demek ki $\exp$'in $(a, b) \mapsto (\ln a, b/E(\ln a))$ pürüzsüz tersi vardır ve $\exp$, $G$ üzerine bir difeomorfizmadır.

$(a, b)$ ile $(a', b')$'nün çarpımı $(aa', ab' + b)$'dir. Demek ki
$$ (x, y) * (x', y') = \Big( x + x' , \; \frac{e^x E(x') \, y' + E(x) \, y}{E(x + x')} \Big) . $$
Burada $\exp$ birebirdir, dolayısıyla bu yalnızca küçük çiftler için değil, bütün çiftler için geçerlidir.
:::

::: solution exr:gexp-right-angles
@eq:gexp-quaternion içinde çarpanların yerini değiştirin. $\frac{1}{2} (1 + j)(1 + i) = \frac{1}{2} (1 + i + j + ji)$ çarpımında $ji = -k$'dir. Demek ki $\cos\frac{\theta}{2} = \frac{1}{2}$'dir ve eksen $(1, 1, -1)$'dir. Dönme vektörü $\frac{2\pi}{3\sqrt{3}} (1, 1, -1) = (1.2092, 1.2092, -1.2092)$'dir.

Bir sonucu ötekine götüren dönmeyi şu kuaterniyon verir:
$$ \tfrac{1}{4} (1 + i + j + k)(1 - i - j + k) = \tfrac{1}{2} (1 + i - j + k) , $$
çünkü $1 - i - j + k$, $1 + i + j - k$'nin eşleniğidir. Gerçek kısmı $\frac{1}{2}$'dir, dolayısıyla açı $120^\circ$'dir. $90^\circ$'lik iki dönmenin sırası, çarpımın kendisi kadar büyük bir fark yaratır.
:::

::: solution exr:gexp-degree-two
Derece $2$'ye kadar
$$ u = e^X e^Y - 1 = (X + Y) + \big( \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 \big) + \cdots , \qquad \log(1 + u) = u - \tfrac{1}{2} u^2 + \cdots . $$
$u^2$'nin derecesi $2$ olan kısmı $(X + Y)^2 = X^2 + XY + YX + Y^2$'dir. Demek ki logaritmanın derecesi $2$ olan kısmı şudur:
$$ \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 - \tfrac{1}{2} (X^2 + XY + YX + Y^2) = \tfrac{1}{2} (XY - YX) . $$
:::

::: solution exr:gexp-heisenberg
Üç kesin üst üçgen $3 \times 3$ matrisin çarpımı $0$'dır. Demek ki $e^M = I + M + \frac{1}{2} M^2$'dir ve
$$ e^X e^Y = I + X + Y + \tfrac{1}{2} X^2 + XY + \tfrac{1}{2} Y^2 . $$
$W = X + Y + \frac{1}{2} [X, Y]$ olsun. O zaman $W^2 = (X + Y)^2$'dir, çünkü öteki bütün çarpımların en az üç çarpanı vardır. Demek ki
$$ e^W = I + X + Y + \tfrac{1}{2} (XY - YX) + \tfrac{1}{2} (X^2 + XY + YX + Y^2) = e^X e^Y . $$
$g = I + u$, $\mathrm{Heis}$ içinde olsun, dolayısıyla $u$ kesin üst üçgendir. $e^M = g$ ise $u = M + \frac{1}{2} M^2$ ve $u^2 = M^2$'dir, dolayısıyla $M = u - \frac{1}{2} u^2$'dir. Tersine, bu $M$ için $M^2 = u^2$ ve $e^M = I + u$'dur. Demek ki her $g$'nin tek bir logaritması vardır.
:::

::: solution exr:gexp-unitary
$X^* = -X$ ise $(e^X)^* = e^{-X}$'tir, dolayısıyla $e^X \in U(n)$'dir. Ayrıca $\operatorname{tr} X = 0$ ise $\det e^X = e^{\operatorname{tr} X} = 1$'dir.

$U \in U(n)$ olsun. $U$ normaldir, dolayısıyla $V$ üniter ve $D$ köşegen olmak üzere $U = VDV^{-1}$'dir (@thm:spec-complex). $D$'nin elemanlarının mutlak değeri $1$'dir, dolayısıyla $D = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$'dir. $X = V \operatorname{diag}(i\theta_1, \dots, i\theta_n) V^{-1}$ koyun. O zaman $X^* = -X$ ve $e^X = U$'dur.

$\det U = 1$ olsun. O zaman $m \in \mathbb{Z}$ olmak üzere $\theta_1 + \dots + \theta_n = 2\pi m$'dir. $\theta_1$'in yerine $\theta_1 - 2\pi m$ koyun. Bu $D$'yi değiştirmez ve şimdi $\operatorname{tr} X = 0$'dır.
:::

::: solution exr:gexp-sl2
@prop:lgp-sl2-not-onto gereğince $\operatorname{tr} e^X \ge -2$'dir ve eşitlik yalnızca $-I$ içindir. Demek ki görüntü verilen kümenin içindedir. Kümenin her $g$ elemanının bir üstel olduğunu gösteriyoruz.

- $\operatorname{tr} g > 2$ ise $g$'nin, $\lambda > 1$ olmak üzere $\lambda$ ve $1/\lambda$ gibi iki gerçek özdeğeri vardır. Demek ki $g = P \operatorname{diag}(\lambda, 1/\lambda) P^{-1}$'dir ve bu, $\exp\big( P \operatorname{diag}(\ln\lambda, -\ln\lambda) P^{-1} \big)$'dir.
- $\operatorname{tr} g = 2$ ise $N = g - I$ olsun. Cayley-Hamilton teoremi gereğince $N^2 = 0$'dır. Ayrıca $\operatorname{tr} N = 0$ ve $e^N = I + N = g$'dir.
- $-2 < \operatorname{tr} g < 2$ ise $0 < \omega < \pi$ olmak üzere $\operatorname{tr} g = 2\cos\omega$ yazın. Cayley-Hamilton teoremi $g^2 - 2\cos\omega \, g + I = 0$ verir, dolayısıyla $(g - \cos\omega \, I)^2 = -\sin^2\omega \, I$'dır. $X = \frac{\omega}{\sin\omega} (g - \cos\omega \, I)$ olsun. O zaman $\operatorname{tr} X = 0$ ve $X^2 = -\omega^2 I$'dır. Demek ki $e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X = g$'dir.
- $-I = \exp(\pi(E - F))$'dir; bu, $180^\circ$'lik dönmedir.
:::

::: solution exr:gexp-so3-dexp
$A = \hat{\mathbf{a}}$ olsun. $\mathbb{R}^3$'ün bir dönüşümü olarak $\operatorname{ad} \hat{\mathbf{a}}$, $\mathbf{y} \mapsto \mathbf{a} \times \mathbf{y}$'dir ve bu $A$'dır. $A^3 = -\theta^2 A$'dır. Demek ki $m \ge 0$ için üssü tek sayı olan kuvvetler $A^{2m + 1} = (-\theta^2)^m A$, üssü çift sayı olanlar $A^{2m + 2} = (-\theta^2)^m A^2$'dir. Bunları @eq:gexp-beta içinde yerine koyun:
$$ \beta(A) = I - \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 2)!} A + \sum_{m \ge 0} \frac{(-1)^m \theta^{2m}}{(2m + 3)!} A^2 . $$
İki toplam $\frac{1 - \cos\theta}{\theta^2}$ ve $\frac{\theta - \sin\theta}{\theta^3}$'tür.

$\mathbb{R}\mathbf{a}$ ekseni üzerinde $\beta(A)$ dönüşümü birim dönüşümdür. $\mathbf{a}$'ya ortogonal düzlemi $\mathbb{C}$ olarak alırsak $A$ onun üzerinde $i\theta$ ile çarpma olarak etki eder. Demek ki $\beta(A)$ orada $\beta(i\theta) = \frac{1 - e^{-i\theta}}{i\theta}$ ile çarpma olarak etki eder. Bu, ancak ve ancak $k = 1, 2, \dots$ olmak üzere $\theta = 2\pi k$ ise $0$'dır. Öteki bütün $\theta > 0$ için ters vardır ve düzlemde şu sayıyla çarpmadır:
$$ \frac{i\theta}{1 - e^{-i\theta}} = \frac{\theta}{2} \cot\frac{\theta}{2} + \frac{i\theta}{2} . $$
$I + \frac{1}{2} A + cA^2$ dönüşümü eksen üzerinde birim dönüşümdür ve düzlemde $1 + \frac{i\theta}{2} - c\theta^2$'dir. Demek ki
$$ \beta(A)^{-1} = I + \tfrac{1}{2} \hat{\mathbf{a}} + \frac{1}{\theta^2} \Big( 1 - \frac{\theta}{2} \cot\frac{\theta}{2} \Big) \hat{\mathbf{a}}^2 . $$
:::

::: solution exr:gexp-su2-singular
$\operatorname{ad} X$'in özdeğerleri $0$, $i\theta$ ve $-i\theta$'dır, dolayısıyla
$$ \det \beta(\operatorname{ad} X) = \beta(0) \beta(i\theta) \beta(-i\theta) = \frac{(1 - e^{-i\theta})(1 - e^{i\theta})}{\theta^2} = \frac{2 - 2\cos\theta}{\theta^2} = \Big( \frac{2}{\theta} \sin\frac{\theta}{2} \Big)^2 . $$
$X = 0$'da determinant $1$'dir. Demek ki $\exp$'in yerel difeomorfizma olmadığı noktalar, $k = 1, 2, \dots$ olmak üzere $\theta = 2\pi k$ olan noktalardır.

Böyle bir noktada $\beta(\operatorname{ad} X)$, $\mathbb{R}X$ üzerinde birim dönüşümdür ve $\mathbf{a}$'ya ortogonal düzlem üzerinde $0$'dır. Demek ki $d\exp_X$'in çekirdeği bu düzlemdir ve bu, kürenin teğet düzlemidir. Görüntü, $g = \exp X = (-1)^k I$ olmak üzere $d(L_g) X$'in gerdiği doğrudur.

$X$'in yakınında dönüşüm birebir değildir: $X$'in her komşuluğu kürenin sonsuz sayıda noktasını içerir ve bunların hepsi $g$'ye gider.
:::

::: solution exr:gexp-closed-rn
$V = \{ v \in \mathbb{R}^n : \mathbb{R}v \subseteq H \}$ olsun. $v, w \in V$ için $t(v + w) = tv + tw \in H$'dir, dolayısıyla $V$ bir vektör uzayıdır. $v_1, \dots, v_p$, $V$'nin bir tabanı ve $H' = H \cap V^\perp$ olsun. $h \in H$'yi, $v \in V$ ve $w \in V^\perp$ olmak üzere $v + w$ olarak yazın. O zaman $w = h - v \in H$'dir, dolayısıyla $H = V \oplus H'$'dür.

*$H'$ ayrıktır.* Değilse $h_m \ne 0$ ve $h_m \to 0$ olan $h_m \in H'$ vardır. $h_m/|h_m| \to u$ olan bir alt diziye geçin, dolayısıyla $|u| = 1$ ve $u \in V^\perp$'tir. $t \in \mathbb{R}$ olsun ve $k_m$, $k_m |h_m| \le t$ olan en büyük tam sayı olsun. O zaman $k_m |h_m| \to t$'dir, dolayısıyla $k_m h_m \to tu$'dur. $H'$ kümesi kapalıdır, dolayısıyla $tu \in H'$'dür. Bu bütün $t$ için geçerli olduğundan $u \in V$'dir. Ama $V \cap V^\perp = \{0\}$'dır; bu bir çelişkidir.

@lem:gexp-discrete gereğince $V^\perp$'in bağımsız vektörleriyle $H' = \mathbb{Z} v_{p + 1} + \dots + \mathbb{Z} v_{p + q}$'dur. Bunlar $v_1, \dots, v_p$ ile birlikte bağımsızdır.
:::

::: solution exr:gexp-degree-four
$B = [X, Y]$ olsun. $T_{1, 0} = 0$ ve $T_{1, 1} = [Z_1, X + Y] = 0$'dır. $n = 1$ için bu, $2Z_2 = \frac{1}{2} [X - Y, X + Y] = B$ verir. $n = 2$ için ayrıca $T_{2, 2} = 0$'dır, dolayısıyla
$$ 3Z_3 = \tfrac{1}{2} [X - Y, \tfrac{1}{2} B] , \qquad Z_3 = \tfrac{1}{12} [X - Y, B] = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) . $$
$n = 3$ için $T_{2, 3} = [Z_1, T_{1, 2}] + [Z_2, T_{1, 1}] + [Z_3, T_{1, 0}] = [X + Y, T_{1, 2}]$ gerekir. Burada $T_{1, 2} = [Z_1, 0] + [Z_2, X + Y] = -\frac{1}{2} [X + Y, B]$'dir. $b_2 = \frac{1}{12}$ ile
$$ 4Z_4 = \tfrac{1}{24} [X - Y, [X - Y, B]] - \tfrac{1}{24} [X + Y, [X + Y, B]] = -\tfrac{1}{12} \big( [X, [Y, B]] + [Y, [X, B]] \big) . $$
Jacobi özdeşliği gereğince $[X, [Y, B]] - [Y, [X, B]] = [[X, Y], B] = [B, B] = 0$'dır. Demek ki $4Z_4 = -\frac{1}{6} [Y, [X, B]]$ ve $Z_4 = -\frac{1}{24} [Y, [X, [X, Y]]]$'dir.
:::

::: solution exr:gexp-symmetric
Küçük $s$ için $S(s) = \log\big( \exp(\frac{s}{2} X) \exp(sY) \exp(\frac{s}{2} X) \big)$ olsun. $s^n$'nin katsayısı derecesi $n$ olan kısımdır. Çarpımın tersi $\exp(-\frac{s}{2} X) \exp(-sY) \exp(-\frac{s}{2} X)$'tir. Demek ki $\exp S(-s) = \exp(-S(s))$'dir. $\exp$, $0$'ın yakınında birebir olduğundan $S(-s) = -S(s)$'dir. Demek ki $s$'nin üssü çift sayı olan bütün kuvvetlerinin katsayısı $0$'dır.

$B = [X, Y]$ olsun. @eq:gexp-low gereğince $W = (\frac{1}{2} X) * Y$'nin kısımları şunlardır:
$$ W_1 = \tfrac{1}{2} X + Y , \qquad W_2 = \tfrac{1}{4} B , \qquad W_3 = \tfrac{1}{48} [X, B] - \tfrac{1}{24} [Y, B] . $$
$V = \frac{1}{2} X$ olsun. $W * V$'nin derecesi $3$ olan kısmı şudur:
$$ W_3 + \tfrac{1}{2} [W_2, V] + \tfrac{1}{12} \big( [W_1, [W_1, V]] + [V, [V, W_1]] \big) . $$
İkinci terim $-\frac{1}{16} [X, B]$'dir. $[W_1, V] = -\frac{1}{2} B$ olduğundan üçüncüsü $\frac{1}{12} [-\frac{1}{2} W_1 + \frac{1}{2} V, B] = -\frac{1}{24} [Y, B]$'dir. Toplam şudur:
$$ -\tfrac{1}{24} [X, [X, Y]] - \tfrac{1}{12} [Y, [X, Y]] . $$
:::

::: solution exr:gexp-unipotent
$\mathfrak{n}$ Lie cebiri kesin üst üçgen matrislerden oluşur ve bunlardan $n$ tanesinin çarpımı $0$'dır. Demek ki $M \in \mathfrak{n}$ ve $g \in N$ olmak üzere $u = g - I$ için
$$ \exp M = \sum_{k = 0}^{n - 1} \frac{M^k}{k!} , \qquad \log g = \sum_{k = 1}^{n - 1} \frac{(-1)^{k - 1}}{k} u^k . $$
İkisi de polinom dönüşümdür; biri $\mathfrak{n}$'den $N$'ye, öteki $N$'den $\mathfrak{n}$'ye gider. $e^z - 1$ ve $\log(1 + w)$ biçimsel kuvvet serileri birbirinin tersidir. Demek ki $\log \exp M = M$ ve $\exp \log g = g$'dir, çünkü $n$. kuvvetten başlayarak bütün terimler $0$'dır. Polinom dönüşümler pürüzsüzdür, dolayısıyla $\exp$ bir difeomorfizmadır.

$\mathfrak{h}$ bir alt cebir ve $X, Y \in \mathfrak{h}$ olsun. $\mathfrak{n}$ cebiri nilpotenttir, dolayısıyla @prop:gexp-nilpotent gereğince $\exp X \exp Y = \exp(X * Y)$'dir. Burada $X * Y$, $X$ ve $Y$'nin parantezlerinin sonlu bir toplamıdır, dolayısıyla $\mathfrak{h}$ içindedir. Ayrıca $(\exp X)^{-1} = \exp(-X)$'tir. Demek ki $\exp \mathfrak{h}$ bir alt gruptur. $\mathfrak{h}$ alt uzayı $\mathfrak{n}$ içinde kapalıdır ve $\exp$ bir homeomorfizmadır, dolayısıyla $\exp \mathfrak{h}$, $N$ içinde kapalıdır.
:::

::: solution exr:gexp-borel
*$G = \mathbb{R}$ durumu.* $V$, $H$ içinde $e$'nin bir komşuluğu olsun. $(g, h) \mapsto gh^{-1}$'in sürekliliğinden, $e$'nin $V_0 V_0^{-1} \subseteq V$ olan açık bir $V_0$ komşuluğu vardır. $H$'nin topolojisinin sayılabilir bir tabanı vardır, dolayısıyla $V_0 h$ ötelemelerinin sayılabilir tanesi $H$'yi örter; bunlara $V_0 h_1, V_0 h_2, \dots$ diyelim. $B_m = F^{-1}(V_0 h_m)$ kümeleri Borel kümesidir ve $\mathbb{R}$'yi örter. Demek ki bunlardan birinin Lebesgue ölçüsü pozitiftir. $s, t \in B_m$ için
$$ F(s - t) = F(s) F(t)^{-1} \in V_0 h_m h_m^{-1} V_0^{-1} \subseteq V . $$
@exr:omeas-steinhaus gereğince $s - t$ farkları $0$ çevresinde bir aralık içerir. Demek ki $F$, $0$'da süreklidir. $F(t_0 + t) = F(t_0) F(t)$ olduğundan her yerde süreklidir.

*Genel durum.* $E_1, \dots, E_n$, $\mathfrak{g}$'nin bir tabanı olsun. $t \mapsto F(\exp tE_i)$ dönüşümü, sürekli bir dönüşüm ile Borel ölçülebilir bir dönüşümün bileşkesi olarak Borel ölçülebilirdir. Bir homomorfizmadır, dolayısıyla birinci durum gereğince süreklidir. @thm:gexp-continuous-smooth ispatının 2. adımı gereğince $\exp(tY_i)$'dir. O ispatın 3. adımı yalnızca bunu kullanır ve $F$'nin pürüzsüz olduğunu gösterir.
:::

::: solution exr:gexp-sl2c
*Örten değildir.* $E = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olmak üzere $g = -(I + E)$ olsun. İzi $-2$'dir. $\operatorname{tr} X = 0$ olmak üzere $g = e^X$ olduğunu varsayalım. Cayley-Hamilton teoremi gereğince bir $\mu \in \mathbb{C}$ için $X^2 = \mu^2 I$'dır. $\mu = 0$ ise $e^X = I + X$'in izi $2$'dir. Demek ki $\mu \ne 0$'dır ve seri $e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$ verir. İz $\cosh\mu = -1$ verir. O zaman $\sinh^2\mu = \cosh^2\mu - 1 = 0$'dır, dolayısıyla $e^X = -I \ne g$'dir.

*Bölüm grubuna geçince örtendir.* $g \in SL(2, \mathbb{C})$ olsun. $g$ köşegenleştirilebilir ise $g = P \operatorname{diag}(z, 1/z) P^{-1}$'dir. $e^\mu = z$ olan bir $\mu$ seçin. O zaman $g = \exp\big( P \operatorname{diag}(\mu, -\mu) P^{-1} \big)$'dir. $g$ köşegenleştirilebilir değilse iki özdeğeri eşittir, dolayısıyla ikisi de $1$ ya da ikisi de $-1$'dir. O zaman $N^2 = 0$ ve $\operatorname{tr} N = 0$ olmak üzere $g = \pm(I + N)$'dir. Burada $I + N = e^N$'dir, dolayısıyla $g$'nin sınıfı $e^N$'nin sınıfıdır.
:::

::: solution exr:gexp-goldberg
*Üreteç fonksiyon.* Bir $t$ sayısı için şöyle olsun:
$$ \Gamma(z) = \frac{e^z - 1}{1 + t(e^z - 1)} = \sum_{s \ge 1} \gamma_s(t) z^s . $$
Birinci katsayı $1$'dir. Doğrudan bir hesap $\frac{\partial\Gamma}{\partial t} = -\Gamma^2$ ve şunu verir:
$$ \frac{\partial\Gamma}{\partial z} = \frac{e^z}{(1 + t(e^z - 1))^2} = (1 - t\Gamma)\big( 1 + (1 - t)\Gamma \big) = 1 + (1 - 2t)\Gamma - t(1 - t)\Gamma^2 = 1 + \frac{\partial}{\partial t} \big( t(1 - t)\Gamma \big) . $$
$s \ge 2$ olmak üzere $z^{s - 1}$'in katsayıları $s\gamma_s = \frac{d}{dt} \big( t(1 - t)\gamma_{s - 1} \big)$ verir. Demek ki bunlar alıştırmadaki $\gamma_s$'lerdir.

*$1 + tu$'nun tersi.* $u = e^x e^y - 1$, $p = \Gamma(x)$ ve $q = \Gamma(y)$ olsun. O zaman $(1 - tp)^{-1} = 1 + t(e^x - 1)$ ve $(1 - tp)^{-1} p = e^x - 1$'dir ve aynısı $q$ ve $y$ için geçerlidir. Demek ki
$$ (1 - tp)^{-1} \big( 1 - t(t - 1) pq \big) (1 - tq)^{-1} = (1 - t + te^x)(1 - t + te^y) - t(t - 1)(e^x - 1)(e^y - 1) . $$
Sağ taraf $1 - t + te^x e^y = 1 + tu$'dur. Tersleri alırız ve şunu elde ederiz:
$$ \frac{u}{1 + tu} = \frac{1}{t} \big( 1 - (1 + tu)^{-1} \big) = \frac{1}{t} \Big( 1 - (1 - tq) \sum_{k \ge 0} t^k (t - 1)^k (pq)^k (1 - tp) \Big) . $$

*Katsayılar.* $k \ge 1$ olan $(pq)^k$ çarpımının katsayısı $-t^{k - 1}(t - 1)^k = a_{2k}$'dir. $(pq)^k p$ ve $q(pq)^k$ çarpımlarının her ikisinin de katsayısı $t^k(t - 1)^k = a_{2k + 1}$'dir. $k \ge 1$ olan $(qp)^k$ çarpımınınki $-t^k(t - 1)^{k - 1}$'dir. Şimdi $p = \sum \gamma_s x^s$ ve $q = \sum \gamma_s y^s$ koyun. $x$ ile başlayan ve $m$ bloğu olan bir $w$ kelimesi yalnızca $m$ çarpanlı $pqp\cdots$ çarpımından gelir. Oradaki katsayısı $\gamma_{s_1} \cdots \gamma_{s_m}$'dir. $t$ üzerinden integral alın.

*$y$ ile başlayan kelimeler.* $m$ tek sayı ise hiçbir şey değişmez. $m = 2k$ için $a_{2k}$ çarpanının yerini $-t^k(t - 1)^{k - 1}$ alır. Burada $t \mapsto 1 - t$ yerine koyması işe yarar. $\frac{e^z - 1}{1 + (1 - t)(e^z - 1)} = -\frac{e^{-z} - 1}{1 + t(e^{-z} - 1)}$ eşitliğinden $\gamma_s(1 - t) = (-1)^{s - 1} \gamma_s(t)$ elde ederiz. $n$ harflerin sayısı olsun. Yerine koyma, $\gamma_{s_i}$'lerin çarpımını $(-1)^{n - m}$ ile çarpar; bu, $m = 2k$ için $(-1)^n$'dir. Yerine koyma $-t^k(t - 1)^{k - 1}$'i de $-a_{2k}$'ye çevirir. Demek ki katsayı, $x$ ve $y$'nin yerleri değiştirilmiş kelimeninkinin $(-1)^{n - 1}$ katıdır.

*Örnekler.* $\gamma_2 = \frac{1}{2} - t$'dir. Demek ki
$$ c_{xy} = \int_0^1 (1 - t) \, dt = \tfrac{1}{2} , \qquad c_{xxy} = \int_0^1 (1 - t)(\tfrac{1}{2} - t) \, dt = \tfrac{1}{12} , $$
$$ c_{xyx} = \int_0^1 t(t - 1) \, dt = -\tfrac{1}{6} , \qquad c_{xyxy} = -\int_0^1 t(t - 1)^2 \, dt = -\tfrac{1}{12} . $$
:::

::: solution exr:gexp-zassenhaus
*Komşuluk.* $\mathfrak{g}$ üzerinde bir norm seçin. $c(X, Y)$, $\exp X \exp Y \exp(-X) \exp(-Y)$ komütatörünün logaritması olsun. Bu, bir $\varepsilon_0 > 0$ ile $|X|, |Y| \le \varepsilon_0$ için tanımlı ve pürüzsüzdür. $c(X, 0) = c(0, Y) = 0$ olduğundan
$$ c(X, Y) = \int_0^1 \!\! \int_0^1 \frac{\partial^2}{\partial s \, \partial t} \, c(sX, tY) \, ds \, dt , \qquad |c(X, Y)| \le K |X| |Y| $$
olur; burada $K$ bir sabittir. $K\varepsilon \le \frac{1}{2}$ olan ve $\exp$, $\varepsilon$ yarıçaplı kapalı yuvardan görüntüsü üzerine bir homeomorfizma olacak ve açık $B_\varepsilon$ yuvarını açık bir küme üzerine götürecek kadar küçük bir $\varepsilon \le \varepsilon_0$ seçin. $U = \exp B_\varepsilon$ olsun ve $g = \exp X \in U$ için $|g| = |X|$ yazın. O zaman $g, h \in U$ için $[g, h]$ komütatörü $U$ içindedir ve $|[g, h]| \le \frac{1}{2} |h|$'dir.

*Sonlu sayıda eleman.* $\Gamma$ ayrık olsun ve $U$'nun elemanlarıyla üretilsin ve $S = \Gamma \cap U$ olsun. $S$ sonsuz olsaydı elemanları kompakt $\exp \overline{B_\varepsilon}$ kümesinin bir noktasında yığılırdı. O zaman $S$ içinde, $g^{-1} h$, $e$'ye istediğimiz kadar yakın olacak biçimde $g \ne h$ bulunurdu; bu ayrıklığa aykırıdır. Demek ki $S$ sonludur. $S$'nin iki elemanının komütatörü $S$ içindedir.

*Uzun komütatörler.* $S_1 = S$ ve $S_{i + 1} = \{ [g, h] : g \in S, h \in S_i \}$ olsun. $S_2 \subseteq S_1$'den tümevarımla $S_{i + 1} \subseteq S_i$ elde ederiz. $S_{i + 1}$'in elemanlarının uzunluğu en çok $2^{-i} \varepsilon$'dur. $S$ sonlu olduğundan $S_{c + 1} = \{e\}$ olan bir $c$ vardır.

*Bir merkezî seri.* $\Gamma_i$, $S_i$'nin ürettiği alt grup olsun. Demek ki $\Gamma_1 = \Gamma$, $\Gamma_{i + 1} \subseteq \Gamma_i$ ve $\Gamma_{c + 1} = \{e\}$'dir. $i \le c$ için $\Gamma_i$'nin normal olduğunu ve $[\Gamma, \Gamma_i] \subseteq \Gamma_{i + 1}$ olduğunu ileri sürüyoruz. $i = c$'den aşağı doğru inin ve $\Gamma_{i + 1}$'in $\Gamma$ içinde normal olduğunu varsayın. $g \in S$ ve $h \in S_i$ için $[g, h] \in S_{i + 1}$ olduğundan, $\Gamma/\Gamma_{i + 1}$ içinde $S_i$'nin görüntüleri $S$'nin görüntüleriyle değişmelidir. $S$ kümesi $\Gamma$'yı üretir, dolayısıyla $\Gamma_i$'nin görüntüsü $\Gamma/\Gamma_{i + 1}$ içinde merkezîdir. Bu, $i$ için iddiadır. Demek ki $\Gamma_1 \supseteq \Gamma_2 \supseteq \dots \supseteq \Gamma_{c + 1} = \{e\}$ bir merkezî seridir ve $\Gamma$ nilpotenttir (@def:solv-nilpotent).
:::

::: solution exr:gexp-radius
*Tahmin.* @eq:gexp-recursion özyinelemesi $n \le 60$ için $Z_n(1)$'i verir. $|Z_n(1)|^{-1/n}$ sayılarının en küçüğü $10 \le n \le 20$ için $3.316$, $20 \le n \le 40$ için $3.488$ ve $40 \le n \le 60$ için $3.573$'tür. Yavaş büyürler, dolayısıyla yakınsaklık yarıçapı $3.57$'den biraz büyüktür.

*Tam değer.* @eq:gexp-quaternion gereğince, $c = \cos^2\frac{\theta}{2} = \frac{1}{2} (1 + \cos\theta)$ olmak üzere çarpımın açısı $2\arccos c$'dir. Son üç terim $\frac{1}{2} \sin\theta$, $\frac{1}{2} \sin\theta$ ve $\frac{1}{2} (1 - \cos\theta)$'dır ve bu vektörün uzunluğu $\sqrt{1 - c^2}$'dir. Demek ki dönme vektörü şudur:
$$ h(c) \, \big( \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} \sin\theta, \; \tfrac{1}{2} (1 - \cos\theta) \big) , \qquad h(c) = \frac{2\arccos c}{\sqrt{1 - c^2}} . $$
$c = \cos w$ ile $h = 2w/\sin w$'dir; bu, $w$'ye göre çift fonksiyondur ve $|\operatorname{Re} w| < \pi$ için analitiktir. Demek ki $h$, $(-\infty, -1]$ ışını çıkarılmış $\mathbb{C}$ üzerinde $c$'nin analitik bir fonksiyonudur ve $c \to -1$ için $|h| \to \infty$'dur.

$c$ sayısı, ancak ve ancak $\cos\theta \le -3$ ise ışın üzerindedir. Karmaşık $\theta$ için bu, $\cosh\tau \ge 3$ olmak üzere $\theta = (2k + 1)\pi \pm i\tau$ demektir. $0$'a en yakın böyle noktalar $\pm\pi \pm i \operatorname{arcosh} 3$'tür. Demek ki dönme vektörü, $0$ çevresinde yarıçapı
$$ \rho = \sqrt{\pi^2 + (\operatorname{arcosh} 3)^2} = 3.6023 , $$
olan diskte analitiktir ve kuvvet serisi orada yakınsar. Küçük $\theta$ için bu, $\sum Z_n(\theta)$ serisidir. $\theta = \pi + i \operatorname{arcosh} 3$'te $c = -1$ ve $\frac{1}{2} (1 - \cos\theta) = 2$'dir, dolayısıyla üçüncü koordinat bu noktanın yakınında sınırlı değildir. Demek ki yarıçap tam olarak $\rho$'dur ve bu $206.4^\circ$'dir. Bu, @thm:gexp-dynkin teoreminin $\frac{1}{2} \ln 2$ sınırından, yani $19.9^\circ$'den çok daha büyüktür.

*$0.3$ ve $0.4$ açılı dönmeler.* Açıların yerine $0.3s$ ve $0.4s$ koyun. O zaman $c(s) = \cos(0.15s) \cos(0.2s)$'dir ve $|s| \le 1$ için $|c(s) - 1| \le \cosh 0.15 \cosh 0.2 - 1 < 0.04$'tür. Bu, biraz daha büyük bir disk üzerinde $0.05$ ile de geçerlidir. Demek ki $c(s)$ ışından uzak kalır, dönme vektörü orada analitiktir ve seri $s = 1$'de yakınsar.
:::

::: solution exr:gexp-lean
Birbiriyle değişmeli matrisler için binom teoremi geçerlidir, dolayısıyla
$$ \sum_{m \ge 0} \frac{(A + B)^m}{m!} = \sum_{m \ge 0} \sum_{k = 0}^{m} \frac{A^k}{k!} \frac{B^{m - k}}{(m - k)!} = e^A e^B . $$
Çift seri mutlak yakınsar, dolayısıyla terimlerinin sırası serbesttir. Mathlib'de bu, tek bir teoremdir.

```lean
import Mathlib.Analysis.Normed.Algebra.MatrixExponential

open Matrix NormedSpace

theorem exp_add_of_commuting {n : Type*} [Fintype n] [DecidableEq n]
    (A B : Matrix n n ℂ) (h : A * B = B * A) :
    exp (A + B) = exp A * exp B :=
  Matrix.exp_add_of_commute A B h
```

`h` varsayımı `Commute A B` tipinde bir terimdir. Dosya Mathlib ile kontrol edilmiştir.
:::
