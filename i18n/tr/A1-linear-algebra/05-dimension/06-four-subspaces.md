---
title: Dört temel alt uzay
source: content/A1-linear-algebra/05-dimension/06-four-subspaces.md
source_hash: "eff1bc55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, her $m \times n$ boyutlu $A$ matrisine iki alt uzay verdi: $\mathbb{R}^m$ içindeki $C(A)$ sütun uzayı ve $\mathbb{R}^n$ içindeki $N(A)$ sıfır uzayı. $A^{\mathsf T}$ devriği $n \times m$ boyutlu bir matristir ve onun da bu iki alt uzayı vardır. Böylece bir matrisin dört alt uzayı olur: ikisi $\mathbb{R}^n$ içinde, ikisi $\mathbb{R}^m$ içinde. Bu kısım, tek bir yok etmeyle her birinin tabanını ve boyutunu bulur.

::: definition def:row-space (Satır uzayı)
$m \times n$ boyutlu bir $A$ matrisinin **satır uzayı** (row space), satırlarının gerdiği, $\mathbb{R}^n$ içindeki alt uzaydır. Bu, devriğin $C(A^{\mathsf T})$ sütun uzayıdır.
:::

::: lean def:row-space
:::

::: definition def:left-null-space (Sol sıfır uzayı)
$m \times n$ boyutlu bir $A$ matrisinin **sol sıfır uzayı** (left null space), devriğin $N(A^{\mathsf T})$ sıfır uzayıdır ve $\mathbb{R}^m$ içindeki bir alt uzaydır. $A^{\mathsf T}\mathbf{y} = \mathbf{0}$ koşulunu, yani $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ koşulunu sağlayan $\mathbf{y}$ vektörlerini içerir.
:::

::: lean def:left-null-space
:::

“Sol” adı ikinci biçimden gelir: $\mathbf{y}^{\mathsf T}$, $A$'yı soldan çarpar. $\mathbf{y}^{\mathsf T}A$ elemanları, $\mathbf{a}_j$ sütunları için $\mathbf{y} \cdot \mathbf{a}_j$ değerleridir. Bu yüzden $\mathbf{y}$, ancak ve ancak $A$'nın her sütununa ortogonal olduğunda $N(A^{\mathsf T})$ içindedir. Ayrıca $\mathbf{y}^{\mathsf T}A$, $A$'nın satırlarının $y_1, \dots, y_m$ ağırlıklarıyla bileşimidir. Yani sol sıfır uzayındaki sıfırdan farklı bir $\mathbf{y}$, $A$'nın satırları arasındaki bir bağımlılıktır.

## İndirgenmiş biçimden tabanlar

$R = \operatorname{rref}(A)$ olsun ve rankı $r$ olsun. @sec:bases tabanlardan ikisini verdi: $A$'nın $r$ pivot sütunu $C(A)$ için bir tabandır ve $n - r$ temel çözüm $N(A)$ için bir tabandır. Satır uzayının tabanı ise $R$'nin kendisinde bulunur.

Satır işlemleri satır uzayını değiştirmez. Her satır işlemi satırları eski satırların bileşimleriyle değiştirir, bu yüzden yeni satır uzayı eskisinin içindedir. Her satır işlemi bir satır işlemiyle geri alınabilir, bu yüzden eski satır uzayı da yenisinin içindedir. Demek ki $A$'nın ve $R$'nin satır uzayı aynıdır. $R$'nin sıfırdan farklı $r$ satırı onu gerer. Bu satırlar aynı zamanda bağımsızdır. $i$. satırın $p_i$ pivot sütunundaki elemanı 1'dir, öbür satırların bu sütundaki elemanı ise 0'dır. Bu yüzden satırların bir bileşiminde $c_i$ ağırlığı $p_i$ yerinde görünür. Böylece $R$'nin sıfırdan farklı satırları $C(A^{\mathsf T})$ için bir tabandır.

