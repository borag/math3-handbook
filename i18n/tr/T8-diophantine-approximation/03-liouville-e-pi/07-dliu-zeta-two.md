---
title: $\pi$ bir Liouville sayısı değildir
source: content/T8-diophantine-approximation/03-liouville-e-pi/07-dliu-zeta-two.md
source_hash: "61a0a095"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesirler $\pi$'ye ne kadar yakın olabilir? $\pi^2$ için bir çift katlı integral iyi kesirler verir. Şunu kullanırız:
$$ \zeta(2) = \sum_{n=1}^{\infty}\frac{1}{n^2} = \frac{\pi^2}{6} = \iint_{[0,1]^2}\frac{dx\,dy}{1-xy} . $$ {#eq:dliu-zeta-integral}
Toplam N5'te hesaplanır (@prop:res-basel). İntegral $(1, 1)$ köşesinde has değildir ve N2 onu hesaplar (@exr:mult-basel). Bu kısımda $d_n$, $1, 2, \dots, n$ sayılarının en küçük ortak katıdır ve
$$ \delta = \Bigl(\frac{\sqrt5-1}{2}\Bigr)^5 = 0.0901\ldots, \qquad \log\frac1\delta = 2.4060\ldots $$

::: theorem thm:dliu-beukers ($\zeta(2)$ için Beukers kesirleri) {lean="none: not in Mathlib"}
$n \geq 1$ için $b_n = \sum_{k=0}^{n}\binom nk^2\binom{n+k}k$ olsun. Öyle $a_n$ rasyonel sayıları vardır ki $d_n^2a_n \in \mathbb{Z}$ olur ve şunlar sağlanır:
$$ \bigl\lvert b_n\zeta(2) - a_n\bigr\rvert^{1/n} \to \delta \quad (n \to \infty), \qquad 1 \leq b_n \leq \varphi\,\delta^{-n}, \qquad \varphi = \frac{1+\sqrt5}{2} . $$
$b_n\zeta(2) - a_n$ sayısının işareti $(-1)^n$'dir, dolayısıyla bu sayı $0$ değildir.
:::

::: proof
*Fonksiyon.* Şöyle tanımlayalım:
$$ P_n(x) = \frac{1}{n!}\frac{d^n}{dx^n}\bigl(x^n(1-x)^n\bigr) = \sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}kx^k . $$ {#eq:dliu-legendre}
Bu, $[0, 1]$ aralığına taşınmış bir Legendre polinomudur. Şimdi de şunu tanımlayalım:
$$ I_n = \iint_{[0,1]^2}\frac{P_n(x)(1-y)^n}{1-xy}\,dx\,dy . $$ {#eq:dliu-beukers}
İntegrali alınan fonksiyonun mutlak değeri en çok bir sabit çarpı $\frac{1}{1-xy}$'dir, dolayısıyla has olmayan integral vardır.

*Değer.* $r, s \geq 0$ olsun. $K \geq 1$ için $x^ry^s\frac{1-(xy)^K}{1-xy}$ fonksiyonunun kare üzerindeki integrali $\sum_{k<K}\frac{1}{(k+r+1)(k+s+1)}$ toplamıdır. Geri kalan kısım, @eq:dliu-zeta-integral gereğince en çok $\iint\frac{(xy)^K}{1-xy} = \zeta(2) - \sum_{k<K}\frac{1}{(k+1)^2}$ kadardır ve $0$'a yakınsar. Buradan şunu elde ederiz:
$$ \iint_{[0,1]^2}\frac{x^ry^s}{1-xy}\,dx\,dy = \sum_{k=0}^{\infty}\frac{1}{(k+r+1)(k+s+1)} . $$
$r = s$ için bu, $\zeta(2) - \sum_{i=1}^{r}\frac{1}{i^2}$ sayısıdır. $r > s$ için bu, değeri $\frac{1}{r-s}\sum_{i=s+1}^{r}\frac1i$ olan bir teleskopik toplamdır; $r < s$ için ise $r$ ile $s$'nin yerlerini değiştirin. $r, s \leq n$ ise $i$ ve $\lvert r-s\rvert$, $d_n$'yi böler. Dolayısıyla $d_n^2$ ile her bir sonlu toplamın çarpımı bir tam sayıdır. Şimdi $P_n(x)(1-y)^n$ çarpımını kuvvetlere açalım. $r = s = k$ olan terimlerin katsayısı $(-1)^k\binom nk\binom{n+k}k \cdot (-1)^k\binom nk$'dir. Bunlar birlikte $b_n\zeta(2)$ eksi bir rasyonel sayı verir. O hâlde $I_n = b_n\zeta(2) - a_n$ olur ve burada $d_n^2a_n \in \mathbb{Z}$'dir.

*Büyüklük.* $y \in [0, 1)$ sayısını sabit tutalım ve $x$'e göre $n$ kez kısmi integral alalım. Sınır terimleri $0$'dır, çünkü $x^n(1-x)^n$ polinomunun $0$ ve $1$'de $n$. mertebeden sıfırları vardır. $\frac{1}{1-xy}$ fonksiyonunun $n$. türevi $\frac{n!\,y^n}{(1-xy)^{n+1}}$'dir. Buradan şunu elde ederiz:
$$ I_n = (-1)^n\iint_{[0,1]^2}w(x, y)^n\frac{dx\,dy}{1-xy}, \qquad w(x, y) = \frac{x(1-x)y(1-y)}{1-xy} . $$ {#eq:dliu-positive-integral}
İntegrali alınan fonksiyon karenin içinde pozitiftir ve bu, işareti verir.

*$w$'nin maksimumu.* $0 < v < 1$ olmak üzere $xy = v^2$ olsun. O zaman $x + y \geq 2v$ olur, dolayısıyla $(1-x)(1-y) = 1 - (x+y) + v^2 \leq (1-v)^2$ ve
$$ w(x, y) \leq \frac{v^2(1-v)^2}{1-v^2} = \frac{v^2(1-v)}{1+v} . $$
Sağ tarafın logaritmik türevi $\frac2v - \frac{2}{1-v^2}$'dir. Bu türev, $1 - v^2 = v$ denkleminin $v_0 = \frac{\sqrt5-1}{2}$ kökünde artıdan eksiye işaret değiştirir. Orada $1 - v_0 = v_0^2$ ve $1 + v_0 = 1/v_0$'dır, dolayısıyla maksimum $v_0^5 = \delta$'dır ve $w$ bu değeri $x = y = v_0$'da alır.

*Limit.* @eq:dliu-positive-integral gereğince $\lvert I_n\rvert \leq \delta^n\zeta(2)$'dir. Öbür yön için $0 < \eta < \delta$ olsun. $w$ sürekli olduğundan, $(v_0, v_0)$ çevresindeki küçük bir karede $w > \delta - \eta$ olur. Bu karenin alanı $E$ olsun. $\frac{1}{1-xy} \geq 1$ olduğundan $\lvert I_n\rvert \geq (\delta-\eta)^nE$ elde ederiz. Dolayısıyla $\lvert I_n\rvert^{1/n}$ en çok $\delta\,\zeta(2)^{1/n}$ ve en az $(\delta-\eta)E^{1/n}$'dir. $n \to \infty$ için limitler $\delta$ ve $\delta - \eta$'dır ve $\eta$ keyfîydi.

*Paydalar.* $t > 1$ ve $u = t^{-2}$ olsun. Pozitif terimli üç toplamın çarpımında yalnızca $k$'leri eşit olan terimleri tutalım:
$$ b_n = \sum_{k=0}^{n}\binom nkt^k \cdot \binom nkt^k \cdot \binom{n+k}ku^k \leq (1+t)^n(1+t)^n(1-u)^{-n-1} . $$
$t = \varphi$ için $1 + t = \varphi^2$ ve $1 - u = 1/\varphi$'dir. Dolayısıyla $b_n \leq \varphi^{4n}\varphi^{n+1} = \varphi\,\delta^{-n}$ olur. $k = 0$ terimi $b_n \geq 1$ verir.
:::

@fig:dliu-beukers, büyük $n$ için neden yalnızca $w$'nin maksimumunun önemli olduğunu gösterir.

::: figure fig:dliu-beukers {fig=t8-dliu-beukers width=0.95}
Birim kare üzerinde $n = 1$ ve $n = 5$ için integrali alınan $w^n/(1-xy)$ fonksiyonu. Eğriler, fonksiyonun en küçük üst sınırının $0.2$, $0.4$, $0.6$ ve $0.8$ katı olan düzeylerdir. $n = 1$ için bu sınır $(1, 1)$ köşesine aittir. Büyük $n$ için kütle, $v_0 = 0.618\ldots$ olmak üzere $(v_0, v_0)$ yakınında toplanır.
:::

::: example ex:dliu-zeta-fractions (İlk kesirler)
$b_0, \dots, b_4$ sayıları $1, 3, 19, 147, 1251$'dir. $n = 1, \dots, 4$ için $a_n/b_n$ kesirleri şunlardır:
$$ \frac53, \qquad \frac{125}{76}, \qquad \frac{8705}{5292}, \qquad \frac{10975}{6672} . $$
Bunların $\zeta(2) = 1.644934\ldots$ sayısına uzaklıkları yaklaşık $0.022$, $0.00020$, $0.0000017$ ve $0.000000014$'tür. Her adım yaklaşık iki ondalık basamak daha verir.
:::

## En küçük ortak kat

$a_n$ sayısı bir tam sayı değildir ve $d_n^2$ onu tam sayı yapar. $d_n$ ne kadar büyüktür? Tanım gereği $\log d_n = \psi(n)$'dir; burada $\psi(x) = \sum_{p^k \leq x}\log p$ Chebyshev fonksiyonudur (@def:cheb-theta-psi, @exr:cheb-lcm).

::: lemma lem:dliu-lcm (Chebyshev üst sınırı) {lean="none: Mathlib has only weaker bounds for the functions of Chebyshev"}
Öyle bir mutlak $C$ sabiti vardır ki bütün $x \geq 2$ gerçek sayıları için şu sağlanır:
$$ \psi(x) \leq 1.1056\,x + C\log^2x . $$
Özel olarak, $n \geq 2$ için $d_n \leq e^{1.1056n + C\log^2n}$ olur.
:::

::: proof
$x > 0$ için $T(x) = \log(\lfloor x\rfloor!)$ olsun. $\lfloor x\rfloor!$ sayısında $p$ asalının üssü $\sum_k\lfloor x/p^k\rfloor$'dır (@thm:cheb-legendre-formula). $\lfloor x/p^k\rfloor$, $p^k \leq x/j$ olan $j \geq 1$ sayılarını saydığından $T(x) = \sum_{j \geq 1}\psi(x/j)$ elde ederiz. Chebyshev'in bileşimi şudur:
$$ T(x) - T\bigl(\tfrac x2\bigr) - T\bigl(\tfrac x3\bigr) - T\bigl(\tfrac x5\bigr) + T\bigl(\tfrac x{30}\bigr) = \sum_{j=1}^{\infty}\varepsilon_j\,\psi\bigl(\tfrac xj\bigr) . $$ {#eq:dliu-chebyshev}
Burada $\varepsilon_j$, $1$ eksi $j$'nin $2, 3, 5$ bölenlerinin sayısıdır; $30 \mid j$ ise buna $1$ eklenir. Yalnızca $j$'nin $30$ modülündeki değerine bağlıdır. $j = 1, 7, 11, 13, 17, 19, 23, 29$ için $1$'dir. $j = 6, 10, 12, 15, 18, 20, 24, 30$ için $-1$'dir ve öbür $j \leq 30$ sayıları için $0$'dır. Dolayısıyla sıfırdan farklı işaretler almaşıktır: $j = 1$'de $1$, $6$'da $-1$, $7$'de $1$, $10$'da $-1$ ve bu böyle sürer. $\psi$ fonksiyonu azalmaz. O hâlde @eq:dliu-chebyshev içindeki toplam en az $\psi(x) - \psi(x/6)$'dır.

$T$'nin büyüklüğü için $y \geq 1$ olsun ve $\sum_{k \leq y}\log k$ toplamını $\int_1^y\log u\,du = y\log y - y + 1$ integraliyle karşılaştıralım. Fark en çok $\log y$'dir, dolayısıyla $\lvert T(y) - y\log y + y\rvert \leq 1 + \log y$ olur. $x \geq 30$ olsun ve bunu beş terimin hepsi için kullanalım. $1 - \frac12 - \frac13 - \frac15 + \frac1{30} = 0$ olduğundan $x\log x$ ve $x$ terimleri sadeleşir. Geriye şu kalır:
$$ \psi(x) - \psi\bigl(\tfrac x6\bigr) \leq A_0x + 5(1+\log x), \qquad A_0 = \frac{\log2}2 + \frac{\log3}3 + \frac{\log5}5 - \frac{\log30}{30} = 0.92129\ldots $$

Bu, her $x \geq 30$ gerçek sayısı için geçerlidir. Bunu, sayı en az $30$ olduğu sürece $x, x/6, x/36, \dots$ sayılarına uygulayalım. En çok $1 + \log x$ adım vardır ve son sayı $30$'dan küçüktür. Eşitsizlikleri toplayalım:
$$ \psi(x) \leq A_0x\Bigl(1 + \frac16 + \frac1{36} + \dots\Bigr) + 5(1+\log x)^2 + \psi(30) . $$
Geometrik serinin toplamı $\frac65$'dır ve $\frac65A_0 = 1.10555\ldots < 1.1056$'dır. $x \geq 2$ için öbür terimler en çok $C\log^2x$'tir ve $2 \leq x < 30$ için $\psi(x) \leq \psi(30)$ da öyledir.
:::

Asal sayı teoremi gereğince $\frac1n\log d_n \to 1$ olur. @fig:dliu-lcm bununla uyumludur, ama ispatımızın buna ihtiyacı yoktur.

::: figure fig:dliu-lcm {fig=t8-dliu-lcm width=0.85}
$n \leq 400$ için $\frac1n\log d_n$ değerleri ve Chebyshev'in $0.92129$ ve $1.10555$ sabitlerindeki doğrular. En büyük değer, $n = 113$'te alınan $1.0388\ldots$ değeridir.
:::

## $\pi^2$'nin üssü

::: theorem thm:dliu-pi-squared ($\pi^2$ için bir ölçü) {lean="none: not in Mathlib"}
$\pi^2$ sayısı irrasyoneldir ve $\mu(\pi^2) \leq 24.7$'dir.
:::

::: proof
*Tam sayılar.* Üst sınır ve alt sınır için ortak bir $r$ tabanı istiyoruz. $d_n^2$'nin büyüklüğü kesin olarak bilinmiyor, bu yüzden onu tamamlarız. $D = 2.2112$ olsun ve şunu tanımlayalım:
$$ k_n = \bigl\lceil e^{Dn}/d_n^2\bigr\rceil, \qquad e^{Dn} \leq k_nd_n^2 \leq e^{Dn} + d_n^2 . $$
@lem:dliu-lcm gereğince $d_n^2 \leq e^{Dn + 2C\log^2n}$'dir, dolayısıyla $k_nd_n^2 = e^{Dn(1+o(1))}$ olur. $k_nd_n^2b_n$ ve $k_nd_n^2a_n$ sayıları tam sayıdır.

*Lemma.* $\Lambda = \log(1/\delta) = 2.40605\ldots$ yazalım. @thm:dliu-beukers gereğince şunlar sağlanır:
$$ \bigl\lvert k_nd_n^2b_n\zeta(2) - k_nd_n^2a_n\bigr\rvert = e^{-(\Lambda-D)n(1+o(1))}, \qquad k_nd_n^2b_n \leq e^{(\Lambda+D)n(1+o(1))} . $$
$D < \Lambda$ olduğundan @lem:dliu-sequence, $r = e^{-(\Lambda-D)}$ ve $R = e^{\Lambda+D}$ ile uygulanabilir. Dolayısıyla $\zeta(2)$ irrasyoneldir ve
$$ \mu(\zeta(2)) \leq 1 + \frac{\Lambda+D}{\Lambda-D} = 24.695\ldots $$

*$\zeta(2)$'den $\pi^2$'ye.* Bütün $p$ ve $q \geq 1$ için $\lvert\zeta(2) - \frac pq\rvert > cq^{-\nu}$ ise $\lvert\pi^2 - \frac pq\rvert = 6\lvert\zeta(2) - \frac{p}{6q}\rvert > 6c\,(6q)^{-\nu}$ olur. Dolayısıyla @prop:dliu-measure-exponent gereğince $\mu(\pi^2) \leq \mu(\zeta(2))$'dir.
:::

@fig:dliu-two-bounds, $\zeta(2)$'nin irrasyonelliğini lemma olmadan gösterir. $\zeta(2)$'nin paydası $q$ olsaydı, $d_n^2\lvert b_n\zeta(2) - a_n\rvert$ her $n$ için en az $1/q$ olurdu. Ama bu ifade $0$'a yakınsar.

::: figure fig:dliu-two-bounds {fig=t8-dliu-two-bounds width=0.85}
$n \leq 24$ için $d_n^2\lvert b_n\zeta(2) - a_n\rvert$ ifadesinin logaritması (noktalar), üst sınırı $\log(d_n^2\delta^n\zeta(2))$ ve $\zeta(2)$'nin paydası $q = 1000$ olsaydı geçerli olacak $-\log q$ alt sınırı. $n = 10$'da üst sınır $-\log q$'dan küçüktür ve bu olanaksızdır.
:::

::: corollary cor:dliu-pi-measure ($\pi$ için bir ölçü) {lean="none: not in Mathlib"}
$\pi$ sayısı bir Liouville sayısı değildir ve $\mu(\pi) \leq 49.4$'tür.
:::

::: proof
$\nu > 24.7$ olsun. @prop:dliu-measure-exponent gereğince öyle bir $c > 0$ vardır ki bütün $P$ ve $Q \geq 1$ için $\lvert\pi^2 - P/Q\rvert > cQ^{-\nu}$ olur. $\lvert\pi - p/q\rvert < 1$ olan bir $p/q$ alalım. O zaman $\lvert\pi + p/q\rvert < 8$'dir ve $P = p^2$ ile $Q = q^2$ için şu sağlanır:
$$ \Bigl\lvert\pi - \frac pq\Bigr\rvert = \frac{\lvert\pi^2 - p^2/q^2\rvert}{\lvert\pi + p/q\rvert} > \frac{c}{8q^{2\nu}} . $$
Öbür kesirler için hata en az $1$'dir. Dolayısıyla her $\nu > 24.7$ için $\pi$'nin $2\nu$ üslü bir irrasyonellik ölçüsü vardır ve $\mu(\pi) \leq 49.4$'tür.
:::

::: remark rem:dliu-pnt (Asal sayı teoremiyle)
Asal sayı teoremi T1'de ispatsız olarak ifade edilir (@rem:cheb-pnt). Bu teorem $d_n = e^{n(1+o(1))}$ verir. O zaman $d_n^2b_n$ ve $d_n^2a_n$ için $k_n$ çarpanına gerek kalmaz ve $D = 2$, $\mu(\pi^2) \leq 1 + \frac{\Lambda+2}{\Lambda-2} \leq 11.86$ verir. $\pi$'nin kendisi için hakem denetiminden geçmiş en iyi sınır, Zeilberger ve Zudilin'in $\mu(\pi) \leq 7.1033$ sınırıdır [@zeilbergerzudilin2020]. 2026 tarihli bir ön baskı $\mu(\pi) = 2$ olduğunu iddia eder [@openai2026h]. Bu ön baskı hakem denetiminden geçmemiştir.
:::

::: check chk:dliu-zeta-two
1. @thm:dliu-pi-squared için verilen ispat neden yalnızca bir üst sınıra değil, $\lvert I_n\rvert^{1/n}$'nin limitine ihtiyaç duyar?
2. $I_1 = 3\zeta(2) - 5$ değerini, $P_1(x) = 1 - 2x$ alarak @eq:dliu-beukers eşitliğinden hesaplayın.
3. $2 \cdot 1.1056 < 2.4060$ olması neden önemlidir?
:::
