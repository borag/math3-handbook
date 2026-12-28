---
title: "Dik eşleme takibi"
source: content/C6-signal-processing/09-sparse-representations/07-sprs-greedy.md
source_hash: "afd6ce6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açgözlü bir yöntem desteği her seferinde bir indis ekleyerek kurar. $y$'nin açıklanmamış kısmına en iyi uyan sütunu alır, sonra seçilmiş bütün sütunları olabildiğince iyi kullanır.

::: definition def:sprs-pursuit (Dik eşleme takibi) {lean="none: orthogonal matching pursuit is an algorithm with a choice of a column and a least squares solve in each step, which the Lean files do not model"}
$A$ bir sözlük ve $y \in \mathbb{K}^m$ olsun. **Dik eşleme takibi** (orthogonal matching pursuit) $S_0 = \emptyset$, $x^{(0)} = 0$ ve $r_0 = y$ ile başlar. $r_{n-1} \ne 0$ olduğu sürece $n$ numaralı adım şunları yapar.

1. $|\langle a_j, r_{n-1} \rangle|$'i en büyük yapan bir $j_n$ indisi seçin ve $S_n = S_{n-1} \cup \{j_n\}$ alın.
2. $x^{(n)}$, desteği $S_n$ içinde olan ve $\lVert y - A x^{(n)} \rVert$'yi en küçük yapan vektör olsun.
3. $r_n = y - A x^{(n)}$ alın. Buna *artık* denir.
:::

İkinci adım bir en küçük kareler problemidir, dolayısıyla $A x^{(n)}$, $y$'nin seçilmiş sütunların gerdiği uzay üzerine izdüşümüdür. Artık bu sütunlara ortogonaldir: $j \in S_n$ için $\langle a_j, r_n \rangle = 0$'dır (@thm:hilb-decomposition). Bunun üç sonucu vardır.

- $r_n \ne 0$ olduğu sürece bir sütunun $r_n$ ile çarpımı sıfırdan farklıdır, çünkü sütunlar $\mathbb{K}^m$'yi gerer. Demek ki her adım yeni bir indis seçer.
- Yeni sütun eski sütunların gerdiği uzayda değildir, çünkü onlar $r_n$'ye ortogonaldir, o ise değildir. Demek ki seçilmiş sütunlar bağımsızdır ve en küçük kareler probleminin yalnız bir çözümü vardır.
- En çok $m$ adımdan sonra artık $0$'dır.

::: example ex:sprs-pursuit-hand (Elle iki adım)
Sütunlar $a_1 = (1,0,0)$, $a_2 = (0,1,0)$, $a_3 = (0,0,1)$, $a_4 = \frac13(1,2,2)$ ve $y = (3, 2, 2)$ olsun.

Adım 1. $r_0 = y$'nin sütunlarla çarpımları $3, 2, 2$ ve $\frac13(3 + 4 + 4) = \frac{11}{3}$'tür. En büyüğü sonuncusudur, dolayısıyla $S_1 = \{4\}$ olur. İzdüşüm $\frac{11}{3} a_4 = \frac{11}{9}(1, 2, 2)$ ve $r_1 = \frac19(16, -4, -4)$'tür.

Adım 2. $r_1$'in çarpımları $\frac{16}{9}, -\frac49, -\frac49, 0$'dır, dolayısıyla $S_2 = \{1, 4\}$ olur. En küçük kareler probleminin kesin çözümü $y = 2a_1 + 3a_4$'tür, dolayısıyla $r_2 = 0$ ve $x^{(2)} = (2, 0, 0, 3)$ olur.

$a_4$'ün katsayısı ikinci adımda $\frac{11}{3}$'ten $3$'e değişti. *Eşleme takibi* denen daha eski yöntem birinci katsayıyı korur ve her adımda yalnızca $\langle a_j, r \rangle a_j$'yi çıkarır.
:::

::: algorithm alg:sprs-pursuit (Dik eşleme takibi)
Program, seçilmiş sütunların gerdiği uzayın bir ortonormal `q` tabanını her yeni sütun için bir Gram-Schmidt adımıyla genişletir. `t` sayıları seçilmiş sütunları bu tabanda yazar ve sonunda geriye doğru yerine koyma katsayıları verir.

```go file=examples/C6/sparse/pursuit.go region=pursuit
// Pursuit runs orthogonal matching pursuit on y with the unit columns a,
// for at most k steps, and stops when the residual or its largest product with
// a column has size at most tol.
func Pursuit(a [][]complex128, y []complex128, k int, tol float64) []complex128 {
    r := append([]complex128(nil), y...)
    var set []int           // the chosen columns
    var q, t [][]complex128 // a[set[l]] is the sum of t[l][i] q[i]
    var c []complex128      // c[i] is the product of q[i] and y
    for len(set) < k && Norm(r) > tol {
        best, size := 0, -1.0
        for j := range a {
            if p := cmplx.Abs(Dot(a[j], r)); p > size {
                best, size = j, p
            }
        }
        if size <= tol {
            break // the residual is orthogonal to all columns
        }
        u, row := append([]complex128(nil), a[best]...), []complex128(nil)
        for _, qi := range q {
            p := Dot(qi, u)
            sub(u, p, qi)
            row = append(row, p)
        }
        d := complex(Norm(u), 0)
        for i := range u {
            u[i] /= d
        }
        p := Dot(u, r)
        sub(r, p, u)
        set, q, t, c = append(set, best), append(q, u), append(t, append(row, d)), append(c, p)
    }
    x := make([]complex128, len(a))
    for l := len(set) - 1; l >= 0; l-- { // back substitution
        x[set[l]] = c[l] / t[l][l]
        for i := range l {
            c[i] -= x[set[l]] * t[l][i]
        }
    }
    return x
}
```
:::

