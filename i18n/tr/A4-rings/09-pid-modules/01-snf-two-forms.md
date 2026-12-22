---
title: İki Smith biçimi, tek teorem
source: content/A4-rings/09-pid-modules/01-snf-two-forms.md
source_hash: "a81993e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltlerden iki indirgemeyi yan yana koyarak başlıyoruz. İlki $\mathbb{Q}[x]$ halkası üzerinde, ikincisi $\mathbb{Z}$ üzerinde.

::: example ex:snf-two-reductions (İki indirgeme)
1. $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ olsun. O zaman $\mathbb{Q}[x]$ üzerinde $xI - A = \begin{pmatrix} x - 2 & -1 \\ 0 & x - 2 \end{pmatrix}$ olur. Derecesi en küçük olan eleman $-1$'dir. Sütunların yerini değiştirin, 1. satırın $x - 2$ katını 2. satıra ekleyin, 1. sütunun $x - 2$ katını 2. sütuna ekleyin ve 1. satırın işaretini değiştirin:
$$ \begin{pmatrix} -1 & x - 2 \\ x - 2 & 0 \end{pmatrix} \to \begin{pmatrix} -1 & x - 2 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} -1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & (x - 2)^2 \end{pmatrix} . $$
2. $\mathbb{Z}$ üzerinde $B = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ olsun. Mutlak değeri en küçük olan eleman $4$'tür. Bölme $6 = 1 \cdot 4 + 2$ verir, bu yüzden 1. satırı 2. satırdan çıkarın. Kalan $2$, $4$'ten küçüktür, bu yüzden satırların yerini değiştirin. Sonra 1. satırın $2$ katını 2. satırdan çıkarın ve 1. sütunu 2. sütuna ekleyin:
$$ \begin{pmatrix} 4 & 6 \\ 2 & -2 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 4 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & -2 \\ 0 & 10 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & 10 \end{pmatrix} . $$
:::

@fig:snf-two-forms iki sonucu yan yana gösteriyor. İlk durumda $\mathbb{Q}[x]^2 / (xI - A)\mathbb{Q}[x]^2 \cong \mathbb{Q}[x]/((x - 2)^2)$ olur. Bu yüzden Bölüm 8'deki $V_A$ modülü devirlidir ve $A$, $(x - 2)^2$ polinomunun eşlik matrisine benzerdir. İkinci durumda $\mathbb{Z}^2 / B\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$ olur. Bu, mertebesi $20 = |\det B|$ olan bir gruptur. Bölüm 8 bunu @alg:modh-quotient-order ile bulmuştu.

::: figure fig:snf-two-forms {fig=a4-snf-two-forms width=0.9}
İki halkada tek bir indirgeme. Solda: $\mathbb{Q}[x]$ üzerindeki $xI - A$ matrisi ve onun Smith normal biçimi $\operatorname{diag}(1, (x - 2)^2)$. Sağda: $B$ tam sayı matrisi ve onun Smith normal biçimi $\operatorname{diag}(2, 10)$. Her matrisin altında, onun sunduğu modül vardır.
:::

İki hesap, halka hakkında aynı üç olguyu kullanır. Sıfır olmayan her elemanın bir büyüklüğü vardır: bir polinomun derecesi, bir tam sayının mutlak değeri. Bölme, daha küçük büyüklükte bir kalan bırakır. Bir de tersinir eleman, yani sıfır olmayan bir sabit ya da $\pm 1$, köşegen elemanlarını monik ya da pozitif yapmak için bölünerek atılabilir. Bunlar bir Öklid bölgesinin özellikleridir (@def:ufd-euclidean). Tablo karşılıkları gösteriyor.

