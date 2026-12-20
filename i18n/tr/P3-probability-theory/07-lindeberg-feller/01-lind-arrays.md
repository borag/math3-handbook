---
title: Farklı dağılımlara sahip terimlerin toplamları
source: content/P3-probability-theory/07-lindeberg-feller/01-lind-arrays.md
source_hash: "b5f1f6f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rastgele bir permütasyonun devirleri, farklı dağılımlara sahip bağımsız terimlerin bir toplamını verir. Bu kısım bunu ispatlar, sonra genel çerçeveyi kurar: her $n$ için bağımsız terimlerden oluşan bir satırı olan üçgensel dizi.

## Devirler ve rekorlar

$[n] = \{1, \ldots, n\}$ kümesinin bir $\pi$ permütasyonu, $[n]$ kümesini devirlere ayırır (@def:cycle-decomposition). $K_n$, düzgün rastgele bir permütasyonun devir sayısı olsun. @def:stirling-first gereğince, $n!$ permütasyondan tam $c(n, k)$ tanesinin $k$ devri vardır, yani $\mathbb{P}(K_n = k) = c(n, k)/n!$. $n = 10$ için Go programı şunu verir:
$$ c(10, 1), \ldots, c(10, 10) = 362880, \ 1026576, \ 1172700, \ 723680, \ 269325, \ 63273, \ 9450, \ 870, \ 45, \ 1 , $$
toplamları $3\,628\,800 = 10!$ eder. En olası devir sayısı $3$'tür ve olasılığı $1172700/10! = 0.3232$'dir.

::: proposition prop:lind-cycles (Gösterge değişkenlerinin toplamı olarak devirler)
$I_1, \ldots, I_n$ bağımsız olsun ve $\mathbb{P}(I_k = 1) = 1/k = 1 - \mathbb{P}(I_k = 0)$ olsun. O zaman $K_n$, $I_1 + \cdots + I_n$ ile aynı dağılıma sahiptir. Özel olarak
$$ \mathbb{E} K_n = H_n = \sum_{k=1}^{n} \frac1k , \qquad \operatorname{Var} K_n = s_n^2 = \sum_{k=1}^{n} \frac1k \Big(1 - \frac1k\Big) = H_n - \sum_{k=1}^{n} \frac{1}{k^2} . $$
:::

::: proof
$K_n$'nin üreten fonksiyonu $\sum_k \mathbb{P}(K_n = k) x^k = \frac{1}{n!} \sum_k c(n, k) x^k$ olur. @prop:ptn-rising-expansion gereğince bu şuna eşittir:
$$ \frac{x (x + 1) \cdots (x + n - 1)}{n!} = \prod_{k=1}^{n} \frac{x + k - 1}{k} = \prod_{k=1}^{n} \Big( 1 - \frac1k + \frac1k x \Big) . $$
$1 - 1/k + x/k$ çarpanı, $I_k$'nin üreten fonksiyonudur. @thm:pgf-sum-independent gereğince çarpım, $I_1 + \cdots + I_n$'nin üreten fonksiyonudur. $\{0, \ldots, n\}$ üzerinde aynı üreten polinoma sahip iki dağılım aynı kütlelere sahiptir, yani dağılımlar eşittir. Bağımsız terimlerin toplamında beklenen değerler ve varyanslar toplanır.
:::

İspat hangi devrin hangisi olduğu hakkında bir şey söylemez, ama doğrudan bir resim de vardır. Permütasyonu, devirlerini her seferinde bir eleman yazarak kurun. $k$. adımda, mevcut devri $1/(n - k + 1)$ olasılıkla kapatın. @ex:clt-records örneğindeki rekor sayısı aynı dağılıma sahiptir, çünkü $k$. konum, diğerlerinden bağımsız olarak $1/k$ olasılıkla bir rekordur. Go programı, baştaki $20\,000$ karıştırmadaki rekorları da sayar ve bunların ortalaması $7.5049$'dur; bu değer $H_{1000} = 7.4855$'e yakındır.

Tablo, @alg:lind-cycles ile hesaplanan dağılımdan kesin ortalamayı ve standart sapmayı verir.

| $n$ | $10$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- | --- |
| $H_n$ | $2.9290$ | $5.1874$ | $7.4855$ | $9.7876$ |
| $s_n$ | $1.1744$ | $1.8848$ | $2.4169$ | $2.8536$ |

İkisi sırasıyla $\log n$ ve $\sqrt{\log n}$ gibi büyür, çünkü $H_n = \log n + 0.5772 + O(1/n)$ ve $\sum 1/k^2 \to \pi^2/6$. Varyans, her biri en çok $\frac14$ olan $n$ terimin toplamıdır ve sınırsız büyür. Bu, normal bir limiti mümkün kılar, ama büyüme yavaştır.

::: algorithm alg:lind-cycles (Gösterge değişkenlerinin toplamının kesin dağılımı)
Girdi: $n$. Boş toplamın dağılımı $p = (1)$ ile başlayın. $k = 1, \ldots, n$ için, en üst indeksten aşağıya doğru, $p_j$ yerine $(1 - q) p_j + q p_{j-1}$ yazın; burada $q = 1/k$. $I_1 + \cdots + I_n$ dağılımı olan $p_0, \ldots, p_n$ değerlerini döndürün.

```go file=examples/P3/clt/clt.go region=cycles
p := make([]float64, n+1)
p[0] = 1
for k := 1; k <= n; k++ {
    q := 1 / float64(k)
    for j := k; j >= 1; j-- {
        p[j] = (1-q)*p[j] + q*p[j-1]
    }
    p[0] *= 1 - q
}
return p
```
:::

