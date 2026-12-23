---
title: "Koordinatlar"
source: content/G12-lie-groups/02-exponential-map/05-gexp-coordinates.md
source_hash: "8b1a1357"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üstel dönüşüm, $G$'nin çarpıma uyan haritalarını verir. $\mathfrak{g}$'nin bir $E_1, \dots, E_n$ tabanında $(x_1, \dots, x_n)$ sayılarına, $\exp(x_1 E_1 + \dots + x_n E_n)$'nin **birinci tür koordinatlar**ı (coordinates of the first kind) ve $\exp(x_1 E_1) \exp(x_2 E_2) \cdots \exp(x_n E_n)$'nin **ikinci tür koordinatlar**ı (coordinates of the second kind) denir. Genel olarak ikisi de yalnızca $e$'nin yakınında koordinattır.

::: proposition prop:gexp-coordinates (Birinci ve ikinci tür koordinatlar) {lean="none: Mathlib has no exponential map of a Lie group"}
Vektör uzayı olarak $\mathfrak{g} = V_1 \oplus \dots \oplus V_k$ olsun. O zaman $X_i \in V_i$ olmak üzere $\Psi(X_1 + \dots + X_k) = \exp X_1 \exp X_2 \cdots \exp X_k$ dönüşümü, $0$'ın bir komşuluğundan $e$'nin bir komşuluğu üzerine bir difeomorfizmadır. $k = 1$ durumu birinci tür koordinatları, $k = n$ ikinci tür olanları verir.
:::

::: proof
$\Psi$ dönüşümü pürüzsüzdür. $\exp(tX_1) \cdots \exp(tX_k)$'nin $t = 0$'daki hızı $X_1 + \dots + X_k$'dir. Demek ki $d\Psi_0$ birim dönüşümdür ve ters fonksiyon teoremi uygulanır (@thm:tgt-inverse-function).
:::

::: example ex:gexp-euler (Üç eksen çevresinde dönmeler)
$SO(3)$'te $\Psi(x, y, z) = \exp(x\hat{\mathbf{e}}_1) \exp(y\hat{\mathbf{e}}_2) \exp(z\hat{\mathbf{e}}_3)$ alın. @lem:gexp-left-velocity gereğince üç koordinat eğrisinin sol hızları $R_z^{-1} R_y^{-1} \mathbf{e}_1$, $R_z^{-1} \mathbf{e}_2$ ve $\mathbf{e}_3$'tür; burada $R_y$ ve $R_z$ ikinci ve üçüncü dönmedir. Bunların determinantı $\det(R_y^{-1} \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3) = \cos y$'dir. Demek ki ikinci tür koordinatlar, birinci ve üçüncü eksenlerin paralel olduğu $y = \pm 90^\circ$'de bozulur.
:::

$[X, Y] = Z$ ve $Z$ merkezî olan Heisenberg cebirinde $X * Y = X + Y + \frac{1}{2} [X, Y]$ formülü iki tür arasındaki değişimi verir:
$$ \exp(xX) \exp(yY) \exp(zZ) = \exp\big( xX + yY + (z + \tfrac{1}{2} xy) Z \big) . $$ {#eq:gexp-heisenberg-kinds}

## Her Lie grubu analitiktir

$\mathbb{R}^m$ ve $\mathbb{R}^n$'nin açık kümeleri arasındaki bir dönüşüm, her noktanın yakınında bileşenleri koordinatlara göre yakınsak kuvvet serileri ise gerçek [[analytic-function|analitiktir]]. Analitik dönüşümlerin toplamları, çarpımları ve bileşkeleri analitiktir; ters fonksiyon teoremindeki yerel ters de öyledir. $(X, Y) \mapsto X * Y$ dönüşümü $(0, 0)$'ın yakınında analitiktir. Bunu görmek için, bütün yapı sabitlerinin yerine mutlak değerleri konmuş parantezler için $C = 1$ işe yarayacak kadar büyük bir $K$ ile $|\sum x_i E_i| = K \sum |x_i|$ normunu alın. O zaman @thm:gexp-dynkin ispatı, $X$ ve $Y$'nin koordinatlarındaki bütün tek terimlilerin mutlak değerlerinin toplamını da sınırlar.

::: proposition prop:gexp-analytic (Analitik yapı) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
$\mathfrak{g}$ içinde $0$ çevresinde öyle bir $B$ yuvarı vardır ki, $g \in G$ olmak üzere $g \exp B$ kümeleri üzerindeki $g \exp X \mapsto X$ haritalarının harita değişimleri analitiktir. Bu haritalarda $G$'nin çarpımı ve tersi analitiktir, Lie gruplarının her homomorfizması da öyledir.
:::

::: proof
$B'$, üzerinde $\exp$'in açık bir küme üzerine difeomorfizma olduğu bir yuvar olsun. $B$'yi, $X, Y, Z \in B$ için $(X * Y) * Z$ tanımlı, analitik ve $B'$ içinde olacak kadar küçük seçin.

*Harita değişimleri.* $X, Y \in B$ olmak üzere $g \exp X = h \exp Y$ olsun ve $g \exp X_0 = h \exp Y_0$, aynı türden, sabit tutulan bir nokta olsun. O zaman $h^{-1} g = \exp Y_0 \exp(-X_0)$'dır. Demek ki $\exp Y = \exp Y_0 \exp(-X_0) \exp X$'tir. $\exp$, $B'$ üzerinde birebir olduğundan $Y = \big( Y_0 * (-X_0) \big) * X$'tir ve bu $X$'e göre analitiktir.

*İşlemler.* $G \times G$'nin bir $(g_0, h_0)$ noktasının yakınında
$$ (g_0 \exp X)(h_0 \exp Y) = g_0 h_0 \exp\big( (\operatorname{Ad}(h_0^{-1}) X) * Y \big) , \qquad (g_0 \exp X)^{-1} = g_0^{-1} \exp\big( {-\operatorname{Ad}(g_0) X} \big) . $$
Birincisi $(0, 0)$'ın yakınında $(X, Y)$'ye göre analitiktir, ikincisi doğrusaldır. Bir $F$ homomorfizması için $F(g_0 \exp X) = F(g_0) \exp(dF_e X)$ haritalarda doğrusaldır.
:::

Demek ki tanım yalnızca pürüzsüz işlemler istediği hâlde, her Lie grubu, işlemleri analitik olan gerçek analitik bir manifolddur.

::: check chk:gexp-coordinates
1. @eq:gexp-heisenberg-kinds yardımıyla $\exp(X + Y)$'yi ikinci tür koordinatlarda yazın.
2. $SO(3)$'ün @ex:gexp-euler örneğindeki hangi koordinatları $y$ ekseni çevresinde $90^\circ$'lik bir dönmeye aittir? Bunlar orada neden koordinat değildir?
:::
