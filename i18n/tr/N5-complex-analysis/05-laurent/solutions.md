---
title: Çözümler
source: content/N5-complex-analysis/05-laurent/solutions.md
source_hash: "b9604fa4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:laur-annulus
1. $\sum_{n \ge 0} 2^{-n} z^n$ kısmı $|z| < 2$ için yakınsar, $\sum_{n \ge 1} 2^{-n} z^{-n}$ kısmı ise $|z| > \frac12$ için yakınsar. Böylece seri $\frac12 < |z| < 2$ üzerinde yakınsar ve toplamı $\frac{2}{2 - z} + \frac{1}{2z - 1}$ olur.
2. @eq:laur-estimate eşitsizliğinde $\rho = 2$ alın. O zaman $M(2) \le 5$ olur, yani $|c_n| \le 5 \cdot 2^{-n}$.
3. $|z| > 2$ olan bir noktada yakınsaklık, negatif olmayan kısım için $R > 2$ verir. $0$'a yakın noktalarda yakınsaklık ise negatif kısım için küçük bir $r$ verir. Böylece seri $r < |z| < R$ üzerinde yakınsar ve bu halka $1 < |z| < 2$ bölgesini içerir.
:::

::: answer chk:laur-examples
1. $u = z - 1$ koyun. $|u| > 1$ için $\frac1z = \frac{1}{u} \cdot \frac{1}{1 + 1/u} = \sum_{n \ge 1} (-1)^{n-1} u^{-n}$ olur. Böylece $f = \frac1u - \frac1z = \sum_{n \ge 2} (-1)^n (z - 1)^{-n}$ bulunur.
2. $\sin^2 z = z^2 (1 - \frac{z^2}{3} + \frac{2z^4}{45} - \cdots)$ olduğundan $\frac{1}{\sin^2 z} = \frac{1}{z^2} + \frac13 + \frac{z^2}{15} + \cdots$ olur.
3. $z^2 e^{1/z} = \sum_n z^{2 - n}/n!$ serisinde $z^{-1}$ kuvveti için $n = 3$ olur. İntegralin $2\pi i$'ye bölümü $c_{-1} = \frac16$ eder.
:::

::: answer chk:laur-classification
1. $\frac{1 - \cos z}{z^2} = \frac12 - \frac{z^2}{24} + \cdots$ ifadesinin kaldırılabilir tekil noktası vardır ve değeri $\frac12$'dir. $\frac{\cos z}{z^3}$ ifadesinin bir kutbu vardır. $z \sin \frac1z = \sum_k (-1)^k z^{-2k}/(2k + 1)!$ ifadesinin esaslı tekil noktası vardır.
2. $\frac{e^z}{z^2} = \frac{1}{z^2} + \frac1z + \frac12 + \cdots$ olduğundan esas kısım $\frac{1}{z^2} + \frac1z$ olur.
3. $|z f(z)| \le |z|^{1/2} \to 0$ olduğundan @thm:laur-riemann-removable teoreminin genel biçimi uygulanır. Genişleme $0$'da sürekli olduğundan $f$, $0$'ın yakınında sınırlıdır.
:::

::: answer chk:laur-poles
1. $z^2 \sin z$ ifadesinin $0$'da mertebesi $3$ olan bir sıfırı vardır, bu yüzden ilk fonksiyonun mertebesi $3$ olan bir kutbu vardır. İkincisinde $e^z - 1$ basit bir sıfıra sahiptir, bu yüzden @eq:laur-quotient eşitliği mertebesi $3$ olan bir kutup verir.
2. $g(z) = z$ ve $h(z) = z^4 - 1$ için $c_{-1} = g(i)/h'(i) = i/(4i^3) = -\frac14$ olur.
3. $e^z - 1$ ifadesinin sıfırları $2\pi i k$ noktalarıdır ve orada türev $e^z = 1$, yani $0$ değildir. Bu yüzden kutuplar $2\pi i k$, $k \in \mathbb{Z}$ noktalarıdır ve hepsi basittir.
:::

