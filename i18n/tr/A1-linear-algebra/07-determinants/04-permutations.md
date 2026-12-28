---
title: Permütasyonlarla formül
source: content/A1-linear-algebra/07-determinants/04-permutations.md
source_hash: "f40064ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yok etme bir determinantı hesaplar ama seçimlere bağlıdır: hangi satırların yer değiştireceği, hangi pivotların kullanılacağı. Üç kuralın bir çözümü olduğunu ispatlamak için seçim içermeyen bir formüle ihtiyacımız var. Bu formülü, @eq:det-two ile verilen $2 \times 2$ durumunda olduğu gibi, her satırı standart vektörlerle açarak buluruz. Açılım, $n$ sayıyı sıraya dizmenin bütün yolları üzerinden yürür.

## Permütasyonlar ve işaretleri

$\{1, 2, \dots, n\}$ kümesinin bir $\sigma$ [permütasyon]{.idx}u, $1, \dots, n$ sayılarının her birini tam bir kez içeren bir $\sigma(1), \sigma(2), \dots, \sigma(n)$ listesidir. $n!$ tane permütasyon vardır: $\sigma(1)$ için $n$ seçim, sonra $\sigma(2)$ için $n - 1$ seçim ve böyle devam eder. $1, 2, \dots, n$ listesi [birim permütasyon]{.idx} olarak adlandırılır. Bir permütasyon aynı zamanda $\{1, \dots, n\}$ kümesinden kendisine, her değeri bir kez alan bir fonksiyondur. Bölüm 3'teki, satırları $\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$ olan [[permutation-matrix|permütasyon matrisi]] ona karşılık gelir.

$\sigma$ permütasyonunun bir [inversiyon]{.idx}u, $\sigma(i) > \sigma(j)$ olan $i < j$ yer çiftidir: büyük bir sayı küçük bir sayıdan önce durur. $3, 1, 2$ listesinin $3 > 1$ ve $3 > 2$ olmak üzere iki inversiyonu vardır. $3, 2, 1$ listesinin üç inversiyonu vardır.

::: definition def:permutation-sign (Permütasyonun işareti)
$N(\sigma)$, $\sigma$ permütasyonunun inversiyon sayısı olsun. $\sigma$ permütasyonunun **işaret**i (sign) şudur:
$$ \operatorname{sgn} \sigma = (-1)^{N(\sigma)} . $$
İşareti $1$ ise permütasyona [çift]{.idx}, $-1$ ise [tek]{.idx} denir.
:::

::: lean def:permutation-sign
:::

Birim permütasyonun hiç inversiyonu yoktur ve çifttir. Permütasyonu, üst satırdaki $1, \dots, n$ sayılarından alt satırdaki $\sigma(1), \dots, \sigma(n)$ yerlerine giden $n$ ip olarak çizin. İki ip, ancak ve ancak çiftleri bir inversiyon olduğunda kesişir. Böylece işaret, kesişme sayısının çift mi tek mi olduğunu söyler. @fig:permutation-sign bunu $n = 3$ için gösteriyor.

::: figure fig:permutation-sign {fig=a1-permutation-sign width=1.0}
$1, 2, 3$ sayılarının altı permütasyonu ip olarak. Üstte $i$ noktasından çıkan ip altta $\sigma(i)$ noktasında biter ve her kesişme bir inversiyondur. 0 ya da 2 kesişmesi olan üç permütasyon çifttir ve işareti $+1$'dir. 1 ya da 3 kesişmesi olan üç permütasyon tektir ve işareti $-1$'dir.
:::

::: lemma lem:sign-exchange (Bir yer değiştirme işareti değiştirir)
$\sigma(1), \dots, \sigma(n)$ listesinin iki elemanı yer değiştirirse permütasyonun işareti değişir.
:::

::: proof
Önce iki eleman yan yana, $i$ ve $i + 1$ yerlerinde dursun. Bu iki yerin çifti, yer değiştirmeden önce ancak ve ancak sonra bir inversiyon değilse bir inversiyondur. Bütün öteki eleman çiftleri sıralarını korur. Böylece $N(\sigma)$ 1 değişir ve işaret değişir.

