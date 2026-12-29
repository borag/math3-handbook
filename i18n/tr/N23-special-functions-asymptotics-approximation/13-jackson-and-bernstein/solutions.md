---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/13-jackson-and-bernstein/solutions.md
source_hash: "238b929c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jkbn-opening
1. Hata yaklaşık $\frac{0.4}{\sqrt n}$'dir. Demek ki $n$ yaklaşık $(0.4 / 0.001)^2 = 160\,000$'dir.
2. Sabit $n$ için, $f''$ orada sınırlıysa hata uçların yakınında daha küçüktür. Uçlarda 0'dır, çünkü $B_n f(0) = f(0)$ ve $B_n f(1) = f(1)$'dir.
:::

::: answer chk:jkbn-moduli
1. Sonuç 0'dır, çünkü doğrusal bir fonksiyonun ikinci farkı 0'dır.
2. Uzunluğu en çok $0.1$ olan üç adım yeter, dolayısıyla $\omega(f, 0.25) \le 3 \cdot 0.02 = 0.06$'dır. @prop:jkbn-moduli-rules önermesinin 2. maddesi $0.07$ verir.
3. $|\sin t|$ bir Lipschitz fonksiyonudur, dolayısıyla sınıftadır. $\sqrt{|\sin t|}$ için 0'daki ikinci fark $2 \sqrt{|\sin h|}$'dir. Bu $O(h)$ değildir, dolayısıyla fonksiyon sınıfta değildir.
:::

::: answer chk:jkbn-jackson
1. $f$'nin ortalamasını. $f'$ ile $B$'nin evrişimi, $f$ eksi ortalamasını verir.
2. $E_n^*(f) \le 2 \sqrt{\frac{\pi}{2(n+1)}}$, yani $n^{-1/2}$ hızı.
3. Madde 3'teki üçgen dalga için $\lVert f' \rVert = 1$'dir ve hata tam olarak $\frac{\pi}{2(n+1)}$'dir.
:::

::: answer chk:jkbn-smooth
1. $r = 2$ ile @thm:jkbn-smooth gereğince $\frac{\pi}{2(n+1)} \le 10^{-2}$ gerekir, dolayısıyla $n + 1 \ge 157.1$ ve $n \ge 157$.
2. Mertebesi 4 olan türev $120 |x|$'tir. Mutlak süreklidir ve türevi sınırlıdır. Demek ki $r \le 5$'tir.
3. Aralıkta, $n$. dereceden bir polinomun türevinin derecesi $n - 1$'dir, dolayısıyla her adımın kendi derecesi vardır. Periyodik durumda derece her adımda aynıdır.
:::

::: answer chk:jkbn-inequalities
1. @thm:jkbn-bernstein gereğince en çok 30.
2. Bernstein $|p'(0)| \le 10$, Markov ise $100$ verir.
3. Bernstein sınırı orada sonsuza gider. Lemma onu yalnızca $T_n$'nin sıfırlarında kullanır ve en büyük sıfır $\cos \frac{\pi}{2n} < 1$'dir.
:::

::: answer chk:jkbn-inverse
1. $f$, $\frac12$ üssüyle Hölder süreklidir, dolayısıyla $\omega(f, \delta) \le C \sqrt\delta$'dır. Daha büyük bir üsle Hölder sürekli değildir, çünkü o zaman $E_n^*(f)$ daha küçük olurdu.
2. Burada $r + \alpha = 2 + \frac12$'dir. Demek ki $f$'nin iki sürekli türevi vardır ve $f''$, $\frac12$ üssüyle Hölder süreklidir. Sürekli bir üçüncü türevi yoktur, çünkü aksi hâlde $E_n^*(f)$, $O(n^{-3})$ olurdu.
3. $k \le m$ için $h \lVert P_k' \rVert$ terimlerinin hepsinin büyüklüğü $h$'dir. Bunlardan $m + 1$ tane vardır ve $m$ yaklaşık $\log_2 \frac1h$'dir. Demek ki toplam $O(h)$ değildir.
:::

