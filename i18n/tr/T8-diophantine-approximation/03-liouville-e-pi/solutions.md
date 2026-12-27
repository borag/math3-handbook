---
title: Çözümler
source: content/T8-diophantine-approximation/03-liouville-e-pi/solutions.md
source_hash: "8fa5b323"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dliu-opening
1. Bu kesir $\frac{110001}{10^6}$ kesridir, yani ilk üç terimin toplamıdır. Hata, serinin geri kalanıdır: $10^{-24} + 10^{-120} + \dots$. Bu yüzden hata $10^{-24}$'ten biraz büyüktür.
2. Derecesi $d$ olan irrasyonel bir cebirsel sayı, teorem gereğince $\mu(\xi) \leq d$ eşitsizliğini sağlar. Buna göre $2$ derecesi dışlanır. $1$ derecesi de dışlanır, çünkü bir rasyonel sayı için $\mu = 1$ olur. $3$ ve daha büyük dereceler hakkında hiçbir şey söylenmez.
3. Yalnızca $(0, 0)$ için. $a_0 + a_1\xi_1 = 0$ ve $a_1 \neq 0$ olsaydı $\xi_1$ rasyonel olurdu. $a_1 = 0$ ise $a_0 = 0$ verir.
:::

::: answer chk:dliu-set
1. Liouville sayısının tanımı $0 < \lvert\xi - p/q\rvert$ koşulunu ister. Merkezler de alınsaydı her rasyonel sayı bütün $U_n$ kümelerine ait olurdu.
2. Bir aralık bir rasyonel sayı içerir. Bir $a/b$ rasyonel sayısı da bütün $p/q \neq \frac ab$ için $\lvert\frac ab - \frac pq\rvert \geq \frac{1}{bq}$ eşitsizliğini sağlar, bu yüzden bir Liouville sayısı değildir. İkinci neden: bir aralığın ölçüsü pozitiftir.
3. Her ikisi için de evet. Üç sayı için teoremi $x - L$ sayısına uygulayın. Bir fark için $x = u + v = u - (-v)$ yazın. $v$ bir Liouville sayısıysa $-v$ de bir Liouville sayısıdır.
:::

::: answer chk:dliu-measure
1. İspat, $r^{n(1-\varepsilon)} \leq \frac{1}{2q}$ koşulunu sağlayan en küçük $n$'yi alır. Büyük $q$ için bu $n$, $n_0$'dan büyüktür ve orada $\lvert l_n\rvert$ için $r^{n(1+\varepsilon)}$ alt sınırı pozitiftir.
2. $\mu(\xi) \leq 1 + \frac{\log1000}{\log10} = 4$.
3. $\lvert\sqrt2 - p/q\rvert < 1$ olsun. O zaman $\lvert\sqrt2 + p/q\rvert < 2\sqrt2 + 1 < 4$ olur. $\sqrt2$ irrasyonel olduğu için iki sayının çarpımı $\lvert2q^2 - p^2\rvert/q^2 \geq 1/q^2$ eşitsizliğini sağlar. Demek ki hata $\frac{1}{4q^2}$'den büyüktür. Hata en az $1$ ise bu yine doğrudur. Böylece $c = \frac14$ işe yarar.
:::

::: answer chk:dliu-hermite
1. $F(x) = x^2 + 2x + 2$ ve $I(t) = 2e^t - t^2 - 2t - 2$.
2. Burada $f(x) = x - 1$ ve $F(x) = x$ olur. Buna göre $Q = 0$ ve $P_1 = 1$, ayrıca $Qe - P_1 = -1$ olur. Madde 3'teki sınır $e$'dir. Küçük bir $s$ yararlı bir şey vermez.
3. $m = 2$ için $s$ modülüne göre $Q \equiv 2^s$ olur. Buna göre $s \nmid Q$ olması ancak ve ancak $s \nmid 2^s$ ise, yani $s$'nin tek sayı olan bir asal çarpanı varsa doğrudur. $s$, $2$'nin bir kuvvetiyse $s \mid Q$ olur.
:::

