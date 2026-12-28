---
title: Bir matrisin çizgesi
source: content/C3-numerical-linear-algebra/08-sparse-direct/03-spm-graph.md
source_hash: "8b32bded"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bundan sonra $A$, $n$ mertebeli simetrik pozitif tanımlı bir matristir ve $A = LL^{\mathsf T}$ olur (@thm:cholesky). Yeniden sıralanmış $PAP^{\mathsf T}$ matrisi de simetrik pozitif tanımlıdır. Bu yüzden sırayı yalnızca seyreklik için seçebiliriz. Bu seçimin aracı bir çizgedir.

::: definition def:spm-matrix-graph (Matrisin çizgesi)
$A$, seyreklik deseni simetrik olan $n \times n$ boyutlu bir matris olsun. Köşeleri $1, \dots, n$ olan ve $a_{ij} \ne 0$ olan her $i \ne j$ ikilisi için bir $\{i, j\}$ ayrıtı bulunan $G(A)$ çizgesine $A$ matrisinin çizgesi, kısaca **matrisin çizgesi** (graph of a matrix) denir.
:::

::: lean def:spm-matrix-graph
:::

$G(A)$ çizgesinin komşuluk matrisinde (@def:adjacency-matrix), $A$ matrisinin köşegen dışında sıfır olmayan her elemanının yerinde 1 vardır. Yeniden sıralama köşelere yeni numaralar verir ve çizgeyi korur. Yani bilinmeyenlerin bir sırası, köşelerin bir numaralandırmasıdır. 5 noktalı matrisin çizgesi ızgaranın kendisidir ve matris, çizge Laplasyeni (@def:graph-laplacian) artı negatif olmayan bir köşegendir. @fig:spm-graph içindeki resim daha küçük bir örnek gösterir.

::: figure fig:spm-graph {fig=c3-spm-graph width=0.85}
(a) 26 sıfır olmayan elemanı olan, 8 mertebeli simetrik bir matrisin deseni: köşegen, ona komşu elemanlar, $(1, 8)$ ve $(8, 1)$ köşeleri ve $(1, 5)$, $(5, 1)$ ikilisi. (b) Çizgesi: $1, 2, \dots, 8$ döngüsü ve $\{1, 5\}$ kirişi. Her köşenin komşu sayısı, satırındaki köşegen dışı sıfır olmayan elemanların sayısına eşittir.
:::

## Yok etme çizgeleri

C1'den yok etmenin bir adımının desene ne yaptığını hatırlayın (@prop:dls-graph-elimination). Yeni kalan matrisin çizgesi, eski çizgeden $j$ köşesi çıkarılıp $j$'nin bütün komşularının ikişer ikişer birleştirilmesiyle elde edilir. Yeni ayrıtlar dolgudur (@def:dls-fill-in).

Öyleyse $G_0 = G(A)$ olsun. $j = 1, \dots, n$ için, $j + 1, \dots, n$ köşeleri üzerindeki $G_j$ yok etme çizgesi, $G_{j-1}$ çizgesinden $j$'nin çıkarılması ve komşularının birleştirilmesiyle elde edilir. $L$ matrisinin $j$ sütununun köşegen altındaki sıfır olmayan elemanları, $j$'nin $G_{j-1}$ içindeki komşularının satırlarındadır.

Bir eleman tam sadeleşmeyle de 0 olabilir ve desen bunu önceden kestiremez. Bu yüzden programlar $L$ matrisinin yapısıyla çalışır: köşegen ve $\{i, j\}$, $G_{j-1}$ çizgesinin bir ayrıtı olacak biçimdeki $(i, j)$ elemanları. Bu bölümde “$l_{ij} \ne 0$”, $(i, j)$ elemanının yapıda olduğu anlamına gelir.

Örnek: @fig:spm-elimination içindeki resim, @fig:spm-graph içindeki çizge için ilk üç adımı gösterir. İlk adım $\{2, 5\}$, $\{2, 8\}$ ve $\{5, 8\}$ dolgu ayrıtlarını oluşturur. 4. adımda 4 köşesinin 5 ve 8 komşuları zaten birleşiktir. 5. adımda 6 ve 8 komşuları birleşik değildir ve $\{6, 8\}$ son dolgudur. Böylece $L$ matrisinde, $A$ matrisinin alt üçgenindeki 17 eleman ve 7 dolgu elemanı, yani toplam 24 eleman vardır.

