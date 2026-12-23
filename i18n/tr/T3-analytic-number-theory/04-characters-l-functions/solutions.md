---
title: "Çözümler"
source: content/T3-analytic-number-theory/04-characters-l-functions/solutions.md
source_hash: "5c1927e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anch-opening
1. $\chi(2) = z$ seçin. O zaman $\chi(1) = \chi(4) = z^2$, $1$ olmalıdır. Demek ki $z = 1$ ya da $z = -1$'dir: $n = 1, 2, 3$'teki değerleri $1, 1, 0$ ve $1, -1, 0$ olan iki fonksiyon vardır.
2. Dört satır için $4$'teki $z^2$ değerlerinin eşlenikleri: $1, -1, 1, -1$.
:::

::: answer chk:anch-characters
1. $\varphi(24) = 8$ karakter vardır. $24$ modülünde tersinir olan her $n$ için $n^2 \equiv 1$'dir, dolayısıyla değerler $0$, $1$ ve $-1$'dir.
2. $\chi(n)^2 = \chi(n^2)$'dir. $n = 2$ için $4$'ün sınıfı $1$ değildir, dolayısıyla toplam $0$'dır. $n = 4$ için $16 \equiv 1$'dir, dolayısıyla toplam $4$'tür.
:::

::: answer chk:anch-primitive-characters
1. $3$ olamaz: $3$ modülünde $7 \equiv 1$'dir, ama $\chi(7) \neq 1$'dir. Kondüktör $5$'tir. $15$ ile aralarında asal olan ve $5$ modülünde $n \equiv 1$ olan $n$ sayıları $1$ ve $11$'dir ve $\chi$ ikisinde de $1$'dir. Kondüktör $1$ değildir, çünkü $\chi \neq \chi_0$'dır.
2. $\bar\chi$ her zaman ilkeldir, çünkü @eq:anch-induced-test testi $\chi$ ve $\bar\chi$ için aynıdır. Ama $\chi^2$ her zaman ilkel değildir, örneğin $5$ modülündeki çarpan Legendre sembolüyse. Onun karesi esas karakterdir.
:::

::: answer chk:anch-real
1. $-20 = (-4) \cdot 5$ öyledir. $5 \equiv 1 \pmod 4$ ile $20 = 4 \cdot 5$ öyle değildir, $-3 \equiv 1 \pmod 4$ ile $-12 = 4 \cdot (-3)$ de öyle değildir.
2. $21 \equiv 5 \pmod 8$ olduğundan $\chi_{21}(2) = -1$'dir. Sonra $\chi_{21}(5) = \big( \frac{21}{5} \big) = \big( \frac15 \big) = 1$'dir. $21 > 0$ olduğundan $\chi_{21}(-1) = 1$'dir.
3. $8$ karakterin hepsi gerçektir. Bunlar $\chi_0$ ile, $D = -3, -4, 8, -8, 12, 24, -24$ için $\chi_D$'den indüklenmiş karakterlerdir.
:::

::: answer chk:anch-gauss-sums
1. Bu, $\chi_{12}$'dir ve $12 > 0$'dır. Demek ki $g(\chi) = \sqrt{12} = 2 \sqrt3$'tür.
2. $\chi(-a) = -\chi(a)$ olduğundan ve kosinüs çift fonksiyon olduğundan $a$ ve $-a$ terimleri birbirini götürür.
:::

::: answer chk:anch-l-functions
1. Toplamdan: $L(0, \chi) = -\frac16 (1 - 5) = \frac23$. @eq:anch-l-induced eşitliğinden: $L(0, \chi_{-3}) (1 - \chi_{-3}(2)) = \frac13 \cdot 2 = \frac23$.
2. Rezidüler bütün $a$'lar için $1$'dir, dolayısıyla $\chi(a)$ ağırlıklı toplamda $\sum_a \chi(a) = 0$ verirler.
:::

::: answer chk:anch-functional
1. $t = 1$'de $\theta(1, \chi) = -\theta(1, \chi)$ elde ederiz, dolayısıyla $\theta(1, \chi) = 0$'dır. $s = \frac12$'de $\xi(\frac12, \chi) = 0$ elde ederiz, dolayısıyla $L(\frac12, \chi) = 0$'dır. @cor:anch-real-root-number gereğince bu durum ortaya çıkmaz.
2. $\xi(1, \chi) = \frac3\pi \Gamma(1) L(1, \chi) = \frac{1}{\sqrt3}$ ve $\xi(0, \chi) = \big( \frac3\pi \big)^{1/2} \sqrt\pi \, L(0, \chi) = \sqrt3 \, L(0, \chi)$'dir. Bunlar eşittir, dolayısıyla $L(0, \chi) = \frac13$'tür.
:::

