---
title: Çözümler
source: content/S20-sequences-and-series/11-infinite-geometric-series/solutions.md
source_hash: "e84bbe4c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:igs-formula
1. $a = 6$ ve $r = \frac13$, bu yüzden toplam $\frac{6}{2/3} = 9$ olur.
2. $a = 5$ ve $r = -\frac14$, bu yüzden toplam $\frac{5}{5/4} = 4$ olur.
3. Hayır. Oran $-1.1$ ve $|r| > 1$ olduğu için @prop:igs-no-sum uyarınca toplam yoktur.
4. $S = \frac32$ ve $S - S_n = \frac32 \cdot \frac{1}{3^n} = \frac{1}{2 \cdot 3^{n-1}}$. Bu fark, $3^{n-1} > 500$ olduğunda $0.001$'den küçüktür. $3^5 = 243$ ve $3^6 = 729$ olduğundan ilk $n$ değeri 7'dir.
:::

::: answer chk:igs-decimals
1. $0.\overline{7} = \frac79$ ve $0.\overline{27} = \frac{27}{99} = \frac{3}{11}$.
2. $0.8\overline{3} = \frac{8}{10} + \frac{3/100}{9/10} = \frac{8}{10} + \frac{1}{30} = \frac{25}{30} = \frac56$.
3. $1.2\overline{9} = 1.2 + \frac{9/100}{9/10} = 1.2 + 0.1 = 1.3$.
:::

::: answer chk:igs-pictures
1. Yakalama uzaklıkları $120$, $12$ ve $1.2$ m diye gider, bu yüzden uzaklık $\frac{120}{0.9} = 133\frac13$ m, süre $13\frac13$ s olur. Kontrol: $10t = 120 + t$ denkleminden $t = \frac{40}{3}$ bulunur.
2. $\frac{(4 - 1)^3}{6} = \frac{27}{6} = 4.5$.
3. İki adımdan sonra alan $A_0\left(1 + 3 \cdot \frac19 + 12 \cdot \frac{1}{81}\right) = A_0\left(1 + \frac13 + \frac{4}{27}\right) = \frac{40}{27}A_0$ olur.
:::

::: answer chk:igs-bounce
1. $3 + 2 \cdot \frac{1.8}{1 - 0.6} = 3 + 9 = 12$ m.
2. @prop:igs-dose uyarınca, bir dozdan sonra miktarlar $\frac{50}{0.3} \approx 166.7$ mg değerine yaklaşır. Bir dozdan önce ise $0.7 \cdot 166.7 \approx 116.7$ mg değerine yaklaşır.
:::

::: answer chk:igs-money
1. $\frac{250}{0.04} = 6250$.
2. Yılda $P = 5000 \cdot 0.06 = 300$.
3. $k = \frac{1}{0.25} = 4$ ve toplam $4 \cdot 40\,000 = 160\,000$ olur.
:::

## Alıştırmalar

::: solution exr:igs-sums
(a) $\frac{12}{2/3} = 18$. (b) $\frac{1}{4/3} = \frac34$. (c) $\frac{0.5}{0.9} = \frac59$. (d) Oran $-1.5$ olduğu için @prop:igs-no-sum uyarınca toplam yoktur.
:::

::: solution exr:igs-find-ratio
$\frac{6}{1 - r} = 10$ denkleminden $r = 0.4$ bulunur. Terimler $6$, $2.4$, $0.96$ olur.
:::

::: solution exr:igs-decimals
(a) $\frac49$. (b) $\frac{36}{99} = \frac{4}{11}$. (c) $7 \cdot 142857 = 999999$ olduğundan $\frac{142857}{999999} = \frac17$. (d) $2 + \frac{1}{10} + \frac{5/100}{9/10} = 2 + \frac{1}{10} + \frac{1}{18} = 2 + \frac{7}{45} = \frac{97}{45}$.
:::

::: solution exr:igs-two-forms
$0.24\overline{9} = 0.24 + \frac{9/1000}{9/10} = 0.24 + 0.01 = 0.25$. Ayrıca $3.7 = 3.6\overline{9}$ ve $0.006 = 0.005\overline{9}$.
:::

::: solution exr:igs-ball-short
Top 1.8 m düşer, sonra $1.2, 0.8, \dots$ m çıkar ve düşer. Toplam yol $1.8 + 2 \cdot \frac{1.2}{1/3} = 1.8 + 7.2 = 9$ m olur.
:::

::: solution exr:igs-perpetuity
$\frac{1200}{0.03} = 40\,000$ ve $\frac{1200}{0.06} = 20\,000$. Oran iki katına çıkınca değer yarıya iner.
:::

::: solution exr:igs-dose
Burada $D = 200$ ve $f = 0.3$. @prop:igs-dose uyarınca, bir dozdan sonra miktarlar $\frac{200}{0.7} \approx 285.7$ mg değerine yaklaşır. Bir dozdan önce ise $0.3 \cdot 285.7 \approx 85.7$ mg değerine yaklaşır.
:::

::: solution exr:igs-nested
$1, \frac12, \frac14, \dots$ alanlarının toplamı 2'dir. Kenarlar $1, \frac{1}{\sqrt2}, \frac12, \dots$ olduğu için çevre uzunluklarının toplamı $\frac{4}{1 - 1/\sqrt2} = \frac{4\sqrt2}{\sqrt2 - 1} = 4\sqrt2\left(\sqrt2 + 1\right) = 8 + 4\sqrt2 \approx 13.66$ olur.
:::

