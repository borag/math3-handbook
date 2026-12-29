---
title: Tek değişken
source: content/N15-several-complex-variables/05-l2-estimates/03-dbar-one-variable.md
source_hash: "b2d93e90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde test fonksiyonları yeterlidir ve operatörlerin tanım kümeleri hakkında hiçbir soru ortaya çıkmaz. Sonuç, @sec:dbar-opening kısmının birinci sorusunu cevaplar.

$D \subseteq \mathbb{C}$ açık ve $\varphi \in C^\infty(D)$ gerçek olsun. Tek değişkende $\partial = \frac{\partial}{\partial z}$ ve $\bar\partial = \frac{\partial}{\partial \bar z}$, ayrıca $\varphi_{z \bar z} = \partial \bar\partial \varphi$ yazıyoruz; bu, $\frac14 \Delta \varphi$'dir. Ağırlıklı iç çarpım şudur:
$$ (g, f)_\varphi = \int_D \bar g \, f \, e^{-\varphi} \, d\lambda . $$

## Bir özdeşlik

$C^1$ sınıfından bir $\alpha$ fonksiyonu için şu tanımı yapalım:
$$ \delta \alpha = e^{\varphi} \, \partial (e^{-\varphi} \alpha) = \partial \alpha - (\partial \varphi) \, \alpha . $$ {#eq:dbar-delta-one}
$v$ ve $\alpha$, $D$ üzerinde $C^1$ sınıfından olsun ve biri kompakt destekli olsun. $\bar\partial(\bar\alpha \, v \, e^{-\varphi})$'nin integrali 0'dır ve $\bar\partial(\bar\alpha \, e^{-\varphi})$, $\partial(\alpha e^{-\varphi}) = e^{-\varphi} \delta \alpha$'nın karmaşık eşleniğidir. Buradan şu çıkar:
$$ (\alpha, \bar\partial v)_\varphi = - (\delta \alpha, v)_\varphi . $$ {#eq:dbar-parts-one}
$\varphi = \lvert z \rvert^2$ için bu, $- \delta \alpha = \bar z \alpha - \partial \alpha$'dır. Ağırlıkla çarpımları yeterince hızlı azalan $\alpha = 1$ ve $v = \bar z$ ile @eq:dbar-parts-one eşitliğinin iki tarafı da $\pi$'dir: sol taraf $\int e^{-\lvert z \rvert^2}$, sağ taraf ise $\int \lvert z \rvert^2 e^{-\lvert z \rvert^2}$'dir.

$\delta$ ve $\bar\partial$ operatörleri değişmeli değildir. $\alpha \in C^2(D)$ için çarpım kuralı şunu verir:
$$ \delta \bar\partial \alpha - \bar\partial \delta \alpha = - (\partial \varphi) \, \bar\partial \alpha + \bar\partial \big( (\partial \varphi) \, \alpha \big) = \varphi_{z \bar z} \, \alpha . $$ {#eq:dbar-commutator-one}

::: lemma lem:dbar-identity-one (Tek değişkende özdeşlik) {lean="none: not in Mathlib"}
Kompakt destekli $\alpha \in C^2(D)$ için şu geçerlidir:
$$ \int_D \lvert \delta \alpha \rvert^2 e^{-\varphi} \, d\lambda = \int_D \lvert \bar\partial \alpha \rvert^2 e^{-\varphi} \, d\lambda + \int_D \varphi_{z \bar z} \, \lvert \alpha \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:dbar-identity-one}
:::

::: proof
Önce $v = \delta \alpha$ ile @eq:dbar-parts-one, sonra @eq:dbar-commutator-one gereğince sol taraf şudur:
$$ (\delta \alpha, \delta \alpha)_\varphi = - (\alpha, \bar\partial \delta \alpha)_\varphi = - (\alpha, \delta \bar\partial \alpha)_\varphi + (\alpha, \varphi_{z \bar z} \, \alpha)_\varphi . $$
@eq:dbar-parts-one eşitliğinin karmaşık eşleniği, $\alpha$ yerine $\bar\partial \alpha$ ve $v = \alpha$ ile, $(\bar\partial \alpha, \bar\partial \alpha)_\varphi = - (\alpha, \delta \bar\partial \alpha)_\varphi$'dir.
:::

$\varphi_{z \bar z} > 0$ ise sağdaki iki terim de $\ge 0$'dır.

## Teorem

$f$, $D$ üzerinde ölçülebilir ve kompakt kümeler üzerinde integrallenebilir bir fonksiyon olsun. Bir $u \in L^1_{\mathrm{loc}}(D)$ fonksiyonu için $\bar\partial u = f$ distribüsyonlar için doğruysa (@def:lcvx-derivative) bu fonksiyon denklemi çözer deriz. Bu şu demektir:
$$ - \int_D u \, \bar\partial \beta \, d\lambda = \int_D f \, \beta \, d\lambda \qquad \text{şu fonksiyonların hepsi için: } \beta \in C^\infty_c(D) . $$ {#eq:dbar-weak-one}
$u \in C^1(D)$ için bu, kısmi integrasyon gereğince, eski anlamdır.

::: theorem thm:dbar-one-variable (Düzlemde ağırlıklı kestirim) {lean="none: not in Mathlib"}
$D \subseteq \mathbb{C}$ açık olsun ve $\varphi \in C^\infty(D)$, $D$ üzerinde $\varphi_{z \bar z} > 0$ olan gerçek bir fonksiyon olsun. $f$, $D$ üzerinde şunu sağlayan ölçülebilir bir fonksiyon olsun:
$$ N^2 = \int_D \frac{\lvert f \rvert^2}{\varphi_{z \bar z}} \, e^{-\varphi} \, d\lambda < \infty . $$
O zaman $D$ üzerinde, distribüsyonlar anlamında $\bar\partial u = f$ olan ve şunu sağlayan ölçülebilir bir $u$ fonksiyonu vardır:
$$ \int_D \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \int_D \frac{\lvert f \rvert^2}{\varphi_{z \bar z}} \, e^{-\varphi} \, d\lambda . $$ {#eq:dbar-one-bound}
:::

::: proof
Kompakt bir $K \subset D$ kümesi üzerinde $e^{-\varphi} / \varphi_{z \bar z}$ fonksiyonunun pozitif bir minimumu vardır. Demek ki $f \in L^2(K)$'dir ve Cauchy-Schwarz eşitsizliği gereğince $f$, $K$ üzerinde integrallenebilirdir. Aynı yolla, @eq:dbar-one-bound içindeki sol tarafı sonlu olan her $u$ kompakt kümeler üzerinde integrallenebilirdir.

*Dual eşitsizlik.* $\alpha \in C^\infty_c(D)$ için Cauchy-Schwarz eşitsizliği ve @lem:dbar-identity-one şunu verir:
$$ \lvert (f, \alpha)_\varphi \rvert^2 = \left\lvert \int_D \frac{\bar f}{\sqrt{\varphi_{z \bar z}}} \, \sqrt{\varphi_{z \bar z}} \, \alpha \, e^{-\varphi} \, d\lambda \right\rvert^2 \le N^2 \int_D \varphi_{z \bar z} \, \lvert \alpha \rvert^2 e^{-\varphi} \, d\lambda \le N^2 \, \lVert \delta \alpha \rVert_\varphi^2 . $$

*Fonksiyonel.* $\int \lvert u \rvert^2 e^{-\varphi} d\lambda < \infty$ olan ölçülebilir $u$ fonksiyonlarının $H$ Hilbert uzayında (@thm:lsp-riesz-fischer) $V$, $\alpha \in C^\infty_c(D)$ olan bütün $- \delta \alpha$'ların uzayı olsun. Dual eşitsizlik gereğince $\ell(- \delta \alpha) = (f, \alpha)_\varphi$, $V$ üzerinde $\lvert \ell(h) \rvert \le N \, \lVert h \rVert_\varphi$ olan iyi tanımlı bir doğrusal fonksiyoneldir. $V$'nin kapanışına genişler. @thm:hilb-riesz-frechet gereğince $\lVert u \rVert_\varphi \le N$ olan ve bütün $\alpha$'lar için $(u, - \delta \alpha)_\varphi = (f, \alpha)_\varphi$'yi sağlayan bir $u \in H$ vardır.

*Denklem.* $\beta \in C^\infty_c(D)$ verilmiş olsun. $\alpha = \bar\beta \, e^{\varphi}$ koyalım. O zaman $\bar\alpha \, e^{-\varphi} = \beta$'dır ve $e^{-\varphi} \delta \alpha = \partial \bar\beta$'nın karmaşık eşleniği $\bar\partial \beta$'dır. Son denklemin karmaşık eşleniği $(- \delta \alpha, u)_\varphi = (\alpha, f)_\varphi$'dir ve bu, @eq:dbar-weak-one denklemidir.
:::

@sec:dbar-opening kısmındaki örnek, @eq:dbar-one-bound içinde 1'den küçük hiçbir sabitin olanaklı olmadığını gösterir. $D = \mathbb{C}$, $\varphi = \lvert z \rvert^2$ ve $f = 1$ için sağ taraf $\pi$'dir. Aşağıdaki @lem:dbar-weyl gereğince her çözüm, $h$ bir tam fonksiyon olmak üzere, $\bar z + h$'dir ve @eq:dbar-pythagoras gereğince normunun karesi en az $\pi$'dir.

::: example ex:dbar-powers (İkinci bir sağ taraf)
$\mathbb{C}$ üzerinde $\varphi = \lvert z \rvert^2$ ile $f = \bar z$ olsun. @eq:dbar-one-bound içindeki sağ taraf, @eq:dbar-pi-pi içindeki gibi, $\pi$'dir. $u = \frac12 \bar z^2$ fonksiyonu denklemi çözer ve şu geçerlidir:
$$ \int_{\mathbb{C}} \tfrac14 \lvert z \rvert^4 e^{-\lvert z \rvert^2} \, d\lambda = \frac{2\pi}{4} \int_0^\infty r^5 e^{-r^2} \, dr = \frac{2\pi}{4} \cdot 1 = \frac{\pi}{2} . $$
Bu fonksiyon tam fonksiyonlara ortogonaldir, çünkü $z^2 h(z)$'nin çemberler üzerindeki ortalaması 0'dır. Demek ki en küçük normlu çözüm budur ve burada kestirim keskin değildir.
:::

::: example ex:dbar-disc (Disk için en iyi ağırlık)
Şimdi $D = \Delta$ ve $f = 1$ olsun ve ağırlıksız $\int_\Delta \lvert u \rvert^2 d\lambda$ integrali küçük olan bir çözüm arayalım. Teorem, $\varphi_{z \bar z} > 0$ olan bir ağırlık gerektirir. $\varphi = t \lvert z \rvert^2$ alıyor ve $\Delta$ üzerinde $e^{-t} \le e^{-\varphi} \le 1$ olduğunu kullanıyoruz:
$$ \int_\Delta \lvert u \rvert^2 \, d\lambda \le e^t \int_\Delta \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le e^t \int_\Delta \frac{e^{-t \lvert z \rvert^2}}{t} \, d\lambda = \frac{(e^t - 1) \, \pi}{t^2} . $$ {#eq:dbar-disc-bound}
@fig:dbar-constant sağ tarafı gösteriyor. En küçük değer, $t = 1.594$'te, $4.851$'dir. En küçük normlu çözüm yine $\bar z$'dir ve integrali $\frac{\pi}{2} = 1.571$'dir. Sınır, bu değerin yaklaşık 3 katıdır. Her $f$ için $t = 1$ seçimi $\int_\Delta \lvert u \rvert^2 d\lambda \le e \int_\Delta \lvert f \rvert^2 d\lambda$ verir.
:::

::: figure fig:dbar-constant {fig=n15-dbar-constant width=0.7}
@eq:dbar-disc-bound içindeki $(e^t - 1) \pi / t^2$ sınırı, $t$'nin fonksiyonu olarak, $t = 1.594$'teki en küçük değeriyle birlikte, ve en küçük çözümün $\frac{\pi}{2}$ yüksekliğindeki doğru.
:::

## Çok değişkende ne değişir?

$D$ kümesi herhangi bir açık kümeydi. $n \ge 2$ için bu biçimde bir teorem yanlıştır. @prop:hart-punctured gereğince, üzerlerinde pürüzsüz bir $f$ formunun $\bar\partial f = 0$'ı sağladığı, ama $\bar\partial u = f$'nin hiçbir çözümünün olmadığı bölgeler vardır. (@ex:dbar-shell örneğine bakın.)

İspat özdeşlikte bozulur. Çok değişkende bir $\alpha$ $(0, 1)$-formu için özdeşliğin sağ tarafına, yanlış işaretli $- \int \lvert \bar\partial \alpha \rvert^2 e^{-\varphi}$ ek terimi gelir (@prop:dbar-identity). Bu terim ancak $\bar\partial \alpha = 0$ ise 0'dır. Bu yüzden, @lem:dbar-functional içindeki gibi, test formlarını $\bar\partial$'nin sıfır uzayı üzerine izdüşürmemiz gerekir. İzdüşümün kompakt destekli olması gerekmez. Operatörlere kesin tanım kümeleriyle ihtiyaç duymamızın nedeni budur.

::: check chk:dbar-one-variable
1. $\varphi = \lvert z \rvert^2$ ve $\alpha = \bar z$ için $\delta \alpha$'yı hesaplayın ve bu $\alpha$ için @eq:dbar-commutator-one eşitliğini kontrol edin.
2. @thm:dbar-one-variable teoreminin ispatı $\varphi_{z \bar z} > 0$ olduğunu nerede kullanır?
3. Yarıçapı $R$ olan disk üzerinde $f = 1$ olsun. @ex:dbar-disc içindeki sınırın en küçük değeri nasıl değişir?
:::
