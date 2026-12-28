---
title: "Küçük açılar"
source: content/S19-trigonometry/06-radians/04-rad-small.md
source_hash: "cfeb104a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:rad-opening içindeki sarkaç için $\frac{\pi}{9} \approx 0.349$ açısı ile onun sinüsü $\sin\frac{\pi}{9} \approx 0.342$ birbirine yakındır. Daha küçük açılar için bu değerler daha da yakındır. Bu kısımda, pozitif bir açının sinüsünün radyan cinsinden açıdan küçük olduğunu ispatlayacağız ve $\sin x \approx x$ yaklaşımının ne kadar iyi olduğunu göreceğiz.

## Üç alan

::: theorem thm:rad-squeeze (Sinüs, açı ve tanjant)
$0 < x < \frac{\pi}{2}$ olan her $x$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$ \sin x < x < \tan x . $$
:::

::: proof
$A = (1, 0)$ ve $P = P(x) = (\cos x, \sin x)$ olsun. $P$ noktası birinci bölgededir. $OP$ ışını $x = 1$ doğrusunu $T$ noktasında keser. $P$'nin koordinatlarını $\frac{1}{\cos x}$ ile çarparsak $T = (1, \tan x)$ buluruz. @fig:rad-squeeze içindeki üç şekle bakın.

$OAP$ üçgeninin tabanı $OA = 1$ ve yüksekliği $\sin x$'tir, bu yüzden alanı $\frac12\sin x$ olur. Birim çemberin $OAP$ daire diliminin alanı @prop:rad-arc-sector önermesine göre $\frac12 \cdot 1^2 \cdot x = \frac12 x$'tir. $OAT$ üçgeninin tabanı 1 ve yüksekliği $\tan x$'tir, bu yüzden alanı $\frac12\tan x$ olur.

$OAP$ üçgeni daire diliminin içinde, daire dilimi de $OAT$ üçgeninin içinde kalır. Her şekil, bir sonrakinden alanı pozitif olan bir parça kadar küçüktür. Öyleyse $\frac12\sin x < \frac12 x < \frac12\tan x$ olur. 2 ile çarpın.
:::

::: figure fig:rad-squeeze {fig=s19-rad-squeeze width=1}
(a) Alanı $\frac12\sin x$ olan $OAP$ üçgeni. (b) Alanı $\frac12 x$ olan $OAP$ daire dilimi. (c) Alanı $\frac12\tan x$ olan $OAT$ üçgeni. Her şekil bir sonrakinin içinde kalır.
:::

İspat, daire diliminin $\frac12 x$ alanını kullandığı için açının radyan cinsinden olmasını gerektirir. Derece cinsinden eşitsizliğin sağ tarafı yanlıştır: $\tan 30^\circ \approx 0.577$ değeri 30'dan büyük değil, çok küçüktür.

::: corollary cor:rad-sin-bound (Sinüs en çok açı kadardır)
Her $x$ gerçek sayısı için $|\sin x| \le |x|$ olur ve eşitlik yalnızca $x = 0$ için sağlanır.
:::

::: proof
$x = 0$ için iki taraf da 0'dır. $0 < x < \frac{\pi}{2}$ için @thm:rad-squeeze teoremini kullanın. $x \ge \frac{\pi}{2}$ için $|\sin x| \le 1 < \frac{\pi}{2} \le x$ olur. $x < 0$ için @prop:rad-symmetry önermesine göre $|\sin x| = |\sin(-x)|$ olur ve $-x > 0$'dır.
:::

Kosinüs için de aynı türden bir sınır vardır. $0 < x < \pi$ olsun. Birim çemberin $AP$ kirişi, $O$ noktasındaki açısı $x$ olan $OAP$ ikizkenar üçgeninin tabanıdır. Bu açının açıortayı $AP$'ye diktir ve onu ortalar. Her yarı, hipotenüsü 1 olan bir dik üçgende $\frac{x}{2}$ açısının karşısındaki kenardır. Öyleyse $AP = 2\sin\frac{x}{2}$ olur ve bu değer @thm:rad-squeeze teoremine göre $x$'ten küçüktür. Uzaklık formülü (@eq:pyt-distance) $AP^2 = (\cos x - 1)^2 + \sin^2 x = 2 - 2\cos x$ verir, çünkü birim çemberin $P$ noktası için $\cos^2 x + \sin^2 x = 1$'dir. Öyleyse $2 - 2\cos x < x^2$ olur.

::: proposition prop:rad-cos-bound (Kosinüs için bir sınır)
$x \ne 0$ olan her $x$ gerçek sayısı için şu eşitsizlik geçerlidir:
$$ 1 - \frac{x^2}{2} < \cos x \le 1 . $$
:::

::: proof
Sağdaki eşitsizlik doğrudur, çünkü $\cos x$ birim çemberin bir noktasının koordinatıdır. $0 < x < \pi$ için soldaki eşitsizlik yukarıda bulduğumuz $2 - 2\cos x < x^2$ sonucudur. $x \ge \pi$ için $1 - \frac{x^2}{2} \le 1 - \frac{\pi^2}{2} < -1 \le \cos x$ olur. $x < 0$ için $\cos(-x) = \cos x$ eşitliğini kullanın.
:::

