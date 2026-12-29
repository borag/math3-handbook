---
title: Watson lemması
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/05-asxp-watson.md
source_hash: "cc4199a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lemma

Birçok fonksiyon, büyük bir $z$ parametresi içeren $\int_0^\infty e^{-zt} f(t) \, dt$ integralleriyle verilir. $e^{-zt}$ çarpanı, $t$'nin $\frac{1}{|z|}$'den çok büyük olmadığı yerler dışında integrandı küçültür. Demek ki yalnızca $f$'nin 0 yakınındaki davranışı önemli olmalıdır. @fig:asxp-watson bunu $z = 1$, 5 ve 20 için gösteriyor.

::: figure fig:asxp-watson {fig=n23-asxp-watson width=0.8}
$[0, 2]$ üzerinde $f(t) = (1 + t)^{-1/2}$ fonksiyonu (kalın) ve yukarıdan aşağıya $x = 1$, 5 ve 20 için $e^{-xt}$ ağırlıkları. Büyük $x$ için ağırlık $t = 0$ yakınında toplanır; orada $f$, Taylor serisinin ilk terimleri olan $1 - \frac t2 + \frac{3t^2}{8}$'e (kesikli) yakındır.
:::

$f$, $t$'nin bir kuvvetiyse integral bilinir. $\lambda > 0$ ve $\operatorname{Re} z > 0$ için
$$ \int_0^\infty e^{-zt} \, t^{\lambda - 1} \, dt = \Gamma(\lambda) \, z^{-\lambda} . $$ {#eq:asxp-laplace-power}
$z > 0$ için $u = zt$ değişken değiştirmesi Euler integralini verir. İki taraf da $\operatorname{Re} z > 0$ için holomorftur (@lem:gmfn-parameter), dolayısıyla @thm:cif-identity gereğince orada uyuşurlar. $f$'nin 0 yakınında $t$'nin kuvvetlerine göre bir açılımı varsa, formülü her terim için kullanabiliriz.

::: theorem thm:asxp-watson (Watson lemması) {lean="none: Mathlib has the gamma integral but no expansion of a Laplace integral"}
$f \colon (0, \infty) \to \mathbb{C}$ yerel integrallenebilir olsun ve en az bir $c \ge 0$ için $\int_0^\infty |f(t)| \, e^{-ct} \, dt < \infty$ olsun. Şunu varsayalım:
$$ f(t) \sim \sum_{n=0}^{\infty} a_n t^{\lambda_n - 1} \qquad (t \to 0+) , $$ {#eq:asxp-watson-hypothesis}
Burada $0 < \lambda_0 < \lambda_1 < \cdots$ ve $\lambda_n \to \infty$'dur. O zaman her $\delta \in (0, \frac\pi2)$ için
$$ \int_0^\infty e^{-zt} f(t) \, dt \sim \sum_{n=0}^{\infty} a_n \Gamma(\lambda_n) \, z^{-\lambda_n} \qquad (z \to \infty) , $$ {#eq:asxp-watson}
Bu açılım $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için düzgün olarak geçerlidir.
:::

Bu, **Watson lemması**dır (Watson's lemma). İspat iki adımdır. 0 yakınında @eq:asxp-watson-hypothesis açılımının hatası en çok $t$'nin bir kuvvetinin sabit bir katıdır ve bunun integrali istediğimiz hatadır. 0'dan uzakta $e^{-zt}$ çarpanı üstel olarak küçüktür.

::: proof
$N \ge 0$ sabit olsun ve $r_N(t) = f(t) - \sum_{n<N} a_n t^{\lambda_n - 1}$ olsun. @eq:asxp-laplace-power gereğince, @eq:asxp-watson açılımının $N$ terimden sonraki hatası $\int_0^\infty e^{-zt} r_N(t) \, dt$'dir. Varsayım gereğince öyle $K$ ve $T > 0$ vardır ki $0 < t \le T$ için $|r_N(t)| \le K t^{\lambda_N - 1}$'dir. $c' = c + 1$ olsun. O zaman
$$ C_N = \int_T^\infty |r_N(t)| \, e^{-c' t} \, dt < \infty , $$
Çünkü bu, $f$ için ve $t$'nin her kuvveti için doğrudur.

$\sigma = \sin \delta$ olsun. $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için $\operatorname{Re} z \ge \sigma |z|$'dir. Ayrıca $\sigma |z| \ge c'$ ise $(0, T)$ üzerindeki integral en çok şudur:
$$ \int_0^T e^{-\sigma |z| t} K t^{\lambda_N - 1} \, dt \le K \, \Gamma(\lambda_N) \, (\sigma |z|)^{-\lambda_N} . $$
$t \ge T$ için $e^{-\sigma |z| t} = e^{-(\sigma |z| - c') t} e^{-c' t} \le e^{-(\sigma |z| - c') T} e^{-c' t}$ yazarız. Demek ki $(T, \infty)$ üzerindeki integral en çok $C_N e^{-(\sigma |z| - c') T}$'dir. Bu, $z \to \infty$ iken $O(|z|^{-\lambda_N})$'dir. Sabitler $N$ ve $\delta$'ya bağlıdır, $\operatorname{Arg} z$'ye bağlı değildir.
:::

Teoremin varsayımları zayıftır. $f$ fonksiyonunun 0'dan uzakta sıçramaları ya da integrallenebilir tekillikleri olabilir ve küçük bir $(0, T)$ aralığında uyuşan iki fonksiyon aynı açılımı verir. Bunun bedeli, $f$'nin serisi 0 yakınında yakınsasa bile sonucun ıraksayabilmesidir. Sık karşılaşılan $\lambda_n = \lambda_0 + n$ durumunda yeni $\Gamma(\lambda_n)$ çarpanı her $r^n$ kuvvetinden daha hızlı büyür. Örnek, $S$ integralidir: $x > 0$ için @eq:asxp-integral içinde $t = \frac sx$ değişken değiştirmesi şunu verir:
$$ x \, S(x) = \int_0^\infty e^{-s/x} \frac{1}{1 + s} \, ds , $$ {#eq:asxp-integral-laplace}
Böylece $\sum (-1)^n s^n$ geometrik serisi $\sum (-1)^n n! \, x^{n+1}$ olur.

::: pitfall pit:asxp-exponent (Üs bir eksiktir)
$f$'nin bir $a t^\mu$ terimi için $\lambda = \mu + 1$'dir. Demek ki $\sqrt t$ terimi $\Gamma(\frac32) z^{-3/2}$ verir, 1 sabiti ise $\Gamma(1) z^{-1}$ verir. Kaydırmayı unutursanız sabit bir terim $\Gamma(0)$ verir ve bu sizi uyarır.
:::

## Hata için bir sınır

::: proposition prop:asxp-watson-bound (Watson lemması için bir hata sınırı) {lean="none: Mathlib has the gamma integral but no expansion of a Laplace integral"}
$f$, $c$, $a_n$ ve $\lambda_n$, @thm:asxp-watson içindeki gibi olsun, $N \ge 0$ olsun ve şu koşulu sağlayan bir $K$ sabiti bulunduğunu varsayalım:
$$ \Big| f(t) - \sum_{n=0}^{N-1} a_n t^{\lambda_n - 1} \Big| \le K \, t^{\lambda_N - 1} e^{ct} \qquad \text{şu değerlerin her biri için: } t > 0 . $$
O zaman $\operatorname{Re} z > c$ için
$$ \Big| \int_0^\infty e^{-zt} f(t) \, dt - \sum_{n=0}^{N-1} a_n \Gamma(\lambda_n) z^{-\lambda_n} \Big| \le \frac{K \, \Gamma(\lambda_N)}{(\operatorname{Re} z - c)^{\lambda_N}} . $$ {#eq:asxp-watson-bound}
:::

::: proof
Son ispattaki gibi, sol taraf $\int_0^\infty e^{-zt} r_N(t) \, dt$'nin modülüdür. En çok $\int_0^\infty e^{-(\operatorname{Re} z - c) t} K t^{\lambda_N - 1} \, dt$'dir ve bu integralin değerini @eq:asxp-laplace-power verir.
:::

::: example ex:asxp-watson (Bir karekök)
$x > 0$ için $I(x) = \int_0^\infty e^{-xt} \frac{dt}{\sqrt{t (1 + t)}}$ olsun. 0 yakınında binom serisi $f(t) = \sum \binom{-1/2}{n} t^{n - 1/2}$ verir, dolayısıyla $\lambda_n = n + \frac12$'dir. $(\frac12)_n = \frac12 \cdot \frac32 \cdots (n - \frac12)$ olmak üzere $\Gamma(n + \frac12) = \sqrt\pi \, (\frac12)_n$ ve $\binom{-1/2}{n} = (-1)^n \frac{(1/2)_n}{n!}$'dir. Watson lemması gereğince
$$ I(x) \sim \sqrt{\frac\pi x} \sum_{n=0}^{\infty} \frac{(-1)^n}{n!} \Big( \frac12 \Big)_n^2 \, x^{-n} = \sqrt{\frac\pi x} \Big( 1 - \frac{1}{4x} + \frac{9}{32 x^2} - \frac{75}{128 x^3} + \frac{3675}{2048 x^4} - \cdots \Big) . $$ {#eq:asxp-sqrt-integral}

Bu açılım ne kadar iyidir? $g(t) = (1 + t)^{-1/2}$ olsun. $g^{(N)}$'nin işareti $(-1)^N$'dir ve $|g^{(N)}|$, $[0, \infty)$ üzerinde azalır. Demek ki Lagrange kalanlı Taylor formülü gereğince, binom serisinin $N$ terimden sonraki hatası her $t > 0$ için 0 ile atlanan ilk terim arasındadır. İntegral bu özelliği korur. Dolayısıyla @eq:asxp-sqrt-integral açılımının $N$ terimden sonraki hatası her $x > 0$ için 0 ile atlanan ilk terim arasındadır.

$x = 10$ noktasında değer $I(10) = 0.5478075643$ ve $I(10) / \sqrt{\pi/10} = 0.9773566865$'tir. Parantezin kısmi toplamları $1$, $0.975$, $0.9778125$, $0.9772266$ ve $0.9774060$'tır. Dört terimden sonra hata (toplam eksi değer) $-1.3 \cdot 10^{-4}$'tür ve atlanan ilk terim $1.79 \cdot 10^{-4}$'tür.
:::

Karmaşık $z$ için @eq:asxp-watson-bound sınırı, $\operatorname{Arg} z$, $\pm \frac\pi2$'ye yakın olduğunda kötüleşir, çünkü o zaman $\operatorname{Re} z$ küçüktür. Sonraki kısım, $f$ holomorfsa bunu düzeltir.

Watson lemması, @sec:eums-stirling kısmındaki bir açılımı da açıklar. Binet fonksiyonu, $f(t) = \frac1t \big( \frac{1}{e^t - 1} - \frac1t + \frac12 \big)$ ile $\mu(z) = \int_0^\infty e^{-zt} f(t) \, dt$'dir (@prop:eums-binet). Bernoulli sayılarının üreteç fonksiyonu gereğince 0 yakınında $f(t) = \sum_{j \ge 1} \frac{B_{2j}}{(2j)!} t^{2j-2}$'dir. Burada $\lambda = 2j - 1$'dir ve lemma, Stirling serisinin $\frac{B_{2j}}{(2j)!} \, (2j - 2)! \, z^{1 - 2j} = \frac{B_{2j}}{2j (2j - 1) z^{2j - 1}}$ terimlerini verir. Euler-Maclaurin formülü daha fazlasını, yani açık sınırlar verir.

::: check chk:asxp-watson
1. $\int_0^\infty e^{-xt} \cos t \, dt$'nin açılımını Watson lemmasından bulun ve onu $\frac{x}{x^2 + 1}$ kesin değeriyle karşılaştırın.
2. $f(t) = e^{\sqrt t}$ olsun. $\lambda_n$ ve $a_n$ nedir? $\int_0^\infty e^{-xt + \sqrt t} \, dt$'nin açılımının ilk üç terimi nedir?
3. $t \le 5$ için $f(t) = \frac{1}{1 + t}$ ve $t > 5$ için $f(t) = 0$ olsun. $\int_0^\infty e^{-xt} f(t) \, dt$'nin açılımı $\frac{1}{1 + t}$ için olandan nasıl ayrılır?
:::
