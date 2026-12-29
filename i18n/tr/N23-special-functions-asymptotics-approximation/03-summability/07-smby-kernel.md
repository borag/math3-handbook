---
title: "Kesme fonksiyonlu ortalamalar"
source: content/N23-special-functions-asymptotics-approximation/03-summability/07-smby-kernel.md
source_hash: "df50f505"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

$x = e^{-\varepsilon}$ ile Abel ortalamaları $\sum a_n e^{-n \varepsilon}$'dur. $\varepsilon = \frac{1}{N + 1}$ ile Cesàro ortalamaları $\sum a_n \max(0, 1 - n \varepsilon)$'dur. İki durumda da terimleri, $n \varepsilon$'un 1 değeriyle başlayıp 0'a giden bir fonksiyonuyla çarparız. Küçük $\varepsilon$ için ilk terimler neredeyse değişmez, uzaktaki terimler ise kesilip atılır. Hangi fonksiyonları alabiliriz? Çok fazla salınmamalıdırlar.

Bir $\varphi \colon [0, \infty) \to \mathbb{R}$ fonksiyonu için, @def:bv-variation anlamında bütün $b > 0$'lar için $V_0^b(\varphi) \le V$ olan bir $V$ sayısı varsa $\varphi$, $[0, \infty)$ üzerinde [[bounded-variation|sınırlı değişimlidir]]. O zaman bütün $0 \le t_0 \le t_1 \le \cdots$ için $\sum_{n \ge 0} |\varphi(t_n) - \varphi(t_{n+1})| \le V$ olur.

