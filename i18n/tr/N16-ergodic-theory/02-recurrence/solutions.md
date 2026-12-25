---
title: "Çözümler"
source: content/N16-ergodic-theory/02-recurrence/solutions.md
source_hash: "af0dcd2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:prc-opening
1. $2$ modülünde matris $A = \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$'dir ve $A^2 = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$, $A^3 = I$'dır. Periyot $3$'tür.
2. Her piksel, daha önce rengi aynı olan bir yerde bulunduğunda resim geri gelmiştir. Piksellerin kendi yerlerinde olması gerekmez. Tek renkli bir resim bir adım sonra geri gelir.
:::

::: answer chk:prc-poincare
1. $N\mu(B) \le 1$ adımında. $\mu(X) = \infty$ ise ölçüleri eşit olan ayrık kümeler hiçbir sınır vermez.
2. Her nokta her $n \ge 1$ anında geri dönmüştür ve $B = \emptyset$'dir.
3. Böyle bir nokta yoktur. $T^n x$ noktası, ancak ve ancak $x$'in $n + 1$ numaralı ikili basamağı $0$ ise $[0, \frac12)$'dedir. $x \in [0, \frac12)$'nin yörüngesi hiçbir zaman geri dönmeseydi $x$'in basamakları $0, 1, 1, 1, \dots$ olurdu. O zaman $x = \frac12$ olurdu ve bu, kümede değildir.
:::

::: answer chk:prc-return
1. $T^4$ birim dönüşümdür ve $n = 1, 2, 3$ için $A$, $T^{-n}A$'dan ayrıktır. Demek ki $A$ üzerinde $r_A = 4$'tür ve integral $4 \cdot \frac18 = \frac12$'dir. $A$'ya herhangi bir anda giren noktalar, dört $[\frac j4, \frac j4 + \frac18)$ aralığının noktalarıdır ve ölçüleri $\frac12$'dir.
2. $00$ için $e_0 = 1 + \frac12 e_1 + \frac12 e_0$ ve $e_1 = 1 + \frac12 e_0$'dır, dolayısıyla $e_0 = 6$'dır. $01$ için ilk $0$'ı ortalama $2$ atış, sonra ilk $1$'i $2$ atış bekleriz, toplam $4$. Ortalama dönüş zamanı ikisi için de $4$'tür.
3. Kac teoremi gereğince $\int_A \big( \frac{1}{\mu(A)} - r_A \big) \, d\mu = 1 - 1 = 0$'dır. İntegrali alınan fonksiyon negatif değildir, dolayısıyla $A$ üzerinde hemen her yerde $0$'dır.
:::

::: answer chk:prc-towers
1. $B = [0, \frac14) \cup [\frac12, \frac34)$ ve $T^{-1}B$ çemberin geri kalanıdır. Teorem uygulanamaz, çünkü $\frac14$ kadar dönme ergodik değildir.
2. $k = 0$ ile $B$ kümesi $A = E_0$'ı içerirdi. $A$'nın bir $x$ noktası $B$'ye $n$'den az adımda yeniden girebilir, örneğin $Tx \in A$ ise. O zaman $B$ ve $T^{-1}B$ ayrık değildir.
:::

::: answer chk:prc-return-bounds
1. Hayır. $2j + 1$ basamaklı $9 \cdot 10^{2j}$ sayı, kümenin hiçbir elemanını içermeyen bir bloktur ve $j$ istediğimiz kadar büyüktür.
2. İkiye katlama dönüşümü için her $n \ge 1$ için $\mu(A \cap T^{-n}A) = \frac14$'tür, çünkü bu küme iki ikili basamakla verilir. Demek ki $R_A$ bütün $n \ge 1$'leri içerir. İkinci durumda $n$ çift sayı ise $T^{-n}A = A$'dır, $n$ tek sayı ise $T^{-n}A$, $A$'dan ayrıktır. Demek ki $R_A$ çift sayılardan oluşur.
:::

::: answer chk:prc-vdw
1. $T^{jn}x$ ile $x$'in uzaklığı, $jn\alpha$'nın en yakın tam sayıya uzaklığıdır. $x$'e bağlı değildir. Demek ki bütün noktalar koşulu aynı $n$'ler için sağlar; bunlar, $1 \le j \le k$ için $jn\alpha$'nın bir tam sayıya $\varepsilon$'dan yakın olduğu $n$'lerdir. $n\alpha$'nın bir tam sayıya $\frac\varepsilon k$'den yakın olması yeter.
2. $W(r, 2) = r + 1$'dir, çünkü aynı renkte iki sayı bir aritmetik dizidir ve $r$ sayının renkleri farklı olabilir. $W(1, k) = k$'dir.
:::

