---
title: Tam sayı bölüntüleri ve parça sayısı
source: content/D1-discrete-mathematics/08-partitions-stirling/04-partitions-by-parts.md
source_hash: "e60ebac6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7, bir $n$ tam sayısının bölüntülerini, yani toplamı $n$ olan $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_\ell \ge 1$ listelerini tanımladı (@def:integer-partition) ve hepsini Euler çarpımıyla saydı. $[n]$ kümesinin bir küme bölüntüsü, bloklarının sırasını unutur. Bir tam sayı bölüntüsü daha fazlasını unutur: yalnızca blokların büyüklüklerini tutar. $[4]$ kümesinin $13|24$ bölüntüsünün blok büyüklükleri $2 + 2$'dir; $12|34$ ve $14|23$ bölüntülerininki de öyledir. Bu kısım, Stirling sayılarının küme bölüntülerini blok sayısına göre saydığı gibi, $n$'nin bölüntülerini parça sayısına göre sayar.

## $k$ parçalı bölüntüler

Bölüm 2'deki gibi, $p_k(n)$, $n$'nin tam olarak $k$ parçalı bölüntülerinin sayısıdır. Yani $p_0(0) = 1$, $n \ge 1$ için $p_0(n) = 0$, $k > n$ için $p_k(n) = 0$ ve $p(n) = \sum_k p_k(n)$. Ayrıca $n < 0$ için $p_k(n) = 0$ alırız.

