---
title: Dikdörtgen için Green teoremi
source: content/N2-multivariable-calculus/13-green/01-green-rectangle.md
source_hash: "36011d03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde düzlemdeki bir vektör alanı, $U \subseteq \mathbb{R}^2$ açık kümesinden $\mathbb{R}^2$'ye giden bir $\mathbf{F} = (P, Q)$ dönüşümüdür. Bölüm 12'deki eğrisel integrali hatırlayalım. $\boldsymbol{\gamma}(t) = (x(t), y(t))$, $a \le t \le b$ için $U$ içinde parçalı $C^1$ bir eğri ve $\mathbf{F}$ sürekli ise şu eşitlik geçerlidir:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} P \, dx + Q \, dy = \int_a^b \big( P(\boldsymbol{\gamma}(t)) \, x'(t) + Q(\boldsymbol{\gamma}(t)) \, y'(t) \big) \, dt . $$ {#eq:green-line-integral}
@thm:line-integral-reparametrization gereğince bu sayı, yönü koruyan bir yeniden parametrizasyonda değişmez. Eğriyi ters yönde dolaştığımızda ise işareti değişir. Birkaç parçadan oluşan bir eğrinin integrali, parçalar üzerindeki integrallerin toplamıdır. $Q = 0$ olduğunda integrali $\int_{\boldsymbol{\gamma}} P \, dx$ ile, $P = 0$ olduğunda $\int_{\boldsymbol{\gamma}} Q \, dy$ ile de göstereceğiz.

## Sınırın yönlendirilmesi

$[a, b]$ aralığının sınırı $a$ ve $b$ noktalarından oluşur ve analizin temel teoremi bu noktalara $+$ ve $-$ işaretlerini verir. Düzlemdeki bir bölgenin sınırı bir eğridir ve işaret, eğri üzerinde bir yöne dönüşür.

::: definition def:positively-oriented-boundary (Pozitif yönlendirilmiş sınır)
$D \subseteq \mathbb{R}^2$, sınırı birbiriyle kesişmeyen sonlu sayıda parçalı $C^1$ kapalı eğrinin birleşimi olan, kapalı ve sınırlı bir küme olsun. Bu eğrilerin her birinin üzerinde seçilen yönlere, $D$ her eğrinin solunda kalıyorsa $D$'nin **pozitif yönlendirilmiş sınır**ı (positively oriented boundary) denir. Yani bir eğrinin, $\mathbf{v}$ hızının var olduğu ve $\mathbf{0}$ olmadığı her $\mathbf{p}$ noktasında, yeterince küçük her $s > 0$ için $\mathbf{p} + s(-v_2, v_1)$ noktaları $D$ içindedir. Bu yönle sınırı $\partial D$ ile, eğrileri üzerindeki eğrisel integrallerin toplamını $\int_{\partial D}$ ile göstereriz.
:::

$(-v_2, v_1)$ vektörü, $\mathbf{v}$'nin saat yönünün tersine çeyrek tur döndürülmüş hâlidir. Dolayısıyla pozitif yönlendirilmiş bir sınır boyunca yürürseniz bölge sol elinizin tarafında kalır. Bir daire için bu, çemberin saat yönünün tersine dolaşılması demektir. Bir dairesel halka için dış çember saat yönünün tersine, iç çember saat yönünde dolaşılır. Bunu @sec:green-pieces kısmında göreceğiz.

$R = [a, b] \times [c, d]$ dikdörtgeninin pozitif yönlendirilmiş sınırının dört kenarı vardır:

1. $(a, c)$ noktasından $(b, c)$ noktasına alt kenar;
2. $(b, c)$ noktasından $(b, d)$ noktasına sağ kenar;
3. $(b, d)$ noktasından $(a, d)$ noktasına üst kenar;
4. $(a, d)$ noktasından $(a, c)$ noktasına sol kenar.

## Skaler rotasyonel

::: definition def:scalar-curl (Skaler rotasyonel)
$\mathbf{F} = (P, Q)$, $U \subseteq \mathbb{R}^2$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanı olsun. $\mathbf{F}$'nin **skaler rotasyonel**i (scalar curl) şu fonksiyondur:
$$ \operatorname{curl} \mathbf{F} = \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \quad \text{şu küme üzerinde: } U . $$
:::

$\mathbf{F} = (-y, x)$ için $\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$ buluruz. Bu alan orijin çevresinde saat yönünün tersine döner. $f$, $C^2$ sınıfından olmak üzere $\mathbf{F} = \nabla f$ gradyan alanı için, ikinci türevlerin simetrisinden $\operatorname{curl} \mathbf{F} = f_{yx} - f_{xy} = 0$ buluruz. @sec:green-flux kısmında skaler rotasyonelin, vektör alanının her noktanın çevresinde ne kadar döndüğünü ölçtüğünü göreceğiz.

## Dikdörtgen için teorem

