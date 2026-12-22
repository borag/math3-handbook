---
title: Çözümler
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/solutions.md
source_hash: "616a1acb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cheb-counting
1. $\pi(50) = 15$. $\theta(12) = \log(2 \cdot 3 \cdot 5 \cdot 7 \cdot 11) = \log 2310$ ve $\psi(12) = \log(2^3 \cdot 3^2 \cdot 5 \cdot 7 \cdot 11) = \log 27\,720$.
2. $n = 6$ ile: $722, 723, 724, 725, 726$. Beş sayılık en küçük dizi $24, 25, 26, 27, 28$'dir ve 23 ile 29 asalları arasında yer alır.
3. $\psi(x) - \theta(x)$, $k \geq 2$ olan ve $p^k \leq x$ koşulunu sağlayan asal kuvvetleri üzerinden $\log p$ toplamıdır. Böyle bir $p$ için $p \leq \sqrt x$ olur, bu yüzden bu asalların sayısı en çok $\sqrt x$'tir. Her birinin $x$'e kadar en çok $\log x/\log p$ kuvveti vardır, bu yüzden her biri en çok $\log x$ katkı yapar.
:::

::: answer chk:cheb-legendre-formula
1. $33 + 11 + 3 + 1 = 48$. 3 tabanında $100 = 10201_3$ olur, bu yüzden $s_3(100) = 4$ ve $(100 - 4)/2 = 48$.
2. $v_5(1000!) = 200 + 40 + 8 + 1 = 249$ ve $v_2$ daha büyüktür, bu yüzden 249 sıfır vardır.
3. $16 + 16 = 10000_2 + 10000_2$ işleminde bir elde vardır, bu yüzden $v_2\binom{32}{16} = 1$. $9 + 9 = 100_3 + 100_3 = 200_3$ işleminde elde yoktur, bu yüzden $v_3\binom{18}{9} = 0$.
:::

::: answer chk:cheb-central
1. $184\,756 = 2^2 \cdot 11 \cdot 13 \cdot 17 \cdot 19$. (1) $2^2 \leq 20$. (2) $\sqrt{20}$'den büyük asallar en çok bir kez görünür. (3) $(10, 20]$ aralığındaki asallar 11, 13, 17 ve 19'dur, her biri bir kez. (4) 7 asalı $(20/3, 10]$ aralığındadır ve bölmez.
2. $\binom{2n}{n} = \binom{2n - 1}{n - 1} + \binom{2n - 1}{n} = 2\binom{2n - 1}{n - 1}$, çünkü iki terim simetriyle eşittir.
3. Yalnızca $p \leq 10$ olan asallar birden fazla kez görünebilir. Kummer teoremine göre $v_2 = 3$, $v_3 = 4$, $v_5 = 0$ ve $v_7 = 0$. Yani 2 ve 3.
:::

::: answer chk:cheb-bounds
1. $n = 100$ için: $7.5 \leq 25 < 86.9$. $n = 1000$ için: $50.2 \leq 168 < 579.1$.
2. $\binom{3}{1} = 3 \leq 4$, $\binom{5}{2} = 10 \leq 16$ ve $\binom{7}{3} = 35 \leq 64$.
3. $\pi(n)/n < 4/\log n$ ve $4/\log n \to 0$.
:::

::: answer chk:cheb-bertrand
1. 11, 101 ve 1009.
2. 1259, 2503 ve 5003. Her biri asaldır ve $1259 < 1262$, $2503 < 2518$ ve $5003 < 5006$.
3. Teoremi $n = 10^{d - 1}$ ile uygulayın. Asal $(10^{d - 1}, 2 \cdot 10^{d - 1}]$ aralığında yer alır ve bu sayıların $d$ basamağı vardır.
:::

::: answer chk:cheb-reciprocals
1. $\sum_{p \leq 30} 1/p = 1.533$, oysa $\log \log 30 - 1 = 0.224$ ve $\log \log 30 + M = 1.486$.
2. Çarpım $1/P(x)$'tir ve ispat $P(x) > \log x$ olduğunu gösterir.
3. $n = p$ için her terim en çok $1/n^2$'dir ve $\sum 1/n^2$ yakınsar.
:::

