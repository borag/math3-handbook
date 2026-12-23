---
title: Limitler ve süreklilik
source: content/N2-multivariable-calculus/02-open-sets-continuity/04-top-continuity.md
source_hash: "887834c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D \subseteq \mathbb{R}^n$ ve $\mathbf{f} \colon D \to \mathbb{R}^m$ olsun. N1'deki tanımlar, mutlak değerlerin yerine normlar konarak aktarılır. Her $B(\mathbf{a}, r)$ yuvarı $D$'nin $\mathbf{a}$'dan farklı bir noktasını içeriyorsa $\mathbf{a}$ noktasına $D$'nin bir [yığılma noktası]{.idx} denir. $\mathbf{a}$ noktasının $D$ içinde olması gerekmez. Örneğin $\mathbf{0}$, $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ kümesinin bir yığılma noktasıdır.

::: definition def:top-function-limit (Çok değişkenli bir fonksiyonun limiti)
$\mathbf{a}$, $D$'nin bir yığılma noktası olsun. Her $\varepsilon > 0$ için, $0 < \lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ koşulunu sağlayan her $\mathbf{x} \in D$ için $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{L} \rVert < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa $\mathbf{f}$ fonksiyonunun $\mathbf{a}$ noktasında limiti $\mathbf{L} \in \mathbb{R}^m$'dir deriz ve $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$ yazarız.
:::

::: lean def:top-function-limit
:::

::: definition def:continuous-rn ($\mathbb{R}^n$ içinde süreklilik)
Her $\varepsilon > 0$ için, $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ koşulunu sağlayan her $\mathbf{x} \in D$ için $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{a}) \rVert < \varepsilon$ olacak biçimde bir $\delta > 0$ varsa $\mathbf{f}$ fonksiyonu $\mathbf{a} \in D$ noktasında süreklidir. $\mathbf{f}$, $D$'nin her noktasında sürekliyse $D$ üzerinde süreklidir.
:::

::: lean def:continuous-rn
:::

$D$'nin, $D$ içinde bulunan bir $\mathbf{a}$ yığılma noktasında süreklilik $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{a})$ demektir. Yuvarlar diliyle, $\mathbf{f}$ fonksiyonu $D$'nin $B(\mathbf{a}, \delta)$ içindeki noktalarını $B(\mathbf{f}(\mathbf{a}), \varepsilon)$ içine götürür. @fig:top-surface-continuous içindeki resim bunu, grafiği bir yüzey olan iki değişkenli bir fonksiyon için gösteriyor.

::: figure fig:top-surface-continuous {fig=n2-surface-continuous width=0.7}
İki değişkenli sürekli bir fonksiyonun $[-1, 1]^2$ karesi üzerindeki $z = f(x, y)$ grafiği, bir eğri ağı olarak çizilmiştir. Düzlemde $\mathbf{a}$ çevresindeki küçük bir diskin $\mathbf{x}$ noktalarındaki $f(\mathbf{x})$ değerleri $f(\mathbf{a})$'ya yakındır, bu yüzden grafiğin disk üzerindeki parçası $(\mathbf{a}, f(\mathbf{a}))$ noktasının yakınında kalır.
:::

N1'deki dizisel ölçütün (@thm:sequential-criterion) ispatı, normlarla kelimesi kelimesine işler.

::: proposition prop:top-sequential-criterion ($\mathbb{R}^n$ içinde dizisel ölçüt)
$\mathbf{f} \colon D \to \mathbb{R}^m$ fonksiyonu ancak ve ancak $D$ içindeki, $\mathbf{x}_k \to \mathbf{a}$ koşulunu sağlayan her $(\mathbf{x}_k)$ dizisi için $\mathbf{f}(\mathbf{x}_k) \to \mathbf{f}(\mathbf{a})$ ise $\mathbf{a} \in D$ noktasında süreklidir. Aynı biçimde, ancak ve ancak $D \setminus \{\mathbf{a}\}$ içinde $\mathbf{a}$'ya yakınsayan her dizi için $\mathbf{f}(\mathbf{x}_k) \to \mathbf{L}$ ise $\lim_{\mathbf{x} \to \mathbf{a}} \mathbf{f}(\mathbf{x}) = \mathbf{L}$ olur.
:::

