---
title: Satır indirgeme
source: content/A1-linear-algebra/02-systems/03-row-reduction.md
source_hash: "7bb4fa99"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:elimination kısmında anlatıldığı biçimiyle yok etme, her sütunun köşegeninde sıfırdan farklı bir eleman ister. İşte bunun kesin olarak başarısız olduğu, hiçbir yer değiştirmenin kurtaramadığı bir sistem:

$$ \begin{aligned} x_1 + 3x_2 \phantom{{}+ x_3} + 2x_4 &= 1 \\ 2x_1 + 6x_2 + x_3 + 7x_4 &= 4 \\ x_1 + 3x_2 + 2x_3 + 8x_4 &= 5 \end{aligned} $$ {#eq:free-example}

Birinci sütunu $R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 - R_1$ ile temizleyin:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right]. $$

İkinci satır $2 - 2 \cdot 1 = 0$, $6 - 2 \cdot 3 = 0$, $1 - 0 = 1$, $7 - 4 = 3$ ve $4 - 2 = 2$ olarak çıktı. Şimdi 2. sütunun 2. ve 3. satırlarında sıfır var ve hiçbir yer değiştirme sıfırdan farklı bir elemanı yukarı getirmiyor: ikinci bilinmeyen $x_2$, birinci denklemin altındaki her denklemden düştü. İlerlemenin yolu, köşegende ısrar etmeyi bırakmaktır. 3. sütuna geçin, 2. satırdaki 1 elemanını kullanın ve altını $R_3 \to R_3 - 2R_2$ ile temizleyin:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 4 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$

Son satır $0 = 0$ der ve bunu bilinmeyenlerin her seçimi sağlar. İlk iki satır $x_1 + 3x_2 + 2x_4 = 1$ ve $x_3 + 3x_4 = 2$ der. Bunların her biri, ötekinde bulunmayan bir bilinmeyenle başlar. Bu yüzden onları $x_1$ ve $x_3$ için çözebilir, $x_2$ ve $x_4$'ü olduğu gibi bırakabiliriz. Sonuç bir üçgen değil, bir merdivendir.

## Basamak biçimi

Sıfırdan farklı bir satırın soldan sayılan ilk sıfırdan farklı elemanına satırın *baş elemanı* denir.

::: definition def:echelon-form (Basamak biçimi)
İki şey sağlanıyorsa bir matris **basamak biçimi**ndedir (echelon form). Her sıfır satır, her sıfırdan farklı satırın altında yer alır. Her sıfırdan farklı satırın baş elemanı, üstündeki satırın baş elemanının sağında yer alır.
:::

::: lean def:echelon-form
:::

::: definition def:pivot (Pivot)
Basamak biçimindeki bir matrisin **pivot**u, sıfırdan farklı satırlarından birinin baş elemanıdır. Bir pivot içeren sütuna pivot sütunu denir.
:::

::: lean def:pivot
:::

Baş elemanlar, @fig:echelon-staircase içindeki gibi her seferinde bir satır aşağı ve bir ya da daha fazla sütun sağa doğru basamak basamak iner. Merdivenin altında her eleman sıfırdır. Yukarıdaki hesabın sonundaki matris basamak biçimindedir ve pivotları 1. ve 3. sütunlarda 1 ve 1'dir. @ex:elimination-three içindeki üçgen matris de basamak biçimindedir ve köşegendeki pivotları 1, $-1$ ve 7'dir.

::: figure fig:echelon-staircase {fig=a1-staircase width=0.75}
Bir basamak biçiminin merdiveni. (a) Kare olarak çizilen pivotlar aşağı ve sağa doğru iner. Yıldızlar herhangi birer sayıdır ve merdivenin altındaki elemanlar sıfırdır. (b) İndirgenmiş basamak biçiminde her pivot 1'dir ve sütununun geri kalanı sıfırdır. Pivotu olmayan sütunlar serbest değişkenlere aittir.
:::

Bir basamak biçimi geriye doğru yerine koyma için yeterince iyidir. Devam edip pivot sütunlarını temizlersek çözümleri hiç yerine koymadan okuyabiliriz.

::: definition def:reduced-echelon-form (İndirgenmiş basamak biçimi)
Bir matris basamak biçimindeyse, her pivot 1 ise ve her pivot kendi sütununun sıfırdan farklı tek elemanıysa matris **indirgenmiş basamak biçimi**ndedir (reduced echelon form).
:::

