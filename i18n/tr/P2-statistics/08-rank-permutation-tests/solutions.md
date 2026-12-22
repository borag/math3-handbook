---
title: Çözümler
source: content/P2-statistics/08-rank-permutation-tests/solutions.md
source_hash: "2500fbcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:perm-symmetry
1. Sıralanınca değerler 0.3, 2.5, 4.0, 7.1, 7.1 olur ve iki 7.1 değeri 4 ve 5 ranklarını paylaşır. Ranklar $2, 4.5, 1, 4.5, 3$'tür.
2. Öteki üç rank $3! = 6$ dizilişten herhangi birinde olabilir, bu yüzden olasılık $\frac{6}{120} = \frac{1}{20}$'dir.
3. Hayır. Değiştirilebilir değişkenler aynı dağılıma sahiptir ve $X$ ile $2X$ ancak her $k$ için $P(|X| > t) = P(|X| > 2^k t)$ ise aynı dağılıma sahiptir; bu da $X = 0$ olmasını gerektirir.
:::

::: answer chk:perm-sign
1. $P(S \ge 10) = \frac{66 + 12 + 1}{4096} = \frac{79}{4096} = 0.019$, bu yüzden iki yönlü p-değeri $0.039$'dur.
2. $1 - 2 \cdot \frac{1}{32} = 0.9375$.
3. On farktan biri 0'dır. Onun işareti yoktur, bu yüzden test onu atar.
:::

::: answer chk:perm-signed-rank
1. 1 ve 2 ranklarının işaretleri, her biri $\frac14$ olasılıklı $W^+ = 0, 1, 2, 3$ değerlerini verir.
2. 0.4, 1.5, 2.2, 3.1 mutlak değerlerinin rankları 1'den 4'e kadardır, bu yüzden $W^+ = 1 + 3 + 4 = 8$ olur. $-1.5$'i içeren Walsh ortalamaları $-1.5$, $-0.55$, $0.35$ ve $0.8$'dir.
3. $W^+$'nın sıfır dağılımı, işaretlerin $|D_i|$ büyüklüklerinden bağımsız hilesiz para atışları olmasını gerektirir; bu, $D$'nin dağılımı $m_0$ etrafında simetrik olduğunda geçerlidir. İşaret testi yalnızca işaretleri kullanır ve $P(D > m_0) = \frac12$, ortancası $m_0$ olan her dağılım için geçerlidir.
:::

::: answer chk:perm-rank-sum
1. Sırayla: 2.0 ($y$), 3.1 ($x$), 4.2 ($y$), 5.4 ($x$), 6.6 ($y$). Bu yüzden $W = 1 + 3 + 5 = 9$ ve $U = 2 + 1 = 3$ olur ve $W = U + \frac{3 \cdot 4}{2} = 9$.
2. $E W = \frac{10 \cdot 21}{2} = 105$ ve $\operatorname{Var} W = \frac{100 \cdot 21}{12} = 175$, bu yüzden standart sapma $13.2$'dir.
3. İki: $xyyx$ ve $yxxy$.
:::

::: answer chk:perm-permutation
1. $\{5, 7\}, \{5, 1\}, \{5, 2\}, \{7, 1\}, \{7, 2\}, \{1, 2\}$ $x$ grupları $4.5, -1.5, -0.5, 0.5, 1.5, -4.5$ farklarını verir. Yalnızca gözlenen bölünüş 4.5'e ulaşır, bu yüzden p-değeri $\frac16$'dır.
2. $\frac{1}{20} = 0.05$.
3. Yaklaşık $\sqrt{0.04 \cdot 0.96 / 999} = 0.0062$.
:::

::: answer chk:perm-kruskal
1. $H = \frac{12}{42} \cdot \frac{9 + 49 + 121}{2} - 21 = 25.571 - 21 = 4.571$.
2. Farklar $-1, 1, 0, -1, 1$'dir, bu yüzden $\sum d_i^2 = 4$ ve $\rho_s = 1 - \frac{24}{120} = 0.8$ olur.
3. 1 ile 2 ve 4 ile 5 noktalarının çiftleri uyumsuzdur. Böylece $D = 2$, $C = 8$ ve $\tau = \frac{6}{10} = 0.6$ olur.
:::

