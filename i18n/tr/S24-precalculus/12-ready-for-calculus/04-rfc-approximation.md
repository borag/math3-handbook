---
title: "Bir noktanın yakınında bir eğri hemen hemen bir doğrudur"
source: content/S24-precalculus/12-ready-for-calculus/04-rfc-approximation.md
source_hash: "bc925110"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e^x$ grafiğini $(0, 1)$ noktasında yakınlaştırın. Yarı genişliği 1 olan bir pencerede eğri ile $y = 1 + x$ doğrusu kenarlarda birbirinden uzaktır. Yarı genişliği $0.1$ olan bir pencerede ise onları birbirinden ayırt etmek zordur; @fig:rfc-zoom içindeki resim bunu gösteriyor. Bu kısım resmi hata sınırlarıyla formüllere dönüştürür.

::: figure fig:rfc-zoom {fig=s24-rfc-zoom width=1}
$y = e^x$ eğrisi ve $y = 1 + x$ doğrusu, $(0, 1)$ merkezli, yarı genişlikleri 1, $0.3$ ve $0.1$ olan üç pencerede. Her pencere aynı boyutta çizilmiştir, bu yüzden her biri bir öncekini büyütür.
:::

## En iyi uyan doğru

::: definition def:rfc-linear-approximation (Doğrusal yaklaşım)
$y = f(x)$ eğrisinin $(a, f(a))$ noktasındaki eğimi $m$ olsun. $f$ fonksiyonunun $a$ noktasındaki **doğrusal yaklaşım**ı şu doğrudur:
$$ L(x) = f(a) + m(x - a), $$
ve $a$ yakınındaki $x$ için $f(x) \approx L(x)$ yazarız. *Hata* $f(x) - L(x)$ farkıdır.
:::

$(a, f(a))$ noktasından geçen bütün doğrular arasında hatası en küçük olan teğet doğrusudur. Başka bir doğruda hata $|x - a|$ gibi küçülür, teğette ise $(x - a)^2$ gibi küçülür. Tersine, $(x - a)^2$ büyüklüğündeki bir hata eğimi belirler.

::: proposition prop:rfc-error-slope (Küçük bir hata eğimi belirler)
$a$ yakınındaki bütün $x$ için şu koşulu sağlayan $m$ ve $C$ sayıları olsun:
$$ |f(x) - f(a) - m(x - a)| \le C(x - a)^2 $$
O zaman $h$, 0'a yaklaşırken $\frac{f(a + h) - f(a)}{h}$ kesen eğimleri $m$'ye yakınsar. Yani $m$, eğrinin $a$ noktasındaki eğimidir ve başka hiçbir $m$ sayısı böyle bir sınırı sağlamaz.
:::

::: proof
$x = a + h$ koyun ve $|h|$'ye bölün:
$$ \left| \frac{f(a + h) - f(a)}{h} - m \right| \le C|h|. $$
Sağ taraf 0'a yakınsar, bu yüzden kesen eğimleri $m$'ye yakınsar. $h = \frac1n$ için uygulanan @prop:sql-unique gereğince bu eğimler ikinci bir sayıya da yakınsayamaz.
:::

## Beş yaklaşım

::: theorem thm:rfc-five (0 noktasında beş doğrusal yaklaşım)
1. $x \ge 0$ için: $\ 0 \le 1 + \frac{x}{2} - \sqrt{1 + x} \le \frac{x^2}{8}$.
2. $x \ge 0$, $n \ge 1$ bir doğal sayı ve $nx \le \frac12$ için: $\ 0 \le (1 + x)^n - (1 + nx) \le (nx)^2$.
3. $0 < x < \frac{\pi}{2}$ için: $\ 0 < x - \sin x < \frac{x^3}{2}$.
4. $x < 1$ için: $\ 0 \le e^x - (1 + x) \le \frac{x^2}{1 - x}$.
5. $x > -1$ için: $\ 0 \le x - \ln(1 + x) \le \frac{x^2}{1 + x}$.

Böylece $x = 0$ yakınında şu yaklaşımlar vardır:
$$ \sqrt{1 + x} \approx 1 + \frac{x}{2}, \quad (1 + x)^n \approx 1 + nx, \quad \sin x \approx x, \quad e^x \approx 1 + x, \quad \ln(1 + x) \approx x. $$
:::

::: proof
1. $\left(1 + \frac{x}{2}\right)^2 = 1 + x + \frac{x^2}{4}$ olduğundan, iki kare farkı şunu verir:
$$ 1 + \frac{x}{2} - \sqrt{1 + x} = \frac{x^2/4}{1 + \frac{x}{2} + \sqrt{1 + x}}. $$
Payda en az 2'dir, bu yüzden hata 0 ile $\frac{x^2}{8}$ arasındadır.

