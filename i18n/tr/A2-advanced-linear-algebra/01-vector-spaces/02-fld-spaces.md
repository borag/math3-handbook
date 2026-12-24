---
title: Cisim üzerinde vektör uzayları
source: content/A2-advanced-linear-algebra/01-vector-spaces/02-fld-spaces.md
source_hash: "78eddadc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$ cismi üzerinde bir vektör uzayı, skalerleri $F$'den alınarak @def:vector-space içindeki sekiz kuralla tanımlanır. A1, Kısım 4.7'de bu değişikliği yaptı ve yok etmenin başka hiçbir değişiklik gerektirmeden çalıştığını belirtti. Bu ciltte $F$ her zaman bir cisimdir ve “uzay”, $F$ üzerinde bir vektör uzayı demektir. İki cisim söz konusu olduğunda “$F$ üzerinde uzay” ya da “$F$-uzayı” deriz. Bu kısım, cildin geri kalanında kullanılan örnekleri toplar ve var olan en küçük düzlemlere bakar.

## Standart örnekler

$F$'nin $n$ elemanından oluşan $F^n$ listeleri, işlemler eleman eleman yapılarak bir uzay oluşturur. $F^{m \times n}$ matrisleri de öyledir. Herhangi bir $X$ kümesi için $X$'ten $F$'ye giden fonksiyonlar, $(f + g)(x) = f(x) + g(x)$ ve $(cf)(x) = cf(x)$ ile bir $F^X$ uzayı oluşturur. $F^X$'in iki özel durumu sık sık karşımıza çıkar: $X = \{1, \dots, n\}$ için $F^n$, $X = \mathbb{N} = \{0, 1, 2, \dots\}$ için de $F^{\mathbb{N}}$ dizileri elde edilir.

$F[x]$ polinomları, toplam ve kat katsayı katsayı alınarak bir uzay oluşturur. Bir polinomu, katsayılarının $(a_0, a_1, a_2, \dots)$ dizisi olarak, yani belli bir yerden sonra sıfır olan bir dizi olarak okursak, bu uzay dizilerin bir alt uzayıdır.

::: pitfall pit:fld-polynomial-function (Bir polinom, kendi fonksiyonu değildir)
$\mathbb{R}$ üzerinde iki farklı polinomun en az bir noktada farklı değerleri vardır, bu yüzden A1 bir polinomu kendi fonksiyonuyla özdeşleştirebiliyordu. Sonlu bir cisim üzerinde bu geçersizdir. $\mathbb{F}_2[x]$ içinde $x^2 + x$ polinomu sıfır değildir, ama değeri $x = 0$ için $0$, $x = 1$ için $1 + 1 = 0$'dır. Yani $\mathbb{F}_2$ üzerinde sıfır fonksiyonunu verir. Bu ciltte bir polinom, katsayılarının listesidir ve $\mathbb{F}_2[x]$ içinde $x^2 + x \neq 0$'dır.
:::

Bir cisim, alt cisimlerinin her biri üzerinde bir uzaydır. $F$, $K$'nin bir alt cismiyse $K$'nin elemanları toplanır ve $c$, $F$ içinde ve $a$, $K$ içinde olmak üzere $ca$ çarpımı bir kattır. Bir uzayın kuralları, $K$ cisminin kurallarıdır. Böylece $\mathbb{C}$, $\mathbb{R}$ üzerinde bir uzaydır, $\mathbb{R}$, $\mathbb{Q}$ üzerinde bir uzaydır ve $\mathbb{Q}(\sqrt{2})$, $1$, $\sqrt{2}$ tabanıyla $\mathbb{Q}$ üzerinde bir uzaydır. Bu uzaylar @sec:fld-change-of-field kısmının konusudur.

## Her cisim üzerinde yok etme

