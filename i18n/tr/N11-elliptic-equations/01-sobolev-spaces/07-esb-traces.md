---
title: "Sınır değerleri"
source: content/N11-elliptic-equations/01-sobolev-spaces/07-esb-traces.md
source_hash: "9c959ca0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İz

$\partial U$ sınırı sıfır ölçülü bir kümedir, dolayısıyla $u \in L^p(U)$'nun onun üzerindeki değerlerinin hiçbir anlamı yoktur. $u \in W^{1,p}(U)$ için gradyan, sınıra giderken $u$'nun ne kadar hızlı değiştiğini denetler ve bu, $L^p(\partial U)$'da sınır değerleri için yeterlidir.

::: theorem thm:esb-trace (İz teoremi)
$U$ bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. $Tu = u|_{\partial U}$ eşitliğini $\bar U$ üzerinde sürekli olan bütün $u \in W^{1,p}(U)$ için sağlayan tek bir sınırlı doğrusal $T \colon W^{1,p}(U) \to L^p(\partial U)$ dönüşümü vardır; buna **iz operatörü** (trace operator) denir. Yalnızca $U$ ve $p$'ye bağlı öyle bir $C$ sabiti vardır ki bütün $u \in W^{1,p}(U)$ için şu geçerlidir:
$$ \lVert Tu \rVert_{L^p(\partial U)}^p \le C \big( \lVert u \rVert_{L^p(U)}^p + \lVert u \rVert_{L^p(U)}^{p-1} \, \lVert \nabla u \rVert_{L^p(U)} \big) . $$ {#eq:esb-trace-bound}
:::

::: proof
Plan: her sınır noktasında $U$'nun dışına yönelen pürüzsüz bir vektör alanı bulun ve diverjans teoremini kullanın.

*Alan.* @eq:esb-partition eşitliğinin haritalarını ve fonksiyonlarını alın, $e^{(i)}$, $i$ haritasındaki son eksenin birim vektörü olsun ve $X = -\sum_{i=1}^N \zeta_i \, e^{(i)}$ koyun. $\partial U \cap B_i$ üzerinde @eq:esb-surface gereğince $-e^{(i)} \cdot \nu = (1 + |\nabla \psi_i|^2)^{-1/2}$'dir. Demek ki $\psi_i$'lerin en büyük $L$ Lipschitz sabitiyle şu geçerlidir:
$$ X \cdot \nu \ge c \sum_{i=1}^N \zeta_i = c \quad \text{şunun üzerinde: } \partial U , \qquad c = \frac{1}{\sqrt{1 + L^2}} . $$

*Kestirim.* $\varphi \in C_c^\infty(\mathbb{R}^n)$ ve $\delta > 0$ olsun. $F = (\varphi^2 + \delta^2)^{p/2} X$ için şu geçerlidir:
$$ c \int_{\partial U} |\varphi|^p \, dS \le \int_{\partial U} F \cdot \nu \, dS = \int_U \operatorname{div} F \, dx . $$
$|\varphi| \le (\varphi^2 + \delta^2)^{1/2}$ olduğundan diverjans en çok $(\varphi^2 + \delta^2)^{p/2} |\operatorname{div} X| + p \, (\varphi^2 + \delta^2)^{(p-1)/2} \, |\nabla \varphi| \, |X|$'tir. $\delta \to 0$ olsun. Sonuç şudur:
$$ \int_{\partial U} |\varphi|^p \, dS \le C \int_U \big( |\varphi|^p + |\varphi|^{p-1} |\nabla \varphi| \big) \, dx , $$
ve Hölder eşitsizliği $\varphi$ için @eq:esb-trace-bound sınırını verir.

*Operatör.* @eq:esb-trace-bound gereğince $\varphi|_U \mapsto \varphi|_{\partial U}$ doğrusal dönüşümü $W^{1,p}(U)$'nun normu için sınırlıdır. @thm:esb-density-boundary gereğince yoğun bir alt uzay üzerinde tanımlıdır, dolayısıyla tek bir sürekli $T$ genişletmesi vardır ve sınır bütün $u$'lar için geçerlidir. $u$, $\bar U$ üzerinde sürekliyse $W^{1,p}(U)$'da ve $\bar U$ üzerinde düzgün olarak $u$'ya yakınsayan $\varphi_j$'ler vardır. Demek ki $Tu = u|_{\partial U}$'dur.
:::

$Tu$'ya $u$'nun **sınır izi** (boundary trace) deriz ve $\partial U$ üzerindeki integrallerde çoğu zaman onun yerine $u$ yazarız. @eq:esb-trace-bound sınırı, $T$'nin sınırlı olduğundan fazlasını söyler. $u_j$, $W^{1,p}(U)$'da sınırlıysa ve $L^p(U)$'da $0$'a yakınsıyorsa, $p > 1$ için izler $L^p(\partial U)$'da $0$'a yakınsar. Bölüm 3 bunu Robin problemi için kullanır.

::: corollary cor:esb-green (Kısmi integrasyon)
$U$ bir Lipschitz bölgesi olsun. Ya $1 < p < \infty$ ile $u \in W^{1,p}(U)$ ve $v \in W^{1,p'}(U)$ olsun ya da $u \in W^{1,1}(U)$ olsun ve $v$, $\bar U$ üzerinde $C^1$ sınıfından olsun. O zaman $i = 1, \dots, n$ için şu geçerlidir:
$$ \int_U u \, \partial_i v \, dx = -\int_U v \, \partial_i u \, dx + \int_{\partial U} u \, v \, \nu_i \, dS . $$ {#eq:esb-green}
:::

::: proof
$\varphi, \chi \in C_c^\infty(\mathbb{R}^n)$ için bu, $F = \varphi \chi \, e_i$ ile @eq:esb-divergence eşitliğidir; $\chi$, $\bar U$ üzerinde yalnızca $C^1$ sınıfındansa da böyledir. $u$'ya, $p > 1$ için $v$'ye de, böyle fonksiyonlarla yaklaşın. Hölder eşitsizliği ve @thm:esb-trace gereğince bütün integraller yakınsar.
:::

## İzi sıfır olanlar

::: theorem thm:esb-trace-kernel (İzin çekirdeği)
$U$ bir Lipschitz bölgesi, $1 \le p < \infty$ ve $u \in W^{1,p}(U)$ olsun. O zaman $u \in W_0^{1,p}(U)$ olması, ancak ve ancak $Tu = 0$ ise geçerlidir.
:::

::: proof
Test fonksiyonlarının izi $0$'dır ve $T$ süreklidir, dolayısıyla $u \in W_0^{1,p}(U)$ için $Tu = 0$'dır.

Şimdi $Tu = 0$ olsun; $U$ üzerinde $\bar u = u$ ve $U$'nun dışında $\bar u = 0$ olsun. $\varphi \in C_c^\infty(\mathbb{R}^n)$ için @cor:esb-green, $\int_U u \, \partial_i \varphi \, dx = -\int_U \varphi \, \partial_i u \, dx$ verir. Demek ki $\bar u \in W^{1,p}(\mathbb{R}^n)$'dir ve gradyanı $U$ üzerinde $\nabla u$, dışarıda $0$'dır.

$i$ haritasının koordinatlarında $w = \zeta_i \bar u$ olsun ve onu $U$'nun içine kaydırın: $t > 0$ ile $w_t(y) = w(y - t e_n)$. $w_t$ fonksiyonu, $y_n < \psi_i(y') + t$ olan yerde $0$'dır. Demek ki küçük $t$ için $U \cap B_i$'nin kompakt bir alt kümesinin dışında $0$'dır. @prop:esb-local-approximation gereğince $w_t \in W_0^{1,p}(U)$'dur ve $t \to 0$ iken $W^{1,p}(\mathbb{R}^n)$'de $w_t \to w$'dir. Demek ki $i \ge 1$ için $\zeta_i u \in W_0^{1,p}(U)$'dur. Aynısı $\zeta_0 u$ için de geçerlidir. Toplam $u$'dur.
:::

Bu, $W_0^{1,p}(U)$'nun adındaki sözü tutar. İki adımın arasında önemli bir olgu vardır: *$W_0^{1,p}(U)$'daki bir fonksiyon, $0$ ile genişletildiğinde, $W^{1,p}(\mathbb{R}^n)$'dedir*. Bu, her açık $U$ için geçerlidir, çünkü test fonksiyonları için geçerlidir ve limitlere geçer.

## Hangi fonksiyonlar izdir

$n \ge 2$ ve $p > 1$ için iz operatörü $L^p(\partial U)$ üzerine örten değildir. $p = 2$ ve $n \ge 2$ olan $\mathbb{R}^n_+ = \{ x_n > 0 \}$ yarı uzayı için görüntüsünü Fourier dönüşümü bulur. @thm:esb-trace teoreminin ispatı $\mathbb{R}^n_+$ için $X = -e_n$ ile geçerlidir, çünkü @thm:esb-density-boundary teoreminin ispatındaki kaydırma yalnızca bir harita gerektirir ve büyük $|x|$'ler için bir kesme fonksiyonu yeter. $t = x_n$ ile $x = (x', t)$ yazarız.

::: proposition prop:esb-half-trace (Yarı uzayda izler)
$n \ge 2$ olsun ve $H^{1/2}(\mathbb{R}^{n-1})$, @def:tdis-sobolev tanımının uzayı olsun.

1. $u \in H^1(\mathbb{R}^n_+)$ için iz $H^{1/2}(\mathbb{R}^{n-1})$'dedir ve $\lVert Tu \rVert_{H^{1/2}(\mathbb{R}^{n-1})} \le \lVert u \rVert_{H^1(\mathbb{R}^n_+)}$'dır.
2. Her $g \in H^{1/2}(\mathbb{R}^{n-1})$, $\lVert u \rVert_{H^1(\mathbb{R}^n_+)} \le 5 \lVert g \rVert_{H^{1/2}(\mathbb{R}^{n-1})}$ olan bir $u \in H^1(\mathbb{R}^n_+)$ fonksiyonunun izidir.
:::

::: proof
*Madde 1.* Sınırı $u \in C_c^\infty(\mathbb{R}^n)$ için ispatlamak yeter. $\hat u(\xi, t)$, sabit tutulan $t$ için, $x'$'ye göre Fourier dönüşümü olsun. O zaman şu geçerlidir:
$$ |\hat u(\xi, 0)|^2 = -\int_0^\infty \partial_t |\hat u|^2 \, dt \le 2 \int_0^\infty |\hat u| \, |\partial_t \hat u| \, dt . $$
$(1 + |\xi|^2)^{1/2}$ ile çarpar ve $2ab \le a^2 + b^2$'yi kullanırız:
$$ (1 + |\xi|^2)^{1/2} \, |\hat u(\xi, 0)|^2 \le \int_0^\infty \big( (1 + |\xi|^2) \, |\hat u|^2 + |\partial_t \hat u|^2 \big) \, dt . $$
$\xi$ üzerinden integral alın. $|\xi|^2 |\hat u|^2 \le |2\pi \xi \, \hat u|^2$ olduğundan, Plancherel teoremi gereğince sağ taraf en çok $\lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2$'dir.

*Madde 2.* $m(\xi) = (1 + |\xi|^2)^{1/2}$ olsun. Önce $\hat g$ sınırlı ve kompakt destekli olsun ve $u(x', t)$'nin dönüşümü $\hat u(\xi, t) = \hat g(\xi) \, e^{-t m(\xi)}$ olsun. Ters dönüşümün integral altında türevini alabiliriz. Demek ki $u$, $t \ge 0$ için pürüzsüzdür, $u(x', 0) = g(x')$'dür ve Plancherel teoremi gereğince şu geçerlidir:
$$ \lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2 = \int_{\mathbb{R}^{n-1}} \int_0^\infty \big( 1 + 4\pi^2 |\xi|^2 + m^2 \big) \, e^{-2tm} \, |\hat g|^2 \, dt \, d\xi \le \frac{4\pi^2 + 1}{2} \int_{\mathbb{R}^{n-1}} m \, |\hat g|^2 \, d\xi . $$
Burada $\int_0^\infty e^{-2tm} \, dt = \frac{1}{2m}$ ve $1 + 4\pi^2 |\xi|^2 + m^2 \le (4\pi^2 + 1) m^2$'dir. Sabit $25$'ten küçüktür. Genel bir $g$ için $\hat g$'yi büyük $|\xi|$'ler için ve büyük $|\hat g|$'ler için kesin. Kesilmiş dönüşümlerin $u$ fonksiyonları $H^1(\mathbb{R}^n_+)$'da bir Cauchy dizisi oluşturur ve limitin izi $g$'dir.
:::

$H^1$'in bir izinin $L^2$'de yarım türevi vardır ve sınırda yarım türev yitirilir. Sınırı pürüzsüz olan sınırlı bir bölge için sonucu haritalar taşır: $H^1(U)$'nun izleri, her haritada $H^{1/2}$'de olan fonksiyonlardır. Buna yalnızca disk için ihtiyacımız vardır; orada @sec:esb-computing doğrudan bir ispat verir. $p \ne 2$ için $W^{1,p}$'nin izlerini Gagliardo buldu ve @exr:esb-gagliardo onun teoremini sunar.

::: check chk:esb-traces
1. $U = (0, 1)$ olsun. $\partial U$ nedir, $Tu$ nedir ve @eq:esb-green ne söyler?
2. $L^p(U)$'dan $L^p(\partial U)$'ya giden sınırlı bir iz operatörü neden yoktur? $\partial U$'nun yakınında $1$, başka yerlerde $0$ olan fonksiyonlara bakın.
3. $\mathbb{R}^n$'nin $B_r$ yuvarı üzerinde $u = 1$ için, $p = 1$ ile @eq:esb-trace-bound sınırının iki tarafını hesaplayın. $r \to 0$ iken sabite ne olur?
:::