::: lean prop:top-sequential-criterion
:::

::: proposition prop:top-continuity-rules (Sürekli fonksiyonlar oluşturmak)
1. Bir $\mathbf{f} = (f_1, \dots, f_m) \colon D \to \mathbb{R}^m$ dönüşümü ancak ve ancak her $f_i$ bileşeni $\mathbf{a}$ noktasında sürekliyse $\mathbf{a}$ noktasında süreklidir.
2. Sürekli $D \to \mathbb{R}$ fonksiyonlarının toplamları, çarpımları ve oranları (paydanın 0 olmadığı yerlerde) süreklidir.
3. $\mathbf{f}$, $\mathbf{a}$ noktasında ve $\mathbf{g}$, $\mathbf{f}(\mathbf{a})$ noktasında sürekliyse $\mathbf{g} \circ \mathbf{f}$ de $\mathbf{a}$ noktasında süreklidir.
4. Doğrusal dönüşümler, $\mathbf{x} \mapsto x_i$ koordinat fonksiyonları ve $\mathbf{x} \mapsto \lVert \mathbf{x} \rVert$ normu $\mathbb{R}^n$ üzerinde süreklidir.
:::

::: proof
Madde 1, 2 ve 3, dizisel ölçütten, @prop:coordinatewise-convergence ve N1'deki limit kurallarıyla (@thm:limit-algebra) birlikte çıkar. Doğrusal dönüşümler @prop:linear-maps-continuous gereğince süreklidir ve $\mathbf{x} \mapsto x_i$, $\mathbf{x} \mapsto \mathbf{e}_i \cdot \mathbf{x}$ doğrusal dönüşümüdür. Norm için $\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{a} \rVert \big| \le \lVert \mathbf{x} - \mathbf{a} \rVert$ olduğundan $\delta = \varepsilon$ işe yarar.
:::

::: lean prop:top-continuity-rules
:::

Dolayısıyla $x_1, \dots, x_n$ değişkenlerindeki her polinom $\mathbb{R}^n$ üzerinde süreklidir ve iki polinomun her oranı paydasının 0 olmadığı yerlerde süreklidir. N1'in $\exp$ ve $\sin$ gibi temel fonksiyonlarıyla (@def:exp, @def:sin) kurulan $f(x, y) = \exp(-x^2 - y^2) \sin(xy)$ gibi bileşkeler $\mathbb{R}^2$ üzerinde süreklidir.

## Doğrular boyunca limitler yetmez

Tek değişkende bir noktaya iki yandan yaklaşılabilir. Düzlemde ise bir noktaya, ondan geçen her doğru boyunca ve eğriler boyunca da yaklaşılabilir. Limit bunların hepsi için aynı anda geçerli olmalıdır.

::: example ex:top-limit-along-lines (Her doğru boyunca limit var, ama limit yok)
$(x, y) \ne (0, 0)$ için $f(x, y) = \dfrac{x y^2}{x^2 + y^4}$ olsun. Eksenler üzerinde $f = 0$'dır. $m \ne 0$ olmak üzere $y = mx$ doğrusu üzerinde şu geçerlidir:
$$ f(x, mx) = \frac{m^2 x^3}{x^2 + m^4 x^4} = \frac{m^2 x}{1 + m^4 x^2} \to 0 \quad (x \to 0) . $$
Demek ki $f$, orijinden geçen her doğru boyunca 0'a yakınsar. Oysa $x = y^2$ parabolü üzerinde her $y \ne 0$ için $f(y^2, y) = y^4 / (2y^4) = 1/2$ olur. $(1/k^2, 1/k)$ noktaları $(0, 0)$'a yakınsar ve değerleri $1/2$'dir; $(1/k, 0)$ noktaları da $(0, 0)$'a yakınsar ama değerleri 0'dır. @prop:top-sequential-criterion gereğince $f$'nin orijinde limiti yoktur. @fig:top-limit-along-lines içindeki resim, üç doğru ve parabol boyunca değerleri gösteriyor.
:::

