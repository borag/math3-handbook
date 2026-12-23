---
title: Poincaré diski
source: content/G2-classical-geometry/11-disc-half-plane/03-pdh-disc.md
source_hash: "d08de66c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Stereografik izdüşüm küreyi düzleme taşır ve açıları korur (@thm:sph-stereographic-conformal). Aynı fikir, küre yerine hiperboloitle uygulandığında, $\mathbf{H}^2$ için gerçek açıları koruyan düz bir resim verir.

::: definition def:pdh-disc (Poincaré diski)
$\mathbb{D} = \{ z \in \mathbb{C} : |z| < 1 \}$ olsun. $\sigma \colon \mathbf{H}^2 \to \mathbb{D}$ dönüşümü şudur:
$$\sigma(x) = \frac{x_1 + i x_2}{1 + x_3}.$$
@def:hyb-distance tanımındaki $d(\sigma x, \sigma y) = d(x, y)$ uzaklığıyla donatılmış ve doğruları hiperbolik doğruların görüntüleri olan $\mathbb{D}$ kümesine **Poincaré diski** (Poincaré disc) denir.
:::

::: lean def:pdh-disc
:::

$\sigma(x)$ noktası, @fig:pdh-projection içindeki resimde olduğu gibi, $(0, 0, -1)$ noktasından $x$ noktasına giden doğru parçasının $x_3 = 0$ düzlemini kestiği noktadır. $x_3 \ge 1$ ve $x_1^2 + x_2^2 = x_3^2 - 1$ olduğundan $|\sigma(x)|^2 = (x_3 - 1)/(x_3 + 1) < 1$ olur. Dönüşüm $\mathbb{D}$ üzerine birebir örtendir ve tersi şudur:
$$\sigma^{-1}(z) = \frac{1}{1 - |z|^2} \big( 2 \operatorname{Re} z, \ 2 \operatorname{Im} z, \ 1 + |z|^2 \big).$$
Bunu kontrol etmek için sağdaki vektörün $\langle x, x \rangle = (4|z|^2 - (1 + |z|^2)^2)/(1 - |z|^2)^2 = -1$ ve $x_3 > 0$ koşullarını sağladığına ve $1 + x_3 = 2/(1 - |z|^2)$ olduğuna dikkat edin.

::: figure fig:pdh-projection {fig=g2-pdh-projection width=0.62}
Hiperboloidin $x_2 = 0$ kesiti. $(0, 0, -1)$ noktasından $\mathbf{H}^2$ üzerindeki bir $x$ noktasına çizilen doğru parçası, $x_3 = 0$ düzlemini birim diskin içinde $\sigma(x)$ noktasında keser. Hiperboloit üzerinde uzaktaki noktalar birim çembere yakın bir yere gider, asimptotlar ise çemberin $\pm 1$ noktalarına gider.
:::

Orijin $e_3$, $0$'a gider; $p(t) = (\sinh t, 0, \cosh t)$ noktası ise $\sinh t / (1 + \cosh t) = \tanh(t/2)$ noktasına gider. Dolayısıyla
$$d(0, r) = 2 \operatorname{artanh} r = \ln \frac{1 + r}{1 - r} \qquad (0 \le r < 1),$$
olur ve birim çember $0$'dan sonsuz uzaklıktadır. $x$, ışık benzeri bir $\ell$ vektörünün ışını boyunca sonsuza giderken $\sigma(x)$ noktası $(\ell_1 + i \ell_2)/\ell_3$ noktasına yakınsar. Böylece @def:hyb-ideal-point tanımındaki ideal noktalar, Bölüm 10'daki $\kappa$ dönüşümünün gösterdiği gibi, birim çemberin noktaları olur.

## Uzaklık ve doğrular

::: proposition prop:pdh-distance-disc (Diskte uzaklık) {lean="none: this library has not stated it yet"}
$\mathbb{D}$ içindeki $z$ ve $w$ için
$$\cosh d(z, w) = 1 + \frac{2 |z - w|^2}{(1 - |z|^2)(1 - |w|^2)}.$$
:::

::: proof
$x = \sigma^{-1} z$ ve $y = \sigma^{-1} w$ ile şu eşitlik geçerlidir:
$$-\langle x, y \rangle = \frac{(1 + |z|^2)(1 + |w|^2) - 4 \operatorname{Re}(z \overline{w})}{(1 - |z|^2)(1 - |w|^2)}.$$
Payın $(1 - |z|^2)(1 - |w|^2)$ ile farkı $2|z|^2 + 2|w|^2 - 4 \operatorname{Re}(z \overline{w}) = 2 |z - w|^2$ olur.
:::

$\cosh d - 1 = 2 \sinh^2(d/2)$ olduğundan formül $\sinh(d/2) = |z - w| / \sqrt{(1 - |z|^2)(1 - |w|^2)}$ biçiminde de yazılır.

