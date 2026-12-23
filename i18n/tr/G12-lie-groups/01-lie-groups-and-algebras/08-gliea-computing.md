---
title: "Bir Lie cebirini hesaplama"
source: content/G12-lie-groups/01-lie-groups-and-algebras/08-gliea-computing.md
source_hash: "911f0a07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A9, bir tabanla verilen bir Lie cebiriyle hesap yapar (@alg:lalg-structure-constants). Burada yeni olan, ondan önceki adımdır: bir program, tabanı grubun denklemlerinden bulur.

$S_1, \dots, S_r$ gerçek $n \times n$ matrisler olsun ve $G$, bütün $i$'ler için $A^{\mathsf{T}} S_i A = S_i$ olan bütün $A \in GL(n, \mathbb{R})$'lerin grubu olsun. Hiçbir $S_i$'nin tersinir olması gerekmez. $G$ kapalı bir alt gruptur, dolayısıyla bir matris Lie grubudur (@thm:lgp-closed-subgroup).

::: proposition prop:gliea-null-space (Lie cebiri bir sıfır uzayıdır) {lean="none: the statement uses the Lie algebra of a matrix group, which this library has not defined yet"}
$G$'nin Lie cebiri $\mathfrak{g} = \{ X \in M(n, \mathbb{R}) : X^{\mathsf{T}} S_i + S_i X = 0 \text{, şu değerler için: } i = 1, \dots, r \}$'dir.
:::

::: proof
@thm:lgp-closed-subgroup gereğince, ancak ve ancak bütün $i$ ve $t$ için $e^{tX^{\mathsf{T}}} S_i \, e^{tX} = S_i$ ise $X \in \mathfrak{g}$'dir. $t = 0$'daki türev $X^{\mathsf{T}} S_i + S_i X = 0$'dır. Tersine, $X^{\mathsf{T}} S_i = -S_i X$ olsun. O zaman bütün $k$'ler için $(X^{\mathsf{T}})^k S_i = S_i(-X)^k$'dir, dolayısıyla $e^{tX^{\mathsf{T}}} S_i = S_i e^{-tX}$ ve $X \in \mathfrak{g}$ olur.
:::

Bunlar $X$'in $n^2$ elemanı için doğrusal denklemlerdir; $S_i$'ler rasyonel ise katsayıları rasyoneldir.

::: algorithm alg:gliea-lie-algebra (Verilen formların grubunun Lie cebiri)
Girdi: rasyonel $n \times n$ matrisler $S_1, \dots, S_r$. Çıktı: $\mathfrak{g}$'nin bir tabanı, yapı sabitleri, merkezi ve imzasıyla birlikte Killing formu.

1. Her $i$ ve her $(j, l)$ yeri için $\sum_k (S_i)_{kl} X_{kj} + \sum_k (S_i)_{jk} X_{kl} = 0$ denklemini yazın.
2. $\mathbb{Q}$ üzerinde satır indirgemesiyle sıfır uzayının bir $B_1, \dots, B_d$ tabanını bulun.
3. @alg:lalg-structure-constants ile $c_{ij}^k$ yapı sabitlerini hesaplayın.
4. Merkez, bütün $j$ ve $k$'ler için $\sum_i x_i c_{ij}^k = 0$ olan $\sum_i x_iB_i$'lerden oluşur. Onu bir sıfır uzayı olarak bulun.
5. Killing formunun matrisini @alg:kill-gram ile, imzasını @alg:kill-signature ile hesaplayın.
:::

$\mathfrak{g}$ parantez altında kapalı olduğundan adım 3 her zaman başarılı olur. Asıl iş adım 2'dedir: $n^2$ bilinmeyenli bir satır indirgemesi $n^6$ mertebesinde işlem gerektirir. Paket denklemleri kurar ve onları sıfır uzayına aktarır.

```go file=examples/G12/liealgebra/liealgebra.go region=algebra
func Algebra(n int, equations ...Matrix) []Matrix {
    all := Matrix{}
    for _, e := range equations {
        all = append(all, e...)
    }
    basis := []Matrix{}
    for _, v := range NullSpace(all, n*n) {
        x := New(n, n)
        for i := range v {
            x[i/n][i%n].Set(v[i])
        }
        basis = append(basis, x)
    }
    return basis
}
```

Başka doğrusal denklemlere de izin verilir; örneğin $SL$ için $\operatorname{tr} X = 0$. $\mathbb{C}^n = \mathbb{R}^{2n}$ üzerindeki karmaşık bir form, gerçek ve sanal kısımları olan iki gerçek formdan oluşan bir çifttir. Form dejenere değilse ikisi birlikte $A$'yı karmaşık doğrusal olmaya zorlar. Örneğin bir $h$ Hermitsel formu için $h(Av, Aw) = h(v, w)$, bütün $w$'ler için $h(iAv - A(iv), Aw) = 0$ verir. Demek ki $U(n)$, $O(n, \mathbb{C})$ ve $Sp(2n, \mathbb{C})$ iki gerçek formun, $Sp(n)$ ise dört gerçek formun gruplarıdır. Testler, @prop:gliea-classical-dimensions önermesindeki boyutları $5$'e kadar bütün büyüklükler için doğrular. Tablo başka çıktılar gösterir. Son dört satırda matrislerden oluşan bir taban verilmiştir ve program adım 3'ten başlar.

| grup | boyut | merkezin boyutu | $\kappa$'nın imzası |
| --- | --- | --- | --- |
| $SU(2)$, $SO(3)$ | $3$ | $0$ | $(0, 3)$ |
| $SL(2, \mathbb{R})$ | $3$ | $0$ | $(2, 1)$ |
| $U(2)$ | $4$ | $1$ | $(0, 3)$ |
| $SO(1, 3)$ | $6$ | $0$ | $(3, 3)$ |
| $ax + b$ | $2$ | $0$ | $(1, 0)$ |
| $\mathrm{Heis}$ | $3$ | $1$ | $(0, 0)$ |
| $E(2)$ | $3$ | $0$ | $(0, 1)$ |
| Poincaré grubu | $10$ | $0$ | $(3, 3)$ |

$E(2)$'nin cebiri ile $SO(3)$'ünkinin boyutu aynıdır ve onları birbirinden imza ayırır. Çıktı, $G$'nin bileşenleri ya da biçimi hakkında hiçbir şey söylemez.

::: check chk:gliea-computing
1. $\mathbb{R}^2$ üzerindeki $S = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ formunun grubu hangisidir ve onun Lie cebirinin boyutu nedir?
2. Gerçek matrislerin bir grubu olarak $Sp(5)$ için adım 1'de kaç bilinmeyen ve kaç denklem vardır?
3. Böyle bir tabloda iki grubun satırları aynıdır. Lie cebirleri izomorf olmak zorunda mıdır?
:::
