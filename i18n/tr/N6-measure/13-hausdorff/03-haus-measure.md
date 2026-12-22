---
title: Hausdorff ölçüsü
source: content/N6-measure/13-hausdorff/03-haus-measure.md
source_hash: "8906f76b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\delta > 0$ olsun. $E \subseteq X$ kümesinin bir δ-örtüsü, $E \subseteq \bigcup_j U_j$ olan ve her $j$ için $\operatorname{diam} U_j \le \delta$ koşulunu sağlayan, sonlu ya da sayılabilir bir $U_j$ kümeleri ailesidir.

::: definition def:haus-measure (Hausdorff ölçüsü)
$s \ge 0$ ve $E \subseteq X$ olsun. $\delta > 0$ için şunu tanımlayalım:
$$ \mathcal{H}^s_\delta(E) = \inf \Big\{ \sum_j (\operatorname{diam} U_j)^s : \{U_j\} \text{, şu kümenin bir } \delta\text{-örtüsü: } E \Big\} , $$
Burada yalnızca boş olmayan $U_j$ kümeleri sayılır, boş olmayan $U$ için $(\operatorname{diam} U)^0 = 1$ alınır ve $\inf \varnothing = \infty$ olur. $E$ kümesinin $s$ boyutlu **Hausdorff ölçüsü** (Hausdorff measure) şudur:
$$ \mathcal{H}^s(E) = \lim_{\delta \to 0} \mathcal{H}^s_\delta(E) = \sup_{\delta > 0} \mathcal{H}^s_\delta(E) . $$
:::

Daha küçük bir $\delta$ daha az örtüye izin verir. Bu yüzden $\delta$ azaldıkça $\mathcal{H}^s_\delta(E)$ artar ve limit $[0, \infty]$ içinde vardır. Toplamın önünde sabit kullanmıyoruz; [@falconer2014] ve Mathlib de böyle yapar. Bazı kitaplar, $\mathcal{H}^n$ ölçüsü $\mathbb{R}^n$ üzerinde Lebesgue ölçüsü olsun diye bir sabitle çarpar. @prop:haus-lebesgue-line bu sabiti sınırlar. Kesin değeri için izodiametrik eşitsizlik gerekir ve bu eşitsizliği ispatsız veriyoruz.

$\delta$ neden $0$'a gitmelidir? @fig:haus-delta içindeki gibi, büyük bir küme bir eğrinin kıvrımlarını keserek geçebilir. Küçük kümeler her kıvrımı izlemek zorundadır, bu yüzden toplamlar uzunluğa doğru büyür.

::: figure fig:haus-delta {fig=n6-haus-delta width=0.95}
$g(x) = 0.25 \sin 3x + 0.08 \sin 11x$ fonksiyonunun $[0, 3]$ üzerindeki grafiği; uzunluğu yaklaşık $3.737$'dir. Solda: eğri, çapı en çok $\delta = 0.5$ olan parçalara soldan sağa bölünmüştür ve her parça olabildiğince uzundur. Sağda: bu tür parçaların çaplarının toplamı, $\delta = 1$'den $\delta = 0.01$'e kadar $\delta$'ya karşı çizilmiştir. Bu toplam, eğrinin $\mathcal{H}^1_\delta$ değeri için bir üst sınırdır. Küçük bir düşüş dışında $3.04$'ten $3.736$'ya yükselir ve uzunluğa (kesikli çizgi) yaklaşır.
:::

::: theorem thm:haus-properties (Hausdorff ölçüleri Borel ölçüleridir)
$X$ bir metrik uzay ve $s \ge 0$ olsun.

1. Her $\delta > 0$ için $\mathcal{H}^s_\delta$, $X$ üzerinde bir dış ölçüdür; $\mathcal{H}^s$ de öyledir.
2. $\mathcal{H}^s$ bir metrik dış ölçüdür. Dolayısıyla $X$'in Borel kümeleri üzerinde bir ölçüdür.
3. Yalnızca kapalı $U_j$ kümelerine izin verilirse $\mathcal{H}^s_\delta$ ve $\mathcal{H}^s$ değerleri değişmez.
:::

::: proof
(1) Boş aile $\varnothing$ kümesini örter ve $B$'nin bir örtüsü her $A \subseteq B$ kümesini örter. $E = \bigcup_i E_i$ ve $\varepsilon > 0$ olsun. Her $E_i$ için toplamı en çok $\mathcal{H}^s_\delta(E_i) + \varepsilon 2^{-i}$ olan bir δ-örtüsü alın. Bunlar birlikte $E$'nin bir δ-örtüsünü oluşturur, dolayısıyla $\mathcal{H}^s_\delta(E) \le \sum_i \mathcal{H}^s_\delta(E_i) + \varepsilon \le \sum_i \mathcal{H}^s(E_i) + \varepsilon$ olur. Önce $\varepsilon \to 0$, sonra $\delta \to 0$ alın.

