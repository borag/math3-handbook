---
title: Normal vektör ve teğet düzlem
source: content/N2-multivariable-calculus/14-surfaces/02-surf-normal.md
source_hash: "724d75c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğrinin bir noktasında $\boldsymbol{\gamma}'(t)$ hız vektörü teğet doğrunun yönünü verir. Bir yüzeyin bir noktasında iki hız vektörü vardır: $\mathbf{r}_u$ ve $\mathbf{r}_v$, her koordinat eğrisi boyunca birer tane. Bunlar paralel değilse bir düzlem gererler ve vektörel çarpımları bu düzleme ortogonaldir.

::: definition def:normal-vector (Yamanın normal vektörü)
$\mathbf{r}$, parametre tanım kümesi $D$ olan parametrize bir yüzey olsun. $(u, v) \in D$ noktasında **yamanın normal vektörü** (normal vector of a patch) şu vektördür:
$$ \mathbf{N}(u, v) = \mathbf{r}_u(u, v) \times \mathbf{r}_v(u, v) . $$
:::

::: lean def:normal-vector
:::

@prop:cross-orthogonal gereğince $\mathbf{N}$ vektörü hem $\mathbf{r}_u$ hem de $\mathbf{r}_v$ vektörüne ortogonaldir ve uzunluğu, $\mathbf{r}_u$ ile $\mathbf{r}_v$ üzerine kurulan paralelkenarın alanına eşittir. Aynı önerme, ancak ve ancak $\mathbf{r}_u$ ile $\mathbf{r}_v$ paralel ise, yani biri ötekinin bir katı ise $\mathbf{N} = \mathbf{0}$ olduğunu söyler. Koordinatlarla,
$$ \mathbf{N} = \big( y_u z_v - z_u y_v, \ z_u x_v - x_u z_v, \ x_u y_v - y_u x_v \big) . $$ {#eq:surf-normal-coordinates}
Her koordinat, $\mathbf{r}$'nin Jacobi matrisinin iki satırından oluşan $2 \times 2$ bir determinanttır. Bu yüzden ancak ve ancak bu $3 \times 2$ matrisin rankı 2 ise $\mathbf{N} \ne \mathbf{0}$ olur.

## Regüler yamalar

Bir parametrizasyonda bazı noktalarda $\mathbf{N} = \mathbf{0}$ olabilir ve parametrizasyon bir noktayı iki kez örtebilir. İkisine de $D$'nin sınırında izin veririz, küre ve simitte bunlar orada ortaya çıkar; ama $D$'nin içinde izin vermeyiz.

::: definition def:regular-surface-patch (Regüler yüzey yaması)
$\mathbf{r}$, parametre tanım kümesi $D$ olan parametrize bir yüzey olsun. $\mathbf{r}$, $D$'nin içinde birebir ise ve $D$'nin içindeki her $(u, v)$ için $\mathbf{N}(u, v) \ne \mathbf{0}$ ise $\mathbf{r}$'ye bir **regüler yüzey yaması** (regular surface patch) denir.
:::

::: lean def:regular-surface-patch
:::

$D$'nin sınırının içeriği sıfırdır, bu yüzden sonraki kısımlardaki integralleri değiştirmez. Bozuk noktalara orada izin vermemizin nedeni budur.

::: definition def:surf-tangent-plane (Yamanın teğet düzlemi)
$\mathbf{r}$ bir regüler yüzey yaması olsun, $(u_0, v_0)$ de $D$'nin bir iç noktası olsun. $\mathbf{p} = \mathbf{r}(u_0, v_0)$ ve $\mathbf{N} = \mathbf{N}(u_0, v_0)$ alalım. $\mathbf{p}$ noktasındaki [yamanın teğet düzlemi]{.idx}, $\mathbf{p}$ noktasından geçen ve $\mathbf{r}_u(u_0, v_0)$ ile $\mathbf{r}_v(u_0, v_0)$ tarafından gerilen düzlemdir. Denklemi şudur:
$$ \mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0 . $$
:::

::: lean def:surf-tangent-plane
:::

İki tanım aynı düzlemi verir. $\mathbf{r}_u$ ve $\mathbf{r}_v$ vektörlerinin ikisi de $\mathbf{N}$'ye ortogonaldir, bu yüzden $\mathbf{p} + s\mathbf{r}_u + t\mathbf{r}_v$ noktaları denklemi sağlar. Tersine, $\mathbf{N} \cdot (\mathbf{x} - \mathbf{p}) = 0$ düzlemi iki boyutludur ve $\mathbf{r}_u$ ile $\mathbf{r}_v$ tarafından gerilen düzlemi içerir. $\mathbf{N} \ne \mathbf{0}$ olduğundan bu düzlem de iki boyutludur.

Teğet düzlem, yüzey üzerinde $\mathbf{p}$'den geçen her eğrinin hız vektörünü içerir. $t \mapsto (u(t), v(t))$, $D$ içinde $C^1$ sınıfından bir eğri olsun ve $(u(0), v(0)) = (u_0, v_0)$ olsun. Zincir kuralına (@thm:chain-rule-rn) göre yüzey üzerindeki $\boldsymbol{\gamma}(t) = \mathbf{r}(u(t), v(t))$ eğrisinin hız vektörü
$$ \boldsymbol{\gamma}'(0) = u'(0) \, \mathbf{r}_u(u_0, v_0) + v'(0) \, \mathbf{r}_v(u_0, v_0) , $$ {#eq:surf-curve-velocity}
yani $\mathbf{r}_u$ ve $\mathbf{r}_v$ vektörlerinin bir bileşimidir. @fig:surf-tangent-vectors iki hız vektörünü, onların gerdiği paralelkenarı ve normal vektörü gösterir.

::: figure fig:surf-tangent-vectors {fig=n2-tangent-vectors width=0.65}
$z = 2 - (x^2 + y^2)/2$ paraboloidi bir grafik olarak. $\mathbf{p} = \mathbf{r}(0.6, 0.4)$ noktasında, iki koordinat eğrisinin $\mathbf{r}_x = (1, 0, -0.6)$ ve $\mathbf{r}_y = (0, 1, -0.4)$ hız vektörleri teğet düzlemin bir parçasını gerer. Vektörel çarpımları $\mathbf{N} = (0.6, 0.4, 1)$ ikisine de ortogonaldir.
:::

## Örnekler

::: example ex:surf-graph-normal (Bir grafiğin normali)
$\mathbf{r}(x, y) = (x, y, f(x, y))$ grafiği için $\mathbf{r}_x = (1, 0, f_x)$ ve $\mathbf{r}_y = (0, 1, f_y)$ olur ve @eq:surf-normal-coordinates şunu verir:
$$ \mathbf{N} = \mathbf{r}_x \times \mathbf{r}_y = \big( -f_x, \ -f_y, \ 1 \big) . $$ {#eq:surf-graph-normal}
Üçüncü koordinat 1'dir, bu yüzden her yerde $\mathbf{N} \ne \mathbf{0}$ olur. Dönüşüm $x$ ve $y$'yi koruduğu için birebirdir. Demek ki $C^1$ sınıfından bir fonksiyonun her grafiği bir regüler yüzey yamasıdır. $\mathbf{N}$ vektörü yukarı bakar ve @def:tangent-plane tanımındaki $(f_x, f_y, -1)$ normalinin $-1$ katıdır. Bu yüzden yamanın teğet düzlemi, Bölüm 4'teki teğet düzlemdir.
:::

::: example ex:surf-sphere-normal (Kürenin normali)
@ex:surf-sphere örneğindeki küre için
$$ \mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ a \cos\varphi \sin\theta, \ -a \sin\varphi) , \qquad \mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ a \sin\varphi \cos\theta, \ 0) . $$
@eq:surf-normal-coordinates gereğince
$$ \mathbf{N} = \big( a^2 \sin^2\varphi \cos\theta, \ a^2 \sin^2\varphi \sin\theta, \ a^2 \sin\varphi \cos\varphi \big) = a \sin\varphi \, \mathbf{r}(\varphi, \theta) . $$ {#eq:surf-sphere-normal}
Yani $\mathbf{N}$, yer vektörünün bir katıdır ve $\lVert \mathbf{N} \rVert = a \sin\varphi \cdot a = a^2 \sin\varphi$ olur. $0 < \varphi < \pi$ için $\sin\varphi > 0$ olur: normal $\mathbf{0}$ değildir ve kürenin dışına bakar. $\varphi = 0$ ve $\varphi = \pi$ kutuplarında $\mathbf{0}$ olur, çünkü orada dikdörtgenin bütün bir kenarı tek bir noktaya gider ve $\mathbf{r}_\theta = \mathbf{0}$ olur. Bu noktalar bölgenin sınırındadır, bu yüzden küre bir regüler yüzey yamasıdır.
:::

::: example ex:surf-torus-normal (Simidin normali)
@eq:surf-torus simidi için $w = R + a \cos v$ alalım. O zaman
$$ \mathbf{r}_u = (-w \sin u, \ w \cos u, \ 0) , \qquad \mathbf{r}_v = (-a \sin v \cos u, \ -a \sin v \sin u, \ a \cos v) , $$
ve
$$ \mathbf{N} = a w \, \big( \cos u \cos v, \ \sin u \cos v, \ \sin v \big) . $$
Parantez içindeki vektörün uzunluğu 1'dir, bu yüzden $\lVert \mathbf{N} \rVert = a (R + a \cos v)$ olur ve bu değer en az $a(R - a) > 0$'dır. Simit bir regüler yüzey yamasıdır ve normali, karenin sınırında bile hiçbir zaman $\mathbf{0}$ olmaz.
:::

::: example ex:surf-revolution-normal (Bir dönel yüzeyin normali)
@eq:surf-revolution dönel yüzeyi için $\mathbf{r}_t = (g' \cos\theta, \ g' \sin\theta, \ h')$ ve $\mathbf{r}_\theta = (-g \sin\theta, \ g \cos\theta, \ 0)$ olur, bu yüzden
$$ \mathbf{N} = g \, \big( -h' \cos\theta, \ -h' \sin\theta, \ g' \big) , \qquad \lVert \mathbf{N} \rVert = g \sqrt{g'^2 + h'^2} . $$ {#eq:surf-revolution-normal}
Normal, profil eğrisinin eksenle kesiştiği ($g = 0$) ya da durduğu ($g' = h' = 0$) yerde $\mathbf{0}$ olur. @ex:surf-cylinder-cone örneğindeki koni için $g(s) = h(s) = s$ olduğundan $\mathbf{N} = (-s \cos\theta, -s \sin\theta, s)$ bulunur. Bu, koninin teğet düzleminin olmadığı tepe noktasında $\mathbf{0}$ olur.
:::

::: pitfall pit:surf-bad-parameters (Normal dönüşüme aittir)
Sıfır normal, yüzeyden değil, parametrelerin kötü seçilmesinden gelebilir. $[-1, 1]^2$ üzerinde $\mathbf{r}(u, v) = (u^3, v, 0)$ dönüşümü $xy$-düzleminde bir kareyi parametrize eder, ama $\mathbf{r}_u = (3u^2, 0, 0)$ vektörü $u = 0$ için $\mathbf{0}$ olur, bu yüzden bölgenin içinde bütün bir doğru boyunca $\mathbf{N} = \mathbf{0}$ olur. $\mathbf{r}(u, v) = (u, v, 0)$ dönüşümü aynı kareyi $\mathbf{N} = (0, 0, 1)$ ile parametrize eder. Öte yandan bir koninin tepe noktasında hiçbir parametrizasyon işe yaramaz, çünkü koninin orada teğet düzlemi yoktur.
:::

## Bir yüzeyin pürüzsüz noktaları

@sec:surf-parametrized anlamındaki bir $S$ yüzeyi birkaç yamayla örtülebilir ve bir nokta bir bölgenin sınırında, başka bir bölgenin içinde olabilir. Küre için $\theta = 0$ yarım çemberinin noktaları @ex:surf-sphere örneğindeki bölgenin sınırındadır, ama aynı dönüşümün $\theta$'nın $[-\pi, \pi]$ aralığında alındığı bölgenin içindedir.

$S$'nin bir $\mathbf{p}$ noktasına, $\mathbf{p}$ yakınındaki bütün $S$ noktalarını örten bir regüler yüzey yaması varsa ve $\mathbf{p} = \mathbf{r}(u_0, v_0)$ eşitliği, tanım kümesinin bir iç noktası $(u_0, v_0)$ için sağlanıyorsa [pürüzsüz nokta]{.idx} deriz. O zaman $S$'nin $\mathbf{p}$ noktasında @def:surf-tangent-plane tanımındaki teğet düzlemi vardır. @sec:surf-reparametrization kısmında göstereceğimiz gibi, böyle iki yama aynı teğet düzlemi verir, bu yüzden teğet düzlem $S$'ye aittir. Bir kürenin ya da bir simidin her noktası pürüzsüz bir noktadır. Bir koninin tepe noktası ve bir küpün ayrıtları üzerindeki noktalar pürüzsüz değildir.

::: check chk:surf-normal
1. $\mathbf{r}(u, v) = (u, \ v, \ u^2 - v^2)$ için $(1, 1)$ noktasında $\mathbf{N}$ vektörünü hesaplayın ve orada teğet düzlemin denklemini yazın.
2. @ex:surf-cylinder-cone örneğindeki silindir için $\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$ olduğunu gösterin. Bu vektör silindirin içine mi bakar, dışına mı?
:::
