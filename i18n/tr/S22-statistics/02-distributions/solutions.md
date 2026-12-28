---
title: Çözümler
source: content/S22-statistics/02-distributions/solutions.md
source_hash: "08c77374"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dst-variables
1. Renk kategorik, gol sayısı bir sayım, kütle ise bir ölçümdür.
2. $\frac{6}{40} = 0.15$, $\frac{22}{40} = 0.55$ ve $\frac{12}{40} = 0.30$. Toplam $0.15 + 0.55 + 0.30 = 1$.
3. Örneğin, kesişen gruplar yüzünden bazı değerler iki kez sayılır. Kişi başına birden fazla cevaba izin veren bir soru da aynı etkiyi yapar.
:::

::: answer chk:dst-density
1. Genişlik 15, bu yüzden yükseklik $\frac{30}{15} = 2$ yüzde/birimdir.
2. Alan $2 \cdot 7.5 = 15$, yani verinin %15'i.
3. 60 ile 100 arasındaki grubun değerleri eşit dağılmışsa yarısı ve 100 ile 170 arasındaki grubun tamamı: yüzde $0.5 \cdot 20.7 + 6.0 \approx 16.4$. Gerçek değer $\frac{16}{116} \approx \%13.8$'dir.
:::

::: answer chk:dst-shape
1. Çoğu kişi dar bir yaş aralığında olan öğrencidir ve birkaç öğretmenin yaşı yaklaşık 22 ile 65 arasına yayılır. Bu yüzden dağılımın öğrenci yaşlarında yüksek bir tepesi ve sağda uzun bir kuyruğu vardır. Dağılım sağa çarpıktır ve öğretmenler ikinci, alçak bir grup oluşturur.
2. $h = 0.25 \cdot 2 + 0.75 \cdot 6 = 0.5 + 4.5 = 5$ yüzde/birim.
3. Örneğin, kolay bir sınavın notları ya da zengin bir ülkede ölüm yaşı. Değerlerin çoğu yüksektir ve birkaçı çok daha düşüktür.
:::

::: answer chk:dst-mean
1. Ortalama $\frac{20}{4} = 5$. Sapmalar $-2$, $-2$, 0 ve 4'tür ve toplamları 0'dır.
2. @prop:dst-linear gereğince ortalama puan $2.5 \cdot 26 + 5 = 70$.
3. @prop:dst-groups gereğince ortalama $\frac{12 \cdot 70 + 18 \cdot 60}{30} = \frac{840 + 1080}{30} = 64$.
:::

::: answer chk:dst-centre
1. $S(3) = 1 + 0 + 0 + 5 + 17 = 23$ ve $S(7.2) = 5.2 + 4.2 + 4.2 + 0.8 + 12.8 = 27.2$. Ortanca olan 3, daha küçük toplamı verir.
2. Bir değer $d = 50$ kadar artıyor, bu yüzden @prop:dst-move-one gereğince ortalama $\frac{50}{50} = 1$ artar. Doğru ortalama 13'tür.
3. Ortalama $\frac{9 \cdot 40\,000 + 400\,000}{10} = 76\,000$ lira ve ortanca 40 000 liradır. Ortanca, tipik bir kişinin kazancını anlatır: 10 kişiden 9'u 40 000 lira kazanır.
:::

## Alıştırmalar

::: solution exr:dst-kinds
(a) Kategorik. (b) Bir sayım. (c) Bir ölçüm. (d) Kategorik: posta kodu bir yerin adıdır ve posta kodlarının ortalamasının bir anlamı yoktur.
:::

::: solution exr:dst-rel-freq
$\frac{4}{25} = 0.16$, $\frac{9}{25} = 0.36$, $\frac{8}{25} = 0.32$, $\frac{3}{25} = 0.12$ ve $\frac{1}{25} = 0.04$. Toplam 1'dir.
:::

::: solution exr:dst-density-height
$\frac{20}{10} = 2$, $\frac{50}{20} = 2.5$ ve $\frac{30}{30} = 1$ yüzde/birim. 10 ile 30 arasındaki sütun en yüksektir.
:::

::: solution exr:dst-area-read
Genişlik 3, bu yüzden verinin yüzde $3 \cdot 8 = 24$'ü bu aralıktadır.
:::

