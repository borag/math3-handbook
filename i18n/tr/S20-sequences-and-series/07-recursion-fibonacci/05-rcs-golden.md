---
title: "Altın oran"
source: content/S20-sequences-and-series/07-recursion-fibonacci/05-rcs-golden.md
source_hash: "a9c945d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci sayıları hızlı büyür ama düzenli bir biçimde büyür. Her Fibonacci sayısını kendinden önceki sayıya bölün. Tablo, $F_{n+1} / F_n$ oranlarını gösteriyor.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $F_{n+1} / F_n$ | $\frac11$ | $\frac21$ | $\frac32$ | $\frac53$ | $\frac85$ | $\frac{13}{8}$ | $\frac{21}{13}$ | $\frac{34}{21}$ | $\frac{55}{34}$ | $\frac{89}{55}$ |
| ondalık gösterim | 1 | 2 | 1.5 | 1.6667 | 1.6 | 1.625 | 1.6154 | 1.6190 | 1.6176 | 1.6182 |

Oranlar bir yukarı bir aşağı sıçrar ve sıçramalar küçülür. @fig:rcs-ratios, oranların 1.618 sayısına yaklaştığını gösteriyor.

::: figure fig:rcs-ratios {fig=s20-rcs-ratios width=0.75}
$n = 1$ ile $12$ arasında $F_{n+1} / F_n$ oranları. Oranlar, $\phi \approx 1.618$ değerindeki kesikli çizginin iki yanında sırayla yukarıda ve aşağıda kalır ve her adımda ona biraz daha yaklaşır.
:::

## Oranların yaklaştığı sayı

$x_n = F_{n+1} / F_n$ olsun. $F_{n+2} = F_{n+1} + F_n$ kuralını $F_{n+1}$'e bölün:
$$ x_{n+1} = \frac{F_{n+2}}{F_{n+1}} = 1 + \frac{F_n}{F_{n+1}} = 1 + \frac{1}{x_n}. $$
Demek ki oranlar kendi indirgeme bağıntılarına uyar: $x_1 = 1$ başlangıcından, $g(x) = 1 + \frac1x$ fonksiyonunun yinelemeleridir. Oranlar bir $x$ sayısına yaklaşırsa $x$, $g$ fonksiyonunun bir sabit noktası olmalıdır, yani $x = 1 + \frac1x$. $x$ ile çarpın:
$$ x^2 = x + 1, \qquad x^2 - x - 1 = 0. $$
@thm:qf-formula uyarınca bu [[quadratic-equation]] için kökler $\frac{1 + \sqrt5}{2}$ ve $\frac{1 - \sqrt5}{2}$ olur. Oranlar pozitiftir, bu yüzden limitleri yalnızca birinci kök olabilir.

::: definition def:rcs-golden (Altın oran)
Şu sayıya **altın oran** denir:
$$ \phi = \frac{1 + \sqrt5}{2} \approx 1.6180339887. $$
Bu sayı, $x^2 = x + 1$ denkleminin pozitif köküdür. Öbür kök için $\psi = \frac{1 - \sqrt5}{2} \approx -0.6180339887$ yazarız.
:::

İki kökün toplamı $\phi + \psi = 1$, çarpımı $\phi\psi = -1$'dir. Buradan $\psi = -\frac{1}{\phi}$ ve $\phi - 1 = \frac{1}{\phi}$ bulunur. Ondalık gösterimle $\frac{1}{\phi} \approx 0.618$ ve $\phi^2 = \phi + 1 \approx 2.618$ olur: bu üç sayının noktadan sonraki rakamları aynıdır.

Kenarları $\phi : 1$ oranında olan bir dikdörtgene altın dikdörtgen denir. Ondan bir kare keserseniz kalan dikdörtgenin kenarları $1$ ve $\phi - 1 = \frac1\phi$ olur. Bu dikdörtgenin oranı yine $\phi : 1$'dir. @fig:rcs-rectangle kesimleri gösteriyor. @fig:rcs-squares içindeki karelerden oluşan dikdörtgenler altın dikdörtgenlere yakındır: $\frac{13}{8} = 1.625$.

::: figure fig:rcs-rectangle {fig=s20-rcs-rectangle width=0.5}
Kenarları $\phi$ ve 1 olan bir altın dikdörtgen. Ondan kenarı 1 olan bir kare kesin. Kalan dikdörtgen yine altındır, bu yüzden tekrar tekrar kesebiliriz.
:::

Bu ad, sayının kendisinden çok daha yenidir. Öklid, *Elemanlar*'ın VI. kitabında bir doğru parçasını “uç ve orta oran”la böldü: bütünün uzun parçaya oranı, uzun parçanın kısa parçaya oranına eşittir. Bu oran $\phi$'dir. Kepler 1609 tarihli bir mektubunda ardışık Fibonacci sayılarının oranlarının bu orana yaklaştığını yazdı. “Altın kesit” terimi basılı olarak 1835'te, Martin Ohm'un bir kitabında görülür [@oconnor2001gr].

## Binet formülü

