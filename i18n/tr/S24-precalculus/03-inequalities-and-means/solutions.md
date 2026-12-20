---
title: Çözümler
source: content/S24-precalculus/03-inequalities-and-means/solutions.md
source_hash: "e0c38af2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ieq-rules
1. Toplayınca $2 < x + y < 6$ bulunur. $-1 < x < 2$ eşitsizliğinden $-2 < -x < 1$ elde ederiz, böylece $1 < y - x < 5$ olur. $-2 < 2x < 4$ ve $-4 < -y < -3$ eşitsizliklerinden $-6 < 2x - y < 1$ elde ederiz.
2. İki sayı da pozitif olduğu için karelerini karşılaştırın: $\left(\sqrt{5} + \sqrt{7}\right)^2 = 12 + 2\sqrt{35}$ ve $\left(\sqrt{3} + 3\right)^2 = 12 + 6\sqrt{3} = 12 + 2\sqrt{27}$. $35 > 27$ olduğu için $\sqrt{35} > \sqrt{27}$ olur ve $\sqrt{5} + \sqrt{7}$ daha büyüktür.
3. $\frac{3}{x - 1} - 1 = \frac{4 - x}{x - 1} > 0$. Pay 4'te, payda 1'de sıfırdır. Kesir ancak ve ancak $1 < x < 4$ ise pozitiftir.
4. Yanlış: $-3 < 1$ ama $9 > 1$. @prop:ieq-squares gereğince $0 \le a < b$ olduğunda doğrudur.
:::

::: answer chk:ieq-absolute
1. $-7 < 3x + 2 < 7$ eşitsizliğinden $-9 < 3x < 5$ bulunur, yani $-3 < x < \frac{5}{3}$. Bu, $-3$ ile $\frac{5}{3}$ arasındaki açık aralıktır.
2. Merkez, orta nokta olan 3'tür. Yarıçap, 14 uzunluğunun yarısıdır. Aralık $|x - 3| \le 7$ olur.
3. $x - 2 \le -5$ ya da $x - 2 \ge 5$, yani $x \le -3$ ya da $x \ge 7$.
4. İki taraf da negatif olmadığı için karesini alın: $x^2 - 8x + 16 \le x^2$, yani $x \ge 2$. Sözle: $x$, 4'e en az 0'a olduğu kadar yakındır.
:::

::: answer chk:ieq-triangle
1. $a = 1$ ve $b = -1$ için: $|a + b| = 0 < 2$. $a = 2$ ve $b = 3$ için: $|a + b| = 5 = |a| + |b|$.
2. $|x^2 - 9| = |x - 3|\,|x + 3|$ ve $|x + 3| \le |x - 3| + 6 < 6.01$. Böylece $|x^2 - 9| < 0.01 \cdot 6.01 = 0.0601$.
3. Üçgen eşitsizliğine göre $|x^2 + x - 1| \le |x|^2 + |x| + 1 \le 4 + 2 + 1 = 7$.
4. @cor:ieq-reverse gereğince $\big||x| - 5\big| \le |x - 5| < 1$, dolayısıyla $|x| - 5 > -1$ ve $|x| > 4$.
:::

::: answer chk:ieq-am-gm
1. 2 ve 18 için: aritmetik ortalama 10, geometrik ortalama $\sqrt{36} = 6$. 3, 9 ve 27 için: aritmetik ortalama 13, geometrik ortalama $\sqrt[3]{729} = 9$.
2. $a^2 + b^2 - 2ab = (a - b)^2 \ge 0$.
3. 10 ve 30'un harmonik ortalaması: $\frac{2 \cdot 10 \cdot 30}{40} = 15$ km/sa.
4. @thm:ieq-mean-three gereğince çarpım en fazla $\left(\frac{12}{3}\right)^3 = 64$ olur ve bu değere $4, 4, 4$ için ulaşılır.
:::

::: answer chk:ieq-optimize
1. @prop:ieq-fixed gereğince çarpım en fazla $\frac{14^2}{4} = 49$ olur ve bu değere $7$ ve $7$ için ulaşılır.
2. $4x + \frac{9}{x} \ge 2\sqrt{36} = 12$. Eşitlik, $4x = \frac{9}{x}$ olduğunda, yani $x = \frac{3}{2}$ için sağlanır.
3. Nehre dik iki kenara $x$, nehir boyunca olan kenara $y$ deyin. $xy = 800$ olur. Çit uzunluğu $2x + y \ge 2\sqrt{2xy} = 2\sqrt{1600} = 80$. Eşitlik için $2x = y$ gerekir, yani $x = 20$ ve $y = 40$. En kısa çit 80 m'dir.
4. Bölün: $x + \frac{4}{x^2} = \frac{x}{2} + \frac{x}{2} + \frac{4}{x^2} \ge 3\sqrt[3]{\frac{x^2}{4} \cdot \frac{4}{x^2}} = 3$. Eşitlik için $\frac{x}{2} = \frac{4}{x^2}$ gerekir, yani $x = 2$. En küçük değer 3'tür.
:::

