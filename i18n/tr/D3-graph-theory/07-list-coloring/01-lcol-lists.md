---
title: Listeler ve seçilebilirlik
source: content/D3-graph-theory/07-list-coloring/01-lcol-lists.md
source_hash: "a75ee8b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1'deki bir boyama her köşeye $k$ renkten birini verir ve bütün köşeler aynı $k$ rengi kullanır. Liste boyamasında ise her köşenin kendi izinli renk kümesi vardır. Listeler, ders programı ve frekans problemlerinden gelir: bir sınıf yalnızca bazı saatlerde buluşabilir, bir radyo istasyonu yalnızca bazı kanalları kullanabilir. Bu bölümde renkler pozitif tam sayılardır ve çizgeler basittir.

## Liste boyamaları

::: definition def:lcol-list-assignment (Liste ataması ve liste boyaması)
$G$ bir çizge olsun. $G$'nin bir **liste ataması** (list assignment) $L$, her $v$ köşesine renklerden oluşan sonlu bir $L(v)$ kümesini, yani $v$'nin listesini verir. $L$'den bir **liste boyaması** (list coloring), ya da $L$-boyaması, her $v$ köşesi için $c(v) \in L(v)$ olan, $G$'nin bir uygun boyaması $c$'dir. $G$'nin bir $L$-boyaması varsa $G$'ye [$L$-boyanabilir]{.idx} denir.
:::

::: lean def:lcol-list-assignment
:::

Bütün listeler $\{1, \dots, k\}$ ise bir $L$-boyaması, $k$ renkle yapılmış bir uygun boyamadır. Listeler farklıysa onlardan bir boyama bulmak daha zor olabilir, çünkü iki komşu az sayıdaki renklerini paylaşmak zorunda kalabilir. Listeler ne olursa olsun hangi liste boyutlarının her zaman yeteceğini soruyoruz.

::: definition def:lcol-choosable (Seçilebilir çizge)
$k \ge 1$ olsun. Her $v$ köşesi için $|L(v)| \ge k$ olan her $L$ liste ataması için $G$ $L$-boyanabilirse $G$ çizgesine **k-seçilebilir** (k-choosable) denir.
:::

::: lean def:lcol-choosable
:::

Boyutu tam olarak $k$ olan listeleri test etmek yeterlidir. Daha uzun bir liste, boyutu $k$ olan bir liste içerir ve kısa listelerden bir boyama, uzun listelerden de bir boyamadır. Aynı nedenle $k$-seçilebilir bir çizge $(k+1)$-seçilebilirdir de.

::: definition def:lcol-choice-number (Seçim sayısı)
Bir $G$ çizgesinin **seçim sayısı** (choice number) $\operatorname{ch}(G)$, $G$'nin $k$-seçilebilir olduğu en küçük $k$'dir.
:::

::: lean def:lcol-choice-number
:::

Bazı kitaplar $\operatorname{ch}(G)$ için liste kromatik sayısı der ve $\chi_\ell(G)$ yazar. Seçim sayısı vardır; bunu sıradaki sonucun üst sınırı gösterir. Bölüm 5'ten hatırlayın: boyama sayısı $\operatorname{col}(G)$, köşelerin öyle bir sıralaması olduğu en küçük $k$'dir ki bu sırada her köşenin kendinden önce gelen komşularının sayısı $k$'den azdır.

::: proposition prop:lcol-choice-bounds (Seçim sayısı için sınırlar) {lean="none: this library has only the lower bound by the chromatic number, not the two upper bounds"}
Her $G$ çizgesi için şu eşitsizlikler sağlanır:
$$ \chi(G) \le \operatorname{ch}(G) \le \operatorname{col}(G) \le \Delta(G) + 1 . $$
:::

::: proof
$k = \operatorname{ch}(G)$ olsun. $L(v) = \{1, \dots, k\}$ listelerinin boyutu $k$'dir, bu yüzden $G$'nin bir $L$-boyaması vardır. Bu, $k$ renkli bir uygun boyamadır ve $\chi(G) \le k$ olur.

