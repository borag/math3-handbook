---
title: "Çözümler"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/solutions.md
source_hash: "33eec7fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:psv-rod
1. $X T' = X'' T - XT$, $X = \sin kx$ ve $T' = -(k^2 + 1) T$ verir. Demek ki çarpımlar, bir çarpan farkıyla, $e^{-(k^2 + 1)t} \sin kx$, $k \ge 1$'dir.
2. $4\tau$ kadar zaman. $u(\frac x2, \frac t4)$ fonksiyonu, denklemi daha uzun çubuk üzerinde çözer.
3. Madde 2'de: tek fonksiyon olacak biçimde genişletilen $G$ yalnızca bu değerler için süreklidir ve Fejér teoremi düzgün yakınsaklık için sürekli bir $G$ gerektirir.
4. Hayır. $g'' = 0$ köşe koşulu bozulur, çünkü iki uçta da $g'' = -2$'dir.
:::

::: answer chk:psv-rectangles
1. $(m, k) = (1, 7)$, $(5, 5)$ ve $(7, 1)$ ile $50$. Daha küçük hiçbir sayı, üç sıralanışla iki pozitif karenin toplamı değildir.
2. Özdeğerler $\pi^2 \big( \frac{m^2}{4} + k^2 \big)$'dir. İlk üçü $\frac{5\pi^2}{4} = 12.34$, $2\pi^2 = 19.74$ ve $\frac{13\pi^2}{4} = 32.08$'dir.
3. Her $p$ için dışarıda bırakılacak, $x_n$ noktalarından oluşan sıfır ölçülü bir küme vardır. Sayılabilir çoklukta sıfır ölçülü kümenin birleşimi sıfır ölçülü bir kümedir.
:::

::: answer chk:psv-disc
1. $\frac{j_{m,k}^2}{4}$, $1.4458$ (basit), $3.6705$ (çift katlı) ve $6.5937$ (çift katlı) verir.
2. Denklemin her $\lambda$ için iki bağımsız çözümü vardır ve bunların bir bileşimi $r = 1$'de $0$'dır. Demek ki koşul olmasaydı her $\lambda$'ya izin verilirdi. İspat onu Adım 3'te, $f_2$'yi dışlamak için kullanır.
3. Katsayı, $\int_0^1 J_0(jr) \, r \, dr = \frac{J_1(j)}{j}$'nin $\frac12 J_1(j)^2$'ye bölümüdür. Demek ki $L^2$'de $1 = \sum_k \frac{2}{j_{0,k} J_1(j_{0,k})} J_0(j_{0,k} r)$'dir.
4. Frekanslar $\frac1a$ ile orantılıdır. Demek ki $50$ Hz ve $1.5933 \cdot 50 = 79.7$ Hz'dir.
:::

::: answer chk:psv-sphere
1. $1 + 3 + 5 + 7 = 16$.
2. $x_3^2 = \frac13 + \big( x_3^2 - \frac13 \big)$. $S$ üzerinde ikinci kısım $\frac13 (2x_3^2 - x_1^2 - x_2^2)$'dir ve derecesi $2$'dir.
3. $x_1 x_2$ polinomu harmoniktir, dolayısıyla $u(x) = x_1 x_2$'dir.
4. $g - \frac12$ fonksiyonu yüksekliğe göre tek fonksiyondur ve çift sayı olan $l$ için $P_l$ çift fonksiyondur. Demek ki çarpımın integrali $0$'dır.
:::

::: answer chk:psv-general
1. Hayır. @eq:psv-gradient gereğince gradyanı $0$'dır, dolayısıyla $D(u, u) = 0$'dır; bu, @eq:psv-poincare ile çelişir.
2. Yalnızca ötelemeler hakkında olanı. $R^{1 - n/2} v(x/R)$ fonksiyonlarının hepsinin $D$'si aynıdır ve normları $R$ gibi büyür. Bir fonksiyonun kaydırılmış kopyalarının kuyrukları için ortak bir sınır yoktur.
3. $\lambda_1 = \lambda_2 = j_{0,1}^2 = 5.7832$, her disk için bir tane. Demek ki @prop:psv-first bağlantılı bir küme gerektirir.
4. Harmonik olması. Demek ki Weyl lemması, ortalama değer özelliği ve güçlü maksimum ilkesi ona uygulanır.
:::

::: answer chk:psv-evolution
1. $c_k \ne 0$ olan ilk terim.
2. Evet. $g = \varphi_1$ için eşitlik vardır.
3. $\tau = 0$ için $\lambda_k^{2j} e^{2\varepsilon\sqrt{\lambda_k}}$ çarpanları sınırlı değildir. $g$ başlangıcı pürüzsüz olmak zorunda değildir.
:::

::: answer chk:psv-minmax
1. $\frac{2\pi^2}{4} = 4.93 \le \lambda_1 \le \frac{5\pi^2}{4} = 12.34$.
2. Büyük $i$'li $\varphi_i$'lerin germelerinin minimumu büyüktür, dolayısıyla minimumun $E$ üzerinden maksimumu $\infty$ olurdu.
3. Hayır, her oran en az $\lambda_1$'dir. Bir alt sınır, daha büyük bir kümeden ya da Poincaré eşitsizliğinden gelir.
:::

