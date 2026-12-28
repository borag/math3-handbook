---
title: Çizgeler ve Laplace matrisleri
source: content/A1-linear-algebra/09-markov-graphs-odes/03-laplacian.md
source_hash: "ba62b815"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgenin her $i$ köşesine bir $x_i$ sayısı koyun: bir sıcaklık, bir voltaj, bir siyasi görüşün tahmini. Sayılar ayrıtlar boyunca ne kadar değişiyor? Komşular birbirine yakın sayılar taşıyorsa sayılar çizge üzerinde pürüzsüzdür. Çizge iki parçaya ayrılıyorsa sayılar her parçada sabit olabilir ve yine de bir parçadan ötekine sıçrayabilir. Bu kısım, ayrıtlar boyunca değişimi ölçen bir matris kurar. Bu matrisin sıfır uzayı çizgenin parçalarını sayar, özvektörleri ise çizgenin nerede neredeyse ikiye bölündüğünü bulur.

@sec:walks kısmındaki çizgeleri kullanıyoruz: $1, \dots, n$ köşeleri ve iki farklı köşeyi birleştiren ayrıtlar, her çift için en çok bir ayrıtla. Bir köşenin $d_i$ [derece]{.idx}sinin onun ayrıt sayısı olduğunu ve komşuluk matrisi $A$ için $i$ ile $j$ birleşikse $a_{ij} = 1$ olduğunu hatırlayın.

## Geliş matrisi

Her ayrıta bir uçtan ötekine bir yön verin ve ayrıtları $1, \dots, m$ diye numaralandırın. Yön yalnızca bir işaret kuralıdır, bir telde akımın yönü gibi.

::: definition def:lap-incidence (Geliş matrisi)
Bir çizgenin $n$ köşesi ve her biri yönlü $m$ ayrıtı olsun. Çizgenin **geliş matrisi** (incidence matrix), her ayrıt için bir satırı olan $m \times n$ boyutlu $B$ matrisidir. $k$. satırda, $k$. ayrıtın başlangıç köşesinin sütununda $-1$, bitiş köşesinin sütununda $1$ vardır ve başka yerlerde 0 vardır.
:::

::: lean def:lap-incidence
:::

Köşeler üzerindeki sayılardan oluşan bir $\mathbf{x}$ vektörü için, $k$. ayrıt $i$'den $j$'ye gidiyorsa $B\mathbf{x}$'in $k$. elemanı $x_j - x_i$'dir. Yani $B\mathbf{x}$, $\mathbf{x}$'in ayrıtlar boyunca farklarını listeler. Bir elektrik ağında bunlar tellerdeki voltaj düşüşleridir.

::: example ex:lap-square (Köşegenli kare)
@ex:graph-walks içindeki çizgeyi alın: 1'den 4'e köşeler ve bu yönlerle $1 \to 2$, $2 \to 3$, $3 \to 4$, $4 \to 1$ ve $1 \to 3$ ayrıtları. O zaman
$$ B = \begin{bmatrix} -1 & 1 & 0 & 0 \\ 0 & -1 & 1 & 0 \\ 0 & 0 & -1 & 1 \\ 1 & 0 & 0 & -1 \\ -1 & 0 & 1 & 0 \end{bmatrix} , \qquad B^{\mathsf T}B = \begin{bmatrix} 3 & -1 & -1 & -1 \\ -1 & 2 & -1 & 0 \\ -1 & -1 & 3 & -1 \\ -1 & 0 & -1 & 2 \end{bmatrix} . $$
$B^{\mathsf T}B$'nin köşegeninde 3, 2, 3, 2 dereceleri bulunur ve köşegen dışında her ayrıt için $-1$ vardır.
:::

## Laplace matrisi

::: definition def:graph-laplacian (Laplace matrisi)
Bir çizgenin komşuluk matrisi $A$ ve dereceleri $d_1, \dots, d_n$ olsun ve $D = \operatorname{diag}(d_1, \dots, d_n)$ olsun. Çizgenin **Laplace matrisi** (Laplacian matrix) $L = D - A$'dır.
:::

::: lean def:graph-laplacian
:::

