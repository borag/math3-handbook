---
title: "Çözümler"
source: content/T3-analytic-number-theory/05-primes-in-progressions/solutions.md
source_hash: "24358de8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anpr-opening
1. Bu sınıflardaki bütün sayılar 3'ün katlarıdır. 3 sınıfı 3 asalını içerir ve başka asal içermez. 6 sınıfı hiç asal içermez.
2. $N$, 6 ile aralarında asaldır, dolayısıyla asal çarpanları $\equiv 1$ veya $5 \pmod 6$'dır. Hepsi $\equiv 1$ olsaydı $N \equiv 1$ olurdu. 12 modülünde 1, 5, 7 ve 11 sınıfları vardır ve $77 = 7 \cdot 11 \equiv 5 \pmod{12}$'nin 5 sınıfında asal çarpanı yoktur.
3. Sayılar $1, 6, 11, 16, 21, 26$'dır. Yalnızca 11 ve $16 = 2^4$ asal kuvvetidir, dolayısıyla $\psi(30; 5, 1) = \log 11 + \log 2 = 3.09$'dur.
:::

::: answer chk:anpr-reduction
1. $\frac12 \big( \chi_0(n) + \chi_{-4}(n) \big)$.
2. İspat yalnızca $|\chi(p)| \le 1$ olmasını ve bütün asallar üzerinden toplamı kullanır. $q$'yu bölen asallar 0 verir ve bu, toplamı küçültür.
3. $\frac{L'(s, \chi)}{L(s, \chi)}$'nin $[1, 2]$ üzerindeki sınırında. $L(1, \chi) = 0$ ise $\log L(s, \chi)$, $-\log \frac{1}{s - 1}$'i içerir ve bu, ana terimi götürebilir.
:::

::: answer chk:anpr-complex
1. $L(s, \chi_0)$'ın 1'deki rezidüsü $\frac45$'tir. Limit $\frac45 \cdot (0.8648^2 + 0.2042^2) \cdot 0.4304 = 0.2719$'dur. Son satır $0.001 \cdot 272.44 = 0.2724$ verir.
2. Örneğin $q = 3, 4, 8$: her tersinir elemanın karesi 1'dir. (Tam liste 3, 4, 6, 8, 12, 24'tür.) $\chi \ne \chi_0$ karakterlerinden en çok birinin 1'de bir sıfırı vardır. $q = 3$ ve $q = 4$ için böyle yalnızca bir karakter vardır ve önerme yalnızca bir sıfırın basit olduğunu söyler.
3. Bu varsayım altında, $L(s, \chi_0)$'ın kutbu nedeniyle $s \to 1$ için $P(s) \to \infty$ olur. Yalnızca sonlu sayıda $p^k \equiv 1$ asal kuvveti olsaydı @eq:anpr-product içindeki toplam sınırlı kalırdı. Ama her $p \nmid q$ için $p^{\varphi(q)} \equiv 1$'dir, dolayısıyla her durumda bunlardan sonsuz sayıda vardır.
:::

::: answer chk:anpr-real
1. $r(45) = r(9) r(5) = 1 \cdot 2 = 2$'dir ve $45 = 3^2 + 6^2$, işaretler ve sıra ile 8 çift verir. $r(50) = r(2) r(25) = 1 \cdot 3 = 3$'tür ve $50 = 1^2 + 7^2 = 5^2 + 5^2$, $8 + 4 = 12$ çift verir.
2. Şimdi $E = \frac12 \sqrt q \log q$ ile $|E(x)| \le E$'dir. $\sqrt x = 4eE$ ile $x L(1, \chi) \ge E$, dolayısıyla $L(1, \chi) \ge \frac{1}{16 e^2 E}$ elde ederiz. Demek ki $c = \frac{1}{8 e^2}$'dir.
3. Adım 1'de. Karmaşık bir karakter için $r(n)$ genel olarak gerçek değildir ve terimleri atamayız. Öbür adımlar bütün $\chi \ne \chi_0$ için geçerlidir.
:::

::: answer chk:anpr-dirichlet
1. Adım 3, yani bölme. @eq:anpr-times-l eşitliği doğru kalır, ama sol tarafı 0'dır. 1, 2 ve 4. adımlar doğru kalır, Adım 5'in ise girdisi yoktur. O zaman @eq:anpr-ghost gereğince bu $\chi$ ile olan toplam için $-\log x + O_q(1)$ beklenir.
2. İki sınıf için @eq:anpr-mertens eşitliklerini birbirinden çıkarın. $\frac12 \log\log x$ terimleri birbirini götürür ve limit $B(4, 1) - B(4, 3) = -0.334981\ldots$'dir.
3. $d = \gcd(a, q) > 1$ ise $d$, sınıftaki bütün sayıları böler. Demek ki sınıf en çok bir asal içerir ve toplam sınırlı kalır.
:::

