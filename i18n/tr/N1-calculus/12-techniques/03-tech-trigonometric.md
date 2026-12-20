---
title: Trigonometrik integraller ve değişken değiştirmeler
source: content/N1-calculus/12-techniques/03-tech-trigonometric.md
source_hash: "70a1a2a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım boyunca Bölüm 16'daki sinüsü, kosinüsü ve $\pi$ sayısını kullanırız. Oradan dört bilgiye ihtiyacımız var: $\sin' = \cos$ ve $\cos' = -\sin$ (@thm:sin-cos-derivatives), $\sin^2 x + \cos^2 x = 1$ (@prop:sin-sq-add-cos-sq), toplam formülleri @eq:elem-addition ve $\sin 0 = 0$, $\sin(\pi/2) = 1$, $\cos(\pi/2) = 0$, $\sin \pi = 0$, $\cos \pi = -1$ değerleri (@prop:elem-periodic).

## Sinüs ve kosinüsün kuvvetleri

$y = x$ alınan toplam formülleri $\cos 2x = \cos^2 x - \sin^2 x$ ve $\sin 2x = 2 \sin x \cos x$ eşitliklerini verir. $\sin^2 x + \cos^2 x = 1$ ile birlikte birincisi şunu verir:
$$ \sin^2 x = \frac{1 - \cos 2x}{2} , \qquad \cos^2 x = \frac{1 + \cos 2x}{2} . $$ {#eq:tech-half-angle}
Bu formüller çift kuvveti düşürür. Tek kuvvette ise değişken değiştirmede kullanılacak bir çarpan arta kalır.

::: example ex:tech-sine-powers (Sinüsün kuvvetleri)
1. @eq:tech-half-angle ile $\int_0^\pi \sin^2 x \, dx = \Big[ \frac x2 - \frac{\sin 2x}{4} \Big]_0^\pi = \frac\pi2$ bulunur. Aynı biçimde $\int_0^\pi \cos^2 x \, dx = \frac\pi2$ olur. İkisinin toplamı $\int_0^\pi 1 \, dx = \pi$ eder, olması gerektiği gibi.
2. Tek kuvvet için $\sin^3 x = (1 - \cos^2 x) \sin x$ yazın. @sec:tech-table içindeki 3. kural $g = \cos$ ile $-\cos x + \frac13 \cos^3 x$ ters türevini verir. Böylece $\int_0^\pi \sin^3 x \, dx = \big( 1 - \tfrac13 \big) - \big( -1 + \tfrac13 \big) = \frac43$ olur.
3. $\sin^2 x \cos^3 x = \sin^2 x (1 - \sin^2 x) \cos x$ için $g = \sin$ alın: ters türev $\frac13 \sin^3 x - \frac15 \sin^5 x$ olur ve $\int_0^{\pi/2} \sin^2 x \cos^3 x \, dx = \frac13 - \frac15 = \frac{2}{15}$ bulunur.
:::

$\sin(mx) \cos(nx)$, $\sin(mx) \sin(nx)$ ve $\cos(mx) \cos(nx)$ çarpımları toplam formülleriyle toplamlara dönüşür. Örneğin $2 \sin(mx) \sin(nx) = \cos((m - n)x) - \cos((m + n)x)$ olur. $m, n \ge 1$ tam sayıları için bu şunu verir:
$$ \int_0^{2\pi} \sin(mx) \sin(nx) \, dx = \begin{cases} 0 & m \ne n , \\ \pi & m = n , \end{cases} $$ {#eq:tech-orthogonality}
çünkü $k \ne 0$ olan her tam sayı için $\int_0^{2\pi} \cos(kx) \, dx = \big[ \sin(kx)/k \big]_0^{2\pi} = 0$ olur. Bu bilgi, sonraki bir cildin inceleyeceği Fourier serilerinin başlangıcıdır.

## İki kez kısmi integrasyon

Bölüm 11, $e^x \sin x$ integralini vaat etmişti. $f = \sin$ ve $g' = \exp$ ile kısmi integrasyon, kosinüslü bir integral verir. İkinci bir kısmi integrasyon, başladığımız integrali geri getirir ve onu çözeriz.

::: example ex:tech-exp-sine (Üstel fonksiyon çarpı sinüsün integrali)
$I = \int_0^\pi e^x \sin x \, dx$ ve $J = \int_0^\pi e^x \cos x \, dx$ olsun. $g = \exp$ alarak (@thm:exp-derivative) @thm:integration-by-parts ile şunu elde ederiz:
$$ I = \big[ e^x \sin x \big]_0^\pi - \int_0^\pi e^x \cos x \, dx = 0 - J , \qquad J = \big[ e^x \cos x \big]_0^\pi + \int_0^\pi e^x \sin x \, dx = -e^\pi - 1 + I . $$
Böylece $I = -J = e^\pi + 1 - I$ olur ve şu sonuca ulaşırız:
$$ \int_0^\pi e^x \sin x \, dx = \frac{e^\pi + 1}{2} \approx 12.0703 . $$
Aynı adımlar $[0, x]$ üzerinde uygulanırsa $\frac12 e^x (\sin x - \cos x)$ ters türevi bulunur. Çarpım kuralıyla kontrol edin: türevi $\frac12 e^x (\sin x - \cos x) + \frac12 e^x (\cos x + \sin x) = e^x \sin x$ olur.
:::

## x = sin θ değişken değiştirmesi

Yarıçapı 1 olan bir dairenin alanı $\pi$'dir. İntegral diliyle bunun dörtte birinin alanı $\int_0^1 \sqrt{1 - x^2} \, dx$ olur ve bunun $\pi/4$ olması gerekir. İntegrandın tablodaki hiçbir ters türevi yoktur. $x = \sin \theta$ değişken değiştirmesi karekökü ortadan kaldırır, çünkü $1 - \sin^2 \theta = \cos^2 \theta$ olur. @fig:tech-trig-substitution bunun arkasındaki üçgeni gösterir.

::: figure fig:tech-trig-substitution {fig=n1-trig-substitution width=1}
(a) Birim çember üzerindeki $(\cos \theta, \sin \theta)$ noktası, $\theta = 0.7$ için. Hipotenüsü 1 olan dik üçgende $\theta$'nın karşısındaki kenar $x = \sin \theta \approx 0.644$, öbür kenar $\sqrt{1 - x^2} = \cos \theta \approx 0.765$ olur. (b) Dörtte bir daire, $[0, 1]$ üzerinde $\sqrt{1 - x^2}$ eğrisinin altındaki bölge olarak. Alanı $\int_0^1 \sqrt{1 - x^2} \, dx = \pi/4 \approx 0.785$ olur.
:::

::: example ex:tech-quarter-disk (Dörtte bir dairenin alanı)
@thm:substitution sonucunu $[0, \pi/2]$ üzerinde $g(\theta) = \sin \theta$ ve $[0, 1]$ üzerinde $f(x) = \sqrt{1 - x^2}$ ile uygulayın. $g$ fonksiyonunun türevi sürekli olan $\cos$ fonksiyonudur, $[0, \pi/2]$ aralığını $[0, 1]$ içine gönderir ve $g(0) = 0$, $g(\pi/2) = 1$ olur. $[0, \pi/2]$ üzerinde kosinüs negatif değildir (@prop:elem-periodic), dolayısıyla $\sqrt{1 - \sin^2 \theta} = \cos \theta$ olur. Böylece şunu buluruz:
$$ \int_0^1 \sqrt{1 - x^2} \, dx = \int_0^{\pi/2} \sqrt{1 - \sin^2 \theta} \, \cos \theta \, d\theta = \int_0^{\pi/2} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/2} = \frac\pi4 . $$
@cor:ftc-linear-substitution ile, yarıçapı $r$ olan dairenin alanı $4 \int_0^r \sqrt{r^2 - x^2} \, dx = 4 r^2 \int_0^1 \sqrt{1 - u^2} \, du = \pi r^2$ olur. Demek ki Bölüm 16'da kosinüs serisiyle tanımlanan $\pi$ sayısı, okul geometrisindeki sayıdır.
:::

Başka karekökler başka değişken değiştirmeler ister. $1 + x^2$ için $x = \tan \theta$ alın, çünkü @eq:elem-tan-derivative ile $1 + \tan^2 \theta = 1/\cos^2 \theta$ olur. $x^2 - 1$ için Bölüm 16'daki hiperbolik fonksiyonlarla $x = \cosh t$ alın, çünkü $\cosh^2 t - 1 = \sinh^2 t$ olur (@prop:elem-hyperbolic).

::: example ex:tech-tan-substitution (x = tan θ değişken değiştirmesi)
$[0, \pi/4]$ üzerinde $g(\theta) = \tan \theta$ alın; $g(0) = 0$, $g(\pi/4) = 1$ ve $g'(\theta) = 1/\cos^2 \theta$ olur. $f(x) = 1/(1 + x^2)^2$ için $f(\tan \theta) \, g'(\theta) = \cos^4 \theta / \cos^2 \theta = \cos^2 \theta$ elde ederiz. Böylece şunu buluruz:
$$ \int_0^1 \frac{dx}{(1 + x^2)^2} = \int_0^{\pi/4} \cos^2 \theta \, d\theta = \Big[ \frac\theta2 + \frac{\sin 2\theta}{4} \Big]_0^{\pi/4} = \frac\pi8 + \frac14 \approx 0.6427 . $$
@exr:tech-quadratic-recursion aynı değeri kısmi integrasyonla bulur.
:::

::: pitfall pit:tech-square-root-sign
$\sqrt{\cos^2 \theta} = \cos \theta$ eşitliği yalnızca $\cos \theta \ge 0$ olan yerlerde geçerlidir. Genel olarak $\sqrt{\cos^2 \theta} = \lvert \cos \theta \rvert$ olur. $[0, \pi]$ üzerinde $x = \sin \theta$ ile, $\sqrt{1 - \sin^2 \theta} \cos \theta$ fonksiyonu $[0, \pi/2]$ üzerinde $\cos^2 \theta$'ya, $[\pi/2, \pi]$ üzerinde $-\cos^2 \theta$'ya eşittir. $[0, \pi]$ üzerindeki integrali 0'dır ve bu, $\int_{\sin 0}^{\sin \pi} \sqrt{1 - x^2} \, dx = \int_0^0 = 0$ ile uyuşur. Bütün aralıkta $\cos^2 \theta$ yazarsanız $\pi/2$ bulursunuz ve bu yanlıştır.
:::

::: check chk:tech-trigonometric
1. $\int_0^{\pi/2} \cos^2 x \, dx$ ve $\int_0^{\pi/2} \sin x \cos x \, dx$ integrallerini hesaplayın.
2. $\int_0^{\pi} \sin(2x) \sin(3x) \, dx$ integralini hesaplayın.
3. $\int_0^{1/2} \frac{dx}{\sqrt{1 - x^2}}$ integralini $x = \sin \theta$ ile hesaplayın ve tablodaki $\arcsin$ satırıyla karşılaştırın.
:::