::: answer chk:prc-infinite
1. Sıfır ölçülü bir küme farkıyla $D = \{ y \ne 0 \}$'dır ve $C$ sıfır ölçülü bir kümedir. $y \ne 0$ için dönüşüm noktayı kendi satırında $y$ kadar öteler. $\{ 0 \le x < y \}$ ve $\{ y < x \le 0 \}$ kümeleri gezgindir ve bütün $T^n$'ler altındaki görüntüleri $\{ y \ne 0 \}$'ı doldurur.
2. Evet. $0 \le i < j$ için $T^{-i}W \cap T^{-j}W = T^{-i}(W \cap T^{-(j-i)}W) = \emptyset$'dir.
:::

::: answer chk:prc-computing
1. $01$'den sonra durum $01$'dir. $t = 1$'de kütlenin yarısı $10$'da, yarısı $11$'dedir. $t = 2$'de $10$ durumu $00$'a $\frac14$ ve $01$'e $\frac14$, $11$ ise $10$'a $\frac14$ ve $11$'e $\frac14$ gönderir. Demek ki $P(r = 2) = \frac14$'tür ve bu kütle çıkarılır. $t = 3$'te $00$ ve $10$ durumlarının her biri $01$'e $\frac18$ gönderir, dolayısıyla $P(r = 3) = \frac14$'tür.
2. $1, \dots, m$'nin boyaması iyidir, dolayısıyla içindeki her aritmetik dizinin iki rengi vardır. Yeni bir aritmetik dizi $m + 1$'i içermek zorundadır ve bu onun son terimidir.
:::

## Çözümler

::: solution exr:prc-permutation
$\ell$, $x \in A$'nın döngüsünün uzunluğu olsun. O zaman bütün $j \ge 1$'ler için $T^{j\ell}x = x$'tir, dolayısıyla $x$, $A$'ya sonsuz kez geri döner. Sıfır ölçülü bir kümeye gerek yoktur.

$A = \{x\}$ için $r_A(x) = \ell$'dir. @eq:prc-kac içindeki integral $\ell \cdot \frac1n$'dir. $A$'ya herhangi bir anda giren noktalar döngünün $\ell$ noktasıdır ve ölçüleri $\frac{\ell}{n}$'dir. Döngünün $A$ dışındaki bir noktası için $r_A$, $x$'e kadar olan adımların sayısıdır, döngünün dışında ise $r_A = \infty$'dur.
:::

::: solution exr:prc-doubling
$x \in A$'nın ikili basamakları $0, d_2, d_3, \dots$ olsun. O zaman ancak ve ancak $d_{n+1} = 0$ ise $T^n x \in A$'dır. Demek ki ancak ve ancak $d_2 = \dots = d_n = 1$ ve $d_{n+1} = 0$ ise $r_A(x) = n$'dir. Bunlar bağımsız basamaklar üzerine $n$ koşuldur, dolayısıyla $\mu_A(r_A = n) = 2^{-n}$'dir. Ortalama, Kac teoreminin söylediği gibi, $\sum_{n \ge 1} n 2^{-n} = 2 = 1/m(A)$'dır.
:::

::: solution exr:prc-integers
$T^{-n}B$ kümeleri yine ayrıktır ve ölçüleri $B$'ninkiyle aynıdır. $N \mu(B) \le \mu(X)$ adımı $\mu(X) = \infty$ için hiçbir şey vermez. $A = \{0\}$ kümesi bir karşıörnektir: $0$ hiçbir zaman geri dönmez.

$x$'in yörüngesi $x, x + 1, x + 2, \dots$'dir. Demek ki $x$, ancak ve ancak $A$'nın $x$'ten büyük sonsuz çoklukta elemanı varsa $A$'ya sonsuz kez geri döner. Bu, ancak ve ancak $A$ boşsa ya da üstten sınırlı değilse her $x \in A$ için geçerlidir.
:::

::: solution exr:prc-cat-square
@thm:prc-kac gereğince ortalama $1/m(S) = 16$'dır.

