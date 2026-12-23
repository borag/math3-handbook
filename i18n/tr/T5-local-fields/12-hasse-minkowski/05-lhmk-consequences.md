---
title: "Sonuçlar"
source: content/T5-local-fields/12-hasse-minkowski/05-lhmk-consequences.md
source_hash: "22424d14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıfırlar üzerine bir teorem, değerler ve denklik üzerine de bir teoremdir. Şimdi bu sonuçları $\mathbb{Q}$ için çıkarıyoruz. Bu kısımda bütün formlar dejenere olmayan formlardır.

::: corollary cor:lhmk-meyer (Meyer teoremi) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
$Q$, $\mathbb{Q}$ üzerinde rankı $n \geq 5$ olan, pozitif ve negatif değerler alan bir kuadratik form olsun. O zaman $Q$'nun $\mathbb{Q}$ üzerinde bir sıfırı vardır.
:::

::: proof
$Q$ belirsiz işaretli olduğundan $\mathbb{R}$ üzerinde bir sıfır vardır. Her $\mathbb{Q}_p$ üzerinde, @thm:lqfm-isotropy gereğince, bir sıfır vardır. Demek ki @thm:lhmk-hasse-minkowski $\mathbb{Q}$ üzerinde bir sıfır verir.
:::

Bu sonuca **Meyer teoremi** (Meyer's theorem) denir ve o, Hasse ve Minkowski'nin teoreminden önce biliniyordu. Beş değişkenden itibaren sonlu yerlerin hiçbir zarar vermediğini söyler. $5$ sınırı en iyisidir: @ex:lhmk-one-bad-place gereğince $x^2 + y^2 + z^2 - 7w^2$ belirsiz işaretlidir ve hiçbir sıfırı yoktur.

::: corollary cor:lhmk-represents (Değerler) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
$Q$, $\mathbb{Q}$ üzerinde bir form ve $a \in \mathbb{Q}^\times$ olsun. O zaman $Q$, ancak ve ancak her $v$ yeri için $\mathbb{Q}_v$ üzerinde $a$'yı temsil ediyorsa $\mathbb{Q}$ üzerinde $a$'yı temsil eder.
:::

::: proof
@cor:lqfm-represents gereğince bu, $Q \perp \langle -a \rangle$'nın $\mathbb{Q}$ üzerindeki ve her $\mathbb{Q}_v$ üzerindeki sıfırları üzerine bir önermedir.
:::

## Denklik

::: theorem thm:lhmk-equivalence (Bütün yerlerde denklik) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
$Q$ ve $Q'$, $\mathbb{Q}$ üzerinde rankları aynı olan formlar olsun. Bunlar ancak ve ancak her $v$ yeri için $\mathbb{Q}_v$ üzerinde denkse $\mathbb{Q}$ üzerinde denktir.
:::

::: proof
Bir yön hemen görülür. Öteki yön için $n$ rankı üzerinde tümevarım kullanıyoruz. $n = 0$ için ispatlanacak bir şey yoktur. $n \geq 1$ olsun ve $Q$ ile $Q'$ her $\mathbb{Q}_v$ üzerinde denk olsun. $Q$'nun $\mathbb{Q}$ üzerinde temsil ettiği bir $a \in \mathbb{Q}^\times$ sayısı seçin. O zaman $Q$, her $\mathbb{Q}_v$ üzerinde $a$'yı temsil eder ve $Q'$ de öyle. @cor:lhmk-represents gereğince $Q'$, $\mathbb{Q}$ üzerinde $a$'yı temsil eder. Demek ki @eq:lqfm-split gereğince $\mathbb{Q}$ üzerinde
$$ Q \cong \langle a \rangle \perp Q_1 , \qquad Q' \cong \langle a \rangle \perp Q_1' $$
olur. Her $\mathbb{Q}_v$ üzerinde, @thm:lqfm-cancellation gereğince, $\langle a \rangle$'yı sadeleştirebiliriz. Demek ki $Q_1$ ve $Q_1'$ her $\mathbb{Q}_v$ üzerinde denktir. Tümevarım varsayımı gereğince $\mathbb{Q}$ üzerinde denktirler ve $Q$ ile $Q'$ de öyledir.
:::

$\mathbb{Q}_p$ üzerinde bir form, rankından, diskriminantından ve Hasse değişmezinden bilinir (@thm:lqfm-classification). $\mathbb{R}$ üzerinde $(r, s)$ imzasından bilinir. Demek ki $Q$'nun $\mathbb{Q}$ üzerindeki sınıfını şunlar verir:
$$ n , \qquad d(Q) \in \mathbb{Q}^\times/\mathbb{Q}^{\times 2} , \qquad (r, s) , \qquad \varepsilon_v(Q) \text{, bütün yerler için: } v . $$ {#eq:lhmk-invariants}
$d(Q)$'yu $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$'de bilmek yeterlidir, çünkü bu, her $\mathbb{Q}_v^\times/\mathbb{Q}_v^{\times 2}$'deki diskriminantı verir. Yalnızca sonlu sayıda $\varepsilon_v(Q)$ işareti $-1$'dir.

::: example ex:lhmk-equivalence (İkili formlardan iki çift)
1. $x^2 + 15y^2$ ve $3x^2 + 5y^2$ formlarının diskriminantı $15$'tir. Birincisinin bütün işaretleri $(1, 15)_v = 1$'dir. İkincisi için $(3, 5)_3 = \left(\frac53\right) = -1$ ve $(3, 5)_5 = \left(\frac35\right) = -1$'dir. Demek ki $\mathbb{Q}$ üzerinde denk değildirler. $3$ ve $5$ yerlerinde farklıdırlar ve öteki bütün yerlerde denktirler.
2. $2x^2 + 3y^2$ ve $5x^2 + 30y^2$ formlarının diskriminantları $6$ ve $150 = 6 \cdot 5^2$'dir. $(2, 3)$ için ve $(5, 30)$ için işaretler tam olarak $2$ ve $3$'te $-1$'dir. İkisi de pozitif tanımlıdır. Demek ki denktirler. Bunu gösteren bir taban, değeri $2 + 3 = 5$ olan $(1, 1)$ ve değeri $18 + 12 = 30$ olan $(3, -2)$'den oluşur. $2 \cdot 3 - 3 \cdot 2 = 0$ olduğundan iki vektör ortogonaldir.
:::

## Hangi değişmezler ortaya çıkar?

Değişmezler arasında bağıntılar vardır. $\varepsilon_v$ işaretlerinin çarpımı $1$'dir, çünkü bunlar sembollerin çarpımlarıdır. Sonraki teorem, farklı yerler arasındaki biricik bağıntının bu olduğunu söyler.

::: theorem thm:lhmk-existence (Değişmezleri verilen formlar) {lean="none: the proof needs the Hasse-Minkowski theorem, which Mathlib does not have"}
$n \geq 1$, $d \in \mathbb{Q}^\times$, $r + s = n$ olan $r, s \geq 0$ ve her $v$ yeri için $\varepsilon_v \in \{1, -1\}$ olsun. $\mathbb{Q}$ üzerinde rankı $n$, diskriminantı $d$, imzası $(r, s)$ ve Hasse değişmezleri $\varepsilon_v$ olan bir form, ancak ve ancak şu koşullar geçerliyse vardır:

1. $\varepsilon_v$'lerin sonlu sayıda yer dışında hepsi $1$'dir ve $\prod_v \varepsilon_v = 1$'dir;
2. $n = 1$ ise bütün $\varepsilon_v$'ler $1$'dir; $n = 2$ ise $-d$'nin $\mathbb{Q}_v$'de bir kare olduğu her $v$ için $\varepsilon_v = 1$'dir;
3. $d$'nin işareti $(-1)^s$'dir ve $\varepsilon_\infty = (-1)^{s(s - 1)/2}$'dir.
:::

::: proof
*Koşullar gereklidir.* 1. koşul çarpım formülüdür. 2. koşul, asallar için @prop:lqfm-existence önermesidir. $v = \infty$ ve $n = 2$ için, $d < 0$ olan bir form belirsiz işaretlidir ve $\varepsilon_\infty = 1$'dir. 3. koşul için formu $\mathbb{R}$ üzerinde $\langle 1, \dots, 1, -1, \dots, -1 \rangle$ olarak yazın. Bir çiftin sembolü ancak ve ancak iki eleman da $-1$ ise $-1$'dir ve böyle $s(s - 1)/2$ çift vardır.

*Koşullar yeterlidir.* $n$'yi artırarak ilerliyoruz. Önce $n \leq 3$ için bir olguyu belirtiyoruz: $d$'nin işareti ve $\varepsilon_\infty$, $s$'yi belirler. $s = 0, 1, 2, 3$ için $\bigl( (-1)^s, (-1)^{s(s - 1)/2} \bigr)$ çiftleri $(1, 1)$, $(-1, 1)$, $(1, -1)$ ve $(-1, -1)$'dir ve bunlar farklıdır. Demek ki $n \leq 3$ için, $d$'si doğru ve $\varepsilon_v$'leri doğru olan bir formun imzası doğrudur.

*Rank $1$.* $\langle d \rangle$ formunun değişmezleri bunlardır.

*Rank $2$.* Her $v$ için $(-d, x_v)_v = \varepsilon_v$ olan bir $x_v \in \mathbb{Q}_v^\times$ vardır. $-d$, $\mathbb{Q}_v$'de bir kareyse 2. koşul gereğince $x_v = 1$ iyidir. Değilse iki işaret de ortaya çıkar. 1. koşul ve $a_1 = -d$ ile @thm:lhmk-given-symbols gereğince, öyle bir $x \in \mathbb{Q}^\times$ vardır ki bütün $v$'ler için $(-d, x)_v = \varepsilon_v$'dir. $\langle x, xd \rangle$ formunun diskriminantı $d$'dir, Hasse değişmezleri ise şunlardır:
$$ (x, xd)_v = (x, -x)_v\,(x, -d)_v = \varepsilon_v . $$

*Rank $3$.* $B$, $\varepsilon_v = -(-d, -1)_v$ olan yerlerin kümesi olsun. 1. koşul ve çarpım formülü gereğince sonludur. Zayıf yaklaşım gereğince, öyle bir $c \in \mathbb{Q}^\times$ vardır ki $-cd$, her $v \in B$ için $\mathbb{Q}_v$'de bir kare değildir. Rankı $2$ olan ve şunları sağlayan bir $g$ formu arıyoruz:
$$ d(g) = cd , \qquad \varepsilon_v(g) = \varepsilon_v \cdot (c, -d)_v . $$ {#eq:lhmk-rank-two-part}
Çarpım formülü gereğince $g$ için 1. koşul geçerlidir. 2. koşul için $-cd$, $\mathbb{Q}_v$'de bir kare olsun. O zaman $v \notin B$'dir ve $c$ ile $-d$ aynı kare sınıfındadır. Demek ki $(c, -d)_v = (-d, -d)_v = (-d, -1)_v = \varepsilon_v$ ve $\varepsilon_v(g) = 1$'dir. $v = \infty$ için bu, $d(g) < 0$, $\varepsilon_\infty(g) = -1$ durumunun ortaya çıkmadığını gösterir. Öteki üç durum $(2, 0)$, $(1, 1)$ ve $(0, 2)$ imzalarına aittir, dolayısıyla 3. koşul bunlardan biri için geçerlidir. Rank $2$ gereğince $g$ formu vardır. Şimdi $\langle c \rangle \perp g$'nin diskriminantı $c \cdot cd = d$'dir ve @eq:lqfm-hasse-sum gereğince değişmezleri şunlardır:
$$ \varepsilon_v(g) \cdot (c, cd)_v = \varepsilon_v \cdot (c, -d)_v \cdot (c, -d)_v = \varepsilon_v . $$

*Rank $n \geq 4$.* Tümevarım kullanıyoruz. 2. koşul, $n - 1 \geq 3$ rankı için boştur. $r \geq 1$ ise $d$, $(r - 1, s)$ ve $\varepsilon_v$ sayıları $n - 1$ rankı için koşulları sağlar. $f$, değişmezleri bunlar olan bir form olsun. O zaman $(1, d)_v = 1$ olduğundan $\langle 1 \rangle \perp f$'nin değişmezleri verilenlerdir. $r = 0$ ise $s = n$'dir. Rankı $n - 1$ olan ve şunları sağlayan bir $f$ formu arıyoruz:
$$ d(f) = -d , \qquad \varepsilon_v(f) = \varepsilon_v \cdot (-1, -d)_v \quad \text{ve imzası } (0, n - 1) . $$
1. koşul geçerlidir. $-d$'nin işareti $(-1)^{n - 1}$'dir, dolayısıyla $(-1, -d)_\infty = (-1)^{n - 1}$'dir. $\varepsilon_\infty(f)$'nin üssü $2$ modülünde $\frac{n(n - 1)}2 - (n - 1) = \frac{(n - 1)(n - 2)}2$'dir ve bu, 3. koşuldur. Demek ki $f$ vardır ve $\langle -1 \rangle \perp f$'nin değişmezleri verilenlerdir.
:::

::: example ex:lhmk-existence (Tek bir kötü asalı olan tanımlı bir form)
Rankı $3$ olan, $d = 1$ olan ve $p = 3$ dışında bütün $p$'ler için $\mathbb{Q}_p$'de bir sıfırı olan pozitif tanımlı bir form arıyoruz. @thm:lqfm-isotropy gereğince $v \neq 3, \infty$ için $\varepsilon_v = (-1, -1)_v$ ve $\varepsilon_3 = -(-1, -1)_3 = -1$ olmalıdır. Demek ki $\varepsilon_2 = \varepsilon_3 = -1$'dir ve öteki bütün işaretler $1$'dir. Çarpım $1$'dir ve 3. koşul $s = 0$ ile geçerlidir. Demek ki böyle bir form vardır ve $\mathbb{Q}$ üzerinde denklik farkıyla biriciktir.

Bu form $x^2 + 3y^2 + 3z^2$'dir. Diskriminantı $9$'dur ve değişmezleri $(3, 3)_v = (3, -1)_v$'dir; bunlar tam olarak $2$ ve $3$'te $-1$'dir. $2$ yerinde bir sıfır vardır, çünkü $1^2 \cdot 3 + 2^2 \cdot 3 = 15$'tir ve $-15 \equiv 1 \pmod 8$, $\mathbb{Q}_2$'de bir karedir.
:::

::: check chk:lhmk-consequences
1. Hangi $c \geq 1$ tam sayıları için $x^2 + y^2 + z^2 + w^2 - cu^2$'nin $\mathbb{Q}$ üzerinde bir sıfırı vardır?
2. $x^2 + 6y^2$ ve $2x^2 + 3y^2$, $\mathbb{Q}$ üzerinde denk midir?
3. $\mathbb{Q}$ üzerinde rankı $4$ olan, $d = 1$ olan ve bütün $p$ asalları için $\mathbb{Q}_p$'de bir sıfırı olan pozitif tanımlı bir form var mıdır?
:::
