---
title: "Simetriden jeodezikler"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/07-rgeo-symmetry.md
source_hash: "10d27fcc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Jeodezik denklemi doğrusal değildir ve metriklerin çoğu için çözümlerinin bir formülü yoktur. Bir simetri iki biçimde yardım eder: her jeodezik boyunca sabit kalan bir nicelik verir ya da jeodeziklerin kendilerini verir.

::: proposition prop:rgeo-killing-clairaut (Korunan nicelikler)
$X$, $M$ üzerinde bir Killing alanı ve $\gamma$ bir jeodezik olsun. O zaman $\langle X, \gamma' \rangle$, $\gamma$ boyunca sabittir.
:::

::: proof
@prop:lcc-killing gereğince $v \mapsto \nabla_v X$ çarpık simetriktir. Dolayısıyla
$$ \frac{d}{dt} \langle X, \gamma' \rangle = \langle \nabla_{\gamma'} X, \gamma' \rangle + \langle X, D_t \gamma' \rangle = 0 + 0 . $$
:::

::: example ex:rgeo-revolution (Dönel metrikler)
$f > 0$ olan $dr^2 + f(r)^2 d\theta^2$ metriğinin $\partial_\theta$ Killing alanı vardır. Dolayısıyla bir $(r(t), \theta(t))$ jeodeziğinin şu sabiti vardır:
$$ c = f(r)^2 \, \theta' . $$ {#eq:rgeo-clairaut}
Hız $1$ olsun ve $\psi$, $\partial_r$'den $\gamma'$'ye açı olsun. O zaman $f \theta' = \sin \psi$, dolayısıyla $c = f \sin \psi$'dir. Bu, Clairaut bağıntısıdır (@thm:geo-clairaut). Hız şunu verir:
$$ r'^2 = 1 - \frac{c^2}{f(r)^2} . $$ {#eq:rgeo-turning}
Demek ki jeodezik $f \ge |c|$ olan yerde kalır. Bir anda $f(r) = |c| > 0$ olduğunu varsayalım. O zaman orada $r' = 0$'dır. @eq:lcc-warped-gamma gereğince @eq:rgeo-geodesic denklemlerinin birincisi $r'' = f f' \theta'^2$'dir. $f' \ne 0$ ise $r'' \ne 0$'dır, dolayısıyla $r$'nin kesin bir maksimumu ya da minimumu vardır ve jeodezik geri döner. $f' = 0$ ise $r = \text{sabit}$ çemberi aynı hız vektörü olan bir jeodeziktir, dolayısıyla $\gamma$ bu çemberdir.
:::

Yarıçapları $2$ ve $1$ olan dönel simit için $f(r) = 2 + \cos r$'dir ve değerleri $1$'den $3$'e kadardır. Dış ekvatordan meridyenle $\psi$ açısı yaparak çıkan birim hızlı bir jeodezik için $c = 3 \sin \psi$'dir. $|c| < 1$ için jeodezik delikten geçer. $|c| = 1$ için iç ekvatora gittikçe yaklaşır ve ona hiçbir zaman ulaşmaz. $1 < |c| < 3$ için, @fig:rgeo-clairaut içinde görüldüğü gibi, dış ekvatorun çevresindeki bir şeritte kalır. $|c| = 3$ için dış ekvatordur.

::: figure fig:rgeo-clairaut {fig=g8-rgeo-clairaut width=1.0}
Yarıçapları $2$ ve $1$ olan dönel simit üzerinde, dış ekvatorun bir noktasından çıkan birim hızlı jeodezikler, $c = 0$, $0.8$, $1.5$ ve $2.5$ için. (a) Simit üzerinde görünen parçalar. (b) $\theta$ ve $r$ koordinatlarında. $c = 0$ ve $c = 0.8$ için olan çizgiler borunun etrafını dolanır. Öbür ikisi, $2 + \cos r = c$ olan $r = \pm\frac{2\pi}{3}$ ve $r = \pm\frac{\pi}{3}$ değerlerinde geri döner.
:::

## Lie grupları

$G$, iki yanlı değişmez bir metriği olan bir Lie grubu olsun. $\mathfrak{g}$ Lie cebirindeki $X$ için $\exp(tX)$, G4'ün tek parametreli alt grubu olsun (@thm:lgp-exponential).

::: proposition prop:rgeo-lie-group (İki yanlı değişmez bir metriğin jeodezikleri)
$\gamma(0) = g$ ve $\gamma'(0) = dL_g X$ olan jeodezik, her $t \in \mathbb{R}$ için $\gamma(t) = g \exp(tX)$'tir. Dolayısıyla $e$'deki Riemann üstel dönüşümü grubun üstel dönüşümüdür.
:::

::: proof
$\gamma(t) = g \exp(tX)$ eğrisi, $X^L$ sol değişmez alanının bir integral eğrisidir. @prop:lcc-biinvariant gereğince $\nabla_{X^L} X^L = \frac12 [X^L, X^L] = 0$'dır. Dolayısıyla $\gamma$ boyunca $D_t \gamma' = \nabla_{X^L} X^L = 0$'dır.
:::

@exr:rgeo-one-parameter ikinci bir ispat verir. Bu ispat yalnızca sol ve sağ ötelemelerin izometri olduğunu kullanır, $\nabla$ için hiçbir formül kullanmaz. Yalnızca sol değişmez olan bir metrik için önerme genel olarak yanlıştır (@exr:rgeo-euler).

::: example ex:rgeo-so3 (Dönmeler)
$\mathrm{SO}(3)$ grubunun, çarpık simetrik matrisler üzerinde $\langle A, B \rangle = \frac12 \operatorname{tr}(A^\top B)$ olan iki yanlı değişmez bir metriği vardır. $|A| = 1$ olan çarpık simetrik bir $A$ matrisi, bir $n$ birim vektörü için $x \mapsto n \times x$'tir ve $\exp(tA)$, $n$ etrafında $t$ açısıyla dönmedir. Dolayısıyla $g$'den çıkan jeodezik $g \exp(tA)$'dır: sabit tutulan bir eksen etrafında $1$ sabit açısal hızıyla yapılan bir dönmeden sonra $g$ dönmesi. $2\pi$ süresinden sonra kapanır. Demek ki $\mathrm{SO}(3)$'ün bütün jeodezikleri kapalıdır ve birim hızlı olanların periyodu $2\pi$'dir.
:::

::: check chk:rgeo-symmetry
1. $\mathbb{R}^n$'nin bir jeodeziği ötelemelerden ve dönmelerden hangi korunan nicelikleri alır?
2. Yarıçapları $2$ ve $1$ olan simit üzerinde bir jeodezik dış ekvatordan $\psi = 30^\circ$ ile başlıyor. Nerede geri döner?
3. Bir Lie grubu olarak $\mathbb{R}^n/\mathbb{Z}^n$ simidinin jeodezikleri nelerdir?
:::
