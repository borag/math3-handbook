---
title: Daire grafiği çizin
source: content/S8-patterns-rules-and-data/09-which-graph/02-wgr-draw.md
source_hash: "f911c798"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir daire grafiği çizmek için her dilimin açısını bilmeniz gerekir. 24 çocuklu sınıfın tamamı, $360^\circ$'lik tam dönüşü doldurur (@sec:prot-degrees). Bu yüzden her çocuğa $360^\circ \div 24 = 15^\circ$ düşer.

| Geliş yolu | Çocuk | Açı |
| --- | --- | --- |
| yürüyerek | 12 | $12 \times 15^\circ = 180^\circ$ |
| otobüsle | 6 | $6 \times 15^\circ = 90^\circ$ |
| arabayla | 4 | $4 \times 15^\circ = 60^\circ$ |
| bisikletle | 2 | $2 \times 15^\circ = 30^\circ$ |
| toplam | 24 | $360^\circ$ |

@prop:wgr-whole önermesinde söylendiği gibi, açıların toplamının $360^\circ$ ettiğini kontrol edin. Sonra dilimleri açıölçerle, birbiri ardına çizin. @fig:wgr-draw bunu gösteriyor.

::: figure fig:wgr-draw {fig=s8-wgr-draw width=1}
Üç adımda bir daire grafiği çizin. (a) Bir daire çizin ve merkezden yukarı doğru bir çizgi çizin. (b) Bu çizgiden başlayarak $180^\circ$ ölçün ve yürüyenlerin dilimini çizin. (c) Son çizdiğiniz çizgiden devam edin: önce $90^\circ$, sonra $60^\circ$. Son dilim olan $30^\circ$, geriye kalandır.
:::

1. Pergelle bir daire çizin ve merkezi işaretleyin.
2. Merkezden dairenin en üstüne bir çizgi çizin.
3. Açıölçeri bu çizginin üzerine koyun, ilk açıyı ölçün ve onun çizgisini çizin.
4. Sonraki her açıyı, en son çizdiğiniz çizgiden başlayarak ölçün.
5. Her dilimin adını dilimin içine ya da yanına yazın.

Son dilim, geriye kalandır. Onu da ölçün: tablonuzdaki açı çıkmıyorsa, ondan önceki açılardan biri yanlıştır.

::: example ex:wgr-day (24 saatlik bir gün)
Kim 9 saat uyur, 6 saat okulda olur, 3 saat oynar ve 2 saat yemek yer. Kalan 4 saat başka işlere gider. Bir günde 24 saat vardır, bu yüzden her saat $360^\circ \div 24 = 15^\circ$ eder. Uyku $9 \times 15^\circ = 135^\circ$, okul $90^\circ$, oyun $45^\circ$, yemekler $30^\circ$ ve başka işler $60^\circ$ eder. @fig:wgr-day onun gününü gösteriyor.
:::

::: figure fig:wgr-day {fig=s8-wgr-day width=0.5}
Kim'in 24 saatlik günü. Her saat $15^\circ$'lik bir dilimdir.
:::

::: pitfall pit:wgr-not-whole (360 etmeyen bir toplam)
Eren'in verisinde 20 çocuk var ve Eren her çocuğa $10^\circ$ veriyor. Dilimleri yalnızca $200^\circ$ eder ve dairenin bir parçası boş kalır. Her biri için açı her zaman $360^\circ$'nin bütüne bölünmesiyle bulunur: burada $360^\circ \div 20 = 18^\circ$.
:::

::: check chk:wgr-draw
1. Bir daire grafiği 36 çocuğu gösteriyor. Bir çocuğa kaç derecelik açı düşer?
2. 30 kişilik bir sınıfta 10 çocuk en çok kedileri seviyor. Onların diliminin açısı kaçtır?
3. Üç dilimin açıları $150^\circ$, $120^\circ$ ve $70^\circ$. Bunlar bir daire grafiği oluşturabilir mi? Nedenini söyleyin.
:::