::: answer chk:laur-essential
1. $1/z = 2\pi i k$ ve $k \ne 0$ olmalıdır, yani $z = -i/(2\pi k)$. O zaman $|z| < 0.01$ koşulu ancak ve ancak $|k| \ge 16$ ise sağlanır.
2. $w = 0$ ile @thm:laur-casorati-weierstrass teoremine göre her $D'(a, 1/n)$ içinde $|f(z_n)| < 1/n$ olan bir $z_n$ noktası vardır.
3. $\sin \frac1z = \sum_k (-1)^k z^{-2k - 1}/(2k + 1)!$ serisinde sonsuz çoklukta negatif kuvvet vardır. $\sin(\frac{\pi}{2} + iy) = \cosh y$ olduğundan $z_n = 1/(\frac{\pi}{2} + 2\pi n + i \ln(2 + \sqrt3))$ noktaları $\sin(1/z_n) = 2$ koşulunu sağlar ve $z_n \to 0$ olur.
:::

::: answer chk:laur-infinity
1. $\frac{z^3 + 1}{z - 2}$ ifadesinin $\infty$'da mertebesi $2$ olan bir kutbu vardır. $\sin z$ ifadesinin orada esaslı tekil noktası vardır. $e^{1/z}$ ifadesinin kaldırılabilir tekil noktası vardır ve değeri $1$'dir.
2. $g(w) = f(1/w)$ koyun. O zaman $0 < |w| \le 1$ için $|w^3 g(w)| \le 5$ olur, bu yüzden $w^3 g(w)$ ifadesinin $0$'da kaldırılabilir tekil noktası vardır. Böylece $g$ orada mertebesi en çok $3$ olan bir kutba ya da kaldırılabilir tekil noktaya sahiptir. @thm:laur-entire-polynomial teoremine göre $f$, derecesi en çok $3$ olan bir polinomdur.
3. $|z| > 1$ için $\frac{z^3}{z^2 - 1} = z + \frac{z}{z^2 - 1} = z + z^{-1} + z^{-3} + \cdots$ olur, bu yüzden $\infty$'daki esas kısım $z$'dir.
:::

::: answer chk:laur-partial-fractions
1. $\frac{z^3}{z^2 - 1} = z + \frac{1/2}{z - 1} + \frac{1/2}{z + 1}$.
2. $2$'de katsayı $\frac14$'tür. $0$'da $g(z) = 1/(z - 2)$ için $g(0) = -\frac12$ ve $g'(0) = -\frac14$ olur. Böylece $\frac{1}{z^2(z - 2)} = -\frac{1}{2z^2} - \frac{1}{4z} + \frac{1}{4(z - 2)}$ bulunur.
3. İki tarafı $z$ ile çarpın ve $z \to \infty$ yapın. Sol taraf $n \ge 2$ için $0$'a, sağ taraf $\frac1n \sum_k \omega^k$ değerine yakınsar.
:::

## Alıştırmalar

::: solution exr:laur-annuli
1. $f = \frac{1}{z - 2} - \frac{1}{z - 1}$ yazın. $|z| < 1$ üzerinde $f(z) = \sum_{n \ge 0} (1 - 2^{-n-1}) z^n$ olur. $1 < |z| < 2$ üzerinde $f(z) = -\sum_{n \ge 1} z^{-n} - \sum_{n \ge 0} 2^{-n-1} z^n$ olur. $|z| > 2$ üzerinde $\frac{1}{z - 2} = \sum_{n \ge 1} 2^{n-1} z^{-n}$ olduğundan $f(z) = \sum_{n \ge 2} (2^{n-1} - 1) z^{-n}$ bulunur.
2. $\frac{1}{z^2(1 - z)} = \sum_{n \ge 0} z^{n - 2} = z^{-2} + z^{-1} + 1 + z + \cdots$.
:::

