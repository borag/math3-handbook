---
title: Özet
source: content/S13-data-and-chance/04-range-quartiles/summary.md
source_hash: "521fc2a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında iki otobüs hattının ortalama gecikmesi aynıydı, 6 dakika. Ama B hattının gecikmeleri çok daha fazla yayılmıştı. Bir merkezî eğilim ölçüsünün yanında bir yayılım ölçüsü de gerekir.
- Açıklık, en büyük değerden en küçük değerin çıkarılmasıyla bulunur. Her değere bir sayı eklemek açıklığı değiştirmez. Her değeri pozitif bir $k$ sayısıyla çarpmak açıklığı $k$ ile çarpar (@prop:spr-range-shift). Tek bir aykırı değer açıklığı çok değiştirebilir.
- Alt çeyrek $Q_1$, sıralanmış verinin alt yarısının ortancasıdır. Üst çeyrek $Q_3$ ise üst yarısının ortancasıdır. Değer sayısı tek sayı olduğunda ortanca iki yarıdan hiçbirine ait değildir. Başka kitaplar ve hesap makineleri biraz farklı kurallar kullanabilir.
- En küçük değer, $Q_1$, ortanca, $Q_3$ ve en büyük değer sıralıdır (@prop:spr-order). Verinin yaklaşık dörtte biri dört parçanın her birindedir.
- Çeyrekler açıklığı $Q_3 - Q_1$, verinin ortadaki yarısının yayılımıdır. En az 6 değer varsa, en büyük değerin daha büyük olması açıklığı değiştirir ama çeyrekler açıklığını değiştirmez (@prop:spr-iqr-resists).
- Ortalama mutlak sapma, değerlerin aritmetik ortalamalarından uzaklıklarının aritmetik ortalamasıdır. Tam olarak bütün değerler eşit olduğunda 0 olur ve hiçbir zaman açıklıktan büyük olmaz (@prop:spr-mad-zero). İşaretleriyle alınan farklar her zaman toplamda 0 eder, bu yüzden hiçbir şeyi ölçmez.
- Çarpık veri ya da aykırı değer içeren veri için ortancayı çeyrekler açıklığıyla birlikte kullanın. Aykırı değer içermeyen veri için aritmetik ortalamayı ortalama mutlak sapmayla birlikte kullanın.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Q_1$ | alt çeyrek, sıralanmış verinin alt yarısının ortancası | @sec:spr-quartiles |
| $Q_3$ | üst çeyrek, sıralanmış verinin üst yarısının ortancası | @sec:spr-quartiles |
