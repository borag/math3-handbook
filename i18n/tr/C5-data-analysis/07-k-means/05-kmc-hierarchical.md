---
title: "Hiyerarşik kümeleme"
source: content/C5-data-analysis/07-k-means/05-kmc-hierarchical.md
source_hash: "c090c5f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

k-ortalamalar başlamadan önce $k$ sayısını ister ve $k = 3$ ile $k = 4$ için verdiği cevaplar birbirine uymayabilir. **Hiyerarşik kümeleme** (hierarchical clustering), her $k$ için bir tane olmak üzere, iç içe bir bölüntü ailesi kurar; bu ailede her bölüntü, bir sonraki daha ince bölüntüden iki kümenin birleştirilmesiyle elde edilir. Birleştirici biçimi inceleriz. Bu biçim, her biri bir noktalı $n$ kümeyle başlar ve tek bir küme kalana kadar, $n - 1$ kez, en yakın iki kümeyi birleştirir.

## Bağlantı ölçütleri

En yakın kümeleri birleştirmek için iki kümenin, noktalarının uzaklıklarından kurulan bir $d(A, B)$ benzemezliğine ihtiyacımız var. $a = |A|$ ve $b = |B|$ yazın; $A$ ve $B$'nin noktalarının ortalamaları için $\bar a$ ve $\bar b$ yazın.

::: definition def:kmc-linkage (Bağlantı ölçütleri)
Boş olmayan ayrık iki kümenin $d(A, B)$ benzemezliğini veren kurala **bağlantı ölçütü** (linkage criterion) denir. $e_{il} = \lVert x_i - x_l \rVert$ ile:

1. tek bağlantı: $d(A, B) = \min \{ e_{il} : i \in A, \; l \in B \}$;
2. tam bağlantı: $d(A, B) = \max \{ e_{il} : i \in A, \; l \in B \}$;
3. ortalama bağlantı: $d(A, B) = \frac{1}{ab} \sum_{i \in A} \sum_{l \in B} e_{il}$;
4. Ward bağlantısı: $d(A, B) = W(A \cup B) - W(A) - W(B)$, yani $A$ ile $B$ birleştiğinde küme içi kareler toplamındaki artış.
:::

::: lean def:kmc-linkage
:::

Tek bağlantı en yakın ikiliye bakar, dolayısıyla iki küme, noktalardan oluşan bir zincir onları bağladığında yakındır. Tam bağlantı en uzak ikiliye bakar, dolayısıyla her kümenin çapını küçük tutar. Ortalama bağlantı ikisinin arasındadır. Ward bağlantısı k-ortalamaların amacını alır ve birleşimi $W$'yi en az yükselten iki kümeyi birleştirir. Her birleştirmenin bir yüksekliği vardır: birleştirdiği iki kümenin $d(A, B)$ benzemezliği.

