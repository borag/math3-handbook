---
title: Çokyüzlüler ve uç noktaları
source: content/C4-optimization/01-convex-sets/07-cvxs-polyhedra.md
source_hash: "46471a35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:cvxs-opening içindeki diyet bölgesi beş eşitsizlikle kesilmiştir ve en ucuz diyet dört köşesinden birindedir. Bu kısım $\mathbb{R}^n$ içindeki bu tür kümeleri inceler ve köşelerin, hiçbir nokta listesi verilmeden, eşitsizliklerden bulunabildiğini ispatlar.

::: definition def:cvxs-polyhedron (Çokyüzlü ve politop)
Bir $m \times n$ boyutlu $A$ matrisi ve $b \in \mathbb{R}^m$ için $P = \{ x \in \mathbb{R}^n : Ax \le b \}$ kümesine **çokyüzlü** (polyhedron) denir. Bu küme, sonlu sayıda kapalı yarı uzayın kesişimidir. Sonlu sayıda noktanın dışbükey örtüsüne **politop** (polytope) denir.
:::

::: lean def:cvxs-polyhedron
:::

Çokyüzlü kapalı ve dışbükeydir. Boş olabilir ve diyet bölgesi gibi sınırsız olabilir. Politop, @prop:cvxs-hull-compact gereğince kompakttır. $[0, 1]^3$ küpü ikisidir de: altı $0 \le x_i \le 1$ eşitsizliğiyle kesilip çıkarılır ve sekiz köşesinin örtüsüdür. Kısmın sonundaki Minkowski ve Weyl teoremi, sınırlı kümelerde bunun her zaman böyle olduğunu söyler. Düzlemde, içi boş olmayan sınırlı bir çokyüzlü, dışbükey bir çokgendir. $A$'nın satırlarını $a_1^{\mathsf T}, \dots, a_m^{\mathsf T}$ diye yazarız. Böylece $P = \{ x : a_i^{\mathsf T} x \le b_i , \ i = 1, \dots, m \}$ olur.

## Uç noktalar

::: definition def:cvxs-extreme-point (Uç nokta)
$C$ dışbükey olsun. Bir $x \in C$ noktası, $C$ içindeki hiçbir doğru parçasının uçlarından farklı bir noktası değilse, bu noktaya $C$'nin bir **uç nokta**sı (extreme point) denir: $y, z \in C$ ve $0 < t < 1$ için $x = (1 - t) y + t z$ ise $y = z = x$ olmalıdır. Uç noktalar kümesini $\operatorname{ext} C$ ile yazarız.
:::

::: lean def:cvxs-extreme-point
:::

Bir çokgenin uç noktaları köşeleridir, bir diskin uç noktaları da çemberinin noktalarıdır. Bir yarı düzlemin, bir doğrunun ve bir açık diskin uç noktası yoktur. Bir çokyüzlünün uç noktalarına köşe de denir. Bunları bulmak için, $x \in P$ noktasında $a_i^{\mathsf T} x = b_i$ ise $i$ kısıtına bu noktada aktif diyelim ve aktif kısıtların kümesi $I(x)$ olsun.

::: proposition prop:cvxs-extreme-active (Bir çokyüzlünün uç noktaları) {lean="none: the rank condition on the active constraints needs linear algebra on polyhedra that Mathlib does not have"}
$P = \{ x \in \mathbb{R}^n : Ax \le b \}$ ve $x \in P$ olsun. O zaman $x$ ancak ve ancak $i \in I(x)$ olan $a_i$ satırları arasında $n$ tane doğrusal bağımsız satır varsa $P$'nin bir uç noktasıdır. Özel olarak $P$'nin en çok $\binom{m}{n}$ uç noktası vardır.
:::

