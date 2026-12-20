---
title: Hermite normal biçimi
source: content/A6-modules/04-pid-modules-at-work/03-pidm-hermite.md
source_hash: "08f7f57a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Yalnızca satır hareketleri

Smith normal biçimi satırlar ve sütunlar üzerinde hareketler kullanır. Satır hareketleri, satırların gerdiği alt grubu korur: $H = UA$ ise ve $U$, $\mathbb{Z}$ üzerinde tersinirse, $H$'nin her satırı $A$'nın satırlarının bir tam sayı kombinasyonudur ve $A = U^{-1}H$'nin her satırı da $H$'nin satırlarının bir tam sayı kombinasyonudur. Yalnızca satır hareketleriyle genel olarak köşegen bir matrise ulaşamayız ama bir basamak yapısına ulaşabiliriz ve bir kural daha eklenirse bu basamak yapısı tek olur. A2, @sec:rcf-smith içinde $F[x]$ üzerindeki basamak yapısıyla tanışmıştı. A4'teki Bölüm 8 de @alg:modh-quotient-order içinde mertebeleri bulmak için indirgenmemiş bir basamak yapısı kullanmıştı.

::: definition def:pidm-hermite-form (Hermite normal biçimi)
$m \times n$ boyutlu bir tam sayı matrisi $H$, bir $r \geq 0$ için şu koşullar sağlandığında **Hermite normal biçimi** (Hermite normal form) içindedir:

1. $1, \dots, r$ satırları sıfırdan farklıdır ve $r + 1, \dots, m$ satırları sıfırdır;
2. $i$ numaralı satırın sıfırdan farklı ilk elemanı, yani pivotu, $j_i$ sütunundadır ve $j_1 < j_2 < \dots < j_r$ olur;
3. her pivot pozitiftir;
4. her pivotun üstündeki elemanlar indirgenmiştir: $k < i$ için $0 \leq h_{k j_i} < h_{i j_i}$.
:::

Koşul 1 ve koşul 2 bir basamak yapısı oluşturur, dolayısıyla her pivotun altındaki elemanlar $0$'dır. $r$ tam sayısı $H$'nin rankıdır ve sıfırdan farklı satırlar doğrusal bağımsızdır. Bir cisim üzerinde, pivotların $1$ olduğu aynı koşullar A1'in indirgenmiş satır basamak biçimini verir. $\mathbb{Z}$ üzerinde bir pivot genel olarak satır hareketleriyle $1$ yapılamaz ve koşul 4, “pivotun üstündeki elemanlar $0$'dır” ifadesini “pivota göre kalanlardır” ifadesiyle değiştirir.

::: theorem thm:pidm-hermite (Hermite normal biçimi)
$A$, $m \times n$ boyutlu bir tam sayı matrisi olsun.

1. $H = UA$ matrisi Hermite normal biçiminde olacak şekilde tersinir bir tam sayı matrisi $U$ vardır.
2. $H$, $A$'nın satırlarının gerdiği $\Lambda \subseteq \mathbb{Z}^n$ alt grubu tarafından belirlenir. Yani $m \times n$ boyutlu iki matris $A$ ve $B$, ancak ve ancak tersinir bir tam sayı matrisi $V$ için $B = VA$ ise aynı Hermite normal biçimine sahiptir.
:::

::: proof
1. Sütunları soldan sağa gideriz ve bulunan pivotların sayısını $r$ ile sayarız. Başlangıçta $r = 0$ olur. $j$ sütununda $r + 1, \dots, m$ satırlarındaki elemanlara bakın. Hepsi $0$ ise sonraki sütuna geçin. Aksi hâlde bunlara satır hareketleriyle Öklid algoritmasını uygulayın: sıfırdan farklı en küçük $|h_{ij}|$ değerine sahip bir satırı $r + 1$ numaralı satıra taşıyın ve alttaki her satırdan, kalanlı bölmenin verdiği katı kadar $r + 1$ numaralı satırı çıkarın. Her tur ya $r + 1$ numaralı satırın altında sıfırlarla biter ya da sıfırdan farklı en küçük mutlak değeri küçültür, dolayısıyla durur. $r + 1$ numaralı satırın elemanı negatifse satırın işaretini değiştirin. Sonra her $k \leq r$ için $k$ numaralı satırdan $\lfloor h_{kj} / h_{r+1, j} \rfloor$ çarpı $r + 1$ numaralı satırı çıkarın. Bu, $h_{kj}$'yi $[0, h_{r+1, j})$ içine koyar. Sonra $r$'ye $1$ ekleyin. Bu hareketler üstteki satırları yalnızca $j$ ve sonraki sütunlarda değiştirir, böylece önceki pivotlar üzerindeki iş bozulmaz. Her hareket, soldan tersinir bir matrisle çarpmadır ve $U$ bunların çarpımıdır.

