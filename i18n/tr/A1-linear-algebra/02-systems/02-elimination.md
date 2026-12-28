---
title: Yok etme
source: content/A1-linear-algebra/02-systems/02-elimination.md
source_hash: "47f3c0ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:two-by-two içindeki iki denkleme, $x - 2y = 1$ ve $3x + 2y = 11$ denklemlerine dönün. İkinci denklemden birinci denklemin 3 katını çıkarın. $x$ terimleri birbirini götürür, $3x - 3x = 0$, ve geriye şu kalır:

$$ (3x + 2y) - 3(x - 2y) = 11 - 3, \quad\text{yani}\quad 8y = 8. $$

Demek ki $y = 1$ olur ve birinci denklem $x = 1 + 2y = 3$ verir. Yok etmenin bütün fikri budur: denklemleri öyle birleştirin ki bir bilinmeyen ortadan kalksın, küçülen problemi çözün, sonra kenara koyduğunuz bilinmeyene geri dönün.

Cevap neden doğrudur? Yeni denklem çifti, $x - 2y = 1$ ve $8y = 8$, farklı bir sistemdir ve @fig:row-op-pencil bu sistemin ikinci doğrusunun farklı bir doğru olduğunu gösterir. Ama yeni doğru aynı $(3, 1)$ noktasından geçer. Bu bir rastlantı değildir. Bir nokta eski denklemlerin ikisini de sağlıyorsa, onların bileşimini de sağlar. Bir nokta $x - 2y = 1$ ve $8y = 8$ denklemlerini sağlıyorsa, birinci denklemin 3 katını geri eklemek yine $3x + 2y = 11$ verir. Yani eski ve yeni sistemin çözümleri aynıdır.

::: figure fig:row-op-pencil {fig=a1-row-op-pencil width=0.55}
Satır resminde yok etmenin bir adımı. $R_2 \to R_2 - 3R_1$ işlemi $3x + 2y = 11$ doğrusunu $8y = 8$ doğrusuyla değiştirir. Yeni doğruyu okumak daha kolaydır ve doğru aynı $(3, 1)$ noktasından geçer.
:::

Bu kısım fikri, herhangi sayıda denklem için bir yönteme dönüştürür. Bunun için üç şey gerekir: bir sistemi yazmanın derli toplu bir yolu, çözümleri hiç değiştirmeyen hareketlerin bir listesi ve sistem üçgen biçime gelince işi bitirmenin bir yolu.

## Genişletilmiş matris

Yok ederken $x$, $y$, $z$ adları yalnızca eşlik eder; işi sayılar yapar. Bu yüzden adları bırakıp sayıları tutarız.

::: definition def:augmented-matrix (Genişletilmiş matris)
$m$ denklemli ve $n$ bilinmeyenli $A\mathbf{x} = \mathbf{b}$ doğrusal denklem sisteminin **genişletilmiş matris**i (augmented matrix), ilk $n$ sütunu $A$'nın sütunları, son sütunu $\mathbf{b}$ olan $m \times (n + 1)$ boyutlu $[A \mid \mathbf{b}]$ matrisidir.
:::

::: lean def:augmented-matrix
:::

$[A \mid \mathbf{b}]$ matrisinin $i$. satırı, sistemin $i$. denklemidir ve $n + 1$ sayılık bir liste olarak yazılmıştır. @eq:three-by-three için genişletilmiş matris şudur:

$$ [A \mid \mathbf{b}] = \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 2 & 1 & -1 & 1 \\ 1 & -1 & 2 & 5 \end{array}\right]. $$

Çubuk, son sütunun sağ tarafları taşıdığını hatırlatır. Matrisin parçası değildir.

## Satır işlemleri

Denklemler üzerinde üç hareket çözümleri hiç değiştirmez: denklemleri başka bir sırayla yazmak, bir denklemi sıfır olmayan bir sayıyla çarpmak ve bir denkleme başka bir denklemin katını eklemek. Genişletilmiş matriste bunlar satırlar üzerinde işler.

::: definition def:row-operation (Satır işlemi)
Bir matris üzerinde **satır işlemi** (row operation) üç hareketten biridir: iki satırın yerini değiştirmek, bir satırı sıfır olmayan bir sayıyla çarpmak, bir satıra başka bir satırın katını eklemek.
:::

::: lean def:row-operation
:::

$i$. satır için $R_i$ yazarız. Üç tür şöyle olur: $R_i \leftrightarrow R_j$ ($i$. ve $j$. satırların yerini değiştirmek), $c \neq 0$ olmak üzere $R_i \to cR_i$ ($i$. satırı $c$ ile çarpmak) ve $i \neq j$ olmak üzere $R_i \to R_i + cR_j$ ($i$. satıra $j$. satırın $c$ katını eklemek). Son türde yalnızca $i$. satır değişir; $j$. satır olduğu gibi kalır. $c$ negatif olduğunda $R_i \to R_i + (-3)R_j$ yerine $R_i \to R_i - 3R_j$ yazarız.

