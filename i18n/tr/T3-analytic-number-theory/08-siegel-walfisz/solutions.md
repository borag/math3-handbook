---
title: "Çözümler"
source: content/T3-analytic-number-theory/08-siegel-walfisz/solutions.md
source_hash: "92b28068"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ansg-opening
1. $\log x = 230.26$'dır, dolayısıyla $\log^2 x = 53019$ ve $e^{\sqrt{\log x}} = e^{15.17} \approx 3.9 \cdot 10^6$'dır. Burada iki fonksiyonun sırası, büyük $x$ için olan sıradır.
2. $q = x$ için her sınıf tam olarak bir $n \le x$ sayısı içerir. Demek ki $\psi(x; q, a) = \Lambda(n)$, sınıfların çoğu için $0$, ötekiler için ise bir logaritmadır. Hepsi için aynı payın yakınında olamaz.
:::

::: answer chk:ansg-exceptional-term
1. $\chi_1(a)$'nın sınıflar üzerinden toplamı $0$'dır, çünkü $\chi_1 \neq \chi_0$'dır. Demek ki kötü terimler birbirini götürür ve ana terimlerin toplamı $x$'tir.
2. $1 - \chi^*(p) p^{-s}$ çarpanlarından gelirler. İspat onları sıfır olarak kullanmaz. $\psi(x, \chi)$'deki payları, @eq:anxf-imprimitive içindeki ek $O(\log q \log x)$ terimindedir.
3. $(1 - \beta_1) \log x = \log 10$ gerekir, dolayısıyla $x = 10^{1/(1 - \beta_1)}$'dir. $\beta_1 = 0.99$ için bu $10^{100}$'dür.
:::

::: answer chk:ansg-siegel
1. O zaman $\chi_1 \chi = \chi_1^2$ esas karakterdir ve $L(s, \chi_1^2)$'nin $1$'de bir kutbu vardır. Çarpımın orada çift katlı bir kutbu vardır ve @lem:ansg-disc uygulanamaz.
2. Hayır. $\chi$'ye bağlı olmayan, sabit tutulan herhangi bir seçim bir sabit verir. En küçük modül yalnızca seçimi belirli kılar.
3. Çarpımın $\chi_1(p) + \chi_2(p) + \chi_1 \chi_2(p)$ katsayısı $-1$ olabilir, dolayısıyla bazı katsayılar için $\ge 0$ geçerli değildir. Üstelik $1$'de kutup yoktur, dolayısıyla $\lambda$ işe karışmaz.
:::

::: answer chk:ansg-ineffective
1. Örneğin “bütün $n \ge n_0$ için $2^n > n^2$”. $n_0 = 5$, $n = 5$'in bir kontrolü ve tümevarımla bulunur. Demek ki sayıyı ispatın kendisi verir.
2. $\varepsilon \ge \frac14$ için. O zaman $\delta \ge \frac{1}{96}$'dır, sıfır $[1 - \delta, 1)$'dedir ve durum 2'nin $q_1$ ve $\beta_1$ sayıları bilinir. Daha küçük $\varepsilon$ için sıfır aralığın dışında olabilir.
3. Hayır. Teorem bir istisnaya izin verir ve $\chi_{-163}$'ün istisna olmadığını söylemez. Ama $L(1, \chi_{-163}) = 0.2461$ değerini doğrudan biliyoruz.
:::

::: answer chk:ansg-zero
1. @eq:ansg-value-from-zero gereğince, $1 - \beta \le \frac{1}{\log q}$ ise $1 - \beta \ge \frac{1}{30 \log^3 q}$'dur. Öteki sıfırlar için $1 - \beta$ daha da büyüktür.
2. Adım için $L(1 - \eta, \chi) > 0$ gerekir. $L(1, \chi) > 0$ olduğunu biliyoruz ve arada sıfır yoksa işaret aynı kalır. Arada bir sıfır varsa $L(1 - \eta, \chi)$ negatif olabilir ve o zaman $\zeta(1 - \eta)$ ile çarpım pozitiftir.
:::

::: answer chk:ansg-siegel-walfisz
1. $\psi(x) = x + O(x e^{-\kappa \sqrt{\log x}})$, yani hata terimiyle birlikte asal sayı teoremidir. $1$ modülüne göre istisnai sıfır yoktur, dolayısıyla $q = 1$ için sabit hesaplanabilir.
2. $q = (\log x)^3$ için etkin sınır yalnızca $(1 - \beta_1) \log x \ge \frac{c_1 (\log x)^{-1/2}}{27 (\log \log x)^3}$ verir. Bu $0$'a yakınsar, dolayısıyla $x^{\beta_1 - 1}$ küçük olmayabilir.
3. Hatanın paya oranı en çok bir sabit çarpı $(\log x)^A e^{-\kappa \sqrt{\log x}}$'tir ve bu $0$'a yakınsar.
:::

::: answer chk:ansg-class-number
1. $a \le \sqrt 5$'ten $a \le 2$ elde ederiz ve $b$ tek sayıdır. Demek ki $b = \pm 1$ ve $ac = 4$'tür. Formlar $(1, 1, 4)$ ve $(2, 1, 2)$'dir. $(2, -1, 2)$ üçlüsü indirgenmiş değildir, çünkü $a = c$ ve $b < 0$'dır. Demek ki $h(-15) = 2$'dir.
2. $1 \ge \frac{1}{10} |D|^{1/4}$'ten $|D| \le 10^4$ elde ederiz.
3. $\lfloor 2 \sqrt p \rfloor \le 2 \sqrt p < p + 1$'dir, çünkü $(\sqrt p - 1)^2 > 0$'dır. Demek ki her çarpan pozitiftir.
:::

::: answer chk:ansg-applications
1. $30$'un altındaki asallar $28$, $27$, $25$, $23$, $19$, $17$, $13$, $11$, $7$, $1$ verir. İlk üçünün bir kare çarpanı vardır. Demek ki $7$ yol vardır: $30 = 7 + 23 = 11 + 19 = 13 + 17 = 17 + 13 = 19 + 11 = 23 + 7 = 29 + 1$. Ana terim $0.944731 \cdot 11.98 = 11.3$'tür. Bu kadar küçük bir $n$ için iki sayı henüz yakın değildir.
2. Teorem için, $\log n$'nin sabit tutulan bir kuvvetini aşmayan bir $d^2$ modülü gerekir. $\sqrt n$'ye yakın $d$ için modül hemen hemen $n$'dir.
3. $\varepsilon > \frac12$ için $A = \frac1\varepsilon$ üssü $2$'den küçüktür. Kısım 8.6'da bu aralık için, $x \exp(-(\log x)^\delta)$ gibi bir hatayla etkin bir teorem vardır. Büyük $x$ için bu yine $\frac xq$'dan küçüktür.
:::

::: answer chk:ansg-computing
1. $a = 1$ için üçlüler $n = 4, 8, 3, 7$ ile $(1, 0, 1)$, $(1, 0, 2)$, $(1, 1, 1)$ ve $(1, 1, 2)$'dir. $a = 2$ için $n \ge 12$'dir. Demek ki $h(-3) = h(-4) = h(-7) = h(-8) = 1$'dir.
2. $b \le a \le c$ için $n = 4ac - b^2 \ge 4a^2 - a^2 = 3a^2$'dir.
3. $\frac{\sqrt{991027}}{\pi} = 316.9$'dur, dolayısıyla yaklaşık $317$.
:::

