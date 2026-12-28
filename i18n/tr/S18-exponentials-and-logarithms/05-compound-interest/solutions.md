---
title: Çözümler
source: content/S18-exponentials-and-logarithms/05-compound-interest/solutions.md
source_hash: "5dcd436a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmpd-yearly
1. $2500 \cdot 1.03^8 \approx 3166.93$ lira.
2. $20\,000 \cdot 1.05^{-6} \approx 14\,924.31$ lira.
3. $(1 + r)^5 = \frac{5000}{4000} = 1.25$ olduğundan $1 + r = 1.25^{1/5} \approx 1.0456$ olur ve faiz oranı yaklaşık $\%4.56$'dır.
4. Bileşik faizli hesap her yıl kendi tutarının $r$ katı kadar faiz kazanır. @prop:cmpd-beats-simple gereğince bu tutar, en az $P$ olan basit faizli tutardan büyüktür. Basit faizli hesap ise yalnızca $rP$ kazanır. Yani bileşik faizli hesap ikinci yıldan başlayarak her yıl daha çok faiz kazanır ve aradaki fark büyür.
:::

::: answer chk:cmpd-periods
1. $8000 \cdot 1.005^{24} \approx 9017.28$ lira.
2. Bir dönemin faiz oranı $\%2.5$'tir ve 4 yılda 8 dönem vardır.
3. @prop:cmpd-split önermesinde $r = 0.12$, $n = 6$ ve $k = 2$ alın: $1.01^{12} > 1.02^6$. Hesap makinesi $1.01^{12} \approx 1.12683$ ve $1.02^6 \approx 1.12616$ verir.
4. Küçük bir $s$ için $s^2$ karesi $s$'den çok daha küçüktür. Örneğin $s = 0.01$ için $\frac{s^2}{4} = 0.000025$ olur ve bu, $s$'nin 400'de 1'idir.
:::

::: answer chk:cmpd-effective
1. $1.02^4 - 1 \approx 0.0824$, yani $\%8.24$.
2. $\left(1 + \frac{0.049}{12}\right)^{12} \approx 1.05012$. Demek ki faizin aylık eklendiği yıllık $\%4.9$ daha iyidir, ama fark küçüktür.
3. $1.015^{12} - 1 \approx 0.1956$, yani $\%19.56$.
4. 9 ay, yılın $\frac34$'üdür: $2000 \cdot 1.06^{3/4} \approx 2089.34$ lira.
:::

::: answer chk:cmpd-saving
1. $\frac{3^8 - 1}{3 - 1} = \frac{6560}{2} = 3280$.
2. $500 \cdot \frac{1.03^6 - 1}{0.03} \approx 3234.20$ lira.
3. $R = \frac{4000 \cdot 0.06 \cdot 1.06^3}{1.06^3 - 1} \approx 1496.44$ lira.
4. Her yılın faizi, borcun $r$ katıdır. Borç azalır, bu yüzden faiz de azalır ve aynı ödemenin daha büyük bir kısmı borca gider.
:::

::: answer chk:cmpd-depreciation
1. $30\,000 \cdot 0.75^3 = 12\,656.25$ lira.
2. $0.88^5 \approx 0.5277$, yani yaklaşık $\%52.77$.
3. $1000 \cdot 1.02^{-10} \approx 820.35$ lira.
4. $1.1^{10} \approx 2.5937$. Evet, $2.4414$ ile $2.6130$ arasındadır. @prop:cmpd-split bunu ispatlamaz, çünkü 10, 4'ün katı değildir ve 12, 10'un katı değildir.
:::

## Alıştırmalar

::: solution exr:cmpd-amounts
(a) $3000 \cdot 1.04^6 \approx 3795.96$ lira. (b) $3000 \cdot 1.01^{24} \approx 3809.20$ lira. (c) $3000 \cdot \left(1 + \frac{0.04}{12}\right)^{72} \approx 3812.23$ lira.
:::

::: solution exr:cmpd-present-values
$\%3$'te: $15\,000 \cdot 1.03^{-10} \approx 11\,161.41$. $\%6$'da: $15\,000 \cdot 1.06^{-10} \approx 8375.92$. Faiz oranı yüksek olunca daha küçük bir tutar aynı 15 000 liraya ulaşır.
:::

::: solution exr:cmpd-effective-rates
(a) $\left(1 + \frac{0.09}{12}\right)^{12} - 1 \approx \%9.381$. (b) $1.045^2 - 1 = \%9.2025$. (c) $1.025^4 - 1 \approx \%10.381$.
:::

::: solution exr:cmpd-sums
(a) $\frac{1.1^5 - 1}{0.1} = 6.1051$. (b) $m = \frac12$ ve $n = 10$ ile: $\frac{(1/2)^{10} - 1}{1/2 - 1} = 2 - \frac{1}{2^9} = 1.998046875$.
:::

::: solution exr:cmpd-laptop
1, 2, 3 ve 4 yıl sonra değerler 21 000, 14 700, 10 290 ve 7203 liradır. 5 yıl sonra değer 5042.10 liradır, yani değer ilk kez 5 yıl sonra 6000 liranın altına düşer.
:::

::: solution exr:cmpd-simple-compound
Basit faiz: $5000 \cdot 1.7 = 8500$. Bileşik faiz: $5000 \cdot 1.07^{10} \approx 9835.76$. Faizin faizi yaklaşık 1335.76 liradır.
:::