::: answer chk:anpr-asymptotic
1. O zaman $\chi^2 = \chi_0$'dır ve $L(\sigma, \chi_0)^3 \, |L(\sigma + it, \chi_0)|^4 \, |L(\sigma + 2it, \chi_0)| \ge 1$ olur. Bu, $q$'yu bölen asallar olmadan $\zeta(s)$ için olan eşitsizliktir ve $\zeta(1 + it) \ne 0$ olduğunu ispatlar.
2. Limit 0'dır. Bu sınıfta $\Lambda(n) \ne 0$ ise $n$, bir $p \mid q$ asalının bir kuvvetidir. Demek ki $\psi(x; q, a) \le \sum_{p \mid q} \log x = O_q(\log x)$'tir.
3. Yarısı: 10 modülündeki dört sınıftan ikisi.
:::

::: answer chk:anpr-races
1. Yalnızca 1 sınıfı, çünkü $5^2$, $7^2$, $11^2$ ve $1$'in hepsi $\equiv 1 \pmod{12}$'dir. En geride onun kalmasını bekleriz. $10^6$'ya kadar onda $19\,564$ asal, öbürlerinde $19\,611$, $19\,667$ ve $19\,654$ asal vardır.
2. Hayır. Böyle bir asalda yalnızca 3 sınıfının sayısı büyür. 1 sınıfı bundan sonra önde ise bundan önce de öndeydi.
3. Asallar $5, 13, 17, 29$ ve $3, 7, 11, 19, 23$'tür. $9$ ve $25$ kuvvetleri $\frac12$ ağırlığıyla $\equiv 1$'dir ve $\frac13$ ağırlığıyla $27 \equiv 3$'tür. Demek ki $\Pi(30; 4, 1) = 5$ ve $\Pi(30; 4, 3) = 5\frac13$'tür.
:::

::: answer chk:anpr-uses
1. $-1$ ve $2$'nin sembolleri $p \equiv 5 \pmod 8$ verir. O zaman $\big( \frac 3p \big) = \big( \frac p3 \big) = -1$, $p \equiv 2 \pmod 3$ verir. Demek ki $p \equiv 5 \pmod{24}$'tür ve en küçüğü $p = 5$'tir.
2. Yarısı. Karşılıklılık gereğince $\big( \frac{-3}{p} \big) = \big( \frac p3 \big)$'tür, dolayısıyla bunlar $p \equiv 1 \pmod 3$ olan asallardır.
3. @thm:anpr-dirichlet her desenden sonsuz sayıda asal verir; her $p$'nin ağırlığı $\frac{\log p}{p}$ ise eşit paylar da verir. $x$'e kadar olan asalların sayısı daha güçlü teoremi gerektirir.
:::

::: answer chk:anpr-computing
1. Elek her asalı kendi sınıfında sayar ve $2 \equiv 2 \pmod 4$'tür. Yarış yalnızca 1 ve 3 sınıflarını alır.
2. $-0.20883445 + 0.39609648 + 0.13865040 - 0.26441522 = 0.06149721$ ve $B - \frac15 = 0.06149721$'dir.
3. $\log L(1, \chi_{-4}) = \log \frac\pi4 = -0.2416$, sonra $-\frac12 \log L(2, \chi_0) = -\frac12 \log \frac{\pi^2}{8} = -0.1050$ ve $-\frac13 \log L(3, \chi_{-4}) = -\frac13 \log \frac{\pi^3}{32} = 0.0105$. Toplam $-0.3361$'dir ve $-0.3350$'ye yakındır. Tek sayı olan $k$'ler için $\chi_{-4}$'ün fonksiyonu, çift sayı olan $k$'ler için $\chi_0$'ınki ortaya çıkar.
:::

## Alıştırmalar

::: solution exr:anpr-six-k-five
$p_1, \dots, p_k$, $\equiv 5 \pmod 6$ olan asallar ve $N = 6 p_1 \cdots p_k - 1$ olsun. O zaman $N \equiv 5 \pmod 6$ ve $N \ge 5$ olur. $N$ sayısı 6 ile aralarında asaldır, dolayısıyla asal çarpanları $\equiv 1$ veya $5$'tir. Bunların hepsi $\equiv 1$ olamaz, çünkü o zaman $N \equiv 1$ olur. Demek ki $N$'nin bir $p \equiv 5 \pmod 6$ asal çarpanı vardır. Bu bir $p_i$ değildir, çünkü $p_i \mid N + 1$'dir. Demek ki hiçbir sonlu liste tam değildir. $5, 11$ listesi için $N = 329 = 7 \cdot 47$ buluruz ve yeni asal 47'dir.
:::

::: solution exr:anpr-three-square
$p = 2$ ve $p = 3$ için karedir. $p > 3$ için $\big( \frac 3p \big) = 1$ olması ancak ve ancak $p \equiv \pm 1 \pmod{12}$ ise geçerlidir (@prop:rcp-three-five). Bunlar 12 modülündeki dört tersinir elemandan ikisidir. @thm:anpr-prime-number gereğince pay $\frac12$'ye yakınsar. $10^6$'ya kadar bu iki sınıfta $19\,564 + 19\,654 = 39\,218$ asal, öbür ikisinde $39\,278$ asal vardır.
:::