::: lean def:reduced-echelon-form
:::

Şu üç matristen

$$ \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, $$

birincisi indirgenmiş basamak biçimindedir. İkincisi basamak biçimindedir ama indirgenmiş değildir, çünkü 3. sütundaki 1 pivotunun üstünde 3 elemanı vardır. Üçüncüsü hiç basamak biçiminde değildir: 2. satırın baş elemanı 1. satırın baş elemanının solundadır. İki satırın yerini değiştirmek onu indirgenmiş basamak biçimine getirir.

## Gauss-Jordan algoritması

**Satır indirgeme** (row reduction), bir matrisi satır işlemleriyle indirgenmiş basamak biçimine getirmektir. Aşağıdaki algoritma bunu sütun sütun yapar. Bir sayaç tutar: $r$, bir sonraki pivotun gideceği satırdır. Her sütunda $r$. satırda ya da altında sıfırdan farklı bir eleman arar. Yoksa sütun pivot almaz ve algoritma ilerler. Varsa o satırı $r$. satırla yer değiştirerek yukarı alır, satırı bu elemana bölerek pivotu 1 yapar ve sütunu pivotun üstünde ve altında temizler. Bütün bu süre boyunca $a_{ik}$, o ana kadar yapılan adımlardan sonraki o anki matrisin elemanını gösterir.

::: algorithm alg:gauss-jordan (Gauss-Jordan satır indirgeme)
1. $r = 1$ olsun
2. $k = 1, 2, \dots, n$ için
3. | bir $i \ge r$ satırı için $a_{ik} \neq 0$ ise
4. | | $i$. ve $r$. satırların yerini değiştirin
5. | | $r$. satırı $1 / a_{rk}$ ile çarpın
6. | | $i \neq r$ olan her $i$. satır için $R_i \to R_i - a_{ik} R_r$ uygulayın
7. | | $k$'yi pivot sütunu olarak kaydedin ve $r = r + 1$ yapın
8. matrisi ve pivot sütunlarını döndürün
:::

