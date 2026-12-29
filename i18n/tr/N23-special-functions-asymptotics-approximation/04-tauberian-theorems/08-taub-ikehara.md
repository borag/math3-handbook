---
title: "Wiener ve Ikehara'nın teoremi"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/08-taub-ikehara.md
source_hash: "fe02e9f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir Laplace dönüşümünden bir fonksiyona

Son kısımda asal sayılar faktöriyeller yoluyla ortaya çıktı. $\zeta$'dan $\psi$'ye daha doğrudan bir yol vardır ve bu yol birçok aritmetik fonksiyon için işler. Bir $S$ fonksiyonunu yalnızca Laplace dönüşümü yoluyla biliyoruz ve dönüşümün bir kutbu var. $S$'nin büyümesini istiyoruz.

::: theorem thm:taub-wiener-ikehara (Wiener-Ikehara teoremi) {lean="none: Mathlib has the form for Dirichlet series, WienerIkehara.tendsto_sum_div, with a bound for the sums as a hypothesis"}
$S \colon [0, \infty) \to [0, \infty)$ azalmayan olsun ve $f(s) = \int_0^\infty S(t) e^{-st} \, dt$, $\operatorname{Re} s > 1$ için yakınsasın. $c \ge 0$ olsun. Her $\lambda > 0$ için
$$ \tau \mapsto f(1 + \sigma + i\tau) - \frac{c}{\sigma + i\tau} , \qquad \sigma > 0 , $$
fonksiyonlarının, $\sigma \to 0+$ iken $|\tau| \le \lambda$ üzerinde düzgün yakınsadığını varsayın. O zaman $t \to \infty$ iken $e^{-t} S(t) \to c$ olur.
:::

::: proof
Planın dört satırı vardır. $t \ge 0$ için $h(t) = e^{-t} S(t)$, $t < 0$ için $h(t) = 0$ olsun.

- Varsayım ve Riemann-Lebesgue lemması, @def:taub-fejer-kernel tanımındaki her $F_\lambda$ çekirdeği için $(F_\lambda * h)(x) \to c$ verir.
- $F_1 * h$ ortalaması sınırlıdır ve $S$ azalmayandır. Demek ki $h$ sınırlıdır.
- Aynı nedenle $h$ yavaş azalandır.
- Bütün $F_\lambda$'ların ailesi için Pitt teoremi $h(x) \to c$ verir.

