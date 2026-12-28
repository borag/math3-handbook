---
title: Yüzler
source: content/C7-combinatorial-optimization/02-polyhedra-duality/04-pldy-faces.md
source_hash: "16e4fd93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küpün köşeleri, ayrıtları ve kareleri vardır. Bunların her birini doğrusal bir fonksiyonla bulabiliriz. $[0, 1]^3$ küpünde $x_1$ fonksiyonunun en büyük değeri 1'dir ve bu değeri bütün bir karede alır. $x_1 + x_2$ fonksiyonu bir ayrıtta, $x_1 + x_2 + x_3$ ise bir köşede en büyüktür. Böyle parçaları her çokyüzlü için bu yolla tanımlarız.

## Geçerli eşitsizlikler ve yüzler

Bir [[polyhedron-convex|çokyüzlü]]nün, sonlu sayıda satırı olan bir $P = \{x \in \mathbb{R}^n : Ax \le b\}$ kümesi olduğunu hatırlayın (@def:cvxs-polyhedron). Boş olabilir ve sınırsız olabilir.

::: definition def:pldy-face (Geçerli eşitsizlik, yüz)
$P$, $\mathbb{R}^n$'de bir çokyüzlü, $c$ bir satır vektörü ve $\delta$ bir sayı olsun.

1. $cx \le \delta$ eşitsizliği her $x \in P$ için sağlanıyorsa, $P$ için bir **geçerli eşitsizlik**tir (valid inequality).
2. $cx \le \delta$, $P$ için geçerli bir eşitsizlik olmak üzere, bir $\{x \in P : cx = \delta\}$ kümesine bu **çokyüzlünün yüzü** (face of a polyhedron) denir. Eşitsizliğin bu yüzü *tanımladığını* söyleriz.
:::

$c = 0$ satırına izin vardır. $0x \le 0$ eşitsizliği $P$ yüzünü, $0x \le 1$ ise boş yüzü tanımlar. *Demek ki bu ciltte $P$ ve $\emptyset$, $P$'nin yüzleridir.* Öbür yüzler *has* yüzlerdir. Boş olmayan bir $P$ için eşitsizlik fazla zayıf da olabilir: $x_1 \le 5$ küp için geçerlidir ve boş yüzü tanımlar.

Bir çokyüzlünün geçerli eşitsizlikleri, satırlarının ispatladığı eşitsizliklerdir.

::: corollary cor:pldy-valid (Bütün geçerli eşitsizlikler) {lean="none: a short consequence of duality"}
$P = \{x : Ax \le b\}$ boş olmasın. O zaman $cx \le \delta$, ancak ve ancak $yA = c$ ve $yb \le \delta$ olan bir $y \ge 0$ varsa $P$ için geçerlidir.
:::

::: proof
$y$ böyle bir vektör ve $x \in P$ ise $cx = yAx \le yb \le \delta$ olur. Tersine, eşitsizlik geçerli olsun. O zaman $\max \{cx : x \in P\}$ sonludur ve dualitenin ana biçimi (@prop:pldy-duality), $yA = c$ ve $yb = \max \{cx : x \in P\} \le \delta$ olan bir $y \ge 0$ verir.
:::

Boş bir $P$ için her eşitsizlik geçerlidir ve sonuç bozulabilir. Örneğin $0x \le -1$'in hiçbir katı $c = 1$ vermez.

## Yüzlerin yapısı

$[0, 1]^2$ karesi ve $x_1 \le 1$, $x_2 \le 1$, $-x_1 \le 0$, $-x_2 \le 0$ satırlarıyla çalışın. Bir satır kümesini sıkı yapın, yani $\le$ yerine $=$ koyun. Hiçbir satır alınmazsa kare elde edilir. Bir satır bir kenar verir. 1 ve 2 numaralı satırlar $(1, 1)$ köşesini, 1 ve 3 numaralı satırlar boş kümeyi verir. Bütün yüzler bunlardır: kare, 4 kenar, 4 köşe ve $\emptyset$. Teorem, bunun her zaman işe yaradığını söyler.

