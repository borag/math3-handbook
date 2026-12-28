---
title: "Sıralama kuralları"
source: content/S24-precalculus/03-inequalities-and-means/01-ieq-rules.md
source_hash: "3ee23d43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eşitsizliklerle ilgili bütün kurallar tek bir fikirden çıkar. $a$ sayısı, ancak ve ancak $b - a$ farkı pozitifse $b$ sayısından küçüktür. Pozitif sayılar hakkında iki bilgiyi kullanırız: iki pozitif sayının toplamı pozitiftir ve iki pozitif sayının çarpımı pozitiftir. Bu kısımdaki her şey, bu bilgilerden çıkan bir ispattır.

## Sıralamayı koruyan ve ters çeviren adımlar

::: proposition prop:ieq-rules (Sıralama kuralları)
$a$, $b$, $c$ ve $d$ gerçek sayı olsun.

1. $a < b$ ve $b < c$ ise $a < c$ olur.
2. $a < b$ ise $a + c < b + c$ olur.
3. $a < b$ ve $c < d$ ise $a + c < b + d$ olur.
4. $a < b$ ve $c > 0$ ise $ac < bc$ olur.
5. $a < b$ ve $c < 0$ ise $ac > bc$ olur.
6. $0 < a < b$ ise $\frac{1}{a} > \frac{1}{b} > 0$ olur.
:::

::: proof
1. $b - a$ ve $c - b$ farkları pozitiftir, bu yüzden toplamları olan $c - a$ pozitiftir.
2. $(b + c) - (a + c) = b - a > 0$.
3. $(b + d) - (a + c) = (b - a) + (d - c)$ iki pozitif sayının toplamıdır.
4. $bc - ac = (b - a)c$ iki pozitif sayının çarpımıdır.
5. $ac - bc = (b - a)(-c)$ iki pozitif sayının çarpımıdır, çünkü $-c > 0$.
6. $\frac{1}{a} - \frac{1}{b} = \frac{b - a}{ab}$. Pay pozitiftir ve payda olan $ab$, dördüncü kurala göre pozitiftir. Pozitif bir sayıyı pozitif bir sayıya bölmek pozitif verir, bu yüzden $\frac{1}{a} > \frac{1}{b}$ olur. Ayrıca $b \cdot \frac{1}{b} = 1 > 0$ ve $b > 0$ olduğundan $\frac{1}{b} > 0$ olur.
:::

Aynı kurallar, aynı ispatlarla, $<$ yerine $\le$ ile de geçerlidir. Çarpmaya göre tersler için yine $0 < a$ gerekir. S11, birinci dereceden eşitsizlikleri çözmek için ikinci, dördüncü ve beşinci kuralları kullandı. Üçüncü kural, aynı yöne bakan eşitsizliklerin toplanabileceğini söyler. Eşitsizlikleri çıkarmak için bir kural yoktur ve @pit:ieq-subtract kutusu bunun nedenini gösterir.

Dördüncü kuralın, kareler ve kökler için bir sonucu vardır. Negatif olmayan sayılarda kare almak ve karekök almak sıralamayı korur.

::: proposition prop:ieq-squares (Kareler ve kökler sıralamayı korur)
$a \ge 0$ ve $b \ge 0$ olsun. O zaman ancak ve ancak $a^2 < b^2$ ise $a < b$ olur. Aynı biçimde, ancak ve ancak $\sqrt{a} < \sqrt{b}$ ise $a < b$ olur.
:::

::: proof
$b^2 - a^2 = (b - a)(b + a)$ eşitliği vardır. $a < b$ ise $b + a > 0$ olur ve çarpım pozitiftir. $a \ge b$ ise $b - a \le 0$ ve $b + a \ge 0$ olur, bu yüzden çarpım pozitif değildir. Bu, birinci kısmı ispatlar. İkinci kısım için birinci kısmı, kareleri $a$ ve $b$ olan $\sqrt{a}$ ve $\sqrt{b}$ sayılarına uygulayın.
:::

$a, b \ge 0$ koşulu önemlidir. $-3 < 2$ eşitsizliğinden $9 < 4$ sonucuna varamayız.

::: example ex:ieq-compare (Hangisi daha büyük?)
$\sqrt{2} + \sqrt{3}$ ile $\sqrt{10}$ sayılarından hangisi daha büyüktür? Bir hesap makinesi $3.146$ ve $3.162$ verir. Bunu ispatlamak için iki sayının da pozitif olduğuna dikkat edin. Bu yüzden @prop:ieq-squares gereğince onların yerine karelerini karşılaştırabiliriz:
$$ \left(\sqrt{2} + \sqrt{3}\right)^2 = 5 + 2\sqrt{6}, \qquad \left(\sqrt{10}\right)^2 = 10. $$
Şimdi $2\sqrt{6}$ ile 5'i karşılaştırın. İkisi de pozitiftir ve kareleri 24 ve 25'tir. Demek ki $2\sqrt{6} < 5$ olur, sonra $5 + 2\sqrt{6} < 10$ olur ve $\sqrt{2} + \sqrt{3} < \sqrt{10}$ bulunur. Her adım bir denkliktir, bu yüzden ispat iki yönde de işler.
:::

## Tahminler

Çoğu zaman bir sayıyı kesin olarak bilmeyiz ama onu içeren bir aralığı biliriz. En yakın milimetreye göre 2.5 cm ölçülen bir uzunluk 2.45 ile 2.55 arasındadır. Sıralama kuralları, bu durumda toplamlar, farklar, çarpımlar ve bölümler hakkında ne bildiğimizi söyler.

::: example ex:ieq-chain (İki aralıktan tahmin)
$2 < x < 3$ ve $1 < y < 2$ olsun.