::: answer chk:cheb-progressions
1. $\Phi_3 = x^2 + x + 1$, $\Phi_6 = x^2 - x + 1$ ve $\Phi_8 = x^4 + 1$; dereceleri $2 = \varphi(3)$, $2 = \varphi(6)$ ve $4 = \varphi(8)$'dir.
2. $\Phi_6(2) = 3$ ve $\Phi_6(5) = 21 = 3 \cdot 7$. 7 asalı $\equiv 1 \pmod 6$'dır. 3 asalı değildir ama $n = 6$'yı böler ve @prop:cheb-cyclotomic-divisors önermesi bu tür asalları dışarıda bırakır.
3. $P = 4$ ve $\Phi_4(4) = 17$, yani $\equiv 1 \pmod 4$ olan bir asal.
:::

## Alıştırmalar

::: solution exr:cheb-small-values
$\pi(30) = 10$. $\theta(30) = \log(2 \cdot 3 \cdots 29) = \log 6\,469\,693\,230$. $k \geq 2$ olan ve $p^k \leq 30$ koşulunu sağlayan asal kuvvetleri $4, 8, 16, 9, 27, 25$'tir, bu yüzden $\psi(30) = \log(2^4 \cdot 3^3 \cdot 5^2 \cdot 7 \cdot 11 \cdots 29) = \log 2\,329\,089\,562\,800$. En küçük ortak kat her asalı 30'u aşmayan en yüksek kuvvetiyle içerir ve bu aynı çarpımdır.
:::

::: solution exr:cheb-legendre-guess
$x = 10^3$, $10^6$ ve $10^9$ için $x/\log x$ değerleri $145$, $72\,382$ ve $48\,254\,942$'dir, Legendre formülü ise $172$, $78\,543$ ve $50\,917\,519$ verir. Gerçek değerler 168, 78 498 ve 50 847 534'tür. Legendre formülü daha yakındır. $10^9$'da $\%0.14$ fazladır, $x/\log x$ ise $\%5.1$ eksiktir.
:::

::: solution exr:cheb-factorial-zeros
@chk:cheb-legendre-formula çözümünden, $1000!$ sayısı 249 sıfırla biter. Sonra, $v_7(1000!) = 142 + 20 + 2 = 164$. 7 tabanında $1000 = 2626_7$ olur, bu yüzden $s_7(1000) = 16$ ve $(1000 - 16)/6 = 164$.
:::

::: solution exr:cheb-legendre-digits
@thm:cheb-legendre-formula teoreminde $p = 2$ yazın. $n \geq 1$ için $s_2(n) \geq 1$ olduğundan $v_2(n!) \leq n - 1 < n$. $v_2(n!) = n - 1$ eşitliği $s_2(n) = 1$ demektir, yani $n$'nin ikili gösteriminde yalnızca bir basamak 1'dir ve $n$, 2'nin bir kuvvetidir.
:::

::: solution exr:cheb-kummer-rows
@prop:cheb-kummer gereğince, $k + (n - k)$ toplamında 2 tabanında elde yoksa $\binom{n}{k}$ tek sayıdır. Bu, ancak ve ancak $k$'nin ikili gösteriminde 1 olan basamaklar $n$'nin 1 olan basamakları arasında ise gerçekleşir ve o zaman $n - k$ öbürlerini taşır. Yani tek sayı olan elemanlar, $n$'nin 1 olan $s_2(n)$ basamağının alt kümelerine karşılık gelir ve bunlar $2^{s_2(n)}$ tanedir. Bütün elemanlar ancak ve ancak $2^{s_2(n)} = n + 1$, yani $n = 2^m - 1$ ise tek sayıdır. $30 = 11110_2$ satırında 16 eleman, $31 = 11111_2$ satırında 32 eleman tek sayıdır.
:::

::: solution exr:cheb-central-lower
$n = 1$ için iki taraf da 2'dir. Ardışık terimlerin oranı $\binom{2n + 2}{n + 1}/\binom{2n}{n} = (2n + 1)(2n + 2)/(n + 1)^2 = 2(2n + 1)/(n + 1)$'dir. Bunun en az $4\sqrt n/\sqrt{n + 1}$ olması yeter, yani $(2n + 1)^2 \geq 4n(n + 1)$, bu da $1 \geq 0$ demektir. Sınır, $4^n/(2n)$ sınırının $\sqrt n$ katıdır, yani ondan daha iyidir.
:::

