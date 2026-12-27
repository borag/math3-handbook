---
title: Yarı düzlem
source: content/G2-classical-geometry/11-disc-half-plane/04-pdh-half-plane.md
source_hash: "82bef605"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim çemberi bir doğruya götüren bir Möbius dönüşümü, diski bir yarı düzleme götürür. Bu, hiperbolik düzlemin ikinci bir resmini verir. Bu resimde izometriler gerçek matrislerdir.

::: definition def:pdh-half-plane (Yarı düzlem modeli)
$\mathbb{U} = \{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$ ve $\psi(z) = i (1 + z)/(1 - z)$ olsun. $\mathbb{D}$'nin $d(\psi z, \psi w) = d(z, w)$ uzaklığıyla donatılmış ve doğruları $\mathbb{D}$'nin doğrularının görüntüleri olan $\mathbb{U}$ kümesine **yarı düzlem modeli** (half-plane model) denir.
:::

::: lean def:pdh-half-plane
:::

$\psi$'ye Cayley dönüşümü deriz. $\mathbb{U}$'nun ideal noktaları gerçek sayılar ve $\infty$ noktasıdır.

::: proposition prop:pdh-cayley-map (Cayley dönüşümü) {lean="none: this library has not stated it yet"}
$\psi$ bir Möbius dönüşümüdür ve $\mathbb{C} \setminus \{ 1 \}$ kümesindeki $z$ ve $w$ için şu eşitlikler geçerlidir:
$$\operatorname{Im} \psi(z) = \frac{1 - |z|^2}{|1 - z|^2}, \qquad \psi(z) - \psi(w) = \frac{2 i (z - w)}{(1 - z)(1 - w)}.$$
Böylece $\psi$, $\mathbb{D}$'yi $\mathbb{U}$'nun üzerine, birim çemberi de $\infty$ ile birlikte gerçek doğrunun üzerine götürür. $0$, $1$, $-1$ noktalarını $i$, $\infty$, $0$ noktalarına götürür.
:::

::: proof
$\psi(z) = i(1 + z)/(1 - z)$ ifadesini $(1 - \overline{z})/(1 - \overline{z})$ ile çarpın. Pay $i(1 + z - \overline{z} - |z|^2)$ olur, bunun sanal kısmı $1 - |z|^2$'dir; payda da $|1 - z|^2$ olur. İkinci formül için $(1 + z)(1 - w) - (1 + w)(1 - z) = 2(z - w)$ eşitliğini kullanın. Böylece $\operatorname{Im} \psi(z) > 0$ ancak ve ancak $|z| < 1$ ise doğrudur ve $\psi$, $\mathbb{D}$'yi $\mathbb{U}$'nun içine götürür. Tersi olan $w \mapsto (w - i)/(w + i)$ dönüşümü $\mathbb{U}$'yu $\mathbb{D}$'nin içine götürür, çünkü $\operatorname{Im} w > 0$ iken $|w - i| < |w + i|$ olur.
:::

## Uzaklık ve doğrular

::: theorem thm:pdh-distance-half-plane (Yarı düzlemde uzaklık)
$\mathbb{U}$ içindeki $z$ ve $w$ için şu eşitlik geçerlidir:
$$\cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w}.$$
:::

::: proof
$z = \psi(\zeta)$ ve $w = \psi(\omega)$ olsun. @prop:pdh-cayley-map gereğince
$$\frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} = \frac{4 |\zeta - \omega|^2}{|1 - \zeta|^2 |1 - \omega|^2} \cdot \frac{|1 - \zeta|^2 |1 - \omega|^2}{2 (1 - |\zeta|^2)(1 - |\omega|^2)} = \frac{2 |\zeta - \omega|^2}{(1 - |\zeta|^2)(1 - |\omega|^2)},$$
olur ve bu, @prop:pdh-distance-disc gereğince $\cosh d(\zeta, \omega) - 1$'e eşittir.
:::

::: lean thm:pdh-distance-half-plane
:::

