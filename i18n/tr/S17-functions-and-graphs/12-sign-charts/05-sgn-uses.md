---
title: İşaret tablolarını kullanmak
source: content/S17-functions-and-graphs/12-sign-charts/05-sgn-uses.md
source_hash: "bfbd6caf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok soru ilk bakışta eşitsizliğe benzemez. Kareköklü bir formülün hangi $x$ değerlerinde değeri vardır? Bir grafik hangi bölgede ötekinin yukarısındadır? Bir kutu en çok ne kadar büyük olabilir? Bu kısımda bu soruların her biri bir eşitsizliğe dönüşür ve bir işaret tablosu onu cevaplar.

## En geniş tanım kümeleri

Bir formülün en geniş tanım kümesi, formülün değer aldığı bütün $x$ sayılarının kümesidir (@def:dom-natural). Bir payda 0 olmamalıdır ve karekökün içindeki sayı negatif olmamalıdır. Bir polinomun ya da bir bölümün karekökünde bu, Kısım 2 ya da Kısım 3'teki eşitsizliklerden birine götürür.

::: example ex:sgn-domain (Üç en geniş tanım kümesi)
Şu formüllerin en geniş tanım kümelerini bulun:
$$ f(x) = \sqrt{x^3 - x^2 - 6x}, \qquad g(x) = \sqrt{\frac{x - 1}{x + 3}}, \qquad h(x) = \frac{1}{\sqrt{4 - x^2}}. $$

$f$ için $x^3 - x^2 - 6x \ge 0$ gerekir. $x^3 - x^2 - 6x = x(x - 3)(x + 2)$ olduğundan, kökler $-2$, 0 ve 3'tür ve sabit çarpan 1'dir. Sağdan sola işaretler $+$, $-$, $+$, $-$ olur. Böylece en geniş tanım kümesi $[-2, 0] \cup [3, \infty)$ olur.

$g$ için $\frac{x - 1}{x + 3} \ge 0$ ve $x \ne -3$ gerekir. @prop:sgn-rational ile bölüm $(-\infty, -3)$ aralığında ve $(1, \infty)$ aralığında pozitiftir, 1'de ise 0'dır. Böylece en geniş tanım kümesi $(-\infty, -3) \cup [1, \infty)$ olur.

$h$ için karekök yüzünden $4 - x^2 \ge 0$, payda yüzünden $\sqrt{4 - x^2} \ne 0$ gerekir. İkisi birlikte $4 - x^2 > 0$ demektir, yani $(x - 2)(x + 2) < 0$. Böylece en geniş tanım kümesi $(-2, 2)$ olur.
:::

## Bir grafik ötekinin yukarısında

$(x, f(x))$ noktası, ancak ve ancak $f(x) > g(x)$, yani $f(x) - g(x) > 0$ ise $(x, g(x))$ noktasının yukarısındadır. Bu yüzden $f$ grafiğinin $g$ grafiğinin yukarısında olduğu küme, $f(x) - g(x) > 0$ eşitsizliğinin çözüm kümesidir. İki grafik, $f(x) - g(x) = 0$ olduğu yerde kesişir. Bu fikirle @fig:sgn-compare ve @fig:sgn-sqrt içinde tanışmıştık.

::: example ex:sgn-above (Üçüncü dereceden bir polinom ve bir doğru)
$y = x^3$ grafiği, $y = 4x$ doğrusunun nerede yukarısındadır?

$x^3 - 4x > 0$ eşitsizliğini çözeriz. $x^3 - 4x = x(x - 2)(x + 2)$ olduğundan, kökler $-2$, 0 ve 2'dir ve sağdan sola işaretler $+$, $-$, $+$, $-$ olur. Böylece $y = x^3$ grafiği $(-2, 0) \cup (2, \infty)$ kümesinde doğrunun yukarısında, $(-\infty, -2) \cup (0, 2)$ kümesinde aşağısındadır. Grafikler $x = -2$, 0 ve 2'de kesişir.
:::

## Çitler ve kutular

