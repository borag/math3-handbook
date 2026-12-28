---
title: "Çözümler"
source: content/T3-analytic-number-theory/10-large-sieve/solutions.md
source_hash: "02a46514"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anls-opening
1. $M = 0$ alın. O zaman $S(0) = a_1 + a_2$ ve $S(\frac12) = -a_1 + a_2$'dir. Karelerin toplamı $2|a_1|^2 + 2|a_2|^2$'dir, dolayısıyla $\Delta = 2$'dir.
2. Çarpımı açın. $e(\frac{(n - m)r}N)$'nin $1 \le r \le N$ üzerinden toplamı $n = m$ için $N$'dir. $n \ne m$ için $0 < |n - m| < N$'dir, dolayısıyla bu, $N$. mertebeden bütün birim kökler ya da yinelemeli olarak bunların bazıları üzerinden bir geometrik toplamdır ve 0'dır.
:::

::: answer chk:anls-points
1. Uzaklıklar $0.25$, $0.45$ ve $0.2$'dir. Demek ki en iyisi $\delta = 0.2$'dir.
2. Bir $I_r$ aralığı $[0, 1]$'in dışına çıkabilir. Periyot sayesinde dışarıda kalan parçayı $[0, 1]$'in içine geri taşırız ve orada başka hiçbir aralıkla kesişmez.
:::

::: answer chk:anls-sharp
1. Toplam $\frac{u_1 \overline{u_2} - u_2 \overline{u_1}}{\lambda_1 - \lambda_2}$, mutlak değeri ise $\frac{2 |{\operatorname{Im} u_1 \overline{u_2}}|}{|\lambda_1 - \lambda_2|}$'dir. Bu en çok $\frac{2 |u_1 u_2|}\delta \le \frac1\delta (|u_1|^2 + |u_2|^2)$'dir. $u_2 = \pm i u_1$ ve $|\lambda_1 - \lambda_2| = \delta$ için eşitlik vardır. Demek ki en iyi sabit $\frac1\delta$'dır.
2. Sabit $200 + 400 = 600$'dür.
:::

::: answer chk:anls-sieve
1. Burada $h(1) = h(2) = 1$, $h(3) = h(6) = \frac12$, $h(4) = 0$ ve $h(5) = \frac14$, dolayısıyla $L = \frac{13}4$'tür. Sınır $\frac4{13}(N + 36)$'dır. $\frac4{13} = 0.308$ çarpanı, gerçekteki yoğunluk olan $\frac12 \cdot \frac23 \cdot \frac45 = 0.267$'den biraz büyüktür.
2. $p \mid q$ ise bütün $m$'ler için $a + qm \equiv a \not\equiv 0 \pmod p$'dir. $m$'nin hiçbir sınıfı dışlanmaz.
:::

::: answer chk:anls-characters
1. Sol taraf $\big| \sum a_n \big|^2 + \frac32 \big| \sum a_n \chi_3(n) \big|^2 + 2 \big| \sum a_n \chi_4(n) \big|^2$'dir. 2 modülünde ilkel karakter yoktur; 3 modülünde yalnız bir, 4 modülünde de yalnız bir ilkel karakter vardır.
2. İlk formül bozulur. $q > 1$ modülündeki bir esas karakter için @eq:anch-chi-expansion eşitliğinin sağ tarafı $\gcd(n, q)$'ya başka bir biçimde bağlıdır; Gauss toplamı ise $\mu(q)$'dur ve büyüklüğü $\sqrt q$ değildir.
:::

::: answer chk:anls-dirichlet-polynomials
1. Ana terim $TN$, hata $O(N^2)$'dir. Demek ki $\frac NT \to 0$ ise formül asimptotiktir.
2. Sınırlı $t$ için $\frac{T^{1 - s}}{s - 1}$ teriminin büyüklüğü $\sqrt T$'dir. Karesinin $[0, T]$ üzerindeki integralinin büyüklüğü $T$'dir, dolayısıyla karışık terimler yalnızca $O(T \sqrt{\log T})$ ile sınırlanır. Bu, asimptotik formül için yeter, ama $O(T)$ hatası için yetmez.
:::

::: answer chk:anls-nonresidues
1. $2 \equiv 3^2$ olduğundan $n_7 = 3$'tür. 23 modülünde kalanlar 1, 2, 3, 4, 6, 8, 9, 12, 13, 16 ve 18'dir, dolayısıyla $n_{23} = 5$'tir. 71 modülünde 2, 3 ve 5 sayıları kalandır, 7 ise değildir. Demek ki $n_{71} = 7$'dir.
2. $\big( \frac2p \big) = \big( \frac3p \big) = 1$ gerekir, dolayısıyla $p \equiv \pm1 \pmod 8$ ve $p \equiv \pm1 \pmod{12}$'dir. Bu, $p \equiv \pm1 \pmod{24}$ demektir.
3. $L \ge B$ adımında. $\nu(p) = 1$ ile her asal $L$'ye yalnızca $\frac1{p - 1}$ verir ve bu sayıların toplamı, birçok asal için de küçük olabilir.
:::

