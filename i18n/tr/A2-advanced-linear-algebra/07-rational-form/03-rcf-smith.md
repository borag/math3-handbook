---
title: F[x] üzerindeki matrisler ve Smith biçimi
source: content/A2-advanced-linear-algebra/07-rational-form/03-rcf-smith.md
source_hash: "bf3610a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$'nın değişmezleri, elemanları polinom olan $xI - A$ matrisinden gelir. Bu kısım, A1'in sayılardan oluşan matrisleri indirgemesi gibi, bu tür matrisleri satır ve sütun işlemleriyle indirger. Fark şudur: yalnızca sıfırdan farklı sabitlere, yani $0$ dereceli polinomlara bölebiliriz. Bu yüzden hedef birim matris değil, polinomlardan oluşan bir köşegen matristir.

## F[x] üzerinde elemanter işlemler

$M$, elemanları $F[x]$ içinde olan $m \times k$ türünde bir matris olsun. Satırları üzerindeki elemanter işlemler şunlardır:

1. iki satırın yerini değiştirmek;
2. bir satırı $F$ içindeki sıfırdan farklı bir $c$ sabitiyle çarpmak;
3. $F[x]$ içindeki bir $q$ polinomu için, bir satırın $q$ katını başka bir satıra eklemek.

Sütun işlemleri aynıdır, yalnızca sütunlar üzerinde yapılır. Her işlemin aynı türden bir tersi vardır: üçüncü işlem $-q$ ile geri alınır. Her işlem, $F[x]$ üzerinde bir elemanter matris ile çarpmadır: satırlar için soldan, sütunlar için sağdan. Sonlu sayıda elemanter işlem $M$'yi $N$'ye götürüyorsa iki matris [F[x] üzerinde denk]{.idx}tir ve bu $M \approx N$ ile yazılır. O zaman $N = PMQ$ olur, burada $P$ ve $Q$ elemanter matrislerin çarpımlarıdır ve $\det P$ ile $\det Q$ sıfırdan farklı sabitlerdir.

Bir satırı $x$ ile çarpmaya izin verilmez. Tersi $1/x$ ile çarpmak olurdu ve bu bir polinom değildir.

::: definition def:rcf-smith-form (Smith biçimi)
$F[x]$ üzerindeki $m \times k$ türünde bir matris şu biçimde köşegen bir matrisse
$$ \operatorname{diag}(d_1, d_2, \dots, d_r, 0, \dots, 0), $$
her $d_i$ monikse ve $d_1 \mid d_2 \mid \dots \mid d_r$ ise matrise **Smith biçimi**nde (Smith form) denir. Sondaki sıfırlar bulunmayabilir.
:::

::: lean def:rcf-smith-form
:::

Smith biçiminin var olduğunu ve tek olduğunu ispatlamak için işlemlerin bir değişmezine ihtiyacımız var. $1 \leq j \leq \min(m, k)$ için $D_j(M)$, $M$'nin bütün $j \times j$ minörlerinin monik EBOB'u olsun. Hepsi $0$ ise $D_j(M) = 0$ alınır.