## Alıştırmalar

::: solution exr:ansg-range
$\log^2 x = 530.19$'dur, dolayısıyla en büyük modül $q = 530$'dur. $1000$ modülü için $\log x \ge \sqrt{1000} = 31.62$ gerekir, dolayısıyla $x \ge 5.42 \cdot 10^{13}$'tür.
:::

::: solution exr:ansg-upper-l-one
İlk $q$ terim en çok $\sum_{n \le q} \frac1n \le \log q + 1$ ekler. $s = 1$ ve $x = q$ ile @eq:anch-l-tail gereğince geri kalanı en çok $q \cdot \frac1q = 1$'dir.
:::

::: solution exr:ansg-small-class-numbers
@eq:ansg-class-formula gereğince $h(D) = \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$'dir. Bu $0.84217 \cdot 1.187410 = 1.0000$, $1.23281 \cdot 1.622311 = 2.0000$ ve $1.52656 \cdot 1.965202 = 3.0000$ verir. Demek ki sınıf sayıları $1$, $2$ ve $3$'tür.
:::

::: solution exr:ansg-two-cases
*Durum 1:* $a$ rasyoneldir. O zaman $u = v = \sqrt 2$ böyle bir çifttir. *Durum 2:* $a$ irrasyoneldir. O zaman $u = a$ ve $v = \sqrt 2$ böyle bir çifttir, çünkü $a^{\sqrt 2} = \sqrt 2^{\, 2} = 2$'dir.