Bir $I$ satır numaraları kümesi için $A_I x \le b_I$ bu satırların sistemi olsun. *Minimal yüz*, boş olmayan başka hiçbir yüz içermeyen, boş olmayan bir yüzdür.

::: theorem thm:pldy-faces (Bir çokyüzlünün yüzleri) {lean="none: Mathlib has IsExposed, not the faces of a system of inequalities"}
$A$ matrisi $m$ satırlı olmak üzere $P = \{x \in \mathbb{R}^n : Ax \le b\}$ olsun.

1. Boş olmayan bir $F$ kümesi, ancak ve ancak bir $I$ satır kümesi için $F = \{x \in P : A_I x = b_I\}$ ise $P$'nin bir yüzüdür. Demek ki $P$'nin boş olmayan en çok $2^m$ yüzü vardır ve her yüz bir çokyüzlüdür.
2. $F$, $P$'nin bir yüzü olsun. $F$'nin yüzleri tam olarak $P$'nin $F$'de bulunan yüzleridir.
3. Boş olmayan bir $F$ yüzü ancak ve ancak bir afin alt uzaysa minimaldir. O zaman bir $I$ için $F = \{x \in \mathbb{R}^n : A_I x = b_I\}$'dir ve $F$, $\{x : Ax = 0\}$'ın bir ötelenmişidir. Demek ki bütün minimal yüzlerin boyutu $n - \operatorname{rank} A$'dır.
4. Boş olmayan her yüz bir minimal yüz içerir.
5. Bir $\{v\}$ kümesi ancak ve ancak $v$, $P$'nin bir köşesiyse (bir uç noktasıysa) $P$'nin bir yüzüdür. $P$ boş değilse ancak ve ancak $\operatorname{rank} A = n$ ise bir köşesi vardır.
:::

::: proof
1. Bir $I$ satır kümesi için $c$, $i \in I$ olan $a_i$'lerin toplamı, $\delta$ ise $b_i$'lerin toplamı olsun. O zaman $cx \le \delta$, $P$ için geçerlidir. Eşitlik ancak ve ancak $I$'nin her satırı sıkıysa vardır. $I = \emptyset$ için bu $0x \le 0$'dır. Tersine, $F = \{x \in P : cx = \delta\}$ boş olmayan bir yüz olsun. O zaman $\delta = \max \{cx : x \in P\}$'dir. Dualite gereğince $yA = c$ ve $yb = \delta$ olan bir $y \ge 0$ vardır. $I = \{i : y_i > 0\}$ olsun. $x \in P$ için şu geçerlidir:
$$ \delta - cx = yb - yAx = \sum_{i \in I} y_i (b_i - a_i x) . $$
Her terim en az 0'dır. Demek ki ancak ve ancak her $i \in I$ için $a_i x = b_i$ ise $cx = \delta$'dır.
2. Boş küme ikisinin de bir yüzüdür. $F = \{x \in P : A_I x = b_I\}$ boş olmasın. Bu, $P$'nin satırları ile $-A_I x \le -b_I$ satırlarından oluşan çokyüzlüdür. Madde 1 gereğince $F$'nin boş olmayan bir yüzü, bu satırlardan bazılarının sıkı yapılmasından gelir. Yeni satırlar zaten sıkıdır. Demek ki $P$'nin bir $J$ satır kümesi için $\{x \in P : A_{I \cup J} x = b_{I \cup J}\}$ elde ederiz ve bu, $P$'nin bir yüzüdür. Tersine, $G = \{x \in P : cx = \delta\}$, $P$'nin $G \subseteq F$ olan bir yüzü olsun. Eşitsizlik $F$ için de geçerlidir ve $G = \{x \in F : cx = \delta\}$'dır.
3. $F$ minimal olsun ve $I$, $F$'nin her noktasında sıkı olan *bütün* satırların kümesi olsun. Madde 1 gereğince $F = \{x \in P : A_I x = b_I\}$'dir. Bir $z$ için $A_I z = b_I$ ve $z \notin F$ olduğunu varsayın. $x \in F$ alın ve $x$'ten $z$'ye gidin. $I$'nin satırları yol boyunca sıkı kalır. $z \notin P$ olduğundan doğru parçası üzerinde $P$'nin son bir $x'$ noktası vardır ve orada, $x'$'nün ötesinde ihlal edilen bir $j$ satırı sıkıdır. Demek ki $j \notin I$'dır. Şimdi $\{u \in F : a_j u = b_j\}$, $P$'nin bir yüzüdür. $x'$'yü içerir ve $j \notin I$ olduğundan $F$'nin tamamı değildir. Bu, $F$'nin seçimiyle çelişir. Demek ki $F = \{x \in \mathbb{R}^n : A_I x = b_I\}$, bir afin alt uzaydır.

   Tersine, $F$ yüzü bir afin alt uzay olsun ve $F' = \{x \in F : cx = \delta\}$, $F$'de $cx \le \delta$ olmak üzere, $P$'nin $F$ içindeki boş olmayan bir yüzü olsun. Bir afin alt uzay üzerinde üstten sınırlı olan doğrusal bir fonksiyon orada sabittir. Demek ki $F' = F$'dir ve $F$ minimaldir.

   Ötelenmişler için $F = \{x : A_I x = b_I\}$ minimal, $x \in F$ ve $A_I u = 0$ olsun. O zaman her gerçek $t$ için $x + tu \in F \subseteq P$'dir. Demek ki her $j$ satırı ve bütün $t$'ler için $a_j x + t\, a_j u \le b_j$'dir ve bu, $a_j u = 0$ olmasını zorlar. Dolayısıyla $\{u : A_I u = 0\} = \{u : Au = 0\}$.
