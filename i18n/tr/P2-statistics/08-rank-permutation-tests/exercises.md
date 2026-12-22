---
title: Alıştırmalar
source: content/P2-statistics/08-rank-permutation-tests/exercises.md
source_hash: "4a6e40eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:perm-sign-small {level=1}
Kenji okula giden iki yolu 12 gün boyunca, her gün iki yolu da süre tutarak karşılaştırıyor. Yeni yol 9 gün daha hızlı, 3 gün daha yavaş.

1. “Ortancada fark yok” hipotezi için işaret testinin iki yönlü p-değerini bulun.
2. İki yönlü işaret testinin 0.05 düzeyinde reddetmesi için 12 günün kaçı bir yoldan yana olmalıdır? Bu testin kesin düzeyini bulun.
:::

::: exercise exr:perm-rank-sum-small {level=1}
İki örneklem $x = (1.8, 3.1, 2.4)$ ve $y = (2.9, 4.0, 3.6, 5.2)$ olsun.

1. 7 değeri birlikte sıralayın. $y$ örnekleminin $W$ rank toplamını ve $x_i < y_j$ olan çiftlerin $U$ sayısını bulun ve @prop:perm-u-pairs önermesini doğrulayın.
2. $x$ örnekleminin $W_x$ rank toplamını bulun. 7 rank arasından toplamı en çok $W_x$ olan 3 ranklık alt kümeleri listeleyin ve “$y$ daha büyük olma eğiliminde” için kesin tek yönlü p-değerini bulun.
:::

::: exercise exr:perm-spearman-five {level=1}
Beş öğrenci ders çalışma saatlerini, $x = (2, 3, 5, 6, 8)$, ve notlarını, $y = (61, 58, 70, 66, 79)$, bildiriyor.

1. $\rho_s$'yi ve Kendall'ın $\tau$'sunu bulun.
2. Verinin Pearson korelasyonu $r = 0.901$'dir. Bir yazım hatası 79 notunu 790'a çeviriyor. $r$, $\rho_s$ ve $\tau$'dan hangileri değişir?
:::

::: exercise exr:perm-signed-rank-four {level=2}
1. $n = 4$ için 16 işaret örüntüsünü listeleyin ve $W^+$'nın $0, 1, \dots, 10$ üzerindeki sıfır dağılımının $\frac{1}{16}(1, 1, 1, 2, 2, 2, 2, 2, 1, 1, 1)$ olduğunu gösterin.
2. @prop:perm-signed-rank-moments önermesindeki ortalamayı ve varyansı bu dağılım üzerinde doğrulayın.
3. $n = 4$ ile 0.05 düzeyindeki hiçbir iki yönlü işaretli rank testinin hiçbir zaman reddetmediğini gösterin. Reddedebilen bir testin var olduğu en küçük $n$ kaçtır?
:::

::: exercise exr:perm-rank-moments {level=2}
$(R_1, \dots, R_N)$, @thm:perm-ranks-uniform teoremindeki gibi $1, \dots, N$'nin permütasyonları üzerinde düzgün olsun.

1. $E R_i = \frac{N+1}{2}$ ve $\operatorname{Var} R_i = \frac{N^2 - 1}{12}$ olduğunu gösterin.
2. $\sum_i R_i = \frac{N(N+1)}{2}$ eşitliğini kullanarak $i \ne j$ için $\operatorname{Cov}(R_i, R_j) = -\frac{N+1}{12}$ olduğunu gösterin.
3. @prop:perm-rank-sum-moments önermesindeki $W$ rank toplamının ortalamasını ve varyansını çıkarın.
:::

::: exercise exr:perm-hodges-lehmann {level=2}
Beş eşli fark $1.1, -0.4, 2.3, 0.7, 1.5$ olsun.

1. 15 Walsh ortalamasını listeleyin ve Hodges-Lehmann kestirimini bulun. Onu ortalama ve ortancayla karşılaştırın.
2. $W^+$'yı ve $\theta = 0$ hipotezinin $\theta > 0$ karşısında işaretli rank testinin kesin tek yönlü p-değerini bulun.
:::

::: exercise exr:perm-median-interval {level=2}
1. $n = 15$ için $[X_{(4)}, X_{(12)}]$ aralığının ortanca için güveni $0.965$ olan bir güven aralığı olduğunu ve $[X_{(5)}, X_{(11)}]$ aralığının güveninin $0.882$ olduğunu gösterin.
2. @ex:perm-darwin örneğindeki Darwin farkları için birinci aralığı bulun ve işaretli rank testinin aralığıyla karşılaştırın.
:::

