---
title: "Bölümler"
source: content/S24-precalculus/02-new-from-old/02-nfo-quotients.md
source_hash: "236e75ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyonu başka bir fonksiyona bölmek yeni bir davranış doğurur: paydanın 0 olduğu yerde grafik kopabilir. Bu kısım orada ne olduğunu sorar.

## Paydanın sıfır olduğu yer

::: definition def:nfo-quotient (Bölüm)
Şu eşitlikle verilen $\frac{f}{g}$ fonksiyonuna **iki fonksiyonun bölümü** denir:
$$ \left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)}. $$
Bölüm, $f$ ve $g$ fonksiyonlarının tanım kümelerinde bulunan ve $g(x) \neq 0$ olan $x$ sayılarında tanımlıdır.
:::

$a$, $g$ fonksiyonunun bir sıfırı olsun. $a$ yakınında $g(x)$ paydası küçüktür. Bölümün orada ne yaptığı paya bağlıdır.

1. $f(a) \neq 0$ ise pay $f(a)$ yakınında kalırken payda küçülür. Bölümün mutlak değeri sınırsız artar ve grafiğin $x = a$ doğrusu bir [[vertical-asymptote|düşey asimptotu]] olur.
2. $f(a)$ da 0 ise pay ve payda birlikte küçülür ve bölüm bir sayıya yaklaşabilir. O zaman grafikte $x = a$ noktasında bir [[hole-of-graph|boşluk]] vardır.

Polinomlarda ikinci durum, S17'deki çarpan teoremiyle çözülebilir.

::: proposition prop:nfo-hole (Ortak çarpanı sadeleştirmek)
$p$ ve $q$ polinomları için $p(a) = q(a) = 0$ olsun. O zaman $p_1$ ve $q_1$ polinomları için $p(x) = (x - a) p_1(x)$ ve $q(x) = (x - a) q_1(x)$ olur ve şu eşitlik geçerlidir:
$$ \frac{p(x)}{q(x)} = \frac{p_1(x)}{q_1(x)} \quad \text{her } x \neq a \text{ için, eğer } q_1(x) \neq 0. $$
$q_1(a) \neq 0$ ise $\frac{p}{q}$ fonksiyonunun grafiği, $\frac{p_1}{q_1}$ grafiğinden $x = a$ noktasındaki tek noktanın çıkarılmasıyla elde edilir.
:::

::: proof
[[factor-theorem|Çarpan teoremine]] göre $x - a$, $p(x)$ ve $q(x)$ polinomlarını böler ve bu $p_1$ ile $q_1$ polinomlarını verir. $x \neq a$ için $x - a$ çarpanı 0 değildir ve onu sadeleştiririz. İki fonksiyon her $x \neq a$ için aynı değeri alır ve $a$ noktasında yalnızca $\frac{p_1}{q_1}$ tanımlıdır.
:::

::: example ex:nfo-hole (Boşluklu bir doğru)
$\frac{x^2 - 1}{x - 1}$ bölümü $x = 1$ noktasında tanımsızdır. $x \neq 1$ için şu eşitlik geçerlidir:
$$ \frac{x^2 - 1}{x - 1} = \frac{(x - 1)(x + 1)}{x - 1} = x + 1. $$
Yani grafiği, @fig:nfo-hole içindeki resimde görüldüğü gibi, $(1, 2)$ noktası eksik olan $y = x + 1$ doğrusudur. Bir tablo 1 yakınındaki değerleri gösterir: $x = 0.99$ için bölüm $1.99$, $x = 1.001$ için $2.001$ olur.
:::

::: figure fig:nfo-hole {fig=s24-nfo-hole width=0.7}
$y = \frac{x^2 - 1}{x - 1}$ grafiği, $(1, 2)$ noktasında açık bir daireyle gösterilen bir boşluğu olan $y = x + 1$ doğrusudur.
:::

::: example ex:nfo-hole-asymptote (Bir boşluk ve bir asimptot)
$r(x) = \frac{x^2 - 4}{x^2 - x - 2}$ olsun. Payda $(x - 2)(x + 1)$ olduğundan $r$, 2 ve $-1$ noktalarında tanımsızdır. Pay $(x - 2)(x + 2)$ biçimindedir. $x \neq 2$ için sadeleştirince $\frac{x + 2}{x + 1}$ buluruz. $x = 2$ için bu $\frac{4}{3}$ eder, yani $r$ grafiğinin $(2, \frac{4}{3})$ noktasında bir boşluğu vardır. $x = -1$ noktasında $x + 2$ payı 0 değil 1 olduğundan $x = -1$ doğrusu bir düşey asimptottur.
:::

## Bir bölümün işareti

Bir bölüm yalnızca payı ya da paydası işaret değiştirdiğinde işaret değiştirir. Bu yüzden ikisinin sıfırlarını içeren bir [[sign-chart|işaret tablosu]] işareti her yerde verir.

::: example ex:nfo-sign ($\frac{x - 1}{x^2 - 4}$ bölümünün işareti)
$q(x) = \frac{x - 1}{x^2 - 4} = \frac{x - 1}{(x - 2)(x + 2)}$ olsun. Pay 1'de, payda $-2$ ve 2'de 0 olur. Bu üç sayı doğruyu dört aralığa böler. Her aralıkta negatif çarpanları sayın:
$$ \begin{array}{c|cccc} & x < -2 & -2 < x < 1 & 1 < x < 2 & x > 2 \\ \hline x - 1 & - & - & + & + \\ x + 2 & - & + & + & + \\ x - 2 & - & - & - & + \\ \hline q(x) & - & + & - & + \end{array} $$
@fig:nfo-quotient-sign içindeki grafik bu tabloyu izler. $x = \pm 2$ noktalarında düşey asimptotları, 1'de bir sıfırı vardır ve uzaklarda $x$ eksenine yaklaşır, çünkü paydanın derecesi daha yüksektir.
:::

