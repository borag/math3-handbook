---
title: Süreklilik
source: content/N1-calculus/05-continuity/04-cont-continuity.md
source_hash: "79745aa8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $p$ polinomu için @ex:cont-limit-algebra içinde $\lim_{x \to a} p(x) = p(a)$ bulunmuştu: limit, değere eşittir. @ex:cont-no-limit içindeki $H$ için bu, 0 noktasında geçerli değildir ve $H$'nin grafiğinde orada bir kopukluk vardır. Okulda sürekli bir fonksiyon, grafiği kalemi kaldırmadan çizilebilen fonksiyondur. Tanım bu fikri her seferinde tek bir noktada kesinleştirir: $a$ yakınında $x$'teki küçük değişimler, $f(a)$ yakınında $f(x)$'te küçük değişimler verir.

Yine $a = 1$ noktasında $f(x) = x^2$ fonksiyonunu alın. $|x^2 - 1| < 0.01$ elde etmek için, @ex:cont-limit-proofs içindeki $\delta = \min(1, \varepsilon/3)$ tarifine göre $|x - 1| < 0.0033$ olması yeterlidir. Bu, @fig:cont-epsilon-delta içindeki kutudur, ama şimdi kutunun merkezi grafiğin $(a, f(a))$ noktasıdır ve $x = a$ noktasına izin verilir.

::: definition def:continuous-at (Bir noktada süreklilik)
$f : D \to \mathbb{R}$ ve $a \in D$ olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $\delta > 0$ varsa, $f$ fonksiyonu $a$ noktasında **sürekli**dir (continuous):
$$ |f(x) - f(a)| < \varepsilon \quad\text{şu koşulu sağlayan her } x \in D \text{ için: } |x - a| < \delta . $$
$f$ fonksiyonu $a$ noktasında sürekli değilse $a$ noktasında süreksizdir ve $a$, $f$'nin bir süreksizlik noktasıdır.
:::

::: lean def:continuous-at
:::

@def:function-limit ile bu tanım arasında iki fark vardır: $a$ noktası $D$ içinde olmalıdır ve $L$ yerine $f(a)$ gelir. $a$, $D$'nin bir noktasıysa ve $D$'nin başka noktaları ona istenildiği kadar yakınsa iki tanım örtüşür: $f$ ancak ve ancak $\lim_{x \to a} f(x) = f(a)$ ise $a$ noktasında süreklidir. En çok kullandığımız biçim budur. $D = \{1, 2, 3\}$ içindeki $a = 1$ gibi, $a$ noktasının yakınında $D$'nin başka noktası yoksa, küçük bir $\delta$ yalnızca $x = a$ noktasını bırakır ve her $f$ fonksiyonu $a$ noktasında süreklidir.

::: definition def:continuous-on (Bir küme üzerinde süreklilik)
$f : D \to \mathbb{R}$ ve $S \subseteq D$ olsun. $f$ fonksiyonu $S$ kümesinin her noktasında sürekliyse $S$ üzerinde süreklidir. Tanım kümesinin her noktasında sürekli olan bir fonksiyona **sürekli fonksiyon** (continuous function) denir.
:::

::: lean def:continuous-on
:::

@thm:sequential-criterion ile süreklilik dizilerle ilgili bir önermeye dönüşür ve çoğu ispatta onu böyle kullanırız.

::: corollary cor:cont-sequential (Dizisel süreklilik)
$f : D \to \mathbb{R}$ fonksiyonu ancak ve ancak $D$ içinde $x_n \to a$ olan her $(x_n)$ dizisi için $f(x_n) \to f(a)$ ise $a \in D$ noktasında süreklidir.
:::

::: proof
$x_n = a$ olan terimlerde $f(x_n) = f(a)$ olduğundan bu terimler hiçbir şeyi değiştirmez. Diğer terimler için @thm:sequential-criterion teoremini $L = f(a)$ ile kullanın. $a$ noktasının yakınında $D$'nin başka noktası yoksa, $D$ içinde $a$'ya yakınsayan her dizi bir indisten itibaren $a$'ya eşittir ve iki taraf da doğrudur.
:::

::: lean cor:cont-sequential
:::

Demek ki sürekli bir fonksiyon dizilerin limitleriyle yer değiştirir: $f(\lim x_n) = \lim f(x_n)$. @sec:cont-limit-algebra kısmındaki kurallar ilk sürekli fonksiyonları verir.

