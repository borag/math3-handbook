---
title: Konform ve alan koruyan dönüşümler
source: content/G3-curves-and-surfaces/04-first-fundamental-form/05-ffm-conformal.md
source_hash: "7ee26042"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dünya'nın düz bir kâğıt üzerindeki haritası, Bölüm 7'nin ispatladığı gibi, bütün uzunlukları koruyamaz. Açıları koruyabilir ve o zaman küçük şekillerin biçimleri doğru olur. Bunun yerine alanları koruyabilir ve o zaman ülkelerin büyüklükleri doğru olur. Bu kısım her iki türden dönüşümü inceler ve iki özelliği birden taşıyan bir dönüşümün uzunlukları koruduğunu gösterir.

## Konform dönüşümler

::: definition def:ffm-conformal (Konform dönüşüm)
$V \subseteq S$ açık olsun. Bir $\boldsymbol{\varphi} \colon V \to \bar S$ yerel difeomorfizması, $V$ üzerinde
$$ \langle d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_1), \, d\boldsymbol{\varphi}_{\mathbf{p}}(\mathbf{w}_2) \rangle = \lambda(\mathbf{p})^2 \, \langle \mathbf{w}_1, \mathbf{w}_2 \rangle $$ {#eq:ffm-conformal}
eşitliğini her $\mathbf{p} \in V$ ve $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ için sağlayan pürüzsüz bir $\lambda > 0$ fonksiyonu varsa **konform** (conformal) dönüşümdür. $\lambda(\mathbf{p})$ sayısı, $\mathbf{p}$ noktasındaki [ölçek çarpanı]{.idx}dır.
:::

::: lean def:ffm-conformal
:::

Konform bir dönüşüm her noktada bütün teğet vektörleri aynı $\lambda$ çarpanıyla uzatır. $\lambda^2$ çarpanı @eq:ffm-angle içinde sadeleşir, bu yüzden konform bir dönüşüm eğrilerin açılarını korur. Tersine, düzlemler arasında bütün açıları koruyan doğrusal bir dönüşüm, bir doğrusal izometrinin katıdır (@exr:ffm-angle-linear). Yani konform dönüşümler, açıları koruyan yerel difeomorfizmalardır. Yerel bir izometri, $\lambda = 1$ ile konformdur.

::: theorem thm:ffm-conformal-criterion (Haritalarda konform dönüşümler)
$\mathbf{x} \colon U \to S$ ve $\bar{\mathbf{x}} \colon U \to \bar S$ parametrizasyonlar olsun ve $\mu > 0$, $U$ üzerinde şu eşitlikleri sağlayan pürüzsüz bir fonksiyon olsun:
$$ \bar E = \mu^2 E , \qquad \bar F = \mu^2 F , \qquad \bar G = \mu^2 G . $$
O zaman $\boldsymbol{\varphi} = \bar{\mathbf{x}} \circ \mathbf{x}^{-1}$ dönüşümü $\lambda = \mu \circ \mathbf{x}^{-1}$ ile konformdur.
:::

::: proof
@thm:ffm-isometry-criterion teoreminin ispatı, $\mathbf{w} = a\,\mathbf{x}_u + b\,\mathbf{x}_v$ için $\lVert d\boldsymbol{\varphi}(\mathbf{w}) \rVert^2 = \bar E a^2 + 2\bar F ab + \bar G b^2 = \mu^2 \lVert \mathbf{w} \rVert^2$ verir. Kutuplaşma özdeşliği bunu @eq:ffm-conformal eşitliğine çevirir.
:::

## Stereografik ve Mercator izdüşümleri

::: proposition prop:ffm-stereographic-conformal (Stereografik izdüşüm konformdur)
@eq:rsf-stereo ile verilen stereografik izdüşüm $\pi_{\mathbf{n}}$, $S^2 \setminus \{ \mathbf{n} \}$ kümesinden $z = 0$ düzlemi üzerine konform bir dönüşümdür ve ölçek çarpanı $\lambda(x, y, z) = 1/(1 - z)$'dir.
:::

::: proof
@eq:rsf-stereo-inverse ile verilen stereografik $\mathbf{x}$ haritasını ve düzlemin $\bar{\mathbf{x}}(u, v) = (u, v, 0)$ haritasını alın. İkisi de $U = \mathbb{R}^2$ üzerindedir. O zaman $\bar{\mathbf{x}} \circ \mathbf{x}^{-1} = \pi_{\mathbf{n}}$ olur. $r^2 = u^2 + v^2$ ile @eq:rsf-stereo-metric, $E = G = 4/(1 + r^2)^2$ ve $F = 0$ verir. Ayrıca $\bar E = \bar G = 1$ ve $\bar F = 0$'dır. Böylece @thm:ffm-conformal-criterion, $\mu = (1 + r^2)/2$ ile uygulanır. $\mathbf{x}(u, v)$ noktasında $1 - z = 2/(1 + r^2)$ olduğundan $\mu = 1/(1 - z)$ bulunur.
:::

Ölçek çarpanı güney kutbunda $\frac12$'dir ve $\mathbf{n}$ yakınında sınırsız büyür. Stereografik izdüşüm ayrıca küre üzerindeki çemberleri çemberlere ya da doğrulara gönderir (@exr:ffm-stereo-circles). @fig:ffm-stereographic-circles bunlardan bazılarını gösteriyor.

::: figure fig:ffm-stereographic-circles {fig=g3-ffm-stereographic-circles width=1.0}
Solda: birim küre üzerinde üç çember, biri kuzey kutbu $\mathbf{n}$'den geçiyor. Sağda: bunların $\pi_{\mathbf{n}}$ altındaki görüntüleri, iki çember ve bir doğru. Ekvator kesikli birim çember olarak çizilmiştir.
:::

@prop:ffm-loxodrome içindeki $\psi(\varphi) = \ln\tan(\pi/4 + \varphi/2)$ yüksekliği, $(-\pi/2, \pi/2)$ aralığından $\mathbb{R}$ üzerine artan bir difeomorfizmadır ve $\psi' = 1/\cos\varphi$'dir. Şu kuralla verilen dönüşümü düşünün:
$$ \mathbf{x}(\theta, \varphi) \mapsto (\theta, \ \psi(\varphi)) $$ {#eq:ffm-mercator}
Bu dönüşüm, kürenin @eq:rsf-spherical ile verilen $C$ yarım meridyeni çıkarılmış kısmını düzlemin $0 < \theta < 2\pi$ şeridi üzerine gönderir ve **Mercator izdüşümü** (Mercator projection) adını alır. Meridyenler düşey doğrulara, paraleller yatay doğrulara gider. @fig:ffm-opening, meridyenler ve paraleller ağını iki resimde de gösteriyor.

::: proposition prop:ffm-mercator (Mercator izdüşümü konformdur)
Mercator izdüşümü $\lambda = 1/\cos\varphi$ ölçek çarpanıyla konformdur ve her loksodromu bir doğruya gönderir.
:::

::: proof
Şeridin $\bar{\mathbf{x}}(\theta, \varphi) = (\theta, \psi(\varphi), 0)$ haritasında $\bar{\mathbf{x}}_\theta = \mathbf{e}_1$ ve $\bar{\mathbf{x}}_\varphi = \mathbf{e}_2/\cos\varphi$ olur. Böylece $\bar E = 1$, $\bar F = 0$ ve $\bar G = 1/\cos^2\varphi$ bulunur. @eq:ffm-sphere gereğince bunlar $\mu = 1/\cos\varphi$ ile $\mu^2 E$, $\mu^2 F$ ve $\mu^2 G$'dir ve @thm:ffm-conformal-criterion uygulanır. @eq:ffm-loxodrome gereğince bir loksodrom $\theta = \theta_0 \pm \tan\beta\,\psi(\varphi)$ eşitliğini sağlar, dolayısıyla görüntüsü düzlemin $(X, Y)$ koordinatlarında $X = \theta_0 \pm Y\tan\beta$ doğrusunun bir parçasıdır.
:::

Mercator haritasında limandan hedefe bir doğru çizen ve bu doğrunun düşeyle yaptığı açıyı okuyan bir denizci, izleyeceği pusula rotasını bulmuş olur. 1569 tarihli bu haritanın denizcilerin haritası olmasının nedeni budur. Bedeli $1/\cos\varphi$ ölçek çarpanıdır: $60^\circ$ enleminde uzunluklar iki katına, alanlar $4$ katına çıkar. @exr:ffm-mercator-formulas bu sayılardan daha fazlasını hesaplar.

## Alan koruyan dönüşümler

::: definition def:ffm-equiareal (Alan koruyan dönüşüm)
$V \subseteq S$ açık olsun. Bir $\boldsymbol{\varphi} \colon V \to \bar S$ yerel difeomorfizması, $\boldsymbol{\varphi}$'nin birebir olduğu bir açık kümede bulunan ve @def:ffm-area içindeki gibi olan her $R$ bölgesi için $A(\boldsymbol{\varphi}(R)) = A(R)$ ise **alan koruyan** (equiareal) dönüşümdür.
:::

::: lean def:ffm-equiareal
:::

$\mathbf{x}$ ve $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ haritaları alınırsa, dönüşüm ancak ve ancak şu eşitlik sağlanırsa alan koruyandır:
$$ \bar E \bar G - \bar F^2 = EG - F^2 \quad \text{şu küme üzerinde: } U . $$ {#eq:ffm-equiareal}
Bu sağlanırsa @eq:ffm-area, $R = \mathbf{x}(Q)$ ve $\boldsymbol{\varphi}(R) = \bar{\mathbf{x}}(Q)$ için aynı alanı verir. Bir noktada sağlanmazsa, iki sürekli integrand o noktanın çevresindeki küçük bir $Q$ karesi üzerinde farklıdır ve alanlar da farklı olur.

::: theorem thm:ffm-archimedes (Arşimet'in izdüşümü alanı korur)
$Z = \{ x^2 + y^2 = 1, \ \lvert z \rvert < 1 \}$, birim kürenin çevresindeki açık silindir olsun. Kürenin iki kutbu çıkarılmış hâlini $Z$ üzerine gönderen
$$ \boldsymbol{\varphi}(x, y, z) = \Big( \frac{x}{\sqrt{x^2 + y^2}}, \ \frac{y}{\sqrt{x^2 + y^2}}, \ z \Big) $$
dönüşümü alan korur. Konform değildir.
:::

::: proof
Dönüşüm her noktayı $z$ ekseninden yatay olarak uzaklaştırıp $Z$ üzerine taşır. @eq:rsf-spherical haritasıyla $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ dönüşümü $\bar{\mathbf{x}}(\theta, \varphi) = (\cos\theta, \sin\theta, \sin\varphi)$ olur. Türevleri $(-\sin\theta, \cos\theta, 0)$ ve $(0, 0, \cos\varphi)$ olduğundan $\bar E = 1$, $\bar F = 0$ ve $\bar G = \cos^2\varphi$ bulunur. @eq:ffm-sphere gereğince iki haritada da $EG - F^2 = \cos^2\varphi$ olur ve @eq:ffm-equiareal sağlanır. Aynı türden ikinci bir harita $C$ yarım meridyenini örter. Dönüşüm konform değildir, çünkü $\bar E / E = 1/\cos^2\varphi$ ve $\bar G / G = \cos^2\varphi$ ekvatorun dışında birbirinden farklıdır.
:::

Paraleller $1/\cos\varphi$ çarpanıyla uzar, meridyenler $\cos\varphi$ çarpanıyla kısalır ve iki etki birbirini götürür. @fig:ffm-archimedes kürenin bir kuşağını ve görüntüsünü gösteriyor. $z_0 < z_1$ yükseklikleri arasındaki kuşak, yüksekliği $z_1 - z_0$ ve alanı $2\pi (z_1 - z_0)$ olan, silindirin bir bandına gider. Bu, @ex:ffm-cap kuralını ispatlar ve $z_0 = -1$, $z_1 = 1$ ile bütün küre için $4\pi$ verir. Arşimet her iki olguyu da *Küre ve Silindir Üzerine* adlı eserinde ispatladı. @sec:ffm-isometries ile düzleme açıldığında dönüşüm, Lambert'in alan koruyan dünya haritası olur (@exr:ffm-lambert).

::: figure fig:ffm-archimedes {fig=g3-ffm-archimedes width=0.7}
$Z$ silindirinin içindeki birim küre. Her nokta eksenden yatay olarak uzaklaşıp silindire taşınır. Kürenin gölgeli kuşağı ile silindir üzerindeki aynı yükseklikteki bandın alanları eşittir.
:::

## İkisi birden

::: theorem thm:ffm-conformal-equiareal (Konform ve alan koruyan dönüşümler)
Hem konform hem alan koruyan bir dönüşüm, yerel bir izometridir.
:::

::: proof
$\mathbf{x}$ ve $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$ haritalarını alın. @eq:ffm-push ve @eq:ffm-conformal gereğince $\mu = \lambda \circ \mathbf{x}$ ile $\bar E = \mu^2 E$, $\bar F = \mu^2 F$ ve $\bar G = \mu^2 G$ olur. Böylece $\bar E \bar G - \bar F^2 = \mu^4 (EG - F^2)$ bulunur. @eq:ffm-equiareal gereğince bu, pozitif olan $EG - F^2$'ye eşittir. Demek ki $\mu^4 = 1$ ve $\mu = 1$ olur ve @thm:ffm-isometry-criterion uygulanır.
:::

Yani kürenin bir parçasını düzleme gönderen hiçbir dönüşüm hem konform hem alan koruyan değildir, çünkü küre düzleme yerel izometrik değildir. Dünya'nın her haritası nelerden vazgeçeceğini seçer.

::: check chk:ffm-conformal
1. Düzlemin $(u, v) \mapsto (2u, 2v)$ dönüşümünün konform ama alan koruyan olmadığını gösterin.
2. Mercator izdüşümünün $45^\circ$ enlemindeki ölçek çarpanını ve orada alanları değiştirdiği çarpanı bulun.
:::
