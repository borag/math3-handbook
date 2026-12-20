---
title: Notlar
source: content/S21-counting-and-probability/08-given-information/notes.md
source_hash: "945d7f79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Abraham de Moivre, çarpma kuralını *Doctrine of Chances* adlı kitabının Giriş bölümünde ifade etti [@demoivre1738]. İki olaydan birinin olasılığı diğerinin gerçekleşmesiyle değişiyorsa, bu iki olaya bağımlı dedi. Örneğinde aynı renkten 13 karttan iki kart çekiliyor: önce as, olasılığı $\frac{1}{13}$, sonra iki, as çekildikten sonra olasılığı $\frac{1}{12}$. De Moivre, iki bağımlı olayın olasılığının birincinin olasılığı ile ikincinin olasılığının çarpımı olduğu sonucuna vardı. Bunu “birincinin gerçekleşmiş sayılması durumunda” diye belirtti. Kural her sayıda olaya genişletilebilir.

Thomas Bayes aynı kuralı, ölümünden sonra Philosophical Transactions'ta yayımlanan denemesinin 3. Önermesi olarak verdi [@bayes1763, s. 378]. 5. Önermesi, bu bölümün tanımının sözcüklerle yazılmış hâlidir. İkinci olayın olasılığı $P(B)$, iki olayın birlikte olasılığı $P(A \cap B)$ olsun. İkinci olayın gerçekleştiğini öğrenirsek, birinci olay da $\frac{P(A \cap B)}{P(B)}$ olasılığıyla gerçekleşmiştir [@bayes1763, s. 381].

Bayes önermelerini, bir oyundaki gibi beklenen değerlerle ispatladı. Andrey Kolmogorov, olasılığı aksiyomlara dayandıran 1933 tarihli kitabında $\frac{P(A \cap B)}{P(B)}$ bölümünü koşullu olasılığın tanımı olarak aldı [@kolmogorov1933]. Bu bölümün izlediği sıra da budur.

## Buradan nereye

Bölüm 9, $B$ haberinin $A$'nın olasılığını ne zaman değiştirmediğini, yani $P(A \mid B) = P(A)$ olduğunu sorar. Böyle olaylar bağımsızdır. Bölüm 10, koşullu olasılıkları Bayes kuralıyla tersine çevirir ve bunu tıbbi testlere uygular. P1 Olasılık cildinde, bir olay verildiğinde koşullu olasılık yeni bir olasılık ölçüsü olur; koşullu beklenen değer ve Markov zincirleri de buna dayanır.

## Başka kitaplar

Grinstead ve Snell [@grinstead1997, Bölüm 4], koşullu olasılığı çok sayıda örnek ve simülasyonla işler. Blitzstein ve Hwang [@blitzstein2019, Bölüm 2], koşullamayı olasılığın merkezine koyar; iki çocuk problemini ve ters çevrilmiş koşulu özenle tartışır. Feller [@feller1968, Bölüm V], daha yüksek düzeyde klasik bir kaynaktır. Patrick [@patrick2007], aşamalı olasılık üzerine yarışma problemleri içerir.