## Alıştırmalar

::: solution exr:ieq-bounds
$-1 < x + y < 7$. $-3 < -y < 2$ eşitsizliğinden: $-2 < x - y < 6$. $3 < 3x < 12$ ve $-6 < -2y < 4$ eşitsizliklerinden: $-3 < 3x - 2y < 16$.
:::

::: solution exr:ieq-compare-roots
$\sqrt{3} + \sqrt{12} = 3\sqrt{3}$ olduğuna dikkat edin, karesi 27'dir. Ayrıca $\left(\sqrt{6} + \sqrt{8}\right)^2 = 14 + 2\sqrt{48} = 14 + 8\sqrt{3}$. $8\sqrt{3}$ ile 13'ü karşılaştırın: kareleri 192 ve 169'dur. Demek ki $8\sqrt{3} > 13$, $14 + 8\sqrt{3} > 27$ ve $\sqrt{6} + \sqrt{8}$ daha büyüktür.
:::

::: solution exr:ieq-abs-solve
(a) $1 < x < 7$. (b) $-1 \le 5 - 2x \le 1$ eşitsizliğinden $2 \le x \le 3$. (c) $x \le -6$ ya da $x \ge 2$. (d) $x < -2$ ya da $x > 2$.
:::

::: solution exr:ieq-intervals
(a) $|x - 5| < 4$. (b) $|x + 4| < 3$. (c) $|x - 1| < 0.02$.
:::

::: solution exr:ieq-means-compute
Harmonik ortalama $\frac{2 \cdot 16}{10} = 3.2$, geometrik ortalama $\sqrt{16} = 4$, aritmetik ortalama 5, karesel ortalama $\sqrt{34} \approx 5.83$. Bu sırayla artarlar.
:::

::: solution exr:ieq-fraction
$\frac{x + 1}{x - 2} - 2 = \frac{5 - x}{x - 2} \le 0$. Pay 5'te, payda 2'de sıfırdır. $x < 2$ için kesir negatif, $2 < x < 5$ için pozitif, $x > 5$ için negatiftir. $x = 5$ için sıfırdır. Cevap: $x < 2$ ya da $x \ge 5$.
:::

::: solution exr:ieq-two-abs
Karesini alın: $4x^2 - 4x + 1 < x^2 + 8x + 16$, yani $3x^2 - 12x - 15 < 0$, ya da $(x - 5)(x + 1) < 0$. Cevap: $-1 < x < 5$.
:::

::: solution exr:ieq-sum-abs
$0 \le x \le 4$ için toplam 4'tür. $x < 0$ için toplam $4 - 2x \le 10$ olur, yani $x \ge -3$. $x > 4$ için toplam $2x - 4 \le 10$ olur, yani $x \le 7$. Cevap: $-3 \le x \le 7$. @cor:ieq-distances gereğince $|0 - 4| \le |0 - x| + |x - 4|$, bu yüzden toplam her zaman en az 4'tür ve 4'ten küçük olmaz.
:::

::: solution exr:ieq-triangle-three
(a) Ancak ve ancak $a$, $b$ ve $c$ sayılarının hepsi $\ge 0$ ya da hepsi $\le 0$ ise. Öyleyse iddia açıktır. İkisi, örneğin $a$ ile $b$, ters işaretliyse @thm:ieq-triangle gereğince $|a + b + c| \le |a + b| + |c| < |a| + |b| + |c|$ olur. (b) $|2x^2 - 3x + 5| \le 2 \cdot 9 + 3 \cdot 3 + 5 = 32$.
:::

::: solution exr:ieq-close-cube
$|x - 1| < 0.05$ eşitsizliğinden $|x| < 1.05$ bulunur. Sonra $|x^2 + x + 1| \le 1.05^2 + 1.05 + 1 = 3.1525$. Böylece $|x^3 - 1| < 0.05 \cdot 3.1525 \approx 0.158 < 0.16$.
:::

::: solution exr:ieq-min-sum
(a) $9x + \frac{1}{x} \ge 2\sqrt{9} = 6$. Eşitlik, $9x = \frac{1}{x}$ olduğunda, yani $x = \frac{1}{3}$ için sağlanır. (b) $x$ ve $8 - x$ çarpanlarının toplamı 8'dir, bu yüzden çarpım en fazla 16 olur ve $x = 4$ için bu değere ulaşılır.
:::

::: solution exr:ieq-fence-river
Nehre dik iki kenara $x$, nehir boyunca olan kenara $y$ deyin. $2x + y = 120$ olur. @prop:ieq-fixed gereğince alan $xy = \frac{1}{2}(2x)y \le \frac{1}{2} \cdot \frac{120^2}{4} = 1800$ m$^2$ olur. Eşitlik için $2x = y = 60$ gerekir, yani tarla 30 m ile 60 m boyutundadır.
:::