Sanal eksen üzerindeki, $0 < a < b$ olmak üzere $i a$ ve $i b$ noktaları için formül $\cosh d = (a^2 + b^2)/(2ab) = \cosh \ln(b/a)$ verir, yani şu eşitlik geçerlidir:
$$d(i a, i b) = \ln \frac{b}{a}.$$
Özel olarak $d(i, 2i) = \ln 2$ olur ve gerçek eksen her noktadan sonsuz uzaktadır. $\psi$ bir Möbius dönüşümü olduğu için açıları korur ve genelleştirilmiş çemberleri genelleştirilmiş çemberlere götürür. $\mathbb{D}$'nin doğruları birim çemberi dik açıyla keser, bu yüzden $\mathbb{U}$'nun doğruları, gerçek doğruyu dik açıyla kesen genelleştirilmiş çemberlerin $\mathbb{U}$ içinde kalan parçalarıdır. Bunlar, @fig:pdh-half-plane içindeki resimde olduğu gibi, düşey yarı doğrular ve merkezleri gerçek doğru üzerinde olan yarım çemberlerdir.

::: figure fig:pdh-half-plane {fig=g2-pdh-half-plane width=0.9}
Solda: $\mathbb{D}$'nin doğruları ve $-1$'den $1$'e giden çap (vurgulu). Sağda: bunların $\psi$ Cayley dönüşümü altındaki görüntüleri. Vurgulu çap sanal eksen olur, ucu $1$ olan doğrular da düşey yarı doğrular olur.
:::

## İzometriler

::: theorem thm:pdh-half-plane-isometries (Yarı düzlemin izometrileri) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{U}$'nun izometrileri, $a$, $b$, $c$, $d$ gerçek olmak üzere
$$z \mapsto \frac{a z + b}{c z + d} \quad (ad - bc > 0) \qquad \text{ve} \qquad z \mapsto \frac{a \overline{z} + b}{c \overline{z} + d} \quad (ad - bc < 0),$$
dönüşümleridir. Birinci türdekiler yönü korur ve $\mathrm{PSL}_2(\mathbb{R}) = \mathrm{SL}_2(\mathbb{R}) / \{ \pm I \}$ grubuna izomorf bir grup oluşturur.
:::

::: proof
Gerçek $a$, $b$, $c$, $d$ ve $T(z) = (az + b)/(cz + d)$ için şu eşitlikler geçerlidir:
$$\operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2}, \qquad T(z) - T(w) = \frac{(ad - bc)(z - w)}{(cz + d)(cw + d)}.$$
$ad - bc > 0$ ise birinci formül $T$'nin $\mathbb{U}$'yu kendi içine götürdüğünü gösterir; o zaman çarpanlar @thm:pdh-distance-half-plane teoremindeki formülde sadeleşir, dolayısıyla $T$ bir izometridir. $z \mapsto -\overline{z}$ yansıması bir izometridir ve ikinci türden bir dönüşüm, bu yansımadan sonra uygulanan birinci türden bir dönüşümdür, çünkü $(a \overline{z} + b)/(c \overline{z} + d) = (-a(-\overline{z}) + b)/(-c(-\overline{z}) + d)$ olur.

Tersine, her izometri en çok üç yansımanın çarpımıdır (@thm:hyb-three-reflections), bu yüzden $\mathbb{U}$'nun her yansımasının ikinci biçimde olduğunu göstermek yeter. $\mathbb{D}$'nin bir yansıması, $\mathbb{D}$'nin bir $K$ doğrusuna göre $\iota$ evirtimidir (@thm:pdh-disc-isometric). $\psi \iota \psi^{-1}$ dönüşümü anti-Möbius'tur, $\psi(K)$ genelleştirilmiş çemberinin her noktasını sabit tutar ve birim dönüşüm değildir. $\psi(K)$'ya göre evirtim de aynı özelliklere sahiptir. İkisinin çarpımı, $\psi(K)$'nın üç noktasını sabit tutan bir Möbius dönüşümüdür, yani @prop:pdh-three-points gereğince birim dönüşümdür; dolayısıyla yansıma $\psi(K)$'ya göre evirtimdir. Merkezi $x_0$ ve yarıçapı $r$ olan yarım çember için bu dönüşüm şudur:
$$z \mapsto x_0 + \frac{r^2}{\overline{z} - x_0} = \frac{x_0 \overline{z} + r^2 - x_0^2}{\overline{z} - x_0},$$
ve determinantı $-r^2 < 0$'dır. $\operatorname{Re} z = x_0$ düşey doğrusu için bu dönüşüm $z \mapsto 2x_0 - \overline{z}$'dir ve determinantı $-1$'dir.

