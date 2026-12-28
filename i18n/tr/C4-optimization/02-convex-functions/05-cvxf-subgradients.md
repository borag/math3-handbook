---
title: Alt gradyanlar
source: content/C4-optimization/02-convex-functions/05-cvxf-subgradients.md
source_hash: "b835da23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\lvert x \rvert$ fonksiyonu dışbükeydir ama $0$ noktasında türevi yoktur. Yine de $0$ noktasında grafiğin altında kalan ve ona değen birçok doğru vardır: $-1 \le g \le 1$ olan her $y = gx$ doğrusu. Alt gradyan, böyle bir doğrunun eğimidir. Alt gradyanlar, dışbükey bir fonksiyonun köşelerinde gradyanın yerini alır.

Bu kısımda $f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ dışbükey ve has bir fonksiyondur.

::: theorem thm:cvxf-continuity (Dışbükey fonksiyonlar süreklidir)
Dışbükey bir $f$ fonksiyonu, $\operatorname{dom} f$ kümesinin iç kısmında süreklidir. Daha açık söylersek, her iç nokta $x$ için tanım kümesinde, üzerinde $f \le M$ olan bir $B(x, 2r)$ yuvarı vardır ve $f$, $B(x, r)$ üzerinde $2 (M - f(x)) / r$ sabitiyle Lipschitz'tir.
:::

::: lean thm:cvxf-continuity
:::

İspatın üç adımı vardır ve @exr:cvxf-continuity-proof alıştırması bunları ister. Birincisi, $f$ fonksiyonu, köşeleri $x \pm \delta e_i$ olan ve tanım kümesinde bulunan çapraz politop üzerinde, köşelerdeki değerleri ve Jensen eşitsizliği sayesinde üstten sınırlıdır. Dolayısıyla bu politopun içindeki bir yuvar üzerinde de üstten sınırlıdır. İkincisi, $f(x) \le \frac12 f(x + h) + \frac12 f(x - h)$ olduğundan $f$ yuvar üzerinde alttan da sınırlıdır. Üçüncüsü, $B(x, r)$ içindeki her doğru parçası boyunca $f$ fonksiyonunun eğimi, bu iki sınırla ve $B(x, 2r)$ kenarına olan $r$ uzaklığıyla kontrol edilir. Tanım kümesinin sınırında süreklilik bozulabilir: $(0, 1)$ üzerinde $0$, $0$ ve $1$ noktalarında $1$ olan fonksiyon $[0, 1]$ üzerinde dışbükeydir.

