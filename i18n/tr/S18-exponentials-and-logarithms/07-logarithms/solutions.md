---
title: Çözümler
source: content/S18-exponentials-and-logarithms/07-logarithms/solutions.md
source_hash: "feec6c52"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:logd-question
1. 3 ile 4 arasında, çünkü $3^3 = 27 < 50 < 81 = 3^4$.
2. $x = 3$, $x = -2$ ve $x = \frac{1}{2}$.
3. $2^{2.3} \approx 4.92 < 5 < 5.10 \approx 2^{2.35}$, bu yüzden $x \approx 2.3$.
4. $\frac{1}{3}$'in her kuvveti pozitiftir, bu yüzden hiçbiri 0 değildir.
:::

::: answer chk:logd-definition
1. $2$, $-4$, $0$ ve $\frac{1}{3}$.
2. $\log_6 216 = 3$ ve $4^{1/2} = 2$.
3. @prop:logd-cancel önermesine göre $12$ ve $-4$.
4. $x = 5^{-1} = \frac{1}{5}$. $x^4 = 16$ ve $x > 0$ olduğundan $x = 2$.
:::

::: answer chk:logd-common-natural
1. $5$, $-3$, $5$ ve $0$.
2. $1000 \le 4321 < 10\,000$, bu yüzden $3 \le \log 4321 < 4$ ve 4321 sayısı 4 basamaklıdır.
3. $\log 3^{50} = 50 \log 3 \approx 23.86$, bu yüzden $3^{50}$ sayısı 24 basamaklıdır.
4. Daha büyüktür: $e < 10$ olduğundan ve $\ln$ artan olduğundan $\ln 10 > \ln e = 1 = \log 10$.
:::

::: answer chk:logd-graphs
1. Tanım kümesi bütün $x > 0$ sayılarıdır, görüntü kümesi bütün gerçek sayılardır ve nokta $(5, 1)$'dir.
2. $\log_3 10 > \log_3 9 = 2$ ve $\log_{1/3} 10 < \log_{1/3} 9 = -2$.
3. Tanım kümesi $x > -2$'dir ve asimptot $x = -2$'dir.
4. $x > 2^{20} = 1\,048\,576$ için.
:::

::: answer chk:logd-estimate
1. $2^5 > 5^2$, bu yüzden $\frac{5}{2} > \log_2 5$; bu bir üst sınırdır.
2. $10^2 > 3^4$, bu yüzden $\log 3 < \frac{2}{4} = 0.5$.
3. $8 = 2^3$, bu yüzden $\log_2 8 = 3$. $\log_2 3 = \frac{p}{q}$ ise $2^p = 3^q$ olur; yani bir çift sayı bir tek sayıya eşit olur.
4. Daha büyüktür: $3^{12} = 531\,441 > 524\,288 = 2^{19}$. $2^{12}$'ye bölün.
:::

## Alıştırmalar

::: solution exr:logd-compute
$6$, $-3$, $7$, $\frac{1}{2}$, $\frac{3}{2}$ ($9^{3/2} = 27$ olduğundan) ve $-4$ ($\left(\frac{1}{2}\right)^{-4} = 16$ olduğundan).
:::

::: solution exr:logd-forms
$\log_7 49 = 2$, $\log_2 \frac{1}{32} = -5$, $\log_{100} 10 = \frac{1}{2}$, $3^5 = 243$, $10^{-1} = 0.1$ ve $e^0 = 1$.
:::

::: solution exr:logd-solve
$x = 3^5 = 243$. $x^4 = 81$ ve $x > 0$ olduğundan $x = 3$. $x + 1 = 8$ olduğundan $x = 7$. $2x = 6^0 = 1$ olduğundan $x = \frac{1}{2}$. Son olarak $x = \log_2 7 \approx 2.807$.
:::

::: solution exr:logd-search
$3^2 = 9 < 20 < 27 = 3^3$. Sonra $3^{2.7} \approx 19.42$ ve $3^{2.8} \approx 21.67$, bu yüzden $2.7 < x < 2.8$. Sonra $3^{2.72} \approx 19.85$ ve $3^{2.73} \approx 20.07$, bu yüzden $2.72 < x < 2.73$, yani $x = 2.72\ldots$'dir. Bölme işlemi $2.7268\ldots$ verir.
:::

::: solution exr:logd-digits
$64 \log 2 \approx 19.27$, bu yüzden $2^{64}$ sayısı 20 basamaklıdır. $100 \log 5 \approx 69.90$, bu yüzden $5^{100}$ sayısı 70 basamaklıdır. $20 \log 7 \approx 16.90$, bu yüzden $7^{20}$ sayısı 17 basamaklıdır.
:::

