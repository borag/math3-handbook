---
title: Alıştırmalar
source: content/D1-discrete-mathematics/09-graphs/exercises.md
source_hash: "7429a80b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:graph-degrees {level=1}
Bir çizgenin köşeleri $a, b, c, d, e, f$ ve ayrıtları $ab$, $ac$, $bc$, $bd$, $cd$, $de$, $ef$'dir.

1. Her köşenin derecesini, derece dizisini, $\delta(G)$ ve $\Delta(G)$ değerlerini bulun.
2. @thm:handshake teoremini bu çizge için kontrol edin.
3. Hangi köşelerin derecesi tek sayıdır? Bu köşelerin sayısının çift sayı olduğunu kontrol edin.
:::

::: exercise exr:graph-complement-count {level=1}
Bir $G$ çizgesinin 8 köşesi ve 11 ayrıtı vardır, derece dizisi de $(4, 4, 3, 3, 3, 2, 2, 1)$'dir.

1. $\overline{G}$ çizgesinin kaç ayrıtı vardır?
2. $\overline{G}$ çizgesinin derece dizisi nedir?
3. $G$, $\overline{G}$ ile izomorf olabilir mi?
:::

::: exercise exr:graph-special-counts {level=1}
Şu çizgelerin her biri için köşe sayısını, ayrıt sayısını ve her köşenin derecesini yazın: $K_n$, $P_n$, $C_n$, $K_{p,q}$, $Q_d$ ve Petersen çizgesi. Hangileri düzenlidir?
:::

::: exercise exr:graph-iso-small {level=1}
Her ikili için çizgelerin izomorf olup olmadığına karar verin. Bir izomorfizma ya da farklı olan bir değişmez verin.

1. $C_4$ ve $K_{1,3}$.
2. $C_4$ ve $K_{2,2}$.
3. $C_6$ ve her birinin kendi üç köşesi olan, ayrık iki üçgen.
4. Bir ayrıtı çıkarılmış $K_4$ ve bir köşegeni olan $C_4$.
:::

::: exercise exr:graph-adjacency-matrix {level=1}
1. $K_{1,3}$ çizgesinin komşuluk listelerini ve komşuluk tablosunu, merkezi 1 numaralı köşe alarak yazın.
2. $\{1, 2, 3, 4, 5\}$ kümesi üzerindeki bir çizgenin komşuluk tablosunun satırları $01001$, $10100$, $01010$, $00101$, $10010$'dur. Çizgeyi çizin ve adını söyleyin.
:::

::: exercise exr:graph-no-3331 {level=2}
1. Derece dizisi $(3, 3, 3, 1)$ olan hiçbir çizge olmadığını gösterin.
2. Derece dizisi $(5, 5, 4, 3, 2, 1)$ olan hiçbir çizge olmadığını gösterin.
3. Dereceleri $3, 3, 3, 1$ olan bir çoklu çizge var mıdır?
:::

::: exercise exr:graph-labelled-count {level=2}
1. $\{1, \dots, n\}$ köşe kümesi üzerinde tam olarak $m$ ayrıtı olan kaç çizge vardır?
2. Madde 1'i kullanarak @prop:graph-count-labelled önermesinin ikinci bir ispatını verin.
3. $\{1, \dots, 5\}$ üzerinde tam olarak 5 ayrıtı olan kaç çizge vardır? Bunların kaçı $C_5$ döngü çizgesidir?
:::

::: exercise exr:graph-same-degree {level=2}
$G$, $n \ge 2$ köşeli bir çizge olsun.

1. $G$'nin dereceleri aynı olan iki köşesi bulunduğunu gösterin. (İpucu: dereceler $\{0, \dots, n - 1\}$ kümesindedir, ama 0 ve $n - 1$ birlikte bulunamaz.)
2. Her $n \ge 2$ için, tam olarak iki köşesinin derecesi aynı olan bir çizge bulun.
:::

::: exercise exr:graph-bipartite-edges {level=2}
1. $n$ köşeli iki parçalı bir çizgenin en çok $n^2 / 4$ ayrıtı olduğunu gösterin.
2. Eşitlik hangi çizgeler için sağlanır?
:::

::: exercise exr:graph-regular-exists {level=2}
$0 \le r \le n - 1$ olsun. $n$ köşeli bir $r$-düzenli çizgenin ancak ve ancak $nr$ çiftse var olduğunu gösterin. (İpucu: köşeleri bir çemberin üzerine yerleştirin ve her köşeyi en yakın köşelere bağlayın.)
:::

::: exercise exr:graph-petersen {level=2}
@def:graph-petersen tanımını kullanın.