::: example ex:gauss-jordan (Serbest değişkenli satır indirgeme)
@alg:gauss-jordan algoritmasını @eq:free-example sisteminin genişletilmiş matrisine, $n = 5$ sütunla uygulayın. 1. sütunda 1. satırdaki eleman zaten 1'dir, bu yüzden 4. ve 5. adımlar bir şey değiştirmez. 6. adım, bu kısmın başındaki $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - R_1$ çiftidir. Şimdi $r = 2$. 2. sütunun 2. ve 3. satırlarında sıfır var, bu yüzden pivot almaz. 3. sütunda 2. satırdaki eleman 1'dir. 6. adım $R_3 \to R_3 - 2R_2$ olur ve pivotun üstündeki eleman zaten 0'dır. Şimdi $r = 3$. 4. ve 5. sütunların 3. satırında sıfır var, bu yüzden pivot almazlar. Sonuç, en son hesapladığımız matristir ve pivot sütunları 1 ve 3'tür:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]. $$ {#eq:free-example-rref}
:::

Elle çalışırken işi iki geçişte yapmak çoğu zaman daha kolaydır. Önce yok etmeyi bir basamak biçimine kadar yapın. Sonra en alttaki pivottan yukarı doğru çıkın, her pivotu 1'e ölçekleyin ve üstündeki elemanları temizleyin. Ana örnek için @ex:elimination-three içindeki basamak biçiminden başlayın. $R_2 \to -R_2$ ve $R_3 \to \frac{1}{7}R_3$ adımları pivotları 1 yapar. Sonra $R_2 \to R_2 - 3R_3$ ve $R_1 \to R_1 - R_3$ 3. sütunu, $R_1 \to R_1 - R_2$ ise 2. sütunu temizler:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & -1 & -3 & -11 \\ 0 & 0 & 7 & 21 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 6 \\ 0 & 1 & 3 & 11 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 0 & 3 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & 3 \end{array}\right]. $$

Son sütun $(1, 2, 3)$ çözümüdür: indirgenmiş biçim $x = 1$, $y = 2$, $z = 3$ olduğunu açık açık söyler. İki geçiş, algoritmayla aynı satır işlemlerini farklı bir sırayla yapar ve aşağıdaki @thm:rref-unique, sıranın sonucu değiştiremeyeceğini gösterir.

Örneklerdeki Go fonksiyonu `RREF`, `float64` sayılarından oluşan matrisler için algoritmadır. Birinci parça pivot satırını seçer. 3. adımdan iki yönden ayrılır. $r$. satırda ve altındaki satırlar arasından elemanının mutlak değeri en büyük olanı alır ve mutlak değeri küçük bir `tol` toleransının altında kalan bir elemanı sıfır sayar. @sec:cost bu iki seçimi açıklar.

```go file=examples/A1/rref/rref.go region=pivot
p := row // the row with the largest entry in this column
for i := row + 1; i < m; i++ {
    if math.Abs(r[i][col]) > math.Abs(r[p][col]) {
        p = i
    }
}
if math.Abs(r[p][col]) <= tol {
    for i := row; i < m; i++ {
        r[i][col] = 0 // treat round-off as an exact zero
    }
    continue // no pivot: this column has a free variable
}
r[row], r[p] = r[p], r[row] // swap rows
```

İkinci parça 5., 6. ve 7. adımlardır. Satırlar ve sütunlar 0'dan sayılır ve $r$ sayacı `row` değişkenidir.

```go file=examples/A1/rref/rref.go region=eliminate
pv := r[row][col]
for j := col; j < n; j++ {
    r[row][j] /= pv // scale the pivot row: the pivot becomes 1
}
for i := 0; i < m; i++ {
    if i == row || r[i][col] == 0 {
        continue
    }
    f := r[i][col]
    for j := col; j < n; j++ {
        r[i][j] -= f * r[row][j] // row i minus f times the pivot row
    }
    r[i][col] = 0
}
pivots = append(pivots, col)
row++
```

Paketin testi `RREF` fonksiyonunu bu bölümün çözülmüş örnekleri üzerinde çalıştırır. @eq:free-example üzerinde kayan noktalı sürüm farklı başlar: 1. sütunun en büyük elemanı 2. satırdaki 2'dir, bu yüzden önce 1. ve 2. satırları yer değiştirir. Yine de @eq:free-example-rref sonucuna ulaşır.

::: theorem thm:rref-exists (İndirgenmiş basamak biçiminin varlığı)
Her matris, indirgenmiş basamak biçimindeki bir matrise satırca denktir.
:::

::: proof
$A$, $m \times n$ boyutlu bir matris olsun ve @alg:gauss-jordan algoritmasını ona uygulayın. Algoritma döngünün $n$ geçişinden sonra durur ve yalnızca satır işlemleri kullanır, bu yüzden sonucu $A$'ya satırca denktir. Sonucun indirgenmiş basamak biçiminde olduğunu, her geçişten sonra bir iddiayı kontrol ederek gösteririz. $k$. sütun için yapılan geçişten sonraki iddianın, $r$ sayacın o andaki değeri olmak üzere, iki kısmı vardır. O anki matrisin ilk $k$ sütunu indirgenmiş basamak biçiminde bir matris oluşturur ve $r$ ile $m$ arasındaki satırlar bu sütunlarda sıfırdır. İlk geçişten önce $k = 0$ ve $r = 1$'dir ve iddia hiçbir şey söylemez.

İddianın $k$. sütundan sonra geçerli olduğunu varsayın ve $k + 1$. sütunun geçişine bakın. $r$'den aşağıdaki satırlar $k + 1$. sütunda sıfırsa hiçbir şey değişmez. O zaman $r$ ile $m$ arasındaki satırlar $1$ ile $k + 1$ arasındaki sütunlarda sıfırdır ve $k + 1$. sütunun baş elemanı yoktur, bu yüzden ilk $k + 1$ sütun hâlâ indirgenmiş basamak biçimindedir. Aksi hâlde geçiş, $r$'de ya da altında bulunan iki satırı yer değiştirir, $r$. satırı ölçekler ve $r$. satırın katlarını öteki satırlardan çıkarır. $r$ ile $m$ arasındaki satırlar $1$ ile $k$ arasındaki sütunlarda sıfır olduğundan bu adımların hiçbiri ilk $k$ sütunu değiştirmez. Bundan sonra $r$. satırın baş elemanı $k + 1$. sütunda 1'dir ve önceki her pivotun sağındadır. $k + 1$. sütun bu 1 dışında sıfırdır ve $r + 1$ ile $m$ arasındaki satırlar $1$ ile $k + 1$ arasındaki sütunlarda sıfırdır. Böylece iddia $k + 1$. sütundan sonra, $r$ yerine $r + 1$ ile geçerlidir. $n$. sütunun geçişinden sonra iddia, bütün matrisin indirgenmiş basamak biçiminde olduğunu söyler.
:::

::: lean thm:rref-exists
:::

## Her matris için tek bir indirgenmiş biçim

Satır işlemlerinin sırasını seçmek bize kalmıştır ve farklı sıralar farklı ara matrislerden geçer. Basamak biçimi bile sıraya bağlıdır: $\left[\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right]$ ve $\left[\begin{smallmatrix} 1 & 2 \\ 0 & 1 \end{smallmatrix}\right]$ matrislerinin ikisi de basamak biçimindedir ve $R_1 \to R_1 + R_2$ birincisini ikincisine çevirir. İndirgenmiş biçimde durum farklıdır. Hangi yolu izlersek izleyelim aynı matrise varırız. Aşağıdaki ispat bölümün en zorudur. İlk okumada teoremi şimdilik kabul edip okumaya devam edebilir ve ispata @sec:homogeneous kısmından sonra dönebilirsiniz.

::: theorem thm:rref-unique (İndirgenmiş basamak biçiminin tekliği)
Bir matris, indirgenmiş basamak biçimindeki tek bir matrise satırca denktir.
:::

::: proof
@thm:rref-exists ile en az bir tane olduğunu biliyoruz. $A$, $m \times n$ boyutlu olsun ve $B$ ile $C$ indirgenmiş basamak biçiminde olmak üzere $A \sim B$ ve $A \sim C$ olduğunu varsayın. O zaman $B \sim C$ olur ve $B = C$ olduğunu $n$ sütun sayısı üzerinden tümevarımla gösteririz. İspat Yuster (1984) [@yuster1984] çalışmasını izler. Plan şudur: son sütunu kaldırıp geri kalan için tümevarımı kullanmak, sonra son sütunların $B\mathbf{x} = \mathbf{0}$ çözümlerine bakarak eşit olduğunu göstermek.

Bir satır işlemi sıfır bir sütunu asla sıfırdan farklı yapmaz ve tersi de bir satır işlemidir, bu yüzden satır işlemleri bir sütunu sıfır ya da sıfırdan farklı olarak korur. $n = 1$ için indirgenmiş basamak biçimindeki tek matrisler sıfır sütun ve $(1, 0, \dots, 0)$ sütunudur. Biri sıfır, öteki değildir, bu yüzden $B \sim C$ olması $B = C$ olmasını gerektirir.

$n \ge 2$ olsun ve $B'$ ile $C'$, $B$ ve $C$ matrislerinden son sütun kaldırılarak elde edilen matrisler olsun. Bir satır işlemi her sütuna ayrı ayrı etki eder, bu yüzden $B$'yi $C$'ye çeviren satır işlemleri $B'$'yi $C'$'ye çevirir ve $B' \sim C'$ olur. İndirgenmiş basamak biçimindeki bir matrisin son sütununu kaldırmak, indirgenmiş basamak biçiminde bir matris bırakır. Tümevarım hipotezine göre $B' = C'$. Yani $B$ ve $C$ yalnızca son sütunda farklı olabilir.

Farklı olduklarını varsayın, örneğin $i$. satırda. $[B \mid \mathbf{0}] \sim [C \mid \mathbf{0}]$ için uygulanan @thm:row-operations-preserve gereğince, $B\mathbf{x} = \mathbf{0}$ ve $C\mathbf{x} = \mathbf{0}$ homojen sistemlerinin çözümleri aynıdır. $\mathbf{x}$ ortak bir çözümse $B\mathbf{x} - C\mathbf{x} = \mathbf{0}$ denkleminin $i$. satırı $(b_{in} - c_{in})x_n = 0$ olur, çünkü $i$. satırın ilk $n - 1$ elemanı $B$'de ve $C$'de aynıdır. Yani her çözümde $x_n = 0$ olur.

Şimdi $B$'nin $n$. sütununun pivotu olmadığını varsayın. $B$'nin pivotları $1, \dots, r$ satırlarında ve $p_1, \dots, p_r$ sütunlarında olsun. $x_n = 1$, $i = 1, \dots, r$ için $x_{p_i} = -b_{in}$ ve $\mathbf{x}$'in her öteki elemanı 0 olsun. O zaman $B\mathbf{x}$'in $i$. satırı ($i \le r$) $x_{p_i} + b_{in}x_n = 0$ olur. Bu, pivot 1'in $p_i$ sütununun sıfırdan farklı tek elemanı olmasından ve $\mathbf{x}$'in pivot sütunları dışındaki öteki elemanlarının sıfır olmasından gelir. $r$'nin altındaki satırlar sıfırdır. Bu $\mathbf{x}$, $x_n = 1$ ile $B\mathbf{x} = \mathbf{0}$ denklemini çözer ve bunu dışlamıştık. Demek ki $B$'nin $n$. sütununun bir pivotu vardır ve aynı biçimde $C$'nin $n$. sütununun da bir pivotu vardır.

$s$, $B' = C'$ matrisinin sıfırdan farklı satır sayısı olsun. $B$'de $n$. sütunun pivotu, $B'$'de sıfır olan bir satırın baş elemanıdır ve $B'$'nin pivotlarının hemen altında yer alır, yani $s + 1$. satırdadır. İndirgenmiş basamak biçiminin bir pivotu olduğundan 1'dir ve $n$. sütunun geri kalanı sıfırdır. Aynısı $C$ için de geçerlidir. Böylece $B$ ve $C$'nin son sütunlarının ikisi de $s + 1$. satırında 1 olan ve başka yerde sıfır olan sütundur ve $B = C$ olur. Bu, varsayımımızla çelişir.
:::

::: lean thm:rref-unique
:::

$A$'ya satırca denk olan ve indirgenmiş basamak biçiminde olan matris, $A$'nın indirgenmiş basamak biçimidir ve $\operatorname{rref}(A)$ ile gösterilir. $A$'nın pivotları ve pivot sütunları $\operatorname{rref}(A)$'nınkilerdir. $A$'nın bir basamak biçiminin pivotları aynı yerlerdedir, çünkü onu $\operatorname{rref}(A)$'ya çeviren yukarı doğru geçiş, hiçbir baş elemanı yerinden oynatmadan elemanları ölçekler ve temizler.

## Pivot değişkenler ve serbest değişkenler

@eq:free-example-rref matrisine dönelim. Sıfırdan farklı iki satırı şu denklemlerdir:

$$ x_1 + 3x_2 + 2x_4 = 1, \qquad x_3 + 3x_4 = 2. $$

Her pivot bilinmeyen, $x_1$ ya da $x_3$, tek bir denklemde görünür, çünkü sütununda tek bir 1 vardır. Öteki bilinmeyenleri, $x_2$ ve $x_4$'ü hiçbir şey belirlemez. Onlar için istediğiniz sayıları seçin, denklemler $x_1 = 1 - 3x_2 - 2x_4$ ve $x_3 = 2 - 3x_4$ verir. Her çözüm bu yolla ortaya çıkar. Örneğin $x_2 = 0$, $x_4 = 0$ için $(1, 0, 2, 0)$, $x_2 = 1$, $x_4 = 1$ için $(-4, 1, -1, 1)$ bulunur. İkisini de @eq:free-example içinde kontrol edebilirsiniz.

::: definition def:free-variable (Pivot ve serbest değişkenler)
$A\mathbf{x} = \mathbf{b}$, $n$ bilinmeyenli bir doğrusal denklem sistemi olsun. $A$'nın $j$. sütunu bir pivot sütunuysa $x_j$ bilinmeyeni bir **pivot değişken**dir (pivot variable). Değilse **serbest değişken**dir (free variable).
:::

::: lean def:free-variable
:::

@eq:free-example içinde pivot değişkenler $x_1$ ve $x_3$, serbest değişkenler $x_2$ ve $x_4$'tür. Pivotlar $[A \mid \mathbf{b}]$'nin değil $A$'nındır. $[A \mid \mathbf{b}]$'nin son sütunundaki bir pivotun ne anlama geldiğini @sec:general-solution gösterir.

$A\mathbf{x} = \mathbf{0}$ homojen sisteminin pivot ve serbest değişkenleri aynıdır. İndirgenmiş biçimi, @eq:free-example-rref içindeki matrisin son sütunu sıfır yapılmış hâlidir, bu yüzden çözümleri $x_1 = -3x_2 - 2x_4$ ve $x_3 = -3x_4$'tür. Bunlardan ikisi adlandırmaya değer. Bir serbest değişkeni 1, ötekini 0 yapın:

$$ x_2 = 1,\ x_4 = 0: \quad \mathbf{s}_1 = \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix}, \qquad x_2 = 0,\ x_4 = 1: \quad \mathbf{s}_2 = \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

