---
title: Tek renkli büyük kümeler
source: content/F13-proof-theory/06-indp-unprovable/06-indp-ramsey.md
source_hash: "2277e35d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu türden ilk ispatlanamayan ifade, Goodstein dizilerinden ve hidradan önce bulundu. J. Paris ve L. Harrington, sonlu kombinatoriğin $\mathsf{PA}$'nın ispatladığı bir teoremini aldı ve birkaç sözcüğünü değiştirdi [@paris1977]. Yeni ifade hâlâ doğrudur ve $\mathsf{PA}$ onu ispatlamaz. Bu kısım ifadenin ne olduğunu ve neden doğru olduğunu söyler.

## Ramsey teoremi

Altı kişi bir araya gelir. Bunların herhangi ikisi birbirini ya tanır ya da tanımaz. O zaman ya hepsi birbirini tanıyan üç kişi ya da hiçbir ikisi birbirini tanımayan üç kişi vardır. Bu, Ramsey'in bir teoreminin en küçük durumudur [@ramsey1930]. Genel durum için sözcüklere ihtiyacımız vardır. Bir $X$ kümesi için $[X]^k$, $X$'in tam olarak $k$ elemanlı bütün alt kümelerinin kümesi olsun. $[X]^k$'nin $c$ renkle bir *boyaması*, bir $f \colon [X]^k \to \{1, \dots, c\}$ fonksiyonudur. Bir $H \subseteq X$ kümesinin bütün $k$ elemanlı alt kümeleri aynı renkteyse $H$, $f$ için *homojendir*. Örnekte $X$ altı kişinin kümesi, $k = 2$ ve $c = 2$'dir.

F3, sonsuz bir kümeyle bir durumu ispatladı. Doğal sayıların ikilileri iki renkle boyanırsa sonsuz bir homojen küme vardır (@thm:club-ramsey). İspat bir ultrafiltre kullandı. Şimdi bütün $k$'lere ve bütün sonlu renk sayılarına ihtiyacımız vardır. Genel teoremin yeri, burada ihtiyacınız olmayan bir cilt olan F8'dir. Burada güvercin yuvası ilkesinden başka bir şey gerektirmeyen bir ispat veririz, çünkü daha sonra araçlarına bakmamız gerekecektir.

::: theorem thm:indp-ramsey (Sonsuz Ramsey teoremi) {lean="none: Mathlib has the infinite pigeonhole principle, but not the theorem of Ramsey"}
$k \ge 1$ ve $c \ge 1$ olsun, $X$ doğal sayıların sonsuz bir kümesi ve $f \colon [X]^k \to \{1, \dots, c\}$ olsun. O zaman $X$'in, $f$ için homojen olan sonsuz bir alt kümesi vardır.
:::

::: proof
$k$ üzerinde tümevarım kullanırız. $k = 1$ için $f$ fonksiyonu $X$'in elemanlarını boyar. $X$ sonsuz olduğundan ve yalnızca $c$ renk bulunduğundan sonsuz sayıda eleman aynı renktedir.

Teorem $k$ için geçerli olsun ve $f$, $[X]^{k + 1}$'in bir boyaması olsun. Planın iki adımı vardır: önce, bir kümenin rengi yalnızca en küçük elemanına bağlı olacak biçimde bir eleman dizisi seçeriz. Sonra $k = 1$ durumunu kullanırız.

*Adım 1.* $x_0 < x_1 < x_2 < \dots$ sayılarını, $c_0, c_1, c_2, \dots$ renklerini ve $X = X_0 \supseteq X_1 \supseteq X_2 \supseteq \dots$ sonsuz kümelerini şöyle seçeriz. $X_i$ verilmişse $x_i$ onun en küçük elemanı olsun ve $X_i \setminus \{x_i\}$'nin $k$ elemanlı $s$ alt kümelerini şöyle boyayın:
$$ f_i(s) = f(\{x_i\} \cup s) . $$
Tümevarım hipotezi gereğince $f_i$ için homojen olan sonsuz bir $X_{i + 1} \subseteq X_i \setminus \{x_i\}$ kümesi vardır. $c_i$, onun $k$ elemanlı alt kümelerinin rengi olsun.