::: answer chk:anls-bilinear
1. Teoremin biçimi daha güçlüdür. Maksimumların toplamı en az toplamın maksimumudur.
2. $b_1 = 1$ ile teorem, $\frac q{\varphi(q)} \max_u \big| \sum_{m \le u} a_m \chi(m) \big|$'nin $q$ ve $\chi$ üzerinden toplamının en çok $C \sqrt{M + Q^2} \sqrt{1 + Q^2} \, A \log 2M$ olduğunu söyler. Demek ki kısmi toplamların maksimumunun bedeli de ortalama olarak yalnızca bir logaritmadır.
:::

::: answer chk:anls-computing
1. Burada $k_{12} = \frac{\sin(-2\pi)}{\sin(-\pi/2)} = 0$'dır, dolayısıyla $K$ birim matrisin 4 katıdır ve $\Delta = 4$'tür.
2. Köşegenin $R$ elemanının her biri $N$'dir. $j = 1$ için $\Delta \le RN$ aşikâr sınırını elde ederiz.
:::

## Alıştırmalar

::: solution exr:anls-fractions
$\frac aq \ne \frac{a'}{q'}$'nün uzaklığı bu olsun. @cor:anls-farey ispatına göre uzaklık, $q \ne q'$ ise $\frac1{qq'}$'nün bir katıdır ve $qq' \le Q(Q - 1)$'dir; eşitlik yalnız $\{q, q'\} = \{Q, Q - 1\}$ için vardır. $q = q'$ için uzaklık, $Q \ge 3$ olduğundan, en az $\frac1Q > \frac1{Q(Q - 1)}$'dir. Bu yüzden $q = Q$ ve $q' = Q - 1$ olsun. $a(Q - 1) - a'Q \equiv \pm1 \pmod{Q(Q - 1)}$ gerekir. $Q$ modülünde bu $a \equiv \mp1$, $Q - 1$ modülünde ise $a' \equiv \mp1$ der. Demek ki çiftler $\frac1Q, \frac1{Q - 1}$ ve bunun ayna görüntüsü $\frac{Q - 1}Q, \frac{Q - 2}{Q - 1}$'dir.

Tam sayı olmayan bir $\frac aq$ kesrinin 0'a uzaklığı en az $\frac1q \ge \frac1Q$'dur. Demek ki 0'ın komşuları, $\frac1Q$ uzaklığındaki $\frac1Q$ ve $\frac{Q - 1}Q$'dur. Bu uzaklık, en küçük uzaklığın $Q - 1$ katıdır.
:::

::: solution exr:anls-lower
1. $a_n = e(-n\alpha_1)$ alın. O zaman $|S(\alpha_1)|^2 = N^2 = N \sum |a_n|^2$, dolayısıyla $\Delta \ge N$ olur. Şimdi 0'dan farklı yalnız bir katsayı alın. O zaman her $r$ için $|S(\alpha_r)|^2 = \sum |a_n|^2$, dolayısıyla $\Delta \ge R$ olur.
2. $R = \lfloor \frac1\delta \rfloor \ge 2$ ve $\alpha_r = \frac rR$ olsun. Uzaklıklar en az $\frac1R \ge \delta$'dır. 1. madde gereğince $\Delta \ge R > \frac1\delta - 1$'dir.

Demek ki uzaklıkları en az $\delta$ olan bütün noktalar için doğru olan bir sabit en az $\max(N, \frac1\delta - 1)$'dir. Bu, $N + \frac1\delta - 1$ sabitinin en az yarısıdır.
:::

::: solution exr:anls-two-rows
Matrisin satırları $(1, 1, 0)$ ve $(0, 1, 1)$'dir. Dual biçim şudur:
$$ |b_1|^2 + |b_1 + b_2|^2 + |b_2|^2 = 2|b_1|^2 + 2|b_2|^2 + 2 \operatorname{Re} b_1 \overline{b_2} \le 3 \big( |b_1|^2 + |b_2|^2 \big) , $$
çünkü $2 |b_1 b_2| \le |b_1|^2 + |b_2|^2$'dir. Eşitlik ancak ve ancak $b_1 = b_2$ ise vardır. Demek ki iki biçimde de en küçük sabit $\Delta = 3$'tür.

Birinci biçimde iki tarafın farkı bir kareler toplamıdır:
$$ 3 \sum_n |a_n|^2 - |a_1 + a_2|^2 - |a_2 + a_3|^2 = |a_1 - a_2 + a_3|^2 + |a_1 - a_3|^2 . $$
Demek ki eşitlik ancak ve ancak $(1, 2, 1)$'in katları için vardır. Dualitenin ispatı aynı vektörü verir: $b_1 = b_2 = 1$ için $\sum_r c_{rn} b_r$ sayıları $1, 2, 1$'dir.
:::

::: solution exr:anls-hilbert-classical
Bir $k \ne 0$ tam sayısı için bir kısmi integrasyon $\int_0^1 (x - \frac12) e(kx) \, dx = \frac1{2\pi i k}$ verir. $k = 0$ için integral 0'dır. $|U|^2 = \sum_{r, s} u_r \overline{u_s} \, e((r - s)x)$ çarpımını açar ve şunu elde ederiz:
$$ \int_0^1 \Big( x - \frac12 \Big) |U(x)|^2 \, dx = \frac1{2\pi i} \sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s} . $$
$[0, 1]$ üzerinde $|x - \frac12| \le \frac12$'dir ve @eq:anls-parseval gereğince $\int_0^1 |U|^2 = \sum |u_r|^2$'dir. Demek ki integral mutlak değerce en çok $\frac12 \sum |u_r|^2$'dir. $2\pi$ ile çarpın. $0 < x < 1$ için $|x - \frac12| < \frac12$ olduğundan, $u \ne 0$ için eşitsizlik kesindir.
:::

::: solution exr:anls-gallagher-best
1. Bütün $f$'ler için $|f(u)| \le \frac A\delta \int_I |f| + B \int_I |f'|$ olduğunu varsayın. $f = 1$ için bu, $1 \le A$ der. $0 < \eta < \frac\delta2$ için, $|x - u| \le \eta$ ise $f(x) = \big( 1 - \frac{(x - u)^2}{\eta^2} \big)^2$, öbür $x \in I$'lar için $f(x) = 0$ olsun. Bu fonksiyonun sürekli bir türevi vardır. 0'dan 1'e artar ve 0'a azalır, dolayısıyla $\int_I |f'| = 2$'dir. Ayrıca $\int_I |f| \le 2\eta$'dır. Demek ki $1 \le \frac{2A\eta}\delta + 2B$'dir ve $\eta \to 0$, $B \ge \frac12$ verir.
2. $I = [u, u + \delta]$ olsun. $\int_x^u f'(t) \, dt$'nin $x \in I$ üzerinden ortalamasında bir $t$ noktası, uzunluğu en çok $\delta$ olan $x \in [t, u + \delta]$ için sayılır. Demek ki sabitler $\frac1\delta$ ve 1'dir. İkincisi yine en iyisidir: tümseğin sağ yarısını alın.
:::

::: solution exr:anls-minus-one
$0 < \delta \le 1$ alın. $T(\beta) = \sum_n a_n e(Kn\beta)$ olsun. $M < n \le M + N$ olan $Kn$ frekansları $K(N - 1) + 1$ tam sayı içeren bir aralıktadır ve bu aralıktaki öbür katsayılar 0'dır. $e(nk) = 1$ olduğundan $T(\frac{\alpha_r + k}K) = S(\alpha_r)$'dir.

Noktaların uzaklığı $\frac\delta K$'dir. Gerçekten de bunlardan ikisinin farkından bir tam sayı çıkarılınca, $m$ bir tam sayı olmak üzere $\frac1K (\alpha_r - \alpha_s + m)$ elde edilir. $r \ne s$ için bunun mutlak değeri en az $\frac\delta K$'dir. $r = s$ ve farklı $k$'ler için $m \ne 0$'dır ve bu mutlak değer en az $\frac1K \ge \frac\delta K$'dir. Demek ki @thm:anls-additive şunu verir:
$$ K \sum_r |S(\alpha_r)|^2 \le \Big( K(N - 1) + 1 + \frac K\delta \Big) \sum_n |a_n|^2 . $$
$K$'ye bölün ve $K \to \infty$ alın. Noktalar ve katsayılar $K$'ye bağlı değildir, dolayısıyla eşitsizlik limitte, $N - 1 + \frac1\delta$ sabitiyle, doğru kalır.
:::

::: solution exr:anls-square-plus-one
$N \ge 4$ alabiliriz. $Q = \lfloor \sqrt N \rfloor$ olsun. $n^2 + 1$, $Q$'nun üstünde bir asalsa her $p \le Q$ asalı için $n^2 \not\equiv -1 \pmod p$'dir. Demek ki $\nu(2) = 1$, $p \equiv 1 \pmod 4$ için $\nu(p) = 2$ ve $p \equiv 3 \pmod 4$ için $\nu(p) = 0$'dır. $L$'deki çarpanlar $h(2) = 1$ ve $p \equiv 1$ için $h(p) = \frac2{p - 2}$'dir.

$r(n) = \frac14 r_2(n)$ olsun. @ex:ands-two-squares gereğince $r = 1 * \chi_4$'tür. Demek ki $r$ çarpımsaldır, $r(2^k) = 1$'dir ve $p \equiv 1$ için $r(p^k) = k + 1$'dir. $p \equiv 3$ için bu değer, $k$ çift sayıysa 1, tek sayıysa 0'dır. @cor:anls-twin ispatındaki gibi, $p \equiv 1$ için $h(p) \ge \sum_{k \ge 1} \frac{k + 1}{p^k}$ ve $h(2) = \sum_{k \ge 1} 2^{-k}$'dir. Demek ki, $p \equiv 3$ olan asal çarpanı bulunmayan bütün $m \le Q$'lar üzerinden $L \ge \sum \frac{r(m)}m$ olur. $r(n) \ne 0$ ise böyle bir $m$ ile $n = m\ell^2$'dir; burada $\ell$'nin yalnız $p \equiv 3$ olan asal çarpanları vardır ve $r(n) = r(m)$'dir. Buradan
$$ \sum_{n \le Q} \frac{r(n)}n \le \sum_\ell \frac1{\ell^2} \sum_m \frac{r(m)}m \le \frac{\pi^2}6 L . $$
@prop:ands-circle ve kısmi toplama gereğince sol taraf $\frac\pi4 \log Q + O(1)$'dir. En az $r(1) = 1$'dir. Demek ki mutlak bir $c > 0$ ile $L \ge c \log Q$ olur.

$n^2 + 1 \le Q$ olan $n$'ler $\sqrt Q$'dan azdır. @thm:anls-sieve gereğince toplam sayı en çok $\sqrt Q + \frac{2N}{c \log Q} = O\big( \frac N{\log N} \big)$'dir.
:::

::: solution exr:anls-two-p-plus-one
$x \ge 16$ ile $Q = \lfloor \sqrt x \rfloor$ olsun; $n > Q$ ile $2n + 1$'in ikisi de asal olsun. $n$ sayısı, tek sayı olan her $p \le Q$ asalı modülünde 0 sınıfına ve $2b \equiv -1$ olan $b$ sınıfına uğramaz. Bunlar farklıdır. 2 modülünde 0 sınıfına uğramaz. Demek ki $\nu(p)$ ikiz asallar için olanla aynıdır ve $L$ aynıdır. @cor:anls-twin ispatı iddiayı verir.

$n + 6$ için iki sınıf 0 ve $-6$'dır. Bunlar $p = 2$ ve $p = 3$ için eşittir. Demek ki $\nu(3) = 1$'dir ve 3'ün çarpanı 2 değil, $\frac12$'dir. $L_0$, 3 ile bölünmeyen $q \le Q$'lar üzerinden toplam olsun. İkizler için toplam en çok $3L_0$, yeni toplam ise en az $L_0$'dır. Demek ki mertebe aynı kalır.
:::

::: solution exr:anls-k-classes
$N \ge 4$ alabiliriz. $Q = \lfloor \sqrt N \rfloor$ olsun; $p > k$ asalları için $\nu(p) = k$ ve $p \le k$ için $\nu(p) = 0$ koyun. Bernoulli eşitsizliği $(1 - \frac1p)^k \ge 1 - \frac kp$ verir. Demek ki $p > k$ için
$$ \frac k{p - k} = \Big( 1 - \frac kp \Big)^{-1} - 1 \ge \Big( 1 - \frac1p \Big)^{-k} - 1 = \sum_{j \ge 1} \frac{d_k(p^j)}{p^j} , $$
burada $d_k(n)$, $n$'yi $k$ pozitif tam sayının çarpımı olarak yazmanın yollarının sayısıdır. Önceki gibi, $p \le k$ olan asal çarpanı bulunmayan bütün $n \le Q$'lar üzerinden $L \ge \sum \frac{d_k(n)}n$ olur. $p \le k$ asallarına da izin verirsek toplam en çok $C_k = \prod_{p \le k} (1 - \frac1p)^{-k}$ katına çıkar. Demek ki
$$ C_k L \ge \sum_{n \le Q} \frac{d_k(n)}n \ge \Big( \sum_{a \le Q^{1/k}} \frac1a \Big)^k \ge \Big( \frac{\log Q}k \Big)^k . $$
İkinci adım için: $Q^{1/k}$'ye kadar olan $k$ sayının çarpımı en çok $Q$'dur. $Q \ge N^{1/4}$ olduğundan $L \ge c_k \log^k N$ elde ederiz ve kümenin en çok $\frac{2N}L$ elemanı vardır.
:::

::: solution exr:anls-zeta-derivative
$T$ büyük, $x = 2T$ ve $r = \frac1{\log x}$ olsun. Kritik doğruya yakın $s$ için $D(s) = \sum_{n \le x} n^{-s}$ ve $E(s) = \zeta(s) - D(s)$ koyun. $x$ sabit tutulduğundan $E$ fonksiyonu $s \ne 1$ için holomorftur.

*Hata.* $T \le t \le 2T$ olmak üzere $s_0 = \frac12 + it$ ve $|s - s_0| \le r$ olsun. O zaman $|x^{1/2 - s}| \le x^r = e$ olur. @lem:anzf-approximation gereğince
$$ |E(s)| \le \frac{e \sqrt x}{|s - 1|} + O(e \, x^{-1/2}) = O(T^{-1/2}) . $$
@thm:cif-estimates gereğince $E'(s_0) = O(T^{-1/2} \log T)$'dir. Demek ki $\int_T^{2T} |E'(\frac12 + it)|^2 \, dt = O(\log^2 T)$ olur.

*Ana kısım.* $D'(\frac12 + it) = -\sum_{n \le x} \frac{\log n}{\sqrt n} n^{-it}$'dir. @thm:anls-mean-value ve kısmi toplama gereğince
$$ \int_T^{2T} |D'(\tfrac12 + it)|^2 \, dt = \sum_{n \le 2T} \frac{\log^2 n}n (T + O(n)) = \frac T3 \log^3 T + O(T \log^2 T) . $$
Cauchy-Schwarz eşitsizliği gereğince karışık terimler $O((T \log^3 T \cdot \log^2 T)^{1/2}) = O(T)$'dir. Demek ki mutlak bir $T_1$'in üstündeki bütün $T$'ler için $|\zeta'|^2$'nin $[T, 2T]$ üzerindeki integrali $\frac T3 \log^3 T + O(T \log^2 T)$'dir.

*$[0, T]$'nin bütünü.* Bunu, $2^{-j}T \ge T_1$ olduğu sürece $2^{-j}T$ için kullanın. Aralığın geri kalanı $O(1)$ verir. $1 \le j = O(\log T)$ için $(\log T - j \log 2)^3 = \log^3 T + O(j^3 \log^2 T)$ olduğundan ve $\sum j^3 2^{-j}$ yakınsadığından toplam $\frac T3 \log^3 T + O(T \log^2 T)$'dir.
:::

::: solution exr:anls-l-half
*Sonlu bir toplam.* $\chi \ne \chi_0$ olsun. $L(\frac12, \chi)$'nin serisi yakınsar, dolayısıyla onu $p$ uzunluğundaki bloklar hâlinde toplayabiliriz. $1 \le a < p$ için şu olsun:
$$ w_a = \lim_{K \to \infty} \Big( \sum_{k = 0}^K \frac1{\sqrt{a + kp}} - 2 \sqrt{\frac Kp} \Big) = \frac1{\sqrt a} + c_a . $$
$k \ge 1$ olan terimler $\frac1{\sqrt p} (k + \frac ap)^{-1/2}$'dir. $K$'ye kadar toplamları, $\frac1{\sqrt p} (k + 1)^{-1/2}$ ve $\frac1{\sqrt p} k^{-1/2}$'ninkiler arasındadır ve ikisinin de $2 \sqrt{K/p}$'den farkı $O(p^{-1/2})$'dir. Demek ki mutlak bir sabitle $c_a = O(p^{-1/2})$ olur. Limit vardır, çünkü terimler ile $\frac2{\sqrt p} (\sqrt k - \sqrt{k - 1})$'in farkları $O(p^{-1/2} k^{-3/2})$'dir. $\sum_a \chi(a) = 0$ olduğundan çıkarılan terim hiçbir şeyi değiştirmez ve $L(\frac12, \chi) = \sum_{a = 1}^{p - 1} \chi(a) w_a$ olur.

*Ortogonallik.* @thm:anch-orthogonality gereğince
$$ \sum_{\chi \bmod p} \Big| \sum_a \chi(a) w_a \Big|^2 = (p - 1) \sum_{a = 1}^{p - 1} w_a^2 . $$
Burada $\sum_a w_a^2 = \sum_a \frac1a + O\big( p^{-1/2} \sum_a a^{-1/2} \big) + O(1) = \log p + O(1)$'dir. Esas karakter $\big( \sum_a w_a \big)^2 = O(\sqrt p)^2 = O(p)$ verir. Bunu çıkarır ve $p \log p + O(p)$ elde ederiz.

Demek ki $|L(\frac12, \chi)|$'nin karakterler üzerinden karesel ortalaması yaklaşık $\sqrt{\log p}$'dir; doğru üzerinde $\zeta$ için de böyledir.
:::

::: solution exr:anls-one-modulus
Çarpımı açın ve @thm:anch-orthogonality teoremini kullanın. Sol taraf şudur:
$$ \varphi(q) {\sum_{b \bmod q}}^{\!\!*} \, \Big| \sum_{n \equiv b} a_n \Big|^2 , $$
burada $n$, $(M, M + N]$ aralığını dolaşır. Bir sınıfın aralıkta en çok $\frac Nq + 1$ elemanı vardır. Cauchy-Schwarz eşitsizliği gereğince kare en çok $(\frac Nq + 1) \sum_{n \equiv b} |a_n|^2$'dir. $b$ üzerinden toplayın.

$q \mid N$ olsun; $\gcd(n, q) = 1$ için $a_n = 1$, öbür $n$'ler için $a_n = 0$ olsun. O zaman sol taraf $\varphi(q)^2 \frac{N^2}{q^2}$'dir ve $\sum |a_n|^2 = \varphi(q) \frac Nq$'dur. Demek ki sol taraf $\varphi(q) \frac Nq \sum |a_n|^2$'dir.
:::

::: solution exr:anls-mean-nonresidue
$p_1 = 2 < p_2 < \cdots$ asallar olsun ve $\Pi$, tek sayı olan $p \le x$ asallarının sayısı olsun. $O$'daki sabitler mutlaktır.

*Bir değer.* $k \ge 1$ ve $q_k = 8p_2 \cdots p_k$ olsun. $p > p_k$'nin 8 modülündeki sınıfı $\big( \frac2p \big)$'yi belirler; onunla birlikte $p_j$ modülündeki sınıf, @thm:rcp-reciprocity gereğince $\big( \frac{p_j}p \big)$'yi belirler. 8 modülünde verilen bir sınıf için $p_j$ modülündeki sınıfların yarısı $+1$, yarısı $-1$ verir (@prop:qres-half). Demek ki Çin kalan teoremine göre $k$ işaretin her seçimine, $q_k$ modülünde $2^{-k} \varphi(q_k)$ sınıf karşılık gelir. Bölüm 5'in teoremine göre $n_p = p_k$ olan asalların payı $2^{-k}$'ye yakınsar.

*$c \log x$'e kadar değerler.* $k \ge 2$, $n_p \ge p_k$ ve $p > p_k$ ise ilk $k - 1$ işaret $+1$'dir. Demek ki $p$, $q_{k - 1}$ modülündeki $2^{1 - k} \varphi(q_{k - 1})$ sınıftan birindedir. $4^m \ge \prod_{p \le m} p$'den $q_{k - 1} \le 4 \cdot 4^{p_k}$ elde ederiz. $p_k \le \frac14 \log x$ olsun. O zaman büyük $x$ için $q_{k - 1} \le 4x^{0.35} \le \sqrt x$ olur. @thm:anls-brun-titchmarsh gereğince bu $p \le x$'lerin sayısı en çok şudur:
$$ 2^{1 - k} \varphi(q_{k - 1}) \cdot O\Big( \frac x{\varphi(q_{k - 1}) \log x} \Big) + k = O(2^{-k} \Pi) . $$
@thm:cheb-bounds teoremini kullandık. $k$, $p_k$'ye kadar asalları sayar ve büyük $x$ için $2^{-k} \Pi$'den küçüktür. Demek ki $p_k = n_p > y$ ve $p_k \le \frac14 \log x$ olan asallar ortalamaya en çok $O\big( \sum_{p_k > y} p_k 2^{-k} \big)$ katar. $p_k = O(k^2)$ olduğundan bu, büyük $y$ için, $x$'e göre düzgün olarak küçüktür.

*$\log^8 x$'e kadar değerler.* $K$, $p_K \le \frac14 \log x$ olan en büyük indis olsun. @thm:cheb-bounds gereğince $K$ en az $\frac{\log x}{\log\log x}$'in sabit bir katıdır. Son sınıra göre en çok $O(2^{-K} \Pi)$ asal için $n_p > \frac14 \log x$'tir. Bunlardan $n_p \le \log^8 x$ olanlar ortalamaya en çok $O(2^{-K} \log^8 x)$ katar ve bu 0'a yakınsar.

*Öbürleri.* @lem:anls-exceptions lemmasını $N = x$ ve $y = \log^8 x$ ile kullanın. $m = \lfloor \frac{2 \log x}{\log y} \rfloor$ olsun. $y$'ye kadar $m$ asalın her çarpımı en çok $x^2$'dir ve bir sayı en çok $m! \le m^m$ sıralı çarpımdan gelir. Demek ki $\Psi \ge \big( \frac{\pi(y)}m \big)^m$ olur. Büyük $x$ için $\pi(y) \ge \frac y{4 \log y}$ ve $m \le \frac{2 \log x}{\log y}$, dolayısıyla
$$ \frac{\pi(y)}m \ge \frac y{8 \log x} = \frac{\log^7 x}8 , \qquad m \ge \frac{\log x}{4 \log\log x} - 1 . $$
Buradan, her $\varepsilon > 0$ ve büyük $x$ için $\Psi \ge x^{7/4 - \varepsilon}$ olur. Demek ki en çok $2x^{1/4 + \varepsilon}$ tane $p \le x$ asalı için $n_p > \log^8 x$'tir. Bunlar için $n_p < \sqrt p + 1 \le 2\sqrt x$'tir (@prop:qres-least-nonresidue). Bütün $n_p$'lerin toplamına en çok $4x^{3/4 + \varepsilon}$ katarlar ve bunun $\Pi$'ye bölümü 0'a yakınsar.

*Limit.* Sabit tutulan $y$ için $n_p \le y$ olan asallar ortalamaya $\sum_{p_k \le y} p_k 2^{-k} + o(1)$ katar. Geri kalan en çok, $y \to \infty$ iken 0'a yakınsayan bir sayı artı $o(1)$'dir. Demek ki ortalama $\sum_k p_k 2^{-k}$'ye yakınsar. İlk terimler $1 + 0.75 + 0.625 + 0.4375 + 0.34375 + \cdots$'dır ve 40 terim 3.6746 verir. Kısım 10.7'nin tablosunda $10^5$'e kadar ortalama 3.6004'tür.
:::

::: solution exr:anls-large-values
1. $b_n$, $n_i \le N$ olan bütün $n_1 \cdots n_k = n$'ler üzerinden $a_{n_1} \cdots a_{n_k}$'nin toplamı olsun. O zaman $\sum a_n \chi(n)$'nin $k$. kuvveti $\sum_{n \le N^k} b_n \chi(n)$'dir ve $|b_n| \le d_k(n)$'dir; burada $d_k(n)$, $n$'yi $k$ pozitif tam sayının çarpımı olarak yazmanın yollarının sayısıdır. $\mathcal R$ ikilinin her biri @eq:anls-multiplicative eşitsizliğinin sol tarafına en az $V^{2k}$ verir. Demek ki
$$ \mathcal R \, V^{2k} \le (N^k + Q^2) \sum_{n \le N^k} d_k(n)^2 . $$
Birincisi, $d_k(n)^2 \le d_{k^2}(n)$'dir. $n = x_1 \cdots x_k = y_1 \cdots y_k$ olsun. Satırlardaki çarpımları $x_i$, sütunlardaki çarpımları $y_j$ olan, $z_{ij}$ pozitif tam sayılarından oluşan bir matris vardır. Onu bulmak için asalları birer birer ele alın. O zaman $\ge 0$ tam sayılardan oluşan bir matrisi verilen toplamlarla doldurmamız gerekir. Eleman eleman doldurur ve her seferinde, satırın ve sütunun geri kalanının izin verdiği en büyük sayıyı alırız. Matris $x_i$'leri ve $y_j$'leri belirler ve $k^2$ elemanının çarpımı $n$'dir.

İkincisi, $x \ge 1$ için $\sum_{n \le x} d_j(n) \le x(1 + \log x)^{j - 1}$'dir. Bu, $j = 1$ için geçerlidir. $j - 1$'den $j$'ye adım şudur:
$$ \sum_{n \le x} d_j(n) = \sum_{a \le x} \sum_{b \le x/a} d_{j - 1}(b) \le \sum_{a \le x} \frac xa (1 + \log x)^{j - 2} \le x (1 + \log x)^{j - 1} . $$
$j = k^2$ ve $x = N^k$ alın.

2. Sınır $2Q^4 Q^{-4\sigma} (1 + 2 \log Q)^{k^2 - 1}$'dir, dolayısıyla $\mathcal R = O_{k, \varepsilon}(Q^{4(1 - \sigma) + \varepsilon})$ olur. 1'e yakın $\sigma$ için hemen hemen hiçbir karakterin bu büyüklükte bir toplamı yoktur. Bu türden sınırlar, L-fonksiyonlarının sıfırlarının yoğunluğu üzerine teoremlere götürür.
:::

::: solution exr:anls-twin-constant
1. Burada $h(2) = 1$ ve $p > 2$ için $h(p) = \frac2{p - 2}$'dir. Karesiz $n$ için $f(n) = n h(n)$, aksi hâlde $f(n) = 0$ olsun. O zaman $f(2) = 2$ ve $f(p) = 2 + \frac4{p - 2}$'dir. $f = \tau * g$ yazın. $\tau$'nun $p$'deki kuvvet serisi $(1 - z)^{-2}$'dir, dolayısıyla $\sum_k g(p^k) z^k = (1 + f(p) z)(1 - z)^2$ ve
$$ g(p) = f(p) - 2 , \quad g(p^2) = 1 - 2f(p) , \quad g(p^3) = f(p) , \quad g(p^k) = 0 \text{ şunun için: } k \ge 4 . $$
Demek ki $g(2) = 0$ ve $g(p) = O(\frac1p)$'dir; $g(p^2)$ ve $g(p^3)$ ise sınırlıdır. Buradan $\sum_d |g(d)| d^{-3/4}$ yakınsar.

@thm:ands-divisor ve kısmi toplama gereğince $y \ge 1$ için $\sum_{m \le y} \frac{\tau(m)}m = \frac12 \log^2 y + O(1 + \log y)$ olur. Demek ki
$$ L = \sum_{n \le Q} \frac{f(n)}n = \sum_{d \le Q} \frac{g(d)}d \Big( \frac12 \log^2 \frac Qd + O(1 + \log Q) \Big) = \frac G2 \log^2 Q + O(1 + \log Q) , \quad G = \sum_{d \ge 1} \frac{g(d)}d . $$
Son adımda $d \le Q$ için $\log^2 \frac Qd = \log^2 Q + O(\log Q \cdot \log d)$'dir, $\sum \frac{|g(d)| \log d}d$ serisi yakınsar ve $G$'nin $d > Q$ olan terimleri birlikte $O(Q^{-1/4})$'tür.

$G$'nin 2'deki çarpanı $\frac14 (1 + 1) = \frac12$'dir. $p > 2$ için çarpan şudur:
$$ \Big( 1 - \frac1p \Big)^2 \Big( 1 + \frac2{p - 2} \Big) = \frac{(p - 1)^2}{p(p - 2)} = \Big( 1 - \frac1{(p - 1)^2} \Big)^{-1} . $$
Demek ki $G = \frac1{2C_2}$ ve $L \sim \frac{\log^2 Q}{4C_2}$ olur.

2. $Q = \lfloor \frac{\sqrt x}{\log x} \rfloor$ olsun. O zaman $Q^2 = o(x)$ ve $\log Q \sim \frac12 \log x$, dolayısıyla $L \sim \frac{\log^2 x}{16 C_2}$ olur. İkiz asalların sayısı en çok şudur:
$$ Q + \frac{x + Q^2}L = (1 + o(1)) \frac{16 C_2 x}{\log^2 x} = (8 + o(1)) \, \frac{2C_2 x}{\log^2 x} . $$
İlk terim $Q$'ya kadar asalları sayar, dolayısıyla $Q$'nun yerinde $\pi(Q)$ durabilir. $x = 10^6$ için en iyi $Q$ o zaman 41868.0 sınırını verir; sanıdaki sayı ise 6917.5'tir. Oran 6.1'dir. 8 limiti hâlâ çok uzaktadır, çünkü $L$'nin $\log Q$ mertebesinden ikinci bir terimi vardır.
:::

::: solution exr:anls-linnik-note
1. @thm:anls-sieve teoremini $N = X$ ve $Q = \lfloor \sqrt X \rfloor$ ile, $Y$ asal için $\nu(p) = f(p)$ ve öbürleri için $\nu(p) = 0$ alarak kullanın. $Y$ asal için $\frac{f(p)}{p - f(p)} \ge \frac{f(p)}p \ge \tau$'dur. Demek ki $L \ge Y\tau$ ve $Z \le \frac{2X}{Y\tau}$ olur.
2. Bu madde bir okuma ödevidir. Nottaki $20\pi$ sabiti ve $\tau$'nun üssü en iyileri değildir, ama düşünce oradadır: rasyonel noktalardaki birçok toplamın hepsi birden büyük olamaz. $\tau = \frac12$ için iki sınırın mertebesi aynıdır. Linnik'in en küçük kalan olmayan için gerek duyduğu durum budur.
:::

::: solution exr:anls-random-points
1. $\alpha_r = \frac rR$ olsun. $e(\frac{br}R)$ sayılarının ortogonalliği gereğince $\sum_r |S(\frac rR)|^2 = R \sum_{b \bmod R} \big| \sum_{n \equiv b} a_n \big|^2$ olur. $R$ modülünde bir sınıfın aralıkta en çok $\lceil \frac NR \rceil$ elemanı vardır ve en az bir sınıfta bu sayıya ulaşılır. Demek ki Cauchy-Schwarz eşitsizliği $R \lceil \frac NR \rceil$ sabitini verir; bu sınıf üzerinde $a_n = 1$, aksi hâlde 0 ise eşitlik vardır.
2. Program her $R$ için, 7 tohumuyla, 50 rastgele nokta kümesi çeker ve @alg:anls-best-constant sonucunun ortalamasını alır.

| $R$ | Rastgele noktalar, $\Delta$'nın ortalaması | Eşit aralıklı noktalar |
| --- | --- | --- |
| 10 | 46.25 | 20 |
| 20 | 67.29 | 20 |
| 40 | 102.51 | 40 |

Rastgele iki nokta çoğu zaman birbirine $\frac1N$'den çok daha yakındır ve o zaman toplamları hemen hemen aynı sayıdır. Demek ki rastgele noktalar için sabit, öbürünün 2 ila 4 katıdır. @thm:anls-additive teoremindeki gibi, en küçük uzaklık önemlidir. Program `examples/T3/largesieve/constant.go` içindedir.
:::

::: solution exr:anls-lean
$a_n = \overline{\sum_r c_{rn} b_r}$ alır ve @lem:anls-duality ispatını izleriz. `h1`, `h2` ve `h3` adımları; iki toplamın yer değiştirmesi, üçgen eşitsizliği ve Cauchy-Schwarz eşitsizliğidir. $0 \le \Delta$ varsayımı $E = 0$ durumu için gereklidir. Öbür yön, `fun n r => c r n` devrik matrisi için aynı teoremdir.

```lean
import Mathlib

open Finset ComplexConjugate

/-- One direction of the duality principle. -/
theorem duality {ι κ : Type*} [Fintype ι] [Fintype κ] (c : ι → κ → ℂ) (Δ : ℝ) (hΔ : 0 ≤ Δ)
    (h : ∀ a : κ → ℂ, ∑ r, ‖∑ n, c r n * a n‖ ^ 2 ≤ Δ * ∑ n, ‖a n‖ ^ 2) (b : ι → ℂ) :
    ∑ n, ‖∑ r, c r n * b r‖ ^ 2 ≤ Δ * ∑ r, ‖b r‖ ^ 2 := by
  set a : κ → ℂ := fun n => conj (∑ r, c r n * b r) with ha
  set E : ℝ := ∑ n, ‖∑ r, c r n * b r‖ ^ 2 with hE
  have hE0 : 0 ≤ E := sum_nonneg fun _ _ => sq_nonneg _
  have haE : ∑ n, ‖a n‖ ^ 2 = E :=
    sum_congr rfl fun n _ => by rw [show ‖a n‖ = ‖∑ r, c r n * b r‖ from RCLike.norm_conj _]
  -- exchange the two sums
  have h1 : (E : ℂ) = ∑ r, b r * ∑ n, c r n * a n := by
    have : (E : ℂ) = ∑ n, a n * ∑ r, c r n * b r := by
      rw [hE]
      push_cast
      exact sum_congr rfl fun n _ => (Complex.conj_mul' _).symm
    rw [this]
    simp_rw [mul_sum]
    rw [sum_comm]
    exact sum_congr rfl fun r _ => sum_congr rfl fun n _ => by ring
  -- the triangle inequality, then Cauchy and Schwarz
  have h2 : E ≤ ∑ r, ‖b r‖ * ‖∑ n, c r n * a n‖ := by
    calc E = ‖(E : ℂ)‖ := by rw [Complex.norm_real, Real.norm_of_nonneg hE0]
      _ ≤ ∑ r, ‖b r * ∑ n, c r n * a n‖ := by rw [h1]; exact norm_sum_le _ _
      _ = _ := by simp only [norm_mul]
  have h3 : E ^ 2 ≤ (∑ r, ‖b r‖ ^ 2) * (Δ * E) := by
    calc E ^ 2 ≤ (∑ r, ‖b r‖ * ‖∑ n, c r n * a n‖) ^ 2 := by gcongr
      _ ≤ (∑ r, ‖b r‖ ^ 2) * ∑ r, ‖∑ n, c r n * a n‖ ^ 2 := sum_mul_sq_le_sq_mul_sq _ _ _
      _ ≤ _ := by
        have := h a
        rw [haE] at this
        gcongr
  rcases hE0.eq_or_lt with h0 | h0
  · rw [← h0]
    exact mul_nonneg hΔ (sum_nonneg fun _ _ => sq_nonneg _)
  · nlinarith
```
:::