::: hint exr:ieq-reciprocal-sum
Her çarpana ortalamalar eşitsizliğini uygulayın ve iki sonucu çarpın.
:::

::: solution exr:ieq-reciprocal-sum
@thm:ieq-mean gereğince $a + b \ge 2\sqrt{ab}$ ve $\frac{1}{a} + \frac{1}{b} \ge \frac{2}{\sqrt{ab}}$. İki taraf da pozitif olduğu için çarpım en az $4$ olur. Üç sayı için @thm:ieq-mean-three, $a + b + c \ge 3\sqrt[3]{abc}$ ve $\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge \frac{3}{\sqrt[3]{abc}}$ verir ve çarpım en az 9 olur. Eşitlik ancak ve ancak sayılar eşitse sağlanır.
:::

::: hint exr:ieq-delta
@ex:ieq-bound-square örneğindeki gibi, $|x + 3| < 7$ olması için $d \le 1$ ile başlayın.
:::

::: solution exr:ieq-delta
$d = 0.001$ alın. $|x - 3| < 0.001$ ise $|x + 3| \le |x - 3| + 6 < 6.001$ olur ve $|x^2 - 9| < 0.001 \cdot 6.001 < 0.01$ bulunur. Bir hedef $t$ için $d$'yi 1 ile $\frac{t}{7}$ sayılarından küçük olan olarak alın. O zaman $|x + 3| < 7$ ve $|x^2 - 9| < 7d \le t$ olur.
:::

::: hint exr:ieq-least-box
Tabanın kenarı $x$, yükseklik $h$ olsun. Kartonun alanı $x^2 + 4xh$ ve $h = \frac{32}{x^2}$ olur. İkinci terimi iki eşit yarıya bölün.
:::

::: solution exr:ieq-least-box
Alan $S = x^2 + \frac{128}{x} = x^2 + \frac{64}{x} + \frac{64}{x} \ge 3\sqrt[3]{64^2} = 3 \cdot 16 = 48$. Eşitlik için $x^2 = \frac{64}{x}$ gerekir, yani $x = 4$ ve $h = 2$. Kutu 4 cm, 4 cm ve 2 cm boyutundadır ve 48 cm$^2$ karton kullanır.
:::

::: hint exr:ieq-reciprocal-close
$\frac{1}{x} - \frac{1}{2}$ ifadesini tek kesir olarak yazın ve $x$ için bir alt sınır bulun.
:::

::: solution exr:ieq-reciprocal-close
$|x - 2| < 1$ eşitsizliğinden $1 < x < 3$ bulunur, yani $2x > 2$. $|x - 2| > 0$ olduğu için, onu 2 yerine $2x$'e bölmek sonucu küçültür:
$$ \left|\frac{1}{x} - \frac{1}{2}\right| = \frac{|2 - x|}{2x} < \frac{|x - 2|}{2}. $$
$|x - 2| > 0$ koşulu olmazsa eşitsizlik, iki tarafın da 0 olduğu $x = 2$ noktasında bozulur.
:::

::: hint exr:ieq-cauchy-five
Sekiz sayı için onları dörtlü iki gruba ayırın. Aritmetik ortalaması $m$ olan beş sayı $a, \ldots, e$ için $a, b, c, d, e, m, m, m$ sekiz sayısını kullanın.
:::

::: solution exr:ieq-cauchy-five
Sekiz sayının aritmetik ortalaması, dörtlü iki grubun ortalamalarının ortalamasıdır. @prop:ieq-mean-four ve @thm:ieq-mean gereğince
$$ \frac{a_1 + \cdots + a_8}{8} \ge \frac{1}{2}\left(\sqrt[4]{a_1 \cdots a_4} + \sqrt[4]{a_5 \cdots a_8}\right) \ge \sqrt[8]{a_1 \cdots a_8}. $$
Şimdi $m$, $a$, $b$, $c$, $d$ ve $e$ sayılarının aritmetik ortalaması olsun ve $m > 0$ olsun ($m = 0$ ise beşi de 0'dır). $a, b, c, d, e, m, m, m$ sekiz sayısının aritmetik ortalaması $\frac{5m + 3m}{8} = m$'dir. Böylece $abcde\, m^3 \le m^8$ ve $abcde \le m^5$ olur. Eşitlik ancak ve ancak bütün sayılar eşitse sağlanır.
:::

::: hint exr:ieq-two-products
İki tarafı açın ve çıkarın. Fark bir karedir.
:::

::: solution exr:ieq-two-products
$(a^2 + b^2)(c^2 + d^2) - (ac + bd)^2 = a^2 d^2 - 2abcd + b^2 c^2 = (ad - bc)^2 \ge 0$. Eşitlik ancak ve ancak $ad = bc$ ise sağlanır. $c = d = 1$ için $(a + b)^2 \le 2(a^2 + b^2)$ elde ederiz. Pozitif $a$ ve $b$ için 4'e bölün ve karekök alın: $\frac{a + b}{2} \le \sqrt{\frac{a^2 + b^2}{2}}$.
:::
