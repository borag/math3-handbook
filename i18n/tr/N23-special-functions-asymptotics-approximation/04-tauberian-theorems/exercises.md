---
title: "Alıştırmalar"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/exercises.md
source_hash: "19153210"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:taub-cosine {level=1}
$0 < \theta < 2\pi$ olsun; $a_0 = 0$ ve $n \ge 1$ için $a_n = \frac{\cos n\theta}{n}$ olsun.

1. $0 \le x < 1$ için $\sum_{n \ge 1} a_n x^n = -\frac12 \ln (1 - 2x \cos \theta + x^2)$ olduğunu gösterin.
2. $\sum_{n \ge 1} \frac{\cos n\theta}{n}$'nin $-\ln \big( 2 \sin \frac\theta2 \big)$'ye yakınsadığını çıkarın. Bu bölümün hangi teoremini kullanıyorsunuz ve @thm:taub-tauber-first neden yetmez?
3. $\theta = 0$ için ne olur?
:::

::: exercise exr:taub-shift {level=1}
$h \colon \mathbb{R} \to \mathbb{R}$ sınırlı ve $+\infty$'da yavaş azalan olsun.

1. Her gerçek $a$ için $x \mapsto h(x + a)$'nın sınırlı ve yavaş azalan olduğunu gösterin.
2. Bu türden iki fonksiyonun toplamının yine bu türden olduğunu gösterin.
3. $-h$'nin yavaş azalan olmadığı bir örnek verin. Sınırlı ve yavaş azalan iki fonksiyonun çarpımı yavaş azalan mıdır?
:::

::: exercise exr:taub-trapezoid-kernel {level=1}
1. $x \in \mathbb{R}$ ve $\lambda > 0$ için $\int_{-\lambda}^{\lambda} \big( 1 - \frac{|\xi|}{\lambda} \big) e^{2\pi i x \xi} \, d\xi$'yi hesaplayın ve sonucu $F_\lambda(x)$ ile karşılaştırın.
2. $x \ne 0$ için $V_r(x) = \frac{\cos 2\pi r x - \cos 4\pi r x}{2 \pi^2 r x^2}$ olduğunu gösterin. $V_r(0)$'ı ve $V_r(x) < 0$ olan bir nokta bulun.
3. $v \in L^1(\mathbb{R})$ için, $r > 0$ olan bir $[-r, r]$ aralığında $\hat v = 1$ olsun. Hemen her yerde $v \ge 0$ olmasının olanaksız olduğunu gösterin.
:::

::: exercise exr:taub-alternating {level=1}
$n \ge 0$ için $a_n = (-1)^n$ olsun.

1. $N \ge 1$ için $s_N - f(1 - \frac1N)$'yi hesaplayın ve $N \to \infty$ iken davranışını bulun.
2. @thm:taub-tauber-first ve @thm:taub-hardy-littlewood teoremlerinin varsayımlarından hangisi sağlanır, hangisi sağlanmaz?
3. $x \to 1-$ iken yine de $(1 - x) f'(x) \to 0$ olduğunu gösterin. @thm:taub-hardy-littlewood ispatının hangi adımı başarısız olur?
:::

::: exercise exr:taub-power-weight {level=2}
$\alpha > 0$ olsun, $n \ge 0$ için $d_n \ge 0$ olsun, $D(x) = \sum d_n x^n$, $0 \le x < 1$ için yakınsasın ve $x \to 1-$ iken $(1 - x)^\alpha D(x) \to A$ olsun. Amaç şudur:
$$ \frac{1}{N^\alpha} \sum_{n=0}^{N} d_n \to \frac{A}{\Gamma(1 + \alpha)} \qquad (N \to \infty) . $$

1. $0 < t < 1$ için $w(t) = \frac{1}{\Gamma(\alpha)} \big( \ln \frac1t \big)^{\alpha - 1}$ olsun. Her $m \ge 0$ tam sayısı için $\int_0^1 t^m w(t) \, dt = (m + 1)^{-\alpha}$ olduğunu ve her $q$ polinomu için $(1 - x)^\alpha \sum d_n x^n q(x^n) \to A \int_0^1 q(t) w(t) \, dt$ olduğunu gösterin.
2. İspatı @thm:taub-karamata teoremindeki gibi tamamlayın.
3. Sonucu $D(x) = (1 - x)^{-2}$ için kontrol edin.
:::