::: solution exr:anpr-last-digits
1. $p \equiv m \pmod{10^k}$ olan asallara ihtiyacımız var. $m$, 1, 3, 7 veya 9 ile bittiğinden 10 ile aralarında asaldır, dolayısıyla $\gcd(m, 10^k) = 1$'dir. @thm:anpr-dirichlet sonsuz sayıda asal verir. $m = 1111$ için adaylar $1111 = 11 \cdot 101$, $11\,111 = 41 \cdot 271$, $21\,111$, $31\,111$ ve benzeri sayılardır. Bunların arasındaki ilk asal $101\,111$'dir.
2. @thm:anpr-prime-number gereğince pay $\frac{1}{\varphi(10^k)} = \frac{1}{4 \cdot 10^{k - 1}}$'dir.
:::

::: solution exr:anpr-detector-eight
Karakterler $\chi_0$, $\chi_{-4}$, $\chi_8$ ve $\chi_{-8}$'dir; değerleri şöyledir:

| $n$ | 1 | 3 | 5 | 7 |
| --- | --- | --- | --- | --- |
| $\chi_0$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_{-4}$ | $1$ | $-1$ | $1$ | $-1$ |
| $\chi_8$ | $1$ | $-1$ | $-1$ | $1$ |
| $\chi_{-8}$ | $1$ | $1$ | $-1$ | $-1$ |

Satırlar toplanınca $4, 0, 0, 0$ verir. Demek ki ilk fonksiyon $\frac14 (\chi_0 + \chi_{-4} + \chi_8 + \chi_{-8})$'dir. 3 sınıfı için katsayılar 3'teki değerlerdir ve fonksiyon $\frac14 (\chi_0 - \chi_{-4} - \chi_8 + \chi_{-8})$'dir. @lem:anpr-log-l gereğince
$$ \sum_{p \equiv 1 \, (8)} \frac{1}{p^s} = \frac14 \big( \log L(s, \chi_0) + \log L(s, \chi_{-4}) + \log L(s, \chi_8) + \log L(s, \chi_{-8}) \big) + R , \qquad |R| \le \frac12 . $$
:::

::: solution exr:anpr-cyclotomic
1. $X^q - 1$ polinomu, $d \mid q$ olan $\Phi_d$'lerin çarpımıdır. Demek ki $m^q \equiv 1 \pmod p$'dir ve $m$'nin $d$ mertebesi $q$'yu böler. $d < q$ olduğunu varsayalım. O zaman $m$, $p$ modülünde hem $X^d - 1$'in hem $\Phi_q$'nun köküdür ve $X^q - 1$, $(X^d - 1) \Phi_q(X)$'e bölünür. Demek ki $m$, $p$ modülünde $X^q - 1$'in çift katlı bir köküdür ve $q m^{q - 1}$ türevi $\equiv 0$'dır. Bu imkânsızdır, çünkü $p \nmid q$ ve $p \nmid m$'dir. Demek ki $d = q$'dur. Mertebe $p - 1$'i böler ve $p \equiv 1 \pmod q$ olur.
2. $p_1, \dots, p_k$, $\equiv 1 \pmod q$ olan asallar olsun. $t \ge 1$'i, $\Phi_q(m) > 1$ olacak kadar büyük alarak $m = t q p_1 \cdots p_k$ seçin. $\Phi_q$'nun sabit terimi $\pm 1$'dir, çünkü $X^q - 1$'in $-1$ olan sabit terimini böler. Demek ki $\Phi_q(m) \equiv \pm 1 \pmod m$'dir. $\Phi_q(m)$'nin bir $p$ asal çarpanı $m$'yi bölmez. Demek ki $p \nmid q$'dur ve $p$, $p_i$'lerden biri değildir. 1. madde gereğince $p \equiv 1 \pmod q$'dur. Demek ki hiçbir sonlu liste tam değildir.
:::

::: solution exr:anpr-s-version
1. $1 < s \le 2$'dir. @eq:anpr-class-series gereğince $\frac{\Lambda(n)}{n^s}$'nin $n \equiv a$ üzerinden toplamı $-\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \frac{L'(s, \chi)}{L(s, \chi)}$'dir. $\chi \ne \chi_0$ için oran, @thm:anpr-nonvanishing gereğince $[1, 2]$ üzerinde süreklidir, dolayısıyla $O_q(1)$'dir. $\chi_0$ için basit kutup $-\frac{L'(s, \chi_0)}{L(s, \chi_0)} = \frac{1}{s - 1} + O_q(1) = \log x + O_q(1)$ verir. $k \ge 2$ olan asal kuvvetlerinin katkısı en çok $\sum_p \frac{\log p}{p(p - 1)}$'dir. Bu, iddiayı ispatlar.
2. $p \le x$ için $p^{-s} = p^{-1} p^{-1/\log x} \ge \frac{1}{ep}$'dir. Bütün terimler pozitiftir, dolayısıyla
$$ \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \frac{\log p}{p} \le e \sum_{p \equiv a \, (q)} \frac{\log p}{p^s} = \frac{e \log x}{\varphi(q)} + O_q(1) . $$
Bu, $e$ çarpanıyla daha kötüdür. Bütün $p$'ler üzerinden toplam, asalların nerede durduğunu görmez, dolayısıyla $x$'teki pürüzsüz kesme sabit bir çarpan kaybettirir.
:::

