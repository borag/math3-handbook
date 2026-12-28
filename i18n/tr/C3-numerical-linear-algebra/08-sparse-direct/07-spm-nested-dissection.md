---
title: İç içe bölme
source: content/C3-numerical-linear-algebra/08-sparse-direct/07-spm-nested-dissection.md
source_hash: "769d345f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İç içe bölme, çizgeyi küçük bir köşe kümesiyle iki parçaya keser, bu kümeyi en son numaralar ve aynı işlemi her parçaya uygular. Izgarada işlem sayısı olabilecek en iyi sayıdır.

## Ayırıcılar

::: definition def:spm-separator (Köşe ayırıcı)
$G$, köşe kümesi $V$ olan bir çizge olsun. $V \setminus S$ kümesi, aralarında hiç ayrıt olmayan iki ayrık $V_1$ ve $V_2$ kümesinin birleşimi olacak biçimdeki bir $S \subseteq V$ kümesine $G$'nin bir **köşe ayırıcı**sı (vertex separator) denir.
:::

::: lean def:spm-separator
:::

$k \times k$ ızgaranın orta sütunu, $k$ köşeli bir ayırıcıdır ve neredeyse $k^{2}/2$ köşeli iki parça bırakır.

Önce $V_1$'i, sonra $V_2$'yi, sonra $S$'yi numaralayın. Matris ve çarpanı o zaman şu blok biçimlerini alır:

