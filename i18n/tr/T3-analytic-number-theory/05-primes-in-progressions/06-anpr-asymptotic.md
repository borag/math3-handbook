---
title: "Dizilerde asal sayı teoremi"
source: content/T3-analytic-number-theory/05-primes-in-progressions/06-anpr-asymptotic.md
source_hash: "ed341aa3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$10^6$'ya kadar, 8 modülünde tek sayılardan oluşan dört sınıfta 19 552, 19 653, 19 623 ve 19 669 asal vardır. $\operatorname{li}(10^6)$'nın dörtte biri $19\,656.6$'dır. Demek ki paylar neredeyse eşittir ve @fig:anpr-counts küçük farkları gösterir.

::: figure fig:anpr-counts {fig=t3-anpr-counts width=0.95}
$x \le 10^5$ ve $a = 1$ (düz çizgi), $3$ (kesikli), $5$ (noktalı) ve $7$ (kesikli-noktalı) için $\pi(x; 8, a) - \frac14 \pi(x)$ farkı. Sağ uçta her sınıfta yaklaşık 2400 asal vardır ve farklar 40'ın altında kalır.
:::

Bölüm 3'te asal sayı teoremi tek bir olgudan çıktı: $\zeta(s)$'nin $\sigma = 1$ doğrusu üzerinde sıfırı yoktur. Bir sınıf için bu, $q$ modülündeki bütün $L(s, \chi)$'ler için gerekir.

::: theorem thm:anpr-line (Doğru üzerinde sıfır yoktur)
$\chi$, $q$ modülünde bir karakter olsun.

1. $\chi \ne \chi_0$ ise bütün gerçek $t$'ler için $L(1 + it, \chi) \ne 0$'dır.
2. $\chi = \chi_0$ ise bütün gerçek $t \ne 0$ için $L(1 + it, \chi_0) \ne 0$'dır ve $L(s, \chi_0)$'ın $s = 1$'de basit bir kutbu vardır.
:::

::: proof
*Esas karakter.* Burada $L(s, \chi_0) = \zeta(s) \prod_{p \mid q} (1 - p^{-s})$'dir. $\sigma = 1$ için $|p^{-s}| = \frac1p < 1$'dir, dolayısıyla sonlu çarpımın hiçbir çarpanı 0 değildir. @thm:gz-no-zeros-line gereğince $t \ne 0$ için $\zeta(1 + it) \ne 0$'dır. Kutup, @prop:anch-continuation önermesinin bir parçasıdır.

*$\chi \ne \chi_0$ ve $t = 0$ durumu.* Bu, @thm:anpr-nonvanishing teoremidir.

