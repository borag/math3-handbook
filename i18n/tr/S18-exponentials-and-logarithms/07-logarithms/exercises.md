---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/07-logarithms/exercises.md
source_hash: "a73589ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:logd-compute {level=1}
Tanımdan hesaplayın: $\log_2 64$, $\log_5 \frac{1}{125}$, $\log 10^7$, $\log_4 2$, $\log_9 27$ ve $\log_{1/2} 16$.
:::

::: exercise exr:logd-forms {level=1}
Her kuvvet biçimini logaritma biçiminde, her logaritma biçimini de kuvvet biçiminde yazın: $7^2 = 49$, $2^{-5} = \frac{1}{32}$, $100^{1/2} = 10$, $\log_3 243 = 5$, $\log 0.1 = -1$ ve $\ln 1 = 0$.
:::

::: exercise exr:logd-solve {level=1}
Her denklemi çözün: $\log_3 x = 5$, $\log_x 81 = 4$, $\log_2 (x + 1) = 3$, $\log_6 (2x) = 0$ ve $2^x = 7$.
:::

::: exercise exr:logd-search {level=1}
Bir hesap makinesi ve @sec:logd-question kısmındaki arama yöntemini kullanarak $3^x = 20$ denkleminin çözümünü iki ondalık basamakla bulun. Sonucu hesap makinesindeki $\frac{\log 20}{\log 3}$ değeriyle karşılaştırın. Bölüm 8, bu oranın $\log_3 20$ olduğunu ispatlar.
:::

::: exercise exr:logd-digits {level=1}
$\log 2 \approx 0.30103$, $\log 5 \approx 0.69897$ ve $\log 7 \approx 0.84510$ verilmiş olsun. $2^{64}$, $5^{100}$ ve $7^{20}$ sayılarının basamak sayısını bulun. Model olarak @ex:logd-power-digits örneğini kullanın.
:::

::: exercise exr:logd-domain {level=1}
$y = \log_2 (x + 4)$, $y = \log (5 - x)$ ve $y = \ln (2x - 6)$ fonksiyonlarının tanım kümesini ve düşey asimptotunu yazın.
:::

::: exercise exr:logd-bounds {level=2}
$2 < \log_3 10 < 2.1$ olduğunu ispatlayın. @prop:logd-estimate ile birlikte $3^2 < 10$ eşitsizliğini ve $3^{21} = 10\,460\,353\,203$ eşitliğini kullanın.
:::

::: exercise exr:logd-compare-logs {level=2}
Hesap makinesi kullanmadan $\log_2 10$, $\log_3 25$ ve $3$ sayılarını sıralayın. Sonra $\log_2 3$, $\log_3 2$ ve $1$ sayılarını sıralayın.
:::

::: exercise exr:logd-irrational-log2 {level=2}
$\log 2$ sayısının rasyonel olmadığını ispatlayın. @prop:logd-irrational önermesinin ispatını izleyin.
:::

::: exercise exr:logd-irrational-more {level=2}
$\log_2 5$ ve $\log_3 2$ sayılarının rasyonel olmadığını ispatlayın. $\log_4 8$ rasyonel midir?
:::

::: exercise exr:logd-slope-three {level=2}
@prop:logd-slope önermesini $b = 3$ ve $k = 10$ ile kullanın. $h$ değerini hesaplayın ve $y = 3^x$ fonksiyonunun $(0, 1)$ noktasından $(h, 3^h)$ noktasına giden kirişinin eğimi için bir aralık verin. Sonucu bir hesap makinesiyle kontrol edin. $y = 10^x$ fonksiyonunun $(0, 1)$ noktasındaki eğimi nedir?
:::

::: exercise exr:logd-inverse {level=2}
$f(x) = 3 \cdot 2^x - 1$ olsun. $f$ fonksiyonunun görüntü kümesini yazın. $f^{-1}$ ters fonksiyonunu tanım kümesiyle birlikte bulun ve $f\left(f^{-1}(y)\right) = y$ olduğunu kontrol edin.
:::

::: exercise exr:logd-bacteria {level=2}
Bir bakteri kültürü her 20 dakikada ikiye katlanıyor. Kaç dakika sonra kültür 1000 katına çıkar? Cevabı bir logaritmayla yazın. Cevabı iki tam dakika sayısı arasına almak için $2^9 < 1000 < 2^{10}$ eşitsizliğini kullanın.
:::

::: exercise exr:logd-first-digit {level=3}
$n \ge 1$ bir doğal sayı olsun ve $f$, $\log n$ sayısının ondalık noktadan sonraki kısmı olsun. Yani $\log n = k + f$ olsun; burada $k$ bir doğal sayıdır ve $0 \le f < 1$'dir. $n$ sayısının ilk rakamının $\log d \le f < \log (d + 1)$ koşulunu sağlayan $d$ rakamı olduğunu ispatlayın. Bunu ve $\log 2^{100} \approx 30.103$ değerini kullanarak $2^{100}$ sayısının ilk rakamını bulun.
:::

::: exercise exr:logd-not-power {level=3}
$n \ge 2$ bir doğal sayı olsun. $\log_2 n$ sayısının ancak $n$ sayısı 2'nin bir doğal sayı kuvvetiyse ($2, 4, 8, \dots$) rasyonel olduğunu ispatlayın.
:::

::: exercise exr:logd-slower {level=3}
Her $x > 0$ için $\log_2 x < x$ olduğunu ispatlayın. Önce, $x$ sayısının tam kısmı için Bernoulli eşitsizliğini kullanarak her gerçek sayı $x$ için $2^x > x$ olduğunu gösterin.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “Logaritma bir kuvvettir.” Bu doğru mu? $\log_2 8 = 3$ örneğiyle kuvvet ile üs arasındaki farkı açıklayın.
2. Bir hesap makinesinde neden $\log$ için ve $\ln$ için bir tuş var da her taban için bir tuş yok? 7 tabanı için tuşu olmadan $\log_7 100$ değerini bulmak için ne yapardınız?
3. Depremler, ses düzeyi ve suyun asitliği, onluk logaritma ölçekleriyle ölçülür. Bu ölçeklerden birini bulun ve ölçekte 1'lik bir adımın ne anlama geldiğini açıklayın.
4. Proje: $q \le 60$ olan ve $3^q$ ile $2^p$ sayılarının birbirine yakın olduğu $(p, q)$ ikililerini sıralayın. Hangi $\frac{p}{q}$ kesirleri $\log_2 3$ sayısına en çok yaklaşır? Müziğin neden 12 nota kullandığını ve bazı müzik teorilerinin oktavı neden 53 adıma böldüğünü açıklayın.