Şimdi elemanlar $i < j$ yerlerinde dursun ve $k = j - i$ olsun. $i$ yerindeki elemanı komşularının üzerinden geçirerek, komşularla $k$ yer değiştirmeyle sağa taşıyın. Eleman $j$ yerine iner ve $j$ yerindeki eleman şimdi $j - 1$ yerindedir. Bu elemanı komşularla $k - 1$ yer değiştirmeyle sola, $i$ yerine taşıyın. Öteki elemanlar yerlerine döndü. Komşularla $2k - 1$ yer değiştirme yapıldı, bu bir tek sayıdır, yani işaret tek sayıda kez değişti.
:::

::: lean lem:sign-exchange
:::

Demek ki $\sigma(1), \dots, \sigma(n)$ listesini yer değiştirmelerle $1, \dots, n$ biçimine sıralamanın her yolu, $\sigma$ çiftse çift sayıda, $\sigma$ tekse tek sayıda yer değiştirme ister.

## Formül

::: theorem thm:det-formula (Permütasyonlarla formül)
$n \times n$ boyutlu bir $A$ matrisinin determinantı şudur:
$$ \det A = \sum_{\sigma} \operatorname{sgn} \sigma \; a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} , $$ {#eq:det-formula}
burada toplam $\{1, \dots, n\}$ kümesinin $n!$ tane $\sigma$ permütasyonu üzerinden alınır. Bu fonksiyon @def:determinant içindeki üç kuralı sağlar.
:::

::: proof
Önce $D$ herhangi bir determinant fonksiyonu olsun. $A$'nın $i$. satırı $a_{i1}\mathbf{e}_1 + \dots + a_{in}\mathbf{e}_n$ ifadesidir. $D(A)$'yı, 1. kural ile her satırda, bir seferde bir satır olacak biçimde açın. Her terim her $i$. satırda bir $f(i)$ sütunu seçer:
$$ D(A) = \sum_{f} a_{1f(1)} \cdots a_{nf(n)}\, D(\mathbf{e}_{f(1)}, \dots, \mathbf{e}_{f(n)}) , $$
burada $f$, sütun numaralarının bütün $n^n$ listesi üzerinden geçer. $f$'nin iki elemanı eşitse matrisin iki satırı eşittir ve değeri 2. kural gereğince 0'dır. Yalnızca $\sigma$ permütasyonları kalır. Satırları $\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}$ olan matris, $\sigma$ listesini sıralayan satır yer değiştirmeleriyle $I$ olur. Her yer değiştirme $D$'nin işaretini değiştirir (@prop:axiom-consequences) ve @lem:sign-exchange gereğince yer değiştirme sayısı ancak ve ancak $\sigma$ çiftse çifttir. Böylece $D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma \cdot D(I) = \operatorname{sgn} \sigma$ olur. Bu, $D$ için @eq:det-formula formülünü verir ve en çok bir determinant fonksiyonu olduğunu bir kez daha ispatlar.

Şimdi @eq:det-formula formülünün sağ tarafı için üç kuralı kontrol ederiz. 1. kural: her terimde $i$. satırdan tek bir çarpan vardır, bu yüzden her terim ve toplam $i$. satırda doğrusaldır. 3. kural: $A = I$ için bir terim ancak her $i$ için $\sigma(i) = i$ ise sıfırdan farklıdır ve birim permütasyon $1$ verir. 2. kural: $A$'nın $i$. ve $k$. satırları eşit olsun, $i \neq k$. Her $\sigma$ permütasyonunu, $\sigma(i)$ ile $\sigma(k)$ yer değiştirmiş $\sigma'$ permütasyonuyla eşleyin. @lem:sign-exchange gereğince $\operatorname{sgn} \sigma' = -\operatorname{sgn} \sigma$. İki çarpım eşittir, çünkü $i$. ve $k$. satırlar aynı olduğunda $a_{i\sigma(k)} a_{k\sigma(i)} = a_{k\sigma(k)} a_{i\sigma(i)}$ olur. Böylece terimler ikişer ikişer birbirini götürür ve toplam 0'dır.
:::

::: lean thm:det-formula
:::

