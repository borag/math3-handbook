---
title: "Bağlantı: bir pivotun maliyeti"
source: content/C4-optimization/05-linear-programming/08-lpsx-link-c3.md
source_hash: "e56e3f57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:lpsx-simplex kısmındaki tablo küçük problemler ve ispatlar için uygundur. Büyük problemler için yazılan kodlar tabloyu hiçbir zaman saklamaz. Bu kısımda bir pivotu, taban matrisiyle yapılan birkaç çözüm olarak okuyoruz. Bu çözümler C1'in LU ayrışımlarıyla ve C3'ün seyrek yok etme yöntemiyle yapılır. Sonraki bölümler bu kısma bağlı değildir.

## Gözden geçirilmiş simpleks yöntemi {#sec:lpsx-link-revised link=C3,C1}

@alg:lpsx-tableau algoritmasının bir adımı tablonun yalnızca küçük bir bölümünü kullanır: indirgenmiş maliyetlerin satırını, giren değişkenin $d$ sütununu ve son sütun $x_B$'yi. Bunların her biri, $A_B$ taban matrisiyle kurulan bir sistemin çözümüdür:
$$ A_B x_B = b , \qquad A_B^{\mathsf T} y = c_B , \qquad \bar c_j = c_j - \langle y, A_j \rangle , \qquad A_B d = A_s . $$ {#eq:lpsx-revised}
Gözden geçirilmiş simpleks yöntemi $B$ tabanını ve $A_B$'nin bir ayrışımını tutar, bu vektörleri gerektiğinde hesaplar. $A_B^{-1} A$ matrisini hiçbir zaman oluşturmaz.

::: algorithm alg:lpsx-revised (Gözden geçirilmiş simpleks yöntemi) {lean="none: the routine works with floating point factors and a tolerance, and Mathlib has no specification for its output"}
Girdi: $A$, $b$, $c$, bir olurlu taban $B$, bir pivot kuralı ve bir tolerans $\tau > 0$.
1. kısmi pivotlamayla $A_B = LU$ ayrışımını yapın
2. ayrışım çarpanlarıyla $A_B x_B = b$ ve $A_B^{\mathsf T} y = c_B$ sistemlerini çözün
3. $j \notin B$ olan sütunlar için $\bar c_j = c_j - \langle y, A_j \rangle$ değerlerini hesaplayın
4. bütün $j$ için $\bar c_j \ge -\tau$ ise durun: $x$ optimaldir ve $y$ dual optimaldir
5. pivot kuralıyla $\bar c_s < -\tau$ olan bir $s$ seçin ve $A_B d = A_s$ sistemini çözün
6. bütün $i$ için $d_i \le \tau$ ise durun: $p^* = -\infty$
7. $d_i > \tau$ olan satırlar üzerinde oran testiyle $r$'yi seçin, $B(r) \leftarrow s$ yapın ve adım 1'e gidin
:::

Program $A_B$'yi kurar ve onu, C1'in satırlara göre pivotlama yapan `linsys` paketindeki [[lu-factorization|LU ayrışımı]] ile ayrıştırır. Bu paket yalnızca $A_B$ ile çözüm yapar, bu yüzden program $A_B^{\mathsf T}$'yi de ayrıştırır. Bir kod tek bir ayrışımı yeniden kullanır, çünkü $A_B^{\mathsf T} y = c_B$ sistemi, satır permütasyonuyla birlikte $U^{\mathsf T} L^{\mathsf T} y = c_B$ olur. Ayrışımdan $s$'nin seçimine kadar olan adım şöyledir:

```go file=examples/C4/simplex/simplex.go region=revised-step
AB := make([][]float64, m)  // the basis matrix
ABt := make([][]float64, m) // and its transpose
cB := make([]float64, m)
for i := range AB {
    AB[i], ABt[i] = make([]float64, m), make([]float64, m)
}
for k, j := range basis {
    for i := 0; i < m; i++ {
        AB[i][k], ABt[k][i] = A[i][j], A[i][j]
    }
    cB[k] = c[j]
}
lu, e1 := linsys.Factor(AB, true)
lut, e2 := linsys.Factor(ABt, true)
if e1 != nil || e2 != nil {
    return nil, nil, Limit, pivots, ErrBasis
}
xB, y := lu.Solve(b), lut.Solve(cB)
s, best := -1, -tol
for j := 0; j < n; j++ { // price the columns: c_j − ⟨y, A_j⟩
    d := c[j]
    for i := 0; i < m; i++ {
        d -= y[i] * A[i][j]
    }
    if d < best {
        s, best = j, d
        if rule == Bland {
            break
        }
    }
}
```

`TestDualityAndRevised` testi 100 rastgele problemi iki kez çözer: bir kez kesin aritmetikte tabloyla, bir kez de $\tau = 10^{-11}$ ile kayan noktalı aritmetikte gözden geçirilmiş yöntemle. Optimal değerler $10^{-9}$ bağıl hatayla örtüşür. Aynı test dualite teoremini kesin aritmetikte kontrol eder: $\langle b, y \rangle = \langle c, x \rangle$, $A^{\mathsf T} y \le c$ ve tamamlayıcı gevşeklik.

Maliyetleri karşılaştırın. Tablo üzerindeki bir pivot bütün $(m + 1)(n + 1)$ elemanı günceller. @alg:lpsx-revised algoritmasının yazıldığı hâliyle bir adımı, $A_B$'yi yeniden ayrıştırır. Bunun maliyeti yaklaşık $\frac23 m^3$ işlemdir. Adım 3'teki fiyatlama da her sütun için bir iç çarpıma mal olur. Bu, $n$'nin $m$'ye yakın olduğu yoğun bir $A$ için daha kötüdür. Ama tablonun kullanamadığı iki tasarruf yolunu açar.

### Çarpanları güncellemek

Bir pivotun $B$ ve $B'$ tabanları tek bir sütunda farklıdır ve şu eşitlik geçerlidir:
$$ A_{B'} = A_B E , \qquad E = I + (d - e_r) e_r^{\mathsf T} , $$ {#eq:lpsx-eta}
çünkü $A_B E e_r = A_B d = A_s$ ve $E$'nin diğer sütunları birim vektörlerdir. $E$ matrisi, $r$. sütunu yerine $d$ konmuş birim matristir, yani bir eta matrisidir. Tersi yine bir eta matrisidir: $E^{-1} = I - (d - e_r) e_r^{\mathsf T} / d_r$. Paydasında tablonun pivotu olan $d_r \ne 0$ vardır. $k$ pivottan sonra şu eşitlik geçerlidir:
$$ A_{B_k}^{-1} = E_k^{-1} \cdots E_2^{-1} E_1^{-1} A_{B_0}^{-1} , $$
bu yüzden $A_{B_k}$ ile bir çözüm, ilk çarpanlarla yapılan bir çözüm ve ardından $k$ ucuz adımdır. Her adım, bir sütunun sıfır olmayan elemanları için $O(m)$ işlemle yapılır. Tersin bu çarpım biçimi Dantzig ve W. Orchard-Hays'e aittir ve ilk kodların yöntemiydi [@dantzig1963].

$d_r$ küçükse eta çarpanları büyüyebilir ve çözümler doğruluğunu kaybeder. R. Bartels ve G. Golub, $L$ ve $U$ çarpanlarının kendisini günceller [@bartels1969]. Çıkan değişkenin sütunu $U$'dan atılır, yeni $L^{-1} A_s$ sütunu sona konur ve matris üst Hessenberg olur. Köşegenin altındaki elemanların, gereken yerlerde satır değiştirerek yok edilmesi üçgen biçimi geri getirir. Bu, A1'deki kısmi pivotlamanın güncellemeye uygulanmasıdır ve çözümleri kararlı tutar. Sonraki türevler seyrekliği daha iyi korur. Bütün kodlar ayrıca, hatayı ve çarpanların büyümesini temizlemek için, $50$ ya da $100$ gibi sabit sayıda güncellemeden sonra $A_B$'yi yeniden ayrıştırır.

### Seyreklik

Uygulamadan gelen problemler seyrektir. Ulaştırma probleminin bir sütununda, fabrika ve pazar sayısı ne olursa olsun, sıfır olmayan $2$ eleman vardır. Binlerce satırlı bir problemin sütununda ise çoğunlukla $10$'dan az eleman bulunur. Bu durumda $A$ matrisi bir [[sparse-matrix|seyrek matris]] olarak, örneğin @def:spm-csr tanımındaki sıkıştırılmış biçimde saklanır ve adım 3'teki fiyatlama, $A$'nın sıfır olmayan her elemanı için bir işleme mal olur.

Tablo bunu kaybeder. $A$ ve $A_B$ seyrek olsa bile $A_B^{-1} A_j$ sütunları genellikle yoğundur, çünkü seyrek bir matrisin tersi çoğunlukla yoğundur. $10^4$ satırlı ve $10^5$ sütunlu bir tabloda $10^9$ eleman vardır, oysa $A$'da $5 \cdot 10^5$ eleman olabilir. Kodların tabloyu hiç saklamamasının nedeni budur.

Yok etme sırası iyi seçilirse $A_B$'nin $L$ ve $U$ çarpanları seyrek kalabilir. Yok etme [[fill-in|dolgu]] oluşturur ve ne kadar oluşacağını sıra belirler. Simpleks yönteminin simetrik olmayan matrisleri için klasik seçim H. Markowitz'in kuralıdır [@markowitz1957]. Bu kural @sec:spm-min-degree kısmında ele alınır. Her adımda $(r_i - 1)(c_j - 1)$ değerini en küçük yapan pivotu alır. Burada $r_i$ ve $c_j$, pivotun satırındaki ve sütunundaki sıfır olmayan eleman sayılarıdır. Bu, adımın dolgusunu sınırlar. Markowitz bu kuralı tam bu amaçla, doğrusal programların taban matrisleri için ortaya koymuştur. Bir pivot ancak sütunundaki en büyük elemanın $0.1$ gibi bir katından küçük değilse kabul edilir. Bu, seyreklik ile kararlılık arasında bir uzlaşma olan [[threshold-pivoting|eşik pivotlama]]dır.

Bazı problemlerde sıralamaya hiç gerek yoktur. Ulaştırma probleminde bir taban, fabrikalardan ve pazarlardan oluşan ağın bir kapsayan ağacına karşılık gelir ve matrisi permütasyonla üçgen biçime getirilebilir. O zaman LU ayrışımında dolgu olmaz ve her çözüm ağaç boyunca bir geçiştir. Ders kitaplarındaki ulaştırma tablosu yöntemi budur.

::: check chk:lpsx-link-c3
@sec:lpsx-simplex kısmındaki diyet tablosu için $B = (x_1, s_1, s_2)$ ve $s = x_2$ alın. $d = (3, 5, 2)$ ve $r = 3$ ile pivotun $E$ eta matrisini yazın ve $A_B E$ matrisinin sütunlarının $x_1$, $s_1$ ve $x_2$ sütunları olduğunu kontrol edin.
:::