4. Madde 1 gereğince $F$ içinde sonlu sayıda boş olmayan yüz vardır ve $F$ bunlardan biridir. Başkasını içermeyen bir tanesi minimaldir.
5. $\{v\} = \{x \in P : cx = \delta\}$ olsun ve $v$, $p, q \in P$'nin orta noktası olsun. O zaman $cp \le \delta$ ve $cq \le \delta$'nın ortalaması $\delta$'dır, dolayısıyla ikisi de eşitliktir ve $p = q = v$'dir. Tersine, $v$ bir köşe olsun. @prop:cvxs-extreme-active gereğince $v$'de sıkı olan $n$ bağımsız satırdan oluşan bir $I$ kümesi vardır. Demek ki $\{x \in P : A_I x = b_I\} = \{v\}$ bir yüzdür. Son iddia madde 3 ve 4'ten çıkar: bir minimal yüz ancak ve ancak $\operatorname{rank} A = n$ ise bir noktadır ve tek noktalı bir yüz minimaldir.
:::

@fig:pldy-faces üç çokyüzlünün yüzlerini gösterir.

::: figure fig:pldy-faces {fig=c7-pldy-faces width=0.95}
Sol: tabanı kare olan bir piramit. 5 köşesi, 8 ayrıtı ve iki boyutlu 5 yüzü vardır. İki boyutlu yüzlerin dördü tepede birleşir. Orta: düzlemde 2 köşesi, 3 ayrıtı ve son yüz olarak kendisi bulunan sınırsız bir çokyüzlü. Ayrıtların ikisi ışındır. Sağ: düzlemde $0 \le x_1 \le 1$ şeridinin köşesi yoktur. Minimal yüzleri iki kesikli doğrudur.
:::

