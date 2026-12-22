---
title: Çözümler
source: content/D2-combinatorics/03-permutation-statistics/solutions.md
source_hash: "f16093c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pst-statistics
1. $[4]$ kümesinin 9 düzensiz sıralaması ve tek bir sabit noktası olan 8 permütasyonu vardır: noktanın 4 seçeneği çarpı öteki 3 elemanın 2 düzensiz sıralaması. İki sabit noktalı 6 permütasyon vardır, üç sabit noktalı hiç yoktur ve bir de birim permütasyon vardır. Bu yüzden polinom $q^4 + 6q^2 + 8q + 9$'dur.
2. $q(q + 1)(q + 2)(q + 3)$ çarpımının türevinin polinoma oranı $1/q + 1/(q + 1) + 1/(q + 2) + 1/(q + 3)$'tür. $q = 1$ noktasında bu, $1 + 1/2 + 1/3 + 1/4 = 25/12$ ortalamasını verir.
:::

::: answer chk:pst-inversions
1. $c_1 = 1$ (2'den sonra gelen 1), $c_2 = 2$ (4'ten sonra gelen 1 ve 3), $c_3 = c_4 = 0$. Yani $L(2413) = (1, 2, 0, 0)$ olur ve $(1, 3)$, $(2, 3)$, $(2, 4)$ inversiyonlarının sayısı $3 = 1 + 2$'dir.
2. Sırayla, kullanılmamış değerlerin küçükten sayınca beşincisini, birincisini, üçüncüsünü, birincisini ve birincisini alın: $w = 51423$ bulunur ve $4 + 0 + 2 = 6$ inversiyonu vardır.
3. $2413$, $(1 \; 2 \; 4 \; 3)$ devrinin kendisidir, bu yüzden $(-1)^{4 - 1} = -1$ olur ve $(-1)^{\operatorname{inv}(w)} = (-1)^3 = -1$.
:::

::: answer chk:pst-major-index
1. $\operatorname{Des}(41532) = \{1, 3, 4\}$, yani $\operatorname{des} = 3$ ve $\operatorname{maj} = 8$. İnversiyonlar 4'ten gelen 3 çift, 5'ten gelen 2 çift ve tek $(3, 2)$ çiftidir, yani $\operatorname{inv} = 6$.
2. $u = 2$ ile başlayın. $x = 4$ için blok $2$ ve $u = 24$ olur. $x = 3$ için son harf 4 daha büyüktür, blok $24$ olur ve taşıma $42$ verir, yani $u = 423$. $x = 1$ için son harf 3 daha büyüktür, bloklar $4$, $2$, $3$ olur ve $u = 4231$ bulunur. O zaman $\operatorname{inv}(4231) = 5$ ve $\operatorname{maj}(2431) = 2 + 3 = 5$ olur.
:::

::: answer chk:pst-eulerian
1. $A(5, 1) = 1$, $A(5, 2) = 2 \cdot 11 + 4 \cdot 1 = 26$, $A(5, 3) = 3 \cdot 11 + 3 \cdot 11 = 66$ ve simetriden satır $1, 26, 66, 26, 1$ olur; toplamı $120$'dir.
2. $2^3 = 8$ ve $1 \cdot \binom{2}{3} + 4 \cdot \binom{3}{3} + 1 \cdot \binom{4}{3} = 0 + 4 + 4 = 8$.
:::

::: answer chk:pst-fundamental-bijection
1. $w = 2431$, $1 \to 2 \to 4 \to 1$ yapar ve 3'ü sabit bırakır. Standart biçim $(3)(4 \; 1 \; 2)$'dir, yani $\hat{w} = 3412$. Bu kelimenin 3 ve 4 olmak üzere 2 rekoru vardır ve $\operatorname{cyc}(w) = 2$'dir. Kelimenin 1 inişi vardır ve $w$'nin $w_4 = 1 < 4$ olan tek bir eksikliği, $4$ vardır.
2. $21534$ kelimesini 2 ve 5 rekorlarından önce kesin: $(2 \; 1)(5 \; 3 \; 4)$. Böylece $w$, $1 \to 2 \to 1$ ve $3 \to 4 \to 5 \to 3$ yapar ve $w = 21453$ olur.
:::

::: answer chk:pst-patterns
1. Evet: $4, 5, 3$ elemanları $231$ biçimindedir. Hayır: artan çiftler $4 < 5$, $1 < 5$, $1 < 3$ ve $1 < 2$'dir ve hiçbirinin ikinci elemanından sonra daha büyük bir eleman gelmez.
2. $4213$ için: 4, 2, 1'i yığına koyun; 3 gelince 1'i ve 2'yi çıkarın, 3'ü koyun; sonra 3'ü ve 4'ü çıkarın. Çıktı $1234$'tür, yani $4213$ yığınla sıralanabilirdir. $2341$ için: 3 gelince 2'yi, 4 gelince 3'ü çıkarın; sonra 1, 4'ün üstüne konur ve ikisi de çıkarılır. Çıktı $2314$'tür, yani $2341$ yığınla sıralanabilir değildir. Bu permütasyon $231$'i $2, 3, 1$ olarak içerir.
:::

