---
title: Doğrusal bileşimler ve germe
source: content/A1-linear-algebra/01-vectors/03-linear-combinations.md
source_hash: "19f753a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün açılışındaki robota dönelim. Robot $\mathbf{u} = (2, 1)$ hareketini ve $\mathbf{v} = (1, 3)$ hareketini istediği kadar yapabilir. $\mathbf{u}$ hareketini $a$ kez, $\mathbf{v}$ hareketini $b$ kez yaptıktan sonra $a\mathbf{u} + b\mathbf{v}$ noktasında durur. Soru şudur: şu eşitliği sağlayan $a$ ve $b$ sayıları var mı?
$$ a(2, 1) + b(1, 3) = (8, 9). $$
Elemanları karşılaştırın: $2a + b = 8$ ve $a + 3b = 9$. İlk denklem $b = 8 - 2a$ verir. Bunu ikinci denklemde yerine koyarsak $a + 24 - 6a = 9$ olur, yani $a = 3$ ve $b = 2$. Robot oraya üç $\mathbf{u}$ hareketi ve iki $\mathbf{v}$ hareketiyle, hangi sırayla yaparsa yapsın, ulaşır. @fig:grid-of-combinations bir rotayı gösteriyor.

::: figure fig:grid-of-combinations {fig=a1-grid-of-combinations width=0.7}
$\mathbf{u} = (2, 1)$ ve $\mathbf{v} = (1, 3)$ için $a$ ve $b$ tam sayı olmak üzere $a\mathbf{u} + b\mathbf{v}$ noktaları. Eğik bir ızgara oluştururlar. $\mathbf{u}, \mathbf{u}, \mathbf{u}, \mathbf{v}, \mathbf{v}$ rotası $3\mathbf{u} + 2\mathbf{v} = (8, 9)$ noktasında biter.
:::

::: definition def:linear-combination (Doğrusal bileşim)
$\mathbf{v}_1, \dots, \mathbf{v}_k$, $\mathbb{R}^n$ içinde vektörler olsun. $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörlerinin bir **doğrusal bileşim**i (linear combination) şu biçimde bir vektördür:
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k $$
Burada $c_1, \dots, c_k$ gerçek sayılardır. $c_i$ sayıları bileşimin [ağırlıklar]{.idx}ıdır.
:::

::: lean def:linear-combination
:::

Robot ağırlık olarak tam sayıları kullandı. Tanım ise bütün gerçek sayılara izin verir: yarım hareket ya da geriye doğru bir hareket de olabilir. Gerçek ağırlıklarla robot düzlemin her noktasına ulaşabilir. $(x, y)$ noktasına ulaşmak için şunlar gerekir:
$$ 2a + b = x, \qquad a + 3b = y, $$
ve yukarıdaki adımlar şunu verir:
$$ a = \frac{3x - y}{5}, \qquad b = \frac{2y - x}{5}. $$
Kontrol için bunları yerine koyun: $2a + b = (6x - 2y + 2y - x)/5 = x$ ve $a + 3b = (3x - y + 6y - 3x)/5 = y$. Yalnızca tam ağırlıklarla robot $(1, 0)$ noktasına ulaşamaz: orada $a = \tfrac35$ ve $b = -\tfrac15$ olur ve işe yarayan ağırlıklar yalnızca bunlardır.