::: solution exr:anpr-grouping
3 modülünde seri $\sum_{k \ge 0} \big( \frac{1}{3k + 1} - \frac{1}{3k + 2} \big)$'dir. Bütün gruplar pozitiftir ve ilki $\frac12$'dir. Demek ki $L(1, \chi_{-3}) > \frac12$'dir.

4 modülünde $\sum_{k \ge 0} \big( \frac{1}{4k + 1} - \frac{1}{4k + 3} \big)$'tür ve ilk grup $\frac23$'tür. Demek ki $L(1, \chi_{-4}) > \frac23$'tür.

$\chi_5$ için gruplar, $u = 5k + 1$ olmak üzere $\frac{1}{u} - \frac{1}{u + 1} - \frac{1}{u + 2} + \frac{1}{u + 3}$'tür. $\frac1u - \frac{1}{u + 1} = \frac{1}{u(u + 1)}$ fonksiyonu azalır, dolayısıyla $\frac1u - \frac1{u + 1} > \frac{1}{u + 2} - \frac{1}{u + 3}$'tür. Bütün gruplar pozitiftir ve ilki $1 - \frac12 - \frac13 + \frac14 = \frac{5}{12}$'dir. Demek ki $L(1, \chi_5) > \frac{5}{12} = 0.41\ldots$'dir. Gerçek değer $0.430409$'dur.
:::

::: solution exr:anpr-landau-quotient
$\sigma > 1$ için $F$'nin Euler çarpımının $p$ asalındaki çarpanı şudur:
$$ \frac{1 - p^{-2s}}{(1 - p^{-s})(1 - \chi(p) p^{-s})} = \frac{1 + p^{-s}}{1 - \chi(p) p^{-s}} . $$
$\chi(p) = 1$ için bu, $1 + 2 p^{-s} + 2 p^{-2s} + \cdots$'dır. $\chi(p) = -1$ için 1'dir, $\chi(p) = 0$ için $1 + p^{-s}$'dir. Demek ki $c_n \ge 0$ ve $c_1 = 1$ ile $F(s) = \sum c_n n^{-s}$'dir.

$L(1, \chi) = 0$ olduğunu varsayalım. O zaman $\zeta(s) L(s, \chi)$, $\sigma > 0$ için holomorftur. $\sigma > \frac12$ için $\zeta(2s) \ne 0$'dır ve $\zeta(2s)$'nin kutbu $s = \frac12$'dedir. Demek ki $F$, $\sigma > \frac12$ için holomorftur. Landau lemması (@thm:ands-landau) gereğince seri bütün gerçek $s > \frac12$ için yakınsar ve orada $F(s) \ge c_1 = 1$'dir. Ama $s$ sağdan $\frac12$'ye yaklaşırken $\zeta(2s) \to \infty$ olur ve $\zeta(s) L(s, \chi)$'nin sonlu bir limiti vardır. Demek ki $F(s) \to 0$ olur. Bu bir çelişkidir.
:::

::: solution exr:anpr-neighbours
$P_1$, 2'den farklı ilk $k + 1$ asalın çarpımı, $P_2$ de sonraki $k + 1$ asalın çarpımı olsun. Çin kalan teoremi gereğince $a \equiv 1 \pmod{P_1}$ ve $a \equiv -1 \pmod{P_2}$ olan bir $a$ tam sayısı vardır. Bu sayı $P_1 P_2$ ile aralarında asaldır. @thm:anpr-dirichlet gereğince sonsuz sayıda $p \equiv a \pmod{P_1 P_2}$ asalı vardır. Bunların her biri için $P_1 \mid p - 1$ ve $P_2 \mid p + 1$'dir.

$k = 2$ için doğrudan bir arama en küçük asalı bulur: $130 = 2 \cdot 5 \cdot 13$ ve $132 = 2^2 \cdot 3 \cdot 11$ ile $p = 131$.
:::