::: figure fig:top-limit-along-lines {fig=n2-limit-along-lines width=0.75}
$m = 1/2, 1, 2$ için üç doğrunun $(t, mt)$ noktalarında $f(x, y) = x y^2 / (x^2 + y^4)$ değerleri, $t$'nin fonksiyonları olarak. Her eğri $t \to 0$ iken 0'a yakınsar ve her birinin en büyük değeri $1/2$'dir. $x = y^2$ parabolünün $(t^2, t)$ noktalarında, her $t \ne 0$ için değer $1/2$'dir.
:::

Bir limitin var olduğunu ispatlamak için fonksiyonu 0'a yakınsayan bir ifadeyle sınırlayın. $g(x, y) = x^2 y / (x^2 + y^2)$ için $x^2 \le x^2 + y^2$ olduğundan $|g(x, y)| \le |y| \le \lVert (x, y) \rVert$ olur. Böylece $\delta = \varepsilon$ ile $\lim_{(x, y) \to (0, 0)} g(x, y) = 0$ bulunur. $x = r\cos\theta$, $y = r\sin\theta$ kutupsal koordinatları çoğu zaman böyle bir sınır verir: burada $g = r \cos^2\theta \sin\theta$ ve $|g| \le r$ olur.

## Açık kümeler ve sürekli fonksiyonlar

Sürekli fonksiyonlar, bir kümenin açık ya da kapalı olduğunu ispatlamak için hızlı bir yol verir.

::: proposition prop:top-preimages (Açık ve kapalı kümelerin ters görüntüleri)
$\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^m$ sürekli olsun. $U \subseteq \mathbb{R}^m$ açıksa $\mathbf{f}^{-1}(U) = \{\mathbf{x} : \mathbf{f}(\mathbf{x}) \in U\}$ açıktır. $F \subseteq \mathbb{R}^m$ kapalıysa $\mathbf{f}^{-1}(F)$ kapalıdır.
:::

::: proof
$\mathbf{a} \in \mathbf{f}^{-1}(U)$ olsun. $U$ açık olduğundan $B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$ olacak biçimde bir $\varepsilon > 0$ vardır. Süreklilik, $\lVert \mathbf{x} - \mathbf{a} \rVert < \delta$ olduğunda $\mathbf{f}(\mathbf{x}) \in B(\mathbf{f}(\mathbf{a}), \varepsilon) \subseteq U$ olmasını sağlayan bir $\delta > 0$ verir. Yani $B(\mathbf{a}, \delta) \subseteq \mathbf{f}^{-1}(U)$ olur. Kapalı kümeler için, $\mathbf{f}^{-1}(F)$ kümesinin tümleyeni, $F$'nin tümleyeninin $\mathbf{f}^{-1}$ altındaki görüntüsüdür ve bu küme açıktır.
:::

::: lean prop:top-preimages
:::

Sürekli bir $g \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonu ve bir $c$ sayısı için $\{g < c\}$ kümesi açık, $\{g \le c\}$ ve $\{g = c\}$ kümeleri kapalıdır, çünkü $\mathbb{R}$ içinde $(-\infty, c)$ açık, $(-\infty, c]$ ve $\{c\}$ kapalıdır. @prop:top-unions-intersections gereğince $\{(x, y) : x^2 + y^2 < 4, \ y > x^2\}$ kümesi, böyle iki kümenin kesişimi olarak açıktır. $\{g = c\}$ kümesine $g$'nin bir [düzey kümesi]{.idx} denir. $n = 2$ için bu, bir yükseklik haritasındaki gibi bir düzey eğrisidir. @fig:top-level-sets içindeki resim $x^2 - y^2$ fonksiyonunun düzey eğrilerini gösteriyor. Bölüm 5, $g$'nin gradyanının düzey kümelerine ortogonal olduğunu gösterir.

::: figure fig:top-level-sets {fig=n2-level-sets width=0.55}
$c = -2, -1, 0, 1, 2$ için $x^2 - y^2 = c$ düzey eğrileri. $c \ne 0$ için bunlar hiperbollerdir, $c = 0$ için düzey kümesi $y = \pm x$ doğru çiftidir. @prop:top-preimages gereğince her düzey kümesi kapalıdır.
:::

::: check chk:top-continuity
1. $f(x, y) = (x + y)/(x - y)$ nerede süreklidir?
2. $\dfrac{x^2 - y^2}{x^2 + y^2}$ ifadesinin $(0, 0)$ noktasında limiti var mıdır? İki ekseni karşılaştırın.
:::
