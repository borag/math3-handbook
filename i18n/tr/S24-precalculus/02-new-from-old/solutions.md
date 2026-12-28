---
title: Çözümler
source: content/S24-precalculus/02-new-from-old/solutions.md
source_hash: "c62fedd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:nfo-sums-products
1. Kök için $x \ge -2$ gerekir, kesir için $x \neq 0$ gerekir. Tanım kümesi $x \ge -2$ ve $x \neq 0$ olan sayılardır.
2. $-1 \le \cos x \le 1$ olduğu için grafik $y = 2x - 1$ ile $y = 2x + 1$ doğrularının arasında kalır. Üst doğruya $\cos x = 1$ olduğu yerde, yani $x = 2k\pi$ noktalarında, alt doğruya $\cos x = -1$ olduğu yerde, yani $x = (2k + 1)\pi$ noktalarında değer; burada $k$ tam sayıdır.
3. $x^3$ tek, $\cos x$ çift fonksiyondur. Bu yüzden @prop:nfo-parity gereğince $x^3 \cos x$ tektir. $x + \cos x$ toplamı ne tektir ne çifttir: 0'daki değeri $1 \neq 0$ olduğu için tek değildir, 1 ve $-1$'deki değerleri yaklaşık $1.54$ ve $-0.46$ olduğu için çift değildir.
4. Her $x$ için $e^x > 0$ olduğundan $(x - 2) e^x$ ifadesinin işareti $x - 2$ ile aynıdır. $x > 2$ için pozitiftir.
:::

::: answer chk:nfo-quotients
1. Paydadaki $x^2 - 9 = (x - 3)(x + 3)$ ifadesi $\pm 3$'te 0 olur, bu yüzden tanım kümesi $x \neq \pm 3$ olan sayılardır. $x \neq -3$ için bölüm $\frac{1}{x - 3}$ olur. Grafikte $(-3, -\frac{1}{6})$ noktasında bir boşluk ve $x = 3$ düşey asimptotu vardır.
2. Sıfırlar 0 ve 3'tür, payda $-1$'de 0 olur. Bir işaret tablosu şunu verir: $x < -1$ için negatif, $-1 < x < 0$ için pozitif, $0 < x < 3$ için negatif, $x > 3$ için pozitif. Yani bölüm $x < -1$ ve $0 < x < 3$ için negatiftir.
3. Değerler yaklaşık $0.49958$ ve $0.4999958$'dir. Bölüm $\frac{1}{2}$'ye yaklaşıyor gibi görünür. Nedenini @exr:nfo-cos-ratio alıştırması açıklar.
4. $\frac{\sin (-x)}{-x} = \frac{-\sin x}{-x} = \frac{\sin x}{x}$. Bu, iki tek fonksiyonun bölümüdür.
:::

::: answer chk:nfo-compositions
1. $\sqrt{\cos x}$: önce kosinüs, sonra karekök. $e^{\sin x}$: önce sinüs, sonra $e$ üssü. İkincisi her $x$ için tanımlıdır, birincisi yalnızca $\cos x \ge 0$ olan yerlerde.
2. $f(g(x)) = 2x^2 + 1$ ve $g(f(x)) = (2x + 1)^2 = 4x^2 + 4x + 1$. Bunlar $2x^2 + 4x = 0$ olduğunda, yani $x = 0$ ve $x = -2$'de eşittir.
3. $x \ge 0$ üzerinde iç fonksiyon $-x^2$ azalır, $e^u$ ise artar. @prop:nfo-monotone gereğince $e^{-x^2}$ azalır.
4. $1 - e^x > 0$ demek $e^x < 1$ demektir, yani $x < 0$.
:::