::: answer chk:dliu-e
1. $p > m$ koşulu $p \nmid m!$ sonucunu, $p > \lvert a_0\rvert$ koşulu da $p \nmid a_0$ sonucunu verir. Her ikisi de “$N$, $0$ değildir” adımında kullanılır.
2. $e$'ye bölün. Yeni $a_1 + a_2e + \dots + a_me^{m-1} = 0$ bağıntısının sabit terimi $a_1 \neq 0$'dır. $m = 1$ ise bağıntı $a_1 = 0$ der ve bu yanlıştır.
3. Evet. $e^2$ için bir bağıntı, $e$ için yalnızca çift kuvvetler içeren bir bağıntıdır. Bu yüzden $e^2$ cebirsel değildir.
:::

::: answer chk:dliu-pi
1. Boş alt kümenin toplamı $0$'dır, bu yüzden $A \geq 1$ olur. $J/(p-1)!$ tam sayısı $p$ modülüne göre $-A\,l^{np-1}h(0)^p$ sayısına denktir. $A = 0$ olsaydı bu $0$ olurdu ve hiçbir sonuç çıkmazdı.
2. Adım 3. $F(i\pi)$ sayısı yalnızca $i\pi$'nin tam sayı katsayılı bir polinomudur. Genel olarak bir tam sayı değildir. Bütün $\beta_j$'ler üzerinden alınan simetrik toplam ise bir tam sayıdır.
3. Her ikisi de aşkındır. $\sqrt\pi$ cebirsel ise karesi olan $\pi$ de cebirseldir. $\pi^2 + \pi = a$ cebirsel ise $\pi$, $x^2 + x - a$ polinomunun bir köküdür. Bu polinomun katsayıları cebirseldir, bu yüzden kökleri de cebirseldir.
:::

::: answer chk:dliu-zeta-two
1. @lem:dliu-sequence ispatının Durum 2'sinde $p/q$ kesri $a_n/b_n$'ye eşittir. O zaman $\zeta(2)$'yi $p/q$'dan uzak tutan yalnızca formun bir alt sınırıdır. Limit, aynı $\delta$ tabanıyla bir alt sınır ve bir üst sınır verir.
2. $(1-2x)(1-y) = 1 - y - 2x + 2xy$ açılımını yaparız. $1$, $y$, $x$ ve $xy$'nin her birinin $1 - xy$'ye bölümünün integralleri sırasıyla $\zeta(2)$, $1$, $1$ ve $\zeta(2) - 1$'dir. Buna göre $I_1 = \zeta(2) - 1 - 2 + 2(\zeta(2) - 1) = 3\zeta(2) - 5$ olur.
3. Tam sayı katsayılı formların büyüklüğü $e^{-(\Lambda-D)n(1+o(1))}$'dir, burada $D = 2 \cdot 1.1056$'dır. Bu formlar yalnızca $D < \Lambda = 2.4060\ldots$ ise $0$'a yakınsar.
:::

::: answer chk:dliu-classes
1. Bu bir A-sayısıdır. Liouville teoremi $\mu(\xi) \leq 2$ verir ve $\mu(\xi) \geq 2$ her irrasyonel sayı için geçerlidir. Buna göre $w_1(\xi) = 2 - 1 = 1$ olur.
2. Hayır. $w_1(\pi) = \mu(\pi) - 1 \leq 48.4$ olur. Bu, daha yüksek dereceli polinomlar hakkında hiçbir şey söylemez.
3. Hayır. $L + e$, tam sayı katsayılı bir $R \neq 0$ polinomunun kökü olsaydı $P(x, y) = R(x + y)$, $L$ ile $e$ arasında bir polinom denklemi olurdu. O zaman her ikisi de aynı sınıfta olurdu. Ama $L$ bir U-sayısı, $e$ ise bir S-sayısıdır.
:::

## Alıştırmalar

::: solution exr:dliu-digits
$2L = \sum_{k \geq 1}2 \cdot 10^{-k!}$ sayısını alın. Toplamı $k = n$'den sonra kesin. Bu, paydası $q = 10^{n!}$ olan bir kesir verir. Hata pozitiftir ve $3 \cdot 10^{-(n+1)!}$'den küçüktür. $(n+1)! = n \cdot n! + n!$ olduğu için bu sayı $3 \cdot 10^{-n!}q^{-n} < q^{-n}$ olur. Bu, her $n \geq 1$ için geçerlidir, bu yüzden $2L$ bir Liouville sayısıdır.
:::