İspat hangi durumun doğru olduğunu söylemez. Demek ki iki aday verir ve hiçbir çift vermez. Bu, Siegel teoremindekiyle aynı durumdur. (Burada, çok daha zor bir teoremle, $a$'nın irrasyonel olduğu bugün bilinmektedir.)
:::

::: solution exr:ansg-local-factors
$u = p^{-s}$, $e_1 = \chi_1(p)$ ve $e_2 = \chi_2(p)$ olsun. $F$'nin Euler çarpımında $p$'nin çarpanı şudur:
$$ \sum_{k \ge 0} b(p^k) u^k = \frac{1}{(1 - u)(1 - e_1 u)(1 - e_2 u)(1 - e_1 e_2 u)} . $$

- $e_1 = e_2 = 1$ için $(1 - u)^{-4}$'tür ve $b(p^k) = \binom{k + 3}{3}$'tür.
- $e_1, e_2 \in \{1, -1\}$ sayılarından en az biri $1$ değilse $1, e_1, e_2, e_1 e_2$ dört sayısından ikisi $1$, ikisi $-1$'dir. Çarpan $(1 - u^2)^{-2}$'dir. Demek ki $k$ çift sayıysa $b(p^k) = \frac k2 + 1$, $k$ tek sayıysa $b(p^k) = 0$'dır.
- Biri $0$, öteki $1$ ise çarpan $(1 - u)^{-2}$'dir ve $b(p^k) = k + 1$'dir.
- Biri $0$, öteki $-1$ ise çarpan $(1 - u^2)^{-1}$'dir. O zaman $b(p^k)$, $k$ çift sayıysa $1$, $k$ tek sayıysa $0$'dır.
- $e_1 = e_2 = 0$ için $(1 - u)^{-1}$'dir ve $b(p^k) = 1$'dir.

Bütün bu sayılar $\ge 0$'dır. Dört Euler çarpımının çarpımı mutlak yakınsar, dolayısıyla $b$ çarpımsaldır ve $b(1) = 1$ ile bütün $n$'ler için $b(n) \ge 0$'dır. $D = -3$ ve $D = -4$ için $5$ asalında $e_1 = -1$ ve $e_2 = 1$'dir, dolayısıyla $b(5) = 0$ ve $b(25) = 2$'dir.
:::

::: solution exr:ansg-way-back
$\eta = \min\big( \frac C2 q^{-\varepsilon}, \frac18 \big)$ olsun. Her gerçek sıfır $\beta \le 1 - C q^{-\varepsilon} < 1 - \eta$'yı sağlar. Demek ki $L(s, \chi)$'nin $1 - \eta \le s \le 1$ için sıfırı yoktur ve $1$'de pozitiftir, dolayısıyla $L(1 - \eta, \chi) > 0$'dır. $\zeta(1 - \eta) < 0$ olduğundan @eq:ansg-two-below eşitsizliğinin sol tarafı $s = 1 - \eta$'da negatiftir. Buradan şu çıkar:
$$ L(1, \chi) \ge \frac \eta2 \, (256 \, q)^{-6 \eta} . $$
$256^{-6\eta} \ge 256^{-3/4} = \frac{1}{64}$'tür. $q^{-\varepsilon} \log q$ fonksiyonu en çok $\frac{1}{e \varepsilon}$'dur, dolayısıyla $6 \eta \log q \le \frac{3C}{e\varepsilon} \le \frac{3}{e \varepsilon}$'dur. Ayrıca $\eta \ge \frac C8 q^{-\varepsilon}$'dur. Hepsi birlikte:
$$ L(1, \chi) \ge \frac{C}{1024} \, e^{-3/(e\varepsilon)} \, q^{-\varepsilon} . $$
$C$ hesaplanabiliyorsa bu sabit de hesaplanabilir.
:::

::: solution exr:ansg-pi-form
$L = \log x$ olsun. $L < 2^{A + 1} + 2$ için iki taraf da $A$'ya bağlı bir sabitle sınırlıdır. Bu yüzden $L \ge 2^{A + 1} + 2$ ve $q \le L^A$ olsun. Kısmi toplama şunu verir:
$$ \pi(x; q, a) = \frac{\theta(x; q, a)}{\log x} + \int_2^x \frac{\theta(t; q, a)}{t \log^2 t} \, dt . $$

*$t$'nin aralığı.* $\sqrt x \le t \le x$ için $\log t \ge \frac L2 \ge 2^A$'dır. Demek ki $q \le L^A \le 2^A (\log t)^A \le (\log t)^{A + 1}$'dir. $A$ yerine $A + 1$ ile $\theta$ formülü $\theta(t; q, a) = \frac{t}{\varphi(q)} + O_A\big( t e^{-\kappa \sqrt{\log t}} \big)$ verir. $\kappa$ sabiti $A$ ve $A + 1$ için aynıdır.

*Küçük $t$.* $2 \le t \le \sqrt x$ için hem $\theta(t; q, a)$ hem de $\frac{t}{\varphi(q)}$, $O(t)$'dir. Demek ki integralin bu kısmı, ikisinden hangisiyle olursa olsun, $O\big( \int_2^{\sqrt x} \frac{dt}{\log^2 t} \big) = O(\sqrt x)$'tir.

*Büyük $t$ için hata.* En çok bir sabit çarpı $\int_{\sqrt x}^x e^{-\kappa \sqrt{\log t}} \, dt$'dir. $\sqrt t \, e^{-\kappa \sqrt{\log t}}$ fonksiyonu orada artandır: logaritması, $v = \log t \ge 1$ ile, $\frac v2 - \kappa \sqrt v$'dir ve $\frac12 - \frac{\kappa}{2 \sqrt v}$ türevi pozitiftir. Buradan şu çıkar:
$$ \int_{\sqrt x}^x e^{-\kappa \sqrt{\log t}} \, dt \le \sqrt x \, e^{-\kappa \sqrt L} \int_0^x \frac{dt}{\sqrt t} = 2 x e^{-\kappa \sqrt L} . $$

*Ana terim.* Geriye $\frac{1}{\varphi(q)} \big( \frac{x}{\log x} + \int_2^x \frac{dt}{\log^2 t} \big)$ kalır. Kısmi integrasyon, parantezin $\operatorname{li}(x) + \frac{2}{\log 2}$ olduğunu gösterir. $O(\sqrt x)$ hatası, bir sabit çarpan farkıyla, $x e^{-\kappa \sqrt L}$'den küçüktür. Bu, formülü ispatlar.
:::

::: solution exr:ansg-mobius
$L = \log x$, $T = e^{\sqrt L}$ ve $q \le L^A$ olsun. $x$'in büyük olduğunu varsayabiliriz; buradaki “büyük” $A$'ya bağlıdır. Öteki $x$'ler için toplam sınırlıdır. O zaman $\log(q(T + 2)) \le A \log L + \sqrt L + \log 2 \le 2 \sqrt L$'dir.

*$\chi \neq \chi_0$ için integral.* $\frac{1}{L(s, \chi)} = \sum \mu(n) \chi(n) n^{-s}$ serisi $\sigma > 1$ için mutlak yakınsar. $b = 1 + \frac1L$ olsun. Katsayıların mutlak değerleri en çok $1$'dir. Demek ki @exr:anxf-perron-mobius alıştırmasındaki hata burada, mutlak bir sabitle, aynıdır:
$$ \sum_{n \le x} \mu(n) \chi(n) = \frac{1}{2\pi i} \int_{b - iT}^{b + iT} \frac{x^s}{s \, L(s, \chi)} \, ds + O\Big( \frac{x L}{T} + 1 \Big) . $$

*Yeni doğru.* $\sigma_1 = 1 - \frac{c}{2 \log(q (T + 2))}$ olsun. $|t| \le T$ ve $\sigma \ge \sigma_1$ için $s$ sayısı @prop:anzr-bounds-l önermesinin bölgesindedir. Bu bölgede $L(s, \chi)$'nin en çok bir sıfırı, bir $\beta_1$ istisnai sıfırı vardır. Böyle bir sıfır varsa $\varepsilon = \frac{1}{4A}$ ile @cor:ansg-zero, $1 - \beta_1 \ge C L^{-1/4}$ verir. Öte yandan $\log(q(T + 2)) \ge \sqrt L$'dir, dolayısıyla $1 - \sigma_1 \le \frac{c}{2 \sqrt L}$'dir. Büyük $x$ için şunu elde ederiz:
$$ \sigma_1 - \beta_1 \ge C L^{-1/4} - \frac{c}{2 \sqrt L} \ge \frac{c}{2 \sqrt L} . $$
Demek ki $\frac{x^s}{s \, L(s, \chi)}$, $\sigma_1 \le \sigma \le b$, $|t| \le T$ için holomorftur. Önermenin iki kısmında da
$$ \frac{1}{L(s, \chi)} = O\Big( \log(q (T + 2)) + \frac{1}{\sigma_1 - \beta_1} \Big) = O(\sqrt L) , $$
olur; burada ikinci kesir yalnızca $\beta_1$ varsa vardır.

*Üç kenar.* Yatay kenarlar $O\big( \frac{x \sqrt L}{T} \big)$ verir. Sol kenarda $\int_{-T}^T \frac{dt}{|\sigma_1 + it|} = O(\sqrt L)$'dir, dolayısıyla bu kenar $O(x^{\sigma_1} L)$ verir. Burada
$$ x^{\sigma_1} = x \exp\Big( - \frac{c L}{2 \log(q (T + 2))} \Big) \le x e^{-\frac c4 \sqrt L} . $$
$\kappa \le \frac c8$ ve $\kappa \le \frac14$ olduğundan bütün $L$ çarpanları üstel fonksiyonun içine girer ve toplam $O_A(x e^{-\kappa \sqrt L})$'dir.

*Esas karakter.* $\sigma > 1$ için
$$ \frac{1}{L(s, \chi_0)} = \frac{1}{\zeta(s)} \prod_{p \mid q} \frac{1}{1 - p^{-s}} = \sum_{m = 1}^\infty \frac{\mu(m)}{m^s} \cdot \sum_{d \in \mathcal{D}} \frac{1}{d^s} , $$
olur; burada $\mathcal{D}$, bütün asal çarpanları $q$'yu bölen $d \ge 1$ sayılarının kümesidir. Buradan şu çıkar:
$$ \sum_{n \le x} \mu(n) \chi_0(n) = \sum_{d \in \mathcal{D}, \, d \le x} M\Big( \frac xd \Big) . $$
$d \le e^{\sqrt L}$ olsun. O zaman $\log \frac xd \ge L - \sqrt L \ge (\sqrt L - 1)^2$'dir ve @thm:anxf-prime-number-error gereğince $M(\frac xd) = O\big( \frac xd e^{-\kappa_0 (\sqrt L - 1)} \big)$'dir. $\frac1d$'nin $\mathcal{D}$ üzerinden toplamı $\prod_{p \mid q} \frac{p}{p - 1}$'dir. $i$. asal çarpan en az $i + 1$'dir, dolayısıyla bu çarpım, $\omega$, $q$'nun asal çarpanlarının sayısı olmak üzere, en çok $1 + \omega$'dır ve $\omega = O(\log 2q)$'dur. Bu $d$'ler $O\big( x \log(2q) e^{-\kappa_0 \sqrt L} \big)$ verir.

$d > e^{\sqrt L}$ için $|M(\frac xd)| \le \frac xd$ ve $\frac1d \le e^{-\frac12 \sqrt L} d^{-1/2}$ eşitsizliklerini kullanırız. $d^{-1/2}$'nin $\mathcal{D}$ üzerinden toplamı $\prod_{p \mid q} (1 - p^{-1/2})^{-1} \le 4^\omega \le q^2$'dir. Demek ki bu $d$'ler en çok $x q^2 e^{-\frac12 \sqrt L}$ verir. $q \le L^A$, $\kappa \le \frac{\kappa_0}{2}$ ve $\kappa \le \frac14$ olduğundan iki kısım da $O_A(x e^{-\kappa \sqrt L})$'dir. $q = 1$ için yalnızca $d = 1$ ortaya çıkar ve toplam $M(x)$'tir.

*Sınıflar.* @eq:anch-orthogonality-chi gereğince $\mu(n)$'nin $a$ sınıfı üzerinden toplamı $\frac{1}{\varphi(q)} \sum_\chi \overline{\chi(a)} \sum_{n \le x} \mu(n) \chi(n)$'dir. Bu, sınırı aynı olan $\varphi(q)$ toplamın bir ortalamasıdır.
:::

::: solution exr:ansg-cubefree
Bir $m$ sayısı ancak ve ancak $\sum_{d^3 \mid m} \mu(d) = 1$ ise küp çarpansızdır, değilse toplam $0$'dır. $R_3(n)$ yolların sayısı olsun. @thm:ansg-prime-squarefree ispatı $d^2$ yerine $d^3$ ile işler. $y = (\log n)^A$ olsun. $d > y$ için $d^3 \mid m$ olan en çok $\frac{n}{d^3}$ tane $m < n$ sayısı vardır; bunlar birlikte $O\big( \frac{n}{y^2} \big)$'dir. $d \le y$ için $d^3$ modülü en çok $(\log n)^{3A}$'dır. $\varphi(d^3) = d^2 \varphi(d)$ olduğundan $\frac{\mu(d)}{\varphi(d^3)}$'ün toplamının kuyruğu $O(\frac1y)$'dir. Demek ki her $A \ge 1$ için şu geçerlidir:
$$ R_3(n) = \operatorname{li}(n) \prod_{p \nmid n} \Big( 1 - \frac{1}{p^2 (p - 1)} \Big) + O_A\Big( \frac{n}{(\log n)^A} \Big) . $$
$n = 10^6$ için çarpım $p \neq 2, 5$'i dolaşır ve $0.939396$'dır. Ana terim $73861.4$'tür ve $73735$ sayımı bundan $\%0.17$ küçüktür. Bütün asallar üzerinden çarpım $0.697501$'dir, dolayısıyla büyük her $n$'nin böyle bir gösterimi vardır.
:::

::: solution exr:ansg-totient-mean
$\varphi(m) = m \prod_{p \mid m} (1 - \frac1p)$'den $\frac{\varphi(m)}{m} = \sum_{d \mid m} \frac{\mu(d)}{d}$ elde ederiz. Buradan şu çıkar:
$$ \sum_{p \le x} \frac{\varphi(p - 1)}{p - 1} = \sum_{d < x} \frac{\mu(d)}{d} \, \pi(x; d, 1) . $$
$L = \log x$ ve $y = L^2$ olsun. $d > y$ için $\pi(x; d, 1) \le \frac xd$'yi kullanırız. Bu $d$'ler en çok $x \sum_{d > y} d^{-2} = O\big( \frac{x}{L^2} \big)$ ekler. $d \le y$ için $A = 2$ ile @thm:ansg-siegel-walfisz, $\pi(x; d, 1) = \frac{\operatorname{li}(x)}{\varphi(d)} + O(x e^{-\kappa \sqrt L})$ verir. Hataların toplamı $O(x \log(2L) e^{-\kappa \sqrt L})$'dir. Ana terimler $\operatorname{li}(x)$ çarpı, $d \le y$ üzerinden $\frac{\mu(d)}{d \varphi(d)}$'nin toplamıdır. Tam toplam $\prod_p \big( 1 - \frac{1}{p(p - 1)} \big)$'dir ve $y$'nin ötesindeki kuyruğu $0$'a yakınsar. $\pi(x) \sim \operatorname{li}(x) \sim \frac xL$'ye böleriz ve iddiayı elde ederiz.

$x = 10^3, 10^4, 10^5, 10^6$ için ortalama değerler $0.38249$, $0.37498$, $0.37436$ ve $0.37403$'tür. Limit $0.373956$'dır.
:::

::: solution exr:ansg-shifted-squarefree
Sayım $\sum_{d \le \sqrt{x + 2}} \mu(d) \, \# \{ p \le x : p \equiv -2 \; (\operatorname{mod} d^2) \}$'dir. $d$ çift sayıysa yalnızca $p = 2$ olanaklıdır ve $p + 2 = 4$ bir terimdir. $d$ tek sayıysa $d^2$ modülündeki $-2$ sınıfı $d^2$ ile aralarında asaldır. $y = (\log x)^{2A}$ ile @thm:ansg-prime-squarefree teoremindeki gibi, $d \le y$ için @thm:ansg-siegel-walfisz kullanılır, $d > y$ için ise $\frac{x + 2}{d^2}$ sınırı yeter. Demek ki her $A \ge 1$ ve $x \ge 3$ için sayım şudur:
$$ \operatorname{li}(x) \prod_{p > 2} \Big( 1 - \frac{1}{p(p - 1)} \Big) + O_A\Big( \frac{x}{(\log x)^A} \Big) . $$
Çarpım $2 \cdot 0.373956 = 0.747912$'dir. $x = 10^6$ için ana terim $58805.7$, sayım ise $58692$'dir.
:::

::: solution exr:ansg-tatuzawa
$C_0 = \frac{\varepsilon^3}{7776}$ ve $\delta = \frac{\varepsilon}{48} \le \frac18$ olsun. $q$ modülüne göre $\chi$'nin sınırı *çiğnediğini* varsayın: $L(1, \chi) < C_0 q^{-\varepsilon}$. $q < 8$ için gerçek ilkel karakterler $D = -3, -4, 5, -7$ olan $\chi_D$'lerdir. $1$'deki değerleri $0.6046$, $0.7854$, $0.4304$ ve $1.1874$'tür ve hepsi $C_0$'dan büyüktür. Demek ki $q \ge 8$'dir.

*Sınırı çiğneyen bir karakterin 1 yakınında bir sıfırı vardır.* $L(s, \chi)$'nin $[1 - \delta, 1)$'de sıfırı olmadığını varsayın. O zaman $s = 1 - \delta$'da @eq:ansg-two-below, Siegel'in ispatının 1. durumundaki gibi şunu verir:
$$ L(1, \chi) \ge \frac \delta2 \, (256 \, q)^{-6\delta} = \frac{\varepsilon}{96} \cdot 256^{-\varepsilon/8} q^{-\varepsilon/8} \ge \frac{\varepsilon}{192} \, q^{-\varepsilon} \ge C_0 q^{-\varepsilon} . $$
Burada $256^{\varepsilon/8} \le 256^{1/8} = 2$'dir. Bu bir çelişkidir. Demek ki sınırı çiğneyen bir karakterin $1 - \delta \le \beta < 1$ olan bir $\beta$ sıfırı vardır.

*Sınırı çiğneyen iki karakter.* Modülleri $q_1 \le q_2$ olan $\chi_1 \neq \chi_2$'nin ikisinin de sınırı çiğnediğini varsayın. $\beta_1 \in [1 - \delta, 1)$, $L(s, \chi_1)$'in bir sıfırı olsun. $s = \beta_1$'de @eq:ansg-four-below gereğince şu geçerlidir:
$$ \lambda = L(1, \chi_1) L(1, \chi_2) L(1, \chi_1 \chi_2) \ge \frac{1 - \beta_1}{2} \big( 256 \, (q_1 q_2)^2 \big)^{-\varepsilon/8} \ge \frac{1 - \beta_1}{4} \, q_2^{-\varepsilon/2} . $$
Üstten iki sınırımız vardır.

- $L(1, \chi_1) \le 3 (1 - \beta_1) \log^2 q_1$. $1 - \beta_1 \le \frac{1}{\log q_1}$ için bu @eq:ansg-value-from-zero eşitsizliğidir. Değilse sağ taraf $3 \log q_1$'den büyüktür ve bu en az $\log q_1 + 2$'dir. O zaman iddiayı @exr:ansg-upper-l-one verir.
- $|L(1, \chi_1 \chi_2)| \le \log(q_1 q_2) + 2 \le 2 \log q_2 + 2 \le 3 \log q_2$, çünkü $\log q_2 \ge \log 8 > 2$'dir.

Böleriz. Bilinmeyen $1 - \beta_1$ çarpanı götürülür ve $q_1 \le q_2$ ile şu elde edilir:
$$ L(1, \chi_2) \ge \frac{q_2^{-\varepsilon/2}}{36 \log^3 q_2} . $$
$y = q_2^{\varepsilon/6}$ ile $\log y \le y$'den $\log^3 q_2 \le \frac{216}{\varepsilon^3} \, q_2^{\varepsilon/2}$ elde ederiz. Demek ki $L(1, \chi_2) \ge \frac{\varepsilon^3}{36 \cdot 216} q_2^{-\varepsilon} = C_0 q_2^{-\varepsilon}$'dir. Bu, $\chi_2$'nin seçimiyle çelişir. Demek ki sınırı çiğneyen en çok bir karakter vardır.
:::

::: solution exr:ansg-grh-class-number
$\chi = \chi_D$ ve $q = |D| \ge 3$ olsun. $\eta = \frac{1}{6 \log(256 q)}$ koyun, dolayısıyla $\eta < \frac18$'dir. Varsayım gereğince $L(s, \chi)$'nin $1 - \eta \le s \le 1$ için sıfırı yoktur, dolayısıyla $L(1 - \eta, \chi) > 0$'dır. $\zeta(1 - \eta) < 0$ olduğundan @eq:ansg-two-below şunu verir:
$$ L(1, \chi) \ge \frac \eta2 \, (256 \, q)^{-6\eta} = \frac{1}{12 e \log(256 q)} . $$
@eq:ansg-class-formula gereğince bütün $D < 0$ için $h(D) \ge \frac{\sqrt{|D|}}{\pi} L(1, \chi_D)$'dir. Buradan şu çıkar:
$$ h(D) \ge \frac{\sqrt{|D|}}{12 \pi e \, \log(256 |D|)} . $$
$|D| \ge 3$ için $\log(256 |D|) \le \big( 1 + \frac{\log 256}{\log 3} \big) \log |D| \le 6.05 \log |D|$ ve $12 \pi e < 102.5$'tir. Demek ki $c = \frac{1}{621}$ olanaklıdır.

İspat yalnızca, $[\frac78, 1)$'de gerçek sıfır olmadığını kullanır. Bu varsayım altında $h(D) = 1$, $\sqrt{|D|} \le 102.5 \log(256 |D|)$ verir ve bu $|D| \ge 5 \cdot 10^6$ için yanlıştır. Demek ki sonlu bir arama, sınıf sayısı $1$ olan bütün $D$'leri bulurdu.
:::

::: solution exr:ansg-heilbronn
$L(s, \chi_1)$'in gerçek kısmı pozitif olan bir sıfırı, $\chi_1$'i indükleyen ilkel karakterin L-fonksiyonunun bir sıfırıdır. Bu yüzden $\chi_1$, $k$ modülüne göre ilkel olsun. $k = 1$ için fonksiyon $\zeta(s)$'dir. Sıfırsız bölgeler gereğince $\sigma_0 = \operatorname{Re} \rho$, $\frac12 < \sigma_0 < 1$'i sağlar. Sabit tutulan bir $H$ ve sonsuz sayıda $D$ için $h(D) \le H$ olduğunu varsayın. Yalnızca bu $D$'leri ele alır, $|D| \to \infty$ yapar ve bir çelişki ararız. Sabitler $\chi_1$'e, $\rho$'ya ve $H$'ye bağlı olabilir. $\chi = \chi_D$ ve $x = |D|$ olsun ve şunu tanımlayalım:
$$ T = \sum_{n = 1}^\infty \chi_1(n) \, r(n) \, n^{-\rho} e^{-n/x} . $$

*Birinci yol: $T \to 0$.* $\sigma > 1$ için $\sum \chi_1(n) r(n) n^{-s} = L(s, \chi_1) L(s, \chi_1 \chi)$'dir. $u > 0$ için $e^{-u}$ fonksiyonu, $\operatorname{Re} w = 2$ doğrusu üzerinde $\frac{1}{2\pi i} \int \Gamma(w) u^{-w} \, dw$'dir: doğruyu sola kaydırmak $\frac{(-u)^m}{m!}$ rezidülerini verir. Buradan şu çıkar:
$$ T = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} L(\rho + w, \chi_1) \, L(\rho + w, \chi_1 \chi) \, \Gamma(w) \, x^w \, dw . $$
@cor:anzf-gamma-size gereğince $\Gamma(w)$ fonksiyonu düşey şeritlerde üstel olarak azalır ve L-fonksiyonları en çok bir kuvvet gibi büyür. Demek ki doğruyu $\operatorname{Re} w = -\sigma_0 > -1$'e kaydırabiliriz. $|D| > k$ için $\chi$ ve $\overline{\chi_1}$ karakterleri farklı ve ilkeldir, dolayısıyla $\chi_1 \chi$ esas karakter değildir. Aradaki kutuplar şunlardır.