::: exercise exr:taub-cesaro {level=2}
$C \ge 0$ olmak üzere, $a_n$'ler bütün $n \ge 1$'ler için $n a_n \ge -C$ olan gerçek sayılar olsun. $\sigma_n = \frac{s_0 + \dots + s_n}{n + 1} \to s$ olsun. $s_n \to s$ olduğunu kuvvet serileri olmadan, doğrudan ispatlayın.

1. $\lambda > 1$ ve $m = \lfloor \lambda n \rfloor$ olsun. $s_k$'nin $n < k \le m$ üzerinden ortalamasının $n \to \infty$ iken $s$'ye yakınsadığını gösterin.
2. $s_n$'yi bu ortalamayla karşılaştırın ve $s_n$'nin üst limitinin en çok $s + C (\lambda - 1)$ olduğunu gösterin.
3. Alt limit için $\lfloor n/\lambda \rfloor < k \le n$ olan $k$ sayılarını kullanın.
:::

::: exercise exr:taub-fourier {level=2}
$f$, $[-\pi, \pi]$ üzerinde sınırlı $V$ değişimli karmaşık bir fonksiyon olsun ve $(-\pi, \pi]$'den $2\pi$ periyoduyla genişletilsin. $S_N(\theta) = \sum_{|n| \le N} \hat f(n) e^{i n \theta}$, Fourier serisinin kısmi toplamları olsun.

1. Fejér teoremi (@thm:fejr-fejer) ve @exr:taub-cesaro ile her $\theta$ için $S_N(\theta) \to \frac12 (f(\theta+) + f(\theta-))$ olduğunu gösterin.
2. Genişletilmiş $f$ ayrıca sürekli olsun. $S_N \to f$'nin düzgün olduğunu gösterin.
:::

::: exercise exr:taub-closure-l2 {level=2}
$k \in L^2(\mathbb{R})$ olsun ve $\hat k$, $L^2(\mathbb{R})$'deki Fourier dönüşümü olsun (@thm:plch-plancherel).

1. $k(\cdot - y)$, $y \in \mathbb{R}$, ötelemelerinin sonlu doğrusal birleşimlerinin ancak ve ancak hemen her $\xi$ için $\hat k(\xi) \ne 0$ ise $L^2(\mathbb{R})$'de yoğun olduğunu gösterin. Bütün ötelemelere dik olan bir $g$ fonksiyonu kullanın.
2. $k$, $[0, 1]$'in gösterge fonksiyonu olsun. Ötelemelerinin doğrusal birleşimleri $L^2(\mathbb{R})$'de yoğun mudur? $L^1(\mathbb{R})$'de yoğun mudur?
:::

::: exercise exr:taub-pi-psi {level=2}
$\vartheta(x) = \sum_{p \le x} \ln p$ olsun; burada $p$ asalları tarar. Asal sayı teoremini kullanmadan
$$ \frac{\psi(x)}{x} \to 1 , \qquad \frac{\vartheta(x)}{x} \to 1 , \qquad \frac{\pi(x) \ln x}{x} \to 1 $$
ifadelerinin denk olduğunu gösterin. Önce $x \ge 1$ için $0 \le \psi(x) - \vartheta(x) \le \sqrt x \, \ln x$ olduğunu gösterin.
:::

::: exercise exr:taub-nth-prime {level=2}
$p_n$, $n$. asal sayı olsun.

1. @thm:taub-prime-number teoreminden $n \to \infty$ iken $\frac{p_n}{n \ln n} \to 1$ olduğunu çıkarın. $\pi(p_n) = n$ eşitliğini kullanın ve logaritma alın.
2. Tersine, $\frac{p_n}{n \ln n} \to 1$ olsun. $\frac{\pi(x) \ln x}{x} \to 1$ olduğunu çıkarın.
3. $p_{100} = 541$, $p_{1000} = 7919$ ve $p_{10000} = 104\,729$'dur. Madde 1'deki oranları hesaplayın. 1'e yakın mıdırlar?
:::