::: solution exr:anpr-chi-sum
1. $S(t) = \sum_{p \le t} \frac{\chi(p) \log p}{p}$ olsun. @eq:anpr-chi-lambda gereğince ve $k \ge 2$ olan $p^k$ kuvvetlerinin toplamı sınırlı olduğundan, $q$'ya bağlı bir $C$ sabitiyle $|S(t)| \le C$'dir. $2 \le x < y$ için kısmi toplama şunu verir:
$$ \sum_{x < p \le y} \frac{\chi(p)}{p} = \frac{S(y)}{\log y} - \frac{S(x)}{\log x} + \int_x^y \frac{S(t)}{t \log^2 t} \, dt , $$
ve mutlak değer en çok $\frac{3C}{\log x}$'tir. Demek ki seri Cauchy ölçütü gereğince yakınsar ve $y \to \infty$, kalan için sınırı verir.
2. Çarpımın logaritması $\sum_{p \le x} \sum_k \frac{\chi(p)^k}{k p^k}$'dir. $k \ge 2$ olan terimler mutlak yakınsadığından, bu 1. madde gereğince yakınsar. $\lambda$ limit olsun. Katsayısı $n = p^k$'de $c_n = \frac{\chi(p)^k}{k}$, öbür $n$'lerde 0 olan Dirichlet serisini düşünün. $s = 1$'de $\lambda$'ya yakınsar, çünkü mutlak yakınsayan parçanın yeni bir sıralaması hiçbir şeyi değiştirmez. @thm:ands-convergence gereğince toplamı $[1, 2]$ üzerinde süreklidir. $s > 1$ için toplam $\log L(s, \chi)$'dir. Demek ki $e^\lambda = \lim_{s \to 1} L(s, \chi) = L(1, \chi)$'dir.
:::

::: solution exr:anpr-gaps
1. Sonsuz sayıda $p_n$ vardır. Bütün aralıklar en çok $G$ olsaydı, sınıf $x$'e kadar en az $\frac{x - p_1}{G}$ asal içerirdi. Ama $\pi(x) = O\big( \frac{x}{\log x} \big)$'tir ve bu, büyük $x$ için bir çelişkidir.
2. Bütün $n \ge n_0$ için $p_{n + 1} - p_n \le c \log p_n$ olduğunu varsayalım. O zaman $x$'e kadar sınıfta en az $\frac{x - p_{n_0}}{c \log x} - 1$ asal vardır. Demek ki $\pi(x; q, a) \cdot \frac{\log x}{x}$'in alt limiti en az $\frac1c > \frac{1}{\varphi(q)}$'dur. Bu, @thm:anpr-prime-number ile çelişir.
:::

::: solution exr:anpr-local-root
1. $p = 2$ için $X = 0$ alın. Tek sayı olan $p$ için $-1$, $2$ ve $-2$'nin sembollerinin çarpımı $\big( \frac 4p \big) = 1$'dir. Demek ki bunların hepsi birden $-1$ değildir ve üç çarpandan birinin bir kökü vardır. $f$'nin gerçek kökleri $\pm \sqrt 2$'dir ve rasyonel değildir. 8 modülünde bir kare 0, 1 veya 4'tür. $X^2 \equiv 0, 1, 4$ için $f$'nin değerleri $\equiv 4, 2, 4 \pmod 8$'dir. Demek ki $f$'nin 8 modülünde kökü yoktur.
2. Çin kalan teoremi gereğince her $p^k$ asal kuvvetinin modülünde bir kök bulmak yeterlidir. $p = 2$ için $17 \equiv 1 \pmod 8$'dir, dolayısıyla 17, $2^k$ modülünde karedir (@prop:qres-mod-2k). $p = 13$ için $17 \equiv 2^2$ ve $p = 17$ için $13 \equiv 8^2$'dir. Öbür $p$'ler için 13, 17 ve $221 = 13 \cdot 17$'nin sembollerinin çarpımı 1'dir, dolayısıyla üç sayıdan biri $p$ modülünde karedir. Tek sayı olan $p$ için, $p \nmid n$ olan $X^2 - n$'nin $p$ modülündeki bir kökü $p^k$ modülünde bir köke yükseltilir (@thm:zn-hensel). Üç sayıdan hiçbiri kare değildir, dolayısıyla $g$'nin rasyonel kökü yoktur.
3. $X^2 - n$ için bu, @cor:anpr-squares sonucudur. $n$ ve $m$ kare olmayan tam sayılar olsun. İkisini de o sonucun ispatındaki gibi, ortak bir $\ell_1, \dots, \ell_r$ asal listesiyle yazın. O zaman $\big( \frac np \big)$, $i$'si bir $I$ kümesinde olan $\varepsilon_i$'lerin çarpımı, $\big( \frac mp \big)$ de $i$'si bir $J$ kümesinde olanların çarpımıdır. İki küme de boş değildir. Her iki çarpımın da $-1$ olduğu işaretler istiyoruz. Bir $i \in I \cap J$ varsa $\varepsilon_i = -1$ ve öbür bütün işaretleri 1 alın. Yoksa bir $i \in I$ ve bir $j \in J$ için $\varepsilon_i = \varepsilon_j = -1$ alın. @prop:anpr-prescribed-symbols gereğince bu işaretlerle sonsuz sayıda asal vardır ve böyle bir $p$ modülünde $(X^2 - n)(X^2 - m)$ çarpımının kökü yoktur.
:::

::: solution exr:anpr-error-constant
$Y = \sqrt q \log q$ olsun. @thm:anch-polya-vinogradov gereğince $\sum_{n \le N} \chi(n)$ toplamları mutlak değerce en çok $2Y$'dir. Kısmi toplama, $y \ge 1$ için $\big| \sum_{m > y} \frac{\chi(m)}{m} \big| \le \frac{4Y}{y}$ verir. $1 \le y \le Y$ için $y < m \le Y$ üzerinden toplam en çok $1 + \log Y$'dir, dolayısıyla kalanın tamamı $O(\log q)$'dur.

