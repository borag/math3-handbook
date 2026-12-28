---
title: Bir işaretin farkı
source: content/D14-computational-complexity/07-counting-complexity/01-shrp-opening.md
source_hash: "41a88f4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Permütasyonlar üzerinde bir toplam

Bir $n \times n$ matrisin determinantı, işaretli $n!$ çarpımın toplamıdır (@thm:det-formula). İşaretleri atın, farklı bir fonksiyon ortaya çıkar.

::: definition def:shrp-permanent (Permanent) {lean="none: Mathlib has the permanent as Matrix.permanent, but not its link with perfect matchings and cycle covers"}
$n$ satırlı ve $n$ sütunlu bir $M = (m_{ij})$ matrisi için **matrisin permanentı** (permanent of a matrix) şudur:
$$ \operatorname{perm} M = \sum_{\sigma} m_{1 \sigma(1)} \, m_{2 \sigma(2)} \cdots m_{n \sigma(n)} , $$ {#eq:shrp-permanent}
burada $\sigma$, $\{1, \dots, n\}$ kümesinin bütün permütasyonlarını dolaşır. $n = 0$ için permanent $1$'dir.
:::

::: example ex:shrp-ones (Birler, köşegenli ve köşegensiz)
Bütün elemanlar $1$ ise her permütasyon $1$ verir. Böylece birlerden oluşan $5 \times 5$ matrisin permanentı $5! = 120$ olur. İki satırı eşit olduğundan determinantı $0$'dır.

Şimdi köşegene $0$ koyun. O zaman bir permütasyon, ancak bütün $i$ için $\sigma(i) \neq i$ ise sayılır. $n = 5$ için böyle $44$ permütasyon vardır. $n = 8$ için $14\,833$ tane vardır.
:::

$G$, bir tarafındaki köşeleri $x_1, \dots, x_n$, öbür tarafındaki köşeleri $y_1, \dots, y_n$ olan iki parçalı bir çizge olsun. Matrisinde, $x_i y_j$ bir ayrıtsa $m_{ij} = 1$, değilse $m_{ij} = 0$ olur. Bir mükemmel eşleme (@def:perfect-matching) her $x_i$ için bir $y_{\sigma(i)}$ eşi seçer ve $\sigma$ bir permütasyondur. @eq:shrp-permanent içindeki çarpım, bu ikililerin hepsi ayrıtsa $1$, değilse $0$ olur. Demek ki matrisin permanentı, $G$'nin mükemmel eşlemelerinin sayısıdır. @fig:shrp-matchings içindeki matris şudur:
$$ M = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix} , \qquad \operatorname{perm} M = 3 , \qquad \det M = 1 . $$ {#eq:shrp-three}
$\sigma = 2, 3, 1$ ve $\sigma = 3, 1, 2$ olan eşlemelerin determinanttaki işareti $+1$'dir, $\sigma = 1, 3, 2$ olanınki ise $-1$'dir.

## Döngü örtüleri

Bir kare matris aynı zamanda ağırlıklı bir yönlü çizgedir: köşeler $1, \dots, n$'dir ve $i$'den $j$'ye giden yayın ağırlığı $m_{ij}$'dir. İlmeklere izin verilir ve $0$ olan bir eleman yay olmadığı anlamına gelir. $i$'den $j$'ye birden çok yay varsa $m_{ij}$ bunların ağırlıklarının toplamıdır. Bir *döngü örtüsü*, her köşenin kümedeki tam olarak bir yayın başı ve tam olarak bir yayın sonu olduğu bir yay kümesidir. Böylece yaylar döngüler oluşturur ve her köşe bunların tam olarak birinin üzerindedir. İlmek, tek köşeli bir döngüdür. Bir örtünün *ağırlığı*, yaylarının ağırlıklarının çarpımıdır.

::: proposition prop:shrp-covers (Permanent ve döngü örtüleri) {lean="none: a restatement of the definition for graphs with weights"}
Bir matrisin permanentı, yönlü çizgesinin bütün döngü örtülerinin ağırlıklarının toplamıdır.
:::

::: proof
Önce bütün $i, j$ için $i$'den $j$'ye en çok bir yay olsun. Bir döngü örtüsü, her $i$ için $i$'den bir $\sigma(i)$ köşesine giden bir yay içerir. Her köşe tam olarak bir yayın sonudur, bu yüzden $\sigma$ bir permütasyondur. Tersine, bir permütasyon $i$'den $\sigma(i)$'ye giden yayları verir. Hepsi çizgede varsa bunlar bir döngü örtüsü oluşturur, yoksa @eq:shrp-permanent içindeki çarpım $0$'dır. $i$'den $j$'ye birden çok yay varsa $m_{ij}$ elemanı bir toplamdır. Çarpımı açın; her terim bir örtüye karşılık gelir.
:::

@fig:shrp-covers, @eq:shrp-three içindeki matrisin çizgesini gösterir. Çizgenin $1$ köşesinde bir ilmeği ve herhangi iki köşe arasında her iki yönde birer yayı vardır. Üç döngü örtüsü vardır: $2$ ve $3$'ten geçen döngüyle birlikte ilmek ve üç köşenin hepsinden geçen iki döngü.

::: figure fig:shrp-covers {fig=d14-shrp-covers width=1}
@eq:shrp-three içindeki matrisin yönlü çizgesi ve üç döngü örtüsü.
:::

## Onu ne kadar hızlı hesaplayabiliriz?

Yok etme, $100$ satırlı bir matrisin determinantını bir milyondan az çarpmayla bulur. Bir satırın bir katını başka bir satıra eklemenin determinantı değiştirmemesinden yararlanır. Bu, permanent için yanlıştır: birlerden oluşan matrisin birinci satırını ikincisinden çıkarın; permanent $n!$'den $0$'a değişir.

H. J. Ryser 1963'te @eq:shrp-permanent formülünden daha iyi bir formül buldu [@ryser1963]:
$$ \operatorname{perm} M = \sum_{S \subseteq \{1, \dots, n\}} (-1)^{n - |S|} \prod_{i=1}^{n} \sum_{j \in S} m_{ij} \qquad (n \geq 1) . $$ {#eq:shrp-ryser}
@exr:shrp-ryser bir ispat ister.

```go file=examples/D14/counting/permanent.go region=ryser
// Permanent uses Ryser's formula: the sum over the sets S of columns of (-1)^(n-|S|) times the
// product of the row sums over S. The arithmetic is modulo 2^64, so the result is right if it is
// less than 2^63 in absolute value. The matrix has at most 62 rows.
func Permanent(m [][]int64) int64 {
    n := len(m)
    row := make([]int64, n) // row[i] is the sum of m[i][j] over the columns j in S
    var total int64
    if n == 0 {
        return 1
    }
    for k := uint64(1); k < 1<<n; k++ {
        j := bits.TrailingZeros64(k) // S changes in column j, in the order of the Gray code
        sign := int64(1)
        if gray := k ^ k>>1; gray>>j&1 == 0 {
            sign = -1
        }
        product := int64(1)
        for i := range m {
            row[i] += sign * m[i][j]
            product *= row[i]
        }
        if (n-bits.OnesCount64(k^k>>1))%2 == 1 {
            product = -product
        }
        total += product
    }
    return total
}
```

Bu, yaklaşık $2n \cdot 2^n$ toplama ve çarpma alır. $n = 100$ için $2^{100} \approx 1.27 \cdot 10^{30}$ tane $S$ kümesi vardır ve her saniyede $10^{12}$ küme işleyen bir bilgisayarın $4 \cdot 10^{10}$ yıla ihtiyacı vardır.

## İşaretler yardımcı olduğunda

Bazen bir determinant sayabilir. $2$ satırlı ve $n$ sütunlu bir tahta alın. Bir domino, komşu iki kareyi örter. $x_i$, $i$ sütununun beyaz karesi, $y_i$ de siyah karesi olsun. O zaman $x_i$ ancak ve ancak $|i - j| \leq 1$ ise $y_j$ ile komşudur. Demek ki domino döşemelerinin sayısı, $|i - j| \leq 1$ için $m_{ij} = 1$ ve başka yerlerde $0$ olan matrisin permanentıdır. Şimdi köşegenin üstündeki her elemanı $1$'den $-1$'e değiştirin. Son satıra göre açılım (@prop:cofactor-expansion), yeni matrisin $d_n$ determinantı için şunu verir:
$$ d_n = d_{n-1} - 1 \cdot (-1) \cdot d_{n-2} = d_{n-1} + d_{n-2} , \qquad d_0 = d_1 = 1 . $$
Döşemelerin sayısı aynı yinelemeyi sağlar, çünkü son sütunda ya bir düşey domino vardır ya da bu sütun iki yatay dominoya aittir. Demek ki determinant döşemeleri sayar. $n = 10$ için iki sayı da $89$'dur.

P. W. Kasteleyn her $m \times n$ tahta için işaretleri bu biçimde seçti ve döşemelerin sayısı için bir formül buldu (@thm:gmx-kasteleyn, D3'te ifade edilir). Böyle işaretler her çizge için yoktur.

::: example ex:shrp-no-signs (Birlerden oluşan üç satır için işaret yok)
Birlerden oluşan $3 \times 3$ matrisin elemanlarına işaret koyun. Determinantın altı teriminin hepsinin $+1$ olmasını istiyoruz. Çift permütasyonların üç terimi, dokuz elemanın her birini bir kez içerir, dolayısıyla çarpımları bütün elemanların çarpımıdır. Aynısı üç tek permütasyon için de geçerlidir. Ama çift permütasyonların terimleri $1, 1, 1$, tek permütasyonların çarpımları da $-1, -1, -1$ olmalıdır. Bütün elemanların çarpımı hem $1$ hem $-1$ olamaz.
:::

::: check chk:shrp-opening
1. @eq:shrp-three içindeki $m_{22}$ elemanını $0$'dan $1$'e değiştirin. Permanent ve determinant şimdi nedir?
2. Satırlar ve sütunlar üzerindeki hangi işlemler permanentı değiştirmez?
3. $n$ köşeli bir çizgenin her köşesinde bir ilmek ve $i < n$ için $i$'den $i + 1$'e bir yay vardır. Bu çizgenin kaç döngü örtüsü vardır? $n$'den $1$'e bir yay ekleyin ve yeniden sayın.
:::