::: proof
Aktif satırlar arasında $n$ doğrusal bağımsız satır olsun ve $y, z \in P$, $0 < t < 1$ için $x = (1 - t) y + t z$ olsun. $i \in I(x)$ için
$$ b_i = a_i^{\mathsf T} x = (1 - t) \, a_i^{\mathsf T} y + t \, a_i^{\mathsf T} z , $$
ve hem $a_i^{\mathsf T} y$ hem $a_i^{\mathsf T} z$ en çok $b_i$ kadardır. Bu yüzden ikisi de $b_i$'ye eşittir. O zaman $x$, $y$ ve $z$, matrisinin rankı $n$ olan aynı $a_i^{\mathsf T} w = b_i$, $i \in I(x)$ sistemini çözer. Bu sistemin tek bir çözümü vardır, dolayısıyla $y = z = x$.

Tersine, aktif satırlar boyutu $n$'den küçük bir alt uzayı germesin. O zaman öyle bir $d \ne 0$ vardır ki bütün $i \in I(x)$ için $a_i^{\mathsf T} d = 0$ olur. $i \notin I(x)$ için $b_i - a_i^{\mathsf T} x$ aylak değeri pozitiftir. Bu yüzden öyle bir $\varepsilon > 0$ vardır ki bütün bu $i$ için $\varepsilon \, |a_i^{\mathsf T} d| \le b_i - a_i^{\mathsf T} x$ olur. O zaman $x + \varepsilon d$ ve $x - \varepsilon d$ noktaları $P$ içindedir ve $x$ bunların orta noktasıdır. Dolayısıyla $x$ uç nokta değildir.

Sınır için: bir uç nokta, $n$ doğrusal bağımsız aktif satırın $n$ denkleminin tek çözümüdür. Yani her uç nokta $n$ satırlık bir kümeyle belirlenir ve böyle kümelerin sayısı $\binom{m}{n}$'dir.
:::

Demek ki bir çokyüzlünün uç noktaları bütün durumlar tek tek denenerek bulunabilir. $n$ satırlık her küme için $n$ denklemi çözün. Satırlar doğrusal bağımsızsa ve çözüm $m$ eşitsizliğin hepsini sağlıyorsa, çözüm bir köşedir.

::: algorithm alg:cvxs-vertices (Aktif kümelerin tek tek denenmesiyle bir çokyüzlünün köşeleri) {lean="none: the routine enumerates vertices with floating point linear solves, and Mathlib has no specification for its output"}
1. $V \leftarrow$ boş liste
2. $A$'nın $n$ satırından oluşan her $J$ kümesi için:
3. | $a_i$, $i \in J$ satırları doğrusal bağımsızsa:
4. | | $i \in J$ için $a_i^{\mathsf T} x = b_i$ denklemlerini çözün
5. | | $Ax \le b$ ve $x \notin V$ ise: $x$'i $V$'ye ekleyin
6. $V$'yi döndürün
:::

`convex` paketinin `Vertices` fonksiyonu, algoritmayı tam sayı verileri üzerinde, kesin rasyonel aritmetikle ve her sistem için Gauss-Jordan yok etme ile çalıştırır. İş, $\binom{m}{n}$ küçük çözümden oluşur, bu yüzden yöntem yalnızca küçük çokyüzlülere uygundur. Bölüm 5 ise bunun yerine köşeden köşeye yürür ve yalnızca birkaçını ziyaret eder. Diyet bölgesi için, $m = 5$ ve $n = 2$ iken, `TestVerticesDiet` testi $\binom52 = 10$ satır çifti arasında $(0, 4)$, $(1, 2)$, $(\frac32, \frac32)$ ve $(6, 0)$ olmak üzere dört köşeyi bulur. $[-1, 1]^3$ küpü için `TestVerticesCube` testi, $\binom63 = 20$ üçlü arasında her biri 3 aktif kısıtlı 8 köşe bulur.

Bir çokyüzlünün hiç uç noktası olmayabilir. Yarı düzlem bir örnektir ve nedeni bir doğru içermesidir. Tek engel budur.

::: proposition prop:cvxs-pointed (Doğru içermeyen çokyüzlülerin uç noktası vardır) {lean="none: the link between lines in a polyhedron and its vertices needs polyhedral theory that Mathlib does not have"}
$P = \{ x : Ax \le b \}$ boş olmasın ve $P$'nin, $d \ne 0$ olmak üzere hiçbir $\{ x + t d : t \in \mathbb{R} \}$ doğrusunu içermediğini varsayın. O zaman $P$'nin bir uç noktası vardır.
:::

