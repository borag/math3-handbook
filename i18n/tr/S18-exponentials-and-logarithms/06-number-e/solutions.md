---
title: Çözümler
source: content/S18-exponentials-and-logarithms/06-number-e/solutions.md
source_hash: "cbd2f25b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:enum-more-often
1. $a_3 = \frac{64}{27} \approx 2.370$.
2. Üç aylık bir dönemin çarpanı $1.01$'dir, bu yüzden tutar $5000 \cdot 1.01^4 \approx 5203.02$ olur.
3. $\left(\frac34\right)^2 = 0.5625$ ve $1 + 2 \cdot \left(-\frac14\right) = 0.5$. Demek ki $0.5625 > 0.5$ olur.
4. Daha büyüktür: @prop:enum-rise önermesi $n = 100$ için $a_{99} < a_{100}$ verir.
:::

::: answer chk:enum-limit
1. $b_4 = \frac{3125}{1024} \approx 3.052$. Demek ki $e < 3.052$ olur.
2. $2.594 < e < 2.853$, uzunluğu $0.259$ olan bir aralık.
3. $a_{1000} \approx 2.7169$ ve $e > a_{1000} > 2.7$.
4. $n \ge 30\,000$ için $\frac3n \le 0.0001$ olur. Demek ki $n = 30\,000$ işe yarar.
:::

::: answer chk:enum-continuous
1. $2000 e^{0.12} \approx 2254.99$ lira.
2. Bir yılın çarpanı $e^{0.1} \approx 1.105\,17$'dir, bu yüzden oran yaklaşık $\%10.517$'dir.
3. $\frac{0.5}{n} = \frac{1}{2n} = \frac1m$ ve $n = \frac{m}{2}$, bu yüzden tutar $a_m^{0.5}$ olur.
4. Aylık: $1.005^{12} \approx 1.061\,68$. Sürekli: $e^{0.059} \approx 1.060\,78$. $\%6$'lık teklif daha çok verir.
:::

::: answer chk:enum-natural-exp
1. $2 < e < 3$ ve $0.5 > 0$ olduğundan $2^{0.5} < e^{0.5} < 3^{0.5}$ olur. $x = -1$ için sıra tersine döner: $3^{-1} < e^{-1} < 2^{-1}$.
2. $1.2 < e^{0.2} < \frac{1}{0.8} = 1.25$. Hesap makinesi $1.2214$ verir.
3. $\frac{e - 1}{1} \approx 1.718$, yani 1'den büyüktür.
4. $y = 1 + x$. $x = 1$ noktasında doğrunun yüksekliği 2'dir ve $e > 2$ olur.
:::

::: answer chk:enum-series
1. $5! = 120$, $6! = 720$ ve $\frac{8!}{6!} = 7 \cdot 8 = 56$.
2. $a_4 = 1 + 1 + \frac12 \cdot \frac34 + \frac16 \cdot \frac34 \cdot \frac24 + \frac{1}{24} \cdot \frac34 \cdot \frac24 \cdot \frac14 = 2 + \frac38 + \frac{1}{16} + \frac{1}{256} = \frac{625}{256}$.
3. $s_5 = \frac{163}{60} \approx 2.716\,67$. $\frac{1}{5! \cdot 5} = \frac{1}{600}$ ile $2.716\,66 < e \le \frac{1631}{600} \approx 2.718\,33$ buluruz.
4. $k \ge 2$ için terim, $\frac{1}{k!}$ ile $1 - \frac{i}{n}$ biçimindeki çarpanların çarpımıdır ve bu çarpanların her biri 1'den küçüktür.
:::

## Alıştırmalar

::: solution exr:enum-table
$a_5 \approx 2.488$, $b_5 \approx 2.986$, $a_6 \approx 2.522$ ve $b_6 \approx 2.942$. Demek ki $2.522 < e < 2.942$ ve $n = 6$ için aralık daha kısadır.
:::

::: solution exr:enum-daily
$\left(1 + \frac{1}{365}\right)^{365} \approx 2.714\,57$ lira, yani $e$'den yaklaşık $0.0037$ azdır.
:::

::: solution exr:enum-three-banks
Üç aylık: $2500 \cdot 1.02^{12} \approx 3170.60$ lira. Aylık: $2500 \left(1 + \frac{0.08}{12}\right)^{36} \approx 3175.59$ lira. Sürekli: $2500 e^{0.24} \approx 3178.12$ lira.
:::

::: solution exr:enum-powers
$2^{1.5} \approx 2.828 < e^{1.5} \approx 4.482 < 3^{1.5} \approx 5.196$ ama $3^{-2} \approx 0.111 < e^{-2} \approx 0.135 < 2^{-2} = 0.25$. $0 < a < c$ için @prop:rexp-base-order önermesi, $x > 0$ olduğunda $a^x < c^x$ verir, $x < 0$ olduğunda ise sıra tersine döner.
:::

