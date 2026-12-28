---
title: Tamsayılar üzerinde Smith biçimi
source: content/A3-groups/08-abelian-groups/03-fab-smith.md
source_hash: "1eaac167"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid algoritması (@thm:division-algorithm, @thm:bezout), $\gcd(12, 42)$ değerini kalanlı bölmeyi tekrarlayarak bulur. Algoritmayı $\begin{pmatrix} 12 & 42 \end{pmatrix}$ satırı üzerinde, sütun işlemleri olarak çalıştırırız. İkinci sütundan birinci sütunun 3 katını çıkarın, sonra birinci sütundan ikinci sütunun 2 katını çıkarın, sonra sütunların yerini değiştirin:
$$ \begin{pmatrix} 12 & 42 \end{pmatrix} \to \begin{pmatrix} 12 & 6 \end{pmatrix} \to \begin{pmatrix} 0 & 6 \end{pmatrix} \to \begin{pmatrix} 6 & 0 \end{pmatrix} . $$
Her adım, tam sayı elemanlı bir [[elementary-matrix|elemanter matris]] ile (@def:elementary-matrix) sağdan çarpmadır. Aynı adımları birim matrise uygularsak bunların çarpımını elde ederiz:
$$ Q = \begin{pmatrix} -3 & 7 \\ 1 & -2 \end{pmatrix}, \qquad \begin{pmatrix} 12 & 42 \end{pmatrix} Q = \begin{pmatrix} 6 & 0 \end{pmatrix}, \qquad \det Q = -1 . $$
$Q$'nun ilk sütunu Bézout özdeşliğini verir: $12 \cdot (-3) + 42 \cdot 1 = 6$. Bu kısım aynı algoritmayı bütün bir matris üzerinde, satırlara ve sütunlara aynı anda uygular.

## Tam sayılar üzerinde işlemler

Tam sayılardan oluşan bir matris üzerinde *tam sayı satır işlemi* şunlardan biridir:

1. iki satırın yerini değiştirmek;
2. bir satırı $-1$ ile çarpmak;
3. bir satıra, başka bir satırın tam sayı katını eklemek.

Tam sayı sütun işlemleri de aynı biçimde tanımlanır. Bir cisim üzerinde bir satırı sıfırdan farklı bir sayıya da bölebiliriz. $\mathbb{Z}$ üzerinde ise yalnızca $1$ ve $-1$ sayılarına bölebiliriz. $m \times n$ türünde bir $A$ matrisinin satırları üzerindeki her işlem, $m \times m$ boyutunda bir elemanter matris $E$ ile $EA$ çarpımıdır (@prop:row-operation-product). Sütunlar üzerindeki her işlem ise $AE$ çarpımıdır. $E$ matrisinin elemanları tam sayıdır ve determinantı $\pm 1$'dir. Bu matrisin tersi, işlemi geri alır ve aynı türdendir. Böylece bir tam sayı satır işlemleri dizisi $A$'yı soldan bir unimodüler $P$ matrisiyle, bir sütun işlemleri dizisi ise sağdan bir unimodüler $Q$ matrisiyle çarpar.

::: definition def:fab-smith-form (Smith biçimi)
Aşağıdaki koşulları sağlayan, tam sayılardan oluşan $m \times n$ türünde bir $D$ matrisine **Smith biçimi**nde (Smith form) denir: $i \neq j$ için $d_{ij} = 0$ olur, $r = \min(m, n)$ olmak üzere $d_1 = d_{11}, \dots, d_r = d_{rr}$ köşegen elemanları en az $0$'dır ve şu bölünebilirlik sağlanır:
$$ d_1 \mid d_2 \mid \dots \mid d_r . $$
:::

::: lean def:fab-smith-form
:::

Her tam sayı $0$'ı böldüğü ve $0$ yalnızca $0$'ı böldüğü için köşegenin sıfır elemanları en sona gelir. Örneğin $\operatorname{diag}(1, 2, 6, 0)$ Smith biçimindedir. $\operatorname{diag}(2, 3)$ değildir, çünkü $2$, $3$'ü bölmez.

