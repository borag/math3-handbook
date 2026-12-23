---
title: İşaret testi
source: content/P2-statistics/08-rank-permutation-tests/02-perm-sign.md
source_hash: "5ec74101"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün en basit testi işaretleri sayar. Bir [[median|ortancayı]] test eder, yalnızca sürekli bir dağılım ister ve tersine çevrildiğinde iki [[sample-order-statistic|sıra istatistiğinden]] (@def:desc-order-statistics) ortanca için bir güven aralığı verir.

## Test

$X_1, \dots, X_n$, ortancası $m$ olan sürekli bir $F$ dağılımından alınmış b.a.d. bir örneklem olsun; yani $F(m) = \frac12$. $H_0 : m = m_0$ hipotezini test etmek için $m_0$'ın üstündeki değerleri sayın:
$$ S = \#\{i : X_i > m_0\} . $$
$H_0$ altında her $X_i$, bağımsız olarak, $\frac12$ olasılıkla $m_0$'ın üstündedir; bu yüzden $S$, $\operatorname{Bin}(n, \frac12)$ [[binomial-distribution|binom dağılımına]] sahiptir (@def:binomial). Bu dağılım $F$'ye bağlı değildir.

::: definition def:perm-sign-test (İşaret testi)
$H_0 : m = m_0$ için **işaret testi** (sign test), $S$'nin $\frac n2$'den uzak değerlerinde reddeder. Gözlenen bir $s$ sayısı için, $K \sim \operatorname{Bin}(n, \frac12)$ ile, testin iki yönlü [[p-value|p-değeri]] şudur:
$$ p = \min\bigl(1, \, 2 \min\{P(K \le s), P(K \ge s)\}\bigr) . $$
$m_0$'a eşit değerler atılır ve $n$, geriye kalan değerlerin sayısıdır.
:::

::: lean def:perm-sign-test
:::

Sürekli bir dağılım $m_0$'a eşit değerleri 0 olasılıkla verir, ama yuvarlanmış verilerde bu değerler bulunur ve onları atmak olağan uzlaşımdır.

::: example ex:perm-sleep-sign (Uyku verisi)
Uyku verisinin on farkı (@ex:desc-sleep-data) 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 ve 1.4 saattir. İlaç ortanca uykuyu değiştiriyor mu, $m_0 = 0$? Bir değer 0'dır ve atılır. Diğer dokuz değerin hepsi pozitiftir, bu yüzden $n = 9$ ile $s = 9$ olur ve şu bulunur:
$$ p = 2 \, P(K \ge 9) = 2 \cdot 2^{-9} = 0.0039 . $$
Bölüm 6'daki [[t-test|$t$ testi]] (@prop:hyt-t-test) $\bar x = 1.58$ ve $s/\sqrt{n} = 0.389$ kullanır; böylece 9 serbestlik derecesiyle $t = 4.06$ ve $p = 0.0028$ olur. İşaret testi verinin daha azını, yalnızca işaretleri kullanır ve yine de 0.01 düzeyinde reddeder.
:::

Bu türden basılı en eski savlardan biri bir işaret testidir. 1629'dan 1710'a kadar 82 yılın her birinde Londra kayıtları kızlardan daha çok erkek doğduğunu gösterir. Her yıl hilesiz bir paranın atılışı olsaydı bunun olasılığı $2^{-82} \approx 2 \times 10^{-25}$ olurdu ve Arbuthnot bunun rastlantıyla açıklanamayacağı sonucuna vardı [@arbuthnot1710].

Büyük $n$ için binom dağılımı normale yakındır ve @prop:normal-approximation-binomial içindeki süreklilik düzeltmesiyle $P(K \le s) \approx \Phi\bigl((s + \frac12 - \frac n2)/\frac{\sqrt n}{2}\bigr)$ olur.

@fig:perm-sign içindeki resim $n = 20$ için sıfır dağılımını gösteriyor. $S \le 5$ ya da $S \ge 15$ olduğunda reddeden testin düzeyi $2 \, P(K \le 5) = 0.041$'dir. [[rejection-region|Ret bölgesine]] 6 ve 14'ü eklemek 0.115 düzeyini verir. Hiçbir bölgenin düzeyi tam olarak 0.05 değildir.