::: answer chk:psv-weyl
1. $\frac{\omega_3^2}{(2\pi)^3} \lambda^{3/2} = \frac{2}{9\pi} \lambda^{3/2} \approx 0.0707 \, \lambda^{3/2}$.
2. $u$ fonksiyonu bir dış küpün yan yüzlerinde $0$ olmak zorunda değildir. @eq:psv-by-parts kısmi integrasyonunda sinüs $\nabla u$ tarafındadır, dolayısıyla sınır terimi yoktur ve $u$'nun kosinüs katsayılarına götürür.
3. Adım 4'te, $|\overline U| = |U|$ için.
4. Önce $\lambda \to \infty$. Sabit tutulan $\lambda$ ve küçük $a$ için hiçbir küpün $\lambda$'nın altında bir özdeğeri yoktur ve alt sınır $0$'dır.
:::

::: answer chk:psv-computing
1. $0.16^s \le 10^{-6}$, $s \ge 7.54$ için geçerlidir, dolayısıyla $8$ adım.
2. $2\pi^2 = 19.73921$'e karşı $\frac{4 \cdot 19.69866 - 19.57739}{3} = 19.73908$.
:::

## Alıştırmalar

::: solution exr:psv-rod-two
Başlangıç, dalgaların sonlu bir toplamıdır, dolayısıyla $u = e^{-t} \sin x + 3 e^{-4t} \sin 2x$'tir. Büyüklüklerin oranı $3e^{-3t}$'dir. $t = \frac13 \ln 300 = 1.901$ için $0.01$'dir.
:::

::: solution exr:psv-square-five
Özdeğerler $\pi^2 (m^2 + k^2)$'dir. Toplamlar $2$, $5$, $8$, $10$, $13$, katlılıkları $1$, $2$, $1$, $2$, $2$'dir; şunlardan gelirler: $(1,1)$; $(1,2)$, $(2,1)$; $(2,2)$; $(1,3)$, $(3,1)$; $(2,3)$, $(3,2)$. Değerler $19.74$, $49.35$, $78.96$, $98.70$, $128.30$'dur. Bunlar hepsidir, çünkü $(1, 4)$, $17$ ve $(3, 3)$, $18$ verir.
:::

::: solution exr:psv-disc-data
$\cos^2\theta = \frac12 + \frac12 \cos 2\theta$'dır, dolayısıyla $u = \frac12 + \frac12 r^2 \cos 2\theta = \frac12 (1 + x^2 - y^2)$'dir.

$a_m = \frac1\pi \int_0^{2\pi} g \cos m\theta \, d\theta$ ve $b_m = \frac1\pi \int_0^{2\pi} g \sin m\theta \, d\theta$ olsun. Çözüm şudur:
$$ u = \frac{a_0}{2} + \sum_{m=1}^\infty r^m (a_m \cos m\theta + b_m \sin m\theta) . $$
Katsayılar en çok $2 \max |g|$'dir, dolayısıyla $r \le \rho < 1$ için seri ve türev serileri $\sum m^j \rho^m$ gibi yakınsar ve $u$ harmoniktir. İntegralleri yerine koyun ve $1 + 2 \sum r^m \cos m(\theta - \varphi) = \frac{1 - r^2}{1 - 2r\cos(\theta - \varphi) + r^2}$ geometrik serisini toplayın. Bu, Poisson formülüdür, dolayısıyla @thm:pgn-dirichlet-ball sınır değerlerini verir.
:::

::: solution exr:psv-p2
$P_2(c) = \frac12 (3c^2 - 1)$'den $r^2 P_2 = \frac12 (3z^2 - r^2) = \frac12 (2z^2 - x^2 - y^2)$ elde ederiz. Laplasyen $\frac12 (4 - 2 - 2) = 0$'dır. $P_3(c) = \frac12 (5c^3 - 3c)$'den $r^3 P_3 = \frac12 (5z^3 - 3z r^2) = \frac12 (2z^3 - 3zx^2 - 3zy^2)$ elde ederiz.

Küre üzerinde $z^2 = \frac13 + \frac23 P_2$'dir. Demek ki $u = \frac13 + \frac23 r^2 P_2 = \frac13 + z^2 - \frac{r^2}{3}$'tür.
:::

::: solution exr:psv-insulated
$G$, $g$'nin, çift fonksiyon olacak biçimde, $2L$ periyoduyla genişletilmiş hâli olsun. Süreklidir. $a_k = \frac2L \int_0^L g \cos \frac{k\pi x}{L} \, dx$ ve şu olsun:
$$ u(x, t) = \frac{a_0}{2} + \sum_{k=1}^\infty a_k e^{-(k\pi/L)^2 t} \cos \frac{k\pi x}{L} \quad (t > 0) , \qquad u(x, 0) = g(x) . $$
$t \ge \tau > 0$ için, @thm:psv-rod teoreminin 1. maddesindeki gibi, bütün türev serileri düzgün yakınsar. Demek ki $u_t = u_{xx}$'tir ve uçlarda $u_x = 0$'dır, çünkü orada her sinüs $0$'dır.