$(x, y) \in S$ için $2x + y < \frac34$ ve $x + y < \frac12$'dir, dolayısıyla hiçbir şey $1$ modülünde indirgenmez. Buradan, ancak ve ancak $2x + y < \frac14$ ise $T(x, y) \in S$'dir ve o zaman $x + y < \frac14$ de geçerlidir. Bu noktalar, dik kenarları $\frac18$ ve $\frac14$ olan bir üçgen oluşturur. Alanı $\frac{1}{64}$'tür, yani $m(S) = \frac{1}{16}$'nın dörtte biridir. Demek ki $16$ ortalaması birçok erken dönüşten ve bazı geç dönüşlerden gelir.
:::

::: solution exr:prc-soon-sharp
$X = \mathbb{Z}/N$ olsun, her noktaya $\frac1N$ ölçüsünü verin ve $Tx = x + 1$ ile $A = \{0\}$ olsun. O zaman $T^{-n}A = \{-n\}$'dir ve bu, $1 \le n < N$ için $A$'dan ayrıktır. Demek ki @prop:prc-soon önermesindeki ilk $n$, $1/\mu(A)$ kadar büyük olabilir.
:::

::: solution exr:prc-induced-ergodic
$E \subseteq A$'nın ölçüsü pozitif olsun ve sıfır ölçülü bir küme farkıyla $T_A^{-1}E = E$ olsun. $\mu_A(E) = 1$ olduğunu gösteririz. $F = \bigcup_{n \ge 0} E_n(E)$, $A$'ya ilk kez $E$'nin bir noktasında giren noktaların kümesi olsun. @lem:prc-entry lemmasının birinci kısmı şunu verir:
$$ T^{-1}F = \bigcup_{n \ge 1} E_n(E) \cup T_A^{-1}E , \qquad F = \bigcup_{n \ge 1} E_n(E) \cup E . $$
Demek ki sıfır ölçülü bir küme farkıyla $T^{-1}F = F$'dir. Sistem ergodiktir, dolayısıyla @thm:mps-ergodic-forms gereğince $\mu(F)$, $0$ ya da $1$'dir. $E \subseteq F$ olduğundan $1$'dir. $n \ge 1$ olan $E_n(E)$ kümeleri $A$ ile kesişmez, dolayısıyla $F \cap A = E$'dir. Buradan $\mu(E) = \mu(F \cap A) = \mu(A)$'dır.
:::

::: solution exr:prc-differences
$N \mu(A) > 1$ olan bir $N$ seçin. $T^{-n_1}A, \dots, T^{-n_N}A$ kümelerinin hepsinin ölçüsü $\mu(A)$'dır. İkişer ikişer sıfır ölçülü kümelerde kesişselerdi birleşimlerinin ölçüsü $N\mu(A) > 1$ olurdu. Demek ki $T^{-n_i}A \cap T^{-n_j}A = T^{-n_i}(A \cap T^{-(n_j - n_i)}A)$'nın ölçüsünün pozitif olduğu $i < j$ vardır. Bu, $A \cap T^{-(n_j - n_i)}A$'nın ölçüsüdür.
:::

::: solution exr:prc-vdw-finite
Bir $r$ ve bir $k$ için şunu varsayın: her $N$ için $1, \dots, N$'nin, tek renkli $k$ terimli aritmetik dizisi olmayan bir $c_N$ boyaması vardır. $c_N$'lerin sonsuz çoklukta olanı $1$'e aynı rengi verir. Bunların arasında sonsuz çoklukta olanı $2$'ye aynı rengi verir ve bu böyle sürer. $c(m)$, $m$. adımda bulunan renk olsun. Bu, bütün pozitif tam sayıların bir boyamasıdır. Her $m$ için, $N \ge m$ olan bir $c_N$, $1, \dots, m$ üzerinde $c$ ile uyuşur.

@thm:prc-vdw gereğince $c$ boyamasında tek renkli, $k$ terimli bir aritmetik dizi vardır. $m$ onun son terimi olsun. $1, \dots, m$ üzerinde $c$ ile uyuşan bir $c_N$ boyamasında aynı aritmetik dizi vardır ve bu bir çelişkidir.
:::

::: solution exr:prc-colorings
$c_i$, $i$'nin rengi olsun. Gerekirse renklerin yerlerini değiştirdikten sonra $c_5 = \mathrm{R}$'dir.

