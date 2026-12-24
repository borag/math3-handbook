---
title: Varsayımları kontrol etmek
source: content/P2-statistics/11-analysis-of-variance/07-anova-assumptions.md
source_hash: "fadf4b4d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$ testi, hataların bağımsız, normal ve tek bir $\sigma^2$ varyansına sahip olduğunu varsayar. Veri, bu varsayımlardan son ikisini test edebilir, ilkini edemez. Bu kısım varsayımlara nasıl bakılacağını, hangi bozulmaların önem taşıdığını ve daha az varsayım isteyen iki testi gösterir.

## Artıklar

Tek yönlü modelin artıkları $e_{ij} = Y_{ij} - \overline{Y}_{i\cdot}$ ile verilir: veri eksi uyum değeri olan grup ortalamaları. İki grafik bunları kontrol eder (@fig:anova-residuals). $e_{ij}$ değerlerinin $\overline{Y}_{i\cdot}$ uyum değerine göre grafiği her grubun yayılımını gösterir: yayılımlar birbirine yakın olmalıdır. Birleştirilmiş artıkların [[quantile-quantile-plot|normal kantil grafiği]] bir doğruya yakın olmalıdır. Canan'ın verisinde dört grubun varyansları 2.5, 2.5, 2.5 ve 4.5'tir ve artıklar normal görünür.

::: figure fig:anova-residuals {fig=p2-anova-residuals width=1}
15'erlik dört gruptan oluşan iki simüle edilmiş tasarım için artıkların uyum değerlerine göre grafiği (tohum 5). Solda: tek bir varyans, dört benzer bant. Sağda: standart sapma ortalamayla birlikte büyür ve bantlar huni gibi açılır.
:::

Bir grafiği bir testle desteklemek mümkündür. Levene testi, $|e_{ij}|$ mutlak artıklarının tek yönlü varyans analizidir. Bir grubun yayılımı daha büyükse mutlak artıklarının ortalaması da daha büyüktür ve $F$ büyük çıkar. Test yeni bir teoriye ihtiyaç duymaz. İstatistiğinin $F$ dağılımı yalnızca yaklaşıktır, çünkü $|e_{ij}|$ değerleri normal değildir.

::: example ex:anova-levene (İki panelde Levene testi)
@fig:anova-residuals içindeki sol panelde dört grubun mutlak artık ortalamaları 0.80, 0.58, 0.74 ve 0.86'dır. 3 ve 56 serbestlik derecesinde $F = 0.76$ ve $p = 0.52$ bulunur. Sağ panelde bu ortalamalar 0.40, 0.58, 1.11 ve 1.71'dir ve $F = 8.08$, $p = 0.0001$ olur. Test gözle görülene uyar. Canan'ın verisinde ortalamalar 1.2, 1.2, 1.2 ve 1.6'dır, $F = 0.24$ ve $p = 0.87$ çıkar: eşit olmayan yayılımın bir işareti yoktur.
:::

@fig:anova-residuals içindeki sağ panelde olduğu gibi bir huni, çoğunlukla yayılımı düzeyle birlikte büyüyen pozitif verilerle birlikte görülür. Verinin logaritması ya da karekökü yayılımları eşitleyebilir. Bir grubun $\mu_i$ ortalaması yakınında $\ln y \approx \ln\mu_i + \frac{y - \mu_i}{\mu_i}$ olur. Bu yüzden $\ln Y$ yaklaşık $\frac{\sigma_i}{\mu_i}$ standart sapmasına sahiptir. Bu, @prop:sdist-delta-method içindeki delta yöntemindeki sonuçtur. $\sigma_i$, $\mu_i$ ile orantılıysa logaritma yayılımları hemen hemen eşitler.

::: example ex:anova-log (Logaritma huniyi ortadan kaldırır)
@fig:anova-residuals içindeki sağ panelde grup standart sapmaları 0.49, 0.74, 1.32 ve 2.25'tir. En büyüğü en küçüğün 4.6 katıdır. Logaritmadan sonra bunlar 0.243, 0.221, 0.258 ve 0.293 olur; en büyüğü en küçüğün yalnızca yaklaşık 1.3 katıdır. $\ln Y$ için varyans analizi, grup ortalamalarının farklarını değil oranlarını karşılaştırır.
:::

