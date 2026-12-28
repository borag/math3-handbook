---
title: "Her ağacın bir köşesini sabitleyen gruplar"
source: content/G17-geometric-group-theory/06-bass-serre-theory/08-bsth-fa.md
source_hash: "63494df7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı sonsuz gruplar, sonlu grupların yaptığı gibi, her ağacın bir köşesini sabitler. Bu gruplar parçalanamaz.

::: definition def:bsth-fa (FA özelliği)
Bir $G$ grubunun bir ağaç üzerindeki her ters çevirmesiz etkisinde $G$'nin sabitlediği bir köşe varsa, $G$ grubunda **FA özelliği** (property FA) vardır denir.
:::

::: theorem thm:bsth-fa (FA özelliği ne demektir) {lean="none: Mathlib has no actions on trees"}
Sayılabilir bir $G$ grubunda FA özelliği ancak ve ancak aşağıdaki üç koşul sağlanıyorsa vardır.

1. $G$ sonlu üreteçlidir.
2. $G$'den $\mathbb{Z}$'ye örten bir homomorfizma yoktur.
3. $G$, $C \neq A$ ve $C \neq B$ olan bir $A *_C B$ birleştirilmiş serbest çarpımı değildir.

$G$ sayılabilir değilse koşul 1 değişir: $G$, alt grupların kesin artan bir dizisinin birleşimi değildir [@serre1980].
:::

::: proof
*FA özelliği koşulları verir.* $\mathbb{Z}$'ye örten bir dönüşüm, $G$'nin doğru üzerinde ötelemelerle, sabit bir köşe olmadan etki etmesini sağlar. $G = A *_C B$ kendi ağacının bir köşesini sabitliyorsa, $G$ grubu $A$'nın ya da $B$'nin bir eşleniğidir. O hâlde örneğin $G = A$ ve $C = A \cap B = B$ olur.

$G$'nin sonlu üreteçli olmadığını varsayalım. $G$ sayılabilir olduğundan, $G_0 \subsetneq G_1 \subsetneq G_2 \subsetneq \cdots$ gruplarının birleşimidir. $T$'nin köşeleri bütün $n \geq 0$ için $gG_n$ yan kümeleri olsun ve $gG_n$'den $gG_{n+1}$'e bir ayrıt bulunsun. $g^{-1}h \in G_k$ ise $gG_k = hG_k$ olur, bu yüzden $T$ bağlantılıdır. Her köşede tek bir ayrıt başlar. Bu yüzden pozitif uzunluklu kapalı bir yol, $n$'nin en küçük olduğu bir köşeye gelir ve oradan aynı ayrıtla ayrılır. Yolun ayrıtları birbirinden farklı değildir ve $T$ bir ağaçtır. $G$ grubu $gG_n$ köşesini sabitleseydi $G = G_n$ olurdu, bu ise yanlıştır.

*Koşullar FA özelliğini verir.* $G$, $T$ üzerinde ters çevirme olmadan etki etsin. @thm:bsth-structure gereğince $G$, $Y = G \backslash T$ üzerindeki bir gruplar çizgesinin temel grubudur. Köşe grupları, @lem:bsth-lift içindeki gibi bir $T_0 \subseteq T$ alt ağacının köşelerinin sabitleyenleridir; bu alt ağacın görüntüsü $Y$'nin bir maksimal ağacıdır. Bütün köşe gruplarını $1$'e gönderirsek, bu maksimal ağacın dışındaki ayrıtlar üzerindeki serbest grubu elde ederiz. Koşul 2 gereğince böyle ayrıtlar yoktur. Bu yüzden $T_0$'ın köşelerinin sabitleyenleri $G$'yi üretir ve bunların sonlu tanesi yeterlidir. $T_1 \subseteq T_0$, bunların köşelerini içeren sonlu bir alt ağaç olsun. $g$, $T_1$'in bir köşesini sabitliyorsa $T_1$ ile $gT_1$ kesişir. Bu yüzden bütün $gT_1$'lerin birleşimi, $G$'nin koruduğu ve sonlu sayıda ayrıt yörüngesi olan bir alt ağaçtır.