- $w = 0$'da $\Gamma(w)$ fonksiyonunun basit bir kutbu vardır, ama $L(\rho, \chi_1) = 0$'dır. Demek ki rezidü yoktur. Varsayım burada kullanılır.
- $k = 1$ ise $L(s, \chi_1) = \zeta(s)$'nin $w = 1 - \rho$'da bir kutbu vardır. Rezidü $L(1, \chi) \Gamma(1 - \rho) x^{1 - \rho}$'dur. $L(1, \chi) = \frac{\pi h(D)}{\sqrt{|D|}}$ olduğundan bu $O(|D|^{\frac12 - \sigma_0})$'dır ve $0$'a yakınsar.

Yeni doğru üzerinde argüman $s = \rho + w = i\tau$'dur. $\eta = \frac{\sigma_0 - 1/2}{4}$ olsun. @prop:anch-convexity ve @thm:anzf-convexity gereğince $L(i\tau, \chi_1)$ en çok bir sabit çarpı $|\tau| + 2$'nin bir kuvvetidir. $\chi_1 \chi$'yi indükleyen ilkel karakterin modülü en çok $k|D|$'dir. Her $p \mid kD$ asalı için, mutlak değeri en çok $2$ olan bir $1 - \psi(p) p^{-i\tau}$ çarpanı daha olabilir. Bu çarpanların çarpımı en çok $kD$'nin bölenlerinin sayısıdır ve bu sayı $O_\eta(|D|^\eta)$'dır. Demek ki $L(i\tau, \chi_1 \chi)$, $O\big( |D|^{\frac12 + 2\eta} \big)$ çarpı $|\tau| + 2$'nin bir kuvvetidir. Bu yüzden yeni doğru üzerindeki integral $O\big( |D|^{\frac12 + 2\eta - \sigma_0} \big)$'dır ve bu $0$'a yakınsar.