Her satır işlemi, aynı türden bir satır işlemiyle geri alınabilir. Bir yer değiştirme aynı yer değiştirmeyle geri alınır. $i$. satırı $c$ ile çarpmak, $1/c$ ile çarparak geri alınır; $c \neq 0$ olduğu için $1/c$ vardır. $i$. satıra $j$. satırın $c$ katını eklemek, $i$. satıra $j$. satırın $-c$ katını ekleyerek geri alınır, çünkü $j$. satır değişmemiştir. Üç hareketin her birine izin verilmesinin ve “bir satırı 0 ile çarpmak” işleminin bunların arasında olmamasının nedeni budur: o işlem geri alınamaz.

::: definition def:row-equivalent (Satırca denk matrisler)
Aynı boyuttaki $A$ ve $B$ matrisleri, sonlu bir satır işlemleri dizisi $A$'yı $B$'ye dönüştürüyorsa **satırca denk**tir (row-equivalent). Bunu $A \sim B$ ile yazarız.
:::

::: lean def:row-equivalent
:::

Her adım geri alınabildiği için $A \sim B$ ise $B \sim A$ olur: ters adımları ters sırayla uygulayın. Ayrıca $A \sim A$ (boş dizi) ve $A \sim B$ ile $B \sim C$ ise $A \sim C$ olur. Şimdi yok etmeyi doğru kılan olguyu söyleyebiliriz.

::: theorem thm:row-operations-preserve (Satır işlemleri çözümleri korur)
Genişletilmiş $[A \mid \mathbf{b}]$ matrisi üzerinde bir satır işlemi, $A\mathbf{x} = \mathbf{b}$ sisteminin çözüm kümesini değiştirmez. Yani satırca denk genişletilmiş matrisler, çözümleri aynı olan sistemler verir.
:::

::: proof
$[A' \mid \mathbf{b}']$, $[A \mid \mathbf{b}]$ üzerinde bir satır işleminin sonucu olsun. Eski sistemin $i$. denklemine $E_i$, yeni sistemin $i$. denklemine $E'_i$ deyin. Önce eski sistemin her $\mathbf{x}$ çözümünün yeni sistemi de çözdüğünü gösteririz.

$i$. ve $j$. satırların yer değiştirmesi aynı denklemleri başka bir sırayla sıralar, bu yüzden $\mathbf{x}$ hepsini sağlar. $i$. satırı $c$ ile çarpmak, $a_{i1}x_1 + \dots + a_{in}x_n = b_i$ olan $E_i$ denklemini $ca_{i1}x_1 + \dots + ca_{in}x_n = cb_i$ denklemine dönüştürür; $\mathbf{x}$, $E_i$'yi sağlıyorsa, iki tarafı $c$ ile çarpmak onun $E'_i$'yi sağladığını gösterir. $i$. satıra $j$. satırın $c$ katını eklemek, $E_i$'yi $\sum_k (a_{ik} + ca_{jk})x_k = b_i + cb_j$ denklemine dönüştürür; $\mathbf{x}$, $E_i$ ve $E_j$'yi sağlıyorsa sol taraf $\sum_k a_{ik}x_k + c\sum_k a_{jk}x_k = b_i + cb_j$ olur. Öbür denklemler değişmez. Böylece her durumda $\mathbf{x}$ yeni sistemi çözer.

Öbür yön için, yeni sistem yukarıda anlatılan ters adım olan tek bir satır işlemiyle eski sisteme geri döner. İlk paragraftaki argümanı bu adıma uygulamak, yeni sistemin her çözümünün eski sistemi de çözdüğünü gösterir. Böylece iki çözüm kümesi eşittir.

Satırca denk genişletilmiş matrisler için bunu, onları birleştiren dizinin her adımına uygulayın. Çözüm kümesi ilk adımdan sonra aynıdır, ikinci adımdan sonra aynıdır ve son adıma kadar böyle sürer.
:::

## Yok etme ve geriye doğru yerine koyma

Satır işlemleriyle bir sistemi, aşağıdan yukarıya doğru çözdüğümüz bir biçime getirebiliriz. **Yok etme** (elimination), köşegenin altındaki elemanları, soldan sağa doğru her seferinde bir sütun olmak üzere, satır işlemleriyle temizler. Her sütunda köşegendeki eleman, altındaki elemanları temizler. Köşegendeki eleman $p$ ise ve altındaki $i$. satırdaki bir eleman $q$ ise, $R_i \to R_i - (q/p)R_k$ adımı o elemanı sıfır yapar. $q/p$ sayısı çarpandır.

