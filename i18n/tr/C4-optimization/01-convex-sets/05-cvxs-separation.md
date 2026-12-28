---
title: Ayırma ve destek hiperdüzlemleri
source: content/C4-optimization/01-convex-sets/05-cvxs-separation.md
source_hash: "b251a543"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün açılışında $3x + 2y = 7$ doğrusunun bir yanında bütün diyetler, öbür yanında daha ucuz olan bütün noktalar vardı. İki kümeyi iki yanında tutan bir doğru, ya da $\mathbb{R}^n$ içinde bir hiperdüzlem, bu cildin ana aracıdır. Bunu @sec:cvxs-projection kısmındaki izdüşüm üretir.

::: definition def:cvxs-separating-hyperplane (Ayıran hiperdüzlem)
$A, B \subseteq \mathbb{R}^n$ olsun. $a \ne 0$ olmak üzere $H = \{ x : \langle a, x \rangle = \beta \}$ hiperdüzlemi şu koşulu sağladığında, bu hiperdüzleme $A$ ile $B$'nin bir **ayıran hiperdüzlem**i (separating hyperplane) denir:
$$ \langle a, x \rangle \le \beta \ \text{ şu noktaların her biri için: } x \in A \qquad \text{ve} \qquad \langle a, x \rangle \ge \beta \ \text{ şu noktaların her biri için: } x \in B . $$
$A$ üzerinde $\langle a, x \rangle \le \beta - \varepsilon$ ve $B$ üzerinde $\langle a, x \rangle \ge \beta + \varepsilon$ olacak biçimde bir $\varepsilon > 0$ varsa hiperdüzlem onları kesin olarak ayırır.
:::

::: lean def:cvxs-separating-hyperplane
:::

Her hiperdüzlem, sıfırdan farklı bir [[linear-functional|doğrusal fonksiyonel]] $f$ için bir $\{ f = \beta \}$ düzey kümesidir (@prop:dual-hyperplane) ve $\mathbb{R}^n$ üzerinde $f(x) = \langle a, x \rangle$ olur. Yani $f$ bir kümede en çok $\beta$, öbüründe en az $\beta$ ise hiperdüzlem iki kümeyi ayırır.

## Bir noktayı kapalı dışbükey kümeden ayırmak

