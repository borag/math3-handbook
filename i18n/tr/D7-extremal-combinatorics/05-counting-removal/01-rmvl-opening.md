---
title: Altı nokta, üç üçlü
source: content/D7-extremal-combinatorics/05-counting-removal/01-rmvl-opening.md
source_hash: "39bb8463"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rmvl-six-three (Altı nokta koşulu)
Noktaların üçlülerinden oluşan bir $S$ kümesi verilsin. En çok 6 noktadan oluşan hiçbir küme $S$'nin üçlülerinden 3 tanesini içermiyorsa $S$ *altı nokta koşulunu* sağlar. $n \ge 3$, $v \ge 4$ ve $e \ge 2$ tam sayıları için $f(n; v, e)$, $n$ nokta üzerindeki üçlülerin, noktaların en çok $v$ tanesinden oluşan hiçbir küme üçlülerin $e$ tanesini içermeyecek şekildeki en büyük sayısı olsun. Buna göre $f(n; 6, 3)$, $n$ nokta üzerinde altı nokta koşulunu sağlayan bir üçlüler kümesinin en büyük büyüklüğüdür.
:::

$n \le 6$ için bütün üçlüler en çok 6 nokta üzerindedir, bu yüzden $f(4; 6, 3) = f(5; 6, 3) = f(6; 6, 3) = 2$ olur. Bilgisayarla yapılan bir arama, $n = 7$, 8 ve 9 için sonraki 3, 4 ve 6 değerlerini bulur (@sec:rmvl-computing).

İki üçlünün iki ortak noktası olabilir. O zaman bu üçlüler bütün diğerlerinden yalıtılmıştır ve bunu yasaklarsak az şey kaybederiz. Bir üçlüler kümesinin herhangi iki üçlüsünün en çok bir ortak noktası varsa bu kümeye *doğrusal* deriz.

::: lemma lem:rmvl-linear (Doğrusal sistemler yeterlidir)
$S$, $n$ nokta üzerinde altı nokta koşulunu sağlayan bir üçlüler kümesi olsun. O zaman $S$'nin en az $\lvert S \rvert - \frac{n}{4}$ üçlüsü olan doğrusal bir alt kümesi vardır.
:::

::: proof
$S$'nin iki üçlüsünün iki ortak noktası olsun. Bu üçlüler birlikte 4 noktalı bir $Q$ kümesini örter. Üçüncü bir üçlünün $Q$'da bir noktası olsaydı, üç üçlü en çok 6 nokta üzerinde olurdu. Demek ki $S$'nin bütün diğer üçlüleri $Q$'dan ayrıktır. Bu yüzden farklı üçlü çiftlerinin $Q$ kümeleri ayrıktır ve bunlardan en çok $\frac{n}{4}$ tane vardır. Her $Q$'daki iki üçlüden birini silin.
:::

## Üçlülerin çizgesi

$S$ bir üçlüler kümesi olsun. *Üçlülerin çizgesi* $G_S$'nin köşeleri noktalardır ve $S$'nin en az bir üçlüsü iki noktanın ikisini de içeriyorsa bu iki nokta komşudur. Her üçlü $G_S$'nin bir üçgenini verir. Ayrıtları üç farklı üçlüden gelen başka üçgenler de olabilir.

::: proposition prop:rmvl-triangles (Her ayrıt tek bir üçgende)
$S$ doğrusal bir üçlüler kümesi olsun. O zaman $S$ altı nokta koşulunu ancak ve ancak $G_S$'nin her üçgeni $S$'nin bir üçlüsü ise sağlar. Bu durumda $G_S$'nin her ayrıtı $G_S$'nin tek bir üçgeninde bulunur.
:::

::: proof
$xyz$, $G_S$'nin $S$'de bir üçlü olmayan bir üçgeni olsun. Ayrıtları üç farklı üçlüden gelir: bir üçlü ayrıtların ikisini içerseydi, bu üçlü $xyz$ olurdu. Bunlar $\{x, y, u\}$, $\{y, z, v\}$, $\{x, z, w\}$ üçlüleridir ve en çok 6 tane olan $x, y, z, u, v, w$ noktaları üzerindedir. Demek ki $S$ koşulu sağlamaz.