::: solution exr:dliu-linear
Özdeşlikle: $F(x) = x + 1$, bu yüzden $I(t) = e^tF(0) - F(t) = e^t - t - 1$ olur. Doğrudan, kısmi integrasyonla:
$$ \int_0^te^{t-u}u\,du = \bigl[-e^{t-u}u\bigr]_0^t + \int_0^te^{t-u}\,du = -t + (e^t - 1) . $$
:::

::: solution exr:dliu-e-squared
$a$ ve $b$ pozitif tam sayılar olmak üzere $e^2 = a/b$ olduğunu varsayalım. $m = 2$ ile $p > 2$ ve $p > a$ koşullarını sağlayan bir $s = p$ asalını alın. $N = bP_2 - aQ$ olsun. Önermenin 1. maddesi gereğince $p \mid P_2$, 2. maddesi gereğince de $p$ modülüne göre $Q \equiv 2^p$ olur. Buna göre $N \equiv -a2^p \not\equiv 0$ ve $N \neq 0$ olur. Ama $a = be^2$ olduğu için $N = b(P_2 - Qe^2)$'dir. Bu sayı 3. madde gereğince $p \to \infty$ iken $0$'a yakınsar. Büyük bir $p$ için $0 < \lvert N\rvert < 1$ elde ederiz ve bu bir çelişkidir.
:::

::: solution exr:dliu-shift
$\xi \in \mathcal{L}$ olsun, $a$ ve $b \geq 1$ tam sayılar olsun. $N \geq 1$ olsun. Bir $n \geq N + N\log_2b$ ve $q \geq 2$ ile $0 < \lvert\xi - p/q\rvert < q^{-n}$ koşullarını sağlayan bir kesir seçin. O zaman şu olur:
$$ \Bigl\lvert\Bigl(\xi + \frac ab\Bigr) - \frac{bp + aq}{bq}\Bigr\rvert = \Bigl\lvert\xi - \frac pq\Bigr\rvert < q^{-n} \leq (bq)^{-N} , $$
çünkü $q^{n-N} \geq 2^{N\log_2b} = b^N$'dir. $bq$ paydası en az $2$'dir ve hata $0$ değildir. Bu yüzden $\xi + \frac ab$ bir Liouville sayısıdır.
:::

::: solution exr:dliu-tree
$c_k \in \{1, 2\}$ sayılarının bir $c = (c_1, c_2, \dots)$ dizisi için $\xi_c = \sum_kc_k10^{-k!}$ olsun. Bu diziler bir ağacın sonsuz yollarıdır: $k$ düzeyinde her yol sola ($1$) ya da sağa ($2$) gider. @exr:dliu-digits alıştırmasındaki gibi, $k = n$'den sonra kesmenin hatası pozitiftir ve $3 \cdot 10^{-(n+1)!} < q^{-n}$'den küçüktür. Bu yüzden her $\xi_c$ bir Liouville sayısıdır.

Farklı yollar farklı sayılar verir, çünkü $\xi_c$'nin ondalık basamakları yalnızca $0, 1, 2$'dir ve bir sayının, $9$ rakamlarından oluşan bir kuyruğu olmayan en çok bir açılımı vardır. $c^{(1)}, c^{(2)}, \dots$ dizisinin bütün yolların bir listesi olduğunu varsayalım. $c_k = 3 - c^{(k)}_k$ olsun. Bu yol, listedeki $k$. yoldan $k$ düzeyinde farklıdır, bu yüzden listede yoktur. Demek ki yolların kümesi sayılamazdır, $\mathcal{L}$ de sayılamazdır.
:::

::: solution exr:dliu-product
$x > 0$ olsun. $t \mapsto x/t$ dönüşümü $(0, \infty)$ aralığının bir homeomorfizmasıdır. $G = \mathcal{L} \cap (0, \infty)$ kümesi, $(0, \infty)$ içinde açık ve yoğun olan $U_n \cap (0, \infty)$ kümelerinin kesişimidir. Dönüşüm bunları yoğun açık kümelere götürür, bu yüzden $\{x/t : t \in G\}$ de $(0, \infty)$ aralığının yoğun açık alt kümelerinin sayılabilir bir kesişimidir. $\mathbb{R}$'ye homeomorf olan $(0, \infty)$ açık aralığı için Baire teoremi gereğince iki kümenin ortak bir $u$ noktası vardır. O zaman $u$ ve $v = x/u$ Liouville sayılarıdır ve $uv = x$ olur.
:::