1. Toplam: iki eşitsizliği toplamak $3 < x + y < 5$ verir.
2. Fark: önce $1 < y < 2$ eşitsizliğini $-1$ ile çarpın. Sıralama ters döner, yani $-2 < -y < -1$ olur. Şimdi toplayın: $0 < x - y < 2$.
3. Çarpım: bütün sayılar pozitiftir, bu yüzden dördüncü kuralı iki kez kullanarak $x y < 3y < 3 \cdot 2 = 6$ ve $xy > 2y > 2 \cdot 1 = 2$ buluruz. Demek ki $2 < xy < 6$ olur.
4. Bölüm: altıncı kurala göre $\frac{1}{2} < \frac{1}{y} < 1$ olur. 3. adımdaki gibi çarpmak $1 < \frac{x}{y} < 3$ verir.
:::

@fig:ieq-estimate ikinci adımı gösteriyor. $(x, y)$ ikilileri düzlemde bir kutuyu doldurur ve $x - y$ farkı, eğimi 1 olan her doğru boyunca sabittir. Kutu, $x - y = 0$ ve $x - y = 2$ doğruları arasında kalır ve bunlara yalnızca iki köşede değer.

::: figure fig:ieq-estimate {fig=s24-ieq-estimate width=0.6}
$2 < x < 3$, $1 < y < 2$ kutusu ve $x - y = 0$, 1 ve 2 doğruları. Kutu dıştaki doğruların arasında kalır, bu yüzden $0 < x - y < 2$ olur. 0 sınırı $(2, 2)$ köşesinden, 2 sınırı $(3, 1)$ köşesinden gelir.
:::

::: pitfall pit:ieq-subtract (Eşitsizlikleri çıkarmayın)
$2 < x < 3$ ve $1 < y < 2$ için sol uçları ve sağ uçları çıkarmak $1 < x - y < 1$ verir ve bu olanaksızdır. Doğru sınırlar olan $0 < x - y < 2$, en küçük $x$ ile en büyük $y$ değerinden ve en büyük $x$ ile en küçük $y$ değerinden gelir. Bir farkı her zaman toplama çevirin, $x + (-y)$ yazın ve önce $-y$ için eşitsizliği ters çevirin. Bölümler için de aynısı geçerlidir: $\frac{x}{y}$ ifadesini $x \cdot \frac{1}{y}$ yapın ve önce $\frac{1}{y}$ için eşitsizliği ters çevirin.
:::

## Bir ifadeyle çarpmak

$\frac{1}{x} < 2$ eşitsizliğini çözmek için iki tarafı $x$ ile çarpıp $1 < 2x$ bulmak, yani $x > \frac{1}{2}$ demek akla gelir. Ama dördüncü kural pozitif bir çarpan ister ve $x$ negatif olabilir. $x = -1$ için eşitsizlik sağlanır, çünkü $-1 < 2$ olur. Yine de $-1$, $x > \frac{1}{2}$ cevabının içinde değildir.

::: example ex:ieq-reciprocal (Kesirli bir eşitsizlik)
$\frac{1}{x} < 2$ eşitsizliğini çözün. Her şeyi bir tarafa alın ve tek bir kesir kullanın:
$$ \frac{1}{x} - 2 = \frac{1 - 2x}{x} < 0. $$
Pay $x = \frac{1}{2}$ için 0 olur ve payda $x = 0$ için 0 olur. Bu iki sayıyla bir [[sign-chart|işaret tablosu]] işaretleri verir. $x < 0$ için pay pozitif, payda negatiftir, bu yüzden kesir negatiftir. $0 < x < \frac{1}{2}$ için ikisi de pozitiftir. $x > \frac{1}{2}$ için pay negatif, payda pozitiftir. Cevap $x < 0$ ya da $x > \frac{1}{2}$ olur.
:::

@fig:ieq-reciprocal cevabı grafik üzerinde gösteriyor: $y = \frac{1}{x}$ hiperbolü, sol kolun tamamında ve sağ kolda $\left(\frac{1}{2}, 2\right)$ noktasından sonra $y = 2$ doğrusunun altındadır.

::: figure fig:ieq-reciprocal {fig=s24-ieq-reciprocal width=0.85}
$y = \frac{1}{x}$ grafiği ve $y = 2$ doğrusu. Grafik, $x < 0$ ve $x > \frac{1}{2}$ için doğrunun altındadır. Bunlar $x$ ekseninin kalın çizilen kısımlarıdır. $\frac{1}{x} < 2$ eşitsizliğini $x$ ile çarpmak sol kısmı kaybettirir.
:::

::: pitfall pit:ieq-unknown-sign (İşareti bilinmeyen bir ifadeyle çarpmak)
Bir eşitsizliği, işaretini bilmediğiniz bir ifadeyle asla çarpmayın. Ya her işaret için bir durum olacak şekilde durumlara ayırın ya da @ex:ieq-reciprocal örneğindeki gibi her şeyi bir tarafa alıp bir işaret tablosu kullanın. İki tarafın karesini almanın da aynı tehlikesi vardır: @prop:ieq-squares gereğince bu yalnızca iki taraf da negatif değilse güvenlidir.
:::

::: check chk:ieq-rules
1. $-1 < x < 2$ ve $3 < y < 4$ olsun. $x + y$, $y - x$ ve $2x - y$ için en iyi sınırları bulun.
2. $\sqrt{5} + \sqrt{7}$ ile $\sqrt{3} + 3$ sayılarından hangisi daha büyüktür? Hesap makinesi kullanmadan ispatlayın.
3. $\frac{3}{x - 1} > 1$ eşitsizliğini çözün.
4. Doğru mu, yanlış mı: $a < b$ ise $a^2 < b^2$ olur. Bir ispat ya da bir karşı örnek verin.
:::
