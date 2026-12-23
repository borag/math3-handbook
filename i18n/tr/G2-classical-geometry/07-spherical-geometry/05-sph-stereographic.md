---
title: Stereografik izdüşüm
source: content/G2-classical-geometry/07-spherical-geometry/05-sph-stereographic.md
source_hash: "8699b0f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Stereografik izdüşüm küreyi düzleme götürür. Açıları korur ve çemberleri çemberlere götürür. $\mathbb{R}^3$ içindeki $x_3 = 0$ düzlemini $\mathbb{R}^2$ ile özdeşleştiririz ve kuzey kutbunu $N = (0, 0, 1)$ diye yazarız.

::: definition def:sph-stereographic (Stereografik izdüşüm)
$x$ noktasını, $N$ ile $x$'ten geçen doğrunun $x_3 = 0$ düzlemiyle kesiştiği noktaya götüren $s : S^2 \setminus \{ N \} \to \mathbb{R}^2$ dönüşümüne kürenin $N$'den **stereografik izdüşüm**ü (stereographic projection) denir:
$$s(x) = \frac{(x_1, x_2)}{1 - x_3}.$$
:::

::: lean def:sph-stereographic
:::

Doğrunun $N + t(x - N)$ noktasının üçüncü koordinatı $t = 1/(1 - x_3)$ için $0$ olur ve bu, formülü verir. $r^2 = u^2 + v^2$ olsun. Ters dönüşüm şudur:
$$s^{-1}(u, v) = \frac{(2u, \, 2v, \, r^2 - 1)}{r^2 + 1}.$$
Bunu kontrol etmek için sağdaki vektörün uzunluğunun $1$ olduğuna bakın, çünkü $4r^2 + (r^2 - 1)^2 = (r^2 + 1)^2$'dir. Bu vektörün üçüncü koordinatından $1 - x_3 = 2/(r^2 + 1)$ çıkar, bu yüzden $s$ onu $(u, v)$ noktasına götürür. Demek ki $s$, $S^2 \setminus \{ N \}$ kümesinden düzleme birebir ve örten bir dönüşümdür. Ekvatoru sabit tutar ve güney yarım küreyi birim diskin içine götürür. @fig:sph-stereographic içindeki resim dönüşümü gösterir.

::: figure fig:sph-stereographic {fig=g2-sph-stereographic width=1}
(a) $N$ noktasından geçen bir kesit: $N$'den $x$'e çizilen doğru $x_3 = 0$ düzlemiyle $s(x)$ noktasında kesişir. (b) $N$'den geçen $C_1$ çemberi bir doğruya, $C_2$ çemberi bir çembere gider. Resmi çizen program iki görüntüyü de kontrol eder.
:::

## Çemberler çemberlere gider

Küre üzerindeki bir çember, $S^2$ ile $\alpha x_1 + \beta x_2 + \gamma x_3 = h$ düzleminin kesişimidir. Burada $\alpha^2 + \beta^2 + \gamma^2 = 1$ ve $|h| < 1$'dir. $h = 0$ ise çember bir büyük çemberdir. Çember ancak ve ancak $\gamma = h$ ise $N$'den geçer.

::: theorem thm:sph-stereographic-circles (Stereografik izdüşüm ve çemberler) {lean="none: Mathlib has stereographic projection, but not its action on circles"}
$C$, yukarıdaki gibi $S^2$'nin $\alpha x_1 + \beta x_2 + \gamma x_3 = h$ düzlemindeki çemberi olsun.

1. $C$ çemberi $N$ noktasından geçiyorsa $s$, $C \setminus \{ N \}$ kümesini $\alpha u + \beta v = h$ doğrusunun üzerine örten biçimde götürür.
2. $C$ çemberi $N$ noktasından geçmiyorsa $s$, $C$ çemberini merkezi $(\alpha, \beta)/(h - \gamma)$ ve yarıçapı $\sqrt{1 - h^2} / |\gamma - h|$ olan çemberin üzerine örten biçimde götürür.
:::

::: proof
Düzlemin bir $(u, v)$ noktası ancak ve ancak $s^{-1}(u, v)$ düzlemin denklemini sağlıyorsa $C$'nin bir noktasının görüntüsüdür. Bu denklemi $r^2 + 1$ ile çarpın:
$$2\alpha u + 2\beta v + \gamma (r^2 - 1) = h (r^2 + 1), \quad \text{yani} \quad (\gamma - h) r^2 + 2\alpha u + 2\beta v - (\gamma + h) = 0.$$
(1) $\gamma = h$ ise denklem $\alpha u + \beta v = h$ olur. Bu bir doğrudur, çünkü $\alpha^2 + \beta^2 = 1 - h^2 > 0$'dır.

