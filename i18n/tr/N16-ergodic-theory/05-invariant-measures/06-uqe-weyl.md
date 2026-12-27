---
title: "Weyl'in polinomlar üzerine teoremi"
source: content/N16-ergodic-theory/05-invariant-measures/06-uqe-weyl.md
source_hash: "dbf123e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $u_0, u_1, u_2, \dots$ gerçek dizisi için, bütün $0 \le a < b \le 1$ değerlerinde, $u_n \bmod 1$'i $[a, b)$ aralığında olan $n < N$ sayılarının oranı $b - a$'ya yakınsıyorsa dizi $1$ modülünde [[equidistributed-sequence|eşit dağılımlı]]dır (@def:erg-equidistributed). $\frac{n^2}{4}$ gibi bir polinom $1$ modülünde sonlu sayıda değer alır. İrrasyonel bir katsayı bunu değiştirir.

::: theorem thm:uqe-weyl-polynomial (Weyl'in polinomlar üzerine teoremi)
$p(t) = c_d t^d + \dots + c_1 t + c_0$ gerçek bir polinom olsun ve $c_1, \dots, c_d$ katsayılarından en az biri irrasyonel olsun. O zaman $p(0), p(1), p(2), \dots$ dizisi $1$ modülünde eşit dağılımlıdır.
:::

::: proof
*Baştaki katsayı irrasyoneldir.* $c_d$ irrasyonel, $d \ge 1$ olsun. $p_d = p$ deyin ve $i = d, \dots, 1$ için $p_{i-1}(t) = p_i(t + 1) - p_i(t)$ farklarını alın. $p_i$'nin baştaki terimi $c \, t^i$ ise $p_{i-1}$'in baştaki terimi $i c \, t^{i-1}$'dir. Demek ki $p_0$, $\alpha = d! \, c_d$ sabitidir ve bu irrasyoneldir. $\mathbb{T}^d$'nin $q_n = (p_1(n), p_2(n), \dots, p_d(n)) \bmod 1$ noktaları, @prop:uqe-tower içindeki $F_d$ dönüşümüyle $q_{n+1} = F_d(q_n)$ eşitliğini sağlar. Bu önerme ve @thm:erg-unique-uniform gereğince her $f \in C(\mathbb{T}^d)$ için $A_N f(q_0) \to \int f \, dm$ olur. $l \ne 0$ bir tam sayı olmak üzere $f(x) = e^{2\pi i l x_d}$ alırız ve $\frac1N \sum_{n < N} e^{2\pi i l p(n)} \to 0$ elde ederiz. Bu, Weyl ölçütüdür (@thm:erg-weyl), dolayısıyla $p(n)$, $1$ modülünde eşit dağılımlıdır.

*Genel durum.* $j \ge 1$, $c_j$'nin irrasyonel olduğu en büyük indis olsun ve $s \ge 1$, $c_{j+1}, \dots, c_d$'nin bir ortak paydası olsun; $j = d$ ise $s = 1$ alınsın. $0 \le r < s$ için, $i \ge 0$ olan $n = si + r$ sayılarına bakın. $h > j$ için $(si + r)^{h} - r^{h}$ farkı $s$'nin bir katıdır ve $c_{h} s$ bir tam sayıdır. Demek ki $1$ modülünde, derecesi $j$'den büyük terimler $i$'ye bağlı değildir. Öbürleri $i$'ye göre, derecesi $j$ ve baştaki katsayısı $c_j s^j$ olan bir polinom oluşturur; bu katsayı irrasyoneldir. İlk duruma göre $i = 0, 1, 2, \dots$ için $p(si + r)$, her $r$ için, $1$ modülünde eşit dağılımlıdır. $n < N$ sayıları bu $s$ aritmetik diziye ayrılır ve her birinin oranı $\frac1s$'ye yakınsar. Demek ki $p(n)$, $1$ modülünde eşit dağılımlıdır.
:::

$d!$ çarpanı kolayca unutulur. $p(n) = n^2 \sqrt2$ için dönme sayısı $\sqrt2$ değil, $2\sqrt2$'dir.

::: corollary cor:uqe-leading-digits (İlk basamaklar)
$b \ge 2$, $10$'un bir kuvveti olmayan bir tam sayı ve $k \ge 1$ olsun. $b^{n^k}$'nin ilk basamağı $d$ olan $n \le N$ sayılarının oranı $\log_{10}(1 + \frac1d)$'ye yakınsar.
:::

::: proof
$\log_{10} b$ sayısı irrasyoneldir. Çünkü $r, s \ge 1$ ile $b^s = 10^r$ olsaydı, $us = r = vs$ olmak üzere $b = 2^u 5^v$, dolayısıyla $u = v$ ve $b = 10^u$ olurdu. @thm:uqe-weyl-polynomial gereğince $n^k \log_{10} b$, $1$ modülünde eşit dağılımlıdır. İlk basamak, ancak ve ancak bu sayı $1$ modülünde $[\log_{10} d, \log_{10}(d + 1))$ aralığındaysa $d$'dir.
:::

Demek ki $2^{n^2}$ sayıları arasında $1$ basamağının limit oranı $\log_{10} 2 = 0.3010\ldots$'dur.

## Kareler ne kadar eşit dağılır?

$u_1, \dots, u_N$'nin $D_N^*$ yıldız sapması, noktalardan $[0, t)$ aralığında olanların oranı ile $t$ uzunluğu arasındaki mutlak farkın bütün $t$'ler üzerinden en küçük üst sınırıdır (@eq:erg-discrepancy). Bir dizi, ancak ve ancak $D_N^* \to 0$ ise eşit dağılımlıdır.

| $N$ | $100$ | $1000$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- |
| $n^2 \sqrt2$ için $D_N^*$ | $0.0748$ | $0.0195$ | $0.0064$ | $0.0029$ |
| $n \sqrt2$ için $D_N^*$ | $0.0147$ | $0.0017$ | $0.0003$ | $0.00003$ |
| $\frac{1}{\sqrt N}$ | $0.1$ | $0.0316$ | $0.01$ | $0.0032$ |

Bu tabloda karelerin sapması yaklaşık olarak $\frac{1}{\sqrt N}$ gibi azalır (@fig:uqe-weyl). Bunu ispatlamıyoruz ve Weyl teoremi bir hız vermez. T19, $\sqrt2$ gibi sayılar için hızı ele alır.

::: figure fig:uqe-weyl {fig=n16-uqe-weyl width=0.95}
Sol: $n \le 60$ için $n^2\sqrt2 \bmod 1$ noktaları, sıralarıyla çemberin kirişleriyle birleştirilmiş olarak. Sağ: $N$'nin $10^4$'e kadar değerleri için $n^2\sqrt2$ ile $n\sqrt2$'nin yıldız sapması, logaritmik ölçeklerde, kesikli $\frac{1}{\sqrt N}$ çizgisiyle birlikte.
:::

::: check chk:uqe-weyl
1. $p(n) = \frac{\sqrt2}{6} n^3$'e hangi $\alpha$ dönme sayısı karşılık gelir?
2. $\frac{n^3}{3} + n\sqrt5$, $1$ modülünde eşit dağılımlı mıdır? İspat hangi $s$'yi alır?
3. $n! \, e$ sayıları $1$ modülünde eşit dağılımlı değildir: en yakın tam sayıya uzaklıkları $0$'a yakınsar. Bu neden teoremle çelişmez?
:::
