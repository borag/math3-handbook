---
title: Ortalama değer eşitsizliği
source: content/N2-multivariable-calculus/05-chain-rule/04-chain-mvt.md
source_hash: "d4d8816c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'deki ortalama değer teoremi (@thm:mean-value), $a$ ile $b$ arasındaki bir $c$ için $f(b) - f(a) = f'(c)(b - a)$ olduğunu söyler. Çok değişkende $\mathbf{a}$'dan $\mathbf{b}$'ye giden yol şu doğru parçasıdır:
$$ [\mathbf{a}, \mathbf{b}] = \{ \mathbf{a} + t(\mathbf{b} - \mathbf{a}) : 0 \le t \le 1 \} . $$
Doğru parçası boyunca çok değişkenli bir fonksiyon, tek $t$ değişkeninin bir fonksiyonu olur ve N1 bu fonksiyona uygulanır.

::: proposition prop:chain-mvt-scalar (Çok değişkenli bir fonksiyon için ortalama değer teoremi)
$f \colon U \to \mathbb{R}$, açık bir $U \subseteq \mathbb{R}^n$ kümesi üzerinde türevlenebilir olsun ve $\mathbf{a}, \mathbf{b} \in U$ noktaları $[\mathbf{a}, \mathbf{b}] \subseteq U$ koşulunu sağlasın. O zaman şu koşulu sağlayan bir $\mathbf{c} \in [\mathbf{a}, \mathbf{b}]$ noktası vardır:
$$ f(\mathbf{b}) - f(\mathbf{a}) = \nabla f(\mathbf{c}) \cdot (\mathbf{b} - \mathbf{a}) . $$
:::

::: proof
$t \in [0, 1]$ için $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$ olsun. $t \mapsto \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ dönüşümü, hız vektörü $\mathbf{b} - \mathbf{a}$ olan afin bir dönüşümdür. Bu yüzden @eq:chain-along-curve gereğince $\varphi$ türevlenebilirdir ve $\varphi'(t) = \nabla f(\mathbf{a} + t(\mathbf{b} - \mathbf{a})) \cdot (\mathbf{b} - \mathbf{a})$ olur. @thm:mean-value gereğince $\varphi(1) - \varphi(0) = \varphi'(\tau)$ olacak şekilde bir $\tau \in (0, 1)$ vardır. $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$ alın.
:::

::: lean prop:chain-mvt-scalar
:::

@fig:chain-mvt-segment içindeki resim, dışbükey bir kümedeki doğru parçasını gösteriyor. Değerleri $\mathbb{R}^m$ içinde olan bir $\mathbf{f}$ dönüşümü için önermeyi her bileşene uygulayabiliriz, ama her bileşenin kendi $\mathbf{c}_i$ noktası olur. Bütün bileşenler için tek bir nokta genel olarak yoktur.

::: figure fig:chain-mvt-segment {fig=n2-mvt-segment width=0.55}
Dışbükey açık bir $U$ kümesi, bu kümenin iki noktası $\mathbf{a}$ ve $\mathbf{b}$ ve $U$ içindeki $[\mathbf{a}, \mathbf{b}]$ doğru parçası. $\mathbf{c} = \mathbf{a} + \tau(\mathbf{b} - \mathbf{a})$ noktası doğru parçası üzerindedir ve $\varphi(t) = f(\mathbf{a} + t(\mathbf{b} - \mathbf{a}))$ fonksiyonu problemi $[0, 1]$ aralığına taşır.
:::

::: example ex:chain-circle-no-mvt (Eğriler için ortalama değer eşitliği yoktur)
$[0, 2\pi]$ üzerinde $\mathbf{f}(t) = (\cos t, \sin t)$ olsun. O zaman $\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{0}$ olur, ama $\mathbf{f}'(c)(2\pi - 0) = 2\pi(-\sin c, \cos c)$ vektörünün uzunluğu her $c$ için $2\pi$'dir. Dolayısıyla hiçbir $c$ için $\mathbf{f}(2\pi) - \mathbf{f}(0) = \mathbf{f}'(c)(2\pi - 0)$ olmaz.
:::

Eşitsizlik geçerliliğini korur. $\mathbb{R}^m$ içine giden dönüşümler için ortalama değer teoreminin kullanışlı biçimi **ortalama değer eşitsizliği**dir (mean value inequality).

::: theorem thm:mean-value-inequality (Ortalama değer eşitsizliği)
$\mathbf{f} \colon U \to \mathbb{R}^m$, açık bir $U \subseteq \mathbb{R}^n$ kümesi üzerinde türevlenebilir olsun, $[\mathbf{a}, \mathbf{b}] \subseteq U$ olsun ve her $\mathbf{x} \in [\mathbf{a}, \mathbf{b}]$ için $\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$ olduğunu varsayalım. O zaman şu eşitsizlik geçerlidir:
$$ \lVert \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a}) \rVert \le M \lVert \mathbf{b} - \mathbf{a} \rVert . $$
:::

