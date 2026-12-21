---
title: "y'' + λy = 0 özdeğer problemi"
source: content/N4-ordinary-differential-equations/07-boundary-value/05-bvp-eigen.md
source_hash: "8e529323"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uçları sabit, uzunluğu $L$ olan bir tel modlarla titreşir: modların her biri, biçimini koruyan ve zamanla yalnızca büyüklüğü değişen bir $y(t)$ şeklidir. Her mod, $y(0) = y(L) = 0$ koşuluyla $y'' + \lambda y = 0$ denklemini çözer. Burada $\lambda$ frekansa bağlıdır. Sıfırdan farklı böyle bir çözüm yalnızca özel $\lambda$ değerleri için vardır. Bu kısım onları üç tür koşul için bulur.

## Özdeğerler ve özfonksiyonlar

::: definition def:bvp-eigenvalue (Özdeğer problemi)
$[a, b]$ üzerinde $L y = y'' + p y' + q y$ olsun ve $B_1 y = B_2 y = 0$ homojen koşulları verilsin. Şu problemin $y \ne 0$ çözümüne sahip olduğu $\lambda$ sayılarını arayan probleme **özdeğer problemi** (eigenvalue problem) denir:
$$ L y + \lambda y = 0 , \qquad B_1 y = B_2 y = 0 $$ {#eq:bvp-eigen-problem}
Böyle bir $\lambda$ problemin bir özdeğeridir, böyle bir $y$ ise $\lambda$ için bir özfonksiyondur.
:::

::: lean def:bvp-eigenvalue
:::

$L y = y''$ ile problem $-y'' = \lambda y$ olur. Koşulları sağlayan fonksiyonlar üzerinde $y \mapsto -y''$ operatörü bir matrisin rolünü oynar ve tanım, A1'deki [[eigenvalue|özdeğer]] tanımıdır; yalnızca vektörlerin yerine fonksiyonlar vardır. @thm:bvp-alternative gereğince $\lambda$, ancak ve ancak bu koşullarla $L y + \lambda y = g$ problemi ikinci durumdaysa bir özdeğerdir. Yani özdeğerler, sınır değer probleminin çözümlerinin tek olmadığı $\lambda$ değerleridir.

::: proposition prop:bvp-dirichlet-eigen ($-y'' = \lambda y$ için özdeğerler)
$[0, L]$ üzerinde $-y'' = \lambda y$ denkleminin gerçek özdeğerleri ve özfonksiyonları şunlardır.

1. Dirichlet koşulları $y(0) = y(L) = 0$: $n \ge 1$ için $\lambda_n = \big( \frac{n\pi}{L} \big)^2$, özfonksiyonlar $\sin \frac{n\pi t}{L}$.
2. Neumann koşulları $y'(0) = y'(L) = 0$: $n \ge 0$ için $\lambda_n = \big( \frac{n\pi}{L} \big)^2$, özfonksiyonlar $\cos \frac{n\pi t}{L}$.
3. Periyodik koşullar $y(0) = y(L)$, $y'(0) = y'(L)$: $n \ge 0$ için $\lambda_n = \big( \frac{2n\pi}{L} \big)^2$. $n = 0$ için özfonksiyonlar sabitlerdir, $n \ge 1$ için ise $(c_1, c_2) \ne (0, 0)$ olmak üzere $c_1 \cos \frac{2n\pi t}{L} + c_2 \sin \frac{2n\pi t}{L}$ biçimindeki tüm fonksiyonlardır.

Her durumda özfonksiyonlar bir sabit çarpan farkıyla tektir. Yalnızca $n \ge 1$ için periyodik durum bunun dışındadır: orada özfonksiyonlar, sıfır fonksiyonu çıkarılmış, boyutu $2$ olan bir uzay oluşturur.
:::

::: proof
Önce $\lambda \ge 0$ olduğunu gösterelim. $y \ne 0$, üç koşuldan biriyle $-y'' = \lambda y$ denklemini çözsün. $y$ ile çarpıp kısmi integral alalım:
$$ \lambda \int_0^L y^2 \, dt = -\int_0^L y'' y \, dt = \int_0^L y'^2 \, dt - \big[ y' y \big]_0^L . $$
Sınır terimi her durumda $0$'dır: birincide $y$ uçlarda sıfırdır, ikincide $y'$ sıfırdır, üçüncüde $0$ ve $L$ noktalarındaki değerler aynıdır. Böylece $\lambda = \int y'^2 / \int y^2 \ge 0$ olur. $\lambda = 0$ ise $y' = 0$ ve $y$ bir sabittir. Bu sabit, Neumann ve periyodik koşulları sağlar. Dirichlet koşullarını ise yalnızca $0$ sabiti sağlar.

