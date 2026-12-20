---
title: Binom teoremi
source: content/F1-proofs/07-induction/06-binomial-theorem.md
source_hash: "a4499e5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a + b$'nin kuvvetlerini açın ve terimlerin önündeki sayılara bakın:
$$ \begin{aligned} (a + b)^1 &= a + b, \\ (a + b)^2 &= a^2 + 2ab + b^2, \\ (a + b)^3 &= a^3 + 3a^2 b + 3ab^2 + b^3, \\ (a + b)^4 &= a^4 + 4a^3 b + 6a^2 b^2 + 4ab^3 + b^4 . \end{aligned} $$
Sayılar önce $1, 1$, sonra $1, 2, 1$, sonra $1, 3, 3, 1$, sonra $1, 4, 6, 4, 1$'dir. İçteki her sayı, üstündeki iki sayının toplamıdır: $3 = 1 + 2$ ve $6 = 3 + 3$. Nedenini görmek için $(a + b)^3$'ü $a + b$ ile çarpın. Sonucun $a^2 b^2$ terimi $a \cdot 3ab^2$'den ve $b \cdot 3a^2 b$'den gelir, bu yüzden önündeki sayı $3 + 3$'tür. Bu kısım bu örüntüyü özyinelemeli bir tanıma dönüştürür ve $(a + b)^n$ formülünü tümevarımla ispatlar.

## Pascal kuralı

::: definition def:binomial-coefficient
$n, k \in \mathbb{N}$ için $\binom{n}{k}$ **binom katsayıları** (binomial coefficients) $n$ üzerinde özyinelemeyle şöyle tanımlanır:
$$ \binom{n}{0} = 1, \qquad \binom{0}{k + 1} = 0, \qquad \binom{n + 1}{k + 1} = \binom{n}{k} + \binom{n}{k + 1} . $$
$\binom{n}{k}$ ifadesi “$n$'nin $k$'lı kombinasyonu” diye okunur. Üçüncü eşitlik Pascal kuralıdır.
:::

