---
title: "k-ortalamalar++"
source: content/C5-data-analysis/07-k-means/04-kmc-plusplus.md
source_hash: "2a568333"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzgün dağılımlı bir başlangıç merkezleri noktaların yoğun olduğu yerlere koyar. İyi bir başlangıç, küçük ve uzak olan gruplara da ulaşmalıdır. Arthur ve Vassilvitskii her yeni merkezi, o ana kadar seçilen merkezlere uzaklığıyla büyüyen bir olasılıkla seçmeyi önerdi [@arthur2007].

::: definition def:kmc-plusplus (k-ortalamalar++ tohumlaması)
$M$ boş olmayan bir merkezler kümesi olsun. Bir $x$ noktası için $D(x) = \min_{m \in M} \lVert x - m \rVert$ olsun. **k-ortalamalar++** (k-means++) tohumlaması noktalardan $k$ merkez seçer. Birinci merkez düzgün dağılımla seçilen bir noktadır. $k$'den az merkez seçilmiş olduğu sürece, sonraki merkez şu olasılıkla $x_i$'dir:
$$ \frac{D(x_i)^2}{\sum_{l=1}^{n} D(x_l)^2} , $$ {#eq:kmc-d2}
burada $D$, o ana kadar seçilen merkezlere göredir. Bu kurala $D^2$ örneklemesi denir.
:::

::: lean def:kmc-plusplus
:::

Zaten merkez olan bir noktada $D = 0$'dır, dolayısıyla o nokta hiçbir zaman iki kez seçilmez. Bütün $D(x_l)$'ler 0 ise birbirinden farklı noktaların sayısı $k$'den azdır ve bir program durur. Lloyd algoritması bundan sonra $k$ tohumdan başlar.

::: algorithm alg:kmc-plusplus (k-ortalamalar++ tohumlaması)
1. $c$'yi $\{1, \dots, n\}$'den düzgün dağılımla seçin ve $M \leftarrow (x_c)$ alın
2. $i = 1, \dots, n$ için $d_i \leftarrow \lVert x_i - x_c \rVert^2$
3. $M$'de $k$'den az merkez olduğu sürece:
4. | $[0, d_1 + \dots + d_n)$ aralığından düzgün dağılımla $u$ çekin
5. | $c \leftarrow$ $d_1 + \dots + d_c > u$ olan en küçük indis
6. | $x_c$'yi $M$'nin sonuna ekleyin ve her $i$ için $d_i \leftarrow \min(d_i, \lVert x_i - x_c \rVert^2)$ alın
7. $M$'yi döndürün
:::

4\. ve 5. satırlar, $d_i$'lerin birikimli toplamları yoluyla, $c$'yi @eq:kmc-d2 olasılıklarıyla çeker. 6. satır $d_i = D(x_i)^2$'yi güncel tutar; dolayısıyla tohumlamanın maliyeti $O(nkp)$ işlemdir, yani Lloyd algoritmasının bir adımınınki kadardır. `cluster` paketinin `SeedPlusPlus` fonksiyonu bu satırları izler.

```go file=examples/C5/cluster/kmeans.go region=kmc-plusplus
n := len(X)
M := [][]float64{append([]float64(nil), X[r.Intn(n)]...)}
d2 := make([]float64, n)
for i, x := range X {
    d2[i] = SqDist(x, M[0])
}
cum := make([]float64, n)
for len(M) < k {
    total := 0.0
    for i := range d2 {
        total += d2[i]
        cum[i] = total
    }
    u, c := r.Float()*total, 0
    for c < n-1 && cum[c] <= u { // the first point with cum[c] > u
        c++
    }
    M = append(M, append([]float64(nil), X[c]...))
    for i, x := range X {
        d2[i] = math.Min(d2[i], SqDist(x, X[c]))
    }
}
```

## Güvence

::: theorem thm:kmc-plusplus (Arthur ve Vassilvitskii) {lean="none: Mathlib has no model of the k-means++ seeding as a random sequence of centres, over which the proof runs its induction; lem:kmc-uncovered-cluster is stated for one step"}
$M$, k-ortalamalar++ tohumlamasının $k$ merkezi olsun. O zaman
$$ E \, \varphi(M) \le 8 (\ln k + 2) \, W_k . $$
:::

Teoremi ispatsız ifade ediyoruz; ispatı @exr:kmc-plusplus izler. Sınır, Lloyd algoritmasından önceki tohumlar içindir. Lloyd algoritması, @thm:kmc-lloyd-terminates teoreminin 1. maddesi gereğince, maliyeti yalnızca düşürebilir, çünkü tohumların $\varphi$'si, ilk bölüntünün tohumlara göre maliyetidir. Arthur ve Vassilvitskii, $\log k$ mertebesindeki çarpanın gerekli olduğu veriler de verir. Düzgün dağılımlı tohumlama için böyle bir sınır yoktur. Birbirine yakın iki grup ve uzak bir nokta oranı istediğimiz kadar büyük yapabilir (@chk:kmc-plusplus).

İspat, optimal bir bölüntünün bir $A$ kümesi hakkındaki iki lemmaya dayanır. Bir $A$ indis kümesi ve $M$ merkezleri için, $\varphi(M)$'nin $A$'dan gelen parçasını $\varphi_A(M) = \sum_{i \in A} \min_{m \in M} \lVert x_i - m \rVert^2$ ile gösterin. Birinci lemma, düzgün dağılımlı olan birinci merkezi ele alır.

::: lemma lem:kmc-first-centre (Birinci merkez)
$A$ boş olmayan bir indis kümesi olsun ve $a$, $A$'dan düzgün dağılımla seçilsin. O zaman $E \, \varphi_A(\{x_a\}) = 2 W(A)$'dır.
:::

::: proof
@eq:kmc-pairs gereğince
$$ E \, \varphi_A(\{x_a\}) = \frac{1}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2 = 2 W(A) . $$
:::

::: lean lem:kmc-first-centre
:::

İkinci lemma, sonraki bir merkezin, düzgün dağılımla değil @eq:kmc-d2 ile çekilmesine karşın, neredeyse aynı derecede iyi olduğunu söyler. $D^2$ örneklemesinin $A$'nın bir noktasını seçtiği verildiğinde, bu nokta $D(x_a)^2 / \sum_{i \in A} D(x_i)^2$ olasılığıyla $x_a$'dır.

::: lemma lem:kmc-uncovered-cluster (Merkezi olmayan bir küme)
$M$ bir merkezler kümesi, $A$ da $\sum_{i \in A} D(x_i)^2 > 0$ olan bir indis kümesi olsun. $a \in A$'yı $D(x_a)^2 / \sum_{i \in A} D(x_i)^2$ olasılığıyla seçin. O zaman
$$ E \, \varphi_A(M \cup \{x_a\}) \le 8 W(A) . $$
:::

::: proof
$x_a$ merkezlere katıldıktan sonra $x_i$ noktasının maliyeti $\min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2$'dir. $a$'yı sabitleyin. Her $l \in A$ için üçgen eşitsizliği $D(x_a) \le D(x_l) + \lVert x_l - x_a \rVert$ verir ve $(s + t)^2 \le 2 s^2 + 2 t^2$ de $D(x_a)^2 \le 2 D(x_l)^2 + 2 \lVert x_l - x_a \rVert^2$ verir. $l \in A$ üzerinden ortalama şudur:
$$ D(x_a)^2 \le \frac{2}{|A|} \sum_{l \in A} D(x_l)^2 + \frac{2}{|A|} \sum_{l \in A} \lVert x_l - x_a \rVert^2 . $$
$\Sigma = \sum_{l \in A} D(x_l)^2$ alın. O zaman
$$ E \, \varphi_A(M \cup \{x_a\}) = \sum_{a \in A} \frac{D(x_a)^2}{\Sigma} \sum_{i \in A} \min \bigl( D(x_i), \lVert x_i - x_a \rVert \bigr)^2 . $$
$D(x_a)^2$'nin yerine onun sınırını koyun. Minimumu birinci parçada $\lVert x_i - x_a \rVert^2$ ile, ikinci parçada $D(x_i)^2$ ile sınırlayın. Birinci parça $\frac{2}{|A|} \sum_{a \in A} \sum_{i \in A} \lVert x_i - x_a \rVert^2$ olur. İkinci parçada $\sum_{i \in A} D(x_i)^2 = \Sigma$ çarpanı sadeleşir ve parça $\frac{2}{|A|} \sum_{a \in A} \sum_{l \in A} \lVert x_l - x_a \rVert^2$ olur. @eq:kmc-pairs gereğince her parça $2 \cdot 2 W(A)$'dır, dolayısıyla toplam en çok $8 W(A)$'dır.
:::

::: lean lem:kmc-uncovered-cluster
:::

Teorem, merkezi olmayan optimal kümelerin sayısı üzerinde tümevarımla lemmalardan çıkar. Bir çekiliş, zaten merkezi olan bir kümeye düşebilir; bu boşa giden çekilişler, $H_{k-1} = 1 + \frac12 + \dots + \frac{1}{k-1} \le 1 + \ln k$ harmonik sayısı olmak üzere, 8 çarpanını $1 + H_{k-1}$ ile çarpar. Bu $8 (\ln k + 2)$ verir.

## Optimumu bilinen bir test

Tohumlamaları karşılaştırmak için optimumunu bildiğimiz verilere ihtiyacımız var. @fig:kmc-plusplus içindeki simüle verilerde, büyüklükleri 5'er 5'er artarak 10'dan 50'ye giden, toplam 270 noktalı dokuz grup vardır; noktalar, $i, j = 0, 1, 2$ için $(20 i, 20 j)$ noktalarının çevresindeki 1 yarıçaplı disklerde düzgün dağılmıştır. Gruplar için $W^* = 130.36$'dır ve farklı grupların herhangi iki noktası birbirinden en az $\Delta = 18.13$ uzaklıktadır.

Gruplar, $k = 9$ için optimal bölüntüdür. En çok dokuz kümeye bir bölüntü alın. Her küme bir grubun içindeyse her grup kendi kümesini gerektirir ve bölüntü gruplardır. Değilse bir $C$ kümesi en az iki grubun noktalarını içerir. $q$, onun aynı gruptan gelen noktalarının en büyük sayısı olsun. $C$'nin en az $|C|(|C| - q)$ sıralı ikilisi farklı gruplardan gelir ve her birinde uzaklığın karesi en az $\Delta^2$'dir. @eq:kmc-pairs gereğince
$$ W(C) \ge \frac{1}{2 |C|} \, |C| (|C| - q) \, \Delta^2 \ge \frac{\Delta^2}{2} = 164.41 > W^* . $$

@fig:kmc-plusplus, Lloyd algoritmasını 100 kez düzgün dağılımlı tohumlardan, 100 kez de k-ortalamalar++ tohumlarından çalıştırır. Düzgün dağılımlı tohumlar optimuma 4 çalıştırmada ulaşır. $W^*$'a oranlarının ortalaması 63.56, en kötüsü 176.34'tür. k-ortalamalar++ tohumları optimuma 94 çalıştırmada ulaşır; oranlarının ortalaması 2.16, en kötüsü 22.57'dir. k-ortalamalar++ tohumlarının Lloyd algoritması başlamadan önceki maliyeti ortalamada $4.29 W^*$'dır; bu, @thm:kmc-plusplus teoreminin $8 (\ln 9 + 2) = 33.58$ sınırının çok altındadır. Düzgün dağılımlı tohumların maliyeti ortalamada $243.65 W^*$'dır.

::: figure fig:kmc-plusplus {fig=c5-kmc-plusplus width=0.8}
Düzgün dağılımlı tohumlardan 100 çalıştırma ve k-ortalamalar++ tohumlarından 100 çalıştırma için, Lloyd algoritmasının son maliyetinin optimuma $W / W^*$ oranı, logaritmik ölçekte. Her kutu oranların ortadaki yarısını kapsar; ortanca bir çizgidir, bıyıklar en küçük ve en büyük orana uzanır. Noktalar 100 orandır. Ortancalar 57.67 ve 1'dir.
:::

::: check chk:kmc-plusplus
1. O ana kadarki merkezler doğru üzerinde 0 ve 10'dur, öteki noktalar 1, 4 ve 9'dur. $D^2$ örneklemesinin her noktayı seçme olasılığını bulun.
2. Lloyd algoritması tohumlardan başlayıp çalıştıktan sonra @thm:kmc-plusplus teoreminin sınırı neden hâlâ geçerlidir?
3. Veri, 0'da $m$ nokta, 1'de $m$ nokta ve $L$'de bir noktadır; $k = 2$'dir ve $L$ büyüktür. $W_2$'yi bulun. Düzgün dağılımlı iki tohumun $L$'deki noktayı $(2m - 1)/(2m + 1)$ olasılığıyla kaçırdığını ve o zaman tohumların maliyetinin en az $(L - 1)^2$ olduğunu gösterin.
:::