$L$'nin her satırında köşegende $d_i$ derecesi ve $d_i$ tane $-1$ elemanı vardır, bu yüzden satır toplamı 0'dır: $L\mathbf{1} = \mathbf{0}$. $A$ simetrik olduğu için $L$ de simetriktir. $L\mathbf{x}$'in $i$. elemanı
$$ (L\mathbf{x})_i = d_i x_i - \sum_{j \sim i} x_j = \sum_{j \sim i} (x_i - x_j) , $$
burada $j \sim i$, $j$'nin $i$'nin bir komşusu olduğu anlamına gelir. Bu eleman, $x_i$'yi komşulardaki sayılarla karşılaştırır. Ad, analizdeki Laplace operatöründen gelir; bu operatör bir fonksiyonun bir noktadaki değerini o noktanın yakınındaki ortalamasıyla karşılaştırır.

::: proposition prop:lap-incidence ($L = B^{\mathsf T}B$)
Ayrıtların yönleri nasıl seçilirse seçilsin, bir çizgenin geliş matrisi $B$ ve Laplace matrisi $L$ için $L = B^{\mathsf T}B$ olur.
:::

::: proof
$B^{\mathsf T}B$'nin $(i, j)$ elemanı $\sum_k b_{ki}b_{kj}$'dir, yani $B$'nin $i$. ve $j$. sütunlarının iç çarpımıdır. $i = j$ için, $i$'deki her ayrıt $(\pm 1)^2 = 1$ ekler ve toplam $d_i$ olur. $i \ne j$ için $b_{ki}b_{kj}$ çarpımı yalnızca uçları $i$ ve $j$ olan bir $k$ ayrıtı için sıfırdan farklıdır ve o zaman $(-1)(1) = -1$ olur. Böylece $(i, j)$ elemanı, $i$ ile $j$ birleşikse $-1$, değilse 0'dır; bu da $-a_{ij}$'dir.
:::

::: lean prop:lap-incidence
:::

::: proposition prop:laplacian-form (Laplace matrisinin kuadratik formu)
Her $\mathbf{x} \in \mathbb{R}^n$ vektörü için
$$ \mathbf{x}^{\mathsf T}L\mathbf{x} = \sum_{\text{ayrıtlar } \{i, j\}} (x_i - x_j)^2 . $$
:::

::: proof
@prop:lap-incidence önermesine göre $\mathbf{x}^{\mathsf T}L\mathbf{x} = \mathbf{x}^{\mathsf T}B^{\mathsf T}B\mathbf{x} = (B\mathbf{x}) \cdot (B\mathbf{x})$ olur. $B\mathbf{x}$'in elemanları ayrıtlar boyunca $x_j - x_i$ farklarıdır ve iç çarpım bunların karelerini toplar.
:::

::: lean prop:laplacian-form
:::

Böylece her $\mathbf{x}$ için $\mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$ olur ve $L$ pozitif yarı tanımlıdır; bu özelliği Bölüm 12 inceler. Özdeğerleri @thm:symmetric-real-eigenvalues gereğince gerçektir ve en az 0'dır: $\mathbf{x} \ne \mathbf{0}$ gerçek bir vektör olmak üzere $L\mathbf{x} = \lambda\mathbf{x}$ ise $\lambda\,\mathbf{x} \cdot \mathbf{x} = \mathbf{x}^{\mathsf T}L\mathbf{x} \ge 0$ olur. Onları $0 = \lambda_1 \le \lambda_2 \le \dots \le \lambda_n$ diye sıralarız; $L\mathbf{1} = \mathbf{0}$ olduğu için ilki 0'dır. $\mathbf{x}$ ayrıtlar boyunca az değişiyorsa form küçüktür ve sabit bir $\mathbf{x}$ için 0'dır.

::: example ex:lap-square-eigen (Karenin özdeğerleri)
@ex:lap-square içindeki $L$ Laplace matrisi için şu kontrol edilir:
$$ L\mathbf{1} = \mathbf{0}, \quad L\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix} = 2\begin{bmatrix} 0 \\ 1 \\ 0 \\ -1 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix} = 4\begin{bmatrix} 1 \\ 0 \\ -1 \\ 0 \end{bmatrix}, \quad L\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} = 4\begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} . $$
Özdeğerler 0, 2, 4 ve 4'tür; toplamları $10 = \operatorname{tr} L$ olur ve bu, ayrıt sayısının iki katıdır. Sıfırdan farklı en küçük özdeğerin vektörü $(0, 1, 0, -1)$, derecesi 3 olan iki köşede 0'dır ve öteki ikisinde zıt işaretlidir. @fig:graph-laplacian çizgeyi ve matrisini gösteriyor.
:::

