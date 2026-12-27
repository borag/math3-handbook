---
title: "Alıştırmalar"
source: content/G13-schemes/07-proj/exercises.md
source_hash: "c6e61b47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:prj-clear {level=1}
$(3/4 : 5/6 : 1)$ noktasının ilkel tam sayı vektörünü bulun. Hangi asallar modülünde noktanın bir koordinatı $0$ olur? Oradaki indirgemeleri verin.
:::

::: exercise exr:prj-point {level=1}
$k$ bir cisim olsun ve $x$'in derecesi $1$ olsun. $\operatorname{Proj} k[x]$ ve $\operatorname{Proj} k[x]/(x^2)$ şemalarını betimleyin.
:::

::: exercise exr:prj-conic-pieces {level=1}
Bir $A$ halkası üzerinde $C = \operatorname{Proj} A[x, y, z]/(xz - y^2)$ olsun. $D_+(x)$, $D_+(y)$ ve $D_+(z)$ parçalarının halkalarını hesaplayın. Bunların hangi ikisi $C$'yi örter ve bu ikisi nasıl yapıştırılır?
:::

::: exercise exr:prj-irrelevant {level=1}
$(x, y)$'nin, $k[x, y]$'nin, $\operatorname{Proj} k[x, y]$'nin noktası olmayan biricik homojen asal ideali olduğunu gösterin. Bir $A$ halkası için $A[x, y]$'nin hangi homojen asal idealleri dışarıda bırakılır?
:::

::: exercise exr:prj-intersection {level=2}
$f$ ve $g$, bir dereceli halkanın pozitif dereceli homojen elemanları olsun.

1. $D_+(f) \cap D_+(g) = D_+(fg)$ olduğunu gösterin.
2. $f$ ve $g$'nin derecesi aynı olsun. $D_+(f + g) \subseteq D_+(f) \cup D_+(g)$ olduğunu gösterin ve iki tarafın farklı olduğu bir örnek verin.
:::

::: exercise exr:prj-empty {level=2}
$\operatorname{Proj} S_\bullet$'nin ancak ve ancak $S_+$'nın her elemanı nilpotent ise boş olduğunu gösterin. $\operatorname{Proj} S_\bullet$'nin boş olduğu ve $S_+$ idealinin hiçbir kuvvetinin $0$ olmadığı bir örnek verin.
:::

::: exercise exr:prj-p112 {level=2}
$k$ cebirsel kapalı olsun. $\mathbb{P}_k(1, 1, 2)$'nin, $\mathfrak{m}_q/\mathfrak{m}_q^2$ vektör uzayının boyutu $2$'den büyük olan tam olarak bir $q$ kapalı noktası olduğunu gösterin. Karakteristik önemli midir?
:::

::: exercise exr:prj-saturate {level=2}
$k[x, y]$'de $I = (x^2y, xy^2)$'nin doygunlaştırmasını bulun. $I$ ve $I^{\mathrm{sat}}$ hangi dereceden başlayarak uyuşur? $\mathbb{P}^1_k$'nin hangi alt şemasını tanımlarlar?
:::

::: exercise exr:prj-product {level=2}
$X$ ve $Y$, $S$ üzerinde projektif olsun. $X \times_S Y$'nin $S$ üzerinde projektif olduğunu gösterin. Sonra $S = \operatorname{Spec} k$, $X = V_+(x_0x_1) \subset \mathbb{P}^1_k$ ve $Y = \mathbb{P}^1_k$ olsun ve $X \times Y$'nin $\mathbb{P}^3_k$'deki görüntüsü için denklemler bulun.
:::

::: exercise exr:prj-segre-product {level=3}
$S_\bullet$ ve $T_\bullet$, $S_0 = T_0 = A$ olan ve $A$ üzerinde, sonlu ya da sonsuz sayıda, derecesi $1$ olan elemanlarla üretilen dereceli $A$-cebirleri olsun. $R_\bullet = \bigoplus_n S_n \otimes_A T_n$ olsun. $\operatorname{Proj} R_\bullet \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Proj} T_\bullet$ olduğunu gösterin.
:::

::: exercise exr:prj-graph {level=3}
$X$ ve $Y$, bir $k$ cismi üzerinde projektif olsun. Her $u : X \to Y$ $k$-morfizmasının projektif olduğunu gösterin. $Y$ hakkında ne kullanıyorsunuz?
:::

::: exercise exr:prj-p23 {level=3}
Her $A$ halkası için $\mathbb{P}_A(2, 3) \cong \mathbb{P}^1_A$ olduğunu gösterin. Dereceleri $2$ ve $3$ olan $A[x, y]$ halkası $1$ derecesinde üretilmez. Derecenin hangi katı yardımcı olur?
:::

::: exercise exr:prj-finite {level=3}
$B$ sonlu bir $A$-cebiri olsun. $\operatorname{Spec} B$'nin $A$ üzerinde projektif olduğunu gösterin. Sonra bunu @prop:prj-quasi-proper olmadan yeniden ispatlayın: $\operatorname{Proj} A[x_0, \dots, x_r]/I$, $\operatorname{Spec} B$ olacak biçimde bir $I$ homojen ideali bulun ve $x_0 = 0$ olan noktaların bulunmadığını gösterin.
:::