*İkinci yol: formlar.* Alıştırmadaki olgu gereğince $T$, bütün $f = (a, b, c)$ indirgenmiş formları ve bütün $(u, v) \neq (0, 0)$'lar üzerinden, $m = f(u, v)$ ile $\chi_1(m) m^{-\rho} e^{-m/x}$'in toplamının yarısıdır. En çok $H$ form vardır ve $a \le \sqrt{|D|/3}$'tür.

*$v \neq 0$ olan terimler.* $Q = \frac{|D| v^2}{4a}$ ile $f(u, v) = a \big( u + \frac{bv}{2a} \big)^2 + Q$'dur. Sabit tutulan $v$ için $u + \frac{bv}{2a}$ sayılarının birbirine uzaklığı $1$'dir. Demek ki $u$ üzerinden toplam en çok şudur:
$$ e^{-Q/x} \Big( 2 Q^{-\sigma_0} + \int_{-\infty}^\infty (a y^2 + Q)^{-\sigma_0} \, dy \Big) = e^{-v^2/(4a)} \, O\big( Q^{-\sigma_0} + a^{-\frac12} Q^{\frac12 - \sigma_0} \big) , $$
ve integral yakınsar, çünkü $2\sigma_0 > 1$'dir. Şimdi $v \ge 1$ üzerinden toplarız. İlk kısım $O\big( (a/|D|)^{\sigma_0} \big) = O(|D|^{-\sigma_0/2})$ verir. İkinci kısım için şu geçerlidir:
$$ \sum_{v \ge 1} v^{1 - 2\sigma_0} e^{-v^2/(4a)} \le \int_0^\infty v^{1 - 2\sigma_0} e^{-v^2/(4a)} \, dv = O(a^{1 - \sigma_0}) . $$
$a^{-\frac12} (|D|/a)^{\frac12 - \sigma_0}$ ile birlikte $a$'nın bütün kuvvetleri birbirini götürür ve $O(|D|^{\frac12 - \sigma_0})$ elde ederiz. Demek ki $v \neq 0$ olan terimler $0$'a yakınsar.