::: exercise exr:taub-phi {level=2}
$\varphi(n)$, $n$ ile 1'den başka ortak böleni olmayan $1 \le m \le n$ tam sayılarının sayısı olsun. $\sum_{d \mid n} \varphi(d) = n$ eşitliğini kullanabilirsiniz.

1. $\operatorname{Re} s > 1$ için $\sum_{n \ge 1} \frac{\varphi(n)}{n} n^{-s} = \frac{\zeta(s)}{\zeta(s + 1)}$ olduğunu gösterin.
2. $\frac1x \sum_{n \le x} \frac{\varphi(n)}{n} \to \frac{6}{\pi^2}$ olduğunu çıkarın.
3. $\frac{1}{x^2} \sum_{n \le x} \varphi(n) \to \frac{3}{\pi^2}$ olduğunu çıkarın.
:::

::: exercise exr:taub-zero-constant {level=2}
1. $S \ge 0$, $[0, \infty)$ üzerinde azalmayan olsun ve $f(s) = \int_0^\infty S(t) e^{-st} \, dt$, $\operatorname{Re} s > 1$ için yakınsasın. $f(1 + \sigma + i\tau)$'nun, bir $\lambda > 0$ sayısı için, $\sigma \to 0+$ iken $|\tau| \le \lambda$ üzerinde düzgün yakınsadığını varsayın. $e^{-t} S(t) \to 0$ olduğunu, bir çekirdekle ve Pitt teoremi olmadan gösterin.
2. $a_n \ge 0$ ve $\sum_{n \ge 1} \frac{a_n}{n} < \infty$ olsun. Madde 1'den $\frac1x \sum_{n \le x} a_n \to 0$ olduğunu çıkarın. Ardından hiçbir dönüşüm kullanmayan iki satırlık bir ispat bulun.
:::

::: exercise exr:taub-stieltjes {level=3}
$U \colon [0, \infty) \to \mathbb{R}$, $U(0) = 0$ olan azalmayan bir fonksiyon olsun. Riemann-Stieltjes integraliyle (@def:bv-rs-integral) $\omega(x) = \int_0^\infty e^{-xt} \, dU(t) = \lim_{R \to \infty} \int_0^R e^{-xt} \, dU(t)$ her $x > 0$ için sonlu olsun. $\alpha > 0$ olsun ve $x \to 0+$ iken $x^\alpha \omega(x) \to A$ olsun.

1. $T \to \infty$ iken $T^{-\alpha} U(T) \to B = \frac{A}{\Gamma(1 + \alpha)}$ olduğunu gösterin.
2. Ek olarak, azalmayan bir $u \ge 0$ fonksiyonuyla $U(T) = \int_0^T u(t) \, dt$ olsun. $T^{1 - \alpha} u(T) \to \frac{A}{\Gamma(\alpha)}$ olduğunu gösterin. $u(T)$'yi $u$'nun $[T, \lambda T]$ ve $[T/\lambda, T]$ üzerindeki ortalamalarıyla karşılaştırın.
3. $u$'nun monoton olması hangi adım için önemlidir? $\alpha = 1$ ile madde 1'in geçerli, madde 2'nin sonucunun yanlış olduğu bir $u \ge 0$ fonksiyonu verin.
:::

::: exercise exr:taub-lambert {level=3}
$w > 0$ için $\ell(w) = \frac{w}{e^w - 1}$ ve $\ell(0) = 1$ olsun. $L(w) = \sum_{n \ge 1} a_n \, \ell(nw)$ her $w > 0$ için yakınsıyorsa ve $w \to 0+$ iken $L(w) \to s$ ise $\sum_{n \ge 1} a_n$ serisi *Lambert yöntemiyle* $s$'ye toplanabilirdir. Bunun sağlandığını, $a_n$'lerin gerçek olduğunu ve $C > 0$ olmak üzere bütün $n \ge 1$'ler için $n a_n \ge -C$ olduğunu varsayalım. $\sum a_n$'nin $s$'ye yakınsadığını gösteriyoruz. $s(y) = \sum_{1 \le n \le y} a_n$ olsun.