::: theorem thm:fab-smith (Smith biçimi)
Tam sayılardan oluşan $m \times n$ türündeki her $A$ matrisi için, $D = PAQ$ Smith biçiminde olacak biçimde $m \times m$ boyutunda unimodüler bir $P$ ve $n \times n$ boyutunda unimodüler bir $Q$ vardır.
:::

::: proof
$m + n$ üzerinden tümevarım kullanırız. $A = 0$ ise yapılacak bir şey yoktur. Değilse aşağıdaki adımları tekrarlarız.

1. İki satırın ve iki sütunun yerini değiştirerek, mutlak değeri en küçük olan sıfırdan farklı bir elemanı $(1, 1)$ yerine getirin. Ona pivot $a = a_{11}$ deyin.
2. Her $i > 1$ için $a_{i1} = q a + s$ yazın, $|s| < |a|$ olsun (@thm:division-algorithm). $i$. satırdan 1. satırın $q$ katını çıkarın. Bu, $(i, 1)$ yerinde $s$ bırakır. $a_{1j}$ elemanları için aynısını sütunlarla yapın. Bir $s$ kalanı $0$ değilse 1. adıma dönün. Sıfırdan farklı bir elemanın en küçük mutlak değeri artık $|s| < |a|$'dır.
3. Şimdi $a$, ilk satırın ve ilk sütunun sıfırdan farklı tek elemanıdır. $a$, $i, j > 1$ için bir $a_{ij}$ elemanını bölmüyorsa $i$. satırı 1. satıra ekleyin ve 2. adıma dönün. $a_{1j}$ elemanı artık $a$'nın katı değildir, bu yüzden 2. adım $|a|$'dan küçük bir kalan bırakır ve 1. adıma döner.

1\. adıma her dönüş, sıfırdan farklı elemanların en küçük mutlak değerini düşürür ve bu değer pozitif bir tam sayıdır. Böylece sonlu sayıda adımdan sonra
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
biçiminde bir matrise ulaşırız. Burada $a$, daha küçük $A'$ matrisinin her elemanını böler. Tümevarım hipotezine göre $P' A' Q'$ Smith biçiminde olacak biçimde unimodüler $P'$ ve $Q'$ vardır. $a$'nın katlarının tam sayı bileşimi $a$'nın katıdır, bu yüzden $P' A' Q'$ matrisinin her elemanı hâlâ $a$'nın katıdır. $a < 0$ ise 1. satırı $-1$ ile çarpın. Sonuç Smith biçimindedir ve her adım bir tam sayı satır ya da sütun işlemiydi.
:::

İspat bir algoritmadır. Aşağıdaki biçimiyle $P$ ve $Q$ matrislerini de kaydeder. Her satır işlemini $m$ boyutlu bir birim matris kopyasına, her sütun işlemini $n$ boyutlu bir birim matris kopyasına uygular.

::: algorithm alg:fab-smith (Tam sayılar üzerinde Smith biçimi)
Girdi: tam sayılardan oluşan $m \times n$ türünde bir $A$ matrisi. Çıktı: unimodüler $P$ ve $Q$ ile $D = PAQ$ Smith biçimi.

1. $D = A$, $P = I_m$ ve $Q = I_n$ alın.
2. $k = 1, \dots, \min(m, n)$ için:
   | tekrarlayın: $k$. ve sonraki satırlarda ve sütunlarda mutlak değeri en küçük olan sıfırdan farklı bir elemanı seçin ve onu $(k, k)$ yerine getirin. Böyle bir eleman yoksa durun. $k$. sütunun ve $k$. satırın geri kalanını kalanlı bölmeyle temizleyin. Bir kalan $0$ değilse tekrarlayın. Sonraki bir eleman $d_{kk}$'nın katı değilse onun satırını $k$. satıra ekleyin ve tekrarlayın. Aksi hâlde döngüden çıkın.
   | $d_{kk} < 0$ ise $k$. satırı $-1$ ile çarpın.
