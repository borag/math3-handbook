---
title: Çözümler
source: content/T1-elementary-number-theory/05-arithmetic-functions/solutions.md
source_hash: "49d960ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:arf-functions
1. $30 = 2 \cdot 3 \cdot 5$ için $\tau = 8$, $\sigma = 3 \cdot 4 \cdot 6 = 72$, $\mu = \lambda = -1$. $32 = 2^5$ için $\tau = 6$, $\sigma = 63$, $\mu = 0$, $\lambda = -1$. $45 = 3^2 \cdot 5$ için $\tau = 6$, $\sigma = 13 \cdot 6 = 78$, $\mu = 0$, $\lambda = -1$.
2. $k$ farklı asalın çarpımı için $\Omega(n) = k$ olur, dolayısıyla $\lambda(n) = (-1)^k = \mu(n)$. Ayrıca ancak ve ancak $n$ karesiz ise $\mu(n) \neq 0$ olur.
3. $n = 1$ ve asallar için. $a \geq 2$ olan $p^a$ için $\Lambda = \log p < \log n$ olur. Diğer durumlarda $\Lambda(n) = 0 < \log n$ olur.
:::

::: answer chk:arf-multiplicative
1. $1000 = 2^3 \cdot 5^3$ olduğundan $\tau(1000) = 4 \cdot 4 = 16$ ve $\sigma(1000) = 15 \cdot 156 = 2340$. $\sigma_2(12) = (1 + 4 + 16)(1 + 9) = 210$.
2. Evet, çünkü aralarında asal $m$ ve $n$ için $\omega(mn) = \omega(m) + \omega(n)$ olur. Tam çarpımsal değildir: $f(4) = 2$ ama $f(2)^2 = 4$.
3. Toplam, @thm:arf-multiplicative-sum gereğince çarpımsaldır ve $p^a$'daki değeri $1 + 1 = 2$ olur.
:::

::: answer chk:arf-perfect
1. $496 = 2^4 \cdot 31$ için $\sigma = 31 \cdot 32 = 992 = 2 \cdot 496$. $8128 = 2^6 \cdot 127$ için $\sigma = 127 \cdot 128 = 16\,256 = 2 \cdot 8128$.
2. $2^3 - 1 = 7$ ve $2^5 - 1 = 31$, $2^{15} - 1$'i böler. 7 ve $2^7 - 1 = 127$ ise $2^{21} - 1$'i böler.
3. İspat, $m$'nin $2^k - 1$ asalı olduğunu gösterir. Demek ki $m = 3$, $k = 2$ olur ve tek durum $n = 6$'dır.
:::

::: answer chk:arf-convolution
1. $(\mathrm{id} * \mathrm{id})(n) = \sum_{d \mid n} d \cdot (n/d) = n \, \tau(n)$, dolayısıyla 12'deki değer $12 \cdot 6 = 72$ olur.
2. $g(n) = -\sum_{d \mid n, d < n} g(d)$ bağıntısı $1, -1, -1, 0, -1, 1$ değerlerini verir. Bunlar $\mu$'nün değerleridir.
3. $f = \varepsilon$ ve $g(n) = n + 1$ alın. O zaman $f * g = g$ çarpımsal değildir.
:::

::: answer chk:arf-mobius
1. İlk toplam 0'dır, çünkü $60 > 1$. İkincisi, @prop:arf-phi-mobius gereğince $(\mu * \mathrm{id})(60) = \varphi(60) = 16$ olur.
2. $P_2(6) = 2^6 - 2^3 - 2^2 + 2 = 54$, dolayısıyla $54/6 = 9$ ilkel kolye vardır. Her biri en küçük döndürmesiyle yazılırsa bunlar $000001$, $000011$, $000101$, $000111$, $001011$, $001101$, $001111$, $010111$ ve $011111$'dir.
3. $N_5(2) = (25 - 5)/2 = 10$ ve $N_3(3) = (27 - 3)/3 = 8$.
:::

