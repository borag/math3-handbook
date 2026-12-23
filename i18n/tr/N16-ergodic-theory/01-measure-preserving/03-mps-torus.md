---
title: "Dönmeler ve simit dönüşümleri"
source: content/N16-ergodic-theory/01-measure-preserving/03-mps-torus.md
source_hash: "8c86d7d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{T}^d$ simidi, her koordinatta $1$ modülünde toplamayla birlikte $[0, 1)^d$ küpüdür ve ölçüsü $m$ Lebesgue ölçüsüdür. $d = 1$ için bu, $\mathbb{T}$ çemberidir. Burada $A$ bir matristir; öteki kısımların çoğunda bir kümedir.

::: example ex:mps-rotation (Dönmeler ve ötelemeler)
$\alpha \in \mathbb{R}^d$ için $\mathbb{T}^d$ üzerindeki $R_\alpha x = x + \alpha \bmod 1$ dönüşümü bir *öteleme*, $d = 1$ için ise $\alpha$ kadar *dönme*dir. $m$'yi korur. Bunu görmek için $\mathbb{T}^d$ üzerindeki bir $f \ge 0$ fonksiyonunu $\mathbb{R}^d$ üzerinde periyodik bir fonksiyona genişletin. Böyle bir fonksiyonun integrali, kenarı $1$ olan her küp üzerinde aynıdır. Demek ki $[0, 1)^d$ üzerinde $\int f(x + \alpha) \, dx = \int f(x) \, dx$'tir. Ters dönüşüm $R_{-\alpha}$'dır, dolayısıyla sistem tersinirdir.
:::

Bir matris simidi kendi üzerine birkaç kat katlayabilir ve o zaman bu argüman yetmez. Fourier katsayılarını kullanırız. $k \in \mathbb{Z}^d$ için $\mathbb{T}^d$ üzerinde $e_k(x) = e^{2 \pi i \, k \cdot x}$ olsun. Bu fonksiyonlara dalgalar deriz. $k \ne 0$ için $\int e_k \, dm = 0$'dır, çünkü $k_j \ne 0$ olan bir $x_j$ koordinatı üzerinden integral $0$'dır.

::: lemma lem:mps-fourier (Fourier katsayıları bir ölçüyü belirler)
$\nu$, $\mathbb{T}^d$'nin Borel kümeleri üzerinde, $k \ne 0$ olan her $k \in \mathbb{Z}^d$ için $\int e_k \, d\nu = 0$ olan bir olasılık olsun. O zaman $\nu = m$'dir. $e_k$ dalgaları $L^2(\mathbb{T}^d, m)$'nin bir ortonormal tabanını oluşturur.
:::

::: proof
Dalgaların sonlu doğrusal bileşimleri, kompakt $\mathbb{T}^d$ uzayı üzerinde sürekli fonksiyonların bir cebirini oluşturur. Bu cebir sabitleri ve elemanlarının karmaşık eşleniklerini içerir ve noktaları ayırır. @thm:sw-complex gereğince maksimum normuna göre $C(\mathbb{T}^d, \mathbb{C})$'de yoğundur. $\nu$ ve $m$ olasılıkları her dalgaya, dolayısıyla her bileşime ve düzgün limitlerle her sürekli fonksiyona aynı integrali verir. @thm:rmk-riesz gereğince eşittirler.

Dalgalar ortonormaldir, çünkü $e_k \overline{e_l} = e_{k - l}$'dir. Sürekli fonksiyonlar $L^2$'de yoğundur (@thm:rmk-cc-dense) ve maksimum normundaki bir limit, $L^2$'de de bir limittir. Demek ki dalgaların bileşimleri $L^2$'de yoğundur.
:::

$A$, tam sayılardan oluşan bir $d \times d$ matrisi olsun. $x \in \mathbb{R}^d$ bir tam sayı vektörü kadar değişirse $Ax$ de bir tam sayı vektörü kadar değişir. Demek ki $\mathbb{T}^d$'nin $T x = Ax \bmod 1$ dönüşümü iyi tanımlı ve süreklidir. Bu, $A$'nın verdiği **simidin endomorfizması**dır (toral endomorphism). $d = 1$ ve $A = (2)$ için bu, ikiye katlama dönüşümüdür.