## Küçük açı yaklaşımı

@thm:rad-squeeze teoremi $x$'i $\sin x$ ile $\tan x$ arasına yerleştirir. @fig:rad-small içindeki resim üç grafiği 0'ın yakınında gösterir. Tablo bu değerlerin ne kadar yakın olduğunu gösterir.

| $x$ | $\sin x$ | $\tan x$ | $\cos x$ | $1 - \frac{x^2}{2}$ |
| --- | --- | --- | --- | --- |
| 0.5 | 0.479426 | 0.546302 | 0.877583 | 0.875000 |
| 0.2 | 0.198669 | 0.202710 | 0.980067 | 0.980000 |
| 0.1 | 0.099833 | 0.100335 | 0.995004 | 0.995000 |
| 0.05 | 0.049979 | 0.050042 | 0.998750 | 0.998750 |
| 0.01 | 0.010000 | 0.010000 | 0.999950 | 0.999950 |

::: figure fig:rad-small {fig=s19-rad-small width=0.45}
$0 \le x \le 1.2$ için $\sin x$, $x$ ve $\tan x$ grafikleri. $y = x$ doğrusu iki eğrinin arasında kalır ve 0'ın yakınında üç grafik neredeyse üst üste biner.
:::

Radyan cinsinden küçük bir $x$ açısı için **küçük açı yaklaşımı**nı kullanabiliriz:
$$ \sin x \approx x, \qquad \tan x \approx x, \qquad \cos x \approx 1 - \frac{x^2}{2} . $$
$x = 0.1$ için $\sin x \approx x$ yaklaşımının hatası $x$'in $\%0.2$'sinden azdır. $x = 0.01$ için bu hata $\%0.002$'den azdır. Tablo, $x - \sin x$ hatasının $\frac{x^3}{6}$ değerine yakın olduğunu düşündürür. Bu doğrudur ve N1 bunu ispatlar.

::: example ex:rad-moon (Ay'ın büyüklüğü)
Ay'ın çapı 3474 km, Dünya'ya uzaklığı yaklaşık 384 400 km'dir. Dünya'dan bakınca çap, yarıçapı 384 400 km olan bir çemberin neredeyse bir yayıdır. Öyleyse Ay, $\theta \approx \frac{3474}{384\,400} \approx 0.00904$ radyanlık bir açı altında görünür. Bu yaklaşık $0.52^\circ$ eder. Güneş de hemen hemen aynı açı altında görünür. Bu yüzden Ay, bir tutulmada Güneş'i örtebilir.
:::

::: example ex:rad-thumb (Başparmağın genişliği)
Bir başparmak yaklaşık 2 cm genişliğindedir. Kol uzunluğunda, gözden yaklaşık 60 cm uzaklıkta, $\frac{2}{60} = \frac{1}{30}$ radyanlık, yani yaklaşık $1.9^\circ$'lik bir açı altında görünür. 2 km uzaktaki bir binanın aynı açı altında göründüğünü varsayın. Binanın $w$ genişliği $\frac{w}{2000} \approx \frac{1}{30}$ koşulunu sağlar, bu yüzden $w \approx 67$ m olur.
:::

Bu örnekler radyanın neden doğal birim olduğunu gösterir. Radyan cinsinden, küçük $x$ için $\frac{\sin x}{x}$ değeri 1'e yakındır. Derece cinsinden $\sin 1^\circ \approx 0.017452$ değeri $\frac{\pi}{180} \approx 0.017453$ değerine yakındır ama 1'e yakın değildir. N1'de bu özellik, $y = \sin x$ grafiğinin orijindeki eğiminin 1 olduğunu söyleyen önermeye dönüşür, ama yalnızca $x$ radyan cinsindeyse.

::: pitfall pit:rad-small-large (Büyük açılar için yaklaşım)
$\sin x \approx x$ kuralı yalnızca radyan cinsinden küçük açılar için geçerlidir. $x = 1$ için kural 1 verir ama $\sin 1 \approx 0.841$'dir ve hata yaklaşık $\%16$'dır. $x = 3$ için kural 3 verir, oysa sinüs bu değeri hiçbir zaman almaz.
:::

::: check chk:rad-small
1. Küçük açı yaklaşımını kullanarak $\sin 0.02$, $\tan 0.03$ ve $\cos 0.1$ değerlerini tahmin edin. Hesap makinesiyle kontrol edin.
2. Bir kule 1 km uzaktadır ve tepesi yatay doğrunun $2^\circ$ yukarısında görülür. $\tan x \approx x$ yaklaşımıyla yüksekliğini tahmin edin.
3. @cor:rad-sin-bound sonucunu kullanarak $x = 1$, $x = 2$ ve $x = 10$ için $\sin x < x$ olduğunu gösterin ve hesap makinesiyle kontrol edin.
:::