Şimdi $\mu > 0$ için $\lambda = \mu^2$ olsun. Bu durumda $y = c_1 \cos \mu t + c_2 \sin \mu t$ ve $y' = \mu (-c_1 \sin \mu t + c_2 \cos \mu t)$ olur. Dirichlet koşullarında $y(0) = 0$ bize $c_1 = 0$ verir. $c_2 \ne 0$ iken $y(L) = c_2 \sin \mu L = 0$ olması için $\mu L = n\pi$ gerekir. Neumann koşullarında $y'(0) = 0$ bize $c_2 = 0$ verir ve $y'(L) = -c_1 \mu \sin \mu L = 0$ için $\mu L = n \pi$ gerekir. Periyodik koşullarda iki denklem şudur:
$$ c_1 (\cos \mu L - 1) + c_2 \sin \mu L = 0 , \qquad -c_1 \sin \mu L + c_2 (\cos \mu L - 1) = 0 . $$
Bu sistemin determinantı $(\cos \mu L - 1)^2 + \sin^2 \mu L = 2 - 2 \cos \mu L$ değeridir. Bu değer ancak ve ancak $\mu L = 2n\pi$ ise $0$'dır. O zaman dört katsayının hepsi $0$ olur, dolayısıyla her $(c_1, c_2)$ ikilisi bir çözümdür.
:::

::: lean prop:bvp-dirichlet-eigen
:::

$y$ yerine karmaşık eşleniği $\bar y$ ile aynı kısmi integral, başka karmaşık özdeğer olmadığını gösterir. Dirichlet probleminde $\sin \frac{n\pi t}{L}$ özfonksiyonunun aralığın içinde tam olarak $n - 1$ sıfırı vardır. @fig:bvp-eigenfunctions içindeki resim bunu $L = 1$ için gösterir. Bölüm 8 bu sayımı, genel denklemler için Sturm yöntemleriyle ispatlar. Tel için $\lambda_n = (n\pi / L)^2$ değerleri, en düşük frekansın $n$ katı frekansları verir: bir telin üst sesleri, Bölüm 6'daki davulunkilerin aksine, temel sesin tam katlarıdır.

::: figure fig:bvp-eigenfunctions {fig=n4-bvp-eigenfunctions width=1.0}
$y(0) = y(1) = 0$ ile $[0, 1]$ üzerinde $-y'' = \lambda y$ denkleminin $\sin n\pi t$ özfonksiyonları: $n = 1$ (sürekli çizgi), $2$ (kesikli çizgi), $3$ (noktalı çizgi) ve $4$ (noktalı-kesikli çizgi). Özdeğerler $\pi^2$, $4\pi^2$, $9\pi^2$ ve $16\pi^2$'dir. $n$-inci fonksiyonun aralığın içinde $n - 1$ sıfırı vardır.
:::

## Ortogonallik