Her $x_f$ serbest değişkeni için **temel çözüm** (special solution) $\mathbf{s}_f$, $x_f = 1$ ve öteki serbest değişkenler 0 olmak üzere $A\mathbf{x} = \mathbf{0}$ denkleminin çözümüdür. Pivot elemanları, @fig:special-solutions içinde görüldüğü gibi, $\operatorname{rref}(A)$'nın $f$. sütunundaki elemanların işareti değiştirilmiş hâlidir. $\operatorname{rref}(A)$'nın $i$. satırında denklem $x_{p} + (\text{sütun } f \text{ içindeki eleman}) \cdot 1 = 0$ biçimindedir. Burada $p$ o satırın pivot sütunudur. Yukarıdaki $A\mathbf{x} = \mathbf{0}$ denkleminin her çözümü $x_2\mathbf{s}_1 + x_4\mathbf{s}_2$'dir. Elemanları kontrol edin: $-3x_2 - 2x_4$, sonra $x_2$, sonra $-3x_4$, sonra $x_4$.

::: figure fig:special-solutions {fig=a1-special-solutions width=0.65}
@eq:free-example matrisi için $R = \operatorname{rref}(A)$ üzerinden temel çözümlerin okunması. Her serbest sütun bir temel çözüm verir. Temel çözümün kendi yerinde 1, öteki serbest değişkenin yerinde 0 vardır ve pivot yerlerinde serbest sütunun elemanları işareti değişmiş olarak durur.
:::

