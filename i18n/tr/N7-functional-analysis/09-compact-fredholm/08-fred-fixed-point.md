---
title: "Schauder sabit nokta teoremi"
source: content/N7-functional-analysis/09-compact-fredholm/08-fred-fixed-point.md
source_hash: "8d51ed3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompaktlık, doğrusal olmayan denklemlerde de yardımcı olur. N3, Brouwer teoremini ifade etti: $\mathbb{R}^n$'nin kapalı birim yuvarının kendi içine her sürekli dönüşümünün bir sabit noktası vardır (@thm:cmap-brouwer). Schauder aynısını 1930'da Banach uzaylarının kompakt dışbükey kümeleri için ispatladı [@schauder1930]. İspat, dönüşüme sonlu boyutlu kümeler üzerindeki dönüşümlerle yaklaşır. Bu kısımda skalerler gerçektir. Karmaşık normlu bir uzay aynı zamanda gerçek bir normlu uzaydır, dolayısıyla bu bir kısıtlama değildir.

::: lemma lem:fred-brouwer-convex (Kompakt dışbükey kümeler için Brouwer teoremi) {lean="none: Mathlib has no fixed point theorem of Brouwer"}
$E$ sonlu boyutlu gerçek bir normlu uzay ve $C \subseteq E$ boş olmayan, kompakt ve dışbükey olsun. O zaman her sürekli $f \colon C \to C$ dönüşümünün bir sabit noktası vardır.
:::