Şimdi $S$'nin üç üçlüsü $T_1, T_2, T_3$, 6 nokta üzerinde olsun. İçerme ve dışlama ilkesiyle şunu elde ederiz:
$$ 6 \ge \lvert T_1 \cup T_2 \cup T_3 \rvert = 9 - \lvert T_1 \cap T_2 \rvert - \lvert T_1 \cap T_3 \rvert - \lvert T_2 \cap T_3 \rvert + \lvert T_1 \cap T_2 \cap T_3 \rvert . $$
Üçlülerin ikişer ikişer alınan üç kesişiminin her birinde en çok bir nokta vardır. Demek ki bu üç kesişimin her birinde tek bir nokta vardır ve hiçbir nokta üç üçlünün hepsinde birden değildir. Üç ortak nokta farklıdır ve bunların herhangi ikisi üçlülerden birinde bulunur. Demek ki bu noktalar $G_S$'nin bir üçgenini oluşturur. Bu üçgen $S$'nin bir üçlüsü olsaydı, $T_1$ ile iki ortak noktası olurdu ve bu yüzden $T_1$ olurdu. O zaman $T_2$ ile $T_3$'ün ortak noktası $T_1$'de de bulunurdu, ama hiçbir nokta üçünde birden değildir.

Son cümle için: her ayrıt $S$'nin bir üçlüsünde, dolayısıyla bir üçgende bulunur. Bütün üçgenler üçlü ise, bu ayrıtı içeren ikinci bir üçgen, aynı iki noktayı içeren ikinci bir üçlü olurdu.
:::

## Aritmetik dizi içermeyen bir kümeden üçlüler

Büyük sistemler nereden gelir? Bir sayı kümesi $d \ne 0$ olmak üzere $a$, $a + d$, $a + 2d$ sayılarını içermiyorsa, bu kümede *aritmetik dizi oluşturan üç terim yoktur*. Başka bir deyişle, kümenin $x, y, z$ elemanları için $x + y = 2z$ yalnızca $x = y = z$ ise geçerlidir. Aynı tanım, denklemin yerine $x + y \equiv 2z$ denkliği konarak, bir $m$ tek sayısı modülüne göre kalanlar için de işe yarar.

::: proposition prop:rmvl-construction (Aritmetik dizilerden üçlüler)
$m$ pozitif bir tek tam sayı olsun ve $A$, $m$ modülüne göre kalanların öyle bir kümesi olsun ki $x + y \equiv 2z \pmod m$, $x, y, z \in A$ için yalnızca $x = y = z$ olduğunda geçerli olsun. Her biri $m$ noktalı ve noktalarının adları $m$ modülüne göre kalanlar olan üç ayrık $X$, $Y$, $Z$ sınıfı alın. Şu $m \lvert A \rvert$ üçlü,
$$ \{x, \; x + a, \; x + 2a\} \quad \text{öyle ki } x \in X, \; x + a \in Y, \; x + 2a \in Z, \; a \in A , $$
$3m$ nokta üzerinde altı nokta koşulunu sağlayan doğrusal bir sistem oluşturur.
:::

::: proof
Üç noktanın herhangi ikisi $x$ ve $a$'yı belirler. $X$ ve $Z$'deki noktalar için bu, $m$ tek olduğundan ve böylece $2a$, $a$'yı belirlediğinden geçerlidir. Demek ki üçlüler farklıdır ve sistem doğrusaldır.