::: figure fig:nfo-quotient-sign {fig=s24-nfo-quotient-sign width=0.85}
$y = \frac{x - 1}{x^2 - 4}$ grafiği, $x = -2$ ve $x = 2$ düşey asimptotları (kesikli) ve $x = 1$ noktasındaki sıfırıyla. Eksenin altındaki işaretler üç çarpanın tablosundan gelir.
:::

Tanjant da bir bölümdür: $\tan x = \frac{\sin x}{\cos x}$. Paydası $\frac{\pi}{2}$'nin tek sayı katlarında 0 olur ve orada pay $\pm 1$'dir. Bu yüzden $\tan x$ grafiğinin bu sayıların her birinde bir düşey asimptotu vardır, S19'un gösterdiği gibi.

## $\frac{\sin x}{x}$ bölümü

$x = 0$ noktasında $\frac{\sin x}{x}$ bölümünün payı ve paydası birlikte 0'dır. Çarpan teoremi uygulanamaz, çünkü $\sin x$ bir polinom değildir. O hâlde 0 yakınında ne olur? Radyan cinsinden bir tablo bir cevap önerir:
$$ \begin{array}{c|ccccc} x & 1 & 0.5 & 0.1 & 0.01 & 0.001 \\ \hline \frac{\sin x}{x} & 0.8415 & 0.9589 & 0.99833 & 0.9999833 & 0.999999833 \end{array} $$
Değerler 1'e yaklaşır. Fonksiyon çifttir, bu yüzden aynısı negatif $x$ için de geçerlidir. Bu, S19'daki $\sin x \approx x$ [[small-angle-approximation|küçük açı yaklaşımıdır]]. Birim çember bunu ispatlar.

::: theorem thm:nfo-sinc ($\frac{\sin x}{x}$ için bir sıkıştırma)
$0 < |x| < \frac{\pi}{2}$ için şu eşitsizlik geçerlidir:
$$ \cos x < \frac{\sin x}{x} < 1. $$
:::

::: proof
İki taraf da $x$'in çift fonksiyonlarıdır, bu yüzden $0 < x < \frac{\pi}{2}$ alalım. Merkezi $O$ olan birim çemberi, $A = (1, 0)$ noktasını, $x$ açısındaki $P = (\cos x, \sin x)$ noktasını ve $OP$ doğrusunun $A$'dan geçen düşey doğruyu kestiği $T = (1, \tan x)$ noktasını çizin. $OAP$ üçgeni $OAP$ daire diliminin içinde, bu dilim de $OAT$ üçgeninin içinde kalır. Üç alan $\frac{1}{2} \sin x$, $\frac{1}{2} x$ ve $\frac{1}{2} \tan x$ olur, çünkü yarıçapı 1 olan bir çemberde $x$ açılı bir daire diliminin alanı $\frac{x}{2}$'dir. Böylece şu eşitsizlik geçerlidir:
$$ \sin x < x < \frac{\sin x}{\cos x}. $$
İlk eşitsizlik $\frac{\sin x}{x} < 1$ verir. İkinciyi pozitif $\frac{\cos x}{x}$ sayısıyla çarpın, $\cos x < \frac{\sin x}{x}$ elde edersiniz.
:::

$x$ 0'a yaklaştıkça $\cos x$ 1'e yaklaşır ve $\frac{\sin x}{x}$, $\cos x$ ile 1 arasında sıkışır. Böylece $\frac{\sin x}{x}$ de 1'e yaklaşır. Bu kitabın diliyle, $\frac{\sin x}{x}$ grafiğinin $(0, 1)$ noktasında bir boşluğu vardır. N1 Analiz, “yaklaşır” sözüne kesin bir anlam verir. @fig:nfo-sinc grafiğin tamamını gösteriyor: 0'dan uzakta, @prop:nfo-envelope gereğince, $y = \pm \frac{1}{x}$ zarfının içinde kalan bir dalgadır.

::: figure fig:nfo-sinc {fig=s24-nfo-sinc width=0.9}
$-4\pi \le x \le 4\pi$ için $y = \frac{\sin x}{x}$ grafiği, $(0, 1)$ noktasında bir boşlukla. 0'dan uzakta $y = \pm \frac{1}{|x|}$ zarfının (kesikli) içinde kalır ve sıfırları $\pi$'nin sıfırdan farklı katlarıdır.
:::

::: pitfall pit:nfo-cancel-sin (Harfleri değil, çarpanları sadeleştirin)
$\frac{\sin x}{x}$ içinde $x$ harfi $\sin x$ ifadesinin bir çarpanı değildir, bu yüzden “$x$'i sadeleştirip” $\sin$ bulmanın anlamı yoktur. Yalnızca ortak bir çarpanı sadeleştirin, @prop:nfo-hole önermesindeki gibi.
:::

::: check chk:nfo-quotients
1. $\frac{x + 3}{x^2 - 9}$ bölümünün tanım kümesini bulun. Grafiğinin boşluğu nerede, düşey asimptotu nerede?
2. $\frac{x(x - 3)}{x + 1}$ nerede negatiftir?
3. $x = 0.1$ ve $x = 0.01$ ile tablo yöntemini kullanarak $\frac{1 - \cos x}{x^2}$ ifadesinin 0 yakınında neye yaklaştığını tahmin edin.
4. $\frac{\sin x}{x}$ neden çift bir fonksiyondur?
:::