## Alıştırmalar

::: solution exr:pst-small-stats
| $w$ | $\operatorname{inv}$ | $\operatorname{des}$ | $\operatorname{maj}$ | $\operatorname{exc}$ | $\operatorname{cyc}$ | $\operatorname{rec}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $31524$ | 4 | 2 | 4 | 2 | 1 | 2 |
| $2413$ | 3 | 1 | 2 | 2 | 1 | 2 |
| $54321$ | 10 | 4 | 10 | 2 | 3 | 1 |

Örneğin $31524$ permütasyonunun inişleri 1 ve 3'tür, aşımları 1 ve 3'tür, tek devri $(1 \; 3 \; 5 \; 4 \; 2)$'dir ve rekorları 3 ve 5'tir.
:::

::: solution exr:pst-lehmer-codes
1. $L(3412) = (2, 2, 0, 0)$ ve $L(54321) = (4, 3, 2, 1, 0)$.
2. $(1, 2, 0, 0)$ kodu, $1 + 2 = 3$ inversiyonu olan $2413$ permütasyonunu verir. $(3, 1, 1, 0, 0)$ kodu, $3 + 1 + 1 = 5$ inversiyonu olan $42315$ permütasyonunu verir.
:::

::: solution exr:pst-eulerian-five
1. @chk:pst-eulerian cevabındaki gibi satır $1, 26, 66, 26, 1$'dir ve $1 + 26 + 66 + 26 + 1 = 120 = 5!$ olur.
2. Tek iniş $k$ yerinde olsun ve $S = \{w_1, \dots, w_k\}$ olsun. İki parça da artandır, yani $w$ önce $S$'yi artan sırada, sonra geri kalanı artan sırada dizer. Tersine, $\emptyset \ne S \ne [n]$ olan her $S$ kümesi böyle bir kelime verir ve $k$, $S$'nin büyüklüğü olmak üzere $S = [k]$ olmadıkça bu kelimenin bir inişi vardır. Böyle $2^n - 2$ küme vardır ve bunların $n - 1$ tanesi $[k]$ biçimindedir. Bu yüzden $A(n, 2) = 2^n - 2 - (n - 1) = 2^n - n - 1$.
:::

::: solution exr:pst-distributions
$S_5$ üzerinde $\operatorname{inv}$ ve $\operatorname{maj}$ istatistiklerinin ikisi de $1, 4, 9, 15, 20, 22, 20, 15, 9, 4, 1$ dizisini verir. Bunlar $(1 + q)(1 + q + q^2)(1 + q + q^2 + q^3)(1 + \dots + q^4)$ çarpımının katsayılarıdır. $S_6$ üzerinde ikisi de $1, 5, 14, 29, 49, 71, 90, 101, 101, 90, 71, 49, 29, 14, 5, 1$ dizisini verir. $\operatorname{des}$ istatistiği $S_5$ üzerinde $1, 26, 66, 26, 1$ ve $S_6$ üzerinde $1, 57, 302, 302, 57, 1$ dizisini verir. Bunlar Euleryen üçgenin 5 ve 6 numaralı satırlarıdır.
:::

::: solution exr:pst-inverse-inversions
$(i, j)$, $w$'nin bir inversiyonu olsun, yani $i < j$ ve $w_i > w_j$. $a = w_j$ ve $b = w_i$ alın. O zaman $a < b$ ve $w^{-1}(a) = j > i = w^{-1}(b)$, yani $(a, b)$, $w^{-1}$'in bir inversiyonudur. $w^{-1}$ için aynı akıl yürütmeyle, $(i, j) \mapsto (w_j, w_i)$ dönüşümünün tersi $(a, b) \mapsto (w^{-1}(b), w^{-1}(a))$'dir. Bu yüzden $\operatorname{inv}(w^{-1}) = \operatorname{inv}(w)$ olur. $w^{-1}$'in grafiği, $w$'nin grafiğinin köşegene göre yansımasıdır ve soldan sağa inen bir doğru parçası yansımadan sonra da iner.
:::

