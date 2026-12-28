---
title: Chebyshev sınırları
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/04-cheb-bounds.md
source_hash: "00456c7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\pi(x)$ için üst sınır, $\theta(x)$ için bir üst sınır gerektirir. $\theta(x)$, $x$'e kadar olan asalların çarpımının logaritmasıdır. $n \geq 1$ tam sayısı için bu çarpıma **primoryel** (primorial) denir ve $n\# = \prod_{p \leq n} p$ ile gösterilir. Yani $10\# = 210$ ve $\theta(n) = \log n\#$.

::: proposition prop:cheb-primorial (Primoryel için Erdős sınırı)
Her $n \geq 1$ için $n\# < 4^n$. Denk olarak, her gerçek $x \geq 1$ için $\theta(x) < x \log 4$.
:::

::: proof
$n$ üzerinden tümevarım uygulayın. $n = 1$ ve $n = 2$ için $1 < 4$ ve $2 < 16$ olur. Şimdi $n \geq 3$ olsun. $n$ çift ise $n$ asal değildir ve $n\# = (n - 1)\# < 4^{n - 1} < 4^n$ olur. $n = 2m + 1$ tek sayı ise, $m + 1 < p \leq 2m + 1$ koşulunu sağlayan her $p$ asalı $(2m + 1)!$'i böler ama $m!\,(m + 1)!$'i bölmez. Bu yüzden bu asalların çarpımı şunu böler:
$$
M = \binom{2m + 1}{m} = \frac{(2m + 1)!}{m!\,(m + 1)!} .
$$
$2m + 1$. satırın eşit iki terimi $\binom{2m + 1}{m}$ ve $\binom{2m + 1}{m + 1}$ terimlerinin toplamı en çok $2^{2m + 1}$'dir, dolayısıyla $M \leq 4^m$ olur. Tümevarım hipotezi gereğince $(m + 1)\# < 4^{m + 1}$ olur. Böylece $n\# \leq (m + 1)\#\, M < 4^{m + 1} 4^m = 4^n$. Gerçek $x$ için bunu $n = \lfloor x \rfloor$ ile uygulayın.
:::

::: lean prop:cheb-primorial
:::

@fig:cheb-primorial içindeki resim, $\theta(n)$'yi bu sınırla karşılaştırıyor. Sınır, $\theta(n)$'nin yaklaşık $\log 4 = 1.386$ katıdır. $n \leq 1000$ için $\theta(n)/n$'nin en büyük değeri, $n = 887$'de $0.970$'tir.

::: figure fig:cheb-primorial {fig=t1-cheb-primorial width=0.85}
$n \leq 1000$ için $\theta(n)$ fonksiyonu (basamaklı çizgi), $y = n$ doğrusu (kesikli) ve @prop:cheb-primorial önermesindeki $y = n \log 4$ sınırı.
:::

## Sınırlar

Şimdi iki yön de elde edilir. Sınırları tam sayılar için yazıyoruz. Sabitler olabilecek en iyi sabitler değildir; sonraki açıklama daha iyilerini verir.

::: theorem thm:cheb-bounds (Chebyshev sınırları)
Her $n \geq 2$ tam sayısı için şu eşitsizlikler geçerlidir:
$$
\frac{\log 2}{2} \cdot \frac{n}{\log n} \leq \pi(n) < 4 \cdot \frac{n}{\log n} .
$$
:::

::: proof
Alt sınır. $m \geq 1$ için $N = \binom{2m}{m}$ olsun. @prop:cheb-central-primes önermesinin 1. maddesi gereğince $N$, her biri en çok $2m$ olan $\pi(2m)$ asal kuvvetin çarpımıdır. Yani $N \leq (2m)^{\pi(2m)}$ olur. @prop:cheb-central-bounds önermesiyle şunu elde ederiz:
$$
\pi(2m) \geq \frac{\log N}{\log 2m} \geq \frac{2m \log 2 - \log 2m}{\log 2m} \geq \frac{m \log 2}{\log 2m} ,
$$
burada son adım $2^m \geq 2m$ eşitsizliğini kullanır. Bu, çift $n = 2m$ için istenen sonuçtur. Tek sayı olan $n = 2m + 1$ için $\pi(n) \geq \pi(2m)$ ve $\log 2m < \log n$ olur. Bu yüzden $(2m \log 2 - \log 2m) \geq (m + 1/2) \log 2$ olması yeterlidir. Bu, $2^m/(2m) \geq \sqrt 2$ demektir ve $m \geq 4$ için doğrudur. $n \leq 7$ olan tek sayılarda $\pi(3) = 2$, $\pi(5) = 3$ ve $\pi(7) = 4$ olur ve hepsi sınırın üstündedir.

