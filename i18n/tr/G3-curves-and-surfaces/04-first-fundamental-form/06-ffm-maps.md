---
title: Dünya haritaları
source: content/G3-curves-and-surfaces/04-first-fundamental-form/06-ffm-maps.md
source_hash: "241a82f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin bir parçasından başka bir yüzey üzerine bir dönüşüm, her noktada diferansiyeliyle ölçülür. Diferansiyel, iki teğet düzlem arasındaki bir doğrusal dönüşümdür. Doğrusal cebir böyle bir dönüşümü iki sayıyla, yani tekil değerleriyle anlatır. Bu sayılar, bir dönüşümün açıları, alanları ya da uzunlukları koruyup korumadığını ve korumuyorsa ne kadar saptığını bir bakışta gösterir.

## Bir noktadaki bozulma

$\boldsymbol{\varphi} \colon V \to \bar S$ yerel bir difeomorfizma ve $\mathbf{p} \in V$ olsun. $T_{\mathbf{p}}S$ ve $T_{\boldsymbol{\varphi}(\mathbf{p})}\bar S$ uzaylarının ortonormal tabanlarında $d\boldsymbol{\varphi}_{\mathbf{p}}$ diferansiyelinin matrisi tersinir bir $2 \times 2$ $A$ matrisidir. Başka ortonormal tabanlar $A$'yı $P$ ve $Q$ [[orthogonal-matrix|ortogonal matris]]leri için $QAP$'ye, $A^{\mathsf T}A$'yı da $P^{\mathsf T}(A^{\mathsf T}A)P$'ye dönüştürür. Bu son matrisin özdeğerleri $A^{\mathsf T}A$ matrisininkilerle aynıdır. Bu yüzden $A$'nın [[singular-value|tekil değer]]leri $\sigma_1 \ge \sigma_2 > 0$ (@def:singular-value) yalnızca $\boldsymbol{\varphi}$'ye ve $\mathbf{p}$'ye bağlıdır. @prop:ellipse gereğince $d\boldsymbol{\varphi}_{\mathbf{p}}$, $T_{\mathbf{p}}S$ uzayının birim çemberini yarı eksenleri $\sigma_1$ ve $\sigma_2$ olan bir elipse dönüştürür. Bu elips, $\boldsymbol{\varphi}$'nin $\mathbf{p}$ noktasındaki **Tissot göstergesi** (Tissot indicatrix) olarak adlandırılır.

::: proposition prop:ffm-tissot (Bozulma ve tekil değerler)
$\sigma_1 \ge \sigma_2$, $d\boldsymbol{\varphi}_{\mathbf{p}}$ diferansiyelinin tekil değerleri olsun.

1. $T_{\mathbf{p}}S$ içindeki her $\mathbf{w} \ne \mathbf{0}$ için $\sigma_2 \le \lVert d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}) \rVert / \lVert \mathbf{w} \rVert \le \sigma_1$ olur ve iki sınır da alınır.
2. $\mathbf{x}$ ve $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ haritalarıyla, $\sigma_1^2$ ve $\sigma_2^2$ sayıları $\det(\bar M - \sigma^2 M) = 0$ denkleminin kökleridir ve $\sigma_1 \sigma_2 = \sqrt{\bar E \bar G - \bar F^2} / \sqrt{EG - F^2}$ olur.
3. $\boldsymbol{\varphi}$ dönüşümü ancak ve ancak her noktada $\sigma_1 = \sigma_2$ ise konformdur ve bu durumda $\lambda = \sigma_1$ olur. Ancak ve ancak her noktada $\sigma_1 \sigma_2 = 1$ ise alan koruyandır. Ancak ve ancak her noktada $\sigma_1 = \sigma_2 = 1$ ise yerel izometridir.
:::

::: proof
1. Ortonormal koordinatlarda $\lVert A\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T} A^{\mathsf T}A \mathbf{c}$ değeri $\sigma_2^2 \lVert \mathbf{c} \rVert^2$ ile $\sigma_1^2 \lVert \mathbf{c} \rVert^2$ arasında kalır. Eşitlik $A^{\mathsf T}A$'nın özvektörlerinde sağlanır.
2. $P$, $T_{\mathbf{p}}S$ uzayının bir ortonormal tabanında $\mathbf{x}_u$, $\mathbf{x}_v$ vektörlerinin matrisi olsun. O hâlde $M = P^{\mathsf T}P$ olur. $\mathbf{x}_u$, $\mathbf{x}_v$ tabanında $\mathbf{c}$ koordinatlarına sahip bir vektörün ortonormal koordinatları $P\mathbf{c}$'dir. @eq:ffm-push gereğince her $\mathbf{c}$ için $\lVert AP\mathbf{c} \rVert^2 = \mathbf{c}^{\mathsf T}\bar M\mathbf{c}$ olur, dolayısıyla $P^{\mathsf T}A^{\mathsf T}AP = \bar M$ bulunur. Buradan
$$ \det(A^{\mathsf T}A - \sigma^2 I) = \det\big( P^{-\mathsf T} (\bar M - \sigma^2 M) P^{-1} \big) = \frac{\det(\bar M - \sigma^2 M)}{\det M} . $$
Sol tarafın köklerinin çarpımı $\det A^{\mathsf T}A = \det \bar M / \det M$'dir ve @eq:ffm-gram ikinci iddiayı verir.
3. Dönüşüm $\mathbf{p}$ noktasında ancak ve ancak $A^{\mathsf T}A = \lambda^2 I$ ise konformdur. Simetrik bir matris ancak ve ancak iki özdeğeri eşitse $I$'nın bir katıdır. İkinci iddia madde 2'den ve @eq:ffm-equiareal eşitliğinden çıkar. Üçüncü iddia, birinci iddianın $\lambda = 1$ durumudur.
:::