::: example ex:elimination-three (Ana örnekte yok etme)
@eq:three-by-three için genişletilmiş matrisle başlayın. 1. sütunda köşegen elemanı 1'dir. $R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 - R_1$ adımları altındaki elemanları temizler:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 2 & 1 & -1 & 1 \\ 1 & -1 & 2 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & -2 & 1 & -1 \end{array}\right]. $$

İkinci satır için: $2 - 2 \cdot 1 = 0$, $1 - 2 \cdot 1 = -1$, $-1 - 2 \cdot 1 = -3$ ve $1 - 2 \cdot 6 = -11$. 2. sütunda köşegen elemanı artık $-1$'dir ve altındaki eleman $-2$'dir, bu yüzden çarpan $(-2)/(-1) = 2$ ve adım $R_3 \to R_3 - 2R_2$ olur:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & -2 & 1 & -1 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & 0 & 7 & 21 \end{array}\right]. $$

Son satır, son üç elemanında $(-2 + 2, \; 1 + 6, \; -1 + 22) = (0, 7, 21)$ olur. Sistem artık üçgendir:

$$ \begin{aligned} x + y + z &= 6 \\ -y - 3z &= -11 \\ 7z &= 21 \end{aligned} $$

Sistemi aşağıdan okuyun. Son denklem $z = 3$ verir. Ortadaki denklem $-y = -11 + 3z = -2$ verir, yani $y = 2$. Birinci denklem $x = 6 - y - z = 1$ verir. Çözüm $(1, 2, 3)$'tür, yani @fig:systems-opening ile gösterilen noktadır.
:::

Üçgen sistemin köşegenindeki 1, $-1$ ve 7 sayıları işi yaptı: her biri kendi sütununu temizledi. @sec:row-reduction bunlara pivot der. @fig:elimination-steps üç adımın satır resminde ne yaptığını gösterir. Her adım bir düzlemi, aynı noktadan geçen başka bir düzlemle değiştirir ve son düzlemler daha basittir. İlk iki adımdan sonra ikinci ve üçüncü düzlemler artık $x$'e bağlı değildir, üçüncü adımdan sonra da son düzlem $z = 3$ olur.

::: figure fig:elimination-steps {fig=a1-elimination-steps width=0.85}
Yok etme sırasında @eq:three-by-three sisteminin düzlemleri. (a) Sistem. (b) $R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 - R_1$ adımlarından sonra ikinci ve üçüncü düzlemler $x$ ekseninin yönünü içerir. (c) $R_3 \to R_3 - 2R_2$ adımından sonra üçüncü düzlem $z = 3$ olur. $(1, 2, 3)$ çözümü yerinden oynamaz.
:::

Yöntemin ikinci yarısı bir üçgen sistemi aşağıdan yukarıya çözer. Bu, **geriye doğru yerine koyma**dır (back substitution): son denklemde bir bilinmeyen vardır; onu çözün, değeri yukarıdaki denkleme koyun, o denklemde artık bir bilinmeyen kalır ve en üste kadar böyle sürdürün. $U$, köşegenin altı sıfır olan ve köşegeninde sıfır bulunmayan $n \times n$ boyutlu bir matris olsun ve $\mathbf{c}$, $\mathbb{R}^n$ içinde olsun. Algoritma $U\mathbf{x} = \mathbf{c}$ sistemini çözer.

::: algorithm alg:back-substitution (Geriye doğru yerine koyma)
1. $i = n, n - 1, \dots, 1$ için
2. | $s = c_i - (u_{i,i+1}x_{i+1} + \dots + u_{in}x_n)$ olsun
3. | $x_i = s / u_{ii}$ olsun
4. $\mathbf{x}$'i döndürün
:::

Örneklerdeki Go fonksiyonu `BackSubstitute` aynı işi yapar; satırlar ve sütunlar, Go'nun saydığı gibi 0'dan başlayarak sayılır. Aynı paketteki `Solve` fonksiyonu yok etmeyi çalıştırır, sonra `BackSubstitute` çağırır ve testi @eq:three-by-three sistemini çözüp $(1, 2, 3)$ bulur.

```go file=examples/A1/rref/backsub.go region=backsub
n := len(u)
x := make([]float64, n)
for i := n - 1; i >= 0; i-- { // from the last equation up
    if u[i][i] == 0 {
        return nil, ErrSingular
    }
    s := c[i]
    for j := i + 1; j < n; j++ {
        s -= u[i][j] * x[j] // move the known terms to the right
    }
    x[i] = s / u[i][i]
}
return x, nil
```

## Köşegen elemanı sıfır olduğunda