::: answer chk:arf-averages
1. $n = 1, \dots, 10$ için $\tau$ değerleri $1, 2, 2, 3, 2, 4, 2, 4, 3, 4$ olur ve toplamları $D(10) = 27$'dir. $s = 3$ ile: $2(10 + 5 + 3) - 9 = 27$.
2. $10 \log 10 = 23.03\ldots$, dolayısıyla sınırlar $13.03\ldots < 27 \leq 33.03\ldots$ olur.
3. $\Phi(10) = 1 + 1 + 2 + 2 + 4 + 2 + 6 + 4 + 6 + 4 = 32$ ve $C(10) = 63$. Böylece $C(10)/100 = 0.63$ olur, buna karşılık $6/\pi^2 = 0.6079\ldots$.
:::

## Alıştırmalar

::: solution exr:arf-compute
$210 = 2 \cdot 3 \cdot 5 \cdot 7$: $\tau = 16$, $\sigma = 3 \cdot 4 \cdot 6 \cdot 8 = 576$, $\varphi = 1 \cdot 2 \cdot 4 \cdot 6 = 48$, $\mu = 1$.

$1024 = 2^{10}$: $\tau = 11$, $\sigma = 2^{11} - 1 = 2047$, $\varphi = 512$, $\mu = 0$.

$2025 = 3^4 \cdot 5^2$: $\tau = 5 \cdot 3 = 15$, $\sigma = 121 \cdot 31 = 3751$, $\varphi = 54 \cdot 20 = 1080$, $\mu = 0$.
:::

::: solution exr:arf-sigma-odd
$\sigma$ çarpımsal olduğundan $\sigma(n)$, ancak ve ancak her $\sigma(p^a)$ çarpanı tek sayı ise tek sayıdır. $\sigma(2^a) = 2^{a+1} - 1$ tek sayıdır. Tek sayı olan $p$ için $\sigma(p^a)$, her biri tek sayı olan $a + 1$ terimin toplamıdır ve ancak ve ancak $a$ çift ise tek sayıdır. Demek ki $\sigma(n)$, ancak ve ancak $m$ tek sayı olmak üzere $n = 2^b m^2$ ise tek sayıdır: $b$ çift sayıysa bir kare, $b$ tek sayıysa bir karenin iki katı.
:::

::: solution exr:arf-convolution-12
$(\mu * \tau)(12)$ için $d = 1, 2, 3, 4, 6, 12$ olduğunda $\mu(d) \tau(12/d)$ terimleri $6, -4, -3, 0, 2, 0$ olur ve toplamları 1'dir. Bu, $\mu * \tau = \mu * \mathbf{1} * \mathbf{1} = \mathbf{1}$ ile uyuşur. $(\varphi * \sigma)(12)$ için terimler $28, 12, 14, 8, 6, 4$ olur ve toplamları 72'dir. Gerçekten de $\varphi * \sigma = \varphi * \mathbf{1} * \mathrm{id} = \mathrm{id} * \mathrm{id}$ olur, bu da $n \tau(n)$'dir; 4'te değeri 12, 3'te değeri 6'dır.
:::

::: solution exr:arf-amicable
$k \geq 2$ olduğundan $p$ ve $q$ asalları tek sayıdır ve $r$'den farklıdır, bu yüzden @prop:arf-tau-sigma-formulas önermesindeki formüller uygulanır. $p + 1 = 3 \cdot 2^{k-1}$, $q + 1 = 3 \cdot 2^k$ ve $r + 1 = 9 \cdot 2^{2k-1}$ olduğundan şu bulunur:
$$
\sigma(2^k p q) = (2^{k+1} - 1) \cdot 9 \cdot 2^{2k-1} = \sigma(2^k r) .
$$
Açarsak $pq + r = 9 \cdot 2^{2k} - 9 \cdot 2^{k-1} = 9 \cdot 2^{k-1}(2^{k+1} - 1)$ olur, dolayısıyla $2^k p q + 2^k r$, $\sigma$'nın bu ortak değeridir.