::: answer chk:perm-ks
1. $F_1$, $u$'nun altında 0, $u$'dan itibaren 1'dir. $F_0(x) = x$'e en büyük uzaklık ya $u$'dur ($x$, $u$'ya doğru yükselirken) ya da $1 - u$'dur ($x = u$ noktasında). Böylece $P(D_1 \le 0.9) = P(0.1 \le U \le 0.9) = 0.8$ olur.
2. $\sqrt{400} \, D_n > 1.36$, yani $D_n > 0.068$.
3. $F_m(t)$ ve $G_n(t)$, her örneklemin $t$'ye eşit ya da ondan küçük değerlerini sayar. Birleştirilmiş veri noktalarında bu sayılar yalnızca birleştirilmiş örneklemin sıralanışına bağlıdır ve supremuma bir veri noktasında ulaşılır.
:::

::: answer chk:perm-efficiency
1. Yaklaşık $\frac{100}{0.637} = 157$.
2. $f(0) = \frac14$, bu yüzden $4 \sigma^2 f(0)^2 = 4 \cdot \frac{\pi^2}{3} \cdot \frac{1}{16} = \frac{\pi^2}{12} = 0.822$.
3. $fh \ge fg$ eşitsizliği $f > 0$ olan her yerde sağlanmalıdır. $f$ yoğunluğu, $g < 0 = h$ olan $[-\sqrt5, \sqrt5]$ dışına da kütle koyabilir.
:::

## Alıştırmalar

::: solution exr:perm-sign-small
1. $P(S \ge 9) = \frac{220 + 66 + 12 + 1}{4096} = \frac{299}{4096} = 0.073$, bu yüzden iki yönlü p-değeri $0.146$'dır.
2. $P(S \ge 10) = \frac{79}{4096}$ iki yönlü $0.039$ değerini verir, $S = 9$ ise $0.146$ verir. Test 10 ya da daha çok gün bir yoldan yana olduğunda reddeder; kesin düzeyi $0.039$'dur.
:::

::: solution exr:perm-rank-sum-small
1. Sırayla: 1.8, 2.4 ($x$), 2.9 ($y$), 3.1 ($x$), 3.6, 4.0, 5.2 ($y$). Bu yüzden $W = 3 + 5 + 6 + 7 = 21$ ve $U = 4 + 4 + 3 = 11$ olur. Gerçekten $W = 11 + \frac{4 \cdot 5}{2}$.
2. $W_x = 1 + 2 + 4 = 7$. Toplamı en çok 7 olan alt kümeler $\{1, 2, 3\}$ ve $\{1, 2, 4\}$'tür, bu yüzden p-değeri $\frac{2}{35} = 0.057$'dir.
:::

::: solution exr:perm-spearman-five
1. $y$'nin rankları $2, 1, 4, 3, 5$'tir. Farklar $-1, 1, -1, 1, 0$'dır, bu yüzden $\rho_s = 1 - \frac{6 \cdot 4}{120} = 0.8$ olur. 1 ile 2 ve 3 ile 4 çiftleri uyumsuzdur, bu yüzden $\tau = \frac{8 - 2}{10} = 0.6$ olur.
2. Ranklar değişmez, bu yüzden $\rho_s$ ve $\tau$ aynı kalır. Pearson korelasyonu $0.756$'ya düşer.
:::

::: solution exr:perm-signed-rank-four
1. $W^+$, $\{1, 2, 3, 4\}$ kümesinin bir alt kümesinin toplamıdır. 3'ten 7'ye kadar olan toplamların her birinin iki alt kümesi vardır, örneğin $3 = 3 = 1 + 2$; ötekilerin birer alt kümesi vardır.
2. $E W^+ = \frac{80}{16} = 5 = \frac{4 \cdot 5}{4}$ ve $E (W^+)^2 = \frac{520}{16} = 32.5$, bu yüzden varyans $7.5 = \frac{4 \cdot 5 \cdot 9}{24}$'tür.
3. En küçük iki yönlü p-değeri $\frac{2}{16} = 0.125$'tir. Bu genel olarak $\frac{2}{2^n}$'dir ve $n = 6$'dan itibaren en çok 0.05'tir.
:::

