---
title: Bütün çoklu alt harmonik ağırlıklar ve pürüzsüz çözümler
source: content/N15-several-complex-variables/05-l2-estimates/09-dbar-singular.md
source_hash: "e6d8b412"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar ağırlık pürüzsüzdü. Uygulamalar için $\log \lvert z \rvert^2$ gibi kutupları olan ağırlıklar istiyoruz, çünkü bunlar çözümü bir noktada 0 olmaya zorlar.

## Pürüzsüz olmayan ağırlıklar

::: theorem thm:dbar-singular (Her çoklu alt harmonik ağırlık) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey ve $\varphi \in \operatorname{PSH}(\Omega)$ olsun. $f$, $\Omega$ üzerinde katsayıları ölçülebilir olan, $I = \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda < \infty$ ve distribüsyonlar anlamında $\bar\partial f = 0$ koşullarını sağlayan bir $(0, 1)$-form olsun. O zaman distribüsyonlar anlamında $\bar\partial u = f$ olan ve şunu sağlayan bir $u \in L^2_{\mathrm{loc}}(\Omega)$ vardır:
$$ \int_\Omega \frac{\lvert u \rvert^2 \, e^{-\varphi}}{(1 + \lvert z \rvert^2)^2} \, d\lambda \le \frac12 \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:dbar-singular}
:::

$\varphi = -\infty$ olan noktalarda $e^{-\varphi} = \infty$ ve $0 \cdot \infty = 0$ koyuyoruz. Üstten yarı sürekli bir fonksiyon kompakt kümeler üzerinde üstten sınırlıdır. Demek ki $e^{-\varphi}$'nin orada pozitif bir alt sınırı vardır ve $f$'nin katsayıları $L^2_{\mathrm{loc}}(\Omega)$'dadır.

::: proof
*Bileşenler.* $\Omega$'nın bir bileşeni üzerinde $\varphi = -\infty$ ise orada hemen her yerde $f = 0$'dır ve orada $u = 0$ alırız. Öteki bileşenlerin birleşimi, @prop:plsh-operations önermesinin 1. maddesi gereğince, sözde dışbükeydir. Demek ki hiçbir bileşen üzerinde $\varphi$'nin özdeş olarak $-\infty$ olmadığını varsayabiliriz.