*$c_4 = \mathrm{R}$ durumu.* $3, 4, 5$ ve $4, 5, 6$ aritmetik dizileri $c_3 = c_6 = \mathrm{B}$ olmasını zorunlu kılar. Geriye kalan koşullar şunlardır: $c_2, c_8$'in ikisi birden R değildir ($2, 5, 8$'den), $c_1, c_7$'nin ikisi birden R değildir ($1, 4, 7$'den), $c_7, c_8$'in ikisi birden B değildir ($6, 7, 8$'den) ve $c_1, c_2$'nin ikisi birden B değildir ($1, 2, 3$'ten). $c_8 = \mathrm{R}$ ise $c_2 = \mathrm{B}$, $c_1 = \mathrm{R}$ ve $c_7 = \mathrm{B}$'dir. $c_8 = \mathrm{B}$ ise $c_7 = \mathrm{R}$, $c_1 = \mathrm{B}$ ve $c_2 = \mathrm{R}$'dir. Bu, RBBRRBBR ve BRBRRBRB'yi verir.

*$c_4 = \mathrm{B}$ durumu.* $c_3 = \mathrm{R}$ ise $1, 3, 5$ ve $3, 5, 7$, $c_1 = c_7 = \mathrm{B}$ olmasını zorunlu kılar ve $1, 4, 7$'nin hepsi B olur. Demek ki $c_3 = \mathrm{B}$'dir. O zaman $c_2 = \mathrm{R}$ ($2, 3, 4$'ten), $c_8 = \mathrm{B}$ ($2, 5, 8$'den), $c_6 = \mathrm{R}$ ($4, 6, 8$'den), $c_7 = \mathrm{B}$ ($5, 6, 7$'den) ve $c_1 = \mathrm{R}$ ($1, 4, 7$'den) olur. Bu, RRBBRRBB'yi verir.

$1, \dots, 8$ içindeki $12$ aritmetik dizinin kontrolü, üç boyamanın hepsinin iyi olduğunu gösterir. Renklerin yer değiştirmesiyle birlikte altı tane vardır.
:::

::: solution exr:prc-waiting
$n \ge 1$ ve $x \in X$ için, ancak ve ancak $Tx$'in yörüngesi $A$'ya ilk kez $n - 1$ anında giriyorsa $r_A(x) = n$'dir. Demek ki $\{ x \in X : r_A(x) = n \} = T^{-1}E_{n-1}$'dir. @eq:prc-kac-tail gereğince ölçüsü $\mu(E_{n-1}) = \mu(A \cap \{ r_A \ge n \})$'dir. Sistem ergodik olduğundan hemen her yerde $r_A < \infty$'dur (@thm:mps-ergodic-forms). Buradan
$$ \int_X r_A \, d\mu = \sum_{n \ge 1} n \, \mu( A \cap \{ r_A \ge n \} ) = \int_A \sum_{n = 1}^{r_A} n \, d\mu = \frac12 \int_A r_A (r_A + 1) \, d\mu . $$
Terimler negatif değildir, dolayısıyla toplam ile integral yer değiştirebilir (@prop:mct-series). İki taraf da $\infty$ olabilir.

$000$ kelimesi için sağ taraf $12$'dir. Şimdi saymaya $x$'in ilk atışından sonra başlayın. O zaman kelime $r_A + 2$ atış sonra tamamlanır ve bu, @ex:prc-coin örneğindeki $14$ atışı verir.
:::

::: solution exr:prc-aperiodic
*$F_i$ kümeleri.* Uzay standart olduğundan $X$ olarak kompakt bir metrik uzayın bir Borel alt kümesini alabiliriz (@def:mps-standard). $U_1, U_2, \dots$, açık kümelerinin sayılabilir bir tabanı olsun. $N > \frac{n}{\varepsilon}$ seçin ve şunu koyun:
$$ F_i = U_i \setminus \bigcup_{1 \le j < N} T^{-j}U_i . $$
$x \in F_i$ ve $1 \le j < N$ için $T^j x$ noktası $U_i$'de değildir, dolayısıyla $F_i \cap T^{-j}F_i = \emptyset$'dir. $x$ periyodik değilse $Tx, \dots, T^{N-1}x$ noktaları $x$'ten farklıdır. Demek ki bir $U_i$, $x$'i içerir ve bunların hiçbirini içermez; o zaman $x \in F_i$'dir. Buradan $F_i$'ler $X$'in hemen hemen tamamını örter.

*Hemen hemen her yörüngenin girdiği küçük bir küme.* $i(x)$, sonsuz çoklukta $m$ için $T^m x \in F_i$ olan en küçük $i$ olsun. Hemen hemen her $x$ bir $F_i$'dedir ve ona sonsuz kez geri döner (@thm:prc-poincare), dolayısıyla $i(x)$ hemen her yerde vardır. Ayrıca $i(Tx) = i(x)$'tir. Şöyle olsun:
$$ A = \bigcup_{i \ge 1} \{ x \in F_i : i(x) = i \} . $$
$0 \le a < b < N$ olsun ve $x \in T^{-a}A \cap T^{-b}A$ olduğunu varsayın. $i = i(x) = i(T^a x) = i(T^b x)$ ile $T^a x$ ve $T^b x$'in ikisi de $F_i$'dedir. Ama $F_i \cap T^{-(b-a)}F_i = \emptyset$'dir. Demek ki $A, T^{-1}A, \dots, T^{-(N-1)}A$ ikişer ikişer ayrıktır ve $\mu(A) \le \frac1N < \frac\varepsilon n$'dir. $i(x) = i$ ise $x$'in yörüngesi $F_i$'ye sonsuz kez uğrar ve böyle her uğrama $A$'ya bir uğramadır. Demek ki hemen hemen her $x$, $A$'ya girer.

*Kule.* @thm:prc-rokhlin ispatı $A$ hakkında yalnızca iki olgu kullanır: $\mu(A) < \frac{\varepsilon}{n}$ olduğunu ve hemen hemen her noktanın $A$'ya girdiğini. Demek ki kuleyi hiç değişmeden verir.
:::

::: solution exr:prc-conservative
*Madde 1.* $T$ korunumlu ve $A \in \mathcal{B}$ olsun. $B = A \setminus \bigcup_{n \ge 1} T^{-n}A$ kümesi, @thm:prc-poincare ispatının gösterdiği gibi, gezgindir. Demek ki $\mu(B) = 0$'dır. $A$'nın yalnızca sonlu kez geri dönen bir noktası, sıfır ölçülü bir küme olan $\bigcup_{n \ge 0} T^{-n}B$'dedir. Karşıtı için $W$ gezgin olsun. $W$'nin hiçbir noktası $W$'ye geri dönmez. Varsayım gereğince $W$'nin hemen hemen her noktası geri döner, dolayısıyla $\mu(W) = 0$'dır.

*Madde 2.* $T$ tersinir olsun. $E \in \mathcal{B}$ için $O(E) = \bigcup_{n \in \mathbb{Z}} T^n E$ olsun. Bu küme $T O(E) = O(E)$ eşitliğini sağlar. $D$, $W_1, W_2, \dots$ gezgin kümelerinin birleşimi olsun ve şunları koyun:
$$ P_i = W_i \setminus \bigcup_{j < i} O(W_j) , \qquad W = \bigcup_{i \ge 1} P_i . $$

$T^n W$ kümeleri ikişer ikişer ayrıktır. Bunun için, hiçbir $x \in W$'nin $n \ge 1$ ile $T^n x \in W$ koşulunu sağlamaması yeter. $x \in P_i$ ve $T^n x \in P_j$ olsun. $i = j$ ise $x$ ve $T^n x$, $W_i$ gezgin kümesindedir ve bu olanaksızdır. $i < j$ ise $T^n x \in O(W_i)$'dir, $i > j$ ise $x \in O(W_j)$'dir. $P_j$ ve $P_i$'nin tanımları bunu dışlar.

$T^n W$'lerin birleşimi $O(W)$'dir. $D$'yi içerir: bütün $j < i$'ler için $W_j \subseteq O(W)$ ise bu $j$'ler için $O(W_j) \subseteq O(W)$'dir ve $W_i \subseteq P_i \cup \bigcup_{j < i} O(W_j) \subseteq O(W)$'dir. Öteki kapsama için: $W \subseteq D$'dir ve teoremin 1. maddesi gereğince sıfır ölçülü bir küme farkıyla $T^{-1}D = D$'dir. $T$ ve $T^{-1}$ dönüşümleri sıfır ölçülü kümeleri sıfır ölçülü kümelere götürür, dolayısıyla bütün $n \in \mathbb{Z}$'ler için sıfır ölçülü kümeler farkıyla $T^n D = D$'dir. Buradan sıfır ölçülü bir küme farkıyla $O(W) \subseteq D$'dir.
:::

::: solution exr:prc-divergence
$W$ gezgin ve $0 \le n \le N$ olsun. $T^{N-n}$ dönüşümü $\mu$'yü korur, dolayısıyla
$$ \int_W f(T^n x) \, d\mu = \int_X (1_W \cdot f \circ T^n) \circ T^{N-n} \, d\mu = \int_{T^{-(N-n)}W} f(T^N x) \, d\mu . $$
$0 \le n \le N$ olan $T^{-(N-n)}W$ kümeleri ayrıktır. Eşitlikleri toplarız ve şunu elde ederiz:
$$ \int_W \sum_{n=0}^{N} f(T^n x) \, d\mu \le \int_X f(T^N x) \, d\mu = \int_X f \, d\mu < \infty . $$
$N \to \infty$ için soldaki toplam hemen her yerde $\infty$'a büyür. $\mu(W) > 0$ olsaydı monoton yakınsaklık (@thm:mct-monotone) gereğince sol taraf $\infty$'a giderdi. Demek ki $\mu(W) = 0$'dır. Dönüşümün tersinir olması gerekmez.
:::

::: solution exr:prc-cat-period
$N$ modülünde matrislerle hesap yaparız. $A$ matrisinin izi $3$, determinantı $1$'dir, dolayısıyla $A^2 = 3A - I$'dır. Tümevarımla $A$'nın her kuvveti $R = \{ aI + bA : a, b \in \mathbb{Z}/N \}$ kümesindedir. Bu kümenin en çok $N^2$ elemanı vardır ve bunlardan biri sıfır matrisidir. $A$'nın bir kuvveti tersinirdir ve $N \ge 2$'dir, dolayısıyla sıfır değildir.

$p$ periyot olsun. $A, A^2, \dots, A^p$ kuvvetleri farklıdır, çünkü $i < j$ olmak üzere $A^i = A^j$, $A^{j-i} = I$ ve dolayısıyla $j - i \ge p$ verir. Buradan $p \le N^2 - 1$'dir.
:::

::: solution exr:prc-boshernitzan
$H = \mathcal{H}^\beta(X) < \infty$ olsun. Her $\delta > 0$ için uzayın, çapı en çok $\delta$ olan kümelerle sayılabilir bir örtüsü vardır, dolayısıyla uzay ayrılabilirdir. Buradan $x \mapsto d(T^n x, x)$ bir Borel fonksiyonudur. $Z$, $n^{1/\beta} d(T^n x, x) \to \infty$ olan $x$'lerin kümesi olsun ve $\mu(Z) > 0$ olduğunu varsayın. $K^{-\beta}(H + 1) < \frac13 \mu(Z)$ olan bir $K > 0$ seçin.

*$Z$'nin iyi bir parçası.* $x \in Z$ için, bütün $n \ge p$'ler için $n^{1/\beta} d(T^n x, x) \ge K$ olan bir $p$ vardır. Verilen bir $p$'nin işe yaradığı $x \in Z$'lerin kümeleri $p \to \infty$ iken $Z$'ye büyür. Demek ki öyle bir $p$ vardır ki bu $p$'nin $A$ kümesi $\mu(A) \ge \frac12 \mu(Z)$ koşulunu sağlar. $Z$'nin hiçbir noktası periyodik değildir, çünkü periyodik bir nokta için sonsuz çoklukta $n$ ile $d(T^n x, x) = 0$'dır. Demek ki her $x \in A$ için $1 \le n < p$ olan $d(T^n x, x)$ uzaklıklarının pozitif bir minimumu vardır. Buradan öyle bir $\delta > 0$ vardır ki $1 \le n < p$ için $d(T^n x, x) \ge \delta$ olan $x \in A$'ların $A'$ kümesi için $\mu(A') \ge \frac13 \mu(Z)$'dir.

*Bir örtü.* $\mathcal{H}^\beta$'nın tanımı gereğince $X$'in, çapları $\rho_i < \delta$ olan ve $\sum_i \rho_i^\beta \le H + 1$ olan $U_1, U_2, \dots$ kümeleriyle bir örtüsü vardır. Kapalı kümeler alabiliriz, çünkü bir küme ile kapanışının çapı aynıdır. $B_i = A' \cap U_i$ olsun.

*Kac teoremi.* $\mu(B_i) > 0$ olduğunu varsayın. @thm:prc-kac gereğince $B_i$'ye $r$ dönüş zamanının $B_i$ üzerindeki integrali en çok $1$'dir. Demek ki $r = r(x) \le 1/\mu(B_i)$ olan bir $x \in B_i$ noktası vardır. $x$ ve $T^r x$'in ikisi de $U_i$'dedir, dolayısıyla $d(T^r x, x) \le \rho_i < \delta$'dır. $A'$'nün seçimi gereğince bu, $r < p$'yi dışlar. Demek ki $r \ge p$'dir ve
$$ K \le r^{1/\beta} d(T^r x, x) \le \mu(B_i)^{-1/\beta} \rho_i . $$
Buradan $\mu(B_i) \le K^{-\beta} \rho_i^\beta$'dır. Bu, $\mu(B_i) = 0$ ise de geçerlidir. $i$ üzerinden toplarız ve $\mu(A') \le K^{-\beta}(H + 1) < \frac13 \mu(Z)$ elde ederiz; bu bir çelişkidir. Demek ki $\mu(Z) = 0$'dır.
:::

::: solution exr:prc-gallai
*Madde 1.* $T$'nin kuvvetlerinin yerine bir grup koyarak @lem:prc-minimal-return ispatını izleriz. $G$, $T_j$'lerin, üsleri $\mathbb{Z}$'de olan kuvvetlerinin bütün çarpımlarının grubu olsun. Sayılabilirdir ve elemanları birbiriyle değişmelidir.

*$G$ için bir minimal küme.* $U_1, U_2, \dots$, $X$'in açık kümelerinin sayılabilir bir tabanı ve $Y_0 = X$ olsun. $Y_{i-1} \setminus \bigcup_{g \in G} gU_i$ kümesi boş değilse $Y_i$ bu küme, değilse $Y_i = Y_{i-1}$ olsun. $Y_i$ kümeleri kapalıdır, boş değildir ve azalandır; $g \in G$ için $gY_i = Y_i$'dir. Demek ki $M = \bigcap_i Y_i$ de bu özellikleri taşır. $x \in M$ için $Gx$ yörüngesi $M$'de yoğundur: $U_i$ ile kesişmediğini varsayın. O zaman $x$, $Y_{i-1} \setminus \bigcup_g gU_i$'dedir, dolayısıyla $M \subseteq Y_i$ de $U_i$ ile kesişmez.

$U \subseteq M$, $M$'de açık olsun ve boş olmasın. Her yörünge $U$ ile kesişir, dolayısıyla $g^{-1}U$ kümeleri $M$'yi örter. Kompaktlık gereğince $M = g_1^{-1}U \cup \dots \cup g_q^{-1}U$ olan $g_1, \dots, g_q \in G$ vardır.

*İddia.* $l \ge 0$ için, $R_1, \dots, R_l \in G$ için ve boş olmayan her $U \subseteq M$ açık kümesi için, $U \cap R_1^{-n}U \cap \dots \cap R_l^{-n}U$ boş olmayacak biçimde bir $n \ge 1$ vardır.

$l$ üzerinden tümevarım kullanırız; $l = 0$ için ispatlanacak bir şey yoktur. $l \ge 1$ olsun ve $1 \le j < l$ için $S_j = R_j R_l^{-1}$ olsun. $s \ge 0$ için $V_s \subseteq a_s^{-1}U$ ve $s \ge 1$ ile $1 \le j \le l$ için $R_j^{n_s}V_s \subseteq V_{s-1}$ olacak biçimde boş olmayan $V_s$ açık kümelerini, $n_s \ge 1$ sayılarını ve $a_s \in \{ g_1, \dots, g_q \}$ elemanlarını kurarız. $V_0 = g_1^{-1}U$ ve $a_0 = g_1$ olsun. $V_{s-1}$ verilmişse $S_1, \dots, S_{l-1}$ için iddia öyle bir $n_s \ge 1$ verir ki
$$ W = V_{s-1} \cap S_1^{-n_s}V_{s-1} \cap \dots \cap S_{l-1}^{-n_s}V_{s-1} $$
kümesi boş değildir. $R_l^{-n_s}W$ açık kümesi bir $a_s^{-1}U$ ile kesişir. $V_s$ bunların kesişimi olsun. $y \in V_s$ için $w = R_l^{n_s}y$ noktası $W \subseteq V_{s-1}$'dedir ve $j < l$ için $R_j^{n_s}y = S_j^{n_s}w$, $V_{s-1}$'dedir.

$a_0, \dots, a_q$ arasında ikisi eşittir, diyelim $s < t$ olmak üzere $a_s = a_t = a$. $n = n_{s+1} + \dots + n_t$ ve $y \in V_t$ olsun. O zaman $1 \le j \le l$ için $R_j^n y \in V_s \subseteq a^{-1}U$ ve $y \in a^{-1}U$'dur. Demek ki $z = ay$, $U$'dadır ve bütün $j$'ler için $R_j^n z = a R_j^n y$, $U$'dadır. Bu, iddiayı ispatlar.

Şimdi $U$, $M$'de yarıçapı $\frac\varepsilon2$ olan bir yuvar olsun. $T_1, \dots, T_l$ için iddia, bütün $j$'ler için $T_j^n x \in U$ olan bir $x \in U$ ve bir $n \ge 1$ verir. Demek ki $d(T_j^n x, x) < \varepsilon$'dur.

*Madde 2.* $F = \{ f_1, \dots, f_l \}$ olsun. Bir boyama, $\mathbb{Z}^d$'den $r$ sembollü bir kümeye giden bütün fonksiyonların $\Sigma$ uzayının bir $c$ noktasıdır. $\Sigma$'da $s \ne s'$ için $d(s, s') = 2^{-m}$ olsun; burada $m$, $s(v) \ne s'(v)$ olan $v$ noktaları üzerinden $\max_i |v_i|$'nin en küçük değeridir. Bu bir metriktir ve onda yakınsaklık, her yerdeki sembollerin bir andan sonra sabit olması demektir. Bir köşegen dizisiyle $\Sigma$ kompakttır. Üstelik ancak ve ancak $s(0) = s'(0)$ ise $d(s, s') < 1$'dir.

