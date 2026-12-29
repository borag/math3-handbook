---
title: İkişerli bağımsızlık karşılıklı bağımsızlık değildir
source: content/P3-probability-theory/03-independence-zero-one/03-indep-pairwise.md
source_hash: "2aadc89d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağımsız σ-cebirlerin tanımı, yalnızca ikililer için değil, her sonlu alt aile için çarpım kuralını ister. P1, iki madenî parayla ikililer için koşulun daha zayıf olduğunu gösterdi (@prop:pairwise-not-mutual). Bu kısım o örneği bir araca dönüştürür. $k$ tane hilesiz bitten, ikişerli bağımsız olan $2^k - 1$ bit üretir ve bazı hesaplar için ikişerli bağımsızlık yeterlidir.

::: example ex:indep-xor (İki bitin XOR'u)
$B_1$ ve $B_2$ bağımsız hilesiz bitler olsun ve $B_3 = B_1 \oplus B_2$ onların $2$ modülünde toplamı, yani XOR'u olsun. $(B_1, B_2) = (0, 0), (0, 1), (1, 0), (1, 1)$ olan dört sonucun her birinin olasılığı $\frac14$'tür ve $B_3$ bunlarda $0, 1, 1, 0$ değerlerini alır.

$E_1 = \{B_1 = 1\}$, $E_2 = \{B_2 = 1\}$ ve $E_3 = \{B_3 = 1\}$ olaylarını alın. Her birinde dört sonuçtan ikisi vardır, bu yüzden olasılığı $\frac12$'dir. Bunlardan herhangi ikisinin tek bir ortak sonucu vardır, bu yüzden ikili kesişimlerin her birinin olasılığı $\frac14 = \frac12 \cdot \frac12$'dir. Ama $E_1 \cap E_2 \cap E_3$ boştur, çünkü $B_1 = B_2 = 1$ ise $B_3 = 0$ olur. Yani $\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac18$. P1'deki “iki madenî para aynı geldi” olayı, $E_3^c$ tümleyenidir.
:::

@fig:indep-xor içindeki resim üç olayı dört sonuç üzerinde gösterir.

::: figure fig:indep-xor {fig=p3-indep-xor width=1.0 panels=3}
İki hilesiz bitin dört sonucu. (a) $E_1 = \{B_1 = 1\}$ olayı. (b) $E_2 = \{B_2 = 1\}$ olayı. (c) $E_3 = \{B_1 \oplus B_2 = 1\}$ olayı. Herhangi iki olayın tek bir ortak sonucu vardır ve üçünün hiç ortak sonucu yoktur.
:::

Böylece $B_1$, $B_2$ ve $B_3$ ikişerli bağımsızdır ve her biri diğer ikisinin bir fonksiyonudur. Aynı yapı daha fazla bitle de çalışır.

::: definition def:indep-pairwise-family ($k$ bitlik ikişerli bağımsız aile)
$B_1, \ldots, B_k$ bağımsız hilesiz bitler olsun. $\{1, \ldots, k\}$ kümesinin her boş olmayan $S$ alt kümesi için şunu tanımlayın:
$$ Y_S = \sum_{i \in S} B_i \bmod 2 . $$
Bu $2^k - 1$ tane $Y_S$ biti, $k$ bitlik ikişerli bağımsız ailedir. $k = 2$ için bunlar $B_1$, $B_2$ ve $B_1 \oplus B_2$'dir.
:::

::: lean def:indep-pairwise-family
:::

::: proposition prop:indep-xor (Aile ikişerli bağımsızdır)
1. Her $Y_S$ hilesiz bir bittir.
2. Farklı, boş olmayan $S$ ve $T$ kümeleri için $Y_S$ ve $Y_T$ bitleri bağımsızdır.
3. $k \ge 2$ için aile karşılıklı bağımsız değildir: farklı, boş olmayan $S$ ve $T$ için, $U = S \mathbin{\triangle} T$ ile $Y_U = Y_S \oplus Y_T$ olur ve $\mathbb{P}(Y_S = Y_T = Y_U = 1) = 0$ olur.
:::

::: proof
Tohumu $x = (B_1, \ldots, B_k)$ diye yazın; bu, $\{0, 1\}^k$ kümesinin düzgün seçilmiş bir noktasıdır. $2^k$ tohumun her birinin olasılığı $2^{-k}$'dır, bu yüzden her iddia bir tohum saymasıdır.

Madde 1 için $i \in S$ alın. $B_i$ bitini değiştiren dönüşüm $\{0, 1\}^k$ kümesinin birebir örten bir dönüşümüdür ve $Y_S$'yi değiştirir. Yani tohumların tam olarak yarısında $Y_S = 1$ olur.

Madde 2 için kümeler farklıdır, bu yüzden birinde bulunan ve diğerinde bulunmayan bir eleman vardır. Diyelim ki $i \in S \setminus T$; diğer durum aynıdır. $Y_T$'nin her $b$ değeri için, $Y_T = b$ olan tohumlar $B_i$'nin değiştirilmesi altında kapalıdır, çünkü $i \notin T$. Bu tohumlarda $B_i$'nin değiştirilmesi $Y_S$'yi değiştirir, bu yüzden bunların yarısında $Y_S = 1$ olur. Madde 1 gereğince $Y_T = b$ olan $2^{k-1}$ tohum vardır, bu yüzden $(Y_S, Y_T)$'nin dört değerinin her birinin $2^{k-2}$ tohumu vardır. Bu, $\frac14 = \frac12 \cdot \frac12$ olasılığıdır.

Madde 3 için $S \cap T$ içindeki her $i$ için $B_i$, $Y_S + Y_T$ içinde iki kez görünür, bu yüzden $Y_S \oplus Y_T = Y_U$ olur. $Y_S = Y_T = 1$ ise $Y_U = 0$ olur. $S \ne T$ olduğundan $U$ boş değildir.
:::

::: lean prop:indep-xor
:::

Program, madde 2'yi ve dolayısıyla madde 1'i, $k = 2, \ldots, 6$ için tohumları sayarak kontrol eder. Madde 3'ü, $k = 3$ ile bir maske üçlüsü için kontrol eder. $k$ bit için $S$'nin maskesini, yani $1$ ile $2^k - 1$ arasında bir sayıyı, ve $x$'in $S$ içindeki bitlerinin paritesini kullanır.

::: algorithm alg:indep-pairwise-bits (İkişerli bağımsız bitler) {lean="none: checked by the Go tests"}
Girdi: $0$ ile $2^k - 1$ arasında bir sayı olarak kodlanmış $x \in \{0, 1\}^k$ tohumu ve $1$ ile $2^k - 1$ arasında bir $s$ maskesi.

1. $x$'in $s$'nin yerlerindeki bitlerini hesaplayın: $x$ ile $s$'nin bit düzeyinde VE'si.
2. Bunun içindeki $1$'e eşit bitleri sayın.
3. Bu sayının $2$ modülündeki değerini, yani $Y_S(x)$ bitini döndürün.

İki $s \ne t$ maskesi için ikişerli bağımsızlığı kontrol etmek üzere, $2^k$ tohumun hepsi üzerinde $(Y_S, Y_T)$'nin dört değerini sayın. Her sayı $2^{k-2}$ olmalıdır.
:::

```go file=examples/P3/zeroone/zeroone.go region=pairwise
return bits.OnesCount(s&x) & 1 // the parity of the bits of x in S
```

## Varyanslar yine toplanır

Bir toplamın varyansı, değişkenlerin yalnızca ikililerine ihtiyaç duyar.

::: proposition prop:indep-variance-pairwise (İkişerli bağımsızlıkta varyanslar toplanır)
$X_1, \ldots, X_n$ sonlu varyanslı ve ikişerli bağımsız olsun. O zaman
$$ \operatorname{Var}(X_1 + \cdots + X_n) = \operatorname{Var}(X_1) + \cdots + \operatorname{Var}(X_n) . $$
:::

::: proof
@thm:variance-of-sum gereğince toplamın varyansı $\sum_i \operatorname{Var}(X_i) + 2 \sum_{i < j} \operatorname{Cov}(X_i, X_j)$'dir. $i \ne j$ için $X_i$ ve $X_j$ değişkenleri bağımsızdır, bu yüzden @prop:indep-mean-product gereğince $\mathbb{E}[X_i X_j] = \mathbb{E}[X_i] \, \mathbb{E}[X_j]$ olur ve her kovaryans $0$'dır.
:::

::: lean prop:indep-variance-pairwise
:::

Böylece Chebyshev eşitsizliği ve onunla birlikte P1'deki zayıf yasa (@thm:weak-law) ikişerli bağımsız değişkenler için de geçerlidir. Etemadi 1981'de, aynı dağılımlı ve sonlu beklenen değerli ikişerli bağımsız değişkenler için güçlü yasanın bile geçerli olduğunu ispatladı ve N6 onun ispatını verir (@thm:fub-strong-law).

::: example ex:indep-sum-pairwise (Garip bir dağılıma sahip ikişerli bağımsız toplam)
$k = 3$ alın ve $7$ bitin $Z = \sum_S Y_S$ toplamını düşünün. @prop:indep-variance-pairwise gereğince $\mathbb{E}[Z] = \frac72$ ve $\operatorname{Var}(Z) = 7 \cdot \frac14 = \frac74$ olur. Karşılıklı bağımsız $7$ hilesiz bit için toplam binom dağılımlıdır; beklenen değer ve varyans aynıdır, değerler $0$ ile $7$ arasındadır.

$Z$'nin dağılımı binom dağılımından çok uzaktır. $x = 0$ tohumunda bütün bitler $0$'dır. $x \ne 0$ tohumunda, $\{1, 2, 3\}$ kümesinin $8$ alt kümesi $S$'nin tam olarak yarısında, $x$'in $1$ olduğu yerlerin sayısı tek sayıdır ve boş küme bu alt kümelerden biri değildir. Yani $Z = 4$ olur. $Z$'nin dağılımı $\mathbb{P}(Z = 0) = \frac18$ ve $\mathbb{P}(Z = 4) = \frac78$'dir. Varyansı $16 \cdot \frac78 - \frac{49}{4} = \frac74$'tür; önerme de bunu söyler. Program, $k = 2, \ldots, 5$ için $\mathbb{P}(Z = 0) = 2^{-k}$ ve $\mathbb{P}(Z = 2^{k-1}) = 1 - 2^{-k}$ dağılımını bulur. İkişerli bağımsızlık beklenen değeri ve varyansı korur, dağılımın biçimini kaybeder.
:::

## Daha az rastgele bit

Rastgele bitlerinin yalnızca ikililerini kullanan bir rastgele algoritma, ikişerli bağımsız aileyle çalışabilir. O zaman $2^k - 1$ bit için yalnızca $k$ gerçek rastgele bite ihtiyaç duyar ve $2^k$ tohumun her biri sırayla denenebilir. En iyi tohum en az beklenen değer kadar iyidir. Bu yöntem algoritmadan şansı kaldırır ve buna rastgelelikten arındırma denir.

::: example ex:indep-max-cut (Petersen çizgesinin büyük bir kesimi)
Bir çizgenin kesimi, köşelerinin iki renkle boyanmasıdır ve büyüklüğü, uçları farklı renkte olan ayrıtların sayısıdır. Her köşeyi hilesiz bir bitle boyayın. Bir ayrıt, iki ucundaki bitler farklıysa kesilir; iki bit bağımsızsa bunun olasılığı $\frac12$'dir. Yani kesimin beklenen büyüklüğü ayrıt sayısının yarısıdır ve bunun için yalnızca ikişerli bağımsızlık yeterlidir.

Petersen çizgesinin $10$ köşesi ve $15$ ayrıtı vardır. $k = 4$ ile $15$ tane $Y_S$ biti vardır ve $v$ köşesi, $s = v + 1$ maskesiyle $Y_S$ bitini alır. $16$ tohum üzerinde kesimlerin büyüklükleri şunlardır:
$$ 0, 11, 9, 8, 10, 7, 7, 8, 7, 8, 6, 7, 5, 8, 8, 11 , $$
ortalamaları da $\frac{120}{16} = 7.5 = \frac{15}{2}$'dir. Yani en az bir tohum, büyüklüğü en az $8$ olan bir kesim verir. En iyi tohumlar $11$ verir ve $2^{10}$ boyamanın hepsini tarayan bir arama, en büyük kesimin $12$ olduğunu bulur. $10$ bağımsız bitle rastgele bir boyama $10$ rastgele bit ister; ikişerli aile $4$ ister ve tohumlar üzerindeki arama hiç istemez.
:::

```go file=examples/P3/zeroone/zeroone.go region=cut
cuts := make([]int, 1<<k)
for x := uint(0); x < 1<<k; x++ {
    for _, e := range edges {
        a := PairwiseBit(uint(e[0]+1), x)
        b := PairwiseBit(uint(e[1]+1), x)
        cuts[x] += a ^ b // the edge is cut when the colours differ
    }
}
return cuts
```

::: check chk:indep-pairwise
1. $k = 3$ için $x = (1, 0, 1)$ tohumunda yedi $Y_S$ bitini sıralayın ve dördünün $1$ olduğunu kontrol edin.
2. $X_1, \ldots, X_n$ ikişerli bağımsız, beklenen değerleri $\mu$ ve varyansları $\sigma^2$ olsun. $\mathbb{P}(|\bar X_n - \mu| \ge \varepsilon)$ için bir üst sınır bulun.
3. @ex:indep-max-cut örneğinde, farklı köşelerin maskeleri neden farklı olmalıdır?
:::
