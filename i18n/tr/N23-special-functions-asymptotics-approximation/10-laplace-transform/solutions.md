---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/10-laplace-transform/solutions.md
source_hash: "9145d877"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lopc-opening
1. $e^{3t}$ için iki sayı da 3'tür. $e^{-t^2}$ için ikisi de $-\infty$'dur, çünkü $e^{-t^2 - st}$ her $s$ için integrallenebilirdir. $e^{t^2}$ için ikisi de $\infty$'dur: gerçek $s$ için $e^{t^2 - st}$ integrandı $\infty$'a gider, dolayısıyla integral hiçbir gerçek $s$'de, o zaman @thm:lopc-abscissa gereğince hiçbir karmaşık $s$'de yakınsamaz.
2. 3'te, çünkü $3 > 2$'dir. $2$ ve $1 + 5i$ noktalarının gerçek kısmı $s_0$'ınkinden büyük değildir ve orada hiçbir şey bilmiyoruz.
3. $\Phi(t) = \int_0^t \frac{\sin u}{u} \, du$ ile $F(s) = s \int_0^\infty e^{-st} \Phi(t) \, dt$'dir. $\Phi$ sınırlı ve limiti $\frac\pi2$ olduğundan $F(s)$, büyük $t$'ye doğru kayan bir yoğunlukla $\Phi$'nin bir ortalamasıdır. Demek ki $s \to 0+$ iken $F(s) \to \frac\pi2$'dir. Bu, $F(0)$ değeridir de.
:::

::: answer chk:lopc-uniqueness
1. Evet. Teoremi $\ell = 2$ ve $s_0 = 2$ ile $f - g$'ye uygularız. $f - g$'nin dönüşümü @thm:lopc-abscissa gereğince 2'de yakınsar ve $4, 6, 8, \dots$'de 0'dır.
2. Hayır. Bu fonksiyon $1, 2, 3, \dots$'te 0'dır ve özdeş olarak 0 değildir. $s > 0$ için yakınsayan ve bu noktalarda 0 olan bir dönüşüm 0'dır.
3. $\Phi$ fonksiyonu $s_0$ ile kurulur. İspat, $[0, 1]$ üzerindeki fonksiyonun 0'da sürekli olması için, $\Phi(t)$'nin sınırlı olmasını ve $t \to \infty$ iken bir limitinin bulunmasını gerektirir. Dönüşüm yalnızca $s_0 + \ell$'de yakınsıyorsa $s_0$'ın yerine bu nokta alınabilir ve teorem yine geçerlidir. Demek ki varsayım bir kayıp değildir.
:::

::: answer chk:lopc-rules
1. $e^{-t}$ çarpanı $s$'yi kaydırır ve $t$ çarpanı $-\frac{d}{ds}$ verir. Demek ki dönüşüm $-\frac{d}{ds} \big( (s + 1)^2 + 1 \big)^{-1/2} = (s + 1) \big( (s + 1)^2 + 1 \big)^{-3/2}$'dir.
2. $(f * f)(t)$, $t - u \in [0, 1)$ olan $u \in [0, 1)$'lerin kümesinin uzunluğudur. Bu, $0 \le t \le 1$ için $t$, $1 \le t \le 2$ için $2 - t$ ve $t \ge 2$ için 0'dır. Dönüşüm $\big( \frac{1 - e^{-s}}{s} \big)^2$'dir.
3. $F$, gerçek bir $s_0 > 0$ için yakınsayan bir dönüşüm olsun. @eq:lopc-by-parts gereğince $w = s - s_0$ ile $F(s) = w \, \mathcal{L}\Phi(w)$'dir. $\Phi$ fonksiyonu süreklidir ve $\Phi(0) = 0$'dır, dolayısıyla @prop:lopc-limits önermesinin ikinci maddesi $s \to +\infty$ iken $F(s) \to 0$ verir. Ama $\frac{s}{s + 1} \to 1$'dir.
:::

::: answer chk:lopc-inversion
1. Limit $t = -1$'de 0, $t = 0$'da $\frac12$, $t = \frac12$'de $1$ ve $t = 1$'de $\frac12$'dir.
2. $c > 0$ alırız. $s = -1$'de $\frac{e^{st}}{s^2 (s + 1)}$'in rezidüsü $e^{-t}$'dir. 0'daki rezidü, $e^{st} (1 + s)^{-1}$ içinde $s$'nin katsayısıdır ve bu $t - 1$'dir. Demek ki $f(t) = e^{-t} + t - 1$'dir.
3. $t < 0$ için $e^{st}$ çarpanı sola doğru büyür. Sağa doğru azalır ve orada $F$ holomorftur. $F$ sağdaki büyük yaylar üzerinde 0'a yakınsıyorsa 0 elde ederiz. Bu, $t < 0$ için $f(t) = 0$ ile uyuşur.
:::

::: answer chk:lopc-post-widder
1. $j = 1$ ile @eq:lopc-widder-moments gereğince $L_n f(t) = t \, \frac{n + 1}{n} = t + \frac tn$'dir. @eq:lopc-widder-error içindeki hatanın ilk terimi $\frac1n (t \cdot 1 + 0) = \frac tn$'dir ve burada hatanın tamamıdır.
2. 1'i içermeyen kompakt kümeler üzerinde düzgün olarak, $t < 1$ için $L_n f(t) \to 0$ ve $t > 1$ için $L_n f(t) \to 1$'dir. Teorem $t = 1$'de hiçbir şey söylemez.
3. $k_n$'nin integrali 1 olduğundan @eq:lopc-widder-kernel gereğince $|L_n f(t)| \le M$'dir. $s = \frac nt$ ile bu, $|F^{(n)}(s)| \le M n! \, s^{-n-1}$'dir. Doğrudan kestirim aynıdır: $\int_0^\infty t^n e^{-st} M \, dt = M n! \, s^{-n-1}$.
:::

