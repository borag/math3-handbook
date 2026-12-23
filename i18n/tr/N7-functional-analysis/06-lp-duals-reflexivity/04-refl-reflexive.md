---
title: "Refleksif uzaylar"
source: content/N7-functional-analysis/06-lp-duals-reflexivity/04-refl-reflexive.md
source_hash: "f0413777"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4, her $X$ normlu uzayını $(J x)(f) = f(x)$ ile ikinci dualine gömdü ve $J$'nin normları koruduğunu gösterdi (@prop:hahn-bidual-isometry). $1 < p < \infty$ iken $\ell^p$ için $J$ dönüşümü örtendir, $c_0$ için değildir. Bu kısım ilk duruma bir ad verir ve klasik uzayları sınıflandırır.

::: definition def:refl-reflexive (Refleksif uzay)
$X$ bir normlu uzay ve $J \colon X \to X^{**}$ onun kanonik gömmesi olsun. $J$, $X^{**}$ üzerine örten ise $X$'e **refleksif Banach uzayı** (reflexive Banach space) denir. Ayrıca $X$ refleksiftir deriz.
:::

::: lean def:refl-reflexive
:::

Refleksif bir uzay tamdır: $J$, $X$'ten $X^{**}$ üzerine bir izometrik izomorfizmadır ve $X^{**}$, @prop:bop-dual-complete gereğince tamdır. Tanım, kanonik $J$ dönüşümünün örten olmasını ister. Bu kısmın sonundaki James uzayının gösterdiği gibi, $X$'ten $X^{**}$ üzerine başka bir izometri yetmez.

## Refleksif uzaylar

Sonlu boyutlu her normlu uzay refleksiftir (@exr:refl-finite-dim).

Bir $H$ Hilbert uzayı refleksiftir. Riesz-Fréchet teoremi (@thm:hilb-riesz-frechet) gereğince her $f \in H^*$, tek bir $y_f \in H$ için $\langle y_f, \cdot \rangle$'dir ve $\lVert f \rVert = \lVert y_f \rVert$ olur. Gerçek skalerlerle $f \mapsto y_f$ dönüşümü doğrusaldır, dolayısıyla $H^*$, $\langle f, g \rangle = \langle y_f, y_g \rangle$ ile bir Hilbert uzayıdır. $\Phi \in H^{**}$ olsun. $H^*$'a uygulanan teorem, $\Phi(f) = \langle y_f, y_g \rangle = f(y_g)$ eşitliğini her $f$ için sağlayan bir $g \in H^*$ verir. Demek ki $\Phi = J y_g$'dir.

::: proposition prop:refl-ellp ($L^p$ uzayları refleksiftir)
$1 < p < \infty$ ve $\mu$ bir ölçü olsun. O zaman $L^p(\mu)$ refleksiftir. Özel olarak $\ell^p$ refleksiftir.
:::

::: proof
$\Phi \in L^p(\mu)^{**}$ olsun. $\lVert \varphi_g \rVert = \lVert g \rVert_q$ olduğundan $g \mapsto \Phi(\varphi_g)$ dönüşümü $L^q(\mu)$ üzerinde sınırlı bir fonksiyoneldir. $p$ ile $q$'nun yerleri değiştirilmiş @thm:refl-lp-dual teoremi gereğince, aşağıdaki eşitliği sağlayan bir $f \in L^p$ vardır:
$$ \Phi(\varphi_g) = \int g f \, d\mu = \varphi_g(f) = (J f)(\varphi_g) \qquad \text{şu fonksiyonların her biri için: } g \in L^q . $$
@thm:refl-lp-dual gereğince $L^p$ üzerindeki her fonksiyonel bir $\varphi_g$'dir. Demek ki $\Phi = J f$ olur.
:::

::: lean prop:refl-ellp
:::

İspat dualiteyi iki yönde de kullanır: $(L^p)^* = L^q$ ve $(L^q)^* = L^p$. Bölüm 4 aynısını $\ell^p$ için yaptı.

## Refleksif olmayan uzaylar

::: proposition prop:refl-c0-bidual ($c_0$ uzayının ikinci duali)
$b \in \ell^\infty$ elemanını $\varphi_a \mapsto \sum_k a_k b_k$ fonksiyoneline gönderen dönüşüm, $\ell^\infty$'dan $c_0^{**}$ üzerine bir izometrik izomorfizmadır. Her $x \in c_0$ elemanını $J x$'e gönderir. Demek ki $J(c_0)$, $\ell^\infty$'un $c_0$ alt uzayıdır ve $c_0$ refleksif değildir.
:::

::: proof
$c_0$'ın duali $a \mapsto \varphi_a$ yoluyla $\ell^1$'dir ve $\ell^1$'in duali $\ell^\infty$'dur (@thm:bop-dual-ell1). @ex:hahn-bidual-c0 iki dönüşümün bileşkesini alır ve $J x$'in $b = x$ ile verildiğini gösterir.
:::

::: lean prop:refl-c0-bidual
:::

