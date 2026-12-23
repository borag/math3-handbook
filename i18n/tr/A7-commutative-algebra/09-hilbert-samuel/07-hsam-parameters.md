---
title: "Parametre sistemleri"
source: content/A7-commutative-algebra/09-hilbert-samuel/07-hsam-parameters.md
source_hash: "0e1743f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Boyut teoremi gereğince, boyutu $d$ olan bir yerel Noether halkasının $d$ üreteci olan bir tanım ideali vardır, daha az üreteci olan bir tanım ideali yoktur. Böyle üreteçler koordinatların rolünü oynar.

::: definition def:hsam-parameters (Parametre sistemi)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan bir yerel Noether halkası olsun. $A$'nın bir tanım idealini üreten $d$ elemanlık bir $x_1, \dots, x_d \in \mathfrak{m}$ dizisine $A$'nın bir **parametre sistemi** (system of parameters) denir.
:::

::: lean def:hsam-parameters
:::

Elemanların $\mathfrak{m}$'yi üretmesi gerekmez. Kapalı noktayı belirlemeleri, dolayısıyla $A/(x_1, \dots, x_d)$'nin sonlu uzunluklu olması gerekir. $d = 0$ ise biricik parametre sistemi boş dizidir. $k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ içinde değişkenler bir parametre sistemi oluşturur, $a_i \ge 1$ olan herhangi $x_1^{a_1}, \dots, x_r^{a_r}$ kuvvetleri de öyle.

::: proposition prop:hsam-parameters-exist (Parametrelerin varlığı ve genişletilmesi)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan bir yerel Noether halkası olsun.

1. $A$'nın bir parametre sistemi vardır.
2. Her $x_1, \dots, x_i \in \mathfrak{m}$ için $\dim A/(x_1, \dots, x_i) \ge d - i$ olur.
3. $i \le d$ olmak üzere $x_1, \dots, x_i \in \mathfrak{m}$ elemanları ancak ve ancak $\dim A/(x_1, \dots, x_i) = d - i$ ise bir parametre sisteminin başlangıcıdır.
:::

::: proof
1. Bu, @thm:hsam-dimension teoremindeki $\delta(A) = \dim A$ eşitliğidir.
2. @prop:hsam-hypersurface önermesinin 1. maddesini $i$ kez uygulayın.
3. $B = A/(x_1, \dots, x_i)$ koyun. $x_1, \dots, x_d$ bir parametre sistemi olsun. O zaman $B$'yi $d - i$ elemana bölmek boyutu $0$ olan bir halka verir, dolayısıyla $B$ için 2. madde $0 \ge \dim B - (d - i)$ verir. $A$ için 2. maddeyle birlikte $\dim B = d - i$ olur. Tersine, $\dim B = d - i$ olsun. $B$ için 1. madde gereğince, görüntüleri $B$'nin bir parametre sistemini oluşturan $x_{i + 1}, \dots, x_d \in \mathfrak{m}$ vardır. O zaman $A/(x_1, \dots, x_d)$ sonlu uzunlukludur, dolayısıyla $x_1, \dots, x_d$, $A$'nın bir parametre sistemidir.
:::

::: lean prop:hsam-parameters-exist
:::

3\. madde ve @prop:hsam-hypersurface gereğince, sıfır bölen olmayan bir $f \in \mathfrak{m}$, bir parametre sisteminin ilk üyesidir.

## Koni üzerinde iki çift

$A$, $xz = y^2$ konisinin orijindeki yerel halkası olsun, dolayısıyla $\dim A = 2$'dir.

$(x, z)$ çifti bir parametre sistemidir. $A/(x, z)$ bölüm halkası, uzunluğu $2$ olan $k[y]/(y^2)$'dir. Başka bir deyişle, $y^2 = xz$ eşitliği $\mathfrak{m}^2 \subseteq (x, z)$ verir.

$(x, y)$ çifti bir parametre sistemi değildir. $A/(x, y)$ bölüm halkası, boyutu $1$ olan $k[z]_{(z)}$'dir. Geometrik olarak, $x = 0$ düzlemi koniye $x = y = 0$ doğrusu boyunca değer; bu doğru üzerinde $y$ zaten sıfırdır, dolayısıyla ikinci denklem hiçbir şeyi kesip atmaz. $z = 0$ düzlemi bu doğruyla yalnızca tepe noktasında kesişir (@fig:hsam-parameters).

::: figure fig:hsam-parameters {fig=a7-hsam-parameters width=0.55}
$xz = y^2$ konisi ve $x = 0$ ile $z = 0$ düzlemlerinin onun üzerinde belirlediği iki doğru. Doğrular tepe noktasında kesişir. $x = z = 0$ denklemleri, uzunluğu $2$ olan $k[y]/(y^2)$ halkasını, yani tepe noktasının çevresindeki çemberle işaretlenen bir kalın noktayı bırakır.
:::

::: check chk:hsam-parameters
1. Hangi $a, b \ge 1$ için $(x^a, z^b)$, koninin orijinde bir parametre sistemidir?
2. $x$, $y$ ve $y - x$'ten hangileri düğümün orijinde parametre sistemidir?
3. $k[x, y, z]/(xy, xz)$'nin orijindeki yerel halkasının bir parametre sistemini bulun.
:::
