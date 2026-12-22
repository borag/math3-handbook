---
title: Grafikler ve seviye kümeleri
source: content/G3-curves-and-surfaces/03-regular-surfaces/02-rsf-graphs-levels.md
source_hash: "c6a68ba9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç koşulu harita harita kontrol etmek yavaştır. İki teorem, bu kitaptaki yüzeylerin çoğunu bir anda verir: bir grafik regüler yüzeydir ve bir fonksiyonun regüler bir değer aldığı küme de regüler yüzeydir. Tersine, her regüler yüzey, her noktasının yakınında bir grafiktir. Bu, bir koninin tepe noktasında regüler yüzey olmadığını gösteren bir test verir.

## Grafikler

::: theorem thm:rsf-graph (Grafikler regüler yüzeylerdir)
$U \subseteq \mathbb{R}^2$ açık olsun ve $f \colon U \to \mathbb{R}$ pürüzsüz olsun. O zaman $\{ (x, y, f(x, y)) : (x, y) \in U \}$ grafiği regüler yüzeydir ve onu tek başına $\mathbf{x}(u, v) = (u, v, f(u, v))$ parametrizasyonu örter.
:::

::: proof
Grafik, $\mathbb{R}^3$ içindeki $V = U \times \mathbb{R}$ açık kümesi için $V \cap S$ kümesidir ve $\mathbf{x}$, $U$'yu bunun üzerine gönderir. $\mathbf{x}$ dönüşümü pürüzsüzdür. $\mathbf{g}(x, y, z) = (x, y)$ izdüşümü $V$ üzerinde süreklidir ve $\mathbf{x}$'i geri alır, bu yüzden @lem:rsf-continuous-inverse koşul 2'yi verir. Son olarak $\mathbf{x}_u = (1, 0, f_u)$ ve $\mathbf{x}_v = (0, 1, f_v)$ doğrusal bağımsızdır, çünkü ilk iki koordinatlarından oluşan vektörler öyledir.
:::

::: lean thm:rsf-graph
:::

Aynısı, öbür koordinat düzlemleri üzerindeki $x = f(y, z)$ ve $y = f(x, z)$ grafikleri için de geçerlidir. $z = x^2 + y^2$ paraboloidi ve $z = xy$ eyeri tek haritalı regüler yüzeylerdir.

## Seviye kümeleri

::: theorem thm:rsf-level-set (Regüler değerlerin seviye kümeleri)
$W \subseteq \mathbb{R}^3$ açık olsun, $F \colon W \to \mathbb{R}$ pürüzsüz olsun ve $c$, $F$'nin bir [[regular-value|regüler değeri]] olsun. $S = F^{-1}(c)$ kümesi boş değilse regüler yüzeydir.
:::

::: proof
$\mathbf{p} \in S$ olsun. $c$ regüler değer olduğu için $\nabla F(\mathbf{p}) \ne \mathbf{0}$ olur. $F_z(\mathbf{p}) \ne 0$ olsun; koordinatların adları değiştirilirse öbür durumlar aynıdır. $\mathbf{p} = (a, b, d)$ yazın. $n = 3$ ve $m = 1$ ile kapalı fonksiyon teoremi (@thm:implicit-function), $\mathbb{R}^2$ içinde $(a, b)$'yi içeren bir $U$ açık kümesi, $\mathbb{R}^3$ içinde $\mathbf{p}$'yi içeren bir $V$ açık kümesi ve aşağıdaki özelliğe sahip pürüzsüz bir $\varphi \colon U \to \mathbb{R}$ fonksiyonu verir:
$$ V \cap S = \{ (u, v, \varphi(u, v)) : (u, v) \in U \} . $$
Yani $V \cap S$ bir grafiktir ve @thm:rsf-graph gereğince $(u, v, \varphi(u, v))$ dönüşümü bunun üzerinde üç koşulu sağlar. $V \cap S$, $S$ içinde açık olduğundan bu, $S$'nin $\mathbf{p}$ noktasındaki bir haritasıdır.
:::

::: example ex:rsf-quadrics (Elipsoitler ve hiperboloitler)
$a, b, c > 0$ için
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 $$
elipsoidi, soldaki $F$ polinomu için $F^{-1}(1)$ kümesidir. Gradyanı $2(x/a^2, y/b^2, z/c^2)$ yalnızca orijinde $\mathbf{0}$ olur ve orada $F = 0$'dır. Yani $1$ bir regüler değerdir ve elipsoit regüler yüzeydir. $x^2 + y^2 - z^2 = 1$ tek kanatlı hiperboloidi ve $-x^2 - y^2 + z^2 = 1$ iki kanatlı hiperboloidi de aynı nedenle regüler yüzeylerdir; gradyanları $2(x, y, -z)$ ya da onun negatifidir. @fig:rsf-level-sets içindeki resim üç yüzeyi gösterir.
:::

