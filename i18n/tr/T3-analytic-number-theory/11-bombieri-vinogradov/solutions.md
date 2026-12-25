---
title: "Çözümler"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/solutions.md
source_hash: "c2223fe3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anbv-opening
1. Sınıflar 1 ve 5'tir; bunlarda 11 ve 12 asal vardır. Beklenen sayı 14.54, en büyük hata 3.54'tür.
2. $q$ ile aralarında asal sınıflardaki sayıların toplamı, $p \nmid q$ olan $p \le x$ asallarının sayısıdır. $\varphi(q)$ sınıf vardır, dolayısıyla beklenen sayıların toplamı $\operatorname{li}(x)$'tir.
:::

::: answer chk:anbv-reduction
1. 8 modülünde dört karakter vardır. Esas karakterin kondüktörü 1, $\chi(3) = \chi(7) = -1$ olanın kondüktörü 4'tür. Öbür ikisi ilkeldir.
2. Burada $\chi^* = 1$'dir, dolayısıyla bir $p \mid q$ asalının her kuvveti farka aynı işaretle $\log p$ katar.
3. Sol taraf $\frac12 + \frac12 + \frac16 + \frac14 = 1.417$'dir. Sağ taraf $\frac12 (1 + 1 + \frac12 + \frac12) = 1.5$'tir. $\varphi(9) = 6 > \varphi(3)^2$ olduğundan fark $q = 9$'dan gelir.
:::

::: answer chk:anbv-mean-value
1. Terimler $10^{12}$, $10^{10} \cdot 10^3 = 10^{13}$ ve $10^6 \cdot 10^6 = 10^{12}$'dir. En büyüğü ikincisidir.
2. Adım 4 ve 5'te, esas olmayan bir karakter için Pólya-Vinogradov eşitsizliğini kullanır. Büyük eleğin kullanıldığı bütün adımlarda karakterler ilkel olmalıdır.
3. $U = 1$ için en büyük terimler $xQ$ ve $x^{1/2} Q^2$'dir. $0 < \delta \le \frac12$ olmak üzere $Q = x^\delta$ için bu, $x Q^2$'den $Q$ çarpanıyla daha iyidir. Ama sıradaki kısımda $Q$'ya böleriz ve tek bir blok için $x$ yeterli değildir.
:::

::: answer chk:anbv-theorem
1. $B = 8$'dir. $x = e^{400}$ için $\sqrt x = e^{200}$ ve $400^8 = e^{47.9}$'dur, dolayısıyla $Q \le e^{152}$'dir.
2. @eq:anbv-large-conductors ifadesinin birinci terimi $x L^5$ olurdu ve bu, aşikâr sınırdan büyüktür. Büyük elek, sınırlı sayıda karakter için hiçbir şey vermez.
3. $A = 1$ ile teorem gereğince toplam $O\big( \frac{x}{\log x} \big)$'tir. Demek ki böyle $O\big( \frac{Q}{\sqrt{\log x}} \big)$ modül vardır.
:::

::: answer chk:anbv-forms
1. $y = 2$, tek sayı olan $q$ ve $a = 2$ için bir asal vardır ve beklenen sayı 0'dır. Demek ki tek sayı olan her $q$ için en büyük hata en az 1'dir. Toplamda bu yalnızca $O(Q) = O(\sqrt x)$'tir.
2. Burada $r = 1$'dir ve $d$, $1, 2, 3, 4, 6$ değerlerini dolaşır. Toplam $M(6) + M(3) + M(2) + M(1) + M(1) = -1 - 1 + 0 + 1 + 1 = 0$'dır. Tanım $\mu(1) + \mu(5) = 0$ verir.
:::

::: answer chk:anbv-mean-square
1. Hatalar $-2.27$, $-0.27$, $-0.27$ ve $-2.27$'dir. Karelerin toplamı 10.45'tir.
2. Yalnızca esas karakter. Karakterlerin ortogonalliği gereğince öbür bütün $\psi(x, \chi)$'ler 0'dır.
:::

