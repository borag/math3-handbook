---
title: Grafikler arasındaki bölgeler
source: content/N2-multivariable-calculus/10-multiple-integrals/05-mult-regions.md
source_hash: "bececf08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uygulamada karşılaştığımız düzlem bölgelerinin çoğu iki grafiğin arasında kalır. @fig:mult-region-type-1, $[a, b]$ aralığı üzerinde altta $g$ grafiği, üstte $h$ grafiği ile sınırlanan bir $D$ bölgesini gösteriyor. Bir $x$ noktasının üzerinde, $D$'nin noktaları $(x, g(x))$ noktasından $(x, h(x))$ noktasına giden doğru parçasını oluşturur.

::: figure fig:mult-region-type-1 {fig=n2-region-type-1 width=0.45}
Birinci türden bir bölge, $D = \{(x, y) : a \le x \le b, \ g(x) \le y \le h(x)\}$. Sabit bir $x$ için iç integral, $g(x)$ ile $h(x)$ arasındaki doğru parçası üzerinde alınır.
:::

::: definition def:mult-region-types (İki türden bölgeler)
$g, h \colon [a, b] \to \mathbb{R}$ sürekli ve $g \le h$ olsun. Şu küme
$$ D = \{ (x, y) : a \le x \le b, \ g(x) \le y \le h(x) \} $$
birinci türden bir bölgedir. $p, q \colon [c, d] \to \mathbb{R}$ sürekli ve $p \le q$ olsun. Şu küme
$$ D = \{ (x, y) : c \le y \le d, \ p(y) \le x \le q(y) \} $$
ikinci türden bir bölgedir.
:::

::: lean def:mult-region-types
:::

Birinci türden bir bölgenin sınırı, iki grafikten ve en çok iki düşey doğru parçasından oluşur. Bunların içeriği @prop:content-zero-graph gereğince sıfırdır. Bu yüzden bölge Jordan ölçülebilirdir ve bölge üzerindeki her sürekli fonksiyon @prop:mult-continuous-region gereğince integrallenebilirdir. Aynısı, @fig:mult-region-type-2 ile gösterilen ikinci tür için de geçerlidir.

::: figure fig:mult-region-type-2 {fig=n2-region-type-2 width=0.45}
İkinci türden bir bölge, $D = \{(x, y) : c \le y \le d, \ p(y) \le x \le q(y)\}$. Sabit bir $y$ için iç integral, $p(y)$ ile $q(y)$ arasındaki doğru parçası üzerinde alınır.
:::

