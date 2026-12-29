---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/solutions.md
source_hash: "8f968c68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bsfn-opening
1. @eq:frob-bessel-derivative gereğince $\big( \frac{J_1(x)}{x} \big)' = -\frac{J_2(x)}{x}$'tir. Demek ki şiddetin türevi $-8 \, \frac{J_1(x) \, J_2(x)}{x^2}$'dir. $J_1$'in komşu iki sıfırı arasında şiddet pozitiftir ve iki uçta 0'dır. Demek ki orada, $J_2 = 0$ olan yerde bir maksimumu vardır. Bu aralıkta $J_2$'nin yalnızca bir sıfırı vardır (@ex:frob-interlace). 0 ile $j_{1,1}$ arasında hiç yoktur.
2. $\sin \alpha = 1.21967 \cdot \frac{500 \cdot 10^{-9}}{2.4} = 2.5410 \cdot 10^{-7}$'dir ve bu, $0.0524$ yay saniyesidir.
3. $J_1(j_{1,2}) = 0$ olduğundan $1 - 0.300116^2 = 0.909930$'dur. Demek ki ışığın yaklaşık $\%91.0$'ı içeridedir.
:::

::: answer chk:bsfn-second-solution
1. $f = \sqrt{2/(\pi z)}$ ile fonksiyonlar $J = f \sin z$ ve $Y = -f \cos z$'dir. $f'$'li terimler birbirini götürür ve $W = f^2 (\sin^2 z + \cos^2 z) = \frac{2}{\pi z}$'dir.
2. $J_\nu$'nün katları. Her çözüm $\alpha J_\nu + \beta Y_\nu$'dür ve $x \to 0+$ iken $Y_\nu(x) \to -\infty$'dur; bu, $\nu > 0$ için @rem:bsfn-second, $\nu = 0$ için @eq:bsfn-y0 gereğincedir.
3. Ortak bir sıfırda $W(J_\nu, Y_\nu)$ 0 olurdu, ama $\frac{2}{\pi z} \ne 0$'dır.
:::

::: answer chk:bsfn-integrals
1. İntegral $\int_0^\pi \cos(z \cos \theta) \sin \theta \, d\theta = \int_{-1}^1 \cos zt \, dt = \frac{2 \sin z}{z}$'dir. Çarpan $\sqrt{z/(2\pi)}$'dir. Çarpım $\sqrt{2/(\pi z)} \sin z = J_{1/2}(z)$'dir.
2. $t = 1$ için $1 = J_0(x) + 2 J_2(x) + 2 J_4(x) + \cdots$ elde ederiz. $t = i$ için sol taraf $e^{ix}$'tir ve gerçek kısım $\cos x = J_0(x) - 2 J_2(x) + 2 J_4(x) - \cdots$'tür. Sanal kısım $\sin x = 2 J_1(x) - 2 J_3(x) + \cdots$'tür.
3. $R = 1$ ile @ex:bsfn-disc gereğince bu, $k \ge 1$ olan $|\xi| = \frac{j_{1,k}}{2\pi}$ için olur.
:::

::: answer chk:bsfn-hankel
1. @eq:bsfn-half gereğince $H_{1/2}^{(1)}(z) = \sqrt{\frac{2}{\pi z}} \, (\sin z - i \cos z) = -i \sqrt{\frac{2}{\pi z}} \, e^{iz}$'dir.
2. $\ell \ge 4 - \frac12$, yani $\ell \ge 4$ gerekir. $\ell \le 3$ için Taylor formülünün kalanındaki $\nu - \frac12 - \ell$ üssü pozitiftir. O zaman $\big| 1 + \frac{isu}{2x} \big|^{\nu - 1/2 - \ell}$ en çok 1 değildir.
3. $H_0^{(1)}(iy)$, çünkü büyüklüğü $|e^{i \cdot iy}| = e^{-y}$ çarpı $y$'nin bir kuvvetidir. Öteki $e^y$ gibi büyür.
:::

::: answer chk:bsfn-zeros
1. $J_{-1/2}(x) = \sqrt{2/(\pi x)} \cos x$'tir. $\nu = -\frac12$ için $\beta = (k - \frac12)\pi$, $\nu = \frac12$ için $\beta = k\pi$'dir. İki durumda da $4\nu^2 - 1 = 0$'dır ve $\beta$ sıfırın kendisidir.
2. Toplam $\frac{1}{4 \cdot 2} = \frac18$'dir. İlk terimi toplamdan küçüktür, dolayısıyla $j_{1,1}^2 > 8$ ve $j_{1,1} > 2.828$'dir.
3. Onu Hurwitz teoremi için kullanırız. Limit fonksiyonunun birim çember üzerinde sıfırı olmamalıdır. Olsaydı, $G_{\mu_i}$ fonksiyonlarının bir sıfırı çemberi geçebilirdi.
:::

::: answer chk:bsfn-modified
1. $I_{1/2}(z) = \sqrt{\frac{2}{\pi z}} \, \sinh z$'dir. Seri, $J_{1/2}$'nin serisinin işaretsiz hâlidir.
2. $z^{-\nu} I_\nu(z) = 2^{-\nu} G_\nu(-z^2)$'dir. @thm:bsfn-zeros gereğince bu yalnızca $-z^2 = j_{\nu,k}^2$ için, yani $z = \pm i \, j_{\nu,k}$ için 0'dır.
3. $K_\nu$'nün katları. Her çözüm $\alpha I_\nu + \beta K_\nu$'dür. @cor:bsfn-modified-expansion gereğince $I_\nu(x) \to \infty$ ve $K_\nu(x) \to 0$'dır, dolayısıyla $\alpha = 0$'dır.
:::

