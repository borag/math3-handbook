---
title: Cramer kuralı ve ters
source: content/A1-linear-algebra/07-determinants/07-cramer.md
source_hash: "5fe8423f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2 \times 2$ bir matris için Bölüm 3, tersi bir formülle, @eq:inverse-two ile bulmuştu: köşegen elemanlarının yerini değiştirin, diğer ikisinin işaretini değiştirin ve $ad - bc$ ile bölün. Bu matrisin $d$, $-b$, $-c$, $a$ elemanları kofaktörlerdir. Aynısı her boyutta geçerlidir.

::: definition def:adjugate (Ek matris)
$n \times n$ bir $A$ matrisinin **ek matris**i (adjugate), $(i, j)$ elemanı $C_{ji}$ kofaktörü olan $n \times n$ boyutundaki $\operatorname{adj} A$ matrisidir. Bu, kofaktörler matrisinin devriğidir.
:::

::: lean def:adjugate
:::

İndislerin sırasına dikkat edin: $A$'nın $(j, i)$ elemanının kofaktörü $(i, j)$ yerine gider. $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ için kofaktörler $C_{11} = d$, $C_{12} = -c$, $C_{21} = -b$ ve $C_{22} = a$'dır, dolayısıyla
$$ \operatorname{adj} A = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} . $$