::: answer chk:lopc-monotone
1. 2 sayısı 0 noktasında 2 kütlesini verir. $\frac1s$ fonksiyonu Lebesgue ölçüsünü, $\frac{e^{-s}}{s}$ ise $[1, \infty)$ üzerindeki Lebesgue ölçüsünü verir. Demek ki $\mu$'nün 0'daki kütlesi 2'dir ve yoğunluğu $(0, 1)$ üzerinde 1, $(1, \infty)$ üzerinde 2'dir.
2. Hayır. İkinci türev $\frac{6s^2 - 2}{(1 + s^2)^3}$'tür ve $s < \frac{1}{\sqrt3}$ için negatiftir. Ayrıca fonksiyon, işaret değiştiren $\sin t$'nin dönüşümüdür ve ölçü biriciktir.
3. $F(s + 1)$ için ölçü $e^{-t} \, d\mu(t)$'dir. $e^{-s} F(s)$ için, 1 birim sağa kaydırılmış $\mu$'dür.
:::

::: answer chk:lopc-operational
1. @prop:lopc-fractional gereğince $I^1 f(t) = t$'dir.
2. Burada $g(t) = t$, $g(0) = 0$ ve $g' = 1$'dir. Demek ki $f(t) = \frac{1}{\sqrt\pi} \int_0^t (t - u)^{-1/2} \, du = 2 \sqrt{\frac t\pi}$'dir.
3. $Q = s^2 + 3s + 2$'nin sıfırları $-1$ ve $-2$'dir; $Q'(-1) = 1$ ve $Q'(-2) = -1$'dir. $P(-1) = 2$ ve $P(-2) = 1$ ile fonksiyon $2e^{-t} - e^{-2t}$'dir.
:::

::: answer chk:lopc-heat
1. $\frac{3}{2\sqrt t} = 1$ gerekir, dolayısıyla $t = \frac94$'tür.
2. $s \to 0$ için $F(s) = 1 - \sqrt s + O(s)$'dir. $1 = s^{1 - 1}$ terimi 0 verir. $-s^{1/2}$ teriminde $\lambda = \frac32$'dir ve terim $-\frac{1}{\Gamma(-1/2)} t^{-3/2} = \frac{1}{2\sqrt\pi} \, t^{-3/2}$ verir.
3. 1. varsayım sağlanmaz: $e^{\sqrt s}$, $s \to +\infty$ için sınırsızdır. Bir dönüşüm $s \to +\infty$ iken 0'a yakınsar (@eq:lopc-by-parts ve @prop:lopc-limits gereğince), dolayısıyla $F$ bir dönüşüm değildir.
:::

::: answer chk:lopc-talbot
1. Kutuplar $\pm 2i$'dir ve $z = st$, $\pm 6i$ verir. $0.3268 \, N > 6$ gerekir, dolayısıyla $N$ çift sayı olduğundan $N \ge 20$'dir.
2. Kontur gerçek ekseni $0.1708 \, \frac Nt$'de keser. $t = 1$ için $0.1708 \, N > 2$ gerekir, dolayısıyla $N \ge 12$'dir. 50'deki kutup için $N \ge 294$ gerekirdi ve yuvarlama hataları çok büyük olurdu. $F(s + 50)$'nin ters dönüşümü olan $e^{-50t} f(t)$'yi hesaplamak ve sonucu $e^{50t}$ ile çarpmak daha iyidir.
3. Solda $|e^{-s}|$ büyür. $t < 1$ için $e^{st} \frac{e^{-s}}{s}$ çarpımı sola doğru $e^{(1 - t) |\operatorname{Re} s|}$ gibi büyür ve uçları solda olan bir kontur üzerindeki integralin $f(t)$ ile bir ilgisi yoktur. $F$ fonksiyonu sol yarı düzlemde sınırlı değildir ve doğrunun deformasyonu bir sınır gerektirir.
:::

::: answer chk:lopc-link-response
1. $H(s) = \frac{3}{(s + 1)^2 + 9}$'un kutupları $-1 \pm 3i$'dir. $\tau = \frac\pi3$ ile ikisi de $e^{-\pi/3} e^{\pm i\pi} = -e^{-\pi/3}$ verir. Örnekler $h[n] = e^{-n\pi/3} \sin n\pi = 0$'dır. Demek ki iki terim birbirini götürür ve ayrık sistem salınımı hiç görmez.
2. Kutuplar $\pm i$'dir. Sınırlı $x(t) = \sin t$ girdisi $Y(s) = \frac{1}{(s^2 + 1)^2}$ ve sınırsız olan $y(t) = \frac12 (\sin t - t \cos t)$'yi verir.
:::

## Alıştırmalar