::: theorem thm:row-rank-column-rank (Satır rankı sütun rankına eşittir)
Her $A$ matrisi için satır uzayının ve sütun uzayının boyutu aynıdır ve bu boyut $A$'nın rankıdır:
$$ \dim C(A^{\mathsf T}) = \dim C(A) = \operatorname{rank} A . $$
:::

::: proof
$R$'nin sıfırdan farklı satırları satır uzayının bir tabanıdır ve her pivot için bir tane olmak üzere $r$ tanedir. $A$'nın pivot sütunları sütun uzayının bir tabanıdır ve onlar da $r$ tanedir. Bu yüzden iki boyut da $r = \operatorname{rank} A$ olur.
:::

Teorem, $\operatorname{rank} A^{\mathsf T} = \operatorname{rank} A$ olduğunu söyler, çünkü $A^{\mathsf T}$'nin rankı, sütun uzayı $C(A^{\mathsf T})$'nin boyutudur. Bu, rankın pivot sayısı olarak tanımından görünmez. Rankı 3 olan $3 \times 5$ boyutlu bir matrisin uzunluğu 5 olan 3 bağımsız satırı vardır ve teorem, 5 sütunu, yani $\mathbb{R}^3$'ün 5 vektörü arasında bağımsız olan 3 tanesinin de bulunduğunu söyler.

Satır işlemlerini kaydedersek sol sıfır uzayı aynı yok etmeden çıkar. $[\,A \mid I\,]$ blok matrisini $[\,R \mid E\,]$ biçimine indirgeyin. Satır işlemleri $I$ üzerinde $A$ üzerindeki gibi etki eder, bu yüzden @prop:row-operation-product gereğince $E$ onların elemanter matrislerinin çarpımıdır ve $EA = R$ olur. $R$'nin son $m - r$ satırı sıfırdır, bu yüzden $E$'nin son $m - r$ satırı $\mathbf{y}^{\mathsf T}$, $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ koşulunu sağlar. $E$ tersinir olduğu için bu satırlar bağımsızdır. @eq:dim-column-null denklemini, teorem gereğince rankı $r$ olan $n \times m$ boyutlu $A^{\mathsf T}$ matrisine uygulayın:
$$ \dim N(A^{\mathsf T}) = m - r . $$
Böylece $E$'nin son $m - r$ satırı, boyutu $m - r$ olan bir uzayda $m - r$ bağımsız vektördür ve @cor:n-vectors-basis gereğince $N(A^{\mathsf T})$ için bir tabandır.

## Dört boyut

Rankı $r$ olan $m \times n$ boyutlu bir matris için dört alt uzay ve boyutları şöyledir:

| alt uzay | içinde bulunduğu uzay | boyut | yok etmeden gelen taban |
|:--|:--|:--|:--|
| satır uzayı $C(A^{\mathsf T})$ | $\mathbb{R}^n$ | $r$ | $R$'nin sıfırdan farklı satırları |
| sıfır uzayı $N(A)$ | $\mathbb{R}^n$ | $n - r$ | temel çözümler |
| sütun uzayı $C(A)$ | $\mathbb{R}^m$ | $r$ | $A$'nın pivot sütunları |
| sol sıfır uzayı $N(A^{\mathsf T})$ | $\mathbb{R}^m$ | $m - r$ | $E$'nin son $m - r$ satırı |

$\mathbb{R}^n$ içindeki iki alt uzayın boyutları toplamı $n$, $\mathbb{R}^m$ içindeki ikisinin boyutları toplamı $m$ eder. Daha fazlası da var. $N(A)$'nın bir $\mathbf{x}$ vektörü $A\mathbf{x} = \mathbf{0}$ koşulunu sağlar, bu yüzden $A$'nın her satırıyla iç çarpımı 0'dır, dolayısıyla satır uzayının her vektörüyle de 0'dır. Aynı biçimde $N(A^{\mathsf T})$'nin her vektörü $C(A)$'nın her vektörüne ortogonaldir. @fig:four-subspaces dört alt uzayı Gilbert Strang'ın yaygınlaştırdığı biçimde çiziyor [@strang1993]. Bölüm 10 her çiftin bir ortogonal tümleyen çifti olduğunu ispatlar.

