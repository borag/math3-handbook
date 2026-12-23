---
title: Uzunluk, alan ve çemberler
source: content/G2-classical-geometry/11-disc-half-plane/05-pdh-metric.md
source_hash: "ff3eab8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Modellerdeki uzaklık hiperboloitten gelir. Şimdi eğrileri ve bölgeleri modellerin kendisinde ölçeriz: bir Öklid integrali ve sınıra yaklaştıkça büyüyen bir ağırlık kullanırız.

## Uzunluk

::: definition def:pdh-length (Hiperbolik uzunluk)
$\gamma \colon [a, b] \to \mathbb{U}$ sürekli türevli bir eğri olsun. $|dz| / \operatorname{Im} z$ ifadesine **hiperbolik uzunluk elemanı** (hyperbolic length element) denir ve eğrinin uzunluğu şudur:
$$L(\gamma) = \int_a^b \frac{|\gamma'(t)|}{\operatorname{Im} \gamma(t)} \, dt.$$
$\mathbb{D}$ içinde uzunluk elemanı $2 |dz| / (1 - |z|^2)$'dir.
:::

::: lean def:pdh-length
:::

İki eleman Cayley dönüşümü altında uyuşur. @prop:pdh-cayley-map gereğince $\psi'(z) = 2i/(1 - z)^2$ olur, dolayısıyla şu eşitlik geçerlidir:
$$\frac{|\psi'(z)|}{\operatorname{Im} \psi(z)} = \frac{2}{|1 - z|^2} \cdot \frac{|1 - z|^2}{1 - |z|^2} = \frac{2}{1 - |z|^2}.$$
Birinci türden bir $T$ izometrisi için, @thm:pdh-half-plane-isometries ispatı gereğince $|T'(z)| = (ad - bc)/|cz + d|^2 = \operatorname{Im} T(z) / \operatorname{Im} z$ olur; $z \mapsto -\overline{z}$ yansıması da $|dz|$ ile $\operatorname{Im} z$ değerlerini korur. Yani izometriler her eğrinin uzunluğunu korur.

::: theorem thm:pdh-geodesics-shortest (Doğru parçaları en kısadır) {lean="none: the proof is long and is left to a later pass"}
$z$'den $w$'ye giden her eğrinin uzunluğu en az $d(z, w)$'dir. Doğrunun $z$'den $w$'ye giden parçasının uzunluğu $d(z, w)$'dir ve parametre değişikliği farkıyla bu uzunlukta tek eğri odur.
:::

::: proof
$z$ ve $w$ noktalarından geçen doğruyu bir izometriyle sanal eksene taşıyın; böylece $y_1 < y_2$ olmak üzere $z = i y_1$ ve $w = i y_2$ olur. $\gamma = x + i y$ yazın. O zaman
$$L(\gamma) = \int_a^b \frac{\sqrt{x'^2 + y'^2}}{y} \, dt \ \ge\ \int_a^b \frac{|y'|}{y} \, dt \ \ge\ \int_a^b \frac{y'}{y} \, dt = \ln \frac{y_2}{y_1} = d(z, w).$$
İlk adımda eşitlik için $x' = 0$ gerekir, yani $\gamma$ sanal eksende kalır. İkinci adımda eşitlik için $y' \ge 0$ gerekir, yani $\gamma$ doğru parçası boyunca bir kez yukarı çıkar.
:::

Demek ki, kürede büyük çemberler gibi, hiperbolik düzlemin doğruları da onun jeodezikleridir.

## Alan

::: definition def:pdh-area (Hiperbolik alan)
$\mathbb{U}$ içindeki bir $R$ bölgesi için şu sayıya $R$'nin **hiperbolik alan**ı (hyperbolic area) denir:
$$\operatorname{area}(R) = \iint_R \frac{dx \, dy}{y^2}.$$
$\mathbb{D}$ içinde bu alan $\iint 4 \, dx \, dy / (1 - |z|^2)^2$'dir.
:::

::: lean def:pdh-area
:::

Bir $T$ Möbius dönüşümü küçük alanları $|T'(z)|^2$ ile çarpar, çünkü türevi bir dönme ile $|T'(z)|$ oranında bir homotetidir. $|T'(z)| = \operatorname{Im} T(z) / \operatorname{Im} z$ olduğundan izometriler alanı korur. Cayley dönüşümü, uzunluktakiyle aynı hesapla $\mathbb{D}$ ağırlığını $\mathbb{U}$ ağırlığına çevirir.

::: theorem thm:pdh-area-defect (Alan ve eksiklik) {lean="none: the proof needs the hyperbolic area as an integral, and it is long"}
Açıları $\alpha$, $\beta$, $\gamma$ olan bir hiperbolik üçgenin alanı, onun $\pi - \alpha - \beta - \gamma$ eksikliğine eşittir (@def:hyb-defect). Bu, bazı köşeler ideal nokta olduğunda da, oralarda açı $0$ alınarak geçerlidir.
:::

::: proof
Önce bir köşe $\infty$ ideal noktası olsun. $\infty$'daki iki kenar düşey yarı doğrulardır, üçüncü kenar da bir yarım çember üzerindedir. $k > 0$ ve $t$ gerçek olmak üzere bir izometri olan $z \mapsto kz + t$ dönüşümünden sonra yarım çember birim çember olur ve sonlu köşeler, $\alpha$ ile $\beta$ bu köşelerdeki açılar olmak üzere, $e^{i(\pi - \alpha)}$ ve $e^{i\beta}$ olur. O zaman $x = \cos \theta$ ile şu eşitlik geçerlidir:
$$\operatorname{area} = \int_{-\cos \alpha}^{\cos \beta} \int_{\sqrt{1 - x^2}}^{\infty} \frac{dy}{y^2} \, dx = \int_{-\cos \alpha}^{\cos \beta} \frac{dx}{\sqrt{1 - x^2}} = \int_{\beta}^{\pi - \alpha} d\theta = \pi - \alpha - \beta,$$

Şimdi $ABC$, açıları $\alpha$, $\beta$, $\gamma$ olan bir üçgen olsun. $AC$ kenarını $C$'nin ötesine, $P$ ucuna kadar uzatın. $ABP$ üçgeni, yalnızca $BC$ boyunca kesişen $ABC$ ve $CBP$ üçgenlerinin birleşimidir. $\delta$, $CBP$ üçgeninin $B$'deki açısı olsun. $CBP$ üçgeninin $C$'deki açısı $\pi - \gamma$'dır. İlk durum gereğince şu eşitlik geçerlidir:
$$\operatorname{area}(ABC) = (\pi - \alpha - (\beta + \delta)) - (\pi - (\pi - \gamma) - \delta) = \pi - \alpha - \beta - \gamma.$$
$C$ ideal ise hemen ilk durumu kullanın. $A$ ideal, $B$ ve $C$ ideal değilse köşeleri yeniden adlandırın.
:::

İlk durumda $e^{i\beta}$ köşesindeki açı $\beta$'dır. $e^{i\beta}$ noktasına giden yarıçap çembere diktir, düşey kenar da gerçek eksene diktir. Dolayısıyla kenar ile çember arasındaki açı, yarıçap ile gerçek eksen arasındaki açıya eşittir. Teorem Bölüm 10'un sorusunu yanıtlar: bir küresel üçgenin fazlalığı onun alanı olduğu gibi (@thm:sph-girard), bir üçgenin eksikliği de onun alanıdır.

## Çemberler

::: theorem thm:pdh-circles (Hiperbolik çemberler) {lean="none: this library has not stated it yet"}
$\mathbb{D}$ içinde ve $\mathbb{U}$ içinde her hiperbolik çember bir Öklid çemberidir ve modelin içindeki her Öklid çemberi bir hiperbolik çemberdir. $\mathbb{D}$ içinde merkezi $0$ ve yarıçapı $r$ olan çember $|z| = \tanh(r/2)$ çemberidir. $\mathbb{U}$ içinde merkezi $x_0 + i y_0$ ve yarıçapı $r$ olan çemberin Öklid merkezi $x_0 + i y_0 \cosh r$, Öklid yarıçapı $y_0 \sinh r$ olur.
:::

::: proof
$\mathbb{D}$ içinde merkezi $0$ olan çember $|z| = \tanh(r/2)$ çemberidir, çünkü $d(0, z) = 2 \operatorname{artanh} |z|$ olur. Bir izometri her noktayı $0$'a götürür ve bir Möbius ya da anti-Möbius dönüşümüdür, dolayısıyla Öklid çemberlerini Öklid çemberlerine götürür (@thm:pdh-inversion-circles). Böylece $\mathbb{D}$ içindeki her hiperbolik çember bir Öklid çemberidir ve Cayley dönüşümü aynısını $\mathbb{U}$ için verir. $\mathbb{U}$ içinde $z \mapsto 2x_0 - \overline{z}$ yansıması merkezi sabit tutar, bu yüzden çember $\operatorname{Re} z = x_0$ doğrusuna göre simetriktir. $d(ia, ib) = \ln(b/a)$ eşitliği gereğince çember bu doğruyu $x_0 + i y_0 e^{-r}$ ve $x_0 + i y_0 e^{r}$ noktalarında keser. Böylece Öklid merkezi, orta nokta olan $x_0 + i y_0 \cosh r$, yarıçapı da $y_0 \sinh r$ olur. Tersine, $\mathbb{U}$ içinde merkezi $x_0 + iY$ ve yarıçapı $\rho < Y$ olan bir Öklid çemberi, $\tanh r = \rho / Y$ ve $y_0 = \sqrt{Y^2 - \rho^2}$ olan hiperbolik çemberdir ve Cayley dönüşümü bunu $\mathbb{D}$ içine taşır.
:::

Yani hiperbolik merkez Öklid merkezi değildir: @fig:pdh-circles içindeki resmin gösterdiği gibi, $\mathbb{U}$ içinde Öklid merkezinin altında, sınıra daha yakındır.

::: figure fig:pdh-circles {fig=g2-pdh-circles width=0.62}
$\mathbb{U}$ içinde merkezleri $i/2$, $i$ ve $2i$ (noktalar) olan, yarıçapı $1$ olan hiperbolik çemberler. Bunlar Öklid çemberleridir ve her merkez Öklid merkezinin altındadır. Üç çember eştir, çünkü $z \mapsto 2z$ bir izometridir.
:::

::: proposition prop:pdh-circumference (Bir çemberin çevresi ve alanı) {lean="none: the proof is long and is left to a later pass"}
Yarıçapı $r$ olan bir hiperbolik çemberin çevresi $2 \pi \sinh r$, sınırladığı diskin alanı da $4 \pi \sinh^2(r/2) = 2\pi (\cosh r - 1)$'dir.
:::

::: proof
Merkezi $\mathbb{D}$ içinde $0$'a koyun ve $s = \tanh(r/2)$ olsun. $2 \tanh(r/2)/(1 - \tanh^2(r/2)) = \sinh r$ olduğundan $|z| = s$ çemberinin uzunluğu $2 \cdot 2 \pi s / (1 - s^2) = 2\pi \sinh r$'dir. Kutupsal koordinatlarda alan şudur:
$$\int_0^{2\pi} \int_0^s \frac{4 t \, dt}{(1 - t^2)^2} \, d\theta = 4 \pi \left( \frac{1}{1 - s^2} - 1 \right) = \frac{4 \pi s^2}{1 - s^2} = 4 \pi \sinh^2 (r/2).$$
:::

Küçük $r$ için bu değerler, Öklid değerleri olan $2 \pi r$ ve $\pi r^2$'ye yakındır. Büyük $r$ için ikisi de $\pi e^r$ gibi büyür: bir hiperbolik diskin çevresi ve alanı üstel olarak büyür; kürede ise bunlar sınırlıdır, düzlemde de $r$ ve $r^2$ gibi büyür.

::: check chk:pdh-metric
1. $\mathbb{U}$ içinde $i$ noktasından $1 + i$ noktasına giden yatay doğru parçasının hiperbolik uzunluğunu bulun ve $d(i, 1 + i)$ ile karşılaştırın.
2. Açıları $\pi/2$, $\pi/4$ ve $\pi/8$ olan bir üçgenin alanını bulun.
3. $\mathbb{U}$ içinde merkezi $i$ ve yarıçapı $\ln 2$ olan hiperbolik çemberin Öklid merkezini ve yarıçapını bulun.
:::