Gauss-Jordan yok etme yöntemi (@alg:gauss-jordan) satırların katlarını ekler ve pivotlara böler. Sayılar hakkında başka hiçbir olgu kullanmaz, bu yüzden her cisim üzerinde o cismin aritmetiğiyle çalışır. Aşağıdaki Go sürümü cismi parametre olarak alır. `Field[E]`, `E` tipindeki elemanlar üzerinde `Zero`, `One`, `Add`, `Neg`, `Mul`, `Inv` ve `IsZero` işlemleri olan her şeydir. Pakette iki cisim var: bir asal modülüne göre tam sayılar olan `Fp` ve `math/big` içindeki kesin rasyonel sayılar olan `Q`.

::: algorithm alg:fld-rref (Bir cisim üzerinde indirgenmiş basamak biçimi)
1. $\mathit{row} = 1$ olsun
2. her $\mathit{col}$ sütunu için, soldan sağa
3. | $\mathit{col}$ sütununda sıfırdan farklı bir elemanı olan bir $k \ge \mathit{row}$ satırı bulun; yoksa sonraki sütuna geçin
4. | $k$ ve $\mathit{row}$ satırlarının yerini değiştirin ve $\mathit{row}$ satırını pivotuna bölün
5. | sütunu temizlemek için $\mathit{row}$ satırının katlarını diğer bütün satırlardan çıkarın
6. | $\mathit{col}$ sütununu pivot sütunu olarak kaydedin ve $\mathit{row}$'a 1 ekleyin
7. matrisi ve pivot sütunlarını döndürün
:::

```go file=examples/A2/field/field.go region=rref
var pivots []int
row := 0
for col := 0; row < len(r) && col < len(r[0]); col++ {
    k := row // find a nonzero entry at or below row in this column
    for k < len(r) && f.IsZero(r[k][col]) {
        k++
    }
    if k == len(r) {
        continue // no pivot in this column
    }
    r[row], r[k] = r[k], r[row]
    inv := f.Inv(r[row][col])
    for j := range r[row] { // make the pivot 1
        r[row][j] = f.Mul(inv, r[row][j])
    }
    for i := range r { // clear the column above and below
        if i != row && !f.IsZero(r[i][col]) {
            c := f.Neg(r[i][col])
            for j := range r[i] {
                r[i][j] = f.Add(r[i][j], f.Mul(c, r[row][j]))
            }
        }
    }
    pivots = append(pivots, col)
    row++
}
```

::: example ex:fld-system-f5 (Beş elemanlı cisim üzerinde bir doğrusal denklem sistemi)
$\mathbb{F}_5$ üzerinde çözün:
$$ x + 2y + 3z = 1 , \qquad 2x + y + z = 0 , \qquad 3x + y = 2 . $$
Satır 2'den satır 1'in 2 katını, satır 3'ten satır 1'in 3 katını çıkarın. 5 modülünde bu şunu verir:
$$ \left[\begin{array}{ccc|c} 1 & 2 & 3 & 1 \\ 0 & 2 & 0 & 3 \\ 0 & 0 & 1 & 4 \end{array}\right] , $$
çünkü örneğin 2. satırın ikinci elemanı $1 - 2 \cdot 2 = -3 = 2$ ve 3. satırın üçüncü elemanı $0 - 3 \cdot 3 = -9 = 1$'dir. 2'nin tersi 3'tür, bu yüzden 2. satırın 3 katı $y = 9 = 4$ verir. 3. satır $z = 4$ der. Sonra $x = 1 - 2 \cdot 4 - 3 \cdot 4 = -19 = 1$ bulunur. Tek çözüm $(1, 4, 4)$'tür ve Go testi onu her denklemde kontrol eder: ikincisi için $2 + 4 + 4 = 10 = 0$.
:::

Bir matrisin rankı cisme bağlıdır. Tam sayılardan oluşan bir matris, $\mathbb{Q}$ üzerinde bir matristir ve indirgendikten sonra her $\mathbb{F}_p$ üzerinde de bir matristir. Hiçbir pivot $p$'nin katı olmadığı sürece $\mathbb{F}_p$ üzerinde yok etme, kalanların tutulduğu $\mathbb{Q}$ üzerinde yok etmedir. Bir pivot $p$'nin katı olduğunda, $p$ modülünde rank düşebilir.

