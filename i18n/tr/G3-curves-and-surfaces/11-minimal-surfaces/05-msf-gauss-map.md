---
title: Minimal yüzeyin Gauss dönüşümü
source: content/G3-curves-and-surfaces/11-minimal-surfaces/05-msf-gauss-map.md
source_hash: "a3860a3f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Minimal bir yüzeyde iki asli eğrilik birbirinin ters işaretlisidir. Bu kısım, bunun Gauss dönüşümü için ne getirdiğini gösterir: dönüşüm $K \ne 0$ olan yerlerde açıları korur, eğrilik hiçbir zaman pozitif olmaz ve Enneper yüzeyinin toplam eğriliği $-4\pi$'dir.

## Konform Gauss dönüşümleri

$S$, $N$ [[gauss-map|Gauss dönüşümüne]] sahip minimal bir yüzey olsun. Her noktada $W_{\mathbf{p}} = -dN_{\mathbf{p}}$ şekil operatörü öz-eşlenik bir operatördür (@thm:gmap-self-adjoint). Bu yüzden $dN_{\mathbf{p}}$, $-k_1$ ve $-k_2$ özdeğerlerine sahip öz-eşlenik bir operatördür ve $H = 0$ koşulu $k_2 = -k_1$ demektir.

::: proposition prop:msf-nonpositive (Minimal yüzeylerde $K \le 0$ olur)
Minimal bir yüzeyin her noktasında $K = -k_1^2 \le 0$ olur ve $K = 0$ eşitliği bir noktada ancak ve ancak nokta düzlemsel ise sağlanır.
:::

::: proof
$k_2 = -k_1$ olduğundan $K = k_1 k_2 = -k_1^2$ bulunur. Bu, ancak ve ancak $k_1 = k_2 = 0$ ise $0$ olur ve bu düzlemsel noktanın tanımıdır.
:::

::: lean prop:msf-nonpositive
:::