*$t = 0$'da süreklilik.* $G_N$, $G$'nin Fejér ortalamaları olsun; bunlar sonlu kosinüs toplamlarıdır. $v_N$, $e^{-(k\pi/L)^2 t}$ çarpanlarıyla aynı toplamlar olsun. @ex:pht-gaussian gereğince $v_N(\cdot, t) = K_t * G_N$'dir. Çekirdek pozitiftir ve integrali $1$'dir, dolayısıyla bütün $x$'ler ve $t \ge 0$ için $|v_N - v_M| \le \max |G_N - G_M|$'dir. Fejér teoremi gereğince sağ taraf $0$'a yakınsar. Demek ki $v_N$ sürekli bir fonksiyona düzgün yakınsar; teoremdeki gibi bu fonksiyon $t = 0$'da $g$, $t > 0$ için $u$'dur.

*Limit.* Burada $\frac{a_0}{2} = \frac1L \int_0^L g \, dx$ ortalamadır. $\kappa = \frac\pi L$, $|a_k| \le 2 \max |g|$ ve $t \ge 1$ ile şu geçerlidir:
$$ \Big| u - \frac{a_0}{2} \Big| \le e^{-\kappa^2 t} \cdot 2 \max |g| \sum_{k=1}^\infty e^{-(k^2 - 1)\kappa^2} . $$
Demek ki hız $\big( \frac\pi L \big)^2$'dir. $\int_0^L u \, dx$ toplam ısısı değişmez.
:::

::: solution exr:psv-rectangle-ab
@eq:psv-box ve @prop:psv-rectangle gereğince özdeğerler, $m, k \ge 1$ ile $\pi^2 \big( \frac{m^2}{a^2} + \frac{k^2}{b^2} \big)$'dir. $ab = 1$ için $\lambda_1 = \pi^2 \big( \frac{1}{a^2} + \frac{1}{b^2} \big) \ge \frac{2\pi^2}{ab} = 2\pi^2$'dir ve eşitlik yalnızca $a = b$ için vardır. Demek ki en küçük $\lambda_1$ kareninkidir.

Sonraki değer $(2, 1)$'den ya da $(1, 2)$'den gelir. Birincisi $\frac{4}{a^2} + \frac{1}{b^2}$ verir; bu, $a \ge b$ olduğundan en çok $\frac{1}{a^2} + \frac{4}{b^2}$'dir. Bunlar yalnızca $a = b$ için eşittir. $a > b$ için $\lambda_2$ değeri yalnızca $(2, 1)$'e karşılık gelir, çünkü $(3, 1)$ daha fazlasını verir. Demek ki $\lambda_2$ ancak ve ancak kare için çift katlıdır.

$a > b$ için üçüncüsü $(3, 1)$ ya da $(1, 2)$'dir. $\frac{9}{a^2} + \frac{1}{b^2} < \frac{1}{a^2} + \frac{4}{b^2}$, ancak ve ancak $\frac{8}{a^2} < \frac{3}{b^2}$ ise, yani $\frac ab > \sqrt{8/3} = 1.633$ ise geçerlidir. O zaman $(3, 1)$'dir. $\frac ab < 1.633$ için $(1, 2)$'dir ve sınırda $\lambda_3 = \lambda_4$ her ikisine de sahiptir.
:::

::: solution exr:psv-ball
$r$'nin bir fonksiyonu için @eq:psv-axial $\Delta u = u_{rr} + \frac2r u_r = \frac1r (ru)_{rr}$ verir. Burada $ru = \sin \pi r$'dir, dolayısıyla $r > 0$ için $\Delta u = -\pi^2 u$'dur. Fonksiyon $r^2$'nin bir kuvvet serisidir, dolayısıyla pürüzsüzdür ve denklem $0$'da da geçerlidir. $r = 1$ için $0$'dır. @prop:psv-classical gereğince $\pi^2$ bir Dirichlet özdeğeridir.

$r < 1$ için fonksiyon pozitiftir. @prop:psv-first gereğince $\lambda_1$'den başka herhangi bir özdeğere ait bir özfonksiyon her iki işareti de alır. Demek ki $\pi^2 = \lambda_1$'dir.
:::

::: solution exr:psv-plucked
Her yarıda iki kısmi integrasyon $a_k = \frac{8h}{k^2\pi^2} \sin \frac{k\pi}{2}$ verir ve $b_k = 0$'dır. Demek ki $u = \sum a_k \cos \omega_k t \, \sin \frac{k\pi x}{L}$'dir. $\sum |a_k| < \infty$ olduğundan $[0, L] \times \mathbb{R}$ üzerinde düzgün yakınsar ve $\sum a_k \sin \frac{k\pi x}{L}$, $g$'nin tek fonksiyon olacak biçimde genişletilmiş $G$ hâlidir. $2 \sin A \cos B$ formülü $u = \frac12 (G(x + ct) + G(x - ct))$ verir.

$G$ fonksiyonunun $i \in \mathbb{Z}$ olmak üzere $\frac L2 + iL$ noktalarında köşeleri vardır ve bunların arasında $G$ doğrusaldır. Demek ki $u$, $x \pm ct = \frac L2 + iL$ doğruları dışında $(x, t)$'ye göre doğrusaldır. Orada türevlenebilir değildir. Tel bir çokgen biçimindedir: ortadaki parça düzdür ve aşağı doğru hareket eder.