::: proof
$\mathbf{v} = \mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$ olsun. $\mathbf{v} = \mathbf{0}$ ise ispatlanacak bir şey yoktur. Değilse şu fonksiyonu alalım:
$$ \varphi(t) = \mathbf{v} \cdot \mathbf{f}(\mathbf{a} + t(\mathbf{b} - \mathbf{a})), \qquad 0 \le t \le 1 . $$
Bu, afin yolun, $\mathbf{f}$ dönüşümünün ve $\mathbf{y} \mapsto \mathbf{v} \cdot \mathbf{y}$ doğrusal fonksiyonunun bileşkesidir. @thm:chain-rule-rn gereğince bu fonksiyon türevlenebilirdir ve $\mathbf{x}_t = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ olmak üzere $\varphi'(t) = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_t)(\mathbf{b} - \mathbf{a})$ olur. @thm:mean-value gereğince $\varphi(1) - \varphi(0) = \varphi'(\tau)$ olacak şekilde bir $\tau \in (0, 1)$ vardır. Sol taraf $\mathbf{v} \cdot \mathbf{v} = \lVert \mathbf{v} \rVert^2$ olur. Sağ tarafta Cauchy-Schwarz eşitsizliği ve @eq:rn-operator-inequality ile şunu elde ederiz:
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot D\mathbf{f}(\mathbf{x}_\tau)(\mathbf{b} - \mathbf{a}) \le \lVert \mathbf{v} \rVert \, \lVert D\mathbf{f}(\mathbf{x}_\tau) \rVert \, \lVert \mathbf{b} - \mathbf{a} \rVert \le \lVert \mathbf{v} \rVert \, M \, \lVert \mathbf{b} - \mathbf{a} \rVert . $$
$\lVert \mathbf{v} \rVert > 0$ ile bölün.
:::

::: lean thm:mean-value-inequality
:::

$\mathbf{v}$'nin seçimi ispatın fikridir. $\mathbf{f}$'nin farklı yönlerdeki bütün bileşenleri arasında, $\mathbf{f}(\mathbf{b}) - \mathbf{f}(\mathbf{a})$ yönündeki bileşen değişimin tamamını taşır ve bu tek gerçek değerli fonksiyona N1 uygulanır. @ex:chain-circle-no-mvt örneğindeki çember için $\lVert \mathbf{f}'(t) \rVert = 1$ olur ve teorem $\lVert \mathbf{f}(t) - \mathbf{f}(s) \rVert \le |t - s|$ eşitsizliğini verir: bir kiriş, yayından uzun değildir.

$U$ dışbükey ise $U$'nun iki noktası arasındaki her doğru parçası $U$ içinde kalır ve teorem bütün nokta çiftleri için geçerlidir.

::: corollary cor:chain-convex-lipschitz (Dışbükey bir kümede türev üzerine bir sınır)
$U \subseteq \mathbb{R}^n$ açık ve dışbükey olsun ve $\mathbf{f} \colon U \to \mathbb{R}^m$, her $\mathbf{x} \in U$ için $\lVert D\mathbf{f}(\mathbf{x}) \rVert \le M$ koşulunu sağlayan türevlenebilir bir dönüşüm olsun. O zaman her $\mathbf{x}, \mathbf{y} \in U$ için $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le M \lVert \mathbf{x} - \mathbf{y} \rVert$ olur.
:::

::: lean cor:chain-convex-lipschitz
:::

Dışbükeylik önemlidir. @fig:chain-mvt-failure içindeki resim, dışbükey olmayan bir açık kümeyi ve bu küme üzerinde türevi küçük ama sıçraması büyük olan bir fonksiyonu gösteriyor.

::: example ex:chain-angle-jump (Yarıklı dairesel halkada açı)
$U$, $1 < x^2 + y^2 < 4$ dairesel halkasından pozitif $x$ ekseni üzerindeki noktaları çıkararak elde edilen küme olsun ve $\theta(x, y) \in (0, 2\pi)$, $(x, y)$ noktasının kutupsal açısı olsun. Yarıktan uzakta $\theta$ türevlenebilir bir fonksiyondur. Gradyanı $\nabla \theta = (-y, x) / (x^2 + y^2)$ olur ve $U$ üzerinde $\lVert \nabla \theta \rVert = 1/r < 1$ geçerlidir. $\mathbf{a} = (1.5, 0.05)$ ve $\mathbf{b} = (1.5, -0.05)$ olsun. O zaman $\lVert \mathbf{b} - \mathbf{a} \rVert = 0.1$ olur, ama $\theta(\mathbf{a}) \approx 0.033$ ve $\theta(\mathbf{b}) \approx 2\pi - 0.033$ olduğundan sıçrama yaklaşık $6.22$'dir. $[\mathbf{a}, \mathbf{b}]$ doğru parçası yarığı keser, bu yüzden @thm:mean-value-inequality uygulanamaz. $U$ içinde $\mathbf{a}$'dan $\mathbf{b}$'ye giden her yol deliğin çevresinden dolanır ve uzunluğu $2\pi$'den fazladır.
:::