::: proposition prop:adjugate (Ek matris ve ters)
Her $n \times n$ boyutundaki $A$ matrisi için
$$ A \operatorname{adj} A = (\operatorname{adj} A) A = (\det A)\, I . $$
Dolayısıyla $\det A \neq 0$ ise
$$ A^{-1} = \frac{1}{\det A} \operatorname{adj} A . $$ {#eq:inverse-adjugate}
:::

::: proof
$A \operatorname{adj} A$ çarpımının $(i, k)$ elemanı $a_{i1}C_{k1} + a_{i2}C_{k2} + \dots + a_{in}C_{kn}$'dir. $k = i$ için bu, @prop:cofactor-expansion gereğince $\det A$'nın $i$. satıra göre açılımıdır. $k \neq i$ için $A'$, $A$ matrisinin $k$. satırı yerine $i$. satırın yazılmasıyla elde edilen matris olsun. $C_{k1}, \dots, C_{kn}$ kofaktörleri $k$. satırı kullanmaz, bu yüzden $A$ ve $A'$ için aynıdır ve toplam, $\det A'$'nın $k$. satıra göre açılımıdır. Ama $A'$ matrisinin iki satırı eşittir, dolayısıyla toplam 0'dır. Bu, $A \operatorname{adj} A = (\det A) I$ eşitliğini ispatlar. Aynı argüman sütunlar ve @eq:cofactor-column için uygulanırsa $(\operatorname{adj} A) A = (\det A) I$ elde edilir. $\det A \neq 0$ ise $\det A$'ya bölün.
:::

::: lean prop:adjugate
:::

İspat, yolda yararlı bir olguyu da gösterir: $A$'nın bir satırı ile başka bir satırın kofaktörlerinin çarpımı 0 verir. Buna [yabancı kofaktörlerle açılım]{.idx} denir.

::: example ex:inverse-adjugate (Kofaktörlerle bir ters)
$A = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \\ 1 & 0 & 1 \end{bmatrix}$ olsun. Dokuz kofaktörü şunlardır:
$$ C_{11} = 1, \; C_{12} = 3, \; C_{13} = -1, \; C_{21} = -2, \; C_{22} = 1, \; C_{23} = 2, \; C_{31} = 6, \; C_{32} = -3, \; C_{33} = 1 . $$
1\. satıra göre açılım $\det A = 1 \cdot 1 + 2 \cdot 3 + 0 = 7$ verir. $C_{ji}$'yi $(i, j)$ yerine yazın:
$$ A^{-1} = \frac17 \begin{bmatrix} 1 & -2 & 6 \\ 3 & 1 & -3 \\ -1 & 2 & 1 \end{bmatrix} . $$
$AA^{-1}$ çarpımının bir elemanını kontrol edin: $A$'nın 2. satırı ile 2. sütunun çarpımı $\tfrac17(0 \cdot (-2) + 1 \cdot 1 + 3 \cdot 2) = 1$'dir.
:::

## Cramer kuralı

Ters için olan formül, kare bir sistemin çözümü için de bir formül verir.

::: corollary cor:cramer (Cramer kuralı)
$A$, $\det A \neq 0$ olan $n \times n$ bir matris olsun ve $\mathbf{b}$, $\mathbb{R}^n$ içinde bir vektör olsun. $A\mathbf{x} = \mathbf{b}$ sisteminin tek bir çözümü vardır ve
$$ x_i = \frac{\det B_i}{\det A} \quad \text{şu değerler için: } i = 1, \dots, n , $$ {#eq:cramer}
burada $B_i$, $A$ matrisinin $i$. sütunu yerine $\mathbf{b}$ yazılmış hâlidir.
:::

::: proof
@thm:det-invertible gereğince $A$ tersinirdir, bu yüzden tek çözüm $\mathbf{x} = A^{-1}\mathbf{b} = \frac{1}{\det A} (\operatorname{adj} A) \mathbf{b}$'dir. $(\operatorname{adj} A)\mathbf{b}$ vektörünün $i$. elemanı $C_{1i}b_1 + C_{2i}b_2 + \dots + C_{ni}b_n$'dir. Bu, $\det B_i$'nin $i$. sütununa göre açılımıdır. Gerçekten de $B_i$ matrisinin o sütununda $b_1, \dots, b_n$ elemanları vardır ve diğer sütunlarda $A$ ile aynıdır, bu yüzden $i$. sütun boyunca kofaktörleri $A$'nın kofaktörleridir.
:::

::: lean cor:cramer
:::

::: example ex:cramer-two (İki bilinmeyen için Cramer kuralı)
$2x + y = 3$ ve $5x + 3y = 7$ sistemini çözün. Burada $\det A = 2 \cdot 3 - 1 \cdot 5 = 1$ ve
$$ x = \begin{vmatrix} 3 & 1 \\ 7 & 3 \end{vmatrix} = 2, \qquad y = \begin{vmatrix} 2 & 3 \\ 5 & 7 \end{vmatrix} = -1 . $$
Kontrol edin: $2 \cdot 2 - 1 = 3$ ve $5 \cdot 2 - 3 = 7$.
:::

Cramer kuralı, çözümün verilere nasıl bağlı olduğunu gösterir: her $x_i$, payı ve paydası $A$ ile $\mathbf{b}$'nin elemanlarının polinomları olan bir kesirdir. Bütün elemanlar tam sayıysa ve $\det A = \pm 1$ ise çözümün elemanları tam sayıdır ve @eq:inverse-adjugate gereğince $A^{-1}$'in elemanları da tam sayıdır.

## Programlar neden kullanmaz

Bir yöntem olarak Cramer kuralı $n + 1$ determinant demektir. Her biri yok etme ile yaklaşık $\tfrac23 n^3$ işlem tutar, dolayısıyla kural yaklaşık $\tfrac23 n^4$ işlem tutar. Oysa tek bir yok etme sistemi yaklaşık $\tfrac23 n^3$ işlemle çözer. Determinantlar kofaktörlerle hesaplanırsa durum çok daha kötüdür. Go fonksiyonu kısadır.

::: algorithm alg:cramer (Cramer kuralı)
1. @alg:det-elimination ile $d = \det A$ hesaplayın; $d = 0$ ise durun: kural uygulanamaz
2. $i = 1, 2, \dots, n$ için
3. | $B_i$, $A$ matrisinin $i$. sütunu yerine $\mathbf{b}$ yazılmış hâli olsun
4. | $x_i = \det B_i / d$ olsun
5. $\mathbf{x}$ değerini döndürün
:::

```go file=examples/A1/det/cramer.go region=cramer
n := len(a)
d := Det(a)
if d == 0 {
    return nil, ErrSingular
}
x := make([]float64, n)
for i := 0; i < n; i++ {
    bi := clone(a)
    for r := 0; r < n; r++ {
        bi[r][i] = b[r] // column i of a becomes b
    }
    x[i] = Det(bi) / d
}
return x, nil
```

@fig:cramer-cost, rastgele matrisler üzerinde üç yöntemin sürelerini gösteriyor. Kofaktör açılımı $n = 11$ için 20 saniye ister ve $n = 15$ için yaklaşık bir hafta isterdi. Yok etme ile Cramer kuralı, yok etmeye göre $n$'nin bir kuvveti kadar daha hızlı büyür ve $n = 256$ için yaklaşık 260 kat daha yavaştır. Kurala karşı ikinci bir neden daha vardır. Yuvarlama hatalarıyla birlikte, kuralın hesapladığı çözüm, kısmi pivotlamalı yok etmenin çözümünden çok daha büyük bir $A\mathbf{x} - \mathbf{b}$ artığı bırakabilir, bu daha $n = 2$ için bile olur [@higham2002, Bölüm 1].

::: figure fig:cramer-cost {fig=a1-cramer-cost width=0.9}
Rastgele $n \times n$ bir matris için $A\mathbf{x} = \mathbf{b}$ sisteminin çözüm süresi; Go ile, tek çekirdekte, logaritmik ölçeklerle. Kofaktör açılımı yalnızca $\det A$'yı hesaplar, $n!$ gibi büyür ve $n = 11$ için 20 saniye ister. Determinantları yok etmeyle hesaplayan Cramer kuralı $n^4$ gibi, geriye doğru yerine koymalı yok etme ise $n^3$ gibi büyür; kesikli doğruların eğimleri bunlardır.
:::

Cramer kuralının ve ek matrisin değeri ispatlarda ve küçük durumlardadır. Bunlar, $\det A \neq 0$ olan yerlerde $A^{-1}$ ve çözümün elemanlara sürekli olarak bağlı olduğunu gösterir ve içinde harfler bulunan $2 \times 2$ ve $3 \times 3$ sistemler için kesin cevaplar verir.

::: pitfall pit:cramer-singular
Cramer kuralı $\det A \neq 0$ ister. $\det A = 0$ ise sistemin ya çözümü yoktur ya da sonsuz çoklukta çözümü vardır ve @eq:cramer sıfıra bölme yapar. Bütün $\det B_i$ değerleri de 0 olsa bile kural hangi durumun geçerli olduğunu söylemez; yok etme söyler.
:::

::: check chk:cramer
1. $A = \begin{bmatrix} 4 & 3 \\ 1 & 1 \end{bmatrix}$ için $\operatorname{adj} A$ ve $A^{-1}$ matrislerini bulun.
2. $x + 2y = 4$, $3x - y = 5$ sistemini Cramer kuralıyla çözün.
3. $3 \times 3$ bir matris için $\det A = 2$ olsun. $A \operatorname{adj} A = (\det A) I$ eşitliğini ve çarpım kuralını kullanarak $\det(\operatorname{adj} A)$ değerini bulun.
:::
