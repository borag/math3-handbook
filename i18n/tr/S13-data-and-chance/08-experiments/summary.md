---
title: Özet
source: content/S13-data-and-chance/08-experiments/summary.md
source_hash: "b37fa6e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Mai, bir raptiye için eş olasılıklı çıktıları sayamadı. Raptiyeyi 100 kez attı ve 62 kez ucu yukarı geldi, bu yüzden olasılık için tahmini 0.62'dir.
- Bir deneyin her tekrarı bir denemedir. A olayı $n$ denemede $f$ kez gerçekleşirse A'nın göreli sıklığı $\tfrac{f}{n}$'dir.
- Göreli sıklıklar 0 ile 1 arasındadır, “A değil” olayının göreli sıklığı 1 eksi A'nın göreli sıklığıdır ve bütün çıktıların göreli sıklıkları toplamı 1'dir (@prop:frq-rf).
- Olasılık, deneyden önce, çıktılardan gelir. Göreli sıklık ise denemelerden sonra, verilerden gelir ve bir diziden ötekine değişir.
- Göreli sıklık grafiği, her denemeden sonraki göreli sıklığı gösterir. $n + 1$. deneme göreli sıklığı en çok $\tfrac{1}{n + 1}$ kadar oynatır (@prop:frq-jump), bu yüzden grafik sakinleşir.
- Deneme sayısı arttıkça göreli sıklık olasılığa yaklaşma eğilimindedir: buna büyük sayılar yasası denir. Genellikle olasılığa tam olarak ulaşmaz.
- Bir madenî para, art arda gelen yazıların açığını kapatmaz. Yeni atışlar arttıkça eskilerin etkisi azalır.
- Deneysel olasılık, çok sayıda denemenin göreli sıklığıdır ve bir tahmin olarak kullanılır. Birkaç grubun denemelerini birleştirmek, grupların sonuçları arasında kalan bir sonuç (@prop:frq-pool) ve daha iyi bir tahmin verir.
- $p$ olasılığıyla bir olay, $n$ denemede yaklaşık $p \times n$ kez gerçekleşir.
- Simülasyon, bir deneyi aynı olasılıklara sahip zarlar ya da rastgele rakamlarla değiştirir. $\tfrac{k}{10}$ olasılığı için on rakamdan $k$ tanesini seçin (@prop:frq-digits).

## Semboller

- $\tfrac{f}{n}$: $n$ denemede $f$ kez gerçekleşen bir olayın göreli sıklığı.
