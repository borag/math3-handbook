---
title: Beklenen kareler ortalaması ve güç
source: content/P2-statistics/11-analysis-of-variance/03-anova-expected.md
source_hash: "e19e3336"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$H_0$ altında iki kareler ortalaması aynı $\sigma^2$ değerini kestirir ve $F$ değeri 1'e yakındır. Ortalamalar farklı olduğunda $\operatorname{MSB}$ büyür. Bu kısım bunun ne kadar büyüdüğünü hesaplar ve sonucu testin gücüne çevirir.

## Kareler ortalamalarının beklenen değerleri

::: theorem thm:anova-expected-mean-squares (Beklenen kareler ortalamaları)
$Y_{ij} = \mu + \alpha_i + \varepsilon_{ij}$ olsun. Burada $\sum_i n_i\alpha_i = 0$ ve hatalar ortalaması 0, varyansı $\sigma^2$ olan korelasyonsuz değişkenlerdir. O zaman şunlar geçerlidir:
$$ \mathbb{E}[\operatorname{MSW}] = \sigma^2 , \qquad \mathbb{E}[\operatorname{MSB}] = \sigma^2 + \frac{1}{k - 1}\sum_{i=1}^k n_i\alpha_i^2 . $$
:::

::: proof
$P$, rankı $r$ olan bir izdüşüm matrisi olsun ve $\mathbf{Y} = \boldsymbol{\mu} + \boldsymbol{\varepsilon}$ olsun. Burada $\mathbb{E}[\boldsymbol{\varepsilon}] = \mathbf{0}$ ve kovaryans $\sigma^2 I$'dır. $P$ simetrik olduğundan ve $P^2 = P$ sağlandığından şu eşitlik geçerlidir:
$$ \mathbb{E}\lVert P\mathbf{Y} \rVert^2 = \lVert P\boldsymbol{\mu} \rVert^2 + 2\boldsymbol{\mu}^{\mathsf T}P\,\mathbb{E}[\boldsymbol{\varepsilon}] + \mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \lVert P\boldsymbol{\mu} \rVert^2 + \sigma^2 \operatorname{tr} P , $$
çünkü $\mathbb{E}[\boldsymbol{\varepsilon}^{\mathsf T}P\boldsymbol{\varepsilon}] = \sum_{a,b} P_{ab}\mathbb{E}[\varepsilon_a\varepsilon_b] = \sigma^2\sum_a P_{aa}$ ve $\operatorname{tr} P = r$ olur. @thm:anova-f-null ispatındaki izdüşümleri kullanın. $P = I - P_T$ için $P\boldsymbol{\mu} = \mathbf{0}$ ve $r = N - k$ olur, dolayısıyla $\mathbb{E}[\operatorname{SSW}] = (N - k)\sigma^2$ bulunur. $P = P_T - P_0$ için $P\boldsymbol{\mu}$, $i$. grubun $n_i$ yerinde $\mu_i - \mu = \alpha_i$ değerini tekrarlar, çünkü $\mu$, $\mu_i$ değerlerinin ağırlıklı ortalamasıdır. Böylece $\lVert P\boldsymbol{\mu} \rVert^2 = \sum_i n_i\alpha_i^2$ ve $r = k - 1$ olur, $\operatorname{MSB}$ formülü de buradan çıkar.
:::

::: lean thm:anova-expected-mean-squares
:::

Teorem normallik gerektirmez. $\operatorname{MSB}$ değerinin, $\sigma^2$ ile etkilerin yayılımının $n_i$ ağırlıklı bir ölçüsünün toplamını kestirdiğini söyler. $F$ değerinin büyük olması bu yüzden $H_0$ aleyhinedir ve ret bölgesinin tek yönlü olmasının nedeni de budur.

::: example ex:anova-ems (Planlanmış bir deney)
Kenji, her biri 10 fideden oluşan dört grup planlıyor. Etkilerin $(-1.5, -0.5, 0.5, 1.5)$ cm ve $\sigma = 2.8$ cm olmasını bekliyor. O zaman $\mathbb{E}[\operatorname{MSB}] = 7.84 + \frac{10 \cdot 5}{3} = 24.5$ olur, $\mathbb{E}[\operatorname{MSW}]$ ise $7.84$'tür. Ortalamaların oranı 3.1'dir. Bu, $\%5$ noktası olan $F_{3,36,0.05} = 2.866$ değerine yakındır, dolayısıyla test etkileri sık sık kaçıracaktır.
:::

## Sabit ve rastgele etkiler

Şimdiye kadarki modelde $\alpha_i$ etkileri sabit sayılardır: Canan dört gübresini kendisi seçti ve soru bu dört gübre hakkındadır. Bazen gruplar, büyük bir grup evreninden alınmış rastgele bir örneklemdir. Örneğin bir tedarikçinin sattığı pek çok tohum partisinden dördü gibi. O zaman soru, veride görünen dört parti hakkında değil, partilerin evreni hakkındadır.

