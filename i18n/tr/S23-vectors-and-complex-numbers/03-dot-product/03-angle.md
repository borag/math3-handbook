---
title: İki vektör arasındaki açı
source: content/S23-vectors-and-complex-numbers/03-dot-product/03-angle.md
source_hash: "bde0c58f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{u}$ ve $\mathbf{v}$, $\mathbf{0}$ olmayan vektörler olsun. Oklarını $O$ noktasından çizin; uçları $A$ ve $B$ noktalarında olsun. $\mathbf{u}$ ile $\mathbf{v}$ arasındaki [[angle>|açı]] $\theta$, $AOB$ açısıdır ve $0^\circ \le \theta \le 180^\circ$ olur. Bu açı $O$ noktasına bağlı değildir, çünkü başka bir noktadan çizilen oklar bunların ötelemesidir. Sıradaki teorem bu açıyı iç çarpımla ilişkilendirir.

::: theorem thm:dot-cosine (İç çarpım ve açı)
$\mathbf{u}$ ve $\mathbf{v}$, $\mathbf{0}$ olmayan vektörler olsun ve $\theta$ aralarındaki açı olsun. O zaman
$$ \mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$ {#eq:dot-cosine}
:::

İspatın planı şöyle: $OAB$ üçgeninin üçüncü kenarını iki kez hesaplarız, bir kez kosinüs teoremiyle, bir kez iç çarpımın kurallarıyla, sonra ikisini karşılaştırırız.

::: proof
Önce $\mathbf{u}$ ve $\mathbf{v}$ paralel olmasın. O zaman $O$, $A$ ve $B$ bir üçgen oluşturur ve $\overrightarrow{OA} = \mathbf{u}$, $\overrightarrow{OB} = \mathbf{v}$, $\overrightarrow{AB} = \mathbf{v} - \mathbf{u}$ olur (@fig:dot-cosine-rule). $O$ noktasındaki $\theta$ açısı için kosinüs teoremi şunu verir:
$$ \lVert \mathbf{v} - \mathbf{u} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta. $$
@eq:dot-square-difference gereğince sol taraf aynı zamanda $\lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2 - 2\,\mathbf{u} \cdot \mathbf{v}$ değerine eşittir. İki ifadeyi karşılaştırın: $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$.

Şimdi $t \ne 0$ için $\mathbf{v} = t\mathbf{u}$ olsun. $t > 0$ ise $\theta = 0^\circ$ olur ve @eq:dot-cosine eşitliğinin iki tarafı da $t\lVert \mathbf{u} \rVert^2$ değerine eşittir. $t < 0$ ise $\theta = 180^\circ$ olur ve iki taraf yine $t\lVert \mathbf{u} \rVert^2$ olur, çünkü $\lVert \mathbf{v} \rVert = -t\lVert \mathbf{u} \rVert$ ve $\cos 180^\circ = -1$ değerindedir.
:::

::: figure fig:dot-cosine-rule {fig=s23-dot-cosine-rule width=0.5}
Kenarları $\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{v} - \mathbf{u}$ olan $OAB$ üçgeni ve $O$ noktasındaki $\theta$ açısı. Bu üçgen için kosinüs teoremi @thm:dot-cosine teoremini verir.
:::

::: lean thm:dot-cosine
:::

Demek ki iç çarpımın eksenlere bağlı olmayan bir anlamı var: iki uzunluğun ve aradaki açının kosinüsünün çarpımıdır. Özellikle bir kuvvetin işi, her yöndeki yer değiştirme için $\lVert \mathbf{F} \rVert \, \lVert \mathbf{d} \rVert \cos\theta$ olur. @sec:work kısmında bunun sözünü vermiştik.

## Açıları hesaplamak

@eq:dot-cosine eşitliğini kosinüs için çözün:
$$ \cos\theta = \frac{\mathbf{u} \cdot \mathbf{v}}{\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert}. $$ {#eq:dot-angle}
$\theta$, $0^\circ$ ile $180^\circ$ arasında olduğu için kosinüs açıyı belirler.

::: example ex:dot-angle
$\mathbf{u} = (3, 1)$ ile $\mathbf{v} = (1, 2)$ arasındaki açıyı bulun.

$\mathbf{u} \cdot \mathbf{v} = 3 + 2 = 5$, $\lVert \mathbf{u} \rVert = \sqrt{10}$ ve $\lVert \mathbf{v} \rVert = \sqrt{5}$ olur. Böylece $\cos\theta = 5 / \sqrt{50} = 1/\sqrt{2}$ ve $\theta = 45^\circ$ bulunur.

$\mathbf{u} = (2, 1)$ ve $\mathbf{w} = (-3, 1)$ için $\mathbf{u} \cdot \mathbf{w} = -5$ ve $\cos\theta = -5/\sqrt{50} = -1/\sqrt{2}$ elde ederiz, yani $\theta = 135^\circ$ olur.
:::

@eq:dot-angle eşitliğindeki uzunluklar pozitiftir, bu yüzden kosinüsün işareti iç çarpımın işaretidir. Bu hızlı bir test verir (@fig:dot-sign): $\mathbf{u} \cdot \mathbf{v} > 0$ ise açı dar açıdır, $\mathbf{u} \cdot \mathbf{v} = 0$ ise dik açıdır, $\mathbf{u} \cdot \mathbf{v} < 0$ ise geniş açıdır.

::: figure fig:dot-sign {fig=s23-dot-sign width=0.95}
$\mathbf{u} = (3, 0)$ iken iç çarpımın işareti. (a) $\mathbf{v} = (2, 2)$, dar açı, $\mathbf{u} \cdot \mathbf{v} = 6$. (b) $\mathbf{v} = (0, 2.5)$, dik açı, $\mathbf{u} \cdot \mathbf{v} = 0$. (c) $\mathbf{v} = (-2, 2)$, geniş açı, $\mathbf{u} \cdot \mathbf{v} = -6$.
:::

## Dik açılar

Dik açı durumu en yararlı olanıdır.

::: corollary cor:dot-perpendicular (Dik açı için bir test)
$\mathbf{0}$ olmayan iki vektör $\mathbf{u}$ ve $\mathbf{v}$, ancak ve ancak $\mathbf{u} \cdot \mathbf{v} = 0$ ise diktir.
:::

::: proof
İki uzunluk da pozitif olduğu için @eq:dot-cosine gereğince ancak ve ancak $\cos\theta = 0$ ise $\mathbf{u} \cdot \mathbf{v} = 0$ olur. $0^\circ \le \theta \le 180^\circ$ için bu yalnızca $\theta = 90^\circ$ iken olur.
:::

::: lean cor:dot-perpendicular
:::

Dik vektörlere [[orthogonal>|ortogonal]] de denir. Sıfır vektörünün de her vektöre ortogonal olduğunu söyleriz, çünkü $\mathbf{0} \cdot \mathbf{v} = 0$ olur. Bu, “iç çarpım 0” testini istisnasız tutar.

::: example ex:dot-right-angle
Bölüm 2'deki @ex:coord-triangle-sides örneğinde $A = (1, 1)$, $B = (5, 3)$, $C = (0, 3)$ üçgeninde $A$ noktasındaki dik açıyı üç uzunluk hesaplayarak bulmuştuk. İç çarpımla tek satır yeter: $\overrightarrow{AB} \cdot \overrightarrow{AC} = (4, 2) \cdot (-1, 2) = -4 + 4 = 0$.
:::

Bir vektörü dik açı kadar döndürmek için bileşenlerinin yerini değiştirin ve bir işareti değiştirin. $(-b, a)$ vektörü $(a, b)$ ile aynı uzunluktadır ve $(a, b) \cdot (-b, a) = -ab + ba = 0$ olur. Bu, $(a, b)$ vektörünün $90^\circ$ saat yönünün tersine dönmüş hâlidir (@fig:dot-turn); $(b, -a)$ ise saat yönünde dönmüş hâlidir.

::: figure fig:dot-turn {fig=s23-dot-turn width=0.5}
$(4, 1)$ vektörü ve $90^\circ$ dönmüş hâlleri: saat yönünün tersine $(-1, 4)$ ve saat yönünde $(1, -4)$. Üçünün de uzunluğu $\sqrt{17}$ değerindedir.
:::

Yunan geleneği sıradaki teoremi Miletli Tales'e bağlar. Burada teoremin iç çarpımla bir ispatı var.

::: theorem thm:dot-thales (Yarım çemberdeki açı)
$AB$ bir çemberin çapı olsun ve $P$, çemberin $A$ ile $B$ dışındaki bir noktası olsun. O zaman $APB$ açısı bir dik açıdır.
:::

::: proof
Orijini çemberin merkezine koyun ve çemberin yarıçapı $r$ olsun (@fig:dot-thales). O zaman $\mathbf{b} = -\mathbf{a}$ ve $\lVert \mathbf{a} \rVert = \lVert \mathbf{p} \rVert = r$ olur. @eq:dot-square-difference gereğince şunu buluruz:
$$ \overrightarrow{PA} \cdot \overrightarrow{PB} = (\mathbf{a} - \mathbf{p}) \cdot (-\mathbf{a} - \mathbf{p}) = -(\mathbf{a} - \mathbf{p}) \cdot (\mathbf{a} + \mathbf{p}) = -(\lVert \mathbf{a} \rVert^2 - \lVert \mathbf{p} \rVert^2) = 0. $$
$P \ne A$ ve $P \ne B$ olduğu için iki vektör de $\mathbf{0}$ değildir. @cor:dot-perpendicular gereğince bu vektörler diktir.
:::

::: lean thm:dot-thales
:::

::: figure fig:dot-thales {fig=s23-dot-thales width=0.55}
Tales teoremi. Orijin merkezdeyken $\mathbf{b} = -\mathbf{a}$ ve $\lVert \mathbf{p} \rVert = \lVert \mathbf{a} \rVert$ olur, bu yüzden çemberin her $P$ noktası için $\overrightarrow{PA} \cdot \overrightarrow{PB} = 0$ bulunur.
:::

## Bir üçgenin açısı

Bir üçgenin bir köşedeki açısını bulmak için iki okun da o köşeden başlaması gerekir (@fig:dot-tails).

::: pitfall pit:dot-tails (İki ok da köşeden başlar)
$ABC$ üçgeninin $B$ köşesindeki açısı, $\overrightarrow{BA}$ ile $\overrightarrow{BC}$ arasındaki açıdır. $\overrightarrow{AB}$ ve $\overrightarrow{BC}$ kullanırsanız oklar uç uca gelir ve @eq:dot-angle eşitliği $180^\circ$ eksi $B$ köşesindeki açıyı verir. Kosinüsün işareti değişir, bu yüzden dar açı geniş görünür.
:::

::: figure fig:dot-tails {fig=s23-dot-tails width=0.85}
$B$ köşesindeki açı. (a) Doğru: $\overrightarrow{BA}$ ve $\overrightarrow{BC}$ ikisi de $B$ noktasından başlar ve aralarındaki açı üçgenin açısıdır. (b) Yanlış: $\overrightarrow{AB}$ ve $\overrightarrow{BC}$ uç uca gelir ve aralarındaki açı $B$ noktasındaki dış açıdır.
:::

::: remark rem:dot-bound
$|\cos\theta| \le 1$ olduğundan @eq:dot-cosine eşitliği, bütün $\mathbf{u}$ ve $\mathbf{v}$ vektörleri için $|\mathbf{u} \cdot \mathbf{v}| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ eşitsizliğini verir. Bu, Cauchy-Schwarz eşitsizliğidir. A1 Doğrusal Cebir kitabında açı kullanılmadan ispatlanır, sonra da herhangi bir boyuttaki uzaylarda açıyı tanımlamak için kullanılır. @exr:dot-sum-of-squares ve @exr:dot-triangle-inequality bu eşitsizliği kullanır.
:::

::: check chk:dot-angle
1. $(1, 0)$ ile $(-1, 1)$ arasındaki açıyı bulun.
2. $k$ kaç olduğunda $(k, 2)$ ve $(3, -6)$ diktir?
3. $(5, -2)$ ile $(1, 3)$ arasındaki açı dar mı, dik mi, geniş mi?
4. $(2, -5)$ vektörünü $90^\circ$ saat yönünün tersine döndürün.
:::
