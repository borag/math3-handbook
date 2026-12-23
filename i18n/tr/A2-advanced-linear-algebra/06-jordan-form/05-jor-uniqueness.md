---
title: Teklik ve benzerlik
source: content/A2-advanced-linear-algebra/06-jordan-form/05-jor-uniqueness.md
source_hash: "9132e07a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Jordan tabanının birçok seçimi vardır ama blokların yoktur. Blokları $T - \lambda$ operatörünün kuvvetlerinin rankları sayar. $F$ içindeki her $\lambda$ ve her $k \geq 0$ için şunu yazalım:
$$ r_k(\lambda) = \operatorname{rank} (T - \lambda)^k, \qquad r_0(\lambda) = n. $$
Bu sayılar yalnızca $T$'ye bağlıdır, bir tabana bağlı değildir.

::: theorem thm:jor-uniqueness (Jordan biçiminin tekliği)
$J$, $T$'nin bir Jordan biçimi olsun, $\lambda$, $F$ içinde olsun ve $k \geq 1$ olsun. $J$'nin özdeğeri $\lambda$ olan ve boyutu en az $k$ olan blokların sayısı şudur:
$$ r_{k-1}(\lambda) - r_k(\lambda), $$
boyutu tam $k$ olanların sayısı ise $r_{k-1}(\lambda) - 2 r_k(\lambda) + r_{k+1}(\lambda)$ olur. Yani $T$'nin iki Jordan biçiminin blokları aynıdır, yalnızca sıraları farklıdır.
:::

::: proof
$(J - \lambda I)^k$ matrisi, $J_{k_j}(\mu_j - \lambda)^k$ bloklarından oluşan blok köşegen bir matristir. Rankı, blokların ranklarının toplamıdır. $\mu_j \neq \lambda$ ise blok tersinirdir ve her $k$ için rankı $k_j$'dir. $\mu_j = \lambda$ ise blok $N_{k_j}^k$ olur. Bu blok, $i > k$ için $e_i$'yi $e_{i-k}$'ye, $i \leq k$ için $0$'a gönderir. Dolayısıyla rankı $\max(k_j - k, 0)$'dır. $r_{k-1}(\lambda) - r_k(\lambda)$ farkında tersinir bloklar birbirini götürür. $\mu_j = \lambda$ olan bir blok $\max(k_j - k + 1, 0) - \max(k_j - k, 0)$ ekler. Bu değer $k_j \geq k$ ise $1$, değilse $0$'dır. Bu, ilk formülü ispatlar. İkinci formül, $k$ için ilk formülden $k + 1$ için ilk formülün çıkarılmasıdır.
:::

::: lean thm:jor-uniqueness
:::

Nilpotent bir $N$ için teorem, @prop:jor-dot-rows ile söylenenin aynısını yeniden söyler: nokta diyagramının $k$. satırında $r_{k-1} - r_k$ nokta vardır. $r_0(\lambda), r_1(\lambda), \dots$ rank dizisi azalır ve $n - a_\lambda$ değerinde durur. Burada $a_\lambda$, $\lambda$'nın cebirsel katlılığıdır. Dizinin farkları da azalır, çünkü boyutu en az $k$ olan blokların sayısı $k$ ile birlikte azalır.

::: example ex:jor-uniqueness (Açılıştaki matrisler)
Bölüm açılışındaki $N_1$ ve $N_2$ için kuvvetlerin rankları $4, 2, 0$ ve $4, 1, 0$'dır. $N_1$ için nokta diyagramının satırlarında $2$ ve $2$ nokta vardır, yani $N_1 = J_2(0) \oplus J_2(0)$. $N_2$ için satırlarda $3$ ve $1$ nokta vardır, yani $N_2 = J_2(0) \oplus J_1(0) \oplus J_1(0)$. İki matrisin Jordan biçimleri farklıdır.
:::

Benzer matrislerin rankları aynı olduğundan, Jordan biçimleri de aynıdır. Karşıtı da doğrudur, çünkü bir matris kendi Jordan biçimlerinin her birine benzerdir. Bu, açılıştaki benzerlik sorusunu yanıtlar.

::: theorem thm:jor-similarity (Benzerlik testi) {lean="none: the proof needs the Jordan form of both matrices and a bridge from ranks of matrices to ranks of operators, and it is long"}
$A$ ve $B$, karakteristik polinomları $F$ üzerinde parçalanan $n \times n$ matrisler olsun. Aşağıdakiler denktir.

1. $A$ ve $B$ benzerdir.
2. Blokların sırası farkıyla $A$ ile $B$'nin Jordan biçimi aynıdır.
3. $\chi_A = \chi_B$ ve $\chi_A$'nın her $\lambda$ kökü ile $1$'den $n$'ye kadar her $k$ için $\operatorname{rank} (A - \lambda I)^k = \operatorname{rank} (B - \lambda I)^k$ olur.
:::

::: proof
$B = P^{-1} A P$ ise $(B - \lambda I)^k = P^{-1} (A - \lambda I)^k P$ olur, dolayısıyla ranklar ve karakteristik polinomlar aynıdır. Bu, 1 ⇒ 3'ü verir. 3 verildiğinde @thm:jor-uniqueness aynı ranklardan aynı blokları okur ve $\chi_A$'nın köklerinden başka özdeğer yoktur. Bu, 3 ⇒ 2'yi verir. 2 verildiğinde $A$ ve $B$ aynı bir $J$ Jordan matrisine benzerdir, dolayısıyla birbirlerine benzerdir. Bu, 2 ⇒ 1'i verir.
:::