*Adım 2.* $j > i$ için $x_j \in X_j \subseteq X_{i + 1}$ olur. Demek ki $s$, dizinin $k + 1$ sayısından oluşan bir küme ve $x_i$ onun en küçük elemanıysa $f(s) = c_i$'dir. Sonsuz sayıda $i$ yeri ve yalnızca $c$ renk vardır. Demek ki bütün $i \in I$ için ortak bir $c_i = d$ rengi olan sonsuz bir $I$ yerler kümesi vardır. $\{x_i : i \in I\}$ kümesi sonsuzdur ve $k + 1$ elemanlı bütün alt kümelerinin rengi $d$'dir.
:::

Teoremin sonlu bir biçimi vardır. Bütün $k$, $c$ ve $m$ için öyle bir $N$ sayısı vardır ki $\{1, \dots, N\}$'nin $k$ elemanlı alt kümelerinin $c$ renkle her boyamasının $m$ elemanlı homojen bir kümesi olur. $k = c = 2$ ve $m = 3$ için $N = 6$ sayısı yeter. Sonlu biçim bir aritmetik cümlesidir ve $\mathsf{PA}$ onu ispatlar. $N$ için, yüksekliği $k$'ye bağlı olan kuvvet kuleleri biçiminde açık sınırlar vardır ve tümevarımlar bunların doğru olduğunu gösterir [@graham1990].

## Görece büyük

Sonlu teoremde istenen $m$ büyüklüğü, boyama verilmeden önce sabitlenir. Paris ve Harrington, ne kadar büyük olması gerektiğini kümenin kendisine söyletir.

::: definition def:indp-relatively-large (Görece büyük küme) {lean="none: planned in math3-lean, one line in Finset"}
Doğal sayıların sonlu ve boş olmayan bir $H$ kümesi, en az, en küçük elemanının söylediği kadar elemanı varsa bir **görece büyük küme** (relatively large set) olur: $|H| \ge \min H$.
:::

$\{2, 17\}$ ve $\{3, 50, 1000\}$ kümeleri görece büyüktür, $\{4, 5, 6\}$ değildir. $\{1, \dots, 5\}$'in boş olmayan 31 alt kümesinden 24'ü görece büyüktür. Geç başlayan bir küme uzun olmak zorundadır. Doğal sayıların her sonsuz $H$ kümesinin görece büyük alt kümeleri vardır: ilk $\min H$ elemanını alın, bu sayı 0 ise ilk elemanını alın.