::: solution exr:enum-factorials
$7! = 5040$ ve $s_7 \approx 2.718\,254$. $\frac{1}{5040 \cdot 7} \approx 0.000\,028$ ile $2.718\,253 < e < 2.718\,283$ buluruz.
:::

::: solution exr:enum-present
$5000 e^{-0.18} \approx 4176.35$ lira.
:::

::: solution exr:enum-offers
$\%7$; $e^{0.068} - 1 \approx \%7.037$; $\left(1 + \frac{0.069}{12}\right)^{12} - 1 \approx \%7.122$. Aylık teklif en iyisidir.
:::

::: solution exr:enum-chord-bounds
$1.5 < e^{0.5} < 2$, $1.25 < e^{0.25} < 1.334$ ve $1.1 < e^{0.1} < 1.112$. Hesap makinesi $1.6487$, $1.2840$ ve $1.1052$ verir.
:::

::: solution exr:enum-any-rate
Sol taraftaki kesir $\frac{(n + r)(n - 1)}{n(n - 1 + r)}$ olur ve payı paydasından $r$ eksiktir. $x = -\frac{r}{n(n-1+r)}$ olsun. O zaman $-1 < x < 0$ olur ve Bernoulli'nin kesin eşitsizliği $(1 + x)^n > 1 + nx = \frac{n - 1}{n - 1 + r}$ verir. Böylece şu eşitsizlik elde edilir:
$$\frac{c_n}{c_{n-1}} = \left(1 + \frac{r}{n-1}\right)(1 + x)^n > \frac{n - 1 + r}{n - 1} \cdot \frac{n - 1}{n - 1 + r} = 1.$$
:::

::: solution exr:enum-ratio-one
(a) Taban 1'den büyüktür ve $r \le k$ olur; @prop:rexp-order-real kullanın. (b) Bernoulli $\left(1 - \frac{1}{m+1}\right)^k \ge 1 - \frac{k}{m+1} > 0$ verir. Çarpmaya göre tersleri alın. (c) Sınır $1 + \frac{k}{m + 1 - k}$ olur ve bu sayı 1'e yaklaşır. $r = 0.05$ için $k = 1$ alın: $m > 10\,000$ olduğunda $1 + \frac1m$ sınırı $1.0001$'den küçüktür.
:::

::: solution exr:enum-left-chords
$1 + h < e^h < \frac{1}{1-h}$ eşitsizliğinde çarpmaya göre tersleri alın: $1 - h < e^{-h} < \frac{1}{1+h}$. Böylece $1 - e^{-h}$, $1 - \frac{1}{1+h} = \frac{h}{1+h}$ ile $h$ arasında kalır. $h$'ye bölün.
:::

::: solution exr:enum-minus
(a) $0.25$, $0.3487$ ve $0.3660$. (b) $1 - \frac1n = \frac{n-1}{n} = \frac{1}{1 + \frac{1}{n-1}}$ ve $n$. kuvveti $\frac{1}{b_{n-1}}$ verir. $b_{n-1}$ sayıları $e$'ye doğru azalır, bu yüzden çarpmaya göre tersleri $\frac1e$'e doğru artar.
:::

::: solution exr:enum-e-squared
(a) $\left(1 + \frac1m\right)^{2m} = a_m^2$ ve $0 < a_m < e$ olduğundan $a_m^2 < e^2$ olur. (b) $7.3743$ ve $7.388\,995$; $e^2 \approx 7.389\,056$. Seri çok daha yakındır.
:::

::: solution exr:enum-doubling-time
$e^{0.65} \approx 1.916 < 2 < e^{0.7} \approx 2.014$, bu yüzden 13 ile 14 arasındaki bir $t$ için $e^{0.05t} = 2$ olur. $\%p$ için $t = \frac{70}{p}$ süresi $e^{0.7} \approx 2$ çarpanını verir.
:::

::: hint exr:enum-not-fraction
$q! \, e = p \cdot (q-1)!$ ve $q! \, s_q$ sayıları doğal sayıdır. Aralarındaki fark 0'dan büyüktür ve en çok $\frac1q < 1$ olur.
:::

::: hint exr:enum-factorial-bounds
(a) Çarpımda $\frac{(k+1)^k}{k^k}$ çarpanları zincir biçiminde sadeleşir. (b) Her $a_k$ sayısı $e$'den küçük, her $b_k$ sayısı $e$'den büyüktür, bu yüzden çarpımlar $e^{n-1}$'in iki yanında kalır.
:::

::: hint exr:enum-pi
$e^{\pi/e - 1} > \frac{\pi}{e}$. İki tarafın $e$ kuvvetini alın.
:::
