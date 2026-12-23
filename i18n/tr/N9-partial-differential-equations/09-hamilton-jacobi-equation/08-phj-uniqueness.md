---
title: "Hangi çözüm"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/08-phj-uniqueness.md
source_hash: "51cbdea6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hopf-Lax formülü, verileri alan ve denklemi hemen her yerde sağlayan bir Lipschitz fonksiyonu verir. Böyle başka bir fonksiyon yok mudur?

::: example ex:phj-two-solutions (0 verileriyle iki çözüm)
$n = 1$, $H(p) = \frac12 p^2$ ve $g = 0$ olsun. Hopf-Lax formülü $u = 0$ verir. Ama şu fonksiyon
$$ v(x, t) = \min\big( 0, \; |x| - \tfrac t2 \big) $$ {#eq:phj-second}
da $v(x, 0) = 0$ ile Lipschitz'dir. $|x| > \frac t2$ için $0$'dır. $0 < |x| < \frac t2$ için $v_t = -\frac12$ ve $v_x = \pm 1$'dir, dolayısıyla $v_t + \frac12 (v_x)^2 = 0$ olur. Demek ki denklem hemen her yerde sağlanır. @fig:phj-two-solutions içindeki resim iki fonksiyonu da gösteriyor.
:::

::: figure fig:phj-two-solutions {fig=n9-phj-two-solutions width=0.95}
$0$ verileriyle, $u_t + \frac12 (u_x)^2 = 0$'ın hemen her yerde anlamındaki iki Lipschitz çözümü. (a) $(x, t)$ düzleminde $v = \min(0, |x| - \frac t2)$, boyalı $|x| < \frac t2$ kamasında negatiftir. İnce çizgiler karakteristikler, sayılar ise $v_x$ eğimleridir. (b) $t = 2$ anındaki grafikler. Hopf-Lax çözümü $0$'dır. $v$'nin grafiğinin $x = 0$'da aşağı bakan bir köşesi vardır.
:::

Köşeleri karşılaştırın. $-|x| - \frac t2$ çözümünün yukarı bakan bir köşesi vardır ve karakteristikler iki yandan onun içine girer. $v$'nin köşesi aşağı bakar. Karakteristikler ondan çıkar ve verilerdeki hiçbir şey ne taşıyacaklarını belirlemez. Sonraki koşul böyle köşeleri yasaklar.

::: definition def:phj-semiconcave (Yarı içbükey fonksiyon)
Sürekli bir $f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonuna, şu sağlanıyorsa, $C \ge 0$ sabitiyle **yarı içbükey** (semiconcave) denir:
$$ f(x + z) - 2f(x) + f(x - z) \le C|z|^2 \qquad \text{şunların hepsi için: } x, z \in \mathbb{R}^n . $$ {#eq:phj-semiconcave}
:::

::: lean def:phj-semiconcave
:::

$f$, $C^2$ sınıfındansa bu, $D^2f$'nin bütün özdeğerlerinin en çok $C$ olması demektir. Yukarı bakan bir köşeye izin verilir ve $-|x|$'in sabiti $0$'dır. $|x|$ fonksiyonu yarı içbükey değildir, çünkü $x = 0$'da sol taraf $2|z|$'dir.

$H$'den daha fazlasına ihtiyacımız var. Bütün $p, w \in \mathbb{R}^n$'ler için $w \cdot D^2H(p)w \ge \theta|w|^2$ ise, bir $H \in C^2(\mathbb{R}^n)$ fonksiyonuna $\theta > 0$ sabitiyle [düzgün dışbükey]{.idx} denir. O zaman Taylor formülü gereğince $H(p) \ge H(0) + DH(0) \cdot p + \frac\theta2 |p|^2$ olur, dolayısıyla $H$ dışbükey ve süperlineerdir.

::: proposition prop:phj-semiconcave (Hopf-Lax çözümü yarı içbükeydir) {lean="none: needs the Hopf-Lax formula with a uniformly convex Hamiltonian, which Mathlib does not have"}
$H \in C^2(\mathbb{R}^n)$, $\theta$ sabitiyle düzgün dışbükey, $g$ Lipschitz ve $u$, @eq:phj-hopf-lax fonksiyonu olsun. O zaman $t > 0$ için $u(\cdot, t)$ fonksiyonu $\frac{1}{\theta t}$ sabitiyle yarı içbükeydir.
:::

::: proof
$\bar p = \frac12 (p_1 + p_2)$ olsun. $\bar p$ noktasında Taylor formülü $H(p_i) \ge H(\bar p) + DH(\bar p) \cdot (p_i - \bar p) + \frac\theta2 |p_i - \bar p|^2$ verir. İki eşitsizliğin ortalaması şudur:
$$ H(\bar p) \le \tfrac12 H(p_1) + \tfrac12 H(p_2) - \tfrac\theta8 |p_1 - p_2|^2 . $$ {#eq:phj-midpoint}
Şimdi $q_1, q_2 \in \mathbb{R}^n$ ve $\bar q = \frac12 (q_1 + q_2)$ olsun ve $p_i$, $L(q_i)$ için bir maksimum noktası olsun. $p_1 \cdot q_1 + p_2 \cdot q_2 = 2\bar p \cdot \bar q + \frac12 (p_1 - p_2) \cdot (q_1 - q_2)$ olduğundan şu elde edilir:
$$ \begin{aligned} \tfrac12 L(q_1) + \tfrac12 L(q_2) &= \tfrac12 (p_1 \cdot q_1 + p_2 \cdot q_2) - \tfrac12 H(p_1) - \tfrac12 H(p_2) \\ &\le \bar p \cdot \bar q - H(\bar p) + \tfrac14 (p_1 - p_2) \cdot (q_1 - q_2) - \tfrac\theta8 |p_1 - p_2|^2 \\ &\le L(\bar q) + \tfrac{1}{8\theta} |q_1 - q_2|^2 . \end{aligned} $$
Son adım $\frac14 ab \le \frac\theta8 a^2 + \frac{1}{8\theta} b^2$'yi kullanır.

$y$, $u(x, t)$ için bir minimum noktası olsun. $q_1 = \frac{x + z - y}{t}$, $q_2 = \frac{x - z - y}{t}$ ve $\bar q = \frac{x - y}{t}$ ile, $x + z$ ve $x - z$ için aynı $y$'yi kullanırız:
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le t \big( L(q_1) - 2L(\bar q) + L(q_2) \big) \le \frac{t}{4\theta} \Big| \frac{2z}{t} \Big|^2 = \frac{|z|^2}{\theta t} . $$
:::

Sabit iyileştirilemez: $H = \frac12 p^2$ ve $g = |x|$ için $x = 0$ yakınında $u_{xx} = \frac1t$ olan $u = \frac{x^2}{2t}$'yi bulmuştuk. Sabit $g$'ye bağlı değildir.

::: theorem thm:phj-unique (Teklik) {lean="none: needs the Hopf-Lax formula and the semiconcavity estimate, which Mathlib does not have"}
$H \in C^2(\mathbb{R}^n)$ düzgün dışbükey, $g \colon \mathbb{R}^n \to \mathbb{R}$ de Lipschitz olsun. O zaman $\mathbb{R}^n \times [0, \infty)$ üzerinde şu üç özelliğe sahip tek bir Lipschitz $u$ fonksiyonu vardır:

1. bütün $x$'ler için $u(x, 0) = g(x)$'tir;
2. $\mathbb{R}^n \times (0, \infty)$'un hemen her noktasında $u_t + H(\nabla u) = 0$'dır;
3. öyle bir $C$ vardır ki her $t > 0$ için $u(\cdot, t)$, $C(1 + \frac1t)$ sabitiyle yarı içbükeydir.

Bu, @eq:phj-hopf-lax fonksiyonudur.
:::

::: proof
@eq:phj-hopf-lax fonksiyonu, @thm:phj-hopf-lax, @prop:phj-rademacher ve @prop:phj-semiconcave gereğince bu özelliklere sahiptir. Şimdi $u$ ve $v$, ortak bir $K$ Lipschitz sabitiyle ve 3. özellikte ortak bir $C$ ile, bu özelliklere sahip iki fonksiyon olsun. $w = u - v$ olsun. Bu fonksiyon, katsayısının diverjansı üstten sınırlı olan doğrusal bir taşıma denklemini sağlar. Bu sınır, $w$'nin bir koni üzerindeki bir integralini denetim altında tutar.

Adım 1: $w$ için doğrusal bir denklem. Hemen her noktada $u$ ve $v$ türevlenebilirdir ve denklemi sağlar. Orada şu geçerlidir:
$$ w_t = -\big( H(\nabla u) - H(\nabla v) \big) = -b \cdot \nabla w , \qquad b = \int_0^1 DH\big( r\nabla u + (1 - r)\nabla v \big) \, dr , $$
çünkü $H(r\nabla u + (1 - r)\nabla v)$'nin $r$'ye göre türevi $DH(\dots) \cdot \nabla w$'dir. $|\nabla u|, |\nabla v| \le K$ olduğundan $R = 1 + \max_{|p| \le K} |DH(p)|$ ile $|b| \le R$'dir.

Adım 2: yumuşatma. $\varphi_\varepsilon$, $x$'e göre bir yumuşatıcı ve $u^\varepsilon(x, t) = \int \varphi_\varepsilon(y)u(x - y, t) \, dy$ olsun. $t > 0$ için bunun aşağıdaki özellikleri vardır ve $v^\varepsilon$ da bunlara sahiptir.

- $u^\varepsilon$, $x$'e göre pürüzsüzdür ve $|\nabla u^\varepsilon| \le K$'dir. $x$'e göre türevleri $(x, t)$'ye göre süreklidir, çünkü $\varphi_\varepsilon$ üzerine aktarılabilirler.
- Bütün özdeğerlerin en çok bu sayı olması anlamında $D^2u^\varepsilon \le C(1 + \frac1t)I$'dir. Gerçekten, $u(\cdot, t)$ için @eq:phj-semiconcave, aynı sabitle, $u^\varepsilon(\cdot, t)$ ortalamasına geçer. Yarı içbükeylik burada devreye girer.
- Hemen her $t$ için, $\varepsilon \to 0$ iken, hemen her $x$ için $\nabla u^\varepsilon(x, t) \to \nabla u(x, t)$ olur. Fubini teoremi gereğince hemen her $t$ için $u$, hemen her $x$ için $(x, t)$'de türevlenebilirdir. Böyle bir $t$ için $u(\cdot, t)$'nin fark bölümleri $K$ ile sınırlıdır, dolayısıyla baskın yakınsaklık $\nabla u^\varepsilon = \varphi_\varepsilon * \nabla u$ verir. Bu, her Lebesgue noktasında, dolayısıyla hemen her yerde $\nabla u$'ya yakınsar (@prop:ldiff-approximate-identity).

$b_\varepsilon = \int_0^1 DH(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) \, dr$ olsun. O zaman $|b_\varepsilon| \le R$'dir ve iki gradyanın da yakınsadığı her yerde $b_\varepsilon \to b$ olur, çünkü $DH$ süreklidir ve $|p| \le K$ için sınırlıdır. $H$, $C^2$ sınıfından olduğu için integral altında türev alabiliriz (@lem:li-differentiate-under):
$$ \operatorname{div} b_\varepsilon = \int_0^1 \operatorname{tr}(AM) \, dr , \qquad A = D^2H(r\nabla u^\varepsilon + (1 - r)\nabla v^\varepsilon) , \quad M = rD^2u^\varepsilon + (1 - r)D^2v^\varepsilon . $$
$m = C(1 + \frac1t)$ olsun. $A$ ve $mI - M$ matrislerinin negatif özdeğeri yoktur: bunun nedeni $A$ için $H$'nin dışbükey olması, $mI - M$ için ise yukarıdaki sınırdır. Böyle iki matrisin çarpımının izi negatif değildir. Demek ki $\operatorname{tr}(AM) \le m\operatorname{tr}A \le mn\Lambda$'dır; burada $\Lambda$, $|p| \le K$ için $D^2H(p)$'nin en büyük özdeğeridir. $H$, $C^2$ sınıfından olduğu için sonludur. $C_1 = Cn\Lambda$ ile şunu elde ederiz:
$$ \operatorname{div} b_\varepsilon \le C_1 \big( 1 + \tfrac1t \big) . $$ {#eq:phj-divergence}

Adım 3: bir koni üzerinde bir integral. $\phi \ge 0$ olmak üzere $\phi \in C^1(\mathbb{R})$ ve $W = \phi(w)$ olsun. $W$ sınırlı kümeler üzerinde Lipschitz'dir ve zincir kuralı gereğince hemen her yerde $W_t + b \cdot \nabla W = 0$'dır. $x_0$'ı ve $t_0 > 0$'ı sabit tutun. $\psi(x, t) = \max( 0, R(t_0 - t) - |x - x_0| )$ ağırlığı $|x - x_0| < R(t_0 - t)$ konisinin dışında $0$'dır. Lipschitz'dir ve koninin içinde, $x \ne x_0$ için, $\psi_t = -R$ ve $|\nabla\psi| = 1$'dir. Demek ki hemen her yerde $\psi_t + R|\nabla\psi| = 0$'dır. $0 \le t \le t_0$ için $e(t) = \int \psi(x, t)W(x, t) \, dx$ olsun. $\psi W$ fonksiyonu Lipschitz'dir ve sınırlı bir kümenin dışında $0$'dır. Demek ki $e$ Lipschitz'dir. Hemen her $t$ için, $\psi W$'nin $t$'ye göre fark bölümleri hemen her $x$ için yakınsar ve sınırlıdır, dolayısıyla baskın yakınsaklık gereğince $e'(t) = \int (\psi_tW + \psi W_t) \, dx$ olur. $W_t = -b_\varepsilon \cdot \nabla W + (b_\varepsilon - b) \cdot \nabla W$'yi yerine koyarız. Sabit tutulan $t$ için $\psi Wb_\varepsilon$ Lipschitz fonksiyonu kompakt desteklidir, dolayısıyla diverjansının integrali $0$'dır: önce her terimin kendi değişkeni boyunca integralini alın ve @thm:ldiff-ftc teoremini kullanın. Demek ki $-\int \psi b_\varepsilon \cdot \nabla W = \int W(\psi \operatorname{div} b_\varepsilon + b_\varepsilon \cdot \nabla\psi)$'dir ve şu elde edilir:
$$ e'(t) = \int W(\psi_t + b_\varepsilon \cdot \nabla\psi) \, dx + \int \psi W \operatorname{div} b_\varepsilon \, dx + \int \psi (b_\varepsilon - b) \cdot \nabla W \, dx . $$
Birinci integral en çok $\int W(\psi_t + R|\nabla\psi|) = 0$'dır, çünkü $W \ge 0$'dır. İkincisi @eq:phj-divergence gereğince en çok $C_1(1 + \frac1t)e(t)$'dir, çünkü $\psi W \ge 0$'dır.

Adım 4: $\varepsilon \to 0$ limiti. Hemen her $t$ için üçüncü integral, baskın yakınsaklık gereğince, $\varepsilon \to 0$ iken $0$'a yakınsar. İntegrallenen fonksiyon hemen her $x$ için $0$'a yakınsar ve mutlak değeri en çok, sınırlı ve desteği sınırlı bir fonksiyon olan $2R \, \psi|\nabla W|$'dir. Öteki terimler artık $\varepsilon$ içermez. Demek ki şu elde edilir:
$$ e'(t) \le C_1 \big( 1 + \tfrac1t \big) e(t) \qquad \text{şu değerlerin hemen hepsi için: } t \in (0, t_0) . $$ {#eq:phj-gronwall}

Adım 5: $w = 0$. $\frac1t$ çarpanı $0$'da integrallenebilir değildir, dolayısıyla küçük $t$ için $e = 0$ olmasına ihtiyacımız var. $w(x, 0) = 0$ olduğundan ve $w$'nin Lipschitz sabiti $2K$ olduğundan $|w(x, t)| \le 2Kt$'dir. $0 < \sigma < t_0$ olsun ve $\phi(w) = \max(0, |w| - 2K\sigma)^2$ alın. O zaman $t \le \sigma$ için $W = 0$ ve $e(\sigma) = 0$'dır. $\sigma \le t \le t_0$ için $c = C_1(1 + \frac1\sigma)$ olsun. @eq:phj-gronwall gereğince $e^{-ct}e(t)$ Lipschitz fonksiyonunun türevi hemen her yerde en çok $0$'dır, dolayısıyla bu fonksiyon büyümez ve $e(t) \le 0$'dır. Bu yüzden konide $W = 0$, yani orada $|w| \le 2K\sigma$'dır. Bu, her küçük $\sigma$ için geçerlidir, dolayısıyla konide $w = 0$'dır. $(x_0, t_0)$ noktası keyfîydi ve koniler $\mathbb{R}^n \times (0, \infty)$'u örter.
:::

$H$ üzerindeki varsayımların ayrı görevleri vardır. $D^2H$ için alttan $\theta$ sınırı yarı içbükey çözümü verir. Böyle iki çözümün karşılaştırılması için $D^2H \ge 0$ ve üstten $\Lambda$ sınırı yeter. Dışbükey olmayan $H$ için Crandall ve Lions viskozite çözümlerini tanımladı [@crandalllions1983]. N17 onları sunar.

@eq:phj-cauchy problemi artık @def:pcl-well-posed anlamında iyi konulmuştur. Sınırlı Lipschitz veriler için bu sınıftan tek bir çözüm vardır ve bu çözüm $\sup |g - g_1|$ uzaklığında $g$'ye sürekli bağlıdır (@exr:phj-stability).

::: check chk:phj-uniqueness
1. $\min(x, -2x)$, $\mathbb{R}$ üzerinde yarı içbükey midir? Ya $\cos x$? Sabitler verin.
2. @ex:phj-two-solutions örneğinin $v$'si hangi noktalarda @eq:phj-semiconcave koşulunu her $C$ için bozar?
:::