::: answer chk:anch-zeros
1. $\bar\chi$ de çift ve ilkeldir. Demek ki bunlar $0, -2, -4, \dots$'tür.
2. $L(s, \chi)$ için $1 - \bar\rho = 0.4 + 7i$, $L(s, \bar\chi)$ için $\bar\rho = 0.6 - 7i$ ve $1 - \rho = 0.4 - 7i$.
:::

::: answer chk:anch-computing
1. Örneğin $N = 60$ ve $K = 20$ alın. $\varphi(100) = 40$ sınıf vardır, dolayısıyla yaklaşık $40 \cdot 80 = 3200$ adım gerekir.
2. $L(s, \chi)$'nin sıfırları gerçek eksene göre simetrik değildir. Eksenin altındakiler, $L(s, \bar\chi)$'nin eksenin üstündeki sıfırlarının eşlenikleridir.
:::

## Alıştırmalar

::: solution exr:anch-mod-eight
1. Bütün tersinir elemanlar için $n^2 \equiv 1$'dir, dolayısıyla $\chi(3), \chi(5) = \pm 1$ ve $\chi(7) = \chi(3) \chi(5)$'tir. Bu, dört fonksiyon verir ve @thm:anch-count gereğince dört karakter vardır. $4$ modülünde $n \equiv 1$ olan tersinir elemanlar $1$ ve $5$'tir. Demek ki $\chi$ ancak ve ancak $\chi(5) = 1$ ise $4$'ten indüklenmiştir. $\chi(5) = -1$ olan iki karakter ilkeldir: daha küçük bir modül $4$'ü bölerdi. Bunlar $\chi(3) = -1$ olan $\chi_8$ ve $\chi(3) = 1$ olan $\chi_{-8}$'dir.
2. $\chi$ ancak ve ancak $\chi(9) = 1$ ise $8$'den indüklenmiştir ve $9 \equiv 5^2$'dir. Demek ki $\chi$ ancak ve ancak $\chi(5)^2 \neq 1$, yani $\chi(5) = \pm i$ ise ilkeldir. $\chi(-1) = \pm 1$ ile birlikte dört ilkel karakter vardır.
:::

::: solution exr:anch-values
$\gcd(n, q) = 1$ ise $n^{\varphi(q)} \equiv 1$'dir, dolayısıyla $\chi(n)^{\varphi(q)} = \chi(1) = 1$ olur ve $\chi(n)$'nin mertebesi $\varphi(q)$'yu böler. Öteki değerler $0$'dır. $q = 63 = 9 \cdot 7$ için $\varphi(9)$ ve $\varphi(7)$'nin ikisi de $6$'dır. Demek ki $9$ modülünde ve $7$ modülünde, dolayısıyla $63$ modülünde $n^6 \equiv 1$'dir. Bu, $\chi(n)^6 = 1$ verir. Daha küçük bir $m$ olmaz, çünkü $7$ modülündeki bir karakterin $3$'teki değeri $e(\frac16)$'dır. Demek ki $m = 6$ ve $\varphi(63) = 36$'dır.
:::

::: solution exr:anch-two-m
$\gcd(n, 2m) = 1$ ve $n \equiv 1 \pmod m$ olsun. O zaman $n$ tek sayıdır, dolayısıyla $2$ modülünde ve $m$ modülünde, dolayısıyla $2m$ modülünde $n \equiv 1$'dir. Demek ki $\chi(n) = 1$'dir. @lem:anch-induced gereğince $\chi$, $m$ modülünden indüklenmiştir.
:::

::: solution exr:anch-mean-square
Kareyi açın: $\sum_\chi \sum_{a, b} c_a \bar c_b \, \chi(a) \overline{\chi(b)}$. $\gcd(b, q) > 1$ olan terimler $0$'dır. Öteki $b$'ler için $\chi$ üzerinden toplam, @eq:anch-orthogonality-chi gereğince, $a = b$ ise $\varphi(q)$, değilse $0$'dır. Bu, formülü verir. $1 \le a \le N$ için $c_a = 1$, öteki $a$'lar için $0$ ile sağ taraf, $q$ ile aralarında asal olan $a \le N$'lerin sayısıdır ve bu en çok $N$'dir. Demek ki uzunluğu $N$ olan bir toplamın büyüklüğü ortalamada $\sqrt N$'dir.
:::