::: answer chk:nfo-transformations
1. Burada $a = 3$, $b = 1$, $c = -1$ ve $d = -4$. 1 birim sola öteleyin, düşey olarak 3 katına uzatın ve 4 birim aşağı öteleyin. Tepe noktası $(0, 0)$, $(-1, -4)$ noktasına gider.
2. $-\cos (2x + \pi) + 3 = -\cos \left(2\left(x + \frac{\pi}{2}\right)\right) + 3$ yazın. Genlik 1, periyot $\pi$, öteleme sola $\frac{\pi}{2}$ ve orta çizgi $y = 3$'tür. Aslında $\cos (2x + \pi) = -\cos 2x$ olduğu için fonksiyon $\cos 2x + 3$'tür.
3. $|x^2 - 4|$, parabolün $-2$ ile 2 arasındaki yayını yukarı yansıtır. Bu yüzden $(\pm 2, 0)$ noktalarında köşeleri vardır ve 0'daki değeri 4'tür. $|x|^2 - 4 = x^2 - 4$, çünkü $|x|^2 = x^2$.
4. $2e^{3x - 6} = 2e^{3(x - 2)}$, yani $a = 2$, $b = 3$, $c = 2$ ve $d = 0$. @prop:nfo-move gereğince $(1, e)$ noktası $\left(2 + \frac{1}{3}, 2e\right) = \left(\frac{7}{3}, 2e\right)$ noktasına gider.
:::

::: answer chk:nfo-domain-hunt
1. Kök için $-3 \le x \le 3$, logaritma için $x > 0$ gerekir. Tanım kümesi $0 < x \le 3$'tür.
2. Kök paydada olduğu için pozitif olmalıdır: $x^2 - x - 6 = (x - 3)(x + 2) > 0$. Tanım kümesi $x < -2$ ya da $x > 3$'tür.
3. $\sin x > 0$ olması $0 < x < \pi$ ve $2\pi < x < 3\pi$ aralıklarında sağlanır. $0 < x < 4\pi$ içinde tanım kümesi bu iki aralıktır.
4. Hayır. Birincisi için $\frac{x}{x - 1} > 0$ gerekir, yani $x < 0$ ya da $x > 1$. İkincisi için $x > 0$ ve $x > 1$ gerekir, yani $x > 1$. $x > 1$ için aynıdırlar ama yalnızca birincisi $x < 0$ için tanımlıdır.
:::

## Alıştırmalar

::: solution exr:nfo-domain-sum
(a) $x \ge 1$ ve $x < 5$: tanım kümesi $1 \le x < 5$'tir. (b) $x \neq 0$ ve $x \ge -4$. (c) $x > 0$, çünkü $e^x$ her yerde tanımlıdır.
:::

::: solution exr:nfo-parity
(a) Tek: çift fonksiyon çarpı tek fonksiyon. (b) Tek: iki tek fonksiyonun toplamı. (c) Çift: $x$ yerine $-x$ yazmak iki terimin yerini değiştirir. (d) Ne tek ne çift: $x \cos x$ tektir ama 1 bunu bozar, çünkü 1'deki değer yaklaşık $1.54$, $-1$'deki değer yaklaşık $0.46$'dır. (e) Çift: iki tek fonksiyonun bölümü.
:::

::: solution exr:nfo-cancel
$x^2 + x - 6 = (x + 3)(x - 2)$ olduğundan $x \neq 2$ için bölüm $x + 3$'tür. Grafik, $(2, 5)$ noktasında bir boşluğu olan $y = x + 3$ doğrusudur.
:::

::: solution exr:nfo-chains
(a) 3 ile çarpın ve 1 ekleyin, sonra beşinci kuvvetini alın. (b) Kosinüs, sonra $e$ üssü. (c) Karesini alın, 1 ekleyin, sonra logaritmasını alın. (d) 2 çıkarın, karekökünü alın, sonra çarpmaya göre tersini alın.
:::

::: solution exr:nfo-compose-pair
$f(g(x)) = \sqrt{x} + 3$ ve tanım kümesi $x \ge 0$'dır. $g(f(x)) = \sqrt{x + 3}$ ve tanım kümesi $x \ge -3$'tür.
:::

