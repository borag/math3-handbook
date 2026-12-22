---
title: İzometriler
source: content/G3-curves-and-surfaces/04-first-fundamental-form/04-ffm-isometries.md
source_hash: "981a3e09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kâğıt tabakası, gerilmeden ve yırtılmadan bir silindir biçiminde sarılabilir. Kâğıt üzerine çizilen eğrilerin uzunlukları değişmez ama kâğıt uzayda bükülür. Bu türden dönüşümler birinci temel formu korur. Böyle bir dönüşümle birbirine bağlanan iki yüzey, yüzeyler üzerinde yapılan ölçümlerle birbirinden ayırt edilemez.

## İzometriler ve yerel izometriler

::: definition def:ffm-isometry (İzometri)
$S$ ve $\bar S$ regüler yüzeyler olsun. Bir $\boldsymbol{\varphi} \colon S \to \bar S$ difeomorfizması, her $\mathbf{p} \in S$ ve her $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ için
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-isometry}
koşulunu sağlıyorsa bir **izometri** (isometry) olarak adlandırılır. Bu durumda $S$ ve $\bar S$ [izometrik]{.idx} yüzeylerdir.
:::

::: lean def:ffm-isometry
:::

@sec:ffm-definition içindeki kutuplaşma özdeşliği gereğince, @eq:ffm-isometry koşulu ancak ve ancak her $\mathbf{w}$ için $\lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert = \lVert \mathbf{w} \rVert$ ise sağlanır. $\mathbb{R}^3$ uzayının bir rijit hareketinin $S$ yüzeyine kısıtlaması, görüntüsü üzerine bir izometridir, çünkü diferansiyeli bir [[orthogonal-matrix|ortogonal matris]]in kısıtlamasıdır. Silindir, başka izometrilerin de bulunduğunu ve bir yerel tanıma ihtiyacımız olduğunu gösterir.

::: definition def:ffm-local-isometry (Yerel izometri)
$V \subseteq S$ açık kümesinin bir $\boldsymbol{\varphi} \colon V \to \bar S$ pürüzsüz dönüşümü, her $\mathbf{p} \in V$ için @eq:ffm-isometry koşulunu sağlıyorsa bir **yerel izometri** (local isometry) olarak adlandırılır. $S$ yüzeyinin her noktasının, üzerinde bir $\boldsymbol{\varphi} \colon V \to \bar S$ yerel izometrisi bulunan açık bir $V$ komşuluğu varsa $S$ yüzeyi $\bar S$ yüzeyine **yerel izometrik**tir (locally isometric).
:::

::: lean def:ffm-local-isometry
:::

Uzunlukları koruyan bir doğrusal dönüşüm birebirdir. Bu yüzden bir yerel izometrinin diferansiyeli her noktada bir izomorfizmadır ve @thm:rsf-inverse-function gereğince her noktanın, dönüşümün $\bar S$ yüzeyinin bir açık kümesi üzerine difeomorfik olarak götürdüğü açık bir komşuluğu vardır. Bu komşulukta dönüşüm bir izometridir. Yerel bir izometri her eğrinin uzunluğunu korur, çünkü @def:ffm-length içinde $\lVert (\boldsymbol{\varphi} \circ \boldsymbol{\alpha})' \rVert = \lVert d\boldsymbol{\varphi}(\boldsymbol{\alpha}') \rVert = \lVert \boldsymbol{\alpha}' \rVert$ olur. @eq:ffm-angle gereğince eğrilerin açılarını da korur.

## Haritalarda ölçüt

::: theorem thm:ffm-isometry-criterion (Haritalarda yerel izometriler)
$\mathbf{x} \colon U \to S$ ve $\bar{\mathbf{x}} \colon U \to \bar S$ aynı $U$ tanım kümesine sahip parametrizasyonlar olsun.

1. $U$ üzerinde $E = \bar E$, $F = \bar F$ ve $G = \bar G$ ise $\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$, $\mathbf{x}(U)$ kümesinin $\bar{\mathbf{x}}(U)$ kümesi üzerine bir izometrisidir.
2. Tersine, $\boldsymbol{\varphi} \colon \mathbf{x}(U) \to \bar S$ bir yerel izometri ve $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ ise $U$ üzerinde $E = \bar E$, $F = \bar F$ ve $G = \bar G$ olur.
:::

