---
title: Rastgele seriler
source: content/P3-probability-theory/04-strong-law/01-slaw-random-series.md
source_hash: "38441bc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$ bağımsız rastgele değişkenler olsun ve $S_n = X_1 + \cdots + X_n$ olsun. $\sum_n X_n$ serisine **rastgele seri** (random series) denir: her $\omega$ sonucu için bu bir gerçek sayı serisidir ve yakınsar ya da yakınsamaz. $\{\sum_n X_n \text{ yakınsar}\}$ olayı, sonlu sayıda terim değiştiğinde değişmez, bu yüzden bir kuyruk olayıdır. Kolmogorov 0-1 yasasına (@thm:indep-kolmogorov-01) göre bu olayın olasılığı $0$ ya da $1$'dir. @ex:indep-sign-series örneğindeki seri, bir simülasyonda iki durumu da gösterdi. Bu kısım, iki durumu birbirinden ayıran niceliği bulur.

## Kısmi toplamların ortalamaları ve varyansları

Hilesiz işaretli seri için $X_k = \varepsilon_k a_k$ olsun. Burada $a_k$ sayılardır ve $\varepsilon_k = \pm 1$ bağımsız işaretlerdir. Her kısmi toplamın beklenen değeri $0$'dır. Varyanslar @prop:indep-variance-pairwise gereğince toplanır, bu yüzden varyans şudur:
$$ \operatorname{Var}(S_n) = \sum_{k \le n} a_k^2 . $$

::: example ex:slaw-sign-variances (İşaretli iki seri)
$a_k = 1/k$ için $S_n$'nin varyansı $\sum_{k \le n} 1/k^2$'dir ve $\pi^2/6 = 1.6449$ değerine artarak yakınsar. $a_k = 1/\sqrt{k}$ için varyans $\sum_{k \le n} 1/k$'dir. Bu, $\log n$ gibi büyür ve limiti yoktur.

@fig:slaw-opening içinde birinci serinin yirmi yolu yaklaşık $\pm 2.5$ yayılımla biter. Bu, $\sqrt{1.6449} = 1.28$ standart sapmanın yaklaşık iki katıdır. İkinci seri için $n = 10^5$ iken standart sapma $\sqrt{\sum_{k \le 10^5} 1/k} = \sqrt{12.09} = 3.48$'dir ve sınırsız büyür.
:::

Sınırlı bir varyans tek başına bir yolun yakınsadığını ispatlamaz. Chebyshev eşitsizliği tek bir $S_n$ kısmi toplamının sapmasını sınırlar. Oysa yakınsaklık, belli bir yerden sonraki bütün kısmi toplamlar hakkında bir ifadedir. @sec:slaw-maximal hepsini aynı anda sınırlar.

## Limitin dağılımı

Seri hemen hemen kesin yakınsadığında toplamı $S = \sum_n X_n$ bir rastgele değişkendir. $a_k = 1/k$ olan işaretler için $S$'nin dağılımı, rastgele harmonik serinin dağılımıdır.

::: example ex:slaw-harmonic-law (Rastgele harmonik seri)
Program, $12$ tohumuyla $S_{1000} = \sum_{k \le 1000} \varepsilon_k / k$ için $10^5$ örnek çeker. $1000$'den sonraki kuyruğun varyansı $\sum_{k > 1000} 1/k^2 < 0.001$'dir, bu yüzden $S_{1000}$, $S$'ye yakındır. Örneklerin ortalaması $0.0027$, varyansı $1.6427$'dir. Bunlar, kesin değerler olan $0$ ve $\sum_{k \le 1000} 1/k^2 = 1.6439$ değerlerine yakındır. $[-0.05, 0.05]$ aralığına düşen örneklerin oranı $0.1$'e bölününce yoğunluğun $0$'daki değeri $0.254$ olarak kestirilir. $2$ civarında kestirim $0.121$'dir.

@fig:slaw-harmonic histogramı çizer. Yoğunluk $0$ civarında düzdür ve değeri $\frac14$'e yakındır, $\pm 2$'den sonra hızla düşer. Dağılım normal değildir, çünkü varyansı $1.64$ olan bir normal dağılımın $0$'daki yoğunluğu $0.311$'dir.
:::

::: figure fig:slaw-harmonic {fig=p3-slaw-harmonic width=0.8}
Hilesiz işaretli $\sum_{k \le 1000} \varepsilon_k / k$ toplamının $10^5$ örneğinin histogramı ve aynı $\pi^2/6$ varyanslı normal yoğunluk (kesikli çizgi). Histogram $0$ civarında düzdür ve kuyruklarda daha hızlı düşer.
:::

## Bir seri neden güçlü yasayı belirler

Büyük sayılar güçlü yasası ortalamalar hakkında bir ifadedir ve ortalamalar bir seriden gelir. $X_1, X_2, \ldots$ bağımsız olsun ve beklenen değerleri $\mu$ olsun. $Y_k = (X_k - \mu)/k$ koyalım. O zaman
$$ \frac{S_n}{n} - \mu = \frac1n \sum_{k \le n} (X_k - \mu) = \frac1n \sum_{k \le n} k \, Y_k . $$
Kronecker lemması (@lem:slaw-kronecker), $\sum_k Y_k$ yakınsadığı her durumda sağ tarafın $0$'a yakınsadığını söyler. Böylece güçlü yasa, $\sum_k (X_k - \mu)/k$ rastgele serisinin yakınsamasından çıkar. $X_k$'ların varyansı $\sigma^2$ ise bu serinin varyanslar toplamı $\sigma^2 \sum_k 1/k^2 < \infty$ olur, tıpkı işaretli harmonik seride olduğu gibi.

N6, aynı dağılımlı ve sonlu beklenen değerli ikişerli bağımsız değişkenler için güçlü yasayı ispatladı (@thm:fub-strong-law). Bu, P1'deki güçlü yasanın (@thm:strong-law) genel biçimidir. Etemadi'nin ispatı kesme ve alt diziler kullanır. Bu bölüm ise Kolmogorov'un seriler yoluyla yaptığı daha eski ispatı verir. Bu ispat karşılıklı bağımsızlık ister. Karşılığında farklı dağılımlı değişkenleri de kapsar (@thm:slaw-kolmogorov) ve bağımsız terimli her serinin yakınsamasına karar verir (@thm:slaw-three-series).

::: check chk:slaw-random-series
1. Hangi gerçek $a$ değerleri için $\sum_k \operatorname{Var}(\varepsilon_k / k^a)$ sonludur?
2. $X_k$ bağımsız olsun, $\mathbb{P}(X_k = 2^k) = \mathbb{P}(X_k = -2^k) = 2^{-k-1}$ olsun ve diğer durumlarda $X_k = 0$ olsun. $\operatorname{Var}(X_k)$ değerini hesaplayın. $\sum_k X_k$ hemen hemen kesin yakınsar mı?
3. Serinin yakınsaması bir kuyruk olayı olduğu hâlde, $S = \sum_k \varepsilon_k / k$ toplamı neden bir kuyruk değişkeni değildir?
:::