::: proposition prop:ptn-parts-recurrence ($p_k(n)$ için indirgeme bağıntısı)
Her $n, k \ge 1$ tam sayısı için şu eşitlik geçerlidir:
$$ p_k(n) = p_{k-1}(n - 1) + p_k(n - k) . $$ {#eq:ptn-parts-rule}
:::

::: proof
$n$'nin $k$ parçalı bölüntülerini en küçük parçaları olan $\lambda_k$'ya göre ayırın.

$\lambda_k = 1$ ise bu parçayı çıkarın. Sonuç, $n - 1$'in $k - 1$ parçalı bir bölüntüsüdür. 1 parçası eklemek bunu geri alır, bu yüzden bu türden $p_{k-1}(n - 1)$ bölüntü vardır.

$\lambda_k \ge 2$ ise $k$ parçanın her birinden 1 çıkarın. Parçalar pozitif ve sıralı kalır, bu yüzden sonuç $n - k$'nin $k$ parçalı bir bölüntüsüdür. Her parçaya 1 eklemek bunu geri alır, bu yüzden bu türden $p_k(n - k)$ bölüntü vardır. $n < k$ ise hiç yoktur ve bu, $p_k(n - k) = 0$ ile uyuşur.
:::

::: lean prop:ptn-parts-recurrence
:::

Bu indirgeme bağıntısı, $S(n, k)$ ve $c(n, k)$ için olanlarla aynı biçimdedir; ikinci terimde $k$'lik bir sıçrama vardır. $n \le 10$ için satırlar şunlardır:

| $n$ | $p_1$ | $p_2$ | $p_3$ | $p_4$ | $p_5$ | $p_6$ | $p_7$ | $p_8$ | $p_9$ | $p_{10}$ | $p(n)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | | | | | | | | | | 1 |
| 2 | 1 | 1 | | | | | | | | | 2 |
| 3 | 1 | 1 | 1 | | | | | | | | 3 |
| 4 | 1 | 2 | 1 | 1 | | | | | | | 5 |
| 5 | 1 | 2 | 2 | 1 | 1 | | | | | | 7 |
| 6 | 1 | 3 | 3 | 2 | 1 | 1 | | | | | 11 |
| 7 | 1 | 3 | 4 | 3 | 2 | 1 | 1 | | | | 15 |
| 8 | 1 | 4 | 5 | 5 | 3 | 2 | 1 | 1 | | | 22 |
| 9 | 1 | 4 | 7 | 6 | 5 | 3 | 2 | 1 | 1 | | 30 |
| 10 | 1 | 5 | 8 | 9 | 7 | 5 | 3 | 2 | 1 | 1 | 42 |

Son sütun, Bölüm 7'deki $p(n)$ sayılarını yineler. $p_2$ sütunu $\lfloor n/2 \rfloor$'dir: $n$'nin $a \ge b \ge 1$ olan bir $a + b$ bölüntüsü $b$ ile belirlenir ve $1 \le b \le n/2$'dir. Her satırın sonuna doğru elemanlar, tersten okunan $1, 1, 2, 3, 5, 7, \dots$ dizisidir, yani $p(m)$ sayılarının kendileridir (@exr:ptn-parts-small).

## Eşlenik bölüntü

Bölüm 7, bir bölüntüyü Ferrers diyagramı olarak çizdi: her parça için sola dayalı $\lambda_i$ hücrelik bir satır, en uzun satır üstte (@fig:gf-ferrers). Aynı diyagramı satırlar yerine sütunlar boyunca okuyun, @fig:ptn-conjugate içindeki gibi. Sütunlar da soldan sağa kısalır, bu yüzden uzunlukları aynı sayının bir bölüntüsünü oluşturur.

::: definition def:conjugate-partition (Eşlenik bölüntü)
$\lambda = (\lambda_1, \dots, \lambda_\ell)$, $n$'nin bir bölüntüsü olsun. Onun $\lambda'$ **eşlenik bölüntü**sünün (conjugate partition) parçaları şunlardır:
$$ \lambda'_j = \text{şu koşulu sağlayan } i \text{ değerlerinin sayısı: } \lambda_i \ge j , \qquad j = 1, 2, \dots, \lambda_1 . $$
Ferrers diyagramı, $\lambda$ diyagramının sol üst köşeden geçen köşegene göre yansıtılmış hâlidir, böylece satırlar sütun olur.
:::

::: lean def:conjugate-partition
:::

::: figure fig:ptn-conjugate {fig=d1-conjugate-partition width=0.75}
$5 + 3 + 3 + 1$ bölüntüsü ve onun eşleniği $4 + 3 + 3 + 1 + 1$. Soldaki diyagramın boyalı ilk sütunu 4 hücrelidir ve sağdaki diyagramın ilk satırı olur. Her diyagram 12 hücre içerir.
:::

$\lambda = 5 + 3 + 3 + 1$ için dört parça en az 1, üç parça en az 2 ve en az 3, bir parça da en az 4 ve en az 5'tir. Yani @fig:ptn-conjugate içindeki gibi $\lambda' = 4 + 3 + 3 + 1 + 1$ olur.

::: theorem thm:conjugate-partition (Eşlenik alma)
$\lambda$, $n$'nin $\ell$ parçalı ve en büyük parçası $\lambda_1$ olan bir bölüntüsü olsun.

1. $\lambda'$, $n$'nin $\lambda_1$ parçalı ve en büyük parçası $\ell$ olan bir bölüntüsüdür.
2. $(\lambda')' = \lambda$, bu yüzden eşlenik alma, $n$'nin bölüntülerinden yine bu bölüntülere birebir örten bir fonksiyondur.
3. $n, k \ge 0$ olsun. $n$'nin tam olarak $k$ parçalı bölüntüleri, en büyük parçası tam olarak $k$ olan bölüntüleri kadardır. $n$'nin en çok $k$ parçalı bölüntüleri, bütün parçaları en çok $k$ olan bölüntüleri kadardır.
:::

::: proof
1. $j \le \lambda_1$ olan her $\lambda'_j$ en az 1'dir, çünkü $\lambda_1 \ge j$. $\lambda_i \ge j + 1$ ise $\lambda_i \ge j$ olur, bu yüzden $\lambda'_j \ge \lambda'_{j+1}$. $\sum_j \lambda'_j$ toplamı, $1 \le j \le \lambda_i$ olan $(i, j)$ ikililerini, yani diyagramın hücrelerini sayar, bu yüzden $n$'dir. $\lambda'$ bölüntüsünün parçaları $\lambda'_1, \dots, \lambda'_{\lambda_1}$'dir ve en büyüğü $\lambda'_1 = \ell$'dir.

2. Parçalar büyükten küçüğe sıralıdır, bu yüzden $\lambda_i \ge j$ olan $i$ değerleri tam olarak $1, \dots, \lambda'_j$'dir. Dolayısıyla $\lambda_i \ge j$ koşulu ancak ve ancak $\lambda'_j \ge i$ ise sağlanır. $(i, j)$ hücresi ancak ve ancak $(j, i)$ hücresi $\lambda'$ diyagramındaysa $\lambda$ diyagramındadır ve $(\lambda')'$ diyagramı, $\lambda$ diyagramıdır. Kendi tersi olan bir fonksiyon birebir örtendir.

3. Madde 1 ve 2 gereğince eşlenik alma, $k$ parçalı bölüntülerden en büyük parçası $k$ olanlara birebir örten bir fonksiyondur. İkinci iddia için 0'dan $k$'ye kadar parça sayıları üzerinden toplayın.
:::

::: lean thm:conjugate-partition
:::

Teorem, bölüntülerin parça sayısına göre üreteç fonksiyonlarını verir. Bölüm 7'ye göre (@eq:gf-partitions-at-most), parçaları en çok $k$ olan bölüntülerin serisi $\prod_{j=1}^{k} \frac{1}{1 - x^j}$'dir ve madde 3 gereğince en çok $k$ parçalı bölüntülerin serisi de budur. En büyük parçası tam olarak $k$ olan bir bölüntü, bir $k$ parçası ile $n - k$'nin parçaları en çok $k$ olan bir bölüntüsünden oluşur. Böylece şunu buluruz:
$$ \sum_{n \ge 0} p_k(n) \, x^n = \frac{x^k}{(1 - x) (1 - x^2) \cdots (1 - x^k)} . $$ {#eq:ptn-parts-series}
$k = 2$ için bu $x^2 / ((1 - x)(1 - x^2))$'dir ve basit kesirlere ayırma yine $\lfloor n/2 \rfloor$ verir.

::: example ex:ptn-self-conjugate (Kendine eşlenik bölüntüler)
$\lambda' = \lambda$ ise bölüntü kendine eşleniktir, yani diyagramı köşegene göre simetriktir. 8'in bölüntüleri arasında bunlar $4 + 2 + 1 + 1$ ve $3 + 3 + 2$'dir. $4 + 2 + 1 + 1$ diyagramını, her biri geriye kalan ilk satırdan ve ilk sütundan oluşan kancalara ayırın: kancalar $7$ ve $1$ hücrelidir. $3 + 3 + 2$ için kancalar $5$ ve $3$ hücrelidir. Simetrik bir kancanın hücre sayısı tek sayıdır ve kancalar küçülür. @exr:ptn-self-conjugate alıştırması bunu, parçaları farklı tek sayılar olan bölüntülerle bir birebir eşlemeye dönüştürür.
:::

::: check chk:ptn-parts
1. $4 + 2 + 1$ bölüntüsünün eşleniğini bulun.
2. @eq:ptn-parts-rule ile tabloyu kullanarak $p_3(11)$ değerini hesaplayın.
3. 6'nın kaç bölüntüsünün en büyük parçası 2'dir? Hepsini yazın.
:::