Test hiçbir taban gerektirmez. Özdeğerlere ve bazı ranklara ihtiyaç duyar ve $\mathbb{Q}$ üzerinde ikisi de kesin olarak hesaplanabilir. $k > a_\lambda$ için ranklar bir şey katmaz, çünkü dizi o noktada durmuştur.

::: algorithm alg:jor-structure (Ranklardan Jordan yapısı)
1. her özdeğer $\lambda$ için
2. | $r_0 = n$, $r_1 = \operatorname{rank}(A - \lambda I)$, $r_2, \dots$ değerlerini art arda iki değer eşit olana kadar hesaplayın
3. | $k = 1, 2, \dots$ için boyutu en az $k$ olan $r_{k-1} - r_k$ tane $J_\cdot(\lambda)$ bloğu vardır
4. | dolayısıyla boyutu tam $k$ olan $(r_{k-1} - r_k) - (r_k - r_{k+1})$ tane blok vardır
5. tüm $\lambda$ için boyutların toplamı $n$'den küçükse $\chi_A$ cisim üzerinde parçalanmaz, durun
6. blokları döndürün
:::

`examples/A2/jordan` paketi bunu $\mathbb{Q}$ üzerinde, `examples/A2/minpoly` paketinden gelen kesin ranklarla çalıştırır. Merkezî adım, rank dizisinden blok boyutlarının sayılmasıdır.

```go file=examples/A2/jordan/jordan.go region=structure
// atLeast[k] = r_{k-1} - r_k is the number of blocks of size at least k (k >= 1).
atLeast := make([]int, len(r)+1)
for k := 1; k < len(r); k++ {
    atLeast[k] = r[k-1] - r[k]
}
var sizes []int
for k := len(r) - 1; k >= 1; k-- {
    for range atLeast[k] - atLeast[k+1] { // blocks of size exactly k
        sizes = append(sizes, k)
    }
}
```

::: example ex:jor-rank-data (Ranklardan bir Jordan biçimi)
$7 \times 7$ bir $A$ matrisi için $\chi_A = (x - 1)^5 (x + 3)^2$ olsun. $\lambda = 1$ için $(A - I)^k$ matrislerinin rankları $7, 4, 3, 2, 2$'dir. $\lambda = -3$ için $(A + 3I)^k$ matrislerinin rankları $7, 6, 5, 5$'tir. $\lambda = 1$ için $3, 1, 1$ farkları şunu söyler: boyutu en az $1$ olan üç blok, boyutu en az $2$ olan bir blok, boyutu en az $3$ olan bir blok vardır. Yani bloklar $J_3(1)$, $J_1(1)$ ve $J_1(1)$'dir ve $3 + 1 + 1 = 5$ olur. $\lambda = -3$ için $1, 1$ farkları tek bir $J_2(-3)$ bloğu verir. Böylece şu sonuç çıkar:
$$ A \sim J_3(1) \oplus J_1(1) \oplus J_1(1) \oplus J_2(-3), \qquad m_A = (x - 1)^3 (x + 3)^2. $$
:::

Nilpotent matrisler için teorem benzerlik sınıflarını sayar. Nilpotent bir $n \times n$ matrisin tek özdeğeri $0$'dır ve blok boyutları $k_1 \geq k_2 \geq \dots$ toplamı $n$ olan sayılardır: $n$'nin bir [bölüntü]{.idx}sü. Her bölüntü, bir Jordan matrisinin boyutları olarak ortaya çıkar ve farklı bölüntüler benzer olmayan matrisler verir.

::: corollary cor:jor-nilpotent-classes (Nilpotent sınıflar ve bölüntüler) {lean="none: Mathlib has the partitions of n, but not their link with the similarity classes of nilpotent matrices"}
Bir $F$ cismi üzerindeki nilpotent $n \times n$ matrislerin benzerlik sınıfları, $n$'nin bölüntülerine birebir karşılık gelir. Sınıfların sayısı $n$'nin bölüntü sayısı $p(n)$'dir ve $F$'ye bağlı değildir.
:::

$n = 4$ için $p(4) = 5$ sınıf vardır, bunlar @fig:jor-opening içindeki beş matristir. $n = 1, \dots, 7$ için sayılar $1, 2, 3, 5, 7, 11, 15$'tir. Nokta diyagramı ikinci bir karşılığı görünür kılar: sütunlar blok boyutlarını, satırlar $r_{k-1} - r_k$ sayılarını verir. $n$'nin her bölüntüsü, tek bir diyagramın satır uzunluklarının listesidir. Dolayısıyla nilpotent bir matrisin rank verileri, sınıfını adlandırmanın başka bir yoludur.

::: pitfall pit:jor-charmin (Karakteristik ve minimal polinomlar yetmez)
$n \leq 3$ için $\chi_A$ ve $m_A$ polinomları Jordan biçimini belirler, dolayısıyla benzerliği de belirler. $n = 4$'ten itibaren belirlemezler: açılıştaki $N_1$ ve $N_2$ ikisini de paylaşır. Nedeni şudur: $\chi_A$ her $\lambda$ için blok boyutlarının toplamını, $m_A$ ise en büyüğünü verir. $n \leq 3$ için bu iki sayı bölüntüyü belirler. $4 = 2 + 2 = 2 + 1 + 1$ için belirlemez.
:::

::: check chk:jor-uniqueness
$\begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ ve $\begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ benzer midir? $A - I$ matrisinin ranklarını kullanın.
:::
