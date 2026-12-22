---
title: Özet
source: content/S20-sequences-and-series/10-infinite-sums/summary.md
source_hash: "e42acbd4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $a_1 + a_2 + a_3 + \dots = \sum_{k=1}^{\infty} a_k$ sonsuz serisinin her $k$ doğal sayısı için bir terimi vardır. Serinin $n$. kısmi toplamı $S_n = a_1 + \dots + a_n$ ile verilir ve $S_n = S_{n-1} + a_n$ olur.
2. Her $\varepsilon > 0$ hata payı için, her $n \ge N$ için $|S_n - S| < \varepsilon$ olacak biçimde bir $N$ varsa $S$ sayısı serinin toplamıdır. Bu durumda kısmi toplamlar $S$'nin yakınında yerleşir. Bir serinin en çok bir toplamı vardır.
3. Zenon'un serisinin toplamı 1'dir: $\frac12 + \frac14 + \frac18 + \dots = 1$, çünkü $|S_n - 1| = \frac1{2^n}$ olur. Aynı biçimde $\sum \frac1{k(k + 1)} = 1$, $0.333\dots = \frac13$ ve $0.999\dots = 1$ olur. Aşil'in süresi $1 + 0.1 + 0.01 + \dots = \frac{10}{9}$ s'dir.
4. Serilerin toplamları sonlu toplamların kurallarına uyar: $\sum (a_k + b_k) = A + B$ ve $\sum c\,a_k = cA$.
5. Toplamı olmayan seriye ıraksak seri denir. Kısmi toplamlar her sayıyı aşıyorsa ya da her sayının altına iniyorsa seri ıraksaktır. $0 + 0 + \dots$ dışındaki her aritmetik seri ıraksaktır.
6. $1 + \frac12 + \frac13 + \dots$ harmonik serisi ıraksaktır. Oresme'nin gruplaması $H_{2^m} \ge 1 + \frac m2$ eşitsizliğini verir. Kısmi toplamlar $\ln n + 0.5772$ gibi yavaş büyür.
7. $1 - 1 + 1 - \dots$ serisi ıraksaktır, çünkü kısmi toplamları 1 ile 0 arasında sıçrar. Parantezler ıraksak bir seriyi değiştirebilir ve toplamı olduğunu varsayan bir hesap yanlış bir cevap verebilir.
8. Bir serinin toplamı varsa terimleri 0'ın yakınında yerleşir. Karşıtı yanlıştır: harmonik serinin terimleri 0'ın yakınında yerleşir ve serinin toplamı yoktur.
9. Bütün terimler en az 0 ise ve kısmi toplamlar bir $M$ sınırının altında kalıyorsa, serinin $M$'den büyük olmayan bir toplamı vardır. Bu sonuç gerçek sayıların tamlığına dayanır.
10. Karşılaştırma: $0 \le a_k \le b_k$ ise ve $\sum b_k$ serisinin toplamı varsa $\sum a_k$ serisinin de vardır. $\sum a_k$ serisi ıraksaksa $\sum b_k$ serisi de ıraksaktır. Böylece $\sum \frac1{k^2}$ serisinin 2'nin altında bir toplamı vardır ve bu toplam $\frac{\pi^2}{6}$'dır, $\sum \frac1{\sqrt k}$ serisi ise ıraksaktır. $1 + 1 + \frac1{2!} + \frac1{3!} + \dots$ serisinin toplamı $e$'dir.
