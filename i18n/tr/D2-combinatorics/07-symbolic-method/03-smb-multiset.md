---
title: Çoklu kümeler, kümeler ve devirler
source: content/D2-combinatorics/07-symbolic-method/03-smb-multiset.md
source_hash: "31cecef8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizi, terimlerinin sırasını korur. Bir tam sayının bölüntüsü, parçalarının sırası unutulmuş bir bileşimdir ve bir kolye bir çember boyunca okunan, ilk boncuğu olmayan bir boncuk dizisidir. Bu kısım, bu nesneler için yapıları verir: çoklu kümeler, farklı nesnelerden oluşan kümeler ve devirler. Bu yapıların üreteç fonksiyonlar üzerindeki işlemleri, her $k$ için $B(x^k)$ serisini ve formal üstel ile logaritmayı kullanır.

## Formal üstel ve logaritma

$A(x)$, sabit terimi 0 olan bir formal kuvvet serisi olsun. O zaman $A^k$ içinde $x^k$'nin altında terim yoktur, bu yüzden şu toplamlar formal kuvvet serileridir:
$$ \exp A = \sum_{k \ge 0} \frac{A^k}{k!} , \qquad \log \frac{1}{1 - A} = \sum_{k \ge 1} \frac{A^k}{k} $$ {#eq:smb-exp-log}
Her birinde $x^n$'nin katsayısı $k \le n$ üzerinden alınan sonlu bir toplamdır. $A = x$ için ilki, @prop:gf-exp-add içindeki $E(x)$ serisidir.

::: lemma lem:smb-exp-log (exp ve log için kurallar) {lean="none: needs `exp` and `log` of power series under `subst`; `log` is not in Mathlib"}
$A$ ve $B$, sabit terimi 0 olan formal kuvvet serileri olsun.

1. $\exp(A + B) = \exp A \cdot \exp B$.
2. $(\exp A)' = A' \exp A$.
3. $\exp \bigl( \log \frac{1}{1 - A} \bigr) = \frac{1}{1 - A}$.
:::

::: proof
1. Formal serilerin değişmeli halkasında binom teoremine göre $(A + B)^n/n! = \sum_{k=0}^{n} \frac{A^k}{k!} \frac{B^{n-k}}{(n-k)!}$ olur. $n$ üzerinden toplayın ve her $x^m$'nin katsayılarını karşılaştırın. Bu katsayılar sonlu toplamlardır.
2. @prop:gf-derivative içindeki çarpım kuralına göre $(A^k)' = k A^{k-1} A'$ olur. Böylece $(\exp A)' = \sum_{k \ge 1} A^{k-1} A'/(k-1)! = A' \exp A$ elde edilir.
3. $L = \log \frac{1}{1 - A}$ olsun. O zaman $L' = \sum_{k \ge 1} A^{k-1} A' = A'/(1 - A)$ olur. $G = (1 - A) \exp L$ olsun. Madde 2 gereğince $G' = -A' \exp L + (1 - A) L' \exp L = 0$ bulunur. Türevi 0 olan bir seri kendi sabit terimine eşittir, çünkü $n \ge 1$ için $n g_n = 0$ olur. Dolayısıyla $G = 1$ olur.
:::

## Çoklu kümeler

::: definition def:smb-multiset (Çoklu küme yapısı)
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. $\mathcal{B}$'nin nesnelerinden oluşan sonlu çoklu kümelerin $\operatorname{MSET}(\mathcal{B})$ sınıfına **çoklu küme yapısı** (multiset construction) denir. Böyle bir çoklu küme, her $\beta \in \mathcal{B}$ için bir $m_\beta \ge 0$ katlılığı seçmektir, öyle ki yalnızca sonlu sayıda $m_\beta$ sıfırdan farklıdır. Çoklu kümenin büyüklüğü $\sum_\beta m_\beta \lvert \beta \rvert$ toplamıdır.
:::

::: lean def:smb-multiset
:::

Bir çoklu küme, D1'deki anlamıyla bir [[multiset-selection|çoklu küme]]dir: bir nesnenin tekrar edebildiği ve sıranın önemli olmadığı bir topluluk. @fig:smb-multiset içindeki resim, ağaçlardan oluşan bir çoklu kümeyi gösterir.

::: figure fig:smb-multiset {fig=d2-smb-multiset width=0.85}
Köklü ağaçlardan oluşan bir sınıftan alınan, büyüklüğü 10 olan bir çoklu küme. Büyüklük, köşe sayısıdır. Ağaçlar türlerine göre gruplanmıştır, her tür kendi renginde gösterilir ve katlılığı $m_\beta$ grubun altında yazılır. Her $\beta$ türü, @eq:smb-multiset içindeki $1/(1 - x^{\lvert \beta \rvert})$ çarpanını verir ve çoklu küme bu çarpandan $x^{m_\beta \lvert \beta \rvert}$ terimini alır.
:::

::: theorem thm:smb-multiset (Çoklu küme yapısı) {lean="none: needs Euler products over an infinite class, and `exp`/`log`"}
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. O zaman $\operatorname{MSET}(\mathcal{B})$ bir sınıftır ve üreteç fonksiyonu şudur:
$$ \operatorname{MSET}(\mathcal{B})(x) = \prod_{n \ge 1} \frac{1}{(1 - x^n)^{b_n}} = \exp \Bigl( \sum_{k \ge 1} \frac{B(x^k)}{k} \Bigr) . $$ {#eq:smb-multiset}
:::

::: proof
$N$'yi sabitleyin. Büyüklüğü en çok $N$ olan bir çoklu kümede, $\lvert \beta \rvert > N$ olan her $\beta$ için $m_\beta = 0$ olur. Yani çoklu küme, $\lvert \beta \rvert \le N$ olan sonlu sayıda $\beta$'nın katlılıklarının seçimidir ve her katlılık en çok $N$'dir. Bu yüzden her büyüklükte sonlu sayıda çoklu küme vardır.

Tek bir $\beta$ nesnesi için $m_\beta$ seçimleri bir sınıf oluşturur. Bu sınıf $\operatorname{SEQ}(\{\beta\})$ ile izomorftur ve serisi $1/(1 - x^{\lvert \beta \rvert})$ olur. Büyüklüğü en çok $N$ olan bir çoklu küme, $\lvert \beta \rvert \le N$ olan her $\beta$ için bir katlılıktan oluşan bir demettir. @thm:smb-sum-product gereğince çoklu kümelerin serisi, $x^N$'ye kadar $1/(1 - x^{\lvert \beta \rvert})$ çarpanlarının sonlu çarpımıyla aynıdır. $1/(1 - x^n)$ çarpanından $b_n$ tane vardır ve $n > N$ olan çarpanlar $x^N$'ye kadar olan terimleri değiştirmez. $N$ keyfî olduğundan, @eq:smb-multiset içindeki çarpım elde edilir.

İkinci biçim için, @lem:smb-exp-log içindeki madde 3, $A = x^n$ ile $1/(1 - x^n) = \exp \bigl( \sum_{k \ge 1} x^{nk}/k \bigr)$ verir. Madde 1 gereğince bu çarpanların $n = N$'ye kadar olan çarpımı, şu ifadenin üstelidir:
$$ \sum_{n=1}^{N} b_n \sum_{k \ge 1} \frac{x^{nk}}{k} = \sum_{k \ge 1} \frac{1}{k} \sum_{n=1}^{N} b_n x^{nk} , $$
Bu ifade, $x^N$'ye kadar $\sum_k B(x^k)/k$ ile aynıdır.
:::

@eq:smb-multiset içindeki sağ taraftaki seri, $B$'nin [Pólya üsteli]{.idx}dir. Bu seri $\exp B(x)$ değildir. $k \ge 2$ olan terimler tekrar eden nesneler için gereken düzeltmeyi yapar ve Bölüm 8, düz $\exp B(x)$ serisinin etiketli nesnelerden oluşan kümeleri saydığını gösterir. İlk örnek tam sayı bölüntüleridir.

::: corollary cor:smb-partitions-again (Çoklu küme olarak bölüntüler) {lean="none: rests on the log derivative of the Euler product"}
$\mathcal{I}$, pozitif tam sayıların sınıfı olsun. O zaman $\operatorname{MSET}(\mathcal{I})$ tam sayı bölüntülerinin sınıfıdır ve serisi @eq:gf-euler-product ile verilen Euler çarpımıdır. Ayrıca şu eşitlik geçerlidir:
$$ n \, p(n) = \sum_{k=1}^{n} \sigma(k) \, p(n - k) \qquad (n \ge 1) , $$ {#eq:smb-sigma-recurrence}
burada $\sigma(k)$, $k$'nin bölenlerinin toplamıdır.
:::

::: proof
$n$'nin bir bölüntüsü, toplamı $n$ olan pozitif tam sayılardan oluşan bir çoklu kümedir. Burada her $n \ge 1$ için $b_n = 1$ olur, bu yüzden @eq:smb-multiset eşitliği $\prod_n 1/(1 - x^n)$ verir. İndirgeme bağıntısı, aşağıdaki @alg:smb-polya-exp algoritmasının $b_d = 1$ durumudur ve orada $c_k = \sum_{d \mid k} d = \sigma(k)$ olur.
:::

$n = 4$ için @eq:smb-sigma-recurrence, $4 \cdot 5 = 1 \cdot 3 + 3 \cdot 2 + 4 \cdot 1 + 7 \cdot 1$ biçimini alır. @eq:smb-multiset içindeki çarpım biçimi ispatlar için iyidir, üstel biçim ise katsayılar için hızlı bir indirgeme bağıntısı verir.

::: algorithm alg:smb-polya-exp (Pólya üsteli)
1. girdi: bir $\mathcal{B}$ sınıfının $b_1, \dots, b_N$ sayıları
2. $k = 1, \dots, N$ için:
3. | $c_k \gets \sum_{d \mid k} d \, b_d$
4. $a_0 \gets 1$
5. $n = 1, \dots, N$ için:
6. | $a_n \gets \frac{1}{n} \sum_{k=1}^{n} c_k \, a_{n-k}$
7. $\operatorname{MSET}(\mathcal{B})$ sınıfının $a_0, \dots, a_N$ sayılarını döndürün
:::

$L = \sum_k B(x^k)/k$ olsun, böylece çoklu kümelerin serisi $M = \exp L$ olur. O zaman şu eşitlik geçerlidir:
$$ x L'(x) = \sum_{k \ge 1} x^k B'(x^k) = \sum_{k \ge 1} \sum_{d \ge 1} d \, b_d \, x^{dk} = \sum_{n \ge 1} c_n x^n , $$
ve @lem:smb-exp-log içindeki madde 2 gereğince $x M' = (x L') M$ olur. İki tarafta $x^n$'nin katsayılarının eşitliği 6. satırdır. Algoritma tam sayılar üzerinde yaklaşık $N^2$ işlem kullanır ve her $a_n$ bir tam sayı çıkar. `examples/D2/symbolic` içinde ilk döngü, $d \, b_d$ değerini $d$'nin her katına ekler:

```go file=examples/D2/symbolic/symbolic.go region=polyaexp
c := zeros(len(b))
for d := 1; d < len(b); d++ {
    db := new(big.Int).Mul(big.NewInt(int64(d)), b[d])
    for k := d; k < len(b); k += d {
        c[k].Add(c[k], db) // c_k is the sum of d b_d over d | k
    }
}
return eulerTransform(c) // n a_n = c_1 a_{n-1} + ... + c_n a_0
```

## Farklı nesnelerden oluşan kümeler

::: definition def:smb-powerset (Kuvvet kümesi yapısı)
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. Bir alt kümenin büyüklüğü elemanlarının büyüklüklerinin toplamı alınarak, $\mathcal{B}$'nin sonlu alt kümelerinin $\operatorname{PSET}(\mathcal{B})$ sınıfına **kuvvet kümesi yapısı** (powerset construction) denir.
:::

::: lean def:smb-powerset
:::

Bir alt küme, her $m_\beta \in \{0, 1\}$ olan bir çoklu kümedir. Böylece $\beta$'nın çarpanı $1 + x^{\lvert \beta \rvert}$ olur ve aynı ispat sonraki teoremi verir. Bunu kontrol etmeniz @exr:smb-powerset-proof alıştırmasında istenir.

::: theorem thm:smb-powerset (Kuvvet kümesi yapısı) {lean="none: this library has only the product for classes with finitely many objects, not the general formula"}
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. O zaman şu eşitlik geçerlidir:
$$ \operatorname{PSET}(\mathcal{B})(x) = \prod_{n \ge 1} (1 + x^n)^{b_n} = \exp \Bigl( \sum_{k \ge 1} \frac{(-1)^{k-1}}{k} B(x^k) \Bigr) . $$ {#eq:smb-powerset}
:::

$\mathcal{B} = \mathcal{I}$ için bu, parçaları farklı olan bölüntülerin $\prod_n (1 + x^n)$ serisidir (@eq:gf-distinct-product). Sözlüğün diliyle, parçaları tek sayı olan bölüntülerle parçaları farklı olan bölüntülerin aynı sayıda olduğunu söyleyen Euler teoremi (@thm:odd-equals-distinct), tek sayıların $\operatorname{MSET}$'inin ve bütün pozitif tam sayıların $\operatorname{PSET}$'inin izomorf sınıflar olduğunu söyler.

## Devirler

::: definition def:smb-cycle (Devir yapısı)
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun. $\mathcal{B}$'nin bir devri, dönme farkıyla belirlenen, $k \ge 1$ olan bir $(\beta_1, \dots, \beta_k)$ dizisidir: $(\beta_1, \dots, \beta_k)$ ve $(\beta_{j+1}, \dots, \beta_k, \beta_1, \dots, \beta_j)$ dizileri aynı devri verir. Her devrin büyüklüğü dizisinin büyüklüğü olmak üzere, bu devirlerin $\operatorname{CYC}(\mathcal{B})$ sınıfına **devir yapısı** (cycle construction) denir.
:::

::: lean def:smb-cycle
:::

::: theorem thm:smb-cycle (Devir yapısı) {lean="none: needs `log` of power series and the Möbius computation"}
$\mathcal{B}$, $b_0 = 0$ olan bir sınıf olsun ve $\varphi$ Euler fonksiyonu olsun. O zaman şu eşitlik geçerlidir:
$$ \operatorname{CYC}(\mathcal{B})(x) = \sum_{k \ge 1} \frac{\varphi(k)}{k} \log \frac{1}{1 - B(x^k)} . $$ {#eq:smb-cycle}
:::

::: proof
$k \ge 1$'i sabitleyin ve $\rho$ dönmesi $(\beta_1, \dots, \beta_k)$ dizisini $(\beta_2, \dots, \beta_k, \beta_1)$ dizisine göndersin. $k$ terimli devirler, dizilerin $\rho$'nun kuvvetleri altındaki sınıflarıdır. Bir $s$ dizisi için, $\rho^j s = s$ olan $j \in \{0, \dots, k-1\}$ kümesi $k$ modülünde toplamaya göre kapalıdır. $d$, bu kümenin en küçük pozitif elemanı olsun; küme $\{0\}$ ise $d = k$ olsun. O zaman $d$, $k$'yi böler ve küme $d$'nin katlarından oluşur. Dolayısıyla $s, \rho s, \dots, \rho^{d-1} s$ birbirinden farklıdır ve $s$'nin devrinde $d$ dizi vardır ve her biri $k/d$ dönmeyle sabit kalır. Böylece her devir, $\rho^j s = s$ olan tam olarak $k$ tane $(s, j)$ ikilisi verir ve $k$ terimli devirler bu ikililerin $1/k$ katıdır.

İkilileri $j$'ye göre sayın. $g = \gcd(j, k)$ olsun. Bir dizi, indisler $k$ modülünde alınmak üzere, ancak ve ancak her $i$ için $\beta_i = \beta_{i+g}$ ise $\rho^j$ ile sabit kalır, çünkü $j$'nin $k$ modülündeki katları $g$'nin katlarıdır. Böyle bir dizi, $k/g$ kez tekrarlanan $g$ terimli bir bloktur ve serisi $B(x^{k/g})^g$ olur. $\gcd(j, k) = g$ olan $j$'ler, $\gcd(j', k/g) = 1$ olan $g j'$ biçimindedir ve bunlardan $\varphi(k/g)$ tane vardır. $d = k/g$ ile $k$ terimli devirlerin serisi şudur:
$$ \frac{1}{k} \sum_{d \mid k} \varphi(d) \, B(x^d)^{k/d} . $$
$k$ üzerinden toplayın ve $k = dm$ koyun. Bu, $\sum_{d \ge 1} \frac{\varphi(d)}{d} \sum_{m \ge 1} \frac{B(x^d)^m}{m}$ verir ve bu, @eq:smb-exp-log gereğince @eq:smb-cycle eşitliğidir.
:::

İspatın ilk paragrafı, Bölüm 10'un her sonlu grup için ispatladığı [Burnside lemması]{.idx}nın bir durumudur. İkili [kolyeler]{.idx} için, yani $B(x) = 2x$ olan $\operatorname{CYC}(\mathcal{Z} + \mathcal{Z})$ için, @eq:smb-cycle içinde $x^n$'nin katsayısı şudur:
$$ \frac{1}{n} \sum_{d \mid n} \varphi(d) \, 2^{n/d} , $$ {#eq:smb-necklaces}
ve bu değer $n = 6$ için $(64 + 8 + 2 \cdot 4 + 2 \cdot 2)/6 = 14$'tür. Bölüm 10, kolyeleri dönme ve yansıma farkıyla ve çok renkli boncuklarla sayar.

::: check chk:smb-multiset
1. $p(0), \dots, p(4)$ değerlerinden 5'in bölüntü sayısını bulmak için @alg:smb-polya-exp algoritmasını kullanın.
2. Bir $\mathcal{B}$ sınıfında büyüklüğü 1 olan iki nesne var ve başka büyüklükte nesne yok. $\operatorname{MSET}(\mathcal{B})$ içinde büyüklüğü 3 olan kaç nesne vardır, $\operatorname{PSET}(\mathcal{B})$ içinde kaç nesne vardır?
3. Uzunluğu 4 olan ikili kolyeleri saymak için @eq:smb-necklaces formülünü kullanın ve kolyeleri listeleyin.
:::
