---
title: Matris-ağaç teoremi
source: content/D3-graph-theory/10-graphs-and-matrices/02-gmx-matrix-tree.md
source_hash: "1619538f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, bir çizgenin kapsayan ağaç sayısının Laplace matrisinin bir minörü olduğunu ispatsız olarak belirtmişti (@thm:tree-matrix-tree). İspat için iki dikdörtgen matrisin çarpımının determinantına ilişkin bir formül gerekir.

## Cauchy-Binet formülü

$M$ bir $k \times m$ matris, $N$ bir $m \times k$ matris olsun. O zaman $MN$, $k$ boyutlu bir kare matristir. $|S| = k$ olan bir $S \subseteq \{1, \dots, m\}$ kümesi için $M_S$, $M$'nin $S$ içindeki sütunlarından oluşan kare matris, $N^S$ ise $N$'nin $S$ içindeki satırlarından oluşan kare matris olsun. İkisinde de sıra artan sıradır. $\det(MN)$ değerini bu minörler üzerinden yazan formüle **Cauchy-Binet formülü** (Cauchy-Binet formula) denir.

::: theorem thm:gmx-cauchy-binet (Cauchy-Binet formülü) {lean="none: the Cauchy-Binet formula is not in Mathlib; the proof is long"}
$M$ bir $k \times m$ matris, $N$ bir $m \times k$ matris olsun. O zaman
$$ \det(MN) = \sum_{S} \det(M_S) \det(N^S) , $$ {#eq:gmx-cauchy-binet}
burada toplam, boyutu $k$ olan $S \subseteq \{1, \dots, m\}$ kümeleri üzerinden alınır. $k > m$ ise toplam boştur ve $\det(MN) = 0$ olur.
:::

::: proof
Permütasyonlar üzerinden yazılan formüle göre (@thm:det-formula),
$$ \det(MN) = \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} \sum_{j=1}^{m} M_{ij} N_{j\sigma(i)} = \sum_{f} \Big( \prod_{i=1}^{k} M_{i f(i)} \Big) \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} N_{f(i)\sigma(i)} , $$
burada $f$, $\{1, \dots, k\}$ kümesinden $\{1, \dots, m\}$ kümesine giden bütün fonksiyonlar üzerinde dolaşır. İç toplam, $N$'nin $f(1), \dots, f(k)$ satırlarından oluşan matrisin determinantıdır. $f$ birebir değilse bu matrisin iki satırı eşittir ve determinantı 0'dır. Görüntüsü $S = \{s_1 < \dots < s_k\}$ olan birebir bir $f$, bir $\pi$ permütasyonu için $f(i) = s_{\pi(i)}$ biçimindedir ve iç toplam $\operatorname{sgn}\pi \det(N^S)$ olur. Sabit bir $S$ için, bütün $\pi$ üzerinden $\operatorname{sgn}\pi \prod_i M_{i s_{\pi(i)}}$ toplamı $\det(M_S)$ eder. Bu, @eq:gmx-cauchy-binet formülünü verir. $k > m$ ise hiçbir fonksiyon birebir değildir ve iki taraf da 0'dır.
:::

$k = m$ için formül, $\det(MN) = \det M \det N$ çarpım kuralıdır (@thm:det-product).

## Geliş matrisinin minörleri

Bu kısımda ve sonrakinde bir çizgenin çoklu ayrıtları olabilir, ama ilmek olamaz. O zaman $a_{ij}$, $i$ ile $j$'yi birleştiren ayrıtların sayısıdır ve A1'deki $L = B^{\mathsf T}B$ ispatı değişmeden çalışır. Her ayrıta bir yön verin ve $B$ geliş matrisi olsun. Bir $v$ köşesi için $B_v$, $B$'nin $v$ sütunu silinmiş hâli olsun. $n - 1$ ayrıttan oluşan bir $F$ kümesi için $B_v[F]$, $B_v$'nin $F$ içindeki satırlarından oluşan kare matris olsun.

