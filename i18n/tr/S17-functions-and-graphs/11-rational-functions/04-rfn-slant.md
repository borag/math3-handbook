---
title: "Eğik asimptotlar"
source: content/S17-functions-and-graphs/11-rational-functions/04-rfn-slant.md
source_hash: "0e826ab1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Payın derecesi paydanın derecesinden büyük olduğunda grafik her yatay şeridi terk eder. Derece tam 1 büyükse grafik yine bir doğruya yaklaşır, ama bu doğru eğiktir. Bölüm 7 buna zaten rastladı: $\frac{x^2 + 1}{x - 1}$ fonksiyonunun grafiği $y = x + 1$ doğrusuna yaklaşır (@fig:pdiv-fraction-graphs).

## Tanım

::: definition def:rfn-slant (Eğik asimptot)
$f$, bir $r$ sayısı için her $x > r$ değerinde tanımlı bir fonksiyon olsun ve $m \ne 0$ ile $c$ birer sayı olsun. Her $\varepsilon > 0$ sayısı için şu koşulu sağlayan bir $M$ sayısı varsa $y = mx + c$ doğrusu $f$ fonksiyonunun grafiğinin sağ uçtaki eğik asimptotudur:
$$ |f(x) - (mx + c)| < \varepsilon \quad \text{şu koşulu sağlayan her sayı için: } x > M. $$
Sol uçta tanım aynıdır, yalnızca $x < -M$ alınır.
:::

Yatay asimptot fikrinde yatay doğrunun yerine eğimi $m \ne 0$ olan bir doğru alınırsa **eğik asimptot** elde edilir. Aradaki fark düşey doğrultuda, yani $(x, f(x))$ noktasından doğrunun $(x, mx + c)$ noktasına kadar ölçülür. Doğruya dik açıyla ölçülmez.

::: theorem thm:rfn-slant (Bölmeden eğik asimptotlar)
$f(x) = \frac{p(x)}{q(x)}$ olsun ve $p$ polinomunun derecesi $q$ polinomunun derecesinden bir fazla olsun. $p$ polinomunun $q$ polinomuna bölümünde bölüm $mx + c$, kalan $r$ olsun. O zaman $m \ne 0$ olur ve $y = mx + c$ doğrusu $f$ fonksiyonunun grafiğinin iki uçtaki eğik asimptotudur. Eğim $m$, $p$ ile $q$ polinomlarının baş katsayılarının bölümüdür.
:::

::: proof
@prop:pdiv-quotient-degree gereği bölümün derecesi 1'dir ve baş katsayısı $m = \frac ab$'dir. Burada $a$ ve $b$, $p$ ile $q$ polinomlarının baş katsayılarıdır. Demek ki $m \ne 0$. @prop:pdiv-fraction gereği şu eşitlik vardır:
$$ f(x) - (mx + c) = \frac{r(x)}{q(x)}, $$
ve $\frac rq$ basit cebirsel kesirdir. @prop:pdiv-proper-small gereği, $|x| \ge M_0$ için $\left|\frac{r(x)}{q(x)}\right| \le \frac{C}{|x|}$ olacak şekilde pozitif $C$ ve $M_0$ sayıları vardır. $\varepsilon > 0$ verildiğinde, $M_0$ ile $\frac{C}{\varepsilon}$ sayılarından büyüğü her iki uçta da $M$ olarak işe yarar.
:::

Yatay asimptotlarda olduğu gibi, $\frac{r(x)}{q(x)}$ farkının işareti grafiğin doğrunun hangi yanında kaldığını söyler. $r$ polinomunun tanım kümesindeki kökleri de grafiğin doğruyla nerede kesiştiğini söyler. @prop:rfn-side ispatı değişmeden geçerlidir.

::: example ex:rfn-slant-find (Yazılı bölmeyle asimptotlar)
$f(x) = \frac{x^2 + 1}{x - 1}$ olsun. Bölme $x^2 + 1 = (x - 1)(x + 1) + 2$ verir, yani
$$ f(x) = x + 1 + \frac{2}{x - 1}. $$
Pay 1'de 2 olduğu için $x = 1$ doğrusu düşey asimptottur. $y = x + 1$ doğrusu eğik asimptottur. $\frac{2}{x - 1}$ farkı $x > 1$ için pozitif, $x < 1$ için negatiftir. Bu yüzden grafik 1'in sağında eğik doğrunun yukarısında, solunda altında kalır. Kalan 2 hiçbir zaman 0 olmadığı için grafik doğruyla hiç kesişmez (@fig:rfn-slant).
:::

::: figure fig:rfn-slant {fig=s17-rfn-slant width=1}
(a) $y = \frac{x^2 + 1}{x - 1}$ grafiği ve noktalı çizilmiş asimptotları $x = 1$ ile $y = x + 1$. (b) $y = x + \frac1x$ grafiği ve asimptotları $x = 0$ ile $y = x$. Sağ koldaki en alçak noktası $(1, 2)$, sol koldaki en yüksek noktası $(-1, -2)$'dir.
:::