::: answer chk:bsfn-fourier-bessel
1. $k \ne l$ için $\frac{2}{\pi^2 \sqrt{kl}} \int_0^1 \sin k\pi r \, \sin l\pi r \, dr = 0$ olduğunu söyler. Bu, sinüslerin ortogonalliğidir. $f$'nin Fourier-Bessel serisi, $\sqrt r \, f(r)$'nin Fourier sinüs serisi bölü $\sqrt r$'dir.
2. 1. adımda. $D$'nin $\pm j_k$'lerden biri olmayan bir sıfırında $A$ hakkında hiçbir şey bilmezdik ve $A/D$'nin orada bir kutbu olabilirdi.
3. Hayır. Teorem, $L^2((0, 1), r \, dr)$ normunda yakınsaklık verir. Tek bir noktanın ölçüsü 0'dır.
:::

::: answer chk:bsfn-addition
1. Düzgün yakınsaklık gereğince yalnızca $n = 0$ terimi kalır ve ortalama $J_0(a) \, J_0(b)$'dir. Demek ki dalganın $|x| = a$ çemberi üzerindeki ortalaması $J_0(a) \, J_0(|p|)$'dir.
2. $P_n(1) = 1$'dir. Gerçek kısımda $n = 2m$ çift sayılarına ait terimler vardır: $\cos r = \sum_{m=0}^{\infty} (4m + 1) (-1)^m j_{2m}(r)$.
3. Sol taraf $\int_{-1}^1 1 \, dt = 2$'dir. Sağ tarafta yalnızca, $\int_{-1}^1 P_n^2 \, dt = \frac{2}{2n + 1}$ ile, kareler kalır. Demek ki $\sum_{n=0}^{\infty} (2n + 1) \, j_n(r)^2 = 1$'dir.
:::

::: answer chk:bsfn-computing
1. $J_0(50)$ için Hankel açılımı, $J_{40}(10)$ için seri ve $J_{30}(35)$ için aşağı doğru indirgeme.
2. İki yönde de. Bütün mertebeler $x = 30$'dan küçüktür, dolayısıyla @pit:bsfn-upward gereğince yukarı doğru yol da zararsızdır.
3. Üçü: bir kez $j_{0,1} = 2.40$ ve $n = 1$ ile $n = -1$ için olmak üzere iki kez $j_{1,1} = 3.83$. Sonraki $j_{2,1} = 5.14$'tür. Pólya'nın sınırı $\frac{4^2}{4} = 4$'tür.
:::

::: answer chk:bsfn-link-ball
1. $R$'nin sınırlı olması koşulu. $l = 0$ için çözümler $\frac{\sin \kappa r}{r}$ ve $\frac{\cos \kappa r}{r}$'dir ve ikincisi sınırlı değildir.
2. $l = 0$ ve $\kappa > 0$ için koşul $j_0'(\kappa) = -j_1(\kappa) = 0$'dır. Bu, $\tan \kappa = \kappa$'dır. En düşük ton $\kappa = j_{3/2,1} = 4.49341$'dir. $\kappa = 0$ için çözüm sabittir ve ton yoktur.
:::

## Çözümler

::: solution exr:bsfn-three-halves
1. @eq:bsfn-derivative içindeki ikinci formül $\nu = \frac12$ ile $J_{3/2} = \frac{1}{2z} J_{1/2} - J_{1/2}'$'dür. @rem:bsfn-second gereğince $Y$ için de geçerlidir. @eq:bsfn-half ile
$$ J_{3/2}(z) = \sqrt{\frac{2}{\pi z}} \, \Big( \frac{\sin z}{z} - \cos z \Big) , \qquad Y_{3/2}(z) = - \sqrt{\frac{2}{\pi z}} \, \Big( \frac{\cos z}{z} + \sin z \Big) . $$
Kontrol için $f = \sqrt{2/(\pi z)}$ ile $J_{3/2} = f p$ ve $Y_{3/2} = f q$ yazın. O zaman $W = f^2 (p q' - p' q)$'dur. Burada $p' = \frac{\cos z}{z} - \frac{\sin z}{z^2} + \sin z$ ve $q' = \frac{\sin z}{z} + \frac{\cos z}{z^2} - \cos z$'dir. $p q' - p' q$ içinde $\frac1z$, $\frac{1}{z^2}$ ve $\frac{1}{z^3}$'lü bütün terimler birbirini götürür ve geriye 1 kalır. Demek ki $W = \frac{2}{\pi z}$'dir.
2. $\nu = \frac32$ için $\beta = (k + \frac12) \pi$ ve $\frac{4\nu^2 - 1}{8} = 1$'dir. Demek ki iki terim $\beta - \frac1\beta$'dır. $k = 1$ için bu, $6.8 \cdot 10^{-3}$ hatasıyla $4.712389 - 0.212207 = 4.500182$'dir. $k = 2$ için $1.4 \cdot 10^{-3}$ hatasıyla $7.853982 - 0.127324 = 7.726658$'dir. Hatalar yaklaşım eksi sıfırdır.
:::