::: answer chk:anbv-titchmarsh
1. Bunlar $(1, 12), (2, 6), (3, 4), (4, 3), (6, 2), (12, 1)$'dir. Formül $d = 1, 2, 3$ olanları sayar.
2. $\frac xd$'nin boşluk üzerinden toplamı yaklaşık $x \log \frac{\sqrt x}{D_0} = 6x \log L$'dir. Bu, ana terimden büyüktür. Eksik olan $\frac 1L$ çarpanını asallar verir.
3. Aynı ana terimi ve aynı hatayı. Şimdi $d \mid p + 1$, $d$ modülündeki $-1$ sınıfıdır ve o da $d$ ile aralarında asaldır.
:::

::: answer chk:anbv-level
1. $\varepsilon > 0$ ve $\varepsilon_1 = \varepsilon + \theta - \theta'$ olsun. O zaman $x^{\theta' - \varepsilon} = x^{\theta - \varepsilon_1}$'dir ve $\theta'$ ile $\varepsilon$ için iddia, $\theta$ ile $\varepsilon_1$ için iddianın kendisidir.
2. O, karelerin bütün sınıflar üzerinden ortalamasını sınırlar. Her $q$'nun en kötü sınıfının hatası büyük olabilir ve bu ortalamayı az değiştirebilir.
3. $x^{0.99}$ için en büyük hataların toplamı her $A$ için $O_A(x (\log x)^{-A})$ olmalıdır. $x (\log x)^{-10}$ için bu yanlıştır.
:::

::: answer chk:anbv-computing
1. $78\,498 \cdot 1000$, yani yaklaşık 78 milyon.
2. Onları, $q$ ile aralarında asal olmayan $p \bmod q$ sınıfında sayar. 3. adım bu sayaca bakmaz.
:::

## Alıştırmalar

::: solution exr:anbv-trivial
1. Bu, @cor:anbv-weighted ispatındaki $E^*(x, q) \le C_1 \frac{x \log x}{q}$ aşikâr sınırıdır. $\frac1q$'nun $q \le Q$ üzerinden toplamı $O(\log x)$'tir.
2. $y \le x$ için, $\frac xq \ge \sqrt x$ olduğundan, $\pi(y; q, a) \le \pi(x; q, a) = O\big( \frac{x}{\varphi(q) \log x} \big)$'tir. $j \ge 2$ olan $p^j$ asal kuvvetleri $\psi$'ye $O(\sqrt x)$ ekler. Demek ki $\psi(y; q, a) = O\big( \frac{x}{\varphi(q)} + \sqrt x \big)$'tir ve $E^*(x, q)$'nun sınırı da aynıdır. $q \le Q \le \sqrt x$ üzerinden toplar, @lem:anbv-phi-sum lemmasını kullanır ve $O(x \log x)$ elde ederiz. Teorem $(\log x)^{A + 1}$ kuvvetini ve bir sabiti kazandırmalıdır.
:::

::: solution exr:anbv-from-grh
@eq:anbv-under-grh gereğince toplam, mutlak bir sabitle, $O(Q \sqrt x \log^2 x)$'tir. $Q \le \sqrt x \, (\log x)^{-A - 2}$ için bu $O(x (\log x)^{-A})$'dır.
:::

::: solution exr:anbv-totient-sum
Her $q \le Q$, $p \le Q$ asallarının kuvvetlerinin bir çarpımıdır ve $\frac1\varphi$ çarpımsaldır. Buradan şu bulunur:
$$ \sum_{q \le Q} \frac{1}{\varphi(q)} \le \prod_{p \le Q} \Big( 1 + \sum_{j \ge 1} \frac{1}{p^{j - 1}(p - 1)} \Big) \le \exp\Big( \sum_{p \le Q} \frac{p}{(p - 1)^2} \Big) . $$
$\frac{p}{(p - 1)^2} = \frac1p + O(p^{-2})$ olduğundan üs, @thm:ands-mertens gereğince $\log\log Q + O(1)$'dir.
:::