## Tam olarak bulunan bir alt nokta

Bölüm 10'da polinom grafiklerinin tepe ve çukur noktalarını iki katlı kökler yardımıyla bulduk (@prop:pgr-level-touch). Aynı fikir rasyonel fonksiyonlar için de işe yarar.

::: example ex:rfn-x-plus (Bir sayı ile çarpmaya göre tersinin toplamı)
$x \ne 0$ için $f(x) = x + \frac1x$ olsun. $f$ tek fonksiyondur, düşey asimptotu $x = 0$'dır ve $f(x) = \frac{x^2 + 1}{x}$ olduğu için @thm:rfn-slant gereği eğik asimptotu $y = x$'tir. $x > 0$ için şu eşitsizlik vardır:
$$ f(x) - 2 = \frac{x^2 - 2x + 1}{x} = \frac{(x - 1)^2}{x} \ge 0, $$
ve eşitlik yalnızca $x = 1$'de sağlanır. Demek ki $(1, 2)$ sağ kolun en alçak noktasıdır. $f$ tek fonksiyon olduğu için $(-1, -2)$ sol kolun en yüksek noktasıdır. Pozitif bir sayı ile çarpmaya göre tersinin toplamı en az 2'dir. @exr:rfn-x-plus-a, bir dikdörtgeni çevreleyen en kısa çit için aynı fikri kullanır.
:::

## Her uçta yalnızca bir doğru

Bir fonksiyon aynı uçta iki farklı doğruya yaklaşamaz. Bu yüzden bir grafiğin her uçta en çok bir yatay ya da eğik asimptotu vardır.

::: proposition prop:rfn-unique-line (Asimptot doğrusu tektir)
$y = m_1 x + c_1$ ve $y = m_2 x + c_2$ doğrularının ikisi de $f$ fonksiyonunun grafiğinin sağ uçtaki asimptotuysa ($m_1$ ve $m_2$ 0 olabilir), $m_1 = m_2$ ve $c_1 = c_2$ olur. Aynısı sol uçta da geçerlidir.
:::

::: proof
$\varepsilon > 0$ olsun. İki tanımdaki $M$ sayılarının ikisinden de büyük her $x$ için $|f(x) - (m_1 x + c_1)| < \varepsilon$ ve $|f(x) - (m_2 x + c_2)| < \varepsilon$ olur, dolayısıyla şu sonuç çıkar:
$$ |(m_1 - m_2)x + (c_1 - c_2)| < 2\varepsilon. $$
$m_1 \ne m_2$ olsun. O zaman sol taraf, eğimi sıfırdan farklı bir doğrusal fonksiyonun mutlak değeridir ve yeterince büyük her $x$ için 1'den büyüktür. Bu, $\varepsilon = \frac12$ için yanlıştır. Demek ki $m_1 = m_2$ olur ve her $\varepsilon > 0$ için $|c_1 - c_2| < 2\varepsilon$ çıkar. Mutlak değeri her pozitif sayıdan küçük olan sayı 0'dır, yani $c_1 = c_2$.
:::

Payın derecesi paydanın derecesinden en az 2 fazlaysa yatay ya da eğik asimptot yoktur: $s$ bölümünün derecesi en az 2'dir ve grafik $y = s(x)$ eğrisine yaklaşır. Örneğin $\frac{x^3 + 1}{x} = x^2 + \frac1x$ olur ve grafiği $y = x^2$ parabolüne yaklaşır.

::: pitfall pit:rfn-leading-only (Baş terimler yalnızca eğimi verir)
Büyük $x$ için $\frac{x^2 + 1}{x - 1}$ ifadesi $\frac{x^2}{x} = x$'e yakındır; burada “yakın”, iki ifadenin oranının 1'e yaklaşması demektir. Ama $\frac{x^2 + 1}{x - 1}$ ile $x$ arasındaki fark 0'a değil, 1'e yaklaşır. Eğik asimptot $y = x + 1$'dir, $y = x$ değil. Baş terimler yalnızca eğimi verir; doğrunun sabit terimini bulmak için bölme işlemini sonuna kadar yapmak gerekir.
:::

::: check chk:rfn-slant
1. $\frac{x^2 - 3x + 1}{x - 2}$, $\frac{2x^3 + x}{x^2 - 1}$ ve $\frac{x^3 + 1}{x^2 + x + 1}$ fonksiyonlarının eğik asimptotunu bulun.
2. $\frac{x^2 - 3x + 1}{x - 2}$ fonksiyonunun grafiği büyük pozitif $x$ için eğik asimptotunun yukarısında mı, altında mı? Büyük negatif $x$ için?
3. Bir rasyonel fonksiyonun grafiğinin aynı uçta hem yatay hem eğik asimptotu neden olamaz? Açıklayın.
:::