::: theorem thm:msf-gauss-map-conformal (Gauss dönüşümü konformdur)
$S$ minimal bir yüzey olsun. O zaman her $\mathbf{a}, \mathbf{b} \in T_{\mathbf{p}}S$ için
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = -K(\mathbf{p}) \, \langle \mathbf{a}, \mathbf{b} \rangle . $$ {#eq:msf-gauss-conformal}
Yani $K \ne 0$ olan her noktanın yakınında Gauss dönüşümü, $S$'den birim küreye giden konform bir dönüşümdür ve @def:ffm-conformal tanımında $\mu^2 = -K$ olur.
:::

::: proof
$\mathbf{e}_1$, $\mathbf{e}_2$, asli doğrultulardan oluşan ortonormal bir taban olsun ve $dN_{\mathbf{p}}(\mathbf{e}_1) = -k_1\mathbf{e}_1$, $dN_{\mathbf{p}}(\mathbf{e}_2) = k_1\mathbf{e}_2$ olsun. $\mathbf{a} = a_1\mathbf{e}_1 + a_2\mathbf{e}_2$ ve $\mathbf{b} = b_1\mathbf{e}_1 + b_2\mathbf{e}_2$ için
$$ \langle dN_{\mathbf{p}}(\mathbf{a}), dN_{\mathbf{p}}(\mathbf{b}) \rangle = \langle -k_1 a_1\mathbf{e}_1 + k_1 a_2\mathbf{e}_2, \ -k_1 b_1\mathbf{e}_1 + k_1 b_2\mathbf{e}_2 \rangle = k_1^2 (a_1 b_1 + a_2 b_2) . $$
@prop:msf-nonpositive gereğince $k_1^2 = -K$ olur. $K \ne 0$ olan yerlerde $dN_{\mathbf{p}}$ tersinirdir, bu yüzden @thm:rsf-inverse-function gereğince $N$ orada yerel bir difeomorfizmadır ve @eq:msf-gauss-conformal, @def:ffm-conformal tanımındaki koşuldur.
:::

::: lean thm:msf-gauss-map-conformal
:::

Kısmi bir karşıt da doğrudur. Her $\mathbf{a}$ için $\lvert dN_{\mathbf{p}}(\mathbf{a}) \rvert = \mu \lvert \mathbf{a} \rvert$ ve $\mu > 0$ ise $k_1^2 = k_2^2 = \mu^2$ olur, yani $k_2 = -k_1$ ya da $k_2 = k_1$ bulunur. Gauss dönüşümü konform olan bir yüzey ya minimaldir ya da yalnızca göbek noktalarından oluşur ve küre, ikinci türden bir yüzeydir.

## Verilerden eğrilik

Weierstrass verileriyle tanımlanan yüzey için @eq:msf-normal, $N = \boldsymbol{\sigma} \circ g$ olduğunu söyler. Burada $\boldsymbol{\sigma}$, @eq:rsf-stereo-inverse eşitliğindeki stereografik haritadır. Bu, $K$'yi kapalı bir biçimde verir.

::: proposition prop:msf-curvature-data (Veri yüzeyinin eğriliği)
$(f, g)$ Weierstrass verisiyle tanımlanan yüzeyin regüler noktalarında
$$ K = -\bigg( \frac{4 \, \lvert g' \rvert}{\lvert f \rvert \, (1 + \lvert g \rvert^2)^2} \bigg)^2 . $$ {#eq:msf-curvature}
:::

::: proof
$g = a + ib$ yazalım ve bunu düzlemin $(u, v) \mapsto (a, b)$ dönüşümü olarak düşünelim. @eq:msf-polynomial gereğince $a_u + ib_u = g'$ ve $a_v + ib_v = ig'$ olur. Bu dönüşümün kısmi türevler matrisi, $\lvert g' \rvert$ ile bir dönmenin çarpımıdır ve tüm uzunlukları $\lvert g' \rvert$ çarpanıyla değiştirir. @eq:rsf-stereo-metric gereğince $\boldsymbol{\sigma}$ uzunlukları $2/(1 + \lvert g \rvert^2)$ çarpanıyla değiştirir. Böylece $(N \circ \mathbf{x})_u$ vektörünün uzunluğu $2\lvert g' \rvert/(1 + \lvert g \rvert^2)$ olur, $\mathbf{x}_u$ vektörünün uzunluğu ise $\lambda = \frac12 \lvert f \rvert (1 + \lvert g \rvert^2)$ olur. @eq:msf-gauss-conformal eşitliğinde $\mathbf{a} = \mathbf{b} = \mathbf{x}_u$ alırsak şunu buluruz:
$$ -K = \frac{\lVert dN(\mathbf{x}_u) \rVert^2}{\lVert \mathbf{x}_u \rVert^2} = \frac{4\lvert g' \rvert^2}{(1 + \lvert g \rvert^2)^2} \cdot \frac{4}{\lvert f \rvert^2 (1 + \lvert g \rvert^2)^2} . $$
Bu, @eq:msf-curvature eşitliğidir.
:::

Yani yüzeyin düzlemsel noktaları $g'$ fonksiyonunun sıfırlarıdır. $(f, z)$ verisi için hiç sıfır yoktur ve $\boldsymbol{\sigma}$ ile $z \mapsto z$ birebir olduğundan Gauss dönüşümü de birebirdir.

## Enneper yüzeyinin toplam eğriliği

::: proposition prop:msf-enneper-total (Enneper yüzeyinin toplam eğriliği)
$D_R$, @ex:msf-enneper-data örneğindeki haritada $u^2 + v^2 \le R^2$ diski olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_{D_R} K \, dA = -\frac{4\pi R^2}{1 + R^2} , $$
ve bu değer $R \to \infty$ iken $-4\pi$'ye yakınsar. Gauss dönüşümü $D_R$'yi, alanı $4\pi R^2/(1 + R^2)$ olan bir küresel kalotun üzerine birebir gönderir, yüzeyin tamamını ise kuzey kutbu çıkarılmış kürenin üzerine gönderir.
:::

::: proof
$f = 1$, $g = z$ ve $r^2 = u^2 + v^2$ için @eq:msf-curvature, $K = -16/(1 + r^2)^4$ verir ve $dA = \lambda^2 \, du \, dv$ ile $\lambda^2 = (1 + r^2)^2/4$ olur. Kutupsal koordinatlarda şu bulunur:
$$ \iint_{D_R} K \, dA = -\int_0^{2\pi} \!\! \int_0^R \frac{4 r}{(1 + r^2)^2} \, dr \, d\theta = -8\pi \Big[ -\frac{1}{2(1 + r^2)} \Big]_0^R = -\frac{4\pi R^2}{1 + R^2} . $$
@eq:msf-normal gereğince $N$, $r = R$ çemberini küre üzerinde yüksekliği $(R^2 - 1)/(R^2 + 1)$ olan çembere, $D_R$ diskini de bunun altında kalan kalota gönderir. @ex:ffm-cap gereğince bu kalotun alanı $2\pi \big( 1 + (R^2 - 1)/(R^2 + 1) \big) = 4\pi R^2/(1 + R^2)$ olur.
:::

Yani diskin toplam eğriliği, Gauss görüntüsünün alanının eksi işaretlisidir; @thm:gcv-area-ratio da yönlendirmeyi ters çeviren bir Gauss dönüşümü için bunu öngörür. Yüzeyin bir parçası ve görüntüsü @fig:msf-gauss-map içindeki resimdedir. Enneper yüzeyinin tamamının toplam eğriliği $-4\pi$'dir; bunun mutlak değeri kürenin alanıdır. Osserman 1964'te, toplam eğriliği sonlu olan tam bir minimal yüzeyin toplam eğriliğinin, bir $m \ge 0$ tam sayısı için $-4\pi m$ olduğunu ispatladı. Ayrıca bu yüzeyin Gauss dönüşümünün, stereografik haritada okunduğunda, $m$ dereceli rasyonel bir fonksiyon olduğunu da ispatladı [@osserman1964].

::: figure fig:msf-gauss-map {fig=g3-msf-gauss-map width=1.0}
Solda: @ex:msf-enneper-data örneğindeki haritada $r \le 1.2$ için Enneper yüzeyi, $r = 0.4$, $0.8$, $1.2$ çemberleri ve altı ışınla birlikte. Sağda: Gauss dönüşümü altındaki görüntü, kürenin bir kalotu. Çemberler ve ışınlar enlem çemberlerine ve meridyenlere gider ve hâlâ dik açıyla kesişirler.
:::

::: check chk:msf-gauss-map
1. @ex:msf-enneper-data örneğindeki haritada Enneper yüzeyinin orijinindeki $K$ değerini bulun.
2. Helikoidin Gauss dönüşümü neden birebir olmaz?
3. Hangi $R$ için Enneper yüzeyinin $D_R$ diskinin toplam eğriliği $-2\pi$ olur?
:::
