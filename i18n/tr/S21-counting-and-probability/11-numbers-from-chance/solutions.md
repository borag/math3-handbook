---
title: Çözümler
source: content/S21-counting-and-probability/11-numbers-from-chance/solutions.md
source_hash: "8e158f0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rvr-numbers
1. $D(2, 5) = 3$, $D(4, 4) = 0$ ve $D(6, 1) = 5$. $D = 4$ olayı $\{(1, 5), (5, 1), (2, 6), (6, 2)\}$ kümesidir.
2. $h$ tura olduğunda $3 - h$ yazı vardır, bu yüzden $X = 2h - 3$ değişkeni $-3$, $-1$, 1 ve 3 değerlerini alır. $X = 1$ olayı 2 tura gelme olayıdır ve 8 çıktıdan 3'ünü içerir, bu yüzden $P(X = 1) = \frac{3}{8}$.
3. Bilyelere $R_1$, $R_2$, $R_3$, $B_1$ ve $B_2$ adını verin. Farklı iki bilyeden oluşan $5 \cdot 4 = 20$ sıralı çift vardır. Bir kırmızı ve bir mavi bilye, kırmızı önce gelen $3 \cdot 2 = 6$ çiftte ve mavi önce gelen 6 çiftte bulunur. Böylece $P(X = 1) = \frac{12}{20} = \frac{3}{5}$.
4. $G = 1 \cdot W - 3$, yani $a = 1$ ve $b = -3$. $G > 0$ olması ancak ve ancak $W = 10$ ise olur, bu yüzden $P(G > 0) = \frac{6}{36} = \frac{1}{6}$.
:::

::: answer chk:rvr-distribution
1. Hiç altı gelmemesi 36 çıktının $5 \cdot 5 = 25$'inde, iki altı gelmesi 1 çıktıda, bir altı gelmesi de geri kalan $36 - 25 - 1 = 10$ çıktıda olur. Böylece $P(N = 0) = \frac{25}{36}$, $P(N = 1) = \frac{10}{36}$ ve $P(N = 2) = \frac{1}{36}$ ve $25 + 10 + 1 = 36$.
2. $p = 1 - 0.1 - 0.3 - 0.4 = 0.2$ ve $P(X \ge 2) = 0.3 + 0.4 + 0.2 = 0.9$.
3. 2'den 12'ye kadar olan asal sayılar 2, 3, 5, 7 ve 11'dir. Bu yüzden olasılık $\frac{1 + 2 + 4 + 6 + 2}{36} = \frac{15}{36} = \frac{5}{12}$ olur.
4. $L \ge m$ olması iki sayının da en az $m$ olduğunu söyler, bu yüzden $P(L \ge m) = \frac{(7 - m)^2}{36}$. O zaman $P(L = m) = \frac{(7 - m)^2 - (6 - m)^2}{36} = \frac{13 - 2m}{36}$: olasılıklar $\frac{11}{36}, \frac{9}{36}, \frac{7}{36}, \frac{5}{36}, \frac{3}{36}$ ve $\frac{1}{36}$ olur.
:::

::: answer chk:rvr-expected
1. $E(N) = 0 \cdot \frac{25}{36} + 1 \cdot \frac{10}{36} + 2 \cdot \frac{1}{36} = \frac{12}{36} = \frac{1}{3}$.
2. $E(X) = -2 \cdot 0.5 + 0 \cdot 0.3 + 5 \cdot 0.2 = 0$ ve $E(4X - 1) = 4 \cdot 0 - 1 = -1$.
3. Beklenen kazanç $100 \cdot 0.01 + 10 \cdot 0.05 = 1.5$ liradır, bu yüzden beklenen kâr $1.5 - 2 = -0.5$ liradır.
4. $E(A) = \frac{0 \cdot 1128 + 1 \cdot 192 + 2 \cdot 6}{1326} = \frac{204}{1326} = \frac{2}{13}$.
:::