::: example ex:sgn-fence (Bir çit)
Bir çiftçinin dikdörtgen biçimli bir ağıl için 40 m çiti var. Bir kenarın hangi uzunlukları için alan en az 96 m² olur?

Bir kenara $x$ metre deyin. Komşu iki kenarın toplamı çitin yarısı, yani 20 m'dir. Bu yüzden öbür kenar $20 - x$ metredir ve $0 < x < 20$. $x(20 - x) \ge 96$ gerekir, yani $x^2 - 20x + 96 \le 0$. $x^2 - 20x + 96 = (x - 8)(x - 12)$ olduğundan çözüm kümesi $[8, 12]$ olur. Hepsi $(0, 20)$ içindedir. Böylece kenar 8 m ile 12 m arasında olmalıdır.
:::

::: example ex:sgn-box (En büyük kutu)
16 cm ile 10 cm boyutlarındaki bir kartondan her köşede kenarı $x$ cm olan bir kare keseriz. Sonra kenarları yukarı katlayarak üstü açık bir kutu elde ederiz. Hacmi şudur:
$$ V(x) = x(16 - 2x)(10 - 2x) \text{ cm}^3, \qquad 0 < x < 5. $$
(a) $V(x) \le 144$ olduğunu ve eşitliğin yalnızca $x = 2$ için sağlandığını ispatlayın. (b) Hangi $x$ için $V(x) \ge 112$ olur?

(a) Açarız: $V(x) = 4x^3 - 52x^2 + 160x$. Sonra
$$ V(x) - 144 = 4(x^3 - 13x^2 + 40x - 36). $$
Üçüncü dereceden polinomun 2'deki değeri $8 - 52 + 80 - 36 = 0$'dır. $x - 2$ ile Horner yöntemi, $x^2 - 11x + 18 = (x - 2)(x - 9)$ bölümünü verir. Böylece
$$ V(x) - 144 = 4(x - 2)^2(x - 9). $$
$0 < x < 5$ için $x - 9$ çarpanı negatiftir ve $(x - 2)^2 \ge 0$'dır. Yani $V(x) - 144 \le 0$ olur ve eşitlik yalnızca $x = 2$ olduğunda sağlanır. En büyük hacim, $x = 2$ cm için 144 cm³'tür.

(b) Aynı biçimde $V(x) - 112 = 4(x^3 - 13x^2 + 40x - 28)$ olur ve üçüncü dereceden polinomun bir kökü 1'dir. Horner yöntemi $x^2 - 12x + 28$ bölümünü verir. Bunun kökleri, kök formülüyle $6 \pm 2\sqrt{2}$ bulunur. Böylece
$$ V(x) - 112 = 4(x - 1)\left(x - 6 + 2\sqrt{2}\right)\left(x - 6 - 2\sqrt{2}\right). $$
Kökler $1 < 6 - 2\sqrt{2} < 6 + 2\sqrt{2}$ olup yaklaşık 1, 3.17 ve 8.83'tür ve sağdan sola işaretler $+$, $-$, $+$, $-$ olur. $(0, 5)$ içinde çözüm kümesi $[1, 6 - 2\sqrt{2}]$ olur. Yani $x$, 1 cm ile yaklaşık 3.17 cm arasında olduğunda hacim en az 112 cm³ olur. @fig:sgn-box iki kısmı da gösteriyor.
:::

::: figure fig:sgn-box {fig=s17-sgn-box width=0.8}
Kutunun $0 < x < 5$ için $V(x) = x(16 - 2x)(10 - 2x)$ hacmi. Grafik $V = 144$ doğrusuna $x = 2$'de değer ve başka her yerde onun altındadır. $x$, 1 ile $6 - 2\sqrt{2} \approx 3.17$ arasında olduğunda $V = 112$ doğrusunun yukarısındadır.
:::