::: figure fig:spm-elimination {fig=c3-spm-elimination width=0.95}
@fig:spm-graph içindeki çizgenin yok etme çizgeleri. (a) 1 köşesi çıkarıldıktan sonra (içi boş), komşuları 2, 5 ve 8 ikişer ikişer birleştirilir: üç dolgu ayrıtı (kesikli). (b) 2 köşesinin komşuları 3, 5 ve 8 idi, bu da $\{3, 5\}$ ve $\{3, 8\}$ ayrıtlarını ekler. (c) 3 köşesi $\{4, 8\}$ ayrıtını ekler. Yedinci dolgu elemanı $(8, 6)$, 5 köşesindeki adımdan gelir.
:::

## Dolgu yolu teoremi

Rose, Tarjan ve Lueker'in bir teoremi, $L$ matrisinin yapısını doğrudan $A$ matrisinin çizgesinden okur [@rose1976].

::: lemma lem:spm-elimination-path (Yok etme çizgelerinin ayrıtları) {lean="none: the elimination graphs G_k are defined in the text by the steps of symbolic elimination, which Mathlib does not model"}
$0 \le k < u, w$ olsun. O zaman $\{u, w\}$, ancak ve ancak $G(A)$ çizgesinde $u$'dan $w$'ya, bütün iç köşeleri en çok $k$ olan bir yol varsa $G_k$ çizgesinin bir ayrıtıdır.
:::

::: proof
$k$ üzerinden tümevarım. $k = 0$ için yolun iç köşesi yoktur, yani yol $G_0$ çizgesinin bir ayrıtıdır.

$k \ge 1$ olsun ve $u, w > k$ olsun. $\{u, w\}$ ayrıtının $G_k$ içinde olduğunu varsayalım. Bu ayrıt $G_{k-1}$ içindeyse, tümevarım varsayımı yolu verir. Değilse $u$ ve $w$, $G_{k-1}$ içinde $k$'nın komşularıydı. Varsayım, iç köşeleri en çok $k - 1$ olan, $u$'dan $k$'ya bir yol ve $k$'dan $w$'ya bir yol verir. Bunları birleştirin ve varsa döngüleri kesip atın. Sonuç, iç köşeleri en çok $k$ olan, $u$'dan $w$'ya bir yoldur.

Tersine, iç köşeleri en çok $k$ olan, $u$'dan $w$'ya bir yol alalım. $k$ bu yolun üzerinde değilse, varsayıma göre $\{u, w\}$, $G_{k-1}$ içinde bir ayrıttır ve $k$'nın çıkarılması onu korur. $k$ yolun üzerindeyse, $k$ yolu iç köşeleri en çok $k - 1$ olan iki yola böler. Böylece $\{u, k\}$ ve $\{k, w\}$, $G_{k-1}$ içinde ayrıttır ve $k$ adımı $u$ ile $w$'yu birleştirir.
:::

::: theorem thm:spm-fill-path (Dolgu yolu teoremi) {lean="none: the statement assumes that no cancellation occurs, a structural assumption that the text leaves informal, and Mathlib has no symbolic Cholesky factorization"}
$i > j$ olsun. O zaman ancak ve ancak $G(A)$ çizgesinde $i$'den $j$'ye, bütün iç köşeleri $j$'den küçük olan bir yol varsa $l_{ij} \ne 0$ olur.
:::

::: proof
Tanım gereği $l_{ij} \ne 0$, $\{i, j\}$ ayrıtının $G_{j-1}$ içinde olması demektir. $k = j - 1$ alıp @lem:spm-elimination-path sonucunu uygulayın.
:::

Böyle bir yola dolgu yolu diyoruz. $G(A)$ çizgesinin bir ayrıtı da bir dolgu yoludur, bu yüzden $A$ matrisinin her sıfır olmayan elemanı $L$ matrisinde de sıfır olmayan kalır. @fig:spm-fill-path içindeki resim bir örnek gösterir.