$u_N$ kısmi toplamları pürüzsüz çözümlerdir ve $u$'ya düzgün yakınsar. $\psi \in C_c^\infty((0, L) \times \mathbb{R})$ için iki kısmi integrasyon $\iint u_N (\psi_{tt} - c^2 \psi_{xx}) \, dx \, dt = 0$ verir ve düzgün yakınsaklık gereğince aynısı $u$ için de geçerlidir. Demek ki $u$, denklemi, türevler test fonksiyonunun üzerinde olmak üzere, integrallenmiş biçimde çözer.
:::

::: solution exr:psv-trial-square
$p(x) = x(1 - x)$ olsun. O zaman $\int_0^1 p^2 = \frac{1}{30}$ ve $\int_0^1 p'^2 = \int_0^1 (1 - 2x)^2 = \frac13$'tür. $u = p(x)p(y)$ için $D(u, u) = 2 \cdot \frac13 \cdot \frac{1}{30}$ ve $\lVert u \rVert^2 = \frac{1}{30^2}$ elde ederiz. $2\pi^2 = 19.739$'a karşı oran $20$'dir. Olması gerekenden $\%1.3$ büyüktür. $2\pi^2 \le 20$'den $\pi \le \sqrt{10} = 3.1623$ çıkar.
:::

::: solution exr:psv-poincare
Koordinatları, $U$ üzerinde $0 < x_1 < d$ olacak biçimde döndürün ve kaydırın. $v \in C_c^\infty(U)$, $0$ ile genişletilmiş olsun. $x_2, \dots, x_n$'yi sabit tutun ve $[0, d]$ üzerinde $w(s) = v(s, x_2, \dots, x_n)$ olsun. Bu fonksiyon pürüzsüzdür ve iki ucun yakınında $0$'dır. $b_k$ onun sinüs katsayıları olsun. Kısmi integrasyon, $w'$'nün kosinüs katsayılarının $\frac{k\pi}{d} b_k$ ve ortalamasının $0$ olduğunu gösterir. @prop:psv-rectangle önermesinin $n = 1$ için iki sistemine de uygulanan Parseval özdeşliği şunu verir:
$$ \int_0^d w'^2 \, ds = \frac d2 \sum_{k=1}^\infty \Big( \frac{k\pi}{d} \Big)^2 b_k^2 \ge \Big( \frac\pi d \Big)^2 \frac d2 \sum_{k=1}^\infty b_k^2 = \Big( \frac\pi d \Big)^2 \int_0^d w^2 \, ds . $$
Öteki değişkenler üzerinden integral alın. Bu, $\int v^2 \le \big( \frac d\pi \big)^2 \int (\partial_1 v)^2 \le \big( \frac d\pi \big)^2 D(v, v)$ verir. $u \in V(U)$ için @def:psv-energy tanımındaki gibi $v_j \to u$ alın. İki taraf da yakınsar, dolayısıyla @eq:psv-poincare geçerlidir.

*Hilbert uzayı.* $V(U)$ kümesi bir vektör uzayıdır, $D$ çift doğrusal ve simetriktir ve eşitsizlik gereğince $D(u, u) = 0$, $u = 0$ verir. $(u_j)$, $D$ için bir Cauchy dizisi olsun. Eşitsizlik gereğince $L^2(U)$'da bir Cauchy dizisidir. Demek ki bir $u$ ve bir $F$ için $L^2(U)$'da $u_j \to u$ ve $\nabla u_j \to F$ olur. Her $j$ için $\lVert v_j - u_j \rVert + \lVert \nabla v_j - \nabla u_j \rVert \le \frac1j$ olan bir $v_j$ test fonksiyonu seçin. O zaman $v_j \to u$ ve $\nabla v_j \to F$ olur. Demek ki $u \in V(U)$, $\nabla u = F$'dir ve $D(u_j - u, u_j - u) \to 0$ olur.
:::

::: solution exr:psv-dimension
*Madde 1.* $l$ dereceli tek terimliler için $[x^\alpha, x^\beta]$, $\alpha = \beta$ ise $\alpha_1! \, \alpha_2! \, \alpha_3!$, değilse $0$'dır. Demek ki $[p, q]$, $\mathcal{P}_l$ üzerinde, tek terimlilerin ortogonal bir taban olduğu bir iç çarpımdır. $r^2 s$'ye karşılık gelen operatör $s(\partial) \Delta$'dır, dolayısıyla $s \in \mathcal{P}_{l-2}$ ve $q \in \mathcal{P}_l$ için $[r^2 s, q] = [s, \Delta q]$'dur. Buradan $q$, ancak ve ancak $\Delta q \in \mathcal{P}_{l-2}$, $\mathcal{P}_{l-2}$'nin tamamına ortogonalse, yani $\Delta q = 0$ ise $r^2 \mathcal{P}_{l-2}$'ye ortogonaldir. Demek ki $\mathcal{H}_l$, $r^2 \mathcal{P}_{l-2}$'nin ortogonal tümleyenidir ve her $p$ tek bir biçimde $q + r^2 s$ olarak yazılır.

$\mathcal{P}_l$ uzayının boyutu $\frac{(l+1)(l+2)}{2}$'dir ve $s \mapsto r^2 s$ birebirdir. Demek ki $\dim \mathcal{H}_l = \frac{(l+1)(l+2)}{2} - \frac{(l-1)l}{2} = 2l + 1$'dir. Bu, $l = 0$ ve $l = 1$ için de doğrudur.