::: pitfall pit:sgn-model-domain (Probleme uymayan çözümler)
@ex:sgn-box (b) içinde, $V(x) \ge 112$ eşitsizliğinin bütün sayı doğrusundaki çözümleri arasında $x \ge 6 + 2\sqrt{2} \approx 8.83$ de vardır. Örneğin $V(10) = 10 \cdot (-4) \cdot (-10) = 400$. Ama $x = 10$ için $16 - 2x$ ve $10 - 2x$ kenarları negatiftir ve ortada bir kutu yoktur. Bir sözel problemde önce $x$ üzerindeki koşulları yazın, burada $0 < x < 5$. Sonra yalnızca bu koşulları sağlayan çözümleri tutun.
:::

## İki ortalama

@ex:sgn-fence içinde, kenarı 10 m olan kare ağıl en büyük alana, yani 100 m²'ye sahiptir. Bu, iki ortalama arasındaki bir eşitsizliğin özel bir durumudur.

::: definition def:sgn-means (Geometrik ortalama)
$a \ge 0$ ve $b \ge 0$ olsun. $a$ ile $b$'nin **geometrik ortalama**sı $\sqrt{ab}$'dir. $\frac{a + b}{2}$ ortalamasına $a$ ile $b$'nin aritmetik ortalaması da denir.
:::

Örneğin 4 ile 9'un geometrik ortalaması $\sqrt{36} = 6$'dır ve ortalamaları 6.5'tir. S15'te ortalamanın geometrik ortalamadan hiçbir zaman küçük olmadığı ispatlandı (@prop:mm-mean): $\frac{a + b}{2} \ge \sqrt{ab}$ ve eşitlik ancak ve ancak $a = b$ ise sağlanır. İspat kısadır: $\frac{a + b}{2} - \sqrt{ab} = \frac{1}{2}\left(\sqrt{a} - \sqrt{b}\right)^2 \ge 0$. Bir işaret tablosu, bununla ilgili bir eşitsizlik verir.

::: proposition prop:sgn-reciprocal (Bir sayı ve çarpmaya göre tersi)
Her $x > 0$ için $x + \frac{1}{x} \ge 2$ olur ve eşitlik yalnızca $x = 1$ için sağlanır. Her $x < 0$ için $x + \frac{1}{x} \le -2$ olur ve eşitlik yalnızca $x = -1$ için sağlanır.
:::

::: proof
$x \ne 0$ için
$$ x + \frac{1}{x} - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x}. $$
Pay, $x \ne 1$ için pozitif, $x = 1$ için 0'dır. @prop:sgn-quotient ile $x \ne 1$ olduğunda bölüm $x$'in işaretini taşır. Yani $x > 0$ için negatif değildir ve yalnızca $x = 1$ için 0'dır. $x < 0$ için bunu $-x > 0$ sayısına uygulayın: $(-x) + \frac{1}{-x} \ge 2$ ve eşitlik yalnızca $-x = 1$ için sağlanır. $-1$ ile çarpın (@prop:ine-moves).
:::

$x > 0$ durumu, $a = x$ ve $b = \frac{1}{x}$ için ortalamalar eşitsizliğidir de, çünkü o zaman $\sqrt{ab} = 1$ olur.

::: example ex:sgn-means-non (Karşı örnek: negatif sayılar)
Ortalamalar eşitsizliği için $a \ge 0$ ve $b \ge 0$ gerekir. $a = b = -4$ için $\sqrt{ab} = \sqrt{16} = 4$ sayısının bir değeri vardır ama ortalama $-4 < 4$ olur. Aynı biçimde $x + \frac{1}{x} \ge 2$ eşitsizliği, sol tarafın $-2$ olduğu $x = -1$ için yanlıştır. Bu, @prop:sgn-reciprocal önermesinin ikinci maddesidir.
:::

::: check chk:sgn-uses
1. $\sqrt{x^2 - 5x + 4}$ ifadesinin en geniş tanım kümesini bulun.
2. $y = x^2$ grafiği, $y = x + 2$ doğrusunun nerede yukarısındadır?
3. Uzun bir duvara dayalı bir ağılın üç kenarında çit var ve toplam çit 30 m. Duvara değen iki kenarın uzunluğu $x$ metre. Hangi $x$ için alan en az 100 m² olur?
:::