::: solution exr:pst-average-inversions
1. $i < j$ yerlerini sabitleyin. $i$ ve $j$ yerlerindeki değerlerin yer değiştirmesi, $S_n$'nin $w_i > w_j$ olan $w$'leri $w_i < w_j$ olanlara götüren bir eşlemesidir. Bu yüzden $(i, j)$ tam olarak $n!/2$ permütasyonun inversiyonudur. $\binom{n}{2}$ çift üzerinden toplayın: $\operatorname{inv}(w)$'nin toplamı $\binom{n}{2} n!/2$'dir ve ortalama $n (n - 1)/4$'tür.
2. Bir çarpımın türevinin çarpıma oranı, $f_i'/f_i$ oranlarının toplamıdır. $f_i = 1 + q + \dots + q^{i-1}$ için $q = 1$ noktasında $f_i'(1)/f_i(1) = (0 + 1 + \dots + (i - 1))/i = (i - 1)/2$. $i = 1, \dots, n$ üzerindeki toplam $n (n - 1)/4$'tür.
:::

::: solution exr:pst-sign-sum
$n \ge 2$ için @eq:pst-inversion-gf çarpımında $1 + q$ çarpanı vardır ve bu çarpan $q = -1$'de 0'dır. Bu yüzden $\sum_{w \in S_n} (-1)^{\operatorname{inv}(w)} = 0$: çift permütasyonlarla tek permütasyonların sayısı eşittir, her biri $n!/2$ tanedir. @eq:pst-macmahon gereğince $\operatorname{maj}$ istatistiğinin polinomu aynı çarpımdır, bu yüzden aynı sonuç majör indeksin paritesi için de geçerlidir.
:::

::: solution exr:pst-des-gf
@eq:pst-eulerian-rec bağıntısını $x^k$ ile çarpın ve $k$ üzerinden toplayın. İlk terim $\sum_k k \, A(n - 1, k) x^k = x A_{n-1}'(x)$ verir. İkincisinde $j = k - 1$ alın: $\sum_j (n - j) A(n - 1, j) x^{j+1} = n x A_{n-1}(x) - x^2 A_{n-1}'(x)$. Toplam $n x A_{n-1}(x) + x (1 - x) A_{n-1}'(x)$ olur. Adımlar geriye doğru da okunabilir, çünkü polinomları katsayıları belirler. $n = 4$ için: $4x (x + 4x^2 + x^3) = 4x^2 + 16x^3 + 4x^4$ ve $x (1 - x)(1 + 8x + 3x^2) = x + 7x^2 - 5x^3 - 3x^4$ olur; toplamları $A_4(x) = x + 11x^2 + 11x^3 + x^4$'tür.
:::

::: solution exr:pst-squares
1. $A_2(x) = x + x^2$ ve $A_3(x) = x + 4x^2 + x^3$ ile $\sum_m m^2 x^m = (x + x^2)/(1 - x)^3$ ve $\sum_m m^3 x^m = (x + 4x^2 + x^3)/(1 - x)^4$. @prop:gf-negative-powers gereğince $1/(1 - x)^4 = \sum_j \binom{j + 3}{3} x^j$, yani $x^3$'ün katsayısı $\binom{5}{3} + 4 \binom{4}{3} + \binom{3}{3} = 10 + 16 + 1 = 27 = 3^3$.
2. $1/(1 - x)$ ile çarpmak bir seriyi kısmi toplamlarının serisine dönüştürür. Bu yüzden $\sum_m \bigl(\sum_{k \le m} k^2\bigr) x^m = (x + x^2)/(1 - x)^4$. $x^m$'nin katsayısı $\binom{m + 2}{3} + \binom{m + 1}{3}$'tür. $m = 3$ için: $10 + 4 = 14 = 1 + 4 + 9$.
:::

::: solution exr:pst-avoiders-four
1. $1234$, $2134$, $2314$, $2341$, $3124$, $3214$, $3241$, $3412$, $3421$, $4123$, $4213$, $4231$, $4312$, $4321$.
2. $L = 3$ ve $R = 12$ olmak üzere $3412 = L \, 4 \, R$ olur. $L$ standartlaştırılınca $1$ olur ve yolu $UD$'dir. $L' = 1$ olmak üzere $R = 12 = L' \, 2$, yani $D(R) = U \, UD \, D$. Bu yüzden $D(3412) = U \, UD \, D \, UUDD = UUDDUUDD$.
:::

::: hint exr:pst-last-letter
@thm:pst-foata gereğince $F$, $S_n$'nin son harfi koruyan bir eşlemesidir. Bu yüzden $w_n = k$ olan $w$'lerin kümesine kısıtlaması da bir eşlemedir ve $\operatorname{maj}$'ı $\operatorname{inv}$'e götürür. $k = n$ için son yer iniş vermez ve inversiyon eklemez. Bu yüzden iki polinom da $(1)(1 + q) \cdots (1 + q + \dots + q^{n-2})$'dir. Genel $k$ için son harf, önündeki daha büyük harflerle $n - k$ inversiyon ekler ve bu, aynı çarpımın $q^{n-k}$ ile çarpımını verir.
:::