*Ek ağırlık.* $\sigma = \log(1 + \lvert z \rvert^2)$ olsun. O zaman $\bar\partial_k \sigma = z_k / (1 + \lvert z \rvert^2)$'dir ve şu geçerlidir:
$$ L_\sigma(z; w) = \frac{(1 + \lvert z \rvert^2) \lvert w \rvert^2 - \lvert \langle w, z \rangle \rvert^2}{(1 + \lvert z \rvert^2)^2} \ge \frac{\lvert w \rvert^2}{(1 + \lvert z \rvert^2)^2} , $$ {#eq:dbar-sigma}
çünkü $\lvert \langle w, z \rangle \rvert^2 \le \lvert w \rvert^2 \lvert z \rvert^2$'dir.

*Daha küçük kümeler üzerinde pürüzsüz ağırlıklar.* $p$, @thm:plsh-exhaustion teoremindeki fonksiyon ve $\Omega_m = \{ p < m \}$ olsun. Bu küme, @prop:plsh-operations önermesinin 5. maddesi gereğince sözde dışbükeydir ve $\Omega$'daki kapanışı kompakttır. $\varphi_\varepsilon$, @prop:plsh-calculus önermesinin 4. maddesindeki yumuşatılmış fonksiyon olsun. Küçük $\varepsilon$'lar için $\{ p \le m \}$'nin bir komşuluğunda pürüzsüzdür ve çoklu alt harmoniktir. $\varepsilon \to 0$ iken her noktada azalarak $\varphi$'ye yakınsar. Her $m$ için, $\varepsilon_1 > \varepsilon_2 > \ldots \to 0$ olacak biçimde, bu kadar küçük bir $\varepsilon_m$ seçiyor ve @thm:dbar-hormander teoremini $\Omega_m$ üzerinde $\varphi_{\varepsilon_m} + 2 \sigma$ ağırlığıyla uyguluyoruz. @eq:dbar-sigma gereğince bunun Levi formu en az $2 \lvert w \rvert^2 / (1 + \lvert z \rvert^2)^2$'dir. Demek ki @lem:dbar-levi-norm, $\lvert f \rvert_{\varphi_{\varepsilon_m} + 2\sigma}^2 \le \frac12 (1 + \lvert z \rvert^2)^2 \lvert f \rvert^2$ verir. $e^{-2\sigma} = (1 + \lvert z \rvert^2)^{-2}$ olduğundan $\Omega_m$ üzerinde $\bar\partial u_m = f$ olan ve şunu sağlayan bir $u_m$ vardır:
$$ \int_{\Omega_m} \lvert u_m \rvert^2 e^{-\varphi_{\varepsilon_m} - 2\sigma} \, d\lambda \le \frac12 \int_{\Omega_m} \lvert f \rvert^2 e^{-\varphi_{\varepsilon_m}} \, d\lambda \le \frac{I}{2} . $$
Son adım $\varphi_{\varepsilon_m} \ge \varphi$ olduğunu kullanır.

*Limit.* $b \in \mathbb{N}$'yi ve $l \ge b$'yi sabit tutalım. $m \ge l$ için $\Omega_b$ üzerinde $\varphi_{\varepsilon_m} \le \varphi_{\varepsilon_l}$'dir. Demek ki şu geçerlidir:
$$ \int_{\Omega_b} \lvert u_m \rvert^2 e^{-\varphi_{\varepsilon_l} - 2\sigma} \, d\lambda \le \frac{I}{2} \qquad \text{şunlar için: } m \ge l . $$ {#eq:dbar-fixed-weight}
$\Omega_b$ üzerinde $\varphi_{\varepsilon_l} + 2\sigma$ ağırlığı sınırlıdır. @thm:dbar-hormander teoreminin 4. adımındaki gibi, bir köşegen dizisi bütün $b$'ler için $L^2(\Omega_b)$'de zayıf yakınsar ve $u$ limiti $\bar\partial u = f$'yi sağlar. @cor:wtop-lower-semicontinuous gereğince $u$, her $l \ge b$ için @eq:dbar-fixed-weight sınırını sağlar. Şimdi $b$ sabitken $l \to \infty$ yapalım: $e^{-\varphi_{\varepsilon_l}}$ artarak $e^{-\varphi}$'ye yakınsar ve @thm:mct-monotone teoremini kullanırız. Sonra $b \to \infty$ yaparız.
:::

@thm:dbar-higher, $\varphi - c \lvert z \rvert^2$ çoklu alt harmonik olup pürüzsüz olmadığında da aynı ispatla geçerlidir: $v = \varphi - c \lvert z \rvert^2$'yi yumuşatın, $\Omega_m$ üzerinde $v_{\varepsilon_m} + c \lvert z \rvert^2$ ağırlıklarını kullanın ve $\sigma$'yı atın.

## Pürüzsüz çözümler

::: lemma lem:dbar-weyl ($\bar\partial u = 0$ olan distribüsyonlar) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve $u$, $\Omega$ üzerinde $j = 1, \ldots, n$ için $\bar\partial_j u = 0$ olan bir distribüsyon olsun. O zaman bütün $\beta \in C^\infty_c(\Omega)$ için $\langle u, \beta \rangle = \int_\Omega h \beta \, d\lambda$ olan bir $h \in \mathcal{O}(\Omega)$ vardır.
:::

::: proof
$\kappa$, yalnızca $\lvert z \rvert$'ye bağlı bir yumuşatıcı ve $\Omega^\varepsilon$, $\varepsilon$ yarıçaplı kapalı yuvarı $\Omega$'nın içinde olan $z \in \Omega$ noktalarının kümesi olsun. $z \in \Omega^\varepsilon$ için $u_\varepsilon(z) = \langle u, \kappa_\varepsilon(z - \cdot) \rangle$ koyalım. @prop:lcvx-solve önermesinin ispatındaki gibi, $u_\varepsilon$ pürüzsüzdür ve türevler test fonksiyonuna geçer. Demek ki
$$ \bar\partial_j u_\varepsilon(z) = \langle u, (\bar\partial_j \kappa_\varepsilon)(z - \cdot) \rangle = \langle \bar\partial_j u, \kappa_\varepsilon(z - \cdot) \rangle = 0 , $$
ve $u_\varepsilon$ holomorftur.

*Bir formül.* $\beta$'nın desteği $\Omega^\varepsilon$'un içindeyse şu geçerlidir:
$$ \int u_\varepsilon \, \beta \, d\lambda = \langle u, \kappa_\varepsilon * \beta \rangle . $$ {#eq:dbar-smear}
$\int \kappa_\varepsilon(z - \cdot) \beta(z) \, d\lambda(z)$'nin Riemann toplamlarının destekleri $\Omega$'nın ortak bir kompakt alt kümesindedir. Bütün türevleriyle birlikte düzgün yakınsarlar ve $\kappa_\varepsilon$ çift fonksiyondur.

*$\varepsilon$'dan bağımsızlık.* $\beta$'nın $\Omega^{\varepsilon + \delta}$'da kompakt desteği olsun. @eq:dbar-smear eşitliğini önce $u_\varepsilon$ ve $\kappa_\delta * \beta$ için, sonra $\varepsilon$ ile $\delta$'nın yerini değiştirerek kullanalım:
$$ \int (\kappa_\delta * u_\varepsilon) \, \beta \, d\lambda = \langle u, \kappa_\varepsilon * \kappa_\delta * \beta \rangle = \int (\kappa_\varepsilon * u_\delta) \, \beta \, d\lambda . $$
Demek ki $\Omega^{\varepsilon + \delta}$ üzerinde $\kappa_\delta * u_\varepsilon = \kappa_\varepsilon * u_\delta$'dır. Holomorf bir fonksiyon değişmez: $\kappa_\delta * u_\varepsilon = u_\varepsilon$. Bu, @prop:hsev-mean önermesinin 1. maddesinin ispatıdır; yalnızca integralin altında, merkezin çevresindeki çemberler üzerinde sabit olan $\kappa_\delta$ çarpanı vardır. Demek ki $\Omega^{\varepsilon + \delta}$ üzerinde $u_\varepsilon = u_\delta$'dır. $h(z)$, $\varepsilon$'u $z$'nin sınıra uzaklığının yarısından küçük olan bütün $u_\varepsilon(z)$'lerin ortak değeri olsun. O zaman $h \in \mathcal{O}(\Omega)$'dır. $\varepsilon \to 0$ için @eq:dbar-smear eşitliğinin sağ tarafı, @thm:lcvx-mollifier-density teoreminin 2. maddesi gereğince, $\langle u, \beta \rangle$'ya gider.
:::

::: theorem thm:dbar-smooth (Pürüzsüz çözümler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık olsun ve $f$, katsayıları $C^\infty(\Omega)$'da olan ve $\bar\partial f = 0$'ı sağlayan bir $(0, 1)$-form olsun.

1. $\Omega$ üzerinde $\bar\partial u = f$ olan her $u$ distribüsyonu, $C^\infty(\Omega)$'da bir fonksiyondur.
2. $\Omega$ sözde dışbükeyse $\bar\partial u = f$ olan bir $u \in C^\infty(\Omega)$ vardır.
3. $\Omega$ sözde dışbükeyse, $\varphi \in \operatorname{PSH}(\Omega)$ ve $\int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda < \infty$ ise $\bar\partial u = f$ olan ve @eq:dbar-singular sınırını sağlayan bir $u \in C^\infty(\Omega)$ vardır.
:::

::: proof
*Madde 1.* $P$, $\overline P \subset \Omega$ olan bir polidisk olsun. @cor:hart-polydisc gereğince $P$ üzerinde $\bar\partial v = f$ olan bir $v \in C^\infty(P)$ vardır. $P$ üzerindeki $u - v$ distribüsyonu @lem:dbar-weyl lemmasının varsayımını sağlar, dolayısıyla $h \in \mathcal{O}(P)$ olmak üzere $u = v + h$'dir ve $u$, $P$ üzerinde pürüzsüzdür. İki polidiskin kesişiminde iki pürüzsüz fonksiyon @prop:lcvx-function-determined gereğince uyuşur.

*Madde 3.* @thm:dbar-singular teoremindeki $u$ fonksiyonu, ölçüsü 0 olan bir küme üzerinde değiştirildikten sonra, 1. madde gereğince pürüzsüzdür. Bu değişiklik integrali değiştirmez.

*Madde 2.* $p$, @thm:plsh-exhaustion teoremindeki fonksiyon ve $A_m$, $\lvert f \rvert^2$'nin $\{ m - 1 \le p < m \}$ üzerindeki integrali olsun. $\chi \ge 0$ olan ve $t \ge m - 1 \ge 0$ için $\chi(t) \ge \log(2^m (1 + A_m))$'yi sağlayan dışbükey, artan bir $\chi \in C^\infty(\mathbb{R})$ seçelim. O zaman $\int_\Omega \lvert f \rvert^2 e^{-\chi(p)} \, d\lambda \le \int_{\{ p < 0 \}} \lvert f \rvert^2 \, d\lambda + \sum_{m \ge 1} 2^{-m} < \infty$'dur. @prop:plsh-calculus önermesinin 3. maddesi gereğince $\chi(p)$ çoklu alt harmoniktir ve teoremin 3. maddesini $\varphi = \chi(p)$ ile kullanırız.
:::

## Bir noktadaki değerler

::: lemma lem:dbar-vanish (Ağırlıktan gelen bir sıfır) {lean="none: not in Mathlib"}
$U \subseteq \mathbb{C}^n$, $a$'nın bir komşuluğu olsun ve $\varphi \colon U \to [-\infty, \infty)$ ölçülebilir olsun; $a$'nın her $V \subseteq U$ komşuluğu için $\int_V e^{-\varphi} \, d\lambda = \infty$ olsun. $u$, $U$ üzerinde $\int_U \lvert u \rvert^2 e^{-\varphi} \, d\lambda < \infty$ olan sürekli bir fonksiyon olsun. O zaman $u(a) = 0$'dır.

$\varphi = 2n \log \lvert z - a \rvert$ fonksiyonu varsayımı sağlar.
:::

::: proof
$u(a) \ne 0$ ise $a$'nın, üzerinde $\lvert u \rvert \ge \frac12 \lvert u(a) \rvert$ olan bir $V$ komşuluğu vardır. O zaman $\int_V e^{-\varphi} \, d\lambda \le 4 \lvert u(a) \rvert^{-2} \int_V \lvert u \rvert^2 e^{-\varphi} \, d\lambda < \infty$ olur; bu bir çelişkidir.

$\varphi = 2n \log \lvert z - a \rvert$ için $e^{-\varphi} = \lvert z - a \rvert^{-2n}$'dir. $\mathbb{R}^{2n}$'nin kutupsal koordinatlarında, @thm:cvar-polar, $r$ yarıçaplı bir yuvar üzerindeki integral, $c > 0$ ile, $c \int_0^r \varrho^{-2n} \varrho^{2n-1} \, d\varrho = \infty$'dur.
:::

::: example ex:dbar-pole (0'da bir kutup)
$\Omega = \Delta$, $\varphi = \log \lvert z \rvert^2$ ve $f = \bar z \, d\bar z$ olsun. O zaman $\int_\Delta \lvert f \rvert^2 e^{-\varphi} \, d\lambda = \int_\Delta 1 \, d\lambda = \pi$'dir. Bütün çözümler, $h$ holomorf olmak üzere, $\frac12 \bar z^2 + h$'dir. @thm:dbar-singular teoremindeki fonksiyonun $\lvert z \rvert^{-2}$ çarpanıyla integrali sonludur, dolayısıyla $h(0) = 0$'dır. @fig:dbar-pole içindeki $\frac12 \bar z^2 + \frac14$ çözümüne izin yoktur.

$f = d\bar z$ için @eq:dbar-singular eşitsizliğinin sağ tarafı $\frac12 \int_\Delta \lvert z \rvert^{-2} \, d\lambda = \infty$'dur ve teorem hiçbir şey söylemez. Ama $\bar z$ çözümü 0'da 0'dır ve $\int_\Delta \lvert \bar z \rvert^2 e^{-\varphi} \, d\lambda = \pi$'dir. Demek ki sonlu bir sağ taraf yeterlidir, gerekli değildir.
:::

::: figure fig:dbar-pole {fig=n15-dbar-pole width=0.95 panels=2}
Gerçek eksen üzerinde. Solda: $\log \lvert z \rvert^2$ ağırlığı ve $e^{-\varphi} = \lvert z \rvert^{-2}$ çarpanı. Sağda: $\bar\partial u = \bar z \, d\bar z$'nin $\frac12 \bar z^2$ ve $\frac12 \bar z^2 + \frac14$ çözümleri.
:::

Değerleri önceden belirlemenin yolu budur. $\chi$, kompakt destekli, pürüzsüz ve $a$ yakınında 1'e eşit olsun ve $a$'da kutbu olan bir ağırlıkla $\bar\partial u = \bar\partial \chi$ olsun. O zaman $F = \chi - u$ holomorftur ve $F(a) = 1$'dir. @exr:dbar-entire-value ve Bölüm 6 bunu kullanır.

## Sözde dışbükeylik olmadan

::: example ex:dbar-shell (Teorem bir kabuk üzerinde geçerli değildir)
$D = \{ (z, w) \in \mathbb{C}^2 : \frac12 < \lvert (z, w) \rvert < 1 \}$ ve $N = \lvert z \rvert^2 + \lvert w \rvert^2$ olsun. @eq:hart-form içindeki $f = (\bar z \, d\bar w - \bar w \, d\bar z) / N^2$ formunu alıyoruz. Bu form $D$ üzerinde pürüzsüz ve kapalıdır ve $\lvert f \rvert^2 = N^{-3} < 64$'tür. Demek ki $\varphi = \lvert z \rvert^2 + \lvert w \rvert^2$ için @eq:dbar-hormander eşitsizliğinin sağ tarafı sonludur.

Ama hiçbir $u \in L^2_{\mathrm{loc}}(D)$, $\bar\partial u = f$'yi sağlamaz. @thm:dbar-smooth teoreminin 1. maddesi gereğince böyle bir $u$ pürüzsüzdür. @eq:hart-first gereğince $h = z u - \bar w / N$ fonksiyonu $D$ üzerinde holomorftur. @thm:hart-extension gereğince yuvar üzerinde holomorf bir fonksiyona genişler. Demek ki $w \mapsto h(0, w)$, $\lvert w \rvert < 1$ için holomorftur ve $\lvert w \rvert = \frac34$ çemberi üzerindeki integrali 0'dır. Ama bu çember üzerinde $h(0, w) = - \frac1w$'dir ve integral $- 2\pi i$'dir.
:::

Demek ki teoremler $\Omega$ üzerine bir varsayım gerektirir ve $D$ sözde dışbükey değildir.

::: check chk:dbar-singular
1. $\Delta$ üzerinde $\varphi = s \log \lvert z \rvert^2$, hangi gerçek $s$'ler için, $\int_\Delta \lvert u \rvert^2 e^{-\varphi} \, d\lambda < \infty$ olan her sürekli $u$ için $u(0) = 0$ olmasını zorunlu kılar?
2. $\Omega = \mathbb{C}$, $\varphi = 0$ ve $g \in C^\infty_c(\mathbb{C})$ ile $f = g \, d\bar z$ olsun. @thm:dbar-smooth ne verir? Çözümün kompakt destekli olması zorunlu mudur?
3. @thm:dbar-singular teoreminin ispatında $\varphi$ ağırlığıyla @cor:wtop-lower-semicontinuous sonucunu neden doğrudan kullanamayız?
:::