1. $\frac{\chi(n) \log n}{n}$'nin toplamında $n \le Y$ olan terimlerin toplamı $O(\log^2 q)$'dur. $\frac{\log t}{t}$ fonksiyonu $t \ge e$ için azalır, dolayısıyla kısmi toplamayla öbürleri $O\big( Y \cdot \frac{\log Y}{Y} \big) = O(\log q)$ verir. Şimdi bu toplamı @thm:anpr-dirichlet teoreminin ispatının 2. adımındaki gibi yazın. Bunun değeri, $L(1, \chi)\, T_\chi(x)$'ten $\frac{\chi(d) \Lambda(d)}{d} \sum_{m > x/d} \frac{\chi(m)}{m}$'nin toplamı çıkarılınca elde edilir. $d \le \frac xY$ için bu terimlerin toplamı en çok $\frac{4Y}{x} \psi\big( \frac xY \big) \le 16$'dır. $\frac xY < d \le x$ için toplamları en çok $O(\log q) \sum_{x/Y < d \le x} \frac{\Lambda(d)}{d} = O(\log q)(\log Y + O(1)) = O(\log^2 q)$'dur.
2. $L(1, \chi) \ge \frac{c}{\sqrt q \log q}$'ya bölün.
3. Karmaşık $\chi$ için $\chi^2 \ne \chi_0$'dır. $1 < \sigma \le 2$ olsun. $t = 0$ ile @eq:anpr-three-four-one gereğince, $L(\sigma, \chi_0) \le \frac{2}{\sigma - 1}$ ve $L(\sigma, \chi^2) = O(\log q)$ gereğince $|L(\sigma, \chi)| \ge c_1 (\sigma - 1)^{3/4} (\log q)^{-1/4}$ elde ederiz. $L'$ için olan sınır gereğince ayrıca $|L(\sigma, \chi) - L(1, \chi)| \le C (\sigma - 1) \log^2 q$'dur. $\sigma - 1 = \delta (\log q)^{-9}$ koyun. O zaman
$$ |L(1, \chi)| \ge \big( c_1 \delta^{3/4} - C \delta \big) (\log q)^{-7} , $$
ve küçük, sabit tutulan bir $\delta > 0$ için parantez pozitiftir.
4. İspatın 5. adımında hata, karakterler üzerinden bir ortalamadır. $\chi_0$ karakteri $O(\log q)$ verir, çünkü $\sum_{p \mid q} \frac{\log p}{p - 1} \le \sum_{p \mid q} \log p \le \log q$'dur. Her karmaşık $\chi$, $O(\log^2 q \cdot \log^7 q)$ verir. Gerçek karakterlerin sayısı, $a^2 \equiv 1$ olan $a$ sınıflarının sayısıdır. Bu en çok $2^{\omega(q) + 1} \le 2 \tau(q) \le 4 \sqrt q$'dur. Demek ki onlar en çok $\frac{1}{\varphi(q)} \cdot 4 \sqrt q \cdot O(\sqrt q \log^3 q) = \frac{q}{\varphi(q)} \cdot O(\log^3 q)$ verir. $q$'nun $w$ asal çarpanı varsa $\frac{q}{\varphi(q)} = \prod_{p \mid q} \frac{p}{p - 1} \le \prod_{i = 1}^{w} \frac{i + 1}{i} = w + 1 = O(\log q)$ olur. Birlikte hata $O(\log^9 q)$'dur. $\sqrt q$ çarpanı yalnızca az sayıdaki gerçek karaktere aittir ve ortalamanın $\frac{1}{\varphi(q)}$ çarpanı vardır.
:::

::: solution exr:anpr-first-digits
1. İlk basamağı 1 olan asallar $[10^j, 2 \cdot 10^j)$ aralıklarındadır. Asal sayı teoremi gereğince böyle bir aralık $\pi(2 \cdot 10^j) - \pi(10^j) \sim \frac{10^j}{j \log 10}$ asal içerir. $j \le k$ üzerinden toplamda son terimler baskındır ve $D(2 \cdot 10^k) \sim \frac{10^k}{k \log 10} \big( 1 + \frac{1}{10} + \frac{1}{100} + \cdots \big) = \frac{10}{9} \cdot \frac{10^k}{k \log 10}$ olur. $\pi(2 \cdot 10^k) \sim \frac{2 \cdot 10^k}{k \log 10}$ olduğundan oran $\frac59$'a yakınsar. $10^{k + 1}$'e kadar $D$'nin yeni bir asalı gelmez, ama $\pi(10^{k + 1}) \sim \frac{10 \cdot 10^k}{k \log 10}$'dur. Demek ki oran $\frac19$'a yakınsar.
2. $u = d \cdot 10^k$ ve $v = (d + 1) 10^k$ olsun. Kısmi toplama ve $\pi(t) \sim \frac{t}{\log t}$ gereğince
$$ \sum_{u \le p < v} \frac1p = \frac{\pi(v)}{v} - \frac{\pi(u)}{u} + \int_u^v \frac{\pi(t)}{t^2} \, dt + O\Big( \frac 1u \Big) = o\Big( \frac1k \Big) + (1 + o(1)) \int_u^v \frac{dt}{t \log t} , $$
çünkü $\frac{\pi(v)}{v}$ ve $\frac{\pi(u)}{u}$'nun ikisi de $\frac{1 + o(1)}{k \log 10}$'dur. İntegralde $\log t = k \log 10 + O(1)$'dir. Demek ki toplam $\frac{\log(1 + 1/d)}{k \log 10} + o\big( \frac1k \big)$'dır. $10^K \le x < 10^{K + 1}$ ile $k \le K$ üzerinden toplayın. $\log_{10}\big( 1 + \frac1d \big) \log K + o(\log K)$ elde ederiz ve $\log\log x = \log K + O(1)$'dir. Tamamlanmamış olan bir aralık toplamı $O(\frac1K)$ kadar değiştirir.
:::

