---
title: İntegral nerede yaşar?
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/01-sdpt-opening.md
source_hash: "c680b12c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir tepe

Şöyle olsun:
$$ I_n = \int_{-1}^{1} (1 - t^2)^n \, dt , \qquad n = 1, 2, 3, \dots $$ {#eq:sdpt-peak}
İntegrand $t = 0$'da 1'dir ve başka her yerde daha küçüktür. Büyük bir $n$ için, $t = 0$ yakını dışında neredeyse 0'dır ve @fig:sdpt-peak bunu gösteriyor. Tepe ne kadar geniştir? Küçük $t$ için $(1 - t^2)^n \approx e^{-nt^2}$'dir, dolayısıyla $t$'nin ölçeği $\frac{1}{\sqrt n}$'dir. $t = \frac{s}{\sqrt n}$ koyarız:
$$ \sqrt n \, I_n = \int_{-\sqrt n}^{\sqrt n} \Big( 1 - \frac{s^2}{n} \Big)^n \, ds . $$
Sabit bir $s$ için integrand $e^{-s^2}$'ye yakınsar. $1 - u \le e^{-u}$ olduğundan en çok $e^{-s^2}$'dir. Baskın yakınsaklıkla (@thm:mct-dominated) ve @thm:gaussian-integral ile şunu buluruz:
$$ \sqrt n \, I_n \to \int_{-\infty}^{\infty} e^{-s^2} \, ds = \sqrt \pi , \qquad I_n \sim \sqrt{\frac{\pi}{n}} . $$ {#eq:sdpt-peak-limit}

| $n$ | $I_n$ | $\sqrt{\pi/n}$ | $I_n$'nin $\lvert t \rvert \le 2/\sqrt n$'den gelen kısmı |
| --- | --- | --- | --- |
| $10$ | $0.540520$ | $0.560499$ | $\%99.91$ |
| $100$ | $0.176584$ | $0.177245$ | $\%99.59$ |
| $1000$ | $0.0560289$ | $0.0560499$ | $\%99.54$ |

Son sütun $\operatorname{erf}(2) = 0.99532$'ye yakınsar (@def:gmfn-erf). Demek ki integral, maksimumun çevresinde, genişliği $\frac{1}{\sqrt n}$ mertebesinde olan bir bölgede yaşar. Bu bölgede üssün yerine onun ilk terimlerini koyarız, bölgenin dışında ise yalnızca bir sınır gerekir. Bütün bölümün düşüncesi budur.

## Üç tür üs

$\varphi(t) = -\ln(1 - t^2)$ ile $(1 - t^2)^n = e^{-n \varphi(t)}$ yazın. Bu bölümün integralleri, büyük bir $x$ gerçek sayısıyla $\int g \, e^{xf}$ biçimindedir. Üç durum vardır.

1. *Üs gerçektir:* gerçek bir $\varphi$ fonksiyonuyla $f = -\varphi$. İntegral, $\varphi$'nin minimumu yakınında yaşar. Bu, Laplace yöntemidir (@sec:sdpt-laplace).
2. *Üs sanaldır:* $f = i\varphi$. Şimdi her yerde $|e^{ix\varphi}| = 1$'dir ve hiçbir nokta ötekinden büyük değildir. Ama $\varphi$'nin hızlı değiştiği yerde dalganın pozitif ve negatif parçaları birbirini götürür. Kalan, $\varphi' = 0$ olan noktalardan ve uç noktalardan gelir (@sec:sdpt-stationary).
3. *Üs karmaşık ve holomorftur.* O zaman Cauchy teoremi yolu kaydırmamıza izin verir. İyi bir yol, problemi birinci duruma benzetir (@sec:sdpt-paths).

::: example ex:sdpt-shift (İyi bir yol ve kötü bir yol)
$x > 0$ ve $K(x) = \int_{-\infty}^{\infty} e^{x(-t^2/2 + it)} \, dt$ olsun. Gerçek doğru üzerinde integrandın modülü $e^{-xt^2/2}$'dir, dolayısıyla $t = 0$'da 1'dir. Ama $-\frac{t^2}2 + it = -\frac12 (t - i)^2 - \frac12$'dir. Yolu, gerçek $s$ ile $t = s + i$ doğrusuna kaydırırız. Dikdörtgenin gerçek kısımları $\pm R$ olan düşey kenarlarının her birinin katkısı en çok $e^{-xR^2/2 + x/2} \to 0$'dır, çünkü orada $-\operatorname{Re} \frac{t^2}{2} - \operatorname{Im} t \le \frac{1 - R^2}{2}$'dir. Demek ki
$$ K(x) = e^{-x/2} \int_{-\infty}^{\infty} e^{-xs^2/2} \, ds = \sqrt{\frac{2\pi}{x}} \; e^{-x/2} . $$
$x = 20$ için bu, $2.54 \cdot 10^{-5}$'tir. Gerçek doğru üzerinde, büyüklüğü 1 olan sayılar birbirini götürür ve geriye bu küçük artık kalır, dolayısıyla 5 basamaklı değerlerin bir toplamı yararlı bir şey vermez. $i$'den geçen doğru üzerinde integrand, sabit bir çarpan farkıyla, pozitiftir ve hiçbir şey birbirini götürmez. $t = i$ noktası $-\frac{t^2}2 + it$'nin türevinin sıfırıdır.
:::

::: check chk:sdpt-opening
1. $[-1, 1]$ üzerindeki integral için, $\%1$'in altında bir bağıl hatayla, $(1 - t^2)^{10\,000}$'in hangi kısmı gerekir?
2. $(1 - t^4)^n$ fonksiyonunun maksimumu da $t = 0$'dadır. Tepesinin genişliği nedir?
3. $\int_0^1 \cos(xt^2) \, dt$ üç durumdan hangisindedir?
:::
