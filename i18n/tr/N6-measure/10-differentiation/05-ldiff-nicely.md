---
title: İyi biçimde büzülen kümeler
source: content/N6-measure/10-differentiation/05-ldiff-nicely.md
source_hash: "206efd2e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:ldiff-lebesgue-differentiation içindeki yuvarlar başka kümelerle değiştirilebilir. Bu kümelerin $x$'i içermesi ya da merkezlerinin $x$ olması gerekmez. Yalnızca $x$ çevresindeki bir yuvarın sabit bir kısmını doldurmaları gerekir.

::: definition def:ldiff-shrink-nicely (İyi biçimde büzülen kümeler)
$\mathbb{R}^n$ içinde ölçülebilir kümelerden oluşan bir $E_1, E_2, \dots$ dizisi için şu koşulu sağlayan $r_k \to 0$ yarıçapları ve bir $\kappa > 0$ sabiti varsa dizi $x$'e **iyi biçimde büzülür** (shrinks nicely):
$$ E_k \subseteq B(x, r_k) \qquad \text{ve} \qquad m(E_k) \ge \kappa \, m(B(x, r_k)) \qquad \text{şu değerlerin her biri için: } k . $$
:::

::: proposition prop:ldiff-nicely (İyi biçimde büzülen kümeler üzerinde ortalamalar)
$x$, $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ fonksiyonunun bir Lebesgue noktası olsun ve $E_k$ kümeleri $x$'e iyi biçimde büzülsün. O zaman şu sağlanır:
$$ \lim_{k \to \infty} \frac{1}{m(E_k)} \int_{E_k} f \, dm = f(x) . $$
:::

::: proof
@eq:ldiff-average-error eşitliğindeki gibi, $B_k = B(x, r_k)$ ile şu sağlanır:
$$ \Big| \frac{1}{m(E_k)} \int_{E_k} f \, dm - f(x) \Big| \le \frac{1}{\kappa \, m(B_k)} \int_{B_k} |f(y) - f(x)| \, dy , $$
ve sağ taraf @eq:ldiff-lebesgue-point gereğince $0$'a yakınsar.
:::

$\mathbb{R}$ üzerinde, $h_k \to 0$ olmak üzere $(x, x + h_k]$ ve $(x - h_k, x]$ aralıkları $r_k = 2h_k$ ve $\kappa = \frac14$ ile $x$'e iyi biçimde büzülür. Dyadik aralıklar da öyledir: her $k$ için $x$ bir $I_k = (j 2^{-k}, (j + 1) 2^{-k}]$ aralığındadır ve $I_k \subseteq B(x, 2^{1-k})$ ile $m(I_k) = \frac14 m(B(x, 2^{1-k}))$ olur. $[0, 1]$ üzerinde integrallenebilir bir $g$ ile $\nu = g \cdot m$ için, @fig:radn-ratios içindeki $\nu(I_k) / m(I_k)$ dyadik oranları bu yüzden $g$'nin her Lebesgue noktasında, yani hemen her yerde, $g(x)$'e yakınsar. @sec:radn-theorem kısmında verilen söz budur.

$\mathbb{R}^2$ içinde $[0, h]^2$ kareleri $h \to 0$ iken $0$ köşesine iyi biçimde büzülür. İnce dikdörtgenler ise iyi biçimde büzülmez; @fig:ldiff-nicely içindeki resim bunu gösterir. $m(E_k) \ge \kappa \, m(B(x, r_k))$ koşulu, kümelerin yuvardan çok daha ince olmasını engeller.

::: figure fig:ldiff-nicely {fig=n6-ldiff-nicely width=0.95}
Solda: $k = 1, \dots, 5$ için $x = 0.3$ noktasını içeren $I_k$ dyadik aralıkları (vurgu rengi), her biri $B(x, 2^{1-k})$ penceresinin (gri) içinde. Sağda: $h = 1$, $0.7$ ve $0.45$ için $[0, h] \times [0, h^2]$ dikdörtgenleri ve bunların uzak köşelerinden geçen, merkezi $0$ olan çeyrek çemberler (kesikli). Böyle bir dikdörtgeni içeren bir $B(0, r)$ dairesi için $r \ge h$ olur, bu yüzden dikdörtgen dairenin en çok $\frac{h}{\pi}$ kadarlık kısmını doldurur. Bu oran $0$'a yakınsar ve dikdörtgenler iyi biçimde büzülmez.
:::

Ağırlıklı ortalamalar da yerel ortalamalardır. Bu, @def:lsp-mollifier içindeki yumuşatıcıları kapsar.

::: proposition prop:ldiff-approximate-identity (Yaklaşık birimler)
$\varphi$, $\mathbb{R}^n$ üzerinde sınırlı, $B(0, 1)$ dışında $0$ olan ve $\int \varphi = 1$ koşulunu sağlayan ölçülebilir bir fonksiyon olsun ve $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(x / \varepsilon)$ olsun. $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için, $f$'nin her Lebesgue noktası $x$'te, yani hemen her yerde, $\varepsilon \to 0$ iken $f * \varphi_\varepsilon(x) \to f(x)$ olur.
:::

::: proof
$|\varphi| \le L$ olsun. O zaman $\varphi_\varepsilon$, $B(0, \varepsilon)$ dışında $0$'dır, $|\varphi_\varepsilon| \le L \varepsilon^{-n}$ olur ve @prop:lint-translation gereğince $\int \varphi_\varepsilon = 1$ olur. Böylece şu elde edilir:
$$ |f * \varphi_\varepsilon(x) - f(x)| = \Big| \int (f(x - y) - f(x)) \, \varphi_\varepsilon(y) \, dy \Big| \le \frac{L}{\varepsilon^n} \int_{B(0, \varepsilon)} |f(x - y) - f(x)| \, dy . $$
 $y \mapsto x - y$ dönüşümü $B(0, \varepsilon)$ kümesini $B(x, \varepsilon)$ üzerine taşır ve Lebesgue ölçüsünü korur (@prop:omeas-dilation). Bu yüzden sağ taraf, $|f(z) - f(x)|$ fonksiyonunun $B(x, \varepsilon)$ üzerindeki ortalamasının $L \, m(B(0, 1))$ katıdır ve bu ortalama $0$'a yakınsar.
:::

Bir $\varphi$ yumuşatıcısı ve $1 \le p < \infty$ için $f \in L^p(\mathbb{R}^n)$ olduğunda $f * \varphi_\varepsilon \to f$ yakınsaması $L^p$ içinde geçerlidir (@prop:lsp-mollify). Şimdi bu yakınsama hemen her yerde de geçerlidir.

::: check chk:ldiff-nicely
1. $h \to 0$ iken $(x + h, x + 2h)$ aralıkları $x$'e iyi biçimde büzülür mü? Hangi $r$ ve $\kappa$ ile?
2. $h \to 0$ iken $B(x, h^2)$ daireleri $\mathbb{R}^2$ içinde $x$'e iyi biçimde büzülür mü? $B(x + (h, 0), h)$ daireleri büzülür mü?
:::