::: solution exr:anbv-zeta-product
$p^2 - p + 1 = \frac{p^3 + 1}{p + 1} = \frac{p^6 - 1}{(p^3 - 1)(p + 1)}$'dir. Buradan şu bulunur:
$$ 1 + \frac{1}{p(p - 1)} = \frac{p^6 - 1}{p (p^3 - 1)(p^2 - 1)} = \frac{1 - p^{-6}}{(1 - p^{-2})(1 - p^{-3})} . $$
Üç çarpanın bütün $p$'ler üzerinden çarpımları mutlak yakınsar ve $\frac{1}{\zeta(6)}$, $\zeta(2)$ ve $\zeta(3)$'tür. $p \le 7$ üzerinden çarpım $\frac32 \cdot \frac76 \cdot \frac{21}{20} \cdot \frac{43}{42} = 1.88125$'tir.
:::

::: solution exr:anbv-theta-cost
1. Fark, sınıftaki $j \ge 2$ olan $p^j \le y$'ler üzerinden $\log p$'nin toplamıdır. En çok $\sqrt x$ tane $p \le \sqrt x$ asalı vardır ve her biri en çok $\log x$ verir. Chebyshev'in $\pi(\sqrt x) = O\big( \frac{\sqrt x}{\log x} \big)$ sınırı logaritmayı kazandırır.
2. Her tek sayının karesi 8 modülünde 1'dir ve ana kısmı kareler verir. $x = 10^6$ için fark, $q = 1$ için 1102.4, $q = 8$ ve $a = 1$ için 1010.3'tür. 3 sınıfında yalnızca $j \ge 3$ olmak üzere üssü tek sayı olan kuvvetler ortaya çıkar. Bunlar yaklaşık $\frac14 x^{1/3} = 25$ verir. Gerçek değer 29.7'dir.
:::

::: solution exr:anbv-abel
$c_q = \frac{q}{\varphi(q)} f(q)$ koyun ve $\frac1t$ çarpanıyla kısmi toplama kullanın:
$$ \sum_{R < q \le Q} \frac{f(q)}{\varphi(q)} = \sum_{R < q \le Q} \frac{c_q}{q} = \frac{F(Q)}{Q} - \frac{F(R)}{R} + \int_R^Q \frac{F(t)}{t^2} \, dt . $$
$f(q) = \sum^*_{\chi} \max_y |\psi(y, \chi)|$ için teorem, $L = \log x$ ile, $F(t) \le C_2 (x + x^{5/6} t + x^{1/2} t^2) L^4$ verir. Negatif terimi bırakırız. $x$'li terimler $\frac xQ + x \big( \frac1R - \frac1Q \big) = \frac xR$, sonrakiler $x^{5/6} \big( 1 + \log \frac QR \big)$, sonuncular ise en çok $2 x^{1/2} Q$ verir. $R = R_1$ ve $C(1 + L)$ çarpanıyla bu, @eq:anbv-large-conductors sınırıdır.
:::

::: solution exr:anbv-sieve-weight
1. Her $p \mid q$ asalı yalnızca $d$'yi, yalnızca $d'$'yü ya da ikisini de böler. Demek ki $3^{\omega(q)}$ ikili vardır.
2. $L = \log x$ ile @cor:anbv-weighted ispatını izleriz. Ağırlığın karesiyle toplam $\sum \frac{\mu(q)^2 9^{\omega(q)}}{q} \le \prod_{p \le Q} \big( 1 + \frac9p \big) = O(L^9)$'dur. Cauchy eşitsizliği gereğince, $Q \le \sqrt x \, L^{-A_1 - 5}$ ise toplam $O_A\big( (x L^{10})^{1/2} (x L^{-A_1})^{1/2} \big)$'dir. $A_1 = 2A + 10$ gerekir ve o zaman $A_1 + 5 = 2A + 15$'tir.
:::

