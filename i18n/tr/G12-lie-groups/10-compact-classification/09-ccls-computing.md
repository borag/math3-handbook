---
title: "Hesaplama"
source: content/G12-lie-groups/10-compact-classification/09-ccls-computing.md
source_hash: "a9082fc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kök verisi, tam sayıların sonlu bir listesidir. Demek ki bir program temel grubu ve merkezi hiçbir matris grubu olmadan bulabilir. $X$'in bir tabanını ve $X^\vee$'nin dual tabanını seçeriz. O zaman kökler ve eş kökler $\mathbb{Z}^r$'deki vektörlerdir ve eşleştirme standart iç çarpımdır.

::: algorithm alg:ccls-lattice-invariants (Bir kök verisinden temel grup ve merkez)
Girdi: $r$ rankı, $\alpha_1, \dots, \alpha_\ell$ basit kökleri ve onların eş kökleri, $\mathbb{Z}^r$'deki vektörler olarak. Çıktı: $\pi_1(G)$, $Z(G)$ ve dual veri.

1. Eş kökleri $\ell \times r$ bir matrisin satırlarına yazın. Bu matrisin [[smith-normal-form|Smith normal formunun]] $d_1 \mid d_2 \mid \dots \mid d_\ell$ köşegen elemanlarını bulun.
2. O zaman $\pi_1(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_\ell \times \mathbb{Z}^{r - \ell}$'dir.
3. 1\. adımı basit köklerle yapın. Köşegen elemanlar $c_1, \dots, c_\ell$ ise $Z(G) \cong \mathbb{Z}/c_1 \times \dots \times \mathbb{Z}/c_\ell \times U(1)^{r - \ell}$'dir.
4. Dual veri için iki matrisin yerlerini değiştirin.
:::

Yöntem doğrudur, çünkü basit eş kökler $\mathbb{Z}\Phi^\vee$'yi üretir (@lem:ccls-simply-connected-lattice) ve Smith normal formu, $\mathbb{Z}^r$'nin satırların germesine bölümünü verir (@cor:snf-quotient-of-stacked). 3. adım @thm:ccls-center teoremidir.

```go file=examples/G12/rootdata/datum.go region=invariants
// Quotient describes Z^rank modulo the span of the rows: the orders of its
// finite cyclic parts, and the rank of its free part.
func Quotient(rank int, rows [][]int) (finite []int, free int) {
    diagonal := Smith(rows)
    for _, d := range diagonal {
        if d > 1 {
            finite = append(finite, d)
        }
    }
    return finite, rank - len(diagonal)
}

// Pi1 gives the fundamental group. Center gives the orders of the finite
// cyclic parts of the center, and the dimension of its torus part.
func (d Datum) Pi1() ([]int, int)    { return Quotient(d.Rank, d.Coroots) }
func (d Datum) Center() ([]int, int) { return Quotient(d.Rank, d.Roots) }
func (d Datum) Dual() Datum          { return Datum{d.Rank, d.Coroots, d.Roots} }
```

Bir tipin basit bağlantılı grubu için $X^\vee$'nin $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ tabanını kullanırız. O zaman eş köklerin matrisi birim matris, köklerin matrisi ise Cartan matrisidir. Program, rankı en çok $8$ olan bütün basit tiplerin merkezlerini bu yolla buldu ve bunlar @prop:ccls-centers ile uyuşur. $\mathbb{Z}\Phi$ ile $P$ arasındaki bütün kafesleri de bulur. Bazı sonuçlar:

| Veri | Basit kökler | Basit eş kökler | $\pi_1$ | Merkez |
|---|---|---|---|---|
| $SU(2) \times U(1)$ | $(2, 0)$ | $(1, 0)$ | $\mathbb{Z}$ | $\mathbb{Z}/2 \times U(1)$ |
| $U(2)$ | $(1, -1)$ | $(1, -1)$ | $\mathbb{Z}$ | $U(1)$ |
| $SO(5)$ | $(1, -1)$, $(0, 1)$ | $(1, -1)$, $(0, 2)$ | $\mathbb{Z}/2$ | $0$ |
| $Sp(2)$ | $(1, -1)$, $(0, 2)$ | $(1, -1)$, $(0, 1)$ | $0$ | $\mathbb{Z}/2$ |

## Oktonyonlar

$\mathbb{H}$'den $\mathbb{O}$'ya adım, $\mathbb{R}$'den $\mathbb{C}$'ye ve $\mathbb{C}$'den $\mathbb{H}$'ye olan adımla aynıdır. Demek ki tek bir kısa fonksiyon dört cebirin hepsinde çarpar.

::: algorithm alg:ccls-octonion (Oktonyonlar ve türetmeleri)
Girdi: $n = 1, 2, 4$ ya da $8$ olmak üzere $x, y \in \mathbb{R}^n$. Çıktı: $xy$ çarpımı ve $\operatorname{Aut}(\mathbb{R}^n)$'nin Lie cebirinin boyutu.

1. $n = 1$ ise sayıları çarpın. Değilse $x = (a, b)$ ve $y = (c, d)$'yi yarılara bölün ve $(ac - \bar db, da + b\bar c)$'yi $n/2$ için aynı kuralla hesaplayın.
2. Bir $D$ matrisinin $n^2$ elemanını bilinmeyen olarak alın. Bütün birim çiftleri için $D(e_ie_j) = D(e_i)e_j + e_iD(e_j)$'deki $n$ doğrusal denklemi yazın.
3. Bu sistemin $\rho$ rankını kesin kesirlerle hesaplayın. Boyut $n^2 - \rho$'dur.
:::

```go file=examples/G12/rootdata/octonion.go region=octonion
// Mul multiplies two vectors of length 1, 2, 4 or 8 as real numbers, complex
// numbers, quaternions or octonions.
func Mul(x, y []int) []int {
    n := len(x) / 2
    if n == 0 {
        return []int{x[0] * y[0]}
    }
    a, b, c, d := x[:n], x[n:], y[:n], y[n:]
    first := add(Mul(a, c), Mul(Conj(d), b), -1)
    second := add(Mul(d, a), Mul(b, Conj(c)), 1)
    return append(first, second...)
}
```

$n = 8$ durumunda $64$ bilinmeyen için $512$ denklem vardır. Rankları $50$'dir, dolayısıyla türetmelerin boyutu, @thm:ccls-g2 teoreminin söylediği gibi, $14$'tür. $D(e_4) = 0$ koşuluyla boyut $8 = \dim SU(3)$'tür. $n = 4$ için $3 = \dim SO(3)$, $n = 2$ için $0$'dır.

::: check chk:ccls-computing
1. @alg:ccls-lattice-invariants algoritmasını, basit kökü $(1, 1)$ ve basit eş kökü $(2, 0)$ olan veri için kullanın. Bu, @prop:ccls-one-root önermesinin hangi grubudur?
2. Algoritma, boyutu $r$ olan bir simit için ne verir?
3. $D(e_1) = D(e_2) = 0$ olan $D$ türetmeleri için hangi boyutu beklersiniz?
:::
