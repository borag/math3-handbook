---
title: Norm çizgesi
source: content/D7-extremal-combinatorics/03-bipartite-turan/04-zara-norm-graph.md
source_hash: "2e85689b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_{3,3}$ için sınırın mertebesi $n^{5/3}$'tür. Bu mertebenin doğru olduğunu göstermek için, birçok üçlünün iki ortak komşusu olduğu hâlde hiçbir üç köşenin üç ortak komşusunun olmadığı bir çizgeye ihtiyacımız var. Bu kısmın çizgesi cebirden gelir [@kollar1996; @alonronyai1999]. Bu türden ilk çizgeler, $\mathbb{F}_p^3$ içindeki küreleri kullanan W. G. Brown'a aittir [@brown1966].

## $p^2$ elemanlı bir cisim

$p$ bir tek asal olsun. Modulo $p$ sıfırdan farklı bir sayı modulo $p$ bir kare değilse ona [kalan olmayan]{.idx} denir. @prop:srg-squares-mod-p gereğince sıfırdan farklı $\frac{1}{2}(p - 1)$ kare vardır, dolayısıyla $\frac{1}{2}(p - 1)$ tane de kalan olmayan vardır. Kalan olmayan bir $d$'yi sabit tutalım. $\mathbb{F}_p[\sqrt d]$, $x, y \in \mathbb{F}_p$ olmak üzere bütün $X = x + y \sqrt d$ ifadelerinin kümesi olsun. Bunlarla her zamanki gibi hesap yaparız ve $\sqrt d \cdot \sqrt d$ yerine $d$ yazarız. Kuruluş, karmaşık sayıların gerçek sayılardan kuruluşuyla aynıdır; orada $-1$ bir kare değildir. $X$'in [eşlenik]{.idx}i $\bar X = x - y \sqrt d$'dir ve [norm]{.idx}u şudur:
$$ N(X) = X \bar X = x^2 - d y^2 \in \mathbb{F}_p . $$

::: lemma lem:zara-norm (Norm)
$p$ bir tek asal ve $d$ modulo $p$ bir kalan olmayan olsun.

1. $N(XY) = N(X) \, N(Y)$'dir ve $N(X) = 0$ yalnızca $X = 0$ için olur.
2. $\mathbb{F}_p[\sqrt d]$, $p^2$ elemanlı bir cisimdir.
3. $c \ne 0$ olan her $c \in \mathbb{F}_p$ için $N(X) = c$ olan tam olarak $p + 1$ tane $X$ elemanı vardır.
:::

::: proof
1. Kısa bir hesap $\overline{XY} = \bar X \bar Y$ verir. Buna göre $N(XY) = X Y \bar X \bar Y = N(X) N(Y)$'dir. $x^2 = d y^2$ olsun. $y \ne 0$ ise $d = (x/y)^2$ bir karedir, bu ise yanlıştır. O hâlde $y = 0$ ve buradan $x = 0$'dır.
2. Toplam ve çarpım kuralları karmaşık sayılardaki gibi geçerlidir. $X \ne 0$ ise $N(X) \ne 0$'dır ve $\bar X / N(X)$, $X$'in bir tersidir.
3. Önce her $c \ne 0$ sayısının bir norm olduğunu gösterelim. $x^2$ ifadesi $x \in \mathbb{F}_p$ için $\frac{1}{2}(p + 1)$ değer alır, $c + d y^2$ ifadesi de $y \in \mathbb{F}_p$ için o kadar değer alır. Bunlar birlikte $p + 1 > p$ değer eder, dolayısıyla en az bir $x$ ve $y$ için $x^2 = c + d y^2$ olur. O zaman $N(x + y \sqrt d) = c$'dir. Şimdi $N(X_0) = c$ olsun. Madde 1 gereğince, ancak ve ancak $N(X/X_0) = 1$ ise $N(X) = c$ olur. Demek ki bütün $c \ne 0$ sayıları eşit sayıda elemanın normudur. Sıfırdan farklı $p^2 - 1$ eleman $p - 1$ değer arasında paylaşılır ve $(p^2 - 1)/(p - 1) = p + 1$'dir.
:::

