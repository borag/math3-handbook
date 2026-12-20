---
title: Özdeşlikleri kullanmak
source: content/S15-polynomials-and-quadratic-equations/04-special-products/04-sp-using.md
source_hash: "accab3f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün özel çarpımları birer araçtır. Bu kısımda onları üç biçimde kullanacağız: zihinden hesap yapmak, iki ifadenin eşit olduğunu ispatlamak ve bir ifadenin bir başkasından hiçbir zaman küçük olmadığını ispatlamak.

## Özdeşliği seçmek

Açmadan önce çarpımın biçimine bakın. Bir toplamın ya da farkın karesi, bir toplamla bir farkın çarpımı, bir küp: her birinin kendi özdeşliği vardır. Hiçbiri uymuyorsa Bölüm 3'teki ızgarayı kullanın.

::: example ex:sp-choose
(a) $(3x - 4)^2 = 9x^2 - 24x + 16$, farkın karesi ile.

(b) $(3x - 4)(3x + 4) = 9x^2 - 16$, iki kare farkı ile.

(c) $(3x - 4)(4 + 3x) = 9x^2 - 16$ da olur: ikinci çarpan, terimleri ters sırada yazılmış $3x + 4$'tür.

(d) $(3x - 4)(4 - 3x) = -(3x - 4)^2 = -9x^2 + 24x - 16$, çünkü $4 - 3x = -(3x - 4)$.

(e) $(x + 1)^2 - (x - 1)^2 = \left(x^2 + 2x + 1\right) - \left(x^2 - 2x + 1\right) = 4x$. İki kare farkı aynı sonucu daha hızlı verir: $\left((x + 1) + (x - 1)\right)\left((x + 1) - (x - 1)\right) = 2x \cdot 2 = 4x$.
:::

## Özdeşlikleri ispatlamak

Bir eşitliğin özdeşlik olduğunu ispatlamak için iki tarafın standart biçimlerinin aynı olduğunu gösteririz. Çoğu zaman bir tarafı açarız ve öteki tarafa ulaşırız. Sayısal bir deneme ispat değildir: yalnızca bir hatayı bulabilir (Bölüm 3, Kısım 5).

::: example ex:sp-identity
Bütün $a$ ve $b$ sayıları için $(a + b)^2 - (a - b)^2 = 4ab$ olduğunu ispatlayın.

İspat. @thm:sp-square-sum gereğince sol taraf $\left(a^2 + 2ab + b^2\right) - \left(a^2 - 2ab + b^2\right) = 4ab$ olur.

Demek ki $ab$ çarpımı iki kare farkıdır: $ab = \left(\frac{a + b}{2}\right)^2 - \left(\frac{a - b}{2}\right)^2$. Örneğin $47 \cdot 53 = 50^2 - 3^2 = 2491$.
:::

::: example ex:sp-brahmagupta
Bütün $a$, $b$, $c$ ve $d$ sayıları için şu eşitliğin doğru olduğunu ispatlayın:
$$ \left(a^2 + b^2\right)\left(c^2 + d^2\right) = (ac - bd)^2 + (ad + bc)^2. $$

İspat. Sol taraf $a^2c^2 + a^2d^2 + b^2c^2 + b^2d^2$ olur. Sağ tarafta $(ac - bd)^2 = a^2c^2 - 2abcd + b^2d^2$ ve $(ad + bc)^2 = a^2d^2 + 2abcd + b^2c^2$ vardır. Bunların toplamı $a^2c^2 + b^2d^2 + a^2d^2 + b^2c^2$ olur, çünkü $\pm 2abcd$ terimleri birbirini götürür. İki taraf eşittir.

Demek ki iki kare toplamı olan iki sayının çarpımı yine iki kare toplamıdır. Örneğin $5 = 1^2 + 2^2$ ve $13 = 2^2 + 3^2$ olduğundan $65 = (2 - 6)^2 + (3 + 4)^2 = 16 + 49$ olur. İskenderiyeli Diofantos bu özdeşliği yaklaşık 250 yılında Arithmetica adlı kitabında kullandı. Hintli matematikçi Brahmagupta ise 600'lü yıllarda daha genel bir biçimini buldu [@stillwell2010].
:::

## Bir kare hiçbir zaman negatif değildir

Her sayının karesi 0 ya da pozitiftir: $t^2 \ge 0$ ve $t^2 = 0$ yalnızca $t = 0$ için olur. Farkın karesi ile birlikte bu basit olgu bize ilk eşitsizliğimizi verir.

::: proposition prop:sp-square-nonneg-sum (İki karenin toplamı ve çarpımın iki katı)
Bütün $a$ ve $b$ sayıları için
$$ a^2 + b^2 \ge 2ab, $$
ve eşitlik ancak ve ancak $a = b$ ise sağlanır.
:::