::: exercise exr:prj-principal {level=3}
$f$, bir $A$ halkasının sıfır bölen olmayan bir elemanı olsun. $\operatorname{Spec} A$'nın $(f)$ boyunca patlatmasının bir izomorfizma olduğunu gösterin. $\operatorname{Spec} k[x, y]/(xy)$'nin $(x)$ boyunca patlatması nedir?
:::

::: exercise exr:prj-hilbert {level=3}
$k$ bir cisim ve $S_\bullet = k[x, y]$ olsun. $\mathbb{P}^1_k$'nin $I$ ile tanımlanan bir $Z$ kapalı alt şeması için $P_Z$, $S_\bullet/I$'nın Hilbert polinomu olsun (@thm:hsam-hilbert).

1. $P_Z$'nin yalnızca $Z$'ye bağlı olduğunu gösterin.
2. $d \ge 1$ olsun. $F \mapsto \operatorname{Proj} S_\bullet/(F)$'nin, $k^\times$'te bir çarpan farkıyla, derecesi $d$ olan sıfırdan farklı formlardan $P_Z = d$ olan $Z$ kapalı alt şemalarına bir birebir eşleme olduğunu gösterin.
:::

::: exercise exr:prj-chow {level=4 source=grothendieck1961a}
$S$ bir Noether şeması ve $X$, $S$ üzerinde ayrılmış ve sonlu tipli olan bir tamlık şeması olsun. $S$ üzerinde kuazi projektif bir $X'$ tamlık şeması, projektif ve örten bir $\pi : X' \to X$ $S$-morfizması ve $\pi^{-1}(U) \cong U$ olan boş olmayan bir açık $U \subseteq X$ bulunduğunu gösterin. $X$, $S$ üzerinde has ise $X'$'nün $S$ üzerinde projektif olduğunu gösterin.
:::

::: exercise exr:prj-compute {level=2 compute=true}
$\mathbb{F}_p$ üzerinde $C \subset \mathbb{P}^3$, ideali $I = (x_0x_2 - x_1^2, \ x_1x_3 - x_2^2, \ x_0x_3 - x_1x_2)$ olan burulmuş kübik olsun. $C$'yi $(1 : 0 : 0 : 0)$, $(0 : 1 : 0 : 0)$ ve $(1 : 0 : 0 : 1)$ noktalarından, $(x_1 : x_2 : x_3)$, $(x_0 : x_2 : x_3)$ ve $(x_1 : x_2 : x_0 - x_3)$ koordinatlarıyla $\mathbb{P}^2$'ye izdüşürün. $p = 7$ ve $p = 101$ için, $\mathbb{F}_p$ üzerinde doğrusal cebirle, $\mathbb{P}^2$ üzerindeki, derecesi en çok $3$ olan ve görüntü üzerinde $0$ olan formları bulun. Burada bir form, $(s : t) \mapsto (s^3 : s^2t : st^2 : t^3)$ boyunca geri çekmesi $s$ ve $t$'de bir polinom olarak $0$ ise görüntü üzerinde $0$'dır. $\mathbb{F}_p$ üzerindeki noktalarda sıfır olmak yetmez. $\mathbb{P}^2(\mathbb{F}_p)$'deki sıfırları $C(\mathbb{F}_p)$'nin noktalarının görüntüleriyle karşılaştırın.
:::

::: exercise exr:prj-lean {level=2 lean=true}
Lean'de, bir kapalı daldırmanın ve ardından bir has morfizmanın has olduğunu gösterin. $S_\bullet$, $S_0$ üzerinde sonlu üreteçli bir cebir ise $\operatorname{Proj} S_\bullet$'nin bir kapalı alt şemasının $\operatorname{Spec} S_0$ üzerinde has olduğunu çıkarın.
:::

::: lean exr:prj-lean
:::

## Konuşalım

1. Bir arkadaşınız, $\operatorname{Proj}$'un homojen ideallerin $\operatorname{Spec}$'i olduğunu söylüyor. Doğru olan nedir ve ilgisiz idealle ne kaybolur?
2. $(x)$ ve $(x^2, xy)$ idealleri farklıdır ve tek bir nokta verirler. Bu, dilin bir kusuru mudur, yoksa yardımcı mı olur?
3. Bir morfizmanın has olduğunu göstermek için hangisini kullanmayı yeğlersiniz: $\mathbb{P}^n_S$'ye bir gömmeyi mi, değerleme ölçütünü mü? Her biri için bir durum bulun.

Proje: bir $uy = x^m$ yüzeyi seçin ve $k[x, y]$'nin, patlatmasının bir parçası bu yüzey olan ideallerini bulun. Sonra onun tekil noktasını patlatın ve bütün parçalar düzlem olana kadar sürdürün.
