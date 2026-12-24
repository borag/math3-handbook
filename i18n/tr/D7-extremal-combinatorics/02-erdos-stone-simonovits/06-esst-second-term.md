---
title: İkinci terim
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/06-esst-second-term.md
source_hash: "29ae504d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\chi(H) = 3$ olan bir $H$ çizgesi için $\operatorname{ex}(n, H) = \frac{n^2}{4} + o(n^2)$ olduğunu biliyoruz. $o(n^2)$ teriminin büyüklüğü nedir? Üçgen için bu terim, $n$ çift olduğunda 0'dır. Oktahedron için ise doğrusal bile değildir: Turán çizgesine yaklaşık $n^{3/2}$ ayrıt ekleyebiliriz. İnşa, parçalardan birine 4-döngü içermeyen bir çizge, diğerine de bir eşleme koyar.

Ayrık $A$ ve $B$ köşe kümeleri üzerindeki iki çizgenin *birleştirme*si, iki çizgenin bütün ayrıtlarını ve $a \in A$ ile $b \in B$ olan bütün $ab$ ikililerini içerir.

::: theorem thm:esst-octahedron (Oktahedron için bir alt sınır)
Her $n \ge 2$ için şu geçerlidir:
$$ \operatorname{ex}(n, K_{2,2,2}) \ge \left\lfloor \frac{n^2}{4} \right\rfloor + \operatorname{ex}\left( \left\lceil \frac{n}{2} \right\rceil, C_4 \right) + \left\lfloor \frac{n}{4} \right\rfloor . $$
Dolayısıyla $\operatorname{ex}(n, K_{2,2,2}) \ge \frac{n^2}{4} + \left( \frac{\sqrt{2}}{8} + o(1) \right) n^{3/2}$ olur ($n \to \infty$ iken).
:::

::: proof
$A$'nın $\lceil n/2 \rceil$ köşesi olsun ve üzerinde $\operatorname{ex}(\lceil n/2 \rceil, C_4)$ ayrıtlı, $C_4$ içermeyen bir çizge bulunsun. $B$'nin $\lfloor n/2 \rfloor$ köşesi olsun ve üzerinde $\lfloor \lfloor n/2 \rfloor / 2 \rfloor = \lfloor n/4 \rfloor$ ayrıtlı bir eşleme bulunsun. $G$, @fig:esst-octahedron içindeki gibi, bunların birleştirmesi olsun. $A$ ile $B$ arasındaki ikililerin sayısı $\lceil n/2 \rceil \lfloor n/2 \rfloor = \lfloor n^2/4 \rfloor$'tür, bu yüzden $G$'nin ayrıt sayısı teoremdeki sayıdır.

$G$'nin, köşe kümesi $X$ olan bir $O$ oktahedronunu içerdiğini varsayalım. $X$'in $A$ içindeki köşelerini sayarız.

*$A$ içinde en az dört köşe.* $X \cap A$'nın dört köşesini alalım. $O$'nun diğer iki köşesi ya karşıt ya da komşudur. Karşıt iseler, dört köşe iki karşıt ikili oluşturur ve $O$'nun bu köşeler üzerinde bir 4-döngüsü vardır. Komşu iseler, dört köşe $x, x', y, z$'dir; burada $x$ ile $x'$ karşıttır, $y$ ve $z$ ise diğer iki ikiliden gelir. O hâlde $x y x' z$, $O$'nun bir 4-döngüsüdür. Her iki durumda da $A$ üzerindeki çizge $C_4$ içerir, bu bir çelişkidir.

*$A$ içinde en çok üç köşe.* O zaman $X$'in üç köşesi $B$'de bulunur. $O$'da her köşe, diğer köşelerin yalnız birine komşu değildir. Bu yüzden üç köşe arasında en çok bir ikili eksiktir ve bir köşe diğer ikisine komşudur. Bir eşlemede hiçbir köşenin iki komşusu yoktur, bu bir çelişkidir.

İkinci iddia için @thm:tur-c4 şunu verir: $\operatorname{ex}(\lceil n/2 \rceil, C_4) = (\frac{1}{2} + o(1)) (\frac{n}{2})^{3/2}$. Ayrıca $\frac{1}{2} \cdot 2^{-3/2} = \frac{\sqrt{2}}{8}$ olur. $\lfloor n/4 \rfloor$ ve $\lfloor n^2/4 \rfloor - \frac{n^2}{4}$ terimleri $o(n^{3/2})$'dir.
:::