::: proposition prop:kmc-ward (Bir Ward birleştirmesinin maliyeti)
$A$ ve $B$ boş olmayan ayrık kümeler olsun. O zaman
$$ W(A \cup B) - W(A) - W(B) = \frac{a b}{a + b} \, \lVert \bar a - \bar b \rVert^2 . $$ {#eq:kmc-ward}
:::

::: proof
$A \cup B$'nin ortalaması $m = (a \bar a + b \bar b)/(a + b)$'dir. @eq:kmc-mean eşitliğini $c = m$ ile $A$'nın noktalarına ve $B$'nin noktalarına uygulayın ve toplayın:
$$ W(A \cup B) = W(A) + W(B) + a \lVert \bar a - m \rVert^2 + b \lVert \bar b - m \rVert^2 . $$
Burada $\bar a - m = \frac{b}{a + b} (\bar a - \bar b)$ ve $\bar b - m = -\frac{a}{a + b} (\bar a - \bar b)$'dir. Demek ki son iki terim $\frac{a b^2 + b a^2}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$'dir.
:::

::: lean prop:kmc-ward
:::

Demek ki Ward bağlantısı yalnızca büyüklükleri ve ortalamaları ister. İki nokta için $\frac12 e_{il}^2$'dir. Genel olarak $ab/(a + b)$ çarpanı $\frac12 \min(a, b)$ ile $\min(a, b)$ arasındadır, dolayısıyla büyük bir küme birleşmek için, aynı uzaklıktaki küçük bir kümeden daha çok öder. Bütün birleştirmelerin yüksekliklerinin toplamı, bir tek kümenin $W$'sidir; bu, @eq:kmc-total içindeki $T$ toplamıdır.

## Lance-Williams güncellemesi

Bir birleştirmeden sonra program, yeni kümenin öteki her kümeye benzemezliğini ister. Lance ve Williams, yaygın bağlantıların onu üç eski değerden verdiğini buldu [@lance1967].

::: theorem thm:kmc-lance-williams (Lance-Williams güncellemesi)
$A$, $B$ ve $C$, $a$, $b$ ve $c$ noktalı, boş olmayan ayrık kümeler olsun. @def:kmc-linkage içindeki her bağlantı için
$$ d(A \cup B, C) = \alpha_A \, d(A, C) + \alpha_B \, d(B, C) + \beta \, d(A, B) + \gamma \, \lvert d(A, C) - d(B, C) \rvert , $$ {#eq:kmc-lance-williams}
katsayılar şunlardır. Tek bağlantı: $\alpha_A = \alpha_B = \frac12$, $\beta = 0$, $\gamma = -\frac12$. Tam bağlantı: $\alpha_A = \alpha_B = \frac12$, $\beta = 0$, $\gamma = \frac12$. Ortalama bağlantı: $\alpha_A = \frac{a}{a + b}$, $\alpha_B = \frac{b}{a + b}$, $\beta = \gamma = 0$. Ward bağlantısı: $\alpha_A = \frac{a + c}{a + b + c}$, $\alpha_B = \frac{b + c}{a + b + c}$, $\beta = -\frac{c}{a + b + c}$, $\gamma = 0$.
:::

::: proof
Tek bağlantı ve Ward bağlantısı durumlarını ispatlarız; öteki ikisini @exr:kmc-lance-williams ister. $s = d(A, C)$ ve $t = d(B, C)$ yazın.

Tek bağlantı: $A \cup B$ ile $C$ arasındaki ikililer, $A$ ile $C$ arasındaki ikililerle birlikte $B$ ile $C$ arasındaki ikililerdir. Demek ki $d(A \cup B, C) = \min(s, t) = \frac12 s + \frac12 t - \frac12 \lvert s - t \rvert$'dir.

Ward bağlantısı: $m$, $A \cup B$'nin, $\bar c$ de $C$'nin ortalaması olsun. $\bar a$'nın $a$ kopyasını ve $\bar b$'nin $b$ kopyasını, $m$ ortalaması ve $\bar c$ noktasıyla @eq:kmc-mean eşitliğine koyun. @prop:kmc-ward önermesinin ispatındaki hesapla bu şunu verir:
$$ a \lVert \bar a - \bar c \rVert^2 + b \lVert \bar b - \bar c \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2 + (a + b) \lVert m - \bar c \rVert^2 . $$
@prop:kmc-ward gereğince $(a + c) \, s = a c \lVert \bar a - \bar c \rVert^2$, $(b + c) \, t = b c \lVert \bar b - \bar c \rVert^2$ ve $c \, d(A, B) = c \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$'dir. Demek ki @eq:kmc-lance-williams eşitliğinin sağ yanının payı şudur:
$$ (a + c) s + (b + c) t - c \, d(A, B) = c (a + b) \lVert m - \bar c \rVert^2 . $$
$a + b + c$'ye bölününce bu, @prop:kmc-ward gereğince $\frac{(a + b) c}{a + b + c} \lVert m - \bar c \rVert^2 = d(A \cup B, C)$'dir.
:::

::: lean thm:kmc-lance-williams
:::

Güncelleme, yüksekliklerin hiçbir zaman azalmadığını da gösterir. $A$ ve $B$, benzemezliği en küçük olan ikili olsun, dolayısıyla $s, t \ge d(A, B)$'dir. O zaman $\min(s, t)$, $\max(s, t)$ ve $s$ ile $t$'nin ağırlıklı bir ortalaması en az $d(A, B)$'dir. Ward bağlantısı için sağ yan en az $\frac{(a + c) + (b + c) - c}{a + b + c} \, d(A, B) = d(A, B)$'dir. Demek ki sonraki hiçbir birleştirme bir öncekinden alçak değildir ve birleştirmeler yükseklikleri olan bir ağaç olarak çizilebilir.

::: algorithm alg:kmc-agglomerative (Lance-Williams güncellemesiyle birleştirici kümeleme)
1. $\{1\}, \dots, \{n\}$ kümelerini $d(\{i\}, \{l\}) = e_{il}$ ile, Ward bağlantısı için $\frac12 e_{il}^2$ ile aktif yapın
2. $t = 1, \dots, n - 1$ için:
3. | $d(A, B)$'si en küçük olan iki aktif kümeyi, $A$ ve $B$'yi bulun
4. | $A$ ile $B$'nin $h_t = d(A, B)$ yüksekliğinde birleştirilmesini kaydedin
5. | öteki her aktif $C$ kümesi için: $d(A \cup B, C)$'yi @eq:kmc-lance-williams ile hesaplayın
6. | $A$ ve $B$'nin yerine aktif $A \cup B$ kümesini koyun
7. birleştirmeleri ve yüksekliklerini döndürün
:::

`cluster` paketinin `Agglomerative` fonksiyonu bu satırları, `LanceWilliams` fonksiyonu ise 5. satırı yapar. 3. satırın araması bütün ikililere bakar, dolayısıyla program $O(n^3)$ işlem ve $O(n^2)$ bellek kullanır.

```go file=examples/C5/cluster/hier.go region=kmc-lance-williams
switch link {
case Single:
    return 0.5*dAC + 0.5*dBC - 0.5*math.Abs(dAC-dBC)
case Complete:
    return 0.5*dAC + 0.5*dBC + 0.5*math.Abs(dAC-dBC)
case Average:
    return (a*dAC + b*dBC) / (a + b)
default: // Ward, with half squared distances
    return ((a+c)*dAC + (b+c)*dBC - c*dAB) / (a + b + c)
}
```

$k$ kümeye bölüntü, ilk $n - k$ birleştirmeden sonraki durumdur. @fig:kmc-linkage iki uzun şerit ve yuvarlak bir grup gösterir. Tek bağlantı her şerit boyunca yakın noktaların zincirlerini izler ve üç grubu bulur. Tam bağlantı ve Ward bağlantısı derli toplu kümeleri yeğler, bu yüzden şeritleri enine keser. Aynı zincirler, iki grubun arasında birkaç nokta bulunduğunda tek bağlantının zayıf yanıdır. Bu noktaların bir zinciri grupları bir kümede birleştirebilir; bu etkiye zincirleme denir.

::: figure fig:kmc-linkage {fig=c5-kmc-linkage width=0.95}
Her biri 50 noktalı iki şerit ve 25 noktalı yuvarlak bir grup, tek bağlantı (üstte), tam bağlantı (ortada) ve Ward bağlantısıyla (altta) üç kümeye kesilmiş. Tek bağlantı üç grubu bulur. Gruplara göre düzeltilmiş Rand indeksleri 1, 0.206 ve 0.298, ortalama bağlantı için 0.322'dir.
:::

## Tek bağlantı ve en küçük kapsayan ağaç

İki kümenin tek bağlantı benzemezliği, noktalar üzerindeki, ağırlıkları $e_{il}$ uzaklıkları olan tam çizgede aralarındaki en kısa ayrıttır. Kruskal algoritması da her adımda iki bileşen arasındaki en kısa ayrıtı ekler (@alg:kruskal). Gower ve Ross iki yöntemin aynı olduğunu gördü [@gower1969].

::: theorem thm:kmc-single-mst (Gower ve Ross) {lean="none: Mathlib has no minimum spanning trees and no Kruskal algorithm, so no comparison with the merges of single linkage"}
Nokta çiftlerinin $e_{il}$ uzaklıkları birbirinden farklı olsun. $e_1, \dots, e_{n-1}$, Kruskal algoritmasının noktalar üzerindeki $e_{il}$ ağırlıklı tam çizgede, bu sırayla eklediği ayrıtlar olsun. @thm:kruskal-correct gereğince bunlar bir $F_{n-1}$ en küçük kapsayan ağacı oluşturur. O zaman tek bağlantının $t$ numaralı birleştirmesi, $e_t$'nin birleştirdiği iki kümeyi, $e_t$'nin uzunluğuna eşit yükseklikte birleştirir. Demek ki tek bağlantının $k$ kümesi, $F_{n-1}$'in en uzun $k - 1$ ayrıtı çıkarıldıktan sonraki bileşenleridir.
:::

::: proof
Kruskal algoritması ayrıtları uzunluk sırasıyla ekler. $F_t = \{e_1, \dots, e_t\}$ yazın. $t$ üzerinde tümevarımla, $t$ birleştirmeden sonra tek bağlantının kümelerinin $F_t$ ormanının bileşenleri olduğunu gösteririz. $t = 0$ için ikisi de tek tek noktalardır.

İddiayı $t - 1$ için varsayın. Tek bağlantı, $F_{t-1}$'in iki farklı bileşeni arasındaki en kısa ayrıt olan $e$'nin birleştirdiği iki kümeyi, $e$'nin uzunluğuna eşit yükseklikte birleştirir. $e$'nin seçimi gereğince, $e$'den kısa her ayrıtın iki ucu da $F_{t-1}$'in aynı bileşenindedir. Ayrıca $e$, $e_{t-1}$'den sonra gelir: yoksa Kruskal algoritması $e$'ye, bileşenler daha inceyken ve $e$'nin uçları ayrıyken rastlar ve onu eklerdi. $e_{t-1}$ ile $e$ arasındaki ayrıtlar $F_{t-1}$'de döngü kapatır, dolayısıyla algoritma onları reddeder ve $e = e_t$'yi ekler. Demek ki $t$ birleştirmeden sonraki kümeler $F_t$'nin bileşenleridir.

$n - k$ birleştirmeden sonra kümeler $F_{n-k}$'nin bileşenleridir; $F_{n-k}$, en uzun $k - 1$ ayrıtı olan $e_{n-k+1}, \dots, e_{n-1}$ çıkarılmış $F_{n-1}$ ağacıdır.
:::

Demek ki tek bağlantının maliyeti bir en küçük kapsayan ağacınkinden fazla değildir. Prim algoritması (@alg:prim) tam çizgede $O(n^2)$ işlem yapar ve `MSTCut` fonksiyonu onu kullanır. @fig:kmc-mst kesilmiş ağacı gösterir.

::: figure fig:kmc-mst {fig=c5-kmc-mst width=0.95}
$(0, 0)$, $(4, 0.5)$ ve $(2, 3.5)$'in her birinin çevresinde 12 olmak üzere otuz altı nokta. Solda: ağırlıkları Öklid uzaklıkları olan tam çizgenin en küçük kapsayan ağacı. Sağda: uzunlukları 2.201 ve 2.019 olan en uzun iki ayrıt kesiklidir ve kalan üç bileşen üç işaret taşır. Sonraki ayrıtın uzunluğu 0.934'tür. Bileşenler, üç grup ve tek bağlantının üç kümesidir.
:::

## Dendrogram

Birleştirmeleri bir ağaç olarak çizen resme **dendrogram** denir. Noktalar alttaki yapraklardır. $t$ numaralı birleştirme, $h_t$ yüksekliğinde, birleştirdiği iki alt ağacı bağlayan yatay bir çubuk çizer. $h_{n-k}$ ile $h_{n-k+1}$ arasındaki bir yükseklikte yatay bir doğru ağacı $k$ kümeye keser. Ardışık iki yükseklik arasındaki uzun bir düşey boşluk, kümelerin doğal bir sayısını düşündürür.

@fig:kmc-dendrogram, Ward bağlantısını Fisher'in 150 iris çiçeği üzerinde, cm cinsinden dört ölçümle gösterir [@fisher1936; @anderson1935]. Son beş yükseklik 7.33, 11.75, 20.48, 75.65 ve 526.42'dir. Üç kümedeki kesim aşağıdaki tabloyu verir.

| küme | setosa | versicolor | virginica | büyüklük |
| --- | --- | --- | --- | --- |
| 1 | 50 | 0 | 0 | 50 |
| 2 | 0 | 49 | 15 | 64 |
| 3 | 0 | 1 | 35 | 36 |

::: figure fig:kmc-dendrogram {fig=c5-kmc-dendrogram width=0.95}
150 iris çiçeği üzerinde Ward bağlantısının dendrogramı. Alçak birleştirmeler görünür kalsın diye düşey eksen yüksekliğin kareköküdür. Her yaprağın altında türünün işareti vardır: setosa dolu, versicolor içi boş, virginica çarpı. Kesikli doğru ağacı 50, 64 ve 36 çiçeklik üç kümeye keser. Yüksekliklerin toplamı, toplam kareler toplamı olan 681.37'dir.
:::

Demek ki 16 çiçek yanlış yerleştirilmiştir. Öteki bağlantılar 48 (tek), 24 (tam) ve 14 (ortalama) çiçeği yanlış yerleştirir. k-ortalamaların 20 çalıştırmasının en iyisi de $W = 78.85$ ile 16 çiçeği yanlış yerleştirir. Ward kesiminde $W = 681.37 - 75.65 - 526.42 = 79.30$'dur. Ward bağlantısının her birleştirmesi kendi adımında en iyisidir, ama en iyi birleştirmelerden oluşan açgözlü bir zincir en iyi bölüntüyü vermeyebilir.

::: check chk:kmc-hierarchical
1. Doğru üzerindeki dört nokta 0, 1, 3 ve 7'dedir. Tek bağlantıyı ve tam bağlantıyı elle çalıştırın ve birleştirmelerin yüksekliklerini verin.
2. İki kümenin 2 ve 3 noktası, $(0, 0)$ ve $(5, 0)$ ortalamaları vardır. Ward benzemezliğini bulun.
3. @thm:kmc-single-mst gereğince, tek bağlantının dendrogramındaki en büyük yükseklik nedir?
:::