Bir $n$ için değerler $n - 1$ için değerlerden gelir; bu yüzden tanım, her adımda bütün bir değer satırı olan, $n$ üzerinde bir özyinelemedir. Binom katsayılarının satır satır yazılmasıyla oluşan üçgene **Pascal üçgeni** (Pascal's triangle) denir (@fig:pascal-triangle içindeki resim): $n$. satır $\binom{n}{0}, \binom{n}{1}, \dots, \binom{n}{n}$ sayılarını sıralar ve içteki her eleman, üstündeki iki elemanın toplamıdır.

::: figure fig:pascal-triangle {fig=f1-pascal-triangle width=0.64}
Pascal üçgeninin 0'dan 7'ye kadar satırları. Her eleman, üstündeki iki elemanın toplamıdır; işaretli elemanlar $\binom{4}{1} + \binom{4}{2} = 4 + 6 = 10 = \binom{5}{2}$ eşitliğini gösterir.
:::

Üçgen kenarda durur, çünkü kenarın ötesindeki değerler 0'dır. Tanım her $k$ için değer verdiğinden bunun bir ispatı gerekir.

::: lemma lem:ind-choose-edge (Üçgenin kenarları)
Her $n \in \mathbb{N}$ için: her $k > n$ için $\binom{n}{k} = 0$ ve $\binom{n}{n} = 1$.
:::

::: proof
$n$ üzerinde tümevarımla. $n = 0$ için tanım gereğince $\binom{0}{0} = 1$ ve $k \geq 1$ için $\binom{0}{k} = 0$. İddiaların $n$ için doğru olduğunu varsayalım. $k > n + 1$ ise $j > n$ olmak üzere $k = j + 1$ yazın. O zaman $j > n$ ve $j + 1 > n$ olduğundan $\binom{n+1}{j+1} = \binom{n}{j} + \binom{n}{j+1} = 0 + 0 = 0$. Ayrıca $\binom{n+1}{n+1} = \binom{n}{n} + \binom{n}{n+1} = 1 + 0 = 1$.
:::

::: lean lem:ind-choose-edge
:::

## Aynı sayıların iki başka yüzü

Binom katsayıları iki başka biçimde de karşımıza çıkar: faktöriyelli bir formül olarak ve alt kümelerin bir sayımı olarak.

::: proposition prop:ind-choose-factorial (Faktöriyel formülü)
$0 \leq k \leq n$ için
$$ \binom{n}{k} = \frac{n!}{k! \, (n - k)!} . $$
:::

Örneğin üçgende olduğu gibi $\binom{5}{2} = 120 / (2 \cdot 6) = 10$.

::: proof
$n$ üzerinde tümevarımla; önerme “formül $0 \leq k \leq n$ olan her $k$ için doğrudur” önermesidir. $n = 0$ için tek durum $k = 0$'dır ve iki taraf da 1'dir.

Önermenin $n$ için doğru olduğunu varsayalım ve $0 \leq k \leq n + 1$ olsun. $k = 0$ için iki taraf da 1'dir. $k = n + 1$ için @lem:ind-choose-edge gereğince iki taraf da 1'dir. $1 \leq k \leq n$ için hem $k - 1$ hem $k$, 0 ile $n$ arasındadır; bu yüzden Pascal kuralı ve tümevarım hipotezi şunu verir:
$$ \binom{n+1}{k} = \frac{n!}{(k-1)! \, (n-k+1)!} + \frac{n!}{k! \, (n-k)!} = \frac{n! \, k + n! \, (n + 1 - k)}{k! \, (n + 1 - k)!} = \frac{(n + 1)!}{k! \, (n + 1 - k)!} . $$
Ortadaki adım, $k! = k \cdot (k - 1)!$ ve $(n + 1 - k)! = (n + 1 - k) \cdot (n - k)!$ eşitliklerini kullanarak iki kesri de $k! \, (n + 1 - k)!$ paydasıyla yazar.
:::

Formül tek bir katsayıyı hesaplamak için iyidir ve $\binom{n}{k} = \binom{n}{n - k}$ simetrisini bir bakışta gösterir. Özyineleme ise bütün bir satırı hesaplamak ve tümevarımla ispatlar için iyidir.

::: proposition prop:ind-choose-subsets (Alt kümeleri saymak)
$n, k \in \mathbb{N}$ için $\{1, 2, \dots, n\}$ kümesinin $k$ elemanlı $\binom{n}{k}$ tane alt kümesi vardır.
:::

Örneğin $\{1, 2, 3, 4\}$ kümesinin 2 elemanlı alt kümeleri $\{1, 2\}$, $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$, $\{2, 4\}$ ve $\{3, 4\}$'tür ve $\binom{4}{2} = 6$. “$n$'nin $k$'lı kombinasyonu” okunuşunun nedeni budur: $\binom{n}{k}$, $n$ şey arasından $k$ tanesini seçmenin yollarını sayar.

::: proof
$s(n, k)$, $\{1, \dots, n\}$ kümesinin $k$ elemanlı alt kümelerinin sayısı olsun. $s$'nin @def:binomial-coefficient tanımındaki üç eşitliği sağladığını göstereceğiz. O zaman @prop:recursion-unique önermesindeki gibi $n$ üzerinde tümevarımla $s(n, k) = \binom{n}{k}$ olur.

Her kümenin 0 elemanlı tek bir alt kümesi vardır, boş küme; bu yüzden $s(n, 0) = 1$. Boş kümenin $k + 1$ elemanlı hiçbir alt kümesi yoktur; bu yüzden $s(0, k + 1) = 0$. Üçüncü eşitlik için $\{1, \dots, n + 1\}$ kümesinin $k + 1$ elemanlı alt kümelerini iki türe ayırın. $n + 1$'i içermeyenler, $\{1, \dots, n\}$ kümesinin $k + 1$ elemanlı alt kümeleridir ve bunlardan $s(n, k + 1)$ tane vardır. $n + 1$'i içerenler, $A$ kümesi $\{1, \dots, n\}$ kümesinin $k$ elemanlı bir alt kümesi olmak üzere $A \cup \{n + 1\}$ biçimindedir ve bunlardan $s(n, k)$ tane vardır. Demek ki $s(n + 1, k + 1) = s(n, k) + s(n, k + 1)$.
:::

Bu ispat sonlu bir kümenin büyüklüğünü saymaktan bildiğiniz biçimiyle kullanır. Bölüm 10 “eleman sayısı” kavramını kesin olarak tanımlar ve D1 Ayrık Matematik sayma sanatını bunun üzerine kurar.

## Binom teoremi

::: theorem thm:binomial-theorem (Binom teoremi)
$a$ ve $b$ gerçek sayılar olsun. Her $n \in \mathbb{N}$ için
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^k b^{n-k} . $$
:::

$n = 4$ için toplam $b^4 + 4ab^3 + 6a^2b^2 + 4a^3b + a^4$'tür; bu, kısmın başındaki açılımdır.

::: proof
$n$ üzerinde tümevarımla. $n = 0$ için iki taraf da 1'dir.

Formülün $n$ için doğru olduğunu varsayalım. Onu $a + b$ ile çarpın:
$$ (a + b)^{n+1} = \sum_{k=0}^{n} \binom{n}{k} a^{k+1} b^{n-k} + \sum_{k=0}^{n} \binom{n}{k} a^k b^{n+1-k} . $$
Birinci toplamda $j = k + 1$ yazın; toplam $\sum_{j=1}^{n+1} \binom{n}{j-1} a^j b^{n+1-j}$ olur. İkinci toplamda $k$ yerine $j$ yazın; toplam $\sum_{j=0}^{n} \binom{n}{j} a^j b^{n+1-j}$ olur. Şimdi aynı $a^j b^{n+1-j}$ kuvvetini taşıyan terimleri toplayın.

- $j = 0$ için yalnızca ikinci toplamın bir terimi vardır: $\binom{n}{0} b^{n+1} = \binom{n+1}{0} b^{n+1}$.
- $j = n + 1$ için yalnızca birinci toplamın bir terimi vardır: @lem:ind-choose-edge gereğince $\binom{n}{n} a^{n+1} = \binom{n+1}{n+1} a^{n+1}$.
- $1 \leq j \leq n$ için iki toplamın da bir terimi vardır ve Pascal kuralı gereğince öndeki sayı $\binom{n}{j-1} + \binom{n}{j} = \binom{n+1}{j}$'dir.

Demek ki $(a + b)^{n+1} = \sum_{j=0}^{n+1} \binom{n+1}{j} a^j b^{n+1-j}$; bu, $n + 1$ için formüldür.
:::

İspat, kısmın başındaki hesabın her $n$ için bir kez yapılmış hâlidir. Pascal kuralı oradadır, çünkü çarpımın her terimi bir payı $a$ ile üst satırın çarpımından, bir payı da $b$ ile üst satırın çarpımından alır.

::: corollary cor:ind-row-sums (Satır toplamları)
Her $n \in \mathbb{N}$ için $\sum_{k=0}^{n} \binom{n}{k} = 2^n$ ve her $n \geq 1$ için $\sum_{k=0}^{n} (-1)^k \binom{n}{k} = 0$.
:::

::: proof
Birinci toplam için @thm:binomial-theorem teoreminde $a = b = 1$, ikinci toplam için $a = -1$, $b = 1$ koyun; $n \geq 1$ için sol taraf $0^n = 0$'dır.
:::

Birinci toplam bir sayım da yapar: @prop:ind-choose-subsets gereğince $\{1, \dots, n\}$ kümesinin bütün alt kümelerinin sayısıdır; demek ki $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır. Bu, Bölüm 4'teki @prop:sets-power-set-size önermesidir, şimdi tümevarımla bir ispatıyla. İkinci toplam, en az bir elemanı olan bir kümenin çift sayıda elemanlı alt kümelerinin sayısının tek sayıda elemanlı alt kümelerinin sayısına eşit olduğunu söyler. Bunu 4. satırda kontrol edin: $1 + 6 + 1 = 4 + 4$.

## Üçgeni hesaplamak

Bir program üçgenin satırlarını tanımın yaptığı gibi, her satırı bir öncekinden hesaplar. İki uçtaki eleman 1'dir ve içteki her eleman Pascal kuralından gelir:

```go file=examples/F1/recursion/recursion.go region=pascal
row := []uint64{1} // row 0
for m := 1; m <= n; m++ {
    next := make([]uint64, m+1)
    next[0], next[m] = 1, 1 // C(m, 0) = C(m, m) = 1
    for k := 1; k < m; k++ {
        next[k] = row[k-1] + row[k] // Pascal's rule
    }
    row = next
}
return row
```

Program yalnızca toplama yapar ve @prop:ind-choose-factorial önermesindeki büyük faktöriyelleri hiç oluşturmaz. Elemanlar olabildiğince küçük kalır. 64 bitlik sözcüklerle 67. satıra kadarki satırlar sığar.

::: pitfall pit:ind-freshman-power
Binom teoremi, $2ab = 0$ olmadıkça $(a + b)^2 = a^2 + b^2$ eşitliğinin yanlış olduğunu ve $n \geq 2$ için $(a + b)^n = a^n + b^n$ eşitliğinin genelde yanlış olduğunu gösterir: $0 < k < n$ olan $\binom{n}{k} a^k b^{n-k}$ iç terimleri eksiktir. Örneğin $(1 + 1)^3 = 8$, ama $1^3 + 1^3 = 2$. Aynı hata $\sqrt{a + b} = \sqrt{a} + \sqrt{b}$ biçiminde de görülür; bu eşitlik $a = b = 1$ için bozulur. Bir toplamın kuvvetini gördüğünüzde onu binom teoremiyle açın.
:::

::: check chk:ind-binomial
1. @fig:pascal-triangle içindeki resimde 7. satırdan Pascal üçgeninin 8. satırını yazın.
2. $\binom{10}{3}$'ü faktöriyel formülüyle, $\binom{7}{9}$'u @lem:ind-choose-edge ile hesaplayın.
3. $(x + 2)^4$'ü açın.
4. 6 elemanlı bir kümenin 3 elemanlı kaç alt kümesi vardır? Toplam kaç alt kümesi vardır?
:::
