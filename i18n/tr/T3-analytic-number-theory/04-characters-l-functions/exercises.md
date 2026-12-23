---
title: "Alıştırmalar"
source: content/T3-analytic-number-theory/04-characters-l-functions/exercises.md
source_hash: "22b736ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:anch-mod-eight {level=1}
$8$ modülündeki bir karakteri $\chi(3)$ ve $\chi(5)$ belirler.

1. $8$ modülündeki bütün karakterleri yazın ve hangilerinin ilkel olduğunu @lem:anch-induced ile bulun.
2. $16$ modülündeki kaç karakter ilkeldir? Bunları $-1$ ve $5$'teki değerleriyle betimleyin.
:::

::: exercise exr:anch-values {level=1}
$q$ modülündeki bir karakterin her değerinin $0$ ya da mertebesi $\varphi(q)$'yu bölen bir birim kök olduğunu gösterin. $63$ modülündeki bütün $\chi$ karakterleri ve $63$ ile aralarında asal olan bütün $n$'ler için $\chi(n)^m = 1$ olan en küçük $m \ge 1$'i bulun ve onu $\varphi(63)$ ile karşılaştırın.
:::

::: exercise exr:anch-two-m {level=1}
$m$ tek sayı olsun. $2m$ modülündeki hiçbir karakterin ilkel olmadığını gösterin. @eq:anch-primitive-count formülünü kullanmayın.
:::

::: exercise exr:anch-mean-square {level=1}
$c_a$, $q$ modülündeki $a$ sınıfları için karmaşık sayılar olsun. $q$ modülündeki bütün $\chi$ karakterleri üzerinden $\big| \sum_a c_a \chi(a) \big|^2$'nin ortalamasının $\sum_{\gcd(a, q) = 1} |c_a|^2$ olduğunu gösterin. Buradan, $N < q$ için $|\sum_{n \le N} \chi(n)|^2$'nin $q$ modülündeki bütün karakterler üzerinden ortalamasının en çok $N$ olduğunu çıkarın.
:::

::: exercise exr:anch-primitive-count {level=2}
$\varphi^*(q)$, $q$ modülündeki ilkel karakterlerin sayısı olsun ve bütün $q$'lar için $\sum_{d \mid q} \varphi^*(d) = \varphi(q)$ olduğunu varsayın.

1. $\varphi^*$'ın çarpımsal olduğunu göstermek için @thm:arf-mobius-inversion teoremini kullanın.
2. $\varphi^*(p^k)$'yi bulun ve @eq:anch-primitive-count formülünü ispatlayın.
:::

::: exercise exr:anch-gauss-induced {level=2}
$q$ modülündeki $\chi$'yi $f$ modülündeki $\chi^*$ ilkel karakteri indüklesin ve $r = \frac qf$ olsun. $g(\chi) = \mu(r) \chi^*(r) g(\chi^*)$ olduğunu gösterin. Hangi $\chi$'ler için $g(\chi) = 0$'dır?
:::

::: exercise exr:anch-power-solutions {level=2}
$p$ bir asal, $k \ge 1$ ve $d = \gcd(k, p - 1)$ olsun.

1. $p$ modülünde tam olarak $d$ karakterin $\chi^k = \chi_0$'ı sağladığını gösterin.
2. $p \nmid a$ için $x^k \equiv a \pmod p$ denkliğinin $p$ modülünde $\sum_{\chi^k = \chi_0} \chi(a)$ tane $x$ çözümü olduğunu gösterin.
3. $13$ modülündeki hangi $a$'lar için $x^4 \equiv a$'nın bir çözümü vardır?
:::

::: exercise exr:anch-jacobi-sum {level=2}
Bir $p$ asalı modülündeki $\chi$ ve $\psi$ karakterleri için $J(\chi, \psi) = \sum_{n \bmod p} \chi(n) \psi(1 - n)$ olsun; bu bir Jacobi toplamıdır.

1. $\chi$, $\psi$ ve $\chi\psi$, $\chi_0$'dan farklı olsun. $J(\chi, \psi) = \frac{g(\chi) g(\psi)}{g(\chi\psi)}$ ve $|J(\chi, \psi)| = \sqrt p$ olduğunu gösterin.
2. $p = 4k + 1$ olsun. $p$'nin iki tam sayının karelerinin toplamı olduğunu gösterin.
3. $13$ modülünde $\chi(2) = i$ olan karakter için $J(\chi, \chi)$'yi hesaplayın ve 2. maddeyi kontrol edin.
:::