::: proof
Aktif satırlarının gerdiği alt uzayın boyutu $r$ en büyük olan bir $x \in P$ seçin. $r < n$ olduğunu varsayın ve $a_i^{\mathsf T} d = 0$ eşitliğini bütün $i \in I(x)$ için sağlayan bir $d \ne 0$ seçin. Diğer bütün $i$ için de $a_i^{\mathsf T} d = 0$ ise her $x + td$ noktası $Ax \le b$ koşulunu sağlar ve $P$ bir doğru içerir. Demek ki $i \notin I(x)$ olan bir $i$ için $a_i^{\mathsf T} d \ne 0$ olur. Gerekirse $d$ yerine $-d$ alın, böylece böyle bir $i$ için $a_i^{\mathsf T} d > 0$ olsun; $x + td \in P$ koşulunu sağlayan en büyük sayı $t > 0$ olsun. Bu sayı, $a_i^{\mathsf T} d > 0$ olan $i$'ler üzerinden $(b_i - a_i^{\mathsf T} x)/(a_i^{\mathsf T} d)$ sayılarının en küçüğüdür. $x + td$ noktasında $I(x)$ kısıtları hâlâ aktiftir, çünkü onlar için $a_i^{\mathsf T} d = 0$'dır, ve bir kısıt $k$ daha aktif olur. $a_k$ satırı, $I(x)$ satırlarının gerdiği uzayda değildir, çünkü $a_k^{\mathsf T} d > 0$ iken o satırlar $d$'ye ortogonaldir. Böylece $x + td$ noktasındaki aktif satırlar $r + 1$ boyutlu bir alt uzayı gerer. Bu, $x$'in seçimiyle çelişir. Dolayısıyla $r = n$ olur ve @prop:cvxs-extreme-active gereğince $x$ bir uç noktadır.
:::

$A$'nın sütunları doğrusal bağımsızsa, $Ad = 0$ yalnızca $d = 0$ için olur, bu yüzden $P$ doğru içermez. Bu, Bölüm 5'teki $Ax = b$, $x \ge 0$ kısıtlarında olduğu gibi, $x \ge 0$ kısıtları olan her çokyüzlü için geçerlidir. Yani bu türden boş olmayan bir çokyüzlünün bir köşesi vardır.

## Minkowski teoremi

::: theorem thm:cvxs-minkowski (Minkowski teoremi) {lean="none: Mathlib has the Krein Milman theorem only with a closure, and not the exact finite dimensional form"}
$\mathbb{R}^n$ içindeki her kompakt dışbükey $K$ kümesi, uç noktalarının dışbükey örtüsüdür.
:::

::: proof
$K$ dışbükey olduğundan $\operatorname{conv}(\operatorname{ext} K) \subseteq K$ olur. Öbür kapsamayı, $K$'nın boyutu $d$ (yani $\operatorname{aff} K$'nın boyutu) üzerinden tümevarımla ispatlarız. $K$ boşsa ya da bir noktaysa ispatlanacak bir şey yoktur. $d \ge 1$ olsun ve $x \in K$ alalım.