::: theorem thm:green-rectangle (Dikdörtgen için Green teoremi)
$R = [a, b] \times [c, d]$ olsun, $U$, $R$'yi içeren bir açık küme olsun ve $\mathbf{F} = (P, Q)$, $U$ üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik sağlanır:
$$ \int_{\partial R} P \, dx + Q \, dy = \iint_R \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$ {#eq:green-formula}
:::

::: lean thm:green-rectangle
:::

@eq:green-formula ile verilen formül **Green teoremi**dir (Green's theorem). Bunu burada bir dikdörtgen için ispatlıyoruz ve sonraki kısımlarda diğer bölgelere genişletiyoruz. @fig:green-rectangle içindeki resim dört kenarı ve ispatın fikrini gösteriyor.

::: proof
Şu iki formülü ispatlayacağız:
$$ \int_{\partial R} P \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA , \qquad \int_{\partial R} Q \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA , $$ {#eq:green-two-halves}
Sonra bunları taraf tarafa toplarız.

Birinci formül için eğrisel integrali kenar kenar hesaplarız. Sağ ve sol kenarda $x$ sabittir, dolayısıyla $x'(t) = 0$ olur ve $P \, dx$ integrali 0'dır. Alt kenar, $a \le t \le b$ için $t \mapsto (t, c)$ olduğundan $\int_a^b P(t, c) \, dt$ verir. Üst kenar $(b, d)$ noktasından $(a, d)$ noktasına gider, yani $t \mapsto (t, d)$ eğrisinin tersidir ve $-\int_a^b P(t, d) \, dt$ verir. Böylece
$$ \int_{\partial R} P \, dx = -\int_a^b \big( P(x, d) - P(x, c) \big) \, dx . $$
Sabitlenmiş her $x$ için $y \mapsto P(x, y)$ fonksiyonunun $[c, d]$ üzerinde sürekli $\partial P / \partial y$ türevi vardır. Bu yüzden analizin temel teoremiyle (@thm:ftc-second) $P(x, d) - P(x, c) = \int_c^d \partial P / \partial y \, (x, y) \, dy$ olur. $\partial P / \partial y$ fonksiyonu $R$ üzerinde süreklidir, bu yüzden Fubini teoremi (@thm:fubini-box) ardışık integrali çift katlı integrale dönüştürür:
$$ \int_{\partial R} P \, dx = -\int_a^b \int_c^d \frac{\partial P}{\partial y}(x, y) \, dy \, dx = -\iint_R \frac{\partial P}{\partial y} \, dA . $$

İkinci formülde roller değişir. Alt ve üst kenarda $y$ sabittir, bu yüzden $Q \, dy$ 0 verir. Sağ kenar $\int_c^d Q(b, y) \, dy$ verir, sol kenar aşağı doğru gider ve $-\int_c^d Q(a, y) \, dy$ verir. $x$ değişkeninde temel teoremi ve öbür sırada Fubini teoremini kullanırsak şunu buluruz:
$$ \int_{\partial R} Q \, dy = \int_c^d \big( Q(b, y) - Q(a, y) \big) \, dy = \int_c^d \int_a^b \frac{\partial Q}{\partial x}(x, y) \, dx \, dy = \iint_R \frac{\partial Q}{\partial x} \, dA . $$
İki formülün işaretleri farklıdır, çünkü $y$'nin küçük olduğu alt kenar $x$'in arttığı yönde ilerler, $x$'in büyük olduğu sağ kenar ise $y$'nin arttığı yönde ilerler.
:::

::: figure fig:green-rectangle {fig=n2-green-rectangle width=0.75}
$R = [a, b] \times [c, d]$ dikdörtgeni ve pozitif yönlendirilmiş sınırı, her kenarda bir okla. $x$ noktasındaki düşey şerit alt kenarla $(x, c)$ noktasında, üst kenarla $(x, d)$ noktasında kesişir. Şerit boyunca temel teorem $P(x, d) - P(x, c) = \int_c^d P_y(x, y) \, dy$ verir.
:::

İspat, $\mathbf{F}$'nin $R$'yi içeren bir açık küme üzerinde $C^1$ sınıfından olmasını gerektirir. O zaman kısmi türevler $R$'nin kenarlarında da vardır ve $R$ üzerinde süreklidir, bu yüzden integralleri vardır.

::: example ex:green-rectangle-check (Formülün iki tarafı)
$R = [0, 2] \times [0, 1]$ ve $\mathbf{F} = (y^2, 3xy)$ olsun. O zaman $\operatorname{curl} \mathbf{F} = 3y - 2y = y$ olur ve şunu buluruz:
$$ \iint_R y \, dA = \int_0^2 \int_0^1 y \, dy \, dx = 2 \cdot \tfrac{1}{2} = 1 . $$
Şimdi eğrisel integrali hesaplayalım. Alt kenarda $y = 0$ olduğundan $P = 0$ ve $dy = 0$ olur, bu kenar 0 verir. Sağ kenar, $0 \le t \le 1$ için $(2, t)$ eğrisidir ve $\int_0^1 Q(2, t) \, dt = \int_0^1 6t \, dt = 3$ verir. Üst kenar $y = 1$ üzerinde $(2, 1)$ noktasından $(0, 1)$ noktasına gider, bu yüzden $\int_2^0 1 \, dx = -2$ verir. Sol kenarda $x = 0$ olduğundan $Q = 0$ ve $dx = 0$ olur. Toplam $0 + 3 - 2 + 0 = 1$ olur, tıpkı Green teoreminin söylediği gibi.
:::

::: example ex:green-rotation-field (Dönme alanı)
$\mathbf{F} = (-y, x)$ olsun, yani $\operatorname{curl} \mathbf{F} = 2$. Her $R$ dikdörtgeni için Green teoremi şunu verir:
$$ \int_{\partial R} -y \, dx + x \, dy = 2 \operatorname{area}(R) . $$
Dönme alanının bir dikdörtgen çevresindeki eğrisel integrali, dikdörtgenin alanının iki katıdır. Bunu @sec:green-area kısmında alan hesaplamak için kullanacağız.
:::

::: check chk:green-rectangle
1. $R = [0, 1] \times [0, 3]$ için $\int_{\partial R} x y \, dx + x^2 \, dy$ integralini Green teoremiyle hesaplayın.
2. $[-1, 1] \times [0, 2]$ dikdörtgeninin pozitif yönlendirilmiş sınırını, her birinin başlangıç ve bitiş noktasıyla birlikte dört doğru parçası olarak yazın.
:::
