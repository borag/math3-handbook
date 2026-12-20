---
title: Smith normal biçimini elle bulmak
source: content/A6-modules/04-pid-modules-at-work/01-pidm-by-hand.md
source_hash: "95d931b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Araçlar

$R$ bir esas ideal bölgesi olsun. @thm:snf-smith gereğince $R$ üzerindeki her $n \times k$ türünden $A$ matrisi, Smith normal biçiminde bir $D = PAQ$ matrisine denktir. Burada $P$ ve $Q$ tersinirdir. $R$, $\mathbb{Z}$ ya da $F[x]$ olduğunda @alg:snf-smith algoritması $D$, $P$ ve $Q$ matrislerini bulur. $D$'nin köşegen elemanları $d_1 \mid d_2 \mid \dots$, $A$'nın sunduğu modülü verir:
$$ R^n / AR^k \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} , $$ {#eq:pidm-presented}
burada $r$, $D$'nin rankıdır. $d_i$ tersinir bir eleman olduğunda $R/(d_i)$ toplam terimi $0$'dır.

Bu kısım algoritmayı beş matris üzerinde elle çalıştırır. A4'teki elemanter işlemleri kullanırız. Bu işlemler, @def:snf-equivalent anlamında ilk matrise denk bir matris verir: iki satırın ya da iki sütunun yerini değiştirmek, bir satırın (ya da sütunun) katını başka bir satıra eklemek, bir satırı ya da bir sütunu tersinir bir elemanla çarpmak. $i$ numaralı satıra $R_i$, $j$ numaralı sütuna $C_j$ deriz. Böylece $R_2 - 4R_1$, “satır 2'den satır 1'in $4$ katını çıkarın” demektir. Satır işlemlerinin çarpımı, aynı sırayla $I_n$'ye uygulandığında $P$'yi verir. Sütun işlemlerinin çarpımı, $I_k$'ye uygulandığında $Q$'yu verir. İki listeyi ayrı tutun, çünkü satır işlemleri ve sütun işlemleri farklı taraflara etki eder.

Bir sonucu kontrol etmek için @prop:snf-minors kullanın. $\Delta_j(A)$, $A$'nın $j \times j$ minörlerinin bir en büyük ortak böleni olsun. O zaman $d_1 d_2 \cdots d_j \sim \Delta_j(A)$ olur. Yani $d_1 \sim \Delta_1$ ve $\Delta_{j-1} \neq 0$ olduğu sürece $d_j \sim \Delta_j / \Delta_{j-1}$ olur. @fig:pidm-opening, @ex:pidm-diag-246 içindeki matris üzerindeki ilk çalıştırmayı gösterir.


## Üç tam sayı matrisi

::: example ex:pidm-diag-246 (Smith biçiminde olmayan bir köşegen matris)
$A = \operatorname{diag}(2, 4, 6)$ matrisi köşegendir ama $4 \nmid 6$. İşlemleri şunlardır: $C_2 + C_3$, sonra $R_3 - R_2$, $R_2$ ile $R_3$'ün yer değiştirmesi, sonra $R_3 - 2R_2$, $C_3 - 3C_2$ ve işaret değişimi $-R_3$:
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 6 & 6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 4 & 0 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 6 \\ 0 & 0 & -12 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 12 \end{pmatrix} . $$
Satır işlemleri ve sütun işlemleri şunu verir:
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1 & 1 \\ 0 & -3 & 2 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & -3 \\ 0 & 1 & -2 \end{pmatrix}, \qquad PAQ = \operatorname{diag}(2, 2, 12) . $$
Minörler uyuşur: $\Delta_1 = 2$, $2 \times 2$ minörler $8$, $12$ ve $24$'tür ve en büyük ortak bölenleri $4 = 2 \cdot 2$'dir, $\Delta_3 = 48 = 2 \cdot 2 \cdot 12$. Böylece $\mathbb{Z}/2 \oplus \mathbb{Z}/4 \oplus \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12$.
:::

$C_2 + C_3$ işlemi $4$ ile $6$'yı tek bir sütuna getirir, böylece Öklid algoritması bunlar üzerinde çalışabilir. Elemanları, yer değiştirmeler ve işaret değişimleriyle bir bölen zincirine konamayan $\operatorname{diag}(2, 3)$ gibi bir köşegen matris her zaman böyle bir işlem ister, çünkü sıfırdan farklı başka hiçbir eleman bir köşegen elemanla aynı satırı ya da sütunu paylaşmaz.

::: example ex:pidm-unimodular-block (Bir elemanı tersinir olan matris)
$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{pmatrix}$ olsun. Köşedeki $1$ elemanı kendi satırını ve sütununu temizler: $R_2 - 4R_1$, $R_3 - 7R_1$, $C_2 - 2C_1$, $C_3 - 3C_1$. Geriye $\begin{pmatrix} -3 & -6 \\ -6 & -11 \end{pmatrix}$ bloğu kalır ve $R_3 - 2R_2$ onun ikinci satırını $(0, 1)$ yapar. $R_2$ ile $R_3$'ü, $C_2$ ile $C_3$'ü yer değiştirin, $R_3 + 6R_2$ ile temizleyin ve $R_3$'ün işaretini değiştirin:
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -3 & -6 \\ 0 & 0 & 1 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & -6 & -3 \end{pmatrix} \to \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 1 & -2 & 1 \\ -2 & 11 & -6 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -3 & -2 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} . $$
Burada $\det A = -3$ ve $\Delta_2 = 1$'dir, çünkü $1 \cdot 5 - 2 \cdot 4 = -3$ ve $5 \cdot 10 - 6 \cdot 8 = 2$ minörleri aralarında asaldır. Böylece $\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/3$ olur, bu da devirli bir gruptur.
:::