::: theorem thm:continuity-algebra (Sürekli fonksiyonların toplamı, çarpımı ve oranı)
$f$ ve $g$, $a \in D$ noktasında sürekli olsun. O zaman $f + g$, her $c$ sayısı için $cf$ ve $fg$ fonksiyonları $a$ noktasında süreklidir. $g(a) \ne 0$ ise $f/g$ fonksiyonu $a$ noktasında süreklidir.
:::

::: proof
$D$ içinde $x_n \to a$ olsun. @cor:cont-sequential gereğince $f(x_n) \to f(a)$ ve $g(x_n) \to g(a)$ olur. O zaman @thm:limit-algebra $f(x_n) + g(x_n) \to f(a) + g(a)$ verir, $cf$ ve $fg$ için de aynısı geçerlidir; böylece @cor:cont-sequential sürekliliği verir. $f/g$ için tanım kümesi, $g(x) \ne 0$ olan $x \in D$ noktalarının kümesidir. Bu kümedeki bir dizi için $g(x_n) \to g(a) \ne 0$ olduğundan $f(x_n)/g(x_n) \to f(a)/g(a)$ olur.
:::

::: lean thm:continuity-algebra
:::

::: proposition prop:polynomials-continuous (Polinomlar süreklidir)
Her $p(x) = c_0 + c_1 x + \dots + c_k x^k$ polinomu $\mathbb{R}$ üzerinde süreklidir. $p$ ve $q$ polinomlarıyla yazılan her $p/q$ rasyonel fonksiyonu, $q(a) \ne 0$ olan her $a$ noktasında süreklidir.
:::

::: proof
Sabit bir fonksiyon süreklidir; her $\delta$ işe yarar. $x \mapsto x$ fonksiyonu süreklidir; $\delta = \varepsilon$ işe yarar. @thm:continuity-algebra ve $j$ üzerinden tümevarımla, her $x^j = x \cdot x^{j - 1}$ kuvveti süreklidir, dolayısıyla her $c_j x^j$ süreklidir ve toplamları da süreklidir. $p/q$ ile ilgili önerme, @thm:continuity-algebra teoreminin oranla ilgili kısmıdır.
:::

::: lean prop:polynomials-continuous
:::

Bazı fonksiyonlar $x$'ten dört işlemle kurulmaz. Onlar için tanıma döneriz.

::: example ex:cont-sqrt (İki sürekli fonksiyon daha)
1. Mutlak değer. $\big||x| - |a|\big| \le |x - a|$ eşitsizliği (üçgen eşitsizliğinden, @thm:reals-triangle), her $a$ noktasında $\delta = \varepsilon$ seçiminin işe yaradığını gösterir. Yani $x \mapsto |x|$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir.
2. $[0, \infty)$ üzerinde karekök. $a > 0$ noktasında
$$ \left|\sqrt x - \sqrt a\right| = \frac{|x - a|}{\sqrt x + \sqrt a} \le \frac{|x - a|}{\sqrt a} , $$
yani $\delta = \varepsilon\sqrt a$ işe yarar. $a = 0$ noktasında $0 \le x < \varepsilon^2$ için $\sqrt x < \varepsilon$ olur, yani $\delta = \varepsilon^2$ işe yarar. $\delta$, $a$'ya bağlıdır: 0 yakınında daha küçük olmalıdır. Bölüm 6 bu soruya düzgün süreklilikle geri döner.
:::

Sıra bileşkede. $g$, $a$ noktasında ve $f$, $g(a)$ noktasında sürekliyse, $x$'teki küçük bir değişim $g(x)$'te küçük bir değişim, o da $f(g(x))$'te küçük bir değişim verir. @fig:cont-composition iki adımı çiziyor.

::: figure fig:cont-composition {fig=n1-composition-continuity width=0.8}
$f \circ g$ fonksiyonunun $a$ noktasındaki sürekliliği iki adımda. Hedef, $b = g(a)$ olmak üzere $f(b)$ çevresinde yarı genişliği $\varepsilon$ olan aralıktır. $f$'nin $b$'deki sürekliliği, $b$ çevresinde yarı genişliği $\eta$ olan ve $f$'nin hedefe gönderdiği bir aralık verir. $g$'nin $a$'daki sürekliliği, $a$ çevresinde yarı genişliği $\delta$ olan ve $g$'nin orta aralığa gönderdiği bir aralık verir.
:::

