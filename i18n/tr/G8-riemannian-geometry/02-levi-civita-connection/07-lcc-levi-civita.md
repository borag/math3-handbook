---
title: "Levi-Civita teoremi"
source: content/G8-riemannian-geometry/02-levi-civita-connection/07-lcc-levi-civita.md
source_hash: "57eda2b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teğet demet üzerinde bir koşul daha vardır, çünkü vektör alanlarının parantezleri vardır.

## Burulma

::: definition def:lcc-torsion (Burulma)
$TM$ üzerindeki bir $\nabla$ için **koneksiyonun burulması** (torsion of a connection) şudur:
$$ T(X, Y) = \nabla_X Y - \nabla_Y X - [X, Y] . $$ {#eq:lcc-torsion}
$T = 0$ ise koneksiyon burulmasızdır.
:::

$T(fX, Y)$'de $Yf$'li iki terim birbirini götürür ve $T$ çarpık simetriktir. Demek ki $T$ bir tensördür. Bir haritada $T(\partial_i, \partial_j) = (\Gamma^k_{ij} - \Gamma^k_{ji}) \partial_k$'dir. Demek ki bir koneksiyon, ancak ve ancak her haritada $\Gamma^k_{ij} = \Gamma^k_{ji}$ ise burulmasızdır. $M$'ye giden bir $f(s, t)$ dönüşümü için bu simetri şunu verir:
$$ D_s \, \partial_t f = D_t \, \partial_s f , $$ {#eq:lcc-symmetry}
çünkü @eq:lcc-along-chart içinde iki taraf da $(\partial_s \partial_t f^k + \Gamma^k_{ij} \, \partial_s f^i \, \partial_t f^j) \partial_k$'dir.

## Her metrik için tek bir koneksiyon

::: theorem thm:lcc-levi-civita (Levi-Civita)
$M$ bir Riemann manifoldu olsun. $TM$ üzerinde metrik ve burulmasız olan tek bir koneksiyon vardır.
:::

Bu, $M$'nin **Levi-Civita koneksiyonu**dur (Levi-Civita connection). İspat, $\langle \nabla_X Y, Z \rangle$ için bir formül bulur ve sonra onu tanım olarak kullanır.

::: proof
Teklik. $\nabla$ iki koşulu da sağlasın. @eq:lcc-metric metrik koşulunu $X \langle Y, Z \rangle$, $Y \langle Z, X \rangle$ ve $Z \langle X, Y \rangle$ için yazın. İlk iki eşitliği toplayın ve üçüncüyü çıkarın. $\nabla_Y X$'in yerine $\nabla_X Y - [X, Y]$ koyun ve $\nabla_Y Z - \nabla_Z Y = [Y, Z]$ ile $\nabla_X Z - \nabla_Z X = -[Z, X]$'i kullanın. Sonuç şudur:
$$ \begin{aligned} 2 \langle \nabla_X Y, Z \rangle = {} & X \langle Y, Z \rangle + Y \langle Z, X \rangle - Z \langle X, Y \rangle \\ & + \langle [X, Y], Z \rangle - \langle [Y, Z], X \rangle + \langle [Z, X], Y \rangle . \end{aligned} $$ {#eq:lcc-koszul}
Sağ taraf $\nabla$'yı içermez ve $\langle \cdot, \cdot \rangle$ dejenere değildir. Demek ki $\nabla_X Y$ belirlenmiştir.

Varlık. $C(X, Y, Z)$, @eq:lcc-koszul eşitliğinin sağ tarafı olsun. Her değişkenine göre toplamsaldır. $Z$'nin yerine $fZ$ konduğunda $(Xf) \langle Y, Z \rangle + (Yf) \langle Z, X \rangle - (Yf) \langle Z, X \rangle - (Xf) \langle Z, Y \rangle$ ek terimleri birbirini götürür. Demek ki $C(X, Y, \cdot)$ fonksiyonlar üzerinde doğrusaldır. Bu bir $1$-formdur ve bütün $Z$'ler için $2 \langle \nabla_X Y, Z \rangle = C(X, Y, Z)$ olan tek bir $\nabla_X Y$ vektör alanı vardır. Kuralları kontrol edelim.

- *$X$'e göre doğrusal.* $fX$ için ek terimler $(Yf) \langle Z, X \rangle - (Zf) \langle X, Y \rangle - (Yf) \langle X, Z \rangle + (Zf) \langle X, Y \rangle = 0$'dır.
- *Çarpım kuralı.* $fY$ için bunlar $(Xf) \langle Y, Z \rangle - (Zf) \langle X, Y \rangle + (Xf) \langle Y, Z \rangle + (Zf) \langle Y, X \rangle = 2 (Xf) \langle Y, Z \rangle$'dir.
- *Burulmasız.* $X$ ile $Y$'nin yeri değiştirildiğinde toplamda yalnızca $\langle [X, Y], Z \rangle$ terimi değişir. Demek ki $C(X, Y, Z) - C(Y, X, Z) = 2 \langle [X, Y], Z \rangle$'dir.
- *Metrik.* $C(X, Y, Z) + C(X, Z, Y)$'de $2 X \langle Y, Z \rangle$ dışındaki bütün terimler birbirini götürür.
:::

@eq:lcc-koszul eşitliğine **Koszul formülü** (Koszul formula) denir.

::: remark rem:lcc-nondegenerate (İspat ne kullandı)
İspat, $\langle \cdot, \cdot \rangle$'nin simetrik ve pürüzsüz olduğunu ve dejenere olmadığını kullandı. $\langle v, v \rangle$'nin pozitif olduğunu kullanmadı. Demek ki teorem, C15'in ele aldığı görelilik teorisindeki gibi, imzası $(n - 1, 1)$ olan bir metrik için de geçerlidir.
:::

## Christoffel sembolleri

@eq:lcc-koszul içinde $X = \partial_i$, $Y = \partial_j$ ve $Z = \partial_l$ koyun. Parantezler sıfırdır ve $(g_{kl})$'nin $(g^{kl})$ ters matrisiyle
$$ \Gamma^k_{ij} = \tfrac{1}{2} \, g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:lcc-christoffel}

::: example ex:lcc-warped (Dönel metrikler)
$g = dr^2 + f(r)^2 d\theta^2$ olsun. Bir katsayının $0$ olmayan biricik türevi $\partial_r g_{\theta\theta} = 2ff'$'dir. Demek ki
$$ \Gamma^r_{\theta\theta} = -f f' , \qquad \Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = \frac{f'}{f} , $$ {#eq:lcc-warped-gamma}
ve öbür semboller $0$'dır. $f = \sin r$ için bu küredir ve $\nabla_{\partial_\theta} \partial_\theta = -\sin r \cos r \, \partial_r$, @eq:lcc-opening ile uyuşur.
:::

::: example ex:lcc-half-plane (Yarı düzlem)
$y > 0$ üzerinde $g = (dx^2 + dy^2)/y^2$ olsun. O zaman $\partial_y g_{xx} = \partial_y g_{yy} = -2/y^3$'tür ve @eq:lcc-christoffel şunu verir:
$$ \Gamma^x_{xy} = \Gamma^x_{yx} = -\frac{1}{y} , \qquad \Gamma^y_{xx} = \frac{1}{y} , \qquad \Gamma^y_{yy} = -\frac{1}{y} . $$ {#eq:lcc-half-plane-gamma}
$V = \partial_y$ vektörünü $(0, b)$'den başlayarak $c(t) = (t, b)$ yatay doğrusu boyunca taşıyın. Denklemler $\dot{V}^x = V^y/b$ ve $\dot{V}^y = -V^x/b$'dir. Demek ki $V(t) = \sin(t/b) \, \partial_x + \cos(t/b) \, \partial_y$'dir. Vektör saat yönünde döner ve açı, yolun hiperbolik uzunluğu olan $t/b$'dir.
:::

## İzometriler ve altmanifoldlar

Kuruluş yalnızca metriği kullanır. Demek ki bir $\varphi \colon M \to N$ izometrisi $M$'nin koneksiyonunu $N$'ninkine gönderir. Aynısı yerel izometriler için de geçerlidir, çünkü koneksiyonlar yereldir. Demek ki yerel izometriler paralel taşımayla değişmelidir.

::: proposition prop:lcc-submanifold (Altmanifoldlar)
$N$, koneksiyonu $\bar{\nabla}$ olan bir Riemann manifoldu ve $M \subseteq N$, indüklenmiş metriğiyle bir altmanifold olsun. O zaman $M$'nin Levi-Civita koneksiyonu $\nabla_X Y = (\bar{\nabla}_X Y)^\top$ teğet bileşenidir.
:::

::: proof
$Y$ alanı, $TN|_M$'nin, yani $TN$'nin içermeyle geri çekmesinin bir kesitidir. @prop:lcc-induced gereğince bu demetin bir $\bar{\nabla}$ koneksiyonu vardır. Demek ki sağ taraf anlamlıdır. @ex:lcc-projection örneğindeki gibi $TM$ üzerinde bir koneksiyondur ve @ex:lcc-subbundle örneğindeki gibi metriktir. Burulma için $X$ ve $Y$'yi $N$'nin bir açık kümesi üzerindeki $\bar{X}$ ve $\bar{Y}$ alanlarına genişletin. O zaman $\bar{\nabla}_{\bar{X}} \bar{Y} - \bar{\nabla}_{\bar{Y}} \bar{X} = [\bar{X}, \bar{Y}]$'dir. $M$'nin noktalarında bu parantez $[X, Y]$'dir ve $M$'ye teğettir. Demek ki teğet bileşenler $T = 0$ verir. @thm:lcc-levi-civita gereğince bu, Levi-Civita koneksiyonudur.
:::

$N = \mathbb{R}^m$ için $\bar{\nabla}$ koneksiyonu alışılmış türevdir. Demek ki izdüşümle koneksiyon Levi-Civita koneksiyonudur. $\mathbb{R}^3$ içindeki bir yüzey için @eq:lcc-christoffel sembolleri, @def:egr-christoffel ile tanımlananlardır.

## Metriğin konform değişimi

$g' = e^{2u} g$ olsun. @eq:lcc-koszul içinde $e^{2u}$ çarpanının türevleri üç ek terim verir ve
$$ \nabla'_X Y = \nabla_X Y + (Xu) Y + (Yu) X - \langle X, Y \rangle \operatorname{grad} u . $$ {#eq:lcc-conformal}
Burada iç çarpım ve gradyan $g$'ye aittir. @exr:lcc-conformal ayrıntıları ister.

::: example ex:lcc-conformal-half-plane (Düz metrikten yarı düzlem)
$y > 0$ üzerinde $g = dx^2 + dy^2$ ve $u = -\log y$ olsun; böylece $g' = (dx^2 + dy^2)/y^2$'dir. O zaman $\nabla_{\partial_i} \partial_j = 0$, $\partial_x u = 0$, $\partial_y u = -1/y$ ve $\operatorname{grad} u = -\frac{1}{y} \partial_y$'dir. Demek ki @eq:lcc-conformal şunu verir:
$$ \nabla'_{\partial_x} \partial_x = \frac{1}{y} \partial_y , \qquad \nabla'_{\partial_x} \partial_y = -\frac{1}{y} \partial_x , \qquad \nabla'_{\partial_y} \partial_y = -\frac{2}{y} \partial_y + \frac{1}{y} \partial_y = -\frac{1}{y} \partial_y . $$
Bunlar @eq:lcc-half-plane-gamma sembolleridir.
:::

::: pitfall pit:lcc-torsion-frame
Bir haritadan gelmeyen bir çatıda burulmanın olmaması, sembollerin simetrik olması demek değildir. Bir ortonormal çatı için $\nabla_{e_i} e_j - \nabla_{e_j} e_i = [e_i, e_j]$'dir ve parantez sıfır olmayabilir. @eq:lcc-christoffel eşitliğini yalnızca koordinat alanları için kullanın.
:::

::: check chk:lcc-levi-civita
1. $\mathbb{R}^3$ üzerinde, $\nabla$ aşikâr koneksiyonu ve vektörel çarpımla $\nabla'_X Y = \nabla_X Y + X \times Y$ koyun. Metrik midir? Burulması nedir?
2. Sabit bir $c > 0$ ile $c^2 g$ metriğine hangi koneksiyon aittir?
3. $dr^2 + r^2 d\theta^2$'nin Christoffel sembollerini @eq:lcc-warped-gamma ile hesaplayın ve Kısım 2.2'nin üçüncü sorusuyla karşılaştırın.
:::