$$A = \begin{pmatrix} A_{11} & 0 & A_{13} \\ 0 & A_{22} & A_{23} \\ A_{31} & A_{32} & A_{33} \end{pmatrix}, \qquad L = \begin{pmatrix} L_{11} & 0 & 0 \\ 0 & L_{22} & 0 \\ L_{31} & L_{32} & L_{33} \end{pmatrix}.$$ {#eq:spm-separator-blocks}

$i \in V_2$ ve $j \in V_1$ için, $i$'den $j$'ye giden her yol $S$'den geçer, bu yüzden $l_{ij} = 0$ olur. $L_{11}$ ve $L_{22}$ blokları $A_{11}$ ve $A_{22}$'nin çarpanlarıdır ve aynı anda hesaplanabilir. Yalnızca $L_{33}$ yoğundur ve $S$ küçükse o da küçüktür.

::: definition def:spm-nested-dissection (İç içe bölme)
Bir çizgeyi aşağıdaki gibi sıralayan yönteme **iç içe bölme** (nested dissection) denir. $V_1$ ve $V_2$ parçalarıyla bir $S$ ayırıcısı bulun. Önce $V_1$'i, sonra $V_2$'yi iç içe bölmeyle sıralayın ve $S$'nin köşelerine son numaraları verin. Hiç ayrıtı olmayan bir çizge herhangi bir biçimde sıralanır.
:::

::: lean def:spm-nested-dissection
:::

Yöntemi 1973'te A. George tanıttı [@george1973]. Bizim kuralımız, ızgaranın bir dikdörtgenini, yüksekliği kadar ya da daha geniş ise orta sütunundan, değilse orta satırından keser.

::: algorithm alg:spm-nested-dissection (Bir ızgaranın iç içe bölmesi)
1. ND($R$ dikdörtgeni) yordamı
2. | $R$ boşsa dönün
3. | $R$ en az yüksekliği kadar genişse $S \leftarrow$ $R$'nin orta sütunu; değilse $S \leftarrow$ orta satırı
4. | ND($R$'nin $S$'den önceki kısmı), ND($R$'nin $S$'den sonraki kısmı)
5. | sonraki numaraları $S$'nin köşelerine verin
6. ND(bütün $k \times k$ ızgara)
:::

@fig:spm-nd-grid içindeki resim, $15 \times 15$ boyutlu ızgarada ilk üç düzeyi gösterir.

::: figure fig:spm-nd-grid {fig=c3-spm-nd-grid width=0.8}
$15 \times 15$ ızgarada iç içe bölmenin ilk üç düzeydeki ayırıcıları. Düzey 1, en son numaralanan 15 noktalık orta sütundur. Düzey 2, iki yarının her biri 7 noktalık orta satırlarıdır. Düzey 3, kenarı 7 olan dört karenin yine 7'şer noktalık orta sütunlarıdır. Bu $15 + 14 + 28 = 57$ nokta, 7 satır ve 3 sütunlu 8 dikdörtgen bırakır ve bunlardan hiçbir ikisi arasında ayrıt yoktur. Sonraki düzeyler onları daha da keser.
:::

$k = 2^{p} - 1$ olsun. Kural, kenarı $m$ olan bir kareyi $m$ satırlı ve $w = (m - 1)/2$ sütunlu iki dikdörtgene, bunları da kenarı $w$ olan karelere keser. Böylece $\ell = 0, \dots, p - 1$ düzeyinde kenarı $2^{p-\ell} - 1$ olan $4^{\ell}$ kare vardır.

## Izgara için sayım

::: lemma lem:spm-nd-boundary (Bir ayırıcının dolgusu) {lean="none: the rectangles of the recursion and their boundary sets are defined by the run of the algorithm on the grid, which Mathlib does not model"}
$R$, özyinelemenin bir dikdörtgeni ve $S$ onun ayırıcısı olsun. $B(R)$, $R$'nin dışında olup $R$'de komşusu bulunan ızgara noktalarının kümesi olsun. $j \in S$ ve $i > j$ için $l_{ij} \ne 0$ ise $i \in S \cup B(R)$ olur.
:::

::: proof
$R$'nin köşeleri ardışık numaralar alır ve $S$'ninkiler en sonda yer alır. $B(R)$'nin her noktası daha büyük bir dikdörtgenin ayırıcısındadır, bu yüzden $R$'nin bütün noktalarından sonra gelir. $j$'den $i$'ye giden bir dolgu yolu alın. Yol $R$'den çıkarsa, $R$'nin dışındaki ilk köşesi $B(R)$'dedir ve $j$'den büyüktür, yani $i$'dir. Aksi hâlde $i \in R$ ve $i > j$ olur, dolayısıyla $i \in S$.
:::

::: theorem thm:spm-nested-dissection-grid (Izgaranın iç içe bölmesi) {lean="none: the bounds come from recurrences over the rectangles of the recursion, built on lem:spm-nd-boundary, which is also not stated"}
$k = 2^{p} - 1$ olsun ve $A$, $k \times k$ ızgaranın @alg:spm-nested-dissection sırasındaki 5 noktalı matrisi olsun. O zaman

$$\operatorname{nnz}(L) < 8 (k + 1)^{2} \log_2 (k + 1) \quad \text{ve} \quad W < 75 (k + 1)^{3}.$$
:::

::: proof
Her köşe, özyinelemenin bir ayırıcısındadır. @lem:spm-nd-boundary gereğince, $s$ köşeli bir ayırıcının $t$. köşesinin sütununda $c_j \le s - t + 1 + \lvert B(R) \rvert$ olur.

Kenarı $m \ge 3$ olan bir $R$ karesi alın ve $w = (m - 1)/2$ olsun. Ayırıcısı $m$ noktalıdır ve $\lvert B(R) \rvert \le 4m$. Bu sütunlar şunu verir:

$$\sum_{t=1}^{m} (m - t + 1 + 4m) = \frac{m(m + 1)}{2} + 4m^{2}.$$

İki dikdörtgenin her birinin $w$ noktalı bir ayırıcısı ve en çok $2m + 2w$ noktalı bir sınırı vardır. Bunlar en çok $\frac{w(w + 1)}{2} + w(2m + 2w)$ verir. $w = (m - 1)/2$ ile, karenin üç ayırıcısı en çok şunu verir:

$$\frac{m(m + 1)}{2} + 4m^{2} + \frac{13m^{2} - 16m + 3}{4} = 7.75\, m^{2} - 3.5\, m + 0.75 < 7.75\, m^{2}.$$

Kenarı 1 olan bir kare, en çok 4 sınır noktası olan tek bir köşedir ve $c_j \le 5 < 7.75$ verir. $\ell$ düzeyinde, kenarı $m_\ell = 2^{p-\ell} - 1 < 2^{p-\ell}$ olan $4^{\ell}$ kare vardır. Dolayısıyla

$$\operatorname{nnz}(L) < \sum_{\ell=0}^{p-1} 4^{\ell} \cdot 7.75 \cdot 4^{p-\ell} = 7.75\, p\, 4^{p} = 7.75 (k + 1)^{2} \log_2 (k + 1).$$

İşlem sayısı için, $b$ sınırlı $s$ noktalı bir ayırıcı $\sum_{t=1}^{s} (s - t + 1 + b)^{2} \le s(s + b)^{2}$ verir. Karenin sütunu için bu en çok $m(5m)^{2} = 25 m^{3}$ eder. Her dikdörtgen için $s = w < m/2$ ve $s + b \le 3w + 2m < 3.5 m$ olur ve bu, $\frac{m}{2} (3.5 m)^{2} = 6.125 m^{3}$'ten azını verir. Böylece bir kare $37.25\, m^{3}$'ten azını, kenarı 1 olan bir kare $25$ verir. O zaman

$$W < \sum_{\ell=0}^{p-1} 4^{\ell} \cdot 37.25 \cdot 8^{p-\ell} = 37.25 \cdot 8^{p} \sum_{\ell=0}^{p-1} 2^{-\ell} < 74.5 \cdot 8^{p} = 74.5 (k + 1)^{3}.$$
:::

Demek ki iç içe bölme $O(n \log n)$ sıfırdan farklı eleman ve $O(n^{3/2})$ flop verir. Bant sırasında bunlar $n^{3/2}$ ve $n^{2}$'dir. Kesin sayımlar, ispattaki sabitlerin cömert olduğunu gösterir:

| $k$ | $\operatorname{nnz}(L)$, iç içe bölme | $\operatorname{nnz}(L)$, doğal sıra | $W$, iç içe bölme |
| --- | --- | --- | --- |
| 3 | 26 | 29 | 82 |
| 7 | 288 | 349 | 1926 |
| 15 | 2272 | 3389 | 29 358 |
| 31 | 14 792 | 29 821 | 349 790 |
| 63 | 85 416 | 250 109 | 3 577 502 |
| 127 | 455 560 | 2 048 509 | 33 262 270 |
| 255 | 2 299 784 | 16 581 629 | 291 440 158 |

$k = 255$ için sayım $4.4 (k + 1)^{2} \log_2 (k + 1)$, işlem sayısı $17.4 (k + 1)^{3}$ eder. Doğal sırada sıfırdan farklı eleman sayısı bunun 7.2 katı, işlem sayısı 14 katından fazladır. @fig:spm-fill-growth içindeki resim iki sayımı çizer.

::: figure fig:spm-fill-growth {fig=c3-spm-fill-growth width=0.85}
$k \times k$ ızgara için $L$'nin sıfırdan farklı elemanları, $k = 3, 7, \dots, 255$, logaritmik ölçeklerde. Doğal sıra tam olarak $k^{3} + k - 1$ verir, eğimi 3 olan bir doğru. İç içe bölme, eğimi 2'ye yakın olarak, kesikli $8 (k + 1)^{2} \log_2 (k + 1)$ sınırının altında kalır. İki sayımın oranı $k = 3$'te 1.1'den $k = 255$'te 7.2'ye büyür.
:::

İşlem sayısında hiçbir sıra bundan iyisini yapamaz.

::: theorem thm:spm-hmr-lower (Hoffman, Martin ve Rose) {lean="none: the proof is a combinatorial argument on the elimination graphs of the grid for every order, which the text only sketches"}
Öyle bir $c > 0$ sabiti vardır ki her $k$ için ve $k \times k$ ızgaranın her sıralaması için, 5 noktalı matrisin Cholesky ayrışımı en az $c k^{3}$ flop tutar.
:::

Bu teoremi ispatlamıyoruz [@hoffmanmartinrose1973]. Herhangi bir yok etmenin bir adımında, yok edilen bölgenin sınırı $k$ mertebesinde noktaya sahiptir. Sınır bir kliktir, bu yüzden bu mertebede yoğun bir blok ayrıştırılmalıdır (@exr:spm-hmr).

@fig:spm-orderings içindeki resim, $30 \times 30$ boyutlu ızgarada dört sırayı karşılaştırır. En küçük derece sıralamasında sıfırdan farklı eleman daha azdır ama ispatlı bir sınır yoktur. İç içe bölme büyük yoğun bloklar ve kısa bir ağaç verir.

::: figure fig:spm-orderings {fig=c3-spm-orderings width=0.95}
$30 \times 30$ ızgara için $L$'nin yapısı, $n = 900$, dört sırada, sıfırdan farklı eleman sayılarıyla: doğal 27 029, ters Cuthill-McKee 19 315, en küçük derece 10 351, iç içe bölme 13 699. $A$'nın alt üçgeninde 2640 sıfırdan farklı eleman vardır. $L$'nin sıfırdan farklı eleman içeren her $3 \times 3$ bloğu bir kare olarak çizilmiştir.
:::

## Süperdüğümler ve çok cepheli yöntem

@fig:spm-etree içindeki (b) sıralamasında $L$'nin 6'dan 9'a kadar sütunları dolu bir alt üçgen oluşturur. **Süperdüğüm** (supernode), köşegen bloğu dolu olan ve bloğun altındaki satırları aynı olan ardışık $L$ sütunlarının kümesidir. Bir program onu tek bir yoğun dizi ve tek bir satır indisi listesi olarak saklar ve üzerinde hızlı yoğun işlemler kullanır.

I. S. Duff ve J. K. Reid'in **çok cepheli yöntem**i (multifrontal method) ağaçta yukarı doğru çalışır [@duffreid1983]. Her $j$ sütunu için, $A$'nın $j$ sütunundan ve çocukların güncelleme matrislerinden $c_j$ mertebesinde yoğun bir cephe matrisi oluşturur. Yoğun yok etmenin bir adımı, $L$'nin $j$ sütununu ve $j$'nin güncelleme matrisini, yani ebeveyn için bir Schur tümleyenini verir.

## Simetrik olmayan matrisler ve eşik pivotlama

Simetrik pozitif tanımlı olmayan bir matris için LU, pivotlama ister. **Eşik pivotlama** (threshold pivoting), kalan matrisin bir $a_{ij}$ adayını şu koşul sağlandığında kabul eder:

$$\lvert a_{ij} \rvert \ge \tau \max_{s} \lvert a_{sj} \rvert$$

$0 < \tau \le 1$ parametresi için, çoğu zaman $\tau = 0.1$. Bu adaylar arasından küçük bir Markowitz çarpımı olanı seçer. Her çarpanın büyüklüğü en çok $1/\tau$'dur, bu yüzden bir adım elemanları en çok $1 + 1/\tau$ çarpanıyla büyütür. $L$ ve $U$'nun yapısı artık değerlere bağlıdır [@davis2006, Bölüm 6].

## D1'de çizgeler, ağaçlar ve ayırıcılar {#sec:spm-link-d1 link=D1}

$G(A)$ [[connected-graph|bağlantılı]] olduğunda (@def:connected), yok etme ağacı D1 anlamında bir [[tree|ağaçtır]] (@def:tree). Bir dolgu yolu, iç köşeleri üzerinde bir koşul bulunan bir [[graph-path|yoldur]] (@def:path). Cuthill-McKee'nin düzeyleri, [[breadth-first-search|genişlik öncelikli aramanın]] (@alg:bfs) düzeyleridir, yani başlangıçtan $t$ uzaklıktaki köşeler (@thm:bfs-distance). Yok etmenin her adımı bir köşenin komşularını bir [[clique|klike]] dönüştürür.

Izgara bir [[planar-graph|düzlemsel çizgedir]] (@def:plane-graph). R. J. Lipton ve R. E. Tarjan, her düzlemsel çizgenin, ızgaradaki gibi yaklaşık $\sqrt{n}$ köşeli ayırıcıları olduğunu gösterdi.

::: proposition prop:spm-planar-separator (Düzlemsel ayırıcı teoremi) {lean="none: the theorem needs planar graphs and an algorithm in linear time, and Mathlib has no planar graphs"}
$n$ köşeli her düzlemsel çizgenin, $\lvert S \rvert \le 2\sqrt{2}\sqrt{n}$ olan ve iki parçasının her biri en çok $2n/3$ köşeli olan bir $S$ köşe ayırıcısı vardır. Böyle bir ayırıcı $O(n)$ işlemle bulunabilir.
:::

Bu teoremi ispatlamıyoruz [@lipton1979]. İspatı bir genişlik öncelikli arama ağacı ve Euler formülünü (@thm:euler-formula) kullanır ve @exr:spm-planar onu özetler. Bununla, iç içe bölme her düzlemsel çizgede $O(n \log n)$ sıfırdan farklı eleman ve $O(n^{3/2})$ flop verir. Üç boyutlu ızgaralarda $O(n^{4/3})$ sıfırdan farklı eleman ve $O(n^{2})$ flop verir (@exr:spm-prove-nd-grid).

::: check chk:spm-nested-dissection
1. @eq:spm-separator-blocks içindeki $L_{11}$ ve $L_{22}$ blokları neden $A_{11}$ ve $A_{22}$'nin Cholesky çarpanlarıdır?
2. $3 \times 3$ ızgarada @alg:spm-nested-dissection önce hangi ayırıcıyı, sonra hangisini seçer?
3. Bir süperdüğümün 20 sütunu ve köşegen bloğunun altında 30 satırı vardır. Kaç sayı saklar?
:::
