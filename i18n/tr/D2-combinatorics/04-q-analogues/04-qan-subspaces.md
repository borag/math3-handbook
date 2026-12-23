---
title: Sonlu cisim üzerindeki alt uzaylar
source: content/D2-combinatorics/04-q-analogues/04-qan-subspaces.md
source_hash: "5c44ba95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\binom{4}{2}_q$ polinomunun $q = 2$ için değeri 35'tir. Bu sayı, $\mathbb{F}_2^4$ içinde orijinden geçen düzlemlerin sayısıdır. Bu kısım genel olguyu ispatlar: $q = p$ için bir Gauss binom katsayısı, $\mathbb{F}_p$ cismi üzerindeki alt uzayları sayar. İki ispat veriyoruz. Birincisi tabanları iki kez sayar. İkincisi alt uzayları indirgenmiş basamak biçimlerine göre sınıflandırır ve bu biçimlerin serbest elemanları @sec:qan-partitions-in-box kısmındaki bölüntülerin hücreleridir.

## $p$ elemanlı cisim

$p$ bir asal sayı olsun. $0, 1, \dots, p - 1$ biçiminde yazılan $p$ modülündeki tam sayılar, $p$ modülünde toplama ve çarpma ile birlikte @def:field anlamında bir [cisim]{.idx} olan $\mathbb{F}_p$ cismini oluşturur. Asal sayı gerektiren tek kural tersin varlığıdır: $1 \le a \le p - 1$ olan her $a$ için $\gcd(a, p) = 1$ olduğundan, @prop:inverse-mod-n gereğince $a$'nın $p$ modülünde bir tersi vardır. A1, $\mathbb{F}_2$ ile çalıştı ve yok etmenin, rankın ve tabanların aynı ispatlarla her cisim üzerinde işlediğini gösterdi.

