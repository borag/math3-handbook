---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/exercises.md
source_hash: "50347d70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:logl-evaluate {level=1}
Hesap makinesi kullanmadan hesaplayın: $\log_2 40 - \log_2 5$, $\log_6 4 + \log_6 9$, $\log 25 + \log 4$, $\log_3 54 - \log_3 2$ ve $\log_5 \sqrt[4]{125}$.
:::

::: exercise exr:logl-from-two {level=1}
$\log 2 \approx 0.3010$ ve $\log 3 \approx 0.4771$ değerlerini kullanarak, hesap makinesi olmadan $\log 6$, $\log 1.5$, $\log 0.25$, $\log 72$, $\log 5$ ve $\log \sqrt{12}$ değerlerini hesaplayın.
:::

::: exercise exr:logl-expand {level=1}
Logaritmaların toplamları ve farkları olarak açın. Bütün harfler pozitif sayılardır.

1. $\log(100 x^3)$
2. $\log_2 \frac{x}{4y}$
3. $\ln\left(e^2 \sqrt{x}\right)$
4. $\log_3 \frac{x^2 \sqrt[3]{y}}{9 z^4}$
:::

::: exercise exr:logl-combine {level=1}
Tek bir logaritma olarak yazın. Bütün harfler pozitif sayılardır.

1. $\log x + 2 \log y - 3 \log z$
2. $\frac12 \log_3 x - \log_3 9$
3. $\ln a - \ln b + 1$
4. $3 \log 2 + \log 5 - 1$
:::

::: exercise exr:logl-calculator {level=1}
Bir hesap makinesi ve taban değiştirme ile $\log_5 17$, $\log_{0.5} 10$ ve $\log_{12} 1000$ değerlerini üç ondalık basamakla hesaplayın. Her cevabı $x^y$ tuşuyla kontrol edin.
:::

::: exercise exr:logl-swap {level=1}
Hesap makinesi kullanmadan hesaplayın: $\log_4 64 \cdot \log_{64} 4$, $\log_9 3$, $\log_{1/3} 81$ ve $\log_{\sqrt{2}} 8$.
:::

::: exercise exr:logl-true-false {level=1}
Her $x > 0$ için doğru mu, yanlış mı? Bir ispat ya da bir karşı örnek verin.

1. $\log(2x) = 2 \log x$
2. $\log \frac{x}{10} = \log x - 1$
3. $\log(x + 10) = \log x + 1$
4. $\frac12 \log x = \log \sqrt{x}$
5. $\log(x^3) = (\log x)^3$
:::

::: exercise exr:logl-count-digits {level=1}
$\log 2 \approx 0.30103$ ve $\log 7 \approx 0.84510$ değerlerini kullanarak $7^{40}$ ve $2^{1000}$ sayılarının kaç basamaklı olduğunu bulun.
:::

::: exercise exr:logl-paper-rule {level=1}
İki milimetrik kâğıt şeritten bir hesap cetveli yapın. Onluk logaritmanın bir birimi için 10 cm kullanın ve her şeride 1, 1.5, 2, 2.5, 3, 4, 5, ..., 10 sayılarını işaretleyin. Cetveli kullanarak $1.5 \cdot 4$, $2.5 \cdot 3$ ve $\frac{8}{2.5}$ işlemlerini hesaplayın.
:::

::: exercise exr:logl-chain {level=2}
$a$, $b$ ve $c$, 1'den farklı pozitif sayılar olsun. $\log_a b \cdot \log_b c \cdot \log_c a = 1$ olduğunu ispatlayın.
:::

::: exercise exr:logl-power-base {level=2}
$b > 0$, $b \ne 1$, $x > 0$ ve $m \ne 0$ olsun. $\log_{b^m} x = \frac{1}{m} \log_b x$ olduğunu ispatlayın. Bunu kullanarak $\log_8 32$ ve $\log_{\sqrt{3}} 27$ değerlerini hesaplayın.
:::

::: exercise exr:logl-swap-powers {level=2}
$a$, $c$ ve $b$ pozitif sayılar olsun ve $b \ne 1$ olsun. $a^{\log_b c} = c^{\log_b a}$ olduğunu ispatlayın. Kuralı $a = 4$, $c = 8$ ve $b = 2$ ile kontrol edin.
:::

::: exercise exr:logl-quotient-again {level=2}
Bölüm kuralını, çarpım kuralından ve @prop:logl-reciprocal önermesinden, üs kurallarını kullanmadan ispatlayın.
:::

::: exercise exr:logl-sum-true {level=2}
$\log(a + b) = \log a + \log b$ eşitliğini sağlayan bütün $(a, b)$ pozitif sayı ikililerini bulun. Her ikili için $a > 1$ ve $b > 1$ olduğunu gösterin ve iki ikili verin.
:::

::: exercise exr:logl-bounds {level=2}
$2^{10} = 1024$ ve $2^{13} = 8192$ eşitliklerini kullanarak $0.3 < \log 2 < \frac{4}{13}$ olduğunu gösterin. Taban değiştirmeyi kullanarak $\log_2 10$ için sınırlar verin.
:::

::: exercise exr:logl-not-fraction {level=3}
$\log_2 3$ sayısının rasyonel olmadığını, yani $p$ ve $q$ doğal sayı olmak üzere $\frac{p}{q}$ biçiminde yazılamadığını ispatlayın. Sonra $\log 2$ sayısının da rasyonel olmadığını ispatlayın.
:::

::: exercise exr:logl-squares-scale {level=3}
Birçok hesap cetvelinde D ölçeğinin üstünde bir A ölçeği vardır. A ölçeği, D ölçeğinin 1'den 10'a gittiği uzunlukta 1'den 100'e gider. D ölçeğinin her $x$ işaretinin, A ölçeğinin $x^2$ işaretinin altında olduğunu gösterin. İki ölçekle $\sqrt{20}$ sayısını nasıl bulacağınızı ve $\sqrt{2}$ ile $\sqrt{20}$'yi bulmak için 2 ile 20 sayılarını neden A ölçeğinin farklı yarılarında aradığımızı açıklayın.
:::

::: exercise exr:logl-product-base {level=3}
$a$, $b$ ve $ab$ sayıları 1'den farklı pozitif sayılar olsun ve $x > 0$, $x \ne 1$ olsun. Şunu ispatlayın:
$$ \frac{1}{\log_{ab} x} = \frac{1}{\log_a x} + \frac{1}{\log_b x}. $$
Bunu kullanarak $\log_2 x = 6$ ve $\log_4 x = 3$ değerlerinden $\log_8 x$ değerini hesaplayın ve sonucu $x$ değeriyle kontrol edin.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “$\log(a + b) = \log a + \log b$, çünkü logaritma bir sayıyla çarpmaya benzer.” Hatayı açıklayın ve arkadaşınızın aklındaki doğru kuralı söyleyin.
2. Briggs tablolarında neden 10 tabanını tercih etti ve matematikçiler bugün neden $e$ tabanını tercih ediyor?
3. Bir hesap cetveli yalnızca üç basamak verir. Bu, bir köprüyü tasarlayan bir mühendis için yeterli miydi? Mühendislerin hesap makinelerinden önce sonuçlarını nasıl kontrol ettiklerini araştırın.
4. Proje: @exr:logl-paper-rule alıştırmasındaki hesap cetvelini yapın ve on çarpımda kalem ve kâğıt kullanan bir arkadaşınızla yarışın. Kim daha hızlı, kim daha az hata yapıyor?