::: solution exr:lopc-power
1. $\alpha = a + 1$ ile @eq:lopc-power gereğince $t^a$'nın dönüşümü, esas dal ile, $\operatorname{Re} s > 0$ için $\Gamma(a + 1) \, s^{-a-1}$'dir. $e^{bt}$ çarpanı $s$'nin yerine $s - b$ koyar. Demek ki
$$ \mathcal{L}\{t^a e^{bt}\}(s) = \frac{\Gamma(a + 1)}{(s - b)^{a + 1}} \qquad (\operatorname{Re} s > \operatorname{Re} b) . $$
2. $s > 0$ ve $|a| < \frac12$ olsun. $t^a e^{-st}$'nin $a$'ya göre türevi $t^a \ln t \, e^{-st}$'dir ve modülü en çok, integrallenebilir olan $(t^{-1/2} + t^{1/2}) \, |{\ln t}| \, e^{-st}$'dir. Demek ki integral altında türev alabiliriz (@thm:mct-parameter-derivative). $a = 0$'da
$$ \int_0^\infty e^{-st} \ln t \, dt = \frac{d}{da} \Big( \Gamma(a + 1) \, e^{-(a + 1) \ln s} \Big) \Big|_{a=0} = \frac{\Gamma'(1) - \ln s}{s} = -\frac{\gamma + \ln s}{s} , $$
burada $\gamma = -\Gamma'(1)$ Euler sabitidir.
:::

::: solution exr:lopc-periodic
1. $\sigma = \operatorname{Re} s > 0$ olsun. $|f(t)| e^{-\sigma t}$'nin $[nP, (n+1)P]$ üzerindeki integrali $e^{-nP\sigma} \int_0^P |f(t)| e^{-\sigma t} \, dt$'dir ve $n$ üzerinden toplam sonludur. Demek ki dönüşüm mutlak yakınsar ve $e^{-st} f(t)$ için aynı ayrıştırma $F(s) = \sum_{n \ge 0} e^{-nPs} \int_0^P e^{-st} f(t) \, dt$ verir. Geometrik serinin toplamı $\frac{1}{1 - e^{-Ps}}$'dir.
2. Burada $\int_0^2 e^{-st} f(t) \, dt = \frac{1 - e^{-s}}{s} - e^{-s} \, \frac{1 - e^{-s}}{s} = \frac{(1 - e^{-s})^2}{s}$'dir. Demek ki
$$ F(s) = \frac{(1 - e^{-s})^2}{s (1 - e^{-2s})} = \frac{1 - e^{-s}}{s (1 + e^{-s})} = \frac1s \tanh \frac s2 . $$
@prop:lopc-limits önermesinin söylediği gibi, $s \to \infty$ iken $s F(s) \to 1 = f(0+)$ elde ederiz. $s \to 0+$ iken limit 0'dır. Bu, $f$'nin $\infty$'da limiti olmadığı hâlde, $f$'nin bir periyot üzerindeki ortalama değeridir.
:::

::: solution exr:lopc-damped
*Kurallarla.* $s^2 + 2s + 5 = (s + 1)^2 + 4$'tür. $\frac12 \sin 2t$'nin dönüşümü $\frac{1}{s^2 + 4}$'tür ve $e^{-t}$ çarpanı $s$'nin yerine $s + 1$ koyar. Demek ki $f(t) = \frac12 e^{-t} \sin 2t$'dir.

*Rezidülerle.* Kutuplar $-1 \pm 2i$'dir. $R \to \infty$ olan yaylar üzerinde fonksiyon $O(R^{-2})$'dir. $a = -1 + 2i$'de $\frac{e^{st}}{s^2 + 2s + 5}$'in rezidüsü $\frac{e^{at}}{2a + 2} = \frac{e^{-t} e^{2it}}{4i}$'dir. Öteki rezidü bunun eşleniğidir. Toplam $2 \operatorname{Re} \frac{e^{-t} e^{2it}}{4i} = \frac12 e^{-t} \sin 2t$'dir.
:::

::: solution exr:lopc-half-integral
1. $I^{1/2} f(t) = \frac{c}{\sqrt\pi} \int_0^t (t - u)^{-1/2} \, du = 2c \sqrt{\frac t\pi}$.
2. $u = tw$ değişken değiştirmesi ve @prop:gz-beta-gamma gereğince $I^{1/2} \{ t^{-1/2} \} = \frac{1}{\sqrt\pi} \int_0^t (t - u)^{-1/2} u^{-1/2} \, du = \frac{1}{\sqrt\pi} \, \Gamma\big( \tfrac12 \big)^2 = \sqrt\pi$'dir.
3. İkinci madde gereğince $f(t) = \frac{1}{\sqrt{\pi t}}$'dir ve @thm:lopc-abel-equation gereğince başka çözüm yoktur. Birinci madde gereğince $c \ne 0$ sabitinin $I^{1/2}$'si hiçbir zaman sabit değildir. Bir fonksiyonun $t$'deki yarım mertebeli integrali bütün geçmişe bağlıdır ve geçmiş 0'da başlamıştır.
:::

::: solution exr:lopc-bessel-more
1. $J_1 = -J_0'$ ve $J_0(0) = 1$ olduğundan @eq:lopc-derivative-rule şunu verir:
$$ \mathcal{L}J_1(s) = 1 - \frac{s}{\sqrt{s^2 + 1}} . $$
@ex:lopc-bessel örneğinin kestirimi $|J_1| \le 1$ olduğunu gösterir, dolayısıyla dönüşüm $\operatorname{Re} s > 0$ için yakınsar. @eq:lopc-derivative gereğince
$$ \mathcal{L}\{t J_0(t)\}(s) = -\frac{d}{ds} (s^2 + 1)^{-1/2} = \frac{s}{(s^2 + 1)^{3/2}} . $$
2. $s = 1$ için birinci integral $2^{-3/2} = 0.353553$ ve ikincisi $1 - \frac{1}{\sqrt2} = 0.292893$'tür.
3. Evrişimin dönüşümü $\frac{1}{\sqrt{s^2 + 1}} - \frac{s}{s^2 + 1}$'dir. Demek ki @cor:lopc-unique gereğince integral $J_0(t) - \cos t$'dir.
:::

::: solution exr:lopc-beta
$h = t^a * t^b$ olsun. $t^a$ ve $t^b$'nin dönüşümleri $s > 0$ için mutlak yakınsar, dolayısıyla @thm:lopc-convolution ve @exr:lopc-power gereğince
$$ \mathcal{L}h(s) = \frac{\Gamma(a + 1) \, \Gamma(b + 1)}{s^{a + b + 2}} . $$
$a + b + 1 > -1$ olduğundan bu, $\frac{\Gamma(a+1) \Gamma(b+1)}{\Gamma(a+b+2)} \, t^{a+b+1}$'in dönüşümüdür. $t > 0$ için $u = tw$ değişken değiştirmesi şunu verir:
$$ h(t) = \int_0^t (t - u)^a u^b \, du = t^{a + b + 1} \int_0^1 (1 - w)^a w^b \, dw . $$
Demek ki $h$, bir sabit çarpı $t^{a+b+1}$'dir. @cor:lopc-unique gereğince iki fonksiyon hemen hemen her yerde uyuşur, dolayısıyla sabitler de uyuşur:
$$ \int_0^1 (1 - w)^a w^b \, dw = \frac{\Gamma(a + 1) \, \Gamma(b + 1)}{\Gamma(a + b + 2)} . $$
İspat, gama fonksiyonu için Euler integralini, Fubini teoremine dayanan evrişim teoremini ve Lerch teoremini kullanır. Beta fonksiyonu için hiçbir formül kullanmaz.
:::

::: solution exr:lopc-delay
1. $[0, 1]$ üzerinde sağ taraf olan $-y(t - 1)$ bilinmektedir ve $y(t) = y(0) - \int_0^t y(u - 1) \, du$'dur. $[0, 1]$ üzerindeki $y$ ile $[1, 2]$ üzerindeki $y$'yi aynı yolla buluruz ve bu böyle sürer. Bu, varlığı ve biricikliği ispatlar. $b_n$, $[n - 1, n]$ üzerinde $\max |y|$ olsun. O zaman $b_0 = 1$ ve $b_{n+1} \le |y(n)| + b_n \le 2b_n$'dir, dolayısıyla $b_n \le 2^n$'dir. $n \ge 1$ ile $t \in [n - 1, n]$ için bu, $|y(t)| \le 2^n \le 2^{t+1}$ verir.
2. Birinci madde gereğince dönüşüm $s > \ln 2$ için yakınsar. $y(t - 1)$ fonksiyonu $[0, 1)$ üzerinde 1'dir ve $t \ge 1$ için 1 birim sağa kaydırılmış $y$'dir. Demek ki denklem şunu verir:
$$ s Y(s) - 1 = -\frac{1 - e^{-s}}{s} - e^{-s} \, Y(s) , \qquad Y(s) = \frac{s - 1 + e^{-s}}{s (s + e^{-s})} = \frac1s - \frac{1}{s (s + e^{-s})} . $$
$s > 1$ için $\frac{e^{-s}}{s} < 1$'dir ve geometrik seri şunu verir:
$$ \frac{1}{s (s + e^{-s})} = \frac{1}{s^2} \cdot \frac{1}{1 + e^{-s}/s} = \sum_{n=0}^\infty (-1)^n \, \frac{e^{-ns}}{s^{n+2}} . $$
3. $t \ge n$ için $\frac{(t - n)^{n+1}}{(n + 1)!}$ ve $t < n$ için 0 olan fonksiyonun dönüşümü $\frac{e^{-ns}}{s^{n+2}}$'dir. Bu fonksiyonlar $\ge 0$'dır ve dönüşümlerinin toplamı sonludur, dolayısıyla dönüşümü terim terim alabiliriz (@thm:fub-tonelli ve baskın yakınsaklık). @cor:lopc-unique gereğince
$$ y(t) = 1 - \sum_{0 \le n \le t} (-1)^n \, \frac{(t - n)^{n+1}}{(n + 1)!} . $$
Bu, $[0, 1]$ üzerinde $1 - t$ ve $[1, 2]$ üzerinde $1 - t + \frac12 (t - 1)^2$'dir. Değerler $y(2) = 1 - 2 + \frac12 = -\frac12$ ve $y(3) = 1 - 3 + 2 - \frac16 = -\frac16$'dır. Hata işaret değiştirir: fazla sıcak olan su fazla soğuk olur.
:::

::: solution exr:lopc-monotone-product
1. Toplam açıktır. Çarpım için Leibniz kuralı şunu verir:
$$ (-1)^n (F G)^{(n)} = \sum_{k=0}^n \binom nk \, (-1)^k F^{(k)} \, (-1)^{n-k} G^{(n-k)} \ge 0 . $$
2. $\mu_k$, $F_k$'nin ölçüsü ve $\mu = \sum_k \mu_k$ olsun. Bu, $[0, \infty)$ üzerinde pozitif bir Borel ölçüsüdür ve monoton yakınsaklık gereğince her $s > 0$ için $\int e^{-st} \, d\mu(t) = \sum_k F_k(s) < \infty$'dur. @thm:lopc-bernstein gereğince toplam tümüyle monotondur.
3. $e^{1/s} = 1 + \sum_{n \ge 1} \frac{1}{n!} s^{-n}$'dir ve her terim tümüyle monotondur. İkinci madde gereğince toplam da öyledir. Ölçü, terimlerin ölçülerinin toplamıdır: 0 noktasında 1 kütlesi ve şu yoğunluk:
$$ \sum_{n=1}^\infty \frac{1}{n!} \cdot \frac{t^{n-1}}{(n - 1)!} \qquad (t > 0) . $$
Bu, $I_1(z) = \sum_{m \ge 0} \frac{(z/2)^{2m+1}}{m! \, (m+1)!}$ modifiye Bessel fonksiyonu ile $\frac{I_1(2\sqrt t)}{\sqrt t}$'dir.
:::

::: solution exr:lopc-stable
1. $n$ üzerinden tümevarımla şunu gösteririz: tümüyle monoton her $F$ için $G = F \circ \varphi$ fonksiyonu, $0 \le k \le n$ için $(-1)^k G^{(k)} \ge 0$'ı sağlar. $n = 0$ için bu, $F \ge 0$'dır. $n$ için geçerli olsun. $-G' = (-F' \circ \varphi) \cdot \varphi'$'dür. $-F'$ fonksiyonu tümüyle monotondur, dolayısıyla tümevarım gereğince $-F' \circ \varphi$'nin işaretleri $n$ mertebesine kadar doğrudur. $\varphi'$ fonksiyonununkiler bütün mertebeler için doğrudur. @exr:lopc-monotone-product alıştırmasındaki gibi Leibniz kuralı gereğince, $-G'$ çarpımının işaretleri $n$ mertebesine kadar doğrudur. Demek ki $G$'ninkiler $n + 1$ mertebesine kadar doğrudur.
2. $0 < a \le 1$ ile $\varphi(s) = s^a$ olsun. O zaman $\varphi > 0$ ve $\varphi'(s) = a s^{a-1}$'dir. $a - 1, a - 2, \dots$ üsleri $\le 0$ olduğundan $s^{a-1}$'in türevlerinin işaretleri dönüşümlüdür. Demek ki $\varphi'$ tümüyle monotondur ve $F(s) = e^{-s}$ ile birinci madde iddiayı verir. $a = \frac12$ için, $x = 1$ ile @eq:lopc-heat içindeki birinci formül, $\mu$'nün yoğunluğunun $\frac{1}{2\sqrt\pi} \, t^{-3/2} e^{-1/(4t)}$ olduğunu gösterir.
3. $a > 1$ için $e^{-s^a}$'nın ikinci türevi $\big( a^2 s^{2a-2} - a(a - 1) s^{a-2} \big) e^{-s^a}$'dır. $a s^a < a - 1$ ise, yani bütün küçük $s > 0$ için negatiftir.
:::

