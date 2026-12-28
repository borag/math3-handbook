---
title: Schwarz teoremi
source: content/N2-multivariable-calculus/06-higher-derivatives/02-hder-schwarz.md
source_hash: "0eeb2d7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f_{xy}$ ve $f_{yx}$ neden eşit olsun? İkisi de bir yöndeki eğimin, öbür yönde ilerledikçe nasıl değiştiğini ölçer. Tek bir nicelik ikisini birden içerir. $(a, b)$ noktasını ve $h, k \ne 0$ küçük sayılarını sabitleyin ve şunu tanımlayın:
$$ S(h, k) = f(a + h, b + k) - f(a + h, b) - f(a, b + k) + f(a, b) . $$ {#eq:hder-double-difference}
Bu, @fig:hder-mixed-partials içindeki resimde olduğu gibi, bir dikdörtgenin dört köşesindeki $f$ değerlerinin sırayla $+$ ve $-$ işaretleriyle toplamıdır.

::: figure fig:hder-mixed-partials {fig=n2-mixed-partials width=0.55}
$S(h, k)$ çift farkı. $f$ değerleri $(a + h, b + k)$ ve $(a, b)$ köşelerinde $+$ işaretiyle, öbür iki köşede $-$ işaretiyle girer. Köşeleri sütunlara göre gruplamak, $y$ farklarının $x$ yönündeki farkını verir. Köşeleri satırlara göre gruplamak ise $x$ farklarının $y$ yönündeki farkını verir.
:::

Dört terimi sütunlara göre gruplayın. $g(x) = f(x, b + k) - f(x, b)$ ile $S(h, k) = g(a + h) - g(a)$ elde ederiz. Bu, bir $y$ farkının $x$ yönündeki farkıdır. Şimdi satırlara göre gruplayın. $q(y) = f(a + h, y) - f(a, y)$ ile $S(h, k) = q(b + k) - q(b)$ elde ederiz. Bu da bir $x$ farkının $y$ yönündeki farkıdır. $hk$ ile bölündüğünde, limitler iyi davranırsa birinci biçim $f_{xy}$'ye, ikinci biçim $f_{yx}$'e yakınsar. Teorem, bunun ne zaman olduğunu söyler.

::: theorem thm:schwarz (Schwarz teoremi) {lean="none: this library has it only for a function whose derivative is differentiable at the point, which is a stronger condition"}
$U \subseteq \mathbb{R}^2$ açık küme olsun, $f \colon U \to \mathbb{R}$ olsun ve $(a, b) \in U$ olsun. $f_x$, $f_y$, $f_{xy}$ ve $f_{yx}$ kısmi türevlerinin $U$ üzerinde var olduğunu ve $f_{xy}$ ile $f_{yx}$'in $(a, b)$ noktasında sürekli olduğunu varsayın. O zaman
$$ f_{xy}(a, b) = f_{yx}(a, b) . $$
:::

::: proof
$[a - r, a + r] \times [b - r, b + r]$ karesi $U$ içinde kalacak biçimde $r > 0$ seçin ve $0 < |h|, |k| < r$ alın.

$g(x) = f(x, b + k) - f(x, b)$ olmak üzere birinci gruplamayı, yani $S(h, k) = g(a + h) - g(a)$ eşitliğini alın. $g$ fonksiyonu $a$ ile $a + h$ arasında türevlenebilirdir ve $g'(x) = f_x(x, b + k) - f_x(x, b)$ olur. Ortalama değer teoremi (@thm:mean-value) gereğince $a$ ile $a + h$ arasında öyle bir $\xi$ vardır ki
$$ S(h, k) = h \, \big( f_x(\xi, b + k) - f_x(\xi, b) \big) . $$
$y \mapsto f_x(\xi, y)$ fonksiyonunun türevi $f_{xy}(\xi, y)$'dir. Ortalama değer teoremini yeniden uygularsak $b$ ile $b + k$ arasında öyle bir $\eta$ vardır ki
$$ S(h, k) = hk \, f_{xy}(\xi, \eta) . $$
İkinci gruplama aynı biçimde, dikdörtgenin $S(h, k) = hk \, f_{yx}(\xi', \eta')$ koşulunu sağlayan bir $(\xi', \eta')$ noktasını verir. Böylece
$$ f_{xy}(\xi, \eta) = f_{yx}(\xi', \eta') . $$
Şimdi $h = k \to 0$ alın. İki nokta da köşeleri $(a, b)$ ve $(a + h, b + k)$ olan dikdörtgenin içinde kaldığı için $(a, b)$'ye yakınsar. $f_{xy}$ ve $f_{yx}$ fonksiyonları $(a, b)$ noktasında sürekli olduğundan sol taraf $f_{xy}(a, b)$'ye, sağ taraf $f_{yx}(a, b)$'ye yakınsar. Demek ki iki limit eşittir.
:::

$n$ değişkenli durumda iki koordinat $x$ ve $y$ rollerini oynar, diğerleri sabit kalır. Böylece teorem, her iki karışık kısmi türev $\mathbf{a}$ noktasında sürekli olduğunda $\partial_j \partial_i f(\mathbf{a}) = \partial_i \partial_j f(\mathbf{a})$ eşitliğini verir.

::: proposition prop:hessian-symmetric (Hesse matrisi simetriktir)
$U \subseteq \mathbb{R}^n$ açık küme olsun ve $f \colon U \to \mathbb{R}$ fonksiyonunun ikinci kısmi türevleri $U$ üzerinde sürekli olsun. O zaman her $\mathbf{a} \in U$ için $H_f(\mathbf{a})$ simetrik bir matristir.
:::

::: proof
$(i, j)$ elemanı $\partial_j \partial_i f(\mathbf{a})$, $(j, i)$ elemanı $\partial_i \partial_j f(\mathbf{a})$'dır. Diğer koordinatları $\mathbf{a}$'nın koordinatlarına sabitlediğinizde $f$'den elde ettiğiniz, $x_i$ ve $x_j$'nin fonksiyonuna @thm:schwarz teoremini uygulayın.
:::

::: lean prop:hessian-symmetric
:::

Süreklilik koşulu atılamaz. Sıradaki örnek Peano'ya aittir.

::: example ex:hder-peano-counterexample (Birbirinden farklı karışık kısmi türevler)
Şunu tanımlayın:
$$ f(x, y) = \frac{xy(x^2 - y^2)}{x^2 + y^2} \quad \text{şu değerler için: } (x, y) \ne (0, 0), \qquad f(0, 0) = 0 . $$
$(x, y) \ne (0, 0)$ için bölüm kuralı şunu verir:
$$ f_x(x, y) = \frac{y(x^4 + 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} , \qquad f_y(x, y) = \frac{x(x^4 - 4x^2 y^2 - y^4)}{(x^2 + y^2)^2} . $$
Orijinde $f(x, 0) = 0$ ve $f(0, y) = 0$ olduğundan $f_x(0, 0) = f_y(0, 0) = 0$ olur. Formüller bu durumda her $y$ için $f_x(0, y) = -y$ ve her $x$ için $f_y(x, 0) = x$ verir. Böylece
$$ f_{xy}(0, 0) = \frac{d}{dy} (-y) = -1 , \qquad f_{yx}(0, 0) = \frac{d}{dx} \, x = 1 . $$
Fonksiyon $C^1$ sınıfındadır: $|x^4 + 4x^2y^2 - y^4| \le 3(x^2 + y^2)^2$ olduğundan $|f_x(x, y)| \le 3|y|$ olur. Aynı biçimde $|f_y(x, y)| \le 3|x|$ olur. Böylece iki kısmi türev de orijinde süreklidir. Orijinin dışında daha uzun bir hesap şunu verir:
$$ f_{xy}(x, y) = f_{yx}(x, y) = \frac{(x^2 - y^2)(x^4 + 10x^2y^2 + y^4)}{(x^2 + y^2)^3} . $$
Bu ifade $x$ ekseninde $1$, $y$ ekseninde $-1$ olduğundan orijinde limiti yoktur. @thm:schwarz uygulanamaz ve sonucu da bozulur. @fig:hder-schwarz-counterexample içindeki resim grafiği ve iki eğimi gösterir.
:::

::: figure fig:hder-schwarz-counterexample {fig=n2-schwarz-counterexample width=0.95}
Peano'nun örneği. (a) $f(x, y) = xy(x^2 - y^2)/(x^2 + y^2)$ fonksiyonunun orijin çevresindeki bir kare üzerinde grafiği; orijinde birinci mertebeden düzdür. (b) Karışık kısmi türevlerin arkasındaki iki fonksiyon: $f_x(0, y) = -y$ fonksiyonunun eğimi $-1$'dir, bu yüzden $f_{xy}(0, 0) = -1$ olur. $f_y(x, 0) = x$ fonksiyonunun eğimi $1$'dir, bu yüzden $f_{yx}(0, 0) = 1$ olur.
:::

::: check chk:hder-schwarz
1. $f(x, y) = xy$ için $(0, 0)$ noktasında $S(h, k)$ değerini hesaplayın ve $hk$ ile bölün.
2. @ex:hder-peano-counterexample örneğinde, $f_x$ için genel formülü kullanmadan, $f_x(0, y) = -y$ formülünü kısmi türevin tanımından kontrol edin.
:::