::: exercise exr:anch-lower-sum {level=2}
$\chi$, $q > 1$ modülünde ilkel bir karakter ve $S(t) = \sum_{n \le t} \chi(n)$ olsun. $g(\chi)$'yi $S(t)$'nin $[0, q]$ üzerinde bir integrali olarak yazın ve bir $t$ için $|S(t)| \ge \frac{\sqrt q}{2\pi}$ olduğunu gösterin.
:::

::: exercise exr:anch-l-one-odd {level=2}
$\chi$, $q$ modülünde, tek olan ilkel bir karakter olsun. Fonksiyonel denklemi ve @prop:anch-continuation önermesini kullanarak $L(1, \chi) = \frac{\pi i \, g(\chi)}{q^2} \sum_{a = 1}^q a \bar\chi(a)$ olduğunu gösterin. $L(1, \chi_{-7})$'yi bulun. (T2, $\chi_D$ için bu toplamı bir sınıf sayısı olarak okur.)
:::

::: exercise exr:anch-negative-values {level=2}
$\chi$, $q$ modülünde, ilkel olan ya da olmayan bir karakter ve $n \ge 0$ bir tam sayı olsun.

1. $\chi(-1) = (-1)^n$ ise, $n = 0$ ve $q = 1$ durumu dışında, $L(-n, \chi) = 0$ olduğunu gösterin.
2. $\chi(-1) = (-1)^{n + 1}$ ve $n \ge 1$ ise $L(-n, \chi) \neq 0$ olduğunu gösterin.
3. $L(0, \chi) = 0$ olan, tek olan bir $\chi$ karakteri bulun; yani $\chi(-1) = -1$ olsun.
:::

::: exercise exr:anch-pv-even {level=3}
$\chi$, $q > 1$ modülünde, çift olan ilkel bir karakter ve $1 \le N < q$ ile $S = \sum_{n \le N} \chi(n)$ olsun.

1. $m = 2N + 1$ ile $S = \frac{1}{2 g(\bar\chi)} \sum_{a = 1}^{q - 1} \bar\chi(a) \frac{\sin(\pi a m/q)}{\sin(\pi a/q)}$ olduğunu gösterin. Buradan $|S| < \frac1\pi \sqrt q \log \frac{4q}{\pi}$ sonucunu çıkarın.
2. Bunu, mutlak bir sabitle, $|S| \le \frac{2}{\pi^2} \sqrt q \log q + O(\sqrt q)$ olarak iyileştirin. $|\sin x| = \frac2\pi - \frac4\pi \sum_{k \ge 1} \frac{\cos 2kx}{4k^2 - 1}$ ve $\frac{\sin^2 lx}{\sin x} = \sum_{j = 1}^l \sin (2j - 1)x$ eşitliklerini kullanabilirsiniz.
:::

::: exercise exr:anch-gauss-squares {level=3}
$p$, $2$'den farklı bir asal olsun ve $p \nmid c$ için $K(c) = \sum_{ab \equiv c} e(\frac{a + b}{p})$ olsun; burada $a$ ve $b$, $p$ modülünde $ab \equiv c$ olan sınıfları dolaşır.

1. $\chi$, $p$ modülündeki bütün karakterleri dolaşmak üzere, $\sum_\chi g(\chi)^2 = (p - 1) K(1)$ olduğunu gösterin.
2. Bunu, $K(1) = 2.0489$ olan $p = 7$ için kontrol edin.
3. $\sum_{c = 1}^{p - 1} |K(c)|^2 = p^2 - p - 1$ olduğunu gösterin. Demek ki her $c$ için $|K(c)| < p$'dir.
:::

::: exercise exr:anch-hurwitz-functional {level=3}
Bu, $L(s, \chi)$'nin fonksiyonel denklemini teta fonksiyonları olmadan verir. $0 < a \le 1$ olsun.

