---
title: "Dışbükey kümelerin ayrılması"
source: content/N7-functional-analysis/04-hahn-banach/06-hahn-separation.md
source_hash: "42435267"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ bir normlu uzay olsun. $f \ne 0$ olan $f \in X^*$ ve gerçek bir $c$ sayısı için $H = \{ x : f(x) = c \}$ kümesi kapalı bir hiperdüzlemdir. $X$'i $f \le c$ ve $f \ge c$ yarı uzaylarına böler. $A$ üzerinde $f \le c$ ve $B$ üzerinde $f \ge c$ ise hiperdüzlem $A$ ve $B$ kümelerini ayırır. $\sup_A f < c < \inf_B f$ ise onları kesin olarak ayırır. Bu kısım, ayrık dışbükey kümelerin, açıklık ya da kompaktlık koşulu altında ayrılabildiğini gösterir. Araç, Minkowski fonksiyonelidir.

## Bir nokta ve açık bir dışbükey küme

::: lemma lem:hahn-point-open (Açık bir dışbükey kümenin dışındaki bir nokta)
$C$, bir $X$ normlu uzayının boş olmayan açık ve dışbükey bir alt kümesi olsun ve $x_0 \in X$, $x_0 \notin C$ olsun. O zaman öyle bir $f \in X^*$ vardır ki her $x \in C$ için $f(x) < f(x_0)$ olur.
:::

::: proof
Bir $c_0 \in C$ seçin. $f(x - c_0) < f(x_0 - c_0)$, $f(x) < f(x_0)$ demek olduğundan, $C - c_0$ ve $x_0 - c_0$ için olan sav, $C$ ve $x_0$ için olan savı verir. Demek ki $0 \in C$ varsayabiliriz. $C$ açık olduğundan bir $r > 0$ için $B(0, r) \subseteq C$ olur. $p = p_C$, $C$'nin Minkowski fonksiyoneli olsun. @prop:hahn-gauge gereğince $p$ alt doğrusaldır, $p(x) \le \lVert x \rVert / r$ ve $C = \{ p < 1 \}$ olur.

$0 \in C$ olduğundan $x_0 \ne 0$'dır. $M = \mathbb{R} x_0$ ve $g(t x_0) = t$ olsun. $x_0 \notin C$ olduğundan $p(x_0) \ge 1$ olur. $t > 0$ için bu, $g(t x_0) = t \le t \, p(x_0) = p(t x_0)$ verir. $t \le 0$ için $g(t x_0) = t \le 0 \le p(t x_0)$ olur. Demek ki $M$ üzerinde $g \le p$ olur. @thm:hahn-dominated gereğince $X$ üzerinde, $M$ üzerinde $f = g$ ve $f \le p$ olan doğrusal bir $f$ vardır. O zaman $f(x) \le \lVert x \rVert/r$ ve $-f(x) = f(-x) \le \lVert x \rVert/r$, dolayısıyla $f \in X^*$ olur. $x \in C$ için $f(x) \le p(x) < 1 = f(x_0)$ elde ederiz.
:::

::: lean lem:hahn-point-open
:::

## İki dışbükey küme

::: theorem thm:hahn-separation-open (Ayırma, bir küme açık)
$A$ ve $B$, bir $X$ normlu uzayının boş olmayan, ayrık ve dışbükey alt kümeleri olsun ve $A$ açık olsun. O zaman aşağıdaki koşulu sağlayan bir $f \in X^*$ ve gerçek bir $c$ sayısı vardır:
$$ f(a) < c \le f(b) \qquad \text{şu elemanların hepsi için: } a \in A , \ b \in B . $$
:::

::: proof
$C = A - B = \{ a - b : a \in A, \ b \in B \}$ olsun. $A$ ve $B$ dışbükey olduğundan $C$ dışbükeydir. $b \in B$ üzerinden $A - b$ açık kümelerinin birleşimi olduğundan açıktır. Boş değildir ve $A \cap B = \emptyset$ olduğundan $0 \notin C$ olur. $x_0 = 0$ ile @lem:hahn-point-open gereğince, öyle bir $f \in X^*$ vardır ki bütün $a \in A$ ve $b \in B$ için $f(a - b) < 0$, yani $f(a) < f(b)$ olur.

