---
title: "Özet"
source: content/S22-statistics/06-correlation/summary.md
source_hash: "9e4b92c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $(x_i, y_i)$ çiftlerinin saçılım grafiği, bir ilişkinin yönünü, biçimini ve gücünü gösterir. Pozitif ilişkide $x$'in büyük değerleri $y$'nin büyük değerleriyle birlikte görülür. Negatif ilişkide $x$'in büyük değerleri $y$'nin küçük değerleriyle birlikte görülür.
2. Korelasyon katsayısı, z puanlarının çarpımlarının ortalamasıdır: $r = \frac{1}{n} \sum z_{x,i} z_{y,i}$. İkinci bir formül $r = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y}$ biçimindedir. $r$ sayısının birimi yoktur.
3. Her zaman $-1 \le r \le 1$ olur. Ancak ve ancak noktalar yükselen bir doğru üzerindeyse $r = 1$ olur; ancak ve ancak alçalan bir doğru üzerindeyse $r = -1$ olur.
4. Birim değişimi $r$'yi değiştirmez; yalnızca negatif bir çarpan işaretini değiştirir. $x$ ile $y$'nin yerini değiştirmek de $r$'yi değiştirmez. $r$ değeri, nokta bulutunun eğimi değildir.
5. $r$ sayısı yalnızca bir doğruya yakınlığı ölçer. Bir eğri üzerindeki noktalar için $r = 0$ olabilir ve farklı biçimli grafiklerin $r$ değeri aynı olabilir. Önce grafiğe bakın.
6. Etkili bir nokta $r$'yi çok değiştirir. $r$ değerini o nokta varken ve yokken bildirin ve bir noktayı asla nedensiz çıkarmayın.
7. Grup ortalamalarının korelasyonu olan ekolojik korelasyon, çoğu zaman kişiler için hesaplanan korelasyondan daha güçlüdür ve ters işaretli de olabilir.
8. Korelasyon, neden-sonuç ilişkisini ispatlamaz. Korelasyon iki yönden birindeki bir nedenden, bir karıştırıcı değişkenden ya da şanstan doğabilir. Rastgele kontrollü bir deney neden-sonuç ilişkisini gösterebilir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $r$ | bir çift listesinin korelasyon katsayısı | @sec:crr-coefficient |
| $\sigma_x$ | çiftlerin $x$ değerlerinin standart sapması | @sec:crr-association |
