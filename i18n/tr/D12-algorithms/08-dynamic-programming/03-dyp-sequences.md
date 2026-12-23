---
title: Alt diziler ve hizalamalar
source: content/D12-algorithms/08-dynamic-programming/03-dyp-sequences.md
source_hash: "286f3aec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Artan alt diziler

D1'in Bölüm 4'ünde, $a_1, \dots, a_n$ dizisinin bir en uzun artan alt dizisini $O(n \log n)$ adımda bulmak için kartlar destelere dağıtılmıştı (@alg:patience-sorting, @prop:patience-sorting). Burada önce sade dinamik programı veriyoruz, sonra aynı problem için daha iyi bir tablo olarak desteleri yeniden ele alıyoruz.

$\ell(j)$, $a_j$'de biten en uzun artan alt dizinin uzunluğu olsun. Böyle bir alt dizi ya yalnızca $a_j$ terimidir ya da $i < j$ ve $a_i < a_j$ olmak üzere bir $a_i$'de biten en uzun alt dizinin ardına $a_j$ eklenmesiyle elde edilir. Yani
$$
\ell(j) = 1 + \max\{\ell(i) : i < j,\ a_i < a_j\},
$$
burada boş kümenin maksimumu 0 alınır ve yanıt $\max_j \ell(j)$'dir. $j$ numaralı alt problemin $j - 1$ yayı vardır, bu yüzden @prop:dyp-memo-cost gereğince maliyet $O(n^2)$ olur. $3, 1, 4, 1, 5, 9, 2, 6, 5, 3$ için değerler $1, 1, 2, 1, 3, 4, 2, 4, 3, 3$'tür ve yanıt 4'tür, örneğin $1, 4, 5, 6$.

```go file=examples/D12/dynprog/sequences.go region=lis
l := make([]int, len(a)) // l[j] is the longest increasing subsequence that ends at a[j]
for j := range a {
    l[j] = 1
    for i := 0; i < j; i++ {
        if a[i] < a[j] {
            l[j] = max(l[j], l[i]+1)
        }
    }
    best = max(best, l[j])
}
```

::: algorithm alg:dyp-lis (Sonlar tablosuyla en uzun artan alt dizi)
Girdi: $a_1, \dots, a_n$ sayı dizisi.

1. $L = 0$ olsun
2. $j = 1, \dots, n$ için:
3. $\quad$ $1 \le k \le L$ ve $T[k] \ge a_j$ koşullarını sağlayan en küçük $k$'yi ikili aramayla bulun; böyle bir $k$ yoksa $k = L + 1$ olsun
4. $\quad$ $T[k] = a_j$ olsun ve eğer $k = L + 1$ ise $L = L + 1$ olsun
5. $L$'yi döndürün
:::

$T$ dizisi, @alg:patience-sorting algoritmasındaki destelerin üstündeki kartları tutar. Aşağıdaki önerme bunları bir dinamik programın tablosu olarak okur.

::: proposition prop:dyp-lis-patience (Üstteki kartlar en küçük sonlardır) {lean="none: this library has not stated patience sorting yet"}
@alg:dyp-lis algoritmasının $j$. adımından sonra, her $k \le L$ için $T[k]$ elemanı, $a_1, \dots, a_j$ içindeki $k$ uzunluğundaki artan alt dizilerin en küçük son terimidir ve $L + 1$ uzunluğunda artan alt dizi yoktur. Dolayısıyla $T[1] < T[2] < \dots < T[L]$ olur ve çıktı $L$, bir en uzun artan alt dizinin uzunluğudur.
:::

::: proof
$E_j(k)$, $a_1, \dots, a_j$ içindeki $k$ uzunluğundaki artan alt dizilerin en küçük son terimi olsun; böyle alt dizi yoksa $E_j(k) = \infty$ alınır. $E_j(k)$ değerleri $k$'ye göre kesin olarak artar: $k + 1$ uzunluğunda bir alt dizi $e$'de bitiyorsa, ilk $k$ terimi $e$'den küçük bir terimde biter.

$j$ üzerinde tümevarım kullanın; $j = 0$ için ispatlanacak bir şey yoktur. $a_1, \dots, a_j$ içindeki artan bir alt dizi ya $a_j$'yi içermez ya da $a_j$'de biter ve diğer terimleri $a_1, \dots, a_{j-1}$ içinde $a_j$'den küçük bir terimde biten bir alt dizi oluşturur. Bu yüzden $E_{j-1}(k-1) < a_j < E_{j-1}(k)$ ise ya da $k = 1$ ve $a_j < E_{j-1}(1)$ ise $E_j(k) = a_j$ olur, diğer bütün durumlarda $E_j(k) = E_{j-1}(k)$ olur. $E_{j-1}$ artan olduğu için değişebilecek tek $k$, $E_{j-1}(k) \ge a_j$ koşulunu sağlayan en küçük $k$'dir. Bu, 3. adımdaki $k$'dir ve 4. adım $T[k] = a_j$ yapar. $k = L + 1$ ise $a_j$, $L + 1$ uzunluğunda bir alt dizinin sonudur, bu yüzden $L$ bir artar.
:::