::: solution exr:lopc-widder-power
1. @eq:lopc-widder-kernel ve @eq:lopc-widder-moments gereğince
$$ L_n f(t) = \int_0^\infty k_n(v) \, (tv)^k \, dv = \frac{(n + k)!}{n! \, n^k} \, t^k . $$
2. $\frac{13!}{10! \cdot 1000} = \frac{11 \cdot 12 \cdot 13}{1000} = 1.716$. Değer %72 fazla büyüktür.
3. Çarpan $\prod_{j=1}^k (1 + \frac jn) = 1 + \frac{k(k+1)}{2n} + O(n^{-2})$'dir. @eq:lopc-widder-error formülünde $\frac1n \big( k + \frac12 k(k - 1) \big) t^k$ terimi vardır ve bu aynıdır. $k = 3$ için bağıl hata yaklaşık $\frac6n$'dir, dolayısıyla $n$ yaklaşık 600 olmalıdır. Hatanın %1'in altında olduğu ilk $n$, $n = 602$'dir.
:::

::: solution exr:lopc-never-absolute
1. @thm:lopc-abscissa gereğince yakınsaklığı her gerçek $s$ için göstermek yeter. $dw = 2t \, w \, dt$ ve $t = \sqrt{\ln w}$ ile $w = e^{t^2}$ değişken değiştirmesi şunu verir:
$$ \int_0^T e^{-st} f(t) \, dt = \int_1^{e^{T^2}} \psi(w) \cos w \, dw , \qquad \psi(w) = w^{-1/2} e^{-s \sqrt{\ln w}} . $$
$\ln \psi$'nin türevi $-\frac{1}{2w} \Big( 1 + \frac{s}{\sqrt{\ln w}} \Big)$'dir. $\sqrt{\ln w} > |s|$ olur olmaz negatiftir. Ayrıca $\sqrt{\ln w} = o(\ln w)$ olduğundan $w \to \infty$ iken $\psi(w) \to 0$'dır. Demek ki $\psi$ bir $w_1$ noktasından sonra azalarak 0'a yakınsar. İkinci ortalama değer teoremi (@prop:bv-second-mean-value) gereğince $w_1 \le A < B$ için $\big| \int_A^B \psi(w) \cos w \, dw \big| \le 2 \psi(A) + 2 \psi(B)$'dir ve bu, $A \to \infty$ iken 0'a yakınsar. Demek ki integral yakınsar. Yakınsaklık apsisi $-\infty$'dur ve $F$ bir tam fonksiyondur.
2. $s = c$ ile aynı değişken değiştirmesi integrali $\int_1^\infty \psi(w) \, |{\cos w}| \, dw$'ye çevirir. Şimdi $|{\cos w}| \ge \cos^2 w = \frac12 + \frac12 \cos 2w$'dir. $\int_1^\infty \psi(w) \cos 2w \, dw$ integrali birinci maddedeki gibi yakınsar. Ama büyük $w$ için $\psi(w) \ge w^{-3/4}$ olduğundan $\int_1^\infty \psi(w) \, dw = \infty$'dur. Demek ki integral her gerçek $c$ için $\infty$'dur.
:::