1. $L(w)$ serisinin mutlak yakınsadığını gösterin. $h(u) = s(e^u)$ ve $k(v) = -e^{-v} \ell'(e^{-v})$ ile $L(e^{-x}) = (k * h)(x)$ olduğunu ve $k \ge 0$'ın integrallenebilir olduğunu gösterin.
2. $z = 2\pi i \xi \ne 0$ için $\hat k(\xi) = z \, \Gamma(1 + z) \, \zeta(1 + z)$ olduğunu, $\hat k(0) = 1$ olduğunu ve $\hat k$'nin sıfırı olmadığını gösterin. $\operatorname{Re} z > 0$ ile başlayın, kısmi integrasyon yapın ve bir geometrik seri kullanın.
3. $L(w) - L(2w) = w \sum_{n \ge 1} \frac{n a_n}{e^{nw} + 1}$ olduğunu gösterin. $t \ge 1$ için $\sum_{n \le t} (n a_n + C) = O(t)$ olduğunu çıkarın.
4. $s(t)$'yi $L(\frac1t)$ ile karşılaştırarak $s(y)$'nin sınırlı olduğunu gösterin. Ardından ispatı tamamlayın.
:::

::: exercise exr:taub-mobius-sum {level=3}
1. $0 \le x < 1$ için $\sum_{n \ge 1} \mu(n) \frac{x^n}{1 - x^n} = x$ olduğunu gösterin.
2. @exr:taub-lambert alıştırmasından $\sum_{n \ge 1} \frac{\mu(n)}{n}$'nin yakınsadığını ve toplamının 0 olduğunu çıkarın.
3. Madde 2'den $M(x)/x \to 0$ olduğunu çıkarın. @prop:taub-mobius önermesinin bu ispatı $\zeta$ hakkında hangi olguyu ve nerede kullanır?
:::

::: exercise exr:taub-other-shifts {level=3}
$\theta > 0$ için, @eq:taub-prime-functions içindeki $k$ ile $K_\theta(v) = 2k(v) - k(v - 1) - k(v - \theta)$ olsun. @sec:taub-prime kısmında $\theta = \sqrt2$ idi.

1. $\theta$ irrasyonel olsun. $K_\theta \in L^1(\mathbb{R})$ olduğunu, $h * K_\theta \to 1 + \theta$ olduğunu ve $\hat K_\theta$'nın sıfırı olmadığını gösterin. Demek ki asal sayı teoreminin ispatı $K_\theta$ ile işler.
2. $p, q \ge 1$ tam sayılarıyla $\theta = \frac pq$ olsun. $K_\theta * h_1 = 0$ olan ve $h_1(x)$'in limiti olmayan, sınırlı ve yavaş azalan bir $h_1$ fonksiyonu bulun.
3. Asal sayı teoremini $k(v) - k(v - 1)$ ve $k(v) - k(v - \sqrt2)$ çekirdeklerinin ikisiyle ispatlayın. Her birinin dönüşümünün sıfırları vardır. Pitt teoreminin hangi biçimine ihtiyacınız vardır?
:::

::: exercise exr:taub-littlewood-best {level=4 source=littlewood1911}
$n \ge 1$ için $\varphi(n) > 0$ olsun ve $n \to \infty$ iken $\varphi(n) \to \infty$ olsun. Littlewood, @cor:taub-littlewood sonucunda $n |a_n| \le \varphi(n)$ koşulunun yetmediğini gösterdi. Bütün $n \ge 1$'ler için $n |a_n| \le \varphi(n)$ olan, Abel toplanabilir olan ve yakınsamayan bir $\sum a_n$ serisi kurun.