Döngü $O(n^2)$ işlem alır. Aynı dosyadaki `CycleCount` fonksiyonu bir karıştırmayı simüle eder: her devri izler, elemanlarını görülmüş diye işaretler ve devirleri sayar.

## Üçgensel diziler

Standartlaştırılmış devir sayısı $(K_n - H_n)/s_n = \sum_k (I_k - 1/k)/s_n$ olur. Terimleri $s_n$ aracılığıyla $n$'ye bağlıdır. Bu yüzden doğru çerçevede her $n$ için yeni bir terim satırı vardır.

::: definition def:lind-array (Üçgensel dizi)
$n \ge 1$ ve $1 \le k \le k_n$ için $X_{n,k}$ rastgele değişkenlerinden oluşan bir ailede her $n$ için $X_{n,1}, \ldots, X_{n,k_n}$ satırı bağımsızsa ve aşağıdaki eşitlikler sağlanıyorsa bu aileye **üçgensel dizi** (triangular array) denir:
$$ \mathbb{E} X_{n,k} = 0 , \qquad \sigma_{n,k}^2 = \mathbb{E} X_{n,k}^2 < \infty , \qquad \sum_{k=1}^{k_n} \sigma_{n,k}^2 = 1 . $$
Satır toplamı $S_n = X_{n,1} + \cdots + X_{n,k_n}$ şeklindedir; ortalaması $0$, varyansı $1$'dir.
:::

Farklı satırların terimlerinin bağımsız olması gerekmez ve farklı olasılık uzaylarında tanımlı olabilirler, çünkü yalnızca her $S_n$'nin dağılımı önemlidir. Olağan durumda, ortalamaları $\mu_k$ ve varyansları $v_k$ olan bağımsız $Y_1, Y_2, \ldots$ değişkenlerinin tek bir dizisi şu diziyi verir:
$$ X_{n,k} = \frac{Y_k - \mu_k}{s_n} , \qquad s_n^2 = \sum_{k=1}^{n} v_k , \qquad k_n = n . $$ {#eq:lind-sequence-array}
Bu bölümün dizileri şunlardır.

1. Devirler: $Y_k = I_k$, $\mu_k = 1/k$ ve $v_k = (1/k)(1 - 1/k)$.
2. Ağırlıklı işaretler: $Y_k = a_k \varepsilon_k$; burada $\varepsilon_k = \pm 1$ adil işaretlerdir ve $a_k$ gerçek ağırlıklardır, yani $\mu_k = 0$ ve $v_k = a_k^2$.
3. Tek bir ağır terim: $n$. satırda $1/(2\sqrt{n})$ ile çarpılmış $n$ adil işaret vardır; bunların toplam varyansı $\frac14$'tür. Buna ek olarak $\sqrt{3}/2$ ile çarpılmış bir adil işaret daha vardır ve varyansı $\frac34$'tür.
4. Seyrek büyük değerler: $Y_k$, $+k$ ve $-k$ değerlerinin her birini $1/(2k^2)$ olasılıkla alır, aksi hâlde $Y_k = 0$'dır. Her $Y_k$'nin ortalaması $0$, varyansı $1$'dir, yani $s_n = \sqrt{n}$.

Üçüncü dizi @eq:lind-sequence-array biçiminde değildir: $n$. satırında $n + 1$ terim vardır ve küçük terimler $n$ büyüdükçe küçülür. @fig:lind-array içindeki resim dizileri karşılaştırır.

::: figure fig:lind-array {fig=p3-lind-array width=1.0 panels=2}
(a) $n = 10$ ve $n = 1000$ için $(K_n - H_n)/s_n$ değişkeninin dağılım fonksiyonu (basamaklar), $\Phi$ ile karşılaştırılmış (kesikli çizgi). (b) Varyansın en büyük payı $\max_k \sigma_{n,k}^2$, $\log_{10} n$'e karşı; devirler, $a_k = k$ olan işaretler ve tek ağır terimli dizi için. Yalnızca sonuncusu $0$'dan uzak kalır.
:::

::: example ex:lind-shares (Varyansın en büyük payı)
Devirler için $v_1 = 0$ ve en büyük $v_k$ değeri $v_2 = \frac14$'tür, yani en büyük pay $1/(4 s_n^2)$'dir. Bu pay $n = 10$ için $0.181$, $n = 1000$ için $0.043$'tür ve $1/(4 \log n)$ gibi $0$'a yakınsar. $a_k = k$ olan işaretler için en büyük pay $n^2 / \sum_k k^2 = 6n/((n + 1)(2n + 1))$ olur, bu da $3/n$'e yakındır. Ağır dizide en büyük pay her $n$ için $\frac34$'tür. Seyrek değerlerde her pay $1/n$'dir.
:::

::: check chk:lind-arrays
1. @prop:lind-cycles ile $k = 1, 2, 3$ için $\mathbb{P}(K_3 = k)$ değerlerini hesaplayın ve $[3]$ kümesinin $6$ permütasyonunu listeleyerek değerleri kontrol edin.
2. $n = 3$ için devir dizisini @eq:lind-sequence-array biçiminde yazın. Hangi terim $0$'dır?
3. Dördüncü dizide $\operatorname{Var} Y_k = 1$ olduğunu ve $\mathbb{P}(Y_k \ne 0 \text{, bir } k > m \text{ için}) \le 1/m$ olduğunu gösterin.
:::