(2) $\operatorname{dist}(A, B) > \delta$ olsun. Çapı en çok $\delta$ olan bir küme hem $A$ ile hem $B$ ile kesişemez. Bu yüzden $A \cup B$'nin her δ-örtüsü, $A$'nın bir δ-örtüsüne ve $B$'nin bir δ-örtüsüne ayrılır ve $\mathcal{H}^s_\delta(A \cup B) \ge \mathcal{H}^s_\delta(A) + \mathcal{H}^s_\delta(B)$ olur. $\delta \to 0$ alın ve @thm:haus-metric-borel teoremini kullanın.

(3) Bir kümenin kapanışı $\overline{U}$, $U$ ile aynı çapa sahiptir.
:::

Düzlemde $s = 1$ için $\mathcal{H}^1$, @exr:omeas-caratheodory-linear alıştırmasındaki doğrusal ölçüdür. $\mathcal{H}^s_\delta$ dış ölçüleri uzak kümeler üzerinde toplamsal olmak zorunda değildir (@exr:haus-delta-not-metric), bu yüzden (2) için limit gereklidir.

::: proposition prop:haus-counting
$E$ sonluysa $\mathcal{H}^0(E)$, $E$'nin nokta sayısıdır; $E$ sonsuzsa $\mathcal{H}^0(E) = \infty$ olur.
:::

::: proof
$\mathcal{H}^0_\delta(E)$, $E$'yi örten ve çapı en çok $\delta$ olan kümelerin en küçük sayısıdır. $E$'nin $k$ noktası varsa ve $\delta$, bu noktalardan herhangi ikisi arasındaki en küçük uzaklıktan küçükse, böyle her küme en çok bir nokta içerir. Bu yüzden, örtü olarak $k$ nokta alınınca $\mathcal{H}^0_\delta(E) = k$ olur. Sonsuz bir $E$, her $k$ için $k$ noktalı alt kümelere sahiptir, dolayısıyla her $k$ için $\mathcal{H}^0(E) \ge k$ olur.
:::

$E \subseteq X$ kümesinden bir $Y$ metrik uzayına giden bir $f$ dönüşümü, her $x, y \in E$ için $d(f(x), f(y)) \le L \, d(x, y)$ ise $L > 0$ sabitiyle Lipschitz'tir. $d(f(x), f(y)) = d(x, y)$ ise izometridir, $d(f(x), f(y)) = r \, d(x, y)$ ise $r > 0$ oranlı bir benzerliktir.

::: proposition prop:haus-lipschitz
$f : E \to Y$ dönüşümü $L$ sabitiyle Lipschitz olsun ve $s \ge 0$ olsun. O zaman $\mathcal{H}^s(f(E)) \le L^s \, \mathcal{H}^s(E)$ olur. $f$ bir izometriyse $\mathcal{H}^s(f(E)) = \mathcal{H}^s(E)$ olur.
:::

::: proof
$\{U_j\}$, $E$'nin bir δ-örtüsüyse, $f(U_j \cap E)$ kümeleri $f(E)$'nin bir $L\delta$-örtüsünü oluşturur ve $\operatorname{diam} f(U_j \cap E) \le L \operatorname{diam} U_j$ olur. Bu yüzden $\mathcal{H}^s_{L\delta}(f(E)) \le L^s \sum_j (\operatorname{diam} U_j)^s$ ve dolayısıyla $\mathcal{H}^s_{L\delta}(f(E)) \le L^s \mathcal{H}^s_\delta(E)$ olur. $\delta \to 0$ alın. Bir izometrinin $f(E) \to E$ tersi de izometridir; bu, öbür eşitsizliği verir.
:::

::: proposition prop:haus-scaling
$f : E \to Y$, $r$ oranlı bir benzerlikse $\mathcal{H}^s(f(E)) = r^s \, \mathcal{H}^s(E)$ olur. Özel olarak, $E \subseteq \mathbb{R}^n$, $r > 0$ ve $x \in \mathbb{R}^n$ için $\mathcal{H}^s(rE + x) = r^s \, \mathcal{H}^s(E)$ olur.
:::

::: proof
@prop:haus-lipschitz önermesini $f$ için $L = r$ ile, tersi için $L = 1/r$ ile kullanın.
:::

Şimdi $\mathcal{H}^n$ ile Lebesgue ölçüsü $m_n$'yi karşılaştıralım. $\alpha_n = \pi^{n/2}/\Gamma(\frac n2 + 1)$, $\mathbb{R}^n$ içindeki birim yuvarın hacmi olsun ($\Gamma$, Euler'in gama fonksiyonudur). Böylece $\alpha_1 = 2$ ve $\alpha_2 = \pi$ olur.

::: proposition prop:haus-lebesgue-line
1. $\mathbb{R}$ üzerinde her $E$ kümesi için $\mathcal{H}^1(E) = m^*(E)$ olur.
2. Öklid uzaklığıyla $\mathbb{R}^n$ üzerinde, Borel kümelerinde $\mathcal{H}^n = \kappa_n m_n$ olur. Burada $\kappa_n = \mathcal{H}^n((0, 1]^n)$ bir sabittir ve $1 \le \kappa_n \le n^{n/2}$ sağlanır.
:::

