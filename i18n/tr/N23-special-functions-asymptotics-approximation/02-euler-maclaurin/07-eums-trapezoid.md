---
title: Periyodik fonksiyonlar için yamuk kuralı
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/07-eums-trapezoid.md
source_hash: "df10ebdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün düzeltmeler sıfır olduğunda

$f$, $\mathbb{R}$ üzerinde pürüzsüz ve periyodu 1 olan bir fonksiyon olsun. $[0, 1]$ üzerinde $\frac1n$ adımıyla yamuk kuralını uygularız. $f(0) = f(1)$ olduğundan kural, $n$ değerin ortalamasıdır. @eq:eums-step içindeki her düzeltme bir $f^{(2j-1)}(1) - f^{(2j-1)}(0)$ farkı içerir ve bu 0'dır. Demek ki hata her $m$ için $O(n^{-2m})$'dir. Bundan hatanın 0 olduğu çıkmaz. Euler ve Maclaurin'in formülü yalnızca hatanın adımın her kuvvetinden daha küçük olduğunu söyler.

$f$, gerçek eksenin çevresindeki bir şeritte holomorfsa gerçek büyüklüğü bulabiliriz. Araç, düğümlerde kutupları olan bir fonksiyondur. $n \ge 1$ için $\frac{1}{e^{2\pi i n z} - 1}$ fonksiyonunun $k \in \mathbb{Z}$ olmak üzere $\frac kn$ noktalarında basit kutupları vardır ve her rezidü $\frac{1}{2\pi i n}$'dir. Alt yarı düzlemde $|e^{2\pi i n z}| = e^{-2\pi n \operatorname{Im} z}$ büyüktür ve fonksiyon küçüktür. Üst yarı düzlemde, $w = e^{2\pi i n z}$ ile, şu özdeşliği kullanırız:
$$ \frac{1}{w - 1} = -1 - \frac{1}{w^{-1} - 1} , \qquad w \ne 0, 1 , $$ {#eq:eums-two-sides}
Orada son kesir küçüktür. Aradaki $-1$ sayısı integrali verir.

::: theorem thm:eums-trapezoid-periodic (Periyodik bir fonksiyon için yamuk kuralı) {lean="none: Mathlib has only the bound with the second derivative, trapezoidal_error_le_of_c2"}
$a > 0$ ve $M \ge 0$ olsun. $f$, $|\operatorname{Im} z| < a$ şeridinde holomorf olsun ve orada $f(z + 1) = f(z)$ ile $|f(z)| \le M$ olsun. O zaman her $n \ge 1$ tam sayısı için
$$ \Big| \frac1n \sum_{k=0}^{n-1} f \Big( \frac kn \Big) - \int_0^1 f(x) \, dx \Big| \le \frac{2M}{e^{2\pi a n} - 1} . $$ {#eq:eums-trapezoid-periodic}
:::

::: proof
$0 < b < a$ olsun ve $R$, düşey kenarları $\operatorname{Re} z = -\frac{1}{2n}$ ve $\operatorname{Re} z = 1 - \frac{1}{2n}$ üzerinde, yatay kenarları $\operatorname{Im} z = \pm b$ üzerinde olan dikdörtgen olsun. $0 \le k \le n - 1$ olan $n$ düğüm $\frac kn$ içeridedir ve hiçbir düğüm sınırın üzerinde değildir. Rezidü teoremi (@thm:res-residue-theorem) gereğince
$$ \frac1n \sum_{k=0}^{n-1} f \Big( \frac kn \Big) = \oint_{\partial R} \frac{f(z)}{e^{2\pi i n z} - 1} \, dz . $$
İntegrandın periyodu 1'dir, dolayısıyla iki düşey kenar birbirini götürür. $\ell_-$ ve $\ell_+$, ikisi de soldan sağa olmak üzere, alt ve üst kenar olsun. $\ell_+$ üzerinde @eq:eums-two-sides özdeşliğini kullanır ve şunu elde ederiz:
$$ \frac1n \sum_{k=0}^{n-1} f \Big( \frac kn \Big) = \int_{\ell_-} \frac{f(z)}{e^{2\pi i n z} - 1} \, dz + \int_{\ell_+} f(z) \, dz + \int_{\ell_+} \frac{f(z)}{e^{-2\pi i n z} - 1} \, dz . $$
Cauchy teoremi ve periyot gereğince $f$'nin $\ell_+$ üzerindeki integrali $\int_0^1 f(x) \, dx$'tir. Öteki iki integralde paydanın mutlak değeri en az $e^{2\pi b n} - 1$'dir ve yolların uzunluğu 1'dir. Demek ki fark en çok $2M / (e^{2\pi b n} - 1)$'dir. $b \to a$ alın.
:::

Doğru basamakların sayısı $n$ ile orantılıdır. $n$ iki katına çıkarsa sınırın yaklaşık karesi alınır. $w = e^{2\pi i z}$ değişkeniyle şerit, birim çemberin çevresinde bir halkadır ve düğümler $n$. dereceden birim köklerdir. Bir diskte holomorf olan fonksiyonlar için N5'te @prop:cif-trapezoid-error içinde benzer bir sonuç vardır.

::: example ex:eums-periodic-cosine (Hızlı ve yavaş bir durum)
$f(x) = \frac{1}{2 + \cos 2\pi x}$ olsun. $[0, 1]$ üzerindeki integrali $\frac{1}{\sqrt 3} = 0.5773502692$'dir. Kutuplar $\cos 2\pi z = -2$'de, yani $k \in \mathbb{Z}$ ve $a = \frac{\ln(2 + \sqrt 3)}{2\pi} = 0.2096$ ile $z = \frac12 + k \pm i a$'dadır. Kural integrali şu miktarlarda aşar.

| $n$ | Kural | Kural eksi integral |
| --- | --- | --- |
| 4 | $0.5833333333$ | $6.0 \cdot 10^{-3}$ |
| 8 | $0.5773809524$ | $3.1 \cdot 10^{-5}$ |
| 16 | $0.5773502700$ | $8.2 \cdot 10^{-10}$ |

$e^{-2\pi a}$ sayısı $q = 2 - \sqrt 3 = 0.268$'dir ve çift $n$ için fark $\frac{2}{\sqrt 3} \cdot \frac{q^n}{1 - q^n}$'dir. Bu, $f(x) = \frac{1}{\sqrt 3} \sum_k (-q)^{|k|} e^{2\pi i k x}$ Fourier serisinden çıkar. $n$, $k$'yi bölerse $n$ noktalı kural $e^{2\pi i k x}$'i 1'den ayıramaz, dolayısıyla bütün bu $k$'lerin katsayılarını toplar. Şerit, $f$'nin sınırlı olmadığı kutuplarda biter. Demek ki teorem her daha küçük $a$ için uygulanır ve $q^n$ kesin büyüklüğü daha büyük bir $a$'nın mümkün olmadığını gösterir.
:::

@fig:eums-trapezoid bu fonksiyonu $[0, 1]$ üzerinde $e^x$ ile karşılaştırır. $e^x$ için kuralın $\frac{1}{12 n^2} (e - 1)$ düzeltmesi vardır ve $n$ iki katına çıkınca hatası yalnızca dörtte birine iner.

::: figure fig:eums-trapezoid {fig=n23-eums-trapezoid width=0.8}
$1/(2 + \cos 2\pi x)$ (noktalar) ve $e^x$ (daireler) için $[0, 1]$ üzerinde $n$ aralıklı yamuk kuralının mutlak hatası. Hata ölçeği logaritmiktir ve $n$, 2'den 24'e gider. Birinci fonksiyonun noktaları bir doğruya yakındır. $n = 24$'te hatalar $2.2 \cdot 10^{-14}$ ve $2.5 \cdot 10^{-4}$'tür.
:::

## Bütün doğru üzerinde kural

$\mathbb{R}$ üzerindeki bir integralin uçları yoktur ve yine düzeltme yoktur. İspat aynıdır, ama @fig:eums-contour içindeki dikdörtgen uzar ve düşey kenarların başka bir nedenle yok olması gerekir.

::: figure fig:eums-contour {fig=n23-eums-contour width=0.9}
Yamuk kuralının ispatındaki kontur. $f$ fonksiyonu $\operatorname{Im} z = \pm a$ kesikli doğruları arasında holomorftur. Dikdörtgenin yatay kenarları, $b < a$ ile, $\operatorname{Im} z = \pm b$ üzerindedir. $1/(e^{2\pi i z/h} - 1)$'in kutupları $kh$ düğümlerindedir ve düşey kenarlar iki düğümün tam ortasından geçer.
:::

::: theorem thm:eums-trapezoid-line (Doğru üzerinde yamuk kuralı) {lean="none: Mathlib has only the bound with the second derivative, trapezoidal_error_le_of_c2"}
$a > 0$ ve $M \ge 0$ olsun; $f$, $|\operatorname{Im} z| < a$ şeridinde holomorf olsun. Her $b \in (0, a)$ için, $|x| \to \infty$ iken, $|y| \le b$ üzerinde düzgün olarak $f(x + iy) \to 0$ olsun. $|b| < a$ olan her gerçek $b$ için $\int_{-\infty}^{\infty} |f(x + ib)| \, dx \le M$ olsun. O zaman her $h > 0$ için $\sum_{k=-K}^{L} f(kh)$ toplamlarının $K, L \to \infty$ iken limiti vardır ve
$$ \Big| h \sum_{k=-\infty}^{\infty} f(kh) - \int_{-\infty}^{\infty} f(x) \, dx \Big| \le \frac{2M}{e^{2\pi a / h} - 1} . $$ {#eq:eums-trapezoid-line}
:::

::: proof
$0 < b < a$ olsun ve $R$, düşey kenarları $\operatorname{Re} z = -(K + \frac12) h$ ve $\operatorname{Re} z = (L + \frac12) h$ üzerinde, yatay kenarları $\operatorname{Im} z = \pm b$ üzerinde olan dikdörtgen olsun. $g(z) = \frac{1}{e^{2\pi i z/h} - 1}$ fonksiyonunun her $kh$ düğümündeki rezidüsü $\frac{h}{2\pi i}$'dir. Demek ki
$$ h \sum_{k=-K}^{L} f(kh) = \oint_{\partial R} f(z) \, g(z) \, dz . $$
*Düşey kenarlar.* Orada $e^{2\pi i z/h} = -e^{-2\pi \operatorname{Im} z / h}$ negatiftir, dolayısıyla $|g(z)| \le 1$'dir. Uzunluk $2b$'dir ve düzgün olarak $f \to 0$'dır. Demek ki $K, L \to \infty$ iken bu integraller 0'a yakınsar.

*Yatay kenarlar.* Alt kenar üzerinde $|g(z)| \le \frac{1}{e^{2\pi b/h} - 1}$'dir. Üst kenar üzerinde yeniden @eq:eums-two-sides özdeşliğini kullanırız. Bütün doğrular üzerindeki integraller hipotez gereği mutlak yakınsar. Demek ki limit vardır ve
$$ h \sum_{k=-\infty}^{\infty} f(kh) = \int_{\operatorname{Im} z = -b} f(z) g(z) \, dz + \int_{\operatorname{Im} z = b} f(z) \, dz + \int_{\operatorname{Im} z = b} \frac{f(z)}{e^{-2\pi i z/h} - 1} \, dz . $$
Birinci ve son integral mutlak değerce en çok $\frac{M}{e^{2\pi b/h} - 1}$'dir. Ortadaki $\int_{-\infty}^{\infty} f(x) \, dx$'tir. Gerçekten de $R$'nin üst yarısı için Cauchy teoremi gereğince ikisinin farkı, $f$'nin iki kısa düşey kenar üzerindeki integrallerinin limitidir ve bunlar 0'a yakınsar. $b \to a$ alın.
:::

::: remark rem:eums-line-hypotheses (Hipotezler)
İntegraller için sınır birinci hipotezi zaten içerir ve toplamın mutlak yakınsamasını sağlar. $|b| < a$ ve $0 < \rho < a - |b|$ olsun. $\operatorname{Im} z = b$ olan bir noktadaki $f(z)$ değeri, $f$'nin merkezi $z$ ve yarıçapı $\rho$ olan disk üzerindeki ortalamasıdır. Demek ki $|f(z)|$, en çok $\frac{1}{\pi \rho^2}$ çarpı $|f|$'nin bu disk üzerindeki integralidir ve $|f|$'nin bütün şerit üzerindeki integrali en çok $2aM$'dir. Uygulamalarda iki hipotezi de kontrol etmek kolaydır, bu yüzden onları tutarız.
:::

::: example ex:eums-gauss-rule (Gauss fonksiyonu)
$f(z) = e^{-z^2}$ olsun. $|f(x + ib)| = e^{b^2 - x^2}$'dir, dolayısıyla $\int |f(x + ib)| \, dx = \sqrt\pi \, e^{b^2}$'dir ve $M = \sqrt\pi \, e^{a^2}$ ile her $a > 0$ alınabilir. Sınır yaklaşık $2 \sqrt\pi \, e^{a^2 - 2\pi a/h}$'dir ve en iyi seçim $a = \frac\pi h$'dir. O zaman
$$ \Big| h \sum_{k=-\infty}^{\infty} e^{-k^2 h^2} - \sqrt\pi \Big| \le \frac{2 \sqrt\pi \, e^{-\pi^2/h^2}}{1 - e^{-2\pi^2/h^2}} . $$ {#eq:eums-gauss-rule}
$h = 1$ için toplam $1.7726372048$'dir ve $\sqrt\pi = 1.7724538509$'dur. Kural integrali $1.83354 \cdot 10^{-4}$ aşar; $2 \sqrt\pi \, e^{-\pi^2} = 1.83354 \cdot 10^{-4}$ de aynıdır. $|k| \le 3$ olan yedi terim bu sonucu yedi basamağa kadar verir. $h = \frac12$ için fark $2.5 \cdot 10^{-17}$'dir.
:::

Örnekteki uyuşmanın bir nedeni vardır. $x \mapsto h f(hx)$ fonksiyonu için Poisson toplama formülü (@thm:psum-poisson) gereğince $h \sum_k f(kh)$ toplamı, $\hat f(\xi) = \int f(x) e^{-2\pi i x \xi} dx$ olmak üzere, $\sum_k \hat f(k/h)$'dir. $k = 0$ terimi integraldir. Demek ki hata, $\pm\frac1h, \pm\frac2h, \dots$ noktalarındaki Fourier dönüşümünden gelir. Gauss fonksiyonu için $\hat f(\xi) = \sqrt\pi \, e^{-\pi^2 \xi^2}$'dir ve $k = \pm 1$ olan iki terim $2\sqrt\pi \, e^{-\pi^2/h^2}$ verir. Geniş bir şeritte holomorf olan bir fonksiyonun hızlı azalan bir Fourier dönüşümü vardır ve bu, teoremi görmenin ikinci bir yoludur.

$\mathbb{R}$ üzerinde yavaş azalan bir fonksiyon için değişken değiştirmek çoğu zaman yardım eder. $x = \sinh u$ ile $\frac{1}{1 + x^2}$'nin integrali, üstel olarak azalan $\frac{1}{\cosh u}$'nun integraline dönüşür ve kural az düğümle kullanılabilir. Sayısal integrasyon için birçok program bu fikri kullanır [@trefethenweideman2014].

::: check chk:eums-trapezoid
1. $[0, 1]$ üzerinde $f(x) = \cos^2 3\pi x$ için $n = 3$ ile kural hangi değeri verir? Bu neden @thm:eums-trapezoid-periodic ile çelişmez?
2. $f(x) = \frac{1}{\cosh x}$ için $f$'nin holomorf olduğu en geniş şeridi bulun. $h = \frac12$ için hatanın hangi büyüklükte olmasını beklersiniz?
3. @fig:eums-contour içindeki düşey kenarların neden bir düğümün yakınından geçmemesi gerektiğini açıklayın.
:::