2. $H$, satırları $h_1, \dots, h_m$ ve pivotları $p_i = h_{i j_i}$ olan Hermite normal biçiminde bir matris olsun ve $\Lambda$ onun satırlarının gerdiği alt grup olsun. Bu alt grup aynı zamanda $A$'nın satırlarının da gerdiği alt gruptur. Her $v \in \Lambda$, $v = \sum_{i \leq r} c_i h_i$ biçimindedir ve $c_i$ tam sayıdır. $c_s$ sıfırdan farklı ilk katsayıysa, basamak yapısı $v$'nin sıfırdan farklı ilk elemanının $j_s$ sütunundaki $c_s p_s$ olduğunu gösterir. Yani $j_1, \dots, j_r$ pivot sütunları, $\Lambda$'nın bir vektörünün sıfırdan farklı ilk elemanını taşıdığı sütunlardır ve $p_s$, $j_s$ sütununda başlayan $\Lambda$ vektörlerinin en küçük pozitif ilk elemanıdır. İkisi de yalnızca $\Lambda$'ya bağlıdır.

Şimdi $H'$, satırları $h'_i$ olan ve $\Lambda$'yı geren, Hermite normal biçiminde ikinci bir matris olsun. Pivot sütunları ve pivotları aynıdır. Bir $i \leq r$ için $h_i \neq h'_i$ olduğunu varsayalım. $d = h_i - h'_i$ farkı $\Lambda$ içindedir ve $j_i$'ye kadar olan sütunlarda $0$'dır, çünkü iki satır da orada $p_i$ ile başlar. $d = \sum c_k h_k$ yazın. Önceki paragraf gereğince sıfırdan farklı ilk katsayı, $s > i$ olan bir $c_s$'dir ve $d$'nin $j_s$ sütunundaki elemanı $c_s p_s \neq 0$'dır. Ama koşul 4 gereğince hem $h_{i j_s}$ hem de $h'_{i j_s}$, $[0, p_s)$ içindedir, bu yüzden farklarının mutlak değeri $p_s$'den küçüktür. Bu bir çelişkidir, dolayısıyla $H = H'$.

$B = VA$ ise $A$ ile $B$'nin satırları aynı $\Lambda$'yı gerer, bu yüzden aynı Hermite normal biçimine sahiptirler. Tersine, $UA = H = U'B$ ise $B = U'^{-1}UA$ olur.
:::

Teorem, $\mathbb{Z}^n$'nin alt grupları için bir normal biçim verir, çünkü her alt grup sonlu sayıda vektörle gerilir (@thm:fab-subgroup-free). Sonlu iki vektör listesi, ancak ve ancak Hermite normal biçimlerinin sıfırdan farklı satırları aynıysa aynı alt grubu gerer. Smith normal biçimi bunu yapamaz: o, $\mathbb{Z}^n / \Lambda$ bölümünü izomorfizma farkıyla betimler ve birçok farklı alt grubun bölümleri izomorftur.

::: example ex:pidm-hermite-circulant (Dairesel matris)
@ex:pidm-circulant içindeki dairesel matrisin satırlarını alın. Sütun 1'in en küçük elemanı $2$'dir ve satır 2'dedir. $R_1$ ile $R_2$'yi değiştirin, sonra $R_2 - 2R_1$ ve $R_3 - 3R_1$ işlemlerini yapın:
$$ \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & -14 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 22 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} . $$
İkinci adım $R_3 - 5R_2$'dir. Üçüncü adım $R_2$'nin işaretini değiştirir ve yeni pivot $2$'nin üstündeki $4$'ü $R_1 - 2R_2$ ile indirger. Sonuncusu $36$'nın üstündeki elemanları indirger: $-14 = (-1) \cdot 36 + 22$ olduğundan $R_1 + R_3$ yapılır ve $10$ zaten $[0, 36)$ içindedir. Pivotların çarpımı $2 \cdot 2 \cdot 36 = 144 = \det A$'dır.
:::