::: proof
$E$'nin bir tabanı, $E$'den $\mathbb{R}^n$ üzerine doğrusal birebir örten bir dönüşüm verir. Bu, @cor:nsp-finite-dim gereğince bir homeomorfizmadır, dolayısıyla Öklid normuyla $E = \mathbb{R}^n$ alabiliriz. O zaman $C$ kapalı bir $\bar B$ yuvarının içindedir ve $\bar B$ birim yuvara homeomorf olduğundan Brouwer teoremi $\bar B$ için geçerlidir. $x \in \bar B$ için $r(x)$, $C$'nin $x$'e en yakın noktası olsun (@thm:lsp-projection). $x, x' \in \bar B$ için bu teoremin 2. maddesi $\langle x - r(x), r(x') - r(x) \rangle \le 0$ ve $\langle x' - r(x'), r(x) - r(x') \rangle \le 0$ verir. Bunlar toplanınca şu elde edilir:
$$ \lVert r(x) - r(x') \rVert^2 \le \langle x - x', r(x) - r(x') \rangle \le \lVert x - x' \rVert \, \lVert r(x) - r(x') \rVert . $$
Demek ki $r$ süreklidir ve $f \circ r$, $\bar B$'yi sürekli olarak $C \subseteq \bar B$ içine gönderir. Bunun bir $x$ sabit noktası vardır. O zaman $x \in C$, dolayısıyla $r(x) = x$ ve $f(x) = x$ olur.
:::

@fig:fred-schauder içindeki resim, dışbükey bir kümenin kendi içine bir dönüşümünü sabit noktasıyla birlikte ve sıradaki ispatın sonlu boyutlu yaklaşımını gösteriyor.

::: figure fig:fred-schauder {fig=n7-fred-schauder width=0.95}
Solda: kapalı bir diskin kendi içine sürekli bir $f$ dönüşümü, $p$ noktalarından $f(p)$'ye oklarla çizilmiş olarak, ve onun sabit noktası. Sağda: @thm:fred-schauder-fixed-point teoreminin ispatındaki yaklaşım. $x_i$ noktaları kümenin bir $\varepsilon$-ağını oluşturur ve $P_\varepsilon(x)$, $x$'e uzaklığı $\varepsilon$'dan küçük olan $x_i$'lerin bir ortalamasıdır, dolayısıyla bunların dışbükey örtüsünün içindedir.
:::

::: theorem thm:fred-schauder-fixed-point (Schauder sabit nokta teoremi) {lean="none: the proof needs the fixed point theorem of Brouwer, which Mathlib does not have"}
1. $C$, normlu bir $X$ uzayının boş olmayan kompakt dışbükey bir alt kümesi olsun. Her sürekli $f \colon C \to C$ dönüşümünün bir sabit noktası vardır.
2. $D$, bir $X$ Banach uzayının boş olmayan kapalı sınırlı dışbükey bir alt kümesi ve $f \colon D \to D$, $f(D)$ göreli kompakt olan sürekli bir dönüşüm olsun. O zaman $f$'nin bir sabit noktası vardır.
:::

Bu, **Schauder sabit nokta teoremi**dir (Schauder fixed point theorem).

::: proof
1. $\varepsilon > 0$ olsun. $C$ kompakt olduğundan, her $x \in C$ için bir $i$ ile $\lVert x - x_i \rVert < \varepsilon$ olacak biçimde $x_1, \dots, x_m \in C$ noktaları vardır. $\mu_i(x) = \max(0, \varepsilon - \lVert x - x_i \rVert)$ koyun. Her $\mu_i$ süreklidir ve $x \in C$ için $\sum_i \mu_i(x) > 0$'dır. Şöyle tanımlayın:
$$ P_\varepsilon(x) = \frac{\sum_i \mu_i(x) \, x_i}{\sum_i \mu_i(x)} . $$
$P_\varepsilon$, $C$ üzerinde süreklidir ve değerleri $x_1, \dots, x_m$'nin $C_\varepsilon$ dışbükey örtüsündedir. $C_\varepsilon$, $C$'nin içindedir ve $\mathbb{R}^m$'nin standart simpleksinin sürekli bir dönüşüm altındaki görüntüsü olarak kompakttır. Ayrıca $P_\varepsilon(x)$, $\lVert x_i - x \rVert < \varepsilon$ olan $x_i$ noktalarının dışbükey bir bileşimi olduğundan $\lVert P_\varepsilon(x) - x \rVert < \varepsilon$ olur. $x_i$'lerin germesinde @lem:fred-brouwer-convex gereğince, $C_\varepsilon$'un kendi içine $P_\varepsilon \circ f$ dönüşümünün bir $x_\varepsilon$ sabit noktası vardır. O zaman $\lVert f(x_\varepsilon) - x_\varepsilon \rVert = \lVert f(x_\varepsilon) - P_\varepsilon(f(x_\varepsilon)) \rVert < \varepsilon$ olur. $\varepsilon = 1/k$ alın. $x_{1/k}$'lerin bir alt dizisi bir $x \in C$'ye yakınsar ve süreklilik gereğince $f(x) = x$ olur.
2. $C_0$, $f(D)$'nin dışbükey örtüsünün kapanışı olsun. $D$ kapalı ve dışbükey olduğundan $C_0 \subseteq D$ ve $f(C_0) \subseteq f(D) \subseteq C_0$ olur. $f(D)$ kümesi tümüyle sınırlıdır. $N$ onun sonlu bir $\varepsilon$-ağı olsun. $N$'nin dışbükey örtüsü, 1. maddedeki gibi kompakttır, dolayısıyla sonlu bir $\varepsilon$-ağı vardır. $f(D)$'nin noktalarının her $\sum_j t_j s_j$ dışbükey bileşiminin, $n_j \in N$ ve $s_j$'ye uzaklığı $\varepsilon$'dan küçük olmak üzere, $\sum_j t_j n_j$'ye uzaklığı $\varepsilon$'dan küçüktür. Demek ki o ağ, $f(D)$'nin dışbükey örtüsünün bir $2 \varepsilon$-ağıdır. Böylece $C_0$ kapalı ve tümüyle sınırlıdır ve @cor:cpt-closed-totally-bounded gereğince kompakttır. Madde 1'i $C_0$ üzerinde $f$'ye uygulayın.
:::

## İki denklem

N3, Peano teoremini Euler çokgenleriyle ispatladı (@thm:asc-peano ve sistemler için @exr:asc-peano-rn). Schauder teoremi, yaklaşık çözümler olmadan, ikinci bir ispat verir.

::: corollary cor:fred-peano (Sistemler için Peano teoremi) {lean="none: the proof needs the fixed point theorem of Schauder; Mathlib has only the theorem of Picard and Lindelöf, which needs a Lipschitz condition"}
$t_0 \in \mathbb{R}$, $u_0 \in \mathbb{R}^n$ ve $a, r, b > 0$ olsun. $G$, $R = [t_0, t_0 + a] \times \{ u : |u - u_0| \le r \}$ üzerinde sürekli olsun ve $R$ üzerinde $|G| \le b$ olsun. $h = \min(a, r/b)$ koyun. O zaman $u' = G(t, u)$, $u(t_0) = u_0$ probleminin $J = [t_0, t_0 + h]$ üzerinde bir çözümü vardır.
:::

::: proof
$D$, her $t$ için $|u(t) - u_0| \le r$ olan sürekli $u \colon J \to \mathbb{R}^n$ fonksiyonlarının kümesi olsun. Bu, supremum normlu $C(J, \mathbb{R}^n)$ Banach uzayının kapalı sınırlı dışbükey bir alt kümesidir. $u \in D$ için şöyle tanımlayın:
$$ (\Phi u)(t) = u_0 + \int_{t_0}^t G(s, u(s)) \, ds . $$
O zaman $|(\Phi u)(t) - u_0| \le b h \le r$, dolayısıyla $\Phi(D) \subseteq D$ olur. Ayrıca $|(\Phi u)(t) - (\Phi u)(t')| \le b |t - t'|$'dür. Demek ki $\Phi(D)$ sınırlı ve eş süreklidir ve her koordinata uygulanan @thm:asc-arzela-ascoli gereğince göreli kompakttır. $G$, kompakt $R$ kümesi üzerinde düzgün süreklidir. Demek ki düzgün $u_k \to u$ yakınsaması $G(s, u_k(s)) \to G(s, u(s))$ yakınsamasını düzgün olarak verir ve $\Phi u_k \to \Phi u$ olur. @thm:fred-schauder-fixed-point gereğince bir $u \in D$ için $\Phi u = u$'dur ve bu $u$ problemi çözer.
:::

Teorem yalnızca varlık verir. $u' = 2 \sqrt{|u|}$, $u(0) = 0$ probleminin $u = 0$ ve $u = t^2$ çözümleri vardır, dolayısıyla tek bir çözüm veren büzülme ilkesi ona uygulanamaz.

::: corollary cor:fred-nonlinear (Doğrusal olmayan bir integral denklemi) {lean="none: an application of the fixed point theorem of Schauder, which Mathlib does not have"}
$k$, $[0, 1]^2$ üzerinde sürekli ve $g \in C[0, 1]$ olsun; değerleri gerçek olsun. O zaman
$$ u(x) = g(x) + \int_0^1 k(x, y) \sin u(y) \, dy $$
denkleminin bir $u \in C[0, 1]$ çözümü vardır.
:::

::: proof
$\Phi u$ sağ yan ve $m = \max |k|$ olsun. O zaman her $u \in C[0, 1]$ için $\lVert \Phi u \rVert_\infty \le \lVert g \rVert_\infty + m$ olur. Demek ki $\Phi$, $\lVert g \rVert_\infty + m$ yarıçaplı kapalı $D$ yuvarını kendi içine gönderir. $T$, $k$'nin $C[0, 1]$ üzerindeki, @thm:asc-integral-operator gereğince kompakt olan integral operatörü olsun. O zaman $\Phi u = g + T(\sin \circ u)$'dur ve $\sin \circ u$ kapalı birim yuvarın içindedir. Demek ki $\Phi(D)$ göreli kompakttır. $|\sin s - \sin t| \le |s - t|$ olduğundan $u \mapsto \sin \circ u$ dönüşümü süreklidir, dolayısıyla $\Phi$ de süreklidir. @thm:fred-schauder-fixed-point teoremini uygulayın.
:::

Çekirdek istediğimiz kadar büyük olabilir. N3'ün büzülme ilkesi $m < 1$ iken uygulanır. $k = 3$ ve $g = 0$ için her çözüm, $c = 3 \sin c$ olan bir $c$ sabitidir. Demek ki üç çözüm vardır: $c = 0$ ve $c^* \approx 2.2789$ ile $c = \pm c^*$. Bu, N3, Kısım 8.7'nin sözünü yerine getirir: Brouwer teoremi kompakt dışbükey kümelere genişler ve sağ yanları sürekli olup Lipschitz olmayan diferansiyel denklemleri çözer.

::: check chk:fred-fixed-point
1. $\ell^2$'nin kapalı birim yuvarı üzerinde $f(x) = (\sqrt{1 - \lVert x \rVert^2}, x_1, x_2, \ldots)$ olsun. $f$'nin sürekli olduğunu, yuvarı kendi içine gönderdiğini ve sabit noktası olmadığını gösterin. @thm:fred-schauder-fixed-point teoreminin hangi varsayımı sağlanmaz?
2. $u' = 2 \sqrt{|u|}$, $u(0) = 0$'ın $0$ ve $t^2$'den farklı bir çözümünü bulun.
3. $u(x) = \int_0^1 \sin u(y) \, dy$'nin bütün $u \in C[0, 1]$ çözümlerini bulun.
:::