::: solution exr:bsfn-maxima
1. $J_0' = -J_1$'dir. $J_1$'in sıfırları basittir (@thm:bsfn-zeros) ve $(0, j_{1,1})$ üzerinde $J_1 > 0$'dır. Demek ki $J_0'$, $j_{1,1}$'den önce negatiftir ve her $j_{1,k}$'de işaret değiştirir. $k$ tek sayı ise değişim eksiden artıyadır ve bu bir minimum verir. $k$ çift sayı ise artıdan eksiyedir ve bu bir maksimum verir.
2. @eq:bsfn-energy-derivative gereğince $J_0^2 + J_1^2$ fonksiyonu azalandır. $J_1$'in sıfırları yalıtılmış olduğundan kesin azalandır. $x = j_{1,k}$'deki değeri $J_0(j_{1,k})^2$'dir.
3. Genlik $\sqrt{2/(\pi \cdot 7.015587)} = 0.301237$'dir. Fark yalnızca $0.0011$'dir.
:::

::: solution exr:bsfn-mean-height
1. $(x J_1(x))' = x J_0(x)$ eşitliği $\int_0^a x \, J_0(x) \, dx = a \, J_1(a)$ verir.
2. Diskin alanı $\pi$'dir. $j = j_{0,k}$ ve $x = jr$ ile ortalama $\frac1\pi \cdot 2\pi \int_0^1 J_0(jr) \, r \, dr = \frac{2}{j^2} \cdot j \, J_1(j) = \frac{2 J_1(j)}{j}$'dir. $k = 1$ için $0.431755$, $k = 2$ için $-0.123283$'tür. $n \ge 1$ için ortalama 0'dır, çünkü $\int_0^{2\pi} \cos n\theta \, d\theta = 0$'dır.
3. @eq:bsfn-fb-coefficients ve 2. madde gereğince $c_k = \frac{2}{J_1(j)^2} \cdot \frac{J_1(j)}{j} = \frac{2}{j_{0,k} \, J_1(j_{0,k})}$'dir. Örneğin $c_1 = 1.601975$'tir.
:::

::: solution exr:bsfn-squares
*Fourier serisiyle.* Gerçek $x$ için $e^{ix \sin \theta}$ fonksiyonunun modülü 1'dir. @eq:bsfn-fourier gereğince Fourier katsayıları $J_n(x)$'tir ve seri $\theta$'ya göre düzgün yakınsar. Seriyi karmaşık eşleniğiyle çarpar ve terim terim integral alırız: $\sum_{n \in \mathbb{Z}} J_n(x)^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} 1 \, d\theta = 1$. $J_{-n}^2 = J_n^2$ olduğundan bu, istenen formüldür.

*Toplama teoremiyle.* @eq:bsfn-neumann içinde $a = b = x$ ve $\theta = 0$ koyun. Sol taraf $J_0(0) = 1$'dir.

*Karmaşık $x$.* Formül doğrudur. @eq:bsfn-bound ve $J_{-n} = (-1)^n J_n$ gereğince seri $|x| \le R$ için düzgün yakınsar, dolayısıyla sol taraf bir tam fonksiyondur. Gerçek $x$ için 1'dir, dolayısıyla her yerde 1'dir (@thm:cif-identity). Ama o zaman terimler artık pozitif olmak zorunda değildir ve $|J_n(x)| \le 1$ yanlıştır: örneğin $y > 0$ için $J_0(iy) = I_0(y) > 1$'dir.
:::

::: solution exr:bsfn-modulation
1. Bunlar $e^{ix \sin \theta} = \sum_n J_n(x) \, e^{in\theta}$'nın gerçek ve sanal kısmıdır. $J_{-n} = (-1)^n J_n$ ile
$$ \cos(x \sin \theta) = J_0(x) + 2 \sum_{m=1}^{\infty} J_{2m}(x) \cos 2m\theta , \qquad \sin(x \sin \theta) = 2 \sum_{m=0}^{\infty} J_{2m+1}(x) \sin (2m + 1)\theta . $$
İkinci serinin $\theta$'ya göre türevini alırız. $|J_n(x)| \le \frac{|x/2|^n}{n!}$ olduğundan yeni seri düzgün yakınsar, dolayısıyla buna izin vardır. $\theta = 0$'da $x = 2 \sum_m (2m + 1) \, J_{2m+1}(x)$ verir.
2. $e^{i\omega_0 t} e^{ix \sin \omega t}$'nin gerçek kısmını alırız:
$$ \cos(\omega_0 t + x \sin \omega t) = \sum_{n=-\infty}^{\infty} J_n(x) \cos (\omega_0 + n\omega) t . $$
Frekansı $\omega_0$ olan dalganın genliği $J_0(x)$'tir. İlk kez $x = j_{0,1} = 2.404826$'da 0'dır. Burada başka hiçbir terimin frekansının $-\omega_0$ olmadığını varsayıyoruz. Bir radyo istasyonu için bu bir kısıtlama değildir, çünkü $\omega$, $\omega_0$'dan çok küçüktür ve büyük $|n|$'li terimler son derece küçüktür.
:::