Şimdi üçlülerin çizgesinin bir üçgenini alın. Hiçbir ayrıt aynı sınıfın iki noktasını birleştirmez, bu yüzden üçgenin noktaları $x \in X$, $y \in Y$ ve $z \in Z$'dir. Üç ayrıt, $y \equiv x + a$, $z \equiv y + b$ ve $z \equiv x + 2c$ olacak şekilde $a, b, c \in A$ verir. Demek ki $a + b \equiv 2c$ ve varsayım gereğince $a = b = c$ olur. Demek ki üçgen, $x$ ve $a$'nın üçlüsüdür. İddia @prop:rmvl-triangles gereğince elde edilir.
:::

::: example ex:rmvl-mod-nine (27 nokta üzerinde 36 üçlü)
$m = 9$ ve $A = \{1, 2, 4, 5\}$ olsun. İki farklı elemanın toplamları 9 modülüne göre $3, 5, 6, 6, 7$ ve $0$'dır. İki katlar, yani $2z$ sayıları, $2, 4, 8, 1$'dir. Hiçbir sayı iki listede birden değildir, bu yüzden $A$'da 9 modülüne göre aritmetik dizi yoktur. 27 nokta üzerinde $9 \cdot 4 = 36$ üçlü elde ederiz; bu, @fig:rmvl-opening içindeki sistemdir. Çizgesinin $3 \cdot 36 = 108$ ayrıtı vardır ve her ayrıt tek bir üçgendedir. 27 nokta üzerindeki doğrusal bir sistemin en çok $\frac{1}{3} \binom{27}{2} = 117$ üçlüsü vardır, bu yüzden 36, doğrusal sistemlerin izin verdiğinin iyi bir kısmıdır.
:::

@fig:rmvl-tripartite daha küçük bir sistemin çizgesini gösteriyor.

::: figure fig:rmvl-tripartite {fig=d7-rmvl-tripartite width=0.62}
$m = 3$ ve $A = \{0, 1\}$ olan sistemin çizgesi. Üç sınıf $X$, $Y$, $Z$'nin her birinin noktaları 0, 1, 2'dir. Kenarları düz çizgili olan üç üçgen $a = 0$ olan üçlülerdir, kenarları kesikli çizgili olan üç üçgende ise $a = 1$'dir. Bir üçlü boyalıdır. 18 ayrıtın her biri bu 6 üçgenden birinde bulunur ve çizgenin başka üçgeni yoktur.
:::

Üçlülerin sayısı $m \lvert A \rvert$'dır. Demek ki açılıştaki soru, sayılarla ilgili bir soruya bağlıdır: bir $A$ kümesi ne kadar büyük olabilir? Sabit bir $c > 0$ ve bütün büyük $m$ değerleri için $\lvert A \rvert \ge cm$ olan kümeler olsaydı, $c m^2$ üçlü elde ederdik. İkisinin de olanaksız olduğunu ve bunun nedeninin çizgelerdeki üçgenler üzerine bir önerme olduğunu göreceğiz.

::: pitfall pit:rmvl-even (Çift bir modül)
$m = 4$ için $A = \{0, 2\}$ kümesinde aritmetik dizi oluşturan üç farklı kalan yoktur. Ama $0 + 0 \equiv 2 \cdot 2 \pmod 4$ olur, bu yüzden $A$, @prop:rmvl-construction içindeki koşulu sağlamaz. $X, Y, Z$ sınıflarındaki $\{x, x, x\}$ ve $\{x, x + 2, x\}$ üçlülerinin iki ortak noktası vardır. Tek bir $m$ sayısı için, iki farklı $a$ ve $c$ kalanı $a + a \equiv 2c$ denkliğini hiçbir zaman sağlamaz.
:::

::: check chk:rmvl-opening
1. 8 nokta üzerinde altı nokta koşulunu sağlayan 4 üçlü verin.
2. $\{1, 2, 3\}$ kümesinde 9 modülüne göre bir aritmetik dizi vardır. Sisteminin, üçlülerden 3 tanesini içeren 6 noktasını bulun.
3. $n$ nokta üzerindeki doğrusal bir sistemin neden en çok $\frac{n(n-1)}{6}$ üçlüsü vardır?
:::
