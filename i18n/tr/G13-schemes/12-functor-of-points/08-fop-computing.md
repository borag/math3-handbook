---
title: "Programla sayma"
source: content/G13-schemes/12-functor-of-points/08-fop-computing.md
source_hash: "c79d8f48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Alt uzaylar

$\mathbb{F}_p^n$'nin bir alt uzayı, [[reduced-echelon-form|indirgenmiş basamak biçimindeki]], sıfır satırı olmayan yalnız bir matrisin satır uzayıdır. Bu, bir Grassmann şemasının noktalarının, yinelemesiz bir listesini verir.

::: algorithm alg:fop-grassmannian (Bir Grassmann şemasının noktaları)
*Girdi:* bir $p$ asalı ve $0 \le r \le n$. *Çıktı:* her $W \in \operatorname{Gr}(r, n)(\mathbb{F}_p)$ için, satır uzayı $W$ olan tek bir $r \times n$ matris.

1. Sütunların $j_1 < \dots < j_r$ kümelerini dolaşın. Bunlar pivotlardır.
2. Pivot sütunlarına birim matrisi koyun. $(i, j)$ elemanı, $j > j_i$ ise ve $j$ bir pivot değilse serbesttir. Öteki bütün elemanlar $0$'dır.
3. Serbest elemanların bütün değerlerini dolaşın.
:::

*Neden doğrudur.* 1-3. adımların matrisleri, indirgenmiş basamak biçimindeki, rankı $r$ olan bütün matrislerdir. $r$ boyutlu her alt uzayın bunlardan yalnız biri vardır. `examples/G13/functors/` içindeki program, serbest elemanları bir sayının basamakları gibi sayarak dolaşır.

```go file=examples/G13/functors/functors.go region=subspaces
// Subspaces yields one reduced echelon matrix for each subspace of dimension r of F_p^n.
func Subspaces(p, r, n int) iter.Seq[[][]int] {
    return func(yield func([][]int) bool) {
        for _, pivots := range subsets(r, n) {
            m := make([][]int, r)
            var free []*int
            for i, c := range pivots {
                m[i] = make([]int, n)
                m[i][c] = 1
                for j := c + 1; j < n; j++ {
                    if !slices.Contains(pivots, j) {
                        free = append(free, &m[i][j])
                    }
                }
            }
            for more := true; more; more = next(free, p) {
                if !yield(m) {
                    return
                }
            }
        }
    }
}

// next adds 1 to the number with the given digits in base p. It returns false when all digits are 0 again.
func next(digits []*int, p int) bool {
    for _, d := range digits {
        if *d = (*d + 1) % p; *d != 0 {
            return true
        }
    }
    return false
}
```

Program $\mathbb{F}_2^4$'te $35$, $\mathbb{F}_3^4$'te $130$ ve $\mathbb{F}_5^4$'te $806$ düzlem bulur. Altı pivot kümesi $\operatorname{Gr}(2, 4)$'ü $p^4, p^3, p^2, p^2, p, 1$ noktalı parçalara ayırır, dolayısıyla sayı şudur:
$$ (p^2 + 1)(p^2 + p + 1) . $$ {#eq:fop-count-gr24}

$\mathbb{Z}/p^e$ üzerinde ne olur? Şemalar, göreli boyutu $d = r(n - r)$ olan pürüzsüz şemalardır ve bir haritada $p$ modülündeki her noktanın $p^{(e - 1)d}$ kaldırması vardır. Demek ki $\operatorname{Gr}(2, 4)$'ün $\mathbb{Z}/4$ değerli $35 \cdot 2^4 = 560$ noktası vardır.

## Tersinir matrisler

::: algorithm alg:fop-units (Genel doğrusal grubun noktaları)
*Girdi:* $n \ge 1$ ve $m \ge 2$. *Çıktı:* $\operatorname{GL}_n(\mathbb{Z}/m)$'nin eleman sayısı.

1. Elemanları $0, \dots, m - 1$ olan $m^{n^2}$ matrisin hepsini dolaşın.
2. Determinantı hesaplayın ve $\gcd(\det, m) = 1$ ise matrisi sayın.
:::

*Neden doğrudur.* Bir matris, ancak ve ancak determinantı tersinir ise tersinirdir. Sayım bir formülle karşılaştırılabilir. Bir matris, $m$'yi bölen her $p$ asalı modülünde tersinir ise $m$ modülünde tersinirdir. $\mathbb{F}_p$ üzerinde sütunları birbiri ardınca seçer ve $\prod_{i = 0}^{n - 1}(p^n - p^i)$ matris buluruz. O zaman Çin kalan teoremi şunu verir:
$$ |\operatorname{GL}_n(\mathbb{Z}/m)| = m^{n^2}\prod_{p \mid m}\ \prod_{i = 1}^n\bigl(1 - p^{-i}\bigr) . $$ {#eq:fop-count-gl}
$n = 2$ ve $m = 2, 3, 4$ için algoritma ve formül $6, 48, 96$ verir. Testler bunları bütün $m \le 12$'ler için, ayrıca $n = 3$ ve $m \le 4$ için karşılaştırır.

::: check chk:fop-computing
1. $r = 1$, $n = 3$, $p = 2$ için yedi indirgenmiş matrisi listeleyin.
2. $\operatorname{Gr}(1, 2)$'nin $\mathbb{Z}/9$ üzerinde kaç noktası vardır?
3. $|\operatorname{GL}_2(\mathbb{Z}/8)|$'i @eq:fop-count-gl ile hesaplayın ve $|\operatorname{GL}_2(\mathbb{Z}/4)|$'e oranını açıklayın.
:::