::: proposition prop:gmx-incidence-minors (Geliş matrisinin minörleri) {lean="none: needs the minors of the incidence matrix and spanning trees; the proof is long"}
$F$, $G$'nin $n - 1$ ayrıttan oluşan bir kümesi olsun. $F$ bir kapsayan ağacın ayrıt kümesiyse $\det B_v[F] = \pm 1$ olur. Aksi hâlde $\det B_v[F] = 0$ olur.
:::

::: proof
$F$'nin bir kapsayan ağaç olmadığını varsayalım. O zaman $(V, F)$ çizgesi bağlantılı değildir, çünkü $n$ köşeyi bağlayan $n - 1$ ayrıt bir ağaç oluşturur (@thm:tree-characterizations). $C$, $(V, F)$'nin $v$ içermeyen bir bileşeni olsun. $F$'nin her ayrıtının iki ucu da $C$ içindedir ya da hiçbir ucu $C$ içinde değildir. Bu yüzden $B_v[F]$'nin her satırında $C$ sütunlarındaki elemanlar $1 - 1 = 0$ ya da $0$ toplar. $C$ sütunlarının toplamı sıfır vektörüdür ve $\det B_v[F] = 0$ olur.

$F$'nin bir $T$ kapsayan ağacı olduğunu varsayalım. $n$ üzerinden tümevarım kullanırız; $n = 1$ için matris boştur ve determinantı 1'dir. $n \ge 2$ için ağacın iki yaprağı vardır, dolayısıyla $v$'den farklı bir $u$ yaprağı vardır. $B_v[F]$'de $u$ sütununun sıfırdan farklı tek bir elemanı vardır, $\pm 1$; bu eleman, $u$'daki $e$ ayrıtının satırındadır. Bu sütun boyunca açın (@prop:cofactor-expansion). Geriye kalan, $T - u$ ağacının $u$ sütunu silinmiş $B_v[F \setminus e]$ matrisidir. Tümevarımla determinantı $\pm 1$'dir.
:::

## Teorem

D1'de olduğu gibi, $G$'nin **kapsayan ağaç sayısı**nı (number of spanning trees) $\tau(G)$ ile gösteririz. $L_v$, $L$ Laplace matrisinin $v$ satırı ve sütunu silinmiş hâli olsun. Kirchhoff'un [@kirchhoff1847] **matris-ağaç teoremi** (matrix-tree theorem), $\det L_v = \tau(G)$ olduğunu söyler.

::: theorem thm:gmx-matrix-tree (Matris-ağaç teoremi) {lean="none: the matrix-tree theorem is not in Mathlib, and it rests on the Cauchy-Binet formula"}
$G$ çoklu ayrıtları olabilen bir çizge, $L$ de Laplace matrisi olsun.

1. Her $v$ köşesi için $\tau(G) = \det L_v$.
2. $L$'nin her kofaktörü $\tau(G)$'ye eşittir.
:::

::: proof
1. $B^{\mathsf T}B$'nin $(i, j)$ elemanı, $B$'nin $i$ ve $j$ sütunlarının çarpımıdır. Bu yüzden $B$'den $v$ sütununu silmek, $L$'den $v$ satırını ve sütununu siler ve $L_v = B_v^{\mathsf T}B_v$ olur. @thm:gmx-cauchy-binet teoremini $M = B_v^{\mathsf T}$ ve $N = B_v$ ile, $k = n - 1$ ve $m$ ayrıt sayısı olacak şekilde uygulayın. Burada $M_F = B_v[F]^{\mathsf T}$ ve $N^F = B_v[F]$ olduğundan
$$ \det L_v = \sum_{F} \det\big(B_v[F]\big)^2 . $$
@prop:gmx-incidence-minors gereğince her terim, kapsayan ağaç için 1, diğer durumlarda 0'dır. Bu, D1'in @thm:tree-matrix-tree teoremini ispatlar.
2. $G$ bağlantılı değilse @thm:laplacian-components gereğince $L$'nin rankı en çok $n - 2$'dir. Bu yüzden boyutu $n - 1$ olan her minör 0'dır, $\tau(G)$ de öyle. $G$ bağlantılıysa $L$'nin sıfır uzayını $\mathbf{1}$ gerer. @prop:adjugate gereğince $L \operatorname{adj}L = (\operatorname{adj}L) L = (\det L)I = 0$. Dolayısıyla $\operatorname{adj}L$'nin her sütunu $L$'nin sıfır uzayındadır; $L$ simetrik olduğundan her satırı da öyledir. Bütün satırları ve sütunları sabit vektör olan bir matrisin bütün elemanları eşittir. Köşegen elemanlar $\det L_v = \tau(G)$ sayılarıdır.
:::