## Algoritma

::: algorithm alg:pidm-hermite (Hermite normal biçimi)
Girdi: $m \times n$ boyutlu bir tam sayı matrisi $A$. Çıktı: Hermite normal biçiminde $H$, $H = UA$ olacak şekilde tersinir bir $U$ ve $r$ rankı.

1. $H \gets A$, $U \gets I_m$, $r \gets 0$
2. $j = 1, 2, \dots, n$ için, $r < m$ olduğu sürece
3. | tekrarlayın: $h_{ij} \neq 0$ olan $i > r$ satırları arasından $|h_{ij}|$ en küçük olanı $r + 1$ numaralı satıra taşıyın ve $i > r + 1$ olan her satırdan $\operatorname{quo}(h_{ij}, h_{r+1, j})$ çarpı $r + 1$ numaralı satırı çıkarın; bunu tüm $i > r + 1$ için $h_{ij} = 0$ olana kadar sürdürün
4. | $h_{r+1, j} = 0$ ise sonraki $j$'ye geçin
5. | $h_{r+1, j} < 0$ ise $r + 1$ numaralı satırın işaretini değiştirin
6. | $k = 1, \dots, r$ için: $k$ numaralı satırdan $\lfloor h_{kj} / h_{r+1, j} \rfloor$ çarpı $r + 1$ numaralı satırı çıkarın
7. | $r \gets r + 1$
8. $H$, $U$ ve $r$ değerlerini döndürün

$H$ üzerindeki her hareket $U$ üzerinde de yapılır. Algoritmanın yazdığı her sayı, tersinir tam sayı matrislerinin çarpımının $A$ ile çarpımının bir elemanıdır ama büyük matrislerde bu elemanlar hızla büyüyebilir.
:::

$U$'yu $H$'nin yanında tutan `examples/A6/pidwork` içindeki adım 5, 6 ve 7:

```go file=examples/A6/pidwork/pidwork.go region=hermite
if h[r][j].Sign() < 0 { // make the pivot positive
    for k := range h[r] {
        h[r][k].Neg(h[r][k])
    }
    for k := range u[r] {
        u[r][k].Neg(u[r][k])
    }
}
for i := 0; i < r; i++ {
    q := new(big.Int).Div(h[i][j], h[r][j]) // floor, as h[r][j] > 0
    subRow(h, i, r, q)
    subRow(u, i, r, q)
}
r++
```

`math/big` içindeki `Div` fonksiyonu, bölen pozitif olduğunda $-\infty$ yönüne yuvarlar. Bu, adım 6'daki taban fonksiyonudur. Testler fonksiyonu $300$ rastgele matris üzerinde çalıştırır, $H = UA$, $\det U = \pm 1$ ve @def:pidm-hermite-form koşullarını kontrol eder, ayrıca teoremdeki madde 2'yi kontrol eder: rastgele tersinir bir $V$ için $A$ ve $VA$ matrisleri aynı $H$'yi verir.

## Düzlemin alt kafesleri

Sonlu indeksi $n$ olan bir $\Lambda \subseteq \mathbb{Z}^2$ alt grubunun rankı $2$'dir. Hermite normal biçiminin sıfırdan farklı iki satırı vardır ve basamak yapısına göre biçimi şöyledir:
$$ \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}, \qquad a, d > 0, \quad 0 \leq b < d , $$
burada $ad = n$'dir, çünkü indeks determinantın mutlak değeridir (@prop:fab-index-det). @thm:pidm-hermite gereğince her $\Lambda$'nın böyle tek bir tabanı vardır. Bu, @prop:snf-sublattice-count içindeki listedir. Yani A4 Hermite normal biçimini düzlemde zaten yazmıştı ve onun $\sigma(n) = \sum_{d \mid n} d$ sayımı bu matrislerin sayısıdır. @fig:pidm-hermite içindeki resim iki tabanıyla bir alt grubu, @fig:pidm-sublattices içindeki resim ise @ex:snf-index-four içindeki indeksi $4$ olan yedi kafesi gösterir.