::: solution exr:lopc-no-converse
1. $f(t) = \sin t$ için $s F(s) = \frac{s}{s^2 + 1} \to 0$'dır ve $\sin t$'nin limiti yoktur.
2. $f(t) = t \sin t$ için $F(s) = -\frac{d}{ds} \frac{1}{s^2 + 1} = \frac{2s}{(s^2 + 1)^2}$'dir. Demek ki $s F(s) \to 0$'dır ve $f$ sınırsızdır.
3. Dönüşüm $s > 0$ için yakınsar. $w = st$ değişken değiştirmesi $s F(s) = \int_0^\infty e^{-w} f\big( \frac ws \big) \, dw$ verir. $s$ azalarak 0'a giderken her $w > 0$ için $f(\frac ws)$, artarak $M = \lim_{t \to \infty} f(t) \le \infty$'a gider ve bütün bu fonksiyonlar en az $f(0)$'dır. Monoton yakınsaklık (@thm:mct-monotone) gereğince $s F(s) \to M$'dir. Demek ki $M = L$'dir. Bir Tauber koşulu, burada $f$'nin azalmayan olması, yönü tersine çevirir.
:::

::: solution exr:lopc-abel-square
*Dönüşümle.* Sol taraf $f$ ile $t^{-1/2}$'nin evrişimidir. Demek ki $F(s) \, \sqrt{\frac\pi s} = \frac{2}{s^3}$ ve $F(s) = \frac{2}{\sqrt\pi} \, s^{-5/2}$'dir. @eq:lopc-power gereğince
$$ f(t) = \frac{2}{\sqrt\pi} \cdot \frac{t^{3/2}}{\Gamma(\frac52)} = \frac{2}{\sqrt\pi} \cdot \frac{4}{3\sqrt\pi} \, t^{3/2} = \frac{8}{3\pi} \, t^{3/2} . $$