::: definition def:indp-paris-harrington (Paris-Harrington ilkesi) {lean="none: planned in math3-lean, a statement on Finset"}
$k, c \ge 1$ ve $n \le N$ olsun.
$$ [n, N] \to_* (m)^k_c $$ {#eq:indp-arrow}
yazımı, $\{n, n + 1, \dots, N\}$'nin $k$ elemanlı alt kümelerinin $c$ renkle her boyaması için, görece büyük olan ve en az $m$ elemanı bulunan homojen bir $H$ kümesi olduğu anlamına gelir. **Paris-Harrington ilkesi** (Paris-Harrington principle) şunu söyler: bütün $k, c \ge 1$ ve bütün $m$ ve $n$ için $[n, N] \to_* (m)^k_c$ olan bir $N$ sayısı vardır.
:::

$N$'nin bu özelliği varsa daha büyük her sayının da vardır: yalnızca $N$'ye kadarki sayılara bakarız. $k$'den az elemanı olan bir kümenin $k$ elemanlı alt kümesi yoktur ve böyle bir küme gülünç bir nedenle homojendir. Demek ki ilginç durum $m > k$'dir.

::: example ex:indp-small-intervals (İkililer, iki renk, üç eleman)
$k = c = 2$ ve $m = 3$ olsun.

*1'den başlayarak.* $1, \dots, 6$ sayılarından üç elemanlı homojen bir küme alın. En küçük elemanı en çok 4'tür. En çok 3 ise küme görece büyüktür. En küçük elemanı 4 olan tek üçlü $\{4, 5, 6\}$'dır ve bu görece büyük değildir. Ama her zaman en az iki homojen üçlü vardır. Bunu görmek için kenarları farklı renkte olan açıları sayın. Her noktada 5 ikili vardır, demek ki en çok $2 \cdot 3 = 6$ böyle açı, hepsinde birlikte en çok 36 açı vardır. Homojen olmayan bir üçlüde bunlardan tam olarak iki tane bulunur. Demek ki 20 üçlünün en çok 18'i homojen değildir. Öbür ikisinden biri $\{4, 5, 6\}$'dan farklıdır ve böylece $[1, 6] \to_* (3)^2_2$ olur. 5 sayısı yetmez: $1, \dots, 5$ ikililerinin 12 boyamasının homojen üçlüsü yoktur.

*2'den başlayarak.* $2, \dots, 7$ sayıları yine altı sayıdır ve her boyamanın homojen bir üçlüsü vardır. Ama üçlü $4, 5, 6, 7$ arasında olabilir ve o zaman çok kısadır. Bir program, en az üç elemanlı, görece büyük homojen bir kümesi olmayan 24 boyama bulur. $2, \dots, 8$ sayıları için hiç bulmaz, demek ki $[2, 8] \to_* (3)^2_2$.

*3'ten başlayarak.* $3, \dots, 9$ sayıları yetmez. Böyle bir kümesi olmayan 7230 boyama vardır.

@fig:indp-relatively-large ilk durum için bir boyama gösterir.
:::

::: figure fig:indp-relatively-large {fig=f13-indp-relatively-large width=0.75}
$1, \dots, 6$ ikililerinin, kalın ve ince çizgilerle çizilmiş, iki renkle bir boyaması. Köşeleri 2, 4 ve 6 olan üçgenin bütün kenarları kalındır. En küçük köşesi 2'dir ve üç köşesi vardır, demek ki görece büyüktür.
:::

$n$ başlangıcı önemlidir. Büyüdükçe üçlüler, sonra da 4, 5, 6 elemanlı kümeler çok kısa kalır ve daha büyük homojen kümeler gerekir. Demek ki $N$, $n$ ile birlikte ve sonlu Ramsey teoremindekinden daha hızlı büyümek zorundadır, çünkü istenen büyüklük biz ararken büyür.

## Neden doğrudur?

::: theorem thm:indp-paris-harrington-true (İlke doğrudur) {lean="none: it needs the infinite theorem of Ramsey, which Mathlib does not have"}
Bütün $k, c \ge 1$ ve bütün $m$ ve $n$ için $[n, N] \to_* (m)^k_c$ olan bir $N$ sayısı vardır.
:::

::: proof
$n$, $m$, $k$ ve $c$'yi sabitleyin. $\{n, \dots, N\}$'nin $k$ elemanlı alt kümelerinin $c$ renkle bir boyamasının, görece büyük olan ve en az $m$ elemanı bulunan hiçbir homojen kümesi yoksa bu boyamaya *kötü* deriz. Her $N \ge n$ için kötü bir boyama olduğunu varsayalım. Plan şudur: kötü boyamaları, $\{n, n + 1, \dots\}$'nin bütün $k$ elemanlı alt kümelerinin ortak bir boyaması olarak birbirine yapıştırırız, sonra @thm:indp-ramsey bir çelişki verir.

*Adım 1: kısıtlamalar.* $f$, $N$ için kötü bir boyama ve $n \le N' \le N$ olsun. O zaman $f$'nin $\{n, \dots, N'\}$'nin $k$ elemanlı alt kümelerine kısıtlaması da kötüdür, çünkü kısıtlamanın homojen bir kümesi $f$'nin de homojen bir kümesidir.

*Adım 2: zengin boyamalar.* $N$ için kötü bir $f$ boyamasına, her $M \ge N$ için, $\{n, \dots, N\}$'ye kısıtlaması $f$ olan, $M$ için kötü bir boyama varsa *zengin* deriz. İki şey gösteririz.

- $N = n$ için zengin bir boyama vardır. $n$ için yalnızca sonlu sayıda $f$ boyaması vardır. Bunların hiçbiri zengin olmasaydı her kötü $f$ için, $M_f$'ye kötü bir genişlemesi olmayan bir $M_f$ sayısı bulunurdu. O zaman 1. adım gereğince daha büyük hiçbir sayı için de kötü genişlemesi olmazdı. $M$ bu sayıların en büyüğü olsun. $M$ için kötü bir boyama vardır ve onun $n$'ye kısıtlaması bu $f$'lerden biridir. Bu bir çelişkidir.
- $N$ için her zengin $f$ boyaması, $N + 1$ için zengin bir boyamanın kısıtlamasıdır. $f$ boyamasının $N + 1$'e yalnızca sonlu sayıda genişlemesi vardır. Bunların hiçbiri zengin olmasaydı yine öyle bir $M > N$ sayısı bulunurdu ki bunların hiçbirinin $M$ için kötü bir genişlemesi olmazdı. Ama $f$ zengindir ve $M$ için kötü bir $h$ genişlemesi vardır. $h$'nin $N + 1$'e kısıtlaması $f$'yi genişletir ve $h$ de onu genişletir. Bu bir çelişkidir.

*Adım 3: limit.* 2. adım gereğince öyle $f_n, f_{n + 1}, f_{n + 2}, \dots$ zengin boyamaları vardır ki $f_N$, $N$ için bir boyamadır ve her biri kendisinden öncekini genişletir. Birlikte, $\{n, n + 1, n + 2, \dots\}$'nin bütün $k$ elemanlı alt kümelerinin bir $F$ boyamasını verirler ve $F$'nin her $N$'ye kısıtlaması kötüdür.

*Adım 4: bir çelişki.* @thm:indp-ramsey gereğince $F$ için homojen olan sonsuz bir $H$ kümesi vardır. $a = \min H$ olsun ve $H'$, $H$'nin ilk $\max(a, m, 1)$ elemanından oluşsun. O zaman $\min H' = a$ olur, demek ki $H'$ görece büyüktür ve en az $m$ elemanı vardır. $N = \max H'$ ile $H'$ kümesi $f_N$ için homojendir. Demek ki $f_N$ kötü değildir.
:::

2\. ve 3. adımlar König lemmasının argümanıdır. F2'nin @thm:psc-konig teoreminde ağaç ikili dizilerden oluşur. Burada ağacın düğümleri kötü boyamalardır, bir kısıtlama genişlemelerinin altında durur ve her düğümün sonlu sayıda ardılı vardır.

İspat bize $N$'nin ne kadar büyük olduğunu söylemez. Hiçbir $N$ olmadığını varsayar ve sonsuz bir nesne kurar. Araçlarından ikisi, bu biçimde, $\mathsf{PA}$'nın erişimi dışındadır. Sonsuz bir kümenin bir $F$ boyamasından söz eder ve Ramsey teoremini bütün $k$ için birden kullanır. Sonlu Ramsey teoremi için aynı ispat kullanılabilir ve orada sonsuz kümelerden kaçınılabilir. Burada da onlardan kaçınılabilir mi?

::: check chk:indp-ramsey

1. $\{1\}$, $\{2, 3\}$, $\{5, 6, 7, 8\}$ ve $\{0\}$ kümelerinden hangileri görece büyüktür?
2. $k = 1$, $c = 2$ ve $m = 1$ olsun. $[2, N] \to_* (1)^1_2$ olan en küçük $N$'yi bulun.
3. @thm:indp-ramsey teoreminin ispatının 1. adımında $X_{i + 1}$ kümesi $f_i$ için homojendir. Onu $f_0$ için homojen seçmek neden yetmez?
4. @thm:indp-paris-harrington-true teoreminin ispatı $H$'nin sonsuz olduğunu nerede kullanır?
:::