::: theorem thm:mps-toral (Simit dönüşümleri)
$T$, tam sayılardan oluşan bir $d \times d$ $A$ matrisinin verdiği, simidin endomorfizması olsun.

1. $T$, ancak ve ancak $\det A \ne 0$ ise $m$'yi korur.
2. $\det A \ne 0$ ise $(\mathbb{T}^d, m, T)$ sistemi ancak ve ancak $\lvert \det A \rvert = 1$ ise tersinirdir.
:::

::: proof
1. $k \cdot Ax = A^{\mathsf T} k \cdot x$ eşitliğinden şunu elde ederiz:
$$ e_k \circ T = e_{A^{\mathsf T} k} . $$ {#eq:mps-wave-toral}
$\det A \ne 0$ ve $k \ne 0$ olsun. O zaman $A^{\mathsf T} k \ne 0$'dır, dolayısıyla $\int e_k \, d(T_*m) = \int e_{A^{\mathsf T} k} \, dm = 0$'dır. @lem:mps-fourier gereğince görüntü ölçüsü $m$'dir. $\det A = 0$ ise $A^{\mathsf T} k = 0$ sisteminin rasyonel bir $k \ne 0$ çözümü vardır ve bunun bir katı bir tam sayı vektörüdür. Bu $k$ için $e_k \circ T = 1$'dir. Demek ki $\int e_k \circ T \, dm = 1$, ama $\int e_k \, dm = 0$'dır ve $T$, $m$'yi korumaz.
2. $\lvert \det A \rvert = 1$ ise kofaktörlü formül gereğince ters matrisin elemanları tam sayıdır. Demek ki $x \mapsto A^{-1} x \bmod 1$ iyi tanımlıdır ve $T$'nin sürekli bir tersidir. $\lvert \det A \rvert \ge 2$ olsun. $A^{-1}$ matrisinin determinantı $1 / \det A$'dır ve bu bir tam sayı değildir. Demek ki $A^{-1}$'in bir $h$ sütunu tam sayı vektörü değildir, ama $Ah$ birim matrisin bir sütunudur. Bu, $\mathbb{T}^d$'de $h \ne 0$ ve her $x$ için $T(x + h) = T x$ verir. $X'$'nün ölçüsü $1$ ise $X' \cap (X' - h)$'nin ölçüsü de $1$'dir. Bu kümenin bir $x$ noktası için $x$ ve $x + h$, $X'$'nün görüntüsü aynı olan iki noktasıdır. Demek ki $T$, $X'$ üzerinde birebir değildir.
:::

::: example ex:mps-toral (Tek bir ters görüntü ve altı ters görüntü)
@def:sst-cat-map tanımındaki [[hyperbolic-toral-automorphism|kedi dönüşümü]]nün matrisinin satırları $(2, 1)$ ve $(1, 1)$, determinantı $1$'dir. Demek ki $m$'yi korur ve tersinirdir; her noktanın tam olarak bir ters görüntüsü vardır (@fig:mps-cat).

$\operatorname{diag}(2, 3)$ matrisinin determinantı $6$'dır. Dönüşümü $m$'yi korur ve tersinir değildir. $(u, v)$'nin ters görüntüleri, $i \in \{0, 1\}$ ve $j \in \{0, 1, 2\}$ olmak üzere $\left( \frac{u + i}{2}, \frac{v + j}{3} \right)$ noktalarıdır. Bunlar $6$ noktadır. @exr:mps-det-preimages, $T$'nin her değeri $\lvert \det A \rvert$ kez aldığını gösterir.
:::

::: figure fig:mps-cat {fig=n16-mps-cat width=0.95}
Kedi dönüşümü. Solda: birim karenin matris altındaki görüntüsü, tam sayı ızgarasıyla dört parçaya kesilmiş olarak. Sağda: $1$ modülünde parçalar birim kareyi doldurur ve her nokta bir kez örtülür.
:::

::: check chk:mps-torus
1. @thm:mps-toral neden tam sayı elemanlar gerektirir?
2. Simit dönüşümü hangi $A$ matrisleri için birim dönüşümdür, hangileri için sabittir?
3. $T$ kedi dönüşümü için $\int \cos(2 \pi (3x + 5y)) \, d(T_*m)$ integralini hesaplayın.
:::