::: hint exr:pst-foata-inverse
1. $F^{-1}(2143) = 2413$ ve $\operatorname{maj} = 2 = \operatorname{inv}(2143)$ olur. $F^{-1}(534126) = 315426$ ve $\operatorname{maj} = 8$ olur; bu, @fig:pst-foata içindeki resmin örneğidir.
2. Birinci durumda ileri bir adımdan sonra her blok, $x$'ten büyük harfiyle başlar ve $x$'ten küçük harflerle devam eder. Bu yüzden $x$'ten büyük harflerin önünden kesmek aynı blokları bulur. İkinci durum, taraflar yer değiştirmiş olarak aynıdır.
:::

::: hint exr:pst-worpitzky-induction
Özdeşliği, iki binom katsayısını da $(x + k - 1) \cdots (x + k - n + 1)/n!$ çarpanıyla yazarak kontrol edin. Sonra $n - 1$ için @eq:pst-worpitzky eşitliğini $x$ ile çarpın ve özdeşliği her terime uygulayın. $\binom{x + k - 1}{n}$'nin katsayısı, $k$ için birinci terimden ve $k - 1$ için ikinci terimden gelen $k \, A(n - 1, k) + (n - k + 1) \, A(n - 1, k - 1)$ olur. @eq:pst-eulerian-rec gereğince bu, $A(n, k)$'dir.
:::

::: hint exr:pst-k-excedances
Her $w \in S_n$ tek bir $v \in S_{n-1}$'den gelir: $n$'yi devrinden çıkarın. $n$'yi sabit nokta olarak ekleyin: $\operatorname{exc}$ aynı kalır. $n$'yi $i$'den sonra ekleyin, yani $i \to n \to v(i)$: $i$ yeri bir aşım olur ve $n$ aşım değildir. $i$, $v$'nin bir aşımıysa $\operatorname{exc}$ aynı kalır, değilse 1 artar. Bu yüzden $k - 1$ aşımlı $w$'ler, $k - 1$ aşımlı $v$'lerden $1 + (k - 1) = k$ yolla, $k - 2$ aşımlı $v$'lerden $(n - 1) - (k - 2) = n - k + 1$ yolla gelir.
:::

::: hint exr:pst-maj-q-binomial
1. Kelimeleri son harflerine göre ayırın. Sondaki 1 inversiyon eklemez, sondaki 0 ise önündeki $k$ tane 1'in her biri için bir inversiyon ekler. Bu yüzden $G(n, k)$ polinomu $G(n, k) = G(n - 1, k - 1) + q^k \, G(n - 1, k)$ bağıntısını sağlar. Çarpımların oranının, $k = 0$ ve $k = n$ için aynı değerleri alarak aynı bağıntıyı sağladığını gösterin.
2. @exr:pst-foata-words alıştırmasındaki, kelimenin harflerini koruyan eşlemeyi kullanın.
:::

::: hint exr:pst-foata-words
@thm:pst-foata ispatını izleyin. $u$'nun son harfi $x$'ten büyükse $i - 1$ yerinde bir iniş vardır. Her blok, en çok $x$ olan harflerden oluşan bir dizi ve onu izleyen, $x$'ten büyük tek bir harftir ve her (büyük harf, en çok $x$ olan harf) çifti bir inversiyondur. $x$'e eşit harfler $x$ ile inversiyon eklemez. Aksi hâlde iniş yoktur ve ispattaki aynı sayım $\operatorname{inv}$'in aynı kaldığını gösterir. $1122$ için: $1122$, $1212$, $1221$, $2112$, $2121$, $2211$ kelimelerinin $\operatorname{inv}$ değerleri $0, 1, 2, 2, 3, 4$ ve $\operatorname{maj}$ değerleri $0, 2, 3, 1, 4, 2$'dir.
:::

::: hint exr:pst-avoid-1342
1. Sayılar $1, 2, 6, 23, 103, 512, 2740, 15485$'tir.
2. $1342$'nin $1, 4, 2$ elemanları $132$ örüntüsünü oluşturur. Bu yüzden $1342$'yi içeren bir permütasyon $132$'yi de içerir.
3. Oranlar $2, 3, 3.83, 4.48, 4.97, 5.35, 5.65$'tir. Oranlar büyür ama yavaş büyür ve $n = 8$'de hâlâ 8'den uzaktır.
:::

::: hint exr:pst-simion-schmidt
$123$'ten kaçınan bir permütasyonda soldan sağa minimum olmayan elemanlar azalır: bunlardan artan sırada olan ikisi, ilkinden önceki son soldan sağa minimumla birlikte $123$ oluştururdu. Bu yüzden bu elemanları değerlerinin kümesi belirler. $132$'den kaçınan bir permütasyonda soldan sağa minimum olmayan her eleman, kendinden önceki son soldan sağa minimumdan büyük olan, kullanılmamış en küçük değerdir. Eşleme için minimumları koruyun ve öteki yerleri ikinci kuralla yeniden doldurun.
:::
