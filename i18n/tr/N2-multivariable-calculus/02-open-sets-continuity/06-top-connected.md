---
title: Yol bağlantılı kümeler
source: content/N2-multivariable-calculus/02-open-sets-continuity/06-top-connected.md
source_hash: "52d954cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'in ara değer teoremi (@thm:intermediate-value), bir aralıkta sürekli olan bir fonksiyonun iki değeri arasındaki her değeri aldığını söyler. $\mathbb{R}^n$ içinde aralığın yerini, herhangi iki noktası bir eğriyle birleştirilebilen bir küme alır.

::: definition def:path-connected (Yol ve yol bağlantılı küme)
Sürekli bir $\boldsymbol{\gamma} \colon [0, 1] \to A$ dönüşümüne $A \subseteq \mathbb{R}^n$ kümesinde bir **yol** (path) denir. Yol, $\boldsymbol{\gamma}(0)$ başlangıç noktasını $\boldsymbol{\gamma}(1)$ bitiş noktasına birleştirir. $A$'nın herhangi iki noktası $A$ içinde bir yolla birleştiriliyorsa $A$ kümesine **yol bağlantılı** (path-connected) denir.
:::

::: lean def:path-connected
:::

$\mathbf{a}$ noktasından $\mathbf{b}$ noktasına giden doğru parçası $\boldsymbol{\gamma}(t) = (1 - t)\mathbf{a} + t\mathbf{b}$ yoludur ve bu yol @prop:top-continuity-rules gereğince süreklidir. Herhangi iki noktası arasındaki doğru parçasını içeren bir $A$ kümesine **dışbükey küme** (convex set) denir. Dışbükey kümeler yol bağlantılıdır. Her yuvar dışbükeydir: $\mathbf{a}, \mathbf{b} \in B(\mathbf{c}, r)$ ve $0 \le t \le 1$ ise şu geçerlidir:
$$ \lVert (1 - t)\mathbf{a} + t\mathbf{b} - \mathbf{c} \rVert \le (1 - t)\lVert \mathbf{a} - \mathbf{c} \rVert + t \lVert \mathbf{b} - \mathbf{c} \rVert < r . $$
Kutular, yarı uzaylar ve $\mathbb{R}^n$ de dışbükeydir. $\mathbb{R}^2$ içindeki $\{1 < \lVert \mathbf{x} \rVert < 2\}$ dairesel halkası dışbükey değildir ama yol bağlantılıdır: @fig:top-path-connected içindeki (a) resminde olduğu gibi, bir ışın boyunca yarıçapı $3/2$ olan çembere gidin, sonra çember boyunca, sonra yine bir ışın boyunca ilerleyin. $n \ge 2$ için $\mathbb{R}^n \setminus \{\mathbf{0}\}$ kümesi de aynı biçimde yol bağlantılıdır. $n = 1$ için bu küme $(-\infty, 0) \cup (0, \infty)$ olur ve bir sonraki önerme gereğince yol bağlantılı değildir.

::: figure fig:top-path-connected {fig=n2-path-connected width=0.85}
(a) Düzlemde yol bağlantılı bir küme olan dairesel halka ve onun iki noktasını boşluğun çevresinden birleştiren bir yol. (b) İki kapalı yarı düzlemden oluşan $\{(x, y) : |x| \ge 1\}$ kümesi yol bağlantılı değildir. $x \le -1$ olan bir noktadan $x \ge 1$ olan bir noktaya giden bir yol $|x| < 1$ şeridini geçmek zorundadır.
:::

::: proposition prop:path-connected-ivt (Yol bağlantılı kümelerde ara değerler)
$A \subseteq \mathbb{R}^n$ yol bağlantılı olsun ve $f \colon A \to \mathbb{R}$ sürekli olsun. $\mathbf{a}, \mathbf{b} \in A$ ve $c$, $f(\mathbf{a})$ ile $f(\mathbf{b})$ arasında bir sayıysa $f(\mathbf{x}) = c$ olan bir $\mathbf{x} \in A$ vardır.
:::

::: proof
$\boldsymbol{\gamma}$, $A$ içinde $\mathbf{a}$ noktasından $\mathbf{b}$ noktasına giden bir yol olsun. $g = f \circ \boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}$ fonksiyonu @prop:top-continuity-rules gereğince süreklidir ve $g(0) = f(\mathbf{a})$, $g(1) = f(\mathbf{b})$ olur. @thm:intermediate-value gereğince $g(t) = c$ olan bir $t \in [0, 1]$ vardır. $\mathbf{x} = \boldsymbol{\gamma}(t)$ alın.
:::

::: lean prop:path-connected-ivt
:::

Bu önerme, bir kümenin yol bağlantılı olmadığını ispatlar. @fig:top-path-connected içindeki (b) resminde verilen $A = \{(x, y) : |x| \ge 1\}$ kümesinde $f(x, y) = x$ fonksiyonu $-1$ ve $1$ değerlerini alır ama 0 değerini almaz. Demek ki $A$ yol bağlantılı değildir. Aynı biçimde, düzlemden iki eksenin çıkarılmasıyla elde edilen $\{(x, y) : xy \ne 0\}$ kümesi de yol bağlantılı değildir: $f(x, y) = xy$ fonksiyonu $\pm 1$ değerlerini alır ama 0 değerini almaz.

::: example ex:top-sphere-antipodal (Bir çember üzerindeki sıcaklıklar)
$f$, $S^1 \subseteq \mathbb{R}^2$ birim çemberi üzerinde sürekli bir fonksiyon olsun; örneğin ekvator boyunca sıcaklık. O zaman $f(\mathbf{x}) = f(-\mathbf{x})$ olan bir $\mathbf{x}$ noktası vardır. $g(\mathbf{x}) = f(\mathbf{x}) - f(-\mathbf{x})$ olsun. O zaman $g(-\mathbf{x}) = -g(\mathbf{x})$ olur, bu yüzden her $\mathbf{x}_0$ noktası için $g(\mathbf{x}_0)$ ve $g(-\mathbf{x}_0)$ değerleri zıt işaretlidir ya da 0'dır. Çember yol bağlantılıdır, dolayısıyla @prop:path-connected-ivt gereğince $g$ fonksiyonunun bir sıfırı vardır.
:::

::: remark rem:top-connected (Bağlantılı kümeler)
Her biri $A$'ya göre açık olan, ayrık ve boş olmayan iki kümenin birleşimi olmayan bir $A$ kümesine [bağlantılı]{.idx} denir. Her yol bağlantılı küme bağlantılıdır ve $\mathbb{R}^n$ içindeki açık kümeler için iki kavram aynıdır (@exr:top-open-connected). Topoloji kitaplarının çoğu bağlantılılıkla başlar, çünkü bu kavram yalnızca açık kümeleri kullanır. Bu kitapta yollar yeterlidir.
:::

::: check chk:top-connected
1. $\{(x, y) : y > x^2\}$ kümesi dışbükey midir? Yol bağlantılı mıdır?
2. $\{(x, y) : x^2 - y^2 \ne 0\}$ kümesi yol bağlantılı mıdır? $x^2 - y^2$ fonksiyonunu kullanın.
:::