*$\chi \ne \chi_0$ ve $t \ne 0$ durumu.* $\sigma > 1$ olsun. $p \nmid q$ ise, $p$ ve $k$'ye bağlı gerçek bir $\alpha$ ile $\chi(p)^k p^{-ikt} = e^{i\alpha}$ yazın. @eq:anpr-log-l eşitliğinin gerçek kısımlarını $\sigma$'da $\chi_0$ için, $\sigma + it$'de $\chi$ için ve $\sigma + 2it$'de $\chi^2$ için, 3, 4 ve 1 ağırlıklarıyla alın:
$$ \log \big| L(\sigma, \chi_0)^3 \, L(\sigma + it, \chi)^4 \, L(\sigma + 2it, \chi^2) \big| = \sum_{p \nmid q} \sum_{k \ge 1} \frac{3 + 4 \cos \alpha + \cos 2\alpha}{k \, p^{k\sigma}} \ge 0 , $$ {#eq:anpr-three-four-one}
çünkü $3 + 4 \cos \alpha + \cos 2\alpha = 2 (1 + \cos \alpha)^2$'dir. Demek ki çarpımın mutlak değeri en az 1'dir.

$L(1 + it, \chi) = 0$ olduğunu varsayalım. O zaman $1 < \sigma \le 2$ için $|L(\sigma + it, \chi)| \le C (\sigma - 1)$ olur. Ayrıca $L(\sigma, \chi_0) \le \zeta(\sigma) \le \frac{2}{\sigma - 1}$'dir. Üçüncü çarpan $\sigma \to 1$ için sınırlı kalır: $\chi^2 \ne \chi_0$ ise $L(s, \chi^2)$, $\sigma > 0$ için holomorftur. $\chi^2 = \chi_0$ ise biricik kutup $s = 1$'dedir ve $t \ne 0$ olduğundan $1 + 2it$ başka bir noktadır. Demek ki çarpım $O\big( (\sigma - 1)^{4 - 3} \big)$'tür ve 0'a yakınsar. Bu, @eq:anpr-three-four-one ile çelişir.
:::

$t = 0$ ve gerçek bir $\chi$ için akıl yürütme bozulur, çünkü $\chi^2 = \chi_0$'ın kutbu $1 + 2it = 1$ noktasındadır. Demek ki Kısım 5.4 gerekliydi ve doğru başka hiçbir şey gerektirmez.

::: theorem thm:anpr-prime-number (Bir sınıf için asal sayı teoremi)
$q \ge 1$ ve $\gcd(a, q) = 1$ olsun. $x \to \infty$ için
$$ \psi(x; q, a) \sim \frac{x}{\varphi(q)} , \qquad \theta(x; q, a) \sim \frac{x}{\varphi(q)} , \qquad \pi(x; q, a) \sim \frac{\operatorname{li}(x)}{\varphi(q)} . $$ {#eq:anpr-prime-number}
Demek ki $\frac{\pi(x; q, a)}{\pi(x)} \to \frac{1}{\varphi(q)}$ olur.
:::

Buna [[prime-number-theorem-progressions|**aritmetik diziler için asal sayı teoremi**]] (prime number theorem for arithmetic progressions) denir.

::: proof
*Adım 1: seri.* $n \equiv a \pmod q$ ise $a_n = \Lambda(n)$, değilse $a_n = 0$ olsun. O zaman $a_n \ge 0$ ve @eq:anpt-psi-bound gereğince $A(x) = \psi(x; q, a) \le \psi(x) \le 4x$ olur. $\sigma > 1$ için @eq:anpr-log-l eşitliğinin türevi $\frac{L'(s, \chi)}{L(s, \chi)} = -\sum \chi(n) \Lambda(n) n^{-s}$'dir. @eq:anch-class-sum gereğince
$$ F(s) = \sum_{n = 1}^\infty \frac{a_n}{n^s} = -\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \, \frac{L'(s, \chi)}{L(s, \chi)} . $$ {#eq:anpr-class-series}

*Adım 2: $\sigma = 1$ doğrusu.* $\chi \ne \chi_0$ olsun. $\sigma > 0$ ve $L(s, \chi) \ne 0$ olan $s$'lerin kümesi açıktır ve @thm:anpr-line gereğince $\sigma \ge 1$ olan bütün $s$'leri içerir. Bu küme üzerinde oran holomorftur. $\chi_0$ için $g(s) = (s - 1) L(s, \chi_0)$ fonksiyonu $\sigma > 0$ için holomorftur ve $\sigma \ge 1$ olan hiçbir sıfırı yoktur. Demek ki $-\frac{L'(s, \chi_0)}{L(s, \chi_0)} = \frac{1}{s - 1} - \frac{g'(s)}{g(s)}$ olur; bunun 1'de rezidüsü 1 olan basit bir kutbu vardır. Birlikte, $F(s) - \frac{1}{\varphi(q)} \cdot \frac{1}{s - 1}$, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur.

*Adım 3: Tauber teoremi.* $c = \frac{1}{\varphi(q)}$ ile @thm:anpt-tauberian (b) gereğince $\psi(x; q, a) \sim \frac{x}{\varphi(q)}$ buluruz.

*Adım 4: $\psi$'den $\pi$'ye.* $k \ge 2$ olan $p^k$ asal kuvvetlerinin katkısı en çok $\psi(x) - \theta(x) \le 8 \sqrt x$'tir (@eq:anpt-psi-theta). Demek ki $\theta(x; q, a) \sim \frac{x}{\varphi(q)}$ olur. Kısmi toplamayla $\pi(x; q, a) = \frac{\theta(x; q, a)}{\log x} + \int_2^x \frac{\theta(t; q, a)}{t \log^2 t} \, dt$ bulunur. $\theta(t; q, a) \le 4t$ olduğundan integral en çok $4 \int_2^x \frac{dt}{\log^2 t} = O\big( \frac{x}{\log^2 x} \big)$'tir. Demek ki $\pi(x; q, a) \sim \frac{1}{\varphi(q)} \cdot \frac{x}{\log x} \sim \frac{\operatorname{li}(x)}{\varphi(q)}$ olur.
:::

Teorem, sabit tutulan bir $q$ ve $x \to \infty$ için bir ifadedir. $q = 10^6$ ve $x = 10^6$ için her sınıfta $x$'e kadar yalnızca bir sayı vardır ve sınıfların çoğunda asal yoktur. $q$'ya bağımlılık Bölüm 8'in konusudur ve Kısım 5.4'teki alt sınırı geri getirir.

::: check chk:anpr-asymptotic
1. @eq:anpr-three-four-one, $\chi = \chi_0$ ve $t \ne 0$ için ne söyler?
2. $\gcd(a, q) > 1$ ise $\frac{\psi(x; q, a)}{x}$'in limitini bulun.
3. Asalların hangi payının son basamağı 1 veya 9'dur?
:::