::: algorithm alg:special-solutions (Temel çözümler)
1. $R = \operatorname{rref}(A)$ ve pivot sütunları $p_1, \dots, p_r$'yi hesaplayın
2. pivot sütunu olmayan her $f$ sütunu için
3. | $\mathbb{R}^n$ içinde $\mathbf{s} = \mathbf{0}$ ve $s_f = 1$ olsun
4. | $i = 1, \dots, r$ için $s_{p_i} = -r_{if}$ olsun
5. | $\mathbf{s}$'yi çıktı olarak verin
:::

Go fonksiyonu `SpecialSolutions`, $R$'yi ve pivot sütunlarını `RREF` fonksiyonundan alır ve aynısını yapar. Testi, $A$'yı örneklerdeki her temel çözümle çarpar ve çarpımın $\mathbf{0}$ olduğunu kontrol eder.

```go file=examples/A1/rref/nullspace.go region=special
isPivot := make([]bool, n)
for _, p := range pivots {
    isPivot[p] = true
}
var out [][]float64
for f := 0; f < n; f++ {
    if isPivot[f] {
        continue
    }
    s := make([]float64, n)
    s[f] = 1
    for i, p := range pivots {
        s[p] = -r[i][f] // row i reads x_p + r[i][f] x_f = 0
    }
    out = append(out, s)
}
return out
```

