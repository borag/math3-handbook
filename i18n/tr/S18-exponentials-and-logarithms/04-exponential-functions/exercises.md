---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/04-exponential-functions/exercises.md
source_hash: "6ae946c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:expf-which {level=1}
Bu fonksiyonlardan hangileri üstel fonksiyondur? Her birinin tabanını yazın.

(a) $y = 7^x$ (b) $y = x^7$ (c) $y = \left(\frac{1}{3}\right)^x$ (d) $y = 2^{-x}$ (e) $y = \pi^x$ (f) $y = (-3)^x$ (g) $y = 1^x$
:::

::: exercise exr:expf-values {level=1}
$f(x) = 4^x$ olsun. $f(-2)$, $f\left(-\frac{1}{2}\right)$, $f(0)$, $f\left(\frac{1}{2}\right)$ ve $f\left(\frac{3}{2}\right)$ değerlerini hesaplayın. Sonra $g(x) = \left(\frac{1}{4}\right)^x$ için aynı değerleri yeni bir işlem yapmadan yazın.
:::

::: exercise exr:expf-moves {level=1}
Her grafiğin asimptotunu, görüntü kümesini ve $y$-kesenini yazın.

(a) $y = 2^x + 3$ (b) $y = 5 - 3^x$ (c) $y = -2^{x + 1}$ (d) $y = \left(\frac{1}{2}\right)^x - 4$
:::

::: exercise exr:expf-through {level=1}
İki noktadan geçen $y = a \cdot b^x$ eğrisini bulun.

(a) $(0, 3)$ ve $(2, 12)$ (b) $(1, 10)$ ve $(3, 2.5)$ (c) $(-1, \frac{1}{2})$ ve $(2, 32)$
:::

::: exercise exr:expf-percent {level=1}
Bir üstel model yazın ve modelin 5 yıl sonraki değerini bulun.

(a) Fiyatı 400 lira olan bir ürün her yıl $\%4$ artıyor. (b) Alanı 50 $\text{km}^2$ olan bir göl her yıl $\%6$ küçülüyor.
:::

::: exercise exr:expf-tables {level=1}
Her tablonun doğrusal bir modele mi, üstel bir modele mi uyduğuna karar verin ve modeli yazın.

| $t$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P$ | 80 | 60 | 45 | 33.75 | 25.3125 |
| $R$ | 80 | 65 | 50 | 35 | 20 |
:::

::: exercise exr:expf-shift {level=2}
(a) $8 \cdot 2^x$ ifadesini $2^{x + h}$ biçiminde yazın. (b) $3^{x - 2}$ ifadesini $a \cdot 3^x$ biçiminde yazın. (c) $y = 4 \cdot 2^x$ grafiğinin, $y = 2^x$ grafiğinin 2 birim sola ötelenmiş hâli olduğunu gösterin.
:::

::: exercise exr:expf-stretch {level=2}
(a) $y = 9^x$ grafiğinin, $y = 3^x$ grafiğinin yatayda 2 çarpanıyla sıkıştırılmış hâli olduğunu gösterin. (b) Hangi yatay uzatma, $y = 2^x$ grafiğini $y = 8^x$ grafiğine dönüştürür? (c) Hangisi onu $y = \sqrt{2}^{\,x}$ grafiğine dönüştürür?
:::

::: exercise exr:expf-gap {level=2}
(a) @prop:expf-left önermesini kullanarak, her $x \le -n$ için $2^x < 0.001$ olacak biçimde bir $n$ doğal sayısı bulun. Sonra işe yarayan en küçük $n$ doğal sayısını bulun. (b) @prop:expf-left önermesini $\frac{10}{9}$ tabanıyla kullanarak, her $x \ge n$ için $0.9^x < 0.01$ olacak biçimde bir $n$ doğal sayısı bulun. Hesap makinesi bu koşulu sağlayan en küçük $n$ değerini verir; onu bulun.
:::

::: exercise exr:expf-halving {level=2}
@thm:expf-range teoreminin ispatındaki ikiye bölme yöntemini kullanarak $2^x = 10$ denkleminin çözümünü genişliği $\frac{1}{8}$ olan bir aralığa sıkıştırın. $[3, 4]$ ile başlayın ve kuvvetler için hesap makinesi kullanın.
:::

::: exercise exr:expf-colony {level=2}
Bir koloni 3 saat sonra 1200, 5 saat sonra 4800 hücreye ulaşıyor. Bir üstel model, başlangıçtaki hücre sayısını ve kolonide 19 200 hücre olduğu zamanı bulun.
:::

::: exercise exr:expf-cube {level=2}
$n \ge 10$ olan her $n$ doğal sayısı için $2^n > n^3$ olduğunu bir merdivenle ispatlayın.
:::

::: exercise exr:expf-paper {level=2}
Bir kâğıdın kalınlığı 0.1 mm'dir. $x$ kez katlandıktan sonra kalınlığı $0.1 \cdot 2^x$ mm olur. Kaç katlamadan sonra kalınlık 1 m'den fazla olur? 100 km'den fazla olur? Gerçek bir kâğıt yaklaşık 7 ya da 8 kezden fazla katlanamaz. Modelin hangi kısmı yanlış çıkıyor?
:::

::: exercise exr:expf-world {level=2}
Dünyanın nüfusu 1950'de yaklaşık 2.5 milyar, 1987'de yaklaşık 5 milyardı. Bu iki veriden geçen üstel modeli bulun; $t$, 1950'den sonraki yıl sayısı olsun. Model 2022 için ne öngörüyor? 2022'deki gerçek sayı yaklaşık 8 milyardı. Bu, model hakkında ne söylüyor?
:::

::: exercise exr:expf-three {level=3}
$x_1$, $x_2 = x_1 + d$ ve $x_3 = x_1 + 2d$ eşit aralıklı olsun ($d \ne 0$) ve $y_1$, $y_2$, $y_3$ pozitif olsun. Ancak ve ancak $y_2^2 = y_1 y_3$ ise bir $y = a \cdot b^x$ eğrisinin üç $(x_i, y_i)$ noktasından da geçtiğini ispatlayın.
:::

::: exercise exr:expf-near-four {level=3}
$4.75 \le x \le 5$ olan her $x$ için $2^x > x^2$ olduğunu hesap makinesi kullanmadan ispatlayın. $2^{4.75} = 16 \cdot 2^{3/4}$ eşitliğini kullanın.
:::

::: exercise exr:expf-slow {level=3}
$n \ge N$ olan her $n$ doğal sayısı için $1.5^n > n^2$ olacak biçimde bir $N$ doğal sayısı bulun ve bunu bir merdivenle ispatlayın.
:::

## Konuşalım

1. Eren şöyle diyor: “$2^x$ grafiği, sola doğru çok yaklaştığı için $x$ eksenine bir yerde değmek zorunda.” Değmediğine onu nasıl ikna edersiniz?
2. Bir gazete, ev fiyatlarının “üstel olarak arttığını” yazıyor. Bu iddiayı kontrol etmek için hangi verilere ihtiyacınız olur? Aynı verilerde doğrusal bir artış nasıl görünürdü?
3. Proje. Bir bardağa sıcak su dökün ve 30 dakika boyunca her 2 dakikada bir sıcaklığını ölçün. Her değerden oda sıcaklığını çıkarın. Farklar bir üstel modele uyuyor mu? 2 dakika için azalma çarpanını bulun.