::: solution exr:anbv-squarefree-shift
$\mu(m)^2 = \sum_{d^2 \mid m} \mu(d)$ eşitliğinden, bu sayı $\sum_{d < \sqrt x} \mu(d) \, \pi(x; d^2, 1)$'dir. Modüller karelerdir. $L = \log x$, $B = A + 5$ ve $D = x^{1/4} L^{-B/2}$ olsun. $d \le D$ için $d^2 \le \sqrt x \, L^{-B}$ modülleri farklı sayılardır, dolayısıyla @cor:anbv-pi-form bunların hatalarının toplamını $O_A(x L^{-A})$ ile sınırlar. $d > D$ için $\pi(x; d^2, 1) \le \frac{x}{d^2}$ eşitsizliğini kullanırız ve bu $d$'ler $O\big( \frac xD \big) = O(x^{3/4} L^{B/2})$ verir. $\varphi(d^2) = d \, \varphi(d)$ olmak üzere ana terimler $\operatorname{li}(x) \sum_{d \le D} \frac{\mu(d)}{\varphi(d^2)}$'dir. Bu serinin kuyruğu $O(D^{-1/2})$'dir ve tam toplamı $\prod_p \big( 1 - \frac{1}{p(p - 1)} \big) = 0.373956$'dır.

$x = 10^6$ için bu sayı 29 397, ana terim 29 402.8'dir.
:::

::: solution exr:anbv-omega-shift
$L = \log x$ olsun. $p - 1 < x$ sayısının $x^{1/3}$'ten büyük en çok iki asal çarpanı vardır. Demek ki toplam, $\ell$ asalları üzerinden $\sum_{\ell \le x^{1/3}} \pi(x; \ell, 1) + O(\pi(x))$'tir. Büyük $x$ için $x^{1/3} \le \sqrt x \, L^{-6}$'dır ve $A = 1$ ile alınan @cor:anbv-pi-form, $\operatorname{li}(x) \sum_{\ell \le x^{1/3}} \frac{1}{\ell - 1} + O\big( \frac xL \big)$ verir. Mertens gereğince son toplam $\log\log x + O(1)$'dir. Son olarak $\operatorname{li}(x) = \pi(x) + O(x L^{-2})$'dir. $x = 10^6$ için $\omega(p - 1)$'in ortalaması 3.518 ve $\log\log x = 2.626$'dır.
:::

::: solution exr:anbv-phi-shift
@exr:ansg-totient-mean alıştırmasındaki gibi toplam $\sum_{d < x} \frac{\mu(d)}{d} \pi(x; d, 1)$'dir. $L = \log x$ ve $D = \sqrt x \, L^{-A - 5}$ olsun. $d \le D$ için hataların toplamı @cor:anbv-pi-form gereğince $O_A(x L^{-A})$'dır. $d > D$ için terimler en çok $\frac{x}{d^2}$'dir ve toplamları $O\big( \frac xD \big) = O(\sqrt x \, L^{A + 5})$'tir. Ana terimler $\operatorname{li}(x) \sum_{d \le D} \frac{\mu(d)}{d \, \varphi(d)}$'dir ve serinin kuyruğu $O(D^{-1/2})$'dir. $x = 10^6$ için toplam 29 360.9, ana terim 29 402.8'dir.
:::

::: solution exr:anbv-almost-all
$L = \log x$ olsun. @thm:anbv-bombieri-vinogradov teoremini $A$ yerine $2A$ ile kullanırız, dolayısıyla $B = 2A + 5$'tir. $Q_1 = 2^{-j} Q$ ve $j \ge 1$ olmak üzere $Q_1 < q \le 2Q_1$ olsun. Bir $q$ istisnası için $E^*(x, q) > \frac{x}{\varphi(q) L^A} \ge \frac{x}{2 Q_1 L^A}$'dır. Bütün $E^*(x, q)$'ların toplamı $O_A(x L^{-2A})$'dır. Demek ki blokta $O_A(Q_1 L^{-A})$ istisna vardır ve bloklar üzerinden toplam $O_A(Q L^{-A})$'dır.
:::