## Rank

@thm:rref-unique gereğince pivot sayısı yalnızca $A$'ya bağlıdır, $\operatorname{rref}(A)$'ya giden yola değil. Bu sayı, konunun en çok kullanılan sayısıdır.

::: definition def:rank (Rank)
Bir $A$ matrisinin **rank**ı, indirgenmiş basamak biçimindeki pivot sayısıdır.
:::

::: lean def:rank
:::

Bunu $\operatorname{rank} A$ diye yazarız. @eq:free-example matrisinin rankı 2, ana örnekteki matrisin rankı 3 ve sıfır matrisin rankı 0'dır. $m \times n$ boyutlu bir matrisin her satırında en çok bir, her sütununda en çok bir pivot vardır, bu yüzden rankı en çok $m$ ve en çok $n$'dir. Rank pivot değişkenleri sayar, $n$ eksi rank ise serbest değişkenleri sayar. Sonraki teorem, serbest değişkenlerin, temel çözümleri aracılığıyla homojen sistemin bütün çözümlerini betimlediğini söyler.

::: theorem thm:rank-nullity (Rank ve temel çözümler)
$A$, rankı $r$ olan $m \times n$ boyutlu bir matris olsun. O zaman $A\mathbf{x} = \mathbf{0}$ denkleminin $n - r$ temel çözümü vardır ve $A\mathbf{x} = \mathbf{0}$ denkleminin her çözümü, temel çözümlerin tek bir biçimde bir bileşimidir.
:::

