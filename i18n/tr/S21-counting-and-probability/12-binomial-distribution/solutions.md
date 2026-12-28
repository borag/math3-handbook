---
title: Çözümler
source: content/S21-counting-and-probability/12-binomial-distribution/solutions.md
source_hash: "765ff427"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bdi-trials
1. (a) Evet, $n = 20$ ile: kent büyük olduğu için her seçimin solak çıkma olasılığı hemen hemen aynıdır. (b) Evet, $n = 5$ ve $p = \frac{6}{36} = \frac{1}{6}$ ile. (c) Hayır. Çekilişler bağımsız değildir ve kupa ası tam olarak bir kez çıkar.
2. 6 atışlık her dizinin olasılığı $\left(\frac{1}{2}\right)^6 = \frac{1}{64}$ olur, $TTTTTT$ dizisininki de.
3. $\frac{1}{6} \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{216}$.
4. $0.2^2 \cdot 0.8^3 = 0.02048$. 2 başarı içeren her dizinin olasılığı budur ve bu tür $\binom{5}{2} = 10$ dizi vardır.
:::

::: answer chk:bdi-formula
1. $P(X = 3) = \frac{\binom{5}{3}}{32} = \frac{10}{32} = \frac{5}{16}$ ve $P(X \ge 1) = 1 - \frac{1}{32} = \frac{31}{32}$.
2. $0.9^8 \approx 0.430$ ve $0.9^8 + 8 \cdot 0.1 \cdot 0.9^7 \approx 0.430 + 0.383 = 0.813$.
3. $P(X = 0) = 0.6^3 = 0.216$, $P(X = 1) = 3 \cdot 0.4 \cdot 0.36 = 0.432$, $P(X = 2) = 3 \cdot 0.16 \cdot 0.6 = 0.288$ ve $P(X = 3) = 0.064$. Toplamları 1 eder.
4. $(q + p)^3 = q^3 + 3q^2 p + 3q p^2 + p^3$. Terimler $k = 0, 1, 2, 3$ için $\binom{3}{k} p^k q^{3-k}$ olur.
:::

::: answer chk:bdi-shape
1. $\operatorname{Bin}(15, 0.3)$ için $m = 16 \cdot 0.3 = 4.8$, bu yüzden en olası değer 4'tür. $\operatorname{Bin}(19, 0.25)$ için $m = 20 \cdot 0.25 = 5$, bu yüzden 4 ve 5 ikisi de en olası değerlerdir.
2. $\frac{P(X = 8)}{P(X = 7)} = \frac{3}{8} \cdot \frac{0.7}{0.3} = \frac{7}{8}$. Bu 1'den küçüktür, bu yüzden 7'deki sütun daha yüksektir.
3. $Y$'nin dağılımı $\operatorname{Bin}(10, 0.3)$ ise $10 - Y$'nin dağılımı $\operatorname{Bin}(10, 0.7)$ olur. Böylece $P(Y = 7) = \binom{10}{3} (0.7)^3 (0.3)^7 \approx 0.009$.
4. Burada $m = 5p$. $5p < 1$, yani $p < \frac{1}{5}$ olduğunda 0 tek en olası değerdir. $p = \frac{1}{5}$ için 0 ve 1 değerleri eş olasılıklıdır.
:::

::: answer chk:bdi-mean
1. $E(X) = 50 \cdot 0.2 = 10$, $\operatorname{Var}(X) = 10 \cdot 0.8 = 8$ ve $\sigma = \sqrt{8} \approx 2.83$.
2. $np = 6$ ve $np(1 - p) = 4.2$, bu yüzden $1 - p = 0.7$. O zaman $p = 0.3$ ve $n = 20$.
3. Altı sayısının ortalaması $180 \cdot \frac{1}{6} = 30$, varyansı $30 \cdot \frac{5}{6} = 25$ ve $\sigma = 5$'tir. Oranın ortalaması $\frac{1}{6}$, standart sapması $\frac{5}{180} = \frac{1}{36} \approx 0.028$'dir.
4. $p(1 - p) = \frac{1}{4} - \left(p - \frac{1}{2}\right)^2$ ifadesi $p = \frac{1}{2}$ için en büyüktür ve o zaman $\operatorname{Var}(X) = \frac{n}{4}$.
:::