::: proof
| Adım | Gerekçe |
| --- | --- |
| $a^2 + b^2 - 2ab = (a - b)^2$ | @thm:sp-square-sum |
| $(a - b)^2 \ge 0$ | bir kare hiçbir zaman negatif değildir |
| $a^2 + b^2 - 2ab \ge 0$ | ilk iki satır |
| $a^2 + b^2 \ge 2ab$ | iki tarafa $2ab$ ekleyin |

Eşitlik ancak ve ancak $(a - b)^2 = 0$ ise, yani $a - b = 0$ ise, yani $a = b$ ise sağlanır.
:::

@fig:sp-four-rect, pozitif $a$ ve $b$ için bu eşitsizliğin bir biçimini resimle gösterir. Kenarları $a$ ve $b$ olan dört dikdörtgen, kenarı $a - b$ olan küçük bir kare boşluğun çevresinde, kenarı $a + b$ olan bir karenin içine yerleşir. Demek ki $4ab \le (a + b)^2$ olur ve eşitlik ancak boşluğun büyüklüğü sıfır iken, yani $a = b$ iken sağlanır. $(a + b)^2 - 4ab = a^2 - 2ab + b^2$ olduğundan bu, aynı eşitsizliktir.

::: figure fig:sp-four-rect {fig=s15-sp-four-rect width=0.45}
Kenarları $a$ ve $b$ olan dört dikdörtgen (boyalı), kenarı $a + b$ olan bir karenin içine yerleştirilmiş. Ortada kenarı $a - b$ olan kare bir boşluk kalır. Demek ki $(a + b)^2 = 4ab + (a - b)^2 \ge 4ab$.
:::

::: example ex:sp-mean
$x$ ve $y$ pozitif sayılar olsun. @prop:sp-square-nonneg-sum içinde $a = \sqrt{x}$ ve $b = \sqrt{y}$ alın. O zaman $x + y \ge 2\sqrt{xy}$ olur, yani
$$ \frac{x + y}{2} \ge \sqrt{xy}, $$
ve eşitlik ancak ve ancak $x = y$ ise sağlanır. Sol taraf $x$ ile $y$'nin aritmetik ortalamasıdır. Sağ taraf onların geometrik ortalamasıdır, yani kenarları $x$ ve $y$ olan dikdörtgenle aynı alanlı karenin kenarıdır. $x = 4$ ve $y = 9$ için: aritmetik ortalama 6.5, geometrik ortalama $\sqrt{36} = 6$'dır.
:::

Bu eşitsizlik, dikdörtgenlerle ilgili bir soruyu cevaplar. Çevre uzunluğu 20 cm olan dikdörtgenler arasında hangisinin alanı en büyüktür? $x$ ve $y$ kenarlarının toplamı 10'dur, bu yüzden $\sqrt{xy} \le 5$ ve alan $xy \le 25$ cm²'dir. 25 cm² alana yalnızca $x = y = 5$ iken, yani karede ulaşılır. Bölüm 10 bu soruya geri dönecek.

::: example ex:sp-reciprocal
Her pozitif $x$ sayısı için $x + \frac{1}{x} \ge 2$ olur ve eşitlik yalnızca $x = 1$ için sağlanır. İspat: @ex:sp-mean içinde $y = \frac{1}{x}$ alınca $\frac{1}{2}\left(x + \frac{1}{x}\right) \ge \sqrt{x \cdot \frac{1}{x}} = 1$ bulunur. Örneğin $3 + \frac{1}{3} = 3\frac{1}{3} > 2$.
:::

::: pitfall pit:sp-inequality-sign
$a^2 + b^2 \ge 2ab$ eşitsizliği bütün sayılar için geçerlidir. $x + y \ge 2\sqrt{xy}$ eşitsizliği ise $x \ge 0$ ve $y \ge 0$ ister, çünkü $\sqrt{xy}$ için $xy \ge 0$ gerekir ve ispat $\sqrt{x}$ ile $\sqrt{y}$'yi kullanır. $x = y = -1$ için eşitsizlik bozulur: $-2 \ge 2$ yanlıştır.
:::

::: check chk:sp-using
1. $(2x + 5)^2 - (2x - 5)^2$ ifadesini iki yolla açın.
2. $(x + 2)(x - 2) + 4 = x^2$ olduğunu ispatlayın.
3. Hangi $a$ sayıları için $a^2 + 9 = 6a$ olur?
4. Her $a$ sayısı için $a^2 + 4 \ge 4a$ olduğunu gösterin.
:::