$f \in \mathbb{Z}^d$ için $(T_f s)(v) = s(v + f)$ olsun. Bu dönüşümler $\Sigma$'nın birbiriyle değişmeli homeomorfizmalarıdır. $X$, $\{ T_a c : a \in \mathbb{Z}^d \}$ kümesinin kapanışı olsun. Kompakttır ve her $T_f$ onu kendi üzerine götürür. $X$ üzerinde $T_{f_1}, \dots, T_{f_l}$ ve $\varepsilon = 1$ için madde 1, şu koşulu sağlayan $x \in X$ ve $n \ge 1$ verir:
$$ x(nf_j) = (T_{f_j}^n x)(0) = x(0) , \qquad 1 \le j \le l . $$
Bir $T_a c$, sonlu sayıda $nf_1, \dots, nf_l$ yerinde $x$ ile uyuşur. Demek ki bütün $j$'ler için $c(a + nf_j) = x(nf_j) = x(0)$'dır ve $a + nF$ tek renklidir.
:::

::: solution exr:prc-vdw-compute
Paketin `Longest` fonksiyonu bir boyamayı @alg:prc-vdw içindeki gibi genişletir. Yeni bir rengi yalnızca $0, 1, 2, \dots$ sırasıyla verir; bu, yalnızca renklerin adlarında farklı olan boyamaları ortadan kaldırır. Yeni bir rengin testi programın şu parçasıdır:

