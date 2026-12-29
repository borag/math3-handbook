---
title: "Kuvvet serileri ve kestirimler"
source: content/N15-several-complex-variables/01-holomorphic-functions/04-hsev-series.md
source_hash: "e7ce0b99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hsev-equivalent her noktanın yakınında bir kuvvet serisi bulur. Şimdi serinin ne kadar uzağa ulaştığını ve katsayılarının ne kadar büyük olduğunu soruyoruz.

::: theorem thm:hsev-taylor (Bir polidisk üzerinde Taylor serisi) {lean="none: not in Mathlib for several complex variables"}
$\Omega \subseteq \mathbb{C}^n$ açık, $f \in \mathcal{O}(\Omega)$ ve $P(a, r) \subseteq \Omega$ olsun. O zaman
$$ f(z) = \sum_\nu c_\nu (z - a)^\nu \quad \text{bütün şu noktalar için: } z \in P(a, r) , \qquad c_\nu = \frac{\partial^\nu f(a)}{\nu!} , $$ {#eq:hsev-taylor}
olur; burada $\partial^\nu = \partial_1^{\nu_1} \cdots \partial_n^{\nu_n}$'dir. Seri, her $K \subset P(a, r)$ kompakt kümesi üzerinde normal yakınsar: $\sup_K \lvert c_\nu (z - a)^\nu \rvert$ sayılarının toplamı sonludur. Bütün $s < r$ yarıçapları için $c_\nu$ katsayısı, $\mathbb{T}(a, s)$ simidi üzerindeki @eq:hsev-coefficient integralidir.

Seri tek türlü belirlidir: $\sum_\nu b_\nu (z - a)^\nu$, bir $P(a, t) \subseteq \Omega$ polidiskinin her $z$ noktasında $f(z)$'ye mutlak yakınsarsa bütün $\nu$'ler için $b_\nu = c_\nu$'dür.
:::

::: proof
$s < r$ olsun. O zaman $\overline{P}(a, s) \subset \Omega$'dır. @thm:hsev-equivalent ispatındaki 2'den 3'e adımı, $P(a, s)$ üzerinde, katsayıları $\mathbb{T}(a, s)$ üzerindeki @eq:hsev-coefficient olan $f(z) = \sum_\nu c_\nu (z - a)^\nu$ eşitliğini verir.

Şimdi $\sum_\nu b_\nu (z - a)^\nu$, bir $P(a, t) \subseteq \Omega$ polidiski üzerinde $f(z)$'ye mutlak yakınsasın. @lem:hsev-termwise lemmasını tekrar tekrar uygulayın. $\partial^\nu f$'nin $P(a, t)$ üzerindeki serisi bu seriden terim terim elde edilir. $z = a$'da yalnızca $b_\nu (z - a)^\nu$ terimi kalır ve $\partial^\nu (z - a)^\nu = \nu!$'dir. Demek ki $b_\nu = \partial^\nu f(a) / \nu!$'dir ve seri tek türlü belirlidir. $t = s$ ve $b_\nu = c_\nu$ için bu, @eq:hsev-taylor içindeki $c_\nu$ formülüdür. Formül $s$'yi içermez, dolayısıyla bütün $s < r$ yarıçapları aynı katsayıları verir. Her $z \in P(a, r)$ bir $P(a, s)$ içindedir ve @eq:hsev-taylor bütün $P(a, r)$ üzerinde geçerlidir.

$K \subset P(a, r)$ kompakt olsun. $\lvert z_j - a_j \rvert$'nin $K$ üzerindeki maksimumu $r_j$'den küçüktür, dolayısıyla bir $s < r$ için $K \subset \overline{P}(a, s)$'dir. Seri $a + s$'de mutlak yakınsar ve $\sup_K \lvert c_\nu (z - a)^\nu \rvert \le \lvert c_\nu \rvert s^\nu$'dür.
:::

Serinin yakınsadığı küme bir polidisk olmak zorunda değildir.

::: example ex:hsev-series (Bir seri ve bütün noktaları)
$f(z, w) = \frac{1}{3 - z - w}$ ve $\lvert z \rvert + \lvert w \rvert < 3$ için geometrik seri ve binom formülü şunu verir:
$$ f(z, w) = \sum_{m=0}^\infty \frac{(z + w)^m}{3^{m+1}} = \sum_{j, k \ge 0} \binom{j+k}{j} \frac{z^j w^k}{3^{j+k+1}} . $$ {#eq:hsev-binomial}
$j + k = m$ olan terimlerin mutlak değerlerinin toplamı $(\lvert z \rvert + \lvert w \rvert)^m / 3^{m+1}$'dir. Demek ki seri ancak ve ancak $\lvert z \rvert + \lvert w \rvert < 3$ ise mutlak yakınsar. $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde bu bir dikdörtgen değil, bir üçgendir. $0 < r < 3$ olan bütün $P(0, (r, 3 - r))$ bidisklerinin birleşimidir. Bölüm 2 böyle bölgeleri inceler.

$zw$'nin katsayısı $c_{(1,1)} = \frac{2}{27}$'dir. Kısım 1.3'ün programı onu $f$'nin birim simit üzerindeki değerlerinden bulur: $\zeta - z$'ye değil, $\zeta^{\nu + 1}$'e bölün. $N = 32$ ile hata $10^{-13}$'ten küçüktür.
:::

## Cauchy kestirimleri

::: proposition prop:hsev-estimates (Cauchy kestirimleri) {lean="none: not in Mathlib for several complex variables"}
$f$, $P(a, r) \subset \mathbb{C}^n$ üzerinde $\lvert f \rvert \le M$ ile holomorf olsun. O zaman her $\nu$ için
$$ \lvert \partial^\nu f(a) \rvert \le \nu! \, \frac{M}{r^\nu} . $$ {#eq:hsev-estimate}
$\Omega \subseteq \mathbb{C}^n$ açık, $f \in \mathcal{O}(\Omega)$, $K \subset \Omega$ kompakt ve $\delta > 0$ olsun. En az bir $w \in K$ için $\lvert z - w \rvert_\infty \le \delta$ olan bütün $z$'lerin $K_\delta$ kümesi $\Omega$ içinde olsun. O zaman
$$ \sup_K \lvert \partial^\nu f \rvert \le \nu! \, \delta^{-\lvert \nu \rvert} \sup_{K_\delta} \lvert f \rvert . $$ {#eq:hsev-compact-estimate}
:::

::: proof
$s < r$ olsun. $\mathbb{T}(a, s)$ üzerindeki @eq:hsev-coefficient integralinde integrandın büyüklüğü en çok $M / s^{\nu + 1}$'dir ve simit $(2\pi)^n s_1 \cdots s_n$ çarpanını katar. Demek ki $\lvert c_\nu \rvert \le M / s^\nu$'dür. $s \to r$ alın ve $c_\nu = \partial^\nu f(a) / \nu!$ eşitliğini kullanın.

İkinci kısım için $w \in K$ olsun. Merkezi $w$ ve bütün yarıçapları $\delta$ olan polidisk $K_\delta$ içindedir. @eq:hsev-estimate kestirimini orada uygulayın.
:::

::: corollary cor:hsev-liouville (Liouville teoremi) {lean="none: Mathlib has it as Differentiable.exists_const_forall_eq_of_bounded"}
$\mathbb{C}^n$ üzerinde sınırlı bir holomorf fonksiyon sabittir.
:::

::: proof
$\lvert f \rvert \le M$ olsun. $\nu \ne 0$ ve hepsi $R$'ye eşit yarıçaplar için @eq:hsev-estimate, her $R$ için $\lvert c_\nu \rvert \le M / R^{\lvert \nu \rvert}$ verir. Demek ki $c_\nu = 0$'dır ve $\mathbb{C}^n$ üzerindeki serinin yalnızca $c_0$ terimi vardır.
:::

## Ortalama değerler

Merkezdeki değer, yuvar ya da polidisk üzerindeki ortalamadır.

::: proposition prop:hsev-mean (Ortalama değerler) {lean="none: not in Mathlib for several complex variables"}
$E \subset \mathbb{C}^n$, $P(a, r)$ polidiski ya da $B(a, r)$ yuvarı olsun ve $f \in \mathcal{O}(E)$ olsun.

1. $f$, $E$ üzerinde integrallenebilir ise
$$ f(a) = \frac{1}{\lambda(E)} \int_E f \, d\lambda . $$ {#eq:hsev-mean}
2. $f \in L^2(E)$ ise
$$ \lvert f(a) \rvert^2 \, \lambda(E) \le \int_E \lvert f \rvert^2 \, d\lambda . $$ {#eq:hsev-l2-mean}
3. $\Omega \subseteq \mathbb{C}^n$ açık, $f \in \mathcal{O}(\Omega) \cap L^2(\Omega)$ ve $\delta > 0$ olsun. Bütün yarıçapları $\delta$ olan polidiski $\Omega$ içinde kalan her $z \in \Omega$ için
$$ \lvert f(z) \rvert^2 \le \frac{1}{(\pi \delta^2)^n} \int_\Omega \lvert f \rvert^2 \, d\lambda . $$ {#eq:hsev-l2-bound}
:::

::: proof
Fikir, önce, her biri $a$'dan geçen bir karmaşık doğru içinde olan $a$ merkezli çemberler üzerinden ortalama almaktır. $a = 0$ alabiliriz, çünkü bir öteleme $\lambda$'yı değiştirmez.

*Madde 1.* $\theta \in [0, 2\pi]$ için $\zeta \mapsto e^{i\theta} \zeta$ dönüşümü $E$'yi $E$ üzerine gönderir. $\mathbb{R}^{2n}$'deki uzunlukları korur, dolayısıyla @prop:cvar-rotation gereğince $\lambda$'yı korur. Demek ki $\int_E f(e^{i\theta} \zeta) \, d\lambda(\zeta)$, her $\theta$ için aynı $I = \int_E f \, d\lambda$ sayısıdır ve aynısı $\lvert f \rvert$ için de geçerlidir. @thm:fub-tonelli gereğince $f(e^{i\theta} \zeta)$ fonksiyonu $[0, 2\pi] \times E$ üzerinde integrallenebilirdir. @thm:fub-fubini gereğince
$$ I = \frac{1}{2\pi} \int_0^{2\pi} \int_E f(e^{i\theta} \zeta) \, d\lambda(\zeta) \, d\theta = \int_E \biggl( \frac{1}{2\pi} \int_0^{2\pi} f(e^{i\theta} \zeta) \, d\theta \biggr) d\lambda(\zeta) . $$
$\zeta \in E$'yi sabitleyin. $\tau \mapsto f(\tau \zeta)$ fonksiyonu, $\lvert \tau \rvert \le 1$ kapalı diskini içeren bir açık küme üzerinde holomorftur. @prop:cif-mean-value gereğince içteki ortalama $f(0)$'dır. Demek ki $I = \lambda(E) f(0)$'dır.

*Madde 2.* $E$ kümesinin ölçüsü sonludur, dolayısıyla $f \in L^2(E)$ integrallenebilirdir. Madde 1 ve iki üssü de 2 olan Hölder eşitsizliği, @thm:lsp-holder, gereğince
$$ \lambda(E) \lvert f(a) \rvert \le \int_E \lvert f \rvert \cdot 1 \, d\lambda \le \lambda(E)^{1/2} \Bigl( \int_E \lvert f \rvert^2 \, d\lambda \Bigr)^{1/2} . $$
İki yanın karesini alın ve $\lambda(E)$'ye bölün. *Madde 3*, hacmi $(\pi\delta^2)^n$ olan $z$ merkezli polidisk için madde 2'dir.
:::

Burada $f$, $E$'nin kapanışına genişlemek zorunda değildir. $\Delta^2$ üzerinde $f = 1 + zw$ için @eq:hsev-l2-mean eşitsizliğinin iki yanı $\pi^2$ ve $\pi^2 + \frac{\pi^2}{4}$'tür: serinin öteki terimleri integrale katkıda bulunur, ama merkezdeki değere bulunmaz.

::: check chk:hsev-series
1. $\frac{1}{3 - z - w}$ serisinde $z^2 w$'nin katsayısı nedir? Bunu, $\lvert f \rvert \le 1$ olan $P(0, (1, 1))$ polidiski üzerindeki Cauchy kestirimiyle karşılaştırın.
2. $\Omega = B_2$ ve $a = 0$ olsun. @thm:hsev-taylor, hangi $(r_1, r_2)$ yarıçapları için serinin $P(0, r)$ içinde yakınsadığını garanti eder?
3. @prop:hsev-mean önermesinin 1 numaralı maddesinin ispatı, $a = 0$ için $E$'nin hangi iki özelliğini kullanır? Bu özellikleri taşıyan başka bir açık küme söyleyin.
:::
