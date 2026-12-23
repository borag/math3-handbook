---
title: "Yerel izometriler ve örtüler"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/06-hori-coverings.md
source_hash: "1c8491eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F \colon M \to N$, boyutları aynı $n$ olan manifoldlar arasında bir yerel izometri olsun. $F$ jeodezikleri jeodeziklere götürür. Açık birim diskin düzleme içerme dönüşümünün gösterdiği gibi, örten olmak zorunda değildir. Orada diskin bir jeodeziği durur, görüntüsü ise sürer. $M$ tamsa bu olamaz.

::: theorem thm:hori-covering (Tam manifoldlardan yerel izometriler)
$M$ boş olmayan tam bir Riemann manifoldu, $N$ bağlantılı bir Riemann manifoldu ve $F \colon M \to N$ bir yerel izometri olsun. O zaman $N$ tamdır ve $F$, $M$'den $N$ üzerine bir örtü dönüşümüdür.
:::

::: proof
*Jeodeziklerin yükseltmeleri.* $x \in M$ olsun ve $\sigma$, $N$'nin $\sigma(0) = F(x)$ olan bir jeodeziği olsun. $v \in T_xM$, $dF_x v = \sigma'(0)$ olan vektör olsun. $\gamma_v$ jeodeziği bütün zamanlar için tanımlıdır ve $F \circ \gamma_v$, $N$'nin $0$'da $\sigma$ ile aynı noktadan aynı hız vektörüyle geçen bir jeodeziğidir. Dolayısıyla $\sigma$ bütün zamanlara genişler, $\sigma = F \circ \gamma_v$'dir ve $\gamma_v$, $\sigma$'nın $x$'ten çıkan bir jeodeziğe biricik yükseltmesidir. Demek ki $\exp_{F(x)}$, $T_{F(x)}N$'nin tamamı üzerinde tanımlıdır ve
$$ F(\exp_x v) = \exp_{F(x)}(dF_x v) \qquad (v \in T_xM) . $$ {#eq:hori-lift}

*$N$ tamdır ve $F$ örtendir.* $x \in M$'yi sabit tutun ve $y = F(x)$ olsun. $\exp_y$, $T_yN$'nin tamamı üzerinde tanımlı ve $N$ bağlantılı olduğundan @thm:hori-hopf-rinow tek bir $y$ noktasıyla uygulanır. Teorem, $N$'nin tam olduğunu ve $N$'nin her noktasının bir $w$ için $\exp_y w$ olduğunu söyler. @eq:hori-lift gereğince bu, $dF_x v = w$ ile $F(\exp_x v)$'dir.

*Yapraklar.* $q \in N$ olsun ve $B = \exp_q(B_\varepsilon(0))$ bir normal yuvar olsun. $\alpha \in F^{-1}(q)$ için, $B_\varepsilon(0) \subset T_\alpha M$ yuvarıyla $U_\alpha = \exp_\alpha(B_\varepsilon(0))$ olsun. $B$'nin $U_\alpha$ yapraklarıyla düzgün örtüldüğünü gösteriyoruz.

*Her yaprak $B$'nin üzerine gider.* @eq:hori-lift gereğince $F \circ \exp_\alpha = \exp_q \circ \, dF_\alpha$'dır. $B_\varepsilon(0)$ üzerinde sağ taraf $B$ üzerine bir difeomorfizmadır, çünkü $dF_\alpha$, $T_\alpha M$'deki yuvarı $T_qN$'deki yuvarın üzerine götürür. Dolayısıyla $\exp_\alpha$, $B_\varepsilon(0)$ üzerinde birebirdir ve türevi orada tersinirdir. Demek ki $U_\alpha$ açıktır, $\exp_\alpha \colon B_\varepsilon(0) \to U_\alpha$ bir difeomorfizmadır ve $F \colon U_\alpha \to B$ de öyledir.

*Yapraklar $F^{-1}(B)$'yi örter.* $F(x) \in B$ olsun. O zaman $|w| < \varepsilon$ ile $F(x) = \exp_q w$'dir. $\sigma(t) = \exp_q((1 - t)w)$, $F(x)$'ten $q$'ya giden jeodezik olsun. Onun $x$'ten çıkan $\tilde{\sigma}$ yükseltmesinin ucu $\alpha = \tilde{\sigma}(1) \in F^{-1}(q)$'dur. $t \mapsto \tilde{\sigma}(1 - t)$ jeodeziği $\alpha$'da başlar, hızı $|w| < \varepsilon$'dur ve $1$ anında $x$'e varır. Dolayısıyla $x \in U_\alpha$'dır (@fig:hori-covering).

*Yapraklar ayrıktır.* $x \in U_\alpha \cap U_\beta$ olsun, yani $|v|, |v'| < \varepsilon$ ile $x = \exp_\alpha v = \exp_\beta v'$ olsun. @eq:hori-lift gereğince $\exp_q(dF_\alpha v) = \exp_q(dF_\beta v')$'dür, dolayısıyla $dF_\alpha v = dF_\beta v' = w$'dir. $\exp_\alpha((1 - t)v)$ ve $\exp_\beta((1 - t)v')$ jeodeziklerinin ikisi de $x$'te başlar ve $\sigma(t) = \exp_q((1 - t)w)$'nin yükseltmesidir. Böyle yalnız bir yükseltme vardır, dolayısıyla uçları aynıdır: $\alpha = \beta$.
:::

::: figure fig:hori-covering {fig=g8-hori-covering width=1.0}
@thm:hori-covering teoreminin ispatında, bir düz simidin düzlemle örtülmesi. (a) $B$ yuvarının üzerindeki dört yaprak. $\sigma$'nın $x$'ten çıkan yükseltmesi $\alpha$'da biter, dolayısıyla $x$, $U_\alpha$ yaprağındadır. (b) $q$ çevresindeki $B$ yuvarı ve $F(x)$'ten $q$'ya giden $\sigma$ jeodeziği.
:::

::: corollary cor:hori-covering-complete (Tam manifoldların örtüleri)
$\pi \colon \tilde{M} \to M$ hem bir örtü dönüşümü hem bir yerel izometri olsun; $M$ bağlantılı olsun ve $\tilde{M}$ boş olmasın. O zaman $\tilde{M}$ ancak ve ancak $M$ tamsa tamdır.
:::

::: proof
$\tilde{M}$ tamsa teorem gereğince $M$ de tamdır. $M$ tam olsun ve $\tilde{\gamma}$, $\tilde{M}$'nin $\tilde{\gamma}(0) = x$ olan bir jeodeziği olsun. $M$'nin $\pi \circ \tilde{\gamma}$'yı içeren $\gamma$ jeodeziği bütün zamanlar için tanımlıdır. @cor:covr-path-lifting gereğince $x$'ten çıkan ve $\mathbb{R}$ üzerinde tanımlı olan bir yükseltmesi vardır. $\pi$ bir yerel izometri olduğundan bu yükseltme bir jeodeziktir ve $\tilde{\gamma}$'yı genişletir.
:::

Demek ki kompakt bir Riemann manifoldunun evrensel örtüsü, @prop:rmet-covering-metric içindeki metrikle tamdır.

::: example ex:hori-hyperbolic-cylinder (Hiperbolik silindir)
$\lambda > 1$ için $z \mapsto \lambda^k z$, $k \in \mathbb{Z}$, dönüşümleri, $(dx^2 + dy^2)/y^2$ metriğiyle $\mathbb{H}^2$ yarı düzleminin izometrileridir. $C_\lambda$ bölüm uzayı @prop:rmet-covering-metric gereğince bir yüzeydir ve @cor:hori-covering-complete gereğince tamdır. $s \in \mathbb{R}$ ve $0 < \varphi < \pi$ ile $z = e^{s + i\varphi}$ koordinatlarında metrik şudur:
$$ \frac{ds^2 + d\varphi^2}{\sin^2\varphi} , $$ {#eq:hori-cylinder}
ve $C_\lambda$, $s$ ile $s + \log\lambda$ özdeşleştirildiğinde ortaya çıkar. Demek ki $S^1 \times \mathbb{R}$'ye difeomorftur. Kısım 6.7 onun kapalı jeodeziğini bulur.
:::

$N$ basit bağlantılı ve $M$ bağlantılı ise bir $M \to N$ örtü dönüşümü bir homeomorfizmadır (@cor:covr-simply-connected-lift). Bu durumda @thm:hori-covering içindeki $F$ bir izometridir. Bölüm 8 bunu, eğriliği $K \le 0$ olan bir manifoldun üstel dönüşümü için, Bölüm 10 ise sabit eğrilikli tam manifoldlar için kullanır.

::: check chk:hori-coverings
1. İspat, @thm:hori-hopf-rinow teoremini neden tek noktalı biçimiyle kullanır?
2. $M$'nin iki bileşeni olsun. Teoremdeki $F$'nin bunlar üzerindeki yaprak sayıları farklı olabilir mi?
3. $N$ tam ise ve $M$ tam değilse teorem geçerli midir?
:::