$c = \sup_A f$ olsun. O zaman $c$ sonludur ve $f(a) \le c \le f(b)$ olur. Ayrıca $f \ne 0$'dır, dolayısıyla bir $z$ için $f(z) = 1$ olur. $A$ açık olduğundan, $a \in A$ için $a + s z$ noktası bir $s > 0$ için $A$ içindedir. Demek ki $f(a) < f(a) + s = f(a + s z) \le c$ olur.
:::

::: lean thm:hahn-separation-open
:::

@thm:hahn-separation-open teoremine **Hahn-Banach ayırma teoremi** (Hahn-Banach separation theorem) denir. @fig:hahn-separation içindeki resim onu düzlemde gösteriyor.

::: figure fig:hahn-separation {fig=n7-hahn-separation width=0.55}
Kenarı kesikli çizilmiş açık bir $A$ diski ve kapalı bir $B$ üçgeni. $f(x, y) = x + 0.3 y$ ve $c = 0.25$ için $f = c$ doğrusu onları ayırır: $A$ üzerinde $f < c$, $B$ üzerinde $f > c$'dir.
:::

Teorem kompaktlık gerektirmez ve kümeler arasındaki uzaklık $0$ olabilir. Örneğin $y < 0$ açık yarı düzlemi ile $y \ge 0$ kapalı yarı düzlemi $f(x, y) = y$ ve $c = 0$ ile ayrılır, ama kesin olarak ayrılmaz.

## Kesin ayırma

::: theorem thm:hahn-separation-strict (Kesin ayırma)
$A$ ve $B$, bir $X$ normlu uzayının boş olmayan, ayrık ve dışbükey alt kümeleri olsun; $A$ kapalı ve $B$ kompakt olsun. O zaman $\sup_A f < \inf_B f$ olan bir $f \in X^*$ vardır.
:::

::: proof
$d(x) = \operatorname{dist}(x, A)$ fonksiyonu için $|d(x) - d(y)| \le \lVert x - y \rVert$ olur, dolayısıyla $d$ süreklidir. $A$ kapalı ve $A \cap B = \emptyset$ olduğundan $B$ üzerinde pozitiftir. Uç değer teoremi (@thm:mcont-extreme-value) gereğince $d$'nin, kompakt $B$ kümesi üzerinde bir $2 \delta > 0$ minimumu vardır.

$U = A + B(0, \delta)$, $a \in A$ ve $\lVert u \rVert < \delta$ olan $a + u$ noktalarının kümesi olsun. Açık yuvarların birleşimi olduğundan açıktır. İki dışbükey kümenin toplamı olduğundan dışbükeydir. $U$'nun her noktasının $A$'ya uzaklığı $< \delta$ olduğundan $B$ ile ayrıktır. @thm:hahn-separation-open gereğince, bütün $a \in A$, $\lVert u \rVert < \delta$ ve $b \in B$ için $f(a) + f(u) < c \le f(b)$ olan $f \in X^*$ ve $c$ vardır. O ispattaki gibi $f \ne 0$'dır. $\lVert u \rVert < \delta$ üzerinden $f(u)$'nun supremumu $\delta \lVert f \rVert$'dir. Demek ki $\sup_A f \le c - \delta \lVert f \rVert < c \le \inf_B f$ olur.
:::

::: lean thm:hahn-separation-strict
:::

Teoremin iki koşulu da önemlidir. @fig:hahn-strict içindeki resim, koşulların sağlandığı bir durumu ve hiçbir doğrunun kesin olarak ayırmadığı iki kapalı kümelik bir durumu gösteriyor.

::: figure fig:hahn-strict {fig=n7-hahn-strict width=0.95}
Solda: $y \ge \frac12 (x + 0.4)^2 + 0.8$ kapalı dışbükey kümesi ve kompakt bir disk. Aralarında, birbirine en yakın iki noktadan geçen, pozitif genişlikte bir şerit vardır. Sağda: $x > 0$ olmak üzere $x y \ge 1$ ve $y \le 0$ kapalı dışbükey kümeleri. Bunlar ayrıktır, ama aralarındaki uzaklık $0$'dır ve onları yalnızca $y = 0$ doğrusu ayırır.
:::

