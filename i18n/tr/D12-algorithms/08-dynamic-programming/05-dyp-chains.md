---
title: Zincirler ve arama ağaçları
source: content/D12-algorithms/08-dynamic-programming/05-dyp-chains.md
source_hash: "486361ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir matris çarpımının sırası

Bir $p \times q$ matrisle bir $q \times r$ matrisin okul yöntemiyle çarpımı $pqr$ sayı çarpması gerektirir. Matris çarpımı birleşmelidir, bu yüzden $A_1 A_2 \cdots A_n$ çarpımı parantezlerin her yerleşiminde aynı değere sahiptir, ama maliyet çok farklı olabilir. $A_i$, $d_{i-1} \times d_i$ boyutlu bir matris olsun. $d = (10, 100, 5, 50)$ için $(A_1 A_2) A_3$ sırasının maliyeti $10 \cdot 100 \cdot 5 + 10 \cdot 5 \cdot 50 = 7500$'dür, $A_1 (A_2 A_3)$ sırasının maliyeti ise $100 \cdot 5 \cdot 50 + 10 \cdot 100 \cdot 50 = 75\,000$'dir, yani on katı.

Toplam maliyeti en küçük olan bir parantez yerleşimini soran probleme **matris zinciri sırası** (matrix chain order) problemi denir. Bir parantez yerleşimi, yaprakları sırayla $A_1, \dots, A_n$ olan tam bir ikili ağaçtır. D1'e göre böyle $C_{n-1}$ ağaç vardır. Burada $C_k$ bir Catalan sayısıdır (@def:catalan-number, @thm:catalan-formula). $C_{n-1}$ yaklaşık $4^n / n^{3/2}$ gibi büyüdüğü için, bütün ağaçları taramak büyük $n$ için umutsuzdur. Ağacın kökü son çarpımdır: bir $k$ için $(A_1 \cdots A_k)(A_{k+1} \cdots A_n)$. İki alt ağaç, iki parçanın sıralarıdır. Bu, Catalan sayılarının indirgeme bağıntısını veren bölünmenin aynısıdır ve burada alt problemler $i \le j$ olan aralıklardır.

::: proposition prop:dyp-matrix-chain (Matris zincirleri için indirgeme bağıntısı) {lean="none: this library has not stated the cost of a parenthesization of a matrix chain yet"}
$m(i, j)$, $A_i \cdots A_j$ çarpımının en küçük maliyeti olsun. O zaman $m(i, i) = 0$ ve $i < j$ için
$$
m(i, j) = \min_{i \le k < j} \bigl(m(i, k) + m(k + 1, j) + d_{i-1} d_k d_j\bigr).
$$
Bütün $m(i, j)$ değerlerinin tablosu $O(n^3)$ adım alır ve $O(n^2)$ bellek kullanır.
:::

::: proof
$i < j$ için $A_i \cdots A_j$ çarpımı, bir $k$ için $A_i \cdots A_k$ ve $A_{k+1} \cdots A_j$ çarpımlarının son bir çarpmasıyla biter. Bunlar $d_{i-1} \times d_k$ ve $d_k \times d_j$ boyutlu matrislerdir, bu yüzden son adımın maliyeti $d_{i-1} d_k d_j$'dir. Maliyetin geri kalanı iki alt ağacın maliyetidir ve en az $m(i, k) + m(k+1, j)$ eder. Her iki sınıra da optimal alt ağaçlarla ulaşılır. $O(n^2)$ tane $(i, j)$ çifti vardır ve her biri $O(n)$ tane $k$ değerini dener. Çiftler $j - i$ artacak sırayla hesaplanmalıdır, çünkü $m(i, j)$ yalnızca daha kısa aralıkları kullanır.
:::

::: algorithm alg:dyp-matrix-chain (Matris zinciri sırası)
Girdi: $d_0, d_1, \dots, d_n$ boyutları.

1. $i = 1, \dots, n$ için $m(i, i) = 0$ olsun
2. $\ell = 2, \dots, n$ için, $i = 1, \dots, n - \ell + 1$ için:
3. $\quad$ $j = i + \ell - 1$ olsun, $m(i, j)$ değerini @prop:dyp-matrix-chain ile hesaplayın ve $s(i, j)$, minimumu veren bir $k$ olsun
4. $m(1, n)$ değerini ve sırayı döndürün: $A_1 \cdots A_n$ çarpımını $s(1, n)$ noktasında bölün ve her parçayı aynı biçimde bölün
:::

```go file=examples/D12/dynprog/chain.go region=matrix-chain
for l := 2; l <= n; l++ { // the length of the chain
    for i := 1; i+l-1 <= n; i++ {
        j := i + l - 1
        m[i][j] = -1
        for k := i; k < j; k++ { // split as (A_i ... A_k)(A_k+1 ... A_j)
            q := m[i][k] + m[k+1][j] + d[i-1]*d[k]*d[j]
            if m[i][j] < 0 || q < m[i][j] {
                m[i][j], s[i][j] = q, k
            }
        }
    }
}
```

@fig:dyp-matrix-chain, $d = (20, 5, 40, 10, 30, 5, 15)$ olan altı matris için tabloyu gösteriyor. İlk satır $0, 4000, 3000, 6500, 4250, 5625$'tir. Bu yüzden en iyi maliyet 5625'tir ve sıra $A_1(((A_2 A_3)(A_4 A_5))A_6)$'dır. Soldan sağa çarpımın maliyeti 22 500, en kötü sıranın maliyeti 51 250'dir.