::: solution exr:anch-primitive-count
1. Möbius ters çevirmesi $\varphi^*(q) = \sum_{d \mid q} \mu(d) \varphi(\frac qd)$ verir. Aralarında asal çarpanlarla $q = q_1 q_2$ için her $d \mid q$ tek bir yolla $d_1 d_2$'dir ve $\mu$ ile $\varphi$ çarpımsaldır. Demek ki toplam, $q_1$ ve $q_2$ için olan toplamların bir çarpımıdır.
2. $q = p^k$ için yalnızca $d = 1$ ve $d = p$ sayılır. Demek ki $\varphi^*(p) = (p - 1) - 1 = p (1 - \frac2p)$'dir ve $k \ge 2$ için
$$ \varphi^*(p^k) = p^{k - 1}(p - 1) - p^{k - 2}(p - 1) = p^{k - 2} (p - 1)^2 = p^k \Big( 1 - \frac1p \Big)^2 . $$
$q$'daki asal kuvvetleri üzerinden çarpım @eq:anch-primitive-count formülüdür.
:::

::: solution exr:anch-gauss-induced
$\gcd(n, q) = 1$ koşulunu @prop:arf-mobius-sum ile kaldırın:
$$ g(\chi) = \sum_{e \mid q} \mu(e) \chi^*(e) \sum_{m \bmod q/e} \chi^*(m) \, e\Big( \frac{m}{q/e} \Big) . $$
$\gcd(e, f) > 1$ olan bir terim $0$'dır. $\gcd(e, f) = 1$ ise $e \mid r$ ve $\frac qe = f \cdot \frac re$'dir. $j$, $\frac re$ modülünde olmak üzere $m = m_0 + f j$ yazın. $e(\frac{j}{r/e})$'nin $j$ üzerinden toplamı, $e = r$ olmadıkça $0$'dır. $e = r$ için içteki toplam $g(\chi^*)$'dır. $\gcd(r, f) > 1$ ise böyle bir terim yoktur ve $\chi^*(r)$ de $0$'dır.

Demek ki $g(\chi) = 0$ olması ancak ve ancak $r$ karesiz değilken ya da $f$ ile bir ortak çarpanı varken doğrudur. $\chi_0$ için $f = 1$ ve $g(\chi^*) = 1$'dir. Demek ki $\sum_{\gcd(n, q) = 1} e(\frac nq) = \mu(q)$'dur.
:::

::: solution exr:anch-power-solutions
1. $g$ bir ilkel kök ve $\chi(g) = e(\frac{j}{p - 1})$ olsun. O zaman $\chi^k = \chi_0$, $(p - 1) \mid kj$, yani $\frac{p - 1}{d} \mid j$ demektir. Bu, $p - 1$ modülünde $d$ tane $j$ sayısı için geçerlidir.
2. @eq:anch-orthogonality-chi gereğince çözümlerin sayısı şudur:
$$ \sum_{x \bmod p} \frac{1}{p - 1} \sum_\chi \chi(x^k) \overline{\chi(a)} = \sum_\chi \overline{\chi(a)} \cdot \frac{1}{p - 1} \sum_x \chi^k(x) = \sum_{\chi^k = \chi_0} \overline{\chi(a)} . $$
Bu $\chi$'lerin kümesi eşlenik alma altında kapalıdır, dolayısıyla üst çizgi atılabilir. Bu karakterlerden biri için $\psi(a) \neq 1$ ise $\chi$ yerine $\psi\chi$ koymak toplamın $0$ olduğunu gösterir. Aksi hâlde toplam $d$'dir. Demek ki değerler $0$ ve $d$'dir.
3. Burada $d = 4$'tür, dolayısıyla $\frac{12}{4} = 3$ tane $a \not\equiv 0$ sınıfı vardır: bunlar $1$, $2^4 \equiv 3$ ve $4^4 \equiv 3^2 = 9$'dur. $a \equiv 0$ için de $x \equiv 0$ çözümü vardır.
:::

