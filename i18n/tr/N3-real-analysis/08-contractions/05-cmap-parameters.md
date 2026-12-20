---
title: Verilere bağımlılık
source: content/N3-real-analysis/08-contractions/05-cmap-parameters.md
source_hash: "671416f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir denklemin verileri nadiren tam olarak bilinir. Ölçülmüş bir başlangıç değeri, yuvarlanmış bir katsayı ya da bir bilgisayar adımı denklemi biraz değiştirir. Yararlı bir varlık teoremi, bu durumda çözümün de yalnızca biraz değiştiğini söylemelidir. Bir büzülme dönüşümü için bu, sonsal sınırdan neredeyse bedavaya gelir.

::: proposition prop:cmap-parameter (Bir parametreye bağlı sabit noktalar)
$X$ boş olmayan bir tam metrik uzay, $P$ bir metrik uzay ve $f \colon X \times P \to X$ olsun. $0 \le L < 1$ olsun ve şunları varsayalım:

1. Her $x, y \in X$ ve $\mu \in P$ için $d(f(x, \mu), f(y, \mu)) \le L \, d(x, y)$;
2. her $x \in X$ için $\mu \mapsto f(x, \mu)$ dönüşümü süreklidir.

Her $\mu \in P$ için $p(\mu)$, $f(\cdot, \mu)$ dönüşümünün sabit noktası olsun. O zaman şu eşitsizlik geçerlidir:
$$ d(p(\mu), p(\nu)) \le \frac{d \big( f(p(\nu), \mu), f(p(\nu), \nu) \big)}{1 - L} , $$ {#eq:cmap-parameter}
Ayrıca $\mu \mapsto p(\mu)$ dönüşümü süreklidir. Her $x$ için $d(f(x, \mu), f(x, \nu)) \le M \, d(\mu, \nu)$ ise $p$, $M/(1 - L)$ sabitiyle bir Lipschitz dönüşümüdür.
:::

::: proof
$p(\mu)$ sabit noktası @thm:cmap-banach gereğince vardır. @eq:cmap-distance-bound eşitsizliğini $f(\cdot, \mu)$ büzülme dönüşümüne $x = p(\nu)$ noktasında uygulayın. $p(\nu) = f(p(\nu), \nu)$ olduğundan $d(x, f(x, \mu))$ uzaklığı, @eq:cmap-parameter ifadesinin payıdır. $\mu \to \nu$ iken bu pay, koşul 2 gereğince $0$'a yakınsar, dolayısıyla $p(\mu) \to p(\nu)$. Son iddia @eq:cmap-parameter ifadesinden çıkar.
:::

::: lean prop:cmap-parameter
:::

Önerme, bütün parametreler için ortak bir $L$ sabiti gerektirir. Bu sabit olmazsa sabit nokta sıçrayabilir. $[0, 1]$ üzerinde $x \mapsto \mu x$ dönüşümünün sabit noktası, $0 \le \mu < 1$ için $0$'dır. $\mu = 1$ için ise her nokta sabittir.

## Başlangıç değerleri ve sağ taraflar

Başlangıç değer probleminde veriler, başlangıç değeri ve sağ taraftır. $f$ ve $g$ fonksiyonları $[a, b] \times \mathbb{R}^n$ üzerinde sürekli olsun ve $f$, @eq:cmap-lipschitz Lipschitz koşulunu $L$ sabitiyle sağlasın. $y$, $y' = f(t, y)$, $y(a) = y_0$ problemini, $z$ ise $z' = g(t, z)$, $z(a) = z_0$ problemini çözsün.

Ağırlıklı norm ve @prop:cmap-parameter, $y$ ile $z$'yi bir seferde karşılaştırır. $f$'nin $y_0$ başlangıç değeriyle Picard operatörü, $\lVert \cdot \rVert_{2L}$ normunda $\tfrac12$ sabitiyle bir büzülme dönüşümüdür. Bu operatör $z$'yi maksimum normunda en çok $|y_0 - z_0| + (b - a) \varepsilon$ kadar kaydırır. Burada $\varepsilon = \max |f - g|$. Böylece @eq:cmap-distance-bound eşitsizliği $\lVert y - z \rVert_{2L} \le 2 \big( |y_0 - z_0| + (b - a) \varepsilon \big)$ verir. N1'deki Grönwall eşitsizliği, $2 e^{2L(t - a)}$ yerine $e^{L(t - a)}$ ile daha keskin bir sınır verir.

::: theorem thm:cmap-dependence (Verilere sürekli bağımlılık)
$f$, $g$, $y$ ve $z$ yukarıdaki gibi olsun ve her $(t, x)$ için $|f(t, x) - g(t, x)| \le \varepsilon$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ |y(t) - z(t)| \le \big( |y_0 - z_0| + \varepsilon (t - a) \big) e^{L(t - a)} \qquad (a \le t \le b) . $$
:::

::: proof
$c \in (a, b]$ seçin ve $u(t) = |y(t) - z(t)|$ olsun. $y$ ve $z$ için @eq:cmap-ivp-integral eşitliğinden şu çıkar:
$$ y(t) - z(t) = y_0 - z_0 + \int_a^t \big( f(s, y(s)) - f(s, z(s)) \big) \, ds + \int_a^t \big( f(s, z(s)) - g(s, z(s)) \big) \, ds . $$
Birinci integrandın büyüklüğü en çok $L u(s)$, ikincinin büyüklüğü en çok $\varepsilon$'dur. Böylece $a \le t \le c$ için şu olur:
$$ u(t) \le |y_0 - z_0| + \varepsilon (c - a) + L \int_a^t u(s) \, ds . $$
$u$ fonksiyonu süreklidir ve $u \ge 0$ olduğundan @thm:gronwall, $a \le t \le c$ için $u(t) \le \big( |y_0 - z_0| + \varepsilon (c - a) \big) e^{L(t - a)}$ verir. $t = c$ alın.
:::

Sınır keskindir. $y' = y$ için $y(0) = 1$ ve $z(0) = 1 + \delta$ başlangıç değerli çözümler $e^t$ ve $(1 + \delta) e^t$ olup farkları $\delta e^t$'dir. Bu, $L = 1$ ve $\varepsilon = 0$ ile elde edilen sınırdır. Başlangıç değerindeki bir hata $e^{L(t - a)}$ çarpanıyla büyüyebilir ve hiçbir hesaplama yöntemi bu büyümeyi önleyemez.

Teorem, denklemdeki bir parametreyi de denetler. $P$ kompakt bir parametre metrik uzayı olsun ve $f(t, y, \mu)$, $[a, b] \times \mathbb{R}^n \times P$ üzerinde sürekli olsun, $y$ değişkenine göre ortak bir $L$ Lipschitz sabiti bulunsun. Kompakt bir kümede $f$ düzgün süreklidir ve teorem $g = f(\cdot, \cdot, \nu)$ ile çözümün $\mu$'ye sürekli bağlı olduğunu gösterir (@exr:cmap-ode-dependence). Çözümün bir parametreye göre türevi, $f$'nin bir türevini gerektirir. Grönwall kendi eşitsizliğini bu soru için ispatladı [@gronwall1919] ve N4 bunu ele alır.

::: check chk:cmap-parameters
1. $p(\mu)$, $\mathbb{R}$ üzerinde $x \mapsto \tfrac12 \cos x + \mu$ dönüşümünün sabit noktası olsun. $|p(\mu) - p(\nu)| \le 2 |\mu - \nu|$ olduğunu gösterin.
2. $y' = \sin y$ denkleminin $y(0) = 0$ ve $y(0) = 10^{-3}$ başlangıç değerli çözümleri $[0, 5]$ üzerinde karşılaştırılıyor. Farklarını sınırlayın.
3. @prop:cmap-parameter, $P = [0, 1]$ olmak üzere $[0, 1]$ üzerinde $f(x, \mu) = \mu x$ için neden geçersizdir?
:::