::: solution exr:perm-rank-moments
1. $R_i$, $1, \dots, N$ üzerinde düzgündür, bu yüzden $E R_i = \frac{N+1}{2}$ ve $E R_i^2 = \frac{(N+1)(2N+1)}{6}$ olur; bu da $\frac{N^2 - 1}{12}$ verir.
2. Toplam sabittir, bu yüzden $0 = \operatorname{Var} \sum_i R_i = N \operatorname{Var} R_1 + N(N-1) \operatorname{Cov}(R_1, R_2)$ ve $\operatorname{Cov}(R_1, R_2) = -\frac{N+1}{12}$ olur.
3. $W$, $n$ rankın toplamıdır, bu yüzden $E W = \frac{n(N+1)}{2}$ ve $\operatorname{Var} W = n \frac{N^2 - 1}{12} - n(n-1) \frac{N+1}{12} = \frac{mn(N+1)}{12}$ olur.
:::

::: solution exr:perm-hodges-lehmann
1. Sıralanınca Walsh ortalamaları $-0.4$, 0.15, 0.35, 0.55, 0.7, 0.9, 0.95, 1.1, 1.1, 1.3, 1.5, 1.5, 1.7, 1.9, 2.3'tür. Kestirim 8. değerdir: 1.1. Ortalama 1.04, ortanca 1.1'dir.
2. Yalnızca büyüklükçe en küçük değer negatiftir, bu yüzden $W^+ = 15 - 1 = 14$ olur. Yalnızca $W^+ = 14$ ve $15$ bu kadar büyüktür, bu yüzden p-değeri $\frac{2}{32} = 0.0625$'tir.
:::

::: solution exr:perm-median-interval
1. @prop:perm-sign-interval gereğince güven, $S \sim \operatorname{Bin}(15, \frac12)$ ile $1 - 2 P(S \le 3)$'tür ve $P(S \le 3) = \frac{576}{32768}$'dir. Bu $0.965$ verir. $P(S \le 4) = \frac{1941}{32768}$ ile ikinci aralığın güveni $0.882$'dir.
2. Sıralanmış farklar $[x_{(4)}, x_{(12)}] = [8, 49]$ verir. İşaretli rank aralığı $[4.0, 41.5]$ yaklaşık aynı güvene sahiptir ve daha kısadır, çünkü büyüklükleri de kullanır.
:::

::: solution exr:perm-two-sample-three
1. Her $x$ değeri her $y$ değerinden büyüktür, bu yüzden 6 değerin başka hiçbir bölünüşü daha büyük bir $\bar x - \bar y$ vermez. Tek yönlü p-değeri $\frac{1}{20}$, iki yönlüsü ise gözlenen bölünüşten ve onun aynadaki karşılığından gelen $\frac{2}{20} = 0.1$'dir.
2. $x$ rankları 4, 5, 6'dır; bu en büyük rank toplamıdır, bu yüzden p-değerleri aynıdır. Her bölünüş ve onun aynadaki karşılığı aynı $|\bar x - \bar y|$ değerini verir, bu yüzden 20 bölünüşün en az 2'si her zaman gözlenen değere eşit ya da ondan büyüktür.
:::

::: solution exr:perm-kw-two-groups
1. Sol taraf $\sum_i R_i - N \frac{N+1}{2} = 0$'dır.
2. $W = n_2 \bar R_2$ ile madde 1, $n_2 (\bar R_2 - \frac{N+1}{2}) = W - E W = -n_1 (\bar R_1 - \frac{N+1}{2})$ verir. Böylece $\sum_i n_i (\bar R_i - \frac{N+1}{2})^2 = (W - E W)^2 (\frac{1}{n_1} + \frac{1}{n_2}) = \frac{N (W - EW)^2}{mn}$ ve $H = \frac{12 (W - EW)^2}{mn(N+1)}$ olur.
:::

