---
title: Alıştırmalar
source: content/S18-exponentials-and-logarithms/06-number-e/exercises.md
source_hash: "f76ef715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:enum-table {level=1}
$a_5$, $b_5$, $a_6$ ve $b_6$ sayılarını üç ondalık basamağa kadar hesaplayın. Bunlar $e$ için hangi aralığı verir? İki aralıktan hangisi daha kısadır?
:::

::: exercise exr:enum-daily {level=1}
Açılış örneğindeki banka yılda $\%100$ faiz öder ve faizi her gün ekler. Yatırılan 1 lira bir yıl sonra kaç lira olur? Bu tutar $e$ sayısından ne kadar uzaktır?
:::

::: exercise exr:enum-three-banks {level=1}
Yıllık $\%8$ faizle bir bankaya 3 yıllığına 2500 lira yatırıyorsunuz. Banka faizi her üç ayda bir, her ay ve sürekli olarak eklerse tutarı hesaplayın.
:::

::: exercise exr:enum-powers {level=1}
Hesap makinesiyle $2^{1.5}$, $e^{1.5}$ ve $3^{1.5}$ sayılarını, sonra $2^{-2}$, $e^{-2}$ ve $3^{-2}$ sayılarını hesaplayın. Her satırda üç sayı hangi sıradadır? İki sırayı @prop:rexp-base-order önermesiyle açıklayın.
:::

::: exercise exr:enum-factorials {level=1}
$7!$ ve $s_7 = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{7!}$ değerlerini hesaplayın. @thm:enum-series teoremiyle $e$ için uzunluğu $\frac{1}{7! \cdot 7}$ olan bir aralık verin.
:::

::: exercise exr:enum-present {level=1}
Yıllık $\%3$ sürekli bileşik faizle 6 yıl sonra 5000 lira elde etmek için bugün bir bankaya ne kadar para yatırmalısınız?
:::

::: exercise exr:enum-offers {level=1}
Üç banka bir yıllık teklif veriyor: bir kez ödenen $\%7$, sürekli bileşik $\%6.8$ ve aylık bileşik $\%6.9$. Her teklifin efektif büyümesini verin. Hangi teklif en iyisidir?
:::

::: exercise exr:enum-chord-bounds {level=1}
@prop:enum-chord önermesiyle $e^{0.5}$, $e^{0.25}$ ve $e^{0.1}$ için birer aralık verin. Hesap makinesinin değerleriyle karşılaştırın.
:::

::: exercise exr:enum-any-rate {level=2}
$r > 0$ olsun ve $c_n = \left(1 + \frac{r}{n}\right)^n$ olsun. $n \ge 2$ için $c_{n-1} < c_n$ olduğunu ispatlayın. @prop:enum-rise önermesinin ispatını izleyin ve önce şunu gösterin:
$$\frac{1 + \frac{r}{n}}{1 + \frac{r}{n-1}} = 1 - \frac{r}{n(n - 1 + r)}.$$
:::

::: exercise exr:enum-ratio-one {level=2}
$r > 0$ olsun ve $k$, $k \ge r$ olan bir doğal sayı olsun. $m$ de $m \ge k$ olan bir doğal sayı olsun.

(a) $\left(1 + \frac1m\right)^r \le \left(1 + \frac1m\right)^k$ olduğunu neden söyleyebiliriz? Açıklayın.

(b) $1 + \frac1m = \frac{1}{1 - \frac{1}{m+1}}$ eşitliğini ve Bernoulli eşitsizliğini kullanarak $\left(1 + \frac1m\right)^k \le \frac{m + 1}{m + 1 - k}$ olduğunu gösterin.

(c) Bu sonuç, $m$ büyüdükçe $\left(1 + \frac1m\right)^r$ sayısının 1'e yaklaştığını neden gösterir? $r = 0.05$ için hangi $m$ değeri oranı $1.0001$'den küçük yapar?
:::