::: solution exr:dliu-rational-powers
$e^{a/b}$'nin rasyonel olduğunu varsayalım. O zaman $b$. kuvveti de rasyoneldir ve $C$ ile $D$ pozitif tam sayılar olmak üzere $e^a = C/D$ olur. Bir $p$ asalı için $f(x) = x^{p-1}(x-a)^p$ olsun. @lem:dliu-hermite-identity gereğince şu olur:
$$ N = \frac{C\,F(0) - D\,F(a)}{(p-1)!} = \frac{D\,I(a)}{(p-1)!} . $$
@lem:dliu-factorials gereğince $p!$, $F(a)$'yı böler. Ayrıca @prop:dliu-hermite-fractions ispatındaki gibi, $F(0)/(p-1)!$ bir tam sayıdır ve $p$ modülüne göre $(-a)^p$'ye denktir. Buna göre $p$ modülüne göre $N \equiv C(-a)^p$ olur ve $p > a$ ile $p > C$ ise $N \neq 0$ olur. $[0, a]$ üzerinde $\lvert f\rvert \leq a^{2p-1}$'dir, bu yüzden $\lvert N\rvert \leq Da\,e^aa^{2p-1}/(p-1)!$ olur. Bu, $p \to \infty$ iken $0$'a yakınsar ve bu bir çelişkidir.
:::

::: solution exr:dliu-degree-two
$g(x) = x(x-1)(x-2)$ olsun. $x = 1 + y$ ile bu $y^3 - y$ olur ve $[-1, 1]$ üzerinde en büyük mutlak değerini $y^2 = \frac13$ iken alır. Bu değer $M = \frac{2}{3\sqrt3} = 0.3849\ldots$ sayısıdır. $m = 2$ ve $s = p$ için fonksiyon $f = g^{p-1} \cdot (x-1)(x-2)$'dir ve $[0, 2]$ üzerinde $0 \leq \lvert(x-1)(x-2)\rvert \leq 2$ olur. Buna göre orada $\lvert f\rvert \leq 2M^{p-1}$ olur.

$N = a_0Q + a_1P_1 + a_2P_2$ olsun ve $a_0 + a_1e + a_2e^2 = 0$ olduğunu varsayalım. @eq:dliu-e-small eşitsizliğindeki gibi, ama $\lvert f\rvert$ için bu daha iyi sınırla, şunu buluruz:
$$ \lvert N\rvert \leq 10(e + 2e^2)\,\frac{2M^{p-1}}{(p-1)!} . $$
İlk çarpan $175$'ten küçüktür. Sağ taraf $p = 5$ için $0.33$'ten, $p = 7$ için $0.002$'den küçüktür. Buna göre her iki durumda da $N = 0$ olur. Ama $p > m = 2$ olmak üzere, $p$ modülüne göre $N \equiv a_02^p$'dir. $0 < \lvert a_0\rvert \leq 10$ olduğu için $a_0$ sayısı $35$'e bölünmez. Demek ki $5$ ve $7$ asallarından biri $a_0$'ı bölmez ve bu asal için $N \neq 0$ olur. Bu bir çelişkidir.
:::

::: solution exr:dliu-sine
$\sin1$'in cebirsel olduğunu varsayalım. O zaman $\cos1 = \sqrt{1 - \sin^21}$ cebirseldir, $e^i = \cos1 + i\sin1$ de cebirseldir. Buna göre $a_k$ tam sayılarıyla bir $\sum_{k=0}^{m}a_ke^{ik} = 0$ bağıntısı vardır. $m \geq 1$'dir ve @thm:dliu-e ispatındaki gibi $a_0 \neq 0$ alabiliriz.

$p > m$ ve $p > \lvert a_0\rvert$ koşullarını sağlayan bir $p$ asalı için şunları tanımlayalım:
$$ f(x) = x^{p-1}\prod_{k=1}^{m}(x - ik)^p, \qquad Q = \frac{F(0)}{(p-1)!}, \qquad P_k = \frac{F(ik)}{(p-1)!} . $$
$f$'nin katsayıları Gauss tam sayılarıdır. @lem:dliu-factorials ispatı bunlar için ve $ik$ noktaları için de geçerlidir. Buna göre $Q$ ve $P_k$ Gauss tam sayılarıdır, $p$ her $P_k$'yi böler ve $Q$, $\bigl((-i)^mm!\bigr)^p$ ile $p$'nin bir katının toplamıdır. Demek ki $N = a_0Q + \sum_ka_kP_k$ sayısı, $\mathbb{Z}[i]$ içinde $a_0(-i)^{mp}(m!)^p$ ile $p$'nin bir katının toplamıdır. $p$, $N$'yi bölseydi $a_0(m!)^p$ tam sayısını da bölerdi, çünkü $(-i)^{mp}$ bir tersinir elemandır. Bu yanlıştır, bu yüzden $N \neq 0$ olur. $\lvert N\rvert^2$ sayısı pozitif bir tam sayıdır, dolayısıyla $\lvert N\rvert \geq 1$ olur.