$k = 2$ için: $p = 5$, $q = 11$, $r = 71$, yani $(220, 284)$ ikilisi. $k = 4$ için: $p = 23$, $q = 47$, $r = 1151$, yani $(17\,296, 18\,416)$ ikilisi. $k = 3$ için: $p = 11$ ve $q = 23$ asaldır, ama $r = 287 = 7 \cdot 41$ asal değildir.
:::

::: solution exr:arf-inverse-completely
$f$ tam çarpımsal olsun. O zaman $f(d) f(n/d) = f(n)$ olur, dolayısıyla
$$
(f * \mu f)(n) = \sum_{d \mid n} f(d) \, \mu(n/d) f(n/d) = f(n) \sum_{d \mid n} \mu(n/d) = f(n) \, \varepsilon(n) = \varepsilon(n) .
$$
Tersine, $f * \mu f = \varepsilon$ ise $p^a$ noktasında yalnızca iki terim kalır: $f(p^a) - f(p^{a-1}) f(p) = 0$. Tümevarımla $f(p^a) = f(p)^a$ bulunur, yani $f$ tam çarpımsaldır. Son olarak $\lambda^{-1} = \mu \lambda = \mu^2$ olur, çünkü $\mu \neq 0$ olan yerlerde $\lambda = \mu$.
:::

::: solution exr:arf-liouville-sum
Toplam, çarpımsal bir fonksiyon olan $(\lambda * \mathbf{1})(n)$'dir. $p^a$ noktasında $1 - 1 + 1 - \dots + (-1)^a$ olur, bu da $a$ çift sayıysa 1, tek sayıysa 0'dır. Demek ki çarpım, $n$'deki her üs çift olduğunda, yani $n$ bir kare olduğunda 1, aksi halde 0 olur.
:::

::: solution exr:arf-tau-bound
Her $d < \sqrt{n}$ bölenini $n/d > \sqrt{n}$ ile eşleyin. Böyle $\sqrt{n}$'den az ikili vardır, $n$ kareyse bir de $\sqrt{n}$ böleni vardır, dolayısıyla $\tau(n) < 2\sqrt{n}$ olur.

$\tau(n)/n^{1/3}$, $n$ içindeki $p^a$'lar üzerinden $(a + 1)/p^{a/3}$ çarpımıdır. $p \geq 8$ için $p^{a/3} \geq 2^a \geq a + 1$ olur. $p = 2, 3, 5, 7$ için en büyük çarpanlar $2$, $3/9^{1/3} < 1.45$, $2/5^{1/3} < 1.17$ ve $2/7^{1/3} < 1.05$'tir ve çarpımları 4'ten küçüktür. Demek ki $n \geq 4^6 = 4096$ için $\tau(n) \leq 4n^{1/3} \leq \sqrt{n}$ olur. Arama, $\tau(n) > \sqrt{n}$ olan 52 tane $n$ değeri bulur ve en büyüğü $1260$'tır.
:::

::: solution exr:arf-even-perfect-digits
@thm:arf-euclid-euler ve @prop:arf-mersenne-prime-exponent gereğince $n = 2^{p-1}(2^p - 1)$ olur ve $p$ asaldır.

1. $p = 2$ için 6 bulunur. $2^j$'nin son basamakları $2, 4, 8, 6$ olarak döner. $p \equiv 1 \pmod 4$ için $n$, $6 \cdot 1$ gibi biter. $p \equiv 3 \pmod 4$ için $4 \cdot 7 = 28$ gibi biter.
2. $p = 3$ için $28 \equiv 1$ olur. $p \geq 5$ için $p \equiv 1$ ya da $5 \pmod 6$ olur ve $2^6 \equiv 1 \pmod 9$ olur. Böylece $n \equiv 1 \cdot 1$ ya da $n \equiv 16 \cdot 31 \equiv 7 \cdot 4 \equiv 1 \pmod 9$ bulunur.
:::