::: solution exr:perm-ks-small
1. $xxyy$ ve $yyxx$ sıralanışları $D = 1$ verir; öteki 4'ü $D = \frac12$ verir. Bu yüzden $P(D_{2,2} = 1) = \frac13$ ve $P(D_{2,2} = \frac12) = \frac23$.
2. $D_{3,3} = 1$ yalnızca $xxxyyy$ ve $yyyxxx$ için olur. İki sayım sıralanış boyunca hiçbir zaman 1'den fazla farklı olmadığında $D_{3,3} = \frac13$ olur; böyle 8 sıralanış vardır. Kalan 10'u $\frac23$ verir.
:::

::: solution exr:perm-compute
1. $c$ değerleri 3, 8, 25 ve 52'dir; $P(W^+ \le c) = 0.020, 0.024, 0.024, 0.024$. Normal değerler 4.0, 8.3, 25.5 ve 52.5'tir; bu yüzden normal yaklaşım $n = 10$'dan itibaren kesin değere yakındır.
2. $U$ için değerler 2, 13 ve 23'tür; olasılıklar $0.016, 0.025, 0.022$'dir. Normal değerler 3.1, 13.3 ve 24.1'dir.
3. Bir çalıştırma $0.0515$ verdi; bu, @prop:perm-monte-carlo-valid önermesinin öngördüğü gibi 0.05'e $\sqrt{0.05 \cdot 0.95 / 2000} = 0.005$ Monte Carlo hatası içinde yakındır.
:::

::: hint exr:perm-spearman-null
Rankların ortalaması $\frac{n+1}{2}$, varyansı $\frac{n^2 - 1}{12}$'dir; bu, madde 1'deki formülü verir. $R$ verildiğinde $S$ vektörü yine düzgündür. Madde 2'de varyansı bir çift toplam olarak açın ve $j \ne i$ için $-\frac{n+1}{12}$ kovaryansını kullanın. Madde 3'te $0.809 \cdot 3 = 2.43$ iki yönlü $0.015$ normal değerini verir.
:::

::: hint exr:perm-randomized-level
$\gamma = \frac{0.05 \cdot 512 - 20}{72} = \frac{7}{90} = 0.078$. Genel olarak $P(\text{kesimin ötesi}) \le \alpha < P(\text{kesim ya da ötesi})$ olacak biçimde kesimi seçin ve $\gamma = \frac{\alpha - P(\text{kesimin ötesi})}{P(\text{kesimde})}$ alın.
:::

::: hint exr:perm-are-laplace
Laplace: $\sigma^2 = 2$, $f(0) = \frac12$, $\int f^2 = \frac14$. Düzgün: $\sigma^2 = \frac1{12}$, $f(0) = 1$, $\int f^2 = 1$. Lojistik: $12 \cdot \frac{\pi^2}{3} \cdot \frac{1}{36} = \frac{\pi^2}{9} = 1.097$.
:::

::: hint exr:perm-wilcoxon1945
Her $r$ rankını $2n + 1 - r$ rankına götürün. 252 alt kümeden toplamı en çok 17 olan 4, en çok 19 olan 12 alt küme vardır; bu yüzden p-değerleri $0.016$ ve $0.048$'dir. Madde 3 için: eşit değerlerden oluşan bir grubun ranklarının ortalamasını almak toplamlarını korur ve kare sapmalar toplamını azaltır.
:::

::: hint exr:perm-mann-whitney
En büyük değer bir $Y$ ise $m$ tane $X_i$ değerinin hepsinin üstündedir ve $U$'ya $m$ ekler. Madde 2 için $E U = \frac mN E U_{m-1,n} + \frac nN (m + E U_{m,n-1})$ eşitliğini ve $E U^2$ için benzerini kullanın.
:::

::: hint exr:perm-hodges-lehmann-source
$f_c^2$'nin bütün terimleri negatif değildir ve $\int \varphi^2 = \frac{1}{2\sqrt\pi}$'dir. Varyans $1 - \varepsilon + \varepsilon c^2$'dir. Madde 3'te @eq:perm-are-wilcoxon eşitliğini @prop:perm-are-sign önermesindeki değere bölün: oran normal dağılım için $\frac32$, düzgün dağılım için 3'tür.
:::