Öte yandan $N = \sum_ka_k(P_k - Qe^{ik}) = -\sum_ka_kI(ik)/(p-1)!$ olur. $0$'dan $ik$'ye giden doğru parçası üzerinde $f$'nin her doğrusal çarpanının mutlak değeri en çok $m$'dir. @lem:dliu-hermite-identity gereğince $\lvert I(ik)\rvert \leq ke^km^{(m+1)p-1}$ olur. Buna göre büyük bir $p$ asalı için $\lvert N\rvert$, $1$'den küçüktür ve bu bir çelişkidir.
:::

::: solution exr:dliu-chebyshev-quotient
@thm:cheb-legendre-formula gereğince bir $p$ asalının bölümdeki üssü $\sum_{k \geq 1}s(30n/p^k)$'dir, burada $s$ şudur:
$$ s(x) = \lfloor x\rfloor - \Bigl\lfloor\frac x2\Bigr\rfloor - \Bigl\lfloor\frac x3\Bigr\rfloor - \Bigl\lfloor\frac x5\Bigr\rfloor + \Bigl\lfloor\frac x{30}\Bigr\rfloor . $$
$\lfloor x/i\rfloor$ sayısı, $i$'nin $x$'i aşmayan katlarını sayar. Böylece @lem:dliu-lcm ispatındaki işaretlerle $s(x) = \sum_{j \leq x}\varepsilon_j$ elde ederiz. Sıfırdan farklı işaretler sırayla değişir ve $1$ ile başlar, $1$'den $30$'a kadar olan bir periyodun toplamı da $0$'dır. Bu yüzden her $x > 0$ için $s(x)$ ya $0$ ya da $1$'dir. Bütün üsler en az $0$'dır ve bölüm bir tam sayıdır.
:::

::: solution exr:dliu-maximum
Fonksiyona $w$ diyelim. Açık karede pozitiftir. $y < 1$ için $1 - xy \geq 1 - y$'dir, bu yüzden $w \leq x(1-x)y \leq 1 - x$ ve ayrıca $w \leq x$ olur. Simetri gereğince $w \leq 1 - y$ ve $w \leq y$ olur. Demek ki $w$ sınırda $0$'a yakınsar, $(1, 1)$ köşesinde de. Bu yüzden $w$'nin açık karede bir maksimumu vardır ve bu bir kritik noktadır.

$\log w$'nin kısmi türevleri şunlardır:
$$ \frac1x - \frac{1}{1-x} + \frac{y}{1-xy}, \qquad \frac1y - \frac{1}{1-y} + \frac{x}{1-xy} . $$
Birincisini $x(1-x)(1-xy)$ ile çarpın. Bu türev ancak ve ancak $(1-2x)(1-xy) + xy(1-x) = 0$, yani $1 - 2x + x^2y = 0$ ise $0$'dır. Aynı biçimde $1 - 2y + xy^2 = 0$ olur. Fark $(x-y)(xy - 2) = 0$'dır ve $xy < 1$'dir, bu yüzden $x = y$ olur. O zaman $x^3 - 2x + 1 = (x-1)(x^2 + x - 1) = 0$ olur ve $(0, 1)$ içinde yalnız bir çözüm vardır: $v_0 = \frac{\sqrt5-1}{2}$. $1 - v_0 = v_0^2$ ve $1 - v_0^2 = v_0$ ile değer $v_0^2(1-v_0)^2/(1-v_0^2) = v_0^6/v_0 = v_0^5$ olur.
:::

