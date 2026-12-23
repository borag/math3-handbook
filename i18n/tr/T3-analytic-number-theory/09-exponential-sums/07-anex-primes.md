---
title: "Asallar üzerinden üstel toplamlar"
source: content/T3-analytic-number-theory/09-exponential-sums/07-anex-primes.md
source_hash: "56c33e0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vinogradov bu türden ilk sınırı 1937'de, karmaşık bir elekle ispatladı. Vaughan özdeşliğiyle ispat kısadır.

## Sınır

::: theorem thm:anex-vinogradov (Vaughan'ın biçimiyle Vinogradov sınırı)
$N \ge 2$ bir tam sayı olsun; $a$ ve $q \ge 1$ tam sayılar, $\gcd(a, q) = 1$ olmak üzere $|\alpha - \frac aq| \le \frac{1}{q^2}$ olsun. O zaman
$$ \sum_{n \le N} \Lambda(n) \, e(n\alpha) = O\Big( \Big( \frac{N}{\sqrt q} + N^{4/5} + \sqrt{Nq} \Big) \log^4 N \Big) . $$ {#eq:anex-vinogradov}
Aynı sınır $\sum_{p \le N} \log p \; e(p\alpha)$ için de geçerlidir. Sabit mutlaktır.
:::

::: proof
İki toplamın farkı, @thm:cheb-bounds gereğince, en çok $\sum_{p^j \le N, \, j \ge 2} \log p \le \pi(\sqrt N) \log N = O(\sqrt N)$'dir. Yine oradan, $x \ge 2$ için $\sum_{n \le x} \Lambda(n) \le \pi(x) \log x \le 4x$'i de kullanırız. $q > N$ ise $\sqrt{Nq} > N$'dir ve bu aşikâr sınır yeter. $q \le N$ olsun. $\ell = \log 8N$ yazın; demek ki $\ell = O(\log N)$'dir.

@thm:anex-vaughan teoreminde $U = V = \lfloor N^{2/5} \rfloor$ alın ve $S_1, S_2, S_3, S_4$ dört toplam olsun.

*Adım 1: kısa toplam.* $|S_1| \le \sum_{n \le U} \Lambda(n) = O(N^{2/5})$'tir.

*Adım 2: I. tip.* $S_2$'de $a_d = \mu(d)$, $D = V$ ve ağırlık $\log m$'dir. $S_3$'te $r = md$ yazın. O zaman $a_r = - \sum \Lambda(m) \mu(d)$'dir; toplam $md = r$, $m \le U$ ve $d \le V$ olan ikililer üzerindendir. Demek ki $|a_r| \le \sum_{m \mid r} \Lambda(m) = \log r$ ve $D = UV \le N^{4/5}$'tir. @lem:anex-type-one gereğince $S_2$ ve $S_3$, $O((\frac Nq + N^{4/5} + q) \ell^2)$'dir. $1 \le q \le N$ olduğundan $\frac Nq \le \frac{N}{\sqrt q}$ ve $q \le \sqrt{Nq}$ olur.

*Adım 3: II. tipin katsayıları.* $S_4$'te $m > U$ için $a_m = \Lambda(m)$ ve $k \le V$ için 0 olan $b_k = \sum_{d \mid k, \, d > V} \mu(d)$ vardır. O zaman $\sum_{M < m \le 2M} \Lambda(m)^2 \le \log(2M) \sum_{m \le 2M} \Lambda(m) = O(M \log 2M)$ olur. Ayrıca $|b_k| \le \tau(k)$'dir. $\tau_4(k)$, $k$'yi sıralı dört çarpanın çarpımı olarak yazmanın yollarının sayısı olsun. $k = p^j$ için bu sayı $\frac{(j + 1)(j + 2)(j + 3)}{6}$'dır ve $j \ge 1$ için $(j + 1)^2$'den küçük değildir, çünkü $(j + 2)(j + 3) - 6(j + 1) = j(j - 1)$'dir. İki fonksiyon da çarpımsaldır, dolayısıyla $\tau(k)^2 \le \tau_4(k)$'dir. Demek ki $x \ge 1$ için $\sum_{k \le x} \tau(k)^2 \le \sum_{k_1, k_2, k_3 \le x} \frac{x}{k_1 k_2 k_3} \le x (1 + \log x)^3$ olur.

*Adım 4: II. tip.* $S_4$'te $U < m \le \frac NV$'dir. Bunu, $M = 2^i U$ ve $M < \frac NV$ olmak üzere $O(\log N)$ tane $M < m \le 2M$ bloğuna ayırın. Son blokta $m > \frac NV$ için $a_m = 0$ koyun. @lem:anex-type-two ve Adım 3 gereğince bir bloğun karesi $O( M \ell \cdot \frac NM \, \ell^3 \cdot (\frac Nq + M + \frac NM + q) \ell)$'dir. Burada $M \ge U$ ve $M < \frac NV$ olduğundan $M$ ve $\frac NM$, $O(N^{3/5})$'tir. Demek ki blok $O((\frac{N}{\sqrt q} + N^{4/5} + \sqrt{Nq}) \ell^{5/2})$'dir. Blokların toplamı bunun $O(\log N)$ katıdır. Demek ki $S_4$'ün çarpanı $\ell^{7/2}$'dir ve bu en çok $\ell^4$'tür.
:::

$\frac45$ üssü iki terimin dengesinden gelir. $U = V = N^c$ için I. tipin bedeli $N^{2c}$, II. tipin bedeli ise $N^{1 - c/2}$'dir. Bunlar $c = \frac25$ için eşittir.

::: pitfall pit:anex-log-powers
$N = 10^6$ için $\log^4 N = 36431$ ve $N^{1/5} = 15.8$'dir. Demek ki sınır aşikâr sınırdan daha kötüdür ve ancak çok daha büyük $N$ için daha iyidir.
:::

## Küçük paydalar

$q$ küçükse toplam büyük olabilir. $\alpha = \frac13$ için bütün $p \neq 3$ asallarında $e(\frac p3) = e(\pm\frac13)$'tür. İki sınıfta da yaklaşık aynı sayıda asal vardır, dolayısıyla $\log p$ ağırlıklı toplam $N \cos \frac{2\pi}{3} = - \frac N2$'ye yakındır.

| $\alpha$ | $N = 10^6$ için $\frac{1}{N} \lvert \sum_{p \le N} \log p \; e(p\alpha) \rvert$ | $\frac{\lvert \mu(q) \rvert}{\varphi(q)}$ |
| --- | --- | --- |
| $\frac13$ | 0.4992 | 0.5000 |
| $\frac14$ | 0.0018 | 0 |
| $\frac15$ | 0.2501 | 0.2500 |
| $\sqrt2$ | 0.0008 | |
| $\frac{\sqrt5 - 1}{2}$ | 0.0028 | |

Rasyonel bir $\alpha$ için toplam, $q$ modülündeki sınıflarda bulunan asallara bağlıdır ve küçük $q$ için bunları @thm:ansg-siegel-walfisz ile biliriz.

::: lemma lem:anex-small-q (Küçük paydalar)
$B \ge 1$ olsun. Yalnız $B$'ye bağlı olan ve şu özelliği taşıyan $c > 0$ ve $C$ sabitleri vardır. $N \ge 3$, $1 \le q \le \log^B N$, $\gcd(a, q) = 1$ ve $\delta = \beta - \frac aq$ olsun. O zaman
$$ \Big|\sum_{n \le N} \Lambda(n) \, e(n\beta) \Big| \le \frac{N}{\varphi(q)} + C (1 + |\delta| N) N \exp({-c \sqrt{\log N}}) . $$ {#eq:anex-small-q}
:::

::: proof
*Adım 1: kesir.* $2 \le u \le N$ için $W(u) = \sum_{n \le u} \Lambda(n) e(\frac{an}{q})$ olsun. $\gcd(n, q) > 1$ ve $\Lambda(n) \neq 0$ olan $n$'ler, $q$'yu bölen asalların kuvvetleridir. Bunlar en çok $\sum_{p \mid q} \log u \le q \log N$ verir. Öbür $n$'ler $q$ modülündeki $r$ indirgenmiş kalan sınıflarındadır, dolayısıyla
$$ W(u) = \sum_{\substack{r \bmod q \\ \gcd(r, q) = 1}} e\Big( \frac{ar}{q} \Big) \psi(u; q, r) + O(q \log N) . $$
$e(\frac{ar}{q})$ sayılarının indirgenmiş kalan sınıfları üzerinden $\rho$ toplamı, mertebesi $q$ olan bütün ilkel birim köklerin toplamıdır. Bütün $q$. mertebeden birim kökler üzerinden toplam $q > 1$ için 0'dır, dolayısıyla Möbius ters çevirme formülüne göre (@prop:arf-mobius-sum) $\rho = \mu(q)$'dur. $\sqrt N \le u \le N$ ve büyük $N$ için $q \le \log^{B + 1} u$ olur. $A = B + 1$ ile @thm:ansg-siegel-walfisz şunu verir:
$$ W(u) = \frac{\mu(q)}{\varphi(q)} u + E(u) , \qquad E(u) = O_B(N \exp( -c \sqrt{\log N})) , $$
burada $r$ üzerinden toplamdan gelen $q$ çarpanını daha küçük bir $c$ yutar. $u < \sqrt N$ için bu aşikârdır.

*Adım 2: $\frac aq$'dan $\beta$'ya.* $e(n\delta)$ çarpanıyla kısmi toplama şunu verir:
$$ \sum_{n \le N} \Lambda(n) e(n\beta) = W(N) e(N\delta) - 2\pi i \delta \int_0^N W(u) e(u\delta) \, du . $$
$W(u) = \frac{\mu(q)}{\varphi(q)} u + E(u)$ koyun. Kısmi integrasyonla ilk kısım $\frac{\mu(q)}{\varphi(q)} \int_0^N e(u\delta) \, du$ verir. Bu en çok $\frac{N}{\varphi(q)}$'dur. $E$'li kısım en çok $(1 + 2\pi |\delta| N) \max |E(u)|$'dur.
:::

@thm:ansg-siegel-walfisz teoreminin sabitleri etkin değildir, dolayısıyla $C$'yi ispattan hesaplayamayız. Bu yüzden sonraki teoremin ispatı bir hız vermez.

## 1 modülünde asalların katları

$x_1, x_2, \dots$ gerçek sayılar olsun. Bütün $0 \le c < d \le 1$ için, $n \le N$ sayılarından $c \le \{x_n\} < d$ olanların oranı $N \to \infty$ iken $d - c$'ye yakınsıyorsa bunlara *1 modülünde eşit dağılımlı* denir.

::: lemma lem:anex-weyl-criterion (Weyl ölçütü)
$x_1, x_2, \dots$ dizisi, ancak ve ancak her $h \neq 0$ tam sayısı için şu eşitlik geçerliyse 1 modülünde eşit dağılımlıdır:
$$ \lim_{N \to \infty} \frac1N \sum_{n = 1}^N e(h x_n) = 0 . $$ {#eq:anex-weyl-criterion}
:::

::: proof
Periyodu 1 olan bir $g$ fonksiyonu için $m_N(g) = \frac1N \sum_{n \le N} g(x_n)$ yazın. Eşit dağılım, her $[c, d)$ aralığının periyodik gösterge fonksiyonu $g$ için $m_N(g) \to \int_0^1 g$ olması demektir. O zaman bu, basamak fonksiyonları için de geçerlidir. $e(hx)$ fonksiyonu basamak fonksiyonlarının düzgün limitidir ve $\int_0^1 e(hx) \, dx = 0$'dır. Bu, bir yönü ispatlar.

Şimdi @eq:anex-weyl-criterion geçerli olsun. O zaman bütün $g$ trigonometrik polinomları için $m_N(g) \to \int_0^1 g$ olur. $g$ sürekli ve periyodu 1 olsun, $\varepsilon > 0$ olsun. @cor:sw-trigonometric gereğince $|g - P| \le \varepsilon$ olan bir $P$ trigonometrik polinomu vardır. Demek ki $|m_N(g) - \int_0^1 g| \le 2\varepsilon + |m_N(P) - \int_0^1 P|$ olur ve bu, büyük $N$ için en çok $3\varepsilon$'dur. $[c, d)$'nin gösterge fonksiyonu $g$ için, $\int_0^1 (g^+ - g^-) \le \varepsilon$ olan $g^- \le g \le g^+$ sürekli periyodik fonksiyonları vardır. O zaman $m_N(g^-) \le m_N(g) \le m_N(g^+)$ olur ve büyük $N$ için $m_N(g)$'nin $\int_0^1 g$'ye uzaklığı en çok $2\varepsilon$'dur.
:::

::: theorem thm:anex-alpha-p (Vinogradov)
$\alpha$ irrasyonel ve $p_1 < p_2 < \dots$ asallar olsun. O zaman $p_1 \alpha, p_2 \alpha, \dots$ sayıları 1 modülünde eşit dağılımlıdır.
:::

::: proof
$h \neq 0$ bir tam sayı ve $\beta = h\alpha$ olsun. Bu irrasyoneldir. $S(N) = \sum_{n \le N} \Lambda(n) e(n\beta)$'nın $o(N)$ olduğunu gösteririz.

*Adım 1: bir kesir.* Büyük $N$ için $L = \log N$ ve $Q = \lfloor N L^{-10} \rfloor$ olsun. @prop:cfr-dirichlet gereğince $1 \le q \le Q$ ve $|\beta - \frac aq| < \frac{1}{qQ} \le \frac{1}{q^2}$ olan $a$ ve $q$ tam sayıları vardır. Ortak çarpanları sadeleştirebiliriz, çünkü bu yalnızca $q$'yu küçültür. $\delta = \beta - \frac aq$ koyun.

*Adım 2: büyük $q$.* $q > L^{10}$ ise @thm:anex-vinogradov, $S(N) = O(N L^{-5} L^4 + N^{4/5} L^4) = O(\frac NL)$ verir.

*Adım 3: küçük $q$.* $q \le L^{10}$ ise $|\delta| N \le \frac NQ \le 2 L^{10}$'dur. $B = 10$ ile @lem:anex-small-q, $|S(N)| \le \frac{N}{\varphi(q)} + o(N)$ verir. Şimdi $q = q(N)$, $N$'ye bağlıdır. $N \to \infty$ iken $|\beta - \frac aq| \to 0$ olur. $\beta$ irrasyonel olduğundan, paydaları verilen herhangi bir sınırı aşmayan kesirlere pozitif bir uzaklığı vardır. Demek ki bu durumda $q(N) \to \infty$ olur. Ayrıca $q \to \infty$ iken $\varphi(q) \to \infty$ olur: $\varphi(q) \le T$ ise $q$'daki asalların her biri en çok $T + 1$'dir ve üsleri sınırlıdır. Demek ki $\frac{N}{\varphi(q)} = o(N)$'dir.

*Adım 4: ağırlıklardan asallara.* $\vartheta(u) = \sum_{p \le u} \log p \; e(p\beta)$ olsun. Bu $S(u) + O(\sqrt u)$'dur, dolayısıyla $o(u)$'dur. Kısmi toplamayla
$$ \sum_{p \le N} e(p\beta) = \frac{\vartheta(N)}{\log N} + \int_2^N \frac{\vartheta(u)}{u \log^2 u} \, du = o\Big( \frac{N}{\log N} \Big) . $$
$N$'ye kadar yaklaşık $\frac{N}{\log N}$ asal vardır. Demek ki $e(h p_n \alpha)$'nın ortalamaları 0'a yakınsar ve @lem:anex-weyl-criterion ispatı bitirir.
:::

::: example ex:anex-prime-points (Bir milyona kadar asallar)
78498 tane $p \le 10^6$ asalı vardır. $\alpha = \sqrt 2$ için bunlardan $c \le \{p\alpha\} < d$ olanların oranı, bütün $c$ ve $d$'ler için, $d - c$'den en çok 0.0025 farklıdır.
:::

Vinogradov'un üç asalın toplamları üzerine teoremi de @thm:anex-vinogradov teoreminden yola çıkar. Çember yöntemi üzerine cilt (T19) bu teoremi ispatlar.

::: check chk:anex-primes
1. @thm:anex-vinogradov, $q = 1$ için ne söyler?
2. @thm:anex-alpha-p ispatındaki hangi adım etkin değildir?
:::