::: example ex:pidm-circulant (Bir dairesel matris)
$A = \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix}$ olsun. Satırları tek bir satırın devirli kaydırmalarıdır. En küçük eleman $2$'dir. Köşeye bir $2$ getirmek için $C_1$ ile $C_3$'ü yer değiştirin, $R_2 - 3R_1$, $R_3 - 2R_1$, $C_2 - 3C_1$, $C_3 - 2C_1$ ile temizleyin ve geriye kalan blok üzerinde çalışın:
$$ \begin{pmatrix} 2 & 0 & 0 \\ 0 & -14 & -10 \\ 0 & -10 & -2 \end{pmatrix} \xrightarrow{\text{yer değiştir } R_2, R_3;\ C_2, C_3} \begin{pmatrix} 2 & 0 & 0 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \xrightarrow{R_3 - 5R_2,\ C_3 - 5C_2,\ -R_2} \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 36 \end{pmatrix} , $$
$$ P = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 0 & -1 \\ 7 & 1 & -5 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -5 \\ 0 & 0 & 1 \\ 1 & -2 & 7 \end{pmatrix} . $$
Her eleman çifttir, bu yüzden $\Delta_1 = 2$'dir. $2 \times 2$ minörler $\pm 4$, $\pm 20$ ve $\pm 28$ değerlerini alır, en büyük ortak bölenleri $4$'tür ve $\det A = 144$'tür. Böylece $d_1 = 2$, $d_2 = 4/2 = 2$, $d_3 = 144/4 = 36$ olur ve $\mathbb{Z}^3 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/36$ bulunur.
:::

İşlemlerin sırası sabit değildir, bu yüzden $P$ ve $Q$ tek değildir. Dairesel matris üzerinde başka bir çalıştırma başka matrisler verir ama @prop:snf-minors gereğince aynı $D$'yi verir.

## İki polinom matrisi

$F[x]$ üzerinde bir elemanın büyüklüğü onun derecesidir ve tersinir elemanlar sıfırdan farklı sabitlerdir.

::: example ex:pidm-poly-crt (Aralarında asal iki çarpan)
$\mathbb{Q}[x]$ üzerinde $A = \begin{pmatrix} x & 0 \\ 0 & x - 1 \end{pmatrix}$ olsun. $C_1 + C_2$ işlemi ve ardından $R_1 - R_2$ işlemi tersinir bir eleman ortaya çıkarır, çünkü $x - (x - 1) = 1$:
$$ \begin{pmatrix} x & 0 \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ x - 1 & x - 1 \end{pmatrix} \to \begin{pmatrix} 1 & 1 - x \\ 0 & x(x - 1) \end{pmatrix} \to \begin{pmatrix} 1 & 0 \\ 0 & x(x - 1) \end{pmatrix} , $$
sonunda $R_2 - (x - 1)R_1$ ve $C_2 + (x - 1)C_1$ işlemleri uygulanır. Böylece $\mathbb{Q}[x]/(x) \oplus \mathbb{Q}[x]/(x - 1) \cong \mathbb{Q}[x]/(x(x - 1))$ olur. Bu, aralarında asal $x$ ve $x - 1$ polinomları için Çin kalan teoremidir ve işlemlerle bulunmuştur.
:::

::: example ex:pidm-poly-two (Ortak bir çarpan)
$\mathbb{Q}[x]$ üzerinde $A = \begin{pmatrix} x^2 & x \\ x & x^2 \end{pmatrix}$ olsun. Derecesi en küçük eleman $x$'tir. $C_1$ ile $C_2$'yi yer değiştirin, sonra $R_2 - xR_1$ ve $C_2 - xC_1$ ile temizleyin ve $R_2$'nin işaretini değiştirin:
$$ \begin{pmatrix} x & x^2 \\ x^2 & x \end{pmatrix} \to \begin{pmatrix} x & x^2 \\ 0 & x - x^3 \end{pmatrix} \to \begin{pmatrix} x & 0 \\ 0 & x^3 - x \end{pmatrix} . $$
Kontrol: $\Delta_1 = x$ ve $\Delta_2 = \det A = x^4 - x^2$, bu yüzden $d_2 = x^3 - x = x(x - 1)(x + 1)$.
:::

::: check chk:pidm-by-hand
1. $\operatorname{diag}(4, 6)$ matrisinin Smith normal biçimini ve $P$ ile $Q$ matrislerini bulun.
2. Minörleri kullanarak $\begin{pmatrix} 2 & 4 & 4 \\ 2 & 6 & 8 \end{pmatrix}$ matrisinin Smith normal biçimini bulun.
3. $\mathbb{Q}[x]$ üzerinde $\begin{pmatrix} x - 1 & 0 \\ 0 & (x - 1)^2 \end{pmatrix}$ matrisinin Smith normal biçimini bulun. Matris zaten Smith biçiminde mi?
:::