::: answer chk:jkbn-analytic
1. Tekillik $2$'dedir. Ondan geçen elips için $\frac12(\rho + \frac1\rho) = 2$'dir, dolayısıyla $\rho = 2 + \sqrt3 = 3.732$'dir. Fonksiyon her $\rho \le 2 + \sqrt 3$ için $D_\rho$ içinde holomorftur.
2. @thm:jkbn-analytic-converse gereğince $f$'nin $D_3$'e holomorf bir devamı vardır. $1.5 < \frac12 (3 + \frac13)$ olduğundan $1.5$ noktası içeridedir. Demek ki $f$, yalnızca $[-1, 1]$ üzerinde verildiği hâlde orada bir değer belirler.
3. Teorem $f$ hakkında değil, $g(\theta) = f(\cos \theta)$ hakkındadır. Burada $g$, $f$'den daha pürüzsüzdür.
:::

::: answer chk:jkbn-saturation
1. $\frac{1}{n^2} = o(\frac1n)$ olduğundan yalnızca sabit fonksiyonlar için.
2. Tabanı 3 olan iki kuvvetin oranı bir tek sayıdır, dolayısıyla $k \ge m$ olan bütün $T_{3^k}$'lerin $x_j$ noktalarındaki işaretleri aynıdır. Taban 2 alınırsa $k > m$ olduğunda bütün noktalarda $T_{2^k}(x_j) = 1$'dir ve işaretler dönüşümlü değildir.
:::

::: answer chk:jkbn-absolute
1. $n$ yaklaşık $\frac{0.28}{0.001} = 280$'dir.
2. $\sqrt n \ge \ln 3000 = 8.01$ için, dolayısıyla $n \ge 65$ için $3 e^{-\sqrt n} \le 10^{-3}$'tür. En iyi rasyonel fonksiyonlar için daha azı yeter.
3. Tek sayı olan $n$'ler için $E_n(|x|) = E_{n-1}(|x|)$'tir. Çift bir fonksiyon için derecesi en çok $n$ olan en iyi polinom çift fonksiyon olarak seçilebilir, dolayısıyla derecesi çift sayıdır.
:::

::: answer chk:jkbn-link
1. $k = 0$ ve $k = -1$ için, $x \pm \frac{\pi}{2\sigma}$'daki değerler. Çarpanlar $\pm \frac{4\sigma}{\pi^2}$'dir.
2. $\sum_{k \in \mathbb{Z}} \frac{4\sigma}{\pi^2 (2k+1)^2} = \sigma = 2\pi R$.
:::

## Alıştırmalar

::: solution exr:jkbn-cubic
1. $X = x(1 - x)$ ve $u_k = \frac kn - x$ olsun. @thm:jkbn-voronovskaya teoreminin ispatı gereğince $u_k$, $u_k^2$ ve $u_k^3$'ün $b_{n,k}(x)$ ağırlıklarıyla ortalamaları $0$, $\frac Xn$ ve $\frac{\mu_3}{n^3} = \frac{X(1 - 2x)}{n^2}$'dir. $(x + u_k)^3 = x^3 + 3x^2 u_k + 3x u_k^2 + u_k^3$'ten şunu elde ederiz:
$$ B_n f(x) = x^3 + \frac{3x^2 (1 - x)}{n} + \frac{x(1 - x)(1 - 2x)}{n^2} . $$
2. $n(B_n f(x) - f(x)) \to 3x^2 (1 - x)$'tir ve $\frac{x(1 - x)}{2} \cdot 6x$ bununla aynıdır.
:::

::: solution exr:jkbn-second-moduli
$x^2$ için ikinci fark $(x + h)^2 - 2x^2 + (x - h)^2 = 2h^2$'dir. Demek ki $\omega_2(f, \delta) = 2\delta^2$'dir.