::: solution exr:laur-types
1. $z \ne 1$ için $\frac{z^2 - 1}{z - 1} = z + 1$ olur: kaldırılabilir, değeri $2$. $\frac{\sin z}{z^2} = \frac1z - \frac{z}{6} + \cdots$: basit bir kutup.
2. $z^2 \sin \frac1z = \sum_k (-1)^k z^{1 - 2k}/(2k + 1)!$ ve $\cos \frac1z = \sum_k (-1)^k z^{-2k}/(2k)!$ ifadelerinde sonsuz çoklukta negatif kuvvet vardır: ikisi de esaslıdır.
3. @eq:laur-bernoulli ile $\frac{1}{e^z - 1} = \frac1z \cdot \frac{z}{e^z - 1} = \frac1z - \frac12 + \frac{z}{12} - \cdots$ olur. Bu yüzden tekil nokta kaldırılabilirdir ve değeri $-\frac12$'dir.
:::

::: solution exr:laur-pole-orders
1. $(z^2 + 1)^2 = (z - i)^2 (z + i)^2$ ifadesinin $i$'de mertebesi $2$ olan bir sıfırı vardır: mertebesi $2$ olan bir kutup. $0$'da $\sin^2 z$ mertebesi $2$, $z$ ise mertebesi $1$ olan bir sıfıra sahiptir, bu yüzden @eq:laur-quotient eşitliği basit bir kutup verir.
2. $z(e^z - 1)$ ifadesinin $0$'da mertebesi $2$ olan bir sıfırı vardır: mertebesi $2$ olan bir kutup. $\pi$'de $\sin^2 z$ mertebesi $2$, $z - \pi$ ise mertebesi $1$ olan bir sıfıra sahiptir: basit bir kutup.
:::

::: solution exr:laur-principal-parts
1. $e^z = e \cdot e^{z - 1} = e (1 + (z - 1) + \cdots)$ olduğundan $1$'deki esas kısım $\frac{e}{(z - 1)^2} + \frac{e}{z - 1}$ olur.
2. $z \sin z = z^2 (1 - \frac{z^2}{6} + \cdots)$ olduğundan $\frac{1}{z \sin z} = \frac{1}{z^2} + \frac16 + \cdots$ olur. Esas kısım $\frac{1}{z^2}$'dir.
3. $\cot$ fonksiyonunun periyodu $\pi$'dir, yani $\cot z = \cot(z - k\pi)$ olur ve @eq:laur-cot eşitliği esas kısım olarak $\frac{1}{z - k\pi}$ verir.
:::

::: solution exr:laur-integrals
1. $z^k e^{1/z} = \sum_{n \ge 0} z^{k - n}/n!$ olur ve $z^{-1}$ kuvveti için $n = k + 1$ olur. Böylece integral $k \ge -1$ için $2\pi i/(k + 1)!$, $k \le -2$ için $0$ olur.
2. $C(0, 2)$ çemberi $|z| > 1$ bölgesinde yer alır ve orada @ex:laur-three-annuli örneğindeki seride $z^{-1}$ kuvveti yoktur. Bu yüzden ilk integral $0$'dır. $C(0, 1)$ çemberi $0 < |z| < \pi$ bölgesinde yer alır ve orada @eq:laur-cot eşitliğinde $c_{-1} = 1$ olur. Bu yüzden ikinci integral $2\pi i$'dir.
:::

::: solution exr:laur-bessel
1. $z \ne 0$ için $\sum_j z^j/j!$ ve $\sum_k z^{-k}/k!$ serileri mutlak yakınsar, bu yüzden terimlerinin çarpımları herhangi bir sırayla toplanabilir. $j - k = n$ olan terimleri toplayın: $c_n = \sum_{k \ge \max(0, -n)} \frac{1}{(k + n)! \, k!}$. Bu, $n \ge 0$ için verilen formüldür. $z$ yerine $1/z$ yazılınca fonksiyon değişmez, bu yüzden @prop:laur-uniqueness ile $c_{-n} = c_n$ olur.
2. @eq:laur-coefficients eşitliğinde $\rho = 1$ ve $\zeta = e^{it}$ alın: $c_n = \frac{1}{2\pi} \int_0^{2\pi} e^{2 \cos t} e^{-int} \, dt$. $t \mapsto 2\pi - t$ değişken değiştirmesi, $\sin nt$ içeren kısmın $0$ olduğunu ve kosinüs kısmının $[0, 2\pi]$ üzerindeki integralinin $[0, \pi]$ üzerindeki integralin iki katı olduğunu gösterir.
3. $c_0 = \sum 1/(k!)^2 = 2.279585$ ve $c_1 = \sum 1/(k! (k + 1)!) = 1.590637$.
:::