::: example ex:zara-field-nine (9 elemanlı cisim)
$p = 3$ için kareler 0 ve 1'dir, dolayısıyla $d = 2$ yegâne kalan olmayandır. Norm $N(x + y \sqrt 2) = x^2 - 2 y^2 = x^2 + y^2$'dir. $1, 2, \sqrt 2, 2 \sqrt 2$ elemanlarının normu 1'dir, $x \ne 0$ ve $y \ne 0$ olan dört elemanın normu ise 2'dir. Buna göre sıfırdan farklı her iki değerin de $p + 1 = 4$ elemanı vardır (@fig:zara-norm-field). Tersler eşlenikten elde edilir: $N(1 + \sqrt 2) = 2$'dir, dolayısıyla $(1 + \sqrt 2)^{-1} = 2 (1 - \sqrt 2) = 2 + \sqrt 2$ olur.
:::

::: figure fig:zara-norm-field {fig=d7-zara-norm-field width=0.62}
$\mathbb{F}_3$ üzerinde dokuz $x + y \sqrt 2$ elemanı; $x$ sağa doğru, $y$ yukarı doğrudur. Her hücredeki sayı, modulo 3 alınan $x^2 + y^2$ normudur. Dört elemanın normu 1, dört elemanın normu 2'dir.
:::

## Çizge

::: definition def:zara-norm-graph (Norm çizgesi)
$p$ bir tek asal ve $d$ modulo $p$ bir kalan olmayan olsun. Köşeleri, $A \in \mathbb{F}_p[\sqrt d]$ ve $a \in \mathbb{F}_p$, $a \ne 0$ olmak üzere bütün $(A, a)$ ikilileri olan şu çizgeye **norm çizgesi** (norm graph) denir: farklı iki $(A, a)$ ve $(B, b)$ köşesi, $N(A + B) = ab$ ise komşudur.
:::

Bu çizgeye literatürde projektif norm çizgesi denir ve norm çizgesi adı daha eski bir biçim için de kullanılır. Bize yalnızca buradaki gerekir.

::: theorem thm:zara-norm-graph (Norm çizgesi)
$p$ bir tek asal olsun.

1. Norm çizgesinin $p^3 - p^2$ köşesi vardır. Her köşenin derecesi $p^2 - 1$ ya da $p^2 - 2$'dir.
2. Farklı üç köşenin en çok 2 ortak komşusu vardır. Dolayısıyla norm çizgesi $K_{3,3}$ içermez.
:::

Madde 2 için iki bilinmeyenli üç denklem alır ve bunlardan birine böleriz. Geriye bir $Y$ elemanı için iki denklem kalır. Bunların farkı doğrusaldır, dolayısıyla $Y$ bir doğru üzerinde hareket eder. Bir doğru üzerinde bir norm denklemi, tek değişkenli ikinci dereceden bir denklemdir.

::: proof
*Madde 1.* $A$ için $p^2$, $a$ için $p - 1$ seçenek vardır. Bir $(A, a)$ köşesini sabit tutalım. $B = -A$ için $N(A + B) = ab$ denklemi $0 = ab$ der, bu ise yanlıştır. Diğer $p^2 - 1$ tane $B$ elemanının her biri için tek bir $b = N(A + B)/a$ çözümü vardır ve $b \ne 0$'dır. Bu $p^2 - 1$ ikiliden biri $(A, a)$'nın kendisi olabilir ve o sayılmaz. Dolayısıyla derece $p^2 - 1$ ya da $p^2 - 2$'dir.

