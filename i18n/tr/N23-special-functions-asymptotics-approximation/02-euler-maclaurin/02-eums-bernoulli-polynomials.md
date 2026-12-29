---
title: Bernoulli polinomları
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/02-eums-bernoulli-polynomials.md
source_hash: "d322c985"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve kurallar

Bernoulli sayıları, $\frac{t}{e^t - 1}$'in kuvvet serisindeki katsayılardır. Bir $e^{xt}$ çarpanı onlardan polinomlar yapar.

::: definition def:eums-bernoulli-polynomial (Bernoulli polinomları) {lean="none: the tie to Polynomial.bernoulli comes with the Lean module"}
$x \in \mathbb{C}$ olsun. $n = 0, 1, 2, \dots$ için $B_n(x)$ sayıları şu eşitlikteki katsayılardır:
$$ \frac{t \, e^{xt}}{e^t - 1} = \sum_{n=0}^{\infty} \frac{B_n(x)}{n!} \, t^n , \qquad |t| < 2\pi , $$ {#eq:eums-generating}
burada sol tarafın $t = 0$'daki değeri 1'dir. $B_n$ fonksiyonuna $n$. dereceden **Bernoulli polinomu** (Bernoulli polynomial) denir.
:::

Sol taraf $|t| < 2\pi$ diskinde holomorftur, dolayısıyla kuvvet serisi vardır. $x = 0$ için bu, @eq:laur-bernoulli eşitliğidir ve bu yüzden $B_n(0) = B_n$'dir. O seriyi $e^{xt} = \sum_n x^n t^n / n!$ ile çarpar ve katsayıları karşılaştırırız:
$$ B_n(x) = \sum_{k=0}^{n} \binom nk B_k \, x^{n-k} . $$ {#eq:eums-bernoulli-expansion}
Demek ki $B_n$, başkatsayısı $B_0 = 1$ olan $n$. dereceden bir polinomdur. İlkleri şunlardır:
$$ B_0(x) = 1 , \qquad B_1(x) = x - \tfrac12 , \qquad B_2(x) = x^2 - x + \tfrac16 , \qquad B_3(x) = x^3 - \tfrac32 x^2 + \tfrac12 x . $$ {#eq:eums-first-polynomials}

::: proposition prop:eums-bernoulli-rules (Bernoulli polinomları için kurallar) {lean="none: Mathlib has parts 1 to 3; the tie comes with the Lean module"}
Her $x \in \mathbb{C}$ için:

1. $n \ge 1$ için $B_n'(x) = n B_{n-1}(x)$.
2. $n \ge 1$ için, $x^0 = 1$ olmak üzere, $B_n(x + 1) - B_n(x) = n x^{n-1}$.
3. $n \ge 0$ için $B_n(1 - x) = (-1)^n B_n(x)$.
4. $n \ge 1$ için $\int_0^1 B_n(u) \, du = 0$.
5. $n \ne 1$ için $B_n(1) = B_n$ ve $B_1(1) = \frac12 = -B_1$.
:::

::: proof
*Madde 1.* @eq:eums-bernoulli-expansion ve $(n - k) \binom nk = n \binom{n-1}{k}$ gereğince $B_n$'nin türevi $\sum_{k=0}^{n-1} n \binom{n-1}{k} B_k x^{n-1-k} = n B_{n-1}(x)$'tir.

*Madde 2.* @eq:eums-generating eşitliğinin $x + 1$ ile $x$'teki farkı şudur:
$$ \frac{t \, e^{xt} (e^t - 1)}{e^t - 1} = t \, e^{xt} = \sum_{n=1}^{\infty} \frac{n x^{n-1}}{n!} \, t^n . $$
$t^n$'nin katsayılarını karşılaştırın.

*Madde 3.* Payı ve paydayı $e^{-t}$ ile çarpın:
$$ \frac{t \, e^{(1 - x) t}}{e^t - 1} = \frac{t \, e^{-xt}}{1 - e^{-t}} = \frac{(-t) \, e^{x (-t)}}{e^{-t} - 1} . $$
Sağ taraf, $t$ yerine $-t$ konmuş @eq:eums-generating eşitliğidir, dolayısıyla katsayıları $(-1)^n B_n(x) / n!$'dir.

*Madde 4.* $x = 0$'da 1. ve 2. madde gereğince $n \ge 1$ için $\int_0^1 B_n(u) \, du = \frac{B_{n+1}(1) - B_{n+1}(0)}{n + 1} = 0^n = 0$.

*Madde 5.* İkinci maddede $x = 0$ koyun. $B_n(1) - B_n(0)$ farkı $n \ge 2$ için 0, $n = 1$ için 1'dir. $n = 0$ için iki değer de 1'dir.
:::

N8, bir polinom ailesini $B_0(x) = 1$ değeriyle ve 1. ile 4. maddelerdeki iki kuralla tanımlar (@eq:ltwo-bernoulli-polynomials). Bu kurallar aileyi belirler, dolayısıyla aile aynı ailedir.

Jacob Bernoulli'yi bu sayılara götüren neden 2. maddeydi. $m \ge 1$ ve $N \ge 1$ tam sayıları için $n = m + 1$ alır ve $x = 0, 1, \dots, N - 1$ için eşitlikleri toplarız:
$$ \sum_{k=0}^{N-1} k^m = \frac{B_{m+1}(N) - B_{m+1}}{m + 1} . $$ {#eq:eums-power-sums}
Örneğin $\sum_{k=0}^{N-1} k^2 = \frac13 B_3(N) = \frac13 N^3 - \frac12 N^2 + \frac16 N$'dir.

@fig:eums-bernoulli, $[0, 1]$ üzerinde ilk dört polinomu gösterir. Madde 3 gereğince $B_n$'nin grafiği, $n$ çift sayıysa $x = \frac12$ doğrusuna göre, $n$ tek sayıysa $(\frac12, 0)$ noktasına göre simetriktir.

::: figure fig:eums-bernoulli {fig=n23-eums-bernoulli width=0.72}
$[0, 1]$ üzerinde $B_1$ (düz çizgi), $B_2$ (kesikli), $B_3$ (noktalı) ve $B_4$ (çizgi ve nokta) Bernoulli polinomları. 0'da ve 1'de eğrilerin değerleri $\mp\frac12$, $\frac16$, $0$ ve $-\frac1{30}$'dur.
:::

## İşaret

Resimde $B_2$ en büyük değerini iki uçta alır, $B_4$ ise orada en küçük değerini alır. Bu, taraf değiştirerek böyle sürer ve sonraki kısımdaki iyi hata sınırlarının nedenidir.

::: lemma lem:eums-sign (Bir Bernoulli polinomunun işareti) {lean="none: Mathlib has no statement on the sign of Bernoulli polynomials"}
Her $m \ge 1$ tam sayısı için:

1. $0 < x < \frac12$ için $(-1)^m B_{2m-1}(x) > 0$.
2. $0 < x < 1$ için $(-1)^m (B_{2m}(x) - B_{2m}) > 0$; $x = 0$ ve $x = 1$ için fark 0'dır.
3. $(-1)^{m+1} B_{2m} > 0$.
:::

::: proof
Plan, 1. madde için $m$ üzerinden bir tümevarımdır; bunun içinde 2. madde aynı $m$ için 1. maddeden çıkar. Madde 3, 2. maddeden çıkar.

*Başlangıç.* $m = 1$ için 1. madde $\frac12 - x > 0$ der.

*$m$ için 1. madde, $m$ için 2. maddeyi verir.* $g(x) = (-1)^m (B_{2m}(x) - B_{2m})$ olsun. O zaman $g(0) = 0$'dır ve $(0, \frac12)$ üzerinde $g'(x) = 2m (-1)^m B_{2m-1}(x) > 0$'dır. Demek ki $(0, \frac12]$ üzerinde $g > 0$'dır. $g(1 - x) = g(x)$ simetrisi gereğince $(0, 1)$ üzerinde $g > 0$ ve $g(1) = 0$'dır.

*$m$ için 1. madde, $m + 1$ için 1. maddeyi verir.* $h(x) = (-1)^{m+1} B_{2m+1}(x)$ olsun. İkinci türevi şudur:
$$ h''(x) = (2m + 1)(2m) \, (-1)^{m+1} B_{2m-1}(x) < 0 , \qquad 0 < x < \tfrac12 . $$
Demek ki $h$, $[0, \frac12]$ üzerinde kesin içbükeydir. @prop:laur-bernoulli gereğince $h(0) = (-1)^{m+1} B_{2m+1} = 0$, $B_{2m+1}(\frac12) = -B_{2m+1}(\frac12)$ simetrisi gereğince $h(\frac12) = 0$'dır. Bir aralığın iki ucunda da 0 olan kesin içbükey bir fonksiyon içeride pozitiftir.

*Madde 3.* $(-1)^m (B_{2m}(x) - B_{2m})$'nin $[0, 1]$ üzerindeki integrali 2. madde gereğince pozitiftir. @prop:eums-bernoulli-rules önermesinin 4. maddesi gereğince bu integral $-(-1)^m B_{2m}$'dir.
:::

## Periyodik genişleme

*Periyodik Bernoulli fonksiyonu* şudur:
$$ \tilde B_n(x) = B_n(x - \lfloor x \rfloor) , \qquad x \in \mathbb{R} . $$ {#eq:eums-periodic}
Periyodu 1'dir. $n \ge 2$ için süreklidir, çünkü $B_n(1) = B_n(0)$'dır. $n = 1$ için her $k$ tam sayısında sıçrar: oradaki değer $\tilde B_1(k) = -\frac12$, sağdan limit $-\frac12$, soldan limit $\frac12$'dir. @prop:eums-bernoulli-rules önermesinin 1. maddesi gereğince
$$ \tilde B_{n+1}'(x) = (n + 1) \tilde B_n(x) , \qquad x \in \mathbb{R} \setminus \mathbb{Z} , \; n \ge 1 . $$ {#eq:eums-periodic-derivative}
@fig:eums-periodic içinde görüldüğü gibi, her integral alma adımı fonksiyonu daha pürüzsüz yapar.

::: figure fig:eums-periodic {fig=n23-eums-periodic width=1}
$[-1, 3]$ üzerinde $\tilde B_1$, $\tilde B_2$ ve $\tilde B_3$ periyodik fonksiyonları. Birincisi tam sayılarda sıçrar ve noktalar oradaki değerlerini gösterir. İkincisinin tam sayılarda köşeleri vardır. Üçüncüsünün sürekli bir türevi vardır.
:::

::: proposition prop:eums-fourier (Periyodik Bernoulli fonksiyonlarının Fourier serisi) {lean="none: Mathlib has the case n at least 2; the tie comes with the Lean module"}
$n \ge 1$ olsun. O zaman
$$ \tilde B_n(x) = - \frac{n!}{(2\pi i)^n} \sum_{k \ne 0} \frac{e^{2\pi i k x}}{k^n} $$ {#eq:eums-fourier}
eşitliği şu anlamda geçerlidir.

1. $n \ge 2$ için seri $\mathbb{R}$ üzerinde mutlak ve düzgün yakınsar ve eşitlik her $x \in \mathbb{R}$ için geçerlidir.
2. $n = 1$ için, toplam $0 < |k| \le K$ üzerinden toplamların $K \to \infty$ iken limiti olarak anlaşılırsa, eşitlik her $x \in \mathbb{R} \setminus \mathbb{Z}$ için geçerlidir. Bu kısmi toplamlar, her $\delta \in (0, \frac12)$ için $[\delta, 1 - \delta]$ üzerinde düzgün yakınsar. $x \in \mathbb{Z}$ için her kısmi toplam 0'dır.
:::

::: proof
*Madde 1*, $0 \le x \le 1$ için @prop:ltwo-bernoulli önermesidir ve iki tarafın da periyodu 1'dir.

*Madde 2.* $k$'li ve $-k$'li terimler birlikte şu kısmi toplamı verir:
$$ S_K(x) = - \frac1\pi \sum_{k=1}^{K} \frac{\sin 2\pi k x}{k} . $$
Bu, $x \in \mathbb{Z}$ için ve ayrıca $x = \frac12$ için 0'dır. $0 < x < 1$ olsun. Türev, kosinüslerin bir toplamıdır ve Dirichlet çekirdeğinin toplam formülü şunu verir:
$$ S_K'(x) = - 2 \sum_{k=1}^{K} \cos 2\pi k x = 1 - \frac{\sin (2K + 1) \pi x}{\sin \pi x} . $$
$\frac12$'den $x$'e integral alırız:
$$ S_K(x) = x - \frac12 - \int_{1/2}^{x} \frac{\sin (2K + 1) \pi u}{\sin \pi u} \, du . $$
$x \in [\delta, 1 - \delta]$ için integral yolu üzerinde $\sin \pi u \ge \sin \pi \delta$'dır. Kısmi integrasyon $\sin (2K + 1) \pi u$'yu $-\cos((2K + 1) \pi u) / ((2K + 1) \pi)$'ye götürür. Demek ki integral mutlak değerce en çok
$$ \frac{1}{(2K + 1) \pi} \Big( \frac{2}{\sin \pi \delta} + \frac{\pi}{2 \sin^2 \pi \delta} \Big) $$
kadardır ve bu, 0'a yakınsar. $x - \frac12$ limiti $\tilde B_1(x)$'tir.
:::

Bir tam sayıda $n = 1$ için kısmi toplamların limiti $-\frac12$ değeri değil, $\tilde B_1$'in iki tek yanlı limitinin ortalaması olan 0'dır. Bunun bir integralde etkisi yoktur.

Çift $n = 2m$ için $-\frac{(2m)!}{(2\pi i)^{2m}}$ çarpanı $(-1)^{m+1} \frac{(2m)!}{(2\pi)^{2m}}$'dir. $x = 0$'da bütün $k^{-2m}$ terimleri pozitiftir, dolayısıyla
$$ B_{2m} = (-1)^{m+1} \, \frac{2 \, (2m)!}{(2\pi)^{2m}} \, \zeta(2m) , \qquad |\tilde B_{2m}(x)| \le |B_{2m}| \quad (x \in \mathbb{R}) . $$ {#eq:eums-bernoulli-size}
Birinci eşitlik @eq:gz-zeta-even eşitliğidir. İkinci iddia, $|e^{2\pi i k x}| = 1$ olduğu için geçerlidir. $1 < \zeta(2m) \le \zeta(2) < 2$ ve $\zeta(2m) \to 1$ olduğundan $|B_{2m}|$ sayıları önce azalır, sonra her geometrik diziden daha hızlı büyür: $B_{12} = -0.253$, $B_{20} = -529$ ve $B_{30} = 6.0 \cdot 10^8$.

::: check chk:eums-bernoulli-polynomials
1. $B_3(\frac14)$'ü hesaplayın ve işaretini @lem:eums-sign ile karşılaştırın.
2. $\tilde B_1(2.75)$ kaçtır ve $\tilde B_2(-0.5)$ kaçtır?
3. @eq:eums-fourier eşitliğinde $x = \frac14$ ve $n = 1$ koyun. Hangi bilinen seriyi elde edersiniz?
:::