::: figure fig:spm-fill-path {fig=c3-spm-fill-path width=0.85}
(a) @fig:spm-graph içindeki çizgede $8, 1, 2, 3, 4$ yolunun (vurgulu) iç köşeleri 1, 2 ve 3'tür ve hepsi 4'ten küçüktür. Bu yüzden $a_{84} = 0$ olsa da $l_{84} \ne 0$ olur. (b) $L$ matrisinin yapısı: $A$ matrisinin elemanları siyah, 7 dolgu elemanı renkli gösterilmiştir. $(8, 4)$ elemanı çerçevelidir. 7 ile 5'i 5'ten küçük köşelerden geçerek birleştiren bir yol yoktur ve $l_{75} = 0$ olur.
:::

## Seyrek ayrışımın maliyeti

$c_j$, köşegen dahil, $L$ matrisinin $j$ sütunundaki sıfır olmayan elemanların sayısı olsun. $j$ adımı bir karekök, $c_j - 1$ bölme ve her biri iki flop tutan $(c_j - 1)c_j/2$ elemanlık bir güncelleme ister. Toplam

$$1 + (c_j - 1) + (c_j - 1)c_j = c_j^{2}$$

flop eder ve ayrışımın maliyeti $W = \sum_j c_j^{2}$ flop olur. Bu, yoğun bir matris için yaklaşık $n^{3}/3$'tür.

::: proposition prop:spm-band-grid (Izgaranın bant sırası) {lean="none: the count rests on the fill path theorem, thm:spm-fill-path, which is also not stated, and on a count of paths in the grid"}
$A$, doğal sırada $k \times k$ ızgaranın 5 noktalı matrisi olsun, $k \ge 2$ ve $n = k^{2}$ olsun. $i > j$ için, ancak ve ancak $i - j \le k$ ise ve ikili, ızgaranın ilk satırında aralarındaki uzaklık en az 2 olan iki nokta değilse $l_{ij} \ne 0$ olur. Böylece şu sonuç çıkar:

$$\operatorname{nnz}(L) = k^{3} + k - 1,$$ {#eq:spm-band-count}

Ayrıca $W$ işi $(k^{2} - 1)^{2} < W \le k^{2}(k + 1)^{2}$ koşulunu sağlar.
:::

::: proof
$j$, $(r, c)$ noktası olsun. $i - j > k$ ise @prop:dls-band-lu gereğince $l_{ij} = 0$ olur. $1 \le d = i - j \le k$ olsun. $i$, $r + 1$ satırındaysa, $j$'den $r$ satırı boyunca sola ve aşağı $i$'ye giden yol bir dolgu yoludur. $i$, $r \ge 2$ satırındaysa, $j$'den yukarı, $r - 1$ satırı boyunca ve aşağı $i$'ye giden yol bir dolgu yoludur. $i$ birinci satırdaysa, komşuları $i - 1$, $i + 1$ ve $i + k$, $j$'den küçük değildir. Bu yüzden yalnızca $d = 1$ bir dolgu yolu verir.

Bant $\sum_{d=1}^{k} (n - d) = k^{3} - k(k + 1)/2$ ikili içerir ve ilk satırda $(k - 1)(k - 2)/2$ dışlanan ikili vardır. $k^{2}$ köşegen elemanıyla birlikte bu $k^{3} + k - 1$ verir. Her $c_j \le k + 1$ olur ve $2, \dots, k - 1$ satırlarının $(k - 1)^{2}$ sütununda ve birinci satırın son noktasında $c_j = k + 1$ olur.
:::

Böylece bant neredeyse tamamen dolar: yaklaşık $n^{3/2}$ sayı ve $n^{2}$ flop. $k = 100$ için çarpanın 1 000 099 sıfır olmayan elemanı vardır ve iş 100 666 897 flop tutar.

::: check chk:spm-graph
1. 5 mertebeli üç köşegenli matrisin çizgesini çizin. Hangi dolgu yolları vardır?
2. @fig:spm-graph içindeki resimde $l_{83} \ne 0$ olduğunu gösteren bir dolgu yolu bulun.
3. @fig:spm-fill-path içindeki resimde $l_{64} \ne 0$ mıdır? Bir dolgu yolu bulun ya da böyle bir yolun olmadığını gösterin.
:::