::: exercise exr:perm-two-sample-three {level=2}
3'er değerlik iki örneklem $x = (12, 15, 19)$ ve $y = (8, 10, 11)$ olsun.

1. $\bar x - \bar y$ için tek yönlü ve iki yönlü permütasyon p-değerlerini bulun.
2. Rank toplamı testinin burada aynı p-değerlerini verdiğini gösterin. 20 bölünüşe dayanan hiçbir iki yönlü testin neden 0.1'in altında bir p-değerine ulaşamayacağını açıklayın.
:::

::: exercise exr:perm-kw-two-groups {level=2}
@def:perm-kruskal-wallis tanımında büyüklükleri $m$ ve $n$, $N = m + n$ olan $k = 2$ grup alın. İkinci grubun rank toplamı $W$ olsun.

1. $n_1 (\bar R_1 - \frac{N+1}{2}) + n_2 (\bar R_2 - \frac{N+1}{2}) = 0$ olduğunu gösterin.
2. @prop:perm-rank-sum-moments önermesindeki momentlerle $H = \frac{(W - E W)^2}{\operatorname{Var} W}$ olduğunu çıkarın. Demek ki iki grup için Kruskal-Wallis testi, normal yaklaşımlı iki yönlü rank toplamı testidir.
:::

::: exercise exr:perm-ks-small {level=2}
1. $m = n = 2$ için birleştirilmiş örneklemin 6 sıralanışını listeleyin ve $D_{2,2}$'nin sıfır dağılımını bulun.
2. $m = n = 3$ için $P(D_{3,3} = 1) = \frac{2}{20}$, $P(D_{3,3} = \frac23) = \frac{10}{20}$ ve $P(D_{3,3} = \frac13) = \frac{8}{20}$ olduğunu gösterin.
:::

::: exercise exr:perm-compute {level=2 compute=true}
`examples/P2/rank` paketini kullanın.

1. $n = 8, 10, 15, 20$ için `SignedRankNull` ile $P(W^+ \le c) \le 0.025$ olan en büyük $c$'yi bulun. $c$'yi $\frac{n(n+1)}{4} - 1.96 \sqrt{\frac{n(n+1)(2n+1)}{24}}$ normal değeriyle karşılaştırın.
2. Aynısını $m = 5, 8, 10$ için `RankSumNull(m, m)` ile $U$ için yapın.
3. Aynı dağılıma sahip, büyüklüğü 5 olan 2000 normal örneklem çifti çekin ve her birinde `AbsDiffMeans` ve $B = 99$ ile `PermutationTest` çalıştırın. $\hat p \le 0.05$ olasılığını kestirin.
:::

::: exercise exr:perm-spearman-null {level=3}
$X$ ve $Y$ sürekli dağılımlı ve bağımsız olsun ve $(X_i, Y_i)$ b.a.d. kopyalar olsun.

1. $\rho_s = \frac{12}{n(n^2 - 1)} \sum_i \bigl(R_i - \frac{n+1}{2}\bigr)\bigl(S_i - \frac{n+1}{2}\bigr)$ olduğunu ve bağımsızlık altında $S$ ranklarının düzgün ve $R$ ranklarından bağımsız olduğunu gösterin.
2. @exr:perm-rank-moments alıştırmasını kullanarak $E \rho_s = 0$ ve $\operatorname{Var} \rho_s = \frac{1}{n - 1}$ olduğunu gösterin.
3. $n = 10$ olan @ex:perm-curved örneğinin verisi için $\rho_s \sqrt{n - 1}$ değerini normal kantille ve $0.0068$ permütasyon p-değeriyle karşılaştırın.
:::

::: exercise exr:perm-randomized-level {level=3}
$n = 9$ ile iki yönlü işaret testinin düzeyleri $0.039$ ve $0.180$'dir (@pit:perm-discrete-level).

1. $S \in \{0, 1, 8, 9\}$ için reddeden ve $S \in \{2, 7\}$ için $\gamma$ olasılığıyla reddeden testin düzeyinin tam olarak $0.05$ olmasını sağlayan $\gamma$'yı bulun.
2. Bu türden bir [[randomized-test|rastgeleleştirilmiş testin]] (@def:hyt-randomized) her $\alpha$ ve her $n$ için var olduğunu gösterin.
3. Aynı veriye sahip iki analist bu testle farklı kararlara varabilir. Kesin düzeyin buna değip değmediğini tartışın.
:::

