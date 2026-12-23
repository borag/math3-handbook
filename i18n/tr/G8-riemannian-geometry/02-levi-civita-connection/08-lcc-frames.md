---
title: "Çatılar, gruplar ve operatörler"
source: content/G8-riemannian-geometry/02-levi-civita-connection/08-lcc-frames.md
source_hash: "bdfec358"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ortonormal çatıda koneksiyonun matrisi çarpık simetriktir, dolayısıyla Christoffel sembollerinin sayısından daha az elemanı vardır.

## Cartan'ın birinci denklemi

$e_1, \dots, e_n$ bir $U$ açık kümesi üzerinde bir ortonormal çatı ve $\theta^1, \dots, \theta^n$, $1$-formlardan oluşan dual çatı olsun; yani $i = j$ için $\theta^i(e_j) = 1$, öbür durumlarda $0$'dır.

::: theorem thm:lcc-cartan-first (Birinci yapı denklemi)
Levi-Civita koneksiyonunun $(e_i)$ çatısındaki koneksiyon formları, $U$ üzerinde şunu sağlayan biricik $\omega^i_j$ $1$-formlarıdır:
$$ d\theta^i = -\omega^i_j \wedge \theta^j , \qquad \omega^i_j = -\omega^j_i . $$ {#eq:lcc-cartan-first}
:::

::: proof
$U$ üzerindeki $1$-formların $\omega$ matrisleri, @eq:lcc-connection-forms gereğince $TU$ üzerindeki koneksiyonlara karşılık gelir. Koneksiyon, @prop:lcc-metric gereğince ancak ve ancak $\omega$ çarpık simetrik ise metriktir. Burulma için @eq:lcc-local-formula, $\theta^i(\nabla_X Y) = X(\theta^i(Y)) + \omega^i_j(X) \, \theta^j(Y)$ verir. Demek ki
$$ \theta^i(T(X, Y)) = X(\theta^i(Y)) - Y(\theta^i(X)) - \theta^i([X, Y]) + (\omega^i_j \wedge \theta^j)(X, Y) = (d\theta^i + \omega^i_j \wedge \theta^j)(X, Y) $$
@eq:dfm-invariant-formula gereğince geçerlidir. Demek ki @eq:lcc-cartan-first, koneksiyonun metrik ve burulmasız olduğunu söyler. @thm:lcc-levi-civita gereğince böyle tek bir koneksiyon vardır.
:::

::: example ex:lcc-warped-frame (Bir çatıyla dönel metrikler)
$g = dr^2 + f(r)^2 d\theta^2$ için $\theta^1 = dr$ ve $\theta^2 = f \, d\theta$ alın. O zaman $d\theta^1 = 0$ ve $d\theta^2 = f' \, dr \wedge d\theta$'dır. Denklemi sağlayan çarpık simetrik formları tahmin edin. $\omega^2_1 = f' \, d\theta = -\omega^1_2$ seçimi işe yarar: $-\omega^2_1 \wedge \theta^1 = -f' \, d\theta \wedge dr = d\theta^2$ ve $-\omega^1_2 \wedge \theta^2 = f' f \, d\theta \wedge d\theta = 0$'dır. Eğrilik $\Omega^2_1 = d\omega^2_1 = f'' \, dr \wedge d\theta = \frac{f''}{f} \, \theta^1 \wedge \theta^2$'dir. $f = \sin r$ için çarpan, @eq:lcc-sphere-curvature içindeki gibi, $-1$'dir. $f = \sinh r$ için $+1$, $f = r$ için $0$'dır.
:::

## Lie grupları

::: proposition prop:lcc-biinvariant (İki yanlı değişmez metrikler)
$G$, iki yanlı değişmez bir metriği olan bir Lie grubu olsun. Sol değişmez alanlar için $\nabla_X Y = \frac{1}{2} [X, Y]$'dir.
:::

::: proof
Sol değişmez $X$, $Y$, $Z$ için $\langle Y, Z \rangle$ fonksiyonu sabittir, dolayısıyla @eq:lcc-koszul eşitliğinin ilk üç terimi sıfırdır. $\exp(tZ)$ ile eşleme, birim elemanı sabit bırakan bir izometridir. Türevi olan $\operatorname{Ad}(\exp tZ)$, Lie cebirinin iç çarpımını korur. $t = 0$'daki türev $\langle [Z, X], Y \rangle + \langle X, [Z, Y] \rangle = 0$'dır. Demek ki $\langle [Z, X], Y \rangle = \langle [Y, Z], X \rangle$'tir ve @eq:lcc-koszul eşitliğinin son iki terimi birbirini götürür.
:::

Sol değişmez alanlar için @eq:lcc-curvature ve Jacobi özdeşliği o zaman $R(X, Y) Z = -\frac{1}{4} [[X, Y], Z]$ verir (@exr:lcc-lie-group).

## Hesse formu

$f$, bir Riemann manifoldu üzerinde pürüzsüz bir fonksiyon olsun. Gradyan için $\langle \operatorname{grad} f, Y \rangle = Yf$'dir (@def:tlie-gradient).

::: definition def:lcc-hessian (Hesse formu)
Bir $f$ fonksiyonunun **Riemann manifoldu üzerinde Hesse formu** (Hessian on a Riemannian manifold), şu çift doğrusal formdur:
$$ \operatorname{Hess} f(X, Y) = \langle \nabla_X \operatorname{grad} f, Y \rangle = X(Yf) - (\nabla_X Y) f . $$ {#eq:lcc-hessian}
:::

İki ifade, $\nabla$ metrik olduğu için uyuşur. İkincisi formun simetrik olduğunu gösterir: $(X, Y)$ ile $(Y, X)$ için değerlerin farkı $[X, Y] f - (\nabla_X Y - \nabla_Y X) f = -T(X, Y) f = 0$'dır. Bir haritada
$$ \operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f - \Gamma^k_{ij} \, \partial_k f . $$ {#eq:lcc-hessian-chart}
$f$'nin bir kritik noktasında ikinci terim $0$'dır ve Hesse formu metriğe bağlı değildir. @fig:lcc-hessian içindeki resim dört kritik nokta gösterir.

::: figure fig:lcc-hessian {fig=g8-lcc-hessian width=1.0}
Dik duran, çemberlerinin yarıçapları $2$ ve $1$ olan bir simit üzerinde yükseklik fonksiyonu. (a) $3$, $1$, $-1$ ve $-3$ yüksekliklerindeki dört kritik nokta. (b) Her kritik noktanın yakınında yükseklik, Hesse formunun yarısının grafiği olarak. Özdeğerleri tepede $-1$ ve $-\frac{1}{3}$, iki eyer noktasında $-1$ ve $1$, dipte $1$ ve $\frac{1}{3}$'tür.
:::

## Diverjans

::: proposition prop:lcc-divergence (Diverjans)
$X$, bir $M$ Riemann manifoldu üzerinde bir vektör alanı olsun.

1. $M$ yönlendirilmişse @def:stk-divergence ile tanımlanan $\operatorname{div} X$, $v \mapsto \nabla_v X$ doğrusal dönüşümünün izidir. Her haritada, $G = \det(g_{ij})$ ile,
$$ \operatorname{tr} \nabla X = \frac{1}{\sqrt{G}} \, \partial_i \big( \sqrt{G} \, X^i \big) . $$ {#eq:lcc-divergence}
2. Her $M$ üzerinde $\operatorname{div} X = \operatorname{tr} \nabla X$'i tanım olarak alın. $X$'in desteği kompaktsa Kısım 1.8'in $dV_g$ yoğunluğu için, $M$ yönlendirilemez olsa da, $\int_M \operatorname{div} X \, dV_g = 0$'dır.
:::

::: proof
Madde 1 için @eq:lcc-nabla-chart, $\operatorname{tr} \nabla X = \partial_i X^i + \Gamma^i_{ij} X^j$ verir. $k = i$ ile @eq:lcc-christoffel içinde iki terim birbirini götürür ve bir determinantın türevine göre $\Gamma^i_{ij} = \frac{1}{2} g^{il} \, \partial_j g_{il} = \frac{1}{2} \, \partial_j \log G$'dir. Bu, @eq:lcc-divergence eşitliğidir. Yönlendirilmiş bir haritada $dV_g = \sqrt{G} \, dx^1 \wedge \dots \wedge dx^n$'dir. @thm:dfm-cartan gereğince $\mathcal{L}_X dV_g = d(i_X dV_g) = \partial_i(\sqrt{G} \, X^i) \, dx^1 \wedge \dots \wedge dx^n$'dir; bu, aynı fonksiyonla $dV_g$'nin çarpımıdır.

Madde 2 için, $X$'in desteğini sonlu çoklukta harita bölgesiyle örtün ve bir birimin ayrışımından, destek üzerinde $\sum_\alpha \chi_\alpha = 1$ olan $\chi_\alpha$ fonksiyonlarını alın (@thm:pou-partition-exists). O zaman $\operatorname{div} X = \sum_\alpha \operatorname{div}(\chi_\alpha X)$'tir ve her $\chi_\alpha X$ alanının bir haritada kompakt desteği vardır. Orada yoğunluk $\sqrt{G} \, dx^1 \cdots dx^n$'dir. Demek ki $\operatorname{div}(\chi_\alpha X)$'in integrali, $\partial_i(\sqrt{G} \, \chi_\alpha X^i)$'nin $\mathbb{R}^n$ üzerindeki integralidir. $i$'inci terimin önce $x^i$ üzerinden integralini alırsanız gördüğünüz gibi, bu $0$'dır.
:::

Demek ki $\Delta f = \operatorname{div} \operatorname{grad} f$, Hesse formunun izidir ve her kompakt $M$ üzerinde $\int_M \Delta f \, dV_g = 0$'dır.

## Killing alanları

::: proposition prop:lcc-killing (Killing denklemi)
Bir $X$ vektör alanı, ancak ve ancak $\nabla X$ çarpık simetrik ise, yani aşağıdaki sağlanıyorsa bir Killing alanıdır:
$$ \langle \nabla_Y X, Z \rangle + \langle Y, \nabla_Z X \rangle = 0 \qquad \text{şu alanların her biri için: } Y, Z . $$ {#eq:lcc-killing}
:::

::: proof
Çarpım kuralı $(\mathcal{L}_X g)(Y, Z) = X \langle Y, Z \rangle - \langle [X, Y], Z \rangle - \langle Y, [X, Z] \rangle$ verir. Birinci terim için metrik kuralını ve $\nabla_X Y - [X, Y] = \nabla_Y X$'i kullanın. Sonuç, @eq:lcc-killing eşitliğinin sol tarafıdır. Bir Killing alanı, $\mathcal{L}_X g = 0$ olan bir alandır (@def:tlie-killing).
:::

Bir Killing alanının diverjansı $0$'dır, çünkü çarpık simetrik bir dönüşümün izi $0$'dır.

::: check chk:lcc-frames
1. Yarı düzlem için $\theta^1 = dx/y$ ve $\theta^2 = dy/y$ ile $\omega^2_1$'i bulun.
2. $dr^2 + r^2 d\theta^2$ metriği için $f = r^2/2$'nin Hesse formunu @eq:lcc-hessian-chart ile hesaplayın.
3. Kompakt bir Riemann manifoldunun neden $\Delta f = 1$ olan bir fonksiyonu yoktur?
:::
