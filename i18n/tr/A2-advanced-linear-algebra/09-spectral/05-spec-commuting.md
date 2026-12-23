---
title: Değişmeli aileler
source: content/A2-advanced-linear-algebra/09-spectral/05-spec-commuting.md
source_hash: "81f7bdbe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, köşegenleştirilebilir iki operatörün ancak ve ancak değişmeli iseler ortak bir özvektör tabanı olduğunu gösterdi (@thm:inv-simultaneous-diagonal). Normal operatörler için bu ortak taban ortonormal olabilir. Bu da bir normal matrisi yalnızca Hermitsel matrisler için olan araçlarla köşegenleştirmenin bir yolunu verir.

## Bir aile için ortak bir ortonormal taban

::: theorem thm:spec-commuting (Değişmeli normal operatörler) {lean="none: Mathlib has a common basis of eigenvectors for commuting symmetric operators, but not for commuting normal operators on a complex space"}
$\mathcal{F}$, sonlu boyutlu bir karmaşık iç çarpım uzayı $V$ üzerindeki normal operatörlerin bir kümesi olsun ve $\mathcal{F}$ içindeki her $S$ ve $T$ için $ST = TS$ olsun. O zaman $V$'nin, $\mathcal{F}$ içindeki her operatörün özvektörü olan vektörlerden oluşan bir ortonormal tabanı vardır. Tersine, özvektörlerden oluşan ortak bir ortonormal tabanı olan operatörler normaldir ve birbiriyle değişmelidir.
:::

::: proof
Karşıt önerme, köşegen matrisler değişmeli olduğu için ve @thm:spec-complex gereğince doğrudur. Asıl önerme için $\dim V$ üzerinden tümevarım kullanırız. $\mathcal{F}$ içindeki her operatör $I$'nın bir katıysa, herhangi bir ortonormal taban işe yarar. Değilse, $\mathcal{F}$ içinden $I$'nın katı olmayan bir $S$ alın. Onun $E_1, \dots, E_m$ özuzayları ortogonaldir, toplamları $V$'dir ve her birinin boyutu $\dim V$'den küçüktür.

$T$, $\mathcal{F}$ içinde olsun. $ST = TS$ olduğundan her $E_k$, $T$ altında değişmezdir (@prop:inv-commuting-eigenspaces). Eşlenikler $T^*S^* = S^*T^*$ eşitliğini sağlar ve @eq:spec-decomposition gereğince $S^*$ operatörünün özuzayları yine aynı $E_k$ uzaylarıdır. Bu yüzden her $E_k$, $T^*$ altında da değişmezdir. Böylece $T$'nin $E_k$ üzerine kısıtlamasının eşleniği $T^*|_{E_k}$'dır ve bu kısıtlama normaldir. $\mathcal{F}$ içindeki operatörlerin $E_k$ üzerine kısıtlamaları değişmelidir. Tümevarım varsayımı gereğince $E_k$'nın ortak özvektörlerden oluşan bir ortonormal tabanı vardır. $k = 1, \dots, m$ için bu tabanları birleştirin.
:::

@fig:spec-commuting içindeki resim, teoremi mertebesi 2 olan iki simetrik matris için gösterir.

::: figure fig:spec-commuting {fig=a2-spec-commuting width=0.95}
Birim çember (gri) ve simetrik matrisler altındaki görüntüleri. Solda: $S = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ (renkli) ile $T = \frac14\begin{pmatrix} 5 & -3 \\ -3 & 5 \end{pmatrix}$ değişmelidir ve iki elipsin de eksenleri iki köşegen üzerindedir. Sağda: $R = \operatorname{diag}(2.5, 0.8)$ matrisi $S$ ile değişmeli değildir ve eksenleri koordinat eksenleridir.
:::

Değişmeli iki normal operatörün toplamı ve çarpımı normaldir: ortak tabanda ikisi de köşegendir. Bu, @pit:spec-normal-sum kutusundaki sorunu giderir.

## Hermitsel kısımlar yoluyla köşegenleştirme

$T = A + iB$, bir normal operatörün Kartezyen ayrışımı olsun. @sec:spec-normal kısmında gördüğümüz gibi $A$ ile $B$ değişmelidir. @thm:spec-commuting, $Au_k = a_ku_k$ ve $Bu_k = b_ku_k$ olan ortak bir $u_1, \dots, u_n$ ortonormal tabanı verir ve o zaman $Tu_k = (a_k + ib_k)u_k$ olur. Bu yüzden $A$ ve $B$ Hermitsel matrislerini birlikte köşegenleştirmek yeterlidir.