::: solution exr:laur-bernoulli-numbers
1. $n = 6$ ile: $1 - \frac72 + \frac{21}{6} - \frac{35}{30} + 7B_6 = 0$, yani $B_6 = \frac{1}{42}$. $n = 8$ ile: $1 - \frac92 + 6 - \frac{126}{30} + \frac{84}{42} + 9B_8 = 0$, yani $B_8 = -\frac{1}{30}$.
2. $c = \cot z$ ile $2 \cot 2z = (c^2 - 1)/c$ olur, yani $\cot z - 2\cot 2z = 1/c = \tan z$. @eq:laur-cot ile
$$ \tan z = \sum_{k \ge 1} \frac{(-4)^k (1 - 4^k) B_{2k}}{(2k)!} z^{2k - 1} = z + \frac{z^3}{3} + \frac{2z^5}{15} + \cdots , $$
her iki serinin de yakınsadığı $0 < |z| < \pi/2$ için geçerlidir. $k = 0$ terimleri birbirini götürür.
3. Yarıçap $\pi/2$'dir. $\tan z$ fonksiyonu $|z| < \pi/2$ üzerinde holomorftur ve $\pm \pi/2$'nin yakınında sınırlı değildir.
:::

::: solution exr:laur-tan-cot
1. $\sin z$ ifadesinin sıfırları $k\pi$ noktalarıdır (@prop:cps-trig-zeros) ve $\cos k\pi = \pm 1 \ne 0$ olur. Yani bunlar basit sıfırlardır, $\cot z$ orada basit kutuplara sahiptir ve @eq:laur-simple-pole ile $c_{-1} = \cos k\pi / \cos k\pi = 1$ bulunur.
2. $\cos z$ ifadesinin sıfırları $a = \frac{\pi}{2} + k\pi$ noktalarıdır ve orada $\sin a = \pm 1$ olur. Böylece $c_{-1} = \sin a / (-\sin a) = -1$ olur.
3. $h(z) = \sin \pi z$ ile $h'(n) = \pi \cos \pi n = (-1)^n \pi$ olur. Bu yüzden $\pi \cot \pi z$ için $c_{-1} = \pi \cos \pi n / h'(n) = 1$, $\pi/\sin \pi z$ için $c_{-1} = \pi/h'(n) = (-1)^n$ olur.
:::

::: solution exr:laur-infinity-types
1. $\sin z = \sum (-1)^k z^{2k+1}/(2k + 1)!$ ifadesinde sonsuz çoklukta pozitif kuvvet vardır: $\infty$'da esaslıdır. $|z| > 1$ için $\frac{z}{z^2 + 1} = z^{-1} - z^{-3} + \cdots$ olur: $\infty$'da kaldırılabilirdir ve değeri $0$'dır. $P(1/z)$ ifadesinde yalnızca pozitif olmayan kuvvetler vardır: kaldırılabilirdir ve değeri $P(0)$'dır.
2. $A(0; 0, \infty)$ üzerindeki Laurent serisi, $0$'daki ve $\infty$'daki seridir. $0$'da kaldırılabilir olmak $n < 0$ için $c_n = 0$ demektir, $\infty$'da kaldırılabilir olmak ise $n > 0$ için $c_n = 0$ demektir. Böylece $f = c_0$ olur.
3. $0$'da bir kutup, $c_n \ne 0$ olan $n < 0$ değerlerini sonlu çoklukta bırakır. $\infty$'da bir kutup ise $c_n \ne 0$ olan $n > 0$ değerlerini sonlu çoklukta bırakır.
:::

