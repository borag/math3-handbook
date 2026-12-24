---
title: "Bir boyut"
source: content/N12-spectral-theory/12-scattering/06-scat-one-dimension.md
source_hash: "42640d97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$ gerçek ve sınırlı ve $\int (1 + |x|) |V(x)| \, dx < \infty$ olsun ve $H = -\frac{d^2}{dx^2} + V$, $H^2(\mathbb{R})$ üzerinde, @thm:krel-kato-rellich gereğince öz-eşlenik olsun. $k > 0$'ı sabit tutalım. Uzaklarda $V$ küçüktür, dolayısıyla
$$ -u'' + V u = k^2 u $$ {#eq:scat-ode}
denkleminin çözümleri $e^{ikx}$ ve $e^{-ikx}$'in bileşimlerine benzer. İki çözümün $W(f, g) = f g' - f' g$ Wronskiyeni sabittir, çünkü @eq:scat-ode gereğince $W' = f g'' - f'' g = 0$'dır, ve $W(e^{ikx}, e^{-ikx}) = -2ik$'dir.

::: definition def:scat-coefficients (Jost çözümleri ve katsayılar)
@eq:scat-ode denkleminin, $x \to \pm\infty$ iken $f_\pm - e^{\pm ikx} \to 0$ ve $f_\pm' \mp ik e^{\pm ikx} \to 0$ olan $f_\pm(x, k)$ çözümlerinin her birine **Jost çözümü** (Jost solution) denir. $f_+ = a \overline{f_-} + b f_-$ yazın. $t(k) = 1/a$'ya **iletim katsayısı** (transmission coefficient), $r(k) = b/a$'ya ise **yansıma katsayısı** (reflection coefficient) denir.
:::

Jost çözümleri vardır ve biriciktir. $f_+$, $f_+(x) = e^{ikx} - \int_x^\infty \frac{\sin k(x - y)}{k} V(y) f_+(y) \, dy$ Volterra denklemini çözer; $V \in L^1$ olduğundan bu denklem yinelemeyle çözülür [@teschl2014]. $V$ gerçek olduğundan $\overline{f_-}$, $-\infty$'da $\overline{f_-} \approx e^{ikx}$ olan bir çözümdür ve $W(\overline{f_-}, f_-) = -2ik \ne 0$'dır, dolayısıyla $f_-$ ve $\overline{f_-}$ bir tabandır ve $a$, $b$ vardır. $\psi = t f_+ = \overline{f_-} + r f_-$ çözümü şunu sağlar:
$$ \psi(x) \approx e^{ikx} + r(k) e^{-ikx} \quad (x \to -\infty) , \qquad \psi(x) \approx t(k) e^{ikx} \quad (x \to \infty) . $$
Soldan bir $e^{ikx}$ dalgası gelir; $t$ kadarı geçer, $r$ kadarı geri döner.

::: proposition prop:scat-unitarity (Olasılığın korunumu)
$|a| \ge 1$'dir, dolayısıyla $t$ ve $r$ tanımlıdır ve $|r(k)|^2 + |t(k)|^2 = 1$'dir.
:::

::: proof
$+\infty$'da $W(\overline{f_+}, f_+) = W(e^{-ikx}, e^{ikx}) = 2ik$'dir; Wronskiyen sabittir, dolayısıyla bu her yerde geçerlidir. Ayrıca $\overline{f_+} = \bar a f_- + \bar b \overline{f_-}$'dir. $W(f, f) = 0$ ve $W(f_-, \overline{f_-}) = 2ik$ olduğundan şu geçerlidir:
$$ 2ik = W(\bar a f_- + \bar b \overline{f_-}, \, a \overline{f_-} + b f_-) = 2ik \, (|a|^2 - |b|^2) . $$
Demek ki $|a|^2 = 1 + |b|^2 \ge 1$'dir ve $|a|^2$'ye bölmek $1 = |t|^2 + |r|^2$ verir.
:::

@prop:krel-delta önermesindeki $H_\alpha$ nokta etkileşimi, $V = \alpha \delta$ durumudur. Çözümleri, $0$'ın her iki yanında $e^{\pm ikx}$'in bileşimleridir, $0$'da süreklidir ve $u'(0+) - u'(0-) = \alpha u(0)$'ı sağlar. Demek ki $x > 0$ için $f_+ = e^{ikx}$, $x < 0$ için $f_- = e^{-ikx}$'tir ve tanım uygulanır.

::: proposition prop:scat-delta (Nokta etkileşimi)
$H_\alpha$ için $t(k) = \dfrac{2ik}{2ik - \alpha}$ ve $r(k) = \dfrac{\alpha}{2ik - \alpha}$'dır.
:::

::: proof
$x < 0$ için $\psi = e^{ikx} + r e^{-ikx}$ ve $x > 0$ için $\psi = t e^{ikx}$ olsun. Süreklilik $1 + r = t$ verir. Sıçrama koşulu $ikt - ik(1 - r) = \alpha t$ verir. $r = t - 1$ ile bu, $t (2ik - \alpha) = 2ik$ olur, sonra da $r = t - 1 = \alpha / (2ik - \alpha)$'dır. $\alpha$ ve $k$ gerçek olduğundan $2ik - \alpha \ne 0$'dır.
:::

::: example ex:scat-delta (Delta engeli)
@prop:scat-delta gereğince $E = k^2$ enerjisinde, $\alpha$'nın her iki işareti için de, $|t|^2 = \frac{4k^2}{4k^2 + \alpha^2} = \frac{E}{E + \alpha^2/4}$ ve $|r|^2 = \frac{\alpha^2}{4k^2 + \alpha^2}$'dir (@fig:scat-delta). Yavaş dalgalar yansır, hızlı dalgalar geçer ve $E = \alpha^2/4$'te yarısı geçer. $t$ formülü, $k = -i\alpha/2$'de bir kutupla $k \in \mathbb{C}$'ye devam eder. $\alpha < 0$ için kutup $i|\alpha|/2$'dedir ve orada $e^{ikx} = e^{-|\alpha| x/2}$ azalır: bu, @ex:krel-delta-bound-state örneğindeki bağlı durumdur (@exr:scat-pole-bound).
:::

::: figure fig:scat-delta {fig=n12-scat-delta width=0.95}
$k$'ye karşı, $\alpha = 1$ olan nokta etkileşiminin $|t(k)|^2$ (düz çizgi) ve $|r(k)|^2$ (kesikli) değerleri. Enerjinin $\alpha^2/4$ olduğu $k = \frac12$'de kesişirler ve toplamları $1$'dir.
:::

::: example ex:scat-square-well (Kare kuyu)
$V_0 > 0$ olmak üzere $V$, $(-a, a)$ üzerinde $-V_0$, başka yerlerde $0$ olsun ve $q = \sqrt{k^2 + V_0}$ olsun. $u$ ve $u'$'yü @alg:scat-transfer algoritmasındaki gibi $\pm a$'da eşlemek şunu verir:
$$ |t(k)|^{-2} = 1 + \frac{V_0^2 \sin^2 (2qa)}{4 k^2 q^2} . $$
Demek ki kuyu ancak ve ancak $2qa = n\pi$ ise, yani kuyunun tam sayıda yarım dalga içerdiği $E_n = \frac{n^2 \pi^2}{4a^2} - V_0 > 0$ enerjilerinde saydamdır, yani $|t| = 1$'dir (@fig:scat-square-well). Bunların arasında $|t|^2$ düşer ve $k \to 0$ iken, orada $\sin 2qa = 0$ olmadıkça, $0$'a yakınsar.
:::

::: figure fig:scat-square-well {fig=n12-scat-square-well width=0.95}
$E = k^2$ enerjisine karşı, $V_0 = 5$ ve $a = 1$ olan kare kuyunun $|t|^2$ değeri. Noktalar $E_2 = 4.87$, $E_3 = 17.21$ ve $E_4 = 34.48$ saydam enerjilerini işaretler.
:::

::: proposition prop:scat-reflectionless (Yansımasız bir kuyu)
$V = -2 \operatorname{sech}^2 x$ ve her $k > 0$ için şu geçerlidir:
$$ f_+(x, k) = e^{ikx} \, \frac{k + i \tanh x}{k + i} , \qquad r(k) = 0 , \qquad t(k) = \frac{k + i}{k - i} . $$
:::

::: proof
$u = e^{ikx} (k + i \tanh x)$ olsun. O zaman $u' = ik u + i e^{ikx} \operatorname{sech}^2 x$'tir ve $(\operatorname{sech}^2 x)' = -2 \operatorname{sech}^2 x \tanh x$ ile şu elde edilir:
$$ u'' = -k^2 u - 2k e^{ikx} \operatorname{sech}^2 x - 2i e^{ikx} \operatorname{sech}^2 x \tanh x = -k^2 u - 2 \operatorname{sech}^2 x \, u . $$
Demek ki $u$, @eq:scat-ode denklemini çözer. $x \to \infty$ iken $\tanh x \to 1$ ve $\operatorname{sech}^2 x \to 0$'dır, dolayısıyla $u / (k + i)$'nin asimptotik davranışı $f_+$'nınkidir. $x \to -\infty$ iken $\tanh x \to -1$'dir ve $g = f_+ - \frac{k - i}{k + i} \overline{f_-}$, $-\infty$'da $g, g' \to 0$ olan bir çözümdür. $g = c_1 \overline{f_-} + c_2 f_-$ yazılırsa $c_1 e^{ikx} + c_2 e^{-ikx}$ fonksiyonu ve türevi $0$'a yakınsar; bu, $c_1 = c_2 = 0$ olmasını zorunlu kılar. Demek ki $a = \frac{k - i}{k + i}$ ve $b = 0$'dır.
:::

::: example ex:scat-sech (sech² kuyusu)
$-2 \operatorname{sech}^2 x$ hiçbir enerjide hiçbir şey yansıtmaz ve $|t| = 1$'dir. Yine de etki eder: $t$'nin fazı $2 \arctan(1/k)$'dir, dolayısıyla iletilen bir paket serbest bir paketten daha erken varır. $k = i$'de formül, $t$'nin kutbunda, özdeğeri $k^2 = -1$ olan bir özfonksiyonu, $f_+(x, i) = \frac12 \operatorname{sech} x$'i verir. $a \ne n(n + 1)$ olan $-a \operatorname{sech}^2 x$ kuyuları ise yansıtır (@fig:scat-reflectionless). Formülün arkasındaki çarpanlara ayırma @exr:scat-factorization alıştırmasındadır ve @prop:scat-sech-bound-state, $-1$'in biricik özdeğer olduğunu gösterir.
:::

::: figure fig:scat-reflectionless {fig=n12-scat-reflectionless width=0.95}
$k$'ye karşı $-a \operatorname{sech}^2 x$ kuyularının, $[-20, 20]$ üzerinde transfer matrisleriyle hesaplanan $|t(k)|^2$ değeri: $a = 1$ (kesikli), $a = 2$ (düz çizgi) ve $a = 2.5$ (noktalı). $a = 2$ için her $k$'de $1$'dir.
:::

::: proposition prop:scat-sech-bound-state (sech² kuyusunun bağlı durumu)
$H^2(\mathbb{R})$ üzerinde $H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$ olsun. O zaman $-1$, $H$'nin biricik özdeğeridir, basittir ve özuzayı $\operatorname{sech} x$ ile gerilir.
:::

::: proof
$A = \frac{d}{dx} + \tanh x$ olsun; dolayısıyla $A^* = -\frac{d}{dx} + \tanh x$'tir. $(\tanh x)' = \operatorname{sech}^2 x = 1 - \tanh^2 x$ olduğundan doğrudan bir hesap $A^* A = H + 1$ ve $A A^* = H_0 + 1$ verir ($\tanh x$ pürüzsüz ve türevleri sınırlı olduğundan, zayıf türevlerle, $u \in H^2$ için ve $H^2 = \{ v \in H^1 : A^* v \in H^1 \}$ üzerinde). $(\operatorname{sech} x)' = -\operatorname{sech} x \tanh x$ olduğundan $A \operatorname{sech} x = 0$'dır, dolayısıyla $H \operatorname{sech} x = -\operatorname{sech} x$ ve $\operatorname{sech} x \in H^2$'dir. Şimdi $u \in H^2$ ile $Hu = Eu$ olsun. O zaman $Au \in H^1$ ve $A^* (Au) = (H + 1) u = (E + 1) u \in H^1$'dir, dolayısıyla $(Au)' = \tanh x \, Au - (E + 1) u \in H^1$ ve $Au \in H^2$ olur. Şimdi $A A^* (Au) = (E + 1) Au$, $H_0 (Au) = E \, Au$ verir. $H_0$'ın spektrumu saf mutlak süreklidir (@prop:spub-laplacian), dolayısıyla $H_0$'ın özdeğeri yoktur ve $Au = 0$'dır. O zaman $(u \cosh x)' = \cosh x \, Au = 0$'dır, dolayısıyla $u \in \mathbb{C} \operatorname{sech} x$'tir ve $u \ne 0$ olduğundan $E = -1$'dir.
:::

$t$'nin fazı bağlı durumları da sayar. Levinson bu sayımı radyal problemler için buldu [@levinson1949b]; doğru üzerinde şöyle okunur.

::: theorem thm:scat-levinson (Levinson teoremi)
$N$, $H$'nin negatif özdeğerlerinin sayısı olsun ve $\arg t$, $(0, \infty)$ üzerinde sürekli olsun ve $k \to \infty$ iken $\arg t(k) \to 0$ olsun. $k \to 0$ iken $t(k) \to 0$ ise $\arg t(0+) = \pi (N - \frac12)$, aksi hâlde $\arg t(0+) = \pi N$'dir.
:::

Nokta etkileşimi için $\arg t(0+)$, $\alpha < 0$ iken $\frac\pi2$, $\alpha > 0$ iken $-\frac\pi2$'dir; $t(0) = -1$ olan $-2 \operatorname{sech}^2 x$ için ise $\pi$'dir.

::: check chk:scat-one-dimension
1. $\alpha = 2$ olan nokta etkileşimi için $|t(1)|^2$'yi bulun.
2. $W(e^{ikx}, e^{-ikx}) = -2ik$ olduğunu kontrol edin.
:::