::: solution exr:cmpd-double-rate
$(1 + r)^8 = 2$ eşitliğinden $1 + r = 2^{1/8} \approx 1.0905$ bulunur, yani yaklaşık $\%9.05$. $(1 + r)^{20} = 3$ eşitliğinden $1 + r = 3^{1/20} \approx 1.0565$ bulunur, yani yaklaşık $\%5.65$.
:::

::: solution exr:cmpd-not-multiple
(a) Aylık: $1000 \cdot 1.01^{12} \approx 1126.83$. Günlük: $1000 \cdot \left(1 + \frac{0.12}{365}\right)^{365} \approx 1127.47$. (b) Önerme, $n$ ile $kn$'yi bir $k$ doğal sayısı için karşılaştırır. Ama 365, 12'nin katı değildir, bu yüzden hiçbir $k$ uymaz. (c) $n = 12$, $k = 2$ alın, sonra $n = 365$, $k = 2$ alın. Değerler yaklaşık 1127.16 ve 1127.49'dur.
:::

::: solution exr:cmpd-three-offers
A: $\%7$. B: $\left(1 + \frac{0.068}{12}\right)^{12} - 1 \approx \%7.016$. C: $\left(1 + \frac{0.0685}{365}\right)^{365} - 1 \approx \%7.089$. Demek ki en iyisi C, en kötüsü A'dır; oysa en yüksek nominal faiz oranı A'dadır.
:::

::: solution exr:cmpd-monthly-plan
@prop:cmpd-savings önermesiyle dönem olarak ayları kullanın: $D = 100$, oran $0.005$ ve $n = 60$. O zaman $S = 100 \cdot \frac{1.005^{60} - 1}{0.005} \approx 6977.00$ lira olur. Yatırılan para 6000 liradır, bu yüzden faiz yaklaşık 977.00 liradır.
:::

::: solution exr:cmpd-car-loan
Dönem olarak aylar, $m = 1.005$ ve $n = 36$ ile: $R = \frac{1\,500\,000 \cdot 0.005 \cdot 1.005^{36}}{1.005^{36} - 1} \approx 45\,632.91$ lira olur. Ödemelerin toplamı yaklaşık $36 \cdot 45\,632.91 = 1\,642\,784.76$ lira eder, yani faiz yaklaşık 142 784.76 liradır.
:::

::: solution exr:cmpd-real-growth
Bir yılda birikim 1.04 çarpanıyla, fiyatlar 1.025 çarpanıyla büyür. Böylece reel değer $\frac{1.04}{1.025} \approx 1.0146$ çarpanıyla, yani yılda yaklaşık $\%1.46$ büyür. 10 yıl sonra: $10\,000 \cdot \left(\frac{1.04}{1.025}\right)^{10} \approx 11\,563.64$ lira.
:::

::: solution exr:cmpd-half-value
$0.85^4 \approx 0.522$ ve $0.85^5 \approx 0.444$, bu yüzden değer ilk kez 5 yıl sonra yarının altına düşer. Tam 4 yılda yarıya inmesi için $(1 - d)^4 = \frac12$ gerekir, yani $1 - d = \left(\frac12\right)^{1/4} \approx 0.8409$ ve $d \approx \%15.91$.
:::

::: solution exr:cmpd-start-of-year
$m = 1 + r$ olsun. $k$. yılın başındaki para $n - k + 1$ yıl faiz kazanır, bu yüzden $D m^{n-k+1}$ olur. Toplam, @prop:cmpd-sum gereğince $D(m + m^2 + \dots + m^n) = D m (1 + m + \dots + m^{n-1}) = D(1 + r) \cdot \frac{(1 + r)^n - 1}{r}$ eder. Her para, @prop:cmpd-savings önermesindekinden bir yıl önce yatırıldığı için toplam, oradaki toplamın $1 + r$ katıdır.
:::

::: solution exr:cmpd-two-accounts
B'de $6000 \cdot 1.06^t$, A'da $10\,000 \cdot 1.03^t$ vardır. Oranları $0.6 \cdot \left(\frac{1.06}{1.03}\right)^t$ olur. $\frac{1.06}{1.03} > 1$ çarpanı bu oranı her sınırın üstüne çıkarır, bu yüzden oran 1'i geçer. 17 yıl sonra B'de yaklaşık 16 156.64 lira, A'da yaklaşık 16 528.48 lira vardır. 18 yıl sonra B'de yaklaşık 17 126.03 lira, A'da yaklaşık 17 024.33 lira vardır. Yani B'deki para ilk kez 18. yılın sonunda daha çok olur.
:::

::: hint exr:cmpd-loan-present
$\frac{R}{m}$ çarpanını dışarı alın ve @prop:cmpd-sum önermesini $\frac1m$ çarpanıyla kullanın. Sonra sonucu @prop:cmpd-loan önermesindeki $R$ formülüyle karşılaştırın.
:::

::: hint exr:cmpd-forever
$B_k = \left(L - \frac{R}{r}\right) m^k + \frac{R}{r}$ yazın. $L - \frac{R}{r}$ ifadesinin işareti üç durumu belirler ve @prop:dbl-bernoulli gereğince $m^k \ge 1 + kr$ olur. Ödül fonu için $\frac{5000}{0.04} = 125\,000$ lira gerekir.
:::

::: hint exr:cmpd-ceiling
Önce $\left(1 + \frac{r}{n}\right)\left(1 - \frac{r}{n}\right) < 1$ olduğunu gösterin ve $n$. kuvvetini alın. Sonra @prop:dbl-bernoulli önermesiyle $\left(1 - \frac{r}{n}\right)^n \ge 1 - r$ bulun. $r = 0.12$ için sınır $\frac{1}{0.88} \approx 1.13636$ olur.
:::