::: theorem thm:cvxs-separation (Bir noktanın kapalı dışbükey kümeden ayrılması)
$C \subseteq \mathbb{R}^n$ boş olmayan, kapalı ve dışbükey olsun ve $y \notin C$ olsun. $x = P_C(y)$ ve $a = y - x$ alın. O zaman $a \ne 0$ ve
$$ \langle a, z \rangle \le \langle a, x \rangle < \langle a, y \rangle \qquad \text{şu noktaların her biri için: } z \in C . $$ {#eq:cvxs-separation}
Dolayısıyla $x$ ile $y$'nin orta noktasından geçen $\langle a, z \rangle = \langle a, \frac12 (x + y) \rangle$ hiperdüzlemi $C$ ile $\{ y \}$'yi kesin olarak ayırır.
:::

::: proof
$y \notin C$ ve $x \in C$ olduğundan $a \ne 0$. @eq:cvxs-obtuse ölçütü $z \in C$ için $\langle a, z - x \rangle \le 0$ olduğunu söyler; bu birinci eşitsizliktir. İkincisi $\langle a, y - x \rangle = \lVert a \rVert^2 > 0$ eşitsizliğidir. $\langle a, \cdot \rangle$ fonksiyonunun orta noktadaki değeri $\langle a, x \rangle + \frac12 \lVert a \rVert^2$ olur, bu yüzden @def:cvxs-separating-hyperplane içinde $\varepsilon = \frac12 \lVert a \rVert^2$ işe yarar.
:::

::: lean thm:cvxs-separation
:::

@fig:cvxs-separation içindeki resim, teoremi birim diskin dışındaki bir nokta için gösterir.

::: figure fig:cvxs-separation {fig=c4-cvxs-separation width=0.7}
$y = (2.4, 1.8)$ noktası $C$ birim diskinin dışındadır ve izdüşümü $P_C(y) = (0.8, 0.6)$ olur. $a = y - P_C(y) = (1.6, 1.2)$ için $\langle a, z \rangle = 4$ doğrusu aradaki boşluğun orta noktasından geçer. $C$ üzerinde $\langle a, z \rangle \le 2$ ve $\langle a, y \rangle = 6$ olur, bu yüzden doğru $y$'yi $C$'den kesin olarak ayırır.
:::

Teoremin, kapalı dışbükey kümelerin betimlenmesi için ilk bir sonucu vardır. Kapalı dışbükey bir küme noktalarıyla tanımlanır, ama onu içeren yarı uzaylarla da kesilip çıkarılır.

::: proposition prop:cvxs-intersection-halfspaces (Kapalı dışbükey küme yarı uzayların kesişimidir)
Boş olmayan kapalı dışbükey bir $C \subseteq \mathbb{R}^n$ kümesi, onu içeren bütün kapalı yarı uzayların kesişimidir.
:::

::: proof
Böyle her yarı uzay $C$'yi içerir, bu yüzden $C$ kesişimin içindedir. $y \notin C$ ise @thm:cvxs-separation içindeki $\{ z : \langle a, z \rangle \le \langle a, x \rangle \}$ yarı uzayı $C$'yi içerir, $y$'yi içermez; yani $y$ kesişimde değildir.
:::

::: lean prop:cvxs-intersection-halfspaces
:::

$C = \mathbb{R}^n$ için yarı uzay ailesi boştur ve olağan kurala göre kesişimi $\mathbb{R}^n$'dir. Kapalı bir dışbükey koni için yarı uzaylar 0'dan geçecek biçimde alınabilir ve bu, dualin dualini verir. Önce bir koniye izdüşümü anlatalım.

::: lemma lem:cvxs-cone-projection (Kapalı dışbükey koniye izdüşüm)
$K$ kapalı bir dışbükey koni, $b \in \mathbb{R}^n$ ve $x \in K$ olsun. O zaman ancak ve ancak şu koşullar sağlanıyorsa $x = P_K(b)$ olur:
$$ \langle b - x, x \rangle = 0 \qquad \text{ve} \qquad \langle b - x, z \rangle \le 0 \ \text{ şu noktaların her biri için: } z \in K . $$ {#eq:cvxs-cone-projection}
:::

::: proof
@eq:cvxs-cone-projection sağlanıyorsa $z \in K$ için $\langle b - x, z - x \rangle = \langle b - x, z \rangle \le 0$ olur, bu yüzden @thm:cvxs-projection gereğince $x = P_K(b)$. Tersine $x = P_K(b)$ olsun. $z = 0$ ve $z = 2x$ noktaları $K$ içindedir ve @eq:cvxs-obtuse, $\langle b - x, -x \rangle \le 0$ ile $\langle b - x, x \rangle \le 0$ verir. Yani $\langle b - x, x \rangle = 0$ olur ve @eq:cvxs-obtuse artık $\langle b - x, z \rangle \le 0$ biçimini alır.
:::

::: lean lem:cvxs-cone-projection
:::

::: proposition prop:cvxs-bidual-cone (Dual koninin duali)
$K \subseteq \mathbb{R}^n$ kapalı bir dışbükey koni ise $K^{**} = K$.
:::

::: proof
$x \in K$ ve $y \in K^*$ ise $\langle x, y \rangle \ge 0$, yani $x \in K^{**}$. Tersine $b \notin K$ olsun, $x = P_K(b)$ olsun ve $y = x - b \ne 0$ alın. @lem:cvxs-cone-projection gereğince her $z \in K$ için $\langle y, z \rangle \ge 0$, yani $y \in K^*$ ve
$$ \langle y, b \rangle = \langle y, x \rangle - \langle y, y \rangle = 0 - \lVert y \rVert^2 < 0 . $$
Böylece $b \notin K^{**}$.
:::

::: lean prop:cvxs-bidual-cone
:::

Örneğin $(1, 0)$ ve $(1, 1)$ ile üretilen koninin dualinin duali yine o konidir. Genel olarak $K^{**}$, $K$'yı içeren en küçük dışbükey koninin kapanışıdır.

## İki dışbükey kümeyi ayırmak

@thm:cvxs-separation teoreminin ispatı bir nokta ile kapalı bir küme kullandı. Kesişmeyen iki kapalı dışbükey küme, $\{ (x, y) : x > 0 , \ xy \ge 1 \}$ bölgesi ile $x$ ekseninin yaptığı gibi, istenildiği kadar yaklaşabilir ve o zaman hiçbir hiperdüzlem onları kesin olarak ayırmaz. Bunlardan biri, $K$, kompakt ve öbürü $D$ ise bu olamaz: o zaman $K - D$ kapalıdır ve $0 \notin K - D$ için uygulanan @thm:cvxs-separation kesin bir ayırma verir [@rockafellar1970, Sonuç 11.4.2].

## Destek hiperdüzlemleri

@thm:cvxs-separation içindeki ayıran hiperdüzlem, $y$ kümeye yaklaştıkça kümeye yaklaşır. Limitte kümeye bir sınır noktasında değer.

::: definition def:cvxs-supporting-hyperplane (Destek hiperdüzlemi)
$C \subseteq \mathbb{R}^n$ ve $x_0 \in \mathbb{R}^n$ olsun. $a \ne 0$ olmak üzere $\{ x : \langle a, x \rangle = \langle a, x_0 \rangle \}$ hiperdüzlemi için her $z \in C$ noktasında $\langle a, z \rangle \le \langle a, x_0 \rangle$ oluyorsa, bu hiperdüzleme $C$'nin $x_0$ noktasındaki bir **destek hiperdüzlemi** (supporting hyperplane) denir.
:::

::: lean def:cvxs-supporting-hyperplane
:::

Yani $C$, hiperdüzlemin iki kapalı yarı uzayından birinin içinde kalır ve hiperdüzlem $x_0$'dan geçer. Genellikle $x_0$, $C$'nin bir sınır noktasıdır. @fig:cvxs-supporting içindeki resim, bir köşede birçok destek hiperdüzlemi olabileceğini, sınırın pürüzsüz bir noktasında ise yalnızca birinin, yani teğetin bulunduğunu gösterir.

::: figure fig:cvxs-supporting {fig=c4-cvxs-supporting width=0.7}
Yarıçapı $\frac32$ olan ve $x \le 1$ yarı düzlemiyle kesilen disk. $(1, \frac{\sqrt5}{2})$ köşesinde birçok destek doğrusu vardır ve üçü çizilmiştir. Sınırın pürüzsüz olduğu $(-\frac32, 0)$ noktasında $x = -\frac32$ teğeti tek destek doğrusudur.
:::

::: theorem thm:cvxs-supporting (Destek hiperdüzlemi teoremi)
$C \subseteq \mathbb{R}^n$ dışbükey olsun ve $x_0$, $C$'nin iç noktası olmayan bir nokta olsun. O zaman $C$'nin $x_0$ noktasında bir destek hiperdüzlemi vardır. Özel olarak dışbükey bir kümenin her sınır noktasında bir destek hiperdüzlemi vardır.
:::

::: proof
Önce $C$'nin iç noktası olmasın. O zaman $\operatorname{aff} C \ne \mathbb{R}^n$ olur; yoksa $C$, $n + 1$ afin bağımsız nokta içerir ve örtüsünde pozitif ağırlıklı noktalar, @sec:cvxs-hulls kısmının sonunda olduğu gibi, $C$ içinde bir açık küme oluşturur. Bu yüzden $\operatorname{aff} C$ bir $\{ x : \langle a, x \rangle = \gamma \}$ hiperdüzleminin içinde kalır. $\langle a, x_0 \rangle \ge \gamma$ ise $a$ vektörü işe yarar, değilse $-a$ işe yarar.

Şimdi $C$'nin bir $c$ iç noktası olsun. Önce $x_0$'ın $\overline{C}$'nin iç noktası olmadığını gösterelim. Olsaydı, bir $\varepsilon > 0$ için $w = x_0 + \varepsilon (x_0 - c) \in \overline{C}$ olurdu ve
$$ x_0 = \frac{1}{1 + \varepsilon} \, w + \frac{\varepsilon}{1 + \varepsilon} \, c $$
noktası, $c$'den $w$'ya giden doğru parçasının $w$'dan farklı bir noktası olurdu. @lem:cvxs-segment gereğince bu nokta $C$'nin iç noktası olurdu. Demek ki $y_k \to x_0$ olacak biçimde $y_k \notin \overline{C}$ noktaları vardır. Kapanış kapalı ve dışbükeydir ve @thm:cvxs-separation, her $z \in \overline{C}$ için $\langle a_k, z \rangle < \langle a_k, y_k \rangle$ olacak biçimde $a_k \ne 0$ verir. $\lVert a_k \rVert = 1$ olacak biçimde ölçekleyin. @thm:bolzano-weierstrass-rn gereğince $a_k$'lerin bir alt dizisi, $\lVert a \rVert = 1$ olan bir $a$'ya yakınsar. Limitte her $z \in C$ için $\langle a, z \rangle \le \langle a, x_0 \rangle$ olur.
:::

::: lean thm:cvxs-supporting
:::

Bir destek hiperdüzlemi, bir küpün yüzü gibi, kümeye bütün bir yüz boyunca değebilir. Destek hiperdüzlemi teoreminden, ayrık herhangi iki dışbükey kümenin ayrılması çıkar; bu ayırma kesin değildir ve kapalılık koşulu da gerektirmez.

::: proposition prop:cvxs-disjoint-separation (İki ayrık dışbükey kümenin ayrılması) {lean="none: the statement uses relative interiors, and Mathlib separates only when one set is open or has interior points"}
$C_1, C_2 \subseteq \mathbb{R}^n$ boş olmayan, dışbükey ve ayrık olsun. O zaman öyle bir $a \ne 0$ vardır ki
$$ \langle a, x_1 \rangle \le \langle a, x_2 \rangle \qquad \text{şu noktaların her biri için: } x_1 \in C_1 , \ x_2 \in C_2 . $$
Dolayısıyla $\beta = \sup_{x_1 \in C_1} \langle a, x_1 \rangle$ ile $\langle a, x \rangle = \beta$ hiperdüzlemi $C_1$ ile $C_2$'yi ayırır.
:::

::: proof
$C = C_1 - C_2$ kümesi dışbükeydir ve 0'ı içermez, bu yüzden 0, $C$'nin iç noktası değildir. @thm:cvxs-supporting gereğince öyle bir $a \ne 0$ vardır ki her $z \in C$ için $\langle a, z \rangle \le 0$, yani $\langle a, x_1 - x_2 \rangle \le 0$. Supremum $\beta$ sonludur, çünkü herhangi bir $x_2 \in C_2$ için en çok $\langle a, x_2 \rangle$ kadardır.
:::

$\mathbb{R}^2$ içindeki $\{ y < 0 \}$ ve $\{ y > 0 \}$ açık yarı düzlemleri ayrık ve dışbükeydir. $x$ ekseni onları ayırır ve hiçbir doğru onları kesin olarak ayırmaz.

::: check chk:cvxs-separation
1. @thm:cvxs-separation ile $(3, 0)$ noktasını birim diskten kesin olarak ayıran bir doğru bulun.
2. $[0, 1]^2$ karesinin $(1, 1)$ köşesindeki ve $(1, \frac12)$ noktasındaki bütün destek doğrularını bulun.
3. $\{ (x, y) : y \ge x^2 \}$ ve $\{ (x, y) : y \le -1 \}$ kümeleri ayrıktır. Ayıran bir doğru bulun.
:::