*$v = 0$ olan terimler.* Burada $f(u, 0) = a u^2$'dir ve $u$ ile $-u$ aynısını verir. Demek ki bu terimler, $\chi_1(a) a^{-\rho} \sum_{u \ge 1} \chi_1(u)^2 u^{-2\rho} e^{-a u^2/x}$'in formlar üzerinden toplamıdır. $\frac ax \le \frac{1}{\sqrt{3|D|}}$, $0$'a yakınsadığından ve $\sum u^{-2\sigma_0}$ yakınsadığından iç toplam, formlara göre düzgün olarak, $L(2\rho, \chi_1^2)$'ye yakınsar. Bu sayı $0$ değildir, çünkü $\operatorname{Re} 2\rho > 1$'dir. $T \to 0$ olduğundan şunu göstermiş olduk:
$$ P(D) = \sum_{(a, b, c)} \chi_1(a) \, a^{-\rho} \to 0 , $$
burada her indirgenmiş form için tek bir terim vardır. Şimdi $P(D)$'nin $0$'a yakınsayamayacağını gösteriyoruz.

*$D$'yi bölmeyen asallar.* $p \mid a$ ve $p \nmid D$ olsun. $D = b^2 - 4ac$'den $\chi_D(p) = 1$ elde ederiz. Böyle bir asal ve her $j \ge 1$ için $b^2 \equiv D \pmod{4 p^j}$ denkliğinin bir çözümü vardır: tek sayı olan $p$ için Hensel lemması gereğince, $p = 2$ için ise $D \equiv 1 \pmod 8$ olduğundan. $b$ ile birlikte $b + 2p^j$ de bir çözümdür, dolayısıyla $-p^j < b \le p^j$ alabiliriz. $p^j < \frac12 \sqrt{|D|}$ ise $c = \frac{b^2 + |D|}{4p^j} > p^j$'dir ve $(p^j, b, c)$ indirgenmiştir. Farklı $j$'ler farklı formlar verir, dolayısıyla $j$'nin $H$'den az değeri olanaklıdır. Bu yüzden böyle her $p$ en az $\big( \frac12 \sqrt{|D|} \big)^{1/H}$'dir ve bu sonsuza ıraksar. $a$'nın böyle bir asal çarpanı olan formlar $P(D)$'ye $o(1)$ ekler.

*$D$'yi bölen asallar.* Öteki formlarda $a$'nın bütün asal çarpanları $D$'yi böler. O zaman $a$ karesizdir. Çünkü $p$ tek sayıysa ve $p^2 \mid a$ ise $p \mid b$ ve $p^2 \mid D$'dir ve bu, bir $D$ temel diskriminantı için olanaksızdır. $4 \mid a$ ve $D = 4g$ ise $b$ çift sayıdır ve $g \equiv (\frac b2)^2 \pmod 4$'tür, ama $g \equiv 2$ ya da $3$'tür. Tersine, $a$, $D$'yi bölen farklı asalların bir çarpımı olsun. O zaman $b^2 \equiv D \pmod{4a}$ denkliğinin $2a$ modülünde tam olarak bir çözümü vardır: tek sayı olan $p \mid a$ için $p \mid b$ olduğunu söyler ve $2$ asalı için koşul $b$'yi $2$ modülünde, $a$ çift sayıysa $4$ modülünde belirler. $-a < b \le a$ olan $b$'yi alın. $-b$ de bir çözüm olduğundan $b = 0$ ya da $b = a$'dır. Demek ki böyle her $a$ için tek bir $(a, b, c)$ adayı vardır ve bu aday ancak ve ancak $c \ge a$ ise indirgenmiştir. Bu, $a < \frac12 \sqrt{|D|}$ için doğrudur, çünkü $c \ge \frac{|D|}{4a}$'dır.

*Asalların sayısı.* $\omega$, $D$'yi bölen asalların sayısı ve $D_0$ bunların çarpımı olsun. $|D| > 24$ için bunların en büyüğü $p \ge 5$'tir. $D_0/p$ sayısının $2^{\omega - 1}$ böleni vardır ve bunlar, çarpımı $D_0/p$ olan çiftler oluşturur. Bir çiftin küçük olanı en çok $\sqrt{|D|/5} < \frac12 \sqrt{|D|}$'dir, dolayısıyla indirgenmiş bir form verir. Bu yüzden $2^{\omega - 2} \le H$'dir.

*Son.* İndirgenmiş olmayan adaylar için $a \ge \frac12 \sqrt{|D|}$'dir. Bunların sayısı en çok $2^\omega \le 4H$'dir. Demek ki terimlerini $O(|D|^{-\sigma_0/2})$ hatasıyla ekleyebiliriz ve
$$ P(D) = \prod_{p \mid D} \big( 1 + \chi_1(p) \, p^{-\rho} \big) + o(1) . $$
Her çarpanın mutlak değeri en az $1 - 2^{-1/2}$'dir. Demek ki çarpımın mutlak değeri en az $(1 - 2^{-1/2})^{\omega}$'dır ve $\omega$ sınırlıdır. Bu, $P(D) \to 0$ ile çelişir. Demek ki $h(D) \to \infty$'dur.

@exr:ansg-grh-class-number ile birlikte $h(D) \to \infty$'un iki durumlu bir ispatını elde ederiz: genelleştirilmiş Riemann hipotezi doğrudur ya da yanlıştır. İki durumdan hangisinin geçerli olduğunun bilinmesi gerekmez. İlk ispat buydu ve Siegel teoreminden önce geldi.
:::

