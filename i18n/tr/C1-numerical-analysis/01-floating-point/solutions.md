---
title: Çözümler
source: content/C1-numerical-analysis/01-floating-point/solutions.md
source_hash: "dd960ce7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flp-numbers
1. $e = -1$ için normal sayılar $(1.d_1)_2 \cdot 2^{e}$ şunlardır: $1/2, 3/4$; sonra $1, 3/2$ ve $2, 3$. Tek pozitif alt normal sayı $(0.1)_2 \cdot 2^{-1} = 1/4$'tür.
2. $\operatorname{ulp}(3) = 2^{1 - 52} = 2^{-51} \approx 4.4 \cdot 10^{-16}$. $2^{9} \le 1000 < 2^{10}$ olduğundan $\operatorname{ulp}(1000) = 2^{-43} \approx 1.1 \cdot 10^{-13}$. $2^{-1030}$ sayısı $2^{-1022}$'nin altındadır, bu yüzden boşluğu $2^{-1074}$'tür.
3. $2^{24} + 1 = 16777217$. $2^{24}$'e kadar her tam sayının en çok 24 ikili basamağı vardır, $2^{24} + 1$ ise 25 basamak ister.
:::

::: answer chk:flp-rounding
1. $[2, 4)$ aralığında boşluk $1/2$'dir, bu yüzden $2.6$ sayısı $2.5$'e gider. $[4, 8)$ aralığında boşluk $1$'dir ve $4.5$, $4 = (1.00)_2 \cdot 2^2$ ile $5 = (1.01)_2 \cdot 2^2$ sayılarına eşit uzaklıktadır. $4$'ün son basamağı çifttir, bu yüzden $4.5$ sayısı $4$'e gider.
2. $1 + 3u$, $1 + 2u$ ile $1 + 4u$ sayılarının tam ortasındadır, yani iki komşusuna eşit uzaklıktadır. $M$ tam sayısı birincisi için $2^{52} + 1$, ikincisi için $2^{52} + 2$'dir, bu yüzden $\operatorname{fl}(1 + 3u) = 1 + 4u = 1 + 2^{-51}$.
3. Hayır, $7 > 2 \cdot 3$. Ama $7 - 3 = 4$ her ikili sistemde vardır, bu yüzden sonuç yine de kesindir: lemma yeterlidir, gerekli değildir.
:::

::: answer chk:flp-sums
1. $\gamma_{999999} = 999999 u / (1 - 999999 u) \approx 1.1 \cdot 10^{-10}$.
2. Önce küçük terimler: toplamları uzun süre kesin kalır ve @eq:flp-sum-partial gereğince küçük kısmi toplamlar küçük hata verir. $1$ önce gelirse $1 + 2^{-60}$ her seferinde $1$'e yuvarlanır.
3. Adım 1: $y = 1$, $t = 1$, $c = 0$, $s = 1$. Adım 2: $y = u$, $t = \operatorname{fl}(1 + u) = 1$, $c = (1 - 1) - u = -u$, $s = 1$. Adım 3: $y = u - (-u) = 2u$, $t = 1 + 2u$, $c = 2u - 2u = 0$, $s = 1 + 2u$, yani kesin toplam.
:::

::: answer chk:flp-cancellation
1. $\sqrt{x^2 + 1} - x = 1/(\sqrt{x^2 + 1} + x)$.
2. $\cos 10^{-4} \approx 1 - 5 \cdot 10^{-9}$, bu yüzden çarpan yaklaşık $4 \cdot 10^{8}$'dir: 16 basamağın yaklaşık 8'i kaybolur, @fig:flp-cancellation içindeki gibi.
3. $b > 0$ için. O zaman $\sqrt{b^2 - 4ac} \approx b$ olur ve $-b + \sqrt{b^2 - 4ac}$ işlemi birbirine çok yakın sayıları çıkarır.
:::

::: answer chk:flp-conditioning
1. $1/x$ için $\kappa = \lvert x \cdot (-1/x^2) \cdot x \rvert = 1$. $\sin$ için $\kappa = \lvert x \cos x / \sin x \rvert$. $\operatorname{fl}(\pi)$ noktasında sinüs yaklaşık $1.22 \cdot 10^{-16}$'dır, bu yüzden $\kappa \approx 2.6 \cdot 10^{16}$ olur ve $\sin \pi = 0$ için doğru bir basamak bile beklenemez.
2. $\lvert x/(x - 1) \rvert$ değerinin büyük olduğu, 1'e yakın $x$ için.
3. $\Delta r \approx 2^{-23} \cdot 20^{19} / 19! \approx 5.1$. Gerçek kök $20.847$'ye kayar: $5$'lik bir kayma, birinci mertebe kestirimin geçerli olduğu aralığın çok dışındadır.
:::