::: solution exr:cheb-lcm
$p$'nin $\operatorname{lcm}(1, \dots, n)$ içindeki üssü, $p^k \leq n$ olan en büyük $k$'dir; bu da $p^k \leq n$ olan $k \geq 1$ tam sayılarının adedidir. Yani $\log \operatorname{lcm}(1, \dots, n) = \sum_p \sum_{p^k \leq n} \log p = \psi(n)$. @prop:cheb-central-primes önermesinin 1. maddesi gereğince $N = \binom{2n}{n}$ için $p^{v_p(N)} \leq 2n$ olur, bu yüzden $v_p(N)$ en çok $p$'nin $\operatorname{lcm}(1, \dots, 2n)$ içindeki üssü kadardır. Dolayısıyla $N$ onu böler ve @prop:cheb-central-bounds önermesi gereğince $\psi(2n) \geq \log N \geq n \log 4 - \log 2n$ olur.
:::

::: solution exr:cheb-theta-pi
@chk:cheb-counting çözümüne göre $\theta(x) \leq \psi(x) \leq \theta(x) + \sqrt x \log x$ ve $\sqrt x \log x / x \to 0$. Yani ancak ve ancak $\psi(x)/x \to 1$ ise $\theta(x)/x \to 1$ olur. Sonra, $\theta(x) \leq \pi(x) \log x$. Öbür yönde ipucu şunu verir:
$$
\frac{\theta(x)}{x} \geq (1 - \varepsilon) \Big( \frac{\pi(x) \log x}{x} - \frac{\log x}{x^{\varepsilon}} \Big) ,
$$
ve $\log x / x^\varepsilon \to 0$. $\pi(x) \log x/x \to 1$ ise $\limsup \theta(x)/x \leq 1$ ve her $\varepsilon$ için $\liminf \theta(x)/x \geq 1 - \varepsilon$ olur, bu yüzden $\theta(x)/x \to 1$. $\theta(x)/x \to 1$ ise $\liminf \pi(x) \log x/x \geq 1$ ve her $\varepsilon$ için $\limsup \pi(x)\log x/x \leq 1/(1 - \varepsilon)$ olur.
:::

::: solution exr:cheb-nth-prime
$p = p_k$ yazın, yani $\pi(p) = k$. @thm:cheb-bounds teoremindeki üst sınır $k < 4p/\log p$ verir. $p \geq k$ olduğundan $p > \frac14 k \log p \geq \frac14 k \log k$. Alt sınır, $c = \frac12 \log 2$ ile $k \geq c\, p/\log p$ verir. $\log p \leq \sqrt p$ olduğundan $p/\log p \geq \sqrt p$, bu yüzden $\sqrt p \leq k/c$ ve $\log p \leq 2 \log(k/c)$. Sonra $p \leq (k/c) \log p \leq (2k/c) \log(k/c)$ ve $k \geq 2$ için $\log(k/c) \leq \log k + \log(1/c) \leq 3 \log k$. Yani $b = 6/c$ işe yarar.
:::

::: solution exr:cheb-factorial-square
$m \geq 1$ olmak üzere $n = 2m$ ya da $n = 2m + 1$ yazın. @thm:cheb-bertrand teoremi gereğince $m < p \leq 2m \leq n$ olan bir $p$ asalı vardır. Bu durumda $p \geq m + 1 > n/2$, yani $2p > n$ ve $v_p(n!) = 1$. 1 üssü tek sayıdır, bu yüzden $n!$ bir tam kare değildir.
:::

::: solution exr:cheb-harmonic-integer
@exr:cheb-factorial-square çözümündeki gibi, $n/2 < p \leq n$ olan bir $p$ asalı vardır. $n$'ye kadar $p$'nin ondan başka katı yoktur. $L = \operatorname{lcm}(1, \dots, n)$ olsun, yani $v_p(L) = 1$. $L \cdot H(n) = \sum_{k \leq n} L/k$ toplamında $k \neq p$ olan her terim $p$'nin katıdır, $L/p$ terimi ise değildir. Yani $p \nmid L \cdot H(n)$. $H(n)$ bir tam sayı olsaydı, $L \cdot H(n)$ sayısı $L$'nin katı, dolayısıyla $p$'nin katı olurdu.
:::

::: solution exr:cheb-erdos-reciprocals
$N$'ye kadar $p_i$ ile bölünebilen sayıların adedi $\lfloor N/p_i \rfloor \leq N/p_i$'dir. $i > k$ üzerinden toplarsak, $N/2$'den az sayı böyle bir çarpana sahiptir. $n \leq N$ olan öbür her sayı, $r$ karesiz olmak üzere $n = r s^2$ biçimindedir. $r$ çarpanı $p_1, \dots, p_k$ asallarından bazılarının çarpımıdır, bu da en çok $2^k$ seçenek verir ve $s \leq \sqrt N$. Yani böyle en çok $2^k \sqrt N$ sayı vardır. Dolayısıyla $N < N/2 + 2^k \sqrt N$, yani $\sqrt N < 2^{k + 1}$. $N = 4^{k + 1}$ için bu yanlıştır.
:::