::: exercise exr:perm-are-laplace {level=3}
@prop:perm-are-sign önermesini ve @eq:perm-are-wilcoxon eşitliğini kullanın.

1. $f(x) = \frac12 e^{-|x|}$ Laplace yoğunluğu için işaret testinin $t$ testine göre etkinliğinin 2, Wilcoxon testininkinin $\frac32$ olduğunu gösterin.
2. $[-\frac12, \frac12]$ üzerindeki düzgün yoğunluk için iki etkinliğin $\frac13$ ve 1 olduğunu gösterin.
3. @chk:perm-efficiency içindeki lojistik yoğunluk için $\int f^2 = \frac16$'dır. Wilcoxon testinin etkinliğini bulun.
:::

::: exercise exr:perm-wilcoxon1945 {level=4 source=wilcoxon1945}
Wilcoxon rank toplamı testini aynı $n$ büyüklüğündeki iki örneklem için verdi ve sıfır dağılımını sayarak buldu [@wilcoxon1945].

1. Örneklemlerden birinin rank toplamının sıfır dağılımının $\frac{n(2n+1)}{2}$ etrafında simetrik olduğunu gösterin.
2. $n = 5$ için 10 rank arasından toplamı en çok 17 ve en çok 19 olan 5 ranklık alt kümeleri sayın. Tek yönlü p-değerlerini bulun.
3. Wilcoxon eşit değerlere ranklarının ortalamasını verdi. Ortalama rankların bütün rankların $\frac{N(N+1)}{2}$ toplamını koruduğunu ve tek bir değerin rankının varyansını azalttığını gösterin.
:::

::: exercise exr:perm-mann-whitney {level=4 source=mann1947}
Mann ve Whitney eşit olmayan örneklem büyüklükleri için $U$'nun sıfır dağılımını bir özyinelemeyle buldu ve $U$'nun asimptotik olarak normal olduğunu ispatladı [@mann1947]. $U = \#\{(i, j) : X_i < Y_j\}$ ile $H_0$ altında $p_{m,n}(u) = P(U = u)$ olsun.

1. $N = m + n$ değerin en büyüğünün bir $X$ mi yoksa bir $Y$ mi olduğuna koşullayarak şunu gösterin:
$$ p_{m,n}(u) = \frac{m}{N} \, p_{m-1,n}(u) + \frac{n}{N} \, p_{m,n-1}(u - m) . $$
2. Özyinelemeyi ve $N$ üzerinde tümevarımı kullanarak $E U = \frac{mn}{2}$ ve $\operatorname{Var} U = \frac{mn(N+1)}{12}$ olduğunu ispatlayın.
3. Özyinelemeyi @alg:perm-rank-sum-null algoritmasındakiyle karşılaştırın.
:::

::: exercise exr:perm-hodges-lehmann-source {level=4 source=hodges1956}
Hodges ve Lehmann @thm:perm-hodges-lehmann-bound teoremindeki sınırı ispatladı ve etkinliğin ne kadar büyük olabileceğini sordu [@hodges1956].

1. $\varphi$ standart normal yoğunluk, $\varphi_c(x) = \frac1c \varphi(\frac xc)$ ve $0 < \varepsilon < 1$ olmak üzere $f_c = (1 - \varepsilon)\varphi + \varepsilon \varphi_c$ olsun. $\int f_c^2 \ge \frac{(1 - \varepsilon)^2}{2\sqrt\pi}$ olduğunu gösterin.
2. $c \to \infty$ iken Wilcoxon testinin $t$ testine göre etkinliğinin sonsuza ıraksadığını çıkarın.
3. Wilcoxon testinin işaret testine göre etkinliğinin $\frac{3 (\int f^2)^2}{f(0)^2}$ olduğunu gösterin ve bunu normal ve düzgün dağılımlar için bulun.
:::

## Konuşalım

- Bir rank testi değerlerin büyüklüklerini atar ve sıralanışlarını tutar. Büyüklüklerin bir rank testinin yanıltacağı kadar önemli olduğu bir çalışmayı ve güvenilebilecek tek şeyin sıralanış olduğu bir çalışmayı tartışın.
- Sara'nın fasulyelerinin permütasyon testi, onun bitkileri rastgele seçmesine dayanır. Gübreyi pencereye en yakın 4 bitkiye vermiş olsaydı neyin değişeceğini tartışın.
- Aynı verinin iki testi 0.041 ve 0.075 p-değerlerini veriyor. Bir raporun ne söylemesi gerektiğini ve testi neden veriye bakmadan önce belirlemesi gerektiğini grupça tartışın.
