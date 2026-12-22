---
title: "Değişkenlerine ayırma"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/07-fpde-n4-link.md
source_hash: "edc9b0c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir aralıkta aynı yöntem {#sec:fpde-link-n4 link=N4}

$[0, 1]$ üzerinde, iki uçta da $u = 0$ ile, N4, $u_t = u_{xx}$ denkleminin $X(x) \, T(t)$ biçimindeki çözümlerini arar. Bunlar $k = 1, 2, \dots$ olmak üzere $e^{-k^2 \pi^2 t} \sin k\pi x$'tir ve veriler sinüslere açılır (@eq:bvp-sine-coefficient):
$$ u(x, t) = \sum_{k \ge 1} b_k \, e^{-k^2 \pi^2 t} \sin k\pi x , \qquad f(x) = \sum_{k \ge 1} b_k \sin k\pi x . $$
Dalgalar için $\sin k\pi x$'in çarpanı $\cos k\pi t$'dir. Katsayıları değişken olan bir operatör için sinüsler yerlerini operatörün özfonksiyonlarına bırakır (@thm:strm-expansion).

Doğrunun yapısı aynıdır. $e^{2\pi i x \xi}$ fonksiyonu, $-4\pi^2 \xi^2$ özdeğeriyle, $\frac{d^2}{dx^2}$'nin bir özfonksiyonudur ve @thm:ftr-inversion, $f$'yi bir toplam yerine bu fonksiyonların bir integrali olarak yazar. Bu fonksiyonlar $L^2(\mathbb{R})$'de değildir, dolayısıyla yakınsaklık kendi teoremlerini gerektirir.

$f$'yi, tek fonksiyon olacak biçimde, periyodu $2$ olan bir fonksiyona genişletirsek, sinüs serisi onun Fourier serisidir. N4, @thm:strm-expansion teoreminin 3. maddesinde, $f$, $[0, 1]$ üzerinde $C^2$ sınıfından ve $f(0) = f(1) = 0$ ise serinin düzgün yakınsadığını ispatlar. Başka $f$'ler için Kısım 2.3'e (bir noktada), Kısım 2.5'e (ortalamalar için) ve Kısım 3.3'e ($L^2$'de), sinüs serileri için ise Kısım 2.9'a bakın. Kısım 4.5, çember üzerinde ısı denklemini $H_t$ çekirdeğiyle çözer ve Poisson toplama formülü iki çekirdeği birbirine bağlar: $H_t(\theta) = 2\pi \sum_{k \in \mathbb{Z}} K_t(\theta + 2\pi k)$. Çember üzerindeki ısı, doğru üzerindeki ısının çemberin çevresine sarılmış hâlidir ve @alg:fpde-heat algoritmasının hatası da budur.

N9 buradan bölgelere, kaynaklara ve enerji yöntemlerine devam eder.

::: check chk:fpde-link-n4
1. $[0, 1]$ üzerinde uçları sabit bir tel için $u_{tt} = u_{xx}$'tir. Bir sinüs serisi biçimindeki her çözümün $t$'ye göre $2$ periyotlu olduğunu gösterin.
2. Doğru üzerindeki hangi çarpan $e^{-k^2\pi^2 t}$ çarpanına karşılık gelir? Hangi $\xi$ frekanslarında okunur?
:::