1. Petersen çizgesinin 10 köşesi ve 15 ayrıtı olduğunu ve 3-düzenli olduğunu gösterin.
2. Çizgede üçgen olmadığını gösterin.
3. Komşu olmayan herhangi iki köşenin tek bir ortak komşusu olduğunu gösterin. Buradan çizgenin alt çizge olarak $C_4$ döngüsü içermediği sonucunu çıkarın.
:::

::: exercise exr:graph-triangle-six {level=3}
$G$, 6 köşeli bir çizge olsun.

1. $G$ ya da $\overline{G}$ çizgesinin bir üçgen içerdiğini gösterin. (İpucu: bir $v$ köşesinin $G$ ve $\overline{G}$ içinde birlikte 5 komşusu vardır, bu yüzden birinde en az 3 komşusu vardır.)
2. 5 köşeli öyle bir çizge verin ki ne kendisi ne de tümleyeni üçgen içersin.
:::

::: exercise exr:graph-self-complementary {level=3}
$G \cong \overline{G}$ olduğunda $G$ çizgesine kendi tümleyenine izomorf denir.

1. $n$ köşeli, kendi tümleyenine izomorf bir çizgenin $n(n-1)/4$ ayrıtı olduğunu gösterin ve buradan $n \equiv 0$ ya da $1 \pmod 4$ olduğunu çıkarın.
2. 4 köşeli ve 5 köşeli, kendi tümleyenine izomorf birer çizge bulun.
3. 8 köşeli, kendi tümleyenine izomorf bir çizge bulun. (İpucu: $P_4$'ün her köşesini iki köşeyle değiştirin.)
:::

::: exercise exr:graph-hypercube {level=3}
$d \ge 1$ olsun.

1. $Q_d$'nin iki parçalı olduğunu gösterin; çift sayıda 1 içeren kelimeler bir tarafta yer alır.
2. $Q_d$'nin farklı iki köşesinin 0 ya da 2 ortak komşusu olduğunu gösterin.
3. $Q_d$ içindeki $C_4$ döngülerini sayın.
:::

::: exercise exr:graph-unlabelled-four {level=3}
1. İzomorfizma farkıyla 4 köşeli 11 çizgeyi, ayrıt sayısına göre sıralayarak çizin.
2. Her çizgeyi tümleyeniyle eşleyin. Hangileri kendi tümleyenine izomorftur?
3. 11 çizgenin her biri için, $\{1, 2, 3, 4\}$ üzerinde kendi sınıfındaki etiketli çizgeleri sayın ve sayıların toplamının $2^6$ ettiğini kontrol edin.
:::

::: exercise exr:graph-havel-hakimi-compute {level=3 compute=true}
Tam sayıların $d_1 \ge \dots \ge d_n \ge 0$ listesi, her $d_i \le n - 1$ olduğunda aday bir derece dizisidir.

1. $n = 1, \dots, 9$ için çizgesel adayları saymak üzere `examples/D1/havelhakimi` içindeki `IsGraphic` fonksiyonunu kullanın.
2. Toplamı çift olan adayları sayın. $n = 9$ için bunların ne kadarı çizgeseldir?
3. $n \le 4$ için sayılarınızı, @exr:graph-unlabelled-four alıştırmasındaki 11 çizgeyle elle kontrol edin.
:::

::: exercise exr:graph-erdos-gallai {level=4}
$d_1 \ge d_2 \ge \dots \ge d_n \ge 0$, toplamı çift olan tam sayılar olsun. Erdős ve Gallai 1960'ta, listenin ancak ve ancak her $k = 1, \dots, n$ için şu eşitsizlik sağlanıyorsa çizgesel olduğunu gösterdi:
$$ \sum_{i=1}^{k} d_i \le k(k-1) + \sum_{i=k+1}^{n} \min(d_i, k) . $$

1. Koşulun gerekli olduğunu gösterin. (İpucu: ilk $k$ köşedeki ayrıt uçlarını sayın; küme içindeki bir ayrıt 2, bir $i > k$ köşesine giden bir ayrıt 1 verir.)
2. Koşulun $(3, 3, 3, 3)$ için sağlandığını ve $(4, 4, 4, 1, 1)$ için sağlanmadığını gösterin ve koşulun bozulduğu ilk $k$ değerini bulun.
3. Koşulun yeterli olduğunu ispatlayın. (İpucu: toplam üzerinden tümevarım kullanın. $d_n$'den ve $d_n$'den önceki, $d_1$'e eşit olan son terimden 1 çıkarın ve yeni listenin koşulu yeniden sağladığını gösterin [@choudum1986].)
:::
