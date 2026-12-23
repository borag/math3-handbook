---
title: Simetriden testler
source: content/P2-statistics/08-rank-permutation-tests/01-perm-symmetry.md
source_hash: "5b7e5f15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5 ve 6'daki testler [[p-value|p-değerlerini]] bir modelden hesaplar: normal bir dağılım, bir binom dağılımı, büyük bir örneklem. Bu bölüm, [[significance-level|düzeyi]] her sürekli dağılım için geçerli olan testler kurar. Bu testler tek bir varsayım ister: [[null-hypothesis]] altında verinin bir simetrisi. Bu kısım bu simetriyi ve onun ilk sonucunu ifade eder.

## Değiştirilebilir değişkenler

::: definition def:perm-exchangeable (Değiştirilebilir değişkenler)
$\{1, \dots, N\}$ kümesinin her $\pi$ permütasyonu için $(Z_{\pi(1)}, \dots, Z_{\pi(N)})$ vektörü $(Z_1, \dots, Z_N)$ ile aynı ortak dağılıma sahipse $Z_1, \dots, Z_N$ rastgele değişkenlerine **değiştirilebilir** (exchangeable) denir.
:::

::: lean def:perm-exchangeable
:::

Bir [[iid-sample|b.a.d. örneklem]] değiştirilebilirdir, çünkü ortak dağılımı eşit çarpanların çarpımıdır ve çarpanların sırası değişince çarpım değişmez. Karşıtı doğru değildir. İçinde $r$ kırmızı ve $N - r$ beyaz bilye olan bir torbadan geri koymadan $N$ bilye çekin ve $i$. çekiliş kırmızı olduğunda $Z_i = 1$ olsun. Renklerin her sırası aynı olasılığa sahiptir, bu yüzden $Z_i$ değişkenleri değiştirilebilirdir; ama $P(Z_2 = 1 \mid Z_1 = 1) = \frac{r - 1}{N - 1}$ olasılığı $P(Z_2 = 1) = \frac{r}{N}$ olasılığından farklıdır. İlk $m$ çekilişteki kırmızı bilye sayısı [[hypergeometric-distribution|hipergeometrik dağılıma]] sahiptir (@def:hypergeometric).

Bir $z = (z_1, \dots, z_N)$ vektörü ve bir $\pi$ permütasyonu için $z \circ \pi = (z_{\pi(1)}, \dots, z_{\pi(N)})$ yazın. O zaman her $\pi$ için $Z \circ \pi$, $Z$ ile aynı dağılıma sahipse $Z$ değiştirilebilirdir.

## Ranklar

::: definition def:perm-rank (Ranklar)
$z_i$ değerinin $z_1, \dots, z_N$ arasındaki rankı $r_i = \#\{j : z_j \le z_i\}$ sayısıdır. $z_i$ değerleri birbirinden farklı olduğunda $r = (r_1, \dots, r_N)$ vektörü $\{1, \dots, N\}$ kümesinin bir permütasyonudur ve $z_i$, $r_i$'inci en küçük değerdir. Veriye yalnızca rankları aracılığıyla bağlı olan bir [[test-statistic|test istatistiğine]] **rank istatistiği** (rank statistic) denir.
:::

::: lean def:perm-rank
:::

4.1, 0.5, 2.7 değerlerinin rankları 3, 1, 2'dir. Değerler eşit olduğunda her birine kapladıkları rankların ortalamasını, yani ortalama rankını veririz: 3, 1, 4, 1, 5 değerlerinin rankları 3, 1.5, 4, 1.5, 5'tir. Her değere logaritma ya da birim değişikliği gibi artan bir dönüşüm uyguladığımızda bir rank istatistiği değişmez.

::: theorem thm:perm-ranks-uniform (Ranklar düzgündür)
$Z_1, \dots, Z_N$ değiştirilebilir olsun ve $i \ne j$ için $P(Z_i = Z_j) = 0$ olsun. O zaman $R$ rank vektörü $\{1, \dots, N\}$ kümesinin $N!$ permütasyonu üzerinde düzgündür: her $r$ permütasyonu için $P(R = r) = \frac{1}{N!}$. Bu, sürekli bir dağılımdan alınan b.a.d. bir örneklem için geçerlidir.
:::

