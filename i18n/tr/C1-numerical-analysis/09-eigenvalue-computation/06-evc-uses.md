---
title: Kökler ve kuadratür düğümleri özdeğer olarak
source: content/C1-numerical-analysis/09-eigenvalue-computation/06-evc-uses.md
source_hash: "58e403da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki iki bölüm bu bölüme bir problem bıraktı. Bölüm 2 bir polinomun bütün köklerini bir matrisin özdeğerleri olarak bulur, Bölüm 6 ise bir Gauss kuralının düğümlerini aynı yolla bulur. QR algoritması artık elimizde olduğuna göre ikisinin neden işe yaradığını ve ne kadar doğru olduklarını görebiliriz.

## Eşlik matrisi

$p(x) = x^{n} + c_{n - 1} x^{n - 1} + \dots + c_1 x + c_0$ olsun. $C$ eşlik matrisinin (@def:rcf-companion) köşegeninin altında birler, son sütununda $-c_0, \dots, -c_{n - 1}$ elemanları, başka her yerde sıfırlar vardır. Go ile:

```go file=examples/C1/eigen/eigen.go region=companion
for i := range a {
    a[i] = make([]float64, n)
    if i > 0 {
        a[i][i-1] = 1 // ones below the diagonal
    }
    a[i][n-1] = -c[i] // -c_0, ..., -c_{n-1} in the last column
}
```

::: proposition prop:evc-companion (Kökler özdeğer olarak)
$C$'nin karakteristik polinomu $p$'dir. $p$'nin her $r$ kökü için $w_r = (1, r, r^{2}, \dots, r^{n - 1})$ satır vektörü bir sol özvektördür: $w_r C = r \, w_r$.
:::

::: proof
İlk iddia @thm:rcf-cyclic-companion teoremidir. İkincisi için, $C$'nin $j < n$ olan $j$. sütunu $e_{j + 1}$'dir, bu yüzden $w_r C$'nin $j$. elemanı $r^{j} = r \cdot r^{j - 1}$ olur. $n$. sütun $(-c_0, \dots, -c_{n - 1})^{\mathsf T}$'dir, bu yüzden $w_r C$'nin $n$. elemanı $-(c_0 + c_1 r + \dots + c_{n - 1} r^{n - 1}) = r^{n} - p(r) = r \cdot r^{n - 1}$ olur.
:::

::: lean prop:evc-companion
:::

Yani `Roots`, $C$ üzerinde `Eig` çağırır. Yöntem başlangıç değerlerine gerek duymaz ve karmaşık kökleri de bulur; bunun bedeli, $n$ sayıdan oluşan bir problem için $O(n^{3})$ flop ve $O(n^{2})$ bellektir. Önce dengeleme yapmak (satır ve sütun normlarını birbirine yaklaştıran bir köşegen benzerlik), katsayıların büyüklükleri çok farklı olduğunda doğruluğu artırır.

QR algoritması $C$ için geriye doğru kararlıdır: hesaplanan kökler, $\lVert E \rVert$ değeri $u \lVert C \rVert$ mertebesinde olan bir $C + E$ matrisinin kesin özdeğerleridir. Genel bir $E$ eşlik biçimini bozar, bu yüzden bu henüz $p$ hakkında bir ifade değildir. Edelman ve Murakami, hesaplanan köklerin birinci mertebede yakın bir polinomun kesin kökleri olduğunu gösterdi [@edelmanmurakami1995]. $C$ dengelenmişse bu polinomun katsayılarındaki hatalar, katsayıların büyüklüğünün $u$ katı mertebesindedir. Böylece yöntem, köklerin koşulunun izin verdiği kadar doğrudur. @eq:flp-wilkinson ile verilen Wilkinson polinomu için bu doğruluk, Bölüm 1'deki gibi kötüdür (@exr:evc-roots-compute).