::: figure fig:four-subspaces {fig=a1-four-subspaces width=0.95}
Rankı $r$ olan $m \times n$ boyutlu bir $A$ matrisinin dört temel alt uzayı. Solda, $\mathbb{R}^n$ içinde, satır uzayı (boyut $r$) ve sıfır uzayı (boyut $n - r$) dik açıyla kesişir. Sağda, $\mathbb{R}^m$ içinde, sütun uzayı (boyut $r$) ve sol sıfır uzayı (boyut $m - r$) bulunur. $A$ matrisi $\mathbb{R}^n$'yi $C(A)$ içine, $N(A)$'yı $\mathbf{0}$'a gönderir. $A^{\mathsf T}$ matrisi $\mathbb{R}^m$'yi $C(A^{\mathsf T})$ içine, $N(A^{\mathsf T})$'yi $\mathbf{0}$'a gönderir.
:::

::: example ex:four-subspaces (Bölüm 2'nin matrisi)
@eq:free-example içindeki $3 \times 4$ boyutlu $A$ matrisi için $[\,A \mid I\,]$ üzerinde yok etme şunu verir:
$$ \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 1 & 0 & 0 \\ 2 & 6 & 1 & 7 & 0 & 1 & 0 \\ 1 & 3 & 2 & 8 & 0 & 0 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{cccc|ccc} 1 & 3 & 0 & 2 & 0 & 2/3 & -1/3 \\ 0 & 0 & 1 & 3 & 0 & -1/3 & 2/3 \\ 0 & 0 & 0 & 0 & 1 & -2/3 & 1/3 \end{array}\right] . $$
Burada $m = 3$, $n = 4$ ve rank $r = 2$'dir.

1. Satır uzayı: $(1, 3, 0, 2)$ ve $(0, 0, 1, 3)$, boyut 2, $\mathbb{R}^4$ içinde.
2. Sıfır uzayı: $(-3, 1, 0, 0)$ ve $(-2, 0, -3, 1)$ temel çözümleri, boyut 2, $\mathbb{R}^4$ içinde.
3. Sütun uzayı: $(1, 2, 1)$ ve $(0, 1, 2)$ pivot sütunları, boyut 2, $\mathbb{R}^3$ içinde.
4. Sol sıfır uzayı: $E$'nin son satırı $(1, -2/3, 1/3)$ ya da katı $(3, -2, 1)$, boyut 1, $\mathbb{R}^3$ içinde.

Sol sıfır uzayı @sec:column-and-null-space ile uyuşur: orada $\mathbf{b}$'nin ancak ve ancak $3b_1 - 2b_2 + b_3 = 0$ olduğunda $C(A)$ içinde olduğu bulunmuştu. Bu koşul, $\mathbf{y} = (3, -2, 1)$ için $\mathbf{y} \cdot \mathbf{b} = 0$ demektir. $3(\text{satır } 1) - 2(\text{satır } 2) + (\text{satır } 3) = \mathbf{0}$ eşitliği de satırlar arasındaki bağımlılıktır. Her temel çözüm $R$'nin iki satırına da ortogonaldir: örneğin $(-2, 0, -3, 1) \cdot (0, 0, 1, 3) = -3 + 3 = 0$.
:::

@fig:row-column-rank, dört alt uzayın da sıfırdan farklı olduğu en küçük durumu, rankı 1 olan $2 \times 2$ boyutlu bir matrisi gösteriyor. Dört alt uzayın her biri $\mathbb{R}^2$ içinde bir doğrudur.