Rastgele etkiler modeli $Y_{ij} = \mu + A_i + \varepsilon_{ij}$ alır. Burada $A_1, \dots, A_k$ bağımsız $\mathcal{N}(0, \sigma_A^2)$ değişkenleridir ve hatalardan bağımsızdır. Büyüklüğü $n$ olan eşit gruplarda, $\overline{Y}_{i\cdot} = \mu + A_i + \overline{\varepsilon}_{i\cdot}$ grup ortalamasının varyansı $\sigma_A^2 + \frac{\sigma^2}{n}$'dir ve $k$ grup ortalaması bağımsızdır. Grup ortalamalarının örneklem varyansı bu beklenen değere sahiptir ve $\operatorname{MSB}$ bu örneklem varyansının $n$ katıdır. Böylece şu eşitlikler geçerlidir:
$$ \mathbb{E}[\operatorname{MSB}] = \sigma^2 + n\sigma_A^2 , \qquad \mathbb{E}[\operatorname{MSW}] = \sigma^2 . $$
Sıfır hipotezi artık $\sigma_A^2 = 0$'dır ve bu hipotez altında $F$ oranı öncekiyle aynı $F_{k-1,N-k}$ dağılımına sahiptir. Test değişmez, anlamı değişir. $\operatorname{MSB} - \operatorname{MSW}$ farkının $n$'ye bölünmesi, $\sigma_A^2$ için yansız bir kestiricidir. Bu değer negatif olabilir ve bu, $\sigma_A^2$ değerinin küçük olduğu yönünde bir kanıttır.

::: example ex:anova-seed-lots (Partiler arası varyans)
Canan'ın dört grubunun, rastgele çekilmiş dört tohum partisinden geldiğini varsayın. @ex:anova-lan-table içindeki gibi $\operatorname{MSB} = 28.33$ ve $\operatorname{MSW} = 3$ olsun. Partiler arası varyansın kestirimi $\frac{28.33 - 3}{5} = 5.07$'dir. Bir parselin varyansında partiden gelen pay $\frac{5.07}{5.07 + 3} = 0.63$'tür. Fisher bu paya sınıf içi korelasyon adını verdi, çünkü bu, aynı partiden iki parselin korelasyonudur.
:::

## Güç

Alternatif altında $\frac{\operatorname{SSB}}{\sigma^2}$ artık ki-kare dağılımına sahip değildir. Merkezî olmayan bir ki-kare dağılımı izler ve $F$ de merkezî olmayan bir $F$ dağılımı izler. Merkezî olmama parametresi $\lambda = \frac{1}{\sigma^2}\sum_i n_i\alpha_i^2$'dir. Bölüm 12 bu dağılımları geliştirir. Testin [[power-function|gücü]] etkilere yalnızca $\lambda$ üzerinden bağlıdır. Büyüklüğü $n$ olan eşit gruplar için $\lambda = nkf^2$ yazmak kullanışlıdır. Burada etki büyüklüğü şudur:
$$ f = \frac{1}{\sigma}\sqrt{\frac1k\sum_i \alpha_i^2} . $$
Gücü simülasyonla kestirmek kolaydır: alternatiften çok sayıda veri kümesi üretin ve kaç kez $F > F_{k-1,N-k,\alpha}$ olduğunu sayın. `examples/P2/anova` içindeki `PowerSim` fonksiyonu bunu yapar ve @fig:anova-power sonucu gösterir.

::: figure fig:anova-power {fig=p2-anova-power width=0.8}
$k = 4$ grup için, $n = 5$, 10 ve 20 olduğunda, 0.05 düzeyindeki $F$ testinin gücü, $f$ etki büyüklüğüne karşı gösterilmiştir. Her nokta, etkileri $(-3, -1, 1, 3)$ ile orantılı olan 4000 simüle edilmiş veri kümesinden gelir. $f = 0$ iken güç, düzeye eşittir. $f = 0.4$ iken güç yaklaşık 0.22, 0.50 ve 0.84'tür.
:::

Kenji'nin etkileri için $f = \frac{\sqrt{1.25}}{2.8} = 0.40$ olur. Grup başına 10 fide ile testin gücü yalnızca yaklaşık yarımdır. 20 fide ile yaklaşık 0.84'e çıkar. Bu türden bir güç çalışması, grupların büyüklüğü hâlâ değiştirilebilirken, deneyden önce yapılmalıdır.

::: pitfall pit:anova-no-difference (Büyük bir p-değeri ortalamaların eşit olduğunu göstermez)
Reddetmeyen bir $F$ testi, verinin eşit ortalamalarla uyumlu olduğunu söyler. Ortalamaların eşit olduğunu söylemez. Grup başına 5 parsel ve $f = 0.4$ ile test dört seferin üçünde etkiyi kaçırır. Farklar için bir aralık bildirin (@sec:anova-contrasts). Bu aralık farkların ne kadar büyük olabileceğini gösterir.
:::

::: check chk:anova-expected
1. Her biri 6 gözlemli üç grubun etkileri $(-2, 0, 2)$ ve $\sigma = 3$ olsun. $\mathbb{E}[\operatorname{MSB}]$ ve $\mathbb{E}[\operatorname{MSW}]$ değerlerini bulun.
2. Soru 1'deki etki büyüklüğü $f$ değerini bulun.
3. @thm:anova-expected-mean-squares normal hatalar gerektirir mi? @thm:anova-f-null gerektirir mi?
:::