Chebyshev tabanında verilmiş bir $p = \sum_k a_k T_k$ polinomunu monom tabanına dönüştürmek kötü koşullu bir işlemdir. Good'un meslektaş matrisi aynı işi Chebyshev tabanında yapar: bu matris, Chebyshev polinomlarının Jacobi matrisinin tek bir satırına rankı bir olan bir değişiklik eklenerek elde edilir [@good1961]. Özdeğerleri $p$'nin kökleridir ve $[-1, 1]$ üzerindeki bir fonksiyonun gerçek kökleri, Chebyshev interpolasyon polinomundan (Bölüm 4) bu yolla bulunur [@trefethen2019, Bölüm 18].

## Gauss düğümleri

Golub-Welsch yöntemi (@prop:qdr-golub-welsch), @eq:bap-three-term indirgeme bağıntısını sağlayan monik ortogonal polinomları alır ve köşegeni $\alpha_0, \dots, \alpha_{n - 1}$, köşegen dışı elemanları $\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$ olan simetrik üç köşegenli $J_n$ matrisini kurar. Gauss düğümleri bu matrisin özdeğerleridir; her ağırlık, birim özvektörün ilk bileşeni $v_1$ olmak üzere $\mu_0 \, v_1^{2}$'dir, burada $\mu_0$ ağırlık fonksiyonunun integralidir. Legendre polinomları için $\alpha_k = 0$ ve $\beta_k = k^{2}/(4k^{2} - 1)$'dir:

```go file=examples/C1/eigen/eigen.go region=golub-welsch
for k := 1; k < n; k++ {
    b := float64(k) / math.Sqrt(4*float64(k*k)-1) // sqrt(beta_k) for the Legendre polynomials
    J[k-1][k], J[k][k-1] = b, b
}
lam, V, _ := JacobiEig(J, 1e-15)
for j := range lam {
    x[j] = lam[j]                // the nodes are the eigenvalues
    w[j] = 2 * V[0][j] * V[0][j] // the integral of the weight 1 over [-1, 1] is 2
}
```

Bağlantıyı $J_n$'nin Sturm dizisi açıklar. $a_i = \alpha_{i - 1}$ ve $b_i^{2} = \beta_i$ alınırsa @eq:evc-sturm gereğince determinantlar $q_i(x) = (-1)^{i} p_i(x)$ olur; bu da yine @eq:bap-three-term indirgeme bağıntısıdır. Yani $J_n$'nin baştaki bloklarının karakteristik polinomları ortogonal polinomlardır ve @cor:man-interlacing gereğince $p_{n - 1}$ ile $p_n$'nin sıfırları iç içe geçer. $\nu(x)$ Sturm sayımı, $p_n$'nin $x$'ten küçük sıfırlarının sayısıdır. @fig:evc-gauss-nodes içindeki resim bu yolla hesaplanan düğümleri gösterir.

::: figure fig:evc-gauss-nodes {fig=c1-evc-gauss-nodes width=0.8}
$n = 2, \dots, 12$ için Gauss-Legendre düğümleri, her $n$ için bir satır; Jacobi yöntemiyle $J_n$'nin özdeğerleri olarak hesaplanmıştır. Bir noktanın büyüklüğü ağırlığıyla birlikte artar. Ardışık satırların düğümleri iç içe geçer ve $\pm 1$'e doğru sıkışır.
:::

$J_n$ simetrik olduğu için özdeğerler iyi koşulludur. Golub ve Welsch, üç köşegenli $J_n$ üzerinde bütün düğümleri $O(n^{2})$ flopta bulan QR algoritmasını kullandılar. Özvektör matrisinin yalnızca ilk satırını güncellediler; bu da ağırlıkları $O(n^{2})$ flop daha harcayarak verir [@golub1969].

::: check chk:evc-uses
1. $x^{2} - 3x + 2$ polinomunun eşlik matrisini yazın ve $(1, 2)$'nin bir sol özvektör olduğunu kontrol edin.
2. $C + E$ için küçük bir $\lVert E \rVert$, neden doğrudan $p$'nin katsayılarında küçük bir değişiklik anlamına gelmez?
3. $n = 2$ için Legendre kuralının Jacobi matrisi, $b = 1/\sqrt{3}$ olmak üzere $\begin{pmatrix} 0 & b \\ b & 0 \end{pmatrix}$'dir. Düğümleri ve ağırlıkları bulun.
:::