$\ell$ tablosunun her konum için bir elemanı vardır. $T$ tablosunun her uzunluk için bir elemanı vardır ve o uzunluk için yalnızca en iyi sonu tutar. Bu, aynı bilgiyi taşıyan daha küçük bir alt problem kümesidir ve $T$'nin sırası ikili aramaya izin verir. Böylece maliyet $O(n^2)$'den $O(n \log n)$'e düşer.

## En uzun ortak alt diziler

Bir $z$ dizisi, $x$'ten bazı terimler silinerek ve sıra korunarak elde ediliyorsa $x$'in bir *alt dizisi*dir. ALGEBRA ve LIBRARY kelimeleri için LBRA, ikisinin de alt dizisidir.

::: definition def:dyp-lcs (En uzun ortak alt dizi)
$x = x_1 \cdots x_m$ ve $y = y_1 \cdots y_n$ bir alfabe üzerinde iki kelime olsun. Hem $x$'in hem $y$'nin alt dizisi olan ve uzunluğu en büyük olan her kelimeye $x$ ile $y$'nin bir **en uzun ortak alt dizi**si (longest common subsequence) denir. Bu uzunluk $\operatorname{lcs}(x, y)$ ile gösterilir.
:::

::: lean def:dyp-lcs
:::

Alt problemler önek çiftleridir. $x_{\le i} = x_1 \cdots x_i$ ve $c(i, j) = \operatorname{lcs}(x_{\le i}, y_{\le j})$ olsun.

::: theorem thm:dyp-lcs (Ortak alt diziler için indirgeme bağıntısı)
Bütün $i, j \ge 0$ için $c(i, 0) = c(0, j) = 0$'dır. $i, j \ge 1$ için
$$
c(i, j) = \begin{cases} c(i - 1, j - 1) + 1 & \text{eğer } x_i = y_j, \\ \max\bigl(c(i - 1, j),\ c(i, j - 1)\bigr) & \text{eğer } x_i \ne y_j. \end{cases}
$$
:::

::: proof
Boş kelimenin yalnızca boş alt dizisi vardır, bu yüzden ilk satır geçerlidir. $i, j \ge 1$ olsun ve $z = z_1 \cdots z_k$, $x_{\le i}$ ile $y_{\le j}$'nin bir en uzun ortak alt dizisi olsun.

$x_i = y_j$ olsun. $z_k \ne x_i$ ise ya da $z$ boşsa $z x_i$ daha uzun bir ortak alt dizidir ve bu yanlıştır. Demek ki $z_k = x_i = y_j$ olur. $z_k$ terimini $x$'in $i$. konumundan ve $y$'nin $j$. konumundan alabiliriz, çünkü ikisi de son harflerdir. O zaman $z_1 \cdots z_{k-1}$, $x_{\le i-1}$ ile $y_{\le j-1}$'nin ortak alt dizisidir, yani $k - 1 \le c(i-1, j-1)$. Tersine, daha kısa öneklerin bir ortak alt dizisinin ardına $x_i$ eklemek, $x_{\le i}$ ile $y_{\le j}$'nin bir ortak alt dizisini verir. Böylece $c(i, j) = c(i-1, j-1) + 1$ olur.

$x_i \ne y_j$ olsun. $z$'nin son terimi hem $x_i$'yi hem $y_j$'yi kullanamaz. $x_i$'yi kullanmıyorsa $z$, $x_{\le i-1}$ ile $y_{\le j}$'nin ortak alt dizisidir. $y_j$'yi kullanmıyorsa $z$, $x_{\le i}$ ile $y_{\le j-1}$'nin ortak alt dizisidir. Böylece $k$, maksimumdan büyük değildir ve maksimum da $k$'den büyük değildir, çünkü daha kısa öneklerin bir ortak alt dizisi $x_{\le i}$ ile $y_{\le j}$'nin de ortak alt dizisidir.
:::

::: lean thm:dyp-lcs
:::

::: algorithm alg:dyp-lcs (En uzun ortak alt dizi)
Girdi: $x_1 \cdots x_m$ ve $y_1 \cdots y_n$ kelimeleri.

