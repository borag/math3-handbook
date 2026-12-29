---
title: Ters dönüşüm ve Parseval formülü
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/03-melh-inversion.md
source_hash: "91d7b1c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ters dönüşüm teoremi

@eq:melh-fourier sayesinde Fourier dönüşümü hakkında bildiklerimizi kullanabiliriz. Yapılacak tek iş, $2\pi$ çarpanını ve $x^{-c}$ kuvvetini izlemektir.

::: theorem thm:melh-inversion (Mellin ters dönüşüm teoremi) {lean="none: Mathlib has the theorem as mellinInv_mellin_eq; the tie comes with the Lean file of the volume"}
$c$ gerçek olsun. $f$, $(0, \infty)$ üzerinde sürekli ve $\int_0^\infty |f(x)| \, x^{c-1} \, dx < \infty$ olsun, ayrıca $\int_{-\infty}^\infty |f^*(c + it)| \, dt < \infty$ olsun. O zaman her $x > 0$ için
$$ f(x) = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} f^*(s) \, x^{-s} \, ds . $$ {#eq:melh-inversion}
:::

::: proof
$h_c(u) = f(e^{-u}) e^{-cu}$ fonksiyonu süreklidir. $x = e^{-u}$ ile $\int |h_c(u)| \, du = \int_0^\infty |f(x)| x^{c-1} \, dx < \infty$'dur. @eq:melh-fourier gereğince $\hat h_c(\xi) = f^*(c + 2\pi i\xi)$'dir ve bu, $\xi$'ye göre integrallenebilirdir. Demek ki @thm:ftr-inversion teoreminin 2. maddesi her $u$'da geçerlidir:
$$ f(e^{-u}) \, e^{-cu} = \int_{-\infty}^\infty f^*(c + 2\pi i\xi) \, e^{2\pi i u\xi} \, d\xi = \frac{1}{2\pi} \int_{-\infty}^\infty f^*(c + it) \, e^{iut} \, dt . $$
$e^{cu} = x^{-c}$ ile çarpar ve $e^{iut} = x^{-it}$'yi kullanırız. $s = c + it$, $ds = i \, dt$ ile bu @eq:melh-inversion eşitliğidir.
:::

Bu ifade için de, daha zayıf koşullu biçimleri için de **Mellin ters dönüşüm teoremi** (Mellin inversion theorem) adı kullanılır. $f^*$ doğru üzerinde integrallenebilir değilse, @thm:lopc-bromwich teoremindeki gibi, yakınında $f$'nin sınırlı değişimli olduğu noktalarda $|t| \le T$ üzerindeki integrallerin limiti alınabilir. Teoremin bir sonucu şudur: bir $\operatorname{Re} s = c$ doğrusu üzerinde dönüşümleri aynı olan iki sürekli fonksiyon eşittir. Farklarının dönüşümü 0'dır ve bu integrallenebilirdir.

::: example ex:melh-gamma-inversion (Bir doğru üzerindeki integral olarak üstel fonksiyon)
$f(x) = e^{-x}$ ve $c > 0$ olsun. @cor:eums-vertical gereğince $\Gamma(c + it)$, $|t|^{c - 1/2} e^{-\pi|t|/2}$ gibi azalır, dolayısıyla integrallenebilirdir ve
$$ e^{-x} = \frac{1}{2\pi i} \int_{c - i\infty}^{c + i\infty} \Gamma(s) \, x^{-s} \, ds \qquad (x > 0, \; c > 0) . $$ {#eq:melh-exp-line}
İntegrand beklenebileceğinden çok daha küçüktür. $x = 1$ ve $c = 1$ için $|t| \le 10$ olan parça, $e^{-1}$'i $10^{-6}$'dan küçük bir hatayla verir.
:::

## Parseval formülü

Fourier dönüşümü $L^2(\mathbb{R})$ üzerinde bir limit olarak tanımlanır. Bu, @eq:melh-transform integrali hiçbir noktada yakınsamak zorunda olmayan fonksiyonlar için de bir Mellin dönüşümü verir.

::: theorem thm:melh-parseval (Parseval formülü) {lean="none: Mathlib has Plancherel's theorem for the Fourier transform but not for mellin"}
$c$ gerçek olsun ve $f$, $(0, \infty)$ üzerinde ölçülebilir ve $\int_0^\infty |f(x)|^2 x^{2c-1} \, dx < \infty$ olsun. O zaman
$$ t \mapsto \int_{1/N}^{N} f(x) \, x^{c + it - 1} \, dx \qquad (N = 1, 2, 3, \dots) $$ {#eq:melh-truncated}
fonksiyonları $L^2(\mathbb{R})$'de, $f^*(c + it)$ dediğimiz bir fonksiyona yakınsar ve
$$ \int_0^\infty |f(x)|^2 \, x^{2c-1} \, dx = \frac{1}{2\pi} \int_{-\infty}^\infty |f^*(c + it)|^2 \, dt . $$ {#eq:melh-parseval}
$f(x) x^{c-1}$ ayrıca $(0, \infty)$ üzerinde integrallenebilirse, bu $f^*(c + it)$ hemen her yerde @eq:melh-transform integralinin değeridir.
:::

::: proof
$h(u) = f(e^{-u}) e^{-cu}$ olsun. $x = e^{-u}$ ile $\int |h(u)|^2 \, du = \int_0^\infty |f(x)|^2 x^{2c-1} \, dx$'tir. Demek ki $h \in L^2(\mathbb{R})$'dir. $h_N$, $[-\ln N, \ln N]$ üzerinde $h$, başka yerde 0 olsun. $h_N$, $L^1 \cap L^2$'dedir ve @thm:mct-dominated gereğince $L^2(\mathbb{R})$'de $h_N \to h$'dir. @eq:melh-fourier içindeki gibi, @eq:melh-truncated fonksiyonu $\hat h_N(\frac{t}{2\pi})$'dir. @thm:plch-plancherel gereğince $\hat h_N$, $L^2(\mathbb{R})$'de $\mathcal{F}h$ Plancherel dönüşümüne yakınsar ve $\int |\mathcal{F}h(\xi)|^2 \, d\xi = \int |h(u)|^2 \, du$'dur. $\xi = \frac{t}{2\pi}$ ile bu @eq:melh-parseval eşitliğidir.

$h$ integrallenebilirse de, aynı teoremin ikinci kısmı gereğince, hemen her yerde $\mathcal{F}h = \hat h$'dir.
:::

Her üniter operatör için olduğu gibi, iki fonksiyonlu bir biçim vardır. $f$ ve $g$ koşulu aynı $c$ ile sağlarsa
$$ \int_0^\infty \overline{f(x)} \, g(x) \, x^{2c-1} \, dx = \frac{1}{2\pi} \int_{-\infty}^\infty \overline{f^*(c + it)} \, g^*(c + it) \, dt . $$ {#eq:melh-parseval-two}

::: example ex:melh-parseval (Sabitlerin bir kontrolü)
$f(x) = e^{-x}$ ve $c = \frac12$ olsun. @eq:melh-parseval eşitliğinin sol tarafı $\int_0^\infty e^{-2x} \, dx = \frac12$'dir. Sağda @thm:gz-reflection, $|\Gamma(\frac12 + it)|^2 = \Gamma(\frac12 + it) \Gamma(\frac12 - it) = \frac{\pi}{\cosh \pi t}$ verir. $\int_{-\infty}^\infty \frac{dt}{\cosh \pi t} = 1$ olduğundan sağ taraf $\frac{1}{2\pi} \cdot \pi = \frac12$'dir.
:::

::: check chk:melh-inversion
1. $\operatorname{Re} s = \frac12$ doğrusu üzerinde ve $\operatorname{Re} s = -\frac12$ doğrusu üzerinde $\frac{\pi}{\sin \pi s}$'ye hangi fonksiyonlar aittir?
2. $f(x) = \frac{1}{1 + x}$, @thm:melh-parseval teoreminin koşulunu hangi $c$'ler için sağlar? @thm:melh-inversion teoreminin birinci koşulunu hangi $c$'ler için sağlar?
3. $(0, 1]$ üzerinde $f = 1$ ve $(1, \infty)$ üzerinde $f = 0$ olan fonksiyon için, $\operatorname{Re} s > 0$ iken, $f^*(s) = \frac1s$'dir. @thm:melh-inversion teoreminin hangi koşulu sağlanmaz ve $c = 1$ için @thm:melh-parseval teoreminin hangi formülünü elde edersiniz?
:::