::: figure fig:graph-laplacian {fig=a1-graph-laplacian width=0.75}
(a) @ex:lap-square içindeki çizge ve ayrıtlarının yönleri. (b) Laplace matrisi $L = D - A$: köşegende dereceler (renkli) ve her ayrıt için $(i, j)$ ile $(j, i)$ yerlerinde iki kez $-1$. Her satırın toplamı 0'dır.
:::

İşte $L$'yi kuran algoritma. Ayrıt listesini bir kez okur ve her ayrıt dört elemanı değiştirir.

::: algorithm alg:laplacian (Ayrıtlardan Laplace matrisi)
1. $n \times n$ boyutlu sıfır matrisi $L$ ile başlayın
2. her $\{i, j\}$ ayrıtı için: $l_{ii}$ ve $l_{jj}$'ye 1 ekleyin, $l_{ij}$ ve $l_{ji}$'den 1 çıkarın
3. $L$'yi döndürün
:::

```go file=examples/A1/graph/laplacian.go region=laplacian
l := zero(n, n)
for _, e := range edges {
    l[e.I][e.I]++ // each edge adds 1 to the degree of its two ends
    l[e.J][e.J]++
    l[e.I][e.J]-- // and -1 in the two places of the adjacency matrix
    l[e.J][e.I]--
}
return l
```

## Bağlantılı bileşenler

Her köşeden her öteki köşeye bir yürüyüş varsa çizgeye [bağlantılı]{.idx} denir. Genel olarak, bir yürüyüş iki köşeyi birleştiriyorsa bu köşelere bağlantılı deriz. Köşeler böylece sınıflara, yani [bağlantılı bileşenler]{.idx}e ayrılır: iki köşe ancak ve ancak bir yürüyüş onları birleştiriyorsa aynı bileşendedir. Her ayrıtın iki ucu da aynı bileşendedir. Bir $C$ bileşeni için $\mathbf{1}_C$ [gösterge vektörü]{.idx}, $C$'nin her köşesinde 1, başka yerlerde 0 elemanına sahiptir.

::: theorem thm:laplacian-components (Bileşenler ve sıfır uzayı)
Bir çizgenin $L$ Laplace matrisinin sıfır uzayının bir tabanı, bağlantılı bileşenlerin gösterge vektörleridir. Böylece $\dim N(L)$ bağlantılı bileşenlerin sayısıdır ve çizge ancak ve ancak $\lambda_2 > 0$ ise bağlantılıdır.
:::

::: proof
$L\mathbf{x} = \mathbf{0}$ olsun. O zaman $\mathbf{x}^{\mathsf T}L\mathbf{x} = 0$ olur ve @prop:laplacian-form gereğince bir ayrıt üzerindeki her $(x_i - x_j)^2$ karesi 0'dır. Böylece her $\{i, j\}$ ayrıtı için $x_i = x_j$ olur ve bir yürüyüş boyunca $\mathbf{x}$'in elemanı değişmez. Demek ki $\mathbf{x}$ her bileşende sabittir; $C$ bileşenindeki değer $c_C$ ise $\mathbf{x} = \sum_C c_C\mathbf{1}_C$ olur. Gösterge vektörleri $N(L)$'yi gerer.

Her gösterge vektörü $N(L)$ içindedir: her ayrıtın iki ucu da $C$ içindedir ya da hiçbiri $C$ içinde değildir, bu yüzden $B\mathbf{1}_C = \mathbf{0}$ ve $L\mathbf{1}_C = B^{\mathsf T}B\mathbf{1}_C = \mathbf{0}$ olur. Farklı bileşenlerin gösterge vektörlerinin 1'leri farklı yerlerdedir, bu yüzden bağımsızdırlar. Bunlar bir tabandır ve $\dim N(L)$ onların sayısıdır. Simetrik $L$ matrisi @thm:spectral-real gereğince köşegenleştirilebilirdir, bu yüzden 0 özdeğerinin cebirsel katlılığı $\dim N(L)$'dir ve $\lambda_2 > 0$ olması $\dim N(L) = 1$ olmasına denktir.
:::

