---
title: Temel özdeşlik
source: content/N15-several-complex-variables/05-l2-estimates/06-dbar-identity.md
source_hash: "18a7705f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek değişkende her şey @lem:dbar-identity-one lemmasından geldi. $n$ değişkende $(0, 1)$-formlar için özdeşliğin bir terimi daha vardır: $\bar\partial f$'nin normu.

$\Omega \subseteq \mathbb{C}^n$ açık ve $\varphi \in C^\infty(\Omega)$ gerçek olsun. $\varphi_{j \bar k} = \partial_j \bar\partial_k \varphi$ ve bir $v$ fonksiyonu için şunu yazıyoruz:
$$ \delta_j v = e^{\varphi} \, \partial_j (e^{-\varphi} v) = \partial_j v - (\partial_j \varphi) \, v . $$ {#eq:dbar-delta}
$v, w \in C^1(\Omega)$ ise ve biri kompakt destekliyse $\bar\partial_j (\bar v w e^{-\varphi})$'nin de $\partial_j (\bar v w e^{-\varphi})$'nin de integrali 0'dır. Çarpım kuralı gereğince şu geçerlidir:
$$ (v, \bar\partial_j w)_\varphi = - (\delta_j v, w)_\varphi , \qquad (v, \delta_j w)_\varphi = - (\bar\partial_j v, w)_\varphi , $$ {#eq:dbar-parts}
ve $\delta_j = \partial_j - \partial_j \varphi$ olduğundan $C^2$ sınıfından fonksiyonlar için şu geçerlidir:
$$ \delta_j \bar\partial_k - \bar\partial_k \delta_j = \varphi_{j \bar k} . $$ {#eq:dbar-commutator-n}

## Özdeşlik

::: proposition prop:dbar-identity (Temel özdeşlik) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık, $\varphi \in C^\infty(\Omega)$ gerçek olsun ve $f = \sum f_j \, d\bar z_j$'nin katsayıları $C^2(\Omega)$'da ve kompakt destekli olsun. @eq:dbar-delta içindeki $\delta_j$ ile şu geçerlidir:
$$ \int_\Omega \Big\lvert \sum_{j=1}^n \delta_j f_j \Big\rvert^2 e^{-\varphi} \, d\lambda + \int_\Omega \lvert \bar\partial f \rvert^2 e^{-\varphi} \, d\lambda = \sum_{j,k=1}^n \int_\Omega \lvert \bar\partial_k f_j \rvert^2 e^{-\varphi} \, d\lambda + \int_\Omega \sum_{j,k=1}^n \varphi_{j \bar k} \, f_j \bar f_k \, e^{-\varphi} \, d\lambda . $$ {#eq:dbar-identity}
:::

Bu, **$\bar\partial$-kompleksi için temel özdeşlik**tir (basic identity for the $\bar\partial$-complex). Burada $\lvert \bar\partial f \rvert^2$, @eq:dbar-pointwise içindeki gibi, $j < k$ üzerinden toplamdır. Son integrand, ağırlıkla çarpılmış $L_\varphi(z; f(z))$ Levi formudur. @fig:dbar-identity dört terimi gösteriyor.

::: figure fig:dbar-identity {fig=n15-dbar-identity width=0.9}
Temel özdeşliğin dört terimi, aynı uzunlukta iki çubuk olarak. $\bar\partial f = 0$ ise üst çubuğun birinci parçası, en az Levi formlu parça kadardır.
:::

::: proof
*Birinci terim.* @eq:dbar-parts gereğince, önce soldaki formülle, sonra @eq:dbar-commutator-n ve sağdaki formülle, şu geçerlidir:
$$ (\delta_k f_k, \delta_j f_j)_\varphi = - (f_k, \bar\partial_k \delta_j f_j)_\varphi = - (f_k, \delta_j \bar\partial_k f_j)_\varphi + (f_k, \varphi_{j \bar k} \, f_j)_\varphi = (\bar\partial_j f_k, \bar\partial_k f_j)_\varphi + (f_k, \varphi_{j \bar k} \, f_j)_\varphi . $$
$j$ ve $k$ üzerinden toplarız:
$$ \Big\lVert \sum_{j=1}^n \delta_j f_j \Big\rVert_\varphi^2 = \sum_{j,k=1}^n (\bar\partial_j f_k, \bar\partial_k f_j)_\varphi + \int_\Omega \sum_{j,k=1}^n \varphi_{j \bar k} \, f_j \bar f_k \, e^{-\varphi} \, d\lambda . $$ {#eq:dbar-first-term}

*İkinci terim.* $\lvert \bar\partial_j f_k - \bar\partial_k f_j \rvert^2$ karesi, $j$ ile $k$'nin yerini değiştirirsek değişmez ve $j = k$ için 0'dır. Demek ki $j < k$ üzerinden toplam, bütün çiftler üzerinden toplamın yarısıdır:
$$ \lvert \bar\partial f \rvert^2 = \frac12 \sum_{j,k=1}^n \lvert \bar\partial_j f_k - \bar\partial_k f_j \rvert^2 = \sum_{j,k=1}^n \lvert \bar\partial_k f_j \rvert^2 - \sum_{j,k=1}^n \overline{\bar\partial_j f_k} \; \bar\partial_k f_j . $$ {#eq:dbar-half-sum}
Son adımda $\lvert \bar\partial_j f_k \rvert^2$ ve $\lvert \bar\partial_k f_j \rvert^2$ karelerinin ikisi de aynı toplamı verir. $j$ ile $k$'nin yerini değiştirince görüldüğü gibi, iki karışık terim de aynı toplamı verir. @eq:dbar-half-sum eşitliğinin ağırlıkla integralini alır ve @eq:dbar-first-term eşitliğine ekleriz. Karışık toplamlar birbirini götürür.
:::

::: example ex:dbar-identity-two ($\mathbb{C}^2$ üzerinde bir form için iki taraf)
$n = 2$, $\varphi = \lvert z \rvert^2$ ve $a, b \in \mathbb{C}$ ile $f = a \bar z_2 \, d\bar z_1 + b \bar z_1 \, d\bar z_2$ olsun. Form kompakt destekli değildir, ama ağırlık nedeniyle sonsuzda sınır terimi yoktur. $\int \lvert z_j \rvert^2 e^{-\lvert z \rvert^2} d\lambda = \int \lvert z_1 z_2 \rvert^2 e^{-\lvert z \rvert^2} d\lambda = \pi^2$ eşitliğini kullanıyoruz.

$\delta_1(\bar z_2) = - \bar z_1 \bar z_2$ ve $\delta_2(\bar z_1) = - \bar z_1 \bar z_2$'dir. Demek ki birinci terim $\lvert a + b \rvert^2 \pi^2$'dir. Sonra $\bar\partial f = (b - a) \, d\bar z_1 \wedge d\bar z_2$'dir ve ikinci terim $\lvert a - b \rvert^2 \pi^2$'dir. Sağda $\bar\partial_2 f_1 = a$ ve $\bar\partial_1 f_2 = b$ türevleri $(\lvert a \rvert^2 + \lvert b \rvert^2) \pi^2$ verir. Levi formu $\lvert f \rvert^2$'dir ve yine aynı sayıyı verir. Demek ki özdeşlik, paralelkenar yasasıdır:
$$ \lvert a + b \rvert^2 + \lvert a - b \rvert^2 = 2 \lvert a \rvert^2 + 2 \lvert b \rvert^2 . $$
$a = 2$ ve $b = i$ için dört terimin hepsi $5 \pi^2$'dir. $a = b$ için form kapalıdır ve birinci terim sonuncunun iki katıdır.
:::

## Üç ağırlıkla kestirim

$T^* f$ ve $S f$'nin @eq:dbar-three-weights ağırlıklarıyla normları için kestirime ihtiyacımız var. O zaman $\psi$ fonksiyonu birinci türevleriyle devreye girer. $\lvert \partial \psi \rvert^2 = \sum_j \lvert \partial_j \psi \rvert^2$ olsun.

::: corollary cor:dbar-estimate (Temel kestirim) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $\varphi \in C^\infty(\Omega)$ gerçek olsun. $\eta_\nu$ ve $\psi$, @lem:dbar-cutoffs içindeki gibi olsun, $T$ ve $S$, $q = 1$ ve $\varphi_1 = \varphi - 2\psi$, $\varphi_2 = \varphi - \psi$, $\varphi_3 = \varphi$ ağırlıkları için olan operatörler olsun ve $\varepsilon > 0$ olsun.

1. Katsayıları $C^\infty_c(\Omega)$'da olan her $f$ $(0, 1)$-formu için şu geçerlidir:
$$ \int_\Omega \sum_{j,k=1}^n \varphi_{j \bar k} \, f_j \bar f_k \, e^{-\varphi} \, d\lambda \le (1 + \varepsilon) \, \lVert T^* f \rVert_{\varphi_1}^2 + \lVert S f \rVert_{\varphi_3}^2 + \Big( 1 + \frac1\varepsilon \Big) \int_\Omega \lvert f \rvert^2 \lvert \partial \psi \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:dbar-estimate}
2. $A(z; w) = \sum_{j,k} \varphi_{j \bar k}(z) \, w_j \bar w_k - (1 + \frac1\varepsilon) \, \lvert \partial \psi(z) \rvert^2 \, \lvert w \rvert^2$ olsun ve bütün $z \in \Omega$ ve $w \in \mathbb{C}^n$ için $A(z; w) \ge 0$ olduğunu varsayalım. O zaman her $f \in \operatorname{dom} T^* \cap \operatorname{dom} S$ için şu geçerlidir:
$$ \int_\Omega A(z; f(z)) \, e^{-\varphi} \, d\lambda \le (1 + \varepsilon) \, \lVert T^* f \rVert_{\varphi_1}^2 + \lVert S f \rVert_{\varphi_3}^2 . $$ {#eq:dbar-estimate-all}
:::

::: proof
Madde 1. $e^{-\varphi_2} = e^{\psi} e^{-\varphi}$ ve $e^{\varphi_1} = e^{-2\psi} e^{\varphi}$ ile @eq:dbar-adjoint-formula gereğince şu geçerlidir:
$$ T^* f = - e^{\varphi - 2 \psi} \sum_{j=1}^n \partial_j \big( e^{\psi} e^{-\varphi} f_j \big) = - e^{-\psi} \sum_{j=1}^n \big( \delta_j f_j + (\partial_j \psi) \, f_j \big) . $$ {#eq:dbar-adjoint-psi}
Demek ki $\sum \delta_j f_j = - e^{\psi} \, T^* f - \sum (\partial_j \psi) \, f_j$'dir. $\lvert x + y \rvert^2 \le (1 + \varepsilon) \lvert x \rvert^2 + (1 + \frac1\varepsilon) \lvert y \rvert^2$ ve Cauchy-Schwarz eşitsizliği gereğince
$$ \Big\lvert \sum_{j=1}^n \delta_j f_j \Big\rvert^2 e^{-\varphi} \le (1 + \varepsilon) \, \lvert T^* f \rvert^2 e^{2 \psi - \varphi} + \Big( 1 + \frac1\varepsilon \Big) \lvert \partial \psi \rvert^2 \lvert f \rvert^2 e^{-\varphi} , $$
olur ve $e^{2 \psi - \varphi} = e^{-\varphi_1}$'dir. İntegral alır, @prop:dbar-identity önermesini kullanır ve $\lvert \bar\partial_k f_j \rvert^2$ içeren terimi atarız.

Madde 2. Kompakt destekli pürüzsüz $f$ için bu, 1. maddedir. $f \in \operatorname{dom} T^* \cap \operatorname{dom} S$ için @prop:dbar-density içindeki $g_i$ formlarını alalım. @thm:lsp-riesz-fischer gereğince bir alt dizi hemen her yerde $f$'ye yakınsar ve o zaman $A(z; g_i(z)) \to A(z; f(z))$ olur. Bu fonksiyonlar $\ge 0$'dır, dolayısıyla Fatou lemması, @thm:mct-fatou, gereğince $f$ için sol taraf, en çok $g_i$'ler için olan sol tarafların alt limitidir. Sağ taraflar @eq:dbar-graph-norm gereğince yakınsar.
:::

Genel bir $f$ için @eq:dbar-estimate içindeki son integral sonsuz olabilir; bu yüzden 2. maddede bu terim sol taraftadır. Hörmander teoreminin ispatında $\varphi$'yi sınırın yakınında, $A \ge 0$ olacak kadar dışbükey yapacağız. Sözde dışbükeylik orada devreye girer.

::: check chk:dbar-identity
1. @eq:dbar-identity eşitliğini $n = 1$ için yazın ve @lem:dbar-identity-one ile karşılaştırın.
2. $\varphi = 0$ olsun ve $f$, $\bar\partial f = 0$ ve $\sum \partial_j f_j = 0$ olan, kompakt destekli pürüzsüz bir form olsun. Özdeşlikten ne çıkar?
3. @eq:dbar-adjoint-psi içinde $\psi = 0$ olsun. $T^* f$ için hangi formülü elde ederiz ve o zaman $\varepsilon \to 0$ için @eq:dbar-estimate nedir?
:::