::: answer chk:flp-stability
1. $\operatorname{fl}(xy) = xy(1 + \delta) = \bigl( x(1 + \delta) \bigr) y$, yani yalnızca $x$'teki $\lvert \delta \rvert \le u$ bağıl değişim, sonucu kesin yapar.
2. İki hata da $0$'dır. @lem:flp-sterbenz gereğince $2^{-52}$ farkı kesin olarak hesaplanır, bu yüzden veriyi değiştirmeye gerek yoktur.
3. @prop:flp-recurrence-unstable gereğince en çok $\frac{1}{31} \cdot 10!/30! \approx 4.4 \cdot 10^{-28}$'dir, bu da son adımların yuvarlama hatalarının çok altındadır.
:::

::: answer chk:flp-horner
1. $q_3 = 1$, $q_2 = -2$, $q_1 = (-2)(-2) - 2 = 2$, $q_0 = (-2)(2) + 5 = 1$. Yani $p(-2) = 1$ ve $p(x) = (x + 2)(x^2 - 2x + 2) + 1$.
2. $n$ adımın her birinde iki işlem, yani $2n$: bir çarpma ve bir toplama.
3. $x = 1$ noktasında bütün terimler pozitiftir, bu yüzden $\operatorname{cond}(p, 1) = 3/3 = 1$. Pozitif terimlerin toplamı sadeleşmez.
:::

## Alıştırmalar

::: solution exr:flp-single
1. $\varepsilon_{\mathrm{mach}} = 2^{-23} \approx 1.19 \cdot 10^{-7}$ ve $u = 2^{-24} \approx 5.96 \cdot 10^{-8}$. En büyük sayı $(2 - 2^{-23}) \cdot 2^{127} \approx 3.40 \cdot 10^{38}$, en küçük normal sayı $2^{-126} \approx 1.18 \cdot 10^{-38}$, en küçük alt normal sayı $2^{-126 - 23} = 2^{-149} \approx 1.40 \cdot 10^{-45}$'tir.
2. İşaret için bir bit, $d_1, \dots, d_{23}$ için 23 bit ve 254 üs ile iki özel örüntü için 8 bit: toplam 32 bit.
3. Yaklaşık $-\log_{10} u \approx 7.2$ ondalık basamak.
:::

::: solution exr:flp-count
1. 16 pozitif normal sayı ve 3 pozitif alt normal sayı vardır. Negatif sayılar ve $0$ ile birlikte $2 \cdot 19 + 1 = 39$ sayı olur.
2. Bir normal sayıda $d_0$ için $\beta - 1$ seçenek, her diğer basamak için $\beta$ seçenek ve $e_{\max} - e_{\min} + 1$ üs vardır. Bir alt normal sayıda sıfırdan farklı $d_1, \dots, d_{p - 1}$ basamakları için $\beta^{p - 1} - 1$ seçenek vardır.
3. Çift duyarlıkta $2046 \cdot 2^{52}$ pozitif normal ve $2^{52} - 1$ pozitif alt normal sayı vardır, yani toplam $2(2047 \cdot 2^{52} - 1) + 1 = 2^{64} - 2^{53} - 1$ sayı. Fark, sonsuzların ve NaN'ların $2^{53}$ örüntüsü ile ikinci sıfır $-0$'dır.
:::

::: solution exr:flp-tenth
1. $0.1 = (0.0\,0011\,0011\,0011\ldots)_2$ ve $0011$ bloğu tekrar eder. Yani $0.1 = (1.1001\,1001\,1001\ldots)_2 \cdot 2^{-4}$ olur ve noktadan sonra $1001$ bloğu gelir.
2. Noktadan sonra 13 blok tutarız. Ardından gelen $1001\ldots$ basamakları son basamak biriminin yarısından büyüktür, bu yüzden son blok $1010$'a yuvarlanır. Onaltılık tabanda bu `0x1.999999999999ap-4` olur.
3. Yukarı yuvarladığımız için daha büyüktür. $5.55 \cdot 10^{-17}$ bağıl hatası yaklaşık $u/2$'dir.
:::

::: solution exr:flp-exact
1. Kesin olanlar: $3/2$ ve @lem:flp-sterbenz gereğince $0.75 - 0.5$. Kesin olmayanlar: $2^{60} + 1$ ($2^{60}$ civarında boşluk $2^{8}$'dir), $1/3$ (sonsuz ikili açılım) ve $2^{-1075}$ (iki komşusuna eşit uzaklıktadır ve $0$'a gider).
2. $x - y = k \cdot 2^{-1074}$ olur, burada $k \ne 0$ bir tam sayıdır. Bu yüzden $\lvert x - y \rvert \ge 2^{-1074}$ ve $2^{-1074}$ biçimde bulunduğundan yuvarlama bu sınırı korur.
3. $x = 1.5 \cdot 2^{-1022}$ ve $y = 2^{-1022}$ normaldir, $x - y = 2^{-1023}$ ise alt normaldir. $0$'a sıfırlanırsa $x \ne y$ iken $\operatorname{fl}(x - y) = 0$ olur.
:::