::: lemma lem:rcf-minors (Minörlerin EBOB'ları) {lean="none: Mathlib has no gcd of the minors of a matrix over a polynomial ring, the determinantal divisors"}
$M \approx N$ ise her $j$ için $D_j(M) = D_j(N)$ olur.
:::

::: proof
Tek bir satır işlemini kontrol etmek yeterlidir; sütunlar için durum aynıdır. Bir yer değiştirme ya da bir sabitle çarpma, her $j \times j$ minörü en çok bir sabit çarpanla değiştirir. $N$, $M$'den $s$ satırının $q$ katının $t$ satırına eklenmesiyle elde edilsin. $N$'nin $t$ satırını kullanmayan ya da hem $s$ hem $t$ satırlarını kullanan bir $j \times j$ minörü, $M$'nin aynı minörüne eşittir. $t$ satırını kullanan ama $s$ satırını kullanmayan bir minör, bir satırdaki toplam kuralına (A1, @thm:det-unique) göre, $M$'nin minörü ile $M$'nin bir minörünün $q$ katının toplamına eşittir. Her durumda $N$'nin minörü, $M$'nin minörlerinin $F[x]$ üzerinde bir bileşimidir, bu yüzden $D_j(M)$, $D_j(N)$'yi böler. Ters işlem karşıtını verir ve ikisi de monik olduğundan eşitlik çıkar.
:::

::: theorem thm:rcf-smith-form (Smith biçimi) {lean="none: Mathlib has the Smith normal form of a submodule over a principal ideal domain, but not the Smith form of a matrix over F[x] with its entries from the minors"}
$F[x]$ üzerindeki her $M$ matrisi, Smith biçiminde olan tek bir matrise denktir. Bu matrisin köşegen elemanları şunlardır:
$$ d_1 = D_1(M), \qquad d_j = \frac{D_j(M)}{D_{j-1}(M)} \quad (j = 2, \dots, r), $$
burada $r$, $D_j(M) \neq 0$ olan en büyük $j$'dir.
:::

::: proof
Varlık. $M = 0$ ise yapılacak bir şey yoktur. Değilse, derecesi en küçük olan bir elemanı $(1, 1)$ yerine taşıyın ve ona pivot $a$ deyin. $1$. sütunun diğer her $b$ elemanını $a$ ile $b = qa + r$ biçiminde bölün; burada $\deg r < \deg a$'dır (@prop:minp-division). $b$'nin satırından $1$. satırın $q$ katını çıkarın, bu yerinde $r$ bırakır. $1$. satır için de aynısını sütun işlemleriyle yapın. Kalanlardan biri $0$ değilse, derecesi $a$'dan küçüktür ve onu pivot alıp yeniden başlarız. Bütün kalanlar $0$ ise, ilk satır ve ilk sütun $a$ dışında $0$'dır. $a$ diğer her elemanı bölüyorsa dururuz. Bölmüyorsa, $a$'nın bölmediği bir elemanın satırını $1$. satıra ekleyin ve yeniden başlayın: bölme, derecesi daha küçük bir kalan bırakır. Pivotun derecesi her yeniden başlayışta düştüğü için süreç durur. $a$'yı monik yapın ve işlemi $1$. satırı ve $1$. sütunu olmayan matris üzerinde tekrarlayın. Bu matrisin elemanları $a$'nın katlarıdır, bu yüzden sonraki her pivot $a$'nın bir katıdır.

Teklik. Smith biçiminde bir $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ matrisi için, sıfırdan farklı bir $j \times j$ minör, $d_i$'lerden $j$ tanesinin çarpımıdır. $d_1 \mid d_2 \mid \dots$ olduğundan bu tür her çarpım, onlardan biri olan $d_1 d_2 \cdots d_j$'nin katıdır. Böylece $j \leq r$ için $D_j = d_1 \cdots d_j$ ve $j > r$ için $D_j = 0$ olur. @lem:rcf-minors gereğince bu EBOB'lar $M$ için de aynıdır ve $d_j$'leri teoremdeki gibi verirler.
:::

Varlık ispatı bir algoritmadır. Yalnızca kalanlı bölmeyi kullanır, bu yüzden kesin hesap yapabildiğimiz her cisim üzerinde çalışır. `examples/A2/smith` içindeki `Smith` fonksiyonu onu $\mathbb{Q}$ üzerinde çalıştırır.

::: algorithm alg:rcf-smith (Smith biçimi)
1. $k$'den itibaren satır ve sütunlarda sıfırdan farklı bir eleman oldukça, $k = 1, 2, \dots$ için:
2. | derecesi en küçük, sıfırdan farklı bir elemanı $(k, k)$ yerine taşıyın
3. | $k$. sütunun ve $k$. satırın geri kalanını bu elemana bölün ve katları çıkarın
4. | bir kalan $0$ değilse 2. adıma gidin
5. | $(k, k)$ elemanı, $i, j > k$ olan bir $(i, j)$ elemanını bölmüyorsa $i$. satırı $k$. satıra ekleyin ve 2. adıma gidin
6. | $(k, k)$ elemanını monik yapın
7. köşegeni döndürün
:::

::: example ex:rcf-smith-two (2 × 2 bir Smith biçimi)
$\mathbb{Q}[x]$ üzerinde $M = \begin{bmatrix} x^2 & x + 1 \\ x - 1 & x^2 \end{bmatrix}$ olsun. Pivot, derecesi $1$ olan $x + 1$'dir. Sütunların yerini değiştirin. $x^2 = (x - 1)(x + 1) + 1$ olduğundan, $2$. satırdan $1$. satırın $x - 1$ katını, $2$. sütundan da $1$. sütunun $x - 1$ katını çıkarın:
$$ \begin{bmatrix} x + 1 & x^2 \\ x^2 & x - 1 \end{bmatrix} \approx \begin{bmatrix} x + 1 & 1 \\ 1 & x^2 - x^3 \end{bmatrix}. $$
Kalanlar $0$ dereceli $1$'dir, bu yüzden yeni pivot $1$ olur. Satırların yerini değiştirin, $2$. satırdan $1$. satırın $x + 1$ katını çıkarın ve $1$. satırı temizleyin:
$$ \begin{bmatrix} 1 & x^2 - x^3 \\ x + 1 & 1 \end{bmatrix} \approx \begin{bmatrix} 1 & 0 \\ 0 & x^4 - x^2 + 1 \end{bmatrix}. $$
Kontrol olarak $D_1 = 1$ ve $D_2 = \det M = x^4 - x^2 + 1$'dir. @fig:rcf-smith-steps dereceleri izler.
:::

::: figure fig:rcf-smith-steps {fig=a2-rcf-smith-steps width=1.0}
@ex:rcf-smith-two içindeki $M$'nin elemanlarının algoritma boyunca dereceleri. Çizgi, sıfır elemanı gösterir. Çerçeveli pivotun derecesi önce $1$, sonra $0$'dır. $(2, 2)$ elemanı $4 = \deg \det M$ derecesini alır.
:::

Daha büyük matrisler için $d_j = D_j / D_{j-1}$ formülü iyi bir kontroldür, küçük matrisler için de çoğu zaman en hızlı yöntemdir. @fig:rcf-smith-diagonal içindeki resim, bir Smith biçiminin şeklini EBOB'larıyla gösterir.

::: example ex:rcf-smith-jordan (xI - J matrisinin Smith biçimi)
$J = J_2(2) \oplus J_1(2)$ olsun. O zaman şu matrisi elde ederiz:
$$ xI - J = \begin{bmatrix} x - 2 & -1 & 0 \\ 0 & x - 2 & 0 \\ 0 & 0 & x - 2 \end{bmatrix}. $$
$-1$ elemanı $D_1 = 1$ verir. Her $2 \times 2$ minör $x - 2$'nin katıdır ve $1, 3$ satırları ile $2, 3$ sütunlarının minörü $-(x - 2)$'dir. Böylece $D_2 = x - 2$ olur. Son olarak $D_3 = (x - 2)^3$'tür. Smith biçimi $\operatorname{diag}(1, x - 2, (x - 2)^2)$'dir.
:::

::: figure fig:rcf-smith-diagonal {fig=a2-rcf-smith-diagonal width=0.8}
$d_1 = 1$, $d_2 = x$ ve $d_3 = x^2 (x + 1)$ olan, Smith biçiminde $3 \times 4$ türünde bir matris. Her ok bir bölünebilirliktir. Sağda minörlerin EBOB'ları, $D_j = d_1 \cdots d_j$, yer alır.
:::

::: pitfall pit:rcf-row-only (Satır işlemleri sütun işlemlerine ihtiyaç duyar)
Yalnızca satır işlemleriyle $M$ üçgen bir biçime (Hermite biçimi) ulaşır, ama genel olarak köşegen bir biçime ulaşmaz. $M = \begin{bmatrix} x & 1 \\ 0 & x \end{bmatrix}$ alın. Satır işlemlerinin oluşturduğu her satır $f \cdot (x, 1) + g \cdot (0, x)$ biçimindedir. Böyle bir satır $(a, 0)$ biçimini ancak $f = -gx$ olduğunda alır, o zaman da $a = -gx^2$ olur. Bir $(0, b)$ satırı $f = 0$ ister, yani $b$, $x$'in katıdır. Bu yüzden köşegen bir $\operatorname{diag}(a, b)$ biçiminin $\det$ değeri $x^2$ değil, $x^3$'ün katı olurdu. Sütun işlemleri de kullanılırsa Smith biçimi $\operatorname{diag}(1, x^2)$'dir.
:::

::: check chk:rcf-smith
$\mathbb{Q}[x]$ üzerinde $\begin{bmatrix} x & 0 \\ 0 & x + 1 \end{bmatrix}$ ve $\begin{bmatrix} x - 1 & 0 \\ 0 & x - 1 \end{bmatrix}$ matrislerinin Smith biçimini, minörlerin EBOB'larından bulun.
:::
