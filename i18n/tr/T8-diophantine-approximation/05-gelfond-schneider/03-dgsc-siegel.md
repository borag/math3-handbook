---
title: Siegel lemması
source: content/T8-diophantine-approximation/05-gelfond-schneider/03-dgsc-siegel.md
source_hash: "fb0f1ae9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N > M$ bilinmeyenli, tam sayı katsayılı $M$ doğrusal denklemden oluşan bir sistemin sıfırdan farklı bir tam sayı çözümü vardır. Bu çözüm ne kadar büyük olmak zorundadır? Doğrusal cebirin formülleri, katsayılardan oluşan $M \times M$ boyutunda determinantlar verir. $N$, $M$'den çok daha büyükse çok daha iyi çözümler vardır. Onları bulmak için sistemi çözmeyiz. Sayarız.

## Sayma

$3x - 2y = 0$ denklemini alın; bir de $0 \leq x, y \leq 6$ olan $49$ ikiliyi alın. $3x - 2y$ değeri $-12$ ile $18$ arasında bir tam sayıdır, bu yüzden en çok $31$ değer alır. İki ikilinin değeri aynı olmak zorundadır. Bunların farkı bir çözümdür ve bu çözümün her iki koordinatı da mutlak değerce en çok $6$'dır. @fig:dgsc-siegel bunu gösteriyor. Bu, güvercin yuvası ilkesidir: sonlu bir kümeden daha küçük bir kümeye giden bir dönüşüm birebir değildir.

::: figure fig:dgsc-siegel {fig=t8-dgsc-siegel width=0.9}
Solda: $0 \leq x, y \leq 6$ koşulunu sağlayan $49$ tane $(x, y)$ ikilisi. Sağda: $-12$ ile $18$ arasındaki, $3x - 2y$ ifadesinin değeri olabilecek $31$ tam sayı. İçi boş daireler, yani $-11$ ve $17$, değer değildir. $(0, 0)$ ve $(2, 3)$ ikililerinin değeri aynıdır, bu yüzden $(2, 3)$ bir çözümdür.
:::

$x \in \mathbb{R}^N$ için $\lvert x\rvert_\infty = \max_j\lvert x_j\rvert$ olsun.