::: solution exr:dliu-binomial-sum
$c_j = (-1)^j\binom nj\binom{n+j}j$ olsun, yani $P_n(x) = \sum_jc_jx^j$ olsun. @eq:dliu-legendre gereğince $P_n(1-x) = (-1)^nP_n(x)$ olur, çünkü $x^n(1-x)^n$ değişmez ve her türev bir $-1$ çarpanı getirir. $x = 0$'daki $j$. türev $(-1)^jP_n^{(j)}(1) = (-1)^nj!\,c_j$ verir. Öte yandan $P_n^{(j)}(1)/j! = \sum_kc_k\binom kj$ olur. Buna göre şu elde edilir:
$$ \sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}k\binom kj = (-1)^{n+j}c_j = (-1)^n\binom nj\binom{n+j}j . $$
Bir türden $n$ nesne ile başka bir türden $k$ nesne arasından $k$ nesne seçin. Bu, $\binom{n+k}k = \sum_j\binom nj\binom k{k-j} = \sum_j\binom nj\binom kj$ verir. Dolayısıyla şu olur:
$$ \sum_{k=0}^{n}(-1)^{n+k}\binom nk\binom{n+k}k^2 = \sum_{j=0}^{n}\binom nj(-1)^n\sum_{k=0}^{n}(-1)^k\binom nk\binom{n+k}k\binom kj = \sum_{j=0}^{n}\binom nj^2\binom{n+j}j = b_n . $$
:::

::: solution exr:dliu-pi-and-e
$\pi + e$ ve $\pi e$ sayılarının her ikisinin de cebirsel olduğunu varsayalım. O zaman $x^2 - (\pi+e)x + \pi e = (x - \pi)(x - e)$ polinomunun katsayıları cebirseldir. Bu yüzden kökleri de cebirseldir. Ama @thm:dliu-pi gereğince $\pi$ aşkındır. Demek ki iki sayıdan en az biri aşkındır. İspat hangisi olduğunu söylemez.
:::

::: solution exr:dliu-two-bases
@lem:dliu-sequence ispatını değiştiririz. Verilen bir $\varepsilon \in (0, \frac12)$ ve $n \geq n_0$ için $s^{n(1+\varepsilon)} \leq \lvert l_n\rvert \leq r^{n(1-\varepsilon)}$ ve $\lvert b_n\rvert \leq R^{n(1+\varepsilon)}$ olur. Buna göre $\xi$ önceki gibi irrasyoneldir. Büyük bir $q$ için $n$, $r^{n(1-\varepsilon)} \leq \frac{1}{2q}$ koşulunu sağlayan en küçük tam sayı olsun. Durum 1'de şu olur:
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert \geq \frac{1}{2q} \geq r^{n(1-\varepsilon)} \geq s^{n(1+\varepsilon)} , $$
Durum 2'de ise sol taraf $\lvert l_n\rvert \geq s^{n(1+\varepsilon)}$'dir. Buna göre her iki durumda da $\lvert\xi - p/q\rvert \geq (s/R)^{n(1+\varepsilon)}$ olur. $\lambda = \frac{\log R + \log(1/s)}{\log(1/r)}$ alın, böylece $s/R = r^{\lambda}$ olur. @eq:dliu-least-n gereğince $r^n > r(2q)^{-1/(1-\varepsilon)}$ olur. Dolayısıyla şu elde edilir:
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n\lambda(1+\varepsilon)} > c\,q^{-\lambda(1+\varepsilon)/(1-\varepsilon)} $$
Burada $c > 0$ sayısı $p/q$'ya bağlı değildir. $\varepsilon \to 0$ için $\mu(\xi) \leq \lambda$ elde ederiz. $s = r$ için bu, lemmanın kendisidir.
:::

::: solution exr:dliu-log-two
*Değer.* $J_k = \int_0^1\frac{x^k}{1+x}\,dx$ olsun. O zaman $J_0 = \log2$ ve $J_k = \frac1k - J_{k-1}$ olur. Buna göre $(-1)^kJ_k$, $\log2$'den $i \leq k$ olan $\pm\frac1i$ kesirlerinin bir toplamının çıkarılmasıyla elde edilir. Dolayısıyla şu olur:
$$ I_n = \int_0^1\frac{P_n(x)}{1+x}\,dx = B_n\log2 - A_n, \qquad B_n = \sum_{k=0}^{n}\binom nk\binom{n+k}k, \qquad d_nA_n \in \mathbb{Z} . $$

