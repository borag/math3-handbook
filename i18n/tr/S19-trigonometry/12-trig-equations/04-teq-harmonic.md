---
title: Sinüs ve kosinüs içeren denklemler
source: content/S19-trigonometry/12-trig-equations/04-teq-harmonic.md
source_hash: "809fbe1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu denkleme bakalım:
$$ a\sin x + b\cos x = c $$
Bu denklem aynı açının sinüsünü ve kosinüsünü, ikisini de birinci kuvvetten içerir. Bu denklemi iki yolla çözeriz: Bölüm 9'daki $R\sin(x + \varphi)$ biçimiyle ve Bölüm 10'daki $t = \tan\frac{x}{2}$ yerine koymasıyla.

## Tek bir dalga

@thm:afm-harmonic gereğince $a\sin x + b\cos x = R\sin(x + \varphi)$ ve $R = \sqrt{a^2 + b^2}$ olur. Böylece denklem, $\sin(x + \varphi) = \frac{c}{R}$ temel denklemine dönüşür.

::: example ex:teq-harmonic ($\sin x + \sqrt3\cos x = 1$ denklemi)
Burada $R = \sqrt{1 + 3} = 2$, $\cos\varphi = \frac12$ ve $\sin\varphi = \frac{\sqrt3}{2}$ olur, bu yüzden $\varphi = \frac{\pi}{3}$. Denklem $2\sin\left(x + \frac{\pi}{3}\right) = 1$ olur, yani $\sin\left(x + \frac{\pi}{3}\right) = \frac12$. @thm:teq-sine gereğince şunu buluruz:
$$ x + \frac{\pi}{3} = \frac{\pi}{6} + 2k\pi \qquad \text{ya da} \qquad x + \frac{\pi}{3} = \frac{5\pi}{6} + 2k\pi . $$
Buradan $x = -\frac{\pi}{6} + 2k\pi$ ya da $x = \frac{\pi}{2} + 2k\pi$ bulunur. $[0, 2\pi)$ aralığında çözümler $\frac{\pi}{2}$ ve $\frac{11\pi}{6}$ olur. @fig:teq-harmonic içindeki resim bunu gösterir.
:::

::: figure fig:teq-harmonic {fig=s19-teq-harmonic width=0.85}
$y = \sin x + \sqrt3\cos x$ grafiği, yani $y = 2\sin\left(x + \frac{\pi}{3}\right)$ grafiği ve $y = 1$ doğrusu. $x = \frac{\pi}{2}$ ve $x = \frac{11\pi}{6}$ noktalarında kesişirler.
:::

$R\sin(x + \varphi)$ dalgası $-R$ ile $R$ arasındaki her değeri alır, başka değer almaz. Bu, denklemin ne zaman çözümü olduğunu hemen söyler.

::: proposition prop:teq-solvable (Denklemin çözümünün olduğu durum)
$a$ ve $b$ ikisi birden 0 olmayan sayılar olsun. $a\sin x + b\cos x = c$ denkleminin, ancak ve ancak $c^2 \le a^2 + b^2$ ise bir çözümü vardır.
:::

::: proof
@thm:afm-harmonic gereğince denklem, $R = \sqrt{a^2 + b^2}$ olmak üzere $\sin(x + \varphi) = \frac{c}{R}$ denklemidir. @thm:teq-sine gereğince bu denklemin, ancak ve ancak $-1 \le \frac{c}{R} \le 1$, yani $c^2 \le R^2$ ise bir çözümü vardır.
:::

Örneğin $3\sin x + 4\cos x = 6$ denkleminin çözümü yoktur, çünkü $36 > 9 + 16$. $3\sin x + 4\cos x$ ifadesinin en büyük değeri 5'tir.

## Yarım açı yerine koyması

@thm:dha-t gereğince $t = \tan\frac{x}{2}$ için $\sin x = \frac{2t}{1 + t^2}$ ve $\cos x = \frac{1 - t^2}{1 + t^2}$ olur. O zaman denklem, sinüs ve kosinüs içermeyen, $t$ cinsinden bir denkleme dönüşür.

::: example ex:teq-half-angle ($2\sin x - \cos x = 1$ denklemi)
$t = \tan\frac{x}{2}$ alıp $1 + t^2$ ile çarpın:
$$ 4t - (1 - t^2) = 1 + t^2 , $$
buradan $4t = 2$ ve $t = \frac12$ bulunur. Sonra $\frac{x}{2} = \arctan\frac12 + k\pi$ olur ve $x = 2\arctan\frac12 + 2k\pi \approx 0.9273 + 2k\pi$ elde edilir.

$x = \pi$ için $t$ tanımsızdır, bu yüzden $\pi$ sayısını ayrıca deneriz (@pit:dha-lost-pi): $2\sin\pi - \cos\pi = 0 + 1 = 1$. Demek ki $x = \pi + 2k\pi$ değerleri de çözümdür. Genel çözüm $x = 2\arctan\frac12 + 2k\pi$ ya da $x = \pi + 2k\pi$ olur.
:::

Bu örnekte $t$ cinsinden denklem birinci dereceden çıktı, çünkü $t^2$ terimleri sadeleşti. Bu terimler, ancak ve ancak $x = \pi$ bir çözüm ise sadeleşir. Genel olarak $t$ cinsinden denklem ikinci derecedendir ve 0, 1 ya da 2 kökü olur.

::: pitfall pit:teq-lost-pi ($t$'nin gözden kaçırdığı açıyı deneyin)
$t = \tan\frac{x}{2}$ yerine koyması, $x = \pi + 2k\pi$ biçimindeki bütün çözümleri kaybettirir. Yerine koymadan önce ya da sonra $x = \pi$ değerini denklemde deneyin.
:::

## Hangi yöntem?

$R\sin(x + \varphi)$ biçimi grafiğin şeklini ve çözümlerin sayısını gösterir. $\varphi$ açısı Bölüm 2'deki açılardan biri olduğunda iyi işler. Yerine koyma yöntemi bir $\varphi$ açısına ihtiyaç duymaz ve denklemi cebire çevirir. İki yöntem de aynı çözümleri verir. @ex:teq-half-angle içinde $2\arctan\frac12$, Bölüm 11'deki gibi, tanjantı $\frac43$ olan açıdır.

::: check chk:teq-harmonic
1. $\sin x - \cos x = 1$ denklemini $R\sin(x + \varphi)$ biçimiyle çözün.
2. $5\sin x + 12\cos x = c$ denkleminin çözümü olması için $c$ hangi sayılar olmalıdır?
3. $\sin x + \cos x = -1$ denklemini $t = \tan\frac{x}{2}$ ile çözün. $x = \pi$ değerini unutmayın.
:::