::: proof
Olasılık 1 ile değerler birbirinden farklıdır, bu yüzden $R$ bir permütasyondur. Değerlerin sırasını değiştirmek rankların da yerini değiştirir: $Z \circ \sigma$ vektörünün rank vektörü $R \circ \sigma$ olur. $r$ ve $\sigma$ permütasyonlarını sabitleyin. $Z \circ \sigma$, $Z$ ile aynı dağılıma sahip olduğundan onun rank vektörü $R$ ile aynı dağılıma sahiptir ve şu eşitlik geçerlidir:
$$ P(R = r) = P(R \circ \sigma = r) = P(R = r \circ \sigma^{-1}) . $$
$\sigma$ bütün permütasyonları dolaşırken $r \circ \sigma^{-1}$ de bütün permütasyonları dolaşır. Böylece $R$'nin $N!$ değerinin hepsi aynı olasılığa sahiptir ve bu olasılık $\frac{1}{N!}$'dir.

Sürekli bir $F$ dağılımından alınan b.a.d. bir örneklem değiştirilebilirdir ve $i \ne j$ için bağımsızlık $P(Z_i = Z_j) = \int P(Z_j = x) \, dF(x) = 0$ verir, çünkü $F$'nin atomu yoktur.
:::

::: lean thm:perm-ranks-uniform
:::

Demek ki her $R_i$ rankı $\{1, \dots, N\}$ kümesi üzerinde düzgündür; ortalaması $\frac{N+1}{2}$, varyansı $\frac{N^2 - 1}{12}$'dir. Bir rank istatistiğinin hipotez altındaki dağılımı her sürekli dağılım için aynıdır: bu dağılım permütasyonlar üzerinde bir sayımdır. Ranklara dayanan testlere bu nedenle dağılımdan bağımsız testler denir.

## Permütasyon dağılımı

Değiştirilebilirlik, rankların söyleyebileceğinden fazlasını söyler. Verideki değerler verildiğinde, bu değerlerin her dizilişi eşit olasılıklıdır.

::: definition def:perm-permutation-distribution (Permütasyon dağılımı)
$T$, $N$ değerden oluşan bir vektörün bir istatistiği ve $z$ veri olsun. $z$ sabit tutulurken $N!$ permütasyon arasından düzgün olarak çekilen bir $\Pi$ permütasyonu için $T(z \circ \Pi)$ değişkeninin dağılımına $T$'nin **permütasyon dağılımı** (permutation distribution) denir.
:::

::: lean def:perm-permutation-distribution
:::

Permütasyon dağılımı, veriden bir sayımla hesaplayabileceğimiz bir dağılımdır. Veri bir hipotez altında değiştirilebilir olduğunda bu dağılım, verinin değerleri verildiğinde $T$'nin dağılımıdır (bir testin bundan neye ihtiyaç duyduğunu Kısım 5 ispatlar). Fisher bu fikri deney tasarımının temeli yaptı: deneyi yapan kişi işlemleri rastgele atar ve rastgele atama simetriyi yaratır.

::: example ex:perm-tea (Çay tadan hanım)
Bir hanım, bir fincana önce sütün mü çayın mı konduğunu ayırt edebildiğini iddia ediyor. Fisher'ın testi ona rastgele bir sırayla, her türden 4 tane olmak üzere 8 fincan verir ve hanım önce süt konan 4 fincanı seçmelidir [@fisher1935, Bölüm II]; @ex:hyt-tea örneğindeki gibi. Ayırt edemiyorsa seçimi 4 fincanlık $\binom{8}{4} = 70$ kümeden biridir ve rastgele sıra her kümenin doğru küme olma olasılığını eşit yapar. Doğru bildiği fincan sayısı hipergeometrik dağılıma sahiptir: $P(4) = \frac{1}{70} = 0.014$ ve $P(3) = \frac{16}{70}$. 0.05 düzeyinde yalnızca tam puan kanıt sayılır.
:::

Rastgele atama S22'nin ilk bölümünde, bir deneyin niçin bir nedeni gösterebildiğinin gerekçesi olarak karşımıza çıkmıştı. Burada onun ikinci kullanımı görülüyor: rastgele atama, evren için hiçbir model olmadan teste dağılımını verir. Bölümün geri kalanı simetriyi üç biçimde kullanır. Kısım 2 ve 3 işaretleri değiştirir, Kısım 4 ve 6 rankları permüte eder, Kısım 5 ise değerlerin kendilerini permüte eder.

::: check chk:perm-symmetry
1. 2.5, 7.1, 0.3, 7.1, 4.0 değerlerinin ranklarını bulun.
2. Büyüklüğü 5 olan sürekli b.a.d. bir örneklem için $P(R_1 = 1, R_2 = 2)$ kaçtır?
3. Sabit olmayan bir $X$ rastgele değişkeni için $Z_1 = X$ ve $Z_2 = 2X$ değiştirilebilir midir?
:::