::: solution exr:flp-delta-sharp
$x > 0$ ve $\beta^{e} \le x < \beta^{e + 1}$ olsun. O zaman $\lvert \operatorname{fl}(x) - x \rvert \le \frac{1}{2} \beta^{e - p + 1} = u \beta^{e}$. $x \ge \beta^{e} (1 + u)$ ise $\lvert \delta \rvert \le u \beta^{e} / x \le u/(1 + u)$. $\beta^{e} \le x < \beta^{e}(1 + u)$ ise $x$, $\beta^{e}$'nin yarım boşluktan az üstündedir, bu yüzden $\operatorname{fl}(x) = \beta^{e}$ ve $\lvert \delta \rvert = 1 - \beta^{e}/x < 1 - 1/(1 + u) = u/(1 + u)$. Eşit uzaklıktaki $x = 1 + u$ sayısı $1$'e gider ve $\lvert \delta \rvert = u/(1 + u)$ tam olarak sağlanır.
:::

::: solution exr:flp-product
1. $n$ üzerinde tümevarımla. $n - 1$ çarpmanın herhangi bir sırası, çarpımı her biri daha az çarpanlı iki kısmi çarpımdan kurar. $m$ sayının bir kısmi çarpımı en çok $m - 1$ tane $1 + \delta$ çarpanı taşır ve son çarpma bir tane daha ekler. Böylece bütün çarpım $n - 1$ çarpan taşır ve @lem:nla-gamma gereğince $\lvert \theta \rvert \le \gamma_{n - 1}$.
2. Her işlemi @eq:flp-model biçiminde yazın, bölmeyi de: $\operatorname{fl}(a/b) = (a/b)(1 + \delta)$. İki çarpma ve bir bölme için hesaplanan değer $\hat{z} = z(1 + \delta_1)(1 + \delta_2)(1 + \delta_3)$'tür, yani $\lvert \theta \rvert \le \gamma_3$ olmak üzere $\hat{z} = z(1 + \theta)$.
3. Çarpanların bağıl hataları birinci mertebeye kadar toplanır. Bir toplam ise mutlak hataları toplar ve terimlerinden çok daha küçük olabilir.
:::

::: solution exr:flp-sterbenz-fails
1. $x = 7$ ve $y = 5/4$: $x - y = 23/4 = (101.11)_2$ beş basamak ister, bu yüzden sistemde yoktur. Burada $x > 2y$.
2. $x = 7$ ve $y = 5/2$: $2y = 5 < 7 \le 7.5 = 3y$ ve $x - y = 9/2 = (100.1)_2$ dört basamak ister.
3. İspat yalnızca $x$ ve $y$'nin $\beta^{e - p + 1}$'in tam sayı katları olduğunu ve $0 \le M_x - M_y \le M_y < \beta^{p}$ olduğunu kullanır. İkisi de her tabanda geçerlidir. $p = 3$ olan 10 tabanında $x = 100$ ve $y = 0.123$ alın: $x - y = 99.877$ beş basamak ister.
:::

::: solution exr:flp-rewrite
1. $\dfrac{1}{x + 1} - \dfrac{1}{x} = \dfrac{-1}{x(x + 1)}$.
2. $\sqrt{x^2 + 1} - 1 = \dfrac{x^2}{\sqrt{x^2 + 1} + 1}$.
3. $\sin(a + x) - \sin a = 2 \cos\bigl(a + \tfrac{x}{2}\bigr) \sin \tfrac{x}{2}$.

Yeni formüller birbirine yakın sayıları çıkarmaz. $x = 10^{8}$ için 1. maddenin ilk biçimi $-1.0000000003187713 \cdot 10^{-16}$ verir ve sekizinci basamakta yanlıştır, ikincisi ise gerçek değerin yuvarlanmışı olan $-9.999999900000002 \cdot 10^{-17}$ verir.
:::

::: solution exr:flp-condition-examples
1. $\kappa = \lvert x \cdot (1/x) / \log x \rvert = 1/\lvert \log x \rvert$ olur ve bu, $\log x$'in $0$'a yakın olduğu $x = 1$ civarında büyüktür.
2. $(1 + \varepsilon)^{n} \approx 1 + n\varepsilon$ olduğundan $\kappa = \lvert x \cdot n x^{n - 1} / x^{n} \rvert = n$.
3. $\lvert \Delta x_i \rvert \le \varepsilon \lvert x_i \rvert$ ile $\lvert \sum_i \Delta x_i \rvert \le \varepsilon \sum_i \lvert x_i \rvert$ elde ederiz ve $\Delta x_i = \varepsilon \lvert x_i \rvert \operatorname{sign}(s)$ için eşitlik olur. Yani $\kappa = \sum_i \lvert x_i \rvert / \lvert s \rvert$. Fonksiyon doğrusaldır, bu yüzden @thm:flp-forward-backward, $C = 0$ ile geçerlidir ve @ex:flp-backward-sum içindeki $\gamma_{n - 1}$ geri hatası, $\lvert s \rvert$'e bölünmüş @eq:flp-sum-forward eşitsizliğini verir.
:::