3. $P$, $D$ ve $Q$'yu döndürün. $D$'nin satırları üzerindeki her işlem $P$'ye de, $D$'nin sütunları üzerindeki her işlem $Q$'ya da uygulanır.
:::

`smith` paketi elemanları `math/big` değerleri olarak saklar, bu yüzden sayılar taşamaz. Bir köşegen yeri için döngü aşağıdaki gibidir. `addRow` ve `addCol` yardımcıları, bir satırın ya da sütunun katını başka bir satıra ya da sütuna $D$'de ve $P$ ya da $Q$'da ekler.

```go file=examples/A3/smith/smith.go region=pivot
for {
    i, j := smallest(d, k)
    if i < 0 {
        return p, d, q // the rest of d is 0
    }
    d[k], d[i], p[k], p[i] = d[i], d[k], p[i], p[k]
    for _, m := range []Matrix{d, q} {
        for _, row := range m {
            row[k], row[j] = row[j], row[k]
        }
    }
    if !reduce(d, p, q, k) {
        continue // a remainder is smaller than the pivot
    }
    bad := -1
    for i := k + 1; i < len(d) && bad < 0; i++ {
        for j := k + 1; j < len(d[i]); j++ {
            if r.Rem(d[i][j], d[k][k]).Sign() != 0 {
                bad = i
                break
            }
        }
    }
    if bad < 0 {
        break // the pivot divides every entry below and right of it
    }
    addRow(d, p, k, bad, one)
}
```

## Çözülmüş bir örnek

$A$ şu matris olsun:
$$ A = \begin{pmatrix} 2 & 4 & 4 \\ -6 & 6 & 12 \\ 10 & -4 & -16 \end{pmatrix} . $$
@fig:fab-smith-steps adımları gösteriyor. $2$ pivotu, ilk satırın ve ilk sütunun her elemanını böler. (1) adımında 2. satıra 1. satırın 3 katını ekleriz, 3. satırdan 1. satırın 5 katını çıkarırız ve 2. ve 3. sütunlardan 1. sütunun 2 katını çıkarırız. Matrisin geri kalanı şudur:
$$ A' = \begin{pmatrix} 18 & 24 \\ -24 & -36 \end{pmatrix} , $$
ve bu matrisin her elemanı çifttir. $A'$ içinde mutlak değeri en küçük eleman $18$'dir ve $-24 = (-2) \cdot 18 + 12$ olduğundan ilk bölme bir kalan bırakır. (2) adımında 3. satıra 2. satırı eklemek daha hızlıdır ve $-6$ elemanını verir. (3) adımında 2. satıra 3. satırın 3 katını ekleriz, bu $(2, 2)$ yerini temizler, ve 2. ile 3. satırların yerini değiştiririz. (4) adımında 3. sütundan 2. sütunun 2 katını çıkarırız ve 2. ile 3. satırların işaretlerini değiştiririz. Sonuç şudur:
$$ D = \operatorname{diag}(2, 6, 12) , $$
ve $2 \mid 6 \mid 12$ sağlanır.

::: figure fig:fab-smith-steps {fig=a3-fab-smith-steps width=1.0}
$3 \times 3$ bir matrisin Smith biçimi. Her ok, birkaç tam sayı satır ve sütun işlemidir. Gölgeli hücreler köşegen dışındaki sıfırdan farklı elemanlardır. $\operatorname{diag}(2, 6, 12)$ köşegen biçimine dört adımda ulaşılır.
:::

## Smith biçimi tektir

$P$ ve $Q$ matrisleri algoritmanın seçimlerine bağlıdır, ama $D$ bağlı değildir. İspat, minörlerin en büyük ortak bölenlerini kullanır. $A$'nın bir *$k \times k$ minörü*, $A$'dan $k$ satır ve $k$ sütun tutarak elde ettiğimiz matrisin determinantıdır. Bütün $k \times k$ minörlerin en büyük ortak bölenine $\Delta_k(A)$ deyin. Hepsi $0$ ise $\Delta_k(A) = 0$ olsun.