Böyle bütün alt ağaçlar arasından, ayrıt yörüngelerinin sayısı en az olan bir $T'$ seçelim. Hiç ayrıt yoksa $T'$ tek bir köşeden oluşur ve $G$ onu sabitler. Aksi hâlde $T'$'nin bir $e$ ayrıtını seçelim ve $Ge$ yörüngesinin dışındaki bütün ayrıtları büzelim. Koşul 2 gereğince yeni bölüm çizgesi bir ilmek değildir, bu yüzden $G = A *_C B$ olur. Burada $A$ ve $B$, $e$'nin uç noktalarının yeni ağaçtaki sabitleyenleridir. Koşul 3 gereğince $G = B$ ya da $G = A$ olur. Bu yüzden $G$, büzülen bileşenlerden birini korur. Bu bileşen, daha az ayrıt yörüngesi olan bir alt ağaçtır ve bu, $T'$'nin seçimiyle çelişir.
:::

Örneğin her elemanının mertebesi sonlu olan sonlu üreteçli bir grupta FA özelliği vardır. Çünkü koşul 3'teki gibi bir birleştirilmiş serbest çarpımda, $a \in A \setminus C$ ve $b \in B \setminus C$ olan bir $ab$ çarpımının mertebesi sonsuzdur. Bölüm 3'te bu türden sonsuz bir grup vardır. @thm:bsth-stallings gereğince, FA özelliği olan sayılabilir bir grubun en çok bir ucu vardır.

## Bir eleman ve birkaç eleman

Bir grupta FA özelliği olduğunu ispatlamak için üreteçlerinin sabit köşelerini inceleriz. Bir grup iki köşeyi sabitliyorsa, aralarındaki indirgenmiş yolu da sabitler. Bu yüzden sabit köşeler, eğer varsa, bir alt ağaç oluşturur.

::: lemma lem:bsth-axis (Eksen) {lean="none: Mathlib has no actions on trees"}
$g$, bir $T$ ağacı üzerinde ters çevirme olmadan ve sabit bir köşe olmadan etki etsin. O zaman $T$'de $g$'nin koruduğu tek bir doğru vardır. Bu doğru $g$'nin *ekseni*dir ve $g$, onun noktalarını uzunluğu $\ell \geq 1$ olan bir ötelemeyle hareket ettirir.
:::

::: proof
$\ell = d(v, gv)$ değerini olabildiğince küçük yapan bir $v$ köşesi seçelim. İddiamız şudur: $[v, gv]$ ve $[gv, g^2v]$ yolları birlikte indirgenmiş bir yol oluşturur. $x$, ilk yolda $gv$'den önceki köşe, $x'$ de $v$'den sonraki köşe olsun. İkinci yol, $gv$'den $gx'$'e giden ayrıtla başlar. Yol $gv$'de geri dönüyorsa $gx' = x$ olur. $\ell = 1$ için bu, $g$'nin bir ayrıtı ters çevirdiği anlamına gelir. $\ell \geq 2$ için ise $d(x', gx') = d(x', x) = \ell - 2$ demektir ve bu, $v$'nin seçimiyle çelişir. Bu yüzden $k \in \mathbb{Z}$ olmak üzere $g^k[v, gv]$ yolları, geri dönmeyen bir doğru oluşturur. @lem:bsth-local gereğince bu, $T$'de bir doğrudur. Bu doğruya uzaklığı $r$ olan bir $p$ köşesi için, $p$'den $gp$'ye giden yol önce doğruya gider, doğru boyunca ilerler, sonra $gp$'ye gider. Bu yüzden $d(p, gp) = 2r + \ell$ olur. $g$'nin koruduğu ikinci bir doğru üzerinde de $g$ bir ötelemedir, bu yüzden $r$ sabittir. Ama komşu köşelerden biri eksenin üzerinde değilse, bu köşelerin eksene uzaklıkları farklıdır. Bu yüzden $r = 0$ olur ve doğrular eşittir.
:::

