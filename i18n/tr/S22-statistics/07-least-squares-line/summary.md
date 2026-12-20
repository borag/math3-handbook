---
title: "Özet"
source: content/S22-statistics/07-least-squares-line/summary.md
source_hash: "2e57a982"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $y = a + bx$ doğrusu için bir noktanın artığı $e_i = y_i - \hat{y}_i$ sayısıdır: gözlenen değer eksi tahmin edilen değer. Artık kareler toplamı $\sum e_i^2$, doğrunun ıskalamalarını ölçer.
2. Yatay doğrular arasında artık kareler toplamı en küçük olan doğru $y = \bar{y}$ doğrusudur; bu toplam $n\sigma_y^2$'ye eşittir.
3. En küçük kareler doğrusunun eğimi $b = r\frac{\sigma_y}{\sigma_x}$'tir ve doğru $(\bar{x}, \bar{y})$ ortalamalar noktasından geçer. z puanlarıyla $z_y = r z_x$ tahminini verir.
4. $|r| < 1$ olduğunda tahmin edilen değer, standart birimlerle ortalamaya verilen değerden daha yakındır. Bu regresyon etkisi için bir nedene gerek yoktur. Ona bir neden yüklemek regresyon yanılgısıdır.
5. En küçük kareler doğrusunun artıklarının toplamı 0'dır, artıklar $x$ ile ilişkisizdir ve standart sapmaları $\sigma_e = \sigma_y\sqrt{1 - r^2}$'dir.
6. $y$'nin varyansı, tahminlerin varyansı ile artıkların varyansına ayrılır. Tahminlerin payı, $r^2$ belirlilik katsayısıdır.
7. Artık grafiği artıkları $x$'e karşı gösterir. Örüntüsüz bir bant doğruyu destekler. Bir eğri ya da büyüyen bir yayılım bir uyarıdır.
8. Verilerin aralığı dışındaki bir tahmin ekstrapolasyondur ve çok yanlış olabilir. $y$'den $x$'i tahmin etmek için birinci doğrunun $x$ için çözülmüş hâlini değil, ikinci en küçük kareler doğrusunu kullanın.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{y}$ | bir doğrunun tahmin ettiği $y$ değeri | @sec:lsl-residuals |
| $e_i$ | $(x_i, y_i)$ noktasının artığı | @sec:lsl-residuals |
| $\sigma_e$ | artıkların standart sapması | @sec:lsl-fit |