::: solution exr:arf-mu-floor
$\lfloor x/n \rfloor$ terimi, $nm \leq x$ olan $m \geq 1$ sayılarını sayar. $(n, m)$ ikililerini $k = nm$ çarpımına göre gruplayınca şu bulunur:
$$
\sum_{n \leq x} \mu(n) \Big\lfloor \frac{x}{n} \Big\rfloor = \sum_{k \leq x} \sum_{n \mid k} \mu(n) = \sum_{k \leq x} \varepsilon(k) = 1 .
$$
Son iddiadaki iki toplam da yalnızca $n \leq N = \lfloor x \rfloor$ değerlerini kullanır, bu yüzden $x = N$ alın. $\lfloor N/n \rfloor = N/n - \theta_n$ yazın; burada $0 \leq \theta_n < 1$ ve $\theta_1 = 0$. O zaman $N \sum_{n \leq N} \mu(n)/n = 1 + \sum_{n \leq N} \mu(n) \theta_n$ olur ve son toplamın mutlak değeri $N \geq 2$ için $N - 1$'den küçüktür. Demek ki $\big| \sum_{n \leq N} \mu(n)/n \big| \leq 1$ olur ve $N = 1$ için toplam 1'dir.
:::

::: solution exr:arf-irreducible
1. $n \leq 6$ için $N_2(n)$ değerleri $2, 1, 2, 3, 6, 9$'dur. $N_3(2) = 3$: $x^2 + 1$, $x^2 + x + 2$ ve $x^2 + 2x + 2$; bunlar 3 modülünde kökü olmayan monik ikinci derece polinomlardır.
2. $n N_p(n) = \sum_{d \mid n} \mu(d) p^{n/d}$ içinde $d = 1$ terimi $p^n$'dir. Diğer terimlerin üsleri farklıdır ve $n/d \leq n/2$ olur, dolayısıyla toplamlarının mutlak değeri en çok şudur:
$$
\sum_{j=1}^{\lfloor n/2 \rfloor} p^j < \frac{p^{\lfloor n/2 \rfloor + 1}}{p - 1} \leq 2 p^{n/2} ,
$$
burada $p/(p - 1) \leq 2$ kullanıldı. Demek ki $n N_p(n) > p^n - 2p^{n/2} = p^{n/2}(p^{n/2} - 2)$ olur ve bu $n \geq 2$ için en az 0'dır. $n = 1$ için $N_p(1) = p$. Böylece her $n$ için $N_p(n) \geq 1$ olur.
3. Aynı sınır $|n N_p(n)/p^n - 1| < 2 p^{-n/2}$ verir ve bu 0'a yakınsar.
:::

::: solution exr:arf-odd-perfect
1. $\sigma(p^a)/p^a = (p^{a+1} - 1)/(p^a (p - 1)) < p/(p - 1)$ olur ve $\sigma(n)/n$ çarpımsaldır.
2. $p/(p - 1)$, $p$ arttıkça azalır. Tek sayı olan en çok iki asal ile $\sigma(n)/n < \frac{3}{2} \cdot \frac{5}{4} = \frac{15}{8} < 2$ olur.
3. $p \geq 5$ ise çarpım en çok $\frac{5}{4} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{385}{240} < 2$ olur. Demek ki $p = 3$. $q \geq 7$ ise çarpım en çok $\frac{3}{2} \cdot \frac{7}{6} \cdot \frac{11}{10} = \frac{231}{120} < 2$ olur. Demek ki $q = 5$. Sonra $\frac{15}{8} \cdot \frac{r}{r - 1} > 2$ eşitsizliği $15r > 16r - 16$ verir, yani $r < 16$ olur ve $r$, 7, 11 ya da 13'tür.
:::

::: solution exr:arf-lambert
Formal kuvvet serileriyle çalışın. Aşağıdaki her katsayı sonlu bir toplamdır, çünkü $x^{mn}$'nin derecesi en az $m$ ve $n$'dir.