$k = \operatorname{col}(G)$ olsun ve köşelerin, her köşenin kendinden önce $k$'den az komşusunun bulunduğu bir sıralamasını alın. $L$, boyutu $k$ olan listeler olsun. Köşeleri bu sırayla boyayın ve her köşeye, listesinden önceki hiçbir komşusunun kullanmadığı bir renk verin. Önceki komşular en çok $k - 1$ renk kullanır, bu yüzden böyle bir renk vardır. Sonuç bir $L$-boyamasıdır. Son olarak, $\operatorname{col}(G) \le \Delta(G) + 1$ her sıralama için geçerlidir.
:::

Üst sınır, @thm:greedy-bound içindeki gibi açgözlü boyamadır; yalnızca $1, \dots, k$ renkleri yerine listeler kullanılır. Açgözlü yöntem, listelerin hangi renkleri içerdiğine bakmaz. Bu yüzden her ağaç 2-seçilebilirdir, çünkü boyama sayısı 2'dir. Her düzlemsel çizge de 6-seçilebilirdir, çünkü düzlemsel bir çizgenin her alt çizgesinin derecesi en çok 5 olan bir köşesi vardır.

Tam çizge için iki sınır eşittir: $\chi(K_n) = n = \operatorname{col}(K_n)$, dolayısıyla $\operatorname{ch}(K_n) = n$. Uzunluğu tek sayı olan bir döngü için $\chi = 3 = \operatorname{col}$. İki parçalı çizgelerde iki sınır birbirinden çok uzaktır ve seçim sayısı bunların arasında kalır.

## İki parçalı bir çizgeyi yenen listeler

@fig:lcol-opening, $K_{3,3}$ üzerinde boyutu 2 olan listeler vermişti. Her tarafta $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$ listeleri, yani $\{1, 2, 3\}$ kümesinin 2 elemanlı üç alt kümesi vardır.

::: example ex:lcol-k33 ($K_{3,3}$ 2-seçilebilir değildir)
Bu listeler için $c$ bir $L$-boyaması olsun. $A$, $c$'nin üst tarafta kullandığı renklerin kümesi olsun. $A$ yalnızca bir renk, örneğin $1$'i içeriyorsa listesi $\{2, 3\}$ olan köşenin $A$ içinde rengi yoktur ve bu olanaksızdır. Demek ki $|A| \ge 2$ ve $A$ üç listeden birini içerir. Alt tarafta bu listeye sahip köşe üst tarafın hepsiyle komşudur, bu yüzden iki rengi de komşuları tarafından kullanılmıştır. Bu bir çelişkidir. @fig:lcol-k33 sekiz durumdan ikisini gösteriyor.
:::

::: figure fig:lcol-k33 {fig=d3-lcol-k33 width=0.8}
$K_{3,3}$'ü @fig:lcol-opening içindeki listelerden boyamak için iki deneme. Bir listedeki kalın sayı seçilen renktir. Her denemede üst taraf iki renk kullanır ve listesi bu iki renk olan alt köşe renksiz kalır.
:::

Demek ki $\chi(K_{3,3}) = 2$ olduğu hâlde $\operatorname{ch}(K_{3,3}) \ge 3$'tür. Aslında $\operatorname{ch}(K_{3,3}) = 3$'tür (@exr:lcol-k33). Aynı fikir daha büyük listelerle de işler.

::: theorem thm:lcol-bipartite-not-choosable (Seçim sayısı büyük olan iki parçalı çizgeler)
$k \ge 2$ ve $m = \binom{2k-1}{k}$ olsun. O zaman $K_{m,m}$ tam iki parçalı çizgesi $k$-seçilebilir değildir.
:::