@fig:hahn-strict içindeki sağ resimde, $f(x, y) = \alpha x + \beta y$, $y \le 0$ yarı düzlemi üzerinde üstten sınırlı olsun. O zaman $\alpha = 0$ ve $\beta \ge 0$ olur. Demek ki yarı düzlem üzerinde $\sup f = 0$, öteki küme üzerinde ise, $x \to \infty$ iken $(x, 1/x)$ noktaları boyunca, $\inf f = 0$ olur. Buradan, hiçbir fonksiyonelin iki kümeyi kesin olarak ayırmadığı çıkar.

::: corollary cor:hahn-closed-convex (Kapalı dışbükey kümeler)
$A$, bir $X$ normlu uzayının boş olmayan kapalı ve dışbükey bir alt kümesi olsun ve $x_0 \in X$, $x_0 \notin A$ olsun. O zaman $\sup_A f < f(x_0)$ olan bir $f \in X^*$ vardır. Demek ki $A$, onu içeren $\{ f \le c \}$ kapalı yarı uzaylarının kesişimidir.
:::

::: proof
@thm:hahn-separation-strict teoremini $A$'ya ve kompakt $B = \{ x_0 \}$ kümesine uygulayın. $A$'yı içeren her kapalı yarı uzay bu kesişimi içerir. Tersine, bir $x_0 \notin A$ noktası, $A$'yı içeren $\{ f \le \sup_A f \}$ yarı uzayının dışındadır.
:::

::: lean cor:hahn-closed-convex
:::

## Ayırmanın bozulduğu durumlar

Açıklık ya da kapalılık koşulu, bir alt uzay için bile kaldırılamaz.

::: example ex:hahn-dense-subspace (Yoğun bir alt uzay)
$\ell^2$ içinde $c_{00}$ alt uzayı dışbükey ve yoğundur ve $x_0 = (1, \frac12, \frac13, \ldots)$, $c_{00}$ içinde değildir. $f \in (\ell^2)^*$ ve $c_{00}$ üzerinde $f \le c$ olduğunu varsayın. O zaman $c_{00}$ üzerinde $f = 0$ olur, çünkü öyle olmasaydı bir $y \in c_{00}$ için $f(t y)$, $t$'ye göre sınırsız olurdu. Yoğunluk gereğince $\ell^2$ üzerinde $f = 0$ olur. Demek ki hiçbir kapalı hiperdüzlem $c_{00}$'ı $x_0$'dan ayırmaz. $c_{00}$ kümesi ne açık ne de kapalıdır.
:::

Dışbükeylik de kaldırılamaz. @fig:hahn-not-convex içindeki resim, düzlemde hiçbir doğrunun ayırmadığı iki ayrık küme çiftini gösteriyor. Soldaki çiftte bir disk bir halkanın deliğindedir. Sağdaki çiftte iki tarağın dişleri birbirinin arasına girer.

::: figure fig:hahn-not-convex {fig=n7-hahn-not-convex width=0.95}
Solda: bir halka ve deliğindeki bir disk. Sağda: dişleri birbirinin arasına giren iki tarak. Her çiftte iki küme ayrık ve kapalıdır, ama hiçbir doğrunun iki yanında birer küme yoktur. Her çiftte iki kümeden en az biri dışbükey değildir.
:::

## Ayıran bir doğruyu hesaplamak

Düzlemde $P$ ve $Q$ sonlu kümeler olsun. Dışbükey örtüleri kompakt çokgenlerdir. Örtüler, ancak ve ancak $0$, $x - y$ farklarının $K$ kümesinde değilse ayrıktır; burada $x$, $P$'nin örtüsünde ve $y$, $Q$'nun örtüsündedir. $K$ kümesi, sonlu $D = P - Q$ kümesinin dışbükey örtüsüdür. $z$, $K$'nin $0$'a en yakın noktası olsun.