## Hangi bozulmalar önemlidir

*Normallik.* Orta büyüklükteki $n_i$ değerleri için grup ortalamaları merkezî limit teoremi gereğince normale yakındır ve $F$ testi, ağır kuyruğu olmayan çoğu dağılım için büyüklüğünü $\alpha$ civarında tutar.

*Eşit varyanslar.* Test buna daha çok bağlıdır ve grup büyüklükleri farklı olduğunda bağımlılık en çok artar. Tablo, standart sapmaları 1, 2 ve 4 olan üç grup için $\%5$'lik $F$ testinin büyüklüğünü simülasyonla verir (tohum 7, 20 000 deneme).

| grup büyüklükleri | 10, 10, 10 | 20, 10, 5 | 5, 10, 20 |
|---|---|---|---|
| büyüklük | 0.071 | 0.256 | 0.010 |

Büyüklükler eşit olduğunda test büyüklüğü 0.05'e yakındır. Küçük grubun varyansı büyük olduğunda $\operatorname{MSW}$ fazla küçük kalır ve test, olması gerekenin beş katı sıklıkta reddeder. Büyük grubun varyansı büyük olduğunda test fazla temkinlidir. İki grup için @prop:cint-welch içindeki Welch aralığı eşit varyans varsaymaz ve bunun $k$ grup için sürümleri vardır.

*Bağımsızlık.* Artık grafiklerinin hiçbiri, bir grubun birimlerini birlikte hareket ettiren ortak bir nedeni gösteremez. Koruma, @sec:anova-blocks içindeki gibi rastgeleleştirmedir.

## Daha az varsayım isteyen testler

@def:perm-kruskal-wallis içindeki [[kruskal-wallis-test|Kruskal-Wallis testi]], veriyi birleştirilmiş örneklemdeki ranklarıyla değiştirir. Sıfır dağılımı her sürekli dağılım için aynıdır. [[permutation-test|Permütasyon testi]] $F$ istatistiğini korur ve onun sıfır dağılımını veriden bulur: $H_0$ altında birimler [[exchangeable|değiştirilebilir]] olduğundan grup etiketleri karıştırılabilir. @thm:perm-exact-level gereğince test, bu hipotez altında kesin $\alpha$ düzeyine sahiptir.

::: example ex:anova-lan-ranks (Canan'ın verisi ranklarla)
Yirmi hasadın rankları (eşit değerlerde ortalama rank) 1'den 20'ye kadar uzanır. Dört grubun rank ortalamaları 4.7, 14.3, 7.0 ve 16.0'dır (@fig:anova-ranks). Kruskal-Wallis istatistiği $H = 12.94$'tür ve $\chi^2(3)$ dağılımı $p = 0.005$ verir. $F$ için $10\,000$ rastgele karıştırmalı permütasyon testi (tohum 1) $p = 0.0014$ verir. Bu, $F$ testinin $0.0008$ değerine yakındır. Üç test de bir fark bulur.
:::

::: figure fig:anova-ranks {fig=p2-anova-ranks width=1}
Canan'ın hasatları (solda) ve birleştirilmiş örneklemdeki ortalama rankları (sağda), gübreye göre. Çubuklar grup ortalamalarını ve grupların rank ortalamalarını gösterir. Kesikli çizgiler genel ortalama 23.5 ve bütün rankların ortalaması 10.5'tir.
:::

Normal veride rank testi, $F$ testine göre çok az güç kaybeder. Ağır kuyruklarda üstün gelebilir. Permütasyon testi $F$ istatistiğini koruduğu için normal veride $F$ testinin gücüne, değiştirilebilir her veri için de kesin düzeye sahiptir.

::: check chk:anova-assumptions
1. Grup standart sapmaları 2, 2, 2 ve 8, büyüklükler 20, 20, 20 ve 5'tir. $F$ testi büyük olasılıkla fazla serbest mi, fazla temkinli mi olur?
2. $F$ için bir permütasyon testi neden normal hata gerektirmez?
3. Hiçbir artık grafiğinin bulamayacağı bir varsayım bozulmasını adlandırın.
:::