::: lemma lem:bsth-bridge (Sabit köşeleri olan iki eleman) {lean="none: Mathlib has no actions on trees"}
$a$ ve $b$'nin her biri $T$'nin bazı köşelerini sabitlesin, ama ikisinin birlikte sabitlediği hiçbir köşe olmasın. Sabitledikleri alt ağaçların uzaklığı $k$ olsun. O zaman $ab$'nin bir ekseni vardır ve $\ell = 2k$ olur.
:::

::: proof
$[p, q]$, iki alt ağaç arasındaki en kısa yol, yani @fig:bsth-fixed içindeki *köprü* olsun. Burada $a$, $p$'yi ve $b$, $q$'yu sabitler. $[q, p]$ ve $a[p, q]$ yolları, $q$'dan $aq = abq$'ya giden bir yol oluşturur. Bu yol $p$'de geri dönmez, çünkü $a$, $[p, q]$'nun ilk ayrıtını hareket ettirir. Sonraki parça $ab[q, p]$'dir. Yol $aq$'da da geri dönmez, çünkü $b$, $[q, p]$'nin ilk ayrıtını hareket ettirir. Bu yüzden $q$'dan $abq$'ya giden yolun $ab$'nin kuvvetleri altındaki görüntüleri bir doğru oluşturur ve $ab$ bu doğruyu $2k$ kadar öteler.
:::

::: figure fig:bsth-fixed {fig=g17-bsth-fixed width=0.9}
$a$ ve $b$'nin sabitlediği alt ağaçlar (kalın) ve aralarındaki $[p, q]$ köprüsü, burada $k = 2$. Kesikli çizgi, $ab$'nin ekseninin bir parçasıdır.
:::

::: lemma lem:bsth-helly (İkişer ikişer kesişen alt ağaçlar) {lean="none: no statement in Mathlib"}
$T_1, \dots, T_n$, bir ağacın herhangi ikisinin ortak bir köşesi olan alt ağaçları olsun. O zaman hepsinin ortak bir köşesi vardır.
:::

::: proof
$n = 3$ olsun ve $x \in T_1 \cap T_2$, $y \in T_2 \cap T_3$ ve $z \in T_1 \cap T_3$ alalım. $m$, $[x, y]$ ve $[x, z]$ yollarının son ortak köşesi olsun. O zaman $[y, m]$ ve $[m, z]$ indirgenmiş bir yol oluşturur, bu yüzden $m \in [y, z]$ olur. Üç yol sırasıyla $T_2$, $T_1$ ve $T_3$ içindedir, bu yüzden $m$ her üç alt ağaçtadır. $n > 3$ için, $i < n$ olan $T_i \cap T_n$ alt ağaçları, üç alt ağaç durumu gereğince ikişer ikişer kesişir. Tümevarımla bunların ortak bir köşesi vardır.
:::

Şimdi $G$, $a_1, \dots, a_n$ tarafından üretilsin ve bütün $a_i$'lerin ve bütün $a_ia_j$'lerin mertebesi sonlu olsun. @prop:bsth-finite gereğince bunlar köşeler sabitler, @lem:bsth-bridge gereğince herhangi iki $a_i$ ortak bir köşeyi sabitler ve @lem:bsth-helly gereğince $G$'nin sabitlediği bir köşe vardır. Bu yüzden $G$'de FA özelliği vardır. Bir örnek, düzlemin dönmelerinden ve ötelemelerinden oluşan $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ grubudur. Bu grubun ötelemeleri, sonlu indeksli bir $\mathbb{Z}^2$ alt grubu oluşturur ve bu alt grupta FA özelliği yoktur.

## SL(3, Z) grubu