::: theorem thm:smby-cutoff-regular (Kesme fonksiyonlu ortalamalar) {lean="none: Mathlib has no summability methods for divergent series"}
$\varphi \colon [0, \infty) \to \mathbb{R}$ sınırlı değişimli olsun. $\varphi$, 0'da sürekli ve $\varphi(0) = 1$ olsun, $t \to \infty$ iken de $\varphi(t) \to 0$ olsun. $\sum a_n$, $s$ toplamıyla yakınsıyorsa $\sum_{n \ge 0} a_n \varphi(n \varepsilon)$ her $\varepsilon > 0$ için yakınsar ve şu geçerlidir:
$$ \lim_{\varepsilon \to 0+} \sum_{n=0}^{\infty} a_n \, \varphi(n \varepsilon) = s . $$ {#eq:smby-cutoff-limit}
:::

::: proof
$\varepsilon > 0$ olsun. $a_n = s_n - s_{n-1}$ ve $s_{-1} = 0$ ile kısmi toplama şunu verir:
$$ \sum_{n=0}^{N} a_n \varphi(n \varepsilon) = s_N \, \varphi(N \varepsilon) + \sum_{n=0}^{N-1} s_n \, w_n(\varepsilon) , \qquad w_n(\varepsilon) = \varphi(n \varepsilon) - \varphi((n + 1) \varepsilon) . $$
$N \to \infty$ iken birinci parça 0'a yakınsar, çünkü $(s_N)$ sınırlıdır. Sağdaki toplam mutlak yakınsar, çünkü $\sum_n |w_n(\varepsilon)| \le V$'dir. Demek ki soldaki seri yakınsar ve şu geçerlidir:
$$ \sum_{n=0}^{\infty} a_n \, \varphi(n \varepsilon) = \sum_{n=0}^{\infty} s_n \, w_n(\varepsilon) . $$
Şimdi $\varepsilon_m \to 0$ pozitif sayılardan oluşan bir dizi olsun. $(w_n(\varepsilon_m))_{m, n}$ matrisi için @thm:smby-silverman-toeplitz teoreminin koşullarını kontrol ederiz. Mutlak satır toplamları en çok $V$'dir. Satır toplamları teleskopik olarak $\varphi(0) - \lim_{t \to \infty} \varphi(t) = 1$'e sadeleşir. $\varphi$, 0'da sürekli olduğundan sabit $n$ için hem $\varphi(n \varepsilon_m)$ hem $\varphi((n + 1) \varepsilon_m)$, $\varphi(0)$'a yakınsar, dolayısıyla $w_n(\varepsilon_m) \to 0$ olur. Demek ki matris düzenlidir ve her $(\varepsilon_m)$ dizisi için limit $s$'dir.
:::

$\sum a_n \varphi(n \varepsilon)$'un $\varepsilon > 0$ için yakınsaması mutlak olmayabilir. $\varphi(t) = \frac{1}{\ln(e + t)}$ ve $a_n = \frac{(-1)^n}{n + 1}$ için mutlak değerlerin toplamı, $\sum \frac{1}{n \ln n}$ gibi, ıraksaktır.

## Dört klasik fonksiyon

@fig:smby-cutoffs koşulları sağlayan dört fonksiyon gösterir.

1. *Abel.* $\varphi(t) = e^{-t}$, 1'den 0'a azalır, dolayısıyla değişimi 1'dir.
2. *Riesz.* $k > 0$ ile $\varphi(t) = \max(0, 1 - t)^k$. Bu fonksiyon da 1'den 0'a azalır, dolayısıyla değişimi 1'dir. $0 < k < 1$ için türevi $t = 1$ yakınında sınırlı değildir, ama bunun önemi yoktur. $\sum_{n < 1/\varepsilon} (1 - n \varepsilon)^k a_n$ ortalamaları $k$. mertebeden Riesz ortalamalarıdır. Marcel Riesz'in bir teoremi gereğince $(C, k)$ yöntemiyle aynı serileri toplarlar. Bunu ispatlamıyoruz, bakınız [@hardy1949].
3. *Lambert.* $\varphi(0) = 1$ ile $\varphi(t) = \frac{t}{e^t - 1}$. Türevin payı $e^t - 1 - t e^t$'dir. Bu, $t = 0$'da 0'dır ve türevi $-t e^t < 0$'dır, dolayısıyla $\varphi$, 1'den 0'a azalır ve değişim 1'dir.
4. *Riemann.* $\varphi(0) = 1$ ile $\varphi(t) = \big( \frac{\sin t}{t} \big)^2$. Monoton değildir. $[0, 1]$ üzerinde sürekli bir türevi vardır, dolayısıyla oradaki değişimi sonludur. $t \ge 1$ için şu geçerlidir:
$$ |\varphi'(t)| = \Big| \frac{2 \sin t \cos t}{t^2} - \frac{2 \sin^2 t}{t^3} \Big| \le \frac{4}{t^2} , $$
ve $[1, \infty)$ üzerindeki değişim en çok $\int_1^\infty 4 t^{-2} \, dt = 4$'tür. @prop:bv-additive gereğince değişimin tamamı sonludur.

::: figure fig:smby-cutoffs {fig=n23-smby-cutoffs width=0.85}
$[0, 7]$ üzerinde dört $\varphi$ fonksiyonu: Abel'in $e^{-t}$'si, Riesz'in $k = \frac12$ ile $\max(0, 1 - t)^k$ fonksiyonu, Lambert'in $\frac{t}{e^t - 1}$'i ve Riemann'ın $\big( \frac{\sin t}{t} \big)^2$'si. Hepsi $t = 0$'da 1 değerini alır ve 0'a yakınsar.
:::

Üçüncü yöntemin kendi adı vardır. $\sum_{n \ge 1} a_n \frac{n \varepsilon}{e^{n \varepsilon} - 1}$ her $\varepsilon > 0$ için yakınsıyorsa ve $\varepsilon \to 0+$ iken $s$'ye yakınsıyorsa $\sum_{n \ge 1} a_n$, $s$'ye **Lambert toplanabilmesi** (Lambert summability) anlamında toplanabilirdir. $x = e^{-\varepsilon}$ ile çarpan $\varepsilon \frac{n x^n}{1 - x^n}$'dir, dolayısıyla bir Lambert serisi ortaya çıkar:
$$ \sum_{n=1}^{\infty} n a_n \frac{x^n}{1 - x^n} = \sum_{m=1}^{\infty} \Big( \sum_{d | m} d \, a_d \Big) x^m . $$ {#eq:smby-lambert-series}
Sol taraf her $x \in (0, 1)$ için yakınsıyorsa böyle her $x$ için $n a_n x^n \to 0$'dır, dolayısıyla çift seri mutlak yakınsar. İçteki toplam $m$'nin bölenleri üzerindendir ve yöntemin sayı teorisine ait olmasının nedeni budur. @exr:smby-lambert alıştırmasında $\sum \frac{\mu(n)}{n}$ serisini toplar; Bölüm 4 de onu asal sayı teoreminin bir ispatı için kullanır. Riemann'ın fonksiyonu, iki kez integrali alınmış bir trigonometrik serinin ikinci fark bölümünden gelir.

::: pitfall pit:smby-sinc (sin t/t'nin birinci kuvveti yetmez)
$\varphi(t) = \frac{\sin t}{t}$ fonksiyonu sınırlı değişimli değildir. $m \ge 1$ ile $[m \pi, (m + 1) \pi]$ üzerinde 0 ile başlar ve 0 ile biter, ortada ise $|\varphi| = \frac{1}{(m + 1/2) \pi}$'dir. Demek ki değişim en az $\sum_m \frac{2}{(m + 1/2) \pi} = \infty$'dur.

Teorem bu $\varphi$ için yanlıştır. $\varepsilon = \frac\pi2$ alın. O zaman $\varphi(n \varepsilon)$, $n = 4j + 1$ için $\frac{2}{\pi n}$, $n = 4j + 3$ için $-\frac{2}{\pi n}$, $n \ge 2$ çift sayıları için 0'dır. $j \ge 2$ için $a_{4j+1} = \frac{1}{\ln j}$ ve $a_{4j+3} = -\frac{1}{\ln j}$, öbür terimler 0 olsun. O zaman $\sum a_n$ yakınsar ve toplamı 0'dır. Ama $\sum a_n \varphi(n \varepsilon) = \frac2\pi \sum_{j \ge 2} \frac{1}{\ln j} \big( \frac{1}{4j + 1} + \frac{1}{4j + 3} \big) = \infty$'dur.
:::

## Sıçramalı bir örnek

::: example ex:smby-jump (Bir sıçramada bir Fourier serisinin Riesz ortalamaları)
$f$, $2\pi$ periyotlu olsun; $(0, 1)$ üzerinde $f = 1$, $(1, 2\pi)$ üzerinde $f = 0$ olsun. $\theta = 0$ sıçramasında Fourier serisi şudur:
$$ \frac{1}{2\pi} + \frac1\pi \sum_{n=1}^{\infty} \frac{\sin n}{n} = \frac{1}{2\pi} + \frac1\pi \cdot \frac{\pi - 1}{2} = \frac12 , $$
yani $0$ ve $1$ tek yönlü limitlerinin ortalaması. Tablo, $n = N$'ye kadar kısmi toplamı ve $\varepsilon = \frac1N$ ile Riesz ortalamalarını verir.

| $N$ | kısmi toplam | $k = \frac12$ | $k = 1$ | $k = 2$ |
| --- | --- | --- | --- | --- |
| 20 | $0.50057$ | $0.48906$ | $0.48469$ | $0.47091$ |
| 100 | $0.49670$ | $0.49852$ | $0.49710$ | $0.49417$ |
| 1000 | $0.49997$ | $0.49984$ | $0.49971$ | $0.49942$ |

@thm:smby-cutoff-regular teoreminin söylediği gibi, bütün sütunlar $\frac12$'ye yakınsar. $k = 1$ ve $k = 2$ için ortalamaların hataları $0.29 \, \frac kN$'ye yakındır. Demek ki yakınsak bir seri için bir ortalamanın doğruluğu sık sık kısmi toplamınkinden düşüktür. Ortalamanın değeri, kısmi toplamların yakınsamadığı yerde de yakınsamasındadır. $\theta$'da tek yönlü limitleri olan, $2\pi$ periyotlu, sınırlı ve integrallenebilir her $f$ için Fejér teoremi, $k = 1$ ile ortalamaların limitini verir (@thm:fejr-fejer). Kısmi toplamlar orada, sürekli bir $f$ için bile, ıraksayabilir.
:::

::: check chk:smby-kernel
1. $\varphi(t) = \cos t$ için @thm:smby-cutoff-regular teoreminin hangi koşulu sağlanmaz? $t = 0$'da $\varphi(t) = 1$, $t > 0$ için $\varphi(t) = 0$ olan fonksiyon için hangisi sağlanmaz?
2. $\varphi(t) = e^{-t^2}$ kullanılabilir mi? Yöntem $\sum_{n \ge 0} (-1)^n$ için $\varepsilon = 1$'de, üç ondalık basamakla ne verir?
3. $\sum_{n=0}^{N} \big( 1 - \frac{n}{N + 1} \big) a_n$'yi kısmi toplamların bir ortalaması olarak yazın.
:::