::: solution exr:flp-backward-subtraction
1. $\lvert \delta \rvert \le u$ olmak üzere $\operatorname{fl}(x - y) = (x - y)(1 + \delta) = x(1 + \delta) - y(1 + \delta)$. Her veri $\lvert \delta \rvert \le u$ bağıl miktarında değişir.
2. $\hat{x} - y = (x - y)(1 + \delta)$ gerekir, yani $\hat{x} = x + \delta(x - y)$ ve bağıl değişim $\lvert \delta \rvert \lvert x - y \rvert / \lvert x \rvert$ olur. $x = 2^{-60}$ ve $y = 1$ için $\operatorname{fl}(2^{-60} - 1) = -1$ sonucunda $\delta = 2^{-60}/(1 - 2^{-60})$'tır ve $x$'in bağıl değişimi yaklaşık $2^{-60} / 2^{-60} = 1$'dir, yani $u$'dan çok daha büyüktür.
3. Geri hata hangi verilerin değişebileceğine bağlıdır, bu yüzden geriye doğru kararlılık iddiası hangi verilerin değiştiğini söylemelidir.
:::

::: solution exr:flp-float32-sum
1. Özyinelemeli toplamın bağıl hatası, 2. maddedeki nedenle $0.66$ civarındadır. İkişerli toplamın ve telafili toplamın hataları $u = 2^{-24}$ civarında ya da daha azdır.
2. Ara toplam $2^{24}$'e ulaşınca boşluk $2$ olur ve yarısı $1$'dir. $1$'den küçük bir terim yuvarlanıp kaybolur, bu yüzden toplam $2^{24} = 16777216$'da kalır, gerçek toplam ise $5 \cdot 10^{7}$ civarındadır.
3. Özyinelemeli $(n - 1)u \approx 6$ sınırı burada işe yaramaz. İkişerli toplamın hatası $\gamma_{31} \approx 1.8 \cdot 10^{-6}$'nın altındadır ve telafili toplamın hatası $2u$ içindedir.
:::

::: hint exr:flp-dekker
1\. madde için $s \le s + y \le 2s$ ve yuvarlama sırayı ile $s$ ve $2s$ sayılarını korur. 2. madde için $t - s$ kesindir, bu yüzden $(t - s) - y = t - (s + y)$, @lem:flp-two-sum gereğince $F$ içinde olan $\operatorname{fl}(s + y)$ yuvarlama hatasının eksilisidir. 5. satırdaki çıkarma da $F$'nin bir elemanını yuvarlar ve bu hiçbir şeyi değiştirmez.
:::

::: hint exr:flp-running-bound
$t_i (1 + \epsilon_i) = x \hat{q}_{i + 1}$ eşitliğinden $\lvert t_i \rvert \le \lvert x \rvert \lvert \hat{q}_{i + 1} \rvert / (1 - u)$ sınırını tutun ve $\lvert \hat{q}_i \rvert \le \lvert \hat{q}_i \rvert / (1 - u)$ ile sınırlayın. Örnek için $\hat{q}_2 = 1$, $\hat{q}_1 = -1 + 2^{-27}$ ve $\hat{q}_0 = 0$'dır, bu yüzden sınır yaklaşık $3u \approx 3.3 \cdot 10^{-16}$ olur ve gerçek hata $2^{-54} \approx 5.6 \cdot 10^{-17}$ bunun altındadır.
:::

::: hint exr:flp-root-condition
1\. madde için $p'(r) \ne 0$ olduğundan $p$, $r$ noktasında işaret değiştirir. $p(r - \rho) p(r + \rho) < 0$ ve $[r - \rho, r + \rho]$ üzerinde $p' \ne 0$ olacak biçimde $\rho > 0$ seçin. Küçük $\lvert t \rvert$ için aynısı $p_t$ için de geçerlidir ve ara değer teoremi ile monotonluk tek bir kök verir. O zaman ortalama değer teoremi gereğince $0 = p_t(r(t)) - p(r) = p'(\xi)(r(t) - r) + t\, r(t)^{k}$; $t$'ye bölün ve $t \to 0$ alın. 3. madde için çift katlı bir kökün yakınında $p(x) \approx \frac{1}{2} p''(r)(x - r)^2$.
:::