::: solution exr:logd-domain
$x > -4$, asimptot $x = -4$. $x < 5$, asimptot $x = 5$. $x > 3$, asimptot $x = 3$.
:::

::: solution exr:logd-bounds
$3^2 = 9 < 10 = 10^1$, bu yüzden @prop:logd-estimate önermesine göre $\frac{2}{1} < \log_3 10$. $3^{21} > 10^{10}$, bu yüzden $\frac{21}{10} > \log_3 10$.
:::

::: solution exr:logd-compare-logs
$25 < 27 = 3^3$, bu yüzden $\log_3 25 < 3$ ve $10 > 8 = 2^3$, bu yüzden $\log_2 10 > 3$. Böylece $\log_3 25 < 3 < \log_2 10$. Aynı biçimde $2 < 3$ için $\log_3 2 < 1 < \log_2 3$ bulunur.
:::

::: solution exr:logd-irrational-log2
$1 < 2 < 10$ olduğundan $0 < \log 2 < 1$. $\log 2 = \frac{p}{q}$ olsun; burada $p, q \ge 1$ doğal sayılardır. @prop:logd-estimate önermesine göre $10^p = 2^q$. 5 sayısı $10^p$'yi böler. Ama $2^q$'yu bölmez, çünkü $2^q$'nun 2'den başka asal çarpanı yoktur. Bu imkânsızdır.
:::

::: solution exr:logd-irrational-more
$\log_2 5 = \frac{p}{q}$ ise $p \ge 1$ ve $2^p = 5^q$ olur; yani bir çift sayı bir tek sayıya eşit olur. $\log_3 2 = \frac{p}{q}$ ise $0 < \frac{p}{q} < 1$ ve $3^p = 2^q$ olur; yani bir tek sayı bir çift sayıya eşit olur. Ama $\log_4 8 = \frac{3}{2}$ rasyonel bir sayıdır, çünkü $4^{3/2} = 8$.
:::

::: solution exr:logd-slope-three
$c = \ln 3 \approx 1.0986$ ve $h = \frac{1}{10c} \approx 0.0910$. Eğim $1.0986$ ile $\frac{10}{9} \cdot 1.0986 \approx 1.2207$ arasındadır. Hesap makinesi yaklaşık $1.1554$ verir. $10^x$ fonksiyonunun $(0, 1)$ noktasındaki eğimi $\ln 10 \approx 2.303$'tür.
:::

::: solution exr:logd-inverse
$2^x$ fonksiyonunun görüntü kümesi bütün pozitif sayılardır, bu yüzden $f$ fonksiyonunun görüntü kümesi bütün $y > -1$ sayılarıdır. $y = 3 \cdot 2^x - 1$ eşitliğinden $2^x = \frac{y + 1}{3}$ bulunur, bu yüzden $f^{-1}(y) = \log_2 \frac{y + 1}{3}$ olur ve tanım kümesi $y > -1$'dir. Sonra $f\left(f^{-1}(y)\right) = 3 \cdot \frac{y + 1}{3} - 1 = y$.
:::

::: solution exr:logd-bacteria
$t$ dakika sonra kültür $2^{t/20}$ katına çıkmıştır. $2^{t/20} = 1000$ eşitliğinden $t = 20 \log_2 1000 \approx 199.3$ bulunur. $9 < \log_2 1000 < 10$ olduğundan $180 < t < 200$.
:::

::: hint exr:logd-first-digit
$a = 10^f$ alın; o zaman $n = a \cdot 10^k$ ve $1 \le a < 10$ olur. Bu bilimsel gösterimdir ve $n$ sayısının ilk rakamı $a$'nın tam kısmıdır. Şimdi ancak ve ancak $\log d \le f < \log (d + 1)$ ise $d \le a < d + 1$ olur. $2^{100}$ için $f = 0.103 < 0.301 = \log 2$, bu yüzden ilk rakam 1'dir.
:::

::: hint exr:logd-not-power
$\log_2 n = \frac{p}{q}$ eşitliğinden $2^p = n^q$ bulunur. $n = 2^a m$ yazın; burada $m$ tek sayıdır. $m > 1$ ise $m$ sayısı $2^p$'yi böler ama 2'nin bir kuvvetini bölen tek sayı yalnızca 1'dir.
:::

::: hint exr:logd-slower
$x < 0$ için $2^x > 0 > x$. $x \ge 0$ için $n$, $x$'in tam kısmı olsun; yani $n \le x < n + 1$. @prop:dbl-bernoulli önermesine göre $2^x \ge 2^n \ge 1 + n > x$. Sonra $x > 0$ için $2^x > x$ eşitsizliğine artan $\log_2$ fonksiyonunu uygulayın.
:::