::: solution exr:laur-laurent-proof
1. $|z - a| < \rho < \rho' < R$ olsun. $\zeta \mapsto f(\zeta)/(\zeta - z)$ fonksiyonu, iki çemberi de içeren $A(a; \max(r, |z - a|), R)$ dairesel halkasında holomorftur, bu yüzden @eq:cint-annulus eşitliği eşit integraller verir. Sabit bir $\rho$ için integrali $\zeta = a + \rho e^{it}$ ile $t \in [0, 2\pi]$ üzerinden yazın. İntegrant $(t, z)$ bakımından sürekli, $z \in D(a, \rho)$ bakımından holomorftur, bu yüzden @prop:cif-integral-holomorphic, $f_1$'in $D(a, \rho)$ üzerinde holomorf olduğunu gösterir. Bu diskler $D(a, R)$'yi örter.
2. Aynı argüman $|z - a| > \rho$ üzerinde de işler. $M = \max_{C(a, \rho)} |f|$ olsun. $|z - a| \ge 2\rho$ için $|\zeta - z| \ge |z - a|/2$ olur, bu yüzden $|f_2(z)| \le 2\rho M/|z - a| \to 0$ olur.
3. @eq:cif-annulus eşitliği, $f = f_1 + f_2$ demektir. Eğer ayrıca $f = g_1 + g_2$ ise dairesel halka üzerinde $f_1 - g_1 = g_2 - f_2$ olur. Bu yüzden $D(a, R)$ üzerinde $f_1 - g_1$'e, $|z - a| > r$ üzerinde $g_2 - f_2$'ye eşit olan fonksiyon iyi tanımlıdır ve tam fonksiyondur. $\infty$'da $0$'a yakınsar, bu yüzden sınırlıdır ve @thm:cif-liouville ile $0$ sabitidir.
4. @thm:laur-laurent teoreminin ispatındaki geometrik seriler $f_1(z) = \sum_{n \ge 0} c_n (z - a)^n$ ve $f_2(z) = \sum_{n \ge 1} c_{-n} (z - a)^{-n}$ verir.
:::

::: solution exr:laur-riemann-proof
1. $(h(z) - h(a))/(z - a) = (z - a) f(z) \to 0$, yani $h'(a) = 0$.
2. $h$ fonksiyonu $D'(a, r)$ üzerinde holomorftur ve $a$'da karmaşık türevlenebilirdir, bu yüzden $D(a, r)$ üzerinde holomorftur. @thm:cif-analytic ile orada $h(z) = \sum_n a_n (z - a)^n$ olur, burada $a_0 = h(a) = 0$ ve $a_1 = h'(a) = 0$. Böylece $z \ne a$ için $f(z) = \sum_{n \ge 2} a_n (z - a)^{n - 2}$ olur ve seri $D(a, r)$ üzerinde holomorftur.
3. $f(z) = 1/(z - a)$ için $(z - a) f(z) = 1$ olur ama $a$ bir kutuptur.
:::

::: solution exr:laur-cw-proof
1. @thm:laur-casorati-weierstrass teoremine göre her $D'(a, 1/n)$ içinde $|f(z_n) - w| < 1/n$ olan bir $z_n$ noktası vardır.
2. @thm:laur-entire-polynomial teoremine göre $\infty$, $f$'nin esaslı tekil noktasıdır, bu yüzden $g(u) = f(1/u)$ fonksiyonunun $0$'da esaslı tekil noktası vardır. Madde 1, $g(u_n) \to w$ olan $u_n \to 0$ dizisini verir. $z_n = 1/u_n$ koyun.
3. $f^2$ fonksiyonu $a$'nın yakınında sınırlı olsaydı $f$ de $a$'nın yakınında sınırlı olurdu ve $a$, $f$ için kaldırılabilir olurdu. $|f^2| \to \infty$ olsaydı $|f| \to \infty$ olurdu ve $a$, $f$'nin kutbu olurdu. Bu yüzden $f^2$ ne $a$'nın yakınında sınırlıdır ne de $\infty$'a ıraksar ve tekil noktası esaslıdır.
:::