::: answer chk:rvr-linearity
1. $4 \cdot 3.5 = 14$.
2. Her cevap $\frac{1}{4}$ olasılıkla doğrudur, bu yüzden beklenen sayı $20 \cdot \frac{1}{4} = 5$'tir.
3. İkinci atıştan onuncu atışa kadar 9 yer vardır. Her yerde, atış kendinden önceki atıştan $\frac{1}{2}$ olasılıkla farklıdır. Bu yüzden beklenen değişim sayısı $9 \cdot \frac{1}{2} = 4.5$'tir.
4. $\frac{265}{720} \approx 0.368$. Beklenen sayı, @ex:rvr-own-cards örneğindeki gibi 1'dir.
:::

::: answer chk:rvr-spread
1. Ortalama 3'tür ve 3'e uzaklık her zaman 2'dir. Bu yüzden varyans 4, standart sapma 2'dir.
2. $E(N) = \frac{1}{3}$ ve $E(N^2) = \frac{10 + 4}{36} = \frac{7}{18}$, bu yüzden $\operatorname{Var}(N) = \frac{7}{18} - \frac{1}{9} = \frac{5}{18}$. Ayrıca $N$, ilk atışta altı gelmesinin ve ikinci atışta altı gelmesinin gösterge değişkenlerinin toplamıdır. Bunlar bağımsızdır ve her birinin varyansı $\frac{1}{6} \cdot \frac{5}{6} = \frac{5}{36}$ olur. Böylece $\operatorname{Var}(N) = \frac{10}{36} = \frac{5}{18}$.
3. $E(Y) = 2 \cdot 10 - 5 = 15$ ve $Y$'nin standart sapması $2 \cdot 3 = 6$'dır. $E(Z) = 100 - 10 = 90$ ve $Z$'nin standart sapması $|-1| \cdot 3 = 3$'tür.
4. Tek bir doğru cevap yoktur. Üç oyunun beklenen kazancı aynıdır, bu yüzden beklenen değer seçim yapmanıza yardım etmez. Hiç risk istemeyen bir oyuncu A oyununu seçer. Büyük bir kazanç umut eden bir oyuncu C oyununu seçer ve 10 oyunun 9'unda hiçbir şey kazanmayı kabul eder.
:::

## Alıştırmalar

::: solution exr:rvr-diff
36 çıktı içinde çıktı sayıları $D = 0$ için 6, $D = 1$ için 10, $D = 2$ için 8, $D = 3$ için 6, $D = 4$ için 4 ve $D = 5$ için 2'dir. Örneğin $D = 5$ yalnızca $(1, 6)$ ve $(6, 1)$ çıktılarından gelir. Böylece şu sonuç çıkar:
$$ E(D) = \frac{0 \cdot 6 + 1 \cdot 10 + 2 \cdot 8 + 3 \cdot 6 + 4 \cdot 4 + 5 \cdot 2}{36} = \frac{70}{36} = \frac{35}{18} \approx 1.94. $$
:::

::: solution exr:rvr-missing
$p = 1 - 0.1 - 0.3 - 0.2 = 0.4$ ve $P(X \ge 2) = 0.4 + 0.2 = 0.6$. O zaman $E(X) = 0.3 + 0.8 + 0.6 = 1.7$ ve $E(X^2) = 0.3 + 1.6 + 1.8 = 3.7$. Böylece $\operatorname{Var}(X) = 3.7 - 1.7^2 = 3.7 - 2.89 = 0.81$ ve standart sapma $0.9$'dur.
:::

::: solution exr:rvr-spinner
Beklenen kazanç $1 \cdot \frac{1}{2} + 3 \cdot \frac{1}{3} + 12 \cdot \frac{1}{6} = 0.5 + 1 + 2 = 3.5$ liradır. Kâr, kazançtan 4 lira çıkarılarak bulunur, bu yüzden @prop:rvr-linear gereğince ortalaması $3.5 - 4 = -0.5$ liradır. Bir oyuncu oyun başına ortalama 0.5 lira kaybeder.
:::

::: solution exr:rvr-scale
$E(3X - 2) = 3 \cdot 4 - 2 = 10$ ve $\operatorname{Var}(3X - 2) = 9 \cdot 9 = 81$, bu yüzden standart sapma 9'dur. @thm:rvr-shortcut gereğince $E(X^2) = \operatorname{Var}(X) + E(X)^2 = 9 + 16 = 25$.
:::