Kitaplar @eq:det-formula formülüne [Leibniz formülü]{.idx} der ve notlar onun tarihçesini anlatır. Her terim her satırdan ve her sütundan birer eleman alır, tıpkı bir satranç tahtasında birbirine saldırmayan kaleler gibi. $n = 2$ için permütasyonlar $1, 2$ (çift) ve $2, 1$ (tek) olur, bu da $a_{11}a_{22} - a_{12}a_{21}$ verir. $n = 3$ için altı permütasyon altı terim verir:
$$ \det A = a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} . $$ {#eq:det-three}
Artı işaretli üç terim $1,2,3$, $2,3,1$ ve $3,1,2$ permütasyonlarına, eksi işaretli üç terim $1,3,2$, $2,1,3$ ve $3,2,1$ permütasyonlarına aittir. $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ satırlarıyla bu, @prop:triple-product içindeki altı terimli formüldür. Böylece
$$ \det \begin{bmatrix} \mathbf{u} \\ \mathbf{v} \\ \mathbf{w} \end{bmatrix} = \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) , $$ {#eq:det-triple}
elde edilir. Bölüm 1 bunu duyurmuştu.

$n = 4$ için 24 terim, $n = 10$ için $3\,628\,800$ terim vardır. Formül ispatlar içindir, hesaplama için değil.

## Satırlar ve sütunlar

::: proposition prop:det-transpose (Devrik)
Her kare $A$ matrisi için $\det A^{\mathsf T} = \det A$.
:::

::: proof
$A^{\mathsf T}$ için @eq:det-formula içindeki $\sigma$ terimi $\operatorname{sgn} \sigma \; a_{\sigma(1)1} \cdots a_{\sigma(n)n}$ ifadesidir. Çarpanlarını satırlarının sırasına koyun. $i$. satırdan gelen çarpan $a_{i\tau(i)}$ olur, burada $\tau$ [ters permütasyon]{.idx}dur: $\sigma(j) = i$ olduğunda $\tau(i) = j$. Böylece terim $\operatorname{sgn} \sigma \; a_{1\tau(1)} \cdots a_{n\tau(n)}$ olur. $j < l$ yer çifti, ancak ve ancak $\sigma(l) < \sigma(j)$ değer çifti $\tau$ için bir inversiyon olduğunda $\sigma$ için bir inversiyondur. Böylece $\sigma$ ve $\tau$ aynı sayıda inversiyona ve aynı işarete sahiptir. $\sigma$ bütün permütasyonlar üzerinden geçerken $\tau$ da geçer. $A^{\mathsf T}$ için toplam, $A$ için toplamdır.
:::

::: lean prop:det-transpose
:::

Böylece satırlarla ilgili her önerme sütunlar için de geçerlidir. Determinant her sütunda doğrusaldır ve iki sütun eşit olduğunda ya da bir sütun sıfır olduğunda 0'dır. İki sütunun yer değiştirmesi işareti değiştirir, bir sütunun bir katını başka bir sütuna eklemek hiçbir şeyi değiştirmez. @sec:volume kısmındaki alan, ayrıtların satırlar mı sütunlar mı olduğuna aldırmaz.

::: pitfall pit:sarrus
$3 \times 3$ matrisler için @eq:det-three formülünün bir resmi vardır. İlk iki sütunu sağa kopyalayın, sağa aşağı inen üç köşegen boyunca çarpımları toplayın ve yukarı çıkan üç köşegen boyunca çarpımları çıkarın. Bu resim genelleşmez. $n = 4$ için formüldeki 24 çarpım yerine 8 çarpım verir.
:::

::: check chk:permutations
1. $2, 4, 1, 3$ permütasyonunun işaretini inversiyonlarını sayarak bulun.
2. @eq:det-formula içinde $a_{13}$, $a_{21}$ ve $a_{32}$ elemanlarını içeren terim hangisidir ve işareti nedir?
3. @eq:det-three formülünü kullanarak $\det \begin{bmatrix} 1 & 0 & 2 \\ 3 & 1 & 0 \\ 0 & 2 & 1 \end{bmatrix}$ değerini hesaplayın.
:::