(2) $\gamma \ne h$ ise $\gamma - h$ ile bölün ve tam kareleri oluşturun:
$$\Bigl( u + \frac{\alpha}{\gamma - h} \Bigr)^2 + \Bigl( v + \frac{\beta}{\gamma - h} \Bigr)^2 = \frac{(\gamma + h)(\gamma - h) + \alpha^2 + \beta^2}{(\gamma - h)^2} = \frac{1 - h^2}{(\gamma - h)^2}.$$
Sağ taraf pozitiftir, bu yüzden bu denklem teoremde belirtilen çemberi verir.
:::

Bir büyük çemberin görüntüsü, $0$ noktasından geçen bir doğru ya da birim çemberle çapça karşıt iki noktada kesişen bir çemberdir (@exr:sph-stereo-angles). İspatın adımları tersine çevrilebilir, bu yüzden düzlemin her doğrusu ve her çemberi kürenin bir çemberinin görüntüsüdür.

## Açılar korunur

İki eğrinin ortak bir noktadaki açısı, eğrilerin o noktadaki teğet vektörleri arasındaki açıdır. Bu açıları koruyan bir dönüşüme konform denir.

::: theorem thm:sph-stereographic-conformal (Stereografik izdüşüm açıları korur) {lean="none: Mathlib has stereographic projection, but not the fact that it keeps angles"}
$S^2 \setminus \{ N \}$ üzerinde iki eğri $\theta$ açısıyla kesişiyorsa bunların $s$ altındaki görüntüleri de $\theta$ açısıyla kesişir.
:::

::: proof
Aynı iddiayı $F = s^{-1}$ için ispatlamak yeterlidir, çünkü o zaman $s \circ \gamma$ eğrileri için de geçerli olur. $D = r^2 + 1$ olsun. $F$ formülünün türevi alınınca şu bulunur:
$$\frac{\partial F}{\partial u} = \frac{2}{D^2} \bigl( 1 + v^2 - u^2, \, -2uv, \, 2u \bigr), \qquad \frac{\partial F}{\partial v} = \frac{2}{D^2} \bigl( -2uv, \, 1 + u^2 - v^2, \, 2v \bigr).$$
$p = 1 + v^2$ ve $q = u^2$ ile, birinci vektörün çarpanı atılmış hâlinin karesi $(p - q)^2 + 4u^2 v^2 + 4u^2 = (p - q)^2 + 4pq = (p + q)^2 = D^2$ olur. Yani iki vektörün de uzunluğu $2/D$'dir. İç çarpımları şudur:
$$\frac{4}{D^4} \bigl( -2uv(1 + v^2 - u^2) - 2uv(1 + u^2 - v^2) + 4uv \bigr) = 0.$$
Demek ki $F$'nin $(u, v)$ noktasındaki türevi, uzunlukları ve açıları koruyan bir doğrusal dönüşümün $2/D$ katıdır. Zincir kuralı gereğince bu dönüşüm, iki eğrinin ortak bir noktadaki teğet vektörlerini görüntülerinin teğet vektörlerine götürür, bu yüzden açı aynı kalır.
:::

$2/(r^2 + 1)$ çarpanı birim çember üzerinde $1$'dir ve uzaklaştıkça $0$'a yakınsar, bu yüzden izdüşüm uzunlukları korumaz.

## Düzlemde antipodal dönüşüm

Düzlemin noktalarını $z = u + iv$ karmaşık sayıları olarak yazın, böylece $s(x) = (x_1 + i x_2)/(1 - x_3)$ olur. O zaman $|s(x)|^2 = (1 - x_3^2)/(1 - x_3)^2 = (1 + x_3)/(1 - x_3)$ olur ve kısa bir hesap şunu verir:
$$s(-x) = -\frac{x_1 + i x_2}{1 + x_3} = -\frac{1}{\overline{s(x)}}.$$
Aynı biçimde, ekvatora göre $(x_1, x_2, x_3) \mapsto (x_1, x_2, -x_3)$ yansıması $z \mapsto 1/\bar{z}$ dönüşümü, yani birim çembere göre evirtim olur. Bölüm 11 bu tür dönüşümleri hiperbolik düzlemin hareketleri olarak kullanır.

::: check chk:sph-stereographic
1. $s(1, 0, 0)$, $s(0, 0, -1)$ ve $s(0, 3/5, 4/5)$ değerlerini hesaplayın.
2. Ekvatorun görüntüsü nedir? Bir meridyenin görüntüsü nedir?
3. $s^{-1}(1, 1)$ değerini hesaplayın.
:::
