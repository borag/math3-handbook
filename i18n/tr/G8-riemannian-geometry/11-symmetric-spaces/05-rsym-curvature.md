---
title: "Parantezlerle eğrilik"
source: content/G8-riemannian-geometry/11-symmetric-spaces/05-rsym-curvature.md
source_hash: "425a2ad8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $(G, K)$ bir simetrik çifttir ve $M = G/K$'nin, $G$'nin koruduğu bir metriği vardır. $T_oM$'yi $\mathfrak{p}$ ile özdeşliyoruz. Her $X \in \mathfrak{g}$, $M$'nin $X^*_x = \frac{d}{dt}|_{t = 0} \exp(tX)x$ olan $X^*$ Killing alanını verir. $X^*_o$ değeri $X$'in $\mathfrak{p}$'deki bileşenidir. $X^*$ alanı, $X$'in $G$ üzerindeki sağ değişmez alanıyla $\pi$-ilişkilidir. Demek ki bu alanlar parantezi ters çevirir: $[X^*, Y^*] = -[X, Y]^*$ (@exr:lgp-right-invariant). $Z \mapsto [X, Z]$ dönüşümü için $\operatorname{ad} X$ yazıyoruz. O zaman $\mathrm{Ad}(\exp tX) = e^{t \operatorname{ad} X}$'tir, çünkü $\mathrm{Ad}(\exp tX)$'in $t = 0$'daki türevi $\operatorname{ad} X$'tir (sol değişmez alanlar için @prop:vff-lie-derivative).

::: theorem thm:rsym-curvature (Jeodezikler ve eğrilik)
$X, Y, Z \in \mathfrak{p}$ olsun.