::: lemma lem:dgsc-siegel (Siegel lemması) {lean="none: Mathlib has it for the sup norm as Int.Matrix.exists_ne_zero_int_vec_norm_le"}
$1 \leq M < N$ olsun ve $A \geq 1$ bir tam sayı olsun. $a_{ij}$ sayıları, $\lvert a_{ij}\rvert \leq A$ koşulunu $1 \leq i \leq M$ ve $1 \leq j \leq N$ için sağlayan tam sayılar olsun. Bu durumda şunları sağlayan bir $x \in \mathbb{Z}^N$, $x \neq 0$ vardır:
$$ \sum_{j=1}^Na_{ij}x_j = 0 \quad (1 \leq i \leq M), \qquad \lvert x\rvert_\infty \leq (NA)^{M/(N-M)} . $$ {#eq:dgsc-siegel}
:::

::: proof
$X = (NA)^{M/(N-M)}$ olsun ve $B$, $B \leq X$ koşulunu sağlayan en büyük tam sayı olsun. $NA \geq 1$ olduğundan $B \geq 1$ olur. $0 \leq x_j \leq B$ koşulunu sağlayan $(B+1)^N$ tane $x \in \mathbb{Z}^N$ vektörü vardır.

Bir $i$ satırını sabit tutalım. $p_i$ bu satırın pozitif katsayılarının toplamı, $-n_i$ de negatif katsayılarının toplamı olsun. Kutu üzerinde satırın değeri $-n_iB$ ile $p_iB$ arasındadır. $p_i + n_i \leq NA$ olur. Demek ki satır en çok $NAB + 1$ değer alır ve kutunun görüntüsünün en çok $(NAB+1)^M$ elemanı vardır. $NA \geq 1$ olduğundan şu elde edilir:
$$ (NAB+1)^M \leq (NA)^M(B+1)^M . $$
Şimdi $B + 1 > X$ olduğundan $(B+1)^{N-M} > (NA)^M$ olur. Dolayısıyla $(NAB+1)^M < (B+1)^N$ olur. Kutunun iki farklı vektörünün görüntüsü aynıdır. Bunların farkı olan $x$ sıfır değildir, sistemi çözer ve koordinatlarının mutlak değeri en çok $B$'dir.
:::

Buna **Siegel lemması** (Siegel's lemma) denir. Siegel onu 1929'da kullandı [@siegel1929]. Sıfır olan katsayılara izin verilir ve bütün katsayıları sıfır olan bir sistemde $A = 1$ alınır.

::: example ex:dgsc-two-equations (Altı bilinmeyenli iki denklem)
Şu sistemi ele alalım:
$$ \begin{aligned} 3x_1 - 7x_2 + 2x_3 + 9x_4 - 4x_5 + x_6 &= 0 , \\ 5x_1 + x_2 - 8x_3 + 2x_4 + 6x_5 - 3x_6 &= 0 . \end{aligned} $$
Burada $M = 2$, $N = 6$ ve $A = 9$'dur, bu yüzden sınır $54^{2/4} = 7.348\ldots$ olur. $B = 7$ olan kutunun $8^6 = 262\,144$ noktası vardır. Birinci satırın pozitif ve negatif katsayılarının toplamları $15$ ve $-11$'dir, bu yüzden satırın kutu üzerindeki değerleri $26 \cdot 7 + 1 = 183$ tam sayı arasındadır. İkinci satır için bu sayı $25 \cdot 7 + 1 = 176$'dır. Görüntünün en çok $183 \cdot 176 = 32\,208$ noktası vardır. Demek ki ortalama olarak yaklaşık sekiz vektör aynı görüntüyü paylaşır.

Lemma, $\lvert x\rvert_\infty \leq 7$ koşulunu sağlayan bir çözümü güvence altına alır. En küçük çözümler çok daha küçüktür: $\lvert x\rvert_\infty = 1$ koşulunu yalnızca $x = (-1, -1, 0, 0, 1, 0)$ çözümü ve onun ters işaretlisi sağlar. $-3 + 7 - 4 = 0$ ve $-5 - 1 + 6 = 0$ olduğunu kontrol ederiz.
:::

İspat hızlı bir yöntem vermez, çünkü kutu büyüktür. `examples/T8/siegel` içindeki program bütün çözümlerin kafesiyle çalışır. Bir taban hesaplar, taban vektörlerini kısaltır, sonra da o ana kadarki en iyi vektörden daha kısa olabilecek bütün bileşimleri dener:

```go file=examples/T8/siegel/dgsc_smallest.go region=search
// Smallest returns a nonzero integer solution x of the system ax = 0 for which
// the largest |x_j| is as small as possible. There must be more unknowns than
// independent equations, and the coefficients must be small.
func Smallest(a [][]int64) []int64 {
    basis := kernel(a)
    shorten(basis)
    width := widths(basis) // x = sum c_i basis[i] has |c_i| <= width[i] max|x_j|
    best := basis[0]
    for _, b := range basis {
        if size(b) < size(best) {
            best = b
        }
    }
    var try func(i int, x []int64)
    try = func(i int, x []int64) {
        if i == len(basis) {
            if s := size(x); s > 0 && s < size(best) {
                best = x
            }
            return
        }
        limit := floor(new(big.Rat).Mul(width[i], big.NewRat(size(best)-1, 1)))
        for c := -limit; c <= limit; c++ {
            try(i+1, addMul(x, c, basis[i]))
        }
    }
    try(0, make([]int64, len(best)))
    return best
}
```

## Üs

Çözümün büyüklüğü, $A$'dan çok $M/(N - M)$ üssüne bağlıdır. @fig:dgsc-siegel-table içinde katsayılar bütün satırlarda $9$ ile sınırlıdır. Fazladan bir bilinmeyen olduğunda sınır $(NA)^M$ gibi büyür. Bilinmeyen sayısı denklem sayısının iki katı olduğunda üs $1$'dir. @sec:dgsc-gelfond kısmında kullandığımız durum budur. Bölüm 7, lemmanın keskin biçimini, katsayılara olabilecek en iyi bağımlılıkla verir.

::: figure fig:dgsc-siegel-table {fig=t8-dgsc-siegel-table width=0.85}
Bir sistemin beş biçimi için $M/(N - M)$ üssü ve $A = 9$ için $(NA)^{M/(N-M)}$ sınırı.
:::

## Bir sayı cismindeki katsayılar

Gelfond'un ispatında katsayılar cebirsel tam sayılardır. Her birini bir tam tabanda yazarız ve $K$ üzerindeki bir denklem, $\mathbb{Z}$ üzerinde $d$ denkleme dönüşür.

::: corollary cor:dgsc-siegel-number-field (Bir sayı cisminde Siegel lemması) {lean="none: Mathlib has a version with another constant, NumberField.house.exists_ne_zero_int_vec_house_le"}
$K \subset \mathbb{C}$, derecesi $d$ olan ve $\omega_1, \dots, \omega_d$ tam tabanı verilen bir sayı cismi olsun. Yalnızca $K$'ye ve bu tabana bağlı olan, şu özelliğe sahip bir $c_K \geq 1$ sabiti vardır. $A \geq 1$ gerçek sayı olsun ve $a_{ij} \in \mathcal{O}_K$ elemanları $\operatorname{house}(a_{ij}) \leq A$ koşulunu $1 \leq i \leq M$ ve $1 \leq j \leq N$ için sağlasın. $\sum_ja_{ij}x_j = 0$ denklemlerini $1 \leq i \leq M$ için ele alalım.

1. $dM < N$ ise bu denklemlerin $\lvert x\rvert_\infty \leq (c_KNA)^{dM/(N-dM)}$ koşulunu sağlayan bir $x \in \mathbb{Z}^N$, $x \neq 0$ çözümü vardır.
2. $M < N$ ise bu denklemlerin şunu sağlayan bir $x \in \mathcal{O}_K^N$, $x \neq 0$ çözümü vardır:
$$ \operatorname{house}(x_j) \leq c_K(c_KNA)^{M/(N-M)} \qquad (1 \leq j \leq N) . $$ {#eq:dgsc-siegel-field}
:::

::: proof
*Sabit.* $S$, elemanları $\sigma_k(\omega_l)$ olan matris olsun. @prop:nrmd-square gereğince $\det(S)^2$, $K$'nin diskriminantıdır ve bu sıfır değildir. Demek ki $S$ tersinirdir. $c_0 \geq 1$, $S^{-1}$ matrisinin her satırındaki mutlak değerlerin toplamından küçük olmayan bir sayı olsun. $W$, $\operatorname{house}(\omega_l)$ sayılarının en büyüğü olsun. $W$ en az $1$'dir. $c_K = dWc_0$ alırız.

$y = y_1\omega_1 + \dots + y_d\omega_d$ ve $y_l \in \mathbb{Z}$ olsun. $\sigma_k(y)$ sayılarının vektörü, $S$ ile $y_l$ sayılarının vektörünün çarpımıdır. Demek ki şunlar geçerlidir:
$$ \lvert y_l\rvert \leq c_0\operatorname{house}(y) \qquad\text{ve}\qquad \operatorname{house}(y) \leq dW\max_l\lvert y_l\rvert . $$ {#eq:dgsc-coordinates}

*Madde 1.* $a_{ijl}$ tam sayılar olmak üzere $a_{ij} = \sum_la_{ijl}\omega_l$ yazalım. Bunlar mutlak değerce en çok $c_0A$'dır. $x_j$ tam sayıları için $\sum_ja_{ij}x_j = 0$ denklemi, $d$ tane $\sum_ja_{ijl}x_j = 0$ denklemine denktir. Şimdi @lem:dgsc-siegel sonucunu $N$ bilinmeyenli $dM$ denkleme, sınır olarak $c_0A$'yı aşmayan en büyük tam sayıyı alarak uygulayalım.

*Madde 2.* $x_{jk}$ tam sayı bilinmeyenler olmak üzere $x_j = \sum_kx_{jk}\omega_k$ yazalım. Denklemler $\sum_{j,k}(a_{ij}\omega_k)x_{jk} = 0$ olur. Katsayıların evi en çok $AW$'dir. Önceki gibi, $\mathbb{Z}$ üzerinde $dN$ bilinmeyenli $dM$ denklem elde ederiz ve katsayıların büyüklüğü en çok $c_0AW$'dir. @lem:dgsc-siegel şunu sağlayan bir çözüm verir:
$$ \lvert x_{jk}\rvert \leq (dNc_0AW)^{dM/(dN-dM)} = (c_KNA)^{M/(N-M)} . $$
Bu çözüm sıfır değildir, bu yüzden en az bir $x_j$ sıfır değildir. @eq:dgsc-coordinates gereğince $\operatorname{house}(x_j) \leq dW(c_KNA)^{M/(N-M)}$ olur ve $dW \leq c_K$'dir.
:::

Madde 2'de $d$ derecesi üste yer almaz. Madde 1'de yer alır ve bilinmeyenler rasyonel tam sayılardır.

::: check chk:dgsc-siegel
1. @lem:dgsc-siegel, $A = 100$ olan üç bilinmeyenli bir denklem için ne verir?
2. İspat neden $-B \leq x_j \leq B$ kutusunu değil de $0 \leq x_j \leq B$ kutusunu kullanır?
3. $K = \mathbb{Q}(\sqrt2)$ ve $1, \sqrt2$ tabanı için ispattaki $c_K$ sabitini hesaplayın.
:::