::: figure fig:esst-octahedron {fig=d7-esst-octahedron width=1}
İnşa. (a) $n = 9$ için $A$ parçasının 5 köşesi ve 6 ayrıtı vardır, 4-döngüsü yoktur; $B$'nin ise 4 köşesi ve bir eşlemesi vardır. Parçalar arasındaki 20 ikiliyle birlikte bu, 28 ayrıt eder. (b) $A$'da dört köşesi olan bir oktahedronun orada bir 4-döngüsü vardır. (c) $B$'de üç köşesi olan bir oktahedronun orada 3 köşeli bir yolu vardır.
:::

::: example ex:esst-octahedron-small ($n = 9$'a kadar kesin değerler)
$\operatorname{ex}(m, C_4)$ değerleri $m = 3, 4, 5$ için 3, 4 ve 6'dır. $m = 3$ için bu çizge üçgendir, $m = 4$ için bir ayrıtı daha olan bir üçgendir, $m = 5$ için ise ortak bir köşesi olan iki üçgendir. @thm:esst-octahedron şunları verir:
$$ 9 + 3 + 1 = 13, \qquad 12 + 4 + 1 = 17, \qquad 16 + 4 + 2 = 22, \qquad 20 + 6 + 2 = 28 $$
Bunlar $n = 6, 7, 8, 9$ için ayrıt sayılarıdır. $n = 6$ için bu, @ex:esst-six içindeki sayıdır. Olası eksik ayrıt kümeleri üzerinde bir arama $\operatorname{ex}(7, K_{2,2,2}) = 17$ verir (@sec:esst-computing). Şimdi @eq:esst-average, $k = 2$ ile şunu verir:
$$ \operatorname{ex}(8, K_{2,2,2}) \le \left\lfloor \frac{8 \cdot 17}{6} \right\rfloor = 22, \qquad \operatorname{ex}(9, K_{2,2,2}) \le \left\lfloor \frac{9 \cdot 22}{7} \right\rfloor = 28 . $$
Demek ki inşa $n = 6, 7, 8, 9$ için en iyisidir. $n = 10$ için iki sınır 33 ve 35'tir.
:::

## İnşa ne kadar iyi?

Erdős ve Simonovits, inşanın bütün büyük $n$'ler için en iyisi olduğunu ispatladı [@erdossimonovits1971]. $n \ge n_0$ köşe üzerinde oktahedron için her ekstremal çizge, $C_4$ için bir ekstremal çizge ile 3 köşeli yol için bir ekstremal çizgenin, yani en büyük bir eşlemenin, birleştirmesidir. İki parçanın her birinin $\frac{n}{2} + o(n)$ köşesi vardır. Bu teoremi ispatsız ifade ediyoruz. Bir ispat, Bölüm 1'deki gibi, kararlılıkla başlar: bir ekstremal çizge $T_2(n)$'ye yakındır; ardından parçaların içindeki az sayıda ayrıt incelenir.

İfade edilen teorem, @thm:tur-c4 ile birlikte ikinci terimi verir. Parçaların $a$ ve $n - a$ köşesi varsa, ayrıt sayısı en çok şudur:
$$ a (n - a) + \operatorname{ex}(a, C_4) + \frac{n - a}{2} \le \frac{n^2}{4} + \left( \frac{1}{2} + o(1) \right) \left( \frac{n}{2} \right)^{3/2} + \frac{n}{2} . $$
Dolayısıyla $\operatorname{ex}(n, K_{2,2,2}) = \frac{n^2}{4} + (\frac{\sqrt{2}}{8} + o(1)) \, n^{3/2}$ olur. Kromatik sayısı 3 olan bir çizgenin ikinci terimi, [[bipartite-graph|iki parçalı çizgeler]] üzerine bir problemdir; burada 4-döngü üzerinedir. Bölüm 3 böyle problemleri inceler.

::: pitfall pit:esst-both-parts (Yalnız bir zengin parça)
Her iki parçaya birden, çok ayrıtlı ve $C_4$ içermeyen bir çizge koymak mümkün değildir. Her parçada, kendi parçası içinde iki komşusu olan bir köşe varsa, 3 köşeli iki yol ve bunların arasındaki bütün ikililer, oktahedronu içeren bir çizge oluşturur. Her yolun iki ucu bir karşıt ikilidir, iki orta köşe ise üçüncü ikilidir.
:::

::: check chk:esst-second-term
1. 3 köşeli iki yolun birleştirmesinin 13 ayrıtı vardır. Geriye oktahedron kalacak şekilde hangi ayrıtı çıkarabiliriz?
2. @thm:esst-octahedron, $n = 12$ için, $\operatorname{ex}(6, C_4) = 7$ ile ne verir?
3. $n^{3/2}$ terimi neden @thm:esst-erdos-stone ile çelişmez?
:::