::: solution exr:dst-shape-name
(a) Sağa çarpık: çoğu hanenin geliri ortadır, birkaçının geliri çok daha yüksektir. (b) Sola çarpık: notların çoğu yüksektir, birkaçı düşüktür. (c) Çoğunlukla iki tepeli ya da en azından üstte geniş, çünkü kadınların ve erkeklerin boylarının merkezleri farklıdır.
:::

::: solution exr:dst-mean-sigma
$\sum x_i = 40$ ve $\bar{x} = 8$. Sapmalar $-4$, $-1$, $-1$, 2 ve 4'tür ve @prop:dst-deviations önermesinin söylediği gibi $\sum (x_i - \bar{x}) = 0$.
:::

::: solution exr:dst-weighted
$0.2 \cdot 85 + 0.5 \cdot 72 + 0.3 \cdot 64 = 17 + 36 + 19.2 = 72.2$.
:::

::: solution exr:dst-mean-median
Ortalama $\frac{55}{5} = 11$ ve ortanca 2'dir. Ortanca tipik bir değeri anlatır. Aykırı değer 47 yüzünden ortalama, beş değerin dördünden büyüktür.
:::

::: solution exr:dst-unequal
(a) Yükseklikler $\frac{6}{5} = 1.2$, $\frac{12}{10} = 1.2$, $\frac{14}{10} = 1.4$, $\frac{26}{20} = 1.3$, $\frac{26}{20} = 1.3$ ve $\frac{16}{25} = 0.64$ yüzde/yıldır. Yaşlar en çok 15 ile 25 yaş arasında yoğunlaşır, ancak 25 ile 65 arasındaki gruplar daha fazla kişi içerir.

(b) Yaşların her grupta eşit dağıldığını varsayın. 20 ile 25 arasında alan $5 \cdot 1.4 = 7$, 25 ile 30 arasında $5 \cdot 1.3 = 6.5$'tir. Tahmin %13.5'tir.
:::

::: solution exr:dst-combine
@prop:dst-groups gereğince ortalama $\frac{30 \cdot 165 + 20 \cdot 158}{50} = \frac{8110}{50} = 162.2$ cm. 161.5 sayısı, iki ortalamanın aritmetik ortalamasıdır. İki gruba eşit ağırlık verir ama erkekler kızlardan fazladır.
:::

::: solution exr:dst-missing
Beş değerin toplamı $5 \cdot 12 = 60$'tır. Bilinen dört değerin toplamı 49 olduğundan beşinci değer 11'dir.
:::

::: solution exr:dst-dev-zero
(a) Sapmaların toplamı 0'dır, yani $-3 + 1 + d + 4 - 1 = 0$ ve $d = -1$.

(b) Her değer, ortalama ile sapmasının toplamıdır: 7, 11, 9, 14 ve 9.
:::

::: solution exr:dst-median-min
(a) $S(0) = 1 + 3 + 8 + 10 = 22$, $S(3) = 2 + 0 + 5 + 7 = 14$, $S(5) = 4 + 2 + 3 + 5 = 14$ ve $S(8) = 7 + 5 + 0 + 2 = 14$.

(b) Listede dört değer var, bu yüzden @prop:dst-median-min gereğince toplam en küçük değerini $3 \leq c \leq 8$ için ve yalnızca bunlar için alır. En küçük değeri 14'tür. Ortanca 5.5 bu sayılardan biridir.
:::

::: solution exr:dst-geyser-mean
Orta noktalar 42.5, 47.5, ..., 107.5'tir. Tahmin $\frac{1 \cdot 42.5 + 15 \cdot 47.5 + \cdots + 1 \cdot 107.5}{299} = \frac{21\,747.5}{299} \approx 72.7$ dakikadır. Gerçek ortalamadan 0.4 dakika büyüktür.
:::

::: solution exr:dst-move-one
(a) Değer $d = 38 - 83 = -45$ kadar değişir, bu yüzden ortalama $\frac{-45}{20} = -2.25$ kadar değişir. Doğru ortalama 61.75'tir.

(b) Evet, değişebilir. Ortanca, 10. ve 11. değerlerin ortalamasıdır. Ortadaki değerler birbirinden uzaksa, tek bir değerin değişmesi ortancayı 2.25'ten fazla oynatabilir. Ama hata ne kadar büyük olursa olsun, ortanca ortanın yanındaki değerlerin ötesine geçemez. Ortalamanın böyle bir sınırı yoktur.
:::