```go file=examples/N16/recurrence/recurrence.go region=ends
n := len(c)
for d := 1; (k-1)*d < n; d++ {
    j := 1
    for j < k && c[n-1-j*d] == c[n-1] {
        j++
    }
    if j == k {
        return true
    }
}
return false
```

En uzun boyamaların $8$, $26$ ve $34$ yeri vardır, dolayısıyla $W(2, 3) = 9$, $W(3, 3) = 27$ ve $W(2, 4) = 35$'tir. $r = 2$ ve $k = 3$ için bunlar, @exr:prc-colorings alıştırmasındaki gibi, RRBBRRBB, RBRBBRBR ve RBBRRBBR'dir. $r = k = 3$ için $8$ tane vardır, örneğin RRBBRRBGBGGRGRRBRBBGRGGBGB. $r = 2$ ve $k = 4$ için $14$ tane vardır, örneğin RRBRRRBBBRBRRBRRRBBBRBRRBRRRBBBRBB.

Farklı uzunluklar için renklerin adları önemlidir, dolayısıyla `Mixed` fonksiyonu her sayı için iki rengi de dener ve R'yi $3$ ile, B'yi $k$ ile test eder. En küçük $N$, $k = 4$ için $18$, $k = 5$ için $22$ ve $k = 6$ için $32$'dir.
:::

::: solution exr:prc-lean
Sonlu bir kümenin permütasyonları sonlu bir grup oluşturur. Demek ki $\sigma$'nın sonlu bir $n \ge 1$ mertebesi vardır ve $\sigma^n$ birim dönüşümdür. $n$ sayısı bütün $x$'ler için birden işe yarar.

```lean
import Mathlib.GroupTheory.OrderOfElement
import Mathlib.Data.Fintype.Perm

theorem exists_return {α : Type*} [Finite α] (σ : Equiv.Perm α) (x : α) :
    ∃ n : ℕ, 1 ≤ n ∧ (σ ^ n) x = x :=
  ⟨orderOf σ, orderOf_pos σ, by rw [pow_orderOf_eq_one, Equiv.Perm.one_apply]⟩
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