$n$ birim uzay benzeri bir vektör olsun; böylece $L_n = \mathbf{H}^2 \cap n^{\perp}$ bir doğrudur (@prop:hyb-line-normal). $x = \sigma^{-1}(z)$ için şu eşitlik geçerlidir:
$$(1 - |z|^2) \langle x, n \rangle = 2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z - n_3 (1 + |z|^2).$$
$B = n_1 + i n_2$ ile $2 n_1 \operatorname{Re} z + 2 n_2 \operatorname{Im} z = \overline{B} z + B \overline{z}$ olur. Dolayısıyla $\sigma(L_n)$, şu üçlüye sahip genelleştirilmiş çemberin $\mathbb{D}$ içinde kalan parçasıdır:
$$C_n = (-n_3, \ n_1 + i n_2, \ -n_3), \qquad |B|^2 - AC = n_1^2 + n_2^2 - n_3^2 = 1.$$
Burada $A = C$ olduğundan, @lem:pdh-power-of-point gereğince $C_n$ birim çembere diktir. Tersine, birim çembere dik bir genelleştirilmiş çemberin üçlüsü $(A, B, A)$ biçimindedir; bu üçlüyü $|B|^2 - A^2 = 1$ olacak biçimde ölçekleyebiliriz ve o zaman $n = (\operatorname{Re} B, \operatorname{Im} B, -A)$ onu geri verir. Demek ki $\mathbb{D}$'nin doğruları, @fig:pdh-disc-lines içindeki resimde olduğu gibi, çaplar ($n_3 = 0$ için) ve birim çemberi dik açıyla kesen çember yaylarıdır.

::: figure fig:pdh-disc-lines {fig=g2-pdh-disc-lines width=0.5}
$\mathbb{D}$'nin doğruları. $P$ noktasından, $\ell$ doğrusuna (vurgulu) iki limit paralel geçer; bunlar $\ell$ ile bir ucu paylaşır. $P$'den ayrıca $\ell$ ile hiç kesişmeyen çok sayıda doğru geçer.
:::

## Yansımalar ve izometriler

::: theorem thm:pdh-disc-isometric (Yansımalar evirtimlerdir) {lean="none: the proof is long and is left to a later pass"}
$C_n$ genelleştirilmiş çemberine göre $\iota$ evirtimi $\mathbb{D}$'yi kendi üzerine götürür ve @prop:pdh-distance-disc önermesindeki uzaklığı korur. Bu evirtim, $L_n$ doğrusuna göre hiperbolik yansımaya karşılık gelir: $\mathbf{H}^2$ içindeki her $x$ için $\sigma(r_n(x)) = \iota(\sigma(x))$ olur.
:::

::: proof
$C_n$, $0$'dan geçen bir doğruysa $\iota$ bir Öklid yansımasıdır ve $|z|$ ile $|z - w|$ değerlerini korur. Aksi hâlde $C_n$, merkezi $a$ ve yarıçapı $\rho$ olan çemberdir ve birim çembere dik olduğundan $|a|^2 = 1 + \rho^2$ olur. @prop:pdh-inversion-complex gereğince $u = z - a$ ile $\iota(z) = a + \rho^2 u / |u|^2$ olur. $|z|^2 = |a|^2 + 2 \operatorname{Re}(\overline{a} u) + |u|^2$ ifadesini ve $|\iota z|^2$ ifadesini aynı biçimde açın ve $1 - |a|^2 = -\rho^2$ eşitliğini kullanın. Bu şunu verir:
$$1 - |\iota z|^2 = \frac{\rho^2 (1 - |z|^2)}{|z - a|^2}, \qquad |\iota z - \iota w| = \frac{\rho^2 |z - w|}{|z - a| \, |w - a|}.$$
İkinci özdeşlik, $\iota z - \iota w = \rho^2 (\overline{w} - \overline{z}) / ((\overline{z} - \overline{a})(\overline{w} - \overline{a}))$ olduğu için doğrudur. Birincisi, $\iota$'nın $\mathbb{D}$'yi kendi üzerine götürdüğünü gösterir. İkisini de @prop:pdh-distance-disc önermesinde yerine koyun: $\rho^2$, $|z - a|$ ve $|w - a|$ çarpanları sadeleşir, dolayısıyla $\iota$ uzaklığı korur.

Böylece $f = \sigma^{-1} \iota \sigma$ bir hiperbolik izometridir ve @thm:hyb-isometries gereğince $\mathrm{O}^+(2,1)$ içinde bir $A$ matrisidir. $\iota$, $C_n$'nin her noktasını sabit tuttuğu için $f$ de $L_n$'nin her noktasını sabit tutar. $L_n$ doğrusu $n^{\perp}$ düzlemini gerer, bu yüzden $A$, $n^{\perp}$ düzleminin her noktasını sabit tutar ve $n$'yi $n^{\perp}$'ye dik bir birim vektöre, yani $n$ ya da $-n$'ye götürür. İlk durumda $A = I$ olur, ama $\iota$, $\mathbb{D}$ üzerinde birim dönüşüm değildir. Demek ki $A n = -n$ ve $A = r_n$ olur.
:::