::: figure fig:pidm-hermite {fig=a6-pidm-hermite width=0.9}
$(3, 1)$ ve $(1, 3)$ vektörlerinin gerdiği, indeksi $8$ olan $\Lambda \subseteq \mathbb{Z}^2$ alt grubu. Solda: bu tabanın hücresi. Sağda: $0 \leq b < d$ olmak üzere $(a, b)$, $(0, d)$ biçimindeki tek taban olan Hermite tabanı $(1, 3)$, $(0, 8)$'in hücresi. İki hücrenin de alanı $8$'dir ve $\Lambda$, $y \equiv 3x \pmod 8$ olan $(x, y)$ noktalarının kümesidir.
:::

::: figure fig:pidm-sublattices {fig=a6-pidm-sublattices width=0.95}
$\mathbb{Z}^2$ içindeki indeksi $4$ olan yedi alt grup; her birinin Hermite tabanı $(a, b)$, $(0, d)$ ve bölümü gösterilmiştir. Altı bölüm $\mathbb{Z}/4$'tür; ortadaki $2\mathbb{Z}^2$ alt grubunun bölümü $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir.
:::

$\mathbb{Z}^3$ içinde aynı sayım üst üçgen matrislerle işler. @exr:pidm-hermite-count indeksi $p$ olan alt grupları sayar.

## Tam sayılar üzerinde doğrusal denklem sistemleri

Smith normal biçimi doğrusal denklemleri tam sayılarda çözer. $R$ bir esas ideal bölgesi, $A$ onun üzerinde $m \times n$ boyutlu bir matris ve $b \in R^m$ olsun. $Ax = b$ olan tüm $x \in R^n$ vektörlerini arıyoruz.

::: theorem thm:pidm-integer-systems (Bir esas ideal bölgesi üzerinde doğrusal sistemler)
$D = PAQ$, $A$'nın sıfırdan farklı köşegen elemanları $d_1, \dots, d_r$ olan Smith normal biçimi ve $c = Pb$ olsun.

1. $Ax = b$ sisteminin ancak ve ancak $i \leq r$ için $d_i \mid c_i$ ve $r < i \leq m$ için $c_i = 0$ ise $R^n$ içinde çözümü vardır.
2. Bu durumda çözümler şunlardır:
$$ x = Q y, \qquad y = (c_1/d_1, \dots, c_r/d_r, t_{r+1}, \dots, t_n), \qquad t_{r+1}, \dots, t_n \in R \text{ keyfi} , $$ {#eq:pidm-solutions}
yani çözümler $x_0 + Rq_{r+1} + \dots + Rq_n$ kümesini oluşturur; burada $x_0 = Q(c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$ ve $q_{r+1}, \dots, q_n$, $Q$'nun son $n - r$ sütunudur.
3. Bu sütunlar, $\{x \in R^n : Ax = 0\}$ modülünün bir tabanını oluşturur.
:::

::: proof
$Q$, $R$ üzerinde tersinir olduğundan $y \mapsto Qy$ dönüşümü $R^n$'nin kendisi üzerine birebir örten bir dönüşümdür. $P$ tersinir olduğundan $Ax = b$ eşitliği ancak ve ancak $PAx = Pb$ ise geçerlidir. Yani $x = Qy$, ancak ve ancak $Dy = c$ ise $Ax = b$'yi çözer. $Dy = c$ sisteminin $i$ numaralı satırı, $i \leq r$ için $d_i y_i = c_i$ ve $i > r$ için $0 = c_i$ der. $R$ bir bölge olduğundan bu denklemlerin çözümü ancak ve ancak madde 1'in koşulları sağlanırsa vardır ve o zaman $i \leq r$ için $y_i = c_i / d_i$ olur, $y_{r+1}, \dots, y_n$ ise serbesttir. Bu, madde 2'dir. Madde 3 için $b = 0$ alın, yani $c = 0$: çözümler $y = (0, \dots, 0, t_{r+1}, \dots, t_n)$ olan $Qy$ vektörleridir, yani $\sum t_k q_k$ kombinasyonlarıdır. $q_k$'lar tersinir $Q$ matrisinin sütunları olduğundan doğrusal bağımsızdır.
:::

$\det A \neq 0$ olan kare bir $A$ için teorem, A3'teki @exr:fab-smith-1861 testini verir.

::: example ex:pidm-system (Üç bilinmeyenli iki denklemlik bir sistem)
$2x_1 + 4x_2 + 6x_3 = b_1$, $4x_1 + 6x_2 + 8x_3 = b_2$ sistemini tam sayılarda çözün. $C_2 - 2C_1$, $C_3 - 3C_1$, $R_2 - 2R_1$, $C_3 - 2C_2$ ve $-R_2$ hareketleri şunu verir:
$$ PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}, \qquad P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -2 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix} . $$
Burada $c = Pb = (b_1, 2b_1 - b_2)$'dir. Madde 1 gereğince ancak ve ancak $b_1$ ve $2b_1 - b_2$ çiftse, yani $b_1$ ve $b_2$ ikisi de çiftse çözüm vardır. $b = (4, 2)$ için $c = (4, 6)$ ve $y = (2, 3, t)$ olur, dolayısıyla çözümler şunlardır:
$$ x = Q y = (-4, 3, 0) + t\,(1, -2, 1), \qquad t \in \mathbb{Z} . $$
$\mathbb{Q}$ üzerinde sistemin her $b$ için çözümü vardır, çünkü $A$'nın rankı $2$'dir. $\mathbb{Z}$ üzerinde $b = (1, 0)$ sağ tarafının çözümü yoktur, çünkü $2x_1 + 4x_2 + 6x_3$ çifttir.
:::