Önce $x$, $K$'nın bağıl içinde olmayan bir noktası olsun. $\mathbb{R}^d$'nin bir kopyası olan $\operatorname{aff} K$ afin kümesi içinde $x$, $K$'nın iç noktası değildir. $\operatorname{aff} K$ içinde kullanılan @thm:cvxs-supporting gereğince, $\operatorname{aff} K$'ya paralel ve 0 olmayan bir $a$ vektörü vardır ve bütün $z \in K$ için $\langle a, z \rangle \le \langle a, x \rangle$ olur. $H = \{ z : \langle a, z \rangle = \langle a, x \rangle \}$ olsun. $F = K \cap H$ kümesi kompakt ve dışbükeydir, $x$'i içerir ve afin örtüsü, boyutu $d - 1$ olan $H \cap \operatorname{aff} K$ içinde kalır. Tümevarımla $x \in \operatorname{conv}(\operatorname{ext} F)$ olur. $F$'nin her $w$ uç noktası $K$'nın da uç noktasıdır: $y, z \in K$ ve $0 < t < 1$ için $w = (1 - t) y + t z$ olsun. O zaman $\langle a, y \rangle$ ve $\langle a, z \rangle$ en çok $\langle a, x \rangle$ kadardır ve ağırlıklı ortalamaları $\langle a, w \rangle = \langle a, x \rangle$ olduğundan ikisi de ona eşittir. Yani $y, z \in F$ olur ve $w$, $F$ içinde uç nokta olduğu için $y = z = w$ çıkar. Dolayısıyla $x \in \operatorname{conv}(\operatorname{ext} K)$.

Şimdi $x \in \operatorname{ri} K$ olsun. $x$'ten geçen ve $\operatorname{aff} K$ içinde kalan bir doğru seçin. $K$ kompakt ve dışbükey olduğundan doğrunun $K$ ile kesişimi, $x$'i içeren bir $[y, z]$ doğru parçasıdır. Bu doğru parçasının $y$ ve $z$ uçları bağıl içte değildir, çünkü doğrunun onların ötesindeki noktaları $K$ içinde değildir. İlk durum gereğince $y, z \in \operatorname{conv}(\operatorname{ext} K)$ olur ve $x$ de öyledir.
:::

Teorem H. Minkowski'ye aittir [@minkowski1896]. Kompaktlık gereklidir: kapalı bir yarı düzlemin uç noktası yoktur, açık bir diskin de yoktur. @thm:cvxs-caratheodory ile birlikte teorem, $\mathbb{R}^n$ içindeki kompakt bir dışbükey kümenin her noktasının en çok $n + 1$ uç noktanın dışbükey bileşimi olduğunu söyler.

::: proposition prop:cvxs-minkowski-weyl-bounded (Sınırlı kümeler için Minkowski ve Weyl) {lean="none: Mathlib has no proof that a bounded polyhedron is the convex hull of finitely many points"}
Sınırlı bir çokyüzlü bir politoptur ve bir politop sınırlı bir çokyüzlüdür.
:::

::: proof
$P$ sınırlı bir çokyüzlü olsun. Kapalı ve sınırlıdır, yani kompakttır ve @thm:cvxs-minkowski gereğince uç noktalarının örtüsüdür. @prop:cvxs-extreme-active gereğince bunların sayısı sonludur. Demek ki $P$ bir politoptur.

Tersine, $Q = \operatorname{conv} \{ v_1, \dots, v_N \}$ olsun. İspatın taslağını veririz [@rockafellar1970, Kısım 19]. $x \notin Q$ için $\sum_j \lambda_j v_j = x$, $\sum_j \lambda_j = 1$, $\lambda \ge 0$ sisteminin çözümü yoktur ve @thm:cvxs-farkas, $\langle a, x \rangle > \beta$ olan ve $\langle a, v_j \rangle \le \beta$ eşitsizliğini bütün $j$ için sağlayan bir $(a, \beta)$ verir. Bütün $j$ için $\langle a, v_j \rangle \le \beta$, $\max_i \lvert a_i \rvert \le 1$ ve $\beta \le \max_j \lVert v_j \rVert_1$ olan $(a, \beta)$ ikilileri $\mathbb{R}^{n+1}$ içinde sınırlı bir çokyüzlü oluşturur. Her $x \notin Q$ için ikili, gerekirse ölçeklenip $\beta$ küçültülerek bu çokyüzlünün içine alınabilir. İspatın ilk kısmı gereğince bu çokyüzlü sonlu sayıda noktanın örtüsüdür ve bu noktaların eşitsizlikleri $Q$'yu kesip çıkarır.
:::

İfadenin ilk yarısı Minkowski'ye, ikinci yarısı H. Weyl'e dayanır [@weyl1935]. Sınırsız kümeler için ifade şu olur: bir çokyüzlü, bir politop ile sonlu üreteçli bir koninin toplamıdır. Bölüm 5 sınırlı durumu ve @prop:cvxs-extreme-active içindeki köşeleri kullanır.