*Madde 2.* Burada $Y = r^{-l} p$'dir. $\Delta r^{-l} = l(l-1) r^{-l-2}$ ve $\nabla r^{-l} = -l r^{-l-2} x$'tir; Euler özdeşliği gereğince de $x \cdot \nabla p = lp$'dir. $\Delta p = 0$ ile bu şunu verir:
$$ \Delta Y = \big( l(l-1) - 2l^2 \big) r^{-l-2} p = -l(l+1) \, r^{-2} Y . $$
$S$ üzerinde $r = 1$'dir.

*Madde 3.* $p \in \mathcal{H}_l$ ve $q \in \mathcal{H}_k$ olsun. $S$ üzerinde normal yönündeki türev $x \cdot \nabla p = lp$'dir, $q$ için ise $kq$'dur. Birim yuvarda @eq:pgn-green-second gereğince $0 = \int_S (p \cdot kq - q \cdot lp) \, dS = (k - l) \int_S pq \, dS$'dir. Demek ki $k \ne l$ için integral $0$'dır.
:::

::: solution exr:psv-addition
*$l = 1$ durumu.* Simetri gereğince $i \ne j$ için $\int_S x_i x_j \, dS = 0$'dır ve $\int_S x_i^2 \, dS = \frac13 \int_S 1 \, dS = \frac{4\pi}{3}$'tür. Demek ki $\sqrt{3/(4\pi)} \, x_i$ fonksiyonları bir ortonormal tabandır. Toplam $\frac{3}{4\pi} \, \omega \cdot y$'dir ve $P_1(c) = c$'dir. Başka bir ortonormal taban bundan, toplamı değiştirmeyen bir ortogonal matrisle elde edilir.

*Bütün $l$'ler.* Bir $\omega \in S$ alın, sabit kalsın. $S$ üzerinde sürekli her $g$ için, $g$'nin $l$ dereceli harmonikler üzerine izdüşümünün $\omega$'daki değeri şudur:
$$ \int_S \Big( \sum_j Y_j(\omega) Y_j(y) \Big) g(y) \, dS(y) = \int_S \frac{2l+1}{4\pi} P_l(\omega \cdot y) \, g(y) \, dS(y) . $$
Sol taraf ortonormal tabandaki açılımdır, sağ taraf @eq:psv-laplace-series ile verilendir. $g$, iki çekirdeğin, $y$'ye göre sürekli olan farkı olsun. O zaman $\int_S g^2 \, dS = 0$'dır, dolayısıyla $g = 0$'dır.
:::