::: figure fig:rsf-level-sets {fig=g3-rsf-level-sets width=1.0}
Regüler değerlerin üç seviye kümesi: $x^2/4 + y^2 + z^2/0.64 = 1$ elipsoidi, $x^2 + y^2 - z^2 = 1$ tek kanatlı hiperboloidi ve $-x^2 - y^2 + z^2 = 1$ iki kanatlı hiperboloidi.
:::

::: example ex:rsf-torus-level (Simit)
$0 < r < a$ olsun. N2'deki [[torus|simit]], $z = 0$ düzleminde $z$ ekseni etrafındaki $a$ yarıçaplı çembere uzaklığı $r$ olan noktaların kümesidir. $\rho = \sqrt{x^2 + y^2}$ ile bu küme, şu fonksiyonun $F = r^2$ seviye kümesidir:
$$ F(x, y, z) = (\rho - a)^2 + z^2 , $$
burada $F$, pürüzsüz olduğu $W = \{ \rho > 0 \}$ açık kümesi üzerinde tanımlıdır. Gradyanı $2\big( (\rho - a)x/\rho, \ (\rho - a)y/\rho, \ z \big)$ ifadesidir. Bu gradyan yalnızca $z = 0$ ve $\rho = a$ olduğunda, yani çemberin kendisi üzerinde $\mathbf{0}$ olur ve orada $F = 0 \ne r^2$'dir. Yani simit regüler yüzeydir. Simit $W$ içinde yer alır, çünkü noktalarında $\rho \ge a - r > 0$ olur.
:::

## Her yüzey yerel olarak bir grafiktir

@thm:rsf-graph teoreminin karşıtı her noktanın yakınında geçerlidir.

::: proposition prop:rsf-local-graph (Regüler yüzeyler yerel olarak grafiktir)
$S$ bir regüler yüzey ve $\mathbf{p} \in S$ olsun. O zaman $\mathbb{R}^3$ içinde $\mathbf{p} \in V$ olan bir $V$ açık kümesi vardır öyle ki $V \cap S$, bir koordinat düzleminin bir açık kümesi üzerinde pürüzsüz bir fonksiyonun grafiğidir: $z = f(x, y)$, $y = f(x, z)$ ya da $x = f(y, z)$.
:::

::: proof
$\mathbf{x} = (x, y, z) \colon U \to S$, $\mathbf{x}(\mathbf{q}) = \mathbf{p}$ olan bir harita olsun. $d\mathbf{x}_{\mathbf{q}}$'nun $3 \times 2$ matrisinin rankı $2$'dir, bu yüzden satırlarından ikisi tersinir bir $2 \times 2$ matris oluşturur. $x$ ve $y$ satırlarının oluşturduğunu varsayın; yani $\partial(x, y)/\partial(u, v)$ Jacobi determinantı $\mathbf{q}$'da $0$ değildir. $\pi(x, y, z) = (x, y)$ olsun. Ters fonksiyon teoremi (@thm:inverse-function) gereğince $\pi \circ \mathbf{x}$ dönüşümü, $\mathbf{q}$'yu içeren bir $U_1$ açık kümesinden $\mathbb{R}^2$ içinde $\pi(\mathbf{p})$'yi içeren bir $D$ açık kümesi üzerine bir difeomorfizmadır ve pürüzsüz bir tersi $\mathbf{h} \colon D \to U_1$ vardır (@rem:inv-ck).

Koşul 2 gereğince $\mathbf{x}(U_1)$, $S$ içinde açıktır, bu yüzden $\mathbb{R}^3$ içindeki bir $V$ açık kümesi için $\mathbf{x}(U_1) = V \cap S$ olur. $(x, y) \in D$ için $\mathbf{x}(\mathbf{h}(x, y))$ noktası $V \cap S$ içindedir ve ilk iki koordinatı $(x, y)$'dir. Yani bu nokta, pürüzsüz olan $f = z \circ \mathbf{h}$ ile $(x, y, f(x, y))$'dir. $V \cap S$'nin her noktası bir $\mathbf{w} \in U_1$ için $\mathbf{x}(\mathbf{w})$'dir ve o zaman $\mathbf{w} = \mathbf{h}(\pi(\mathbf{x}(\mathbf{w})))$ olur. Yani $V \cap S$, $f$'nin $D$ üzerindeki grafiğidir. İki satırın öbür seçimleri diğer iki koordinat düzlemini verir.
:::

