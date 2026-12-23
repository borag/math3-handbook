---
title: "Uç nokta ve iki ağırlık"
source: content/N13-harmonic-analysis/01-maximal-function/06-hmx-endpoint.md
source_hash: "0218809e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \ne 0$ için maksimal fonksiyon sonsuzda yalnızca $|x|^{-n}$ gibi düşer, dolayısıyla $\mathbb{R}^n$ üzerinde hiçbir zaman integrallenebilir değildir. Sıradaki örnek, tek nedenin bu olmadığını gösterir.

$(0, \frac12)$ üzerinde $f(x) = \frac{1}{x \log^2 x}$, başka yerlerde $f = 0$ olsun. $f$'nin bir ters türevi $\frac{1}{|\log x|}$'tir, dolayısıyla $\lVert f \rVert_1 = \frac{1}{\log 2}$'dir. @exr:ldiff-maximal-log gereğince $0 < x < \frac14$ için $Mf(x) \ge \frac{1}{2x \, |\log x|}$'tir ve bu fonksiyonun $(0, \frac14)$ üzerindeki integrali sonsuzdur. Demek ki $f$ integrallenebilir olduğu hâlde $Mf$, $0$'ın yakınında integrallenebilir değildir. Eksik olan bir logaritmadır: $f \log f$'nin $0$'ın yakınındaki integrali de sonsuzdur.

## Bir yuvar üzerinde integrallenebilirlik

$t > 0$ için $\log^+ t = \max(\log t, 0)$ ve $0 \cdot \log^+ 0 = 0$ yazın.

::: theorem thm:hmx-llogl ($L \log L$ ve maksimal fonksiyon) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
$f \in L^1(\mathbb{R}^n)$ bir $B$ yuvarının dışında $0$ olsun. O zaman $Mf$, ancak ve ancak $|f| \log^+ |f|$ integrallenebilir ise $B$ üzerinde integrallenebilirdir.
:::