::: solution exr:bsfn-half-bound
@exr:bsfn-squares gereğince $2 J_n(x)^2 \le 1$'dir. Eşitlik, $m \ne n$ olan bütün $m \ge 0$ için $J_m(x) = 0$ demek olurdu. O zaman $J_0(0) = 1$ olduğundan $x \ne 0$'dır ve $\frac{2n}{x} J_n(x) = J_{n-1}(x) + J_{n+1}(x) = 0$'dır. Bu bir çelişkidir.

$n \ge 1$ tam sayılarından $N$ tanesi için $|J_n(x)| \ge \varepsilon$ ise $2 N \varepsilon^2 \le 2 \sum_{n \ge 1} J_n(x)^2 \le 1$'dir.
:::

::: solution exr:bsfn-hankel-wronskian
1. Wronskiyen her fonksiyona göre doğrusaldır ve $W(J, J) = W(Y, Y) = 0$'dır. Demek ki
$$ W(J + iY, J - iY) = -i \, W(J, Y) + i \, W(Y, J) = -2i \, W(J_\nu, Y_\nu) = - \frac{4i}{\pi z} $$
eşitliği @eq:bsfn-second-wronskian gereğince geçerlidir. Baş terimler $f = \sqrt{2/(\pi z)}$ ve $\omega' = 1$ ile $f e^{i\omega}$ ve $f e^{-i\omega}$'dır. Wronskiyenleri $f^2 (-i - i) = -\frac{4i}{\pi z}$, yani aynı fonksiyondur.
2. Gerçek $\nu$ ve $x > 0$ için $J_\nu$ ve $Y_\nu$ fonksiyonları gerçektir ve ortak sıfırları yoktur (@chk:bsfn-second-solution). Demek ki $H = H_\nu^{(1)}$ hiçbir yerde 0 değildir ve $M = |H| > 0$ ile türevlenebilir bir $\theta$ açısı seçebiliriz. O zaman $H' = (M' + i M \theta') \, e^{i\theta}$ ve $\operatorname{Im} (\overline H H') = M^2 \theta'$'dür. Öte yandan $\operatorname{Im} \big( (J - iY)(J' + iY') \big) = J Y' - J' Y = \frac{2}{\pi x}$'tir.
:::

::: solution exr:bsfn-kepler
1. $M(E) = E - e \sin E$ fonksiyonunun türevi $1 - e \cos E \ge 1 - e > 0$'dır. Demek ki $E$, $M$'nin $C^\infty$ sınıfından bir fonksiyonudur. Tek fonksiyondur ve $E(M + 2\pi) = E(M) + 2\pi$'dir. Demek ki $g = \frac ar = \frac{1}{1 - e \cos E} = \frac{dE}{dM}$ çifttir, periyodu $2\pi$'dir ve $C^\infty$ sınıfındandır. $n \ge 0$ için $M = E - e \sin E$ değişken değiştirmesini yaparız. O zaman
$$ \frac1\pi \int_{-\pi}^{\pi} g(M) \cos nM \, dM = \frac1\pi \int_{-\pi}^{\pi} \cos(nE - ne \sin E) \, dE = 2 J_n(ne) $$
eşitliği @eq:bsfn-fourier gereğince geçerlidir. $n = 0$ için bu 2'dir, dolayısıyla Fourier serisinin sabit terimi 1'dir. İki kısmi integrasyon katsayıların $O(n^{-2})$ olduğunu gösterir. Demek ki toplamları mutlak yakınsar ve @thm:fser-absolute-convergence gereğince seri $g$'ye düzgün yakınsar.
2. $M = 0$ için $E = 0$ ve $\frac ar = \frac{1}{1 - e}$'dir. $e = \frac12$ ile bu, $2 = 1 + 2 \sum_n J_n(\frac n2)$ verir, dolayısıyla toplam $\frac12$'dir.
:::

::: solution exr:bsfn-k-half
1. @eq:bsfn-i-series gereğince $I_{1/2}(z) = \sqrt{\frac{2}{\pi z}} \sinh z$ ve $I_{-1/2}(z) = \sqrt{\frac{2}{\pi z}} \cosh z$'dir. $\sin \frac\pi2 = 1$ ile tanım şunu verir:
$$ K_{1/2}(z) = \frac\pi2 \sqrt{\frac{2}{\pi z}} \, (\cosh z - \sinh z) = \sqrt{\frac{\pi}{2z}} \, e^{-z} . $$
$\nu = \frac12$ ile @eq:bsfn-modified-recurrence ve $K_{-1/2} = K_{1/2}$ gereğince $K_{3/2}(z) = K_{1/2}(z) + \frac1z K_{1/2}(z) = \sqrt{\frac{\pi}{2z}} \, e^{-z} \big( 1 + \frac1z \big)$ elde ederiz.
2. Sonuç yalnızca hatanın $\frac1z$'nin her kuvvetinden küçük olduğunu söyler. $\sqrt{\frac{\pi}{2z}} \, e^{-z} (1 + e^{-z})$ fonksiyonunun açılımı $z > 0$ için aynıdır. Bir asimptotik açılım fonksiyonu belirlemez.
:::

