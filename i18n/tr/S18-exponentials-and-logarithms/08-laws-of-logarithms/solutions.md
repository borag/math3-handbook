---
title: Çözümler
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/solutions.md
source_hash: "cb36c3c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:logl-product
1. $16 \cdot 32 = 512 = 2^9$ ve $\log_2 16 + \log_2 32 = 4 + 5 = 9$.
2. $\log 12 = 2 \log 2 + \log 3 \approx 1.0791$ ve $\log 0.5 = -\log 2 \approx -0.3010$.
3. $\log_5 (4 \cdot 6.25) = \log_5 25 = 2$.
4. $10 \log 4 \approx 6.02$ cm uzaklıkta. $4 = 2 \cdot 2$ olduğu için $\log 4 = 2 \log 2$.
:::

::: answer chk:logl-quotient-power
1. $\log_6 36 = 2$.
2. $\sqrt[3]{16} = 2^{4/3}$, yani $\frac43$. Sonra, $\log 10^{-4.5} = -4.5$.
3. $2 \ln x + \ln y - 3$.
4. $\log_2 \frac{216}{27} = \log_2 8 = 3$.
5. $50 \cdot 0.4771 \approx 23.86$, yani 24 basamak.
:::

::: answer chk:logl-change-base
1. $\log_7 100 = \frac{2}{\log 7} \approx 2.367$ ve $7^{2.367} \approx 100.1$.
2. $\log_{27} 3 = \frac13$, çünkü $27^{1/3} = 3$. Sonra, $\log_9 27 = \frac{\log_3 27}{\log_3 9} = \frac32$.
3. $\log_{25} x = \frac{\log_5 x}{\log_5 25} = \frac12 \log_5 x$.
4. $\frac{\ln 5}{\ln 2} \cdot \frac{\ln 8}{\ln 5} = \frac{\ln 8}{\ln 2} = \log_2 8 = 3$.
:::

::: answer chk:logl-pitfalls
1. Hayır. $\log 2 + \log 3 = \log 6 \approx 0.778$ ve $\log 5 \approx 0.699$.
2. $(\log 0.01)^2 = (-2)^2 = 4$ ve $\log(0.01^2) = \log 10^{-4} = -4$.
3. Taban değiştirme ile $\frac{\log 81}{\log 3} = 4 = \log_3 81$ ve $\log 27 \approx 1.431$.
4. Her $x > 0$ için. $x < 0$ için sağ taraf tanımsızdır.
:::

::: answer chk:logl-tables
1. $\log 2.93 \approx 0.4669$ ve $\log 0.0293 \approx -2 + 0.4669 = -1.5331$.
2. $0.3424 + 0.3979 = 0.7403$. Bu, $\log 5.5$ değeridir, çünkü $2.2 \cdot 2.5 = 5.5$. Son ondalık basamak $0.7404$'ten 1 farklıdır, çünkü tablodaki her değer yuvarlanmıştır.
3. $3 \cdot 2.5 = 7.5$.
4. $x$ işareti $k \log x$ uzaklığındadır. 1'den 2'ye uzaklık $0.301\,k$, 9'dan 10'a uzaklık $0.046\,k$'dır. Ölçekte eşit uzunluklar eşit oranlardır, eşit farklar değildir.
:::

## Alıştırmalar

::: solution exr:logl-evaluate
$\log_2 8 = 3$, $\log_6 36 = 2$, $\log 100 = 2$, $\log_3 27 = 3$ ve $\log_5 125^{1/4} = \frac34$.
:::

::: solution exr:logl-from-two
$\log 6 \approx 0.7781$, $\log 1.5 \approx 0.1761$, $\log 0.25 \approx -0.6020$, $\log 72 = 3\log 2 + 2\log 3 \approx 1.8572$, $\log 5 = 1 - \log 2 \approx 0.6990$ ve $\log \sqrt{12} \approx 0.5396$.
:::

::: solution exr:logl-expand
1. $2 + 3 \log x$
2. $\log_2 x - 2 - \log_2 y$
3. $2 + \frac12 \ln x$
4. $2 \log_3 x + \frac13 \log_3 y - 2 - 4 \log_3 z$
:::

::: solution exr:logl-combine
1. $\log \frac{x y^2}{z^3}$
2. $\log_3 \frac{\sqrt{x}}{9}$
3. $\ln \frac{ae}{b}$
4. $\log \frac{8 \cdot 5}{10} = \log 4$
:::

::: solution exr:logl-calculator
$\log_5 17 \approx 1.760$, $\log_{0.5} 10 \approx -3.322$ ve $\log_{12} 1000 \approx 2.780$.
:::