$i \neq j$ için $e_{ij} \in SL(3, \mathbb{Z})$, köşegeninde ve $(i, j)$ yerinde $1$, diğer yerlerde $0$ olan matris olsun. Tam sayılarla yapılan satır işlemleri $SL(3, \mathbb{Z})$'nin her matrisini $I$'ya getirir: önce Öklid algoritmasıyla birinci sütunda, sonra diğer sütunlarda. Bu yüzden bu altı matris grubu üretir. Onları bir altıgenin üzerine $e_{12}$, $e_{13}$, $e_{23}$, $e_{21}$, $e_{31}$, $e_{32}$ sırasıyla yazarız. Komşular değişmelidir ve her matris, iki komşusunun uygun bir sıradaki komütatörüdür (@fig:bsth-sl3). Örneğin $[e_{12}, e_{23}] = e_{13}$, $[e_{23}, e_{31}] = e_{21}$ ve $[e_{31}, e_{12}] = e_{32}$ olur.

::: figure fig:bsth-sl3 {fig=g17-bsth-sl3 width=0.7}
Altı elemanter matris. Çizgiler, değişmeli olan matrisleri birleştirir. Üç dolu nokta grubu üretir.
:::

::: theorem thm:bsth-sl3 (SL(3, Z) grubunda FA özelliği vardır) {lean="none: Mathlib has no actions on trees"}
$SL(3, \mathbb{Z})$ grubunda FA özelliği vardır.
:::

::: proof
$SL(3, \mathbb{Z})$ bir ağaç üzerinde ters çevirme olmadan etki etsin.

*Her $e_{ij}$ bir köşeyi sabitler.* $c = [x, y]$ altı matristen biri olsun; burada $x$ ve $y$ onun komşularıdır. O zaman $c$, $x$ ve $y$ ile değişmelidir. $c$'nin bir $L$ ekseni olduğunu varsayalım. O zaman $xL$, $xcx^{-1} = c$'nin eksenidir, bu yüzden $xL = L$ olur. $x$, $L$'nin yönünü tersine çevirseydi, $xcx^{-1}$ elemanı $L$'yi $c^{-1}$'in yönünde hareket ettirirdi. Bu yüzden $x$, $L$'yi bir ötelemeyle hareket ettirir ve $y$ de öyle yapar. Bir doğrunun ötelemeleri birbiriyle değişmelidir, bu yüzden $c = [x, y]$, $L$'nin bütün noktalarını sabitler. Bu bir çelişkidir.

*Üçünden ikisi.* $x, y$, $e_{12}, e_{23}, e_{31}$ matrislerinden ikisi, $c$ de aralarındaki matris olsun. $T_c$, $c$'nin sabitlediği alt ağaç olsun. $x$, $c$ ile değişmeli olduğundan $T_c$'yi korur. Ayrıca $T$'nin bir $p$ köşesini sabitler, bu yüzden $T_c$'nin $p$'ye en yakın köşesini de sabitler. $T_{c,x} \subseteq T_c$, $x$'in sabitlediği köşelerin alt ağacı olsun. $T_c$ üzerinde $x$ ve $y$ elemanları değişmelidir, çünkü $c$ orada $1$ olarak etki eder. Bu yüzden $y$, $T_{c,x}$'i korur ve önceki gibi onun bir köşesini sabitler.

*Üçü birden.* @lem:bsth-helly gereğince $e_{12}$, $e_{23}$ ve $e_{31}$'in sabitlediği bir köşe vardır. Bunlar grubu üretir, çünkü komütatörleri diğer üç matristir.
:::

Demek ki $SL(3, \mathbb{Z})$ hiçbir alt grup üzerinde parçalanmaz, ama $SL(2, \mathbb{Z})$, $\{ \pm I \}$ üzerinde parçalanır.

::: check chk:bsth-fa
1. @thm:bsth-fa içindeki üç koşuldan hangisi $\mathbb{Q}$ için, $\mathbb{Z}^2$ için ve $SL(2, \mathbb{Z})$ için sağlanmaz?
2. Bir doğru üzerinde etki eden $D_\infty$'da, @lem:bsth-bridge içindeki gibi $a$ ve $b$ bulun. $\ell$ kaçtır?
3. Bir çemberin, ikişer ikişer kesişen ve ortak köşesi olmayan üç bağlantılı alt çizgesini bulun.
:::