::: figure fig:row-column-rank {fig=a1-row-column-rank width=0.95}
Rankı 1 olan $A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$ matrisinin dört alt uzayı. (a) Girdi düzleminde satır uzayı $(1, 2)$ noktasından geçen doğru, sıfır uzayı $(-2, 1)$ noktasından geçen doğrudur. (b) Çıktı düzleminde sütun uzayı $(1, 3)$ noktasından geçen doğru, sol sıfır uzayı $(-3, 1)$ noktasından geçen doğrudur. Her alt uzayın boyutu 1'dir, tıpkı “satır rankı sütun rankına eşittir” teoreminin söylediği gibi.
:::

Go fonksiyonu `FourSubspaces`, $[\,A \mid I\,]$ matrisini @sec:row-reduction kısmındaki `RREF` fonksiyonuyla bir kez indirger ve dört tabanı sonuçtan okur. Sütun uzayı için `PivotColumns` fonksiyonunu, sıfır uzayı için Bölüm 2'deki `SpecialSolutions` fonksiyonunu kullanır.

::: algorithm alg:four-subspaces (Dört alt uzay)
1. $[\,A \mid I\,]$ matrisini $[\,R \mid E\,]$ biçimine indirgeyin ve $r$, ilk $n$ sütundaki pivot sayısı olsun
2. sütun uzayı: $A$'nın pivot sütunları
3. satır uzayı: $R$'nin ilk $r$ satırı
4. sıfır uzayı: $R\mathbf{x} = \mathbf{0}$ denkleminin temel çözümleri
5. sol sıfır uzayı: $E$'nin son $m - r$ satırı
:::

```go file=examples/A1/rref/subspaces.go region=four
aug := make(Matrix, m) // the m by (n+m) matrix [a | I]
for i := range a {
    aug[i] = make([]float64, n+m)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, all := RREF(aug, tol)
var s Subspaces
var pivots []int // the pivot columns of a itself
for _, p := range all {
    if p < n {
        pivots = append(pivots, p)
    }
}
rk := len(pivots)
_, s.Column = PivotColumns(a, tol) // pivot columns of a
for i := 0; i < rk; i++ {
    s.Row = append(s.Row, append([]float64(nil), r[i][:n]...)) // nonzero rows of R
}
rA := make(Matrix, m) // the left block R = rref(a)
for i := range a {
    rA[i] = r[i][:n]
}
s.Null = SpecialSolutions(rA, pivots)
for i := rk; i < m; i++ {
    s.LeftNull = append(s.LeftNull, append([]float64(nil), r[i][n:]...)) // last m-r rows of E
}
return s
```

$[\,A \mid I\,]$ indirgemesi ilk $n$ sütunun ötesinde de sürer, bu yüzden $E$ bloğundaki elemanları de temizleyebilir. Bu ek satır işlemleri satırlara bütün hâlinde etki eder, bu yüzden $EA = R$ eşitliğini korurlar ve sol blok @thm:rref-unique gereğince hâlâ $\operatorname{rref}(A)$'dır. Paketin testi @ex:four-subspaces matrisini çalıştırır. Dört boyutu, satır uzayı ile sıfır uzayının tabanlarını ve sol sıfır uzayı için $\mathbf{y}^{\mathsf T}A = \mathbf{0}^{\mathsf T}$ koşulunu kontrol eder.

Bu kitabın Lean kütüphanesi satır uzayını satırların gerdiği uzay, sol sıfır uzayını da $N(A^{\mathsf T})$ olarak tanımlar. @thm:row-rank-column-rank teoremini Mathlib'in `Matrix.rank_transpose` teoremiyle ispatlar ve tablodaki $r$, $n - r$, $r$, $m - r$ boyutlarını tek bir önermede ispatlar.

::: lean thm:row-rank-column-rank
:::

::: check chk:four-subspaces
1. $5 \times 7$ boyutlu bir matrisin rankı 3'tür. Dört alt uzayının boyutları nedir?
2. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin dört alt uzayının her biri için bir taban bulun.
3. $3 \times 3$ boyutlu bir matrisin satır uzayının ve sıfır uzayının ikisi de birer doğru olabilir mi?
:::