::: answer chk:bdi-decide
1. Simetriden dolayı olasılık yaklaşık $2 \cdot 0.021 = 0.041$'dir. Bu 0.05'ten küçüktür, bu yüzden madenî paradan şüphelenmek için biraz neden verir, ama 16 turanın verdiği neden daha güçlüdür.
2. $P(X \ge 7) = \frac{120 + 45 + 10 + 1}{1024} = \frac{176}{1024} \approx 0.17$. Bu küçük değildir, bu yüzden madenî paradan şüphelenmek için iyi bir neden yoktur.
3. Tek tek her değerin olasılığı küçüktür, ortalamanınki bile: 20 atışta $P(X = 10) \approx 0.18$. Küçük bir $P(X = 16)$ az şey söyler. Ortalamaya uzaklığı en az gördüğümüz sonucunki kadar olan bir sonucun ne kadar olası olduğunu sorarız.
4. $P(X \ge 4) = 1 - \sum_{k=0}^{3} \binom{20}{k} (0.05)^k (0.95)^{20-k} \approx 1 - 0.984 = 0.016$. Bu küçüktür, bu yüzden $\%5$ iddiasından şüphelenmek için bir neden vardır.
:::

## Alıştırmalar

::: solution exr:bdi-which
(a) Evet: $n = 10$ ve $p = \frac{2}{6} = \frac{1}{3}$. (b) Hayır: kartlar geri konmuyor, bu yüzden denemeler bağımsız değildir. (c) Hayır: atış sayısı sabit değildir. (d) Evet: $n = 50$ ve $p = 0.8$.
:::

::: solution exr:bdi-family
Erkek çocuk sayısının dağılımı $\operatorname{Bin}(4, \frac{1}{2})$'dir. Böylece $P(2 \text{ erkek}) = \frac{6}{16} = \frac{3}{8}$. Bir cinsiyetten 3, diğerinden 1 çocuk, 3 erkek ya da 1 erkek demektir ve olasılığı $\frac{4 + 4}{16} = \frac{1}{2}$'dir. Bu daha olasıdır.
:::

::: solution exr:bdi-shooter
$P(X = 3) = \binom{8}{3} (0.4)^3 (0.6)^5 = 56 \cdot 0.064 \cdot 0.07776 \approx 0.279$ ve $P(X \ge 1) = 1 - 0.6^8 \approx 0.983$. Ortalama $8 \cdot 0.4 = 3.2$, standart sapma $\sqrt{8 \cdot 0.4 \cdot 0.6} = \sqrt{1.92} \approx 1.39$'dur.
:::

::: solution exr:bdi-bulbs
Bozuk ampul sayısının dağılımı $\operatorname{Bin}(20, 0.03)$'tür. $P(X = 0) = 0.97^{20} \approx 0.544$ ve $P(X \le 1) = 0.97^{20} + 20 \cdot 0.03 \cdot 0.97^{19} \approx 0.544 + 0.336 = 0.880$. Beklenen sayı $20 \cdot 0.03 = 0.6$'dır.
:::

::: solution exr:bdi-seven
$k = 0, \dots, 7$ için olasılıklar $\frac{1}{128}, \frac{7}{128}, \frac{21}{128}, \frac{35}{128}, \frac{35}{128}, \frac{21}{128}, \frac{7}{128}, \frac{1}{128}$'dir. Burada $m = 8 \cdot \frac{1}{2} = 4$ bir doğal sayıdır, bu yüzden 3 ve 4 en olası değerlerdir ve her birinin olasılığı $\frac{35}{128}$ olur.
:::

::: solution exr:bdi-np
$np = 12$ ve $np(1 - p) = 9$, bu yüzden $1 - p = \frac{3}{4}$. O zaman $p = \frac{1}{4}$ ve $n = 48$.
:::

::: solution exr:bdi-rolls
$1 - \left(\frac{5}{6}\right)^n > 0.9$, yani $\left(\frac{5}{6}\right)^n < 0.1$ olmalıdır. Şimdi $\left(\frac{5}{6}\right)^{12} \approx 0.112$ ve $\left(\frac{5}{6}\right)^{13} \approx 0.093$. Demek ki 13 atış gerekir.
:::