$\phi$ ve $\psi$ sayılarının kuvvetleri Fibonacci kuralına uyar. $\phi^2 = \phi + 1$ eşitliğini $\phi^n$ ile çarpın, $\phi^{n+2} = \phi^{n+1} + \phi^n$ bulunur. Aynısı $\psi$ için de geçerlidir. Bu, Fibonacci sayıları için açık bir formül verir.

::: theorem thm:rcs-binet (Binet formülü)
Her $n \ge 1$ için şu eşitlik geçerlidir:
$$ F_n = \frac{\phi^n - \psi^n}{\sqrt5}. $$
:::

::: proof
$G_n = \frac{\phi^n - \psi^n}{\sqrt5}$ olsun. O zaman $G_1 = \frac{\phi - \psi}{\sqrt5} = \frac{\sqrt5}{\sqrt5} = 1$ olur. Ayrıca $\phi^2 - \psi^2 = (\phi - \psi)(\phi + \psi) = \sqrt5 \cdot 1$, yani $G_2 = 1$ olur. Ayrıca şu eşitlik geçerlidir:
$$ G_{n+1} + G_n = \frac{(\phi^{n+1} + \phi^n) - (\psi^{n+1} + \psi^n)}{\sqrt5} = \frac{\phi^{n+2} - \psi^{n+2}}{\sqrt5} = G_{n+2}. $$
Demek ki $(G_n)$ dizisinin ilk terimleri 1 ve 1'dir ve Fibonacci kuralına uyar. @prop:rcs-two-start uyarınca her $n$ için $G_n = F_n$ olur. Bölüm 8 bu akıl yürütmeyi bir tümevarımla ispat olarak yazar.
:::

Formül şaşırtıcıdır: $\sqrt5$'li terimler sadeleşir ve her $G_n$ bir doğal sayıdır. Jacques Binet formülü 1843'te, doğrusal fark denklemleri üzerine bir makalede yayımladı [@binet1843]. Abraham de Moivre onu daha önce, 1718'de biliyordu [@oconnor2015bi].

$|\psi| < 1$ olduğundan $\psi^n$ kuvvetleri hızla küçülür: her $n \ge 1$ için $|\psi^n| / \sqrt5 < \frac12$. Bu yüzden $F_n$, $\frac{\phi^n}{\sqrt5}$ sayısına en yakın doğal sayıdır. @fig:rcs-binet ne kadar yakın olduğunu gösteriyor.

::: figure fig:rcs-binet {fig=s20-rcs-binet width=0.75}
$n = 1$ ile $10$ arasında $F_n$ Fibonacci sayıları eksen üzerinde kareler olarak, $\frac{\phi^n}{\sqrt5}$ sayıları ise karelerin yukarısında ya da aşağısında $\frac{\phi^n}{\sqrt5} - F_n$ yüksekliğinde noktalar olarak gösterilmiştir. Bu uzaklıklar her adımda işaret değiştirir ve küçülür.
:::

::: example ex:rcs-f30 (Bir kuvvetten bir Fibonacci sayısı)
Hesap makinesinde $\phi^{30} / \sqrt5 \approx 832\,040.0000002$ çıkar. En yakın doğal sayı $F_{30} = 832\,040$'tır. Fibonacci kuralı aynı sayıyı 28 toplamadan sonra verir.
:::

Binet formülü, oranların neden $\phi$'ye yaklaştığını de söyler. @exr:rcs-gap, $F_{n+1} - \phi F_n = \psi^n$ olduğunu gösterir. $F_n$'ye bölün:
$$ \frac{F_{n+1}}{F_n} - \phi = \frac{\psi^n}{F_n}. $$
$\psi^n$ kuvvetleri küçülür, $F_n$ sayıları büyür, bu yüzden $\phi$'ye olan uzaklık küçülür. $\psi^n$ her adımda işaret değiştirir. Bu yüzden oranlar, @fig:rcs-ratios içinde olduğu gibi, sırayla $\phi$'den büyük ve küçük olur.

::: pitfall pit:rcs-rounding (Altın oranı çok erken yuvarlamayın)
$\phi \approx 1.618$ ile $\phi^{30} / \sqrt5$ değeri yaklaşık $831\,516$ olur ve en yakın doğal sayı $F_{30}$ değildir. Yuvarlama, $\phi$ sayısını yaklaşık $\%0.002$ oranında değiştirir. $\phi^{30}$ kuvvetinde $\phi$ çarpanı 30 kez bulunur, bu yüzden değişimin oranı yaklaşık 30 katına, $\%0.06$'ya çıkar ve burada bu yaklaşık 500 eder. $F_{30}$ sayısını formülle bulmak için $\phi$ sayısını noktadan sonra en az 8 rakamla kullanın.
:::

::: check chk:rcs-golden
1. $F_{13} / F_{12}$ oranını dört ondalık basamakla hesaplayın. Bu oran $\phi$'den büyük mü, küçük mü?
2. $\frac{1 + \sqrt5}{2}$ sayısının karesini alarak $\phi^2 = \phi + 1$ olduğunu gösterin.
3. $\phi^2 = \phi + 1$ eşitliğini kullanarak $\phi^3$ ve $\phi^4$ sayılarını $a\phi + b$ biçiminde yazın.
4. Binet formülünü ve bir hesap makinesini kullanarak $F_{20}$ sayısını hesaplayın.
:::