Yok etme, altındaki sütunu temizlemek için köşegende sıfır olmayan bir eleman ister. Bazen eleman sıfırdır. $y + z = 3$, $x + y = 2$, $x + z = 3$ sisteminde birinci denklemde hiç $x$ yoktur. Çare bir yer değiştirmedir. $x$ içeren bir denklem başa gelsin diye ilk iki satırın yerini değiştirin, $R_1 \leftrightarrow R_2$, ve devam edin. Genel olarak, $k$. sütunun köşegen elemanı sıfırsa, altında $k$. sütunda sıfır olmayan bir elemanı olan bir satır arayın ve yer değiştirerek onu yukarı alın. Alttaki elemanların hepsi de sıfırsa, sütunda temizlenecek bir şey yoktur ve bunun çözümler için ne anlama geldiğini @sec:row-reduction açıklar.

::: example ex:nine-chapters (Dokuz Bölüm problemi)
Bölüm girişindeki tahıl problemine dönün; $x$, $y$, $z$ sırasıyla iyi, orta ve kötü ürünün bir demetinin verimi olsun. *Dokuz Bölüm*'ün sayma tahtası yöntemi sona kadar kesirlerden kaçınır: bir elemanı temizlemek için önce satırı pivotla çarpar, sonra pivot satırın bir katını çıkarır [@hart2011, Bölüm 1]. Bu, iki satır işlemini bir arada yapmaktır: sıfır olmayan bir sayıyla çarpma ve bir toplama. Yöntemi izleyelim:

$$ \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 2 & 3 & 1 & 34 \\ 1 & 2 & 3 & 26 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 0 & 5 & 1 & 24 \\ 0 & 4 & 8 & 39 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 3 & 2 & 1 & 39 \\ 0 & 5 & 1 & 24 \\ 0 & 0 & 36 & 99 \end{array}\right]. $$

Birinci ok $R_2 \to 3R_2 - 2R_1$ ve $R_3 \to 3R_3 - R_1$ adımlarıdır; örneğin $3 \cdot (2, 3, 1, 34) - 2 \cdot (3, 2, 1, 39) = (0, 5, 1, 24)$. İkinci ok $R_3 \to 5R_3 - 4R_2$ adımıdır ve $5 \cdot (0, 4, 8, 39) - 4 \cdot (0, 5, 1, 24) = (0, 0, 36, 99)$. Geriye doğru yerine koyma $z = 99/36 = 11/4$ verir, sonra $5y = 24 - 11/4 = 85/4$, yani $y = 17/4$, sonra $3x = 39 - 2 \cdot 17/4 - 11/4 = 111/4$, yani $x = 37/4$. İyi ürünün bir demeti $9\frac{1}{4}$ ölçek, orta ürününki $4\frac{1}{4}$, kötü ürününki $2\frac{3}{4}$ ölçek verir; *Dokuz Bölüm*'ün verdiği cevap budur.
:::

::: lean thm:row-operations-preserve
:::

Kutu, teoremi bu kitapla birlikte gelen Lean kütüphanesi math3-lean içinde belirtildiği ve ispatlandığı hâliyle gösterir; F1, Kısım 1.6 böyle bir ifadenin parçalarını açıklar. Her Lean kutusunu atlayabilirsiniz: metin hiçbirine dayanmaz.

::: pitfall pit:right-side
Bir satır işlemi, sağ taraf dâhil bütün satır üzerinde işler. $x - 2y = 1$ ve $3x + 2y = 11$ denklemlerinden $R_2 \to R_2 - 3R_1$ adımı $8y = 8$ verir. Son sütunu unutursanız $8y = 11$ bulursunuz ve yanlış cevap $y = 11/8$ çıkar.
:::

::: pitfall pit:one-at-a-time
İşlemleri her biri o anki satırlar üzerinde olmak üzere tek tek yapın. $x + y = 2$, $x - y = 0$ için “$R_1 \to R_1 - R_2$ ve $R_2 \to R_2 - R_1$” adımlarını, ikisini de eski satırlardan hesaplarsanız, $2y = 2$ ve $-2y = -2$ elde edersiniz. Bu çift $x$'i kaybetmiştir: her $(x, 1)$ noktası onu çözer. Sırayla yapılırsa ikinci adım yeni $R_1$'i kullanır ve $R_2 = (x - y) - 2y$, yani $x - 3y = -2$ verir; sistemin tek çözümü yine $(1, 1)$ olur.
:::

::: check chk:elimination
1. $2x + y = 5$, $4x - y = 7$ sistemini yok etme ve geriye doğru yerine koymayla çözün.
2. $R_3 \to R_3 - 4R_1$ işlemini hangi satır işlemi geri alır?
3. $R_1 \to 2R_1 + R_2$ bir satır işlemi midir? Çözüm kümesini değiştirir mi?
4. Yok etme bir sistemi $x + y + z = 2$, $y - z = 1$, $2z = 4$ biçimine getirdi. $x$, $y$ ve $z$'yi bulun.
:::