::: figure fig:dyp-matrix-chain {fig=d12-dyp-matrix-chain width=0.95}
$d = (20, 5, 40, 10, 30, 5, 15)$ olan altı matris için $m(i, j)$ maliyet tablosu ve en iyi sıranın ağacı. En iyi ağacın alt ağaçlarına ait hücreler vurgu renginde gösterilmiştir. Ağacın her iç düğümü bir çarpımdır ve maliyetiyle etiketlenmiştir.
:::

## Optimal ikili arama ağaçları

$1 < 2 < \dots < n$ anahtarları üzerindeki bir ikili arama ağacı (@def:dst-bst), $k$ anahtarını, kökün derinliği 1 olmak üzere, $k$'nin derinliği kadar karşılaştırmadan sonra bulur. $k$ anahtarı $p_k$ olasılığıyla aranıyorsa, beklenen karşılaştırma sayısı şudur:
$$
\operatorname{cost}(T) = \sum_{k=1}^{n} p_k \operatorname{depth}_T(k).
$$
Maliyeti en küçük olan ikili arama ağacına $p_1, \dots, p_n$ için bir **optimal ikili arama ağacı** (optimal binary search tree) denir. Dengeli ağaç her zaman optimal değildir. $p = (0.5, 0.1, 0.4)$ olan üç anahtar için kökü 2 olan ağacın maliyeti $0.1 + 2 \cdot 0.9 = 1.9$'dur. Kökü 1, onun altında 3, onun altında 2 olan ağacın maliyeti $0.5 + 2 \cdot 0.4 + 3 \cdot 0.1 = 1.6$'dır ve bu en küçük maliyettir.

Alt problemler yine aralıklardır. $e(i, j)$, $i, \dots, j$ anahtarları ve $p_i, \dots, p_j$ ağırlıkları için bir ağacın en küçük maliyeti olsun. Boş ağaç için $e(i, i - 1) = 0$ olsun ve $w(i, j) = p_i + \dots + p_j$ olsun.

::: theorem thm:dyp-optimal-bst (Optimal ikili arama ağaçları) {lean="none: this library has not stated the expected cost of a search in a binary search tree yet"}
$1 \le i \le j \le n$ için
$$
e(i, j) = w(i, j) + \min_{i \le r \le j} \bigl(e(i, r - 1) + e(r + 1, j)\bigr).
$$
Böylece @alg:dyp-optimal-bst, optimal bir ikili arama ağacını $O(n^3)$ adımda bulur.
:::

::: proof
$i, \dots, j$ üzerindeki bir arama ağacının bir $r$ kökü vardır ve arama sırasına göre sol alt ağacı $i, \dots, r - 1$ anahtarlarını, sağ alt ağacı $r + 1, \dots, j$ anahtarlarını içerir. Bir alt ağaçtaki her anahtarın bütün ağaçtaki derinliği, alt ağaçtakinden bir fazladır. Bu yüzden ağacın maliyeti $p_r + \operatorname{cost}(L) + w(i, r-1) + \operatorname{cost}(R) + w(r+1, j)$ olur, bu da $w(i, j) + \operatorname{cost}(L) + \operatorname{cost}(R)$'dir. Kök sabitken bu değer, $L$ ve $R$ optimal olduğunda en küçüktür ve iki aralık üzerindeki her arama ağacı çifti, kökü $r$ olan bir arama ağacı verir. $r$ üzerindeki minimum o zaman $e(i, j)$'dir. $O(n^2)$ aralık vardır ve her birinde $O(n)$ kök vardır.
:::

::: algorithm alg:dyp-optimal-bst (Optimal ikili arama ağacı)
Girdi: $p_1, \dots, p_n \ge 0$ ağırlıkları.

1. $i = 1, \dots, n + 1$ için $e(i, i - 1) = 0$ ve $w(i, i - 1) = 0$ olsun
2. $\ell = 1, \dots, n$ için, $i = 1, \dots, n - \ell + 1$ için:
3. $\quad$ $j = i + \ell - 1$ ve $w(i, j) = w(i, j - 1) + p_j$ olsun
4. $\quad$ $e(i, j)$ değerini @thm:dyp-optimal-bst ile hesaplayın ve $\rho(i, j)$, minimumu veren bir $r$ kökü olsun
5. $e(1, n)$ değerini ve kökü $\rho(1, n)$ olan, alt ağaçları aynı biçimde kurulmuş ağacı döndürün
:::

```go file=examples/D12/dynprog/chain.go region=optimal-bst
for l := 1; l <= n; l++ {
    for i := 1; i+l-1 <= n; i++ {
        j := i + l - 1
        w[i][j] = w[i][j-1] + p[j]
        e[i][j] = -1
        for r := i; r <= j; r++ { // the root r: each key goes one level deeper
            q := e[i][r-1] + e[r+1][j] + w[i][j]
            if e[i][j] < 0 || q < e[i][j] {
                e[i][j] = q
            }
        }
    }
}
```

Knuth bu problemi, iki anahtar arasında kalan başarısız aramalar için de ağırlıklar ekleyerek inceledi. Bu ağırlıklar $w(i, j)$'ye eklenince aynı indirgeme bağıntısı geçerli kalır. Knuth, köklerin $\rho(i, j - 1) \le \rho(i, j) \le \rho(i + 1, j)$ olacak biçimde seçilebileceğini ispatladı. O zaman 4. adım yalnızca bu iki sınırın arasındaki kökleri dener. Tek bir $\ell$ değeri için bu kök aralıklarının uzunlukları toplamı $O(n)$ eder, böylece bütün tablo $O(n^2)$ adım alır [@knuth1971].

::: check chk:dyp-chains
1. $d = (5, 10, 3, 12, 5)$ için en iyi sırayı ve maliyetini bulun.
2. Altı matrisli bir zincirin kaç sırası vardır?
3. $p = (0.2, 0.2, 0.6)$ ağırlıkları için optimal bir arama ağacı bulun.
:::