1. bütün $i$ ve $j$ için $c(i, 0) = 0$ ve $c(0, j) = 0$ olsun
2. $i = 1, \dots, m$ ve $j = 1, \dots, n$ için: $c(i, j)$'yi @thm:dyp-lcs ile hesaplayın
3. $i = m$, $j = n$ ve $z$ boş olsun; $i > 0$ ve $j > 0$ olduğu sürece:
4. $\quad$ eğer $x_i = y_j$ ise: $x_i$'yi $z$'nin önüne koyun ve $i = i - 1$, $j = j - 1$ olsun
5. $\quad$ değilse, eğer $c(i - 1, j) \ge c(i, j - 1)$ ise $i = i - 1$ olsun, değilse $j = j - 1$ olsun
6. $z$'yi döndürün
:::

Tablonun $(m+1)(n+1)$ elemanı vardır ve her biri en çok üç başka eleman kullanır, bu yüzden zaman ve bellek $O(mn)$'dir. Geri yürüyüş en çok $m + n$ adım sürer. @fig:dyp-lcs-table, ALGEBRA ve LIBRARY için tabloyu gösteriyor.

::: figure fig:dyp-lcs-table {fig=d12-dyp-lcs-table width=0.62}
ALGEBRA (satırlar) ve LIBRARY (sütunlar) öneklerinin $c(i, j)$ tablosu. Gölgeli hücreler köşeden geri yürüyüştür ve üzerindeki L, B, R, A eşleşmeleri, vurgu renginde, uzunluğu 4 olan bir en uzun ortak alt diziyi oluşturur.
:::

```go file=examples/D12/dynprog/sequences.go region=lcs
c := make([][]int, m+1) // c[i][j] is the length for the prefixes x[:i] and y[:j]
for i := range c {
    c[i] = make([]int, n+1)
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        if x[i-1] == y[j-1] {
            c[i][j] = c[i-1][j-1] + 1
        } else {
            c[i][j] = max(c[i-1][j], c[i][j-1])
        }
    }
}
```

Tablonun her satırı yalnızca üstündeki satırı kullanır. Bu yüzden iki satır, $\operatorname{lcs}(x, y)$ değerini $O(n)$ bellekle verir, ama geri yürüyüş için artık yürünecek bir tablo kalmaz. Hirschberg bunun etrafından dolaşmanın bir yolunu buldu [@hirschberg1975]. Orta satırı hem yukarıdan hem aşağıdan hesaplar, bir optimal yolun bu satırı nerede kestiğini bulur ve iki yarı üzerinde özyinelemeyle devam eder. Zaman $O(mn)$ kalır, bellek $O(m + n)$'ye düşer ve çıktı alt dizinin kendisidir (@exr:dyp-hirschberg).

## Düzenleme uzaklığı

Bir yazım denetleyicisi, kullanıcının yazdığı kelimeye yakın bir kelimeyi sözlükte arar. Yakınlığın bir ölçüsü, her biri bir harflik değişiklikleri sayar. Bir *ekleme* kelimeye bir harf koyar, bir *silme* bir harfi kaldırır, bir *değiştirme* ise bir harfin yerine başka bir harf koyar.

Değişiklikleri bir resimde saymak daha kolaydır. $x$'i $y$'nin üstüne harf harf yazın ve bazı yerlere boşluk simgesi $-$ koyun; öyle ki iki satır aynı uzunlukta olsun ve hiçbir sütunda iki boşluk bulunmasın. Buna $x$ ile $y$'nin bir **dizi hizalama**sı (sequence alignment) denir. $a \ne b$ olan bir $(a, b)$ sütunu bir değiştirmedir, bir $(a, -)$ sütunu bir silmedir ve bir $(-, b)$ sütunu bir eklemedir. Hizalamanın maliyeti, iki elemanı farklı olan sütunların sayısıdır.

::: definition def:dyp-edit-distance (Düzenleme uzaklığı)
$x$ ve $y$ kelimelerinin *düzenleme uzaklığı* $d(x, y)$, $x$ ile $y$'nin bir hizalamasının en küçük maliyetidir.
:::

::: lean def:dyp-edit-distance
:::

Maliyeti $k$ olan her hizalama, $x$'i $y$'ye çeviren $k$ değişiklikten oluşan bir liste verir. Wagner ve Fischer karşıtını gösterdi: $x$'i $y$'ye çeviren en az değişiklik sayısı, bir hizalamanın en küçük maliyetidir [@wagner1974]. Yani $d(x, y)$, $x$'i $y$'ye çeviren en az ekleme, silme ve değiştirme sayısıdır. Levenshtein bu uzaklığı, bu tür hataları düzelten kodlar için kullandı [@levenshtein1966]. Örneğin $d(\text{kitten}, \text{sitting}) = 3$: k yerine s, e yerine i koyun ve g ekleyin.