2. Alt sınır, Bernoulli eşitsizliğidir (@prop:dbl-bernoulli). Üst sınır için [[binomial-theorem-school|binom teoremi]] $(1 + x)^n - 1 - nx = \sum_{k=2}^{n} \binom{n}{k} x^k$ verir. $k \ge 2$ için $\binom{n}{k} = \frac{n(n-1)\cdots(n-k+1)}{k!} \le \frac{n^k}{2}$ olur, bu yüzden $t = nx \le \frac12$ ile toplam en fazla şu kadardır:
$$ \frac12\left(t^2 + t^3 + t^4 + \cdots\right) = \frac{t^2}{2(1 - t)} \le t^2. $$

3. @thm:nfo-sinc gereğince $x \cos x < \sin x < x$, dolayısıyla $0 < x - \sin x < x(1 - \cos x)$. @prop:rad-cos-bound gereğince $1 - \cos x < \frac{x^2}{2}$.

4. Alt sınır @lem:rfc-exp-line lemmasıdır. Aynı lemma $-x$ için uygulandığında $e^{-x} \ge 1 - x > 0$ verir, yani $e^x \le \frac{1}{1 - x}$ olur ve şu eşitsizlik geçerlidir:
$$ e^x - 1 - x \le \frac{1}{1 - x} - (1 + x) = \frac{1 - (1 - x^2)}{1 - x} = \frac{x^2}{1 - x}. $$

5. @lem:rfc-log-bounds gereğince $\frac{x}{1 + x} \le \ln(1 + x) \le x$, bu yüzden $0 \le x - \ln(1 + x) \le x - \frac{x}{1 + x} = \frac{x^2}{1 + x}$.
:::

Sınırlar, başka bir sabit çarpanla, 0'ın solunda da geçerlidir. $|x| \le \frac12$ için 4. ve 5. maddelerdeki sınırlar en fazla $2x^2$'dir. 1. madde, paydanın $1.2$'den büyük olduğu $-\frac12 \le x < 0$ için de geçerlidir. 2. maddenin ispatı, $x$ yerine $|x|$ ile yapılırsa, $|nx| \le \frac12$ için hatayı $(nx)^2$ ile sınırlar. 3. madde, sinüs tek fonksiyon olduğu için negatif $x$ değerlerine genişler. Böylece @prop:rfc-error-slope her kısma uygulanır ve beş eğrinin $x = 0$ noktasındaki eğimleri $\frac12$, $n$, 1, 1 ve 1'dir. $e^x$ için bu, @sec:rfc-slope-area kısmındaki sonuçla uyumludur. @fig:rfc-lines içindeki resim, eğrilerden dördünü doğrularıyla gösteriyor.

::: figure fig:rfc-lines {fig=s24-rfc-lines width=1}
$-1 \le x \le 1$ için dört eğri ve bunların 0 noktasındaki doğrusal yaklaşımları: (a) $\sqrt{1 + x}$ ve $1 + \frac{x}{2}$; (b) $\sin x$ ve $x$; (c) $e^x$ ve $1 + x$; (d) $\ln(1 + x)$ ve $x$. Her eğri doğrusuna 0 noktasında değer ve iki yanda ondan uzaklaşarak bükülür.
:::

## Hatanın ne kadar hızlı küçüldüğü

Tablo, $x = 0.1$ ve $x = 0.01$ için hataları ve her hatanın $x^2$'ye (sinüs için $x^3$'e) oranını verir.

| yaklaşım | $0.1$ için hata | $0.01$ için hata | $0.1$ için hata $\div x^2$ |
|---|---|---|---|
| $\sqrt{1 + x} \approx 1 + \frac{x}{2}$ | 0.001191 | 0.0000124 | 0.119 |
| $e^x \approx 1 + x$ | 0.005171 | 0.0000502 | 0.517 |
| $\ln(1 + x) \approx x$ | 0.004690 | 0.0000497 | 0.469 |
| $\sin x \approx x$ | 0.000167 | 0.000000167 | $0.1666$ (hata $\div x^3$) |

$x$ on kat küçüldüğünde ilk üç hata yüz kat küçülür ve bunların $x^2$'ye oranları $\frac18$, $\frac12$ ve $\frac12$ civarında yerleşir. Sinüsün hatası bin kat küçülür: sinüs tek fonksiyondur, bu yüzden hatasında $x^2$ terimi yoktur. N1, $\frac18$, $\frac12$ ve $\frac16$ sayılarını, doğruya $x^2$, $x^3$ gibi kuvvetleri ekleyen Taylor serisiyle açıklar.

## 0'dan uzakta