::: solution exr:anch-jacobi-sum
1. İkili toplamı $c = a + b$'ye göre gruplayın:
$$ g(\chi) g(\psi) = \sum_{a, b} \chi(a) \psi(b) \, e\Big( \frac{a + b}{p} \Big) = \sum_{c \bmod p} e\Big( \frac cp \Big) \sum_{a \bmod p} \chi(a) \psi(c - a) . $$
$c \neq 0$ için $a = cn$ alın. İçteki toplam $\chi(c) \psi(c) J(\chi, \psi)$'dir. $c = 0$ için $\psi(-1) \sum_a \chi(a) \psi(a) = 0$'dır. Demek ki $g(\chi) g(\psi) = g(\chi\psi) J(\chi, \psi)$'dir. Üç karakter ilkeldir, dolayısıyla mutlak değer $\frac{\sqrt p \sqrt p}{\sqrt p}$'dir.
2. $4 \mid p - 1$ olduğundan, mertebesi $4$ olan bir $\chi$ karakteri vardır. O zaman $\chi^2 \neq \chi_0$'dır. $\chi$'nin değerleri $0, \pm 1, \pm i$'dir, dolayısıyla $a$ ve $b$ tam sayılarıyla $J(\chi, \chi) = a + bi$'dir. Madde 1 gereğince $a^2 + b^2 = p$'dir.
3. $2$'nin $13$ modülündeki kuvvetleri $1, 2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7$'dir. Terimler $\chi(n(1 - n))$'dir ve $n$ ile $1 - n$ aynı terimi verir.

| $n$ | $2, 12$ | $3, 11$ | $4, 10$ | $5, 9$ | $6, 8$ | $7$ |
|---|---|---|---|---|---|---|
| $13$ modülünde $n(1 - n)$ | $11$ | $7$ | $1$ | $6$ | $9$ | $10$ |
| $\chi(n(1 - n))$ | $-i$ | $-i$ | $1$ | $i$ | $1$ | $-1$ |

Toplam $J(\chi, \chi) = 2(-i - i + 1 + i + 1) - 1 = 3 - 2i$'dir ve $9 + 4 = 13$'tür.
:::

::: solution exr:anch-lower-sum
$f(t) = e(\frac tq)$ ile kısmi toplama $g(\chi) = S(q) f(q) - \int_0^q S(t) f'(t) \, dt$ verir. Burada $S(q) = 0$ ve $f'(t) = \frac{2\pi i}{q} e(\frac tq)$'dur. Demek ki
$$ \sqrt q = |g(\chi)| \le \frac{2\pi}{q} \int_0^q |S(t)| \, dt \le 2\pi \max_t |S(t)| . $$
:::

::: solution exr:anch-l-one-odd
Burada parite $a = 1$'dir, dolayısıyla $\xi(1, \chi) = \frac q\pi L(1, \chi)$ ve $\xi(0, \bar\chi) = \big( \frac q\pi \big)^{1/2} \sqrt\pi \, L(0, \bar\chi) = \sqrt q \, L(0, \bar\chi)$'dir. $s = 1$'de fonksiyonel denklem şunu verir:
$$ L(1, \chi) = \frac{\pi}{q} \cdot \frac{g(\chi)}{i \sqrt q} \cdot \sqrt q \, L(0, \bar\chi) = \frac{\pi \, g(\chi)}{iq} \, L(0, \bar\chi) , \qquad L(0, \bar\chi) = - \frac1q \sum_{a = 1}^q a \bar\chi(a) . $$
$-\frac1i = i$ olduğundan formül budur. $D < 0$ için $g(\chi_D) = i \sqrt{|D|}$'dir, dolayısıyla
$$ L(1, \chi_D) = - \frac{\pi}{|D|^{3/2}} \sum_{a = 1}^{|D|} a \, \chi_D(a) . $$
$D = -7$ için $7$ modülünde kareler $1, 2, 4$'tür. Toplam $(1 + 2 + 4) - (3 + 5 + 6) = -7$'dir. Demek ki $L(1, \chi_{-7}) = \frac{\pi}{\sqrt7} = 1.187410\ldots$
:::

::: solution exr:anch-negative-values
$\chi$'yi $f$ modülündeki $\chi^*$ ilkel karakteri indüklesin. Paritesi aynıdır. @eq:anch-l-induced eşitliğini kullanın.

