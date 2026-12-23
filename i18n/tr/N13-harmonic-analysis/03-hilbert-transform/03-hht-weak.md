---
title: "Zayıf sınır"
source: content/N13-harmonic-analysis/03-hilbert-transform/03-hht-weak.md
source_hash: "d22277f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İntegrallenebilir fonksiyonların dönüşümlerinin $L^1$'de, sınırlı bir küme üzerinde bile, ortak bir sınırı yoktur. $(0, \frac12)$ üzerinde $f(y) = \frac{1}{y \log^2 y}$, başka yerlerde $f = 0$ olsun. O zaman $0 < x < \frac12$ için $\int_0^x f \, dy = \frac{1}{|\log x|}$'tir, dolayısıyla $f \in L^1$'dir. $(\delta, \frac12)$ üzerinde $f_\delta = f$, başka yerlerde $f_\delta = 0$ olsun. Bu fonksiyonlar $L^1 \cap L^2$'dedir ve @lem:hht-away, $\delta < x < \frac12$ için şunu verir:
$$ |H f_\delta(-x)| = \frac1\pi \int_\delta^{1/2} \frac{f(y)}{x + y} \, dy \ge \frac{1}{2 \pi x} \int_\delta^x f(y) \, dy = \frac{1}{2 \pi x} \Big( \frac{1}{|\log x|} - \frac{1}{|\log \delta|} \Big) . $$ {#eq:hht-not-integrable}
$\delta \to 0$ iken sağ taraf artarak $\frac{1}{2 \pi x |\log x|}$'e yakınsar ve bu, $0$'ın yakınında integrallenebilir değildir. Demek ki $\lVert f_\delta \rVert_1 \le \lVert f \rVert_1$ iken $|H f_\delta|$'nın $(-\frac12, 0)$ üzerindeki integrali $\infty$'a gider. Bu yüzden $p = 1$'de zayıf $L^1$'de (@def:hmx-weak-lp) bir sınır ararız. Önce desteğin uzağında çekirdek gerekir.

::: lemma lem:hht-away (Desteğin uzağındaki değerler) {lean="none: Mathlib has no Hilbert transform"}
$1 < p < \infty$ olsun, $f \in L^p(\mathbb{R})$ olsun ve bir $J$ açık kümesi üzerinde hemen her yerde $f = 0$ olsun. O zaman
$$ Hf(x) = \frac1\pi \int_{\mathbb{R}} \frac{f(y)}{x - y} \, dy \qquad \text{şu noktaların hemen hepsi için: } x \in J . $$ {#eq:hht-away}
İntegral her $x \in J$ için mutlak yakınsar.
:::

::: proof
$x \in J$ ve $(x - \delta, x + \delta) \subseteq J$ olsun. $|x - y| \ge \delta$ kümesi üzerinde $\frac{1}{x - y}$ fonksiyonu $L^{p'}$'dedir. Demek ki Hölder eşitsizliği gereğince integral yakınsar ve $L^p$'deki $f$'ye sürekli olarak bağlıdır.

Önce $f \in L^1 \cap L^2$ olsun. $\varepsilon < \delta$ için @prop:plch-principal-value önermesinin $x$'teki kesilmiş integrali, @eq:hht-away integralinin $|x - y| < \frac1\varepsilon$ üzerinde alınanıdır. Demek ki her $x \in J$ için tam integrale yakınsar. Ayrıca $L^2$'de $Hf$'ye yakınsar, dolayısıyla bir alt dizi hemen her yerde $Hf$'ye yakınsar.

Genel durumda, $|f| \le k$ ve $|x| \le k$ olan yerde $f_k = f$, başka yerlerde $f_k = 0$ olsun. O zaman $L^p$'de $f_k \to f$'dir. İntegraller her $x \in J$ için yakınsar ve $L^p$'de $Hf_k \to Hf$'dir, dolayısıyla yine bir alt dizi için hemen her yerde yakınsaklık vardır.
:::

## Kolmogorov teoremi

::: theorem thm:hht-kolmogorov (Kolmogorov) {lean="none: Mathlib has no weak bound for the Hilbert transform"}
1. Bütün karmaşık $f \in L^1(\mathbb{R}) \cap L^2(\mathbb{R})$ ve $\alpha > 0$ için
$$ |\{ |Hf| > \alpha \}| \le \frac{9}{\alpha} \, \lVert f \rVert_1 . $$ {#eq:hht-weak}
2. $L^1(\mathbb{R})$'den ölçülebilir fonksiyonlara giden, bütün $f \in L^1(\mathbb{R})$ için @eq:hht-weak eşitsizliğini sağlayan ve $L^1 \cap L^2$ üzerinde Hilbert dönüşümüyle çakışan tek bir doğrusal $H$ operatörü vardır. $1 < p < \infty$ için $L^1 \cap L^p$ üzerinde @thm:hht-riesz teoreminin operatörüyle çakışır ve @lem:hht-away, $p = 1$ için de geçerlidir.
:::

Fikir, $f$'yi iyi bir $g$ parçasına ve kötü bir $b$ parçasına ayırmaktır. İyi parça $\alpha$ ile sınırlıdır ve onu $L^2$ normu denetler. Kötü parça küçük bir küme, aralıkların bir birleşimi üzerinde yaşar ve bu aralıkların her biri üzerindeki integrali $0$'dır. İntegralin $0$ olması, her parçanın dönüşümünü aralığından uzakta küçük yapar.

::: proof
*Adım 1: parçalar.* $f$'ye ve $\alpha$'ya doğan güneş lemmasını (@lem:hmx-rising-sun) uygularız. Lemma, birleşimi $E$ olan ayrık, sınırlı, açık $I_j$ aralıklarını ve şunu verir:
$$ \frac{1}{|I_j|} \int_{I_j} |f| \, dx = \alpha , \qquad |E| = \sum_j |I_j| \le \frac1\alpha \lVert f \rVert_1 . $$
Burada $E = \{ M_+ f > \alpha \}$'dır ve $M_+ f(x)$, $|f|$'nin $h > 0$ olmak üzere $(x, x + h)$ aralıkları üzerindeki ortalamalarının supremumudur. $E$'nin dışında $M_+ f \le \alpha$'dır, dolayısıyla @thm:ldiff-lebesgue-differentiation gereğince orada hemen her yerde $|f| \le \alpha$'dır. $m_j$, $f$'nin $I_j$ üzerindeki ortalaması olsun, dolayısıyla $|m_j| \le \alpha$'dır. Şunları koyun:
$$ g = f \text{ şunun dışında: } E , \quad g = m_j \text{ şunun üzerinde: } I_j , \qquad b_j = (f - m_j) 1_{I_j} , \quad b = \sum_j b_j = f - g . $$
O zaman $|g| \le \alpha$ ve $\lVert g \rVert_1 \le \lVert f \rVert_1$'dir. Ayrıca $\int b_j = 0$ ve $\lVert b_j \rVert_1 \le 2 \int_{I_j} |f|$'dir. @fig:hht-pieces bir örnek gösteriyor. $f$ ve $g$, $L^2$'de ve aralıklar ayrık olduğundan $b_j$'lerin serisi $L^2$'de yakınsar. $|Hf| > \alpha$ ise $|Hg| > \frac\alpha2$ ya da $|Hb| > \frac\alpha2$'dir.

*Adım 2: iyi parça.* Markov eşitsizliği gereğince
$$ |\{ |Hg| > \tfrac\alpha2 \}| \le \frac{4}{\alpha^2} \lVert Hg \rVert_2^2 = \frac{4}{\alpha^2} \lVert g \rVert_2^2 \le \frac{4}{\alpha^2} \, \alpha \lVert g \rVert_1 \le \frac4\alpha \lVert f \rVert_1 . $$

*Adım 3: kötü parça.* $c_j$, $I_j$'nin merkezi, $2 r_j$ uzunluğu ve $2 I_j$, merkezi $c_j$ ve uzunluğu $4 r_j$ olan aralık olsun. $2 I_j$'lerin birleşiminin ölçüsü en çok $2 |E| \le \frac2\alpha \lVert f \rVert_1$'dir. Hemen her $x \notin 2 I_j$ için, @lem:hht-away ve $\int b_j = 0$ gereğince
$$ |H b_j(x)| = \Big| \frac1\pi \int_{I_j} b_j(y) \Big( \frac{1}{x - y} - \frac{1}{x - c_j} \Big) dy \Big| \le \frac1\pi \int_{I_j} |b_j(y)| \frac{|y - c_j|}{|x - y| \, |x - c_j|} \, dy \le \frac{2 r_j}{\pi |x - c_j|^2} \lVert b_j \rVert_1 , $$ {#eq:hht-cancel}
çünkü $|y - c_j| < r_j$ ve $|x - y| \ge \frac12 |x - c_j|$'dir. $2 r_j |x - c_j|^{-2}$'nin $|x - c_j| > 2 r_j$ üzerindeki integrali $2$'dir. Demek ki
$$ \int_{\mathbb{R} \setminus 2 I_j} |H b_j| \, dx \le \frac2\pi \lVert b_j \rVert_1 \le \frac4\pi \int_{I_j} |f| \, dx . $$
$b_j$'lerin serisi $L^2$'de $b$'ye yakınsar, dolayısıyla $\sum H b_j$'nin kısmi toplamlarının hemen her yerde $Hb$'ye yakınsayan bir alt dizisi vardır. Demek ki hemen her yerde $|Hb| \le \sum_j |H b_j|$'dir ve $|Hb|$'nin $\bigcup_j 2 I_j$ dışındaki integrali en çok $\frac4\pi \lVert f \rVert_1$'dir. Markov eşitsizliği şunu verir:
$$ |\{ |Hb| > \tfrac\alpha2 \}| \le \frac2\alpha \lVert f \rVert_1 + \frac{8}{\pi \alpha} \lVert f \rVert_1 . $$
Bütün terimlerin toplamı $\big( 6 + \frac8\pi \big) \frac1\alpha \lVert f \rVert_1$'dir ve $6 + \frac8\pi < 9$'dur.

*Adım 4: genişleme.* $f \in L^1$ olsun ve $f_n \in L^1 \cap L^2$, $\lVert f_{n+1} - f_n \rVert_1 \le 4^{-n}$ ve $L^1$'de $f_n \to f$ olsun. 1. madde gereğince $|H f_{n+1} - H f_n| > 2^{-n}$ olan kümenin ölçüsü en çok $9 \cdot 2^{-n}$'dir. Demek ki @prop:mct-borel-cantelli gereğince $H f_n$ dizisi hemen her yerde bir $Hf$ fonksiyonuna yakınsar. Ölçüsü en çok $18 \cdot 2^{-n}$ olan bir kümenin dışında $|Hf - H f_n| \le 2^{1-n}$'dir, dolayısıyla dizi ölçüde de yakınsar. $f_n'$ bu türden başka bir diziyse 1. madde gereğince ölçüde $H(f_n - f_n') \to 0$'dır, dolayısıyla $Hf$ diziye bağlı değildir ve $H$ doğrusaldır. $0 < \delta < \alpha$ için
$$ |\{ |Hf| > \alpha \}| \le |\{ |H f_n| > \alpha - \delta \}| + |\{ |Hf - H f_n| > \delta \}| . $$
Önce $n \to \infty$, sonra $\delta \to 0$ alır ve @eq:hht-weak eşitsizliğini elde ederiz. 2. maddenin özelliklerini taşıyan bir operatör için ölçüde $H f_n \to Hf$'dir, dolayısıyla böyle yalnız bir operatör vardır.

$f \in L^1 \cap L^p$ için ve @lem:hht-away lemmasının iddiası için o lemmanın ispatındaki $f_k$ fonksiyonlarını kullanırız. Bunlar $L^1$'de, $f \in L^p$ ise $L^p$'de de, $f$'ye yakınsar. $x \in J$ için $\frac{1}{x - y}$ çekirdeği $|x - y| \ge \delta$ üzerinde sınırlıdır, dolayısıyla integraller yakınsar.
:::

::: figure fig:hht-pieces {fig=n13-hht-pieces width=0.95}
$\alpha = 2$ yüksekliğindeki iki parça. Solda: $[0, 8)$ üzerinde değerleri $0, 0, 1, 4, 0, 0, 3, 0$ olan $f$ basamak fonksiyonu ve doğan güneş lemmasının $(1.5, 4)$ ve $(5.5, 7)$ aralıkları (eksen üzerinde kalın). Ortada: $\lVert g \rVert_2^2 = 16 = \alpha \lVert f \rVert_1$ olan iyi parça. Sağda: kötü parça. Her aralık üzerindeki integrali $0$'dır.
:::

::: remark rem:hht-l1 ($L^1$'de geriye kalan)
$f \in L^1$ için $Hf$ fonksiyonu hemen her yerde sonludur ve @prop:hmx-kolmogorov gereğince $0 < q < 1$ için $|Hf|^q$ kuvveti her sınırlı küme üzerinde integrallenebilirdir. @eq:hht-not-integrable eşitsizliğindeki $f$ fonksiyonu için $0$'ın yakınında $|Hf(-x)| \ge \frac{1}{2 \pi x |\log x|}$'tir, dolayısıyla $q = 1$'e izin yoktur. $H$ zayıf $(1, 1)$ tipli ve güçlü $(2, 2)$ tiplidir. Demek ki @thm:hip-marcinkiewicz, @thm:hht-riesz teoremini $1 < p < 2$ için yeniden ispatlar ve dualite $p > 2$'yi verir. Bölüm 4 bu yolu, kare için bir özdeşliğin bulunmadığı $\mathbb{R}^n$'de izler.
:::

::: check chk:hht-weak
1. İspat, $\int b_j = 0$ olduğunu nerede kullanır?
2. $1_{[0,1]}$ bloğunu kullanarak, @eq:hht-weak eşitsizliğindeki $9$ sayısının yerine $\frac2\pi$'den küçük bir sayı konamayacağını gösterin.
3. İspatta $f$ fonksiyonu karmaşık olabilir. Doğan güneş lemması hangi fonksiyonu görür?
:::