1. $X \ne 0$ ise $\gamma(t) = \exp(tX)o$ bir jeodeziktir ve $\exp(tX)$, $M$ üzerinde $\gamma$ boyunca $\tau_t$ transveksiyonu olarak etki eder.
2. $o$ noktasında
$$ R(X, Y)Z = -[[X, Y], Z] . $$ {#eq:rsym-curvature}
:::

Formül, $G$'nin koruduğu bütün metrikler için aynıdır. Yalnızca, ortonormal $X, Y$ için $K(X, Y) = -\langle [[X, Y], Y], X \rangle$ metriğe bağlıdır.

::: proof
*Madde 1.* $s_o(\exp(tX)x) = \exp(-tX)s_o(x)$'tir, dolayısıyla $s_o$, $X^*$ alanını $-X^*$'a götürür. $\nabla$'yı korur ve $o$'da $-1$'dir. Demek ki $v \in T_oM$ için $\nabla_v X^*$ vektörü $\nabla_{-v}(-X^*) = \nabla_v X^*$'a, ayrıca $-\nabla_v X^*$'a gider. Dolayısıyla $X \in \mathfrak{p}$ için $o$'da $\nabla X^* = 0$'dır. $c$, $c'(0) = X$ olan jeodezik ve $X'$, $c$ boyunca transveksiyonların hız alanı olsun. $X^*$ ve $X'$'nün ikisi de, $o$'da değeri $X$ ve türevi $0$ olan Killing alanlarıdır (@prop:rsym-transvection). $o$'dan çıkan her jeodezik boyunca, $o$'daki verileri aynı olan Jacobi alanlarıdırlar (@prop:jac-killing). Demek ki $X^* = X'$'dür ve akışlar uyuşur: $M$ üzerinde $\exp(tX) = \tau_t$'dir. Özel olarak $\exp(tX)o = \tau_t(o) = c(t)$'dir.

*Madde 2.* $W$, $o$'nun yakınında bir vektör alanı ve $X \in \mathfrak{p}$ olsun. $\nabla$'nın burulması olmadığından ve $o$'da $\nabla X^* = 0$ olduğundan orada $\nabla_{X^*}W = [X^*, W]$'dir. $Y^*$'ın akışı $\nabla$'yı korur, dolayısıyla @prop:vff-lie-derivative gereğince bütün $V, W$ alanları için $[Y^*, \nabla_V W] = \nabla_{[Y^*, V]}W + \nabla_V [Y^*, W]$'dir. İkisini de, $[X^*, Y^*] = \nabla_{X^*}Y^* - \nabla_{Y^*}X^* = 0$ olan $o$'da kullanıyoruz:
$$ \nabla_{X^*} \nabla_{Y^*} Z^* = [X^*, \nabla_{Y^*} Z^*] = \nabla_{[X^*, Y^*]}Z^* + \nabla_{Y^*}[X^*, Z^*] = [Y^*, [X^*, Z^*]] . $$
Parantezlerin iki işaret değişimi birbirini götürür, dolayısıyla bu $[Y, [X, Z]]^*$'dır. $X$ ile $Y$'nin yerini değiştirin ve çıkarın. $\nabla_{[X^*, Y^*]}Z^*$ terimi $o$'da $0$'dır, dolayısıyla
$$ R(X, Y)Z = [Y, [X, Z]] - [X, [Y, Z]] = -[[X, Y], Z] $$
eşitliği Jacobi özdeşliği gereğince geçerlidir. @eq:rsym-brackets gereğince bu, $\mathfrak{p}$'nin içindedir.
:::

::: example ex:rsym-signs ($S^2$ ve $\mathbb{H}^2$ üzerinde işaret)
$E_1, E_2, E_3$, $\mathfrak{so}(3)$'ün, $[E_1, E_2] = E_3$ ve bunun devirli biçimleri geçerli olan tabanı olsun. Bir noktanın, Lie cebiri $\mathbb{R}E_3$ olan sabitleyeni için $\mathfrak{p} = \mathbb{R}E_1 + \mathbb{R}E_2$'dir. Birim küre için $E_1, E_2$ ortonormaldir ve $R(E_1, E_2)E_2 = -[E_3, E_2] = E_1$'dir, dolayısıyla $K(E_1, E_2) = 1$'dir. $\mathbb{H}^2$ için $\mathrm{SL}(2, \mathbb{R})$, $K = \mathrm{SO}(2)$ ve $o = i$ ile üst yarı düzlem üzerinde etki etsin. Burada $\sigma(g) = (g^{\mathsf{T}})^{-1}$'dir, dolayısıyla $\mathfrak{p}$, izi $0$ olan simetrik matrislerden oluşur. $X = \frac{1}{2}\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve $Y = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olsun. $\exp(tX)i = e^t i$ eğrisinin hızı $1$'dir ve $X, Y$ ortonormaldir. $[X, Y] = \frac{1}{2}\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ ve $[[X, Y], Y] = X$ elde ederiz. Demek ki $R(X, Y)Y = -X$ ve $K(X, Y) = -1$'dir.
:::

::: example ex:rsym-group-curvature (Yine gruplar)
@ex:rsym-group-pair örneğinde $\mathfrak{p}$'nin $(X, -X)$ elemanı, $U$'nun $1$'deki $x = 2X$ teğet vektörüdür. Böyle üç eleman için $-[[(X, -X), (Y, -Y)], (Z, -Z)]$, $W = -[[X, Y], Z]$ ile $(W, -W)$'dir. $x, y, z$ cinsinden bu
$$ R(x, y)z = -\tfrac{1}{4}[[x, y], z] , \qquad \langle R(x, y)y, x \rangle = \tfrac{1}{4}|[x, y]|^2 , $$
yani @exr:lcc-lie-group alıştırmasının formülüdür.
:::

## Tamamen jeodezik alt uzaylar

$\mathfrak{p}$'nin hangi alt uzayları tamamen jeodezik bir altmanifolda teğettir?

::: definition def:rsym-triple (Lie üçlü sistemi)
Bir $\mathfrak{s} \subseteq \mathfrak{p}$ alt uzayına, bütün $X, Y, Z \in \mathfrak{s}$ için $[[X, Y], Z] \in \mathfrak{s}$ ise **Lie üçlü sistemi** (Lie triple system) denir.
:::

::: proposition prop:rsym-triple (Tamamen jeodezik altmanifoldlar)
1. $N \subseteq M$, $o \in N$ olan tamamen jeodezik bir altmanifold ise $T_oN$ bir Lie üçlü sistemidir.
2. $\mathfrak{s}$ bir Lie üçlü sistemi olsun ve $\exp_o$, $B_\rho(0)$'dan bir normal yuvar üzerine bir difeomorfizma olsun. O zaman $S = \exp_o(\mathfrak{s} \cap B_\rho(0))$, $T_oS = \mathfrak{s}$ olan tamamen jeodezik bir altmanifolddur.
:::

::: proof
*Madde 1.* $\mathrm{II} = 0$ ise @eq:rcur-codazzi, $X, Y, Z \in T_oN$ için $R(X, Y)Z$'nin $N$'ye teğet olduğunu gösterir.

*Madde 2.* $\mathfrak{h} = \mathfrak{s} + [\mathfrak{s}, \mathfrak{s}]$ olsun. Jacobi özdeşliği gereğince $[[\mathfrak{s}, \mathfrak{s}], [\mathfrak{s}, \mathfrak{s}]] \subseteq [\mathfrak{s}, \mathfrak{s}]$'dir, dolayısıyla $\mathfrak{h}$ bir Lie alt cebiridir. $X \in \mathfrak{s}$ ve $a = \exp X$ ile $x = ao \in S$ olsun.

*$T_xS = da(\mathfrak{s})$.* @prop:jac-dexp gereğince $T_xS$'nin vektörleri, $\exp(tX)o$ boyunca $J(0) = 0$ ve $J'(0) \in \mathfrak{s}$ olan $J$ Jacobi alanları için $J(1)$'lerdir. $j(t) \in \mathfrak{p}$ ile $J(t) = d(\exp tX)j(t)$ yazın. $\exp tX$'in türevi paralel taşımadır ve $R$'yi korur. Demek ki $j'' = -R(j, X)X = [[j, X], X]$'tir. Bu denklem $\mathfrak{s}$'yi kendisine götürür, dolayısıyla $j$, $\mathfrak{s}$'de kalır. Boyutlar eşittir.

*Teğet alanlar.* $Z \in \mathfrak{h}$ olsun. O zaman $Z^*_x = da\big((\mathrm{Ad}(a^{-1})Z)^*_o\big)$ ve $\mathrm{Ad}(a^{-1})Z = e^{-\operatorname{ad} X}Z \in \mathfrak{h}$'dir. $[\mathfrak{s}, \mathfrak{s}] \subseteq \mathfrak{k}$ olduğundan $\mathfrak{h}$'nin bir elemanının $\mathfrak{p}$'deki bileşeni $\mathfrak{s}$'nin içindedir. Demek ki $Z^*$, $S$'nin her $x$ noktasında $S$'ye teğettir.

*Jeodezikler.* $M$'nin, $x$'te $S$'ye teğet olan bir jeodeziği, $Y \in \mathfrak{s}$ ile $a\exp(tY)o = \exp(t \, \mathrm{Ad}(a)Y)x$'tir. Bu, $(\mathrm{Ad}(a)Y)^*$'ın $x$'ten geçen integral eğrisidir. Bu alan $S$'ye teğettir, dolayısıyla jeodezik küçük $|t|$ için $S$'de kalır. Demek ki $S$ tamamen jeodeziktir.
:::

$o$'dan $\mathfrak{s}$'nin yönlerinde çıkan bütün jeodeziklerin birleşimi $M$'nin kapalı bir alt kümesi olmak zorunda değildir. $\mathbb{R}^2/\mathbb{Z}^2$ düz simidinde $\mathfrak{p} = \mathbb{R}^2$ içindeki her doğru bir Lie üçlü sistemidir ve eğimi irrasyonel olan bir doğru yoğundur.

::: check chk:rsym-curvature
1. $\mathfrak{p}$ üzerindeki metrik $c > 0$ ile çarpılıyor. $R(X, Y)Z$'ye ve $K$'ye ne olur?
2. $\mathfrak{p}$ bir Lie cebiri midir? Bir Lie üçlü sistemi ne zaman bir Lie alt cebiridir?
3. $\mathbb{C}P^2$ için $\mathfrak{p}$'de, Lie üçlü sistemi olmayan bir düzlem bulun. @eq:rcur-cpn formülünü kullanın.
:::
