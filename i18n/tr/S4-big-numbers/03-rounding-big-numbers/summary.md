---
title: Özet
source: content/S4-big-numbers/03-rounding-big-numbers/summary.md
source_hash: "5dc98cee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Pano $24\,873$ kişi gösteriyor, gazete ise yaklaşık $25\,000$ diyor. Gazete en yakın binliğe yuvarladı.
- Yuvarlamak için sayının arasında bulunduğu iki sayıyı bulun ve daha yakın olanı alın. 4372, 4300 ile 4400 arasındadır ve 72, 50'den büyüktür. Bu yüzden en yakın yüzlüğe 4400 olarak yuvarlanır.
- Ortadaki sayı yukarı yuvarlanır: 4350, 4400'e yuvarlanır.
- Bir basamağa yuvarlamak için o basamağın sağındaki rakama bakın. 0'dan 4'e kadar: aşağı yuvarlayın. 5'ten 9'a kadar: yukarı yuvarlayın. Basamağın sağındaki rakamlar 0 olur (@prop:rnd4-next-digit).
- Aynı kural binler, on binler, yüz binler ve milyonlar için de geçerlidir. Cevap basamağa bağlıdır: $24\,873$, en yakın yüzlüğe $24\,900$, en yakın on binliğe $20\,000$ olur.
- Yalnızca bir kez yuvarlayın, sayının kendisinden başlayarak: 4349, 4300'e yuvarlanır, 4400'e değil.
- Bir 9'u yukarı yuvarladığınızda 0 olur ve bir sonraki basamak 1 artar: 9960, en yakın yüzlüğe $10\,000$ olarak yuvarlanır.
- En yakın yüzlüğe yuvarlanınca 4400 olan sayılar 4350'den 4449'a kadar olan sayılardır (@prop:rnd4-range).
- Haberlerdeki yuvarlanmış bir sayı kesin değildir. Hangi basamağa yuvarlandığını sorun.