::: solution exr:anbv-fixed-class
Hiçbir adım kolaylaşmaz. Sınıf yalnızca @eq:anbv-class-formula içinde, $\overline{\chi(a)}$ çarpanlarıyla girer. Bir sonraki satır bunların yerine 1 olan mutlak değerlerini koyar ve oradan sonra sınır her $a$ için aynıdır. Tek bir sınıf için, $\psi(y, \chi)$ sayılarının birbirini götürmesini kullanmak gerekirdi. Bu ispat onu atar.
:::

::: solution exr:anbv-least-prime
$Q_1$ büyük, $x = Q_1^2 (\log Q_1)^{19}$ ve $L = \log x$ olsun. O zaman $L \le 3 \log Q_1$ ve $\frac{x}{L^{18}} \ge 3^{-18} Q_1^2 \log Q_1 \ge 4 Q_1^2$'dir. Demek ki $2Q_1 \le \sqrt x \, L^{-9}$'dur ve $A = 2$ ile @exr:anbv-almost-all, $q \le 2Q_1$'lere uygulanır. En çok $O(Q_1 L^{-2})$ istisna dışında, $q$ ile aralarında asal bütün $a$'lar için $\theta(x; q, a) \ge \frac{x}{\varphi(q)} \big( 1 - \frac{1}{L^2} \big) - O(\sqrt x)$'tir. $\frac{x}{\varphi(q)} \ge \sqrt x \, L^9$ olduğundan son terim, birincinin yarısından küçüktür. Demek ki $a$ sınıfı bir $p \le x$ asalı içerir. $q > Q_1$ için bu en çok $q^2 (\log q)^{19}$'dur.

Şimdi $j \ge 1$ ve $Q_1 > \sqrt Q$ olmak üzere $Q_1 = 2^{-j} Q$ alın. Orada $L \ge \log Q$'dur ve istisnaların toplamı $O\big( \frac{Q}{\log^2 Q} \big)$'dur. $q \le 2 \sqrt Q$'ların hepsi istisna olabilir.
:::

::: solution exr:anbv-prime-plus-product
$R(n) = \sum_{p < n} \tau(n - p)$'dir. $L = \log n$ ve $D_0 = \sqrt n \, L^{-6}$ olsun. Aşağıdaki $c_1$ sabiti mutlaktır.

*$n$'yi bölen asallar.* Bunlardan $O(L)$ tane vardır ve $\tau(m) = O(m^{1/4})$'tür. $O(\sqrt n)$ verirler. $p \nmid n$ için $n - p$'nin her $d$ böleni $n$ ile aralarında asaldır, çünkü ortak bir asal $p$'yi bölerdi.

*Simetri.* @eq:anbv-symmetry içindeki gibi, $d^2 < n - p$ olan $d$'leri iki kez sayarız:
$$ R(n) = 2 \sum_{\substack{d < \sqrt n \\ \gcd(d, n) = 1}} \pi(n - d^2; d, n) + O(\sqrt n) . $$
Burada $n - d^2$ uzunluğu $d$'ye bağlıdır. Bu yüzden $d \le D_0$ için $y$ üzerinden maksimumlu @cor:anbv-pi-form gerekir. Hataların toplamı $O\big( \frac nL \big)$'dir. $\operatorname{li}(n - d^2)$ yerine $\operatorname{li}(n)$ koyarız. Bunun maliyeti $O\big( \sum_{d \le D_0} \frac{d^2}{\varphi(d)} \big) = O(D_0^2)$'dir. $D_0 < d < \sqrt n$ boşluğu, @eq:anbv-gap içindeki gibi, $O\big( \frac{n \log L}{L} \big)$ verir.

