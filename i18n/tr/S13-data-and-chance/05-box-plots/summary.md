---
title: Özet
source: content/S13-data-and-chance/05-box-plots/summary.md
source_hash: "7c7e8a93"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında iki sınıfın uzun atlama sonuçlarının nokta grafikleri üst üste biniyordu ve hangi sınıfın daha uzağa atladığını söylemek zordu. Paralel kutu grafikleri soruyu cevapladı.
- Beş sayı özeti, en küçük değer, $Q_1$, ortanca, $Q_3$ ve en büyük değerden oluşur. Her değere bir sayı eklemek bu sayıyı beş sayının her birine ekler. Her değeri pozitif bir sayıyla çarpmak beş sayıyı da o sayıyla çarpar (@prop:box-scale).
- Kutu grafiği, beş sayı özetini bir ölçeğin üstüne çizer: $Q_1$ ile $Q_3$ arasında bir kutu, ortancada bir çizgi, en küçük ve en büyük değere uzanan bıyıklar. Dört parçanın her biri, uzunluğu ne olursa olsun, verinin yaklaşık dörtte birini içerir.
- Bir kutu grafiği yalnızca beş sayıyı saklar, bu yüzden farklı veriler aynı kutu grafiğine sahip olabilir (@prop:box-same-plot). Yığılmaları ya da bir tepe değeri gösteremez.
- Sınırlar $Q_1 - 1.5 \times (Q_3 - Q_1)$ ve $Q_3 + 1.5 \times (Q_3 - Q_1)$ değerleridir. 1.5 × çeyrekler açıklığı kuralına göre sınırların dışında kalan değerler aykırı değerdir. Bunlar ayrı noktalar olarak çizilir ve bıyıklar sınırların içindeki son değerde biter. Birim değiştirmek hangi değerlerin aykırı değer olduğunu değiştirmez (@prop:box-units).
- Kurala göre bir aykırı değer, silinecek bir hata değil, yeniden bakılacak bir değerdir.
- Gruplara ait paralel kutu grafikleri tek bir ölçekte merkezi, yayılımı, örtüşmeyi ve aykırı değerleri karşılaştırır. Bir grubun ortancası başka bir grubun $Q_3$ değerinin üstündeyse, ilk grubun en az yarısı bu $Q_3$ değerinin üstündedir (@prop:box-median-above).

## Semboller

Bu bölümde yeni sembol tanıtılmıyor.