@thm:hyb-three-reflections gereğince $\mathbb{D}$'nin her izometrisi, birim çembere dik çemberlere göre en çok üç evirtimin çarpımıdır, bu yüzden bir Möbius ya da anti-Möbius dönüşümüdür (@thm:pdh-inversive-mobius). Bu dönüşümler Öklid açılarını korur ve @def:hyb-angle tanımındaki hiperbolik açıları da verir. $e_3$ noktasında yönü $u$ olan doğru parçası $\cosh t \, e_3 + \sinh t \, u$ olur ve $\sigma$ onu $\tanh(t/2) (u_1 + i u_2)$ yarıçapına götürür. Demek ki $0$ noktasında iki doğru parçası arasındaki hiperbolik açı, onların Öklid açısıdır. Bir izometri her noktayı $0$'a götürür (@lem:hyb-transitive) ve iki tür açıyı da korur, dolayısıyla $\mathbb{D}$'nin her noktasında hiperbolik açı Öklid açısına eşittir.

::: theorem thm:pdh-disc-isometries (Diskin izometrileri) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{D}$'nin izometrileri, $\theta$ gerçek ve $|a| < 1$ olmak üzere
$$z \mapsto e^{i\theta} \frac{z - a}{1 - \overline{a} z} \qquad \text{ve} \qquad z \mapsto e^{i\theta} \frac{\overline{z} - a}{1 - \overline{a} \, \overline{z}},$$
dönüşümleridir. Birinci türdekiler yönü korur.
:::

::: proof
$\varphi_a(z) = (z - a)/(1 - \overline{a} z)$ olsun. Kısa bir hesap şunları verir:
$$|1 - \overline{a} z|^2 - |z - a|^2 = (1 - |a|^2)(1 - |z|^2), \qquad \varphi_a(z) - \varphi_a(w) = \frac{(1 - |a|^2)(z - w)}{(1 - \overline{a} z)(1 - \overline{a} w)}.$$
Birinci özdeşlik $1 - |\varphi_a(z)|^2 = (1 - |a|^2)(1 - |z|^2)/|1 - \overline{a} z|^2$ sonucunu verir, bu yüzden $\varphi_a$, $\mathbb{D}$'yi kendi üzerine götürür. İkinci özdeşlikle, @thm:pdh-disc-isometric ispatındaki gibi, çarpanlar @prop:pdh-distance-disc önermesinde sadeleşir, dolayısıyla $\varphi_a$ bir izometridir. $z \mapsto e^{i\theta} z$ dönmeleri ve $z \mapsto \overline{z}$ yansıması $|z|$ ile $|z - w|$ değerlerini korur, dolayısıyla listedeki bütün dönüşümler izometridir.

Tersine, $f$ bir izometri ve $b = f(0)$ olsun. O zaman $g = \varphi_b \circ f$, $0$'ı sabit tutar. $\sigma$ aracılığıyla bu, $e_3$'ü sabit tutan bir matristir, yani $Q$, $\mathrm{O}(2)$ içinde olmak üzere $g = \operatorname{diag}(Q, 1)$ olur (@lem:hyb-transitive). $\sigma$, $\operatorname{diag}(Q, 1)$ ile değişmeli olduğundan $g$, $z \mapsto e^{i\theta} z$ ya da $z \mapsto e^{i\theta} \overline{z}$ dönüşümüdür. Şimdi $\varphi_b^{-1} = \varphi_{-b}$ olur ve $a = -e^{-i\theta} b$ ile şu eşitlik geçerlidir:
$$\varphi_{-b}(e^{i\theta} z) = \frac{e^{i\theta} z + b}{1 + \overline{b} e^{i\theta} z} = e^{i\theta} \frac{z - a}{1 - \overline{a} z}.$$
$g(z) = e^{i\theta} \overline{z}$ durumu ikinci biçimi verir. Birinci türdeki dönüşümler Möbius dönüşümleridir, ikinci türdekiler anti-Möbius dönüşümleridir.
:::

::: example ex:pdh-disc-distance (Diskte bir uzaklık)
$z = 1/2$ ve $w = i/2$ için $|z - w|^2 = 1/2$ ve $1 - |z|^2 = 1 - |w|^2 = 3/4$ olur. Buradan $\cosh d = 1 + 1/(9/16) = 25/9$ ve $d \approx 1.681$ çıkar. Bunu Bölüm 10 ile kontrol edebiliriz. İki noktanın her biri $0$'a $\ln 3$ uzaklıktadır ve $0$ noktasındaki açı $\pi/2$'dir, çünkü $0$ noktasında hiperbolik açı Öklid açısıdır. Dolayısıyla hiperbolik Pisagor teoremi (@thm:hyb-pythagoras) de $\cosh d = \cosh^2(\ln 3) = (5/3)^2 = 25/9$ verir.
:::

::: check chk:pdh-disc
1. $\mathbb{D}$ içinde $0$'dan $0.9$'a ve $0$'dan $0.99$'a olan uzaklığı bulun.
2. Normali $n = (\sqrt{2}, 0, 1)$ olan $\mathbb{D}$ doğrusunun üçlüsünü, merkezini ve yarıçapını bulun.
3. Yönü koruyan, $1/2$'yi $0$'a götüren ve birim çemberin $1$ noktasını sabit tutan $\mathbb{D}$ izometrisini verin.
:::