::: solution exr:rvr-four-faces
Ortalama $\frac{1 + 2 + 3 + 4}{4} = 2.5$'tir. $E(X^2) = \frac{1 + 4 + 9 + 16}{4} = 7.5$, bu yüzden varyans $7.5 - 6.25 = 1.25$ ve standart sapma $\sqrt{1.25} \approx 1.12$'dir.
:::

::: solution exr:rvr-red
$5 \cdot 4 = 20$ sıralı bilye çifti vardır. İki mavi bilye $2 \cdot 1 = 2$ çiftte, iki kırmızı bilye $3 \cdot 2 = 6$ çiftte, her renkten birer bilye de geri kalan 12 çiftte bulunur. Böylece $P(X = 0) = \frac{1}{10}$, $P(X = 1) = \frac{3}{5}$ ve $P(X = 2) = \frac{3}{10}$ ve $E(X) = \frac{3}{5} + 2 \cdot \frac{3}{10} = \frac{6}{5}$.

Gösterge değişkenleriyle: $A_1$ ve $A_2$, birinci ve ikinci bilyenin kırmızı olması olayları olsun. O zaman $P(A_1) = \frac{3}{5}$ ve $P(A_2) = \frac{3}{5}$'tir, çünkü her bilye, birinci bilyeyle aynı sayıda çiftte ikinci bilyedir. Böylece $E(X) = \frac{3}{5} + \frac{3}{5} = \frac{6}{5}$.
:::

::: solution exr:rvr-max-var
$E(M^2) = \frac{1 \cdot 1 + 4 \cdot 3 + 9 \cdot 5 + 16 \cdot 7 + 25 \cdot 9 + 36 \cdot 11}{36} = \frac{791}{36}$. Böylece şu sonuç çıkar:
$$ \operatorname{Var}(M) = \frac{791}{36} - \left(\frac{161}{36}\right)^2 = \frac{28\,476 - 25\,921}{1296} = \frac{2555}{1296} \approx 1.97, $$
Standart sapma da yaklaşık 1.40 olur.
:::

::: solution exr:rvr-insurance
$I$, ödeme yapılmasının gösterge değişkeni olsun. Kâr $5000 - 200\,000 I$ liradır. Ortalaması $5000 - 200\,000 \cdot 0.02 = 1000$ liradır. @prop:rvr-var-linear gereğince varyansı $200\,000^2 \cdot 0.02 \cdot 0.98 = 784\,000\,000$'dur, bu yüzden standart sapması 28 000 liradır. Bağımsız 1000 poliçe için toplam kârın ortalaması $1000 \cdot 1000 = 1\,000\,000$ liradır. Varyansı $1000 \cdot 784\,000\,000$'dur, bu yüzden standart sapması $28\,000 \sqrt{1000} \approx 885\,438$ liradır. Ortalama 1000 katına çıkar ama standart sapma yalnızca yaklaşık 32 katına çıkar.
:::

::: solution exr:rvr-same-mean
A oyunu için $E(A) = 10 \cdot \frac{1}{2} = 5$ ve $E(A^2) = 100 \cdot \frac{1}{2} = 50$, bu yüzden $\operatorname{Var}(A) = 25$ ve standart sapma 5'tir. B oyunu için $E(B) = 100 \cdot \frac{1}{20} = 5$ ve $E(B^2) = 10\,000 \cdot \frac{1}{20} = 500$, bu yüzden $\operatorname{Var}(B) = 475$ ve standart sapma yaklaşık 21.8'dir. B oyununun yayılımı dört kattan fazladır.
:::

::: solution exr:rvr-heads-pairs
$k = 2, \dots, 10$ için $A_k$, $(k - 1)$ numaralı ve $k$ numaralı atışların ikisinin de tura gelmesi olayı olsun. O zaman $P(A_k) = \frac{1}{4}$. Yer sayısı $I_{A_2} + \dots + I_{A_{10}}$'dur, bu yüzden ortalaması $9 \cdot \frac{1}{4} = 2.25$'tir. Olaylar örneğin TTT içinde çakışır, ama beklenen değerin doğrusallığı için bu önemli değildir.
:::