$0 \notin K$ ise $z$, $K$'nin sınırındadır, dolayısıyla $D$'nin iki noktası arasındaki bir doğru parçasındadır. Her $k \in K$ için $z$'den $k$'ye giden doğru parçası $K$ içindedir, dolayısıyla $0 \le \lambda \le 1$ için $\lvert z + \lambda (k - z) \rvert^2 \ge \lvert z \rvert^2$ olur. $\lambda = 0$'daki türev $\langle z, k \rangle \ge \lvert z \rvert^2$ verir. Tersine, her $s \in D$ için $\langle z, s \rangle \ge \lvert z \rvert^2 > 0$ ise aynısı $K$ üzerinde de sağlanır ve $0 \notin K$ olur. Bu durumda $f(x) = \langle z, x \rangle$ için, $p \in P$ ve $q \in Q$ iken $f(p) - f(q) \ge \lvert z \rvert^2$ olur. Bu, @thm:hahn-separation-strict teoreminin ispatının somut hâlidir: $\lvert z \rvert$, iki örtü arasındaki uzaklıktır.

::: algorithm alg:hahn-separate (Düzlemin iki sonlu kümesi arasında bir doğru)
1. girdi: $\mathbb{R}^2$ içinde sonlu $P$ ve $Q$ kümeleri
2. $D$, $p \in P$ ve $q \in Q$ olan $p - q$ farklarının kümesi olsun
3. $z$, $s, t \in D$ olan bütün $[s, t]$ doğru parçaları üzerinde $0$'a en yakın nokta olsun
4. $z = 0$ ise ya da bir $s \in D$ için $\langle z, s \rangle < \lvert z \rvert^2$ ise dışbükey örtülerin kesiştiğini döndürün
5. $c$, $\min_P \langle z, p \rangle$ ile $\max_Q \langle z, q \rangle$'nun orta noktası olsun; $f(x) = \langle z, x \rangle$ ve $c$'yi döndürün
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=separate
var diff []Vec
for _, pi := range p {
    for _, qj := range q {
        diff = append(diff, sub(pi, qj))
    }
}
z = diff[0]
for _, s := range diff {
    for _, t := range diff {
        if w := nearestOnSegment(s, t); dot(w, w) < dot(z, z) {
            z = w
        }
    }
}
zz := dot(z, z)
for _, s := range diff {
    if dot(z, s) < zz*(1-1e-12) {
        return z, 0, false // z is not the nearest point: 0 is in the hull
    }
}
if zz == 0 {
    return z, 0, false
}
minP, maxQ := math.Inf(1), math.Inf(-1)
for _, pi := range p {
    minP = math.Min(minP, dot(z, pi))
}
for _, qj := range q {
    maxQ = math.Max(maxQ, dot(z, qj))
}
return z, (minP + maxQ) / 2, true
```

$z$ kayan noktalı aritmetikle hesaplandığından, 4. adımdaki test $10^{-12}$'lik göreli bir tolerans kullanır. $P = \{ (0, 0), (1, 0) \}$ ve $Q = \{ (0, 2), (1, 2) \}$ için program $z = (0, -2)$ ve $c = -2$ döndürür. Demek ki $f(x, y) = -2 y$'dir ve $f = c$ doğrusu, iki doğru parçasının tam ortasındaki $y = 1$ doğrusudur. Birbirini kesen $P = \{ (0, 0), (2, 2) \}$ ve $Q = \{ (0, 2), (2, 0) \}$ doğru parçaları için örtülerin kesiştiğini bildirir. $D$ içinde $m$ nokta varken program yaklaşık $m^2$ doğru parçasına bakar.

::: check chk:hahn-separation
1. $2 x + y = c$ doğrusunun, açık birim diski $(2, 1)$ noktasından ayırdığı bütün $c$'leri bulun.
2. $\mathbb{R}$'nin boş olmayan, ayrık, kapalı ve dışbükey iki alt kümesinin her zaman kesin olarak ayrılabildiğini gösterin. Bu, $\mathbb{R}^2$ içinde neden bozulur?
3. @thm:hahn-separation-strict teoreminin ispatında $B$'nin kompakt olduğunu nerede kullanırız?
:::