Bunun kısa bir yolu var. Bir $c$ gerçek sayısı sabitleyin ve Hermitsel bir matris olan $H = A + cB$ matrisini alın. Her $u_k$, $H$'nin $a_k + cb_k$ özdeğeri için bir özvektörüdür. $T$'nin $a_k + ib_k \neq a_l + ib_l$ olan iki farklı özdeğeri, $H$'nin aynı özdeğerini yalnızca $c = (a_k - a_l)/(b_l - b_k)$ olduğunda verir. $c$'yi bu değerlerden uzak seçin. O zaman $H$'nin her özuzayı $T$'nin bir özuzayıdır ve $H$'nin özvektörlerinden oluşan herhangi bir ortonormal taban $T$'yi köşegenleştirir.

::: algorithm alg:spec-normal-diag (Bir normal matrisin üniter köşegenleştirmesi)
1. girdi: normal bir $n \times n$ $T$ matrisi ve bir $c$ gerçek sayısı
2. $A \leftarrow (T + T^*)/2$ ve $B \leftarrow (T - T^*)/(2i)$
3. $H \leftarrow A + cB$
4. Hermitsel matrisler için Jacobi yöntemiyle, $U^*HU$ köşegen olan bir üniter $U$ bulun
5. $k = 1, \dots, n$ için:
6. | $u_k$, $U$'nun $k$. sütunu olmak üzere $\lambda_k \leftarrow \langle u_k, Tu_k \rangle$
7. $U$'yu ve $\lambda_1, \dots, \lambda_n$ değerlerini döndürün
:::

Adım 4, A1'in Jacobi yöntemini (@alg:jacobi-eigen) karmaşık elemanlar için tek bir değişiklikle kullanır. Her düzlem dönmesinden önce, bir koordinat üzerindeki $e^{-i\varphi}$ çarpanı $h_{pq} = re^{i\varphi}$ elemanını gerçek yapar. Go paketi `normal`, $c = 0.618\dots$ irrasyonel sayısını alır; bu sayı, paketin testlerindeki matrisler için kötü değerlerden kaçınır.

```go file=examples/A2/normal/normal.go region=diagonalize
ts := cmat.ConjTranspose(t)
h := cmat.Zero(n, n) // h = A + cB
for j := 0; j < n; j++ {
    for k := 0; k < n; k++ {
        a := (t[j][k] + ts[j][k]) / 2  // the entry of A
        b := (t[j][k] - ts[j][k]) / 2i // the entry of B
        h[j][k] = a + Mix*b
    }
}
_, u, err := EigHermitian(h, tol)
if err != nil {
    return nil, nil, err
}
tu, _ := cmat.Mul(t, u)
lambda := make([]complex128, n)
for k := range lambda {
    col := make([]complex128, n)
    for i := range col {
        col[i] = u[i][k]
    }
    tcol := make([]complex128, n)
    for i := range tcol {
        tcol[i] = tu[i][k]
    }
    lambda[k] = cmat.Inner(col, tcol) // <u_k, T u_k>
}
```

Testler @ex:spec-complex-2 örneğindeki matrisi, özdeğerleri tekrarlanan rastgele normal matrisleri ve @sec:cip-fourier kısmındaki, mertebesi 8 olan $U$ Fourier matrisini köşegenleştirir. Sonuncunun yalnızca $1$, $-1$, $i$ ve $-i$ özdeğerleri vardır ve katlılıkları 3, 2, 2 ve 1'dir.

## Dolaşımlı matrisler

Her satırı bir üstteki satırın bir yer sağa kaydırılmış hâli olan (sondaki eleman başa döner) matrise [dolaşımlı matris]{.idx} denir:
$$ C = \begin{pmatrix} c_0 & c_1 & c_2 & c_3 \\ c_3 & c_0 & c_1 & c_2 \\ c_2 & c_3 & c_0 & c_1 \\ c_1 & c_2 & c_3 & c_0 \end{pmatrix} = c_0I + c_1S + c_2S^2 + c_3S^3 , $$
burada $S$, $c_1 = 1$ ve diğer bütün $c_j = 0$ olan dolaşımlı matristir. $S$ kaydırması üniterdir, dolayısıyla normaldir ve her dolaşımlı matris $S$'nin bir polinomudur. Bu yüzden mertebesi $N$ olan bütün dolaşımlı matrisler normaldir ve birbiriyle değişmelidir. @thm:spec-commuting gereğince özvektörlerden oluşan ortak bir ortonormal tabanları vardır. @exr:spec-circulant alıştırmasında gösterildiği gibi bu taban, @sec:cip-fourier kısmındaki Fourier tabanıdır. Ayrık Fourier dönüşümü her dolaşımlı matrisi aynı anda köşegenleştirir; hızlı Fourier dönüşümünün polinomları hızlı çarpmasının nedeni budur.

::: check chk:spec-commuting
$\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ matrisleri değişmeli midir? Öyleyse, ortak özvektörlerden oluşan bir ortonormal taban bulun.
:::