Farklı özdeğerlere ait özfonksiyonlar ortogonaldir. Dirichlet koşullarıyla $-y'' = \lambda y$ ve $-z'' = \mu z$ olsun. $L y = y''$ için @eq:bvp-green-identity gereğince şu bulunur:
$$ (\lambda - \mu) \int_0^L y z \, dt = \int_0^L \big( -y'' z + y z'' \big) \, dt = 0 , $$
Dolayısıyla $\lambda \ne \mu$ iken $\int_0^L y z \, dt = 0$ olur. Aynısı Neumann ve periyodik koşullar için de geçerlidir, çünkü onlarda da @eq:bvp-lagrange eşitliğindeki sınır terimi sıfırdır. $L = 1$ için bu şunu verir:
$$ \int_0^1 \sin (n\pi t) \sin (m\pi t) \, dt = \begin{cases} 0 , & n \ne m , \\ \frac12 , & n = m , \end{cases} $$ {#eq:bvp-sine-orthogonal}
Burada $n = m$ durumu $\sin^2 x = \frac12 (1 - \cos 2x)$ eşitliğinden çıkar. $\sqrt{2} \sin n\pi t$ fonksiyonları, A2'deki $\langle f, g \rangle = \int_0^1 f g \, dt$ iç çarpımı için bir ortonormal küme oluşturur.

## Fourier serilerine ilk bakış

$[0, 1]$ üzerindeki bir $f$ fonksiyonu, düzgün yakınsayan $f(t) = \sum_{n \ge 1} b_n \sin n\pi t$ toplamı biçimindeyse, $\sin m\pi t$ ile çarpmak, terim terim integral almak ve @eq:bvp-sine-orthogonal eşitliği birlikte şunu verir:
$$ b_n = 2 \int_0^1 f(t) \sin n\pi t \, dt . $$ {#eq:bvp-sine-coefficient}
Bu, $f$'nin Fourier sinüs serisidir; yani $f$'nin Dirichlet probleminin özfonksiyonlarına açılımıdır. Neumann problemi kosinüs serisini, $[0, 2\pi]$ üzerindeki periyodik problem ise $\frac{a_0}{2} + \sum_n (a_n \cos nt + b_n \sin nt)$ tam serisini verir.

::: example ex:bvp-sine-series (Parabolün sinüs serisi)
$f(t) = t (1 - t)$ olsun. @eq:bvp-sine-coefficient formülünde iki kez kısmi integral almak şunu verir:
$$ b_n = \frac{4 \big( 1 - (-1)^n \big)}{n^3 \pi^3} , $$
Bu, tek $n$ için $\frac{8}{n^3 \pi^3}$, çift $n$ için $0$'dır. Böylece seri şudur:
$$ \frac{8}{\pi^3} \Big( \sin \pi t + \frac{\sin 3\pi t}{27} + \frac{\sin 5\pi t}{125} + \cdots \Big) . $$
Terimlerinin büyüklüğü en çok $\frac{8}{\pi^3 n^3}$ olduğundan seri $[0, 1]$ üzerinde düzgün yakınsar. İlk terim $\frac{8}{\pi^3} \sin \pi t$ bile $f$'den $0.011$'den az farklıdır.
:::

Serinin başka bir fonksiyona değil de $f$'ye yakınsaması bir tamlık önermesidir: sıfırdan farklı hiçbir sürekli fonksiyon tüm $\sin n\pi t$ fonksiyonlarına ortogonal değildir. Bölüm 8 bunu her düzgün Sturm-Liouville probleminin özfonksiyonları için ispatlar. @exr:bvp-fourier-tent bunu $t = \frac12$ noktasında kullanır.

Özfonksiyonlar sınır değer problemlerini çözer. $g = \sum_n g_n \sin n\pi t$ ise $y(0) = y(1) = 0$ ile $-y'' = g$ problemi $y = \sum_n \frac{g_n}{n^2 \pi^2} \sin n\pi t$ çözümüne sahiptir, çünkü $-y''$ işlemi $n$-inci terimi $n^2 \pi^2$ ile çarpar. @sec:bvp-green kısmındaki dille, çekirdeği @eq:bvp-green-tent olan $\mathcal{G}$ operatörü şunu sağlar:
$$ \int_0^1 G_0(t, s) \sin (n\pi s) \, ds = \frac{1}{n^2 \pi^2} \sin n\pi t . $$ {#eq:bvp-green-eigen}
Yani $\sin n\pi t$, kompakt simetrik $\mathcal{G}$ operatörünün $1 / \lambda_n$ özdeğerine ait bir özfonksiyonudur. $\lambda_n$ özdeğerleri sonsuza ıraksar; $\mathcal{G}$'nin $1/\lambda_n$ özdeğerleri ise, kompakt bir operatörünkilerin yapması gerektiği gibi, $0$'a yakınsar. Bölüm 8 özdeğerlerin varlığını ve özfonksiyonların tamlığını bu operatörden türetir.

::: check chk:bvp-eigen
1. $y(0) = y(2) = 0$ ile $[0, 2]$ üzerinde $-y'' = \lambda y$ denkleminin özdeğerlerini ve özfonksiyonlarını bulun.
2. $y(0) = 0$ ve $y'(1) = 0$ ile $[0, 1]$ üzerinde $-y'' = \lambda y$ denkleminin özdeğerlerini ve özfonksiyonlarını bulun.
3. $[0, 1]$ üzerinde $f = 1$ fonksiyonunun sinüs serisinin $b_1$ katsayısını hesaplayın.
:::
