---
title: "İkinci dual"
source: content/N7-functional-analysis/04-hahn-banach/04-hahn-bidual.md
source_hash: "4a402d8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X^*$ duali bir Banach uzayıdır (@prop:bop-dual-complete), dolayısıyla onun da bir duali vardır. $X$'in her vektörü, değerlendirme yoluyla $X^*$ üzerinde bir fonksiyonel verir. A2 bunu, ikinci duale değerlendirme dönüşümüyle (@def:dual-evaluation-map), bütün doğrusal fonksiyonellerin dual uzayı için yaptı. Bir normlu uzay için sınırlı fonksiyonelleri kullanırız.

::: definition def:hahn-bidual (İkinci dual ve kanonik gömme)
$X$ bir normlu uzay olsun. $X$'in dualinin $X^{**} = (X^*)^*$ dualine $X$'in **ikinci dual**i (bidual) denir. Aşağıdaki $J \colon X \to X^{**}$ dönüşümüne $X$'ten $X^{**}$ içine **kanonik gömme** (canonical embedding) denir:
$$ (J x)(f) = f(x) \qquad \text{şu fonksiyonellerin her biri için: } f \in X^* . $$
:::

::: lean def:hahn-bidual
:::

## Gömme normu korur

::: proposition prop:hahn-bidual-isometry (Kanonik gömme bir izometridir)
$X$ bir normlu uzay olsun. $J$ dönüşümü doğrusaldır ve her $x \in X$ için $\lVert J x \rVert = \lVert x \rVert$ olur. Demek ki $J$ birebirdir ve $X$'ten, $X^{**}$'ın $J(X)$ alt uzayı üzerine bir izometrik izomorfizmadır. $X$ bir Banach uzayı ise $J(X)$, $X^{**}$ içinde kapalıdır.
:::

::: proof
Sabit bir $x$ için $f \mapsto f(x)$ dönüşümü $X^*$ üzerinde doğrusaldır ve $|f(x)| \le \lVert f \rVert \lVert x \rVert$ olur. Demek ki $J x \in X^{**}$ ve $\lVert J x \rVert \le \lVert x \rVert$ olur. Her $f$ doğrusal olduğundan $J$ dönüşümü doğrusaldır. @cor:hahn-separates-points gereğince şu geçerlidir:
$$ \lVert x \rVert = \max \{ |f(x)| : \lVert f \rVert \le 1 \} = \lVert J x \rVert . $$
$X$ tam ise, $J$ uzaklıkları koruduğundan, $J(X)$ de tamdır. Bir metrik uzayın tam bir alt uzayı kapalıdır.
:::

::: lean prop:hahn-bidual-isometry
:::

## Gömme örten midir?

Doğrusal cebirde $V \to V^{**}$ değerlendirme dönüşümü, ancak ve ancak $V$'nin boyutu sonlu ise örtendir (@prop:dual-double-dual-infinite). Bir normlu uzayın kanonik gömmesi başka türlü davranır, çünkü $X^*$ yalnızca sınırlı fonksiyonelleri içerir. Sonlu boyutlu her uzay için ve ayrıca sonsuz boyutlu bazı uzaylar için örtendir.

$1 < p < \infty$ ve $1/p + 1/q = 1$ olsun. @thm:bop-dual-ellp gereğince $\ell^p$ üzerindeki her fonksiyonel, tek bir $b \in \ell^q$ için $\varphi_b(x) = \sum_k b_k x_k$'dir ve $\lVert \varphi_b \rVert = \lVert b \rVert_q$ olur. $\Phi \in (\ell^p)^{**}$ olsun. O zaman $b \mapsto \Phi(\varphi_b)$, $\ell^q$ üzerinde sınırlı bir fonksiyoneldir. $p$ ile $q$'nun yerleri değiştirilmiş aynı teorem gereğince öyle bir $a \in \ell^p$ vardır ki her $b \in \ell^q$ için $\Phi(\varphi_b) = \sum_k a_k b_k$ olur. Sağ taraf $\varphi_b(a) = (J a)(\varphi_b)$'dir. Demek ki $\Phi = J a$ olur ve $J$, $\ell^p$ için örtendir.