::: lean thm:laplacian-components
:::

::: example ex:lap-two-pieces (İki parçalı bir çizge)
Altı köşe alın; 1, 2, 3 köşelerinde bir üçgen ve $4, 5, 6$ yolu olsun. Laplace matrisi blok köşegendir ve blokları üçgenin ve yolun Laplace matrisleridir. Sıfır uzayı $(1, 1, 1, 0, 0, 0)$ ve $(0, 0, 0, 1, 1, 1)$ tarafından gerilir ve boyutu 2'dir. @fig:components-nullspace çizgeyi ve iki vektörü gösteriyor.
:::

::: figure fig:components-nullspace {fig=a1-components-nullspace width=0.85}
İki bağlantılı bileşeni olan bir çizge ve Laplace matrisi. Her bileşenin gösterge vektörü (köşelerdeki değerler, 1 oldukları bileşende vurgu renginde) $L\mathbf{x} = \mathbf{0}$ koşulunu sağlar. İki vektör $N(L)$'nin bir tabanıdır.
:::

Teorem, yürüyüşler hakkındaki bir soruyu bir rank hesabına çevirir: bileşenlerin sayısı $n - \operatorname{rank} L$'dir. Ayrıtlar boyunca bir arama bileşenleri daha hızlı bulur ama $L$'nin özdeğerleri daha fazlasını söyler. $\lambda_2$ pozitif ama küçükse çizge bağlantılıdır, fakat $\mathbf{1}$'e ortogonal olup ayrıtlar boyunca az değişen bir $\mathbf{x}$ vektörü vardır. Miroslav Fiedler $\lambda_2$'ye çizgenin [cebirsel bağlantılılık]{.idx} değeri dedi [@fiedler1973]. $\lambda_2$ için bir özvektör bir [Fiedler vektörü]{.idx}dür. Bu vektörün işaretleri, @fig:fiedler-split içindeki gibi, köşeleri aralarında az ayrıt bulunan iki gruba ayırır. Bu [spektral bölümleme]{.idx}, büyük ızgaraları paralel bilgisayarlar için parçalara böler ve ağları topluluklara ayırır.

::: figure fig:fiedler-split {fig=a1-fiedler-split width=0.8}
İki ayrıtla birleşen iki yoğun gruptaki on köşeli bir çizge. Cebirsel bağlantılılık $\lambda_2 = 0.444$'tür. Fiedler vektörünün elemanları $0.45$ ile $-0.45$ arasında değişir ve her diskin alanı elemanının büyüklüğünü gösterir. Pozitif elemanlar (dolu) ve negatif elemanlar (boş) çizgeyi iki birleştirici ayrıt boyunca ayırır.
:::

::: pitfall pit:lap-adjacency (Her çizge matrisi bileşenleri saymaz)
$A$ komşuluk matrisinin sıfır uzayı bileşenler hakkında bir şey söylemez. Tek ayrıtlı çizge için $A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ tersinirdir, oysa çizgenin tek bileşeni vardır. $D + A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisi tekildir, ama sıfır uzayı $\mathbf{1}$ tarafından değil $(1, -1)$ tarafından gerilir. $L = D - A$ içindeki eksi işareti satır toplamlarını 0 yapar.
:::

::: pitfall pit:lap-directions (Yönler $L$ için önemli değildir)
$B$ geliş matrisi, ayrıtlar için seçilen yönlere bağlıdır: bir ayrıtı ters çevirmek satırının işaretini değiştirir. $L = B^{\mathsf T}B$ Laplace matrisi onlara bağlı değildir, çünkü bir satır ile onun negatifi aynı çarpımları verir.
:::

::: check chk:lap-laplacian
1. $1 - 2 - 3$ yolunun Laplace matrisini yazın ve özdeğerlerini bulun.
2. Bir çizgenin 10 köşesi var ve Laplace matrisinin rankı 7. Çizgenin kaç bağlantılı bileşeni var?
3. $\operatorname{tr} L$'nin ayrıt sayısının iki katı olduğunu gösterin.
:::