*Adım 1. Her $\lambda > 0$ için $(F_\lambda * h)(x)$ sonludur ve $x \to \infty$ iken $c$'ye yakınsar.* $\sigma > 0$ için $h(t) e^{-\sigma t}$ fonksiyonu integrallenebilirdir, çünkü $h \ge 0$ ve $f(1 + \sigma)$ sonludur. Şöyle tanımlayalım:
$$ G_\sigma(\xi) = f(1 + \sigma + 2\pi i \xi) - \frac{c}{\sigma + 2\pi i \xi} = \int_0^\infty (h(t) - c) \, e^{-\sigma t} e^{-2\pi i t \xi} \, dt . $$
Çekirdek, ters çevirme gereğince (@thm:ftr-inversion) $F_\lambda(x) = \int_{-\lambda}^{\lambda} \hat F_\lambda(\xi) e^{2\pi i x \xi} \, d\xi$ eşitliğini sağlar. Bunu $F_\lambda(x - t)$ için yerine koyar ve integralin sırasını değiştiririz (@thm:fub-fubini). Buna izin vardır, çünkü $|h(t) - c| e^{-\sigma t}$ integrallenebilirdir ve $\hat F_\lambda$ sonlu bir aralıkta sınırlıdır. Demek ki
$$ \int_0^\infty F_\lambda(x - t) (h(t) - c) \, e^{-\sigma t} \, dt = \int_{-\lambda}^{\lambda} \hat F_\lambda(\xi) \, e^{2\pi i x \xi} \, G_\sigma(\xi) \, d\xi . $$ {#eq:taub-ikehara-identity}
Şimdi sabit $x$ ile $\sigma \to 0+$ olsun. $[-\lambda, \lambda]$ üzerinde sürekli $G_\sigma$ fonksiyonları bir $G$ fonksiyonuna düzgün yakınsar, dolayısıyla $G$ süreklidir ve sağ taraf $J_\lambda(x) = \int_{-\lambda}^{\lambda} \hat F_\lambda(\xi) e^{2\pi i x \xi} G(\xi) \, d\xi$'ye yakınsar. Sol taraf, $F_\lambda(x - t) h(t) e^{-\sigma t}$ ve $c F_\lambda(x - t) e^{-\sigma t}$'li iki integralin farkıdır. İntegrali alınan iki fonksiyon da $\ge 0$'dır ve $\sigma$ azalırken artar. Monoton yakınsaklık (@thm:mct-monotone) gereğince iki integral $(F_\lambda * h)(x)$'e ve $c \int_0^\infty F_\lambda(x - t) \, dt \le c$'ye yakınsar. İkinci limit sonludur ve farkın limiti sonlu $J_\lambda(x)$'tir. Demek ki birinci limit de sonludur ve şu geçerlidir:
$$ (F_\lambda * h)(x) = c \int_{-\infty}^{x} F_\lambda(y) \, dy + J_\lambda(x) . $$ {#eq:taub-ikehara-mean}
$x \to \infty$ iken birinci terim $c$'ye yakınsar, çünkü $F_\lambda$'nın integrali 1'dir. İkinci terim, $[-\lambda, \lambda]$ üzerinde $\hat F_\lambda G$ ve dışında 0 olan integrallenebilir fonksiyona uygulanan @thm:ftr-riemann-lebesgue gereğince 0'a yakınsar.

*Adım 2. $h$ fonksiyonu sınırlıdır.* $S$ azalmayan olduğundan $0 \le x \le t$ için $h(t) \ge e^{-(t - x)} h(x)$'tir. Demek ki $x \le t \le x + 1$ için $h(t) \ge e^{-1} h(x)$'tir. $b = \int_{-1/2}^{1/2} F_1(y) \, dy > 0$ ve $F_1 \ge 0$ ile
$$ (F_1 * h) \big( x + \tfrac12 \big) \ge \int_x^{x+1} F_1 \big( x + \tfrac12 - t \big) h(t) \, dt \ge \frac{b}{e} \, h(x) . $$
@eq:taub-ikehara-mean gereğince sol taraf en çok $c + \int_{-1}^{1} |G(\xi)| \, d\xi$'dir. Demek ki bir $M$ sabiti için $h \le M$'dir.

*Adım 3. $h$ fonksiyonu yavaş azalandır.* $0 \le x \le y$ için $h(y) - h(x) \ge -(1 - e^{-(y - x)}) h(x) \ge -M (y - x)$'tir.

*Adım 4.* $S$ monoton olduğundan $h$ fonksiyonu ölçülebilirdir. @thm:taub-pitt teoreminin 2. koşulunu $\mathcal{K} = \{F_\lambda : \lambda > 0\}$ ile kullanırız. Her $\xi$ için $\lambda > |\xi|$ olan bir çekirdek $\hat F_\lambda(\xi) > 0$'ı sağlar. 1. adım gereğince her $\lambda$ için $(F_\lambda * h)(x) \to c = c \, \hat F_\lambda(0)$ olur. Demek ki $h(x) \to c$'dir.
:::

Bu teorem **Wiener-Ikehara teoremi**dir (Wiener-Ikehara theorem). $S$'nin bir sıçramadaki değerinin önemi yoktur, çünkü ispat yalnızca $S$'nin azalmayan olmasını kullanır.

Wiener teoreminin ne kadarını kullandık? Yalnızca aile biçimini ve yalnızca $F_\lambda$ çekirdekleri için. Bu aile için bölme kolaydır. $A > 0$ olmak üzere, $g \in L^1(\mathbb{R})$, $[-A, A]$ dışında $\hat g = 0$ koşulunu sağlasın. O zaman bu aralıkta $\hat V_A = 1$'dir, dolayısıyla
$$ g = V_A * g = F_{2A} * (2g) - F_A * g . $$
Bu, @lem:taub-division lemmasının bütününün yerini alır; ne bir geometrik seri ne bir örtü vardır. Demek ki Wiener ve Ikehara'nın teoremi Wiener teoreminden daha kolaydır. @sec:taub-prime kısmında tek bir $K$ çekirdeğimiz vardı ve genel lemma gerekliydi.

## Dirichlet serileri

::: corollary cor:taub-ikehara-dirichlet (Dirichlet serileri için biçim) {lean="none: the theorem WienerIkehara.tendsto_sum_div of Mathlib assumes in addition a bound for the sums"}
$n \ge 1$ için $a_n \ge 0$ olsun, $F(s) = \sum_{n \ge 1} a_n n^{-s}$, $\operatorname{Re} s > 1$ için yakınsasın ve $c$, $F(s) - \frac{c}{s - 1}$ farkı $\operatorname{Re} s \ge 1$ üzerinde sürekli bir fonksiyona genişleyecek biçimde bir sayı olsun. O zaman $c \ge 0$'dır ve şu geçerlidir:
$$ \frac1x \sum_{n \le x} a_n \to c \qquad (x \to \infty) . $$
:::

::: proof
Gerçek $s > 1$ için $F(s) \ge 0$'dır ve $s \to 1+$ iken $(s - 1) F(s) \to c$ olur, dolayısıyla $c \ge 0$'dır. $t \ge 0$ için $S(t) = \sum_{n \le e^t} a_n$ olsun. $F(s)$ serisi $\operatorname{Re} s > 1$ için mutlak yakınsar, çünkü $a_n \ge 0$ ve $|n^{-s}| = n^{-\operatorname{Re} s}$'dir. @thm:fub-fubini gereğince
$$ f(s) = \int_0^\infty S(t) e^{-st} \, dt = \sum_{n=1}^{\infty} a_n \int_{\ln n}^{\infty} e^{-st} \, dt = \frac{F(s)}{s} \qquad (\operatorname{Re} s > 1) . $$
$H$, $F(s) - \frac{c}{s - 1}$'in sürekli genişlemesi olsun. O zaman
$$ f(s) - \frac{c}{s - 1} = \frac1s \Big( F(s) - \frac{c}{s - 1} \Big) - \frac cs = \frac{H(s) - c}{s} . $$
Sağ taraf $\operatorname{Re} s \ge 1$ için süreklidir. Demek ki $1 \le \operatorname{Re} s \le 2$, $|\operatorname{Im} s| \le \lambda$ kompakt kümesinde düzgün süreklidir ve bu, @thm:taub-wiener-ikehara içindeki düzgün yakınsaklığı verir. Demek ki $e^{-t} S(t) \to c$ olur ve $x = e^t$ koyarız.
:::

::: example ex:taub-ikehara-primes (Yeniden asal sayı teoremi)
$a_n = \Lambda(n)$ olsun. $\operatorname{Re} s > 1$ için mutlak yakınsak $\zeta(s)$ ve $\sum \Lambda(n) n^{-s}$ serilerini çarparız. $\sum_{d \mid m} \Lambda(d) = \ln m$ gereğince çarpım $\sum (\ln m) \, m^{-s} = -\zeta'(s)$'dir. Demek ki $F(s) = -\frac{\zeta'(s)}{\zeta(s)}$'dir. @thm:gz-zeta-continuation gereğince, $\operatorname{Re} s > 0$ için holomorf olan ve $E(1) = 1$ olan bir $E$ fonksiyonuyla $\zeta(s) = \frac{E(s)}{s - 1}$'dir. @thm:gz-euler-product ve @thm:gz-no-zeros-line gereğince $E$'nin $\operatorname{Re} s \ge 1$ olan bir sıfırı yoktur. Bu yüzden
$$ F(s) - \frac{1}{s - 1} = - \frac{E'(s)}{E(s)} $$
$\operatorname{Re} s \ge 1$ için süreklidir ve @cor:taub-ikehara-dirichlet, $\psi(x)/x \to 1$ verir. $\zeta$ hakkındaki olgular @sec:taub-prime kısmındakilerle aynıdır.
:::

::: example ex:taub-squarefree (Karesiz sayılar)
$n$ karesizse, yani 1'den büyük hiçbir kare $n$'yi bölmüyorsa $a_n = 1$, aksi hâlde $a_n = 0$ olsun. Her $n \ge 1$ tam sayısı, $q$ karesiz olmak üzere, tam olarak bir biçimde bir $n = m^2 q$ çarpımıdır. Demek ki $\zeta(s) = \zeta(2s) F(s)$ ve
$$ F(s) = \frac{\zeta(s)}{\zeta(2s)} \qquad (\operatorname{Re} s > 1) . $$
$\operatorname{Re} s \ge 1$ için $\zeta(2s)$ fonksiyonu holomorftur ve sıfırı yoktur. Demek ki $F(s) - \frac{c}{s - 1}$'in $c = \frac{1}{\zeta(2)} = \frac{6}{\pi^2} = 0.607927$ için sürekli bir genişlemesi vardır. Karesiz $n \le x$ sayılarının sayısı asimptotik olarak $\frac{6}{\pi^2} x$'tir. $10^2$'ye, $10^4$'e ve $10^6$'ya kadar bunlardan $61$, $6083$ ve $607\,926$ tane vardır. Burada $\operatorname{Re} s = 1$ doğrusu üzerinde 1 noktası dışında kutup olmamasının nedeni basittir ve @thm:gz-no-zeros-line gerekmez.
:::

::: example ex:taub-divisors (Çift katlı bir kutup)
$d(n)$, $n$'nin bölenlerinin sayısı olsun. O zaman $\operatorname{Re} s > 1$ için $\sum d(n) n^{-s} = \zeta(s)^2$'dir ve bunun 1'de çift katlı bir kutbu vardır. Her $c$ için $\zeta(s)^2 - \frac{c}{s - 1}$ ile $s - 1$'in çarpımı 1 yakınında sınırlı değildir, dolayısıyla sürekli bir genişleme yoktur. Sonuç uygulanamaz. Aslında $\frac1x \sum_{n \le x} d(n)$ ortalamasının sonlu bir limiti yoktur ve $\ln x$ gibi büyür. $x = 10^6$ için $13.97003$'tür. $\ln x + 2\gamma - 1$ yaklaşımı $13.96994$ verir; burada $\gamma$, Euler sabitidir. Bu kitabın Bölüm 11'i daha yüksek mertebeden kutupları olan toplamları ele alır.
:::

::: pitfall pit:taub-whole-line (1 noktası yetmez)
Varsayım bütün $\operatorname{Re} s = 1$ doğrusu hakkındadır. $a_n = 1 + \cos(\ln n) \ge 0$ olsun. O zaman $F(s) = \zeta(s) + \frac12 \zeta(s - i) + \frac12 \zeta(s + i)$'dir. $s = 1$ yakınında $F(s) - \frac{1}{s - 1}$ fonksiyonu holomorftur, ama $F$'nin $1 + i$ ve $1 - i$'de de kutupları vardır. Ortalamalar yakınsamaz: toplamı bir integralle karşılaştırmak şunu verir:
$$ \frac1x \sum_{n \le x} a_n = 1 + \frac{\cos(\ln x) + \sin(\ln x)}{2} + O \Big( \frac{\ln 2x}{x} \Big) , \qquad x \ge 1 . $$
$\zeta$'nın $1 + i \tau$'da bir sıfırı, asal sayılar üzerinde bu türden bir etki yapardı.
:::

::: check chk:taub-ikehara
1. $n$ bir kareyse $a_n = 1$, aksi hâlde $a_n = 0$ olsun. $F(s)$ ve $c$ nedir ve @cor:taub-ikehara-dirichlet ne söyler?
2. @thm:taub-wiener-ikehara ispatının 1. adımında $F_\lambda \ge 0$ olmasını nerede kullanırız?
3. $S(t) = \lfloor e^t \rfloor$ olsun. $f(s)$'yi bulun ve varsayımı $c = 1$ ile kontrol edin.
:::
