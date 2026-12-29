---
title: Bir karesel dönüşüm ve aritmetik-geometrik ortalama
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/06-hygf-quadratic.md
source_hash: "6ba59e89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dönüşüm

Pfaff ve Euler dönüşümleri bütün parametreler için geçerlidir ve değişkenleri $z$'nin kesirli doğrusal bir fonksiyonudur. Özel parametreler için daha fazlası vardır. İki hipergeometrik fonksiyon arasındaki, birinin değişkeni ötekinin bir değişkeninin 2. dereceden rasyonel bir fonksiyonu olan bir özdeşliğe **karesel dönüşüm** (quadratic transformation) denir. Bunlardan birçok tane vardır ve her biri $a$, $b$ ve $c$ arasında bir bağıntı gerektirir. $c = 2b$ için birini ispatlıyoruz.

::: theorem thm:hygf-quadratic (Bir karesel dönüşüm) {lean="none: Mathlib has no transformation of the hypergeometric function"}
$2b \notin \{0, -1, -2, \dots\}$ olmak üzere $a, b \in \mathbb{C}$ olsun. $|z| < 1$ için $\frac{4z}{(1 + z)^2}$ sayısı $[1, \infty)$ içinde değildir ve
$$ F \Big( a, b; 2b; \frac{4z}{(1 + z)^2} \Big) = (1 + z)^{2a} \, F \big( a, a - b + \tfrac12; b + \tfrac12; z^2 \big) . $$ {#eq:hygf-quadratic}
:::

::: proof
İki taraf da $|z| < 1$ için holomorftur ve $z = 0$'da 1'dir. Aynı diferansiyel denklemi sağladıklarını ve bu denklemin bu türden yalnızca bir çözümü olduğunu gösteriyoruz.

*Değişken.* $x = \frac{4z}{(1 + z)^2}$ ve $q = \frac{1 - z}{1 + z}$ olsun. O zaman $1 - x = q^2$'dir. $|z| < 1$ için $q$'nun gerçek kısmı pozitiftir. Demek ki $q^2$ yarıklı düzlemdedir ve $x \notin [1, \infty)$'dur.

*Sağ tarafın denklemi.* $g(z) = F(a, a - b + \frac12; b + \frac12; z^2)$ ve $\theta = z \frac{d}{dz}$ olsun. $z^2$ değişkeni için operatör $\frac12 \theta$'dır. Bunu @eq:hygf-ode-theta içine koyar ve 4 ile çarparız:
$$ \theta (\theta + 2b - 1) \, g = z^2 (\theta + 2a)(\theta + 2a - 2b + 1) \, g . $$ {#eq:hygf-quadratic-ode}
$g = \sum g_n z^n$, 0'da holomorf olan herhangi bir çözümse, $g_{-1} = 0$ ile $n \ge 1$ için $n (n + 2b - 1) \, g_n = (n - 2 + 2a)(n - 1 + 2a - 2b) \, g_{n-2}$'dir. $n (n + 2b - 1)$ çarpanı 0 değildir. Demek ki $g_0$ bütün $g_n$'leri belirler ve $g(0) = 1$ olan yalnızca bir çözüm vardır.

*Sol tarafın denklemi.* $f(z) = F(a, b; 2b; x)$ olsun. $\frac{x'}{x} = \frac1z - \frac{2}{1 + z}$'den $\theta x = q x$ elde ederiz, dolayısıyla $x \frac{d}{dx} = \frac1q \theta$'dır. Ayrıca $\theta \frac1q = \frac{2z}{1 - z^2} \cdot \frac1q$'dur. $c = 2b$ ile @eq:hygf-ode-theta içindeki çarpımları açar ve $1 - x = q^2$ ile $\frac xq = \frac{4z}{1 - z^2}$'yi kullanırız. $1 - z^2$ ile çarptıktan sonra sonuç şudur:
$$ (1 - z^2) \, \theta^2 f + \big( (2b - 1)(1 + z^2) - 4az \big) \, \theta f - 4abz \, \frac{1 - z}{1 + z} \, f = 0 . $$
Şimdi $f = (1 + z)^{2a} h$ olsun. $r = \frac{2az}{1 + z}$ ile $\theta f = (1 + z)^{2a} (\theta + r) h$ ve $\theta r = \frac{2az}{(1 + z)^2}$'dir. $h$'nin denkleminde $\theta h$'nin katsayısı şudur:
$$ 2r (1 - z^2) + (2b - 1)(1 + z^2) - 4az = (2b - 1) - (4a - 2b + 1) z^2 . $$
$h$'nin katsayısı şudur:
$$ (1 - z^2)(r^2 + \theta r) + \big( (2b - 1)(1 + z^2) - 4az \big) r - 4abz \, \frac{1 - z}{1 + z} = -2a (2a - 2b + 1) z^2 . $$
Bunu kontrol etmek için sol tarafı $\frac{2az}{1 + z}$ parantezine alın. Geriye kalan $(1 - z)(1 + 2az) + (2b - 1)(1 + z^2) - 4az - 2b (1 - z) = -(2a - 2b + 1) z (1 + z)$'dir. Demek ki $h$ şunu sağlar:
$$ (1 - z^2) \, \theta^2 h + \big( (2b - 1) - (4a - 2b + 1) z^2 \big) \, \theta h - 2a (2a - 2b + 1) z^2 h = 0 , $$
ve bu, @eq:hygf-quadratic-ode denklemidir. $h(0) = f(0) = 1$ olduğundan $h = g$ elde ederiz.
:::

## Landen dönüşümü

$a = b = \frac12$ için sağdaki üç parametre yine $\frac12, \frac12, 1$'dir. Demek ki dönüşüm, aynı $K$ fonksiyonunun iki değerini birbirine bağlar.

::: corollary cor:hygf-landen (Landen dönüşümü) {lean="none: Mathlib has the arithmetic-geometric mean as NNReal.agm, but no elliptic integral"}
$0 \le k < 1$ için
$$ K \Big( \frac{2 \sqrt k}{1 + k} \Big) = (1 + k) \, K(k) . $$ {#eq:hygf-landen}
$k' = \sqrt{1 - k^2}$ ve @def:ell-agm içindeki $M$ [[arithmetic-geometric-mean]] ile
$$ K(k) = \frac{\pi}{2 M(1, k')} . $$ {#eq:hygf-k-agm}
:::

::: proof
@eq:hygf-members gereğince $K(k) = \frac\pi2 F(\frac12, \frac12; 1; k^2)$'dir. Demek ki @eq:hygf-landen, $a = b = \frac12$ ve $z = k$ ile @eq:hygf-quadratic eşitliğidir.

$\alpha \ge \beta > 0$ için $I(\alpha, \beta) = \frac1\alpha K \big( \sqrt{1 - \beta^2/\alpha^2} \big)$ olsun. Aritmetik-geometrik ortalamanın bir adımında $I$'nın değişmediğini gösteriyoruz. $\alpha_1 = \frac{\alpha + \beta}{2}$, $\beta_1 = \sqrt{\alpha \beta}$ ve $k = \frac{\alpha - \beta}{\alpha + \beta}$ olsun. O zaman
$$ 1 + k = \frac{\alpha}{\alpha_1} , \qquad \frac{2 \sqrt k}{1 + k} = \frac{\sqrt{\alpha^2 - \beta^2}}{\alpha} , \qquad k^2 = 1 - \frac{4 \alpha \beta}{(\alpha + \beta)^2} = 1 - \frac{\beta_1^2}{\alpha_1^2} . $$
Demek ki @eq:hygf-landen, $I(\alpha, \beta) = \frac{1 + k}{\alpha} K(k) = \frac{1}{\alpha_1} K(k) = I(\alpha_1, \beta_1)$ olduğunu söyler. Adımı tekrarlarız. İki dizinin ortak limiti $M(\alpha, \beta) > 0$'dır ve $K$ süreklidir ve $K(0) = \frac\pi2$'dir. Bu yüzden $I(\alpha, \beta) = \frac{\pi}{2 M(\alpha, \beta)}$'dır. Sonuç, $\alpha = 1$, $\beta = k'$ durumudur.
:::

Bu, @thm:ell-agm-period için ikinci bir ispattır. N5 integralde bir değişken değiştirmesi kullandı, burada ise sonuç diferansiyel denklemden gelir.

::: example ex:hygf-agm-steps (Yine 90 derecedeki sarkaç)
$k = k' = \frac{1}{\sqrt2}$ olsun. Aritmetik-geometrik ortalamanın adımları ve $k_n = \sqrt{1 - b_n^2/a_n^2}$ modülleri şöyledir.

| $n$ | $a_n$ | $b_n$ | $k_n$ |
| --- | --- | --- | --- |
| 0 | 1.0000000000 | 0.7071067812 | 0.70710678 |
| 1 | 0.8535533906 | 0.8408964153 | 0.17157288 |
| 2 | 0.8472249029 | 0.8472012667 | 0.00746967 |
| 3 | 0.8472130848 | 0.8472130848 | 0.00001395 |

Demek ki $M(1, \frac{1}{\sqrt2}) = 0.8472130848$ ve $K(\frac{1}{\sqrt2}) = 1.8540746773$'tür. @ex:hygf-period içindeki periyot $\frac{T}{T_0} = \frac{1}{M(1, k')} = 1.1803405990$'dır. Üç adım on basamak verir, seri ise yaklaşık 30 terim gerektirir.
:::

Dönüşüm $k_n$ yerine $k_{n+1} = \frac{1 - k_n'}{1 + k_n'}$ koyar. Küçük $k_n$ için bu, $\frac{k_n^2}{4}$'e yakındır. @fig:hygf-landen adımları $K$'nin grafiği üzerinde gösteriyor.

::: figure fig:hygf-landen {fig=n23-hygf-landen width=1}
Solda: $a_0 = 1$, $b_0 = \frac{1}{\sqrt2}$ için $a_n$ (üstteki noktalar) ve $b_n$ (alttaki noktalar) sayıları. Sağda: $n = 0, 1, 2$ için $K$'nin grafiği üzerindeki $(k_n, K(k_n))$ noktaları. Her adım modülü 0'a doğru kaydırır ve $K(k_n) = \frac{\pi a_n}{2 M}$ azalarak $\frac\pi2$'ye iner.
:::

## Teta fonksiyonları

$0 < q < 1$ için şöyle olsun:
$$ \vartheta_2(q) = \sum_{n \in \mathbb{Z}} q^{(n + 1/2)^2} , \qquad \vartheta_3(q) = \sum_{n \in \mathbb{Z}} q^{n^2} , \qquad \vartheta_4(q) = \sum_{n \in \mathbb{Z}} (-1)^n q^{n^2} . $$ {#eq:hygf-theta}
N8'de $\vartheta_3(e^{-\pi t})$ fonksiyonunun adı $\vartheta(t)$'dir. Bu seriler, aritmetik-geometrik ortalamanın indirgeme bağıntısını tam olarak çözer.

::: proposition prop:hygf-theta (Teta fonksiyonları ve K) {lean="none: Mathlib does not have these identities"}
$0 < q < 1$ olsun.

1. $\vartheta_3(q^2)^2 = \frac12 \big( \vartheta_3(q)^2 + \vartheta_4(q)^2 \big)$, $\; \vartheta_4(q^2)^2 = \vartheta_3(q) \, \vartheta_4(q)$ ve $\vartheta_3(q)^4 = \vartheta_2(q)^4 + \vartheta_4(q)^4$.
2. $M \big( \vartheta_3(q)^2, \vartheta_4(q)^2 \big) = 1$.
3. $k = \frac{\vartheta_2(q)^2}{\vartheta_3(q)^2}$ ile $0 < k < 1$, $k' = \frac{\vartheta_4(q)^2}{\vartheta_3(q)^2}$ ve $K(k) = \frac\pi2 \vartheta_3(q)^2$'dir.
:::

::: proof
*Madde 1.* Buradaki bütün çift seriler mutlak yakınsar, dolayısıyla terimlerinin sırasını değiştirebiliriz. $\vartheta_3(q)^2$ karesi, $q^{m^2 + n^2}$'nin bütün $(m, n) \in \mathbb{Z}^2$ üzerinden toplamıdır ve $\vartheta_4(q)^2$'de ek olarak $(-1)^{m + n}$ işareti vardır. $\vartheta_3(q)^2 + \vartheta_4(q)^2$'de yalnızca $m + n$'nin çift sayı olduğu ikililer, 2 çarpanıyla kalır. Bu ikililer, $(u, v) \in \mathbb{Z}^2$ ile $m = u + v$, $n = u - v$'dir ve $m^2 + n^2 = 2u^2 + 2v^2$'dir. Demek ki toplam $2 \vartheta_3(q^2)^2$'dir. Farkta ise $m + n$'nin tek sayı olduğu ikililer kalır. Bunlar $m = u + v + 1$, $n = u - v$'dir ve $m^2 + n^2 = 2 (u + \frac12)^2 + 2 (v + \frac12)^2$'dir. Demek ki
$$ \vartheta_3(q)^2 - \vartheta_4(q)^2 = 2 \, \vartheta_2(q^2)^2 . $$
$\vartheta_3(q) \vartheta_4(q)$ çarpımı, $(-1)^n q^{m^2 + n^2}$'nin toplamıdır. $m + n$'nin tek sayı olduğu $(m, n)$ ve $(n, m)$ ikilileri birbirini götürür. $m + n$'nin çift sayı olduğu ikililer $(-1)^{u - v} q^{2u^2 + 2v^2}$'nin toplamını verir ve bu $\vartheta_4(q^2)^2$'dir.

Son özdeşlik için $\vartheta_2(q)^2 = 2 \, \vartheta_2(q^2) \, \vartheta_3(q^2)$ gerekir. $q^{(m + 1/2)^2 + (n + 1/2)^2}$'nin toplamında $r = m + n + 1$ ve $s = m - n$ olsun. O zaman $r$ ve $s$, pariteleri farklı herhangi iki tam sayıdır ve üs $\frac12 (r^2 + s^2)$'dir. $r = 2i + 1$ ve $s = 2j$ olan ikililer $2 (i + \frac12)^2 + 2j^2$ üssünü ve $\vartheta_2(q^2) \vartheta_3(q^2)$ toplamını verir. $r$'nin çift, $s$'nin tek sayı olduğu ikililer aynısını verir. Şimdi
$$ \vartheta_3(q)^4 - \vartheta_4(q)^4 = \big( 2 \vartheta_3(q^2)^2 \big) \big( 2 \vartheta_2(q^2)^2 \big) = \vartheta_2(q)^4 . $$

*Madde 2.* $q \to 0$ iken $\vartheta_3(q)$ ve $\vartheta_4(q)$'nun ikisi de 1'e yakınsar. $\vartheta_3 > 0$'dır, dolayısıyla ikinci özdeşlik $\vartheta_4(q) \ge 0$ verir. $\vartheta_4(q) = 0$ ise $\vartheta_4(q^2) = 0$, $\vartheta_4(q^4) = 0$ ve böyle devam eder; bu, 1 limitiyle çelişir. Demek ki $(0, 1)$ üzerinde $\vartheta_4 > 0$'dır. $a_n = \vartheta_3(q^{2^n})^2$ ve $b_n = \vartheta_4(q^{2^n})^2$ olsun. O zaman $a_0 \ge b_0 > 0$'dır ve 1. madde $a_{n+1} = \frac12 (a_n + b_n)$ ve $b_{n+1} = \sqrt{a_n b_n}$ olduğunu söyler. Ortak limit 1'dir, çünkü $q^{2^n} \to 0$'dır.

*Madde 3.* 1. maddedeki son özdeşlik $k^2 + \vartheta_4(q)^4/\vartheta_3(q)^4 = 1$ verir, dolayısıyla $0 < k < 1$ ve $k' = \vartheta_4(q)^2/\vartheta_3(q)^2$'dir. Aritmetik-geometrik ortalama, $\lambda > 0$ için $M(\lambda \alpha, \lambda \beta) = \lambda M(\alpha, \beta)$'yı sağlar. Demek ki $M(1, k') = \vartheta_3(q)^{-2}$'dir ve @eq:hygf-k-agm, $K(k) = \frac\pi2 \vartheta_3(q)^2$ verir.
:::

Verilen bir $k$'ye hangi $q$ aittir? $t > 0$ ile $q = e^{-\pi t}$ ve $\tilde q = e^{-\pi/t}$ olsun. N8'in dönüşüm yasaları (@thm:psum-theta ve $x = \frac12$ ile @prop:psum-theta-two), $\vartheta_3(\tilde q) = \sqrt t \, \vartheta_3(q)$ ve $\vartheta_4(\tilde q) = \sqrt t \, \vartheta_2(q)$ olduğunu söyler. İkinci yasa, $t$ yerine $\frac1t$ ile, $\vartheta_2(\tilde q) = \sqrt t \, \vartheta_4(q)$ olduğunu söyler. Demek ki $q$'dan $\tilde q$'ya geçiş, $k$ ile $k'$'nün yerlerini değiştirir ve $K(k') = \frac\pi2 \vartheta_3(\tilde q)^2 = t \, K(k)$'dir. Bu yüzden
$$ q = e^{-\pi K(k')/K(k)} . $$ {#eq:hygf-nome}
$t = 1$ için $k = k' = \frac{1}{\sqrt2}$'dir. @exr:gmfn-lemniscate içindeki $K(\frac{1}{\sqrt2}) = \frac{\Gamma(1/4)^2}{4 \sqrt\pi}$ ve yansıma formülüyle 3. madde $\vartheta_3(e^{-\pi}) = \frac{\pi^{1/4}}{\Gamma(3/4)} = 1.0864348$ verir. Bu, N8'in ispatsız ifade ettiği @eq:psum-theta-one formülüdür.

::: check chk:hygf-quadratic
1. @eq:hygf-landen ile $K(0.8)$'i, $K$'nin daha küçük bir modüldeki değerinin bir katı olarak yazın.
2. $a = 1$, $b = 1$ için @eq:hygf-quadratic eşitliğinin iki tarafında $z$'nin ve $z^2$'nin katsayılarını karşılaştırın.
3. $q = e^{-\pi}$ için $\vartheta_3(q)$'yu $|n| \le 2$ olan terimlerden hesaplayın. Kalan ne kadar büyüktür?
:::