::: figure fig:perm-sign {fig=p2-perm-sign width=0.68}
İşaret sayısının $\operatorname{Bin}(20, \frac12)$ sıfır dağılımı. Koyu çubuklar, yani $S \le 5$ ve $S \ge 15$, testin 0.041 düzeyindeki ret bölgesini oluşturur.
:::

::: pitfall pit:perm-discrete-level (Kesikli bir dağılımın az sayıda düzeyi vardır)
Kesikli bir istatistiğe dayanan bir test yalnızca birkaç düzeye ulaşabilir. 0.05 düzeyi istendiğinde $n = 20$ ile işaret testi 0.041 düzeyinde çalışır; $n = 9$ ile 0.05'e yakın düzeyler 0.039 ve 0.180'dir. Kesin düzeyi ya da p-değerini bildirin; testin düzeyi 0.05 değilse 0.05 olduğunu öne sürmeyin.
:::

## Ortanca için bir güven aralığı

Testi tersine çevirin: işaret testinin reddetmediği $m_0$ değerlerinin kümesi iki sıra istatistiği arasındaki bir aralıktır.

::: proposition prop:perm-sign-interval (Ortanca için bir aralık)
$X_1, \dots, X_n$, ortancası $m$ olan sürekli bir dağılımdan alınmış b.a.d. bir örneklem olsun, $K \sim \operatorname{Bin}(n, \frac12)$ olsun ve $1 \le k \le \frac n2$ olsun. O zaman şu eşitlik geçerlidir:
$$ P\bigl(X_{(k)} \le m \le X_{(n+1-k)}\bigr) = 1 - 2 \, P(K \le k - 1) . $$
:::

::: proof
Aralık $m$'yi solda $X_{(k)} > m$ olduğunda ıskalar; bu da en çok $m$ olan değerlerin sayısı $k$'den az olduğunda olur. En çok $m$ olan değerlerin sayısı $\operatorname{Bin}(n, F(m)) = \operatorname{Bin}(n, \frac12)$ dağılımına sahiptir, bu yüzden bu olayın olasılığı $P(K \le k - 1)$'dir. Aralık $m$'yi sağda $X_{(n+1-k)} < m$ olduğunda ıskalar; bu da en az $m$ olan değerlerin sayısı $k$'den az olduğunda olur. Sürekli bir dağılım için $P(X_i \ge m) = \frac12$ olduğundan bu olayın olasılığı aynıdır. $X_{(k)} \le X_{(n+1-k)}$ olduğundan iki olay ayrıktır. Böylece aralık $m$'yi $2 \, P(K \le k - 1)$ olasılıkla ıskalar.
:::

::: lean prop:perm-sign-interval
:::

[[coverage-probability|Kapsama olasılığı]] (@def:cint-coverage) her sürekli dağılım için aynıdır ve onu her $n$ için kesin olarak hesaplayabiliriz.

::: example ex:perm-sleep-median (Uykudaki ortanca artış)
Sıralanmış uyku farkları 0.0, 0.8, 1.0, 1.2, 1.3, 1.3, 1.4, 1.8, 2.4, 4.6'dır. $n = 10$ ve $k = 2$ ile $P(K \le 1) = \frac{11}{1024}$ olur; bu yüzden $[x_{(2)}, x_{(9)}] = [0.8, 2.4]$, ortanca için güveni $1 - \frac{22}{1024} = 0.979$ olan bir aralıktır. $k = 3$ ile $P(K \le 2) = \frac{56}{1024}$ olur ve $[1.0, 1.8]$ aralığının güveni 0.891'dir. Hiçbir sıra istatistiği çifti tam olarak 0.95 vermez.
:::

::: check chk:perm-sign
1. 12 eşli ölçümün 10 farkı pozitif, 2 farkı negatiftir. İşaret testinin iki yönlü p-değerini bulun.
2. $n = 5$ için $[X_{(1)}, X_{(5)}]$ aralığının ortanca için bir aralık olarak güveni nedir?
3. Uyku verisi için $m_0 = 0$ işaret testi neden $n = 10$ değil de $n = 9$ kullanır?
:::