::: solution exr:nfo-shift-read
Burada $a = -2$, $b = 1$, $c = 1$ ve $d = 4$. $x$ eksenine göre yansıtın ve düşey olarak 2 katına uzatın, sonra 1 birim sağa ve 4 birim yukarı öteleyin. $(0, 0)$ noktası $(1, 4)$ noktasına, $(1, 1)$ noktası $(2, -2 + 4) = (2, 2)$ noktasına gider.
:::

::: solution exr:nfo-damped-cos
Zarf $y = \pm e^{-x}$'tir. Grafik üst zarfa $\cos 2x = 1$ olduğu yerde, yani $x = 0$, $\pi$ ve $2\pi$'de, alt zarfa $\cos 2x = -1$ olduğu yerde, yani $x = \frac{\pi}{2}$ ve $\frac{3\pi}{2}$'de değer. Sıfırları $x = \frac{\pi}{4} + \frac{k\pi}{2}$ noktalarındadır. Salınımlar her periyotta $e^{-\pi} \approx 0.043$ katına iner, bu yüzden ilk salınımdan sonra dalgayı görmek zordur.
:::

::: solution exr:nfo-sign-chart
$\frac{x^2 - 1}{x^2 - 4x} = \frac{(x - 1)(x + 1)}{x(x - 4)}$. Sıfırlar $\pm 1$'dir, düşey asimptotlar $x = 0$ ve $x = 4$'tür. Negatif çarpanları sayarak: $x < -1$ için pozitif, $-1 < x < 0$ için negatif, $0 < x < 1$ için pozitif, $1 < x < 4$ için negatif, $x > 4$ için pozitif.
:::

::: solution exr:nfo-hole-asymptote
$x \neq 1$ için $\frac{(x - 1)(x - 2)}{(x - 1)(x + 1)} = \frac{x - 2}{x + 1}$. $x = 1$'de sadeleşmiş bölüm $-\frac{1}{2}$'dir, bu yüzden $(1, -\frac{1}{2})$ noktasında bir boşluk vardır. $x = -1$'de pay $-3 \neq 0$'dır, bu yüzden $x = -1$ bir düşey asimptottur.
:::

::: solution exr:nfo-tan-ratio
$0 < x < \frac{\pi}{2}$ olsun. O zaman $\cos x > 0$ ve @thm:nfo-sinc gereğince $\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x} > \cos x \cdot \frac{1}{\cos x} = 1$. Fonksiyon çift olduğu için aynısı $-\frac{\pi}{2} < x < 0$ için de geçerlidir. Tablo $1.0926$, $1.00335$ ve $1.0000333$ değerlerini verir. $x$, 0'a yaklaştıkça $\frac{\sin x}{x}$ ve $\cos x$ ikisi de 1'e yaklaşır, bu yüzden $\frac{\tan x}{x}$ da 1'e yaklaşır.
:::

::: solution exr:nfo-domain-hard
(a) Kök için $-2 \le x \le 2$, logaritma için $x > -1$ gerekir, payda için $\ln (x + 1) \neq 0$, yani $x \neq 0$ gerekir. Tanım kümesi $-1 < x \le 2$ ve $x \neq 0$'dır. (b) $e^x > 2$ demek $x > \ln 2$ demektir. (c) Her $x$ için $x - \lfloor x \rfloor \ge 0$ olduğundan tanım kümesi bütün doğrudur.
:::

::: solution exr:nfo-riders
Tavan 500 bin oyuncudur. Yarısına, üs 0 olduğunda, yani $t = 20$'de ulaşılır. Çıkış gününde $N(0) = \frac{500}{1 + e^{6}} \approx \frac{500}{404.4} \approx 1.24$, yani yaklaşık 1240 oyuncu vardır.
:::