$\sqrt x$ ve sabit $h$ için, $h \le x \le 1 - h$ olmak üzere $D(x) = 2\sqrt x - \sqrt{x + h} - \sqrt{x - h}$ olsun. Bu, $\int_0^h \int_{-s}^{s} \frac14 (x + t)^{-3/2} \, dt \, ds$'dir. Pozitiftir ve $x$'e göre azalır. Demek ki en büyük değer $D(h) = (2 - \sqrt2) \sqrt h$'dir ve $\omega_2(f, \delta) = (2 - \sqrt2) \sqrt\delta$'dır.
:::

::: solution exr:jkbn-sine-bounds
1. $\sin a = \sin(a - b) \cos b + \cos(a - b) \sin b$'den $|\sin a| \le |\sin(a - b)| + |\sin b|$ elde ederiz. $a$ ile $b$ yer değiştirince aynısı geçerlidir. Demek ki $|a - b| \le \delta \le \frac\pi2$ için $\big| |\sin a| - |\sin b| \big| \le |\sin(a - b)| \le \sin \delta$'dır. $a = \delta$ ve $b = 0$ için eşitlik geçerlidir.
2. $q = \frac{\pi}{10} = 0.314159$ olsun. Jackson $2 \sin q = 0.618034$, Favard ise $\lVert f' \rVert = 1$ olduğundan $q = 0.314159$ verir. Her $n$ için $q = \frac{\pi}{2(n+1)} \le \frac\pi2$'dir, dolayısıyla $2 \sin q \ge 2 \cdot \frac{2q}{\pi} > q$'dur. Demek ki burada Favard her zaman daha iyidir. Favard sınırı, gerçek değerin 4 ile 5 katı arasındadır.
:::

::: solution exr:jkbn-general-interval
1. $x = \frac{a + b}{2} + \frac{b - a}{2} y$ ve $P(y) = p(x)$ olsun. O zaman $p'(x) = \frac{2}{b - a} P'(y)$'dir. Markov sınırı $|P'(y)| \le n^2 M$'dir. Bernstein sınırı $|P'(y)| \le \frac{nM}{\sqrt{1 - y^2}}$'dir ve $1 - y^2 = \frac{4(x - a)(b - x)}{(b - a)^2}$'dir.
2. $|p'(0)| \le \frac{2 \cdot 9 \cdot 2}{4} = 9$ ve $|p'(2)| \le \frac{3 \cdot 2}{\sqrt{2 \cdot 2}} = 3$.
:::

::: solution exr:jkbn-convex
1. ($b_{n-1,-1} = b_{n-1,n} = 0$ olmak üzere) $b_{n,k}' = n(b_{n-1,k-1} - b_{n-1,k})$'den şunu elde ederiz:
$$ (B_n f)'(x) = n \sum_{k=0}^{n-1} \Big( f \Big( \frac{k+1}{n} \Big) - f \Big( \frac kn \Big) \Big) b_{n-1,k}(x) , $$
ve aynı biçimde
$$ (B_n f)''(x) = n(n-1) \sum_{k=0}^{n-2} \Big( f \Big( \frac{k+2}{n} \Big) - 2 f \Big( \frac{k+1}{n} \Big) + f \Big( \frac kn \Big) \Big) b_{n-2,k}(x) . $$
Dışbükey $f$ için bütün ikinci farklar en az 0'dır. Demek ki $[0, 1]$ üzerinde $(B_n f)'' \ge 0$'dır.
2. $g = B_n f - f$ olsun. $[0, \frac12]$ üzerinde $f$ fonksiyonu, eğimi $-1$ olan doğrusal bir fonksiyondur, dolayısıyla $g$ orada dışbükeydir. Ayrıca $g(0) = 0$ ve $g'(0) = n(f(\frac1n) - f(0)) + 1 = 0$'dır. Demek ki $g$, $[0, \frac12]$ üzerinde azalmaz. Simetri gereğince $g(1 - x) = g(x)$'tir. Demek ki en büyük değer $g(\frac12)$'dir.

   Yine simetri gereğince $g(\frac12) = 2 \cdot 2^{-n} \sum_{k < n/2} (\frac12 - \frac kn) \binom nk$'dir. $\binom nk = \binom{n-1}{k} + \binom{n-1}{k-1}$ ve $\frac kn \binom nk = \binom{n-1}{k-1}$ ile bir terim $\frac12 \big( \binom{n-1}{k} - \binom{n-1}{k-1} \big)$'dir. Toplam $\frac12 \binom{n-1}{n/2 - 1} = \frac14 \binom{n}{n/2}$'dir. Demek ki $g(\frac12) = 2^{-n-1} \binom{n}{n/2}$'dir.