::: proof
(1) $U \subseteq \mathbb{R}$ kümesi, uzunluğu $\operatorname{diam} U$ olan bir aralıkta bulunur, dolayısıyla $m^*(U) \le \operatorname{diam} U$ olur. $E$'nin her δ-örtüsü için $m^*(E) \le \sum_j m^*(U_j) \le \sum_j \operatorname{diam} U_j$ olur, yani $m^*(E) \le \mathcal{H}^1_\delta(E)$ olur. Tersine, $E$'yi örten ve $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$ olan açık $I_k$ aralıklarını alın (@eq:omeas-outer). Her $I_k$ aralığını uzunluğu en çok $\delta$ olan sonlu sayıda aralığa bölün. Bunlar aynı toplamla bir δ-örtüsü oluşturur, dolayısıyla $\mathcal{H}^1_\delta(E) \le m^*(E) + \varepsilon$ olur.

(2) Ötelemeler izometridir. Bu yüzden @thm:haus-properties ve @prop:haus-lipschitz gereğince $\mathcal{H}^n$, öteleme altında değişmez bir Borel ölçüsüdür. $Q = (0, 1]^n$ olsun. $Q$'yu, kenarı $1/k$ ve çapı $\sqrt n/k$ olan $k^n$ küpe bölün. Bu, $\mathcal{H}^n_{\sqrt n/k}(Q) \le k^n (\sqrt n/k)^n = n^{n/2}$ verir, yani $\kappa_n \le n^{n/2}$ olur. Çapı $d$ olan bir $U$ kümesi, kenarı $d$ olan kapalı bir küpte bulunur, dolayısıyla $m_n^*(U) \le d^n$ olur. $Q$'nun her örtüsü için $1 = m_n(Q) \le \sum_j (\operatorname{diam} U_j)^n$ olur, yani $\kappa_n \ge 1$ olur. Şimdi @thm:omeas-translation-unique teoremi $\mathcal{H}^n = \kappa_n m_n$ eşitliğini verir.
:::

Kesin sabit $\kappa_n = 2^n/\alpha_n$'dir; böylece $\kappa_1 = 1$ ve $\kappa_2 = 4/\pi \approx 1.273$ olur. Bunu ispatsız veriyoruz. Bir yarısı, yine ispatsız verdiğimiz izodiametrik eşitsizlikten çıkar [@mattila1995, Bölüm 4]: bir Borel kümesi $U \subseteq \mathbb{R}^n$ için $m_n(U) \le \alpha_n (\operatorname{diam} U/2)^n$ olur; bu, aynı çaplı bir yuvarın hacmidir. Kapalı $U_j$ kümelerinden oluşan bir örtü için bu, $\sum_j (\operatorname{diam} U_j)^n \ge \frac{2^n}{\alpha_n} \sum_j m_n(U_j)$ verir, yani $\kappa_n \ge 2^n/\alpha_n$ olur. Diğer yarısı için, Bölüm 10'da ispatlanan türden bir örtü teoremi gerekir. $\mathbb{R}^n$ üzerinde $\mathcal{H}^n = m_n$ olmasını isteyen kitaplar, [@mattila1995] kitabında olduğu gibi @def:haus-measure tanımını $\alpha_n/2^n$ ile çarpar.

Sabit, uzaklığa bağlıdır. $\mathbb{R}^n$ üzerinde $d_\infty(x, y) = \max_i |x_i - y_i|$ ile, çapı $t$ olan bir küme yine kenarı $t$ olan bir küpte bulunur ve kenarı $1/k$ olan bir küpün çapı $1/k$'dır. O zaman (2)'nin ispatı $1 \le \kappa_n \le 1$ verir, dolayısıyla tam olarak $\mathcal{H}^n = m_n$ olur. Mathlib'in ispatladığı durum budur (notlara bakın).

::: example ex:haus-segment
$\mathbb{R}^n$ içinde uzunluğu $\ell$ olan bir $S$ doğru parçası, $[0, \ell]$ aralığının bir izometri altındaki görüntüsüdür. @prop:haus-lipschitz ve @prop:haus-lebesgue-line gereğince $\mathcal{H}^1(S) = m([0, \ell]) = \ell$ olur.
:::

::: check chk:haus-measure
1. $\mathcal{H}^0(\{0, \frac12, 1\})$ ve $\mathcal{H}^1(\{0, \frac12, 1\})$ değerlerini bulun.
2. $\mathbb{R}^2$ içindeki birim karenin sınırının $\mathcal{H}^1$ değerini bulun.
3. Öklid uzaklığıyla, $\kappa_2 = 4/\pi$ değerini kullanarak birim diskin $\mathcal{H}^2$ değerini bulun.
:::