::: exercise exr:enum-left-chords {level=2}
$h = \frac1k$ olsun ve $k \ge 2$ olsun. $y = e^x$ eğrisinin $(-h, e^{-h})$ noktasından $(0, 1)$ noktasına çizilen kirişinin eğimi $\frac{1 - e^{-h}}{h}$ olur. @prop:enum-chord önermesiyle bu eğimin $\frac{1}{1+h}$ ile $1$ arasında olduğunu ispatlayın.
:::

::: exercise exr:enum-minus {level=2}
(a) $n = 2$, $10$ ve $100$ için $\left(1 - \frac1n\right)^n$ değerini hesaplayın ve $\frac1e \approx 0.3679$ ile karşılaştırın.

(b) $n \ge 2$ için $\left(1 - \frac1n\right)^n = \frac{1}{b_{n-1}}$ olduğunu gösterin. Bu sayıların neden $\frac1e$ değerine doğru arttığını @prop:enum-fall önermesiyle açıklayın.
:::

::: exercise exr:enum-e-squared {level=2}
(a) $\left(1 + \frac{2}{2m}\right)^{2m} = a_m^2$ olduğunu gösterin. Bu sayı neden $e^2$ sayısından küçüktür?

(b) $\left(1 + \frac{2}{1000}\right)^{1000}$ değerini ve $1 + 2 + \frac{2^2}{2!} + \dots + \frac{2^{10}}{10!}$ toplamını hesaplayın. İkisini de hesap makinesindeki $e^2$ ile karşılaştırın.
:::

::: exercise exr:enum-doubling-time {level=2}
Para yılda $\%5$ oranında, sürekli bileşik faizle büyüyor. $e^{0.65}$ ve $e^{0.7}$ değerlerini hesaplayın ve paranın 13 yıldan sonra, 14 yıl dolmadan iki katına çıktığını gösterin. $\%p$ oranında para neden yaklaşık $\frac{70}{p}$ yıl sonra iki katına çıkar?
:::

::: exercise exr:enum-not-fraction {level=3}
$e$ sayısının rasyonel sayı olmadığını ispatlayın. $e = \frac{p}{q}$ olduğunu varsayın; burada $p$ ve $q \ge 2$ doğal sayılardır. @thm:enum-series teoremini $j = q$ ile kullanın ve $q!$ ile çarpın.
:::

::: exercise exr:enum-factorial-bounds {level=3}
(a) $a_1 a_2 \cdots a_{n-1} = \frac{n^n}{n!}$ ve $b_1 b_2 \cdots b_{n-1} = \frac{n^n}{(n-1)!}$ olduğunu gösterin.

(b) @prop:enum-between önermesindeki diziler ve $a_k < e < b_k$ eşitsizlikleriyle $n \ge 2$ için $e \left(\frac{n}{e}\right)^n < n! < e\,n \left(\frac{n}{e}\right)^n$ olduğunu ispatlayın. Sınırları $n = 5$ ve $n = 10$ için kontrol edin.
:::

::: exercise exr:enum-pi {level=3}
$e^\pi$ ve $\pi^e$ sayılarından hangisi daha büyüktür? Her gerçek $x \ne 0$ için $e^x > 1 + x$ olduğunu doğru kabul edin; bunu N1 Analiz kitabı ispatlar. $x = \frac{\pi}{e} - 1$ alın.
:::

## Konuşalım

1. Bankalar iki oran gösterir: duyurdukları oran ve yıllık efektif oran. Neden iki ayrı oran gösterilir? İki gerçek teklif bulun ve karşılaştırın.
2. Açılış örneği, faizin daha sık eklenmesinin daha çok para getirdiğini ama tutarın sınırsız büyümediğini gösteriyor. Nedenini bir arkadaşınıza formülsüz açıklayın.
3. Sayıları 10 tabanında yazdığımız hâlde matematikçiler neden $e$'ye doğal taban diyor? Cevabınızda @sec:enum-natural-exp kısmındaki eğimleri kullanın.
4. Proje: bir hesap tablosunda $n, j = 1, \dots, 30$ için $a_n$, $b_n$ ve $s_j$ değerlerini üç sütunda hesaplayın. Her sütun $e$ sayısının kaç ondalık basamağını veriyor? Hangi sütun en hızlıdır ve neden?