::: proof
$R = \operatorname{rref}(A)$ olsun. $R$'nin $r$ pivot sütunu vardır, bu yüzden $n - r$ sütun serbesttir ve her $f$ serbest sütunu bir $\mathbf{s}_f$ temel çözümü verir. @thm:row-operations-preserve gereğince $A\mathbf{x} = \mathbf{0}$ ve $R\mathbf{x} = \mathbf{0}$ sistemlerinin çözümleri aynıdır, bu yüzden $R$ ile çalışırız.

$\mathbf{x}$ bir çözüm olsun ve serbest $f$ sütunları üzerinden toplayarak $\mathbf{y} = \mathbf{x} - \sum_f x_f \mathbf{s}_f$ alın. @prop:mulvec-linear gereğince $R\mathbf{y} = R\mathbf{x} - \sum_f x_f R\mathbf{s}_f = \mathbf{0}$. Bir $g$ serbest sütunu için $\mathbf{s}_f$'nin $g$. elemanı $f = g$ ise 1, değilse 0'dır, bu yüzden $\mathbf{y}$'nin $g$. elemanı $x_g - x_g = 0$ olur. Yani $\mathbf{y}$ her serbest yerde sıfırdır. $i \le r$ için $R\mathbf{y} = \mathbf{0}$ denkleminin $i$. satırı $y_{p_i} + \sum_f r_{if}\,y_f = 0$ biçimindedir, burada $p_i$ o satırın pivot sütunudur. Serbest elemanlar sıfır olduğundan $y_{p_i} = 0$ olur. Böylece $\mathbf{y} = \mathbf{0}$, yani $\mathbf{x} = \sum_f x_f \mathbf{s}_f$.

Teklik için bazı $c_f$ sayıları ile $\mathbf{x} = \sum_f c_f \mathbf{s}_f$ olduğunu varsayın. Bir $g$ serbest sütunu için sağ tarafın $g$. elemanı $c_g$'dir. Yani $c_g = x_g$ olur ve sayılar zorunlu olarak belirlenir.
:::

İspat sayımdan fazlasını verir: bileşimin ağırlıkları, $\mathbf{x}$'in kendi serbest elemanlarıdır. Örnekte, $x_2 = 5$ ve $x_4 = -1$ olan $A\mathbf{x} = \mathbf{0}$ çözümü, başka yok etme yapmadan $5\mathbf{s}_1 - \mathbf{s}_2 = (-15 + 2, 5, 3, -1) = (-13, 5, 3, -1)$ olur. Bölüm 5'in diliyle, temel çözümler $A\mathbf{x} = \mathbf{0}$ çözümlerinin bir tabanını oluşturur ve teorem bu uzayın boyutunun $n - r$ olduğunu söyler. İfadenin bu biçimi, $\operatorname{rank} A + \dim \{\mathbf{x} : A\mathbf{x} = \mathbf{0}\} = n$, Bölüm 6'daki rank-sıfırlık teoremidir.

::: lean thm:rank-nullity
:::

::: pitfall pit:echelon-not-unique
Bir matrisin basamak biçimi tek değildir, bu yüzden aynı matrisi basamak biçimine indirgeyen iki kişi de haklı olabilir ve yine de farklı matrisler elde edebilir. İndirgenmiş basamak biçimlerini karşılaştırın ya da aynı olan pivot sütunlarını karşılaştırın.
:::

::: pitfall pit:rank-of-what
Bir sistemin katsayılar matrisi $A$'nın rankı ile genişletilmiş matrisi $[A \mid \mathbf{b}]$'nin rankı farklı olabilir. Serbest değişken sayısı $n$ eksi $A$'nın rankıdır. Bunun yerine $[A \mid \mathbf{b}]$'nin pivotlarını saymak, son sütunda bir pivot olduğunda yanlış bir sayı verir.
:::

::: check chk:row-reduction
1. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}$ indirgenmiş basamak biçiminde mi? Pivot sütunları hangileridir?
2. $\begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 7 \end{bmatrix}$ matrisini indirgenmiş basamak biçimine getirin ve rankını yazın.
3. Üç bilinmeyenli tek denklemli bir sistem olan $x_1 + 2x_2 - x_3 = 0$ sisteminin temel çözümlerini yazın.
4. $3 \times 5$ boyutlu bir matrisin rankı 3'tür. $A\mathbf{x} = \mathbf{0}$ denkleminin kaç temel çözümü vardır?
:::