*Madde 2, farklı elemanlar.* $(A_1, a_1)$, $(A_2, a_2)$, $(A_3, a_3)$ farklı üç köşe ve $(X, x)$ bir ortak komşu olsun. O zaman şu sağlanır:
$$ N(A_i + X) = a_i x \qquad (i = 1, 2, 3) . $$ {#eq:zara-three-norms}
$A_i = A_j$ ise $a_i x = a_j x$ olur. $x \ne 0$ olduğundan bu $a_i = a_j$ verir, dolayısıyla iki köşe aynıdır. Demek ki herhangi bir ortak komşu varsa $A_1, A_2, A_3$ farklıdır ve bundan sonra bunu varsayıyoruz. $a_i x$ sayıları sıfır değildir, dolayısıyla $A_i + X \ne 0$'dır.

*Bölme.* $Y = 1/(A_3 + X)$ olsun ve $i = 1, 2$ için $B_i = 1/(A_i - A_3)$ olsun. $i = 1, 2$ için @eq:zara-three-norms eşitliğini $i = 3$ için olan denkleme böleriz. $(A_i + X)/(A_3 + X) = 1 + (A_i - A_3) Y = (A_i - A_3)(B_i + Y)$ olduğundan ve norm çarpımsal olduğundan şunu elde ederiz:
$$ N(Y + B_i) = b_i, \qquad b_i = \frac{a_i}{a_3 \, N(A_i - A_3)} \qquad (i = 1, 2) . $$ {#eq:zara-two-norms}
$Y$ elemanı önce $X = 1/Y - A_3$'ü, sonra da $x = N(A_3 + X)/a_3$'ü belirler. Dolayısıyla @eq:zara-two-norms denklemlerinin en çok iki $Y$ çözümü olduğunu göstermek yeter. $b_1, b_2$ sayıları ve $B_1 \ne B_2$ elemanları yalnızca üç köşeye bağlıdır.

*Doğru.* $Y = y_1 + y_2 \sqrt d$ ve $B_i = u_i + v_i \sqrt d$ yazalım. O zaman $N(Y + B_i) = (y_1 + u_i)^2 - d (y_2 + v_i)^2$ olur. İki denklemin farkında $y_1$ ve $y_2$'nin kareleri birbirini götürür ve şunu elde ederiz:
$$ 2 (u_1 - u_2) \, y_1 - 2 d (v_1 - v_2) \, y_2 = c $$
Burada $c \in \mathbb{F}_p$, $Y$'ye bağlı olmayan bir sayıdır. 2 ve $d$ sayıları modulo $p$ sıfır değildir ve $B_1 \ne B_2$'dir. Dolayısıyla soldaki katsayılardan en az biri sıfır değildir. Bu yüzden bu denklemin çözümleri, $P$ ve $Q \ne 0$ sabit elemanlar olmak üzere, $z \in \mathbb{F}_p$ için $Y = P + zQ$'dur.

*İkinci dereceden denklem.* Bunu @eq:zara-two-norms içindeki ilk denklemde yerine koyalım. $R = P + B_1$ için şunu elde ederiz:
$$ N(R + zQ) = (R + zQ)(\bar R + z \bar Q) = N(Q) \, z^2 + (R \bar Q + \bar R Q) \, z + N(R) = b_1 . $$
Katsayılar $\mathbb{F}_p$ içindedir ve $N(Q) \ne 0$'dır. Bir cisim üzerinde ikinci dereceden bir denklemin en çok iki $z$ çözümü vardır. Dolayısıyla en çok iki $Y$ elemanı ve en çok iki ortak komşu vardır.
:::

::: example ex:zara-norm-three (p = 3 için norm çizgesi)
$27 - 9 = 18$ köşe vardır. $N(2A) = a^2$ ise $(A, a)$ köşesinin derecesi küçük olandır. Burada her iki $a$ için $a^2 = 1$'dir ve $N(2A) = 4 N(A) = N(A)$'dır. Dolayısıyla bu, normu 1 olan 4 eleman için ve her iki $a$ için olur; bu da derecesi 7 olan 8 köşe verir. Diğer 10 köşenin derecesi 8'dir. Ayrıt sayısı $(8 \cdot 7 + 10 \cdot 8)/2 = 68$'dir. $p = 7$ için $343 - 49 = 294$ köşe vardır ve @exr:zara-loops gereğince 7032 ayrıt vardır.

@fig:zara-norm-graph, $(0, 1)$, $(1, 1)$ ve $(\sqrt 2, 1)$ köşelerinin komşuluklarını gösteriyor. Bir $(X, x)$ ortak komşusu için denklemler $N(X) = N(1 + X) = N(\sqrt 2 + X) = x$'tir. $X = x_1 + x_2 \sqrt 2$ ile ilk ikisi $2 x_1 + 1 = 0$, dolayısıyla $x_1 = 1$ verir; birinci ve sonuncu ise $x_2 = 1$ verir. Buna göre $X = 1 + \sqrt 2$ ve $x = 2$'dir ve tek bir ortak komşu vardır.
:::

::: figure fig:zara-norm-graph {fig=d7-zara-norm-graph width=1}
$p = 3$ için norm çizgesi. Her panel 18 köşenin hepsini, yani $(x + y \sqrt 2, a)$ köşelerini, dokuz yerlik iki kare olarak gösterir; alttaki $a = 1$, üstteki $a = 2$ içindir, $x$ sağa doğru ve $y$ yukarı doğrudur. Halka, (a)'da $(0, 1)$, (b)'de $(1, 1)$ ve (c)'de $(\sqrt 2, 1)$ köşesidir. Dolu yerler onun komşularıdır. Kare, üçünün yegâne ortak komşusu olan $(1 + \sqrt 2, 2)$ köşesini işaretler.
:::

::: corollary cor:zara-k33 ($\operatorname{ex}(n, K_{3,3})$ sayısının mertebesi)
$n \to \infty$ iken $\operatorname{ex}(n, K_{3,3}) \ge \left( \frac{1}{2} - o(1) \right) n^{5/3}$ olur.
:::

::: proof
$n \ge 27$ olsun ve $p$, $p^3 \le n$ olan en büyük asal olsun. $p$ için norm çizgesini alalım ve $n$ köşe olana kadar yalıtılmış köşeler ekleyelim. @thm:zara-norm-graph gereğince $K_{3,3}$ yoktur ve en az $\frac{1}{2} (p^3 - p^2)(p^2 - 2)$ ayrıt vardır. Bu sayı, $p \to \infty$ iken $(\frac{1}{2} - o(1)) p^5$'tir. @thm:tur-c4 ispatındaki gibi, her $\varepsilon > 0$ ve bütün büyük $x$ için $(1 - \varepsilon) x$ ile $x$ arasında bir asal olduğunu kullanırız. $x = n^{1/3}$ ile bu, $p \ge (1 - o(1)) n^{1/3}$ verir.
:::

@thm:tur-kst ile verilen üst sınır $\frac{1}{2} \sqrt[3]{2} \, n^{5/3} + n$'dir. Füredi, $\frac{1}{2} \sqrt[3]{2}$ sabitini $\frac{1}{2}$'ye indirdi [@furedi1996b]. Dolayısıyla $\operatorname{ex}(n, K_{3,3}) = (\frac{1}{2} + o(1)) n^{5/3}$'tür ve norm çizgesi, daha düşük mertebeli terimler farkıyla en iyisidir. Bunu ispatsız ifade ediyoruz.

## Daha büyük tam iki parçalı çizgeler

Kuruluşun her $s \ge 2$ için bir biçimi vardır. $\mathbb{F}_p[\sqrt d]$ yerine $p^{s-1}$ elemanlı cismi ve $N(X) = X^{1 + p + \dots + p^{s-2}}$ normunu alın. Alon, Rónyai ve Szabó, bu çizgenin $t = (s - 1)! + 1$ için $K_{s,t}$ içermediğini ispatladı [@alonronyai1999]. Kollár, Rónyai ve Szabó'nun daha eski bir biçiminde $t = s! + 1$'dir [@kollar1996]. Dolayısıyla $t > (s - 1)!$ için $\operatorname{ex}(n, K_{s,t})$ sayısının mertebesi $n^{2 - 1/s}$'dir; sabitler $s$ ve $t$'ye bağlıdır. İspat, polinom denklem sistemleri üzerine bir teorem gerektirir ve onu vermiyoruz. $2! + 1 = 3$ olduğundan, $s = 3$ için bu, bu kısmın teoremidir.

$s = 2$ için sabit bile bilinir: her sabit $t \ge 2$ için $\operatorname{ex}(n, K_{2,t}) = \left( \frac{1}{2} \sqrt{t - 1} + o(1) \right) n^{3/2}$'dir; bu da Füredi'nin bir teoremidir [@furedi1996]. Çözülmemiş en küçük durum $K_{4,4}$'tür. $K_{3,3}$ içermeyen bir çizge $K_{4,4}$ de içermediğinden mertebe en az $n^{5/3}$'tür ve en çok $n^{7/4}$'tür.

::: pitfall pit:zara-plus (Fark değil, toplam)
Koşul $N(A + B) = ab$'dir, $N(A - B) = ab$ değildir. $-1$'in normu 1'dir, dolayısıyla $N(A - B) = N(B - A)$ olur ve her iki koşul da simetriktir. Her iki çizge de $K_{3,3}$ içermez. Ama $A - B$ için hiçbir ikili kendisiyle komşu değildir, dolayısıyla farkla kurulan çizge $p^2 - 1$ dereceli düzenli bir çizgedir. Literatürde alışılmış seçim toplamdır ve @exr:zara-loops onun ilmeklerini sayar.
:::

::: check chk:zara-norm-graph
1. $p = 5$ için $d = 2$ sayısı bir kalan olmayandır. $N(1 + \sqrt 2)$'yi ve $1 + \sqrt 2$'nin $\mathbb{F}_5[\sqrt 2]$ içindeki tersini hesaplayın.
2. İspat, $d$'nin bir kalan olmayan olduğunu nerede kullanır?
3. $p = 5$ için norm çizgesinin kaç köşesi vardır ve dereceler nedir?
:::