1. Sonlu çarpımın kutbu yoktur, dolayısıyla $f > 1$ için $L(-n, \chi^*) = 0$ olması yeter. Bu, $n \ge 1$ için @prop:anch-zeros önermesinin 2. maddesidir, $n = 0$ için ise @ex:anch-l-zero örneğidir. $f = 1$ için karakter $\chi_0$'dır; bu, çift karakterdir, dolayısıyla $n$ çift sayıdır. $n \ge 2$ ise $\zeta(-n) = 0$'dır. $n = 0$ ve $q > 1$ ise çarpımın bir $1 - p^{-0} = 0$ çarpanı vardır. Geriye yalnızca, $\zeta(0) = -\frac12$ ile, $q = 1$ kalır.
2. $n \ge 1$ için $-n$ noktası şeridin dışındadır ve $L(s, \chi^*)$'ın bir aşikâr sıfırı değildir, çünkü $n$'nin paritesi yanlıştır. $f = 1$ için @prop:anzf-zeros önermesini kullanın. $1 - \chi^*(p) p^n$ çarpanları $0$ değildir, çünkü $|\chi^*(p) p^n|$ ya $0$ ya da en az $2$'dir.
3. $n = 0$ için, $\chi^*(p) = 1$ ise bir $1 - \chi^*(p)$ çarpanı $0$'dır. $\chi_{-4}(5) = 1$ olduğundan, $20$ modülünde $\chi_{-4}$'ten indüklenmiş karakteri alın.
:::

::: solution exr:anch-pv-even
1. $\chi$ çift karakterdir ve $\chi(0) = 0$'dır, dolayısıyla $S = \frac12 \sum_{|n| \le N} \chi(n)$'dir. @eq:anch-chi-expansion eşitliğini yerleştirin. $e(\frac{an}{q})$'nun $|n| \le N$ üzerinden toplamı $\frac{\sin(\pi a m/q)}{\sin(\pi a/q)}$'dur. $\sin(\pi a m/q)$ sinüslerinin mutlak değeri en çok $1$'dir, dolayısıyla $|S| \le \frac{1}{2\sqrt q} \sum_a \frac{1}{\sin(\pi a/q)}$ olur. @thm:anch-polya-vinogradov ispatının Adım 2'si son toplamı $\frac{2q}{\pi} \log \frac{4q}{\pi}$ ile sınırlar.
2. $x_a = \frac{\pi a}{q}$ ve $\Sigma = \sum_{a = 1}^{q - 1} \frac{1}{\sin x_a}$ olsun. Verilen seri şunu verir:
$$ \sum_{a = 1}^{q - 1} \frac{|\sin m x_a|}{\sin x_a} = \frac2\pi \Sigma - \frac4\pi \sum_{k \ge 1} \frac{C_k}{4k^2 - 1} , \qquad C_k = \sum_{a = 1}^{q - 1} \frac{\cos 2km x_a}{\sin x_a} = \Sigma - 2 \sum_{a = 1}^{q - 1} \frac{\sin^2 km x_a}{\sin x_a} . $$
$-C_k$'yi üstten sınırlıyoruz. $\sin^2 km x_a$ sayısı yalnızca $q$ modülünde $\pm km$'ye bağlıdır, bu yüzden $km$ yerine $0 \le l \le \frac q2$ olan bir $l$ tam sayısı koyun. Verilen ikinci formül ve $\sum_{a = 1}^{q - 1} \sin \frac{(2j - 1) \pi a}{q} = \cot \frac{(2j - 1)\pi}{2q}$ şunu verir:
$$ 2 \sum_{a = 1}^{q - 1} \frac{\sin^2 l x_a}{\sin x_a} = 2 \sum_{j = 1}^l \cot \frac{(2j - 1) \pi}{2q} \le \frac{4q}{\pi} \sum_{j = 1}^l \frac{1}{2j - 1} \le \frac{2q}{\pi} (2 + \log q) . $$
Öte yandan $\frac{1}{\sin x} \ge \frac1x$'tir. Bunu $a$ ve $q - a$ için kullanarak $\Sigma \ge \frac{2q}{\pi} \sum_{1 \le a < q/2} \frac1a \ge \frac{2q}{\pi} \log \frac q2$ elde ederiz. Demek ki $-C_k \le \frac{2q}{\pi}(2 + \log 2) < 2q$ olur. $\sum_{k \ge 1} \frac{1}{4k^2 - 1} = \frac12$ olduğundan
$$ |S| \le \frac{1}{2\sqrt q} \Big( \frac2\pi \Sigma + \frac{4q}{\pi} \Big) \le \frac{2}{\pi^2} \sqrt q \, \log \frac{4q}{\pi} + \frac2\pi \sqrt q . $$
:::