*Büyüklük.* $n$ kez kısmi integrasyon yapın. Sınır terimleri $0$'dır ve $\frac{1}{1+x}$'in $n$. türevi $(-1)^nn!\,(1+x)^{-n-1}$'dir. İki işaret birbirini götürür ve şu elde edilir:
$$ I_n = \int_0^1\Bigl(\frac{x(1-x)}{1+x}\Bigr)^n\frac{dx}{1+x} . $$
Parantez içindeki fonksiyon $[0, 1]$ üzerindeki maksimumunu $1 - 2x - x^2 = 0$ olduğu yerde, yani $x = \sqrt2 - 1$'de alır. Oradaki değeri $(\sqrt2-1)^2 = 3 - 2\sqrt2$'dir. @thm:dliu-beukers ispatındaki gibi $I_n^{1/n} \to 3 - 2\sqrt2$ olur.

*Paydalar.* $t > 1$ için şu olur:
$$ B_n = \sum_{k=0}^{n}\binom nkt^k \cdot \binom{n+k}kt^{-k} \leq (1+t)^n\Bigl(1 - \frac1t\Bigr)^{-n-1} . $$
$t = 1 + \sqrt2$ için $\frac{t(1+t)}{t-1}$ oranı $(1+\sqrt2)^2 = 3 + 2\sqrt2$'dir. Buna göre $B_n \leq 2(3 + 2\sqrt2)^n$ olur, çünkü $1 - \frac1t = 2 - \sqrt2 > \frac12$'dir.

*Lemma.* $\Lambda_2 = \log(3+2\sqrt2) = 1.7627\ldots$ ve $D_2 = 1.1056$ olsun. @lem:dliu-lcm gereğince $k_n = \lceil e^{D_2n}/d_n\rceil$ tam sayıları $k_nd_n = e^{D_2n(1+o(1))}$ eşitliğini sağlar. $k_nd_nB_n$ ve $k_nd_nA_n$ sayıları tam sayıdır. Buna göre @lem:dliu-sequence, $r = e^{-(\Lambda_2-D_2)}$ ve $R = e^{\Lambda_2+D_2}$ ile uygulanır ve şunu verir:
$$ \mu(\log2) \leq 1 + \frac{\Lambda_2+D_2}{\Lambda_2-D_2} = 5.36\ldots < 5.37 . $$
:::

::: solution exr:dliu-e-not-liouville
$e$ irrasyonel olduğu için $\mu(e) \geq 2$ olur. $\mu(e) \leq 2$ için $m = 1$ durumunu kullanırız ve $s$ mertebesindeki tam sayıları $Q_s$ ve $P_s$ ile gösteririz.

*Formlar.* $l_s = Q_se - P_s = \frac{1}{(s-1)!}\int_0^1e^{1-u}u^{s-1}(u-1)^s\,du$ olsun. İntegrali alınan fonksiyon işaret değiştirmez ve $1 \leq e^{1-u} \leq e$ olur. $u^{s-1}(1-u)^s$ fonksiyonunun integrali $\frac{(s-1)!\,s!}{(2s)!}$'dir. Buna göre $\eta_s = \frac{s!}{(2s)!}$ ile şu olur:
$$ \eta_s \leq \lvert l_s\rvert \leq e\,\eta_s . $$

*Paydalar.* $Q_s = \frac{1}{(s-1)!}\sum_{j=0}^{s}(s-1+j)!\binom sj(-1)^{s-j}$ eşitliği @lem:dliu-factorials gereğince geçerlidir. Buna göre $\lvert Q_s\rvert \leq 2^s\frac{(2s-1)!}{(s-1)!}$ olur.

