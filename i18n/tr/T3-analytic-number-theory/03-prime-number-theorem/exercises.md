---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/03-prime-number-theorem/exercises.md
source_hash: "d26def6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anpt-prime-sum {level=1}
$\sum_{p \le x} p \sim \frac{x^2}{2 \log x}$ olduğunu gösterin.
:::

::: exercise exr:anpt-log-square {level=1}
$x \ge 2$ için $\int_2^x \frac{dt}{\log^2 t} = \frac{x}{\log^2 x} + O\big( \frac{x}{\log^3 x} \big)$ olduğunu gösterin.
:::

::: exercise exr:anpt-doubling {level=1}
$\pi(2x) - \pi(x) \sim \pi(x)$ olduğunu gösterin.
:::

::: exercise exr:anpt-powers-of-two {level=1}
Yeterince büyük bütün $n$'ler için $p_n$ ile $p_{n + 1}$ arasında 2'nin bir kuvveti var mıdır?
:::

::: exercise exr:anpt-transfer-log {level=2}
$x \ge 2$ için $\psi(x) = x + O\big( \frac{x}{\log^2 x} \big)$ olsun. $\pi(x) = \operatorname{li}(x) + O\big( \frac{x}{\log^3 x} \big)$ olduğunu gösterin.
:::

::: exercise exr:anpt-minus-one {level=2}
Bölüm 7, $\pi(x) = \operatorname{li}(x) + O\big( \frac{x}{\log^3 x} \big)$'ten fazlasını gösterir. Burada bunu varsayın ve $a$ gerçek bir sayı olsun.

1. Yeterince büyük $x$ için $\pi(x) - \frac{x}{\log x - a} = (1 - a) \frac{x}{\log^2 x} + O_a\big( \frac{x}{\log^3 x} \big)$ olduğunu gösterin. En iyisi hangi $a$'dır?
2. $x = 10^6$ ve $10^{12}$ için $a = 1$'i Legendre'ın $a = 1.08366$ değeriyle karşılaştırın.
:::

::: exercise exr:anpt-dense {level=2}
$p$ ve $q$ asalları ile $\frac pq$ kesirlerinin pozitif gerçek sayılarda yoğun olduğunu gösterin.
:::

::: exercise exr:anpt-reciprocal-log {level=2}
1. $\sum_p \frac{1}{p \log p}$'nin yakınsadığını gösterin.
2. $p > x$ olan parçanın $\sim \frac{1}{\log x}$ olduğunu gösterin. $10^7$'ye kadar toplam $1.5746$'dır. Bütün toplamı kestirin.
:::

::: exercise exr:anpt-mobius-to-psi {level=2}
$M(x) = o(x)$ olduğunu varsayın. $\psi(x) \sim x$'i @eq:anpt-mobius-bridge ve @lem:ands-hyperbola ile ispatlayın. İpucu: önce, sabit tutulan bir $z$ ile $b \le z$ alın.
:::

::: exercise exr:anpt-k-primes {level=2}
$k \ge 1$ sabit tutulsun ve $\pi_k(x)$, $k$ asalın çarpımı olan $n \le x$'lerin sayısı olsun; eşit asallara izin verilir. $\pi_k(x) \sim \frac{x\, (\log \log x)^{k - 1}}{(k - 1)!\, \log x}$ olduğunu gösterin.

İpucu: en büyük $q$ asalı ile $n = mq$ yazın ve $\frac xm \ge x^{1/k}$ olduğunu gösterin.
:::

::: exercise exr:anpt-newman-power {level=3}
$a_n \to 0$ olsun ve $\lvert w \rvert < 1$ için $f(w) = \sum_{n = 0}^\infty a_n w^n$ olsun. $f$'nin, açık birim diski ve 1 noktasını içeren bir açık küme üzerinde holomorf bir fonksiyona genişlediğini varsayın. $\sum a_n$'nin $f(1)$'e yakınsadığını gösterin.

İpucu: küçük bir $\lvert w - 1 \rvert = R$ çemberini ve $w^{-N} \frac{(w - w_+)(w - w_-)}{R^2}$ çarpanını kullanın; burada $w_+$ ve $w_-$, bu çemberin $\lvert w \rvert = 1$ olan noktalarıdır.
:::

::: exercise exr:anpt-liouville {level=3}
@exr:ands-squarefree-series alıştırmasındaki gibi $\lambda(n) = (-1)^{\Omega(n)}$ ve $L(x) = \sum_{n \le x} \lambda(n)$ olsun. $L(x) = o(x)$'i iki yolla gösterin: @thm:anpt-tauberian ile, bir de $\lambda(n) = \sum_{d^2 \mid n} \mu(\frac{n}{d^2})$ ve $M(x) = o(x)$ ile.
:::

::: exercise exr:anpt-one-sided {level=3}
$a_n$, $F$ ve $c$, (b) maddesinin koşulu olmadan @thm:anpt-tauberian teoreminin varsayımlarını sağlasın.

