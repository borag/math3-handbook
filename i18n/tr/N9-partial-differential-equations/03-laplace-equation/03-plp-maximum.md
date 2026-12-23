---
title: "Güçlü maksimum ilkesi"
source: content/N9-partial-differential-equations/03-laplace-equation/03-plp-maximum.md
source_hash: "06a789dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bağlantılı kümeler

::: theorem thm:plp-strong-maximum (Harmonik fonksiyonlar için güçlü maksimum ilkesi) {lean="none: Mathlib has the maximum principle only for complex differentiable functions, not for harmonic functions on R^n"}
$U$ açık ve $u$, $U$ üzerinde harmonik olsun.

1. $U$ bağlantılı olsun. $u(x_0) \ge u(x)$ eşitsizliğini her $x \in U$ için sağlayan bir $x_0 \in U$ noktası varsa $u$, $U$ üzerinde sabittir.
2. $U$, bağlantılı olsun ya da olmasın, sınırlı ve boştan farklı olsun; $u$ da $\bar U$ üzerinde sürekli olsun. O zaman şu geçerlidir:
$$ \max_{\bar U} u = \max_{\partial U} u . $$ {#eq:plp-weak-maximum}

İki madde de minimumlar için de geçerlidir.
:::

::: proof
*Madde 1.* $M = u(x_0)$ ve $W = \{ x \in U : u(x) = M \}$ olsun. O zaman $W$ boş değildir ve $u$ sürekli olduğundan $U$ içinde kapalıdır. $W$'nin açık olduğunu gösteriyoruz. $x \in W$ ve $\bar B(x, r) \subseteq U$ olsun. @eq:plp-mean-value gereğince şu geçerlidir:
$$ 0 = M - u(x) = \frac{1}{\omega_n r^n} \int_{B(x, r)} \big( M - u(y) \big) \, dy . $$
İntegrant süreklidir ve en az $0$'dır. Bir noktada pozitif olsaydı o noktanın yakınında da pozitif olurdu, dolayısıyla integral de pozitif olurdu. Demek ki $B(x, r)$ üzerinde $u = M$'dir ve $B(x, r) \subseteq W$'dir. $U$ bağlantılı olduğundan $W = U$'dur.

*Madde 2.* $\bar U$ kümesi kompakttır, dolayısıyla $u$'nun $\bar U$ üzerinde, bir $x_0$ noktasında bir $M$ maksimumu vardır. $x_0 \in \partial U$ ise ispat biter. Değilse $V$, $U$'nun $x_0$'ı içeren bağlantılı bileşeni olsun. $V$ açıktır, çünkü $V$'nin bir noktasının çevresinde, $U$ içinde kalan her yuvar bağlantılıdır ve dolayısıyla $V$ içindedir. Madde 1 gereğince $V$ üzerinde $u = M$'dir, süreklilik gereğince $\bar V$ üzerinde de $u = M$'dir.

$V$ kümesi sınırlıdır ve boş değildir, dolayısıyla kapalı değildir: $\mathbb{R}^n$'nin hem açık hem kapalı alt kümeleri yalnızca $\emptyset$ ve $\mathbb{R}^n$'dir. $z \in \bar V \setminus V$ olsun. $z$, $U$'da olsaydı $z$ çevresinde, $U$ içindeki bir yuvar $V$ ile kesişirdi ve o zaman $z \in V$ olurdu. Demek ki $z \in \partial U$ ve $u(z) = M$'dir.

Minimumlar için $-u$'yu kullanın.
:::

Birinci maddeye **harmonik fonksiyonlar için güçlü maksimum ilkesi** (strong maximum principle for harmonic functions) denir. İkinci madde bağlantılı bir küme gerektirmez. Ona çoğu zaman zayıf maksimum ilkesi denir. @fig:plp-maximum birinci maddenin düşüncesini gösteriyor.

::: figure fig:plp-maximum {fig=n9-plp-maximum width=0.8}
Bağlantılı bir $U$ kümesinde $x_0$'dan $x$'e giden bir yuvarlar zinciri. Her yuvarın merkezi ondan önceki yuvarın içindedir. $u$'nun maksimumu $x_0$'daysa $u$ ilk yuvar üzerinde sabittir. Demek ki maksimumunu bir sonraki merkezde de alır ve bu, $x$'e kadar böyle sürer.
:::

::: pitfall pit:plp-connected (İçerideki bir maksimum $u$'yu sabit yapmaz)
$U$, kapanışları ayrık olan iki açık yuvarın birleşimi olsun; birincisi üzerinde $u = 1$, ikincisi üzerinde $u = 0$ olsun. O zaman $u$, $U$ üzerinde harmoniktir ve maksimumunu birinci yuvarın her noktasında alır, ama $u$ sabit değildir. Bunun nedeni $U$'nun bağlantılı olmamasıdır. Madde 1 yalnızca maksimum noktasının bileşeni üzerinde geçerlidir. Madde 2 geçerlidir: birinci yuvarın sınırı üzerinde $u = 1$'dir.
:::

::: pitfall pit:plp-unbounded (Sınırsız kümeler)
$x_n > 0$ yarı uzayı üzerinde $u = x_n$ fonksiyonu harmoniktir ve sınırda $0$'dır, ama $0$, fonksiyonun içerideki değerleri için bir üst sınır değildir. Madde 2, sınırlı bir küme ya da sonsuzda bir koşul gerektirir (@exr:plp-exterior).
:::

## Dirichlet probleminin en çok bir çözümü vardır

$U$ sınırlı olsun. Kaynaklı [[dirichlet-problem|Dirichlet problemi]], $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olan ve şunları sağlayan bir $u$ bulmaktır:
$$ -\Delta u = f \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U . $$ {#eq:plp-dirichlet}

::: corollary cor:plp-uniqueness (Teklik ve verilere bağımlılık) {lean="none: needs the maximum principle for harmonic functions on R^n, which Mathlib does not have"}
$U$ sınırlı, açık ve boştan farklı olsun. $u_1$ ve $u_2$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun. Bunlar @eq:plp-dirichlet problemini $U$ üzerinde aynı $f$ fonksiyonuyla ve $g_1$ ve $g_2$ sınır değerleriyle çözsün. O zaman şu geçerlidir:
$$ \max_{\bar U} |u_1 - u_2| = \max_{\partial U} |g_1 - g_2| . $$ {#eq:plp-dependence}
Özel olarak @eq:plp-dirichlet probleminin en çok bir çözümü vardır.
:::

::: proof
$w = u_1 - u_2$ fonksiyonu $U$ üzerinde harmonik ve $\bar U$ üzerinde süreklidir; sınır değerleri $g_1 - g_2$'dir. $w$ ve $-w$ için @thm:plp-strong-maximum teoreminin 2. maddesi gereğince hem $\max w$ hem $\max (-w)$ değerine $\partial U$ üzerinde ulaşılır. İkisinden büyük olanı $\max |w|$'dir. $g_1 = g_2$ ise bu $0$'dır.
:::

Demek ki Dirichlet problemi, iyi konulmuş bir problemin (@def:pcl-well-posed) üç özelliğinden ikisini taşır: teklik ve verilere bağımlılık. Varlık daha zordur. Bölüm 4 onu yuvarlar için, sonra da başka birçok küme için ispatlar.

::: example ex:plp-hot-side (Karenin merkezi)
$Q = (0, 1)^2$ olsun. $u$, $Q$ üzerinde sınırlı bir harmonik fonksiyon olsun ve köşeler dışında $\partial Q$'ya sürekli olarak genişlesin; üst kenardaki değeri $1$, öteki kenarlardaki değeri $0$ olsun. Böyle bir fonksiyon vardır: @fig:plp-opening için yazılan program, $\sin(k\pi x) \sinh(k\pi y)$ terimlerinden oluşan serisini toplar. $c$ merkezinde $u$ kaçtır?

Kareyi $90$, $180$ ve $270$ derece döndürün. Bu, öteki kenarlardan birinde değeri $1$ olan üç harmonik fonksiyon daha verir. Dört fonksiyonun $s$ toplamının sınır değeri, köşeler dışında $1$'dir. $Q$ üzerinde $s = 1$ ise $4u(c) = s(c) = 1$ ve $u(c) = \frac14$'tür.

@cor:plp-uniqueness doğrudan uygulanamaz, çünkü $s$'nin $p_1, \dots, p_4$ köşelerinde değeri yoktur. $w = s - 1$ olsun; bu fonksiyon sınırlıdır. $\varepsilon > 0$ olsun. $q(x) = \sum_j \log \frac{2}{|x - p_j|}$ fonksiyonu $Q$ üzerinde harmonik ve pozitiftir, köşelerde ise $\infty$'a ıraksar. Demek ki $w - \varepsilon q$'nun, köşe olmayan sınır noktalarındaki limitleri en çok $0$'dır ve köşelerde $-\infty$'a ıraksar.

$w - \varepsilon q$, $Q$ üzerinde pozitif bir değer alsaydı $Q$'da pozitif bir maksimumu olurdu. Güçlü maksimum ilkesi gereğince pozitif bir sabit olurdu; bu, sınırdaki limitleriyle çelişir. Dolayısıyla her $\varepsilon > 0$ için $w \le \varepsilon q$'dur ve buradan $w \le 0$ çıkar. $-w$ için aynı akıl yürütme $w = 0$ verir.
:::

## Kaynaklı bir denklemle karşılaştırma

$\Delta w \ge 0$ için de maksimum sınırdadır. Bunu doğrudan ispatlıyoruz, çünkü sonraki kısımlar buna ihtiyaç duyar.

::: lemma lem:plp-weak-maximum (Zayıf maksimum ilkesi) {lean="none: Mathlib has no weak maximum principle for functions with a nonnegative Laplacian on R^n"}
$U$ sınırlı, açık ve boştan farklı olsun. $w$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun; $U$ üzerinde $\Delta w \ge 0$ olsun. O zaman $\max_{\bar U} w = \max_{\partial U} w$'dir.
:::

::: proof
$\varepsilon > 0$ ve $w_\varepsilon(x) = w(x) + \varepsilon |x|^2$ olsun. O zaman $\Delta w_\varepsilon \ge 2n\varepsilon > 0$'dır. $U$'daki bir maksimumda bütün $\partial^2 w_\varepsilon / \partial x_j^2$'ler en çok $0$ olurdu, dolayısıyla $w_\varepsilon$'un $U$'da maksimumu yoktur. $\bar U$ kompakt kümesi üzerindeki maksimumu $\partial U$'dadır. $\bar U$ üzerinde $|x| \le R$ olsun. O zaman $x \in \bar U$ için şu geçerlidir:
$$ w(x) \le w_\varepsilon(x) \le \max_{\partial U} w_\varepsilon \le \max_{\partial U} w + \varepsilon R^2 . $$
$\varepsilon \to 0$ olsun.
:::

::: proposition prop:plp-bound (Karşılaştırma ve ikinci dereceden bir fonksiyonla bir sınır) {lean="none: needs the weak maximum principle for the Laplacian on R^n, which Mathlib does not have"}
$U$ sınırlı, açık ve boştan farklı olsun. $u$ ve $v$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun.

1. $U$ üzerinde $-\Delta u \le -\Delta v$ ve $\partial U$ üzerinde $u \le v$ ise $U$ üzerinde $u \le v$'dir.
2. $u$, @eq:plp-dirichlet problemini $U$ üzerinde $|f| \le F$ ile çözsün ve $U \subseteq \bar B(c, R)$ olsun. O zaman her $x \in U$ için şu geçerlidir:
$$ |u(x)| \le \max_{\partial U} |g| + \frac{F}{2n} \big( R^2 - |x - c|^2 \big) . $$ {#eq:plp-bound}
:::

::: proof
*Madde 1.* $w = u - v$ olsun. O zaman $U$ üzerinde $\Delta w \ge 0$ ve $\partial U$ üzerinde $w \le 0$'dır. @lem:plp-weak-maximum gereğince $w \le 0$'dır.

*Madde 2.* $v(x)$, @eq:plp-bound eşitsizliğinin sağ tarafı olsun. O zaman $-\Delta v = \frac{F}{2n} \cdot 2n = F$'dir, dolayısıyla $-\Delta(\pm u) = \pm f \le -\Delta v$'dir. $\partial U$ sınırı $\bar B(c, R)$ içindedir, dolayısıyla $\partial U$ üzerinde $v \ge \max |g| \ge \pm u$'dur. Madde 1, $\pm u \le v$ verir.
:::

::: example ex:plp-square (İkinci dereceden iki fonksiyon arasında)
$u$, $Q = (0, 1)^2$ karesi üzerinde $-\Delta u = 1$ denklemini, $\partial Q$ üzerinde $u = 0$ ile çözsün. Bu, sabit bir yük altındaki bir zarın yüksekliğidir. $c = (\frac12, \frac12)$ olsun. O zaman her $x \in Q$ için şu geçerlidir:
$$ \frac14 \Big( \frac14 - |x - c|^2 \Big) \le u(x) \le \frac14 \Big( \frac12 - |x - c|^2 \Big) . $$ {#eq:plp-square}
Sağ taraf @prop:plp-bound önermesinin 2. maddesinden gelir, çünkü $Q$, $R^2 = \frac12$ ile $c$ çevresindeki yuvarın içindedir. Sol taraf için, önce, $0$ ve $u$'ya uygulanan 1. madde gereğince $Q$ üzerinde $u \ge 0$'dır. $v = \frac14(\frac14 - |x - c|^2)$ fonksiyonu $-\Delta v = 1$ denklemini çözer ve $c$ çevresindeki $\frac12$ yarıçaplı çember üzerinde $0$'dır; orada $u \ge 0$'dır. Demek ki bu diskte $v \le u$'dur, diskin dışında ise $v \le 0 \le u$'dur.

Merkezde $0.0625 \le u(c) \le 0.125$'tir. @sec:plp-discrete kısmının beş noktalı denklemleri $u(c) = 0.0737$ verir.
:::

::: check chk:plp-maximum
1. Sınırlı bağlantılı bir $U$ kümesi üzerinde harmonik olan bir fonksiyon $\bar U$ üzerinde süreklidir; $\partial U$ üzerinde $0 \le u \le 1$'dir ve iki değere de ulaşılır. Bir $x \in U$ için $u(x) = 1$ olabilir mi?
2. İki sınır verisi arasındaki fark en çok $0.01$'dir. İki harmonik fonksiyon arasındaki fark $U$'da ne kadar olabilir?
3. $\mathbb{R}^3$'te, yarıçapı $1$ olan bir yuvarın içinde kalan bir kümenin sınırında $u = 0$ ile, $|f| \le 1$ olan $-\Delta u = f$'nin çözümü için bir sınır verin.
:::