::: theorem thm:dyp-edit-distance (Düzenleme uzaklığı için indirgeme bağıntısı)
$d(i, j) = d(x_{\le i}, y_{\le j})$ olsun. O zaman $d(i, 0) = i$, $d(0, j) = j$ ve $i, j \ge 1$ için
$$
d(i, j) = \min\bigl(d(i - 1, j) + 1,\ d(i, j - 1) + 1,\ d(i - 1, j - 1) + [x_i \ne y_j]\bigr),
$$
burada $[x_i \ne y_j]$, harfler farklıysa 1, eşitse 0'dır.
:::

::: proof
$x_{\le i}$'nin boş kelimeyle bir hizalamasının $i$ tane $(a, -)$ sütunu vardır, bu yüzden $d(i, 0) = i$ olur ve aynı biçimde $d(0, j) = j$ olur. $i, j \ge 1$ olsun. $x_{\le i}$ ile $y_{\le j}$'nin bir hizalamasının son sütunu $(x_i, -)$, $(-, y_j)$ ya da $(x_i, y_j)$'dir. Bu sütun çıkarılınca geriye kalan, sırasıyla $x_{\le i-1}$ ile $y_{\le j}$'nin, $x_{\le i}$ ile $y_{\le j-1}$'nin ya da $x_{\le i-1}$ ile $y_{\le j-1}$'nin bir hizalamasıdır. Son sütunun maliyeti 1, 1 ya da $[x_i \ne y_j]$'dir. Yani bir optimal hizalamanın maliyeti en az minimum kadardır. Tersine, üç durumun her biri, daha küçük öneklerin bir optimal hizalamasıyla birlikte, $x_{\le i}$ ile $y_{\le j}$'nin o maliyette bir hizalamasını verir. Böylece $d(i, j)$ en çok minimum kadardır.
:::

::: lean thm:dyp-edit-distance
:::

::: algorithm alg:dyp-edit-distance (Düzenleme uzaklığı)
Girdi: $x_1 \cdots x_m$ ve $y_1 \cdots y_n$ kelimeleri.

1. $i = 0, \dots, m$ için $d(i, 0) = i$ ve $j = 0, \dots, n$ için $d(0, j) = j$ olsun
2. $i = 1, \dots, m$ ve $j = 1, \dots, n$ için: $d(i, j)$'yi @thm:dyp-edit-distance ile hesaplayın
3. $d(m, n)$'yi döndürün ve bir optimal hizalamayı bulmak için $(m, n)$'den minimumu veren bir terim üzerinden geri yürüyün
:::

```go file=examples/D12/dynprog/sequences.go region=edit-distance
d := make([][]int, m+1) // d[i][j] is the distance of x[:i] and y[:j]
for i := range d {
    d[i] = make([]int, n+1)
    d[i][0] = i
}
for j := 0; j <= n; j++ {
    d[0][j] = j
}
for i := 1; i <= m; i++ {
    for j := 1; j <= n; j++ {
        sub := 1
        if x[i-1] == y[j-1] {
            sub = 0
        }
        d[i][j] = min(d[i-1][j]+1, d[i][j-1]+1, d[i-1][j-1]+sub)
    }
}
```

Süre yine $O(mn)$'dir ve iki satır uzaklığı $O(n)$ bellekle verir. Optimal hizalama tek olmayabilir. @fig:dyp-alignment, LOGARITHM ve ALGORITHM için maliyeti 3 olan iki hizalamayı gösteriyor ve optimal olanların hepsi bu ikisidir.

::: figure fig:dyp-alignment {fig=d12-dyp-alignment width=0.8}
LOGARITHM ve ALGORITHM için iki optimal hizalama. Maliyeti 1 olan sütunlar vurgu rengindedir. Birincisi üç değiştirme kullanır. İkincisi bir ekleme, bir değiştirme ve bir silme kullanır. İkisinin de maliyeti 3'tür, bu yüzden $d = 3$.
:::

Düzenleme uzaklığı kelimeler üzerinde bir metriktir: yalnızca eşit kelimeler için 0'dır, simetriktir ve üçgen eşitsizliğini sağlar, çünkü iki değişiklik listesi birleştirilebilir. Biyolojide harfler DNA'nın bazları ya da bir proteinin amino asitleridir. Needleman ve Wunsch, iki proteinin hizalamasını her harf çifti için bir puan ve her boşluk için bir ceza vererek puanladı. En iyi puanı bu biçimde bir tabloyla buldular [@needleman1970].

::: check chk:dyp-sequences
1. $2, 7, 1, 8, 2, 8$ için $\ell(j)$ değerlerini ve her adımdan sonra $T$ tablosunu bulun.
2. $x = \text{ABCB}$ ve $y = \text{BACB}$ için $c(i, j)$ tablosunu ve bir en uzun ortak alt diziyi hesaplayın.
3. $d(\text{cat}, \text{act})$ değerini hesaplayın ve bir optimal hizalama verin.
:::