::: solution exr:rvr-birthday
$\binom{23}{2} = 253$ öğrenci çifti vardır. Her çiftin doğum günü $\frac{1}{365}$ olasılıkla aynıdır. Bu yüzden beklenen çift sayısı $\frac{253}{365} \approx 0.69$'dur. @thm:eql-birthday gereğince en az bir çift bulunma olasılığı yaklaşık 0.51'dir. Ortalama daha büyüktür, çünkü bazı sınıflarda iki ya da daha fazla çift vardır.
:::

::: solution exr:rvr-bridge
Elin 13 kartının her biri $\frac{4}{52}$ olasılıkla as, $\frac{13}{52}$ olasılıkla kupa ve $\frac{12}{52}$ olasılıkla resimli karttır. Bu yüzden beklenen sayılar $13 \cdot \frac{4}{52} = 1$ as, $13 \cdot \frac{13}{52} = 3.25$ kupa ve $13 \cdot \frac{12}{52} = 3$ resimli karttır.
:::

::: solution exr:rvr-boxes
5 bilyenin her biri belirli bir kutuyu ıskalarsa o kutu boş kalır, bunun olasılığı $\left(\frac{4}{5}\right)^5 = \frac{1024}{3125}$ olur. Bu yüzden beklenen boş kutu sayısı $5 \cdot \frac{1024}{3125} = \frac{1024}{625} \approx 1.64$'tür.
:::

::: hint exr:rvr-own-var
$X = I_1 + \dots + I_n$ yazın ve $X^2$'yi açın. $i \ne j$ için $I_i I_j$ çarpımı, $i$ ve $j$ öğrencilerinin ikisinin de kendi kartını alması olayının gösterge değişkenidir.
:::

::: solution exr:rvr-own-var
$I_i$, $i$ öğrencisinin kendi kartını almasının gösterge değişkeni olsun. O zaman şu eşitlik geçerlidir:
$$ X^2 = \sum_i I_i^2 + 2 \sum_{i < j} I_i I_j = X + 2 \sum_{i < j} I_i I_j, $$
çünkü $I_i^2 = I_i$ olur. $i$ ve $j$ öğrencilerinin ikisi de kendi kartını $n!$ dağıtımın $(n - 2)!$ tanesinde alır, bu yüzden $E(I_i I_j) = \frac{1}{n(n - 1)}$. $\binom{n}{2} = \frac{n(n - 1)}{2}$ çift vardır, bu yüzden $E(X^2) = 1 + 2 \cdot \frac{n(n - 1)}{2} \cdot \frac{1}{n(n - 1)} = 2$. @thm:rvr-shortcut gereğince $\operatorname{Var}(X) = 2 - 1^2 = 1$. $n = 5$ için: $E(X^2) = \frac{45 \cdot 1 + 20 \cdot 4 + 10 \cdot 9 + 0 \cdot 16 + 1 \cdot 25}{120} = \frac{240}{120} = 2$.
:::

::: hint exr:rvr-best-guess
$m = E(X)$ alarak $X - c = (X - m) + (m - c)$ yazın ve kareyi açın.
:::

::: solution exr:rvr-best-guess
$m = E(X)$ olsun. O zaman $(X - c)^2 = (X - m)^2 + 2(m - c)(X - m) + (m - c)^2$. $X - m$'nin ortalaması 0'dır, bu yüzden ortadaki terimin ortalaması 0'dır. Böylece $E\big((X - c)^2\big) = \operatorname{Var}(X) + (m - c)^2$. Birinci terim $c$'ye bağlı değildir, ikinci terim ise $c = m$ olduğunda en küçük değeri olan 0'ı alır. Demek ki $X$'e olan uzaklığının karesinin ortalaması en küçük olan sayı, $E(X)$ ortalamasıdır.
:::

::: hint exr:rvr-two-indicators
@thm:rvr-independent ispatının son satırını kullanın; bağımsızlığı ancak sonda kullanır. Ayrıca $I_A I_B = I_{A \cap B}$.
:::