1. $-2 < \sigma < -1$ için $\zeta(s, a) = - \frac{s(s + 1)}{2} \int_0^\infty \tilde B_2(v - a) \, v^{-s - 2} \, dv$ olduğunu gösterin; burada integral, $T \to \infty$ iken $[0, T]$ üzerindeki integrallerin limitidir.
2. $0 < \operatorname{Re} w < 1$ için $\int_0^\infty v^{w - 1} e^{\pm iv} \, dv = \Gamma(w) e^{\pm \pi i w/2}$ eşitliğini kullanabilirsiniz. $\tilde B_2(x) = \frac{1}{\pi^2} \sum_{n \ge 1} \frac{\cos 2\pi nx}{n^2}$ serisini yerleştirin ve $-2 < \sigma < -1$ için şunu gösterin:
$$ \zeta(s, a) = \frac{\Gamma(1 - s)}{(2\pi)^{1 - s}} \sum_{n = 1}^\infty \frac{e^{-\pi i (1 - s)/2} \, e(na) + e^{\pi i (1 - s)/2} \, e(-na)}{n^{1 - s}} . $$
3. $\chi$, $q > 1$ modülünde ilkel olsun. @eq:anch-l-asymmetric eşitliğini çıkarın.
:::

::: exercise exr:anch-off-line {level=4 source=davenportheilbronn1936}
$\chi$, $5$ modülünde $\chi(2) = i$ olan karakter ve $\kappa = \tan(\frac12 \arg W(\chi)) = 0.284079\ldots$ olsun. $f(s) = \frac{1 - i\kappa}{2} L(s, \chi) + \frac{1 + i\kappa}{2} L(s, \bar\chi)$ alın.

1. $5$ modülünde $n \equiv 1, 2, 3, 4, 5$ için $c_n = 1, \kappa, -\kappa, -1, 0$ olmak üzere $f(s) = \sum c_n n^{-s}$ olduğunu ve $f$'nin, $L(s, \chi_{-4})$ gibi, $s$ ve $1 - s$ ile bir fonksiyonel denklemi olduğunu gösterin.
2. $f$'nin $0.81 + 85.70 i$ yakınında bir sıfırını bilgisayarla bulun. Onun kritik doğru üzerinde olmadığından ne kadar eminsiniz?
3. Bu türden fonksiyonları Davenport ve Heilbronn'un makalelerinde okuyun. $L(s, \chi)$'nin hangi özelliği $f$'de yoktur?
:::

::: exercise exr:anch-schur {level=4 source=schur1918}
Schur'un eşitsizlik üzerine notunu ya da Davenport'un kitabının Bölüm 23'ünü okuyun. Sonra, $q > 1$ modülünde ilkel bir $\chi$ ve $S = \sum_{n \le N} \chi(n)$ için eşitsizliği şu kısa yolla ispatlayın.

1. $|S| \le \frac{2}{\sqrt q} \sum_{1 \le a < q/2} \frac{1}{\sin(\pi a/q)}$ olduğunu gösterin.
2. $|S| < \sqrt q \log q$ elde etmek için $0 \le x \le \frac12$ aralığında $\sin \pi x \ge 2x$'i ve $\frac1a < \log \frac{2a + 1}{2a - 1}$'i kullanın.
:::

::: exercise exr:anch-compute {level=2 compute=true}
$2$'den farklı bir $p$ asalı için $M(p)$, $x$ üzerinden $\big| \sum_{n \le x} \big( \frac np \big) \big|$'nin en büyük değeri olsun. $2$'den farklı bütün $p \le 10^5$ asalları için $r(p) = \frac{M(p)}{\sqrt p}$'yi hesaplayın. $4k + 1$ ve $4k + 3$ asalları için ortalamaları karşılaştırın. Farkı açıklayabilir misiniz?
:::

::: exercise exr:anch-lean {level=2 lean=true}
Mathlib'de $q$ modülünde bir karakter, `ZMod q` üzerinde bir fonksiyon olan bir `DirichletCharacter ℂ q`'dur ve esas karakter `1`'dir. Bir $\chi \neq \chi_0$ karakterinin tam bir kalan sistemi üzerinden toplamının $0$ olduğunu, @thm:anch-orthogonality ispatındaki gibi, Lean'de ispatlayın.
:::

## Konuşalım

- Karmaşık sayıların, $7$ rakamıyla biten asalları saymaya neden yardım ettiğini bir arkadaşınıza açıklayın.
- En küçük periyot ile bir karakterin kondüktörü arasındaki farkı öğretin.
- Proje: bir $q \le 50$ için $q$ modülündeki bütün ilkel karakterlerin kısmi toplamlarını düzlemde yollar olarak çizin. Çift ve tek karakterleri karşılaştırın.