::: theorem thm:composition-continuous (Sürekli fonksiyonların bileşkesi)
Her $x \in D$ için $g(x) \in E$ olacak biçimde $g : D \to \mathbb{R}$ ve $f : E \to \mathbb{R}$ olsun. $g$, $a$ noktasında ve $f$, $b = g(a)$ noktasında sürekliyse, $f \circ g$ fonksiyonu $a$ noktasında süreklidir.
:::

::: proof
$\varepsilon > 0$ olsun. $f$, $b$ noktasında sürekli olduğundan, $|y - b| < \eta$ olan her $y \in E$ için $|f(y) - f(b)| < \varepsilon$ olacak biçimde bir $\eta > 0$ vardır. $g$, $a$ noktasında sürekli olduğundan, bunu $\varepsilon$ yerine $\eta$ ile uygularsak $|x - a| < \delta$ olan her $x \in D$ için $|g(x) - b| < \eta$ olacak biçimde bir $\delta > 0$ vardır. Böyle bir $x$ için $y = g(x)$ alın: o zaman $y \in E$ ve $|y - b| < \eta$ olduğundan $|f(g(x)) - f(g(a))| < \varepsilon$ olur.
:::

::: lean thm:composition-continuous
:::

Örneğin $\sqrt{1 + x^2}$ fonksiyonu $\mathbb{R}$ üzerinde süreklidir: pozitif değerli bir polinomun kareköküdür. Aynı biçimde her $p$ polinomu için $|p(x)|$ süreklidir. Süreklilik bir değerin işaretini noktanın yakınında da korur ve Bölüm 6, ara değer teoreminin ispatında bu olguyu kullanır.

::: proposition prop:cont-sign (Sürekli fonksiyonlar bir noktanın yakınında işaretlerini korur)
$f$, $a$ noktasında sürekli ve $f(a) > 0$ olsun. O zaman $|x - a| < \delta$ olan her $x \in D$ için $f(x) > f(a)/2 > 0$ olacak biçimde bir $\delta > 0$ vardır. Bütün işaretler ters çevrildiğinde de aynısı geçerlidir.
:::

::: proof
@def:continuous-at koşulunu $\varepsilon = f(a)/2$ ile uygulayın. $|x - a| < \delta$ için $f(x) > f(a) - \varepsilon = f(a)/2$ elde ederiz.
:::

::: lean prop:cont-sign
:::

::: pitfall pit:cont-limit-of-composition
Limitlerde, süreklilikten farklı olarak, dıştaki fonksiyonun sürekli olması gerekir. Her $x$ için $g(x) = 0$ olsun ve $y \ne 0$ için $f(y) = 1$, $f(0) = 0$ olsun. O zaman $\lim_{x \to 0} g(x) = 0$ ve $\lim_{y \to 0} f(y) = 1$ olur, ama her $x$ için $f(g(x)) = 0$ olduğundan $\lim_{x \to 0} f(g(x)) = 0 \ne 1$ bulunur. “$\lim f(g(x)) = f(\lim g(x))$” kuralı, $f$ fonksiyonu $g$'nin limitinde sürekliyse geçerlidir (@exr:cont-limit-composition).
:::

::: remark rem:cont-domain-matters (Tanım kümesi önemlidir)
Süreklilik tanım kümesine bağlıdır. $\mathbb{R}$ üzerinde bir fonksiyon olarak $H$, 0 noktasında sürekli değildir. $H$'nin $[0, \infty)$ üzerindeki kısıtlaması 1 sabitidir ve süreklidir. $D = \mathbb{R} \setminus \{0\}$ üzerinde $1/x$ fonksiyonu tanım kümesinin her noktasında süreklidir, yani grafiği iki parçalı olsa da sürekli bir fonksiyondur. 0'da değeri yoktur, bu yüzden 0'da süreklilik sorusu ortaya çıkmaz.
:::

::: check chk:cont-continuity
1. $x^2$ fonksiyonunun $a = 3$ noktasındaki sürekliliği için $\varepsilon = 0.1$ ile bir $\delta$ verin.
2. $\dfrac{x + 1}{x^2 - 4}$ fonksiyonu hangi noktalarda süreklidir? Kullandığınız sonuçları belirtin.
3. @cor:cont-sequential ile ve tek bir dizi kullanarak $H$'nin 0 noktasında sürekli olmadığını gösterin.
:::