::: theorem thm:fubini-region (Grafikler arasındaki bölgeler için Fubini teoremi) {lean="none: this library has it only for the first type of region and a function that is continuous on the whole plane"}
$f$, birinci türden bir $D$ bölgesinde sürekli olsun. O zaman şu eşitlik geçerlidir:
$$ \iint_D f \, dA = \int_a^b \Big( \int_{g(x)}^{h(x)} f(x, y) \, dy \Big) dx . $$ {#eq:mult-fubini-type-1}
$D$ ikinci türdense $\iint_D f \, dA = \int_c^d \int_{p(y)}^{q(y)} f(x, y) \, dx \, dy$ olur.
:::

::: proof
$[a, b]$ üzerinde $c \le g$ ve $h \le d$ olacak şekilde $c$ ve $d$ seçin. $g$ ve $h$ sınırlı olduğu için bunlar vardır. O zaman $D$, $Q = [a, b] \times [c, d]$ kutusunun içinde kalır. @def:integral-over-region içindeki $f_D$ fonksiyonu $Q$ üzerinde integrallenebilirdir. $[a, b]$ içinde bir $x$ sabitleyin. $y \mapsto f_D(x, y)$ fonksiyonu, $[g(x), h(x)]$ üzerinde $f(x, y)$'dir, $[c, d]$ içinde başka her yerde 0'dır. Fonksiyon sınırlıdır ve belki yalnızca $g(x)$ ve $h(x)$ noktaları dışında süreklidir. Bu yüzden @thm:mult-integrable-content-zero gereğince integrallenebilirdir ve şu eşitlik geçerlidir:
$$ \int_c^d f_D(x, y) \, dy = \int_{g(x)}^{h(x)} f(x, y) \, dy . $$
Böylece @thm:fubini-box teoreminin varsayımları $f_D$ için $A = [a, b]$ ve $B = [c, d]$ ile sağlanır ve teorem @eq:mult-fubini-type-1 sonucunu verir. İkinci tür, $x$ ile $y$ değiş tokuş edilerek aynı biçimde ispatlanır.
:::

$f = 1$ için teorem, $v(D) = \int_a^b \big( h(x) - g(x) \big) dx$ alanını verir. Bu, N1'deki iki grafik arasındaki alan formülüdür.

::: example ex:mult-region (İki türden de olan bir bölge)
$D$, $0 \le x \le 1$ için $y = x$ doğrusu ile $y = x^2$ parabolü arasındaki bölge olsun. $D$, $g(x) = x^2$ ve $h(x) = x$ ile birinci türdendir ve
$$ \iint_D xy \, dA = \int_0^1 x \Big( \int_{x^2}^{x} y \, dy \Big) dx = \int_0^1 x \, \frac{x^2 - x^4}{2} \, dx = \frac12 \Big( \frac14 - \frac16 \Big) = \frac{1}{24} . $$
$D$ aynı zamanda ikinci türdendir: $0 \le y \le 1$ için $D$'nin noktalarında $y \le x \le \sqrt{y}$ olur. Bu sırayla
$$ \iint_D xy \, dA = \int_0^1 y \Big( \int_y^{\sqrt y} x \, dx \Big) dy = \int_0^1 y \, \frac{y - y^2}{2} \, dy = \frac12 \Big( \frac13 - \frac14 \Big) = \frac{1}{24} . $$
:::

## İntegrasyon sırası

İki türden de olan bir bölge iki sırayla tanımlanabilir ve @thm:fubini-region aynı değere sahip iki ardışık integral verir. Bir sıra hesaplayamadığımız bir integrale götürüyorsa diğer sıra işe yarayabilir. Sırayı değiştirmek için önce bölgeyi çizin, sonra @fig:mult-order-swap içindeki gibi sınırları öbür yönde okuyun.

::: figure fig:mult-order-swap {fig=n2-order-swap width=0.8}
$T = \{(x, y) : 0 \le x \le y \le 1\}$ üçgeni iki sırayla okunuyor. (a) $[0, 1]$ içinde sabit bir $x$ için $y$, $x$'ten 1'e kadar gider. (b) $[0, 1]$ içinde sabit bir $y$ için $x$, 0'dan $y$'ye kadar gider.
:::

::: example ex:mult-order-swap (Öbür sırayı isteyen bir integral)
$I = \int_0^1 \int_x^1 e^{y^2} \, dy \, dx$ integralini hesaplayalım. İç integralin temel fonksiyonlarla ifade edilen bir ters türevi yoktur, bu yüzden bu sıra tıkanır. Sınırlar $0 \le x \le 1$ ve $x \le y \le 1$ olduğunu söyler, yani bölge @fig:mult-order-swap içindeki $T$ üçgenidir. Öbür sırayla okunduğunda $T$, $0 \le y \le 1$ ve $0 \le x \le y$ olur. Böylece
$$ I = \int_0^1 \Big( \int_0^y e^{y^2} \, dx \Big) dy = \int_0^1 y e^{y^2} \, dy = \Big[ \tfrac12 e^{y^2} \Big]_0^1 = \frac{e - 1}{2} \approx 0.859 . $$
:::

::: pitfall pit:mult-order-bounds
Sırayı değiştirdiğinizde yeni sınırlar eskilerinden bir formülle çıkmaz. Dış sınırlar sabit olmalıdır, iç sınırlar yalnızca dış değişkene bağlı olabilir. @ex:mult-order-swap örneğinde $\int_x^1 \int_0^1 e^{y^2} \, dx \, dy$ yanlış tahmininde, dış integralin bir sınırında dış değişken $x$ vardır ve bunun bir anlamı yoktur.
:::

## Üç katlı integraller

$\mathbb{R}^3$ içinde aynı ispat, bir düzlem bölgesi üzerindeki iki grafik arasında kalan cisimler için bir teorem verir. $D$, düzlemin birinci ya da ikinci türden bir bölgesi olsun ve $\varphi \le \psi$, $D$ üzerinde sürekli olsun. $E$ şu küme olsun:
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} . $$
O zaman $E$ üzerindeki her sürekli $f$ için şu eşitlik geçerlidir:
$$ \iiint_E f \, dV = \iint_D \Big( \int_{\varphi(x, y)}^{\psi(x, y)} f(x, y, z) \, dz \Big) dA . $$ {#eq:mult-fubini-solid}
İspat, $\mathbf{x} = (x, y)$ alınarak @thm:fubini-region ispatının aynısıdır. Yeni olarak tek bir şey gerekir: $\varphi$ ve $\psi$ fonksiyonlarının $D$ üzerindeki grafiklerinin içeriği sıfırdır. Bunu görmek için $D$'yi saran bir kutuyu küçük $S$ karelerine bölün. $\varphi$ fonksiyonu kompakt $D$ kümesi üzerinde düzgün süreklidir. Bu yüzden kareler küçükken $\varphi$, her $S \cap D$ üzerinde $\varepsilon$'dan az değişir ve grafiğinin $S$ üzerindeki parçası hacmi $\varepsilon \, v(S)$ olan bir kutunun içinde kalır. $f = 1$ için bu, $v(E) = \iint_D (\psi - \varphi) \, dA$ sonucunu verir. Böylece $D$ üzerinde $f \ge 0$ fonksiyonunun grafiğinin altında kalan cismin hacmi, ilk kısımdaki resmin söylediği gibi $\iint_D f \, dA$ olur.

Bir cismi yatay dilimlere de ayırabiliriz. $E$, $c$ ile $d$ yükseklikleri arasında kalsın ve $E_z$, onun $z$ yüksekliğindeki dilimi, yani düzlemin bir bölgesi olsun. @thm:fubini-box teoremini $1_E$ için dış değişken $z$, iç değişkenler $(x, y)$ olarak uygulayın: her $E_z$ dilimi Jordan ölçülebilirse ve alanı $a(z)$ ise, ayrıca $E$ Jordan ölçülebilirse şu eşitlik geçerlidir:
$$ v(E) = \int_c^d a(z) \, dz . $$ {#eq:mult-slices}
Bu, Cavalieri ilkesidir: her yükseklikte dilimlerinin alanları aynı olan iki cismin hacmi aynıdır.

::: example ex:mult-tetrahedron (Bir dörtyüzlünün hacmi)
$a, b, c > 0$ olsun ve $E$, $x, y, z \ge 0$ ve $x/a + y/b + z/c \le 1$ koşullarını sağlayan noktaların oluşturduğu, @fig:mult-tetrahedron-volume ile gösterilen dörtyüzlü olsun. $0 \le z \le c$ için $z$ yüksekliğindeki dilimi, $x, y \ge 0$, $x/a + y/b \le 1 - z/c$ üçgenidir ve dik kenarları $a(1 - z/c)$ ile $b(1 - z/c)$'dir. Alanı $a(z) = \frac{ab}{2} (1 - z/c)^2$ olur ve @eq:mult-slices gereğince hacim şudur:
$$ v(E) = \frac{ab}{2} \int_0^c \Big( 1 - \frac{z}{c} \Big)^2 dz = \frac{ab}{2} \cdot \frac{c}{3} = \frac{abc}{6} . $$
Aynı sonucu, $D$ üçgeni $x, y \ge 0$, $x/a + y/b \le 1$ olarak, $\varphi = 0$ ve $\psi = c(1 - x/a - y/b)$ alarak @eq:mult-fubini-solid ile de buluruz. Hacim, kenarları $a$, $b$ ve $c$ olan kutunun hacminin altıda biridir.
:::

::: figure fig:mult-tetrahedron-volume {fig=n2-tetrahedron-volume width=0.5}
$a = 2$, $b = 1.5$, $c = 1.2$ için ilk oktantta $x/a + y/b + z/c \le 1$ dörtyüzlüsü ve $z = 0.5$ yüksekliğindeki dilimi. Dilim, alt yüzün $1 - z/c$ katına ölçeklenmiş bir kopyasıdır, bu yüzden alanı $\frac{ab}{2}(1 - z/c)^2$'dir. Hacim $abc/6 = 0.6$'dır.
:::

::: check chk:mult-regions
1. $y = x$ ile $y = x^2$ arasındaki bölgenin alanını @thm:fubini-region ile her iki sırayla bulun.
2. $\int_0^1 \int_y^1 \sin(x^2) \, dx \, dy$ integralinde integrasyon sırasını değiştirin ve integrali hesaplayın.
:::