::: definition def:span (Germe)
$\mathbf{v}_1, \dots, \mathbf{v}_k$, $\mathbb{R}^n$ içinde vektörler olsun. Bu vektörlerin **germe**si (span), onların bütün doğrusal bileşimlerinin [[set>|kümesidir]]:
$$ \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k) = \{\, c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
:::

Lean'de germe, bir $c$ sayı listesinin $\mathbf{x}$ bileşimini verdiği $\mathbf{x}$ vektörlerinin kümesidir:

::: lean def:span
:::

Yukarıdaki hesap $\operatorname{span}((2, 1), (1, 3)) = \mathbb{R}^2$ olduğunu gösterir.

::: example ex:span-of-one-vector (Tek bir vektörün germesi)
Tek bir $\mathbf{v}$ vektörünün germesi, onun $c\mathbf{v}$ katlarının kümesidir. $\mathbf{v} \neq \mathbf{0}$ ise bu, @fig:scalar-multiples içindeki gibi orijinden geçen ve $\mathbf{v}$ yönündeki doğrudur. $\mathbf{0}$ vektörünün germesi, tek noktalı $\{\mathbf{0}\}$ kümesidir.
:::

$\mathbb{R}^3$ içinde üçüncü bir yöne yer vardır. $\mathbf{w}_1 = (1, 0, 1)$ ve $\mathbf{w}_2 = (0, 1, 1)$ alın. Bir bileşim $a\mathbf{w}_1 + b\mathbf{w}_2 = (a, b, a + b)$ biçimindedir: üçüncü elemanı ilk ikisinin toplamıdır. Dolayısıyla germe, @fig:span-line-plane içinde çizilen $x + y - z = 0$ düzlemidir.

::: figure fig:span-line-plane {fig=a1-span-line-plane width=0.95}
$\mathbb{R}^3$ içinde germeler. (a)'da $\mathbf{w}_1 = (1, 0, 1)$ vektörünün katları orijinden geçen bir doğruyu doldurur. (b)'de $\mathbf{w}_1$ ve $\mathbf{w}_2 = (0, 1, 1)$ vektörlerinin bileşimleri $x + y - z = 0$ düzlemini doldurur. Paralelkenarın köşegeni $\mathbf{w}_1 + \mathbf{w}_2$'dir.
:::

::: example ex:three-vectors (Üçüncü bir vektör, düzlemin içinde ya da dışında)
$\mathbf{w}_3 = (1, 1, 2)$ ekleyin. $\mathbf{w}_3 = \mathbf{w}_1 + \mathbf{w}_2$ olduğu için $\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3$ vektörlerinin her bileşimi yalnızca $\mathbf{w}_1$ ve $\mathbf{w}_2$'nin bir bileşimidir:
$$ a\mathbf{w}_1 + b\mathbf{w}_2 + c\mathbf{w}_3 = (a + c)\mathbf{w}_1 + (b + c)\mathbf{w}_2 . $$
Germe yine o düzlemdir. Şimdi $\mathbf{w}_3$ yerine $\mathbf{e}_3 = (0, 0, 1)$ ekleyin. Elemanları $0 + 0 - 1 \neq 0$ verir, yani bu vektör düzlemin dışındadır ve artık $\mathbb{R}^3$ içindeki her vektör bir bileşimdir:
$$ (x, y, z) = x\mathbf{w}_1 + y\mathbf{w}_2 + (z - x - y)\mathbf{e}_3 . $$
Böylece $\operatorname{span}(\mathbf{w}_1, \mathbf{w}_2, \mathbf{e}_3) = \mathbb{R}^3$ olur. @fig:three-vectors iki durumu gösteriyor.
:::

::: figure fig:three-vectors {fig=a1-three-vectors width=0.8}
Üçüncü bir vektör. (a)'da $\mathbf{w}_3 = (1, 1, 2)$ vektörü, $\mathbf{w}_1$ ve $\mathbf{w}_2$ üzerine kurulan paralelkenarın köşegenidir. Bu yüzden onların düzleminde yer alır ve germelerine bir şey katmaz. (b)'de $\mathbf{e}_3 = (0, 0, 1)$ vektörü düzlemden çıkar. Kesikli doğru parçası, ucundan düzleme iner.
:::

$\mathbf{e}_1 = (1, 0, 0)$, $\mathbf{e}_2 = (0, 1, 0)$, $\mathbf{e}_3 = (0, 0, 1)$ vektörleri $\mathbb{R}^3$'ün [standart birim vektör]{.idx}leridir ve $(x, y, z) = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3$ olur. $\mathbb{R}^n$ içinde $\mathbf{e}_i$ vektörünün $i$. elemanı 1, diğer bütün elemanları 0'dır.

$\mathbb{R}^2$ içinde düzlemi germeyen vektör çiftleri de vardır. $(1, 2)$ ve $(2, 4)$ vektörlerinin ikisi de $y = 2x$ doğrusu üzerindedir ve $a(1, 2) + b(2, 4) = (a + 2b)(1, 2)$ biçimindeki her bileşim de öyledir. Bu vektörlerin germesi o doğrudur ve $(8, 9)$ onun üzerinde değildir, çünkü $9 \neq 2 \cdot 8$.

## Bir germe neleri içerir

Bir germe kapalıdır: toplamlarla ve katlarla ondan çıkamazsınız. Bölüm 4, bu özelliği alt uzayın tanımına dönüştürür.

::: proposition prop:span-closed (Bir germe toplamlar ve katlar altında kapalıdır)
$\mathbf{v}_1, \dots, \mathbf{v}_k$, $\mathbb{R}^n$ içinde vektörler ve $S = \operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ olsun. O zaman:

1. $S$, $\mathbf{0}$ vektörünü ve her $\mathbf{v}_i$ vektörünü içerir;
2. $\mathbf{x}$ ve $\mathbf{y}$ vektörleri $S$ içindeyse $\mathbf{x} + \mathbf{y}$ de $S$ içindedir;
3. $\mathbf{x}$ vektörü $S$ içindeyse ve $c$ bir gerçek sayıysa $c\mathbf{x}$ de $S$ içindedir.
:::

::: proof
1\. madde için bütün ağırlıkları 0 alın, $\mathbf{0}$ elde edersiniz. $\mathbf{v}_i$ üzerinde ağırlığı 1, diğerlerinde 0 alın, $\mathbf{v}_i$ elde edersiniz. 2. madde için $\mathbf{x} = a_1\mathbf{v}_1 + \dots + a_k\mathbf{v}_k$ ve $\mathbf{y} = b_1\mathbf{v}_1 + \dots + b_k\mathbf{v}_k$ yazın. @prop:vector-arithmetic içindeki kurallara göre
$$ \mathbf{x} + \mathbf{y} = (a_1 + b_1)\mathbf{v}_1 + \dots + (a_k + b_k)\mathbf{v}_k , $$
olur. Bu bir doğrusal bileşimdir, dolayısıyla $S$ içindedir. 3. madde için aynı kurallar $c\mathbf{x} = (c a_1)\mathbf{v}_1 + \dots + (c a_k)\mathbf{v}_k$ verir ve bu da $S$ içindedir.
:::

::: lean prop:span-closed
:::

@ex:three-vectors, birçok bölümde yeniden karşımıza çıkan bir sorunun ilk örneğini gösterir. $\mathbf{w}_3$ vektörü $\mathbf{w}_1$ ve $\mathbf{w}_2$'nin bir bileşimidir, bu yüzden yeni bir yön eklemez. $\mathbf{e}_3$ ise bileşim değildir, bu yüzden bir yön ekler. Bölüm 5 bu özelliğe [[linear-independence>|doğrusal bağımsızlık]] adını verir ve onu kesin hâle getirir. Bölüm 2, herhangi bir vektör listesinin germesinde bir vektörün olup olmadığına karar veren bir yöntem verir. Bu yöntem, robot için elle yaptığımız yok etmedir.

::: pitfall
İki vektörün germesi her zaman bir düzlem değildir. Bir vektör ötekinin katıysa germe bir doğrudur, ikisi de $\mathbf{0}$ ise germe tek bir nokta olan $\mathbf{0}$'dır. “Düzlem” demeden önce katları kontrol edin.
:::

::: pitfall
Bir germe her zaman $\mathbf{0}$ vektörünü içerir. Bu yüzden $x + y = 1$ gibi orijinden geçmeyen bir doğru ya da düzlem, hiçbir vektör kümesinin germesi değildir.
:::

::: check chk:linear-combinations
1. $(5, 5)$ vektörünü $(2, 1)$ ve $(1, 3)$ vektörlerinin bir doğrusal bileşimi olarak yazın.
2. $(1, 1, 1)$ vektörü $\operatorname{span}((1, 0, 1), (0, 1, 1))$ içinde midir?
3. $\operatorname{span}((1, -1), (-3, 3))$ kümesini betimleyin.
:::
