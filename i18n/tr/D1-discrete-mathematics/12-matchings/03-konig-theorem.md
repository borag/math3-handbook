---
title: Kőnig teoremi
source: content/D1-discrete-mathematics/12-matchings/03-konig-theorem.md
source_hash: "ee03331e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İki parçalı çizgelerde eşlemeler ve örtüler

@sec:matchings-covers kısmında her çizge için $\nu(G) \le \beta(G)$ olduğunu ve uzunluğu tek sayı olan döngülerde iki sayının farklı olduğunu görmüştük. İki parçalı çizgelerde bu iki sayı eşittir. Kőnig bunu 1931'de ispatladı [@konig1931]. Egerváry de aynı yıl ağırlıklı bir biçimini verdi [@egervary1931].

::: theorem thm:konig (Kőnig teoremi)
İki parçalı bir $G$ çizgesinde bir eşlemenin büyüklüğünün en büyük değeri, bir köşe örtüsünün büyüklüğünün en küçük değerine eşittir: $\nu(G) = \beta(G)$.
:::

::: lean thm:konig
:::

@fig:konig-cover içindeki resim, @fig:matching içindeki çizge için her iki nesneyi de gösteriyor. Aşağıdaki ispat teoremi @thm:hall üzerinden türetir. $X$ ve $Y$, $G$'nin tarafları olsun ve şunu tanımlayalım:
$$ d = \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) , $$
yani $d$, bir kümenin en büyük [eksiklik]{.idx} değeridir. Boş küme $0$ verir, yani $d \ge 0$ olur ve Hall koşulu tam olarak $d = 0$ demektir.

::: figure fig:konig-cover {fig=d1-konig-cover width=0.75}
Solda: @fig:matching içindeki çizgede dört ayrıtlı bir eşleme. Sağda: dört köşeli $\{x_1, x_3, y_1, y_3\}$ köşe örtüsü. @prop:match-weak-duality gereğince her biri, öbürünün en iyi olduğunu ispatlar.
:::

::: proof
Önce $\lvert X \rvert - d$ köşeli bir köşe örtüsü bulalım. $S_0 \subseteq X$, $\lvert S_0 \rvert - \lvert N(S_0) \rvert = d$ olan bir küme olsun ve $C = (X \setminus S_0) \cup N(S_0)$ alalım. $x \in S_0$ olan bir $xy$ ayrıtında $y \in N(S_0)$ olur. $x \notin S_0$ olan bir ayrıtta ise $x \in C$ olur. Yani $C$ bir köşe örtüsüdür ve $\lvert C \rvert = \lvert X \rvert - \lvert S_0 \rvert + \lvert N(S_0) \rvert = \lvert X \rvert - d$ olur.

Şimdi $\lvert X \rvert - d$ ayrıtlı bir eşleme bulalım. $Y$'ye $d$ tane yeni köşe ekleyelim. Her yeni köşe $X$'in bütün köşelerine komşu olsun. Yeni çizge $G'$ olsun. $d$'nin seçimine göre boş olmayan bir $S \subseteq X$ kümesinin $G'$ içinde $\lvert N(S) \rvert + d \ge \lvert S \rvert$ komşusu vardır. Bu yüzden @thm:hall gereğince $G'$ içinde $X$'i örten bir eşleme vardır. Bu eşlemenin en fazla $d$ ayrıtı yeni köşelerde biter. Öbür ayrıtlar, yani en az $\lvert X \rvert - d$ tanesi, $G$ içinde bir eşleme oluşturur.

Böylece $\beta(G) \le \lvert X \rvert - d \le \nu(G)$ olur. @prop:match-weak-duality ile gelen $\nu(G) \le \beta(G)$ eşitsizliğiyle birlikte üç sayının hepsi eşittir.
:::

İspat, en büyük eşlemenin büyüklüğü için Hall teoreminin [eksiklik biçimi]{.idx} denen şu formülü verir:
$$ \nu(G) = \lvert X \rvert - \max_{S \subseteq X} \bigl( \lvert S \rvert - \lvert N(S) \rvert \bigr) . $$ {#eq:match-defect}
@fig:hall-violator içindeki resimde $S = \{x_2, x_4, x_5\}$ kümesinin eksikliği $3 - 2 = 1$'dir, yani $\nu(G) = 5 - 1 = 4$ olur. İspattaki örtü $(X \setminus S) \cup N(S) = \{x_1, x_3, y_1, y_3\}$ kümesidir ve bu, @fig:konig-cover içindeki örtüdür.

## Bir tablodaki sıralar

Kőnig teoremi sıfır ve birlerden oluşan tablolar için ifade etti. İki parçalı bir çizgeyi şöyle bir tablo olarak yazın: $X$'in her köşesi için bir satır, $Y$'nin her köşesi için bir sütun olsun. $xy$ bir ayrıt ise $(x, y)$ hücresine 1 yazın. Bir eşleme, hiçbir ikisi aynı satırda ya da aynı sütunda olmayan birlerden oluşan bir kümedir. Bir köşe örtüsü ise birlikte bütün birleri içeren satır ve sütunlardan oluşan bir kümedir; satır ve sütunlara sıra denir.

::: example ex:match-lines (Birler ve sıralar)
@fig:matching içindeki çizge şu tabloyu verir:
$$ \begin{bmatrix} 1 & 1 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 & 1 \\ 1 & 0 & 0 & 0 & 0 \\ 1 & 0 & 1 & 0 & 0 \end{bmatrix} . $$
$(1, 2)$, $(2, 3)$, $(3, 4)$ ve $(4, 1)$ hücrelerindeki birler farklı satırlarda ve farklı sütunlardadır. 1. ve 3. satırlar ile 1. ve 3. sütunlar bütün birleri içerir. Dört sıra yettiği için @thm:konig gereğince farklı satırlarda ve farklı sütunlarda duran beş bir yoktur.
:::

Teorem şunu söyler: hiçbir ikisi aynı sırada olmayan birlerin en büyük sayısı, bütün birleri içeren sıraların en küçük sayısına eşittir. Bu, en büyük bir paketlemenin en küçük bir örtüye eşit olduğu birçok teoremin ilkidir. Bir başkası, sonraki bir ciltte yer alan, ağlarda akışlar ve kesimler hakkındaki teoremdir.

::: pitfall pit:match-konig-bipartite (Kőnig iki parçalı bir çizge ister)
$K_3$ üçgeninde bir eşlemenin yalnız bir ayrıtı vardır ama bir köşe örtüsü için iki köşe gerekir. Üçgenin $X$ ve $Y$ tarafları olmadığı için yukarıdaki ispat bozulur. İki parçalı olmayan çizgeler için @sec:tutte-theorem farklı bir koşul verir.
:::

::: check chk:match-konig
1. $\nu(K_{m,n})$ değerini ve aynı büyüklükte bir köşe örtüsünü bulun.
2. $P_6$ yol çizgesinin bir en büyük eşlemesini ve bir en küçük köşe örtüsünü bulun.
3. Küp çizgesi $Q_3$ iki parçalı ve 3-düzenlidir. $\nu(Q_3)$ ve $\beta(Q_3)$ değerlerini bulun.
:::