Değişken değiştirmek beş yaklaşımı başka noktalara taşır. $x = 100$ yakınında şu yaklaşım vardır:
$$ \sqrt{100 + h} = 10\sqrt{1 + \frac{h}{100}} \approx 10\left(1 + \frac{h}{200}\right) = 10 + \frac{h}{20}. $$
$10 + \frac{h}{20}$ doğrusu, $\sqrt{x}$ fonksiyonunun 100 noktasındaki doğrusal yaklaşımıdır ve eğimi $\frac{1}{20}$'dir. @thm:rfc-five teoreminin 1. maddesi, $h \ge 0$ için hatasını $10 \cdot \frac{1}{8}\left(\frac{h}{100}\right)^2 = \frac{h^2}{8000}$ ile sınırlar.

::: example ex:rfc-mental (Kafadan hesap)
$\sqrt{101} \approx 10.05$ (gerçek değer $10.0499$, hata sınırı $\frac{1}{8000}$). $\sqrt{4.1} = 2\sqrt{1.025} \approx 2.025$ (gerçek değer $2.02485$). $1.02^5 \approx 1.10$ (gerçek değer $1.10408$, hata sınırı $0.1^2 = 0.01$). $e^{0.05} \approx 1.05$ (gerçek değer $1.05127$). $\ln 1.03 \approx 0.03$ (gerçek değer $0.02956$).
:::

## İki uygulama

::: example ex:rfc-pendulum (Sarkaçlı saat)
Uzunluğu $L$ olan ve küçük açılarla salınan bir sarkacın periyodu $T = 2\pi\sqrt{L/g}$'dir. Burada $g = 9.81$ m/s² olur. $L = 1$ m için $T = 2.006$ s olur. Formülün kendisi, yer çekimi kuvveti için kullanılan [[small-angle-approximation|küçük açı yaklaşımı]] $\sin\theta \approx \theta$ üzerine kuruludur.

Çubuk alüminyumsa ve sıcaklık yaklaşık 45 derece artarsa çubuk $\%0.1$ uzar. Yeni periyot şudur:
$$ T\sqrt{1.001} \approx T\left(1 + \frac{0.001}{2}\right) = 1.0005\,T. $$
Saat $\%0.05$ geri kalır. Bir günde $86\,400$ saniye vardır, bu yüzden saat günde yaklaşık $0.0005 \cdot 86\,400 = 43$ saniye kaybeder.
:::

::: example ex:rfc-interest (Bileşik faiz ve 70 kuralı)
Bir borç her ay $\%1$ büyür. Bir yıl sonra $1.01^{12}$ çarpanı kadar büyümüştür. @thm:rfc-five teoreminin 2. maddesi $1.01^{12} \approx 1.12$ verir, yani $\%12$ artış; hata en fazla $0.12^2 = 0.0144$'tür. Gerçek çarpan $1.12683$'tür, yani $\%12.7$ artış. [[compound-interest|Bileşik faiz]] fazladan $\%0.7$'yi faizin faizi olarak ekler.

Para yıllık $\%r$ ile ne kadar sürede iki katına çıkar? $\left(1 + \frac{r}{100}\right)^n = 2$ olmalıdır, yani $n = \frac{\ln 2}{\ln(1 + r/100)}$. 5. madde $\ln\left(1 + \frac{r}{100}\right) \approx \frac{r}{100}$ verir, dolayısıyla şu bulunur:
$$ n \approx \frac{100 \ln 2}{r} = \frac{69.3}{r} \approx \frac{70}{r}. $$
$\%5$ için 70 kuralı 14 yıl verir. Gerçek değer $14.2$ yıldır.
:::

::: pitfall pit:rfc-far (Noktadan çok uzakta ya da derece cinsinden)
Doğrusal bir yaklaşım yalnızca noktasının yakınında iyidir. $x = 1$ için $e^x \approx 1 + x$ ifadesi $2.718$ yerine 2 verir; $\sqrt{1 + 3} \approx 2.5$ yaklaşımı da 2 yerine $2.5$ verir. İkinci bir tuzak birimdir: $\sin x \approx x$ radyan cinsinden geçerlidir. $\sin 5^\circ$ değeri 5'e yakın değildir; önce dönüştürün: $5^\circ = 0.0873$ ve $\sin 5^\circ = 0.0872$.
:::

::: check chk:rfc-approximation
1. $\sqrt{26}$ değerini 25 noktasındaki doğrusal yaklaşımla tahmin edin ve hatayı sınırlayın.
2. $0.99^{20}$ ve $e^{-0.03}$ değerlerini tahmin edin.
3. $x = 0.2$ için hangi yaklaşım daha iyidir: $\sin x \approx x$ mi, $e^x \approx 1 + x$ mi? Hata sınırlarını kullanın.
4. $\ln x$ fonksiyonunun $x = 1$ noktasındaki doğrusal yaklaşımını bulun ve onunla $\ln 0.98$ değerini tahmin edin.
:::