::: example ex:pldy-pyramid (Bir piramidin yüzleri)
@fig:pldy-faces içindeki piramit, şunları sağlayan $x \in \mathbb{R}^3$'lerin kümesidir:
$$ -x_3 \le 0, \qquad x_1 + x_3 \le 1, \quad -x_1 + x_3 \le 1, \quad x_2 + x_3 \le 1, \quad -x_2 + x_3 \le 1 . $$
Taban, köşeleri $(\pm 1, \pm 1, 0)$ olan karedir ve tepe $(0, 0, 1)$'dir. Aşağıdaki program satırların $2^5 = 32$ kümesinin hepsini dener. Şu boş olmayan yüzleri bulur.

| boyut | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| yüz sayısı | 5 | 8 | 5 | 1 |

Boş yüzle birlikte 20 yüz vardır. Tabanın bir köşesinde üç satır sıkıdır. Tepede 2, 3, 4, 5 numaralı dört satır sıkıdır. Tepeyi farklı satır kümeleri verir: $\{2, 3\}$ ve $\{4, 5\}$ kümeleri, bu satırların üçünden oluşan dört küme ve dördünün hepsi. Bunlar 32 kümenin 7'sidir. C4'ün sözleriyle tepe dejenere bir köşedir.
:::

```go file=examples/C7/polyhedra/faces.go region=faces
for set := 0; set < 1<<len(rows); set++ {
    var f Face
    var points [][]*big.Rat
    for k, v := range corners { // the corners on which all rows of the set are tight
        on := true
        for i, r := range rows {
            on = on && (set>>i&1 == 0 || Dot(r.A, v).Cmp(r.B) == 0)
        }
        if on {
            f.Corners, points = append(f.Corners, k), append(points, v)
        }
    }
    if len(points) == 0 || seen[fmt.Sprint(f.Corners)] {
        continue // the empty face, or a face that another set of rows gave
    }
    seen[fmt.Sprint(f.Corners)] = true
    f.Dim = Dim(points)
    out = append(out, f)
}
```

Program bir yüzü köşelerinin listesiyle saklar. Bu, bir politop için doğrudur, çünkü madde 2 ve 5 gereğince bir politopun bir yüzü, köşeleri $P$'nin köşeleri olan bir politoptur. Program $2^m$ kümeye bakar, dolayısıyla yaklaşık 20 satır için bir araçtır.

## Optimal yüz

::: corollary cor:pldy-optimal-face (Optimal noktalar bir yüz oluşturur) {lean="none: a short consequence of the theorem"}
$P$ bir çokyüzlü olsun ve $\delta = \max \{cx : x \in P\}$ sonlu olsun. O zaman maksimuma ulaşılır, optimal noktalar $P$'nin boş olmayan bir yüzünü oluşturur ve her noktası optimal olan bir minimal yüz vardır.
:::

::: proof
@prop:pldy-duality gereğince maksimuma ulaşılır. $cx \le \delta$ eşitsizliği geçerlidir ve optimal noktaların kümesini tanımlar. @thm:pldy-faces teoreminin 4. maddesi gereğince bu yüz bir minimal yüz içerir.
:::

Bir politop için bu, bir köşenin optimal olduğunu söyler. Bütün çokyüzlüler için olan hâline ihtiyacımız vardır, çünkü bu cildin birçok çokyüzlüsü sınırsızdır. Örneğin bütün maliyetler negatif değilse ve minimize ediyorsak, her olurlu noktaya koordinatları negatif olmayan bütün vektörleri ekleyebiliriz. Minimum değişmez ve büyüyen çokyüzlünün betimlemesi sık sık daha kısadır.

::: check chk:pldy-faces
1. $\mathbb{R}^2$'de $0 \le x_1 \le 1$ şeridi için, $x_1 = 1$ yüzünü tanımlayan geçerli bir eşitsizlik verin. Hangi $c$ satırlarının şerit üzerinde sonlu bir maksimumu vardır?
2. $\emptyset$ ve küpün kendisi dâhil, $[0, 1]^3$ küpünün kaç yüzü vardır? Hangi satır kümeleri boş yüzü verir?
3. $\{x \in \mathbb{R}^n : Ax = b\}$ kümesi bir çokyüzlüdür. Boş değilse yüzleri hangileridir?
:::
