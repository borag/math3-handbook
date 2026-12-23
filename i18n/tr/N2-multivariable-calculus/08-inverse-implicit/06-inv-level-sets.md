---
title: Düzey kümeleri ve teğet uzaylar
source: content/N2-multivariable-calculus/08-inverse-implicit/06-inv-level-sets.md
source_hash: "fb8bab07"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\{\mathbf{x} : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$ düzey kümesi, küre gibi pürüzsüz bir yüzey olabilir. Koninin tepe noktasındaki ya da sekiz şeklinin merkezindeki gibi köşeleri ve kesişmeleri de olabilir. Kapalı fonksiyon teoremi iyi noktaları kötü noktalardan ayırır: Jacobi matrisinin tam ranklı olduğu bir noktada düzey kümesi bir grafiktir ve teğet yönleri bir alt uzay oluşturur. Bölüm 9 bu bilgileri düzey kümeleri üzerinde ekstremum bulmak için kullanır.

## Regüler değerler

::: definition def:regular-value (Regüler nokta ve regüler değer)
$U \subseteq \mathbb{R}^n$ açık olsun ve $\mathbf{F} \colon U \to \mathbb{R}^m$, $m \le n$ olmak üzere $C^1$ sınıfından olsun. $D\mathbf{F}(\mathbf{x})$ matrisinin rankı $m$ ise $U$'nun $\mathbf{x}$ noktasına $\mathbf{F}$'nin **regüler nokta**sı (regular point) denir. $U$'nun $\mathbf{F}(\mathbf{x}) = \mathbf{c}$ olan her $\mathbf{x}$ noktası bir regüler nokta ise $\mathbb{R}^m$'nin $\mathbf{c}$ vektörüne $\mathbf{F}$'nin **regüler değer**i (regular value) denir. $\mathbf{F}(\mathbf{a}) = \mathbf{c}$ ve $\mathbf{a}$ bir regüler nokta ise $\mathbf{c}$'ye $\mathbf{a}$ yakınında bir regüler değer deriz.
:::

::: lean def:regular-value
:::

$m$ rankı, bir $m \times n$ matrisin olabilecek en büyük rankıdır. Bu, $D\mathbf{F}(\mathbf{x})$ matrisinin $m$ satırının, yani $F_1, \dots, F_m$ bileşenlerinin gradyanlarının doğrusal bağımsız olması demektir. Tek bir fonksiyon için, yani $m = 1$ iken, bir nokta $\nabla F(\mathbf{x}) \ne \mathbf{0}$ olduğunda regülerdir. Bu yüzden regüler olmayan noktalar Bölüm 7'deki kritik noktalardır (@def:critical-point). $\mathbf{F}$'nin almadığı bir değer, kontrol edilecek bir şey olmadığı için bir regüler değerdir.

“$\mathbf{a}$ yakınında regüler değer” sözü süreklilikle haklı çıkar. $D\mathbf{F}(\mathbf{a})$ matrisinin rankı $m$ ise sütunlarından bazı $m$ tanesi, determinantı sıfırdan farklı bir matris oluşturur. Bu determinant, $D\mathbf{F}(\mathbf{x})$ matrisinin elemanlarına göre bir polinomdur (@thm:det-formula). Dolayısıyla $\mathbf{x}$'in sürekli bir fonksiyonudur ve $\mathbf{a}$ çevresindeki bir yuvarda sıfırdan farklı kalır. Böylece $\mathbf{a}$ yakınındaki bütün noktalar da regüler noktadır.

::: corollary cor:inv-level-set-graph (Regüler noktalar yakınında düzey kümeleri) {lean="none: the statement chooses m of the n coordinates and puts them last, and this library states the implicit function theorem only for a given split of the coordinates"}
$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{F} \colon U \to \mathbb{R}^m$, $m < n$ olmak üzere $C^1$ sınıfından olsun ve $\mathbf{a}$, $\mathbf{F}(\mathbf{a}) = \mathbf{c}$ olan bir regüler nokta olsun. $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$ olsun. O zaman koordinatlardan $m$ tanesi ve $\mathbf{a} \in W$ olan bir açık $W$ kümesi vardır öyle ki $S$'nin $W$ içindeki noktaları bir $C^1$ dönüşümünün grafiğini oluşturur. Bu dönüşüm, söz konusu $m$ koordinatı diğer $n - m$ koordinatın fonksiyonları olarak verir.
:::

::: proof
$D\mathbf{F}(\mathbf{a})$ matrisinin doğrusal bağımsız $m$ sütunu vardır. Bu sütunların kare matrisi tersinirdir. Koordinatları, bu sütunlar sona gelecek biçimde yeniden numaralandırın ve @thm:implicit-function teoremini uygulayın.
:::

Yani regüler bir noktanın yakınında düzey kümesi, uzayda bükülmüş bir $\mathbb{R}^{n-m}$ parçasına benzer: $n - m = 1$ iken bir eğri, $n - m = 2$ iken bir yüzey.

## Teğet uzay

Bir $S$ düzey kümesinin $\mathbf{a}$ noktasından hangi yönlerde ayrılıp $S$ içinde kalabilirsiniz? $S$ içinde $\mathbf{a}$'dan geçen bir eğrinin $\mathbf{a}$'da bir hız vektörü vardır ve biz bu vektörleri bir araya getiririz.

::: definition def:tangent-space-level-set (Bir düzey kümesinin teğet uzayı)
$S$, $\mathbb{R}^n$'nin bir kümesi olsun ve $\mathbf{a} \in S$ olsun. Değerleri $S$ içinde olan ve $\boldsymbol{\gamma}(0) = \mathbf{a}$, $\boldsymbol{\gamma}'(0) = \mathbf{v}$ koşullarını sağlayan bir $\delta > 0$ ve $C^1$ sınıfından bir $\boldsymbol{\gamma} \colon (-\delta, \delta) \to \mathbb{R}^n$ eğrisi varsa, $\mathbb{R}^n$'nin $\mathbf{v}$ vektörüne $S$'nin $\mathbf{a}$'daki bir teğet vektörü denir. $S$'nin $\mathbf{a}$'daki teğet vektörlerinin kümesine $S$'nin $\mathbf{a}$'daki **teğet uzay**ı (tangent space) denir ve $T_{\mathbf{a}}S$ ile gösterilir.
:::

::: lean def:tangent-space-level-set
:::

Sıfır vektörü her zaman bir teğet vektördür: sabit eğriyi alın. Bir düzey kümesinin regüler bir noktasında teğet uzay bir alt uzaydır ve onu Jacobi matrisi betimler.

::: proposition prop:tangent-space-kernel (Teğet uzay bir çekirdektir)
$U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{F} \colon U \to \mathbb{R}^m$, $m < n$ olmak üzere $C^1$ sınıfından olsun, $S = \{\mathbf{x} \in U : \mathbf{F}(\mathbf{x}) = \mathbf{c}\}$ olsun ve $\mathbf{a}$, $S$'nin bir noktası ve $\mathbf{F}$'nin bir regüler noktası olsun. O zaman şu eşitlik sağlanır:
$$ T_{\mathbf{a}}S = \ker D\mathbf{F}(\mathbf{a}) = \{ \mathbf{v} \in \mathbb{R}^n : D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0} \} . $$ {#eq:inv-tangent-kernel}
Özellikle $T_{\mathbf{a}}S$, $\mathbb{R}^n$'nin $n - m$ boyutlu bir alt uzayıdır.
:::

::: proof
$\mathbf{v}$, $\boldsymbol{\gamma}$ eğrisiyle verilen bir teğet vektör olsun. O zaman $|t| < \delta$ için $\mathbf{F}(\boldsymbol{\gamma}(t)) = \mathbf{c}$ olur. Zincir kuralıyla $t = 0$'da türev alın (@thm:chain-rule-rn): $D\mathbf{F}(\mathbf{a})\boldsymbol{\gamma}'(0) = \mathbf{0}$. Demek ki $\mathbf{v}$ çekirdeğin içindedir.

Tersine, $D\mathbf{F}(\mathbf{a})\mathbf{v} = \mathbf{0}$ olsun. Koordinatları @cor:inv-level-set-graph sonucundaki gibi yeniden numaralandırın. Böylece $B$ tersinir olmak üzere $D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$ olur, $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$ yazılır ve $\mathbf{v} = (\mathbf{p}, \mathbf{q})$ aynı biçimde yazılır. O zaman $A\mathbf{p} + B\mathbf{q} = \mathbf{0}$ olur, yani $\mathbf{q} = -B^{-1}A\mathbf{p}$. $V$, $W$ ve $\boldsymbol{\varphi}$'yi @thm:implicit-function teoreminden alın. $V$ açık olduğundan, $|t| < \delta$ için $\mathbf{b} + t\mathbf{p} \in V$ olan bir $\delta > 0$ vardır. Şunu yazın:
$$ \boldsymbol{\gamma}(t) = \big(\mathbf{b} + t\mathbf{p}, \ \boldsymbol{\varphi}(\mathbf{b} + t\mathbf{p})\big) . $$
Bu eğri @eq:inv-implicit-graph gereğince $S$ içindedir, $C^1$ sınıfındandır, $\boldsymbol{\gamma}(0) = \mathbf{a}$ olur ve zincir kuralı ile @eq:inv-implicit-jacobian gereğince şu eşitlik sağlanır:
$$ \boldsymbol{\gamma}'(0) = \big(\mathbf{p}, \ D\boldsymbol{\varphi}(\mathbf{b})\mathbf{p}\big) = (\mathbf{p}, \ -B^{-1}A\mathbf{p}) = (\mathbf{p}, \mathbf{q}) = \mathbf{v} . $$
Demek ki $\mathbf{v}$ bir teğet vektördür. Koordinatları yeniden numaralandırmak, $\mathbf{v}$'nin koordinatlarını ve $D\mathbf{F}(\mathbf{a})$'nın sütunlarının yerlerini aynı biçimde değiştirdiği için ispatı değiştirmez.

Rankı $m$ olan bir $m \times n$ matrisin çekirdeğinin boyutu, rank-sıfırlık teoremi gereğince $n - m$'dir (@thm:rank-nullity-maps).
:::

::: lean prop:tangent-space-kernel
:::

Çekirdek, $D\mathbf{F}(\mathbf{a})$ matrisinin bütün satırlarına, yani $\nabla F_1(\mathbf{a}), \dots, \nabla F_m(\mathbf{a})$ gradyanlarına ortogonal olan vektörlerden oluşur. Tek bir denklem için $T_{\mathbf{a}}S$, Bölüm 5'teki gibi $\nabla F(\mathbf{a})$'ya ortogonal düzlemdir (@prop:chain-gradient-level-set). $\mathbf{a} + T_{\mathbf{a}}S$ kümesi teğet düzlemdir, $n - m = 1$ iken de teğet doğrudur. $S$ iki değişkenli bir fonksiyonun grafiği olduğunda bu, Bölüm 4'teki teğet düzlemdir (@def:tangent-plane).

## Örnekler

::: example ex:inv-ellipsoid (Bir elipsoit)
$F(x, y, z) = x^2 + 2y^2 + 3z^2$ olsun. Gradyanı $(2x, 4y, 6z)$ yalnızca orijinde sıfırdır ve orada $F = 0$ olur. Bu yüzden $c \ne 0$ olan her değer bir regüler değerdir ve $c > 0$ için düzey kümesi bir elipsoittir. $c = 6$ ve $\mathbf{a} = (1, 1, 1)$ alın. O zaman $\nabla F(\mathbf{a}) = (2, 4, 6)$ olur ve
$$ T_{\mathbf{a}}S = \{ \mathbf{v} : 2v_1 + 4v_2 + 6v_3 = 0 \} = \{ \mathbf{v} : v_1 + 2v_2 + 3v_3 = 0 \} . $$
$\mathbf{a} + T_{\mathbf{a}}S$ teğet düzlemi, @fig:inv-level-surface içindeki resimde görüldüğü gibi $x + 2y + 3z = 6$ düzlemidir. $F_z(\mathbf{a}) = 6 \ne 0$ olduğundan $\mathbf{a}$ yakınında elipsoit bir $z = \varphi(x, y)$ grafiğidir. Burada $\varphi(x, y) = \sqrt{(6 - x^2 - 2y^2)/3}$ olur ve
$$ \frac{\partial \varphi}{\partial x}(1, 1) = -\frac{F_x}{F_z} = -\frac13, \qquad \frac{\partial \varphi}{\partial y}(1, 1) = -\frac{F_y}{F_z} = -\frac23 . $$
Grafiğin $z = 1 - \tfrac13(x - 1) - \tfrac23(y - 1)$ teğet düzlemi de aynı düzlemdir.
:::

::: figure fig:inv-level-surface {fig=n2-level-surface width=0.6}
$x^2 + 2y^2 + 3z^2 = 6$ elipsoidi, bir regüler değerin düzey kümesidir. $\mathbf{a} = (1, 1, 1)$ noktasında $(2, 4, 6)$ gradyanı yüzeye normaldir ve $x + 2y + 3z = 6$ teğet düzlemi yüzeye değer.
:::

::: example ex:inv-lemniscate (Sekiz şekli)
$F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$ olsun. Gradyanı şudur:
$$ \nabla F(x, y) = \big( 4x(x^2 + y^2 - 1), \ 4y(x^2 + y^2 + 1) \big) . $$
İkinci bileşen yalnızca $y = 0$ için sıfırdır ve o zaman birinci bileşen $x = 0$ ve $x = \pm 1$ için sıfırdır. Böylece kritik noktalar, $F = 0$ olan $(0, 0)$ ve $F = -1$ olan $(\pm 1, 0)$ noktalarıdır. $0$ ve $-1$ dışındaki her $c$ değeri regülerdir. @fig:inv-figure-eight içindeki resim düzey kümelerini gösterir. $c = -0.6$ için düzey kümesi iki ovaldir, $c = 0.6$ için tek bir kapalı eğridir. İkisi de her noktasında bir teğet doğrusu olan pürüzsüz eğrilerdir.

$F = 0$ düzey kümesi Bernoulli'nin lemniskatıdır, yani bir sekiz şeklidir. Orijinin yakınında $F(x, y) = -2(x^2 - y^2) + (x^2 + y^2)^2$ olur ve eğri $y = \pm x$ doğrularına benzer. $(0, 0)$ yakınında eksenlerin hiçbiri üzerinde bir grafik değildir. Lemniskat içinde kalan ve orijinden geçen eğrilerin hızları arasında $(1, 1)$ ve $(1, -1)$ vardır ama bunların toplamı olan $(2, 0)$ yoktur. Gerçekten, lemniskat içinde $\boldsymbol{\gamma}(0) = \mathbf{0}$ ve $\boldsymbol{\gamma}'(0) = \mathbf{v}$ olan bir $C^1$ eğrisi $\boldsymbol{\gamma}$ için $F(\boldsymbol{\gamma}(t)) = 0$ eşitliğini $t^2$'ye bölün ve $t \to 0$ alın. Bu, $v_1^2 = v_2^2$ verir. Demek ki orijindeki teğet vektörler bir alt uzay oluşturmaz. $F = -1$ düzey kümesi $(\pm 1, 0)$ iki noktasından oluşur ve bu hiç de bir eğri değildir.
:::

::: figure fig:inv-figure-eight {fig=n2-figure-eight width=0.75}
$F(x, y) = (x^2 + y^2)^2 - 2(x^2 - y^2)$ fonksiyonunun düzey eğrileri. $0$ düzeyi, $(0, 0)$ kritik noktasında kendini kesen lemniskattır. $-0.6$ (minimum noktaları $(\pm 1, 0)$ çevresinde iki oval) ve $0.6$ (tek eğri) regüler düzeyleri pürüzsüz eğrilerdir.
:::

::: example ex:inv-cone (Bir koni)
$x^2 + y^2 - z^2 = 0$ düzey kümesi bir çift konidir. $(2x, 2y, -2z)$ gradyanı $\mathbf{0}$ tepe noktasında sıfırdır, bu yüzden $0$ bir regüler değer değildir. $v_1^2 + v_2^2 = v_3^2$ olan her $t\mathbf{v}$ doğrusu koninin içindedir, bu yüzden böyle her $\mathbf{v}$ tepe noktasında bir teğet vektördür. Başka vektörler teğet vektör değildir: koni içinde $\boldsymbol{\gamma}(0) = \mathbf{0}$ olan bir $C^1$ eğrisi $\gamma_1(t)^2 + \gamma_2(t)^2 = \gamma_3(t)^2$ koşulunu sağlar ve $t^2$'ye bölüp $t \to 0$ almak $v_1^2 + v_2^2 = v_3^2$ verir. Demek ki tepe noktasındaki teğet vektörler koninin kendisini oluşturur ve bu bir alt uzay değildir. Koninin diğer her noktasında gradyan sıfır değildir ve koni orada pürüzsüz bir yüzeydir.
:::

::: check chk:inv-level-sets
1. $F(x, y) = x^3 - 3x - y^2$ fonksiyonunun kritik değerlerini bulun. Hangi $c$ için $F = c$ düzey kümesi her noktasında pürüzsüz bir eğridir?
2. $\mathbf{F}(x, y, z) = (x^2 + y^2 - z^2, \ z)$ olsun. $(0, \sqrt2)$ değerinin $\mathbf{F}$'nin bir regüler değeri olduğunu gösterin ve $\mathbf{F} = (0, \sqrt2)$ düzey kümesinin $(1, 1, \sqrt2)$ noktasındaki teğet uzayını bulun.
:::
