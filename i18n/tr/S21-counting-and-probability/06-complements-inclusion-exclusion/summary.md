---
title: Özet
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/summary.md
source_hash: "870e3c0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $A$, sonlu bir $U$ kümesinin bir parçasıysa $|A^{c}| = |U| - |A|$ olur. İstediğiniz nesneleri saymak için bütün nesneleri sayın ve istemediğiniz nesneleri çıkarın. Buna tümleyen yoluyla sayma denir ve “en az bir” sözleriyle sayarken alışılmış yol budur.
2. “Önce özel nesnelerden birini seçin, sonra gerisini seçin” yolu aynı şeyi birçok kez sayar. Bunu tümleyenle ya da özel nesnelerin tam olarak kaç tane olduğuna göre durumlara ayırarak giderin.
3. $A \cup B$ birleşimi, $A$'da ya da $B$'de ya da her ikisinde bulunan elemanları, $A \cap B$ kesişimi ise her ikisinde bulunan elemanları içerir. Venn şeması, kümeleri $U$ için çizilen bir kutunun içinde kesişen kapalı eğriler olarak gösterir.
4. İki sonlu küme için $|A \cup B| = |A| + |B| - |A \cap B|$ olur. $|A| + |B|$ toplamı her iki kümede bulunan elemanları iki kez sayar, bu yüzden onları bir kez çıkarırız.
5. Üç küme için $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$ olur. Böyle bir kuralı ispatlamak için sağ tarafın her elemanı kaç kez saydığını sayın.
6. İçerme-dışlama ilkesi: $|A_1 \cup \dots \cup A_n| = S_1 - S_2 + S_3 - \dots + (-1)^{n-1} S_n$. Burada $S_k$, kümelerden $k$ tanesinin kesişimlerinin büyüklükleri toplamıdır. $k$ kümenin bütün kesişimleri aynı $N_k$ büyüklüğüne sahipse $S_k = \binom{n}{k} N_k$ olur.
7. $n$ nesnenin düzensiz sıralaması, hiçbir nesnenin kendi yerinde olmadığı bir sıralamadır. Bunlardan $D_n = n!\left(1 - \frac{1}{1!} + \frac{1}{2!} - \dots + (-1)^n \frac{1}{n!}\right)$ tane vardır ve $D_1, D_2, \dots, D_6$ sayıları 0, 1, 2, 9, 44 ve 265'tir.
8. Düzensiz sıralamaların bütün sıralamalara oranı olan $\frac{D_n}{n!}$ kesri, yaklaşık $n = 5$'ten başlayarak $\frac{1}{e} \approx 0.368$ değerine yakındır. 5 ya da daha fazla arkadaşın katıldığı bir yılbaşı çekilişinde, çekiliş 100 seferin yaklaşık 63'ünde başarısız olur.
9. Tam olarak $k$ nesnenin kendi yerinde kaldığı sıralamaların sayısı $\binom{n}{k} D_{n-k}$ olur. Burada $D_0 = 1$ alınır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert A \rvert$ | sonlu bir $A$ kümesinin eleman sayısı | @sec:inx-complement |
| $A^{c}$ | $A$'nın tümleyeni: $U$'nun $A$'da olmayan elemanları | @sec:inx-complement |
| $A \cup B$ | $A$ ile $B$'nin birleşimi | @sec:inx-two |
| $A \cap B$ | $A$ ile $B$'nin kesişimi | @sec:inx-two |
| $D_n$ | $n$ nesnenin düzensiz sıralamalarının sayısı | @sec:inx-derange |
