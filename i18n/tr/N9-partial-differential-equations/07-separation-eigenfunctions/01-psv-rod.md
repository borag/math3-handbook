---
title: "Çubuk ve tel"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/01-psv-rod.md
source_hash: "4b85af8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpımlar

Her iki ucu $0$ sıcaklığında olan bir $0 < x < L$ çubuğu alın. $u_t = u_{xx}$ denkleminin, biçimini koruyan ve yalnızca büyüklüğünü değiştiren bir çözümü var mıdır? $X$ ve $T$ sıfır olmamak üzere $u(x, t) = X(x) T(t)$ koyun. O zaman $X T' = X'' T$'dir ve $u \ne 0$ olan yerde bölebiliriz:
$$ \frac{T'(t)}{T(t)} = \frac{X''(x)}{X(x)} = -\lambda . $$ {#eq:psv-separated}
Sol taraf $x$'e, sağ taraf $t$'ye bağlı değildir, dolayısıyla ikisi de aynı sabittir; ona $-\lambda$ diyoruz. Bir kısmi diferansiyel denklem iki adi diferansiyel denkleme, $-X'' = \lambda X$ ve $T' = -\lambda T$ denklemlerine dönüştü. Uçlar $X(0) = X(L) = 0$ olmasını ister. @prop:bvp-dirichlet-eigen gereğince bu, sabit bir çarpan farkıyla, şunu zorunlu kılar:
$$ \lambda = \Big( \frac{k\pi}{L} \Big)^2 , \qquad X(x) = \sin \frac{k\pi x}{L} , \qquad k = 1, 2, 3, \dots , $$ {#eq:psv-rod-modes}
ayrıca $T = e^{-\lambda t}$'dir.

::: definition def:psv-separation (Değişkenlerine ayırma) {lean="none: an informal description of a method, not a definition to state"}
Homojen sınır koşullarıyla verilen doğrusal bir denklem için **değişkenlerine ayırma** (separation of variables) yönteminin iki parçası vardır. Önce, daha az değişkenli fonksiyonların çarpımı olan bütün çözümleri bulun. Sonra genel bir çözümü bu çarpımların sonlu ya da sonsuz bir toplamı olarak yazın.
:::

@sec:pcl-models kısmının öteki iki model denklemi de aynı yolla ve aynı $X$ fonksiyonlarıyla ayrılır.

- Tel için $u_{tt} = c^2 u_{xx}$, $T'' = -c^2 \lambda T$ verir, dolayısıyla $\omega = \frac{ck\pi}{L}$ ile $T = a \cos \omega t + b \sin \omega t$'dir.
- Levha için $u = X(x) Y(y)$ ile $u_{xx} + u_{yy} = 0$, $Y'' = \lambda Y$ verir, dolayısıyla $Y = a \cosh \frac{k\pi y}{L} + b \sinh \frac{k\pi y}{L}$'dir.

Çarpımların sonlu toplamlarını kontrol etmek kolaydır. Bu bölümün işi yöntemin ikinci parçasındadır: hangi veriler çarpımların toplamıdır ve sonsuz toplam problemi çözer mi?

## Bir çubukta ısı

$g$, $[0, L]$ üzerinde $g(0) = g(L) = 0$ ile sürekli olsun. Şunu sağlayan $u$'yu arıyoruz:
$$ u_t = u_{xx} \ \ (0 < x < L, \ t > 0) , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) . $$ {#eq:psv-rod}
$g$'nin sinüs katsayıları ve çarpımların serisi şunlardır:
$$ b_k = \frac2L \int_0^L g(x) \sin \frac{k\pi x}{L} \, dx , \qquad u(x, t) = \sum_{k=1}^\infty b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L} \quad (t > 0) . $$ {#eq:psv-rod-series}
$t = 0$'da bir güçlük vardır. Sürekli bir fonksiyonun $\sum_k b_k \sin \frac{k\pi x}{L}$ serisi her noktada yakınsamak zorunda değildir. Demek ki formülde $t = 0$ koyamayız. Maksimum ilkesi yardım eder.

::: theorem thm:psv-rod (Bir çubukta ısı) {lean="none: Mathlib has no solution of the heat equation on an interval by a Fourier sine series with differentiation term by term"}
$g$, $[0, L]$ üzerinde $g(0) = g(L) = 0$ ile sürekli olsun ve $u$, $t > 0$ için @eq:psv-rod-series ile, $t = 0$ için $u(x, 0) = g(x)$ ile verilsin.

1. $u$ fonksiyonunun $[0, L] \times (0, \infty)$ üzerinde her mertebeden sürekli türevleri vardır. Bunlar terim terim alınabilir ve $u_t = u_{xx}$'tir. Ayrıca $x = 0$ ve $x = L$ için $u = 0$'dır.
2. $u$ fonksiyonu $[0, L] \times [0, \infty)$ üzerinde süreklidir.
3. $T > 0$ olsun. $[0, L] \times [0, T]$ üzerinde sürekli olan ve $u_t$, $u_x$, $u_{xx}$ türevleri $(0, L) \times (0, T]$ üzerinde sürekli olan fonksiyonların sınıfında @eq:psv-rod probleminin bundan başka çözümü yoktur. $u_1$ ve $u_2$, $g_1$ ve $g_2$ verilerine karşılık geliyorsa $\max |u_1 - u_2| = \max |g_1 - g_2|$'dir.
:::

::: proof
Plan: $t > 0$ için terim terim türev alın. $t = 0$'daki süreklilik için $g$'ye, haklarında hiçbir kuşku bulunmayan sonlu sinüs toplamlarıyla yaklaşın ve yaklaşımı maksimum ilkesiyle sonraki zamanlara taşıyın.

*Madde 1.* $M = \max |g|$ ile $|b_k| \le 2M$'dir. $t \ge \tau > 0$ olsun. $k$ numaralı terimin her türevi, bir $m$ için, en çok $2M (k\pi/L)^m e^{-(k\pi/L)^2 \tau}$'dur ve bu sayıların $k$ üzerinden toplamı sonludur. Demek ki seri ve bütün türev serileri $[0, L] \times [\tau, \infty)$ üzerinde düzgün yakınsar ve terim terim türev almaya izin vardır. Her terim denklemi çözer ve iki uçta da $0$'dır.

*Madde 2, yaklaşım.* $g$'yi $[-L, L]$ üzerinde tek fonksiyon olacak biçimde, sonra $\mathbb{R}$ üzerinde periyodu $2L$ olan bir $G$ fonksiyonuna genişletin. $g(0) = g(L) = 0$ olduğundan $G$ süreklidir. Fejér teoremi gereğince (@thm:fejr-fejer, uzunluğu $2L$ olan çember üzerinde) $G$'nin Fejér ortalamaları $G$'ye düzgün yakınsar. $G$ tek fonksiyondur, dolayısıyla Fourier serisinde yalnızca sinüsler vardır ve katsayıları $b_k$'dir. Fejér ortalamaları şunlardır:
$$ g_N(x) = \sum_{k=1}^{N} \Big( 1 - \frac{k}{N+1} \Big) b_k \sin \frac{k\pi x}{L} . $$ {#eq:psv-fejer}
$v_N(x, t) = \sum_{k \le N} \big( 1 - \frac{k}{N+1} \big) b_k \, e^{-(k\pi/L)^2 t} \sin \frac{k\pi x}{L}$ sonlu toplamı $\mathbb{R}^2$ üzerinde pürüzsüzdür. Uçlarda $0$ değerleriyle ve $g_N$ başlangıcıyla ısı denklemini çözer.

*Madde 2, sonraki zamanlara geçiş.* Her $T > 0$ için, $v_N - v_M$ ve $v_M - v_N$'ye uygulanan maksimum ilkesi (@thm:pht-maximum) şunu verir:
$$ \max_{[0, L] \times [0, T]} |v_N - v_M| \le \max_{[0, L]} |g_N - g_M| . $$
Sağ taraf $N, M \to \infty$ iken $0$'a yakınsar. Demek ki $v_N$, $[0, L] \times [0, T]$ üzerinde düzgün yakınsar ve $v$ limiti, $v(x, 0) = \lim g_N(x) = g(x)$ ile süreklidir. Bir $t > 0$ ve bir $x$ alın, sabit kalsınlar. $v_N(x, t)$'nin $k$ numaralı terimi, $N \to \infty$ iken @eq:psv-rod-series serisinin $k$ numaralı terimine yakınsar ve bütün $N$'ler için en çok $2M e^{-(k\pi/L)^2 t}$'dir. Bu sınırların toplamı sonludur, dolayısıyla limit terim terim alınabilir ve $v(x, t) = u(x, t)$'dir. Buradan $u = v$ süreklidir.

*Madde 3.* Bu, $U = (0, L)$ için $u_1$ ve $u_2$'ye uygulanan @cor:pht-uniqueness-bounded sonucudur. $t = 0$ da kapsandığından soldaki maksimum en az sağdaki kadardır.
:::

::: example ex:psv-ice (İki ucu buzda olan bir çubuk)
$L = 1$ ve $g(x) = 4x(1 - x)$ olsun; o zaman başlangıçtaki en yüksek sıcaklık $1$'dir. İki kısmi integrasyon, tek sayı olan $k$'ler için $b_k = \frac{32}{(k\pi)^3}$, çift sayı olan $k$'ler için $b_k = 0$ verir. Ortadaki sıcaklık şudur:
$$ u\big( \tfrac12, t \big) = \frac{32}{\pi^3} \Big( e^{-\pi^2 t} - \frac{1}{27} e^{-9\pi^2 t} + \frac{1}{125} e^{-25\pi^2 t} - \cdots \Big) . $$
$t = 0.1$'de birinci terim $0.38465$, ikincisi yaklaşık $-5 \cdot 10^{-6}$'dır. Demek ki yalnızca birinci terim önemlidir ve $e^{-\pi^2 t} = 0.01 \cdot \frac{\pi^3}{32}$ olduğunda, yani $t = 0.470$'te, ortası $0.01$'e soğumuştur. @ex:pht-rod örneğinde maksimum ilkesi, seri kullanmadan, güvenli $t \ge 2.01$ sınırını vermişti. Uzunluğu $1$ m, difüzyon katsayısı $2.3 \cdot 10^{-5}$ m²/s olan bir demir çubuk için $0.470$ zamanı $0.470 / (2.3 \cdot 10^{-5}) = 20\,400$ saniye, yani $5.7$ saat demektir.
:::

## Tel

$L$ uzunluğundaki bir tel iki ucundan sabitlenmiştir. $g$ konumuyla ve $h$ hızıyla başlar:
$$ u_{tt} = c^2 u_{xx} , \qquad u(0, t) = u(L, t) = 0 , \qquad u(x, 0) = g(x) , \quad u_t(x, 0) = h(x) . $$ {#eq:psv-string}
Burada büyük $k$ için terimleri küçülten hiçbir çarpan yoktur, dolayısıyla pürüzsüzlük verilerden gelmelidir.

::: proposition prop:psv-string (Verileri pürüzsüz olan tel) {lean="none: Mathlib has no solution of the wave equation on an interval by a Fourier sine series with differentiation term by term"}
$[0, L]$ üzerinde $g$, $C^2$ sınıfından ve $h$, $C^1$ sınıfından olsun; $x = 0$ ve $x = L$'de $g = g'' = h = 0$ köşe koşulları sağlansın. $a_k$ ve $b_k$, $g$ ve $h$'nin sinüs katsayıları, $\omega_k = \frac{ck\pi}{L}$ olsun. O zaman
$$ u(x, t) = \sum_{k=1}^\infty \Big( a_k \cos \omega_k t + \frac{b_k}{\omega_k} \sin \omega_k t \Big) \sin \frac{k\pi x}{L} $$ {#eq:psv-string-series}
serisi $[0, L] \times \mathbb{R}$ üzerinde mutlak ve düzgün yakınsar, orada $C^2$ sınıfındandır ve @eq:psv-string problemini çözer.
:::

::: proof
$G$ ve $H$, $g$ ve $h$'nin, tek fonksiyon olacak biçimde, $2L$ periyoduyla genişletilmiş hâlleri olsun. Köşe koşulları gereğince $\mathbb{R}$ üzerinde $G$, $C^2$ sınıfından ve $H$, $C^1$ sınıfındandır. $g$ için iki, $h$ için bir kez yapılan kısmi integrasyon $k^2 a_k$ ve $k b_k$'nin sınırlı olduğunu gösterir. Demek ki $\sum |a_k|$ ve $\sum \frac{|b_k|}{\omega_k}$ sonludur ve @eq:psv-string-series mutlak ve düzgün yakınsar.

Düzgün yakınsayan bir Fourier serisinin toplamı, ait olduğu sürekli fonksiyondur. Demek ki $\mathbb{R}$ üzerinde $G(x) = \sum a_k \sin \frac{k\pi x}{L}$'dir. $P$, $H$'nin bir periyot üzerindeki ortalaması $0$ olan ilkeli olsun. $H$ tek fonksiyon olduğundan $P$ periyodiktir ve $P(x) = -\sum b_k \frac{L}{k\pi} \cos \frac{k\pi x}{L}$'dir. Şimdi her terimde $2 \sin A \cos B = \sin(A + B) + \sin(A - B)$ ve $2 \sin A \sin B = \cos(A - B) - \cos(A + B)$ özdeşliklerini kullanın:
$$ u(x, t) = \frac{G(x + ct) + G(x - ct)}{2} + \frac{P(x + ct) - P(x - ct)}{2c} . $$ {#eq:psv-dalembert}
Sağ taraf $C^2$ sınıfındandır. $t$'ye göre iki türev, $x$'e göre iki türevin $c^2$ katını verir. $t = 0$'da sağ taraf $G$'dir ve $t$'ye göre türevi $P' = H$'dir. Serinin her terimi uçlarda $0$'dır.
:::

Köşe koşulları atılamaz. $C^2$ sınıfından bir çözüm için uçlarda $u_{tt} = 0$'dır, dolayısıyla orada $c^2 g'' = 0$'dır. @eq:psv-dalembert formülü d'Alembert formülüdür: tel, sağa ve sola ilerleyen ve uçlardan geri dönen iki dalganın toplamıdır. Her terimin frekansı $\frac{\omega_k}{2\pi} = k \cdot \frac{c}{2L}$'dir ve en düşük frekansın bir katıdır. Demek ki telin bütün hareketlerinin ortak periyodu $\frac{2L}{c}$'dir ve perdesi belirgin bir ton duyarız.

## Başka uçlar, başka çubuklar

Yalıtılmış bir uçta ısı akmaz, dolayısıyla $u_x = 0$'dır. Yalıtılmış iki uç için fonksiyonlar $k \ge 0$ ile $\cos \frac{k\pi x}{L}$'dir (@prop:bvp-dirichlet-eigen) ve @exr:psv-insulated bu durumu çözer. Malzemesi noktadan noktaya değişen bir çubuk için denklem $w u_t = (p u_x)_x - q u$'dur. Çarpımlar, iki uçta da koşullarla, şu düzgün Sturm-Liouville problemine götürür:
$$ -(p X')' + q X = \lambda w X $$
@thm:strm-expansion gereğince bu problemin $\varphi_k$ özfonksiyonları, bu koşulları sağlayan her $C^2$ sınıfından $g$ fonksiyonunu mutlak ve düzgün yakınsaklıkla açar ve $u = \sum c_k e^{-\lambda_k t} \varphi_k(x)$'tir.

::: check chk:psv-rod
1. $0 < x < \pi$ üzerinde, iki uçta da $u = 0$ ile, $u_t = u_{xx} - u$ denklemini çözen bütün çarpımları bulun.
2. $L$ uzunluğundaki bir çubuğun ortasının $1$'den $0.01$'e soğuması için $\tau$ kadar zaman gerekir. Aynı biçimde bir başlangıçla, $2L$ uzunluğundaki bir çubuk için ne kadar zaman gerekir?
3. @thm:psv-rod teoreminin ispatı $g(0) = g(L) = 0$ olduğunu nerede kullanır?
4. $g(x) = x(L - x)$ ve $h = 0$ için @eq:psv-string-series serisi $C^2$ sınıfından bir çözüm verir mi?
:::