::: solution exr:ansg-class-number-sum
$K = \frac{c'}{2}$ olsun. İddiayı $O(X^{5/4} \log X)$ hatasıyla gösteriyoruz. $D$ üzerinden bütün toplamlar temel diskriminantları dolaşır.

*Kısa toplamlar.* @eq:ansg-class-formula gereğince $h(D)$'nin toplamı $\frac1\pi \sum \sqrt{|D|} \, L(1, \chi_D) + O(1)$'dir. Hata $D = -3$ ve $D = -4$'ten gelir. @thm:anch-polya-vinogradov ve kısmi toplama gereğince $L(1, \chi_D)$'nin $n > X$ olan terimleri $O\big( \frac{\sqrt X \log X}{X} \big)$ ekler. Bütün $D$'ler için birlikte bu, $O(X \cdot \sqrt X \cdot X^{-1/2} \log X) = O(X \log X)$'e mal olur. Demek ki $1 \le Y \le X$ için şu toplamlar gerekir:
$$ S(Y) = \sum_{n \le X} \frac{1}{n} \, M(Y; n) , \qquad M(Y; n) = \sum_{-Y < D < 0} \chi_D(n) . $$

*Diskriminantlar.* $D < 0$ temel diskriminantları, $k \ge 1$ tek sayı ve karesiz olmak üzere, $k \equiv 3 \pmod 4$ olan $-k$'ler, $k \equiv 1 \pmod 4$ olan $-4k$'ler ve $k$'si tek sayı olan $-8k$'lerdir.

*Kare olmayan $n$ sayıları.* $m$ tek sayı olmak üzere $n = 2^j m$ olsun. $D = -4k$ ve $D = -8k$ için, $j \ge 1$ ise $\chi_D(n) = 0$'dır. $j = 0$ ise $n = m$ bir kare değildir ve $\chi_D(n)$, $k$'ye bağlı olmayan bir işaretle, $\pm \big( \frac km \big)$'dir. $D = -k$ için $\chi_D(n) = \chi_{-k}(2)^j \big( \frac{-1}{m} \big) \big( \frac km \big)$'dir ve $\chi_{-k}(2)$, $k$'nin $8$ modülündeki değerine bağlıdır. $k$ üzerindeki $4$ modülündeki koşullar ve $\chi_{-k}(2)^j$ çarpanı, $8$ modülüne göre dört karakterin, mutlak değeri en çok $1$ olan katsayılarla bileşimleridir. Demek ki $M(Y; n)$, $8$ modülüne göre $\psi$ karakterleriyle, en çok $12$ tane
$$ \sum_{k < Z} \mu(k)^2 \psi(k) \, \Big( \frac km \Big) , \qquad Z \le Y , $$
toplamının toplamıdır. $m$ bir kare değilse $\psi \cdot \big( \frac \cdot m \big)$ çarpımı, @lem:anch-conductor-product gereğince, esas karakter değildir. $m$ bir kareyse $j$ tek sayıdır, çünkü $n$ bir kare değildir. Bu durumda yalnızca $D = -k$ ortaya çıkar. $\chi_{-k}(2)$ fonksiyonu $k \equiv 7$ için $1$, $k \equiv 3 \pmod 8$ için $-1$'dir. Sınıflar üzerinden toplamı $0$'dır, dolayısıyla $\psi$ hiçbir zaman esas karakter değildir. Bütün durumlarda $8m$ modülüne göre, esas karakter olmayan bir karakterimiz vardır. $\mu(k)^2 = \sum_{e^2 \mid k} \mu(e)$ yazarız. @thm:anch-polya-vinogradov gereğince her toplam şudur:
$$ O\Big( \sum_{e \ge 1} \min\Big( \frac{Z}{e^2} , W \Big) \Big) = O\big( \sqrt{Z W} \big) , \qquad W = \sqrt n \, \log 2n . $$
Demek ki $M(Y; n) = O\big( \sqrt Y \, n^{1/4} \log 2n \big)$'dir ve bütün bu $n \le X$'ler birlikte $S(Y)$'ye $O\big( \sqrt Y \, X^{1/4} \log X \big)$ ekler.

*Kareler.* $n = m^2$ olsun. O zaman $M(Y; n)$, $-Y < D < 0$ ve $\gcd(D, m) = 1$ olan $D$'lerin sayısıdır. Önce $m$ tek sayı olsun. $4$ modülünde sabit tutulan bir tek sayı sınıfı, $m$ ile aralarında asal olan
$$ \frac Z4 \prod_{p > 2} \Big( 1 - \frac{1}{p^2} \Big) \prod_{p \mid m} \frac{1 - 1/p}{1 - 1/p^2} + O\big( 2^{\omega(m)} \sqrt Z \big) = \frac{2}{\pi^2} \, g(m) \, Z + O\big( 2^{\omega(m)} \sqrt Z \big) $$
tane karesiz $k < Z$ sayısı içerir; burada $g(m) = \prod_{p \mid m} \frac{p}{p + 1}$'dir ve $\omega(m)$ asal çarpanların sayısıdır. Üç tür için $Z = Y$, $Z = \frac Y4$ ve iki kez $Z = \frac Y8$'dir, dolayısıyla $\frac{2}{\pi^2} g(m) Y$'nin çarpanı $1 + \frac14 + \frac14 = \frac32$'dir. $m$ çift sayıysa geriye yalnızca ilk tür kalır ve $g(m)$'de $p = 2$'nin $\frac23$ çarpanıyla $1 = \frac32 \cdot \frac23$ yine doğrudur. Buradan şu çıkar:
$$ M(Y; m^2) = \frac{3}{\pi^2} \, g(m) \, Y + O\big( 2^{\omega(m)} \sqrt Y \big) . $$

*Toplam.* $m^2$'ye böler ve $m \le \sqrt X$ üzerinden toplarız. Tam toplamın Euler çarpımı şudur:
$$ \sum_{m = 1}^\infty \frac{g(m)}{m^2} = \prod_p \Big( 1 + \frac{p}{p + 1} \cdot \frac{1}{p^2 - 1} \Big) . $$
$\frac{3}{\pi^2} = \frac12 \prod_p (1 - p^{-2})$ olduğundan ve $\big( 1 - \frac{1}{p^2} \big) \big( 1 + \frac{p}{(p + 1)(p^2 - 1)} \big) = 1 - \frac{1}{p^2} + \frac{1}{p(p + 1)} = 1 - \frac{1}{p^2(p + 1)}$ olduğundan ana terim $K Y$'dir. Kuyruk $O(Y X^{-1/2})$'ye mal olur. Demek ki $1 \le Y \le X$ için $S(Y) = K Y + O\big( \sqrt Y \, X^{1/4} \log X \big)$'tir. $\sqrt{|D|}$ ile kısmi toplama şunu verir:
$$ \sum_{-X < D < 0} \sqrt{|D|} \sum_{n \le X} \frac{\chi_D(n)}{n} = K X^{3/2} - \int_0^X \frac{K y}{2 \sqrt y} \, dy + O\big( X^{5/4} \log X \big) = \frac{2K}{3} X^{3/2} + O\big( X^{5/4} \log X \big) . $$
$\pi$'ye böleriz ve $\frac{2K}{3\pi} = \frac{c'}{3\pi}$'dir.

*Sayılar.* Burada $c' = 0.881514$ ve $\frac{c'}{3\pi} = 0.0935315$'tir. $X = 10^6$ için formül $93531500$ verir ve sınıf sayılarının toplamı $93532818$'dir.
:::

::: solution exr:ansg-goldfeld
Bu, kontur integralli bir biçimdir. Goldfeld'in notunun [@goldfeld1974] başlığı “A simple proof of Siegel's theorem”dir.

*Çekirdek.* $y > 0$ için, $\sigma = 2$ doğrusu üzerinde $k(y) = \frac{1}{2\pi i} \int \frac{y^s}{s(s + 1) \cdots (s + 4)} \, ds$ olsun. $y < 1$ için doğruyu sağa kaydırırız ve $k(y) = 0$'dır. $y \ge 1$ için onu sola kaydırırız ve $0, -1, \dots, -4$'teki rezidüleri toplarız:
$$ k(y) = \sum_{j = 0}^4 \frac{(-1)^j y^{-j}}{j! \, (4 - j)!} = \frac{1}{24} \Big( 1 - \frac1y \Big)^4 . $$

