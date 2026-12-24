---
title: Bir daire grafiği
source: content/S8-patterns-rules-and-data/09-which-graph/01-wgr-pie.md
source_hash: "d4dc25e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

**Daire grafiği**, bir turta gibi dilimlere ayrılmış bir dairedir. Dairenin tamamı bütün grubu, her dilim de onun bir parçasını gösterir. Parça ne kadar büyükse dilim de o kadar büyüktür. @fig:wgr-pie, Mai'nin sınıfının daire grafiğini her dilimin kesriyle birlikte yeniden gösteriyor.

::: figure fig:wgr-pie {fig=s8-wgr-pie width=0.5}
24 çocuğun okula nasıl geldiğini gösteren daire grafiği. Her dilimin içinde sınıfın kesri, dışında çocuk sayısı yazılıdır.
:::

Yürüyenler 24 çocuğun 12'sidir, yani sınıfın $\frac{12}{24} = \frac{1}{2}$'i. Yani onların dilimi dairenin yarısıdır. Otobüs dilimi $\frac{6}{24} = \frac{1}{4}$, yani dairenin dörtte biridir. Araba dilimi $\frac{4}{24} = \frac{1}{6}$, bisiklet dilimi ise $\frac{2}{24} = \frac{1}{12}$'dir.

::: proposition prop:wgr-whole (Dilimler bütünü oluşturur)
Bir daire grafiğinde bütün dilimlerin kesirlerinin toplamı 1 eder. Açılarının toplamı da $360^\circ$, yani bir tam dönüş eder.
:::

::: proof (Neden işe yarar)
Her çocuk bir dilimdedir ve yalnızca birindedir. Bu yüzden dilimlerdeki çocuk sayılarının toplamı bütün sınıfı verir. Her kesir, dilimdeki sayının bütün sınıfa bölünmesiyle bulunur. Bu yüzden kesirlerin toplamı, bütün sınıfın kendisine bölünmesine, yani 1'e eşittir. Bir dilimin açısı, $360^\circ$'lik tam dönüşün o dilimin kesri kadarıdır. Bu yüzden açıların toplamı 1 tam dönüş eder.
:::

Mai'nin sınıfıyla kontrol edin: $\frac{1}{2} + \frac{1}{4} + \frac{1}{6} + \frac{1}{12} = \frac{6}{12} + \frac{3}{12} + \frac{2}{12} + \frac{1}{12} = \frac{12}{12} = 1$.

::: example ex:wgr-read (Bir daire grafiğini okuyun)
40 çocuğun en sevdiği sporları gösteren bir daire grafiğinde yüzme dilimi dairenin dörtte biridir. 40'ın dörtte biri $40 \div 4 = 10$ eder. Yani 10 çocuk yüzmeyi seçmiştir. Bir daire grafiğinden sayı okumak için bütünü bilmeniz gerekir.
:::

::: pitfall pit:wgr-two-wholes (Bütünleri farklı iki daire grafiğini karşılaştırmak)
@fig:wgr-two-pies içindeki resimde Kim'in sınıfının futbol dilimi dairenin yarısı, bütün okulunki ise yalnızca dörtte biridir. Eren, “Kim'in sınıfında futbolu daha çok çocuk seviyor.” diyor. Ama 30'un yarısı 15, 400'ün dörtte biri ise 100'dür. Daire grafiği miktarları değil, parçaları gösterir. İki daire grafiğini karşılaştırmadan önce sayıları bulun.
:::

::: figure fig:wgr-two-pies {fig=s8-wgr-two-pies width=0.72}
Futbolu en çok seven çocuklar: (a) Kim'in sınıfındaki 30 çocuğun 15'i, (b) okuldaki 400 çocuğun 100'ü.
:::

::: check chk:wgr-pie
1. 60 çocuğun daire grafiğinde bir dilim dairenin üçte biridir. Bu kaç çocuk eder?
2. Bir daire grafiğinin üç dilimi var: $\frac{1}{2}$, $\frac{1}{3}$ ve bir dilim daha. Üçüncü dilim kaçta kaçtır?
3. Bir daire grafiğinin dilimleri $\frac{1}{2}$, $\frac{1}{4}$ ve $\frac{1}{2}$ olabilir mi? Nedenini söyleyin.
:::