Bir yön, zayıf sınırı bütün yükseklikler üzerinden toplar. Bu yakınsar, çünkü $\alpha$ yüksekliğindeki sınır, @eq:hmx-cut-bound içindeki gibi, $f$'nin yalnızca $\frac\alpha2$'nin üstündeki parçasını gerektirir. Öteki yön ters yönde bir zayıf sınır gerektirir. Bir durma küpü üzerinde $|f|$'nin ortalaması en çok $2^n \alpha$'dır ve bu şunu verir:
$$ \int_{\{|f| > \alpha\}} |f| \, dx \le 2^n \alpha \, |\{M_d f > \alpha\}| \qquad (f \in L^1(\mathbb{R}^n), \; \alpha > 0) . $$ {#eq:hmx-reverse}
@exr:hmx-llogl-converse bu ters eşitsizliği ispatlar.

::: proof
*$|f| \log^+ |f|$ integrallenebilirse.* Lebesgue ölçüsü için, $\frac\alpha2$'deki kesim ve N6'nın $3^n$ sabiti $|\{Mf > \alpha\}| \le \frac{2 \cdot 3^n}{\alpha} \int_{\{|f| > \alpha/2\}} |f| \, dx$ verir. $1$'in altındaki yükseklikler için $|B|$ sınırını kullanırız. Demek ki @prop:fub-layer-cake ve Tonelli teoremi gereğince
$$ \begin{aligned} \int_B Mf \, dx &\le |B| + \int_1^\infty |\{Mf > \alpha\}| \, d\alpha \le |B| + 2 \cdot 3^n \int |f| \int_{\{1 < \alpha < 2|f|\}} \frac{d\alpha}{\alpha} \, dx \\ &= |B| + 2 \cdot 3^n \int |f| \log^+(2|f|) \, dx . \end{aligned} $$
$\log^+(2t) \le \log 2 + \log^+ t$ olduğundan son integral sonludur.

*$Mf$, $B$ üzerinde integrallenebilirse.* $B = B_R(0)$ olduğunu varsayabiliriz. Ters eşitsizlik $\mathbb{R}^n$'nin tümü üzerindeki $M_d f$ hakkındadır, bu yüzden önce $M_d f$'yi $Mf$ ile, sonra $B$'nin dışındaki $Mf$'yi $B$'nin içindeki $Mf$ ile sınırlarız.

Kenarı $\ell$ olan bir $Q \ni x$ dyadik küpü, merkezi $x$ ve yarıçapı $\ell \sqrt n$ olan kapalı yuvarın içindedir. Demek ki $c = \max(1, \omega_n n^{n/2})$ ile $M_d f \le c Mf$'dir.

$|x| > 2R$ için, $B$ ile kesişen bir $B_r(x)$ yuvarında $r > R$'dir, dolayısıyla $Mf(x) \le \beta_0 := \frac{\lVert f \rVert_1}{\omega_n R^n}$'dir. $R < |x| \le 2R$ için $x^* = R^2 x / |x|^2$ olsun; bu, $B$'nin bir noktasıdır. $|y - x^*| \le |y - x|$ olan $y$ noktaları bir yarı uzay oluşturur. Bu yarı uzay $B$'yi içerir, çünkü sınırı, $0$ ve $x$'ten geçen doğruyu, $x$'in bulunduğu tarafta, $0$'dan $\frac12 \big( |x| + \frac{R^2}{|x|} \big) \ge R$ uzaklıkta keser. Demek ki her $r$ için $B_r(x) \cap B \subseteq B_r(x^*) \cap B$ ve $Mf(x) \le Mf(x^*)$'dir.

$y \mapsto R^2 y / |y|^2$ dönüşümü $x^*$ noktalarını $x$'e geri götürür. $y$'deki türevi bir yansımanın $\frac{R^2}{|y|^2}$ katıdır, dolayısıyla determinantının mutlak değeri $\big( \frac{R}{|y|} \big)^{2n}$'dir. $|x^*| \ge \frac R2$ olduğundan bu en çok $4^n$'dir. @thm:cvar-change-of-variables gereğince $\beta \ge \beta_0$ için
$$ |\{Mf > \beta\}| \le (1 + 4^n) \, |\{x \in B : Mf(x) > \beta\}| . $$ {#eq:hmx-inside-outside}
$|x| = R$ küresinin ölçüsü $0$'dır ve hesaba katılmaz.

Şimdi $\alpha_0 = \max(1, c\beta_0)$ olsun. Tonelli teoremi ve @eq:hmx-reverse gereğince
$$ \begin{aligned} \int |f| \log^+ \frac{|f|}{\alpha_0} \, dx &= \int_{\alpha_0}^\infty \frac1\alpha \int_{\{|f| > \alpha\}} |f| \, dx \, d\alpha \le 2^n \int_{\alpha_0}^\infty |\{M_d f > \alpha\}| \, d\alpha \\ &\le 2^n \int_{\alpha_0}^\infty \Big| \Big\{ Mf > \frac\alpha c \Big\} \Big| \, d\alpha \le 2^n c \, (1 + 4^n) \int_B Mf \, dx . \end{aligned} $$
Son adımda $\alpha = c\beta$ koyduk ve @eq:hmx-inside-outside eşitsizliğini kullandık. Sağ taraf sonludur. $\log^+ t \le \log^+ \frac{t}{\alpha_0} + \log \alpha_0$ olduğundan $|f| \log^+ |f|$ fonksiyonu integrallenebilirdir.
:::

## Ağırlıklı bir sınır

Bir ağırlık, $L^1_{\mathrm{loc}}(\mathbb{R}^n)$'de bir $w \ge 0$ fonksiyonudur. $w(E) = \int_E w \, dx$ yazarız. Bölüm 9, $M$'nin $w \, dx$ ölçüsünün $L^p$'si üzerinde sınırlı olduğu ağırlıkları bulur. Sağ tarafta başka bir ağırlığa izin verilirse $w$ üzerinde hiçbir koşul gerekmez.

::: theorem thm:hmx-weighted (Fefferman-Stein eşitsizliği) {lean="none: Mathlib has no Hardy-Littlewood maximal function"}
Yalnızca $n$'ye bağlı öyle bir $C$ sabiti vardır ki her $w$ ağırlığı, her ölçülebilir $f$ ve her $\alpha > 0$ için
$$ w(\{Mf > \alpha\}) \le \frac{C}{\alpha} \int |f| \, Mw \, dx , $$ {#eq:hmx-weighted-weak}
ve $1 < p < \infty$ için
$$ \int (Mf)^p \, w \, dx \le 2^p C p' \int |f|^p \, Mw \, dx . $$ {#eq:hmx-weighted-strong}
:::

::: proof
Hemen her yerde $w = 0$ ise ispatlanacak bir şey yoktur. Değilse her $x$ için $Mw(x) > 0$'dır. $Mw$ fonksiyonu, $x \mapsto |B_r|^{-1} \int_{B_r(x)} w$ sürekli fonksiyonlarının bir supremumu olduğundan alttan yarı süreklidir. Demek ki her kompakt küme üzerinde pozitif bir minimumu vardır. Sağ tarafın sonlu olduğunu varsayabiliriz ve o zaman $f$ her sınırlı küme üzerinde integrallenebilirdir.

*Zayıf sınır.* Önce $f \in L^1(\mathbb{R}^n)$ olduğunu varsayın. $Q_j$'ler $f$'nin $\alpha$ yüksekliğindeki durma küpleri olsun. @prop:hmx-compare gereğince $\{M_c f > 4^n \alpha\}$ kümesi $2Q_j$ küplerinin birleşiminin içindedir. $y \in Q_j$ olsun. $2Q_j$ küpü, merkezi $y$ ve yarıçapı $\frac32 \sqrt n \, \ell(Q_j)$ olan kapalı yuvarın içindedir, dolayısıyla $c = \omega_n \big( \frac{3\sqrt n}{4} \big)^n$ ile $w(2Q_j) \le c \, |2Q_j| \, Mw(y)$'dir.

$|f|$'nin $Q_j$ üzerindeki ortalaması $\alpha$'nın üstündedir. $w(2Q_j)$'yi $|Q_j|$'nin bir sabit katı olarak yazarız, $|Q_j|$'nin yerine $\frac1\alpha \int_{Q_j} |f|$ koyarız ve sabiti integralin içine alırız:
$$ w(2Q_j) = 2^n |Q_j| \, \frac{w(2Q_j)}{|2Q_j|} \le \frac{2^n}{\alpha} \int_{Q_j} |f(y)| \, \frac{w(2Q_j)}{|2Q_j|} \, dy \le \frac{2^n c}{\alpha} \int_{Q_j} |f| \, Mw \, dy . $$
$Q_j$'ler ayrıktır, dolayısıyla $w(\{M_c f > 4^n \alpha\}) \le \frac{2^n c}{\alpha} \int |f| \, Mw \, dx$'tir. @eq:hmx-balls-cubes gereğince $Mf \le \frac{2^n}{\omega_n} M_c f$'dir. Bu, $C = \frac{16^n c}{\omega_n} = (12 \sqrt n)^n$ ile @eq:hmx-weighted-weak eşitsizliğini verir.

Sağ tarafı sonlu olan genel bir $f$ için $f_i = |f| \, 1_{B_i(0)}$ olsun; bu $L^1$'dedir. O zaman $Mf_i$ büyüyerek $Mf$'ye yakınsar ve monoton yakınsaklık $f$ için sınırı verir.

*Güçlü sınır.* @thm:hmx-radon teoreminin ispatının 3. maddesi, $\frac\alpha2$ yüksekliğindeki kesimiyle birlikte, burada da işler. Solda $\mu$'nün yerine $w \, dx$, sağda $Mw \, dx$ ve $N_n$'nin yerine $C$ koyarız. Bu, @eq:hmx-weighted-strong eşitsizliğini verir.
:::

@fig:hmx-weights bir ağırlığı ve onun maksimal fonksiyonunu gösterir. $w$'den $Mw$'ye geçiş, $2Q_j$ küpünün bedelidir; bu küp, $w$'nin $Q_j$'nin içermediği kütlesini içerebilir.

::: figure fig:hmx-weights {fig=n13-hmx-weights width=0.95}
Değeri $[0, 1]$ üzerinde $1$, $[2, 2.5]$ üzerinde $2$ olan, boyalı $w$ ağırlığı ve $Mw$. $x = 1.75$'teki boşlukta ağırlık $0$, $Mw$ ise $\frac{2}{3}$'tür. Bu ortalamayı, merkezi $x$ ve yarıçapı $\frac34$ olan aralık verir.
:::

Hemen her yerde $Mw \le C_1 w$ ise @thm:hmx-weighted, iki tarafta da aynı ağırlıkla sınırlar verir. Böyle ağırlıklar Bölüm 9'un $A_1$ sınıfını oluşturur.

::: check chk:hmx-endpoint
1. $M(|x|^{-1/2} 1_{[-1, 1]})$, $[-1, 1]$ üzerinde integrallenebilir midir? @thm:hmx-llogl teoremini kullanın.
2. $w = 1$ için $Mw$'yi bulun. O zaman @thm:hmx-weighted ne söyler?
3. @thm:hmx-weighted teoreminin ispatında, durma küplerinin hangi özelliği $j$ üzerinden toplamayı olanaklı kılar? $w(Q_j)$'yi bilmek neden yetmez?
:::