::: solution exr:bdi-planes
Gelen yolcu sayısının dağılımı $\operatorname{Bin}(52, 0.9)$'dur. 51 ya da 52 yolcu gelirse koltuklar yetmez:
$$ P(X \ge 51) = 52 \cdot 0.9^{51} \cdot 0.1 + 0.9^{52} \approx 0.0241 + 0.0042 = 0.028. $$
Beklenen sayı $52 \cdot 0.9 = 46.8$'dir.
:::

::: solution exr:bdi-series
Takımların seri sonuçlandıktan sonra da 7 maçın hepsini oynadığını düşünün. A önce 4 maç kazanırsa B, 7 maçın en çok 3'ünü kazanır, yani A en az 4 maç kazanır. A, 7 maçın en az 4'ünü kazanırsa B en çok 3 maç kazanır, yani B önce 4'e ulaşamaz. Demek ki iki olay aynıdır. Olasılık $\sum_{k=4}^{7} \binom{7}{k} (0.6)^k (0.4)^{7-k} \approx 0.290 + 0.261 + 0.131 + 0.028 = 0.710$'dur.
:::

::: solution exr:bdi-mirror
$P(Y = n - k) = \binom{n}{n-k} (1 - p)^{n-k} p^{k}$. @thm:cmb-symmetry gereğince $\binom{n}{n-k} = \binom{n}{k}$ olduğundan bu, $\binom{n}{k} p^k (1 - p)^{n-k} = P(X = k)$ eder.
:::

::: solution exr:bdi-guess
Doğru cevap sayısının dağılımı $\operatorname{Bin}(12, \frac{1}{3})$ olur. Ortalama 4, standart sapma $\sqrt{12 \cdot \frac{1}{3} \cdot \frac{2}{3}} = \sqrt{\frac{8}{3}} \approx 1.63$'tür. Formülün $k = 6$'dan 12'ye kadar olan 7 teriminin toplamı $P(X \ge 6) \approx 0.178$ verir.
:::

::: solution exr:bdi-which-p
Burada $m = 21p$. @prop:bdi-mode gereğince $5 < 21p < 6$ olduğunda 5 tek en olası değerdir. $21p = 5$ için en olası değerler 4 ve 5, $21p = 6$ için 5 ve 6'dır. Demek ki 5, ancak ve ancak $\frac{5}{21} \le p \le \frac{2}{7}$ ise en olası değerlerden biridir.
:::

::: solution exr:bdi-six-tosses
$P(X \ge 5) = \frac{6 + 1}{64} = \frac{7}{64}$ ve diğer taraf da hesaba katılırsa $\frac{14}{64} \approx 0.22$. Bu küçük değildir, bu yüzden madenî paradan şüphelenmeyiz. 6 tura ya da 0 tura için olasılık $\frac{2}{64} \approx 0.031$'dir ve 0.05'ten küçüktür. Demek ki yalnızca 0 ya da 6 tura şüphe için bir neden verir.
:::

::: hint exr:bdi-even
@thm:bnt-binomial ile $(q + p)^n$ ve $(q - p)^n$ ifadelerini açın ve toplayın.
:::

::: solution exr:bdi-even
@thm:bnt-binomial gereğince $(q + p)^n = \sum_k \binom{n}{k} p^k q^{n-k}$ ve $(q - p)^n = \sum_k \binom{n}{k} (-1)^k p^k q^{n-k}$. İkisinin toplamında $k$ tek olan terimler birbirini götürür, $k$ çift olan terimler iki kez gelir. Böylece $1 + (q - p)^n = 2 P(X \text{ çift})$. $n = 2$ için: $P(X \text{ çift}) = q^2 + p^2$ ve $\frac{1 + (q - p)^2}{2} = \frac{(q + p)^2 + (q - p)^2}{2} = q^2 + p^2$.
:::

::: hint exr:bdi-mean-direct
Ortalama için $np$ çarpanını toplamın dışına alın ve $j = k - 1$ koyun.
:::