*$d$ üzerinden toplam.* Geriye, $\gcd(d, n) = 1$ olan $d \le D_0$ üzerinden $G = \sum \frac{1}{\varphi(d)}$ toplamını bulmak kalır. $\gcd(d, n) = 1$ için $f(d) = \frac{d}{\varphi(d)}$, diğer durumlarda $f(d) = 0$ olan fonksiyon çarpımsaldır ve $f(p^j) = f(p)$'dir. Demek ki $f = \mathbf 1 * g$'dir; burada $g$, karesiz olmayan sayılarda 0'dır, $p \nmid n$ için $g(p) = \frac{1}{p - 1}$ ve $p \mid n$ için $g(p) = -1$'dir. O zaman şu bulunur:
$$ G = \sum_{d \le D_0} \frac{f(d)}{d} = \sum_{e \le D_0} \frac{g(e)}{e} \Big( \log \frac{D_0}{e} + O(1) \Big) = C(n) \log D_0 + O\Big( \sum_{e = 1}^\infty \frac{|g(e)|}{e} (1 + \log e) \Big) . $$
Burada $\sum \frac{g(e)}{e} = C(n)$ Euler çarpımıdır ve onun $D_0$'dan sonraki kuyruğu çarpı $\log D_0$, hata teriminin bir parçasıdır.

*Hata.* $W = \sum \frac{|g(e)|}{e} \le C \prod_{p \mid n} \big( 1 + \frac1p \big) \le C \frac{n}{\varphi(n)} = O(\log\log n)$ olsun; bu sınır, Kısım 1.8'deki, $\varphi(n)$ için olan alt sınırdan gelir. Karesiz $e$ için $\log e = \sum_{p \mid e} \log p$ yazarız. Buradan şu bulunur:
$$ \sum_e \frac{|g(e)|}{e} \log e \le W \sum_p \frac{|g(p)| \log p}{p} \le W \Big( c_1 + \sum_{p \mid n} \frac{\log p}{p} \Big) . $$
Son toplamda $p \le L$ asalları en çok $\log L + O(1)$ verir. $n$'yi bölen en çok $\frac{L}{\log L}$ tane $p > L$ asalı vardır ve her biri en çok $\frac{\log L}{L}$ verir. Demek ki hata $O((\log\log n)^2)$'dir.

*Hepsi birlikte.* $R(n) = 2 \big( \frac nL + O\big( \frac{n}{L^2} \big) \big) \big( C(n) (\frac L2 - 6 \log L) + O(\log^2 L) \big) + O\big( \frac{n \log L}{L} \big)$. $C(n) \le C$ olduğundan bu, iddiadır. Yakınsama yavaştır: $n = 999\,983$ asalı için $\frac{R(n)}{n}$ oranı 1.958 ve $C(n) = 1.944$'tür, ama $n = 10^6$ için bunlar 0.604 ve 0.494'tür.
:::

::: solution exr:anbv-bdh-asymptotic
$L = \log x$ olsun.

1. Kare $\psi(x; q, a)^2 - \frac{2x}{\varphi(q)} \psi(x; q, a) + \frac{x^2}{\varphi(q)^2}$'dir. @lem:anbv-small-conductors gereğince $\psi(x) = x + O\big( \frac xL \big)$'dir. $\psi(x; q, a)$'nın sınıflar üzerinden toplamı $\psi(x) + O(L^2)$'dir. Demek ki son iki terim $-\frac{x^2}{\varphi(q)} \big( 1 + O\big( \frac1L \big) \big)$ verir. @lem:anbv-phi-sum gereğince bunların $q \le x$ üzerinden toplamı $-Cx^2 L + O(x^2)$'dir. Birinci terim, $m \equiv n$ olan ikililer üzerinden toplamdır.

2. $m = n = p^j$ için, $p$ ile aralarında asal $x - \frac xp + O(1)$ tane $q \le x$ sayısı vardır. $\psi(x) = x + O\big( \frac xL \big)$ ve kısmi toplamadan $\sum_{n \le x} \Lambda(n)^2 = xL + O(x)$ elde ederiz. @thm:ands-mertens gereğince $\frac xp$'li kısım en çok $x \sum_{p^j \le x} \frac{\log^2 p}{p} = O(xL^2)$'dir.