*Teoremle.* Denklem, $g(t) = \frac{t^2}{\sqrt\pi}$, $g(0) = 0$ ve $g'(u) = \frac{2u}{\sqrt\pi}$ ile $I^{1/2} f = g$'dir. Demek ki
$$ f(t) = \frac{1}{\sqrt\pi} \int_0^t \frac{2u}{\sqrt\pi \, \sqrt{t - u}} \, du = \frac2\pi \, t^{3/2} \int_0^1 \frac{w}{\sqrt{1 - w}} \, dw = \frac2\pi \cdot \frac43 \, t^{3/2} . $$

*Kontrol.* $\frac{8}{3\pi} \int_0^t u^{3/2} (t - u)^{-1/2} \, du = \frac{8}{3\pi} \, t^2 \, \frac{\Gamma(\frac52) \Gamma(\frac12)}{\Gamma(3)} = \frac{8}{3\pi} \, t^2 \cdot \frac{3\pi}{8} = t^2$.
:::

::: solution exr:lopc-mittag-leffler
1. Stirling formülü gereğince seri her $[0, T]$ üzerinde mutlak ve düzgün yakınsar, dolayısıyla $f$ süreklidir. @eq:lopc-power ve $I^\alpha$'nın kuralları gereğince ya da beta integrali gereğince $I^\alpha \big\{ \frac{t^{\alpha n}}{\Gamma(\alpha n + 1)} \big\} = \frac{t^{\alpha(n+1)}}{\Gamma(\alpha(n + 1) + 1)}$'dir. Düzgün yakınsaklık, $I^\alpha$'yı her terime uygulamamıza izin verir. Demek ki $I^\alpha f = 1 - f$'dir.

   $d$, $[0, T]$ üzerinde iki çözümün farkı olsun. O zaman $d = -I^\alpha d$'dir ve @prop:lopc-fractional gereğince hemen hemen her yerde $d = (-1)^n I^{n\alpha} d$'dir. @eq:lopc-fractional-bound gereğince her $n$ için $\lVert d \rVert_1 \le \frac{T^{n\alpha}}{\Gamma(n\alpha + 1)} \lVert d \rVert_1$'dir. Çarpan 0'a yakınsar, dolayısıyla hemen hemen her yerde $d = 0$'dır.
2. $s > 1$ olsun. @eq:lopc-power gereğince $\int_0^\infty e^{-st} \frac{t^{\alpha n}}{\Gamma(\alpha n + 1)} \, dt = s^{-\alpha n - 1}$'dir ve $\sum_n s^{-\alpha n - 1} < \infty$'dur. Demek ki terim terim integral alabiliriz ve $F(s) = \frac1s \cdot \frac{1}{1 + s^{-\alpha}} = \frac{s^{\alpha - 1}}{1 + s^\alpha}$'dır. $|\operatorname{Arg} s| < \pi$ için $|\operatorname{Arg} s^\alpha| < \alpha\pi < \pi$'dir. Demek ki $s^\alpha$ hiçbir zaman $-1$ değildir ve fonksiyon yarıklı düzlemde holomorftur. Üçüncü madde gereğince $f$ sınırlıdır, dolayısıyla $F$, $\operatorname{Re} s > 0$ için yakınsar ve özdeşlik teoremi formülü orada verir.
3. @thm:lopc-large-time teoremini herhangi bir $\eta \in (0, \frac\pi2)$ ile uygularız. Teorem yalnızca $F$'nin bir noktada yakınsamasını gerektirir. Kapalı sektörde $|\operatorname{Arg} s^\alpha| \le \alpha\pi$'dir, dolayısıyla bir $m$ sabitiyle $|1 + s^\alpha| \ge m > 0$ ve $|F(s)| = O(|s|^{\alpha - 1})$'dir. Bu, $|s| \to \infty$ iken 0'a yakınsar. $|s| < 1$ için
$$ F(s) = \sum_{n=0}^\infty (-1)^n s^{\alpha(n + 1) - 1} , $$
ve $n$ terimden sonraki kalan $(-1)^n \frac{s^{\alpha(n+1) - 1}}{1 + s^\alpha}$'dır; bu, sektörde düzgün olarak küçüktür. Demek ki $\lambda_n = (n + 1)\alpha$'dır ve
$$ f(t) \sim \sum_{n=0}^\infty \frac{(-1)^n}{\Gamma(1 - (n + 1)\alpha)} \, t^{-(n+1)\alpha} \qquad (t \to \infty) . $$
Birinci terim $\frac{t^{-\alpha}}{\Gamma(1 - \alpha)}$'dır ve 0 değildir. $f$ fonksiyonu $[0, \infty)$ üzerinde süreklidir ve 0'a yakınsar, dolayısıyla sınırlıdır.
4. $\alpha = \frac12$ için dönüşüm $\frac{1}{\sqrt s (1 + \sqrt s)}$'dir ve @ex:lopc-large-time gereğince $f(t) = e^t \operatorname{erfc}(\sqrt t)$'dir.
:::

