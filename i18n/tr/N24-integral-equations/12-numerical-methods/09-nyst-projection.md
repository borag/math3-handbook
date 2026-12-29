---
title: İzdüşümler ve yineleme
source: content/N24-integral-equations/12-numerical-methods/09-nyst-projection.md
source_hash: "0f4cabdf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Nyström yöntemi integralin yerine başka bir şey koyar. Yöntemlerin öteki büyük ailesi $K$ operatörünü tutar ve uzayın yerine başkasını koyar: sonlu boyutlu bir uzayda bir çözüm ararız. Yakınsaklık ispatı daha kısadır, çünkü burada hata operatör normunda 0'a yakınsar. Kısmın ikinci yarısı sistemleri çözer. $g, Kg, K^2g, \dots$'nin gerdiği uzayı kullanır ve matrisle yalnızca birkaç çarpım gerektirir.

## İzdüşüm yöntemleri

$X$ bir Banach uzayı olsun. Bir *izdüşüm*, $P^2 = P$ olan bir $P \in B(X)$ operatörüdür. $P_n$, görüntüleri $X_n$ sonlu boyutlu olan izdüşümler olsun. $u - Ku = g$ için **izdüşüm yöntemi** (projection method) şu denklemdir:
$$ u_n - P_n K u_n = P_n g . $$ {#eq:nyst-projection}
$u_n = P_n(g + Ku_n)$ olduğundan her çözüm $X_n$'dedir. $X_n$'nin bir tabanında bu, bilinmeyen sayısı kadar denklemi olan bir sistemdir.

- *Kolokasyon.* $X = C(D)$ olsun ve $P_n v$, $X_n$'de olan ve bazı sabit $x_1, \dots, x_m$ noktalarında $v$'nin değerlerini alan fonksiyon olsun. Bunun için, noktalardaki her değer kümesi $X_n$'deki tam olarak bir fonksiyona ait olmalıdır. O zaman @eq:nyst-projection, $u_n \in X_n$'nin integral denklemini $x_i$ noktalarında sağladığını söyler. Noktalar arasında doğrusal interpolasyon bir örnektir. Matrisin elemanları tek katlı integrallerdir.
- *Galerkin yöntemi.* $X$, $L^2(D)$ gibi bir Hilbert uzayı olsun ve $P_n$, $X_n$ üzerine ortogonal izdüşüm olsun. O zaman @eq:nyst-projection, $u_n - Ku_n - g$'nin $X_n$'ye dik olduğunu söyler. Elemanlar, $X_n$'nin bir $e_1, \dots, e_m$ tabanı için $\langle K e_j, e_i \rangle$ çift katlı integralleridir.

::: theorem thm:nyst-projection (İzdüşüm yöntemleri yakınsar) {lean="none: the library has no projection methods for operator equations"}
$K \in B(X)$ kompakt, $I - K$ birebir olsun ve her $v \in X$ için $P_n v \to v$ olsun.

1. $\lVert (I - P_n) K \rVert \to 0$'dır.
2. $n \ge n_0$ için şu özellikleri olan $n_0$ ve $C$ sayıları vardır. Her $g \in X$ için @eq:nyst-projection denkleminin tam olarak bir $u_n$ çözümü vardır ve $u - Ku = g$'nin $u$ çözümü için
$$ \frac1C \lVert u - P_n u \rVert \le \lVert u - u_n \rVert \le C \lVert u - P_n u \rVert . $$ {#eq:nyst-projection-error}
:::

::: proof
1. @thm:omap-banach-steinhaus gereğince her $n$ için $\lVert P_n \rVert \le b$ olan bir $b$ vardır. $\varepsilon > 0$ olsun. Birim yuvarın $K$ altındaki görüntüsünün kapanışı kompakttır. Demek ki öyle sonlu sayıda $v_1, \dots, v_m$ elemanı vardır ki $\lVert w \rVert \le 1$ olan her $Kw$'nin bunların en az birine uzaklığı en çok $\varepsilon$'dur. O zaman
$$ \lVert (I - P_n) K w \rVert \le (1 + b) \varepsilon + \max_i \lVert (I - P_n) v_i \rVert . $$
Maksimum 0'a yakınsar. Demek ki norm, büyük $n$ için en çok $(2 + b) \varepsilon$'dur.

2. $I - K$ operatörü @thm:fred-alternative gereğince tersinirdir. $L$, tersinin normu olsun. $I - P_n K = (I - K) + (I - P_n)K$'dir. $n \ge n_0$ için $L \, \lVert (I - P_n)K \rVert \le \frac12$ olacak biçimde $n_0$ seçin. @prop:cmap-neumann gereğince $I - P_n K$ tersinirdir ve tersinin normu en çok $2L$'dir. $P_n u - P_n K u = P_n g$ ve @eq:nyst-projection şunu verir:
$$ (I - P_n K)(u_n - u) = P_n g - u + P_n K u = P_n u - u . $$
Demek ki $\lVert u_n - u \rVert \le 2L \lVert u - P_n u \rVert$'dir. Aynı eşitlik $\lVert u - P_n u \rVert \le (1 + b \lVert K \rVert) \lVert u - u_n \rVert$ verir.
:::

Yöntemin hatası, sabit bir çarpan farkıyla, $P_n$'nin tek bir $u$ fonksiyonu için hatasıdır. Galerkin yöntemi için $\lVert u - P_n u \rVert$, $u$'nun $X_n$'ye uzaklığıdır, dolayısıyla $X_n$'nin başka hiçbir elemanı, sabit bir çarpandan fazlasıyla daha iyi olamaz. @prop:hilb-galerkin önermesinde aynısı her $n$ için doğruydu, çünkü oradaki form koersifti. Burada $I - K$ yalnızca birebirdir ve küçük bir $n$ tekil bir sistem verebilir.

İspat, $P_n v \to v$ yalnızca, bütün $u \in X$ için $Ku$'yu içeren kapalı bir $Y$ alt uzayındaki bütün $v$'ler için doğruysa, her $n$ için $\lVert P_n \rVert \le b$ ise ve $g \in Y$ ise de geçerlidir. Bu, sürekli olmayan basamak fonksiyonlarını kapsar: $X$, supremum normuyla $[0, 1]$ üzerindeki sınırlı ölçülebilir fonksiyonların uzayıdır ve $Y = C[0, 1]$'dir. Teorem, kompakt $K$'li $I - K$ operatörleri üzerinedir. İndeksi sıfırdan farklı olan bir $T$ operatörü için bu türden hiçbir yöntem bütün $g$'ler için yakınsayamaz. $P_n T u_n = P_n g$'nin her $g$ için $X_n$'de tam olarak bir $u_n = B_n g$ çözümü olduğunu ve $B_n g \to Bg$ olduğunu varsayın. @thm:omap-banach-steinhaus gereğince $\lVert B_n \rVert$ normlarının ortak bir sınırı vardır. $P_n T B_n g = P_n g$'nin limiti $TBg = g$'dir. $B_n T P_n v = P_n v$ olduğundan limit ayrıca $BTv = v$'dir. Demek ki $T$ birebir örtendir ve indeksi 0'dır. Dolanım sayısı 0 olan Toeplitz operatörleri için sonlu kesitler yakınsar, ama ispat küçük bir normdan fazlasını gerektirir (@exr:gkrn-finite-section).

::: pitfall pit:nyst-runge (Eşit aralıklı noktalarda polinomlar)
$P_n v \to v$ varsayımı gerçek bir koşuldur. $P_n v$, $[-1, 1]$'in eşit aralıklı $n + 1$ noktasında $v$'nin değerlerini alan $n$. dereceden polinom olsun. $v(x) = \frac{1}{1 + 25x^2}$ için en büyük hata, C. Runge'nin bulduğu gibi [@runge1901], $n$ ile sınırsız büyür. Demek ki $P_n v \to v$ bu sürekli fonksiyon için doğru değildir ve @thm:nyst-projection bu polinomlarla kolokasyon hakkında hiçbir şey söylemez. Parçalı doğrusal fonksiyonlar için $\lVert P_n \rVert = 1$'dir ve böyle bir sorun yoktur.
:::

::: example ex:nyst-step (Basamak fonksiyonları ve bir integral daha)
$[0, 1]$ üzerinde, çözümü $e^t$ olan $u(t) = 1 + \int_0^t u(s) \, ds$ denklemini çözüyoruz. $u_m$, $m$ eşit aralığın her birinde sabit olsun ve denklemi bu aralıkların orta noktalarında sağlasın. Tabloda $[0, 1]$ üzerindeki en büyük hata, orta noktalardaki en büyük hata ve yeni $\hat u_m(t) = 1 + \int_0^t u_m(s) \, ds$ fonksiyonunun aralıkların uçlarındaki en büyük hatası vardır.

| $m$ | 4 | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- | --- |
| $u_m$, bütün noktalar | $.31$ | $.16$ | $.083$ | $.042$ | $.021$ |
| $u_m$, orta noktalar | $3.0 \cdot 10^{-2}$ | $8.1 \cdot 10^{-3}$ | $2.1 \cdot 10^{-3}$ | $5.4 \cdot 10^{-4}$ | $1.4 \cdot 10^{-4}$ |
| $\hat u_m$, uçlar | $1.4 \cdot 10^{-2}$ | $3.6 \cdot 10^{-3}$ | $8.9 \cdot 10^{-4}$ | $2.2 \cdot 10^{-4}$ | $5.5 \cdot 10^{-5}$ |

Bir basamak fonksiyonunun $e^t$ için hatası en iyi durumda $h = \frac1m$ mertebesindedir ve $u - u_m$ bu mertebededir. Ama çözümün bir integrali daha doğrudur, orta noktalardaki değerler de öyledir. Onların hataları $h^2$ mertebesindedir (@exr:nyst-step-collocation).
:::

Genel olarak $\hat u_n = g + Ku_n$ fonksiyonuna *yinelenmiş* çözüm denir. Bu fonksiyon $\hat u_n - u = K(u_n - u)$ eşitliğini sağlar. $K$ operatörü ortalama alır ve $u_n - u$ hatası çoğu zaman birçok kez işaret değiştirir, dolayısıyla $K(u_n - u)$ çok daha küçük olabilir. Bu, şansa bağlı değildir: $P_n \hat u_n = u_n$'dir, dolayısıyla $\hat u_n = g + KP_n \hat u_n$ Nyström türünden bir denklemdir ve onun hatasını $K(P_n u - u)$ belirler.

Bir izdüşüm yöntemindeki integraller bir kuralla hesaplanırsa kuralın hatası izdüşümün hatasına eklenir. Bir eğri ya da bir aralık üzerindeki pürüzsüz bir çekirdek için Nyström yöntemi hiç integral gerektirmez ve en iyi kuralların hızına sahiptir. İzdüşüm yöntemleri, köşeleri ve ayrıtları olan yüzeylerde olduğu gibi, iyi global kuralların bulunmadığı yerlerde kullanılır.

## Kuvvetler uzayında yineleme

$N$ bilinmeyenli yoğun bir sistemin doğrudan çözümü $\frac{2N^3}{3}$ işlem gerektirir. $\sum_m K^m g$ Neumann serisi yalnızca çarpımlar gerektirir, ama yalnızca $K$'nin spektral yarıçapı 1'den küçükse yakınsar. Şimdi aynı $g, Kg, K^2g, \dots$ vektörlerini tutuyor ve daha iyi katsayılar seçiyoruz. Şu uzaya
$$ \mathcal{K}_m = \operatorname{span} \{ g, Kg, \dots, K^{m-1}g \} $$ {#eq:nyst-krylov-space}
bir [[krylov-subspace|Krylov uzayı]] denir. $K$ için ve $I - K$ için aynıdır. $v \in \mathcal{K}_m$ için *artık*, $g - (I - K)v$'dir. $q$, derecesi en çok $m - 1$ olan bir polinom olmak üzere $v = q(K)g$ ise artık $p(K)g$'dir; burada
$$ p(z) = 1 - (1 - z) q(z) , \qquad \deg p \le m , \quad p(1) = 1 . $$ {#eq:nyst-residual-polynomial}
Bu iki özelliği olan her $p$ polinomu ortaya çıkar, çünkü o zaman $1 - p(z)$, $1 - z$'ye bölünür.

Bir Hilbert uzayında GMRES yöntemi, artığının normu en küçük olan $v_m \in \mathcal{K}_m$'yi alır [@saad1986]. Ad, genelleştirilmiş en küçük artık (generalized minimal residual) demektir. Yöntem her adımda bir vektörü matrisle çarpar, sonucu önceki vektörlere dik yapar ve küçük bir en küçük kareler problemi çözer. Boyutu $N$ olan bir matrisle $m$ adımdan sonra $m$ çarpım ve yaklaşık $2m^2 N$ işlem daha kullanmıştır. `examples/N24/nystrom/gmres.go` içindeki `GMRES` fonksiyonu bunun için bir programdır.

::: theorem thm:nyst-krylov (Kompakt bir operatör için Krylov uzayları) {lean="none: the library has no Krylov spaces and no Riesz theory for generalized eigenspaces"}
$X$ karmaşık bir Banach uzayı, $K \in B(X)$ kompakt ve $I - K$ birebir olsun.

1. Her $\varepsilon > 0$ için öyle bir $C_\varepsilon$ vardır ki bütün $m \ge 0$ ve bütün $g \in X$ için en az bir $v_m \in \mathcal{K}_m$ şunu sağlar:
$$ \lVert g - (I - K)v_m \rVert \le C_\varepsilon \, \varepsilon^m \, \lVert g \rVert . $$ {#eq:nyst-superlinear}
Bir Hilbert uzayında GMRES yinelemelerinin bu özelliği vardır.
2. $K_n$, her $v \in X$ için $K_n v \to Kv$ olan topluca kompakt operatörler olsun. Her $\eta > 0$ için $m$ ve $n_0$ sayıları ve $\deg p \le m$ ve $p(1) = 1$ olan öyle ortak bir $p$ polinomu vardır ki her $n \ge n_0$ için $\lVert p(K_n) \rVert \le \eta$'dır.
:::

::: proof
*Madde 1'in planı.* $K$'nin yalnızca sonlu sayıda özdeğerinin mutlak değeri en az $\frac\varepsilon2$'dir. Sabit bir polinom bunları yok eder. Kalan üzerinde $K$'nin kuvvetleri $\varepsilon$'un kuvvetleri gibi azalır.

*Madde 1.* @thm:fred-spectrum gereğince $K$'nin spektrumunda $|\mu_i| \ge \frac\varepsilon2$ olan yalnızca sonlu sayıda $\mu_1, \dots, \mu_s$ noktası vardır. Bunlar özdeğerlerdir ve hiçbiri 1 değildir. $\mu_i^{-1} K$'ye uygulanan @thm:fred-riesz ve @exr:fred-riesz1918 gereğince öyle $\nu_i \ge 1$ tam sayıları vardır ki
$$ X = \ker (K - \mu_i I)^{\nu_i} \oplus (K - \mu_i I)^{\nu_i} X , $$
ve ikinci uzay kapalıdır. Derecesi $d = \sum_i \nu_i$ olan $p_0(z) = \prod_i (z - \mu_i)^{\nu_i}$'yi koyun ve $Y$, kapalı $(K - \mu_i I)^{\nu_i} X$ uzaylarının kesişimi olsun ($s = 0$ için $Y = X$). Bu uzay $K$ altında değişmezdir, çünkü $K$, $K - \mu_i I$ ile değişmelidir. Bütün çarpanlar birbiriyle değişmeli olduğundan $p_0(K)$, $X$'i $Y$'nin içine gönderir. $K$'nin $Y$'ye $K_Y$ kısıtlaması kompakttır. Spektrumunda $|\mu| \ge \frac\varepsilon2$ olan bir $\mu$ noktası bulunduğunu varsayın. O zaman $\mu$, $K_Y$'nin, özvektörü $v \in Y$ olan bir özdeğeridir, dolayısıyla $\mu$, $\mu_i$'lerden biridir. Ama o zaman $v$, $(K - \mu_i I)^{\nu_i}$'nin hem sıfır uzayında hem de görüntüsündedir ve bu uzayların tek ortak elemanı 0'dır. Demek ki $K_Y$'nin spektral yarıçapı en çok $\frac\varepsilon2$'dir. ($Y = \{0\}$ için ispatlanacak bir şey yoktur.) @thm:sptr-gelfand gereğince her $k \ge 0$ için $\lVert K_Y^k \rVert \le C \varepsilon^k$ olan bir $C$ vardır. $m \ge d$ için
$$ p(z) = z^{m-d} \, \frac{p_0(z)}{p_0(1)} $$ {#eq:nyst-krylov-polynomial}
polinomunun derecesi $m$'dir, $p(1) = 1$'dir ve
$$ \lVert p(K) g \rVert \le \lVert K_Y^{m-d} \rVert \, \frac{\lVert p_0(K) \rVert}{|p_0(1)|} \, \lVert g \rVert \le \frac{C \varepsilon^{-d} \, \lVert p_0(K) \rVert}{|p_0(1)|} \, \varepsilon^m \lVert g \rVert . $$
$m < d$ için $v_m = 0$ ve bir $C_\varepsilon \ge \max(1, \varepsilon^{-d})$ sabiti alırız. Bir Hilbert uzayında $\mathcal{K}_m$'deki en küçük artık GMRES'inkidir, dolayısıyla onun artığının da aynı sınırı vardır.

*Madde 2.* @lem:nyst-product gereğince $K$ operatörü kompakttır ve $S = \sup_n \lVert K_n \rVert$ sonludur. Her $g$'ye aynı @eq:nyst-krylov-polynomial polinomuyla uygulanan, $\varepsilon = \frac12$'li madde 1, $p_1(1) = 1$ ve $S \, \lVert p_1(K) \rVert \le \frac\eta2$ olan bir $p_1$ polinomu verir. $p(z) = z \, p_1(z)$ olsun. O zaman $p(1) = 1$'dir ve
$$ p(K_n) = p_1(K) K_n + \big( p_1(K_n) - p_1(K) \big) K_n . $$
Birinci terimin normu en çok $\frac\eta2$'dir. İkincisi için şöyle yazarız:
$$ (K_n^j - K^j) K_n = \sum_{i=0}^{j-1} K^i \, (K_n - K) \, K_n^{j-1-i} \, K_n . $$
Her terim $(K_n - K)K_n$ çarpanını içerir; bunun normu @lem:nyst-product gereğince 0'a yakınsar, öteki çarpanlar ise sınırlıdır. Demek ki ikinci terimin normu büyük $n$ için $\frac\eta2$'den küçüktür.
:::

@eq:nyst-superlinear hızı her geometrik diziden daha yüksektir. Bu, birkaç adımın her zaman yeterli olduğu anlamına gelmez: $K$'nin $\varepsilon$'dan büyük çok sayıda özdeğeri ya da 1'e yakın bir özdeğeri varsa $C_\varepsilon$ sabiti büyüktür. Teorem yalnızca simetrik olanlar için değil, bütün kompakt operatörler için geçerlidir. Gerçek bir çekirdek ve gerçek veriler için $p$'nin katsayılarının yerine gerçek kısımlarını koyabiliriz. O zaman $p(1) = 1$ hâlâ geçerlidir, sınır aynı kalır ve hesap yalnızca gerçek sayılar gerektirir.

Madde 2, adım sayısının matrisin boyutuyla büyümediğini söyler. Bunu Nyström yöntemi için kesinleştiriyoruz. $A = (w_j k(x_i, x_j))$, $N$ düğümlü matris olsun. $K_n u$'nun düğümlerdeki değerleri, $A$ çarpı $u$'nun düğümlerdeki değerleridir. Demek ki $b = (g(x_1), \dots, g(x_N))$ için $p(A)b$'nin elemanları $p(K_n)g$'nin değerleridir ve en çok $\eta \lVert g \rVert$'dir. GMRES artığın Öklid normunu olabildiğince küçük yapar. Demek ki $r_m$ artığı şunu sağlar:
$$ \Big( \frac1N \sum_{i=1}^N |r_{m,i}|^2 \Big)^{1/2} \le \eta \, \max |g| \qquad \text{her indis için: } n \ge n_0 , $$ {#eq:nyst-steps}
burada $m$ bütün boyutlar için aynıdır.

Küçük bir artık küçük bir hata demektir. @thm:nyst-anselone gereğince, $n_0$ yeterince büyükse, $n \ge n_0$ için $I - A$'nın tersleri maksimum normunda bir $C$ sayısıyla sınırlıdır. $|w_j| \le \frac\kappa N$ ve $|k| \le M$ olsun. $r$ artığına ait hata $e = (I - A)^{-1} r = r + (I - A)^{-1} A r$'dir. $Ar$'nin her elemanı en çok
$$ \frac{\kappa M}{N} \sum_j |r_j| \le \kappa M \Big( \frac1N \sum_j |r_j|^2 \Big)^{1/2} . $$
kadardır. Demek ki $e$'nin elemanlarının karelerinin ortalamasının karekökü, $r$ için aynı sayının en çok $1 + C \kappa M$ katıdır.

::: example ex:nyst-steps (İkinci tür ve birinci tür)
Yarı eksenleri 2 ve 1 olan elips için, artık en çok $10^{-10}$ çarpı sağ taraf olana kadar GMRES'in adımlarını sayıyoruz. Birinci operatör Dirichlet probleminin operatörü olan $K - \frac12 I$'dır. İkincisi, Symm denklemi için @alg:nyst-symm algoritmasının matrisidir. Sağ taraf ya $f = e^{x_1} \cos x_2$ ya da $N$ rastgele sayıdan oluşan bir vektördür.

| operatör | sağ taraf | $N = 16$ | 32 | 64 | 128 | 256 |
| --- | --- | --- | --- | --- | --- | --- |
| $K - \frac12 I$ | $f$ | 6 | 6 | 6 | 6 | 6 |
| $K - \frac12 I$ | rastgele | 9 | 9 | 9 | 9 | 9 |
| Symm | $f$ | 9 | 11 | 11 | 11 | 11 |
| Symm | rastgele | 16 | 23 | 31 | 40 | 51 |

$N = 32$ ve $f$ için birinci operatörün bağıl artıkları $.23$, $.027$, $1.1 \cdot 10^{-3}$, $1.4 \cdot 10^{-5}$, $5 \cdot 10^{-8}$ ve $5 \cdot 10^{-11}$'dir. Her adım bir öncekinden daha çok kazandırır. $2K$'nin özdeğerleri $-1$ ve $m \ge 1$ için $\pm 3^{-m}$'dir (@chk:nyst-projection) ve düşük dereceli ortak bir polinom hepsinde küçüktür.

Symm'in operatörü kompakttır ve $I - K$ biçiminde değildir. $m$ frekansı için özdeğeri yaklaşık $\frac{1}{2m}$'dir. $f$ fonksiyonunda yüksek frekanslar hemen hemen yoktur, dolayısıyla küçük özdeğerler rol oynamaz ve adım sayısı 11'de kalır. Rastgele bir vektörde bütün frekanslar vardır ve o zaman adım sayısı $N$ ile büyür.
:::

Bu, ikinci tür denklemler için bir neden dahadır. Ötekilerde, çarpım kompakt bir $K$ ile $I - K$ biçiminde olsun diye, yaklaşık bir tersle, yani bir *ön koşullandırıcı* ile, çarparız. Symm denklemi için bunu @thm:nyst-log-convergence teoreminin ispatındaki $\Lambda_1$'in tersi yapar ve bu, Fourier katsayılarında bir çarpmadır. Toeplitz sistemleri için aynı rolü dolaşımlı matrisler oynar ve C6 Sinyal İşleme cildi bunları ele alır.

Çarpımlar için hızlı çokkutup yöntemi kullanılırsa, $N$ düğümlü Dirichlet probleminin çözümü, sınırlı sayıda adımın her biri için $O(Np)$ işlem gerektirir. Elips üzerinde $N = 10\,000$ ve $p = 30$ için program $10^{-12}$ bağıl artığı için 7 adıma ve yaklaşık yarım saniyeye ihtiyaç duyar ve potansiyelin $(.5, .3)$'teki hatası $6 \cdot 10^{-15}$'tir (@exr:nyst-fast-ellipse). Tam matrisin $10^8$ elemanı olurdu.

::: check chk:nyst-projection
1. @eq:layr-opening-equation denkleminin çekirdeği $-\frac{1}{\pi(5 - 3\cos(t + \tau))}$'dur. $2K \cos mt$ ve $2K \sin mt$'yi bulmak için @ex:nyst-strip örneğinin serisini kullanın.
2. $K$'nin rankı 1 olsun. GMRES, $u - Ku = g$'nin kesin çözümü için kaç adım gerektirir?
3. Sonsuz boyutlu bir uzay üzerinde $K = \frac12 I$ olsun ve her $v$ için $P_n v \to v$ olsun. @thm:nyst-projection teoreminin hangi varsayımı sağlanmaz? Yöntem yine de yakınsar mı?
:::