3. $m < n$ için $q$'ler, $n - m$'nin bölenleridir ve hepsi için $q \le x$ geçerlidir. $\gcd(q, mn) > 1$ ise bir asal $q$, $m$ ve $n$'yi böler, dolayısıyla $m$ ve $n$ aynı $p \le \sqrt x$ asalının kuvvetleridir. Böyle $O(\sqrt x \, L^2)$ ikili vardır ve her birinin ağırlığı $O(L^2 x^{1/8})$'dir. Bunlar olmadan $\tau(n - m)$ elde ederiz ve bunlarla birlikte değişiklik $O(x)$'tir.

4. @eq:anbv-symmetry içindeki gibi $\tau(n - m)$, $q^2 < n - m$ olan $q \mid n - m$'lerin sayısının iki katıdır; bir kare için buna 1 eklenir. Kareler en çok $\sum_m \Lambda(m) \sqrt x \, L = O(x^{3/2} L)$ verir. Demek ki 3. adımdaki toplam şudur:
$$ 4 \sum_{m \le x} \Lambda(m) \sum_{q^2 < x - m} \big( \psi(x; q, m) - \psi(m + q^2; q, m) \big) + O(x^2) . $$
3\. adıma göre $\gcd(q, m) = 1$ isteyebiliriz. $Q_0 = \sqrt x \, L^{-6}$ olsun.

 *$q \le Q_0$ modülleri.* Parantez, en çok $2E^*(x, q)$ hatayla $\frac{x - m - q^2}{\varphi(q)}$'dur. $A = 1$ ile alınan @thm:anbv-bombieri-vinogradov gereğince bu hataların toplamı, bütün $m$'ler için aynı sabitle, $O\big( \frac xL \big)$'dir. $m$ üzerinden toplam $O\big( \frac{x^2}{L} \big)$ verir.

 *$Q_0 < q < \sqrt x$ modülleri.* @thm:anls-brun-titchmarsh gereğince parantez $O\big( \frac{x}{\varphi(q)} + \sqrt x \big)$'tir. @eq:anbv-gap gereğince bu $q$'ler her $m$ için $O(x \log L)$, toplamda $O(x^2 \log L)$ verir.

 *Ana terim.* Bu, $q^2 < x - m$ ve $\gcd(q, m) = 1$ olan $q \le Q_0$ üzerinden $4 \sum_m \Lambda(m) \sum_q \frac{x - m - q^2}{\varphi(q)}$'dur. Üç şeyi atarız. $q^2$'li terimler her $m$ için $O(Q_0^2)$'dir. $m = p^j$ için $p \mid q$ olan $q$'ler en çok $4x \sum_{p^j \le x} \log p \cdot \frac{C(1 + L)}{p - 1} = O(xL^3)$ verir. $q^2 < x - m$ koşulu yalnızca $x - m \le Q_0^2 = x L^{-12}$ için önemlidir ve orada içteki toplam $O(x L^{-11})$'dir. Geriye şu kalır:
$$ 4 \Big( \frac{CL}{2} + O(\log L) \Big) \sum_{m \le x} \Lambda(m) (x - m) = 4 \Big( \frac{CL}{2} + O(\log L) \Big) \Big( \frac{x^2}{2} + O\Big( \frac{x^2}{L} \Big) \Big) = Cx^2 L + O(x^2 \log L) . $$
$m$ üzerinden toplam $\int_0^x \psi(u) \, du$ integralidir.

1\. ve 4. adımdaki $Cx^2 L$ terimleri birbirini götürür ve geriye 2. adımdaki $x^2 L$ kalır.
:::