1. $n \ge 1$ için $\Phi(n) = \frac12 \min \big( \inf_{m \ge n} \varphi(m), \, 1 + \ln n \big)$ olsun. $\omega \colon [0, \infty) \to \mathbb{R}$ fonksiyonunun değerleri $\omega(\ln n) = \Phi(n)$ olsun ve $\omega$ bu noktalar arasında doğrusal olsun. $\omega$'nın sürekli, pozitif ve azalmayan olduğunu ve $\omega(u) \to \infty$ olduğunu gösterin.
2. $G(u) = \int_0^u \omega(v) \, dv$ olsun, $s_0 = 1$ ve $n \ge 1$ için $s_n = \cos G(\ln n)$ olsun, $a_0 = s_0$ ve $a_n = s_n - s_{n-1}$ olsun. $n \ge 1$ için $n |a_n| \le 2 \omega(\ln n) \le \varphi(n)$ olduğunu ve $s_n$'nin yakınsamadığını gösterin.
3. @prop:bv-second-mean-value ile $0 \le x \le y$ için $\big| \int_x^y \cos G(u) \, du \big| \le \frac{2}{\omega(x)}$ olduğunu gösterin.
4. $\sum a_n$'nin 0'a (C, 1) toplanabilir olduğunu gösterin. Bu neden yeter?
:::

::: exercise exr:taub-least-value {level=2 compute=true}
Bu alıştırma, @eq:taub-kernel-transform formülüyle, $|\xi| \le 20$ için $|\hat K(\xi)|$'nin en küçük değeri hakkındadır.

1. $|\hat K|$'yi $0, 0.1, 0.2, \dots, 20$ ızgarasında hesaplayın. En küçük değer nedir ve $5.0 \cdot 10^{-5}$ en küçük değerinden ne kadar uzaktır? Ardından her yerel minimuma daha ince bir ızgarada bakın ve en derin üç minimumu bulun.
2. $\big| |\hat K(\xi)| - |\hat K(\xi')| \big| \le 38 \, |\xi - \xi'|$ olduğunu gösterin. $[0, \sqrt2]$ üzerinde $|K| \le 2$'yi ve @eq:taub-kernel-decay eşitsizliğini kullanın.
3. Bir program $|\hat K(\xi)|$ değerini bir noktada biliyor. $|\hat K| \ge m$ olduğundan emin kalarak sağa doğru ne kadar gidebilir? Bu yolla, yuvarlama hataları dışında, $[-20, 20]$ üzerinde $|\hat K| \ge 4.99 \cdot 10^{-5}$ olduğunu ispatlayan bir program yazın.
4. $|\xi| \le 30$ için en küçük değer nedir?
:::

::: exercise exr:taub-lean {level=3 lean=true}
@thm:taub-tauber-first teoremini gerçek $a_n$ sayıları için Lean'de ispatlayın. Kuvvet serisinin yakınsaklığını `Summable` ile, toplamını `∑'` ile, soldan limiti `𝓝[<] 1` ile ifade edin. İspat Bernoulli eşitsizliği `one_add_mul_le_pow`, geometrik seri `hasSum_geometric_of_lt_one` ve aritmetik ortalamalar üzerine `Filter.Tendsto.cesaro` teoremini gerektirir.
:::

## Konuşalım

- Bir termometre, sıcaklığın son bir saatteki ortalamasını gösteriyor. Tek bir dakika hakkında bir şey söyleyebilmek için sıcaklık hakkında ne bilmelisiniz? Cevabınızı @sec:taub-opening kısmındaki iki engelle karşılaştırın.
- Hardy ve Littlewood'un teoreminin polinomlarla ve Fourier dönüşümleriyle birer ispatı vardır. Yeni bir toplama yöntemi için hangisini, neden kullanacağınızı bir arkadaşınıza açıklayın.
- Asal sayı teoremi için verdiğimiz ispatta $\zeta$'nın $\operatorname{Re} s = 1$ doğrusu üzerinde sıfırı olmadığını biliyoruz ve büyüklüğü için hiçbir sınır kullanmıyoruz. İşin geri kalanını ispatın hangi parçası yapar?