Elemanları $\mathbb{F}_p$ içinde olan $n$ elemanlı sütunların $\mathbb{F}_p^n$ uzayında $p^n$ vektör vardır. $k$ boyutlu bir $U$ alt uzayının bir $\mathbf{u}_1, \dots, \mathbf{u}_k$ tabanı vardır ve $U$'nun her vektörü, katsayıların tek bir seçimi için $c_1 \mathbf{u}_1 + \dots + c_k \mathbf{u}_k$ biçimindedir (@prop:unique-combination). Her katsayı için $p$ seçenek vardır, dolayısıyla
$$ |U| = p^{\dim U} . $$ {#eq:qan-subspace-size}
1 boyutlu alt uzaylar, $\mathbf{v} \ne \mathbf{0}$ olmak üzere $\{c \mathbf{v} : c \in \mathbb{F}_p\}$ doğrularıdır. Her doğru $p - 1$ sıfırdan farklı vektör içerir ve sıfırdan farklı her vektör tek bir doğru üzerindedir. Bu yüzden $\mathbb{F}_p^n$ içinde $(p^n - 1)/(p - 1) = [n]_p$ doğru vardır.

## Sıralı tabanlar

::: theorem thm:qan-gl-order (Sıralı tabanlar)
$0 \le k \le n$ olsun. $\mathbb{F}_p^n$ içinde doğrusal bağımsız vektörlerden oluşan $(\mathbf{v}_1, \dots, \mathbf{v}_k)$ dizilerinin sayısı şudur:
$$ (p^n - 1)(p^n - p) \cdots (p^n - p^{k-1}) . $$ {#eq:qan-independent}
$k = n$ için bunlar $\mathbb{F}_p^n$'nin sıralı tabanlarıdır ve sayıları, $\mathbb{F}_p$ üzerindeki tersinir $n \times n$ matrislerin sayısıdır:
$$ |\mathrm{GL}_n(\mathbb{F}_p)| = \prod_{i=0}^{n-1} (p^n - p^i) = p^{\binom{n}{2}} (p - 1)^n \, [n]_p! . $$ {#eq:qan-gl-order}
:::

::: proof
Vektörleri birer birer seçin. $\mathbf{v}_1$ sıfırdan farklı herhangi bir vektör olabilir, yani $p^n - 1$ yolla seçilir. $\mathbf{v}_1, \dots, \mathbf{v}_i$ bağımsız olsun. Bunların germesi $i$ boyutludur, dolayısıyla @eq:qan-subspace-size gereğince $p^i$ vektör içerir. Dizi, $\mathbf{v}_{i+1}$ eklendikten sonra ancak ve ancak $\mathbf{v}_{i+1}$ germenin dışındaysa bağımsız kalır: dışarıdaysa @prop:add-vector kullanılır, içerideyse diğerlerinin bir bileşimidir. Yani önceki seçimler ne olursa olsun $\mathbf{v}_{i+1}$ için $p^n - p^i$ seçenek vardır. $i = 0, \dots, k - 1$ için seçenek sayılarını çarpın.

Bir kare matris ancak ve ancak sütunları bir taban oluşturuyorsa tersinirdir. Bu yüzden tersinir matrisler, sütun sütun, sıralı tabanlarla eşleşir. @eq:qan-gl-order içindeki son biçim için $p^n - p^i = p^i (p - 1) [n - i]_p$ yazın ve $i$ üzerinden çarpın: $p^i$ çarpanları $p^{0 + 1 + \dots + (n - 1)}$ verir, $[n - i]_p$ çarpanları ise $[n]_p!$ verir.
:::

::: lean thm:qan-gl-order
:::

$n = 2$ için teorem $(p^2 - 1)(p^2 - p)$ tersinir matris verir. Bu sayı $p = 2$ için $6$, $p = 3$ için $48$'dir. Bir $F$ cismi üzerindeki tersinir $n \times n$ matrislerin kümesi, matris çarpımıyla birlikte A3'teki [genel doğrusal grup]{.idx} $\mathrm{GL}_n(F)$'dir.

## Alt uzayları saymak

::: theorem thm:qan-subspace-count ($\mathbb{F}_p$ üzerindeki alt uzaylar) {lean="none: needs the count of subspaces by ordered bases with `GL_k`, long"}
$0 \le k \le n$ için $\mathbb{F}_p^n$'nin $k$ boyutlu alt uzaylarının sayısı $\binom{n}{k}_p$'dir, yani Gauss binom katsayısının $q = p$ için değeridir.
:::

::: proof
$k$ boyutlu bir $U$ alt uzayı ile $U$'nun sıralı bir tabanından oluşan $(U, (\mathbf{v}_1, \dots, \mathbf{v}_k))$ ikililerini sayın. $k$ bağımsız vektörden oluşan her dizi, tek bir $U$'nun, yani kendi germesinin sıralı tabanıdır. Bu yüzden ikililerin sayısı @eq:qan-independent ile verilir. Öte yandan sabit bir tabandaki koordinatlar $U$ ile $\mathbb{F}_p^k$'yi eşlediğinden, her $U$'nun sıralı taban sayısı $\mathbb{F}_p^k$'nin sıralı taban sayısıyla aynıdır. @thm:qan-gl-order gereğince bu sayı $(p^k - 1)(p^k - p) \cdots (p^k - p^{k-1})$'dir. Bölün:
$$ \prod_{i=0}^{k-1} \frac{p^n - p^i}{p^k - p^i} = \prod_{i=0}^{k-1} \frac{p^{n-i} - 1}{p^{k-i} - 1} = \frac{[n]_p \, [n - 1]_p \cdots [n - k + 1]_p}{[k]_p \, [k - 1]_p \cdots [1]_p} = \binom{n}{k}_p . $$
Son adım pay ve paydayı $[n - k]_p!$ ile çarpar.
:::

$p = 2$ ve $n = 3$ için teorem $\binom{3}{1}_2 = 7$ doğru ve $\binom{3}{2}_2 = 7$ düzlem verir. @fig:qan-fano içindeki resim bunları çizer. Her $\{\mathbf{0}, \mathbf{v}\}$ doğrusu bir noktadır ve adı $\mathbf{v}$'dir. Her düzlem sıfırdan farklı üç vektör içerir ve üç noktadan geçen bir doğru ya da çember olarak çizilir. Bu resim [Fano düzlemi]{.idx}dir. Herhangi iki nokta tek bir doğru üzerinde birlikte bulunur ve herhangi iki doğru tek bir noktada kesişir.

::: figure fig:qan-fano {fig=d2-qan-fano width=0.7}
$\mathbb{F}_2^3$'ün 1 boyutlu 7 alt uzayı nokta olarak, 2 boyutlu 7 alt uzayı da altı düz doğru ve renkli bir çember olarak gösteriliyor. 1 boyutlu alt uzay 2 boyutlu alt uzayın içinde olduğunda nokta doğru üzerindedir. Çember, $x_1 + x_2 + x_3 = 0$ düzlemidir.
:::

## İndirgenmiş basamak biçimleri ve bölüntüler

İlk ispat bölme yapar. İkinci ispat, her alt uzayı bir matrisle adlandırarak $\binom{n}{k}_q$'nun katsayılarını alt uzayların içinde bulur.

$U$, $\mathbb{F}_p^n$'nin $k$ boyutlu bir alt uzayı olsun. $U$'nun bir tabanının vektörlerini $k \times n$ boyutlu bir $A$ matrisinin satırları olarak yazın. Satır uzayı $U$, rankı $k$'dir. $\mathbb{F}_p$ üzerinde satır indirgeme, $A$'yı indirgenmiş basamak biçiminde bir $R$ matrisine dönüştürür (@thm:rref-exists). Satır işlemleri satır uzayını değiştirmez. Dolayısıyla $R$, $k$ pivotlu, satır uzayı $U$ olan, indirgenmiş basamak biçiminde bir $k \times n$ matristir.

$R$ matrisi yalnızca $U$'ya bağlıdır. $R'$ böyle ikinci bir matris olsun. $R$'yi $R'$'nün üstüne yığıp $2k$ satırlı bir $B$ matrisi oluşturun. $R'$'nün her satırı $U$ içindedir, yani $R$'nin satırlarının bir bileşimidir ve satır işlemleri onu sıfıra indirger. Bu yüzden $B$'nin indirgenmiş basamak biçimi, $k$ sıfır satırın üstünde $R$'dir. İki bloğun yerini değiştirip $R$'nin satırlarını sıfırlayın: aynı $B$'nin indirgenmiş basamak biçimi, sıfır satırların üstünde $R'$ olarak da çıkar. İndirgenmiş basamak biçimi tektir (@thm:rref-unique), dolayısıyla $R' = R$'dir. Tersine, $k$ pivotlu indirgenmiş basamak biçimindeki her $k \times n$ matris, kendi satır uzayının matrisidir. Bu bir eşleme verir:
$$ \begin{aligned} &\{\text{boyutu } k \text{ olan, şu uzayın alt uzayları: } \mathbb{F}_p^n\} \\ &\longleftrightarrow \{k \times n \text{ boyutlu, elemanları şu cisimde: } \mathbb{F}_p \text{, indirgenmiş basamak biçiminde ve pivot sayısı } k \text{ olan matrisler}\} . \end{aligned} $$ {#eq:qan-rref-bijection}

Şimdi bu matrisleri pivot sütunlarına, $c_1 < c_2 < \dots < c_k$ sütunlarına göre sınıflandırın. İndirgenmiş basamak biçimi elemanların çoğunu belirler. $i$. satırın $c_i$ sütununda bir 1 vardır, solunda sıfırlar vardır ve diğer pivot sütunlarında sıfırlar vardır. $i$. satırın geri kalan elemanları $c_i$'nin sağında, pivot içermeyen sütunlardadır. Bu elemanlar serbesttir: onların her seçimi, aynı pivotlara sahip indirgenmiş basamak biçiminde bir matris verir.

::: proposition prop:qan-rref-cells (Serbest elemanlar bir bölüntü oluşturur) {lean="none: needs reduced echelon forms, not in Mathlib"}
$1 \le c_1 < \dots < c_k \le n$ olsun ve $\lambda_i$, pivot sütunları $c_1, \dots, c_k$ olan, indirgenmiş basamak biçimindeki bir $k \times n$ matrisin $i$. satırındaki serbest elemanların sayısı olsun. O zaman
$$ \lambda_i = (n - k) - (c_i - i) , $$ {#eq:qan-free-row}
ve $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_k \ge 0$, $k \times (n - k)$ kutusuna sığan bir bölüntüdür. Pivot sütun kümelerinden bu bölüntülere giden dönüşüm bir eşlemedir.
:::

::: proof
Pivotu olmayan $n - k$ sütun vardır. $c_i$'nin solunda $c_i - 1$ sütun vardır ve bunlardan $i - 1$ tanesi $c_1, \dots, c_{i-1}$ pivotlarını içerir. Yani $c_i$'nin solunda pivotsuz $c_i - i$ sütun vardır, geri kalan $(n - k) - (c_i - i)$ sütun sağındadır. Bu, @eq:qan-free-row eşitliğini ispatlar. $c_{i+1} \ge c_i + 1$ olduğundan $c_i - i$ sayısı $i$ ile azalmaz, dolayısıyla $\lambda_i$ artmaz. Her $\lambda_i$, $0$ ile $n - k$ arasındadır, yani $\lambda$ kutuya sığar. Tersine, $c_i = (n - k) - \lambda_i + i$ pivotları $\lambda$'dan geri verir ve kutudaki her bölüntü için bu sayılar artandır ve $[n]$ içindedir.
:::

@fig:qan-rref içindeki resim $k = 2$ ve $n = 4$ için altı biçimi gösterir. Her biçimin serbest elemanları, satırlarının sağ ucuna taşındığında $\lambda$'nın Ferrers diyagramını doldurur. Serbest eleman sayıları $4, 3, 2, 2, 1, 0$'dır. Bunlar, @fig:qan-opening içindeki $2 \times 2$ kutusundaki altı bölüntünün büyüklükleridir.

::: figure fig:qan-rref {fig=d2-qan-rref width=1.0}
İki pivotlu, indirgenmiş basamak biçimindeki altı $2 \times 4$ matris, her pivot sütun çifti için bir tane. Pivotlar 1'dir, boş elemanlar 0'dır ve renkli yıldızlar serbest elemanlardır. Her biçimin altında, o biçimdeki matrislerin $\mathbb{F}_q$ üzerindeki sayısı yazılıdır.
:::

Bu önerme @thm:qan-subspace-count için ikinci bir ispat verir. @eq:qan-rref-bijection gereğince alt uzayların sayısı, $k$ pivotlu indirgenmiş basamak biçimindeki matrislerin sayısıdır. $\lambda$ bölüntülü bir biçimde $|\lambda|$ serbest eleman vardır ve her biri $p$ değer alabilir. Dolayısıyla şunu buluruz:
$$ \#\{\text{boyutu } k \text{ olan, şu uzayın alt uzayları: } \mathbb{F}_p^n\} = \sum_{\lambda \text{ şu kutuya sığar: } k \times (n - k)} p^{|\lambda|} = \binom{n}{k}_p , $$
burada son eşitlik @thm:qan-partitions-in-box teoreminden gelir. İkinci ispat birincisinden daha fazlasını söyler. $p^m$'nin katsayısı, $m$ serbest elemanlı biçimlerin sayısıdır. Yani alt uzaylar, kutudaki her $\lambda$ bölüntüsü için bir tane olmak üzere sınıflara ayrılır ve $\lambda$'nın sınıfının tam olarak $p^{|\lambda|}$ üyesi vardır. Bu sınıflar, bütün $k$ boyutlu alt uzayların uzayının Schubert hücreleridir.

## Bilgisayarla bir kontrol

@thm:qan-subspace-count içindeki sayım, teori kullanılmadan kontrol edilebilir: $k$ vektörden oluşan bütün kümeleri listeleyin, her kümeyi satır indirgeyin ve rankı $k$ olan farklı indirgenmiş basamak biçimlerini toplayın. @eq:qan-rref-bijection gereğince her alt uzay bu toplulukta bir kez görünür.

::: algorithm alg:qan-rref-enumerate (Alt uzayları basamak biçimlerine göre saymak)
1. girdi: bir $p$ asalı ve $0 \le k \le n$ tam sayıları
2. $\mathcal{R} \leftarrow \varnothing$, matrislerden oluşan bir küme
3. $\mathbb{F}_p^n$ içinde sıfırdan ve birbirinden farklı $k$ vektörden oluşan her $\{\mathbf{v}_1, \dots, \mathbf{v}_k\}$ kümesi için:
4. | $A \leftarrow$ satırları $\mathbf{v}_1, \dots, \mathbf{v}_k$ olan $k \times n$ matris
5. | $R \leftarrow$ $A$'nın $\mathbb{F}_p$ üzerindeki indirgenmiş basamak biçimi
6. | $R$'nin $k$ pivotu varsa: $R$'yi $\mathcal{R}$ kümesine ekleyin
7. $|\mathcal{R}|$ değerini döndürün
:::

$k$ boyutlu her alt uzayın, sıfırdan ve birbirinden farklı $k$ vektörden oluşan bir tabanı vardır, dolayısıyla algoritma onu bulur. İki vektör kümesi ancak ve ancak aynı alt uzayı geriyorlarsa aynı $R$'yi verir. `examples/D2/qbinom` içindeki `CountSubspaces` programı algoritmayı çalıştırır. Programın satır indirgemesi bir pivota bölerken $p$ modülünde $a^{p-2}$ tersini kullanır. Fermat'nın küçük teoremi gereğince bu sayı gerçekten terstir.

```go file=examples/D2/qbinom/qbinom.go region=rref
for c := 0; c < n && r < len(a); c++ {
    piv := -1
    for i := r; i < len(a); i++ {
        if a[i][c] != 0 {
            piv = i
            break
        }
    }
    if piv < 0 {
        continue // no pivot in column c
    }
    a[r], a[piv] = a[piv], a[r]
    inv := inverse(a[r][c], p)
    for j := range a[r] {
        a[r][j] = a[r][j] * inv % p // the pivot becomes 1
    }
    for i := range a {
        if i != r && a[i][c] != 0 {
            f := a[i][c]
            for j := range a[i] {
                a[i][j] = ((a[i][j]-f*a[r][j])%p + p) % p
            }
        }
    }
    r++
}
```

Testler `CountSubspaces` sonucunu, $p = 2, 3$ ve $n \le 4$ için $\binom{n}{k}_p$ ile karşılaştırır. $p = 3$, $n = 4$ ve $k = 2$ için algoritma $\binom{80}{2} = 3160$ vektör ikilisini indirger ve 130 alt uzay bulur. İkinci bir test, bütün matrisleri listeleyerek $\mathbb{F}_p$ üzerindeki tersinir matrisleri sayar ve sonucu @eq:qan-gl-order ile karşılaştırır.

Bu kısımdaki ispatlar yalnızca cismin $p$ büyüklüğünü ve cisim kurallarını kullanır. A5, her $q$ asal kuvveti için $q$ elemanlı bir sonlu cismin var olduğunu gösterir ve bütün sonuçlar $p$ yerine $q$ konarak geçerli kalır. Bu anlamda bir $q$-analogun $q$ değişkeni, bir sonlu cismin büyüklüğüdür.

::: check chk:qan-subspaces
1. $\mathbb{F}_2$ üzerinde kaç tersinir $3 \times 3$ matris vardır?
2. $\mathbb{F}_2^3$'ün $(1, 1, 0)$ ve $(0, 1, 1)$ tarafından gerilen düzleminin indirgenmiş basamak biçimini ve bölüntüsünü bulun.
3. $\mathbb{F}_3^4$'ün pivot sütunları 1 ve 3 olan kaç tane 2 boyutlu alt uzayı vardır?
:::
