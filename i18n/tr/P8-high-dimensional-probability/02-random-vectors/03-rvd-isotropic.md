---
title: Bütün yönlerde aynı
source: content/P8-high-dimensional-probability/02-random-vectors/03-rvd-isotropic.md
source_hash: "5c72e2a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluk, bir rastgele vektörün bir özelliğidir. Öbürü, her yöndeki büyüklüğüdür. Bir $x$ birim vektörü için $\langle X, x \rangle$ izdüşümü bir rastgele değişkendir ve ikinci momenti şudur:
$$ \mathbb{E} \langle X, x \rangle^2 = \mathbb{E} \big[ x^{\mathsf T} X X^{\mathsf T} x \big] = x^{\mathsf T} \Sigma \, x , \qquad \Sigma = \mathbb{E} \big[ X X^{\mathsf T} \big] . $$ {#eq:rvd-sigma}
$\Sigma$ matrisinin elemanları $\mathbb{E}[X_i X_j]$ sayılarıdır. Bu matris $\mathbb{E} \lvert X \rvert^2 < \infty$ ise vardır ve @eq:rvd-sigma gereğince pozitif yarı tanımlıdır (@def:positive-semidefinite). $X$'in beklenen değeri $0$ ise bu matris kovaryansların matrisidir. Beklenen değeri çıkarmıyoruz, çünkü aşağıdaki uzunluklar ve çarpımlar ikinci momentleri oldukları gibi gerektirir.

::: definition def:rvd-isotropic (İzotrop rastgele vektör) {lean="none: a definition of this chapter, not in Mathlib"}
$\mathbb{R}^n$ içinde $\mathbb{E} \lvert X \rvert^2 < \infty$ olan bir $X$ rastgele vektörüne, aşağıdaki eşitlik sağlanıyorsa **izotrop rastgele vektör** (isotropic random vector) denir:
$$ \mathbb{E} \big[ X X^{\mathsf T} \big] = I_n . $$
:::

::: proposition prop:rvd-isotropic (Üç özellik) {lean="none: a new tie, planned for the trace identity"}
$X$, $\mathbb{R}^n$ içinde $\mathbb{E} \lvert X \rvert^2 < \infty$ olan bir rastgele vektör olsun.

1. $X$ ancak ve ancak $\mathbb{E} \langle X, x \rangle^2 = \lvert x \rvert^2$ eşitliği her $x \in \mathbb{R}^n$ için sağlanıyorsa izotroptur.
2. $X$ izotrop ise $\mathbb{E} \lvert X \rvert^2 = n$ olur.
3. $X$ ve $Y$, $\mathbb{R}^n$ içinde bağımsız ve izotrop ise $\mathbb{E} \langle X, Y \rangle^2 = n$ olur.
:::

::: proof
İspat @exr:rvd-isotropic-proof alıştırmasında istenir. Madde 1, bir kuadratik formun simetrik matrisini belirlemesini kullanır. Madde 2 izi alır. Madde 3 önce $Y$ üzerinden beklenen değeri hesaplar.
:::

Madde 1, izotropluğun ortonormal tabana bağlı olmadığını gösterir. Madde 3 gereğince $\langle X, Y \rangle$ çarpımı $\sqrt n$ mertebesindedir. Demek ki uzunlukları $\sqrt n$ yakınında olan iki bağımsız izotrop vektör, @sec:rvd-opening kısmındaki Gauss vektörleri gibi, neredeyse ortogonaldir.

$\Sigma$ matrisi tersinir olan her dağılım, bir doğrusal dönüşümle izotrop hâle gelir. @eq:rvd-sigma gereğince $\Sigma$ ancak ve ancak $x \ne 0$ olan hiçbir $\langle X, x \rangle$ izdüşümü hemen hemen kesin olarak $0$ değilse tersinirdir: pozitif yarı tanımlı bir matris için $x^{\mathsf T} \Sigma x = 0$ eşitliği $\Sigma x = 0$ verir. O zaman $\Sigma$ pozitif tanımlıdır ve pozitif tanımlı bir karekökü vardır (@thm:spec-square-root). $\Sigma^{-1/2} = (\Sigma^{1/2})^{-1}$ ile şunu elde ederiz:
$$ \mathbb{E} \big[ \Sigma^{-1/2} X \, (\Sigma^{-1/2} X)^{\mathsf T} \big] = \Sigma^{-1/2} \, \Sigma \, \Sigma^{-1/2} = I_n . $$ {#eq:rvd-whitening}
İstatistikte bu dönüşüme beyazlatma denir. @fig:rvd-isotropic bir nokta bulutunu dönüşümden önce ve sonra gösteriyor.

::: figure fig:rvd-isotropic {fig=p8-rvd-isotropic width=1.0 panels=2}
(a) Beklenen değeri $0$, matrisi ise satırları $(4, 1.5)$ ve $(1.5, 1)$ olan $\Sigma$ olan bir dağılımdan 400 noktalık bir örneklem. Eğri, $x^{\mathsf T} \Sigma^{-1} x = 1$ elipsidir ve iki yarı ekseniyle birlikte çizilmiştir. Bu yarı eksenler $\Sigma$'nın özvektörleridir. (b) Aynı noktalar $\Sigma^{-1/2}$ dönüşümünden sonra. Elips artık birim çemberdir.
:::

İzotropluk yalnızca ikinci momentlerle ilgilidir. Kuyrukları sınırlamaz ve uzunluğun yoğunlaşmasını sağlamaz.

::: example ex:rvd-mixture (Uzunluğu rastgele olan izotrop bir vektör)
$\xi$, $g$'den bağımsız olsun ve $0$ ile $\sqrt2$ değerlerinin her birini $\frac12$ olasılıkla alsın. $X = \xi g$ olsun. O zaman $\mathbb{E}[X X^{\mathsf T}] = \mathbb{E}[\xi^2] \, I_n = I_n$ olur, yani $X$ izotroptur. Ama $\lvert X \rvert = 0$ eşitliği $\frac12$ olasılıkla sağlanır, öbür durumda ise $\lvert X \rvert = \sqrt2 \, \lvert g \rvert$ değeri $\sqrt{2n}$'ye yakındır. Büyük $n$ için uzunluk yalnızca çok küçük bir olasılıkla $\sqrt n$'ye yakın, örneğin $0.7 \sqrt n$ ile $1.3 \sqrt n$ arasında olur. $\xi g_i$ koordinatları alt Gauss ve korelasyonsuzdur, ama hepsi aynı anda $0$ olur. Demek ki @thm:rvd-norm için bağımsızlık gereklidir.
:::

::: check chk:rvd-isotropic
1. Bir $\varepsilon$ rastgele işareti ile kurulan $(\varepsilon, \varepsilon)$ vektörü izotrop mudur?
2. $X$, $\mathbb{R}^n$ içinde izotrop olsun ve $A$ gerçek bir $m \times n$ matris olsun. $\mathbb{E} \lvert AX \rvert^2$ nedir?
3. İzotrop bir vektörün beklenen değeri $(1, 0, \ldots, 0)$ olabilir mi? $(2, 0, \ldots, 0)$ olabilir mi?
:::