::: solution exr:anpr-mobius-classes
*Birinci durum: $\gcd(a, q) = 1$.* $n \equiv a \pmod q$ için $a_n = 1 + \mu(n)$, öbür $n$'ler için $a_n = 0$ olsun. O zaman $0 \le a_n \le 2$ ve $A(x) \le 2x$ olur. $\sigma > 1$ için $\sum \chi(n) \mu(n) n^{-s}$ serisi $\frac{1}{L(s, \chi)}$'dir. @eq:anch-class-sum gereğince
$$ F(s) = \sum_n \frac{a_n}{n^s} = \frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \Big( L(s, \chi) + \frac{1}{L(s, \chi)} \Big) . $$
@thm:anpr-line gereğince bütün $\frac{1}{L(s, \chi)}$ fonksiyonları $\sigma \ge 1$ olan her noktanın yakınında holomorftur. $s = 1$'de $\frac{1}{L(s, \chi_0)}$ fonksiyonunun değeri 0'dır. $\chi \ne \chi_0$ olan $L(s, \chi)$ fonksiyonları da holomorftur ve $L(s, \chi_0)$'ın 1'de, rezidüsü $\frac{\varphi(q)}{q}$ olan basit kutbu vardır. Demek ki $F(s) - \frac{1/q}{s - 1}$, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur. @thm:anpt-tauberian gereğince $A(x) \sim \frac xq$'dur. Sınıftaki $n \le x$'lerin sayısı $\frac xq + O(1)$'dir. Fark $M(x; q, a) = o(x)$'tir.

*İkinci durum: $d = \gcd(a, q) > 1$.* $n = dm$ yazın. O zaman $n \equiv a \pmod q$, $m \equiv \frac ad \pmod{\frac qd}$ demektir. $\gcd(m, d) > 1$ ise $n$ karesiz değildir ve $\mu(n) = 0$'dır. $\gcd(m, d) = 1$ ise $\mu(n) = \mu(d) \mu(m)$'dir. $\frac ad$, $\frac qd$ ile aralarında asal olduğundan bu $m$'ler $\frac qd$ ile ve $d$ ile aralarında asaldır, dolayısıyla $q$ ile aralarında asaldır. Her iki koşul da yalnızca $m$'nin $q$ modülündeki sınıfına bağlıdır. Demek ki $M(x; q, a)$, $\mu(d)$ çarpı, $\gcd(b, q) = 1$ olan en çok $q$ tane $M(\frac xd; q, b)$ fonksiyonunun toplamıdır. Bunların her biri birinci durum gereğince $o(x)$'tir.
:::

::: solution exr:anpr-dirichlet-memoir
Okuma için notlar. $a$, $p$ modülündeki kareleri, $b$ de $p$ modülünde kare olmayanları dolaşsın; her ikisi de 0 ile $p$ arasında olsun.