::: solution exr:igs-odd-even
İki serinin de oranı $r^2$ ve $r^2 < 1$. Bu yüzden toplamlar $\frac{1}{1 - r^2}$ ve $\frac{r}{1 - r^2}$ olur. Bunların toplamı $\frac{1 + r}{(1 - r)(1 + r)} = \frac{1}{1 - r}$ eder.
:::

::: solution exr:igs-which-x
Oran $2x$'tir. @thm:igs-sum ve @prop:igs-no-sum uyarınca toplam ancak ve ancak $|2x| < 1$, yani $-\frac12 < x < \frac12$ ise vardır ve bu toplam $\frac{1}{1 - 2x}$ olur. Toplamın 3 olması $1 - 2x = \frac13$ verir, yani $x = \frac13$ bulunur ve bu değer aralığın içindedir.
:::

::: solution exr:igs-achilles
İlk yakalama 75 m'dir ve $\frac{75}{8}$ s sürer. Bu sürede kardeş $\frac{75}{16}$ m yürür, bu yüzden her yakalama bir öncekinin $\frac{1}{16}$'i kadardır. Uzaklık $\frac{75}{15/16} = 80$ m, süre $\frac{80}{8} = 10$ s olur. Kontrol: @ex:igs-race örneğindeki formülle $\frac{75}{8 - 0.5} = 10$ s bulunur.
:::

::: solution exr:igs-ball-time
Düşüşten sonraki yükseklikler $0.8, 0.512, \dots$ m olur, bu yüzden toplam yol $1.25 + 2 \cdot \frac{0.8}{0.36} \approx 5.69$ m eder. İlk düşüş $t_0 = \sqrt{2.5/9.8} \approx 0.505$ s sürer ve süreler $q = \sqrt{0.64} = 0.8$ oranıyla küçülür. Toplam süre $t_0\left(1 + \frac{1.6}{0.2}\right) = 9t_0 \approx 4.55$ s olur.
:::

::: solution exr:igs-growing
$k$. dönemin sonundaki ödeme $P(1 + g)^{k-1}$ olur ve bugünkü değeri $\frac{P}{1 + i}\left(\frac{1 + g}{1 + i}\right)^{k-1}$ olur. $\frac{1 + g}{1 + i}$ oranı 0 ile 1 arasındadır, bu yüzden @thm:igs-sum uyarınca toplam $\frac{P/(1 + i)}{1 - \frac{1 + g}{1 + i}} = \frac{P}{i - g}$ olur. Örnekteki değer $\frac{3}{0.05} = 60$ olur.
:::

::: solution exr:igs-later
Ödemeler, 9. yılın sonunda değeri $\frac{1000}{0.05} = 20\,000$ olan sürekli bir anüitedir. Dokuz yıl öncesinde bunun değeri $20\,000 \cdot 1.05^{-9} \approx 12\,892$ olur.
:::

::: solution exr:igs-rounds
Toplam $\frac{50\,000}{0.4} = 125\,000$ olur. $n$ turdan sonra harcama $125\,000\left(1 - 0.6^n\right)$ olur, bu yüzden $0.6^n \le 0.01$ olmalıdır. $0.6^9 \approx 0.0101$ ve $0.6^{10} \approx 0.0060$ olduğundan 10 tur gerekir.
:::

::: solution exr:igs-holes
İlk adım $\frac14$ kadarını keser. $k$. adım, alanı $\frac{1}{4^{k-1}}$ olan $3^{k-1}$ üçgenin her birinden dörtte birini keser, yani $\frac{3^{k-1}}{4^k}$ keser. Toplam $\frac{1/4}{1 - 3/4} = 1$ olur. $n$ adımdan sonra kalan alan $\left(\frac34\right)^n$ olur. Bu değer her pozitif sayıdan küçük olur, bu yüzden hiç alan kalmaz.
:::

::: solution exr:igs-dice
Sara, ilk $2(k - 1)$ atış 6 gelmezse ve kendi atışı 6 gelirse $k$. atışında kazanır. Bunun olasılığı $\left(\frac56\right)^{2(k-1)}\frac16$ olur. Toplam $\frac{1/6}{1 - 25/36} = \frac{6}{11}$ eder.
:::

::: hint exr:igs-weighted
@exr:gsm-weighted-sum alıştırmasına göre kısmi toplamlar $\frac{1 - (n + 1)r^n + nr^{n+1}}{(1 - r)^2}$ olur. $r = 0$ ise seri $1 + 0 + 0 + \dots = 1$ olur. $r \ne 0$ ise $h > 0$ olmak üzere $\frac{1}{|r|} = 1 + h$ yazın. $n \ge 2$ için binom açılımı $(1 + h)^n \ge \frac{n(n - 1)}{2}h^2$ verir, bu yüzden $n|r|^n \le \frac{2}{(n - 1)h^2}$ olur.
:::

::: hint exr:igs-not-fraction
Ondalık gösterim sonlanmaz, çünkü sonsuz sayıda 1 rakamı vardır. Belli bir yerden sonra her rakamın, $k$ basamak sonraki rakama eşit olduğunu varsayın. Bu yerden sonra gelen ve ardından $k$'dan fazla sıfır bulunan bir 1 alın. Sonra @prop:rep-repeat önermesini kullanın.
:::