::: solution exr:bdi-mean-direct
@prop:cmb-chair ve @thm:bnt-binomial gereğince şu eşitlik geçerlidir:
$$ \begin{aligned} E(X) &= \sum_{k=1}^{n} k \binom{n}{k} p^k q^{n-k} = np \sum_{k=1}^{n} \binom{n-1}{k-1} p^{k-1} q^{n-k} \\ &= np \sum_{j=0}^{n-1} \binom{n-1}{j} p^{j} q^{n-1-j} = np\,(p + q)^{n-1} = np. \end{aligned} $$
:::

::: hint exr:bdi-sum
$X + Y$, bütün $m + n$ denemedeki başarıları sayar. İkinci yol için $X$'in $j$ değerine göre ayırın.
:::

::: solution exr:bdi-sum
$X + Y$, $m + n$ Bernoulli denemesindeki başarı sayısıdır, bu yüzden $P(X + Y = r) = \binom{m+n}{r} p^r q^{m+n-r}$. Öte yandan bir $j$ için $X = j$ ve $Y = r - j$ olduğunda $X + Y = r$ olur. İki sayı farklı denemelerden geldiği için bu olaylar bağımsızdır ve şu eşitlik geçerlidir:
$$ P(X + Y = r) = \sum_{j} \binom{m}{j} p^j q^{m-j} \binom{n}{r-j} p^{r-j} q^{n-r+j} = p^r q^{m+n-r} \sum_{j} \binom{m}{j} \binom{n}{r-j}. $$
$0 < p < 1$ için iki biçimi karşılaştırın ve $p^r q^{m+n-r}$'ye bölün. Bu, $\sum_j \binom{m}{j} \binom{n}{r-j} = \binom{m+n}{r}$ verir; bu, @exr:bnt-vandermonde ile verilen kuraldır.
:::

::: hint exr:bdi-points
4 tur daha oynanırsa ya A en az 2 tur kazanır ya da B en az 3 tur kazanır. @exr:bdi-series alıştırmasındaki gibi 4 turun hepsinin oynandığını düşünün.
:::

::: solution exr:bdi-points
(a) 4 turda A en çok 1 tur kazanıyorsa B en az 3 tur kazanmıştır. Demek ki 4 turdan sonra ikisinden biri kazanmış olur. (b) @exr:bdi-series alıştırmasındaki gibi, A ancak ve ancak 4 turun en az 2'sini kazanırsa bahsi alır. Bunun olasılığı $\frac{6 + 4 + 1}{16} = \frac{11}{16}$ olur. Böylece A, $\frac{11}{16} \cdot 32 = 22$ lira alır, B 10 lira alır. (c) Oyun en çok $a + b - 1$ turda biter ve A, bunların en az $a$ tanesini kazandığında kazanır:
$$ P(\text{A kazanır}) = \frac{1}{2^{a+b-1}} \sum_{k=a}^{a+b-1} \binom{a + b - 1}{k}. $$
:::

::: hint exr:bdi-how-many
$\frac{X}{n}$ için @exr:rvr-chebyshev alıştırmasının (b) maddesini $k\sigma = 0.1$ ile kullanın ve $p(1 - p) \le \frac{1}{4}$ olduğunu kullanın.
:::

::: solution exr:bdi-how-many
(a) $\frac{X}{n}$ oranının ortalaması $p$, varyansı $\sigma^2 = \frac{p(1 - p)}{n}$ olur. $\sigma = 0$ ise olasılık 0'dır. Değilse @exr:rvr-chebyshev alıştırmasının (b) maddesinde $k = \frac{0.1}{\sigma}$ alın. Sınır $\frac{1}{k^2} = \frac{\sigma^2}{0.01} = \frac{p(1 - p)}{0.01\, n}$ olur. $p(1 - p) \le \frac{1}{4}$ olduğundan bu en çok $\frac{25}{n}$ olur. (b) $n \ge 500$ için $\frac{25}{n} \le 0.05$. Demek ki her $p$ için 500 atış yeter. (c) 0.1 yerine $\varepsilon$ alınırsa aynı adımlar $\frac{1}{4 \varepsilon^2 n}$ sınırını verir ve bu, $n$ büyüdükçe 0'a gider.
:::