1. $p = 4k + 3$ için Dirichlet $L(1, \chi) = \frac{\pi}{p \sqrt p} \big( \sum b - \sum a \big)$ bulur. $\sum a + \sum b = \frac{p(p - 1)}{2}$ toplamı tek sayıdır. Demek ki fark da tek sayıdır ve 0 değildir. $p = 4k + 1$ için $L(1, \chi) = \frac{1}{\sqrt p} \log \frac{\prod \sin(\pi b/p)}{\prod \sin(\pi a/p)}$ bulur. Şimdi Gauss'un bir teoremi yardım eder. $\zeta = e^{2\pi i/p}$ ile, tam sayı katsayılı öyle $Y$, $Z$ polinomları vardır ki $2 \prod (X - \zeta^a) = Y - Z \sqrt p$, $2 \prod (X - \zeta^b) = Y + Z \sqrt p$ olur. $X = 1$'de ikisinin çarpımı, $g = Y(1)$ ve $h = Z(1)$ ile, $g^2 - p h^2 = 4p$'dir. Demek ki $g = pj$ ve $h^2 - p j^2 = -4$'tür. İki sinüs çarpımı eşit olsaydı $h = 0$ ve $p j^2 = 4$ olurdu. Bu, bir $p = 4k + 1$ asalı için imkânsızdır.
2. Gerçek $s = 1 + \rho$ için bütün L-fonksiyonlarının logaritmalarını toplar. Toplam negatif değildir ve esas olan, $\log \frac1\rho$ ile sınırlı bir terim verir. Karmaşık bir fonksiyonun 1'de bir sıfırı olsaydı eşleniğinin de olurdu ve ikisi en çok $-2 \log \frac1\rho$ ile sınırlı bir terim verirdi. Bu, @prop:anpr-complex önermesinin akıl yürütmesidir.
3. Fonksiyonları üç sınıfa ayırır: esas olan, gerçek olanlar ve karmaşık olanlar. Gerçek olanlar için, ilk ispatının dolaylı ve karmaşık olduğunu söyler ve onu yazmaz. Belli bir determinantı olan kuadratik formların sayısıyla bir bağlantıya gönderme yapar. Bu bağlantıda $L(1, \chi)$, bir sınıf sayısının pozitif bir katıdır ve bir sınıf sayısı en az 1'dir. 1839 ve 1840 tarihli makaleleri bu formülü içerir, T2'de de formülün modern biçimi vardır.
:::

::: solution exr:anpr-races
`examples/T3/progressions/race.go` içindeki `RunRace` fonksiyonu böyle bir programdır. Yarışları yazdıran testin, bitiş için bir seçeneği vardır. `examples` klasöründe şunu çalıştırın:

```sh
go test -count=1 -timeout 3h -v -run TestRaces ./T3/progressions -args -upto 100000000
```

1. $10^8$'e kadar $5\,761\,455$ asal vardır. Her $q$ için bunlardan yalnızca biri $q$'yu böler ve yarışın hiçbir sınıfında değildir.

| $q$ | bir sınıfın önde olduğu asallar | beraberlikler | değişimler |
| --- | --- | --- | --- |
| 3 | 2 sınıfı: $5\,761\,454$ | 0 | 1 |
| 4 | 1 sınıfı: $1940$, 3 sınıfı: $5\,759\,230$ | 284 | 125 |
| 5 | 1 sınıfı: $111\,919$, 2 sınıfı: $2\,822\,658$, 3 sınıfı: $2\,799\,305$, 4 sınıfı: $292$ | $27\,280$ | $5791$ |
| 8 | 3 sınıfı: $1\,702\,523$, 5 sınıfı: $2\,117\,331$, 7 sınıfı: $1\,907\,447$ | $34\,153$ | $7453$ |

2. $10^6$ ile $10^8$ arasında 1 sınıfı 38 kez öne geçer. Bütün bu aralıklar $12\,306\,137$ ile $12\,382\,367$ arasındadır. En uzunu $12\,361\,513$'te başlar ve 3 sınıfının yeniden öne geçtiği $12\,377\,311$'de biter.
3. Hayır, $10^8$'e kadar geçmez. 5 modülündeki 1 ve 4 sınıfları da karelerin sınıflarıdır, ama bazı asallarda öndedirler. Demek ki karelerin bir sınıfı öne geçebilir ve bu sonuç bütün $x$'ler için hiçbir şey ispatlamaz.
:::

::: solution exr:anpr-lean
$\gcd(a, q) = 1$ koşulu, $a$'nın $q$ modülünde tersinir bir eleman olduğunu söyler ve doğal sayıların sonsuz bir kümesinin her $n$'nin üstünde bir elemanı vardır. İkinci madde için $q = 4$ ve $a = 1$ alın. Mathlib'de iki kare teoremi `Nat.Prime.sq_add_sq` adıyla vardır.

```lean
import Mathlib

theorem prime_in_class {q : ℕ} [NeZero q] {a : ℕ} (ha : a.Coprime q) (n : ℕ) :
    ∃ p > n, p.Prime ∧ p ≡ a [MOD q] := by
  have hu : IsUnit (a : ZMod q) := (ZMod.isUnit_iff_coprime a q).mpr ha
  obtain ⟨p, ⟨hp, hpa⟩, hn⟩ := (Nat.infinite_setOfPred_prime_and_eq_mod hu).exists_gt n
  exact ⟨p, hn, hp, (ZMod.natCast_eq_natCast_iff p a q).mp hpa⟩

theorem prime_sum_of_squares (n : ℕ) : ∃ p > n, p.Prime ∧ ∃ x y : ℕ, x ^ 2 + y ^ 2 = p := by
  obtain ⟨p, hn, hp, h1⟩ := prime_in_class (q := 4) (a := 1) (by decide) n
  have : Fact p.Prime := ⟨hp⟩
  have h3 : p % 4 ≠ 3 := by
    have : p % 4 = 1 % 4 := h1
    omega
  exact ⟨p, hn, hp, Nat.Prime.sq_add_sq h3⟩
```
:::