::: definition def:cvxf-subgradient (Alt gradyan ve alt diferansiyel)
$x \in \operatorname{dom} f$ olsun. Bir $g \in \mathbb{R}^n$ vektörü şu koşulu sağlıyorsa, bu vektöre $f$ fonksiyonunun $x$ noktasındaki bir **alt gradyan**ı (subgradient) denir:
$$ f(y) \ge f(x) + \langle g, y - x \rangle \qquad \text{şu noktaların her biri için: } y \in \mathbb{R}^n . $$ {#eq:cvxf-subgradient}
$f$ fonksiyonunun $x$ noktasındaki bütün alt gradyanlarının $\partial f(x)$ kümesine $f$ fonksiyonunun $x$ noktasındaki **alt diferansiyel**i (subdifferential) denir.
:::

::: lean def:cvxf-subgradient
:::

Bölüm 1'in diliyle, $\{ (y, s) : s = f(x) + \langle g, y - x \rangle \}$ hiperdüzlemi, $f$ fonksiyonunun epigrafını $(x, f(x))$ noktasında destekliyorsa ve epigraf bu hiperdüzlemin üstünde kalıyorsa $g$, $x$ noktasında bir alt gradyandır. @fig:cvxf-subgradients içindeki resim, $\lvert x \rvert$ fonksiyonunun altında kalan ve eğimi $g \in [-1, 1]$ olan doğruları ve yalnızca bir doğrunun bulunduğu pürüzsüz bir fonksiyonun altındaki doğruyu gösterir.

::: figure fig:cvxf-subgradients {fig=c4-cvxf-subgradients width=0.95}
(a) $0$ noktasında $\lvert x \rvert$ fonksiyonunun alt diferansiyeli $[-1, 1]$ aralığıdır: eğimi bu aralıkta olan ve orijinden geçen her doğru grafiğin altında kalır. Bunlardan beşi çizilmiştir. (b) $x = 1$ noktasında $\frac12 x^2$ fonksiyonunun grafiğinin altında ve ona değen tek bir doğru vardır, o da teğet doğrudur ve $\partial f(1) = \{ 1 \}$ olur.
:::

$\partial f(x)$ alt diferansiyeli, her $y$ için bir tane olmak üzere $\mathbb{R}^n$ içindeki kapalı yarı uzayların kesişimidir. Bu yüzden kapalı ve dışbükeydir. Tanım kümesinin bir noktasında boş olabilir: $x \ge 0$ için $f(x) = -\sqrt{x}$ ve $x < 0$ için $+\infty$ olan fonksiyonun $0$ noktasında alt gradyanı yoktur, çünkü küçük $x > 0$ için $-\sqrt{x} \ge gx$ sağlanmaz.

::: theorem thm:cvxf-subgradient-exists (Alt gradyanlar iç noktalarda vardır) {lean="none: Mathlib has no existence result for subgradients of convex functions"}
$x$, $\operatorname{dom} f$ kümesinin bir iç noktası olsun. O zaman $\partial f(x)$ boş değildir ve sınırlıdır.
:::

::: proof
Epigraf $E$ dışbükeydir (@prop:cvxf-epigraph-convex) ve $(x, f(x))$ onun sınır noktasıdır, çünkü her $\varepsilon > 0$ için $(x, f(x) - \varepsilon) \notin E$. @thm:cvxs-supporting gereğince şu koşulu sağlayan bir $(a, \alpha) \ne (0, 0)$ vardır:
$$ \langle a, y \rangle + \alpha s \le \langle a, x \rangle + \alpha f(x) \qquad \text{şu noktaların her biri için: } (y, s) \in E . $$
$y = x$ alıp $s \to \infty$ yapınca $\alpha \le 0$ bulunur. $\alpha = 0$ olsaydı $x$ çevresindeki bir yuvarda her $y$ için $\langle a, y - x \rangle \le 0$ olurdu, dolayısıyla $a = 0$ çıkardı. Bu imkânsızdır. Demek ki $\alpha < 0$ ve $g = -a / \alpha$ vektörü $y \in \operatorname{dom} f$ için $f(y) \ge f(x) + \langle g, y - x \rangle$ eşitsizliğini sağlar. $y \notin \operatorname{dom} f$ için bu açıktır, yani $g \in \partial f(x)$. Sınır için, @thm:cvxf-continuity içindeki gibi $B(x, r) \subseteq \operatorname{dom} f$ yuvarı üzerinde $f \le M$ olsun. $g \ne 0$ olan $g \in \partial f(x)$ için $y = x + \frac{r}{2} g / \lVert g \rVert$ alın. O zaman $M \ge f(x) + \frac{r}{2} \lVert g \rVert$ olur, dolayısıyla $\lVert g \rVert \le 2 (M - f(x)) / r$.
:::

## Alt gradyanlar ve gradyanlar

::: proposition prop:cvxf-subgradient-gradient (Türevlenebilir bir fonksiyonun alt gradyanı)
$f$, $\operatorname{dom} f$ kümesinin bir $x$ iç noktasında türevlenebilir olsun. O zaman $\partial f(x) = \{ \nabla f(x) \}$.
:::

::: proof
$y \in \operatorname{dom} f$ ve $0 < t \le 1$ için dışbükeylik $\frac1t (f(x + t(y - x)) - f(x)) \le f(y) - f(x)$ verir ve $t \to 0$ iken sol taraf $\langle \nabla f(x), y - x \rangle$ değerine yakınsar. Yani $\nabla f(x)$ bir alt gradyandır. $g$ bir alt gradyan ve $v \in \mathbb{R}^n$ olsun. Küçük $t > 0$ için $f(x + tv) - f(x) \ge t \langle g, v \rangle$. $t$'ye bölüp $t \to 0$ yapın: $\langle \nabla f(x), v \rangle \ge \langle g, v \rangle$. $v = g - \nabla f(x)$ ile bu, $\lVert g - \nabla f(x) \rVert^2 \le 0$ verir.
:::

::: lean prop:cvxf-subgradient-gradient
:::

Dışbükey fonksiyonlar için Fermat kuralı türev gerektirmez.

::: proposition prop:cvxf-optimality-subgradient (Alt gradyanlarla optimallik)
Bir $x^*$ noktası ancak ve ancak $0 \in \partial f(x^*)$ ise $f$ fonksiyonunu minimize eder.
:::

::: proof
$g = 0$ için @eq:cvxf-subgradient eşitsizliği, her $y$ için $f(y) \ge f(x^*)$ biçimini alır.
:::

::: lean prop:cvxf-optimality-subgradient
:::

Bu, Bölüm 3 ve 10'un kullandığı optimallik koşullarının biçimidir. Dışbükey ve türevlenebilir bir $f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonunu kapalı dışbükey bir $C$ kümesi üzerinde minimize etmek için bunu $f + \iota_C$ fonksiyonuna uygulayın. $f$ her yerde sonlu olduğundan, $x \in C$ noktasındaki alt diferansiyel $\nabla f(x) + N_C(x)$ olur [@rockafellar1970, Teorem 23.8]. Burada $N_C(x)$ şu kümedir:
$$ N_C(x) = \partial \iota_C(x) = \{ g : \langle g, y - x \rangle \le 0 \text{, şu noktaların her biri için: } y \in C \} $$ {#eq:cvxf-normal-cone}
Bu küme, $C$ kümesinin $x$ noktasındaki normal konisidir ve Bölüm 3 onu inceler (@exr:cvxf-normal-cone). Böylece $x^*$ noktası ancak ve ancak $-\nabla f(x^*) \in N_C(x^*)$, yani her $y \in C$ için $\langle \nabla f(x^*), y - x^* \rangle \ge 0$ ise $f$ fonksiyonunu $C$ üzerinde minimize eder. $f(x) = \frac12 \lVert x - z \rVert^2$ için bu, @thm:cvxs-projection teoreminde $z$ noktasının $C$ üzerine izdüşümü için verilen ölçüt olan @eq:cvxs-obtuse koşuludur. $C$ kümesinin bir iç noktasında normal koni $\{ 0 \}$ olur ve koşul $\nabla f(x^*) = 0$ biçimini alır. Bir çokgenin köşesinde ise bu, iki kenarın dış normalleri arasında kalan konidir.

## Alt diferansiyellerin hesabı

::: proposition prop:cvxf-subdifferential-rules (Alt diferansiyel kuralları) {lean="none: the sum rule needs a separation argument for subdifferentials that Mathlib does not have"}
$f_1, f_2$ fonksiyonları tüm $\mathbb{R}^n$ üzerinde dışbükey ve sonlu olsun ve $c > 0$ olsun.

1. $\partial (c f_1)(x) = c \, \partial f_1(x)$.
2. $\partial (f_1 + f_2)(x) = \partial f_1(x) + \partial f_2(x)$, yani Minkowski toplamı.
3. $f = \max(f_1, f_2)$ ve $f_1(x) = f_2(x)$ için $\partial f(x)$ alt diferansiyeli, $\partial f_1(x) \cup \partial f_2(x)$ kümesinin dışbükey örtüsüdür. $f_1(x) > f_2(x)$ ise $\partial f(x) = \partial f_1(x)$. Sonlu sayıda fonksiyonun maksimumu için, $x$ noktasında en büyük değeri alan fonksiyonlar üzerinden örtüyü alın.
4. $\mathbb{R}^m$ üzerinde sonlu ve dışbükey bir $\phi$, $m \times n$ boyutlu bir $A$ matrisi, $b \in \mathbb{R}^m$ ve $h(x) = \phi(Ax + b)$ için $\partial h(x) = A^{\mathsf T} \partial \phi(Ax + b)$.
:::

Madde 2 ve 4'teki $\supseteq$ kapsamaları ile madde 3'te örtünün $\partial f(x)$ içinde kalması, @eq:cvxf-subgradient eşitsizliklerini toplayarak ya da bileştirerek elde edilir ve @exr:cvxf-subdifferential-sum alıştırması bunları ister. Ters kapsamalar daha derindir. İspatları Bölüm 1'in ayırma teoremini kullanır ve biz bunları [@rockafellar1970, Teorem 23.8 ve 23.9] ile [@hiriarturruty1993, Kısım VI.4] kaynaklarından alıyoruz. Tanım kümeleri yalnızca sınırlarında kesişiyorsa, $+\infty$ değeri alan fonksiyonlar için kural 2 bozulabilir.

::: example
1-normu $\lVert x \rVert_1 = \sum_i \lvert x_i \rvert$, her biri tek bir koordinatın fonksiyonu olan terimlerin toplamıdır. Kural 2 ve kural 4 gereğince $x$ noktasındaki alt diferansiyeli, şu koşulları sağlayan $g$ vektörlerinin kutusudur:
$$ g_i = \operatorname{sign}(x_i) \text{ eğer } x_i \ne 0 , \qquad g_i \in [-1, 1] \text{ eğer } x_i = 0 . $$ {#eq:cvxf-l1-subdifferential}
$x = (2, 0, -1)$ noktasında bu, $\{ (1, t, -1) : -1 \le t \le 1 \}$ doğru parçasıdır.
:::

::: example
Öklid normu için $x \ne 0$ iken @prop:cvxf-subgradient-gradient gereğince $\partial \lVert \cdot \rVert (x) = \{ x / \lVert x \rVert \}$ olur. $0$ noktasında, her $y$ için $\lVert y \rVert \ge \langle g, y \rangle$ ise $g$ bir alt gradyandır. Cauchy-Schwarz eşitsizliği gereğince bu, ancak ve ancak $\lVert g \rVert \le 1$ ise geçerlidir. Yani $\partial \lVert \cdot \rVert (0)$ kapalı birim yuvardır.
:::

::: example
$\mathbb{R}^2$ üzerinde $f(x) = \max(x_1, x_2)$ fonksiyonu için kural 3 gereğince $x_1 > x_2$ iken $\partial f(x) = \{ (1, 0) \}$, $x_1 < x_2$ iken $\{ (0, 1) \}$, $x_1 = x_2$ iken $[(1, 0), (0, 1)]$ doğru parçasıdır. @fig:cvxf-subdifferential içindeki resim, üç afin fonksiyonun maksimumunun, üçünün de eşit olduğu noktadaki alt diferansiyelini, yani bir üçgeni gösterir.
:::

::: figure fig:cvxf-subdifferential {fig=c4-cvxf-subdifferential width=0.95}
(a) Orijinde kesişen üç düzlemden oluşan $f(x) = \max(x_1 + x_2, \ x_1 - x_2, \ -2x_1)$ fonksiyonunun düzey kümeleri. (b) Orijindeki alt diferansiyeli: köşeleri $(1, 1)$, $(1, -1)$ ve $(-2, 0)$ olan, yani üç düzlemin gradyanları olan üçgen. $0$ noktasını içerir, bu yüzden orijin minimum noktasıdır ve $f(0) = 0$.
:::

::: check chk:cvxf-subgradients
$\mathbb{R}$ üzerinde $f(x) = \lvert x \rvert + x^2$ ve $f(x) = \max(x, 2x, 0)$ için $\partial f(0)$ kümesini bulun. Her durumda $0$ bir minimum noktası mıdır?
:::