::: solution exr:laur-rational-proof
1. $a_j$'nin yakınında @thm:laur-pole-order ile $f = g_j/(z - a_j)^{m_j}$ olur, bu yüzden $Qf$ ifadesinin orada kaldırılabilir tekil noktası vardır ve tam bir fonksiyona genişler. $\infty$'da $f$ ya sınırlıdır ya da mertebesi bir $m$ sayısı olan bir kutba sahiptir, bu yüzden büyük $|z|$ için $|f(z)| \le C |z|^m$ olur ve $|Q f| \le C' |z|^{m + \deg Q}$ olur. O zaman $u^{m + \deg Q} (Qf)(1/u)$, $0$'ın yakınında sınırlıdır, bu yüzden $Qf$ ifadesinin $\infty$'da bir kutbu ya da kaldırılabilir tekil noktası vardır. @thm:laur-entire-polynomial teoremine göre $Qf$ bir polinomdur ve $f = (Qf)/Q$ olur.
2. $f = P/Q$ yazın, ortak sıfır olmasın, $p = \deg P$, $q = \deg Q$ olsun. $\mathbb{C}$ içinde $f$, mertebeyle sayıldığında $p$ sıfıra ve $q$ kutba sahiptir; bu, cebirin temel teoremi (@thm:cif-fta) ve @eq:laur-quotient ile görülür. $P^*(u) = u^p P(1/u)$ ve $Q^*(u) = u^q Q(1/u)$ ile, bunlar $0$'da sıfırdan farklı değer alan polinomlardır, $f(1/u) = u^{q - p} P^*(u)/Q^*(u)$ olur. Bu yüzden $\infty$'da, $q > p$ ise mertebesi $q - p$ olan bir sıfır, $p > q$ ise mertebesi $p - q$ olan bir kutup vardır. Toplamda $\max(p, q)$ sıfır ve $\max(p, q)$ kutup bulunur.
3. $w \in \mathbb{C}$ için $f - w$ ifadesi, $f$ ile aynı kutuplara sahip bir rasyonel fonksiyondur, bu yüzden $\max(p, q)$ sıfıra sahiptir. $\infty$ değeri kutuplarda, $\max(p, q)$ kez alınır.
:::

::: solution exr:laur-little-picard
$f - a$ fonksiyonu, $f$ ile aynı sonlu mertebeye sahiptir ve sıfırı yoktur. Bölüm 11'deki olguya göre bir $p$ polinomu için $f - a = e^{p}$ olur. Şimdi $e^{p}$, $b - a \ne 0$ değerini almaz, bu yüzden $p$, $\operatorname{Log}(b - a)$ değerini almaz. Sabit olmayan bir polinom, @thm:cif-fta ile her değeri alır. Bu yüzden $p$ sabittir ve $f$ de sabittir.
:::

::: solution exr:laur-largest-annulus
1. $\rho_+ = 1/\limsup |c_n|^{1/n}$ ve $\rho_- = \limsup |c_{-n}|^{1/n}$ olsun. Seri $A(a; r, R)$ üzerinde yakınsar, bu yüzden $\rho_- \le r < R \le \rho_+$ olur. Toplamı $A(a; \rho_-, \rho_+)$ üzerinde holomorftur ve $A(a; r, R)$ üzerinde $f$'ye eşittir, bu yüzden $f$, $A(a; \rho_-, \rho_+)$ üzerine genişler. Tersine, $F$ fonksiyonu $f$'yi $A(a; r', R')$ üzerine genişletsin. $F$'nin Laurent serisi $A(a; r, R)$ üzerinde $f$'ye yakınsar, bu yüzden @prop:laur-uniqueness ile $c_n$ katsayılarına sahiptir. $A(a; r', R')$ üzerinde yakınsar, bu yüzden $\rho_- \le r'$ ve $\rho_+ \ge R'$ olur. Böylece $\rho_- = r^*$ ve $\rho_+ = R^*$ olur.
2. $1/\rho_2 > \limsup |c_n|^{1/n}$ olduğundan, belli bir $n_0$'dan büyük her $n$ için $|c_n| \le \rho_2^{-n}$ olur. Aynısı $c_{-n}$ için $\rho_1^n$ ile geçerlidir. Geriye kalan sonlu sayıdaki $n$ için $C$'yi yeterince büyük alın.
3. $1/\sin z$ fonksiyonu $0 < |z| < \pi$ üzerinde holomorftur ve $0$'ın ve $\pm\pi$'nin yakınında sınırlı değildir. Bu yüzden $r^* = 0$ ve $R^* = \pi$ olur ve $\limsup |c_n|^{1/n} = 1/\pi$ bulunur.
:::