::: solution exr:nfo-abs-sin
$|\sin x|$, eksenin üstünde eşit yaylardan oluşan bir dizidir ve $\pi$ periyotludur. $\sin |x|$, $x \ge 0$ için $\sin x$'tir, $x < 0$ için onun $y$ eksenine göre simetriğidir. $x = 0$'da bir köşesi vardır ve başka hiçbir yerde yoktur, bu yüzden periyodik değildir: periyodik bir grafiğin ötelenmişi köşeyi tekrarlardı.
:::

::: solution exr:nfo-compose-parity
$g$ çiftse $f(g(-x)) = f(g(x))$ olur. $f$ ve $g$ tekse $f(g(-x)) = f(-g(x)) = -f(g(x))$ olur. Bu yüzden $e^{-x^2}$ çifttir, çünkü $-x^2$ çifttir; $\sin (x^3)$ tektir, çünkü $\sin$ ve $x^3$ tektir.
:::

::: hint exr:nfo-wave-fit
Orta çizgi 1 ile 5'in tam ortasındadır ve genlik aradaki uzaklığın yarısıdır. Sinüs en üst değerine $\frac{\pi}{2}$'de ulaşır.
:::

::: solution exr:nfo-wave-fit
Genlik $a = \frac{5 - 1}{2} = 2$, orta çizgi $d = 3$'tür. $\frac{2\pi}{b} = 4$ periyodu $b = \frac{\pi}{2}$ verir. Sinüsün tepesi $b(x - c) = \frac{\pi}{2}$ noktasındadır ve bunun $x = 1$'de olmasını istiyoruz: $\frac{\pi}{2}(1 - c) = \frac{\pi}{2}$, yani $c = 0$. Bir cevap $y = 2 \sin \frac{\pi x}{2} + 3$'tür. Tam sayı $k$ için her $c = 4k$ de işe yarar.
:::

::: hint exr:nfo-cos-ratio
Bölümü $\frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$ olarak yazın.
:::

::: solution exr:nfo-cos-ratio
$\frac{1 - \cos x}{x^2} = \frac{2 \sin^2 (x/2)}{x^2} = \frac{1}{2} \left(\frac{\sin (x/2)}{x/2}\right)^2$. $x$, 0'a yaklaştıkça $\frac{x}{2}$ de yaklaşır. @thm:nfo-sinc gereğince $\frac{\sin (x/2)}{x/2}$ o zaman 1'e yaklaşır, bu yüzden bölüm $\frac{1}{2}$'ye yaklaşır.
:::

::: hint exr:nfo-two-roots
İki kök de $\sin x$ üzerinde bir koşul ister. Hangi sayılar ikisini birden sağlar?
:::

::: solution exr:nfo-two-roots
Birinci kök için $\sin x \ge 0$, ikinci kök için $\sin x \le 0$ gerekir. İkisi birden yalnızca $\sin x = 0$ olduğu yerde, yani tam sayı $k$ için $x = k\pi$'de sağlanır. Orada değer 0'dır. Yani grafik, aralarında hiçbir şey olmayan $(k\pi, 0)$ tek noktalarından oluşan bir dizidir.
:::

::: hint exr:nfo-x-plus-sin
$a > b$ ve $t = \frac{a - b}{2}$ alın. Her $t > 0$ için $|\sin t| < t$ olduğunu gösterin.
:::

::: solution exr:nfo-x-plus-sin
$a > b$ ve $t = \frac{a - b}{2} > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ (a + \sin a) - (b + \sin b) = 2t + 2 \cos \frac{a + b}{2} \sin t. $$
Önce $|\sin t| < t$: $0 < t < \frac{\pi}{2}$ için bu @thm:nfo-sinc teoreminden çıkar, $t \ge \frac{\pi}{2}$ için $|\sin t| \le 1 < \frac{\pi}{2} \le t$ olur. Böylece ikinci terimin mutlak değeri en çok $2|\sin t| < 2t$ olur ve fark pozitiftir. Yani $a > b$ olduğunda her zaman $a + \sin a > b + \sin b$ olur.
:::