1. Bütün $a_n$'ler gerçek ve $a_n \ge -1$ ise $\frac{A(x)}{x} \to c$ olduğunu gösterin.
2. Bütün $n$'ler için $\lvert a_n \rvert \le K$ olan karmaşık $a_n$'ler için aynısını gösterin.
3. @ex:anpt-signs hangi koşulu bozar?
:::

::: exercise exr:anpt-ordered-products {level=3}
$h(n)$, @sec:anpt-wiener-ikehara kısmındaki sıralı çarpımların sayısı ve $F(s) = \sum h(n) n^{-s}$ olsun.

1. Tam olarak bir gerçek $\rho > 1$ için $\zeta(\rho) = 2$ olduğunu ve $\sigma > \rho$ için $F(s) = \frac{1}{2 - \zeta(s)}$ olduğunu gösterin.
2. Gerçek $t \ne 0$ için $\zeta(\rho + it) \ne 2$ olduğunu gösterin. İpucu: $n = 2$ ve $n = 3$'e bakın.
3. $\sum_{n \le x} h(n) \sim C x^\rho$ sonucunu çıkarın ve $C$'yi bulun.
:::

::: exercise exr:anpt-elementary {level=4 source=selberg1949}
Elementer ispatı tamamlayın. $R(x) = \psi(x) - x$ ve $V(u) = e^{-u} R(e^u)$ olsun.

1. $\lvert R(x) \rvert \log^2 x \le \sum_{n \le x} \Lambda_2(n)\, \lvert R(\frac xn) \rvert + O(x \log x)$ olduğunu gösterin. @eq:anpt-selberg-lambda eşitliğini $x$'te ve bütün $\frac xm$'lerde kullanın.
2. $\Lambda_2(n)$'nin yerine $2 \log n$, toplamın yerine de bir integral koyun: $\xi \ge 1$ için $\xi^2 \lvert V(\xi) \rvert \le 2 \int_0^\xi (\xi - u)\, \lvert V(u) \rvert\, du + O(\xi)$.
3. $\big\lvert \int_a^b V(u)\, du \big\rvert$'nun $0 \le a < b$ için sınırlı olduğunu gösterin. $0 \le v \le \log 2$ ve $u \ge 1$ için $\lvert V(u + v) \rvert \le \lvert V(u) \rvert + v + O(\frac1u)$ olduğunu gösterin.
4. $\alpha = \limsup \lvert V(u) \rvert$ olsun. $\alpha > 0$'ın bir çelişki verdiğini gösterin.
5. Kaynağı ve [@erdos1949]'u okuyun. Adımlarınızın her biri nerede geçiyor?
:::

::: exercise exr:anpt-zagier {level=4 source=zagier1997}
1. Kaynakta altı adım ve bir analitik teorem vardır. Bunların her birini bu kitapta bulun.
2. Kaynak, $-\frac{\zeta'(s)}{\zeta(s)}$'nin yerine $\sum_p \frac{\log p}{p^s}$'yi kullanır. Farkın $\sigma > \frac12$ için holomorf olduğunu gösterin.
3. Kaynak $\zeta(1 + it) \ne 0$'ı bir dördüncü kuvvetle gösterir. Bunu ayrıntısıyla yazın ve $3 + 4 \cos \alpha + \cos 2\alpha \ge 0$ ile karşılaştırın.
4. Kaynak, konturun $\pm iR$ yakınındaki parçasını nasıl ele alır? Eksik ayrıntıyı ekleyin.
:::

::: exercise exr:anpt-count-program {level=2 compute=true}
@alg:anpt-prime-count algoritmasını bir program olarak yazın, @sec:anpt-opening kısmındaki tabloyla test edin ve $\pi(10^{10})$'u hesaplayın. $x = 10^8$ ve $x = 10^{10}$ için çıkarmaları sayın.
:::

::: exercise exr:anpt-lean {level=2 lean=true}
Mathlib'de asal sayı teoremi `Chebyshev.isEquivalent_theta_id` olarak, $\psi(x) - \theta(x)$ için bir sınır da `Chebyshev.abs_psi_sub_theta_le_sqrt_mul_log` olarak vardır. $\theta(x) \sim x$'in $\psi(x) \sim x$ verdiğini Lean'de ispatlayın.
:::

## Konuşalım

- Asalların teker teker nasıl düzensiz, ortalamada ise nasıl düzenli olabildiğini bir arkadaşınıza açıklayın.
- Bir seminerde ispat için on dakikanız var. Hangi adımı eksiksiz gösterirsiniz, hangi adımları yalnızca ifade edersiniz?
- Proje: $4n + 1$ biçimindeki asalları ya da $p, p + 2$ asal ikililerini alın. Gauss'un yaptığı gibi bir yoğunluk tahmin edin ve onu bir programla test edin. Tahminlerinizden hangilerini bu bölümün yöntemleri ispatlayabilir?