@fig:gmx-cauchy-binet, bir ayrıtı çıkarılmış $K_4$ çizgesi için ispattaki toplamı gösteriyor.

::: figure fig:gmx-cauchy-binet {fig=d3-gmx-cauchy-binet width=0.8}
$K_4$'ten $34$ ayrıtı çıkarılınca kalan çizgenin üç ayrıtlı on kümesi, yani @thm:gmx-matrix-tree ispatındaki toplamın terimleri. Renkli gösterilen sekiz kapsayan ağaç, her biri 1 ekler. Gri gösterilen iki küme bir üçgen içerir ve bir köşeyi kapsamaz; bunlar 0 ekler. Böylece $\tau = 8$.
:::

$L$'nin özdeğerleri aynı sayıyı verir.

::: theorem thm:gmx-laplacian-eigenvalues-trees (Laplace spektrumundan ağaçlar) {lean="none: rests on the matrix-tree theorem"}
$G$'nin Laplace özdeğerleri $0 = \mu_1 \le \mu_2 \le \dots \le \mu_n$ olsun. O zaman
$$ \tau(G) = \frac{1}{n}\, \mu_2 \mu_3 \cdots \mu_n . $$
:::

::: proof
@prop:eig-charpoly-coefficients gereğince $\det(xI - L)$ içinde $x$'in katsayısı $(-1)^{n-1} s_{n-1}$'dir; burada $s_{n-1}$, boyutu $n - 1$ olan esas minörlerin toplamıdır. Bunlar $\det L_v$ olan $n$ sayıdır, dolayısıyla $s_{n-1} = n\,\tau(G)$. Öte yandan $\det(xI - L) = x(x - \mu_2) \cdots (x - \mu_n)$ ve $x$'in katsayısı $(-1)^{n-1} \mu_2 \cdots \mu_n$'dir.
:::

::: corollary cor:gmx-cayley-third (Cayley formülü yeniden) {lean="none: rests on the matrix-tree theorem"}
$\tau(K_n) = n^{n-2}$.
:::

::: proof
$K_n$, $(n-1)$-düzenlidir, dolayısıyla $\mu_i = n - 1 - \lambda_i$. @prop:gmx-spectra-examples gereğince bu değer bir kez $0$, $n - 1$ kez $n$ olur. Böylece $\tau(K_n) = n^{n-1}/n$.
:::

D1, Cayley formülünü sayarak ispatlamıştı (@thm:cayley-formula). Burada doğrusal cebirden çıkıyor. $Q_d$ küpü $d$-düzenlidir, dolayısıyla Laplace özdeğerleri $2i$'dir ve katlılığı $\binom{d}{i}$'dir. $\sum_{i \ge 1} \binom{d}{i} = 2^d - 1$ olduğundan
$$ \tau(Q_d) = \frac{1}{2^d} \prod_{i=1}^{d} (2i)^{\binom{d}{i}} = 2^{2^d - d - 1} \prod_{i=1}^{d} i^{\binom{d}{i}} . $$
$d = 3$ için bu $2^4 \cdot 2^3 \cdot 3 = 384$ eder; D1'deki sayı budur.