## Üç politop

Teorem her politopa iki betimleme verir: köşeleriyle ve yüzleriyle. $n$ boyutlu bir politop için yüz, boyutu $n - 1$ olan bir $P \cap \{ x : a_i^{\mathsf T} x = b_i \}$ kümesidir ve yüzler, dışarıda bırakılamayan eşitsizliklere karşılık gelir. İki türün sayıları birbirinden çok farklı olur.

1. $[-1, 1]^n$ küpünün $x_i = \pm 1$ olan $2n$ yüzü ve $(\pm 1, \dots, \pm 1)$ olan $2^n$ köşesi vardır. Her köşede, her koordinat için bir tane olmak üzere $n$ aktif kısıt vardır.
2. Çapraz politop $\{ x : \lVert x \rVert_1 \le 1 \} = \operatorname{conv} \{ \pm e_1, \dots, \pm e_n \}$ için $\pm e_i$ olan $2n$ köşe ve her $s_i = \pm 1$ işaret seçimi için bir tane olmak üzere $s_1 x_1 + \dots + s_n x_n \le 1$ olan $2^n$ yüz vardır. $n = 3$ için bu, 6 köşeli ve 8 üçgenli sekizyüzlüdür.
3. Simpleks $\operatorname{conv} \{ 0, e_1, \dots, e_n \} = \{ x : x \ge 0 , \ x_1 + \dots + x_n \le 1 \}$ için $n + 1$ köşe ve $n + 1$ yüz vardır.

Küp ile çapraz politop dualdir: birinin köşeleri ötekinin yüzlerine karşılık gelir. $\mathbb{R}^3$ içinde Euler formülü $V - E + F = 2$, köşe, ayrıt ve yüz sayılarını birbirine bağlar. $[0, 1]^3$ küpünü $x + y + z = \frac52$ düzlemiyle kesin ve $x + y + z \le \frac52$ olan parçayı tutun. $(1, 1, 1)$ köşesi gider ve yerine köşeleri $(1, 1, \frac12)$, $(1, \frac12, 1)$ ve $(\frac12, 1, 1)$ olan bir üçgen gelir. Böylece kesilmiş küpün 7 yüzü ve $7 + 3 = 10$ köşesi olur. `TestVerticesCutCube` testi, $\binom73 = 35$ satır üçlüsü arasında 10 köşeyi bulur. Kesilmiş küpün 15 ayrıtı vardır ve $10 - 15 + 7 = 2$ olur. @fig:cvxs-polytope içindeki resim, kesilmiş küpü iki betimlemesiyle birlikte gösterir.

::: figure fig:cvxs-polytope {fig=c4-cvxs-polytope width=0.95}
$x + y + z \le \frac52$ ile kesilmiş ve 7 eşitsizlikle verilen birim küp. (a) Üç satırlık 35 sistemin hepsini çözerek bulunan 10 köşesi ve 15 ayrıtı. Kesim $(1, 1, \frac12)$, $(1, \frac12, 1)$ ve $(\frac12, 1, 1)$ köşelerini verir. (b) 7 yüzü: üç kare, üç beşgen ve kesimin üçgeni. Burada $V - E + F = 10 - 15 + 7 = 2$.
:::

::: check chk:cvxs-polyhedra
1. $(0, 0)$, $(1, 0)$ ve $(\frac12, \frac12)$ noktalarından hangileri $x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeninin uç noktalarıdır? Her birinde aktif kısıtları sayın.
2. $\{ (x, y) : x + y \le 1 , \ x - y \le 1 \}$ çokyüzlüsünün bir uç noktası var mı? $\{ (x, y) : x + y \le 1 \}$ kümesinin var mı?
3. $[-1, 1]^4$ küpünün kaç köşesi ve kaç yüzü vardır? $\mathbb{R}^4$ içindeki çapraz politopun kaç köşesi ve kaç yüzü vardır?
:::