::: algorithm alg:pidm-solve (Bir doğrusal sistemin tam sayı çözümleri)
Girdi: $m \times n$ boyutlu bir tam sayı matrisi $A$ ve $b \in \mathbb{Z}^m$. Çıktı: “çözüm yok” ya da @eq:pidm-solutions içindeki gibi $x_0$ ve $Ax = 0$ çözümlerinin bir tabanı $q_{r+1}, \dots, q_n$.

1. @alg:snf-smith ile $D = PAQ$ ve onun $r$ rankını hesaplayın
2. $c \gets Pb$
3. $i = 1, \dots, m$ için: $i > r$ ve $c_i \neq 0$ ise ya da $i \leq r$ ve $d_i \nmid c_i$ ise “çözüm yok” döndürün
4. $y \gets (c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$
5. $x_0 = Qy$ ve $Q$'nun $r + 1, \dots, n$ sütunlarını döndürün
:::

`examples/A4/smith` içindeki Smith normal biçimiyle birlikte, `examples/A6/pidwork` içindeki adım 3:

```go file=examples/A6/pidwork/pidwork.go region=solve
for i := range c {
    if i >= s.Rank {
        if c[i].Sign() != 0 {
            return Solution{}, ErrNoSolution // the row 0 = c_i
        }
        continue
    }
    q, r := new(big.Int).QuoRem(c[i], s.D[i][i], new(big.Int))
    if r.Sign() != 0 {
        return Solution{}, ErrNoSolution // d_i does not divide c_i
    }
    y[i] = q
}
```

Testler @ex:pidm-system örneğini elle bulunan $P$ ve $Q$ matrisleriyle kontrol eder. Birkaç sistem daha üzerinde $x_0$'ın sistemi çözdüğünü ve $A$'nın çekirdek tabanının her vektörünü sıfırladığını kontrol ederler. Determinantı sıfırdan farklı $2 \times 2$ boyutlu $200$ rastgele sistemde ise cevabı bir kutu içindeki çözüm aramasıyla karşılaştırırlar.

::: check chk:pidm-hermite
1. $\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ matrisinin Hermite normal biçimini bulun.
2. $(1, 2), (3, 4)$ satırları ile $(1, 0), (0, 2)$ satırları $\mathbb{Z}^2$'nin aynı alt grubunu gerer mi?
3. $4x + 6y = 10$ denkleminin bütün tam sayı çözümlerini bulun.
:::