*Lemmanın akıl yürütmesi.* $p/q$ bir kesir olsun ve $s$, $s \geq 2$ ile $e\,\eta_s \leq \frac{1}{2q}$ koşullarını sağlayan en küçük tam sayı olsun. $q$'yu $s \geq 3$ olacak kadar büyük alırız. O zaman $e\,\eta_{s-1} > \frac{1}{2q}$ olur. $G = 1/\eta_{s-1} = \frac{(2s-2)!}{(s-1)!}$ alın, böylece $G < 2eq$ olur. $Q_s \neq 0$'dır, çünkü aksi hâlde $P_s = -l_s$, kesin olarak $-1$ ile $1$ arasında olan ve $0$ olmayan bir tam sayı olurdu. @lem:dliu-sequence ispatındaki gibi, her iki durumda da $\lvert Q_s\rvert\lvert e - p/q\rvert \geq \eta_s$ olur: Durum 1'de sol taraf en az $\frac{1}{2q} \geq e\,\eta_s$'dir, Durum 2'de ise $\lvert l_s\rvert$'dir. Şimdi şunlar geçerlidir:
$$ \frac{1}{\eta_s} = \frac{(2s)!}{s!} = 2(2s-1)G, \qquad \lvert Q_s\rvert \leq 2^s(2s-1)G , $$
ve bu nedenle şu olur:
$$ \Bigl\lvert e - \frac pq\Bigr\rvert \geq \frac{1}{2^{s+1}(2s-1)^2G^2} . $$
$G$ sayısı, $s$'den $2s - 2$'ye kadar olan $s - 1$ tam sayının çarpımıdır, bu yüzden $G \geq s^{s-1}$ olur. Her $\varepsilon > 0$ için $2^{s+1}(2s-1)^2/G^{\varepsilon}$ oranı $s \to \infty$ iken $0$'a yakınsar. Demek ki bu oran sınırlıdır ve $G < 2eq$ ile hata en az $c\,q^{-2-\varepsilon}$ olur. Burada $c > 0$ yalnızca $\varepsilon$'a bağlıdır. @prop:dliu-measure-exponent gereğince her $\varepsilon > 0$ için $\mu(e) \leq 2 + \varepsilon$ olur.
:::

::: solution exr:dliu-least-prime
`examples/T8/hermite` paketinin `LeastPrime` fonksiyonu, $p > m$ ve $p > \lvert a_0\rvert$ koşullarını sağlayan $p$ asallarını sırayla dener. @eq:dliu-e-small eşitsizliğinin sağ tarafını $1$'den küçük yapan ilk asalı alır. Faktöriyel, logaritması üzerinden hesaplanır.

| Polinom | $m$ | En küçük asal |
| --- | --- | --- |
| $x^2 - 3x + 1$ | $2$ | $29$ |
| $3x - 8$ | $1$ | $11$ |
| $7x - 19$ | $1$ | $23$ |
| $x^2 - 2x - 2$ | $2$ | $29$ |

$3x - 8$ ve $7x - 19$ için sınır çok daha önce küçük olur. Orada belirleyici olan $p > \lvert a_0\rvert$ koşuludur.
:::

::: solution exr:dliu-lean
$G(u) = -e^{t-u}F(u)$ fonksiyonunun türevi $e^{t-u}(F(u) - F'(u)) = e^{t-u}f(u)$'dur, çünkü $F = f + F'$ olur. Kalkülüsün temel teoremi $G(t) - G(0)$ verir.

```lean
import Mathlib.Algebra.Polynomial.SumIteratedDerivative
import Mathlib.Analysis.Calculus.Deriv.Polynomial
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Topology.Algebra.Polynomial

example (f : Polynomial ℝ) (t : ℝ) :
    ∫ u in (0 : ℝ)..t, Real.exp (t - u) * f.eval u =
      Real.exp t * f.sumIDeriv.eval 0 - f.sumIDeriv.eval t := by
  have hF (u : ℝ) :
      f.sumIDeriv.eval u = f.eval u + f.sumIDeriv.derivative.eval u := by
    rw [← Polynomial.eval_add, ← Polynomial.sumIDeriv_eq_self_add]
  have hG : ∀ u ∈ Set.uIcc 0 t,
      HasDerivAt (fun u => -(Real.exp (t - u) * f.sumIDeriv.eval u))
        (Real.exp (t - u) * f.eval u) u := by
    intro u _
    have he : HasDerivAt (fun u => Real.exp (t - u)) (Real.exp (t - u) * -1) u :=
      ((hasDerivAt_id u).const_sub t).exp
    refine (he.mul (f.sumIDeriv.hasDerivAt u)).neg.congr_deriv ?_
    rw [hF u]
    ring
  have hc : Continuous fun u => Real.exp (t - u) * f.eval u :=
    (Real.continuous_exp.comp (continuous_const.sub continuous_id)).mul
      (Polynomial.continuous f)
  rw [intervalIntegral.integral_eq_sub_of_hasDerivAt hG (hc.intervalIntegrable 0 t)]
  simp
  ring
```
:::