:::

::: solution exr:jkbn-second-zero
*$[a, b]$ üzerinde.* $L$, $L(a) = f(a)$ ve $L(b) = f(b)$ olan doğrusal fonksiyon ve $g = f - L$ olsun. O zaman $g(a) = g(b) = 0$'dır ve $g$'nin bütün ikinci farkları 0'dır. $m = \max g > 0$ olduğunu varsayalım ve $x$, $g(x) = m$ olan en küçük nokta olsun. Bu nokta $(a, b)$'nin içindedir. Küçük $h > 0$ için $g(x - h) + g(x + h) = 2m$'dir ve iki değer de en çok $m$'dir. Demek ki $g(x - h) = m$'dir; bu, $x$'in seçimiyle çelişir. Aynı biçimde $\min g < 0$ olanaksızdır. Demek ki $g = 0$'dır.

*Çember üzerinde.* Birinci kısım gereğince $f$ her aralıkta doğrusaldır. Periyodu olan doğrusal bir fonksiyon sabittir.
:::

::: solution exr:jkbn-x-log
$0 < x \le 1$ için $\frac{f(x) - f(0)}{x} = \ln x$ oranı sınırlı değildir. Demek ki $f$ bir Lipschitz fonksiyonu değildir.

$h \ge \frac14$ için $\omega_2(f, h) \le 4 \lVert f \rVert \le 16 \lVert f \rVert h$'dir. $0 < h < \frac14$ ve $|x| \le \pi$ olsun.

*0 yakınında.* $|x| \le 2h$ ve $x = hu$ olsun. O zaman $x$ ve $x \pm h$, $[-1, 1]$ içindedir. $\varphi(u) = u \ln |u|$ ile $f(hu) = h \varphi(u) + u h \ln h$'dir. Son terim $u$'ya göre doğrusaldır, dolayısıyla ikinci farkı 0'dır. Bu yüzden $f$'nin ikinci farkı, $|u| \le 2$ olmak üzere $h(\varphi(u + 1) - 2 \varphi(u) + \varphi(u - 1))$'dir. Bu en çok $4h \max_{|v| \le 3} |\varphi(v)|$'dir.

*0'dan uzakta.* $|x| > 2h$ olsun. $x - h$ ile $x + h$ arasındaki noktaların 0'a uzaklığı en az $\frac{|x|}{2}$'dir ve bu noktalar $[-\pi - \frac14, \pi + \frac14]$ içindedir. Bu aralıkta bir $C$ için $|f''(y)| \le \frac{C}{|y|}$'dir: 0 yakınında $f''(y) = \frac1y$'dir, geri kalanında $f''$ sınırlıdır. Demek ki ikinci fark en çok $h^2 \cdot \frac{2C}{|x|} \le Ch$'dir.
:::

::: solution exr:jkbn-quarter
$g(\theta) = f(\cos \theta) = 2^{1/4} |\sin \frac\theta2|^{1/2}$ olsun. $a, b \ge 0$ için $|\sqrt a - \sqrt b| \le \sqrt{|a - b|}$ olduğundan $|g(\theta) - g(\theta')| \le 2^{1/4} \big| \frac{\theta - \theta'}{2} \big|^{1/2}$'dir. Demek ki $g$, $\frac12$ üssüyle Hölder süreklidir ve @thm:jkbn-inverse gereğince $E_n(f) = E_n^*(g) = O(n^{-1/2})$'dir.