::: figure fig:chain-mvt-failure {fig=n2-mvt-failure width=0.55}
Pozitif $x$ ekseni boyunca yarılmış $1 < r < 2$ dairesel halkası ve üzerindeki $\theta \in (0, 2\pi)$ kutupsal açısı. $\mathbf{a}$ ve $\mathbf{b}$ noktaları yarığın iki yanında, birbirinden $0.1$ uzaklıktadır ve orada $|\nabla \theta| < 1$ olur, ama $\theta(\mathbf{b}) - \theta(\mathbf{a}) \approx 6.22$'dir. Aralarındaki doğru parçası kümenin dışına çıkar. Kümenin içinde kalan bir yol deliğin çevresinden dolanmak zorundadır.
:::

## Sıfır türev

N1'de bir aralıkta türevi sıfır olan fonksiyon sabittir (@prop:zero-derivative-constant). $\mathbb{R}^n$ içinde aralığın yerini yol bağlantılı bir açık küme alır (@def:path-connected).

::: proposition prop:zero-derivative-constant-rn (Yol bağlantılı bir açık kümede sıfır türev)
$U \subseteq \mathbb{R}^n$ açık ve yol bağlantılı olsun ve $\mathbf{f} \colon U \to \mathbb{R}^m$ türevlenebilir olsun; her $\mathbf{x} \in U$ için $D\mathbf{f}(\mathbf{x}) = 0$ olsun. O zaman $\mathbf{f}$, $U$ üzerinde sabittir.
:::

::: proof
Önce, her $B \subseteq U$ yuvarı üzerinde $\mathbf{f}$ sabittir: yuvar dışbükeydir ve $M = 0$ ile @cor:chain-convex-lipschitz gereğince $\mathbf{x}, \mathbf{y} \in B$ için $\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{y})$ olur.

Şimdi $\mathbf{a}, \mathbf{b} \in U$ olsun ve $\boldsymbol{\gamma} \colon [0, 1] \to U$, $\boldsymbol{\gamma}(0) = \mathbf{a}$ ve $\boldsymbol{\gamma}(1) = \mathbf{b}$ olan sürekli bir yol olsun. $T$, her $u \in [0, t]$ için $\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$ olacak şekildeki $t \in [0, 1]$ sayılarının kümesi olsun ve $s = \sup T$ olsun; $T$ kümesi 0'ı içerir. $B = B(\boldsymbol{\gamma}(s), r) \subseteq U$ olacak şekilde bir yuvar seçin. $\boldsymbol{\gamma}$, $s$ noktasında sürekli olduğundan, $|u - s| < \delta$ olan her $u \in [0, 1]$ için $\boldsymbol{\gamma}(u) \in B$ olacak şekilde bir $\delta > 0$ vardır. $s$'nin tanımı gereğince $t > s - \delta$ olan bir $t \in T$ vardır ve $\boldsymbol{\gamma}(t) \in B$ olur. $B$ üzerinde $\mathbf{f}$ tek bir değer alır ve bu değer $\boldsymbol{\gamma}(t)$ noktasında $\mathbf{f}(\mathbf{a})$'dır. Dolayısıyla $u < s + \delta$ olan her $u \in [0, 1]$ için $\mathbf{f}(\boldsymbol{\gamma}(u)) = \mathbf{f}(\mathbf{a})$ olur. Böylece $\min(s + \delta/2, 1) \in T$ olur. $T$'nin her sayısı en çok $s$'dir, bu yüzden bu minimum $s + \delta/2$ olamaz. O hâlde 1'dir ve $1 \in T$ olur, bu da $\mathbf{f}(\mathbf{b}) = \mathbf{f}(\mathbf{a})$ verir.
:::

::: lean prop:zero-derivative-constant-rn
:::

Küme yol bağlantılı olmalıdır. Ayrık iki açık diskin birleşiminde, bir diskte 0, ötekinde 1 olan fonksiyonun türevi her yerde sıfırdır ve bu fonksiyon sabit değildir.

::: check chk:chain-mvt
1. $\mathbf{f}(x, y) = (\sin x, \ \tfrac12 \cos y)$ olsun. $\lVert D\mathbf{f}(x, y) \rVert \le 1$ olduğunu gösterin ve $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert$ için bir sınır çıkarın.
2. @ex:chain-angle-jump örneğinde $U$ içinde $\mathbf{a}$'dan $\mathbf{b}$'ye giden bir yol verin ve uzunluğunu tahmin edin.
:::