| | $\mathbb{Z}$ | $F[x]$ |
| --- | --- | --- |
| $a \neq 0$ elemanının büyüklüğü | $\lvert a \rvert$ | $\deg a$ |
| tersinir elemanlar | $\pm 1$ | sıfır olmayan sabitler |
| seçilen ilişkili eleman | $a > 0$ | $a$ monik |
| indirgenemez elemanlar | $p$ asalları | indirgenemez polinomlar |
| bir modül | bir değişmeli grup | bir $T$ operatörlü $V$ uzayı |
| bir devirli modül | $\mathbb{Z}/(d)$ | $F[x]/(d)$, bir eşlik matrisi |
| sunum | üreteçler arasındaki bağıntılar | $xI - A$ |

Bu bölüm, teoremi her esas ideal bölgesi için bir kez ispatlar. Bir esas ideal bölgesinde kalanlı bölme olmak zorunda değildir: Bölüm 4'e göre $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$, Öklid bölgesi olmayan bir esas ideal bölgesidir. Onun yerine, her esas ideal bölgesinde geçerli olan Bézout özdeşliğini kullanırız (@prop:ufd-pid-bezout). Öklid bölgeleri $\mathbb{Z}$ ve $F[x]$ için bölmeli algoritma hesaplamanın hızlı yolu olarak kalır.

## Denk matrisler

Bu bölümde, aksini söylemediğimiz sürece $R$ bir esas ideal bölgesidir. Sonraki tanım her değişmeli halka üzerinde anlamlıdır.

::: definition def:snf-equivalent (Denk matrisler)
$R$ bir değişmeli halka olsun. $R$ üzerindeki iki $n \times k$ matrisi $A$ ve $B$, $R$ üzerinde tersinir bir $n \times n$ matrisi $P$ ve tersinir bir $k \times k$ matrisi $Q$ için $B = PAQ$ ise *denk* (equivalent) matrislerdir.
:::

::: lean def:snf-equivalent
:::

Denklik bir denklik bağıntısıdır, çünkü her boyuttaki tersinir matrisler bir grup oluşturur. @prop:modh-free-matrices gereğince $R$ üzerindeki bir kare matris ancak ve ancak determinantı $R$'nin tersinir bir elemanıysa tersinirdir. @prop:modh-change-presentation gereğince denk matrisler izomorf modülleri sunar. Karşıtı doğru değildir: $1 \times 1$ matrisi $(2)$ ve $2 \times 2$ matrisi $\operatorname{diag}(1, 2)$ ikisi de $\mathbb{Z}/2$'yi sunar ve farklı boyutlu matrisler hiçbir zaman denk değildir. @sec:snf-uniqueness modülün doğru değişmezini bulur.

$R$ üzerindeki bir matrisin satırları üzerindeki *elemanter işlemler* şunlardır:

1. iki satırın yerini değiştirmek;
2. bir satırı $R$'nin tersinir bir elemanıyla çarpmak;
3. bir $c \in R$ için, bir satırın $c$ katını başka bir satıra eklemek.

Bunların her biri, tersinir bir $E$ matrisi ile $EA$ çarpımıdır. Sütunlar üzerindeki elemanter işlemler ise $AE$ çarpımlarıdır. Dolayısıyla bir elemanter işlemler dizisi $A$'yı denk bir matrise götürür. Bir esas ideal bölgesi üzerinde bir adım daha gerekir ve bu adım aynı anda iki satır üzerinde çalışır. Bu, @sec:snf-smith içindeki Bézout adımıdır.

::: check chk:snf-two-forms
1. $A = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}$ için $xI - A$ matrisinin $\mathbb{Q}[x]$ üzerindeki Smith normal biçimini bulun. Hangi modülü sunar?
2. $\begin{pmatrix} 6 & 4 \\ 4 & 6 \end{pmatrix}$ matrisinin $\mathbb{Z}$ üzerindeki Smith normal biçimini ve sunduğu grubun mertebesini bulun.
3. $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$ matrislerinin $\mathbb{Z}$ üzerinde denk olduğunu gösterin. $\mathbb{Q}$ üzerinde ikisinin de birim matrise denk olduğunu, $\mathbb{Z}$ üzerinde ise hiçbirinin birim matrise denk olmadığını gösterin.
:::