::: solution exr:anch-gauss-squares
1. $g(\chi)^2 = \sum_{a, b} \chi(ab) \, e(\frac{a + b}{p})$'dir. $\chi$ üzerinden toplayın. @eq:anch-orthogonality-chi gereğince, her biri $p - 1$ çarpanıyla, yalnızca $ab \equiv 1$ olan ikililer kalır.
2. İkililer, $7$ modülünde toplamları $2, 6, 6, 1, 1, 5$ olan $(1, 1), (2, 4), (4, 2), (3, 5), (5, 3), (6, 6)$'dır. Demek ki $K(1) = 2 \cos \frac{4\pi}{7} + 4 \cos \frac{2\pi}{7} = -0.4450 + 2.4940 = 2.0489$'dur. Program, altı $g(\chi)^2$ karesinin toplamı için $12.2935 = 6 \cdot 2.0489$ bulur.
3. $c = ab$'ye göre gruplamak $g(\chi)^2 = \sum_c K(c) \chi(c)$ verir. @exr:anch-mean-square gereğince $\sum_c |K(c)|^2 = \frac{1}{p - 1} \sum_\chi |g(\chi)|^4$'tür. $\chi \neq \chi_0$ için $|g(\chi)|^4 = p^2$'dir ve $g(\chi_0) = -1$'dir. Demek ki toplam $\frac{(p - 2)p^2 + 1}{p - 1} = p^2 - p - 1$'dir. Dolayısıyla $|K(c)|^2 < p^2$'dir ve $|K(c)|^2$'nin $p - 1$ sınıf üzerinden ortalaması $p$'den küçüktür. $p = 7$ için toplam $41$'dir.
:::

::: solution exr:anch-hurwitz-functional
1. @eq:anch-hurwitz-em içinde $K = 0$ ve $N = 0$ alın ve $v = u + a$ kullanın. $\sigma > -1$ için
$$ \zeta(s, a) = \frac{a^{1 - s}}{s - 1} + \frac{a^{-s}}{2} + \frac{s \, a^{-s - 1}}{12} - \frac{s(s + 1)}{2} \int_a^\infty \tilde B_2(v - a) \, v^{-s - 2} \, dv . $$
$\tilde B_2$'nin bir periyot üzerinden ortalaması $0$ olduğundan bir kısmi integrasyon, integralin $\sigma > -2$ için, $s$'ye göre yerel düzgün olarak, yakınsadığını gösterir. Demek ki formül $\sigma > -2$ için geçerlidir. $0 < v < a$ için $\tilde B_2(v - a) = (v - a)^2 + (v - a) + \frac16$'dır. $\sigma < -1$ ise iki kısmi integrasyon şunu verir:
$$ - \frac{s(s + 1)}{2} \int_0^a \Big( (v - a)^2 + (v - a) + \frac16 \Big) v^{-s - 2} \, dv = \frac{s \, a^{-s - 1}}{12} + \frac{a^{-s}}{2} + \frac{a^{1 - s}}{s - 1} . $$
Demek ki ilk üç terim, integralin eksik parçasıdır.
2. $[0, T]$ üzerinde $\tilde B_2$'nin serisi düzgün yakınsar ve $v^{-\sigma - 2}$ integrallenebilirdir, dolayısıyla terim terim integral alabiliriz. $\cos(2\pi n(v - a)) v^{-s - 2}$'nin $[T, \infty)$ üzerindeki integrali, bir kısmi integrasyon gereğince, $O_s(\frac{T^{-\sigma - 2}}{n})$'dir. $n^{-2}$ ağırlıklarıyla bu kuyrukların toplamı, $0$'a yakınsayan bir niceliktir. Demek ki $[0, \infty)$ üzerinde terim terim integral alabiliriz. Kosinüsü $\frac12 (e(-na) e^{2\pi inv} + e(na) e^{-2\pi inv})$ diye yazın ve verilen integrali $w = -s - 1$ ile kullanın:
$$ \zeta(s, a) = - \frac{s(s + 1)}{4\pi^2} \Gamma(-s - 1) \sum_{n = 1}^\infty \frac{(2\pi n)^{s + 1}}{n^2} \Big( e(-na) e^{-\pi i (s + 1)/2} + e(na) e^{\pi i (s + 1)/2} \Big) . $$
Burada $s(s + 1) \Gamma(-s - 1) = \Gamma(1 - s)$ ve $-e^{\pm \pi i (s + 1)/2} = e^{\mp \pi i (1 - s)/2}$'dir. Formül budur.
3. $a = \frac rq$ alın, $\chi(r) q^{-s}$ ile çarpın ve $r$ üzerinden toplayın. @eq:anch-l-hurwitz ve @eq:anch-gauss-shift gereğince
$$ L(s, \chi) = \frac{g(\chi)}{q} \Big( \frac{q}{2\pi} \Big)^{1 - s} \Gamma(1 - s) \Big( e^{-\pi i (1 - s)/2} + \chi(-1) e^{\pi i (1 - s)/2} \Big) L(1 - s, \bar\chi) . $$
Parantez, çift $\chi$ için $2 \sin \frac{\pi s}{2}$, tek $\chi$ için $-2i \cos \frac{\pi s}{2}$'dir. @thm:gz-duplication gereğince $\Gamma(1 - s) = \frac{2^{-s}}{\sqrt\pi} \Gamma(\frac{1 - s}{2}) \Gamma(1 - \frac s2)$'dir. @thm:gz-reflection gereğince $\Gamma(1 - \frac s2) \sin \frac{\pi s}{2} = \frac{\pi}{\Gamma(s/2)}$ ve $\Gamma(\frac{1 - s}{2}) \cos \frac{\pi s}{2} = \frac{\pi}{\Gamma(\frac{1 + s}{2})}$'dir. Bunları ve $g(\chi) = i^a \sqrt q \, W(\chi)$'yi yerleştirin. Sonuç, $-2 < \sigma < -1$ için @eq:anch-l-asymmetric eşitliğidir ve @thm:cif-identity bütün $s$'leri verir.
:::