## Koni

$x^2 + y^2 = z^2$ çift konisi, $F = x^2 + y^2 - z^2$ fonksiyonunun $F = 0$ seviye kümesidir. Gradyanı $2(x, y, -z)$ tepe noktasında $\mathbf{0}$ olur, bu yüzden @thm:rsf-level-set orada uygulanmaz. Teorem uygulanmaz ama bu, koninin regüler olmadığını ispatlamaz. $z = 0$ düzlemi $z^2 = 0$ seviye kümesidir ve $(0, 0, 2z)$ gradyanı düzlemin her yerinde $\mathbf{0}$'dır. @prop:rsf-local-graph ile verilen test soruyu çözer.

::: proposition prop:rsf-cone (Koni tepe noktasında regüler değildir)
$C = \{ x^2 + y^2 = z^2 \}$ olsun. O zaman $C \setminus \{\mathbf{0}\}$ regüler yüzeydir ama $C$ değildir. Tek kanat $C_+ = \{ z = \sqrt{x^2 + y^2} \}$ da regüler yüzey değildir.
:::

::: proof
$\mathbb{R}^3 \setminus \{\mathbf{0}\}$ açık kümesinde $F$'nin gradyanı hiçbir yerde $\mathbf{0}$ değildir, bu yüzden @thm:rsf-level-set gereğince $C \setminus \{\mathbf{0}\}$ regüler yüzeydir.

$C$'nin regüler yüzey olduğunu varsayın. @prop:rsf-local-graph gereğince $\mathbf{0}$'ı içeren bir $V$ açık kümesi vardır öyle ki $V \cap C$, koordinat düzlemlerinden biri üzerinde bir grafiktir. $\mathbf{0}$ merkezli $2\varepsilon$ yarıçaplı yuvar $V$ içinde kalacak şekilde bir $\varepsilon > 0$ alın. $C$'nin $(\varepsilon, 0, \pm\varepsilon)$ noktaları $V$ içindedir ve $x$ ile $y$ değerleri aynıdır. Yani $V \cap C$, $z = f(x, y)$ grafiği değildir. $(0, \pm\varepsilon, \varepsilon)$ noktalarının $x$ ve $z$ değerleri aynıdır, $(\pm\varepsilon, 0, \varepsilon)$ noktalarının da $y$ ve $z$ değerleri aynıdır. Yani $V \cap C$ hiçbir koordinat düzlemi üzerinde grafik değildir; bu bir çelişkidir.

$C_+$ için aynı çiftler, $xz$ düzlemi ve $yz$ düzlemi üzerindeki grafikleri dışlar. $xy$ düzlemi üzerindeki bir grafik, $(0, 0)$ yakınında $\sqrt{x^2 + y^2}$ fonksiyonunun grafiği olurdu, çünkü $C_+$ bu grafiktir. Bu fonksiyonun $(0, 0)$'da $x$'e göre kısmi türevi yoktur, çünkü $\lvert x \rvert$ fonksiyonunun $0$'da türevi yoktur. Yani fonksiyon pürüzsüz değildir; bu bir çelişkidir.
:::

@fig:rsf-cone içindeki resim iki argümanı gösterir. Gauss, bir yüzeyin teğet düzlemi olmayan bir noktasına örnek olarak koninin tepe noktasını vermiştir [@gauss1827, Madde 3].

::: figure fig:rsf-cone {fig=g3-rsf-cone width=1.0}
Solda: $x^2 + y^2 = z^2$ çift konisi. $(\varepsilon, 0, 0)$ noktasından geçen düşey doğru, tepe noktasının yakınında koniyle iki kez kesişir, bu yüzden tepe noktasının yakınında koni $xy$ düzlemi üzerinde bir grafik değildir. Sağda: koninin $y = 0$ düzlemiyle kesiti, yani $z = \pm x$ doğruları. $(\varepsilon, \pm\varepsilon)$ noktalarının $x$ değeri aynıdır ve $(\pm\varepsilon, \varepsilon)$ noktalarının $z$ değeri aynıdır.
:::

::: check chk:rsf-graphs-levels
1. $1$, $\mathbb{R}^3$ üzerinde $F = x^2 + y^2$ fonksiyonunun bir regüler değeri midir? Seviye kümesi nedir?
2. $z^3 = x$ kümesinin regüler yüzey olduğunu iki yolla gösterin: grafik olarak ve seviye kümesi olarak.
3. $x^2 + y^2 - z^2 = c$ seviye kümesi, @thm:rsf-level-set gereğince $c$'nin hangi değerleri için regüler yüzeydir?
:::