Gerçek matrisler @thm:pdh-inversive-mobius teoremindeki gibi etki eder ve gerçek matrislerin çarpımı gerçektir, determinantı da determinantların çarpımıdır. Böylece izometriler listedeki dönüşümlerdir. Determinantı pozitif olan gerçek bir matris, $\mathrm{SL}_2(\mathbb{R})$ içindeki bir matrisin pozitif bir katıdır ve $\mathrm{SL}_2(\mathbb{R})$'nin iki matrisi ancak biri ötekinin $\pm 1$ katıysa aynı dönüşümü verir (@prop:pmap-pgl-kernel).
:::

@thm:hyb-classification teoremindeki üç tür $\mathbb{U}$ içinde kolayca görülür. $z \mapsto z + 1$ dönüşümü yalnızca $\infty$'u sabit tutar, bu yüzden paraboliktir. $z \mapsto 2z$ dönüşümü $0$ ve $\infty$ ideal noktalarını sabit tutar, bu yüzden sanal eksen boyunca $\ln 2$ kadar bir ötelemedir. $z \mapsto (z \cos \theta + \sin \theta)/(-z \sin \theta + \cos \theta)$ dönüşümü $i$'yi sabit tutar, bu yüzden eliptiktir. $i$'deki türevi $e^{2i\theta}$ olduğundan, $i$ etrafında $2\theta$ açısıyla bir dönmedir.

## Çapraz orandan uzaklık

::: proposition prop:pdh-distance-cross-ratio (Uzaklık ve çapraz oran) {lean="none: this library has not stated it yet"}
$z \ne w$ noktaları $\mathbb{U}$ içinde olsun ve $p$ ile $q$, bu noktalardan geçen doğrunun uçları olsun. O zaman
$$d(z, w) = \big| \ln (z, w; p, q) \big|,$$
olur; burada çapraz oran, karmaşık sayılar için @def:pmap-cross-ratio tanımındaki çapraz orandır.
:::

::: proof
Birinci türden bir $T$ izometrisi $p$ ve $q$ noktalarını $0$ ve $\infty$ noktalarına götürür. Gerçek $p$ ve $q$ için determinantı pozitif yapan işaretle $T(z) = \pm (z - p)/(z - q)$ alın; $q = \infty$ ise $T(z) = z - p$, $p = \infty$ ise $T(z) = -1/(z - q)$ alın. $T$ uzaklığı ve çapraz oranı korur (@thm:pmap-cross-ratio-invariant). $T z$ ve $T w$ noktalarından geçen doğrunun uçları $0$ ve $\infty$'dur, yani bu doğru sanal eksendir ve $T z = i a$, $T w = i b$ olur. @lem:pmap-cross-ratio-coordinates gereğince
$$(ia, ib; 0, \infty) = \frac{0 - ia}{0 - ib} = \frac{a}{b},$$
ve $d(ia, ib) = |\ln(b/a)|$ olur.
:::

::: check chk:pdh-half-plane
1. $\mathbb{U}$ içinde $d(i, 1 + i)$ uzaklığını bulun.
2. $\mathbb{U}$'nun $-1 + i$ ve $1 + i$ noktalarından geçen doğrusunu ve uçlarını bulun.
3. $z \mapsto -1/z$ dönüşümünün $\mathbb{U}$'nun bir izometrisi olduğunu gösterin ve sabit noktasını bulun.
:::