::: solution exr:lopc-square-zero
1. @thm:lopc-convolution gereğince $\operatorname{Re} s \ge c$ için $F(s)^2 = 0$'dır. Demek ki orada $F(s) = 0$'dır ve @thm:lopc-lerch gereğince hemen hemen her yerde $f = 0$'dır.
2. $g \ne 0$, kompakt destekli ve sürekli olsun. $G$ dönüşümü bir tam fonksiyondur ve @thm:lopc-lerch gereğince özdeş olarak 0 değildir. $f * g = g$'den $\operatorname{Re} s > c$ için $F G = G$ elde ederiz. Demek ki yalıtılmış noktalar dışında $F(s) = 1$'dir ve süreklilik gereğince bütün gerçek $s > c$ için $F = 1$'dir. Ama bir dönüşüm $s \to +\infty$ iken 0'a yakınsar (@eq:lopc-by-parts ve @prop:lopc-limits gereğince). Demek ki evrişimin fonksiyonlar arasında bir birimi yoktur. Birim, 0'daki nokta kütlesi olurdu.
:::

::: solution exr:lopc-hausdorff
*Koşul gereklidir.* @eq:lopc-hausdorff geçerliyse
$$ d_{n,k} = \int_{[0,1]} x^n \sum_{j=0}^k (-1)^j \binom kj x^j \, d\mu(x) = \int_{[0,1]} x^n (1 - x)^k \, d\mu(x) \ge 0 . $$

*Karşıt için plan.* $\frac kN$ noktalarında, momentleri neredeyse doğru olan kütleler tanımlarız. Dağılım fonksiyonlarının yakınsak bir alt dizisi vardır ve limit $\mu$'yü verir.

*Kütleler.* Bir $q(x) = \sum_i q_i x^i$ polinomu için $\Lambda(q) = \sum_i q_i c_i$ olsun. Bu, $\Lambda(x^n (1 - x)^k) = d_{n,k} \ge 0$ olan doğrusal bir fonksiyoneldir. $0 \le k \le N$ için
$$ m_{N,k} = \binom Nk d_{k,N-k} = \Lambda\Big( \binom Nk x^k (1 - x)^{N-k} \Big) \ge 0 , $$
ve $\mu_N$, $\frac kN$ noktalarındaki kütleleri $m_{N,k}$ olan ölçü olsun. Binom teoremi $\sum_k \binom Nk x^k (1 - x)^{N-k} = 1$ verir, dolayısıyla toplam kütle $\Lambda(1) = c_0$'dır.

*$\mu_N$'nin momentleri.* $1 \le i \le N$ ve $q_i(k) = \frac{k (k-1) \cdots (k - i + 1)}{N (N-1) \cdots (N - i + 1)}$ olsun. $k \ge i$ için $q_i(k) \binom Nk = \binom{N - i}{k - i}$ ve $k < i$ için $q_i(k) = 0$ olduğundan
$$ \sum_{k=0}^N q_i(k) \binom Nk x^k (1 - x)^{N-k} = x^i \sum_{k=i}^N \binom{N-i}{k-i} x^{k-i} (1 - x)^{N-k} = x^i . $$
$\Lambda$'yı uygular ve tam olarak $\sum_k q_i(k) \, m_{N,k} = c_i$ elde ederiz. $0 \le k \le N$ için her çarpan $0 \le j < i$ için $\big| \frac{k - j}{N - j} - \frac kN \big| = \frac{j (N - k)}{N (N - j)} \le \frac{j}{N - j}$'yi sağlar. Büyük $N$ için bütün bu çarpanların modülü en çok 1'dir. Demek ki $|q_i(k) - (\frac kN)^i| \le \sum_{j<i} \frac{j}{N - j} \le \frac{i^2}{N - i}$'dir ve
$$ \Big| \int_{[0,1]} x^i \, d\mu_N - c_i \Big| \le \frac{i^2}{N - i} \, c_0 \to 0 \qquad (N \to \infty) . $$