$\frac12 < \alpha < 1$ ile $E_n(f) = O(n^{-\alpha})$ olduğunu varsayalım; bu yeter. O zaman aynı teorem gereğince $g$, $\alpha$ üssüyle Hölder süreklidir. Ama $g(\theta) - g(0)$'ın 0 yakınındaki büyüklüğü $\theta^{1/2}$'dir; bu bir çelişkidir.

$[-1, 1]$ üzerinde $f$'nin Hölder üssü yalnızca $\frac14$'tür ve @cor:jkbn-jackson-interval sonucunun 2. maddesi $n^{-1/4}$ hızını verir.
:::

::: solution exr:jkbn-jackson-kernel
1. @prop:fejr-fejer-formula gereğince $\big( \frac{\sin(nt/2)}{\sin(t/2)} \big)^2 = n F_{n-1}(t)$'dir; bu, $n - 1$. dereceden bir trigonometrik polinomdur. Demek ki $J_n = c_n n^2 F_{n-1}^2$'nin derecesi $2n - 2$'dir. Parseval formülü gereğince $F_{n-1}^2$'nin ortalaması şudur:
$$ \sum_{|l| < n} \Big( 1 - \frac{|l|}{n} \Big)^2 = 1 + \frac{2}{n^2} \sum_{j=1}^{n-1} j^2 = 1 + \frac{(n-1)(2n-1)}{3n} = \frac{2n^2 + 1}{3n} . $$
Demek ki $J_n$'nin ortalaması $c_n n^2 \cdot \frac{2n^2 + 1}{3n} = 1$'dir.
2. Örnek, $\int_{-\pi}^{\pi} |t| F_{n-1}^2 \, dt \le 2\pi^2$ olduğunu gösterir. Oradaki ispat, $M$ yerine her $n$ için geçerlidir. Demek ki ortalama en çok $c_n n^2 \cdot \pi = \frac{3\pi n}{2n^2 + 1} \le \frac{3\pi}{2n}$'dir.
3. @prop:jkbn-moduli-rules önermesinin 2. maddesi gereğince $|f(x) - f(x - t)| \le (1 + n|t|) \, \omega(f, \frac1n)$'dir. $J_n(t) \ge 0$ ile çarpar ve ortalamayı alırız.
4. $J_n$ çift fonksiyondur, dolayısıyla $J_n * \cos$, $\cos$ ile $J_n(t) \cos t$'nin ortalamasının çarpımıdır. Hata, $(1 - \cos t) J_n(t)$'nin ortalamasıdır ve $1 - \cos t = 2 \sin^2 \frac t2$'dir. Demek ki
$$ (1 - \cos t) J_n(t) = 2 c_n \, \frac{\sin^4 (nt/2)}{\sin^2 (t/2)} \le 2 c_n \, n F_{n-1}(t) , $$
ve ortalama en çok $2 c_n n = \frac{6}{2n^2 + 1}$'dir. $\cos t$ için Fejér ortalamalarının hatası $\frac{1}{n+1}$'dir. Demek ki Jackson çekirdeği pürüzsüz fonksiyonlar için daha iyidir ve $\frac1n$ mertebesiyle doygun değildir.
:::

::: solution exr:jkbn-square-mean
$T(t) = \sum_{|k| \le n} c_k e^{ikt}$ olsun. Parseval formülü gereğince $\lVert T' \rVert_2^2 = \sum k^2 |c_k|^2 \le n^2 \sum |c_k|^2 = n^2 \lVert T \rVert_2^2$'dir. Eşitlik ancak ve ancak her $|k| < n$ için $c_k = 0$ ise, yani $T(t) = c_n e^{int} + c_{-n} e^{-int}$ için geçerlidir.
:::