::: solution exr:anch-off-line
1. $c_n$, $\frac12 (1 - i\kappa) \chi(n)$ artı onun eşleniğidir, dolayısıyla $c_n = \operatorname{Re}((1 - i\kappa) \chi(n))$'dir. Bu, $1$'de $1$'dir, $2$'de $\operatorname{Re}(i + \kappa) = \kappa$'dır. $c_n$ tek fonksiyondur. $F(s) = \big( \frac5\pi \big)^{(s + 1)/2} \Gamma(\frac{s + 1}{2}) f(s)$ olsun. O zaman $F(s) = \frac{1 - i\kappa}{2} \xi(s, \chi) + \frac{1 + i\kappa}{2} \xi(s, \bar\chi)$'dir. $\kappa$'nın seçimi gereğince $W(\chi) = \frac{1 + i\kappa}{1 - i\kappa}$'dır, dolayısıyla $(1 - i\kappa) \xi(s, \chi) = (1 + i\kappa) \xi(1 - s, \bar\chi)$ olur. İkinci terim de aynı şekilde davranır. Dolayısıyla $F(s) = F(1 - s)$'dir.
2. Program, $|f'(s_0)| = 1.256$ ile $s_0 = 0.808517 + 85.699348 i$ bulur. $0.7 \le \sigma \le 0.9$, $85.5 \le t \le 85.9$ dikdörtgeni için program $f$'yi sınır boyunca izler ve $f$, $0$'ın çevresinde bir kez dolanır. @thm:argp-argument-principle gereğince içeride tek bir sıfır vardır. Dikdörtgen kritik doğrudan uzaktır ve simetri gereğince $1 - \bar s_0$ başka bir sıfırdır. Bu bir hesaptır, ispat değildir. $N = 60$ ve $K = 20$ için @alg:anch-l-value algoritmasının hata sınırı $10^{-27}$'nin altındadır, ama programın yuvarlama hataları daha büyüktür ve onlar için bir sınırımız yoktur. Aralık aritmetiği bunu bir ispat yapardı. Sınırın komşu iki noktası arasında $f$'nin argümanı $0.1$ dolanımdan az değişir, dolayısıyla yanlış bir sayım beklenmez.
3. $f$'nin Euler çarpımı yoktur. Katsayılar çarpımsal değildir: $c_2 c_3 = -\kappa^2$, ama $c_6 = c_1 = 1$'dir. Titchmarsh bu fonksiyonu kitabının Kısım 10.25'inde betimler [@titchmarsh1986]. Demek ki bir fonksiyonel denklem ve gerçek katsayılar sıfırları kritik doğru üzerinde tutmaz ve $L(s, \chi)$ için bir Riemann hipotezinin ispatı Euler çarpımını bir biçimde kullanmak zorundadır.
:::