*Çerçeve.* $\delta = \min(\frac\varepsilon4, \frac18)$ olsun ve $f(s) = \sum b_n n^{-s}$'nin katsayıları, $b_1 = 1$ ile, $b_n \ge 0$ olsun. $\beta \in [1 - \delta, 1)$ olsun ve şunu ele alalım:
$$ I = \frac{1}{2\pi i} \int_{2 - i\infty}^{2 + i\infty} f(s + \beta) \, \frac{x^s}{s(s + 1) \cdots (s + 4)} \, ds = \sum_{n \le x} \frac{b_n}{24 \, n^\beta} \Big( 1 - \frac nx \Big)^4 \ge \frac{1}{384} \qquad (x \ge 2) . $$
Son adım yalnızca $n = 1$'i tutar. Şimdi $f$, $1$'de rezidüsü $\lambda$ olan basit bir kutup dışında $\sigma \ge 0$ için holomorf olsun. Doğruyu $s + \beta = i\tau$ olan $\sigma = -\beta$'ya kaydırırız. $s = 1 - \beta$'daki kutup en çok $\frac{\lambda x^{1 - \beta}}{1 - \beta}$ verir, çünkü paydanın öteki çarpanları $1$'den büyüktür. $s = 0$'daki kutup $\frac{f(\beta)}{24}$ verir. $-1$ noktası yeni doğrunun solundadır.

*Durum 1.* Gerçek ilkel bir $\chi$'li hiçbir $L(s, \chi)$'nin $[1 - \delta, 1)$'de sıfırı olmadığını varsayın. $f = \zeta(s) L(s, \chi)$ ve $\beta = 1 - \delta$ alın. O zaman $f(\beta) < 0$'dır. @prop:anch-convexity ve @thm:anzf-convexity gereğince $f(i\tau) = O\big( q^{3/4} (|\tau| + 2)^{3/2} \big)$'dir. Payda yeni doğru üzerinde en az $c_\delta (|\tau| + 1)^5$'tir. Demek ki yeni integral $O_\delta(q^{3/4} x^{-7/8})$'dir. $\delta$'ya bağlı büyük bir $B$ ile $x = Bq$ için $\frac{1}{768}$'den küçüktür. Geriye $\frac{\lambda x^\delta}{\delta} \ge \frac{1}{768}$ kalır. Demek ki hesaplanabilen bir sabitle $L(1, \chi) \ge c(\varepsilon) q^{-\delta}$'dır.

*Durum 2.* $q_1$ modülüne göre gerçek ilkel bir $\chi_1$ ve bir $\beta \in [1 - \delta, 1)$ için $L(\beta, \chi_1) = 0$ olduğunu varsayın. $\chi_1$'i ve $\beta$'yı sabitleriz. $q$ modülüne göre gerçek ilkel bir $\chi \neq \chi_1$ için $f = F$, dört fonksiyonun çarpımı olsun. @lem:ansg-four-factors gereğince bize gereken özellikleri vardır ve $F(\beta) = 0$'dır. $\chi_1 \chi$ karakterini, modülü en çok $q_1 q$ olan ilkel bir karakter indükler. $p \mid q_1 q$ asallarındaki ek çarpanların her biri $\sigma = 0$ doğrusu üzerinde en çok $2$'dir, birlikte $O\big( (q_1 q)^{1/12} \big)$'dir. Demek ki $\varepsilon$ yerine $\frac{1}{12}$ ile dışbükeylik sınırları $F(i\tau) = O_{q_1}\big( q^{5/4} (|\tau| + 2)^{7/3} \big)$ verir. Yeni integral $O_{q_1, \beta}(q^{5/4} x^{-7/8})$'dir. $q_1$'e ve $\beta$'ya bağlı büyük bir $B$ ile $x = Bq^2$ için $\frac{1}{768}$'den küçüktür. Buradan şu çıkar:
$$ L(1, \chi_1) \, L(1, \chi) \, L(1, \chi_1 \chi) = \lambda \ge \frac{1 - \beta}{768} \, (B q^2)^{-\delta} . $$
$L(1, \chi_1) L(1, \chi_1 \chi) = O_{q_1}(\log 2q)$'ya böleriz ve $q^{-2\delta} \ge q^{-\varepsilon/2}$'dir. Demek ki $L(1, \chi) \ge C q^{-\varepsilon}$'dur. $\chi_1$ karakteri yalnızca daha küçük bir sabit gerektirir.
:::

::: solution exr:ansg-compute
`examples` içindeki `go test -v ./T3/siegel -args -long` komutu bütün sınıf sayılarını hesaplar ve bu listeyi kontrol eder.

| $D$ | $h(D)$ | $L(1, \chi_D)$ | $L(1, \chi_D) \log \log \lvert D \rvert$ |
|---|---|---|---|
| $-163$ | $1$ | $0.24607$ | $0.4006$ |
| $-991027$ | $63$ | $0.19881$ | $0.5219$ |
| $-462883$ | $46$ | $0.21241$ | $0.5456$ |
| $-427$ | $2$ | $0.30406$ | $0.5477$ |
| $-67$ | $1$ | $0.38381$ | $0.5512$ |
| $-222643$ | $33$ | $0.21971$ | $0.5516$ |
| $-111763$ | $24$ | $0.22553$ | $0.5533$ |
| $-958483$ | $66$ | $0.21179$ | $0.5555$ |
| $-166147$ | $29$ | $0.22351$ | $0.5558$ |
| $-546067$ | $51$ | $0.21682$ | $0.5596$ |

$-163$ sayısı bütün ötekilerin çok altındadır. Sonraki değerler $0.52$ ile $0.56$ arasında, bütün aralığa yayılmıştır ve büyüyen $|D|$ için bir düşüş göstermez. Bu, $\frac{1}{\log \log |D|}$ büyüklüğünde bir alt sınırla uyuşur. $10^6$'ya kadar bir tablo böyle bir sınırı ispatlamaz ve $\log \log 10^6$ yalnızca $2.63$'tür.
:::

::: solution exr:ansg-lean
İkinci durumda $C$ ile $f(i_0)$'ın küçük olanı bütün $i$'ler için bir sabittir.

```lean
import Mathlib

theorem constant_of_two_cases {ι : Type*} (f : ι → ℝ) (hf : ∀ i, 0 < f i) (A : Prop)
    (h₁ : A → ∃ C > 0, ∀ i, C ≤ f i)
    (h₂ : ¬A → ∃ i₀, ∃ C > 0, ∀ i, i ≠ i₀ → C ≤ f i) :
    ∃ C > 0, ∀ i, C ≤ f i := by
  by_cases hA : A
  · exact h₁ hA
  · obtain ⟨i₀, C, hC, h⟩ := h₂ hA
    refine ⟨min C (f i₀), lt_min hC (hf i₀), fun i => ?_⟩
    by_cases hi : i = i₀
    · subst hi
      exact min_le_right _ _
    · exact (min_le_left _ _).trans (h i hi)
```

`by_cases hA : A` satırı, herhangi bir $A$ önermesi için, $A$'nın doğru ya da yanlış olduğunu kullanır. Lean'de bu, `Classical.em`'in arkasındaki seçim aksiyomudur. Bir program bu satırı izleyemez, çünkü $A$'nın doğru olup olmadığına karar vermesi gerekirdi. İspatın hiçbir sayı vermemesinin nedeni budur.
:::