::: solution exr:jkbn-net
1. $|p(x_0)| = \lVert p \rVert$ olsun ve $s \in S$, $|x_0 - s| \le \frac{1}{2n^2}$'yi sağlasın. @thm:jkbn-markov gereğince
$$ |p(x_0) - p(s)| \le n^2 \lVert p \rVert \cdot \frac{1}{2n^2} = \tfrac12 \lVert p \rVert . $$
Demek ki $|p(s)| \ge \frac12 \lVert p \rVert$'dir.
2. $T(\theta) = p(\cos \theta)$ ve $0 \le \theta_0 \le \pi$ olmak üzere $|T(\theta_0)| = \lVert p \rVert$ olsun. $|\theta_0 - \frac{j\pi}{N}| \le \frac{\pi}{2N} \le \frac{1}{2n}$ olan bir $j$ vardır. @thm:jkbn-bernstein gereğince $|T(\theta_0) - T(\frac{j\pi}{N})| \le n \lVert p \rVert \cdot \frac{1}{2n}$'dir ve iddia önceki gibi çıkar.

   $n = 100$ için 1. madde, en çok $\frac{1}{n^2} = 10^{-4}$ olan adımlar, yani yaklaşık 20 000 nokta gerektirir. 2\. madde $N = 315$, yani 316 nokta gerektirir. $\cos \frac{j\pi}{N}$ noktaları, türevin büyük olabildiği uçların yakınında sıktır.
:::

::: solution exr:jkbn-entire
1. $\rho = \frac{2n}{\sigma} \ge 2$ olsun. $D_\rho$ içinde $|z| \le \frac12 (\rho + \frac1\rho)$'dur, dolayısıyla $M = A e^{\sigma\rho/2} e^{\sigma/(2\rho)}$ ile $|f| \le M$'dir. Burada $\frac{\sigma\rho}{2} = n$ ve $\frac{\sigma}{2\rho} \le \frac\sigma4$'tür. $\rho - 1 \ge 1$ olduğundan @thm:jkbn-analytic şunu verir:
$$ E_n(f) \le 2M \rho^{-n} \le 2A e^{\sigma/4} \, e^n \Big( \frac{\sigma}{2n} \Big)^n . $$
2. $f$, $\mathbb{C}$ üzerinde holomorf ise her $D_\rho$ üzerinde sınırlıdır. Demek ki her $\rho > 1$ için $\limsup E_n(f)^{1/n} \le \frac1\rho$'dur ve limit 0'dır. Tersine $E_n(f)^{1/n} \to 0$ olsun. @thm:jkbn-analytic-converse gereğince her $\rho$ için $D_\rho$'ya holomorf bir devam vardır. Bunlar $[-1, 1]$ üzerinde aynıdır, dolayısıyla özdeşlik teoremi gereğince ortak kümelerde aynıdır. $D_\rho$ kümeleri düzlemi örter.
:::

::: solution exr:jkbn-equality
$T'(t_0) = n$ alabiliriz; gerekirse $T$ yerine $-T$ alırız. $t = t_0$ için @eq:jkbn-riesz içindeki $(-1)^{k+1} T(t_0 + t_k)$ sayıları en çok 1'dir ve pozitif $w_k$ ağırlıklarıyla toplamları $n = \sum w_k$'dir. Demek ki her $k$ için $T(t_0 + t_k) = (-1)^{k+1} = \sin n t_k$'dir.

$D(t) = T(t_0 + t) - \sin nt$ olsun. $t_1, \dots, t_{2n}$'de 0'dır. Bu noktalarda $T(t_0 + t)$'nin değeri $\pm 1$'dir ve $\lVert T \rVert = 1$ olduğundan orada bir maksimumu ya da bir minimumu vardır. Demek ki türevi orada 0'dır ve $\sin nt$'nin türevi olan $n \cos n t_k$ da 0'dır. Demek ki $D$'nin $[0, 2\pi)$ içinde $2n$ tane çift katlı sıfırı, yani katlılıklarıyla $4n$ sıfırı vardır. $\mathcal{T}_n$'nin 0 olmayan bir fonksiyonunun en çok $2n$ sıfırı vardır. Demek ki $D = 0$'dır.
:::