::: example ex:fld-rank-depends (Cisme bağlı bir rank)
1, 2 ve 6 sayıları üzerindeki Vandermonde matrisi şudur:
$$ A = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 4 \\ 1 & 6 & 36 \end{bmatrix} , \qquad \det A = (2 - 1)(6 - 1)(6 - 2) = 20 . $$
$\mathbb{Q}$ üzerinde rankı 3'tür. $\mathbb{F}_5$ üzerinde 6 sayısı 1, 36 sayısı 1 olur, bu yüzden 1. ve 3. satırlar eşittir ve rank 2'dir. $\mathbb{F}_2$ üzerinde satırlar $(1, 1, 1)$, $(1, 0, 0)$, $(1, 0, 0)$'dır ve rank yine 2'dir. $\mathbb{F}_3$ ve $\mathbb{F}_7$ üzerinde rank 3'tür, çünkü 3 ve 7, 20'yi bölmez. Genel olarak $r$, $\mathbb{Q}$ üzerindeki rank olsun. $\mathbb{F}_p$ üzerindeki rank en çok $r$'dir ve yalnızca her $r \times r$ minörünü bölen $p$ asalları için daha küçüktür. Burada bunlar yalnızca 2 ve 5'tir.
:::

## Sonlu bir cisim üzerinde düzlem

$q$ elemanlı sonlu bir cisim için $\mathbb{F}_q^2$ uzayının $q^2$ noktası vardır. Orijinden geçen bir doğru, sıfırdan farklı bir $v$ vektörünün germesidir, yani $tv$ biçimindeki $q$ kattır. Sıfırdan farklı iki vektör, biri ötekinin katı olduğunda aynı doğruyu verir ve her doğru $q - 1$ sıfırdan farklı vektör içerir. Böylece düzlemde orijinden geçen
$$ \frac{q^2 - 1}{q - 1} = q + 1 $$
doğru vardır. $\mathbb{F}_3$ için bu sayı 4'tür, yani @fig:fld-opening içindeki dört doğru. Genel bir doğru, $p + \operatorname{span}(v)$ biçiminde bir kümedir: orijinden geçen bir doğrunun $p$ noktasıyla kaydırılmış hâli. Orijinden geçen bir doğrunun kaydırılmış kopyaları paraleldir: kesişmezler ve birlikte düzlemi örterler. Orijinden geçen her doğrunun $q^2 / q = q$ kopyası vardır, bu yüzden $\mathbb{F}_q$ üzerindeki düzlemde $q(q + 1)$ doğru vardır, $q = 3$ için bu sayı 12'dir. @fig:fld-finite-plane-lines içindeki resim on iki doğrunun hepsini gösteriyor.

::: figure fig:fld-finite-plane-lines {fig=a2-fld-finite-plane-lines width=0.95}
$\mathbb{F}_3$ üzerindeki düzlemin on iki doğrusu, paralel doğrulardan oluşan dört sınıfta. Her panelde aynı doğrultulu üç doğru üç renkle çizilmiştir ve birlikte dokuz noktayı örter. Farklı panellerdeki iki doğru tek bir noktada kesişir.
:::

Resim, sonlu bir geometrinin aksiyomlarını gösterir. İki nokta tek bir doğru üzerindedir ve farklı doğrultulu iki doğru tek bir noktada kesişir. İspatlar, $\mathbb{R}$ üzerinde olduğu gibi $2 \times 2$ bir sistemi çözer. Bu tür düzlemler deney tasarlamak için kullanılır ve @exr:fld-plane-design alıştırmasında bu düzlemlerin parçaları sayılır.

::: check chk:fld-spaces
1. $\mathbb{F}_5^2$ içinde $(0, 0)$ ve $(1, 3)$ noktalarından geçen doğrunun noktalarını yazın. $\mathbb{F}_5^2$ uzayında orijinden geçen kaç doğru vardır?
2. $\mathbb{F}_3[x]$ içinde, $\mathbb{F}_3$ üzerindeki fonksiyonu sıfır olan sıfırdan farklı bir polinom bulun.
3. $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ matrisinin rankı $\mathbb{Q}$, $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde kaçtır?
:::