::: hint exr:dst-between-proof
İki grubun ortalamasını $a = \frac{n_A}{n_A + n_B}$ ağırlığıyla bir ağırlıklı ortalama olarak yazın.
:::

::: solution exr:dst-between-proof
Grupların $n_A \geq 1$ ve $n_B \geq 1$ üyesi olsun ve $a = \frac{n_A}{n_A + n_B}$ olsun, yani $0 < a < 1$. @prop:dst-groups gereğince ortalama $\bar{x} = a \bar{x}_A + (1 - a) \bar{x}_B$'dir. O zaman $\bar{x} - \bar{x}_A = (1 - a)(\bar{x}_B - \bar{x}_A) \geq 0$ ve $\bar{x}_B - \bar{x} = a(\bar{x}_B - \bar{x}_A) \geq 0$. Yani $\bar{x}_A \leq \bar{x} \leq \bar{x}_B$. $1 - a > 0$ olduğundan $\bar{x} = \bar{x}_A$ eşitliği ancak ve ancak $\bar{x}_A = \bar{x}_B$ ise sağlanır.
:::

::: hint exr:dst-skew-counter
@pit:dst-skew-rule kutusundaki listeyi yansıtın: her $x$ değerini $3 - x$ ile değiştirin.
:::

::: solution exr:dst-skew-counter
0, 2, 2, 2, 2, 2, 3, 3, 3, 3 listesini alın. Uzun kuyruğu solda, 0'dadır. Ortancası 5. ve 6. değerlerin ortalaması olan 2'dir. Ortalaması $\frac{0 + 10 + 12}{10} = 2.2$'dir ve daha büyüktür. @prop:mid-symmetric yalnızca simetrik verilerden söz eder ve bu liste simetrik değildir, bu yüzden bir çelişki yoktur.
:::

::: hint exr:dst-resistant-proof
Yeni listede kaç değerin en çok $x_{k+2}$ olduğunu ve kaç değerin en az $x_k$ olduğunu sayın.
:::

::: solution exr:dst-resistant-proof
Eski listede $x_1, \ldots, x_{k+2}$ olan $k + 2$ değer en çok $x_{k+2}$'dir. Değişiklik tek bir değeri etkiler, bu yüzden yeni listede en az $k + 1$ değer en çok $x_{k+2}$'dir. Dolayısıyla yeni listenin $(k+1)$. en küçük değeri, yani ortancası, en çok $x_{k+2}$'dir.

Aynı biçimde, eski listenin $x_k, \ldots, x_{2k+1}$ olan $k + 2$ değeri en az $x_k$'dir, bu yüzden yeni listede en az $k + 1$ değer en az $x_k$'dir. Yeni listede $2k + 1$ değer var, bu yüzden $(k+1)$. en küçük değeri aynı zamanda $(k+1)$. en büyük değeridir. Dolayısıyla yeni ortanca en az $x_k$'dir.
:::

::: hint exr:dst-hippel
Birikimli toplamlardan 500. ve 501. değerleri bulun. Sonra ortancanın altındaki ve üstündeki yüzdeleri karşılaştırın.
:::

::: solution exr:dst-hippel
(a) Histogramın tepesi 1 ve 2'dedir ve sağda 6'ya kadar uzanan bir kuyruğu vardır. Sağa çarpıktır.

(b) Ortalama $\frac{0 \cdot 138 + 1 \cdot 302 + 2 \cdot 298 + 3 \cdot 174 + 4 \cdot 67 + 5 \cdot 18 + 6 \cdot 3}{1000} = \frac{1796}{1000} = 1.796$'dır. Birikimli toplamlar 138, 440 ve 738'dir, bu yüzden 500. ve 501. değerlerin ikisi de 2'dir ve ortanca 2'dir.

(c) Hayır. Kuyruk sağdadır ama ortalama ortancadan küçüktür. Ortanca 2'dir ve hanelerin %29.8'inin tam olarak 2 çocuğu vardır. Ortancanın altında hanelerin %44.0'ı, üstünde ise yalnızca %26.2'si yer alır. Sapmaların toplamı 0'dır, bu yüzden 0 ve 1 değerlerinin çokluğu ortalamayı 2'nin altına çeker ve sağdaki kısa kuyruk onu geri çekemez. Az değerli sayımlarda çoğu zaman birçok değer ortancaya eşittir ve o zaman kural işlemeyebilir.
:::