1. $F(x) = \sum_m \sum_n a_n x^{mn}$. $x^N$'nin katsayısı $mn = N$ olan ikilileri toplar, dolayısıyla $\sum_{n \mid N} a_n = (a * \mathbf{1})(N)$ olur.
2. $\sum_m \mu(m) F(x^m) = \sum_m \mu(m) \sum_k b_k x^{mk}$ olur ve $x^N$'nin katsayısı, @thm:arf-mobius-inversion gereğince $\sum_{m \mid N} \mu(m) b_{N/m} = (\mu * b)(N) = a_N$ olur.
3. $a = \mathbf{1}$ ile $f(x) = x/(1 - x)$ olur, dolayısıyla $F(x) = \sum_m x^m/(1 - x^m)$ ve $b = \mathbf{1} * \mathbf{1} = \tau$ olur. Aynı şekilde $\sum_m \varphi(m) x^m/(1 - x^m)$ içinde $x^N$'nin katsayısı $(\varphi * \mathbf{1})(N) = N$ olur ve $\sum_N N x^N = x/(1 - x)^2$ olur.
4. $a = \varepsilon$ alın; o zaman $f(x) = x$ ve $F(x) = \sum_m x^m = x/(1 - x)$ olur. 2. madde $x = \sum_m \mu(m) x^m/(1 - x^m)$ verir.
:::

::: solution exr:arf-dirichlet-divisor
1. $\lfloor x/d \rfloor = x/d - \theta_d$ yazın; burada $0 \leq \theta_d < 1$. O zaman $\sum_{d \leq s} \lfloor x/d \rfloor = x H(s) - \sum_{d \leq s} \theta_d$ olur ve @prop:arf-hyperbola, $|E_1| \leq 2s$ olmak üzere $D(x) = 2x H(s) - s^2 + E_1$ verir.
2. $\log s = \frac{1}{2} \log x + \log(1 - u)$ olur; burada $u = t/\sqrt{x} \leq 1/2$ ve $x \geq 4$. O zaman $\log(1 - u) = -u + \eta$ olur ve $|\eta| \leq u^2$ olduğundan $2x \log s = x \log x - 2t\sqrt{x} + E_2$ bulunur; burada $|E_2| = 2x|\eta| \leq 2t^2$. $\eta$ sınırı seriden çıkar: $|\log(1 - u) + u| \leq \frac{u^2}{2}(1 + u + u^2 + \dots) \leq u^2$.
3. $H(s) = \log s + \gamma + \delta(s)$ ve $s^2 = x - 2t\sqrt{x} + t^2$ ile şu bulunur:
$$
D(x) = x \log x + (2\gamma - 1) x + E_2 + 2x \delta(s) - t^2 + E_1 .
$$
$\pm 2t\sqrt{x}$ terimleri birbirini götürür. Şimdi $|E_2| + t^2 < 3$, $|E_1| \leq 2\sqrt{x}$ ve $|2x\delta(s)| \leq 2x/s \leq 4\sqrt{x}$ olur, çünkü $x \geq 4$ için $s \geq \sqrt{x} - 1 \geq \sqrt{x}/2$. $3 \leq 1.5\sqrt{x}$ olduğundan hata en çok $7.5\sqrt{x}$ olur, yani $C = 8$ işe yarar.
:::

::: solution exr:arf-abundant-compute
Bir diziyi @alg:arf-sieve ile ya da her $d$'yi katlarına ekleyerek $\sigma(n)$ değerleriyle doldurun ve $\sigma(n) > 2n$ olan $n$'leri tutun. $k = 2, \dots, 5$ için $10^k$'nin altındaki bol sayıların sayısı $21$, $245$, $2487$ ve $24\,794$'tür, dolayısıyla oran $0.248$ civarına yerleşir. Tek sayı olanlar 945, 1575, 2205 ile başlar.
:::
