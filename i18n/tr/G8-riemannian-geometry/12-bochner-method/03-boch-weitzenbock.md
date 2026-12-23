---
title: "Weitzenböck formülü"
source: content/G8-riemannian-geometry/12-bochner-method/03-boch-weitzenbock.md
source_hash: "f6aeaeba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Delta_H\omega = 0$ olan bir form kapalı ve kokapalıdır. Daha fazlasını istiyoruz: paralel olmasını. Bunun için $\Delta_H$'yi, sıfır uzayı paralel formlardan oluşan bir operatörle karşılaştırıyoruz.

## Kaba Laplasyen

$T$ bir tensör alanı, örneğin bir vektör alanı ya da bir form olsun. İkinci kovaryant türevi şudur:
$$ \nabla^2_{X,Y} T = \nabla_X \nabla_Y T - \nabla_{\nabla_X Y} T . $$ {#eq:boch-second}
$p$'deki değeri yalnızca $X_p$ ve $Y_p$'ye bağlıdır. $p$'de paralel olan bir çatıda, $p$'de $\nabla^2_{e_i,e_j}T = \nabla_{e_i}\nabla_{e_j}T$'dir. $\nabla_X Y - \nabla_Y X = [X, Y]$ olduğundan
$$ \nabla^2_{X,Y} T - \nabla^2_{Y,X} T = R(X, Y) T . $$ {#eq:boch-commute}

::: definition def:boch-rough (Kaba Laplasyen)
Herhangi bir ortonormal çatı için $\nabla^*\nabla T = -\sum_i \nabla^2_{e_i,e_i} T$ operatörüne **kaba Laplasyen** (rough Laplacian) denir.
:::

Fonksiyonlar üzerinde $\nabla^*\nabla f = -\Delta f$'dir. Demek ki bütün operatörler işaret farkıyla uyuşur (@fig:boch-signs).

::: figure fig:boch-signs {fig=g8-boch-signs width=0.8}
Birim çember üzerinde, $\Delta f = f''$ ve $\Delta_H f = \nabla^*\nabla f = -f''$ ile $f(\theta) = \cos\theta + \frac14 \cos 2\theta$ fonksiyonu. $\theta = 0$ maksimumunda $\Delta f = -2$ ve $\Delta_H f = 2$'dir.
:::

::: proposition prop:boch-rough (Uzunluğun karesi)
Her $T$ tensör alanı için, $|\nabla T|^2 = \sum_i |\nabla_{e_i} T|^2$ ile,
$$ \tfrac12 \Delta |T|^2 = |\nabla T|^2 - \langle \nabla^*\nabla T, T \rangle . $$ {#eq:boch-rough}
$M$ kompaktsa $(\nabla^*\nabla T, T) = \int_M |\nabla T|^2 \, dV_g$'dir. Demek ki $\nabla^*\nabla T = 0$, ancak ve ancak $T$ paralelse geçerlidir.
:::

::: proof
$p$'de paralel olan bir çatıda, $p$'de $\frac12 \Delta|T|^2 = \sum_i e_i \langle \nabla_{e_i} T, T \rangle = \sum_i \langle \nabla_{e_i}\nabla_{e_i} T, T \rangle + \sum_i |\nabla_{e_i} T|^2$'dir. Kompakt bir $M$ üzerinde @eq:boch-rough eşitliğinin sol tarafının integrali $0$'dır.
:::

## 1-formlar için formül

Bir $\omega$ $1$-formu için $\operatorname{Ric}(\omega)$, $Y \mapsto \operatorname{Ric}(\omega^\sharp, Y)$ $1$-formu olsun. Aynı biçimde bir $X$ alanı için $\operatorname{Ric}(X)$, $\langle \operatorname{Ric}(X), Y \rangle = \operatorname{Ric}(X, Y)$ olan alan olsun.

::: theorem thm:boch-weitzenbock (Weitzenböck formülü)
Her $\omega$ $1$-formu için
$$ \Delta_H \omega = \nabla^*\nabla \omega + \operatorname{Ric}(\omega) . $$ {#eq:boch-weitzenbock}
:::

Bu, **Weitzenböck formülü**dür (Weitzenböck formula).

::: proof
$p$'de paralel olan bir çatı alın. $p$'de hesaplıyor ve $\nabla^2_{ij} = \nabla^2_{e_i,e_j}$ yazıyoruz. $\delta\omega = -\sum_i (\nabla_{e_i}\omega)(e_i)$ olduğundan
$$ (d\delta\omega)(e_j) = -\sum_i (\nabla^2_{ji} \omega)(e_i) . $$
@lem:boch-d gereğince $d\omega(X, Y) = (\nabla_X\omega)(Y) - (\nabla_Y\omega)(X)$'tir. Demek ki
$$ (\delta d\omega)(e_j) = -\sum_i (\nabla_{e_i} d\omega)(e_i, e_j) = -\sum_i (\nabla^2_{ii}\omega)(e_j) + \sum_i (\nabla^2_{ij}\omega)(e_i) . $$
Sağdaki birinci toplam $(\nabla^*\nabla\omega)(e_j)$'dir. @eq:boch-commute gereğince öbür terimlerin toplamı $\sum_i (R(e_i, e_j)\omega)(e_i)$'dir. @eq:boch-nabla-form gereğince $(R(X, Y)\omega)(Z) = -\omega(R(X, Y)Z)$'dir. @prop:rcur-symmetries simetrileriyle bu şunu verir:
$$ -\sum_i \langle R(e_i, e_j) e_i, \omega^\sharp \rangle = \sum_i \langle R(e_i, e_j) \omega^\sharp, e_i \rangle = \operatorname{Ric}(e_j, \omega^\sharp) . $$ {#eq:boch-ricci-term}
:::

İşareti test etmek için $S^2$ üzerinde $dz$'yi alın. $\operatorname{Hess} z = -z g$'dir, çünkü doğrusal bir fonksiyonun $S^2$'ye kısıtlamasının her büyük çember boyunca ikinci türevi $-z$'dir. Demek ki $\nabla_X dz = -z \langle X, \cdot \rangle$ ve $\nabla^*\nabla dz = \sum_i e_i(z) \, e^i = dz$'dir. @ex:lcc-sphere-curvature gereğince $K = 1$'dir, dolayısıyla $\operatorname{Ric}(dz) = dz$'dir. Toplam, @eq:boch-dz içindeki gibi $2 \, dz$'dir.

@eq:boch-weitzenbock eşitliğinin iki tarafı farklı türdendir. Sol taraf, topolojinin sağladığı harmonik formlar için $0$'dır. Sağda $\nabla^*\nabla$ hiçbir zaman negatif değildir ve son terim eğriliktir.

## Bochner formülü

::: corollary cor:boch-formula (Bochner formülü)
Her $\omega$ $1$-formu için
$$ \tfrac12 \Delta|\omega|^2 = |\nabla\omega|^2 - \langle \Delta_H\omega, \omega \rangle + \operatorname{Ric}(\omega^\sharp, \omega^\sharp) . $$ {#eq:boch-formula}
:::

Bu, **Bochner formülü**dür (Bochner formula). @eq:boch-rough ve @eq:boch-weitzenbock eşitliklerinden çıkar.

::: corollary cor:boch-functions (Fonksiyonlar için formül)
Her $f$ fonksiyonu için, $\nabla f = \operatorname{grad} f$ ile,
$$ \tfrac12 \Delta|\nabla f|^2 = |\operatorname{Hess} f|^2 + \langle \nabla f, \nabla \Delta f \rangle + \operatorname{Ric}(\nabla f, \nabla f) . $$ {#eq:boch-functions}
:::

::: proof
@eq:boch-formula içinde $\omega = df$ koyun. O zaman $\omega^\sharp = \nabla f$, $\nabla df = \operatorname{Hess} f$ ve $\Delta_H \, df = d\Delta_H f = -d\Delta f$'dir.
:::

$\mathbb{R}^n$'de bu, çarpım kuralı ve $\partial_i\partial_j = \partial_j\partial_i$'dir. $M$ üzerinde iki türevin yer değiştirmesinin bedeli Ricci terimidir (@exr:boch-normal).

::: check chk:boch-weitzenbock
1. @eq:boch-functions formülünü $\mathbb{R}^n$'de $f = \frac12 |x|^2$ için kontrol edin.
2. @eq:boch-weitzenbock, $K = -1$ olan bir hiperbolik yüzey üzerinde ne söyler?
3. $\operatorname{Ric} \ge 0$ olan bir manifold üzerinde harmonik bir $\omega$ $1$-formunun uzunluğu sabit olsun. $\omega$'nın paralel olduğunu gösterin.
:::