::: example ex:hahn-bidual-c0 ($c_0$ uzayının ikinci duali)
Bölüm 3 gereğince $a \mapsto \varphi_a$ yoluyla $c_0^* = \ell^1$ ve $(\ell^1)^* = \ell^\infty$ olur (@thm:bop-dual-ell1). Demek ki her $\Phi \in c_0^{**}$, tek bir $b \in \ell^\infty$ ile, $\Phi(\varphi_a) = \sum_k a_k b_k$ ve $b_k = \Phi(\varphi_{e_k})$ olacak biçimde verilir. $x \in c_0$ için $J x$ fonksiyonelinde $(J x)(\varphi_{e_k}) = x_k$ olur, dolayısıyla $J x$, $b = x$ ile verilir. Buradan $J(c_0)$'ın, $\ell^\infty = c_0^{**}$'ın $c_0$ alt uzayı, yani kapalı bir has alt uzay olduğu çıkar. Örneğin $\Phi(\varphi_a) = \sum_k a_k$, $b = \mathbf{1}$ ile verilir ve hiçbir $x \in c_0$ için $J x$ değildir.
:::

$J$'nin örten olduğu bir normlu uzaya refleksif denir. Bölüm 6 refleksif uzayları inceler. $1 < p < \infty$ için $\ell^p$ uzayları refleksiftir ve @ex:hahn-bidual-c0 örneği, $c_0$'ın refleksif olmadığını gösterir.

## Tamlama

Bölüm 1, her normlu uzayın bir tamlaması olduğunu belirtti (@thm:bsp-completion) ve Cauchy dizileriyle kuruluşu @exr:bsp-completion-proof alıştırmasına bıraktı. İkinci dual, tamlamanın daha kısa bir kuruluşunu verir.

$X$ bir normlu uzay olsun. $X^{**}$ ikinci duali $X^*$'ın dualidir, dolayısıyla @prop:bop-dual-complete gereğince bir Banach uzayıdır. $\widehat{X}$, $J(X)$'in $X^{**}$ içindeki kapanışı olsun. O zaman $\widehat{X}$ bir Banach uzayının kapalı bir alt uzayıdır, dolayısıyla bir Banach uzayıdır. $J \colon X \to \widehat{X}$ dönüşümü @prop:hahn-bidual-isometry gereğince normu korur ve $J(X)$, tanımı gereği $\widehat{X}$ içinde yoğundur. Demek ki $(\widehat{X}, J)$, @thm:bsp-completion teoreminin anlamında $X$'in bir tamlamasıdır. O teoremin teklik kısmı bunun, izometrik izomorfizma farkıyla, Cauchy dizileriyle elde edilen tamlamayla aynı olduğunu gösterir.

Örneğin $X$, sup normlu $c_{00}$ olsun. @sec:bop-dual kısmı gereğince duali $\ell^1$'dir, dolayısıyla $X^{**} = \ell^\infty$ olur. @ex:hahn-bidual-c0 örneğindeki gibi $J(c_{00})$, $\ell^\infty$ içindeki $c_{00}$'dır. Bunun $\ell^\infty$ içindeki kapanışı, $c_{00}$'ın tamlaması olan $c_0$'dır.

::: check chk:hahn-bidual
1. $X$, $\lVert \cdot \rVert_1$ normlu $\mathbb{R}^2$ olsun. $\langle a, x \rangle$ eşleşmesiyle, $X^*$'ı $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^2$ ile, $X^{**}$'ı $\lVert \cdot \rVert_1$ normlu $\mathbb{R}^2$ ile özdeşleştirin. Bu koordinatlarda $J$ nedir?
2. @ex:hahn-bidual-c0 örneğinde $b_k = k/(k + 1)$ ile hangi $\Phi \in c_0^{**}$ verilir? Bunun hiçbir $x \in c_0$ için $J x$ olmadığını gösterin.
3. $J(X)$'in, ancak ve ancak $X$ tam ise $X^{**}$ içinde kapalı olduğunu gösterin.
:::
