---
title: Hata ne kadar hızlı azalır
source: content/N24-integral-equations/12-numerical-methods/04-nyst-rates.md
source_hash: "9a04e6db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:nyst-anselone gereğince $u_n$'nin hatası, en çok bir sabit çarpı kuralın $y \mapsto k(x, y) u(y)$ fonksiyonları için hatasıdır. $k$ çekirdeği verilmiştir, ama $u$ bilinmemektedir. Bu yüzden $u$'nun veriler kadar pürüzsüz olduğunu göstermemiz gerekir. Bu basittir, çünkü $u = g + Ku$'dur ve $x$ değişkeni yalnızca $g$'de ve çekirdekte bulunur.

Bir açıklamayı birkaç kez kullanırız. Bir kuralın hatası $f$'nin doğrusal bir fonksiyonudur. $f$ karmaşıksa onu, hata gerçek olacak biçimde, $|\omega| = 1$ olan karmaşık bir $\omega$ ile çarparız. O zaman hata, gerçek kısmın hatasıdır. Demek ki @thm:trapezoidal-error teoreminin $\frac{(b-a) h^2}{12} \max |f''|$ ve @thm:simpson-error teoreminin $\frac{(b-a) h^4}{180} \max |f^{(4)}|$ sınırları karmaşık fonksiyonlar için de geçerlidir; @prop:num-trapezoid-expansion önermesinin sınırı da öyledir.

Gauss kuralları için iki olguya ihtiyacımız var. $P_n$, $[a, b]$ üzerindeki $n$. dereceden Legendre polinomu olsun. Düğümler onun sıfırlarıdır, ağırlıklar ise $\ell_j(x_i) = \delta_{ij}$ olan, $n - 1$. dereceden $n$ tane $\ell_j$ polinomunun integralleridir. Derecesi $2n$'den küçük bir $f$ polinomu, $q$ ve $r$'nin dereceleri $n$'den küçük olmak üzere, $f = q P_n + r$'dir. $q P_n$'nin integrali 0'dır, dolayısıyla kural $f$ için kesindir. $f = \ell_j^2$ seçimi $w_j = \int_a^b \ell_j^2 > 0$ olduğunu gösterir. C1 bu kuralları tam olarak ele alır (@def:qdr-gauss).

## Çözüm

@sec:hske-analytic kısmındaki gibi, $\rho > 1$ olmak üzere $E_\rho$, odakları $\pm 1$ ve yarı eksenlerinin toplamı $\rho$ olan elipsin içindeki açık bölgedir. Bir $[a, b]$ aralığı için onu, $-1$'i $a$'ya ve 1'i $b$'ye gönderen doğrusal dönüşümle taşırız ve görüntü için $E$ yazarız.

::: theorem thm:nyst-rates (Yakınsama hızları) {lean="none: the library has no quadrature rules for integral equations"}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $u - Ku = 0$'ın $C[a, b]$'deki tek çözümünün $u = 0$ olduğunu varsayın. $g \in C[a, b]$, $u = g + Ku$ ve $u_n$, Nyström yönteminin çözümü olsun. Sınırlar, $n$'ye bağlı olmayan $n_0$ ve $C$ sayılarıyla, her $n \ge n_0$ için geçerlidir.