@fig:refl-bidual içindeki resim, $c_0^{**}$'ın $J(c_0)$ dışındaki bir vektörünü, yani $\mathbf{1} = (1, 1, \ldots)$ dizisini, $c_0$'ın $s_n = e_1 + \dots + e_n$ vektörlerinin bir limiti olarak gösteriyor. Her $s_n$'nin normu $1$'dir. Her $a \in \ell^1$ için $\varphi_a(s_n) = \sum_{k \le n} a_k$ sayıları, $\mathbf{1}$'in $\varphi_a$'daki değeri olan $\sum_k a_k$'ye yakınsar. Ama $(s_n)$'nin $c_0$ içinde limiti yoktur.

::: figure fig:refl-bidual {fig=n7-refl-bidual width=0.95}
Solda: $c_0$'ın $s_3$, $s_6$ ve $s_{10}$ vektörleri ve kesikli çizgiyle, $\ell^\infty = c_0^{**}$ içinde olan ama $c_0$ içinde olmayan $\mathbf{1}$ dizisi. Sağda: $a_k = 1/(k(k + 1))$ için, $\sum_k a_k = 1$'e yakınsayan $\varphi_a(s_n) = 1 - 1/(n + 1)$ değerleri.
:::

Öteki uzaylar için ayrılabilirliği kullanırız.

::: lemma lem:refl-separable (Ayrılabilir refleksif uzaylar)
$X$ ayrılabilir ve refleksif bir uzay olsun. O zaman $X^*$ ayrılabilirdir.
:::

::: proof
$X^{**} = J(X)$ ikinci duali $X$'e izometriktir, dolayısıyla ayrılabilirdir. $X^*$ normlu uzayına uygulanan @prop:hahn-dual-separable gereğince $X^*$ uzayı ayrılabilirdir.
:::

::: lean lem:refl-separable
:::

::: theorem thm:refl-not-reflexive (Refleksif olmayan dört uzay)
$c_0$, $\ell^1$, $L^1[0, 1]$ ve $C[0, 1]$ uzayları, bilinen normlarıyla, refleksif değildir.
:::

::: proof
$c_0$ için bu, @prop:refl-c0-bidual önermesidir. Öteki üç uzay ayrılabilirdir. $\ell^1$ içinde rasyonel terimli sonlu diziler yoğundur. $L^1[0, 1]$ içinde, @thm:lsp-dense gereğince, değerleri rasyonel ve uçları rasyonel olan basamak fonksiyonları yoğundur. $C[0, 1]$ içinde, Weierstrass teoremi (@thm:sw-weierstrass) gereğince, rasyonel katsayılı polinomlar yoğundur. @lem:refl-separable gereğince duallerinin ayrılabilir olmadığını göstermek yeter.

@thm:refl-l1-dual gereğince $\ell^1$'in duali $\ell^\infty$ ve $L^1[0, 1]$'in duali $L^\infty[0, 1]$'dir. @prop:bsp-ellinfty-nonseparable gereğince ikisi de ayrılabilir değildir.

$C[0, 1]$ üzerinde $\operatorname{ev}_t(u) = u(t)$ olsun. $s \ne t$ için $\lVert u \rVert_\infty = 1$, $u(s) = 1$ ve $u(t) = -1$ olan sürekli bir $u$ vardır, dolayısıyla $\lVert \operatorname{ev}_s - \operatorname{ev}_t \rVert = 2$ olur. $\operatorname{ev}_t$ merkezli $1$ yarıçaplı açık yuvarlar ayrıktır ve bunlardan sayılamaz çoklukta vardır. Yoğun bir küme bunların her biriyle kesişir, dolayısıyla sayılabilir değildir.
:::

::: lean thm:refl-not-reflexive
:::

$\ell^\infty$ uzayı da refleksif değildir. Kısım 6.6 bunu, $L^\infty[0, 1]$ ile birlikte, bir uzayın ancak ve ancak duali refleksif ise refleksif olduğunu söyleyen teoremden ispatlar.

## James uzayı

James, ikinci dualine izometrik olan ve yine de refleksif olmayan bir Banach uzayı kurdu [@james1951]. [@albiackalton2016] kaynağındaki biçimiyle bu uzay, aşağıdaki normu sonlu olan, sıfır limitli $x$ dizilerinden oluşur:
$$ \lVert x \rVert = \sup \Big( \sum_{i=1}^{n-1} (x_{k_i} - x_{k_{i+1}})^2 \Big)^{1/2} , $$
burada supremum bütün $n \ge 2$ ve $k_1 < k_2 < \dots < k_n$ üzerinden alınır. James zinciri bir kareyle daha, $(x_{k_n} - x_{k_1})^2$ ile kapattı ve bu, denk bir norm verir. İki normun her biriyle $J$, uzayı ikinci dualin koboyutu $1$ olan bir alt uzayı üzerine gönderir, dolayısıyla uzay refleksif değildir. James'in normu için $J$ değil, başka bir dönüşüm ikinci dual üzerine bir izometridir. @exr:refl-james1951 bu uzayı inceler.

::: check chk:refl-reflexive
1. $c_{00}$, sup normlu sonlu diziler uzayı olsun. Kanonik gömmesi örten midir?
2. @prop:refl-c0-bidual önermesinde hangi $b \in \ell^\infty$, $\varphi_a \mapsto a_1 + a_2$ fonksiyonelini verir? Bu, bir $x \in c_0$ için $J x$ midir?
3. Yakınsak dizilerin $c$ uzayı ayrılabilirdir. @lem:refl-separable, $c$'nin refleksif olup olmadığına karar verir mi?
:::