::: solution exr:jkbn-dini-lipschitz
1. $T \in \mathcal{T}_n$, $f$'ye bir en iyi yaklaşım olsun. O zaman $S_n T = T$'dir, dolayısıyla $S_n f - f = S_n(f - T) - (f - T)$'dir. Ayrıca her sürekli $g$ için $\lVert S_n g \rVert \le L_n \lVert g \rVert$'dir.
2. @eq:fejr-lebesgue-bounds gereğince $n \ge 1$ için $L_n \le 1 + \ln(\pi(n + \frac12))$'dir. $\delta = \frac{\pi}{2(n+1)}$ olsun. @thm:jkbn-jackson gereğince $\lVert S_n f - f \rVert \le 2(1 + L_n) \, \omega(f, \delta)$'dır. Burada $1 + L_n \le 2 + \ln(\pi(n + 1)) = 2 + \ln \frac{\pi^2}{2} + \ln \frac1\delta$'dır. Demek ki $\omega(f, \delta) \ln \frac1\delta \to 0$ ise sağ taraf 0'a yakınsar.
:::

::: solution exr:jkbn-absolute-convergence
1. Toplamda $2 \cdot 2^j$ tane $k$ sayısı vardır. $T$, $f$'ye $\mathcal{T}_{2^j}$ içinde bir en iyi yaklaşım olsun. $|k| > 2^j$ için $f$'nin katsayısı $f - T$'ninkidir. Cauchy-Schwarz eşitsizliği ve Parseval formülü gereğince toplam en çok şudur:
$$ (2^{j+1})^{1/2} \Big( \sum_{|k| > 2^j} |\hat f(k)|^2 \Big)^{1/2} \le 2^{(j+1)/2} \Big( \frac{1}{2\pi} \int_0^{2\pi} |f - T|^2 \Big)^{1/2} \le 2^{(j+1)/2} E_{2^j}^*(f) . $$
2. $j \ge 1$ ve $2^{j-1} < n \le 2^j$ için $n^{-1/2} E_n^*(f) \ge 2^{-j/2} E_{2^j}^*(f)$'dir. Böyle $2^{j-1}$ tane $n$ vardır. Demek ki
$$ \sum_{2^{j-1} < n \le 2^j} n^{-1/2} E_n^*(f) \ge \tfrac12 \, 2^{j/2} E_{2^j}^*(f) , $$
ve $\sum_j 2^{j/2} E_{2^j}^*(f) < \infty$'dur. Madde 1 ile bu, $\sum_k |\hat f(k)| < \infty$ verir.
3. Koşul $\sum_j 2^{j/2} \omega(f, 2^{-j}) < \infty$'dur. $2^j \le n < 2^{j+1}$ için $\frac{\pi}{2(n+1)} \le 2 \cdot 2^{-j}$'dir. Demek ki @thm:jkbn-jackson, $E_n^*(f) \le 4 \, \omega(f, 2^{-j})$ verir. Bu $n$'lerle $2^j$ terimin toplamı en çok $2^j \cdot 2^{-j/2} \cdot 4 \, \omega(f, 2^{-j})$'dir ve $j$ üzerinden toplam sonludur.
:::

::: solution exr:jkbn-bernstein-saturation
$f$'nin doğrusal olmadığını varsayalım. $L$, $L(0) = f(0)$ ve $L(1) = f(1)$ olan doğrusal fonksiyon olsun. $B_n L = L$ olduğundan $g = f - L$ fonksiyonunun özelliği $f$'ninkiyle aynıdır. $g$, 0 değildir ve $g(0) = g(1) = 0$'dır. Gerekirse $-g$ alırız, öyle ki $g$ bir yerde pozitif olsun.