::: solution exr:cheb-cyclotomic-compute
$\Phi_8 = x^4 + 1$, $\Phi_9 = x^6 + x^3 + 1$, $\Phi_{10} = x^4 - x^3 + x^2 - x + 1$ ve $\Phi_{12} = x^4 - x^2 + 1$. Sonra $\Phi_3(x^3) = x^6 + x^3 + 1 = \Phi_9(x)$ ve $\Phi_5(-x) = x^4 - x^3 + x^2 - x + 1 = \Phi_{10}(x)$.
:::

::: solution exr:cheb-run-proof
$n = 4$ için $P = 4$ olur ve $\Phi_4(4) = 17$. $\{17\}$ listesiyle $P = 68$ ve $\Phi_4(68) = 4625 = 5^3 \cdot 37$. 5 ile 37'nin ikisi de $\equiv 1 \pmod 4$'tür ve yenidir. $n = 3$ için $\Phi_3(3) = 13$. $n = 5$ için $\Phi_5(5) = 781 = 11 \cdot 71$ ve ikisi de $\equiv 1 \pmod 5$'tir.
:::

::: solution exr:cheb-five-mod-six
$p_1, \dots, p_r$ sayıları $\equiv 5 \pmod 6$ olan asallar olsun ve $N = 6 p_1 \cdots p_r - 1$ olsun. O zaman $N \equiv 5 \pmod 6$, yani $N$ tek sayıdır ve 3'ün katı değildir. $N$'nin her asal çarpanı $\equiv 1$ ya da $5 \pmod 6$'dır. Hepsi $\equiv 1$ olsaydı $N \equiv 1$ olurdu. Yani bir $q \equiv 5 \pmod 6$ asal çarpanı vardır ve $N \equiv -1 \pmod{p_i}$ olduğundan $q \neq p_i$. $1 \pmod 6$ sınıfında ise $\equiv 1 \pmod 6$ olan bir sayı, $25 = 5 \cdot 5$ örneğindeki gibi $\equiv 5 \pmod 6$ olan asalların çarpımı olabilir, bu yüzden istenen sınıftan bir çarpan zorunlu olmaz.
:::

::: solution exr:cheb-chebyshev-source
@ex:arf-mangoldt-inversion örneği gereğince $\log m = \sum_{d \mid m} \Lambda(d)$. Yani $T(x) = \sum_{m \leq x} \sum_{d \mid m} \Lambda(d)$. $dn \leq x$ olan $(d, n)$ ikililerini önce $n$'ye göre sayarsak $T(x) = \sum_{n \leq x} \psi(x/n)$ bulunur. Sonra $U(x) = \sum_n c_n \psi(x/n)$, burada $c_n = 1 + [30 \mid n] - [2 \mid n] - [3 \mid n] - [5 \mid n]$. $c_n$'nin kısmi toplamları 0 ya da 1'dir; $n \leq 5$ için 1, $n = 6$ için 0'dır. $\psi(x/n)$, $n$ arttıkça azaldığından kısmi toplama $\psi(x) - \psi(x/6) \leq U(x) \leq \psi(x)$ verir. Stirling formülü $T(x) = x \log x - x + O(\log x)$ verir. $x \log x - x$ içindeki terimler birbirini götürür, çünkü $1 + \frac{1}{30} - \frac12 - \frac13 - \frac15 = 0$, kalan ise $A = 0.92129$ ile $Ax + O(\log x)$'tir. Yani $\psi(x) \geq U(x) \geq Ax - O(\log x)$. Ayrıca $\psi(x) - \psi(x/6) \leq Ax + O(\log x)$. Bunu $x, x/6, x/36, \dots$ noktalarında toplamak $\psi(x) \leq \frac65 Ax + O(\log^2 x)$ verir ve $\frac65 A = 1.10555$ [@chebyshev1852].
:::

::: solution exr:cheb-gaps-compute
$\pi(10^9) = 50\,847\,534$ ve paketin testi bunu birkaç saniyede kontrol eder. $10^6$'nın altındaki en uzun boşluk 114'tür, 492 113'ten 492 227'ye. En büyük oran $(1361 - 1327)/1327 = 34/1327 \approx 0.026$'dır. Bertrand, 1'e kadar bir orana izin verir, bu yüzden bu aralıkta sınır keskin olmaktan çok uzaktır.
:::
