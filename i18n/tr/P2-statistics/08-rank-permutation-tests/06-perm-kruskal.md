---
title: Birkaç grup ve rank korelasyonu
source: content/P2-statistics/08-rank-permutation-tests/06-perm-kruskal.md
source_hash: "4600fc81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rank toplamı testi iki grubu karşılaştırır. Aynı fikir $k$ grubu karşılaştırır ve iki değişkenin birlikte nasıl değiştiğini de ölçer. Bu kısım Kruskal ve Wallis'in testini, Spearman ve Kendall'ın rank korelasyonlarını ve bir bağımsızlık permütasyon testini verir.

## Kruskal-Wallis testi

$i = 1, \dots, k$ için $i$. grupta $n_i$ değer, toplamda $N = n_1 + \dots + n_k$ değer olsun ve bütün grupların tek bir sürekli dağılımdan geldiği hipotezini test edin. Birleştirilmiş $N$ değeri sıralayın ve $i$. gruptaki rank ortalaması $\bar R_i$ olsun. $H_0$ altında her $\bar R_i$, genel ortalama rank olan $\frac{N+1}{2}$'ye yakındır.

::: definition def:perm-kruskal-wallis (Kruskal-Wallis istatistiği)
Kruskal-Wallis istatistiği şudur:
$$ H = \frac{12}{N(N+1)} \sum_{i=1}^k n_i \Bigl(\bar R_i - \frac{N+1}{2}\Bigr)^2 . $$
**Kruskal-Wallis testi** (Kruskal-Wallis test), büyük $H$ değerlerinde $H_0$'ı reddeder.
:::

::: lean def:perm-kruskal-wallis
:::

$k = 2$ için $H$, standartlaştırılmış rank toplamının karesidir: $\frac{(W - E W)^2}{\operatorname{Var} W}$. Genel olarak $H$ bir rank istatistiğidir; bu yüzden sıfır dağılımı her sürekli dağılım için aynıdır ve bir program onu rankları permüte ederek hesaplayabilir. Ortalaması ve limiti basittir.

