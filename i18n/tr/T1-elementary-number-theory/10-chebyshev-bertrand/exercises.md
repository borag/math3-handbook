---
title: Alıştırmalar
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/exercises.md
source_hash: "aa199dd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cheb-small-values {level=1}
$\pi(30)$, $\theta(30)$ ve $\psi(30)$ değerlerini hesaplayın. $\theta$ ve $\psi$ değerlerini tam sayıların logaritmaları olarak verin. $e^{\psi(30)}$ sayısının $1, 2, \dots, 30$ sayılarının en küçük ortak katı olduğunu kontrol edin.
:::

::: exercise exr:cheb-legendre-guess {level=1}
$x = 10^3$, $10^6$ ve $10^9$ için $\pi(x)$ değerini $x/\log x$ ile ve Legendre'ın $x/(\log x - 1.08366)$ ifadesiyle karşılaştırın. @sec:cheb-counting kısmındaki değerleri kullanın. Hangisi daha yakındır ve $10^9$ için bağıl hatalar nedir?
:::

::: exercise exr:cheb-factorial-zeros {level=1}
$1000!$ sayısı kaç sıfırla biter? $v_7(1000!)$ değerini @thm:cheb-legendre-formula teoremindeki iki biçimle de hesaplayın.
:::

::: exercise exr:cheb-legendre-digits {level=2}
$v_2(n!) = n - s_2(n)$ olduğunu gösterin. Buradan $n \geq 1$ için $2^n \nmid n!$ olduğunu ve $v_2(n!) = n - 1$ eşitliğinin ancak ve ancak $n$ bir 2 kuvveti ise sağlandığını çıkarın.
:::

::: exercise exr:cheb-kummer-rows {level=2}
@prop:cheb-kummer önermesini kullanarak Pascal üçgeninin $n$. satırında tam olarak $2^{s_2(n)}$ elemanın tek sayı olduğunu gösterin. Hangi satırlarda bütün elemanlar tek sayıdır? 30. ve 31. satırlar için bu sayıları @fig:cheb-kummer içindeki resimde kontrol edin.
:::

::: exercise exr:cheb-central-lower {level=2}
$n \geq 1$ için $\binom{2n}{n} \geq 4^n/(2\sqrt n)$ eşitsizliğini tümevarımla ispat edin. Sonucu @prop:cheb-central-bounds ile karşılaştırın.
:::

::: exercise exr:cheb-lcm {level=2}
$n \geq 1$ için $\psi(n) = \log \operatorname{lcm}(1, 2, \dots, n)$ olduğunu gösterin. Sonra @prop:cheb-central-primes önermesini kullanarak $\binom{2n}{n}$ sayısının $\operatorname{lcm}(1, \dots, 2n)$ sayısını böldüğünü gösterin ve $\psi(2n) \geq n \log 4 - \log 2n$ eşitsizliğini çıkarın.
:::

::: exercise exr:cheb-theta-pi {level=3}
$\pi(x) \log x / x \to 1$, $\theta(x)/x \to 1$ ve $\psi(x)/x \to 1$ önermelerinin denk olduğunu gösterin. İpucu: $0 < \varepsilon < 1$ için $(x^{1 - \varepsilon}, x]$ aralığındaki asallar $\theta(x) \geq (1 - \varepsilon) \log x \, \bigl(\pi(x) - x^{1 - \varepsilon}\bigr)$ eşitsizliğini verir.
:::

::: exercise exr:cheb-nth-prime {level=3}
$p_k$, $k$. asal olsun. @thm:cheb-bounds teoremini kullanarak her $k \geq 2$ için $a\, k \log k \leq p_k \leq b\, k \log k$ eşitsizliğini sağlayan $a, b > 0$ sabitlerinin var olduğunu gösterin.
:::

::: exercise exr:cheb-factorial-square {level=2}
@thm:cheb-bertrand teoremini kullanarak $n \geq 2$ için $n!$ sayısının tam kare olmadığını gösterin.
:::

::: exercise exr:cheb-harmonic-integer {level=2}
$n \geq 2$ için $1 + \frac12 + \cdots + \frac1n$ sayısının bir tam sayı olmadığını gösterin. İpucu: $n/2 < p \leq n$ koşulunu sağlayan bir $p$ asalı alın ve toplamı $\operatorname{lcm}(1, \dots, n)$ ile çarpın.
:::

::: exercise exr:cheb-erdos-reciprocals {level=3}
Bu, $\sum 1/p$ toplamının ıraksadığına dair Erdős'ün ispatıdır [@erdos1938]. Toplamın yakınsadığını varsayın ve $\sum_{i > k} 1/p_i < 1/2$ olacak biçimde bir $k$ seçin. $n \leq N$ olan sayılardan $N/2$'den azının $i > k$ için bir $p_i$ asal çarpanına sahip olduğunu gösterin. $n = r s^2$ yazarak ($r$ karesiz), $n \leq N$ olan sayılardan en çok $2^k \sqrt N$ tanesinin bütün asal çarpanlarının $p_1, \dots, p_k$ arasında olduğunu gösterin. $N = 4^{k + 1}$ alarak bir çelişkiye ulaşın.
:::

::: exercise exr:cheb-cyclotomic-compute {level=1}
$\Phi_8$, $\Phi_9$, $\Phi_{10}$ ve $\Phi_{12}$ polinomlarını hesaplayın. $\Phi_9(x) = \Phi_3(x^3)$ ve $\Phi_{10}(x) = \Phi_5(-x)$ eşitliklerini kontrol edin.
:::

::: exercise exr:cheb-run-proof {level=1}
@thm:cheb-primes-one-mod-n ispatını $n = 4$ için boş listeden başlayarak $k = 1$ ile iki adım boyunca çalıştırın. Sonra $n = 3$ ve $n = 5$ için bir adım çalıştırın.
:::

::: exercise exr:cheb-five-mod-six {level=2}
$p \equiv 5 \pmod 6$ olan sonsuz sayıda $p$ asalı bulunduğunu gösterin. İpucu: $6 p_1 \cdots p_r - 1$ sayısını düşünün. Bu akıl yürütme $1 \pmod 6$ sınıfı için neden işlemez?
:::

::: exercise exr:cheb-chebyshev-source {level=4 source=chebyshev1852}
Chebyshev, $T(x) = \log \lfloor x \rfloor !$ ile ve $U(x) = T(x) + T(x/30) - T(x/2) - T(x/3) - T(x/5)$ ile çalıştı. $T(x) = \sum_{n \leq x} \psi(x/n)$ olduğunu gösterin. $\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$ eşitsizliğinin neden geçerli olduğunu açıklayın. $A = \log\bigl(2^{1/2} 3^{1/3} 5^{1/5} 30^{-1/30}\bigr)$ olmak üzere $U(x) = Ax + O(\log x)$ tahmininin @rem:cheb-chebyshev-constants açıklamasındaki sabitleri nasıl verdiğini gösterin.
:::

::: exercise exr:cheb-gaps-compute {level=2 compute=true}
$\pi(10^9)$ değerini hesaplamak için Go dilindeki `Pi` fonksiyonunu kullanın. Sonra $10^6$'dan küçük ardışık asallar arasındaki en uzun boşluğu bulun. $1000 \leq n \leq 10^6$ olan her $n$ için $p$, $p > n$ koşulunu sağlayan en küçük asal olsun. $(p - n)/n$ oranının en büyük değerini bulun ve onu Bertrand postulatındaki $p \leq 2n$ sınırıyla karşılaştırın.
:::