::: solution exr:psv-monotone
*Madde 1.* $U$ üzerindeki bir test fonksiyonu, $0$ ile genişletildiğinde, $U'$ üzerinde bir test fonksiyonudur. @def:psv-energy tanımındaki gibi $v_j \to u$ olsun. Genişletilmiş $v_j$'ler ve gradyanları, $L^2(U')$'de, genişletilmiş $u$ ve $\nabla u$'ya yakınsar. Demek ki, aynı $D(u, u)$ ve $\lVert u \rVert$ ile, $u \in V(U')$'dür. Buradan $V(U)$'nun her $E$ alt uzayı $V(U')$'nün de bir alt uzayıdır ve $U'$ için @eq:psv-minmax içindeki minimum daha büyük bir aile üzerindendir.

*Madde 2.* $E_i$, $U_i$'nin özdeğerleri $\le \lambda$ olan özfonksiyonlarının, $0$ ile genişletilmiş, germesi olsun. Boyutu $N_{U_i}(\lambda)$'dır. Farklı $E_i$'lerin fonksiyonları yalnızca ayrık kümeler üzerinde $0$'dan farklıdır. Demek ki $E = E_1 + \dots + E_p$ toplamı doğrudan toplamdır ve $u = \sum u_i$ için şu geçerlidir:
$$ D(u, u) = \sum_{i=1}^p D(u_i, u_i) \le \lambda \sum_{i=1}^p \lVert u_i \rVert^2 = \lambda \lVert u \rVert^2 . $$
Demek ki $V(U)$'nun, boyutu $\sum N_{U_i}(\lambda)$ olan ve üzerinde $D(u, u) \le \lambda \lVert u \rVert^2$ olan bir alt uzayı vardır. @thm:psv-minmax gereğince $N_U(\lambda)$ en az bu sayıdır.

*Yalıtılmış kenarlar.* Karenin ikinci özdeğeri $\pi^2$'dir. Köşegen boyunca, merkezi aynı olan, uzunluğu $1.3$ ve genişliği $0.1$ olan bir dikdörtgen alın. Sığar, çünkü $1.3 + 0.1 < \sqrt2$'dir. Özdeğerleri $m, k \ge 0$ ile $\pi^2 \big( \frac{m^2}{1.69} + 100 k^2 \big)$'dir. İkincisi $\frac{\pi^2}{1.69} = 5.84 < \pi^2 = 9.87$'dir. Madde 1'in ispatı burada bozulur, çünkü kenarlarda $0$ olmayan bir fonksiyon $0$ ile genişletildiğinde sıçrar.
:::

::: solution exr:psv-neumann-cube
1. @eq:psv-cube eşitsizliklerini $\lambda^{n/2}$'ye bölün ve $\lambda \to \infty$ alın. $R = \frac{a\sqrt\lambda}{\pi}$ olduğundan iki oran da $\frac{\omega_n}{2^n} \cdot \frac{a^n}{\pi^n} = \frac{\omega_n a^n}{(2\pi)^n}$'ye yakınsar.
2. $N_1$ ayrıca $m_1 = 0$ ya da $m_2 = 0$ olan noktaları sayar. Bunlar $(0, 0)$ ve her yarı eksen üzerindeki $\lfloor R \rfloor$ noktadır, dolayısıyla $N_1 - N_0 = 2\lfloor R \rfloor + 1$'dir. Tam diskte, her birinde $N_0$ nokta bulunan dört açık çeyrek, dört yarı eksen ve merkez vardır. Demek ki $L(R) = 4N_0 + 4\lfloor R \rfloor + 1$'dir.
3. $N_0 = \frac{L(R) - 4\lfloor R \rfloor - 1}{4} = \frac{\pi R^2}{4} - R + o(R)$ ve $N_1 = \frac{\pi R^2}{4} + R + o(R)$'dir. $R = \frac{a\sqrt\lambda}{\pi}$ ve $4a$ çevresiyle bu şudur:
$$ N = \frac{a^2 \lambda}{4\pi} \mp \frac{4a\sqrt\lambda}{4\pi} + o(\sqrt\lambda) , $$
burada sıfır değerleri için eksi, yalıtılmış kenarlar için artı alınır. Sınırdaki bir sıfır dalgaları kısaltır ve bazılarını ortadan kaldırır.
:::

::: solution exr:psv-weyl-courant
*Madde 1.* $\mu = \mu_{i+j-1}(T_1 + T_2) = 0$ ise sağ taraf en az bu kadar büyüktür. $\mu > 0$ olsun ve $E$, $T_1 + T_2$'nin ilk $i + j - 1$ özvektörünün germesi olsun. $E$ üzerinde $\langle (T_1 + T_2) u, u \rangle \ge \mu \lVert u \rVert^2$'dir. $u$, $T_1$'in pozitif özdeğerli ilk $i - 1$ özvektörüne, daha azı varsa onların hepsine, ortogonalse, spektral teorem gereğince $\langle T_1 u, u \rangle \le \mu_i(T_1) \lVert u \rVert^2$'dir. Aynısı $j - 1$ vektörle $T_2$ için de geçerlidir. Bunlar $E$ üzerinde en çok $i + j - 2$ doğrusal koşuldur, dolayısıyla bir $u \in E$ birim vektörü bunların hepsini sağlar. Bu $u$ için $\mu \le \langle T_1 u, u \rangle + \langle T_2 u, u \rangle \le \mu_i(T_1) + \mu_j(T_2)$'dir.

*Madde 2.* $0 < \delta < 1$ olsun. Büyük $k$ için $i = \lceil (1 - \delta) k \rceil$ ve $j = \lfloor \delta k \rfloor$ olsun. O zaman $i + j - 1 \le k$'dir, dolayısıyla şu geçerlidir:
$$ k \mu_k(T_1 + T_2) \le \frac ki \, i \mu_i(T_1) + \frac kj \, j \mu_j(T_2) \to \frac{A}{1 - \delta} . $$
Tersine, $T_1 = (T_1 + T_2) + (-T_2)$'dir. $j = \lceil \delta i \rceil$ ile bu şunu verir:
$$ i \mu_i(T_1 + T_2) \ge i \mu_{i+j-1}(T_1) - i \mu_j(-T_2) \to \frac{A}{1 + \delta} . $$
$\delta \to 0$ olsun.

*Madde 3, kareler.* Bu maddede $C$, yalnızca $U$'ya bağlı olan sabitlerin yerine geçer. $\partial U$'ya uzaklığı en çok $\rho$ olan noktaların alanı, $\rho \le 3$ için de en çok $C\rho$'dur. $2^J \le \sqrt\lambda < 2^{J+1}$ olsun. $0 \le i \le J$ için, kenarı $2^{-i}$ ve köşeleri $2^{-i}\mathbb{Z}^2$'de olan kapalı kareleri düşünün. $U$ içinde olan bütün birim kareleri, sonra $i = 1, \dots, J$ için, $U$ içinde olan ama daha önce alınmış daha büyük hiçbir karenin içinde olmayan, kenarı $2^{-i}$ olan bütün kareleri alın. $m_i$ bunların sayısı olsun.

$i \ge 1$ için, alınan bir kareyi içeren, kenarı $2^{1-i}$ olan kare $U$ ile kesişir ve $U$'nun içinde değildir. Demek ki $\partial U$'nun bir noktasını içerir ve küçük kare $\partial U$'ya $2\sqrt2 \cdot 2^{-i}$ uzaklığı içindedir. Alanlardan $m_i 4^{-i} \le C 2^{-i}$'dir, dolayısıyla $m_i \le C 2^i$'dir. $m_*$, kenarı $2^{-J}$ olan, $U$ ile kesişen ve $U$'nun içinde olmayan karelerin sayısı olsun. Aynı yolla $m_* \le C 2^J$'dir. Bütün bu kareler birlikte, içleri ayrık olmak üzere, $U$'yu örter ve $m_*$ karenin toplam alanı en çok $C 2^{-J}$'dir.

*Madde 3, sayım.* Kenarı $s = 2^{-i}$ olan bir kare ve $R = \frac{s\sqrt\lambda}{\pi}$ için, $s\sqrt\lambda \ge 1$ olduğundan, @eq:psv-cube eşitsizliği şunu verir:
$$ N_0 \ge \frac\pi4 R^2 - \frac{\pi}{\sqrt2} R \ge \frac{s^2\lambda}{4\pi} - C s\sqrt\lambda , \qquad N_1 \le \frac\pi4 (R + \sqrt2)^2 \le \frac{s^2\lambda}{4\pi} + C s\sqrt\lambda . $$
@cor:psv-monotone sonucunun 2. maddesi gereğince $N(\lambda)$, $N_0$'ın $U$ içindeki kareler üzerinden toplamından küçük değildir. @thm:psv-weyl teoreminin ispatındaki Adım 3, içleri ayrık kapalı karelerle yapılan her sonlu örtü için işler. Demek ki $N(\lambda)$, $N_1$'in bütün kareler üzerinden toplamından büyük değildir. Alanlar, $C 2^{-J} \lambda \le 2C\sqrt\lambda$ farkıyla, $\frac{|U|\lambda}{4\pi}$ verir. Öteki terimler en çok şudur:
$$ C\sqrt\lambda \Big( \sum_{i=0}^J m_i 2^{-i} + m_* 2^{-J} \Big) \le C\sqrt\lambda \, (J + 2) \le C\sqrt\lambda \log\lambda \qquad (\lambda \ge 2) , $$
çünkü $J \le \log_2 \sqrt\lambda$'dır. Bir satırdaki $C$ sabitleri farklı olabilir.
:::

::: solution exr:psv-isospectral
*Madde 1.* @thm:psv-weyl gereğince $N(\lambda)$ fonksiyonu $|U|$'yu belirler.

*Madde 2, dönüşüm.* $i$ üçgeni üzerindeki fonksiyonun, yansımalarla $T$'ye katlanmış hâline $f_i$ diyelim. $f'$, $U'$ üzerinde şunlarla verilen fonksiyon olsun:
$$ \begin{aligned} f_0' &= f_1 + f_2 + f_4 , & f_1' &= f_0 + f_5 - f_4 , & f_2' &= f_0 + f_3 - f_1 , & f_4' &= f_0 + f_6 - f_2 , \\ f_6' &= f_2 - f_5 - f_3 , & f_5' &= f_4 - f_3 - f_6 , & f_3' &= f_1 - f_6 - f_5 . \end{aligned} $$
$f$, $U$ üzerinde bir test fonksiyonu olsun. $f_i$ ve $f_j$ fonksiyonları, $i$ ve $j$ üçgenlerinin yapıştırıldığı bir kenarda uyuşur ve $i$'nin $\partial U$ üzerinde olan her kenarında $f_i = 0$'dır. Demek ki $T$'nin kenarlarında şunlar geçerlidir:
$$ \begin{aligned} a&: & f_0 &= f_1 , & f_2 &= f_5 , & f_3 &= f_4 = f_6 = 0 , \\ b&: & f_0 &= f_2 , & f_4 &= f_3 , & f_1 &= f_5 = f_6 = 0 , \\ c&: & f_0 &= f_4 , & f_1 &= f_6 , & f_2 &= f_3 = f_5 = 0 . \end{aligned} $$
$U'$'nün $a$ kenarını kontrol edelim. $0'$ ve $1'$ üçgenleri orada yapıştırılmıştır ve $f_0' = f_0 + f_2 = f_0 + f_5 = f_1'$'dür. $4'$ ve $3'$ de yapıştırılmıştır ve $f_4' = f_0 - f_2 = f_1 - f_5 = f_3'$'tür. Öteki üçü $\partial U'$ üzerindedir ve $f_2' = f_0 - f_1 = 0$, $f_6' = f_2 - f_5 = 0$, $f_5' = 0$'dır. $b$ ve $c$ üzerinde kontrol aynıdır, çünkü $a \to b \to c \to a$, $1 \to 2 \to 4 \to 1$, $5 \to 3 \to 6 \to 5$ değişimi, üs işaretli olanlarda da, bütün kuralları kendilerine gönderir. Demek ki $f'$ süreklidir, her kapalı üçgen üzerinde pürüzsüzdür ve $\partial U'$ üzerinde $0$'dır. Buradan, @prop:psv-classical önermesinin ispatındaki gibi, $f' \in V(U')$'dür; yalnız burada yumuşatılmış gradyanlar $L^2$'de yakınsar. Limit alınarak $f \mapsto f'$, $V(U)$'dan $V(U')$'ye sınırlı bir $M$ dönüşümüdür.

*Madde 2, geri dönüş yolu.* $v \in V(U')$ için $M^* v$, transpoze matrisle, $U$ üzerinde $0, 1, \dots, 6$ üçgenlerindeki değerleri sırayla şunlar olan fonksiyon olsun:
$$ \begin{aligned} & v_1' + v_2' + v_4' , \quad v_0' - v_2' + v_3' , \quad v_0' - v_4' + v_6' , \quad v_2' - v_6' - v_5' , \\ & v_0' - v_1' + v_5' , \quad v_1' - v_6' - v_3' , \quad v_4' - v_5' - v_3' \end{aligned} $$
Aynı kontrol $M^* v \in V(U)$ olduğunu gösterir. Örneğin $a$ üzerinde $0$ ve $1$ üçgenleri yapıştırılmıştır ve orada $v_1' + v_4' = v_0' + v_3'$ geçerlidir. Yansımalar $uv$'nin ve $\nabla u \cdot \nabla v$'nin integrallerini korur. Demek ki transpoze matris kuralı $\langle Mf, v \rangle = \langle f, M^* v \rangle$ ve $D(Mf, v) = D(f, M^* v)$ verir. $f$, $U$'nun $\lambda$'ya ait bir özfonksiyonuysa bütün $v \in V(U')$'ler için şu geçerlidir:
$$ D(Mf, v) = D(f, M^* v) = \lambda \langle f, M^* v \rangle = \lambda \langle Mf, v \rangle . $$

*Madde 2, hiçbir özfonksiyon kaybolmaz.* $Mf = 0$ olsun. $s = f_3 + f_5 + f_6$ koyun. $f_0' = 0$ denklemi ve $f_1' = f_2' = f_4' = 0$'ın toplamı $3f_0 + s = 0$ verir. Son üç denklemin toplamı $-2s = 0$ verir. Demek ki $s = 0$ ve $f_0 = 0$'dır; o zaman $f_5 = f_4$, $f_3 = f_1$, $f_6 = f_2$'dir. Şimdi $f_6' = f_2 - f_4 - f_1 = 2f_2$'dir ve aynı yolla $f_4 = f_1 = 0$'dır. Demek ki $M$ birebirdir, transpoze matris de öyledir. Buradan $\lambda$'ya ait özuzayların $U$ ve $U'$'deki boyutları aynıdır.

*Madde 3.* $\alpha$, $\beta$, $\gamma$, $T$'nin $a$, $b$, $c$ karşısındaki, hepsi $60$ dereceye yakın olan açıları olsun. İki bölgede de $0$ ya da $0'$ üçgeninin her köşesinde dört üçgen buluşur. Demek ki $180$ derecenin üstündeki açılar yalnızca $4\alpha$, $4\beta$ ve $4\gamma$'dır ve bunlar farklıdır. Bir eşlik dönüşümü $4\beta$'lı köşeyi $4\beta$'lı köşeye gönderirdi. $U$'da oradaki üçgenler $6, 1, 0, 4$'tür ve orada biten iki sınır kenarının da uzunluğu $a$'dır. $U'$'de bunlar $1', 0', 4', 3'$'tür ve iki kenarın da uzunluğu $c$'dir. $a \ne c$ olduğundan bir eşlik dönüşümü yoktur.
:::

::: solution exr:psv-count-disc
`examples/N9/eigen` içindeki `CountDisc` fonksiyonu, $J_m$'nin $(0, \sqrt\lambda]$ içindeki sıfırlarının sayılarını, $m = 0$ için bir kez, $m \ge 1$ için iki kez toplar.

| $\lambda$ | $N(\lambda)$ | $\frac\lambda4$ | $\frac\lambda4 - \frac{\sqrt\lambda}{2}$ |
|---|---|---|---|
| $100$ | $21$ | $25$ | $20$ |
| $400$ | $92$ | $100$ | $90$ |
| $1000$ | $232$ | $250$ | $234.2$ |
| $2500$ | $604$ | $625$ | $600$ |
| $10\,000$ | $2456$ | $2500$ | $2450$ |

$N$'nin $\frac\lambda4$'e oranı $0.84$'ten $0.98$'e gider. İkinci terim olan $\frac{2\pi\sqrt\lambda}{4\pi} = \frac{\sqrt\lambda}{2}$ ile hata bütün tabloda en çok $6$'dır. Sıfırı olmayan ilk $m$'de durulabilir, çünkü $j_{m,1}$, $m$ ile büyür (@ex:frob-interlace).
:::

::: solution exr:psv-lean
Dalganın $x$'e göre türevi önce bir fonksiyon olarak, sonra bir kez daha noktada bulunur.

```lean
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

theorem rod_mode (n : ℕ) (x t : ℝ) :
    deriv (fun s => exp (-(n : ℝ) ^ 2 * s) * sin (n * x)) t =
      deriv (deriv fun y => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) x ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * 0) = 0 ∧
    exp (-(n : ℝ) ^ 2 * t) * sin (n * π) = 0 := by
  have h1 : deriv (fun y : ℝ => exp (-(n : ℝ) ^ 2 * t) * sin (n * y)) =
      fun y => exp (-(n : ℝ) ^ 2 * t) * (cos (n * y) * n) := by
    funext y
    have h := ((hasDerivAt_id y).const_mul (n : ℝ)).sin.const_mul (exp (-(n : ℝ) ^ 2 * t))
    simpa using h.deriv
  have h2 := ((hasDerivAt_id x).const_mul (n : ℝ)).cos.mul_const (n : ℝ)
  have h3 := h2.const_mul (exp (-(n : ℝ) ^ 2 * t))
  have h4 := ((hasDerivAt_id t).const_mul (-(n : ℝ) ^ 2)).exp.mul_const (sin (n * x))
  refine ⟨?_, by simp, by simp⟩
  rw [h1]
  have h3' := h3.deriv
  have h4' := h4.deriv
  simp only [id, mul_one] at h3' h4'
  rw [h3', h4']
  ring
```
:::