::: proposition prop:fab-smith-minors (Minörlerden Smith biçimi)
$P$ ve $Q$ unimodüler olsun. O zaman her $k$ için $\Delta_k(PAQ) = \Delta_k(A)$ olur. $D = \operatorname{diag}(d_1, \dots, d_r)$, $A$'nın bir Smith biçimi ise şu eşitlikler sağlanır:
$$ d_1 d_2 \cdots d_k = \Delta_k(A) \qquad (1 \leq k \leq r) . $$
Dolayısıyla $A$'nın Smith biçimi tektir.
:::

::: proof
$PA$'nın her satırı, $A$'nın satırlarının bir tam sayı bileşimidir. $PA$'nın bir $k \times k$ minörünü alın ve satırlarının her birini böyle bir bileşim olarak yazın. Determinant her satırda doğrusaldır (@def:determinant), bu yüzden minör, satırları $A$'nın satırları olan ve seçilen $k$ sütuna indirgenen $k \times k$ matrislerin determinantlarının bir tam sayı bileşimidir. Bunların her biri ya $A$'nın bir $k \times k$ minörüdür, ya bir satır tekrar ediyorsa $0$'dır, ya da satırlar başka bir sırada geliyorsa işaret farkıyla $A$'nın bir minörüdür. Böylece $\Delta_k(A)$, $PA$'nın her $k \times k$ minörünü böler ve $\Delta_k(A) \mid \Delta_k(PA)$ olur. $A = P^{-1}(PA)$ ve $P^{-1}$ unimodüler olduğundan $\Delta_k(PA) \mid \Delta_k(A)$ da olur. İkisi de en az $0$'dır, bu yüzden eşittirler. Aynı argüman sütunlarla $\Delta_k(AQ) = \Delta_k(A)$ verir.

Smith biçimindeki $D$ için bir $k \times k$ minör, satırları ve sütunları aynı $i_1 < \dots < i_k$ indisleri olmadıkça $0$'dır. Aynı olduklarında ise $d_{i_1} \cdots d_{i_k}$ olur. Her $j$ için $d_j \mid d_{i_j}$ olduğundan böyle her çarpım, kendisi de bir minör olan $d_1 \cdots d_k$'nın katıdır. Böylece $\Delta_k(D) = d_1 \cdots d_k$ olur. $D$ ve $D'$, $A$'nın iki Smith biçimi ise her $k$ için $d_1 \cdots d_k = d'_1 \cdots d'_k$ olur. $k$ arttıkça, ya belli bir $k$'dan sonra iki çarpım da $0$'dır, ya da bölmeyle $d_k = d'_k$ olur. Her iki durumda da $D = D'$.
:::

Yukarıdaki örnekte $A$'nın elemanlarının $\gcd$ değeri $2$'dir, bu yüzden $d_1 = 2$. $2 \times 2$ minörlerin $\gcd$ değeri $12$'dir ve $\det A = -144$'tür. Böylece $d_2 = 12/2 = 6$ ve $d_3 = 144/12 = 12$ olur, bulduğumuz gibi. $\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ için minörler $d_1 = 2$ ve $d_1 d_2 = |16 - 24| = 8$ verir, yani Smith biçimi $P$ ve $Q$'yu hesaplamadan $\operatorname{diag}(2, 4)$ olur. Minörler iyi bir kontroldür ama büyük matrislerde yavaştır, çünkü çok sayıda minör vardır.

::: check chk:fab-smith
1. $\begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ matrisinin Smith biçimini satır ve sütun işlemleriyle bulun ve minörlerle karşılaştırın.
2. $1 \times 3$ boyutundaki $\begin{pmatrix} 6 & 10 & 15 \end{pmatrix}$ matrisinin Smith biçimini bulun.
3. Bir unimodüler matrisin Smith biçiminin neden birim matris olduğunu açıklayın.
:::