$F = \bar F = 0$ olduğunda $M$ ve $\bar M$ matrisleri köşegendir ve iki kök $\bar E / E$ ile $\bar G / G$'dir. Bu, kürenin dört dönüşümünün $\varphi$ enlemindeki tekil değerlerini verir.

| dönüşüm | formül | paraleller boyunca $\sigma$ | meridyenler boyunca $\sigma$ | tür |
|---|---|---|---|---|
| plate carrée | $(\theta, \varphi)$ | $1/\cos\varphi$ | $1$ | hiçbiri |
| Mercator | $(\theta, \psi(\varphi))$ | $1/\cos\varphi$ | $1/\cos\varphi$ | konform |
| Arşimet, Lambert | $(\theta, \sin\varphi)$ | $1/\cos\varphi$ | $\cos\varphi$ | alan koruyan |
| stereografik | @eq:rsf-stereo | $1/(1 - \sin\varphi)$ | $1/(1 - \sin\varphi)$ | konform |

Üçüncü dönüşüm, @thm:ffm-archimedes içindeki izdüşümün ardından silindirin düzleme açılmasıdır. Silindirin açılması birinci temel formu korur. @fig:ffm-tissot ilk üç dönüşümün göstergelerini bir nokta ızgarası üzerinde çizer ve her biri aynı küçük çarpanla ölçeklenmiştir. Mercator haritasında elipsler, kutuplara doğru büyüyen çemberlerdir. Lambert haritasında elipslerin alanları eşittir ve elipsler kutuplara doğru yassılaşır. Plate carrée iki özellikten de vazgeçer, karşılığında meridyenlerin uzunluklarını korur.

::: figure fig:ffm-tissot {fig=g3-ffm-tissot width=1.0}
Kürenin üç haritasında $0^\circ$, $\pm 30^\circ$ ve $\pm 60^\circ$ enlemlerindeki Tissot göstergeleri. Solda: plate carrée. Ortada: Mercator haritası. Sağda: Lambert'in alan koruyan haritası, yani açılmış Arşimet izdüşümü. Her elips, kürenin üzerindeki aynı yarıçaplı küçük bir çemberin görüntüsüdür.
:::

## İzotermal koordinatlar

Bir harita, düzlemin bir açık kümesinden $S$'nin bir parçası üzerine bir dönüşümdür. Koordinat eğrileri ortogonalse ve iki koordinat aynı ölçüyü veriyorsa harita konformdur.

::: definition def:ffm-isothermal (İzotermal koordinatlar)
$U$ üzerinde $E = G$ ve $F = 0$ ise bir $\mathbf{x} \colon U \to S$ parametrizasyonunun koordinatlarına **izotermal koordinatlar** (isothermal coordinates) denir.
:::

::: lean def:ffm-isothermal
:::

Düzlemin $(u, v, 0)$ haritası alınırsa, @thm:ffm-conformal-criterion gereğince $\mathbf{x}$ koordinatları ancak ve ancak $\mathbf{x}^{-1}$, $\mathbf{x}(U)$ kümesinden $U$ üzerine konform bir dönüşüm ise izotermaldir. Stereografik harita, katenoit ve @ex:ffm-catenoid içindeki helikoit izotermal koordinatlara sahiptir. Kürede, $\varphi = 2\arctan e^{\psi} - \pi/2$ olan Mercator koordinatları $(\theta, \psi)$ izotermaldir ve $E = G = \cos^2\varphi$ olur. Boylam ve enlem izotermal değildir.

::: theorem thm:ffm-isothermal-existence (İzotermal koordinatlar vardır)
Regüler bir yüzeyin her noktası, izotermal koordinatlara sahip bir parametrizasyonun görüntüsü içinde yer alır.
:::

Teoremi genel durumda ispatlamıyoruz. Teorem, Beltrami denklemi adı verilen bir kısmi diferansiyel denklemin çözülmesini gerektirir ve ispat bu kitabın ötesinde analiz kullanır. Bölüm 11 teoremi, çözümün açık olduğu minimal yüzeyler için ispatlar. Gauss, 1822'de analitik yüzeyler için izotermal koordinatları karmaşık sayılarla buldu (@exr:ffm-gauss1825).

Teoremin dönüşümler için bir sonucu vardır. $\mathbf{p} \in S$ ve $\bar{\mathbf{p}} \in \bar S$ olsun ve aynı daire üzerinde $\mathbf{x}$ ile $\bar{\mathbf{x}}$ izotermal haritaları bulunsun. O zaman $\bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ konformdur. Bu, @thm:ffm-conformal-criterion ile $\mu^2 = \bar E / E$ alınarak görülür. Yani herhangi iki regüler yüzey birbirine yerel olarak konformdur. Uzunluklarda durum tersinedir: Bölüm 7, bir yerel izometrinin korumak zorunda olduğu bir sayı bulur. Bu sayı Gauss eğriliğidir.

::: check chk:ffm-maps
1. Düzlemin $(u, v) \mapsto (2u, v)$ dönüşümünün tekil değerleri nelerdir? Tissot göstergesini çizin.
2. Plate carrée dönüşümünün $60^\circ$ enlemindeki tekil değerlerini ve orada alanları değiştirdiği çarpanı bulun.
:::