::: solution exr:anbv-gallagher
1. Açın: $\frac{L'}{L}(1 - 2LG + L^2G^2) = \frac{L'}{L} - 2L'G + L'LG^2$.
2. $\sigma = 1 + \frac{1}{\log x}$ olsun. $\operatorname{Re} s = \sigma$ için, $c(n) = \sum_{d \mid n, \, d \le z} \mu(d)$ olmak üzere, $L(s, \chi) G(s, \chi) = \sum_n c(n) \chi(n) n^{-s}$'dir. Demek ki $c(1) = 1$, $1 < n \le z$ için $c(n) = 0$ ve $|c(n)| \le \tau(n)$'dir. $n > z$'yi, $N = 2^i z$ olmak üzere $N < n \le 2N$ bloklarına ayırırız. @thm:anls-multiplicative ve @eq:anbv-three-bounds gereğince bir bloğun kareler ortalaması en çok şudur:
$$ (N + R^2) \sum_{N < n \le 2N} \frac{\tau(n)^2}{n^{2\sigma}} = O\Big( \Big( 1 + \frac{R^2}{N} \Big) (1 + \log N)^3 N^{-2/\log x} \Big) . $$
Karekökler için üçgen eşitsizliği $\big( 1 + \frac{R}{\sqrt z} \big) \sum_i (1 + \log N)^{3/2} N^{-1/\log x}$ verir. $N = 2^i z$ ile son toplam $O(\log^{5/2} x)$'tir. Karesini alırız.
3. Bu bir okuma ödevidir. Birinci parça, 2. maddeye göre, 1'in sağında küçüktür. Öbür ikisinde paydada $L$ yoktur, dolayısıyla doğru kritik şeridin içine kayabilir ve hiçbir sıfır önemli değildir. Orada $L$, $L'$ ve $G$'nin ortalama değerleri gerekir.
:::

::: solution exr:anbv-compute
$10^7$'ye kadar $664\,579$ asal vardır.

| $Q$ | $q \le Q$ için en büyük hataların toplamı | $\pi(10^7)$ içindeki pay | $x = 10^6$ için pay |
| --- | --- | --- | --- |
| 10 | 2441 | $\%0.4$ | $\%1.1$ |
| 100 | 12 217 | $\%1.8$ | $\%5.9$ |
| 1000 | 73 059 | $\%11.0$ | $\%35.0$ |
| 3162 | 172 293 | $\%25.9$ | |

Aynı $Q$ için pay, yaklaşık $\sqrt{10} = 3.16\dots$ çarpanıyla küçülür ($10^6$ değerinden $10^7$ değerine geçerken). $Q = \sqrt x$'te pay, $10^6$ için $\%35.0$ ve $10^7$ için $\%25.9$'dur. `examples` klasöründeki `go test -v ./T3/average -run TestLevel -args -level 10000000` komutu bu tabloyu yazdırır.
:::

::: solution exr:anbv-lean
Toplamların farkı tek bir toplamdır ve onu sağdaki toplamla terim terim karşılaştırırız. $\gcd(n, q) = 1$ için `h1` adımı $\chi^*(n) = \chi(n)$'dir. Diğer durumda `h0`, $\chi(n) = 0$ olduğunu söyler ve $|\chi^*(n)| \le 1$ yeter.

```lean
import Mathlib
open Finset ArithmeticFunction

theorem change {q : ℕ} [NeZero q] (χ : DirichletCharacter ℂ q) (N : ℕ) :
    ‖∑ n ∈ Icc 1 N, (vonMangoldt n : ℂ) * χ n -
        ∑ n ∈ Icc 1 N, (vonMangoldt n : ℂ) * χ.primitiveCharacter n‖ ≤
      ∑ n ∈ Icc 1 N with ¬ n.Coprime q, vonMangoldt n := by
  rw [← sum_sub_distrib, sum_filter]
  refine (norm_sum_le _ _).trans (sum_le_sum fun n _ => ?_)
  by_cases h : n.Coprime q
  · have h1 : χ.primitiveCharacter n = χ n := by
      simpa using χ.primitiveCharacter_apply_of_isCoprime
        (Nat.isCoprime_iff_coprime.2 h)
    rw [ite_eq_right (not_not.2 h)]
    exact le_of_eq (by rw [h1, sub_self, norm_zero])
  · have h0 : χ n = 0 := χ.map_nonunit fun u => h ((ZMod.isUnit_iff_coprime n q).1 u)
    rw [ite_eq_left h, h0, mul_zero, zero_sub, norm_neg, norm_mul, Complex.norm_real,
      Real.norm_of_nonneg vonMangoldt_nonneg]
    exact mul_le_of_le_one_right vonMangoldt_nonneg (DirichletCharacter.norm_le_one _ _)
```
:::