1. $k$ ile $g$'nin 2. mertebeye kadar sürekli türevleri olsun. Adımı $h = \frac{b - a}{n}$ olan yamuk kuralı için $\lVert u_n - u \rVert \le C h^2$'dir.
2. $k$ ile $g$'nin 4. mertebeye kadar sürekli türevleri olsun. Simpson kuralı için $\lVert u_n - u \rVert \le C h^4$'tür. Yamuk kuralı için
$$ \lVert u_n - u - h^2 v \rVert \le C h^4 , \qquad v - Kv = w , \qquad w(x) = \frac{1}{12} \Big[ \frac{\partial}{\partial y} \big( k(x, y) u(y) \big) \Big]_{y=a}^{y=b} . $$ {#eq:nyst-expansion}
3. $\rho > 1$ olsun. $g$'nin $E$ üzerinde sınırlı bir holomorf fonksiyona, $k$'nin de $E \times [a, b]$ üzerinde, birinci değişkende holomorf olan sürekli bir fonksiyona genişlediğini varsayın. Ayrıca her $x \in [a, b]$ için $k(x, \cdot)$ fonksiyonunun $E$ üzerinde holomorf bir fonksiyona genişlediğini varsayın. $k$'nin iki genişlemesi de $M$ ile sınırlı olsun. O zaman $u$, $E$ üzerinde sınırlı bir holomorf fonksiyona genişler ve $n$ düğümlü Gauss kuralı için
$$ \lVert u_n - u \rVert \le C \rho^{-2n} . $$
:::

::: proof
*Madde 1.* $u(x) = g(x) + \int_a^b k(x, y) u(y) \, dy$ eşitliğinde integral işaretinin altında iki kez türev alabiliriz. Demek ki $u \in C^2[a, b]$'dir. $y \mapsto k(x, y) u(y)$ fonksiyonlarının ikinci türevlerinin $x$'e bağlı olmayan bir sınırı vardır. Demek ki @thm:trapezoidal-error gereğince $\lVert K_n u - Ku \rVert \le C h^2$'dir ve @thm:nyst-anselone teoreminin 2. maddesi iddiayı verir.

*Madde 2.* Aynı biçimde $u \in C^4[a, b]$'dir ve @thm:simpson-error, Simpson kuralı için iddiayı verir. Yamuk kuralı için @prop:num-trapezoid-expansion şunu verir:
$$ K_n u - Ku = h^2 w + r_n , \qquad \lVert r_n \rVert \le C h^4 . $$
@eq:nyst-error-equation gereğince $u_n - u = h^2 (I - K_n)^{-1} w + (I - K_n)^{-1} r_n$'dir. Ters operatörler sınırlı olduğundan son terim $O(h^4)$'tür. Geriye $(I - K_n)^{-1} w$ yerine $v = (I - K)^{-1} w$ koymak kalır. @eq:nyst-error-equation eşitliğini, sağ tarafı $w$ olan denkleme uygularız:
$$ (I - K_n)^{-1} w - v = (I - K_n)^{-1} (K_n v - Kv) . $$
$w$ fonksiyonu $k$'nin $y$'ye göre bir türevini içerir, dolayısıyla $x$'e göre hâlâ iki sürekli türevi vardır. Madde 1 gereğince sağ taraf $O(h^2)$'dir ve $h^2$ çarpanı onu $O(h^4)$ yapar.

*Madde 3.* $u(z) = g(z) + \int_a^b k(z, y) u(y) \, dy$ fonksiyonu $z \in E$ için tanımlıdır. Süreklidir ve $E$'deki her üçgenin çevresindeki integrali, integrallerin sırasını değiştirerek gördüğümüz gibi, 0'dır. Demek ki Morera teoremi gereğince (@thm:cif-morera) holomorftur ve sınırlıdır. $[a, b]$ üzerinde $u$'dur. Buna göre her $x \in [a, b]$ için $F = k(x, \cdot) u$ fonksiyonu $E$ üzerinde holomorftur ve $x$'e bağlı olmayan bir $B$ sınırı vardır.

$F$'yi $[-1, 1]$ aralığına taşırız. $z = \frac12 (w + \frac1w)$ dönüşümü $\frac1\rho < |w| < \rho$ halkasını $E_\rho$ üzerine gönderir. Demek ki $F(\frac12 (w + \frac1w))$'nin orada, $|c_m| \le B \rho^{-|m|}$ olan bir $\sum_m c_m w^m$ Laurent serisi vardır (@thm:laur-laurent). $w$'nin yerini $\frac1w$ aldığında fonksiyon değişmez, dolayısıyla $c_{-m} = c_m$'dir. $w = e^{i\theta}$'da nokta $z = \cos \theta$'dır ve $T_m(\cos \theta) = \cos m\theta$ Chebyshev polinomlarıyla $F = c_0 + \sum_{m \ge 1} 2 c_m T_m$ elde ederiz. Bu, @sec:hske-analytic kısmındaki açılımın aynısıdır. Gauss kuralı $m < 2n$ olan terimler için kesindir. $m \ge 2n$ için $|T_m| \le 1$'dir ve ağırlıklar pozitif olduğundan, kuralın ve integralin mutlak değeri en çok $b - a$'dır. Demek ki hata en çok
$$ \sum_{m \ge 2n} 2 B \rho^{-m} \cdot 2 (b - a) = \frac{4 (b - a) B \rho}{\rho - 1} \, \rho^{-2n} . $$ {#eq:nyst-gauss-error}
kadardır. Bu, $\lVert K_n u - Ku \rVert$ için bir sınırdır ve @thm:nyst-anselone iddiayı verir.
:::

Kısım 1'in denklemi için bir program $w(x) = \frac{1}{24} (x + 1)(e^{x+1} - 1)$ ile $v - Kv = w$ denklemini çözer ve $v(1) = 1.2660$ verir. Demek ki yamuk kuralının, hatanın en büyük olduğu $x = 1$'deki hatası $1.2660 \, h^2$ olmalıdır. Kısım 1'in tablosu, $n = 2, 4, \dots, 64$ ile $n^2 \lVert u_n - u \rVert$ için $1.421$, $1.302$, $1.275$, $1.268$, $1.267$ ve $1.266$ verir. Baş terim bilindiğinden yok edilebilir. $u_n$ ve $u_{2n}$'den, hatası $O(h^4)$ olan $\frac13 (4 u_{2n} - u_n)$ yapılır (@exr:nyst-richardson).

$e^{xy}$ çekirdeği tamdır, dolayısıyla madde 3 her $\rho$ için geçerlidir ve Gauss kurallarının hatası her geometrik diziden daha hızlı azalır. Kutupları olan bir çekirdek $\rho$ sayısını gösterir.

::: example ex:nyst-gauss-rate (Kutupları olan bir çekirdek)
$[-1, 1]$ üzerinde $k(x, y) = \frac12 \cdot \frac{1}{1 + (x - y)^2}$ ve $g = 1$ olsun. Gerçek bir $y$ için $k(\cdot, y)$'nin kutupları $y \pm i$'dir. @ex:hske-pole örneğindeki gibi bütün $\rho < 1 + \sqrt2$ değerlerine izin vardır. Demek ki hatanın her yeni düğümde yaklaşık $\rho^2 = (1 + \sqrt2)^2 = 5.83$'e bölünmesini bekleriz. Tabloda 201 noktadaki en büyük hata vardır; burada $u$'nun yerini 40 düğümlü çözüm tutar.

| düğüm $n$ | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| hata | $1.3 \cdot 10^{-1}$ | $6.6 \cdot 10^{-3}$ | $1.6 \cdot 10^{-4}$ | $4.8 \cdot 10^{-6}$ | $1.3 \cdot 10^{-7}$ | $3.9 \cdot 10^{-9}$ | $1.1 \cdot 10^{-10}$ | $3.3 \cdot 10^{-12}$ |

14 düğümden 16 düğüme geçince hata $34.3$'e bölünür ve $5.83^2 = 34.0$'dır. 32 adımlı yamuk kuralının hatası $2.5 \cdot 10^{-3}$'tür.
:::

## Determinant

@sec:fdet-series kısmında $I - \lambda A$ matrisinin determinantı $D(\lambda)$ Fredholm determinantına yakınsıyordu. Orada bir hızımız yoktu. Seri bir hız verir, çünkü her terimi $m$ değişkenli pürüzsüz bir fonksiyonun integralidir. F. Bornemann, ağırlıkları pozitif olan bütün kurallar için böyle sınırlar ispatladı ve bunları rastgele matris teorisinin determinantlarını hesaplamak için kullandı [@bornemann2010].

::: theorem thm:nyst-determinant (Determinantın hatası) {lean="none: the library has no Fredholm determinants"}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve ağırlıkları pozitif, ağırlıklarının toplamı $b - a$ olan bir kural için $D_n(\lambda) = \det \big( I - \lambda \, ( w_j k(x_i, x_j) )_{i,j} \big)$ olsun. $q = |\lambda| (b - a)$ olsun.

1. $k$'nin 2. mertebeye kadar sürekli türevleri olsun ve $M_2$, $|k|$ ile bütün bu türevler için bir sınır olsun. O zaman yamuk kuralı için
$$ |D_n(\lambda) - D(\lambda)| \le \frac{h^2}{3} \sum_{m=1}^\infty \frac{m^{m/2 + 1}}{m!} \, (q M_2)^m . $$
2. $\rho > 1$ olsun. Bütün $x, y \in [a, b]$ için $k(\cdot, y)$, $k(x, \cdot)$ ve $z \mapsto k(z, z)$ fonksiyonlarının $[a, b]$'den, $E$ üzerinde $M$ ile sınırlı holomorf fonksiyonlara genişlediğini varsayın. O zaman $n$ düğümlü Gauss kuralı için
$$ |D_n(\lambda) - D(\lambda)| \le \frac{4 \rho}{\rho - 1} \, \rho^{-2n} \sum_{m=1}^\infty \frac{m^{m/2 + 1}}{m!} \, (q M)^m . $$

İki seri de her $\lambda$ için yakınsar.
:::

::: proof
İspatın planı: iki seriyi terim terim karşılaştırır ve her terimde integrallerin yerine, her seferinde bir değişken için, toplamlar koyarız.

*Adım 1: her seferinde bir değişken.* $F_m(t_1, \dots, t_m) = \det \big( k(t_i, t_j) \big)_{i,j \le m}$ olsun. @eq:fdet-series ve @eq:fdet-minor-sum gereğince
$$ D(\lambda) = \sum_{m \ge 0} \frac{(-\lambda)^m}{m!} \, c_m , \qquad D_n(\lambda) = \sum_{m \ge 0} \frac{(-\lambda)^m}{m!} \, c_{m,n} , $$
burada $c_m$, $F_m$'nin integralidir; $c_{m,n}$ ise kural her değişkende integralin yerini aldığında ondan elde ettiğimizdir. Değişkenleri birbiri ardına değiştiririz. Bu, $c_{m,n} - c_m$'yi $m$ farkın toplamı olarak yazar. $l$ numaralı farkta $t_l$'den önceki değişkenlerde toplamlar, $t_l$'den sonraki değişkenlerde integraller, $t_l$'de ise kuralın hatası vardır. $\varepsilon$ ile sınırlı bir fonksiyonun toplamları ve integralleri en çok $(b - a) \varepsilon$'dur. Demek ki $\varepsilon_m$, $F_m$'nin tek değişkenli bir fonksiyon olarak kural hatası için bir sınırsa
$$ |c_{m,n} - c_m| \le m \, (b - a)^{m-1} \varepsilon_m . $$ {#eq:nyst-minor-error}

*Adım 2: yamuk kuralı.* $t_l$ değişkeni determinantın $l$ satırında ve $l$ sütununda bulunur. $k(t_l, t_l)$ elemanı ikisinin de içindedir ve onu $s = t = t_l$ ile $k(s, t)$ olarak ele alırız. Bir determinant her satırda ve her sütunda doğrusaldır. Demek ki $F_m$'nin $t_l$'ye göre ikinci türevi 4 determinantın toplamıdır: iki türev satırda, iki türev sütunda ve iki kez her birinde bir türev. Bütün elemanları en çok $M_2$'dir. Hadamard eşitsizliği gereğince (@thm:fdet-hadamard-inequality) her biri en çok $M_2^m m^{m/2}$'dir. Demek ki @thm:trapezoidal-error gereğince $\varepsilon_m \le \frac{(b - a) h^2}{12} \cdot 4 M_2^m m^{m/2}$'dir. Bunu @eq:nyst-minor-error içine koyar ve $m$ üzerinden toplarız.

*Adım 3: Gauss kuralı.* $F_m$ determinantı, $t_l$'nin fonksiyonu olarak, $k(t_l, t_j)$, $k(t_i, t_l)$ ve $k(t_l, t_l)$ fonksiyonlarının bir polinomudur. Demek ki $E$ üzerinde holomorf bir fonksiyona genişler ve orada, Hadamard eşitsizliği gereğince, en çok $M^m m^{m/2}$'dir. @eq:nyst-gauss-error sınırındaki gibi $\varepsilon_m \le \frac{4 (b - a) \rho}{\rho - 1} \rho^{-2n} M^m m^{m/2}$'dir.

*Adım 4: seri.* $m + 1$ ve $m$ numaralı terimlerin oranı $\frac{q M}{m + 1} \cdot \frac{(m + 1)^{(m+3)/2}}{m^{(m+2)/2}}$'dir. Büyük $m$ için bu oran yaklaşık $qM \sqrt{e / m}$'dir ve 0'a yakınsar.
:::

::: example ex:nyst-determinants (İki tam çekirdek)
Birinci sütun, $[0, 1]$ üzerinde $k(x, y) = e^{xy}$ ve $\lambda = \frac12$ için @ex:fdet-exponential örneğinin determinantıdır. İkincisinde $[0, 1]$ üzerinde, $k(x, x) = 1$ olan $k(x, y) = \frac{\sin \pi(x - y)}{\pi (x - y)}$ *sinüs çekirdeği* ve $\lambda = 1$ vardır. Kurallar Gauss'un kurallarıdır.

| düğüm $n$ | $e^{xy}$ için $D_n(\frac12)$ | sinüs çekirdeği için $D_n(1)$ |
| --- | --- | --- |
| 1 | .3579873 | 0 |
| 2 | .3074237 | .1784087772 |
| 3 | .3058246 | .1698488222 |
| 4 | .3057864193 | .1702271421 |
| 5 | .3057856710 | .1702172441 |
| 6 | .3057856592 | .1702174237 |
| 8 | | .1702174214 |

İki çekirdek de madde 2'nin varsayımını her $\rho$ için sağlar. Sinüs çekirdeği için $k(z, z) = 1$ fonksiyonu olabilecek en basit fonksiyondur. Demek ki hata her geometrik diziden daha hızlı azalır. 64 adımlı yamuk kuralı $3.1 \cdot 10^{-5}$ ve $3.7 \cdot 10^{-5}$ hatalarıyla $.305754$ ve $.170254$ verir.

$.17021742$ sayısının bir anlamı vardır. Elemanları bağımsız ve Gauss dağılımlı olan büyük bir rastgele Hermityen matris alın. Onu, spektrumun ortasındaki özdeğerlerinin ortalama uzaklığı 1 olacak biçimde ölçekleyin. Sayı, spektrumun ortasında uzunluğu 1 olan bir aralıkta hiç özdeğer bulunmaması olasılığının limitidir [@bornemann2010]. Planlanan P9 Rastgele Matrisler cildi bunu ispatlar.
:::

## Lambalar

Lambalar için @eq:volt-lamps denklemi $u(t) = g(t) + \int_0^t k(t, s) u(s) \, ds$'dir. $[0, T]$ üzerinde bir denklem olarak çekirdeği, $s \le t$ için $k(t, s)$, $s > t$ için 0'dır. Bu çekirdeğin genel olarak köşegen üzerinde bir sıçraması vardır ve bu kısmın teoremleri uygulanamaz. Her $t_i$ için @alg:volt-trapezoid, $[0, t_i]$ üzerinde yamuk kuralını kullanır. Bu yöntem için doğrudan bir ispat kısadır.

::: proposition prop:nyst-volterra (Bir Volterra denklemi için yamuk kuralı) {lean="none: the library has no Volterra equations"}
$k$'nin $0 \le s \le t \le T$ için 2. mertebeye kadar sürekli türevleri olsun, $|k| \le M$ ve $g \in C^2[0, T]$ olsun. $u = g + Ku$ ve $hM \le 1$ olmak üzere $h = \frac Tm$ olsun; $u_0 = g(0)$ ve $i = 1, \dots, m$ için
$$ u_i = g(ih) + h \Big( \tfrac12 k(ih, 0) \, u_0 + \sum_{j=1}^{i-1} k(ih, jh) \, u_j + \tfrac12 k(ih, ih) \, u_i \Big) . $$
olsun. O zaman
$$ |u_i - u(ih)| \le 2 \tau e^{2MT} , \qquad \tau = \frac{T h^2}{12} \max_{0 \le s \le t \le T} \Big| \frac{\partial^2}{\partial s^2} \big( k(t, s) u(s) \big) \Big| . $$
:::

::: proof
$u$ çözümü, ispatı karmaşık fonksiyonlar için de geçerli olan @thm:cmap-volterra gereğince vardır. $u(t) = g(t) + \int_0^t k(t, s) u(s) \, ds$'den önce $u \in C^1$, sonra $u \in C^2$ elde ederiz. $e_i = u_i - u(ih)$ olsun. @thm:trapezoidal-error gereğince kesin değerler $u_i$'nin denklemini en çok $\tau$ hatayla sağlar. Demek ki $e_0 = 0$'dır ve $i \ge 1$ için
$$ |e_i| \le hM \sum_{j=1}^{i-1} |e_j| + \tfrac12 hM |e_i| + \tau . $$
$hM \le 1$ olduğundan $|e_i|$'li terimi sol tarafa geçirip 2 ile çarpabiliriz. Bu, $|e_i| \le 2\tau + 2hM \sum_{j=1}^{i-1} |e_j|$ verir. Tümevarımla $|e_i| \le 2 \tau (1 + 2hM)^{i-1}$'dir: $i$ için sağ taraf $2 \tau \big( 1 + 2hM \sum_{j=1}^{i-1} (1 + 2hM)^{j-1} \big)$'dir ve bu, $i$ için iddiadır. Şimdi $(1 + 2hM)^{i-1} \le e^{2Mhi} \le e^{2MT}$'dir.
:::

::: example ex:nyst-lamps (Lambalar için hata)
$[0, 4]$ üzerinde $f(t) = t e^{-t}$ için çözüm $\frac12 (1 - e^{-2t})$'dir. Tabloda $ih$ noktalarındaki en büyük hata vardır.

| $h$ | .1 | .05 | .025 | .0125 | .00625 |
| --- | --- | --- | --- | --- | --- |
| hata | $1.45 \cdot 10^{-3}$ | $3.64 \cdot 10^{-4}$ | $9.11 \cdot 10^{-5}$ | $2.28 \cdot 10^{-5}$ | $5.70 \cdot 10^{-6}$ |

Hata, önermenin söylediği gibi, $.146 \, h^2$'dir. Burada $M = \frac1e$'dir ve $\tau$'daki maksimum 2'dir. Demek ki $h = .1$ için sınır $.25$'tir. $e^{2MT}$ çarpanı onu çok fazla büyütür, ama $h$'nin kuvveti doğrudur.
:::

Çekirdek $(t - s)^{-1/2}$ ise ya da çözümün, @ex:volt-erfc örneğindeki gibi, düşey bir teğeti varsa ikinci türevler yoktur ve hata $h^2$ gibi azalmaz. @sec:nyst-logarithm buna geri döner.

::: check chk:nyst-rates
1. Kısım 1'in denkleminde $10^{-6}$ hata için yamuk kuralının kaç adımına ihtiyacınız vardır? $v(1)$'i kullanın.
2. $[0, 1]$ üzerinde $k(x, y) = \frac{1}{x + y + 1}$ olsun. $k(\cdot, y)$'nin hangi tekilliği aralığa en yakındır? @thm:nyst-rates teoreminin 3. maddesindeki en büyük $\rho$ nedir?
3. Tek düğümle sinüs çekirdeği $D_1(1) = 0$ verir. Bunu elle hesaplayın.
:::