::: solution exr:bsfn-chain
1. $u = y(x) \cos \omega t$ için denklem $(x y')' + \frac{\omega^2}{g} \, y = 0$'dır. $s = 2\omega \sqrt{x/g}$ ve $y(x) = w(s)$ olsun. O zaman $x \frac{d}{dx} = \frac s2 \frac{d}{ds}$'dir. Denklemi $x$ ile çarpar ve $\frac s2 \big( \frac s2 w' \big)' + \frac{s^2}{4} w = 0$, yani $s^2 w'' + s w' + s^2 w = 0$ elde ederiz. Bu, 0 mertebesinden Bessel denklemidir. Çözüm $s = 0$'da sınırlı olmalıdır, dolayısıyla $w = C J_0(s)$'dir. Kanca $J_0(2\omega \sqrt{L/g}) = 0$ olmasını ister. Demek ki
$$ \omega_k = \frac{j_{0,k}}{2} \sqrt{\frac gL} , \qquad y_k(x) = C \, J_0 \big( j_{0,k} \sqrt{x/L} \big) . $$
2. Periyot $\frac{2\pi}{\omega_1} = \frac{4\pi}{j_{0,1}} \sqrt{\frac Lg} = 1.668$ s'dir. İpin ucundaki kütlenin periyodu $2.006$ s'dir. Zincir daha hızlıdır, çünkü kütlesi uzunluğa yayılmıştır ve ortalama olarak kancaya daha yakındır.
3. $j_{0,2} \sqrt{x/L} = j_{0,1}$ olan $x$ yüksekliğinde. Bu, $\frac xL = \big( \frac{2.404826}{5.520078} \big)^2 = 0.1898$'dir, yani serbest ucun yaklaşık 19 cm üzerindedir.
:::

::: solution exr:bsfn-basel
$\nu = \frac12$ için sıfırlar $k\pi$'dir. @eq:bsfn-rayleigh içindeki iki toplam şunlardır:
$$ \sum_{k=1}^{\infty} \frac{1}{k^2 \pi^2} = \frac{1}{4 \cdot \frac32} = \frac16 , \qquad \sum_{k=1}^{\infty} \frac{1}{k^4 \pi^4} = \frac{1}{16 \cdot \frac94 \cdot \frac52} = \frac{1}{90} . $$
Demek ki $\sum \frac{1}{k^2} = \frac{\pi^2}{6}$ ve $\sum \frac{1}{k^4} = \frac{\pi^4}{90}$'dır. $\nu = -\frac12$ için sıfırlar $(k - \frac12)\pi$'dir ve $\sum_k \frac{4}{(2k - 1)^2 \pi^2} = \frac{1}{4 \cdot \frac12} = \frac12$'dir. Demek ki $\sum \frac{1}{(2k - 1)^2} = \frac{\pi^2}{8}$'dir.
:::

::: solution exr:bsfn-ball
1. $\rho = |\xi|$ olsun. @thm:bsfn-radial-fourier ve $s = 2\pi r \rho$ ile $\big( s^{d/2} J_{d/2}(s) \big)' = s^{d/2} J_{d/2-1}(s)$ gereğince
$$ \begin{aligned} \hat f(\xi) &= 2\pi \rho^{1 - d/2} \int_0^R J_{d/2-1}(2\pi r \rho) \, r^{d/2} \, dr \\ &= 2\pi \rho^{1 - d/2} \, \frac{R^{d/2} \, J_{d/2}(2\pi R \rho)}{2\pi \rho} = \Big( \frac R\rho \Big)^{d/2} J_{d/2}(2\pi R \rho) . \end{aligned} $$
$d = 3$ ve $s = 2\pi R \rho$ için $J_{3/2}$'nin formülü $\hat f(\xi) = \frac{R}{\pi \rho^2} \big( \frac{\sin s}{s} - \cos s \big)$ verir.
2. $\rho \to 0$ iken serinin ilk terimi $\big( \frac R\rho \big)^{d/2} \frac{(\pi R \rho)^{d/2}}{\Gamma(d/2 + 1)} = \frac{\pi^{d/2} R^d}{\Gamma(\frac d2 + 1)}$ verir. $\hat f$ fonksiyonu süreklidir ve $\hat f(0)$ hacimdir.
3. Hacim aynı zamanda $\int |f|^2 = \int |\hat f|^2$'dir. Kutupsal koordinatlarda ve $t = 2\pi R \rho$ ile bu, $\sigma_d \int_0^\infty \big( \frac R\rho \big)^d J_{d/2}(2\pi R \rho)^2 \, \rho^{d-1} \, d\rho = \sigma_d \, R^d \int_0^\infty J_{d/2}(t)^2 \, \frac{dt}{t}$'dir. Yuvarın hacmi $\int_0^R \sigma_d \, r^{d-1} dr = \frac{\sigma_d R^d}{d}$'dir. Demek ki integral $\frac1d$'dir. $d = 2$ için $\frac12$'dir. @ex:bsfn-star içinde $4 \int_0^\infty J_1^2 \, \frac{dt}{t} = 2$ vardır ve bu aynıdır.
:::

::: solution exr:bsfn-k-zero
$s = \cosh t$ ile, $\nu = 0$ için @eq:bsfn-macdonald formülü $K_0(x) = \int_1^\infty \frac{e^{-xs}}{\sqrt{s^2 - 1}} \, ds$'dir. $d(s) > 0$ ile $\frac{1}{\sqrt{s^2 - 1}} = \frac1s + d(s)$ yazarız.

*$d$'li parça.* $S \to \infty$ iken $\int_1^S d(s) \, ds = \ln \big( S + \sqrt{S^2 - 1} \big) - \ln S \to \ln 2$'dir. Demek ki $d$ integrallenebilirdir ve baskın yakınsaklık (@thm:mct-dominated) gereğince $x \to 0+$ iken $\int_1^\infty e^{-xs} d(s) \, ds \to \ln 2$'dir.

*$\frac1s$'li parça.* $u = xs$ ve bir kısmi integrasyonla
$$ \int_1^\infty e^{-xs} \, \frac{ds}{s} = \int_x^\infty e^{-u} \, \frac{du}{u} = - e^{-x} \ln x + \int_x^\infty e^{-u} \ln u \, du . $$
Burada $e^{-x} \ln x = \ln x + O(x \ln x)$'tir ve son integral $\int_0^\infty e^{-u} \ln u \, du = \Gamma'(1) = \psi(1) = -\gamma$'ya yakınsar (@sec:gmfn-digamma).

Birlikte $K_0(x) = -\ln x + \ln 2 - \gamma + o(1)$'dir. $x = 0.1$ için formül $2.41852$ verir ve $K_0(0.1) = 2.42707$'dir.
:::

::: solution exr:bsfn-robin
1. $z^{-\nu} J_\nu(z) = 2^{-\nu} G_\nu(z^2)$ ve $z J_\nu' = \nu J_\nu - z J_{\nu+1}$'dir. Seriden
$$ F(z) = 2^{-\nu} \sum_{m=0}^{\infty} \frac{(-1)^m (\nu + c + 2m)}{m! \, \Gamma(\nu + m + 1)} \Big( \frac z2 \Big)^{2m} . $$
Seri bütün $z$'ler için yakınsar ve yalnızca üssü çift sayı olan kuvvetleri içerir.
2. Karmaşık bir $a$ ile $F(a) = 0$ olsun. @thm:bsfn-zeros ispatındaki $u_a$'yı ve @eq:bsfn-lommel eşitliğini kullanırız. $u_a(r) = \big( \frac r2 \big)^\nu G_\nu(a^2 r^2)$'den ve yukarıdaki seriden $u_a'(1) + c \, u_a(1) = F(a) = 0$ elde ederiz. $a^2$'nin gerçek olmadığını varsayalım ve $b = \bar a$ koyalım. O zaman $u_b = \overline{u_a}$ aynı koşulu sağlar ve @eq:bsfn-lommel eşitliğinin sağ tarafı $-c \, u_a(1) u_b(1) + c \, u_a(1) u_b(1) = 0$'dır. Demek ki $\int_0^1 r \, |u_a|^2 \, dr = 0$'dır, bu bir çelişkidir. $a^2 \le 0$ olduğunu varsayalım. O zaman $F(a)$'nın serisinin bütün terimleri $\ge 0$'dır ve $\nu + c > 0$ olduğundan birincisi pozitiftir. Demek ki $F(a) > 0$'dır. Geriye kalan tek durum $a^2 > 0$'dır.
3. $z = iy$ için $F$'nin serisinin terimleri $\frac{2m - 1}{2 \cdot m! \, (m + 1)!} \big( \frac y2 \big)^{2m}$'dir. Birincisi $-\frac12$'dir ve ötekilerin hepsi pozitiftir. Demek ki $F(iy)$, $y > 0$ için $-\frac12$'den $\infty$'a artar ve orada bir sıfırı vardır. Sayısal olarak bu $y = 2.172476$'dır. $a^2 \le 0$ için olan adım geçerliliğini yitirir, çünkü $\nu + c > 0$ gerektirir. Gerçek olmayan $a^2$ sayıları için akıl yürütme hâlâ doğrudur.
:::

::: solution exr:bsfn-nicholson
1. @eq:bsfn-macdonald içindeki integrand çifttir, dolayısıyla $K_\nu(z) = \frac12 \int_{-\infty}^{\infty} e^{-z \cosh s + \nu s} \, ds$'dir. $\operatorname{Re} z = x \cos \alpha > 0$ olduğundan böyle iki integralin çarpımı mutlak yakınsayan çift katlı bir integraldir. $ds \, dt = 2 \, dT \, dU$ ile $s = T + U$ ve $t = T - U$ koyarız. $\cosh$'nin toplama formülleri gereğince
$$ \begin{aligned} & z \cosh(T + U) + \bar z \cosh(T - U) = 2x \, (p \cosh U + i q \sinh U) , \\ & p = \cos \alpha \cosh T , \quad q = \sin \alpha \sinh T . \end{aligned} $$
$\rho = \sqrt{p^2 + q^2}$ ve $\varphi = \arctan \frac qp \in (-\frac\pi2, \frac\pi2)$ olsun. O zaman parantez $\rho \cosh(U + i\varphi)$'dir ve $\rho^2 = \cos^2 \alpha \, (1 + \sinh^2 T) + \sin^2 \alpha \sinh^2 T = \sinh^2 T + \cos^2 \alpha$'dır. $U$ üzerindeki integralde integrasyon doğrusunu $\operatorname{Im} = \varphi$'den gerçek doğruya kaydırırız. Aralarındaki şeritte $\operatorname{Re} \cosh(U + i\eta) = \cosh U \cos \eta \ge \cosh U \cos \varphi$'dir, dolayısıyla uçlar bir şey vermez ve Cauchy teoremi gereğince
$$ \int_{-\infty}^{\infty} e^{-2x\rho \cosh(U + i\varphi)} \, dU = \int_{-\infty}^{\infty} e^{-2x\rho \cosh U} \, dU = 2 K_0(2x\rho) . $$
Demek ki $K_\nu(z) K_\nu(\bar z) = \frac14 \cdot 2 \int_{-\infty}^{\infty} e^{2\nu T} \, 2 K_0(2x\rho) \, dT = 2 \int_0^\infty K_0(2x\rho) \cosh 2\nu T \, dT$'dir.
2. $K_\nu$ fonksiyonu yarıklı düzlemde süreklidir. Demek ki sol taraf $K_\nu(ix) \, K_\nu(-ix)$'e yakınsar. $z = -ix$ ile @eq:bsfn-modified-turn gereğince $K_\nu(-ix) = \frac{\pi i}{2} \, e^{i\nu\pi/2} H_\nu^{(1)}(x)$'tir ve $K_\nu(ix)$ onun karmaşık eşleniğidir. Çarpım $\frac{\pi^2}{4} \, |H_\nu^{(1)}(x)|^2 = \frac{\pi^2}{4} (J_\nu^2 + Y_\nu^2)$'dir. Sağ tarafta $K_0$ azalandır, dolayısıyla integrand en çok $K_0(2x \sinh T) \cosh 2\nu T$'dir. Bu integrallenebilirdir: @exr:bsfn-k-zero gereğince 0'da $O(1 + |\ln T|)$'dir ve büyük $T$ için $O(e^{-2x \sinh T + 2|\nu| T})$'dir. Baskın yakınsaklık gereğince limit $2 \int_0^\infty K_0(2x \sinh T) \cosh 2\nu T \, dT$'dir. $\frac{4}{\pi^2}$ ile çarparız.
3. $s = x \sinh t$ ve $dt = \frac{ds}{x \cosh t}$ ile
$$ x \big( J_\nu(x)^2 + Y_\nu(x)^2 \big) = \frac{8}{\pi^2} \int_0^\infty K_0(2s) \, \frac{\cosh 2\nu t}{\cosh t} \, ds , \qquad \sinh t = \frac sx . $$
Sabit $s$ için, $x$ artarsa $t$ sayısı azalır. $\frac{\cosh 2\nu t}{\cosh t}$'nin $t$'ye göre logaritmik türevi $2\nu \tanh 2\nu t - \tanh t$'dir. $t > 0$ için bu, $|2\nu| > 1$ ise pozitif, $|2\nu| < 1$ ise negatiftir. Bu, iddiayı verir. @thm:bsfn-hankel-expansion gereğince $|H_\nu^{(1)}(x)|^2 \sim \frac{2}{\pi x}$'tir, dolayısıyla limit $\frac2\pi$'dir. $\nu = \pm \frac12$ için çarpım sabittir.
:::

::: solution exr:bsfn-distances
@eq:frob-bessel-normal gereğince $Q(x) = 1 - \frac{\nu^2 - 1/4}{x^2}$ ile $u'' + Q u = 0$'dır. Bu $Q$ kesin artandır. $h = h_k$ ve $v(x) = u(x + h)$ olsun. O zaman $v'' + Q(x + h) \, v = 0$ ve $Q(x + h) > Q(x)$'tir. $u$ fonksiyonunun ardışık sıfırları $j_{\nu,k}$ ve $j_{\nu,k+1}$'dir. $p = 1$ ile @thm:strm-comparison gereğince $v$ fonksiyonunun bunların kesinlikle arasında bir sıfırı vardır. Demek ki $u$'nun $j_{\nu,k+1} < x_0 < j_{\nu,k+1} + h$ olan bir $x_0$ sıfırı vardır. Demek ki $j_{\nu,k+2} \le x_0$ ve $h_{k+1} < h_k$'dir.

Limit @thm:bsfn-mcmahon teoreminden gelir: $h_k = \beta_{\nu,k+1} - \beta_{\nu,k} + O(\frac1k) = \pi + O(\frac1k)$.

$0 \le \nu < \frac12$ için $Q$ fonksiyonu azalandır. Sola kaydırmayı, $v(x) = u(x - h_k)$'yi, $j_{\nu,k+1}$'den $j_{\nu,k+2}$'ye olan aralıkta alırız. Burada $Q(x - h_k) > Q(x)$'tir, dolayısıyla $v$'nin bu aralığın içinde bir $x_1$ sıfırı vardır. $u$'nun $x_1 - h_k$ sıfırı $j_{\nu,k}$'den büyüktür, dolayısıyla en az $j_{\nu,k+1}$'dir. Demek ki $j_{\nu,k+1} + h_k \le x_1 < j_{\nu,k+2}$ ve $h_k < h_{k+1}$'dir. Uzaklıklar artarak $\pi$'ye yakınsar. $\nu = 0$ için $3.11525$, $3.13365$, $3.13781$ ve $\nu = 1$ için $3.18388$, $3.15788$, $3.15022$'dirler.
:::

::: solution exr:bsfn-hurwitz
1. Sağ tarafta $\big( -\frac w4 \big)^m$'nin katsayısı $\frac{\nu + 1 + m}{m! \, \Gamma(\nu + m + 2)} = \frac{1}{m! \, \Gamma(\nu + m + 1)}$'dir. Bu, sol taraftaki katsayıdır.
2. $\nu + 1$ mertebesi $(-1, 0)$'dadır. Demek ki @thm:bsfn-product gereğince $a_k = j_{\nu+1,k}^2 > 0$ ile $G_{\nu+1}(w) = \frac{1}{\Gamma(\nu + 2)} \prod_k (1 - \frac{w}{a_k})$'dir. Çarpım yerel düzgün yakınsar, dolayısıyla logaritmik türevi çarpan çarpan alabiliriz (@thm:cif-weierstrass). 1. maddeyle, gerçek olmayan $w$ için
$$ \frac{G_\nu(w)}{G_{\nu+1}(w)} = \nu + 1 + \sum_{k=1}^{\infty} \frac{w}{w - a_k} , \qquad \operatorname{Im} \frac{w}{w - a_k} = \frac{\operatorname{Im} \big( w (\bar w - a_k) \big)}{|w - a_k|^2} = - \frac{a_k \operatorname{Im} w}{|w - a_k|^2} . $$
Bütün sanal kısımların işareti aynıdır ve hiçbiri 0 değildir. Demek ki oran gerçek değildir ve $G_\nu(w) \ne 0$'dır.
3. $s \ge 0$ için $G_\nu(-s) = \sum_m \frac{(s/4)^m}{m! \, \Gamma(\nu + m + 1)}$'dir. $(-1, 0)$ üzerinde $\Gamma < 0$ olduğundan $m = 0$ için katsayı negatiftir. $m \ge 1$ için $\nu + m + 1$ sayısı pozitiftir, dolayısıyla öteki bütün katsayılar pozitiftir. Demek ki $G_\nu(-s)$, negatif bir sayıdan $\infty$'a kesin artar ve tam olarak bir $s_0 > 0$ sıfırı vardır.

   Şimdi $z^{-\nu} J_\nu(z) = 2^{-\nu} G_\nu(z^2)$'dir. 2. ve 3. madde gereğince bir $z$ sıfırı için $z^2 > 0$ ya da $z^2 = -s_0$'dır. Birinci durumda $z$ gerçektir ve ikinci durum $\pm i \sqrt{s_0}$ sıfırlarını verir.

4. @eq:bsfn-three-term gereğince $J_{-3/2} = -\frac1z J_{-1/2} - J_{1/2} = -\sqrt{\frac{2}{\pi z}} \, \big( \frac{\cos z}{z} + \sin z \big)$'dir. $z = it$ için parantez $i \big( \sinh t - \frac{\cosh t}{t} \big)$'dir. Demek ki denklem $t \tanh t = 1$'dir ve $t = 1.1997$'dir.
:::

::: solution exr:bsfn-zeros-two
$\nu = 2$ için başlangıç, $\beta = (k + \frac34)\pi$ ile $\beta - \frac{15}{8\beta}$'dır. `examples/N23/bessel` paketinin `Zero` fonksiyonu, $J_2'(x) = \frac2x J_2(x) - J_3(x)$ ile $x - \frac{J_2(x)}{J_2'(x)}$ adımlarını yapar.

| $k$ | başlangıç | $j_{2,k}$ |
|---|---|---|
| 1 | 5.156741 | 5.135622301841 |
| 2 | 8.422350 | 8.417244140400 |
| 3 | 11.621818 | 11.619841172149 |
| 4 | 14.796916 | 14.795951782351 |
| 5 | 17.960361 | 17.959819494988 |

*Hiçbir sıfır eksik değildir.* $J_2$'nin iki sıfırının uzaklığı en az $\pi$'dir (@sec:frob-bessel-zeros). Tablodaki uzaklıklar $3.3$'ten küçüktür, dolayısıyla bunlardan ardışık ikisinin arasında sıfır yoktur. Birincisinden önceki bir $x_0$ sıfırı en çok $5.1357 - \pi < 2$ olurdu. Ama @cor:bsfn-rayleigh gereğince $\frac{1}{x_0^2} < \sum_k j_{2,k}^{-2} = \frac{1}{12}$, dolayısıyla $x_0 > 3.4$'tür, bu bir çelişkidir.
:::

::: solution exr:bsfn-lean
Mathlib'in indirgeme bağıntısı, bütün karmaşık $a$ ve $x$ için $2a \, J_a(x) = x J_{a-1}(x) + x J_{a+1}(x)$'tir. İçinde bölme yoktur. $z \ne 0$'a böleriz. İkinci formül, $n = 2$ için birinci formül artı $\frac4z$ çarpı $n = 1$ için birinci formüldür.

```lean
import Mathlib.Analysis.SpecialFunctions.Bessel

open Complex

theorem besselJ_three_term (n : ℤ) {z : ℂ} (hz : z ≠ 0) :
    besselJ (n + 1) z + besselJ (n - 1) z = 2 * n / z * besselJ n z := by
  have h := two_mul_self_mul_besselJ (n : ℂ) z
  rw [div_mul_eq_mul_div, h]
  field_simp
  ring

theorem besselJ_three {z : ℂ} (hz : z ≠ 0) :
    besselJ 3 z = (8 / z ^ 2 - 1) * besselJ 1 z - 4 / z * besselJ 0 z := by
  have h1 := besselJ_three_term 1 hz
  have h2 := besselJ_three_term 2 hz
  norm_num at h1 h2
  linear_combination h2 + 4 / z * h1
```
:::