::: solution exr:laur-compute
1. Program $c_0 = 2.2795853$, $c_{\pm 1} = 1.5906369$, $c_{\pm 2} = 0.6889484$ ve $c_{\pm 3} = 0.2127400$ verir; bunlar yazdırılan bütün basamaklarda @exr:laur-bessel ile uyuşur. @eq:laur-aliasing ile hata yaklaşık $c_{32} < 10^{-35}$ kadardır, yani yuvarlama hatasının altındadır.
2. Değerler $-1.7558$, $-1.2274$ ve $-1.0356$'dır, oysa $c_0 = -1$. $|z| < 1$ üzerinde $n \ge 0$ için $c_n = -1$ ve $n \ge 2$ için $c_{-n} = 0$ olur. Bu yüzden @eq:laur-aliasing eşitliği $\tilde c_0 = -1 - \sum_{l \ge 1} 0.9^{lN} = -1 - 0.9^N/(1 - 0.9^N)$ verir ve bu, hesaplanan değerdir. Çember $1$'deki kutba yakındır, bu yüzden hata $N$ ile yavaş azalır.
:::

::: solution exr:laur-lean
İspat, `Complex.sin_bound` ile diskte $\|\sin z\|$ değerini $2\|z\|$ ile sınırlar, sonra $\|z\|$'ye böler.

```lean
import Mathlib

open Metric Set

example : DifferentiableOn ℂ
    (Function.update (fun z : ℂ => Complex.sin z / z) 0
      ((nhdsWithin (0 : ℂ) {0}ᶜ).limUnder (fun z : ℂ => Complex.sin z / z)))
    (ball (0 : ℂ) 1) := by
  apply Complex.differentiableOn_update_limUnder_of_bddAbove (ball_mem_nhds 0 one_pos)
  · intro z hz
    have hz0 : z ≠ 0 := fun h => hz.2 (by simp [h])
    exact ((Complex.differentiable_sin z).div differentiableAt_id hz0).differentiableWithinAt
  · refine ⟨2, ?_⟩
    rintro _ ⟨z, ⟨hz1, hz0⟩, rfl⟩
    have h1 : ‖z‖ ≤ 1 := le_of_lt (by simpa using hz1)
    have hz0' : z ≠ 0 := fun h => hz0 (by simp [h])
    have hpos : 0 < ‖z‖ := norm_pos_iff.mpr hz0'
    have hb := Complex.sin_bound h1
    have h3 : ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z‖ ^ 3 / 6 := by
      calc ‖z - z ^ 3 / 6‖ ≤ ‖z‖ + ‖z ^ 3 / 6‖ := norm_sub_le _ _
        _ = ‖z‖ + ‖z‖ ^ 3 / 6 := by simp [norm_pow]
    have h5 : ‖z‖ ^ 5 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 5)
    have h3' : ‖z‖ ^ 3 ≤ ‖z‖ := by
      simpa using pow_le_pow_of_le_one (norm_nonneg z) h1 (by norm_num : 1 ≤ 3)
    have hs : ‖Complex.sin z‖ ≤ 2 * ‖z‖ := by
      calc ‖Complex.sin z‖ = ‖(Complex.sin z - (z - z ^ 3 / 6)) + (z - z ^ 3 / 6)‖ := by
            rw [sub_add_cancel]
        _ ≤ ‖Complex.sin z - (z - z ^ 3 / 6)‖ + ‖z - z ^ 3 / 6‖ := norm_add_le _ _
        _ ≤ ‖z‖ ^ 5 / 100 + (‖z‖ + ‖z‖ ^ 3 / 6) := add_le_add hb h3
        _ ≤ 2 * ‖z‖ := by linarith
    show ‖Complex.sin z / z‖ ≤ 2
    rw [norm_div, div_le_iff₀ hpos]
    exact hs
```
:::