::: proof
$S = \{1, \dots, 2k - 1\}$ olsun. $S$ kümesinin boyutu $k$ olan tam olarak $m$ alt kümesi vardır. Bu $m$ alt kümeyi, her köşeye bir alt küme olacak şekilde $X$ tarafının $m$ köşesine liste olarak verin ve aynısını $Y$ tarafında yapın. $c$ bir $L$-boyaması olsun. $A$, $c$'nin $X$ üzerinde kullandığı renklerin kümesi, $B$ de $Y$ üzerinde kullandığı renklerin kümesi olsun.

$|A| \le k - 1$ olsun. O zaman $S \setminus A$ en az $k$ eleman içerir, dolayısıyla boyutu $k$ olan bir alt küme içerir. Bu alt küme bir $x \in X$ köşesinin listesidir ve bu durumda $c(x) \notin A$ olur; bu olanaksızdır. Demek ki $|A| \ge k$ ve aynı biçimde $|B| \ge k$. $X$'in her köşesi $Y$'nin her köşesiyle komşudur, bu yüzden $A$ ve $B$, $S$'nin ayrık alt kümeleridir. O zaman $|S| \ge |A| + |B| \ge 2k$ olur ve bu $|S| = 2k - 1$ ile çelişir.
:::

::: lean thm:lcol-bipartite-not-choosable
:::

$k = 2$ için teorem $m = 3$ verir ve listeler @fig:lcol-opening içindeki listelerdir. Bütün $K_{m,m}$ çizgelerinin kromatik sayısı 2'dir. Yani $\operatorname{ch}(G) - \chi(G)$ farkı, iki parçalı çizgeler için bile istediğimiz kadar büyük olabilir.

$m$ boyutu $k$ ile hızla büyür. D4 Olasılıksal Yöntem, rastgele boyamalarla $\operatorname{ch}(K_{n,n})$ değerinin $\log_2 n$ gibi büyüdüğünü gösterir; yani boyutu yaklaşık $\log_2 n$ olan listeler $K_{n,n}$ için her zaman yeter [@erdos1979]. Bu büyüme yavaştır ama bir sınırı yoktur.

## Kötü listelerin aranması

Küçük bir çizge için bir program $k$-seçilebilirliği test edebilir. Boyutu $k$ olan listeleri $1, \dots, kn$ renklerinden test etmek yeterlidir, çünkü boyutu $k$ olan $n$ liste toplamda en çok $kn$ renk içerir ve renklerin adları değiştirilebilir. Program, her liste seçimi için geri izlemeyle bir $L$-boyaması arar. `examples/D3/listcolor` içinde `BadLists` fonksiyonu hiçbir boyamaya izin vermeyen listeleri ya da `nil` döndürür ve `ListColor` aramayı yapar. Daha büyük çizgeler için program $p < kn$ renkli bir palet kullanır. Böyle bir test kötü listeleri bulabilir ama böyle listelerin olmadığını ispatlayamaz.

::: pitfall pit:lcol-same-lists (Hepsi birbirine eşit listeler)
Bir çizgenin $k$-seçilebilir olmadığını göstermek için listeler farklı olmalıdır. Boyutu $k$ olan eşit listelerle bir $L$-boyaması bir $k$-boyamadır. İki parçalı bir çizgede iki renkli eşit listeler her zaman işe yarar ve @fig:lcol-opening içindeki listeler yalnızca farklı oldukları için işe yarar.
:::

::: check chk:lcol-lists
1. $\operatorname{ch}(K_n) = n$ ve $\operatorname{ch}(C_{2m+1}) = 3$ olduğunu gösterin.
2. Bir çizgenin ancak ve ancak hiç ayrıtı yoksa 1-seçilebilir olduğunu gösterin.
3. $G$ çizgesinin derecesi $k$'den küçük bir $v$ köşesi var. $G$'nin ancak ve ancak $G - v$ $k$-seçilebilir ise $k$-seçilebilir olduğunu gösterin.
:::