::: solution exr:rvr-two-indicators
@thm:rvr-independent ispatı, bütün rastgele değişkenler $X$ ve $Y$ için $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\big(E(XY) - E(X)E(Y)\big)$ olduğunu gösterir. $X = I_A$ ve $Y = I_B$ alın. O zaman $\operatorname{Var}(I_A) = p(1 - p)$ ve $\operatorname{Var}(I_B) = q(1 - q)$. $I_A I_B$ çarpımı, ancak ve ancak iki olay birlikte gerçekleşirse 1 olur, bu yüzden $I_A I_B = I_{A \cap B}$ ve $E(I_A I_B) = P(A \cap B)$. Bu kuralı verir. Tek bir madenî para için $p = q = \frac{1}{2}$ ve $P(A \cap B) = 0$, bu yüzden kural $\frac{1}{4} + \frac{1}{4} + 2\left(0 - \frac{1}{4}\right) = 0$ verir. Bu doğrudur, çünkü her çıktıda $I_A + I_B = 1$'dir.
:::

::: hint exr:rvr-records
$k$ numaralı yerdeki sayı, ancak ve ancak ilk $k$ sayının en büyüğüyse rekordur. Bunun olasılığının $\frac{1}{k}$ olduğunu gösterin.
:::

::: solution exr:rvr-records
$A_k$, $k$ numaralı yerdeki sayının rekor olması, yani ilk $k$ sayının en büyüğü olması olayı olsun. Sıralamaları gruplara ayırın. İki sıralama, ilk $k$ yerde aynı sayı kümesine sahipse aynı gruptadır. Bu sıralamaların $k$ numaralı yerden sonra da aynı sayıları aynı sırayla içermesi gerekir. Her grupta, ilk $k$ sayının her sıralaması için bir tane olmak üzere $k!$ sıralama vardır ve bunların $(k - 1)!$ tanesinde $k$ sayının en büyüğü $k$ numaralı yerdedir. Böylece $P(A_k) = \frac{(k - 1)!}{k!} = \frac{1}{k}$. Rekor sayısı $I_{A_1} + \dots + I_{A_n}$'dir ve ortalaması $1 + \frac{1}{2} + \dots + \frac{1}{n}$'dir.

$n = 3$ için 123, 132, 213, 231, 312 ve 321 sıralamalarının rekor sayıları 3, 2, 2, 2, 1 ve 1'dir. Ortalama $\frac{11}{6}$ olur ve $1 + \frac{1}{2} + \frac{1}{3} = \frac{11}{6}$.
:::

::: hint exr:rvr-chebyshev
\(a) için her çıktıda $X$ ile $a I_A$'yı karşılaştırın; burada $A$, $X \ge a$ olayıdır.
:::

::: solution exr:rvr-chebyshev
(a) $A$, $X \ge a$ olayı olsun. $A$ içindeki bir çıktıda $X \ge a = a I_A$. $A$ içinde olmayan bir çıktıda $X \ge 0 = a I_A$. Böylece her çıktıda $X \ge a I_A$ olur ve @thm:rvr-outcomes gereğince ortalamalar için $E(X) \ge a E(I_A) = a P(X \ge a)$ sağlanır. $a$'ya bölün.

(b) $Y = \big(X - E(X)\big)^2$ olsun. $Y$ negatif değer almaz ve $E(Y) = \operatorname{Var}(X) = \sigma^2$. $|X - E(X)| \ge k\sigma$ olayı, $Y \ge k^2 \sigma^2$ olayıdır. (a) gereğince olasılığı en çok $\frac{\sigma^2}{k^2 \sigma^2} = \frac{1}{k^2}$'dir.

(c) $E(S) = 7$ ve $\sigma = \sqrt{35/6} \approx 2.42$, bu yüzden $2\sigma \approx 4.83$. $|S - 7| \ge 4.83$ olayı, $S = 2$ ya da $S = 12$ olayıdır ve olasılığı $\frac{2}{36} \approx 0.056$'dır. (b)'deki sınır $\frac{1}{4}$ olur. Doğrudur, ama burada keskin olmaktan çok uzaktır.
:::