::: proof
Her iki maddede de $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ olduğundan zincir kuralı şunu verir:
$$ \bar{\mathbf{x}}_u = d\boldsymbol{\varphi}(\mathbf{x}_u) , \qquad \bar{\mathbf{x}}_v = d\boldsymbol{\varphi}(\mathbf{x}_v) . $$ {#eq:ffm-push}

1. $\boldsymbol{\varphi}$ dönüşümü $\mathbf{x}(U)$ kümesinden $\bar{\mathbf{x}}(U)$ kümesine birebir ve örtendir. Pürüzsüzdür ve tersi olan $\mathbf{x} \circ \bar{\mathbf{x}}^{-1}$ de pürüzsüzdür, çünkü iki haritadaki yerel gösterimi birim dönüşümdür. $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ olsun. @eq:ffm-push gereğince $d\boldsymbol{\varphi}(\mathbf{w}) = a\,\bar{\mathbf{x}}_u + b\,\bar{\mathbf{x}}_v$ olur ve @eq:ffm-efg gereğince
$$ \lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = E a^2 + 2F ab + G b^2 = \lVert \mathbf{w} \rVert^2 . $$
2. @eq:ffm-push ve @eq:ffm-isometry gereğince $\bar E = \langle d\boldsymbol{\varphi}(\mathbf{x}_u), d\boldsymbol{\varphi}(\mathbf{x}_u) \rangle = \langle \mathbf{x}_u, \mathbf{x}_u \rangle = E$ olur. $F$ ve $G$ için de aynısı geçerlidir.
:::

Demek ki iki yüzeyin, karşılık gelen her nokta çiftinin yakınında katsayıları aynı olan haritaları varsa bu yüzeyler yerel izometriktir. Bir izometri alanları da korur, çünkü @eq:ffm-area içindeki integrand iki haritada aynıdır.

## Düzlem ve silindir

Düzlemin $(u, v, 0)$ haritasında ve silindirin $(\cos u, \sin u, v)$ haritasında $E = G = 1$ ve $F = 0$ olur (@ex:ffm-plane). Bu yüzden
$$ \boldsymbol{\varphi}(u, v, 0) = (\cos u, \ \sin u, \ v) $$
dönüşümü, düzlemin silindir üzerine bir yerel izometrisidir. Her $a < u < a + 2\pi$ şeridinin, silindirden bir doğru çıkarılarak elde edilen küme üzerine bir izometrisidir. Birebir olmadığı için bütün düzlemin bir izometrisi değildir. @fig:ffm-cylinder-unroll düzlemde bir üçgeni ve bir doğruyu, ayrıca bunların görüntülerini gösteriyor. Doğru bir helis olur ve üçgen, yüzey boyunca ölçülen kenar uzunluklarını ve açılarını korur.

::: figure fig:ffm-cylinder-unroll {fig=g3-ffm-cylinder-unroll width=1.0}
Solda: düzlemin bir üçgen ve bir doğru içeren şeridi. Sağda: $(u, v) \mapsto (\cos u, \sin u, v)$ ile silindire sarılmış şerit. Doğru bir helis olur ve üçgenin kenarları ile açıları uzunluklarını ve büyüklüklerini korur.
:::

Tepe noktası çıkarılmış bir koni de düzleme aynı biçimde yerel izometriktir (@exr:ffm-cone). Küre düzleme yerel izometrik değildir. Bölüm 7 bunu, yalnızca $E$, $F$, $G$ ve bunların türevlerine bağlı olan Gauss eğriliği ile ispatlar.

## Katenoitten helikoide

@ex:ffm-catenoid içindeki katenoit ve helikoit aynı $E = G = \cosh^2 v$ ve $F = 0$ katsayılarına sahiptir. Bunlar, bu katsayılara sahip bir yüzeyler ailesine aittir. Katenoit $\mathbf{c}(u, v) = (\cosh v\cos u, \cosh v\sin u, v)$ ve $\mathbf{h}(u, v) = (\sinh v\sin u, -\sinh v\cos u, u)$ olsun. $\mathbf{h}$ dönüşümü, @ex:ffm-catenoid içindeki $\mathbf{y}$ helikoidinin $z$ ekseni etrafında çeyrek tur döndürülüp bu eksen boyunca kaydırılmış hâlidir, çünkü $\mathbf{h}(u, v) = \mathbf{y}(u - \pi/2, v) + (0, 0, \pi/2)$ olur.

::: proposition prop:ffm-helicoid-catenoid (Helikoit ve katenoit)
Her $t \in [0, \pi/2]$ için
$$ \mathbf{x}_t(u, v) = \cos t \, \mathbf{c}(u, v) + \sin t \, \mathbf{h}(u, v) $$ {#eq:ffm-family}
dönüşümünde $E = G = \cosh^2 v$ ve $F = 0$ olur. Bu yüzden dönüşüm regülerdir ve parametrizasyon olduğu her açık kümede, @thm:ffm-isometry-criterion gereğince $\mathbf{x}_0$ katenoidine yerel izometriktir. $\mathbf{x}_{\pi/2}$ yüzeyi helikoittir.
:::

::: proof
Türevler şunu sağlar:
$$ \mathbf{h}_u = (\sinh v\cos u, \ \sinh v\sin u, \ 1) = \mathbf{c}_v , \qquad \mathbf{h}_v = (\cosh v\sin u, \ -\cosh v\cos u, \ 0) = -\mathbf{c}_u . $$
$a = \cos t$ ve $b = \sin t$ olsun. O zaman $\mathbf{x}_u = a\,\mathbf{c}_u + b\,\mathbf{c}_v$ ve $\mathbf{x}_v = a\,\mathbf{c}_v - b\,\mathbf{c}_u$ olur. Katenoitte $\lVert \mathbf{c}_u \rVert^2 = \lVert \mathbf{c}_v \rVert^2 = \cosh^2 v$ ve $\langle \mathbf{c}_u, \mathbf{c}_v \rangle = 0$ olur. Böylece şunu buluruz:
$$ E = (a^2 + b^2)\cosh^2 v , \qquad F = (ab - ab) \cosh^2 v = 0 , \qquad G = (a^2 + b^2)\cosh^2 v , $$
ve $a^2 + b^2 = 1$ olur. O zaman $EG - F^2 = \cosh^4 v > 0$ olduğundan @eq:ffm-gram gereğince $\mathbf{x}_t$ regülerdir.
:::

::: lean prop:ffm-helicoid-catenoid
:::

@fig:ffm-helicoid-catenoid ailenin beş yüzeyini gösteriyor. $t$, $0$'dan $\pi/2$'ye giderken $\mathbf{x}_t(u, v)$ noktası bir elips üzerinde $\mathbf{c}(u, v)$ noktasından $\mathbf{h}(u, v)$ noktasına hareket eder. $0 < u < 2\pi$ parametreleri, bir meridyeni çıkarılmış katenoidi ve helikoidin bir turunu verir. Aradaki yüzeylerde katenoidin kapalı paralelleri açılır ve meridyenler burularak helikoidin doğrularına dönüşür. Bölüm 11, ailenin bütün yüzeylerinin minimal yüzey olduğunu gösterir.

::: figure fig:ffm-helicoid-catenoid {fig=g3-ffm-helicoid-catenoid width=1.0}
@eq:ffm-family ile verilen $\mathbf{x}_t$ yüzeyleri, $0 \le u \le 2\pi$, $\lvert v \rvert \le 1.2$ aralığında ve (a) ile (e) arasında sırasıyla $t = 0$, $\pi/8$, $\pi/4$, $3\pi/8$ ve $\pi/2$ için, katenoitten helikoide. Hepsi aynı birinci temel forma sahiptir.
:::

::: check chk:ffm-isometries
1. Birim kürenin kendi üzerine $(x, y, z) \mapsto (x, y, -z)$ dönüşümü bir izometri midir?
2. Düzlemde, $\boldsymbol{\varphi}$ altındaki görüntüsü silindir üzerinde kapalı bir eğri olan bir doğru parçası bulun. Bu doğru parçasının uzunluğu kaçtır?

:::