*Parabol.* Küçük $\varepsilon > 0$ için $g(x) - \varepsilon x(1 - x)$ fonksiyonu yine bir yerde pozitiftir. $m > 0$ onun, $y$ noktasındaki maksimumu olsun. Uçlarda 0'dır, dolayısıyla $0 < y < 1$'dir. $q(x) = m + \varepsilon x(1 - x)$ ile $[0, 1]$ üzerinde $g \le q$ ve $g(y) = q(y)$'dir.

*Bernstein polinomları.* $b_{n,k}(y)$ ağırlıkları negatif değildir, dolayısıyla $B_n g(y) \le B_n q(y)$'dir. @lem:fs-bernstein-moments gereğince $x(1 - x)$'in Bernstein polinomu $(1 - \frac1n) x(1 - x)$'tir. Demek ki $B_n q(y) = q(y) - \frac{\varepsilon}{n} y(1 - y)$'dir ve
$$ n \big( B_n g(y) - g(y) \big) \le - \varepsilon \, y(1 - y) < 0 \qquad \text{şunların hepsi için: } n \ge 1 . $$
Demek ki $n(B_n g - g)$, $y$'de 0'a yakınsamaz; bu bir çelişkidir.
:::

::: solution exr:jkbn-sine-compute
1. Bölümün Go paketi aşağıdaki değerleri verir. $n > 1$ tek sayı ise değer $n - 1$'inkidir ve $E_0^* = E_1^* = \frac12$'dir.

   | $n$ | $E_n^*$ | $n$ | $E_n^*$ |
   | --- | --- | --- | --- |
   | $2$ | $0.1250000$ | $12$ | $0.0232473$ |
   | $4$ | $0.0676209$ | $14$ | $0.0199488$ |
   | $6$ | $0.0459291$ | $16$ | $0.0174681$ |
   | $8$ | $0.0346897$ | $18$ | $0.0155350$ |
   | $10$ | $0.0278451$ | $20$ | $0.0139866$ |

2. Bunlar $E_n(|x|)$ sayılarıdır. @cor:jkbn-jackson-interval sonucunun 1. maddesi gereğince $E_n(|x|) = E_n^*(|\cos \theta|)$'dır ve $\frac\pi2$ kadar bir öteleme $\mathcal{T}_n$'yi kendisine, $|\cos \theta|$'yı $|\sin \theta|$'ya götürür. $|\sin t|$'nin periyodu $\pi$ olduğundan $\mathcal{T}_n$'nin fonksiyonu yalnızca çift sayı olan frekanslarla alınabilir. Demek ki tek sayı olan $n$'ler yeni bir şey getirmez.
:::

::: solution exr:jkbn-lean
Toplamın her terimi, negatif olmayan sayıların bir çarpımıdır.

```lean
import Mathlib.Algebra.Order.BigOperators.Group.Finset
import Mathlib.Data.Nat.Choose.Basic
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic.Positivity

theorem bernstein_nonneg {f : ℝ → ℝ} {n : ℕ} {x : ℝ}
    (hf : ∀ y ∈ Set.Icc (0 : ℝ) 1, 0 ≤ f y) (hx : x ∈ Set.Icc (0 : ℝ) 1) :
    0 ≤ ∑ k ∈ Finset.range (n + 1),
      f (k / n) * (n.choose k * x ^ k * (1 - x) ^ (n - k)) := by
  refine Finset.sum_nonneg fun k hk => ?_
  have hkn : k ≤ n := Nat.lt_succ_iff.1 (Finset.mem_range.1 hk)
  refine mul_nonneg (hf _ ⟨by positivity, ?_⟩) ?_
  · exact div_le_one_of_le₀ (by exact_mod_cast hkn) (by positivity)
  · have h0 : 0 ≤ x := hx.1
    have h1 : 0 ≤ 1 - x := sub_nonneg.2 hx.2
    positivity
```
:::