::: solution exr:anch-schur
1. @eq:anch-pv-first içindeki toplamın $a$ ve $q - a$'daki terimleri eşittir, dolayısıyla, $2$ çarpanıyla, yalnızca $a \le \frac q2$ gerekir. $q$ çift ve $a = \frac q2$ olsun. @prop:anch-primitive-count gereğince $4 \mid q$'dur. Demek ki $\gcd(\frac q2, q) = \frac q2 \ge 2$'dir ve @eq:anch-chi-expansion içindeki $\bar\chi(\frac q2)$ çarpanı $0$'dır.
2. Sinüs $[0, \frac\pi2]$ üzerinde içbükeydir ve bu, $\sin \pi x \ge 2x$ verir. $x = \frac{1}{2a}$'da $\log \frac{1 + x}{1 - x} = 2(x + \frac{x^3}{3} + \cdots)$ serisi ikinci eşitsizliği verir. $A$, $\frac q2$'nin altındaki en büyük tam sayı olsun. O zaman
$$ |S| \le \frac{2}{\sqrt q} \sum_{a = 1}^A \frac{q}{2a} < \sqrt q \sum_{a = 1}^A \log \frac{2a + 1}{2a - 1} = \sqrt q \, \log(2A + 1) \le \sqrt q \, \log q . $$
Bu ispat daha kısadır ve $1$ sabitini hemen verir. Bizim ispatımız sinüsün $0$ yakınındaki büyüklüğünü kullanır; orada $\sin \pi x$ yaklaşık $\pi x$'tir, $2x$ değil. Bu yüzden @eq:anch-pv-sharp içinde daha küçük olan $\frac2\pi$ sabiti vardır.
:::

::: solution exr:anch-compute
$x$'e kadar ve $p - 1 - x$'e kadar olan toplamların mutlak değeri aynıdır, dolayısıyla $x \le \frac p2$ yeter. $9591$ asal yaklaşık $2.3 \cdot 10^8$ toplama gerektirir (programda `LegendreMax`).

| | değer |
|---|---|
| en küçük | $p = 5$'te $0.4472$ |
| ortanca | $0.8047$ |
| en büyük | $p = 88919$'da $2.0322$ |
| $4k + 1$ için ortalama | $0.6818$ |
| $4k + 3$ için ortalama | $1.1499$ |

Oran $\log p$'nin çok altında kalır. İki sınıf parite yüzünden farklıdır. $p = 4k + 1$ için sembol çift fonksiyondur, dolayısıyla $\sum_{n < p/2} \big( \frac np \big) = 0$'dır ve kısmi toplamların yolu ortada $0$'a geri döner. @exr:anch-pv-even de çift karakterler için bir $2$ çarpanı kazanır. $p = 4k + 3$ için sembol tek fonksiyondur ve $[0, \frac p2]$ üzerindeki terimler birbirini götürmez. O zaman toplamlar, $0$ olmayan bir ortalama değerin çevresinde hareket eder.
:::

::: solution exr:anch-lean
Bütün tersinir $b$'ler için $\chi(b) = 1$ ise $\chi$ esas karakterdir. Demek ki $\chi(b) \neq 1$ olan tersinir bir $b$ vardır. $b$ ile çarpma sınıfları permüte eder ve toplam, kendisinin $\chi(b)$ katına eşittir. Mathlib'de sonuç `MulChar.sum_eq_zero_of_ne_one` olarak vardır.

```lean
import Mathlib

theorem sum_character {q : ℕ} [NeZero q] (χ : DirichletCharacter ℂ q) (h : χ ≠ 1) :
    ∑ a : ZMod q, χ a = 0 := by
  obtain ⟨b, hb⟩ : ∃ b : (ZMod q)ˣ, χ b ≠ 1 := by
    by_contra! hall
    exact h (MulChar.ext fun b => by rw [hall b, MulChar.one_apply_coe])
  have key : χ b * ∑ a : ZMod q, χ a = ∑ a : ZMod q, χ a := by
    simp_rw [Finset.mul_sum, ← map_mul]
    exact Fintype.sum_bijective _ (Units.mulLeft_bijective b) _ _ fun _ => rfl
  have : (χ b - 1) * ∑ a : ZMod q, χ a = 0 := by rw [sub_mul, one_mul, key, sub_self]
  exact (mul_eq_zero.mp this).resolve_left (sub_ne_zero.mpr hb)
```
:::