Üst sınır. $\sqrt n$'e kadar olan asalların sayısı en çok $\sqrt n$'dir. $\sqrt n < p \leq n$ olan her $p$ asalı için $\log p > \frac12 \log n$ olur, bu yüzden bu asalların sayısı $2\theta(n)/\log n$'den azdır. @prop:cheb-primorial önermesiyle şunu elde ederiz:
$$
\pi(n) < \sqrt n + \frac{2 \theta(n)}{\log n} < \sqrt n + 2 \log 4 \cdot \frac{n}{\log n} .
$$
$y > 0$ için $\log y \leq y/e$ olduğundan $y = \sqrt n$ alınca $\log n \leq (2/e) \sqrt n$ elde ederiz, yani $\sqrt n \leq (2/e)\, n/\log n$. Böylece $\pi(n) < (2 \log 4 + 2/e)\, n/\log n$ olur ve $2 \log 4 + 2/e = 3.508\ldots < 4$.
:::

Alt sabit $\frac12 \log 2 = 0.3466$ değerine $n = 2$'de ulaşılır. Bunlar Chebyshev sınırlarının en yalın biçimidir. $\pi(n)$'nin $n/\log n$ mertebesinde olduğunu gösterirler: $\pi(n) \log n / n$ oranı iki pozitif sabit arasında kalır.

::: remark rem:cheb-chebyshev-constants
Chebyshev, $\binom{2n}{n}$ yerine $\frac{(30n)!\, n!}{(15n)!\, (10n)!\, (6n)!}$ ifadesini kullandı ve yeterince büyük her $x$ için $0.92129\, x < \psi(x) < 1.10555\, x$ olduğunu ispatladı [@chebyshev1852]. Daha önceki bir makalesinde, $\pi(x) \log x / x$ bir limite yakınsıyorsa bu limitin 1 olduğunu gösterdi.
:::

## Asal sayı teoremi

@sec:cheb-counting kısmındaki tablo, oranın bir limiti olduğunu düşündürür.

::: remark rem:cheb-pnt
Şu önermeye **asal sayı teoremi** (prime number theorem) denir:
$$
\lim_{x \to \infty} \frac{\pi(x)}{x / \log x} = 1 .
$$
Denk biçimleri $\theta(x)/x \to 1$ ve $\psi(x)/x \to 1$ olarak verilir (@exr:cheb-theta-pi). Bir başkası $\pi(x)/\operatorname{li}(x) \to 1$ biçimindedir. Burada $\operatorname{li}(x) = \int_2^x dt/\log t$, Gauss'un $1/\log t$ yoğunluğunu toplayan logaritmik integraldir. Hadamard ve de la Vallée Poussin teoremi 1896'da birbirinden bağımsız olarak, Riemann zeta fonksiyonunu karmaşık değişkenli bir fonksiyon olarak kullanarak ispatladı [@hadamard1896; @vallee1896]. Selberg ve Erdős 1949'da elementer ispatlar buldu. T3 teoremi ispatlar.
:::

Bölüm 5'te görüldüğü gibi, Mertens fonksiyonu için $M(x)/x \to 0$ önermesi de asal sayı teoremine denktir. Teorem, belirli bir asaldan sonraki boşluk hakkında bir şey söylemez. @sec:cheb-bertrand kısmı bu boşluğu merkezî binom katsayısıyla sınırlar.

::: check chk:cheb-bounds
1. @thm:cheb-bounds teoremini $n = 100$ ve $n = 1000$ için kontrol edin.
2. $m = 1, 2, 3$ için $\binom{2m + 1}{m} \leq 4^m$ olduğunu doğrudan gösterin.
3. @thm:cheb-bounds teoreminin üst sınırı asalların yoğunluğunun 0 olduğunu, yani $\pi(n)/n \to 0$ olduğunu neden gerektirir?
:::