Bir adım, sütunlarla çarpımlar için yaklaşık $2mN$, Gram-Schmidt adımı için $4mn$ işleme mal olur. Demek ki $k$, $N$ ile karşılaştırıldığında küçük olduğunda $k$ adım yaklaşık $2kmN$ işleme mal olur. Program, yuvarlama hataları ve $y$'deki gürültü nedeniyle, $0$ yerine küçük bir toleransta durur.

## Açgözlü seçim ne zaman doğrudur

::: theorem thm:sprs-pursuit (Dik eşleme takibiyle tam geri kazanma) {lean="none: the exact recovery by orthogonal matching pursuit needs the algorithm of def:sprs-pursuit, which the Lean files do not model"}
$A$, eşevreliliği $\mu > 0$ olan bir sözlük olsun. $y = Ax$, $k = \lVert x \rVert_0 \ge 1$ olsun ve şu koşul sağlansın:
$$ k < \frac12 \Big( 1 + \frac1\mu \Big) . $$ {#eq:sprs-pursuit-condition}
O zaman dik eşleme takibi her adımda $\operatorname{supp} x$'in bir indisini seçer ve tam $k$ adımdan sonra $x^{(k)} = x$ ile durur.
:::

::: proof
$S = \operatorname{supp} x$ olsun. $S_{n-1} \subseteq S$ ve $r_{n-1} \ne 0$ olduğunu varsayalım. Bu, $n = 1$ için doğrudur. O zaman, desteği $S$ içinde olan bir $c \ne 0$ vektörüyle $r_{n-1} = Ax - Ax^{(n-1)} = Ac$ olur. $i \in S$, $|c_i|$'si en büyük olan bir indis olsun. Bu $i$ için şu geçerlidir:
$$ |\langle a_i, r_{n-1} \rangle| \ge |c_i| - \sum_{j \in S, \, j \ne i} |c_j| |\langle a_i, a_j \rangle| \ge |c_i| \big( 1 - (k-1)\mu \big) . $$
$l \notin S$ için $|\langle a_l, r_{n-1} \rangle| \le \sum_{j \in S} |c_j| |\langle a_l, a_j \rangle| \le |c_i| k\mu$ elde ederiz. @eq:sprs-pursuit-condition koşulu $(2k - 1)\mu < 1$, yani $k\mu < 1 - (k-1)\mu$ olduğunu söyler. Demek ki en büyük çarpım $S$'nin bir indisine aittir ve $S_n \subseteq S$ olur.

Seçilen indisler birbirinden farklıdır, dolayısıyla yöntem en çok $k$ adım atar. Daha erken duramaz. $n < k$ ile $r_n = 0$ ise $x^{(n)}$, $y$'nin sıfırdan farklı elemanlarının sayısı $k$'den az olan bir gösterimidir ve bu, @thm:sprs-uniqueness ile çelişir. Demek ki $S_k = S$'dir. O zaman $x$'in kendisinin desteği $S_k$ içindedir ve artığı $0$'dır; en küçük kareler probleminin yalnız bir çözümü olduğundan $x^{(k)} = x$ olur.
:::

$\mathbb{C}^{64}$'teki darbeler ve sinüzoitler için $\mu = \frac18$'dir ve koşul $k < 4.5$'tir. Programı, sıfırdan farklı en çok $4$ elemanı olan $1000$ rastgele vektör üzerinde çalıştırdık ve hepsini buldu. Darbeler ve kosinüsler için koşul $k < 3.33$'tür. Yöntem, sıfırdan farklı $10$ elemanı olan rastgele vektörlerin de çoğunu bulur (@fig:sprs-recovery). Ama teorem en kötü vektör hakkındadır ve @exr:sprs-greedy-fails, sıfırdan farklı iki elemanı olan bir vektörün yöntemi yanılttığı küçük bir sözlük verir.

::: check chk:sprs-greedy
1. $A$'nın sütunları bir ortonormal tabandır. Dik eşleme takibi hangi elemanları önce bulur?
2. Seçilen ilk $n$ sütun $\mathbb{K}^m$'yi geriyorsa $n$ adımdan sonra artık nedir?
3. @thm:sprs-pursuit, $\mu = 0.05$ için sıfırdan farklı kaç elemana izin verir?
:::
