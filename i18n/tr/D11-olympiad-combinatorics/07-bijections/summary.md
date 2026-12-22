---
title: Özet
source: content/D11-olympiad-combinatorics/07-bijections/summary.md
source_hash: "61d35efa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir birebir eşleme iki kümenin aynı büyüklükte olduğunu ispatlar, $k$'ye 1 olan bir fonksiyon ise $\lvert A \rvert = k \lvert B \rvert$ olduğunu ispatlar. $n$'nin $k$ parçalı bileşimleri, $n$ nokta arasındaki boşluklardan $k - 1$ tanesini içeren kümelerle eşleşir (@ex:bij-compositions). IMO 2008'in lambalarında $2^{k-n}$'ye 1 olan bir fonksiyon, $N$'yi ya da $M$'yi hesaplamadan $N = 2^{k-n} M$ verir (@prop:bij-lamps).
- Dyck yolları, ikili ağaçlar, parantezlemeler ve üçgenlemeler dört biçimde tek bir nesnedir. Çokgenin tabanındaki üçgen ağacın köküdür ve köşegenler parantezlemenin çarpımlarını taşır.
- Bir çember üzerindeki, her biri en çok 1 olan ve toplamı $k \ge 1$ olan tam sayıların tam $k$ iyi başlangıcı vardır (@thm:bij-cycle-lemma). Bu yüzden $a$ tane $+1$ ve $b$ tane $-1$ harfi içeren kelimelerden $\frac{a - b}{a + b} \binom{a+b}{a}$ tanesinin bütün kısmi toplamları pozitiftir (@prop:bij-good-words) ve $C_n = \binom{2n+1}{n}/(2n + 1)$ olur (@ex:bij-catalan-rotation).
- Sabit noktalarının dışında işareti değiştiren bir involüsyon, işaretli bir toplamda yalnızca sabit noktaları bırakır (@lem:bij-involution). Bir elemanı ekleyip çıkarmak, binom katsayılarının alterne toplamlarını ispatlar (@ex:bij-partial-alternating). En küçük indisi ekleyip çıkarmak ise içerme ve dışlama ilkesini ve $D_n$ formülünü ispatlar.
- $n$'den geçen devrin uzunluğuna göre iki tür düzensiz sıralama, $D_n = (n - 1)(D_{n-1} + D_{n-2})$ verir (@prop:bij-derangement-recurrence).
- Parçaları bölmek ve eşit parçaları sayılarının taban-$k$ basamaklarına göre birleştirmek, hiçbir parçası $k$ ile bölünmeyen bölüntüler ile hiçbir parçası $k$ ya da daha fazla kez geçmeyen bölüntüler arasında bir birebir eşlemedir (@thm:bij-glaisher).
- Bir diyagramın tabanı ile eğimi arasındaki Franklin hamlesi, parçaları birbirinden farklı olan bölüntüler üzerinde işaret değiştiren bir involüsyondur. Yalnızca $j (3j \mp 1)/2$ beşgen sayılarının bölüntüleri buna direnir, bu yüzden $e(n) - o(n)$ değeri $(-1)^j$ ya da 0 olur (@thm:bij-pentagonal).
- Bir birebir fonksiyon bir eşitsizliği ispatlar ve değerlerinin dışında kalan bir küme eşitsizliği kesin yapar. İlk sayıyı eşinin yanına taşımak, IMO 1989'daki permütasyonların çoğunun P özelliğine sahip olduğunu ispatlar (@prop:bij-imo1989).
- Bir kaydırma, bir kümeyi yörüngelere ayırır. Her yörüngenin $p$ elemanı olduğunda ve her yörünge tek bir iyi eleman içerdiğinde sayım bir bölmedir. Bu, IMO 1995'te $\frac1p \bigl( \binom{2p}{p} - 2 \bigr) + 2$ alt küme verir (@prop:bij-imo1995).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(n)$ | $n$'nin bölüntülerinden, parçaları birbirinden farklı ve parça sayısı çift olanların sayısı | @sec:bij-partitions |
| $o(n)$ | $n$'nin bölüntülerinden, parçaları birbirinden farklı ve parça sayısı tek olanların sayısı | @sec:bij-partitions |