::: proposition prop:perm-kruskal-wallis-limit ($H$'nin ortalaması ve limiti) {lean="none: needs the central limit theorem for samples without replacement; Mathlib does not have it"}
$H_0$ altında, eşitlik yoksa, $E H = k - 1$ olur. Her $n_i \to \infty$ iken $H$, $\chi^2(k - 1)$ [[chi-squared-distribution|ki-kare dağılımına]] dağılımda yakınsar.
:::

::: proof
Ortalamayı ispatlıyor, limiti ise yalnızca ifade ediyoruz [@kruskal1952]. $i$. gruptaki ranklar, $\{1, \dots, N\}$ kümesinden geri koymadan yapılan $n_i$ çekiliştir. @prop:perm-rank-sum-moments ispatında bulunan iki rankın $-\frac{N+1}{12}$ kovaryansıyla şu bulunur:
$$ \operatorname{Var} \bar R_i = \frac{1}{n_i^2} \Bigl( n_i \frac{N^2-1}{12} - n_i (n_i - 1) \frac{N+1}{12} \Bigr) = \frac{(N+1)(N - n_i)}{12 \, n_i} . $$
$E \bar R_i = \frac{N+1}{2}$ olduğundan bu, $E(\bar R_i - \frac{N+1}{2})^2$ değeridir. Dolayısıyla $E H = \frac{12}{N(N+1)} \sum_i \frac{(N+1)(N - n_i)}{12} = \frac1N \sum_i (N - n_i) = k - 1$ olur.
:::

::: example ex:perm-three-groups (Üç gübre)
Tom, Ayşe ve Kenji domates tarhlarında birer gübre deniyor ve her tarhın ürününü kilogram olarak kaydediyor (simülasyon, tohum 81):

- Tom: 21.1, 21.6, 18.6, 21.0, 22.5, 20.1;
- Ayşe: 24.7, 24.3, 21.5, 23.3, 23.2;
- Kenji: 26.2, 24.1, 19.9, 24.3, 24.9, 23.9.

İki 24.3 değeri 13.5 ortalama rankını paylaşır. Rank toplamları 28, 53.5 ve 71.5'tir; bu yüzden rank ortalamaları, genel ortalama olan 9'a karşı 4.67, 10.70 ve 11.92'dir (@fig:perm-kruskal). Buradan $H = 6.99$ bulunur ve $\chi^2(2)$ dağılımı $e^{-H/2} = 0.030$ p-değerini verir. Rankların $B = 9999$ ile bir Monte Carlo permütasyon testi (tohum 82) 0.021 verir.
:::

::: figure fig:perm-kruskal {fig=p2-perm-kruskal width=0.82}
@ex:perm-three-groups örneğindeki üç grubun ürünleri (solda) ve 17 değerlik birleştirilmiş örneklemdeki rankları (sağda). Kısa çubuklar 4.67, 10.70 ve 11.92 rank ortalamalarıdır, kesikli çizgi ise genel ortalama rank olan 9'dur.
:::

Bölüm 11 grupların ortalamalarını varyans analizinin $F$ testiyle karşılaştırır. Kruskal-Wallis testi onun rank sürümüdür; aynı işe yarar ve normal model gerektirmez.

## Rank korelasyonu

$(X_1, Y_1), \dots, (X_n, Y_n)$ çiftleri için [[correlation|korelasyon]], noktaların bir doğruya ne kadar yakın durduğunu ölçer. Ranklar daha geniş bir şeyi ölçer: ilişkinin monoton bir ilişkiye ne kadar yakın olduğunu. $X_i$'nin $X$ değerleri arasındaki rankı $R_i$, $Y_i$'nin $Y$ değerleri arasındaki rankı $S_i$ olsun.

::: definition def:perm-spearman (Spearman ve Kendall rank korelasyonları)
$(R_i, S_i)$ çiftlerinin korelasyonuna **Spearman rank korelasyonu** (Spearman rank correlation) denir ve $\rho_s$ ile gösterilir. $i < j$ olan çiftlere, $(X_i - X_j)(Y_i - Y_j) > 0$ olduğunda uyumlu, bu çarpım negatif olduğunda uyumsuz deyin. $C$ uyumlu ve $D$ uyumsuz çift ile $\tau = \frac{C - D}{n(n-1)/2}$ sayısına **Kendall tau** (Kendall's tau) denir.
:::

::: lean def:perm-spearman
:::

İkisi de $[-1, 1]$ aralığındadır ve $Y$, $X$'in artan bir fonksiyonu olduğunda, fonksiyon eğri olsa bile, ikisi de 1'e eşittir. Eşitlik yoksa $\sum_i R_i = \sum_i S_i = \frac{n(n+1)}{2}$ ve $\sum_i R_i^2 = \sum_i S_i^2 = \frac{n(n+1)(2n+1)}{6}$ olur. $d_i = R_i - S_i$ ile bu şu formülü verir:
$$ \rho_s = 1 - \frac{6 \sum_i d_i^2}{n(n^2 - 1)} . $$ {#eq:perm-spearman-d}

::: example ex:perm-curved (Eğri bir ilişki)
On çift $Y = e^X$ artı gürültü olarak simüle edildi (tohum 83). Korelasyon $r = 0.846$, Spearman'ın $\rho_s$ değeri 0.809 ve Kendall'ın $\tau$ değeri 0.674'tür (@fig:perm-spearman). $y = 33.9$ olan nokta $r$'yi yukarı çeker. Ranklarda ise o, tepede bir basamak daha yukarıdadır, o kadar.
:::

::: figure fig:perm-spearman {fig=p2-perm-spearman width=0.82}
Solda: @ex:perm-curved örneğindeki on çift; eğri ve artan, bir noktası ötekilerin çok üstünde olan bir bulut. Sağda: aynı çiftler $(R_i, S_i)$ rankları olarak; $10 \times 10$ ızgarada köşegenin yakınından tırmanıyorlar. Uzak nokta sağ üst köşededir, bir öncekinin bir basamak üstünde.
:::

## Bir bağımsızlık permütasyon testi

Çiftler b.a.d. ise ve $X$, $Y$'den bağımsızsa, $X$ değerleri verildiğinde $Y$ değerleri b.a.d. bir örneklem, dolayısıyla değiştirilebilirdir. Bu yüzden $Y$ değerlerinin $X$ değerlerine her atanışı eşit olasılıklıdır ve @thm:perm-exact-level, $Y$ değerlerinin permütasyonlarıyla uygulanır. Bağımlılığın herhangi bir ölçüsü istatistik olarak kullanılabilir. $H_0$ altında $\rho_s$'nin ortalaması 0, varyansı $\frac{1}{n-1}$'dir (@exr:perm-spearman-null). @ex:perm-curved örneğinin verisi için $9999$ permütasyon (tohum 84) 67 durumda $|\rho_s| \ge 0.809$ verir ve $\hat p = \frac{68}{10\,000} = 0.0068$ olur.

::: check chk:perm-kruskal
1. 2'şer değerlik üç grubun rank toplamları 3, 7 ve 11'dir. $H$'yi bulun.
2. Beş çiftin rankları $(1, 2), (2, 1), (3, 3), (4, 5), (5, 4)$'tür. @eq:perm-spearman-d ile $\rho_s$'yi bulun.
3. Madde 2'deki çiftler için $C$, $D$ ve $\tau$'yu bulun.
:::