::: solution exr:logl-swap
$1$, $\frac12$, $-4$ ve $\frac{\log_2 8}{\log_2 \sqrt{2}} = \frac{3}{1/2} = 6$.
:::

::: solution exr:logl-true-false
1. Yanlış: $x = 10$ için $\log 20 \approx 1.301$ ve $2 \log 10 = 2$.
2. Doğru, bölüm kuralı ve $\log 10 = 1$ ile.
3. Yanlış: $x = 10$ için $\log 20 \ne 2$.
4. Doğru, $r = \frac12$ ile kuvvet kuralından.
5. Yanlış: $x = 100$ için $\log 10^6 = 6$ ve $2^3 = 8$.
:::

::: solution exr:logl-count-digits
$40 \cdot 0.84510 \approx 33.80$, yani $7^{40}$ sayısı 34 basamaklıdır. $1000 \cdot 0.30103 \approx 301.03$, yani $2^{1000}$ sayısı 302 basamaklıdır.
:::

::: solution exr:logl-paper-rule
Sonuçlar 6, 7.5 ve 3.2'dir. 8'i 2.5'e bölmek için C ölçeğindeki 2.5'i D ölçeğindeki 8'in üstüne getirin ve C ölçeğindeki 1'in altında D ölçeğini okuyun.
:::

::: solution exr:logl-chain
Üç logaritmayı da $e$ tabanına çevirin: $\frac{\ln b}{\ln a} \cdot \frac{\ln c}{\ln b} \cdot \frac{\ln a}{\ln c} = 1$.
:::

::: solution exr:logl-power-base
$b$ tabanına taban değiştirme ile $\log_{b^m} x = \frac{\log_b x}{\log_b b^m} = \frac{1}{m} \log_b x$. Böylece $\log_8 32 = \frac13 \log_2 32 = \frac53$ ve $\log_{\sqrt{3}} 27 = 2 \log_3 27 = 6$.
:::

::: solution exr:logl-swap-powers
Sol tarafın $b$ tabanına göre logaritması, kuvvet kuralı gereğince $\log_b c \cdot \log_b a$ olur. Sağ tarafın logaritması $\log_b a \cdot \log_b c$ olur. Eşit logaritmalar eşit sayılar verir. Kontrol: $4^{\log_2 8} = 4^3 = 64$ ve $8^{\log_2 4} = 8^2 = 64$.
:::

::: solution exr:logl-quotient-again
$\log_b \frac{x}{y} = \log_b \left(x \cdot \frac1y\right) = \log_b x + \log_b \frac1y = \log_b x - \log_b y$.
:::

::: solution exr:logl-sum-true
Denklem $a + b = ab$ olduğunda, yani $b(a - 1) = a$ olduğunda sağlanır. $a \le 1$ için pozitif bir $b$ yoktur. $a > 1$ için $b = \frac{a}{a - 1} > 1$ olur. İki ikili: $a = b = 2$ ve $a = 3$, $b = 1.5$.
:::

::: solution exr:logl-bounds
$2^{10} > 10^3$ eşitsizliğinden $10 \log 2 > 3$, $2^{13} < 10^4$ eşitsizliğinden $13 \log 2 < 4$ bulunur. $\log_2 10 = \frac{1}{\log 2}$ olduğu için $3.25 < \log_2 10 < \frac{10}{3}$ buluruz.
:::

::: hint exr:logl-not-fraction
$\log_2 3 > 0$ olduğundan $p, q \ge 1$ için $\log_2 3 = \frac{p}{q}$ olduğunu varsayın. O zaman $3^q = 2^p$ olur ve bir taraf tek, öbür taraf çifttir. $\log 2 = \frac{p}{q}$ için $2^q = 10^p = 2^p 5^p$ elde edersiniz. $2^p$'ye bölün.
:::

::: hint exr:logl-squares-scale
A ölçeğindeki $x^2$ işareti $\frac{k}{2} \log x^2 = k \log x$ uzaklığındadır. $\sqrt{20}$ için A ölçeğinin sağ yarısında 20'yi bulun ve D ölçeğinde yaklaşık 4.47 okuyun.
:::

::: hint exr:logl-product-base
@prop:logl-swap önermesine göre $\frac{1}{\log_{ab} x} = \log_x (ab)$ olur. Çarpım kuralını kullanın. Örnek $\frac16 + \frac13 = \frac12$ verir, yani $\log_8 x = 2$ ve $x = 64$.
:::