## Ağaç sayısını hesaplamak

Gauss yok etme yöntemi $\det L_v$ değerini yaklaşık $n^3$ adımda hesaplar, ama rasyonel sayılar üzerinde kesirleri büyür. E. H. Bareiss'in yöntemi tam sayılar içinde kalır. $k$. adım, $i, j > k$ olan her $m_{ij}$ elemanını $(m_{kk} m_{ij} - m_{ik} m_{kj})/p$ ile değiştirir; burada $p$, $(k-1)$. adımın pivotudur. Bölme kesindir: $k$. adımdan sonra $m_{ij}$ elemanı, özgün matrisin $1, \dots, k, i$ satırları ve $1, \dots, k, j$ sütunlarından oluşan minördür. Bu, Sylvester'in bir özdeşliğidir ve ispatsız kullanırız. Böylece hiçbir sayı bir minörden büyük olmaz.

::: algorithm alg:gmx-tree-count (Kesirsiz yok etmeyle kapsayan ağaç sayısı)
Girdi: $n \ge 2$ köşeli bir $G$ çizgesi.

1. $M$, son satırı ve sütunu silinmiş, boyutu $n - 1$ olan Laplace matrisi olsun ve $p = 1$ alın
2. $k = 1, \dots, n - 2$ için: $m_{kk} = 0$ ise $k$. satır ile $k$. sütunda sıfırdan farklı elemanı olan sonraki bir satırın yerini değiştirin, böyle bir satır yoksa 0 çıktısını verin; bütün $i, j > k$ için $m_{ij}$ yerine $(m_{kk} m_{ij} - m_{ik} m_{kj})/p$ yazın; $p = m_{kk}$ alın
3. $m_{n-1, n-1}$ değerini, her satır değişimi için işareti bir kez değiştirerek çıktı olarak verin
:::

`examples/D3/spectral` içindeki `TreeCount` fonksiyonu matrisi kurar ve `Det` fonksiyonunu çağırır; `Det` döngüsü şudur:

```go file=examples/D3/spectral/spectral.go region=bareiss
for k := 0; k < n-1; k++ {
    if m[k][k].Sign() == 0 { // swap in a row below with a nonzero entry in column k
        p := k + 1
        for p < n && m[p][k].Sign() == 0 {
            p++
        }
        if p == n {
            return new(big.Int)
        }
        m[k], m[p] = m[p], m[k]
        sign = -sign
    }
    for i := k + 1; i < n; i++ {
        for j := k + 1; j < n; j++ {
            // m[i][j] = (m[k][k] m[i][j] - m[i][k] m[k][j]) / prev, and prev divides exactly
            m[i][j].Mul(m[i][j], m[k][k])
            m[i][j].Sub(m[i][j], t.Mul(m[i][k], m[k][j]))
            m[i][j].Quo(m[i][j], prev)
        }
    }
    prev = m[k][k]
}
```

Fonksiyon `big.Int` ile çalışır, çünkü $\tau(G)$ çok geçmeden bir makine sözcüğünün tutabileceğinden fazla basamağa ulaşır. Testler onu Cayley formülüyle, $K_{p,q}$ ve $Q_d$ formülleriyle ve rastgele çizgelerde $n - 1$ ayrıtlı döngüsüz kümelerin sayılmasıyla karşılaştırır.

::: check chk:gmx-matrix-tree
1. $K_{1,3}$ yıldızının Laplace spektrumu $0, 1, 1, 4$'tür. @thm:gmx-laplacian-eigenvalues-trees ne verir?
2. $G$ bağlantılı değilken $\tau(G) = 0$ olduğunu göstermek için @thm:gmx-laplacian-eigenvalues-trees teoremini kullanın.
3. $\tau(C_5)$ değerini $\det L_5$ olarak bulun.
:::