*Limit.* $0 \le x \le 1$ için $M_N(x) = \mu_N([0, x])$, $x < 0$ için $M_N = 0$ ve $x > 1$ için $M_N = c_0$ olsun. @lem:opol-selection gereğince bir $M_{N_j}$ alt dizisi her noktada, değerleri $[0, c_0]$'da olan azalmayan bir $M$ fonksiyonuna yakınsar. $i \ge 1$ için $x^i = 1 - \int_x^1 i v^{i-1} \, dv$'dir ve Tonelli teoremi şunu verir:
$$ \int_{[0,1]} x^i \, d\mu_N = c_0 - \int_0^1 i v^{i-1} M_N(v) \, dv . $$
$\mu$, $M(x+)$'nın Lebesgue-Stieltjes ölçüsü olsun (@thm:omeas-stieltjes). $[0, 1]$'in dışında kütlesi yoktur, toplam kütlesi $c_0$'dır ve sayılabilir çoklukta nokta dışında $\mu([0, v]) = M(v)$'dir. Demek ki aynı formül $\mu$ ve $M$ için geçerlidir. Baskın yakınsaklık gereğince $i \ge 1$ için $\int x^i \, d\mu = \lim_j \int x^i \, d\mu_{N_j} = c_i$'dir. $i = 0$ için iki taraf da $c_0$'dır.

*Biriciklik.* $\mu$ ve $\nu$'nün momentleri aynı olsun ve $[0, 1]$ üzerindeki dağılım fonksiyonları $M$ ve $M'$ olsun. O zaman $M(1) = c_0 = M'(1)$'dir ve yukarıdaki formül bütün $i \ge 1$ için $\int_0^1 v^{i-1} (M - M')(v) \, dv = 0$ verir. $v = e^{-t}$ ve $h(t) = (M - M')(e^{-t}) \, e^{-t}$ koyarız. O zaman $n = 0, 1, 2, \dots$ için $\int_0^\infty e^{-nt} h(t) \, dt = 0$'dır, dolayısıyla @thm:lopc-lerch gereğince hemen hemen her yerde $h = 0$'dır. Demek ki $[0, 1]$ üzerinde hemen hemen her yerde $M = M'$'dür. İkisi de sağdan süreklidir, dolayısıyla eşittirler ve $\mu = \nu$'dür.
:::

::: solution exr:lopc-compute
Yarıklı düzlemde $\operatorname{Re} \sqrt s > 0$'dır. Demek ki $|e^{-\sqrt s}| \le 1$ ve $|1 + \sqrt s| \ge 1$'dir, $F$ holomorftur ve her $|\operatorname{Arg} s| \le \pi - \eta$ sektöründe $|s| \to \infty$ iken $F(s) \to 0$'dır.

*Birinci yöntem.* $N = 24$ ile @eq:lopc-talbot-rule Talbot kuralı $f(1) = 0.1889403153$ ve $f(100) = 0.000553183541$ verir.

*İkinci yöntem.* @thm:lopc-large-time teoreminin ilmeği negatif eksene bastırılabilir. $s = -x$ için eksenin üstünde $\sqrt s = i\sqrt x$, altında $-i\sqrt x$'tir. 0'ın yakınında $F$ fonksiyonu sınırlıdır, dolayısıyla küçük çember limitte hiçbir şey vermez. $x = y^2$ ile şunu elde ederiz:
$$ f(t) = \frac1\pi \int_0^\infty e^{-xt} \, \frac{\sin\sqrt x + \sqrt x \cos\sqrt x}{1 + x} \, dx = \frac2\pi \int_0^\infty e^{-ty^2} \, \frac{y (\sin y + y \cos y)}{1 + y^2} \, dy . $$
İntegrand $y$'nin çift bir fonksiyonudur ve $|{\operatorname{Im} y}| < 1$ için holomorftur, dolayısıyla doğru üzerindeki yamuk kuralı hızlı yakınsar (@thm:eums-trapezoid-line). $t = 1$ için $\frac{1}{20}$ ve $t = 100$ için $\frac{1}{100}$ adımı aynı basamakları verir: $f(1) = 0.188940315309$ ve $f(100) = 0.000553183541123$.

*Büyük zamanlar.* $q = \sqrt s$ ile $\frac{e^{-q}}{1 + q} = 1 - 2q + \frac52 q^2 - \frac83 q^3 + \cdots$'tür. $q$'nun üssü çift sayı olan kuvvetleri 0 verir. Ötekiler şunu verir:
$$ f(t) = \frac{1}{\sqrt\pi} \, t^{-3/2} - \frac{2}{\sqrt\pi} \, t^{-5/2} + O(t^{-7/2}) . $$
$t = 100$'de iki terim $5.64190 \cdot 10^{-4}$ ve $-1.12838 \cdot 10^{-5}$, toplamları $5.52906 \cdot 10^{-4}$'tür. Bu toplamın hatası, yaklaşım eksi değer, $-2.8 \cdot 10^{-7}$'dir.
:::

::: solution exr:lopc-lean
Kısmi integrasyon yaparız. Dıştaki integraldeki 1 çarpanı $v - t$'nin türevidir ve bu ters türev sınır terimlerini iki uçta da 0 yapar.

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic

open intervalIntegral

theorem double_integral (f : ℝ → ℝ) (hf : Continuous f) (t : ℝ) :
    ∫ v in (0 : ℝ)..t, (∫ u in (0 : ℝ)..v, f u) =
      ∫ u in (0 : ℝ)..t, (t - u) * f u := by
  have h := integral_mul_deriv_eq_deriv_mul (a := 0) (b := t)
    (u := fun v => ∫ u in (0 : ℝ)..v, f u) (v := fun v => v - t)
    (u' := f) (v' := fun _ => 1)
    (fun x _ => hf.integral_hasStrictDerivAt 0 x |>.hasDerivAt)
    (fun x _ => (hasDerivAt_id x).sub_const t)
    (hf.intervalIntegrable _ _) (continuous_const.intervalIntegrable _ _)
  simp only [mul_one, sub_self, mul_zero, integral_same, zero_mul, zero_sub] at h
  rw [h, ← integral_neg]
  congr 1
  ext u
  ring
```
:::
