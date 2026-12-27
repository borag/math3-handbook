---
title: Deformasyon teoremi
source: content/N20-geometric-measure-theory/09-federer-fleming/02-fefl-deformation.md
source_hash: "1cc9e259"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küplerden oluşan bir ızgaranın bir yuvar içinde sonlu sayıda yüzü vardır. Bir akımı $m$ boyutlu yüzlerin üzerine taşırız ve bu hareketin maliyetini denetleriz. Bu kısım, bölümün en uzun ispatını içerir. İlk okumada @thm:fefl-deformation sonucunu kullanıp @sec:fefl-isoperimetric ile devam edebilirsiniz.

## İskelete bir dönüşüm

Kenarı $\varepsilon$ olan *ızgara*, $z \in \mathbb{Z}^n$ olmak üzere $\varepsilon (z + [0, 1]^n)$ küplerinden ve bunların yüzlerinden oluşur. *$m$-iskelet*, $m$ boyutlu yüzlerin birleşimidir. En az $n - m$ koordinatı $\varepsilon \mathbb{Z}$ içinde olan noktaları içerir. Her $m$-yüz $F$, $m$ koordinat eksenine paraleldir ve $[\![F]\!]$, bu eksenlerin doğal sıralarındaki yönlendirmesini taşır.

$\varepsilon = 1$ ve $1 \le m \le n - 1$ olsun. Bir karede $m = 1$ iken merkezden izdüşüm alabiliriz: merkez dışındaki her $x$ noktası, merkezden çıkan ışın boyunca bir kenara gider. Genel olarak her koordinatı, $k_i \in \mathbb{Z}$ ve $|u_i| \le \frac12$ olmak üzere $x_i = k_i + \frac12 + u_i$ biçiminde yazın. $\lambda(x)$, $|u_1|, \dots, |u_n|$ sayılarının küçükten büyüğe $(m+1)$'inci olanının iki katı olsun. Demek ki $0 \le \lambda \le 1$. $\lambda(x) > 0$ için şöyle tanımlayalım:
$$ \psi(x)_i = k_i + \tfrac12 + \max \Big( -\tfrac12, \, \min \Big( \tfrac12, \, \frac{u_i}{\lambda(x)} \Big) \Big) . $$ {#eq:fefl-retraction}
Yani küpü merkezinden $\frac{1}{\lambda}$ çarpanıyla uzatırız ve her koordinatı duvarda keseriz. $x_i \in \mathbb{Z}$ ise $k_i$ için iki seçenek vardır ve her ikisi de $\psi(x)_i = x_i$ verir.

::: lemma lem:fefl-retraction (İskelete dönüşüm) {lean="none: Mathlib has no currents, and we use this map only for them"}

1. $\lambda(x) > 0$ için $\psi(x)$ noktası $m$-iskelette ve $x$'i içeren her yüzde bulunur, ayrıca $|\psi(x) - x| \le \frac12 \sqrt n$ olur. $m$-iskeletteki $x$ için $\psi(x) = x$ olur.
2. $\lambda$ fonksiyonunun Lipschitz sabiti $2$'dir. $0 < r \le 1$ olmak üzere $\{\lambda \ge r\}$ kümesi üzerinde $\psi$ dönüşümünün Lipschitz sabiti $\frac{2 \sqrt n}{r}$ olur.
3. $\int_{[0, 1]^n} \lambda(x)^{-m} \, dx \le 1 + m \binom{n}{m+1}$.
:::

::: proof
1. $|u_i|$ sayılarının en çok $m$ tanesi $\frac12 \lambda(x)$'ten küçüktür. $\psi(x)$'in diğer bütün koordinatları bir duvardadır, dolayısıyla tam sayıdır. Her koordinat $[k_i, k_i + 1]$ içinde, ortanın kendi tarafında kalır, dolayısıyla en çok $\frac12$ kadar hareket eder. $x$, $m$-iskelette ise $|u_i|$ sayılarının en az $n - m$ tanesi $\frac12$'dir. Demek ki $\lambda(x) = 1$ olur ve hiçbir şey hareket etmez.

2. $|u_i|$ sayısı, $x_i$'nin $\frac12 + \mathbb{Z}$ kümesine uzaklığıdır, dolayısıyla Lipschitz sabiti $1$'dir. $n$ sayının her biri en çok $\delta$ kadar değişirse, küçükten büyüğe $(m+1)$'inci olanı da en çok $\delta$ kadar değişir. Bu, $\lambda$ için iddiayı ispatlar. $\psi(x)_i$ koordinatı, dışbükey $\mathbb{R} \times [r, 1]$ kümesi üzerinde $x_i$'nin ve $\lambda(x)$'in bir fonksiyonudur. Bu fonksiyon süreklidir ve parçalı pürüzsüzdür. $x_i$'ye göre türevi en çok $\frac1r$'dir. $\lambda$'ya göre türevi en çok $\frac{|u_i|}{\lambda^2} \le \frac{1}{2r}$'dir, çünkü $|u_i| > \frac \lambda2$ için bu türev $0$'dır. Demek ki $|\psi(x)_i - \psi(y)_i| \le \big( \frac1r + \frac{2}{2r} \big) |x - y|$.

3. $0 < t \le 1$ olsun. $\lambda(x) < t$ ise en az $m + 1$ tane $i$ indisi için $|u_i| < \frac t2$ olur. $m + 1$ indisin her seçimi için bu kümenin birim küp içindeki ölçüsü $t^{m+1}$'dir. Demek ki $|\{ \lambda < t \}| \le \binom{n}{m+1} t^{m+1}$ ve
$$ \int_{[0, 1]^n} \lambda^{-m} \, dx = \int_0^\infty \big| \{ \lambda^{-m} > s \} \big| \, ds \le 1 + \binom{n}{m+1} \int_1^\infty s^{-(m+1)/m} \, ds = 1 + m \binom{n}{m+1} . $$ {#eq:fefl-average}
:::

$\lambda = 0$ olan noktalar, boyutu $n - m - 1$ olan dual iskeleti oluşturur. $n = 2$ ve $m = 1$ için bunlar karelerin merkezleridir. Bunların yakınında $\psi$ sınırsız biçimde uzatır (@fig:fefl-center). Verilen bir akım böyle noktaların yakınında bulunabilir. Ama madde 3, uzatmanın $m$'inci kuvvetinin integrallenebilir olduğunu söyler. Bu yüzden ızgaranın konumlarının çoğu için uzatma az zarar verir.

::: figure fig:fefl-center {fig=n20-fefl-center width=0.95}
Bir karenin merkezinden sınırına izdüşüm. (a) Merkezin uzağından geçen kısa bir eğrinin görüntüsü kısadır. (b) Merkeze yakın aynı eğri, sınırın yarısını dolanır.
:::

::: example ex:fefl-circle-grid (Izgara üzerinde bir çember)
$n = 2$ ve $m = 1$ olsun ve kenarı $\varepsilon = \frac12$ olan, bir köşesi $0$'da bulunan ızgarayı alın. $T$, merkezi $0$ olan ve saat yönünün tersine dolaşılan birim çember olsun. @fig:fefl-deformation içinde birinci bölgedeki yayı izleyin. $[\frac12, 1] \times [0, \frac12]$ karesinde yay, merkezin sağından geçer. Bu yüzden görüntüsü sağ kenar boyunca $(1, \frac12)$ noktasına çıkar, sonra üst kenar boyunca gider. $[\frac12, 1]^2$ karesinde $(\frac34, \frac34)$ merkezinin $0$'a uzaklığı $1.06$'dır, bu yüzden yay öbür taraftan geçer. Görüntü alt kenar boyunca $(\frac12, \frac12)$ noktasına gider ve sol kenar boyunca yukarı çıkar. Görüntünün bu çeyreğinin köşeleri $(1, 0), (1, \frac12), (\frac12, \frac12), (\frac12, 1), (0, 1)$ noktalarıdır.

Demek ki $\psi_\# T = P$, katlılığı $1$ olan $16$ ayrıtın toplamıdır ve $\mathbf{M}(P) = 8$ olur. Bu, $\mathbf{M}(T) = 2\pi$ değerinin $1.27$ katıdır. $P$'nin çokgeninin alanı $3$'tür. Burada $R$, $[\![D]\!]$ eksi bu çokgendir. Kütlesi simetrik farkın alanıdır, yani $0.489$'dur ve $S = 0$ olur.
:::

::: figure fig:fefl-deformation {fig=n20-fefl-deformation width=0.95}
(a) Kenarı $\frac12$ olan ızgara üzerinde birim çember. Noktalar karelerin merkezleridir. (b) Ayrıtlar üzerindeki $P$ görüntüsü. $R$ akımı iki eğri arasındaki bölgelerde bulunur.
:::

## Teorem

::: theorem thm:fefl-deformation (Deformasyon teoremi) {lean="none: Mathlib has no currents"}
$1 \le m \le n - 1$ olsun. Şu özelliği taşıyan bir $c = c(n, m)$ sabiti vardır. $T$, $\mathbb{R}^n$ üzerinde kompakt destekli, $m$ boyutlu bir normal akım olsun ve $\varepsilon > 0$ olsun. O zaman $T = P + \partial R + S$ olur; burada $P = \sum_F p_F [\![F]\!]$, kenarı $\varepsilon$ olan ızgaranın $m$-yüzleri üzerinden, $p_F$ gerçek sayılarıyla alınan sonlu bir toplamdır, $R$ ve $S$ ise sırasıyla $m + 1$ ve $m$ boyutlu normal akımlardır ve şunlar sağlanır:
$$ \mathbf{M}(P) \le c \, \mathbf{M}(T) , \quad \mathbf{M}(\partial P) \le c \, \mathbf{M}(\partial T) , \quad \mathbf{M}(R) \le c \, \varepsilon \, \mathbf{M}(T) , \quad \mathbf{M}(S) \le c \, \varepsilon \, \mathbf{M}(\partial T) . $$ {#eq:fefl-deformation}
$P$, $R$ ve $S$'nin destekleri, $\operatorname{supp} T$'nin kapalı $2 \sqrt n \, \varepsilon$-komşuluğunda bulunur. $T$ integral akım ise bütün $p_F$ sayıları tam sayıdır ve $P$, $R$ ve $S$ integral akımlardır.
:::

Bu teoreme **deformasyon teoremi** (deformation theorem) denir. $\varepsilon$ sayısı serbesttir ve $\mathbf{M}(P)$ için sınır ona bağlı değildir. İspatın üç adımı vardır: ızgaranın iyi bir konumunu seçeriz, $T$'yi $\psi$ ile iteriz ve katlılığı her yüz üzerinde sabit yaparız. Son adım, fonksiyonlar hakkında bir olguya ihtiyaç duyar.

::: lemma lem:fefl-cube (Bir küpte salınım) {lean="none: Mathlib has no functions of bounded variation of several variables"}
$Q = (0, 1)^m$ ve $u \in BV(Q)$ olsun. O zaman $\int_Q \int_Q |u(x) - u(y)| \, dx \, dy \le m \, |Du|(Q)$ olur.
:::

::: proof
@thm:fper-approximation gereğince bunu $\int_Q |\nabla u| \, dx < \infty$ olan pürüzsüz $u$ için ispatlamak yeterlidir. $x$'ten $y$'ye $m$ adımda gidin ve her adımda bir koordinatı değiştirin. $i$ numaralı adımda diğer koordinatlar sabittir ve $u$, en çok $|\partial_i u|$'nun doğru boyunca integrali kadar değişir. $x$ ve $y$ üzerinden integral alın. $i$ numaralı adım en çok $\int_Q |\partial_i u| \, dx$ verir.
:::

::: proof {of=thm:fefl-deformation}
$x \mapsto x / \varepsilon$ homotetisi, $k$ boyutlu bir akımın kütlesini $\varepsilon^{-k}$ ile çarpar. Bu yüzden $\varepsilon = 1$ olduğunu varsayabiliriz.

*Adım 1: konum.* $\lambda$'nın her koordinatta periyodu $1$ olduğundan $\int_{[-1/2, 1/2]^n} \lambda(x - a)^{-m} \, da$, her $x$ için @lem:fefl-retraction içindeki madde 3'te geçen sayıdır. Tonelli teoremi (@thm:fub-tonelli) gereğince $\int \lambda(x - a)^{-m} \, d\lVert T \rVert$ integralinin $a$ üzerinden ortalaması en çok $c \, \mathbf{M}(T)$'dir ve aynısı $\partial T$ için de geçerlidir. $\ge 0$ olan bir fonksiyon, $a$'ların en çok üçte birinde ortalamasının $3$ katından büyüktür. Demek ki öyle bir $a$ vardır ki $\ell(x) = \lambda(x - a)$ şunları sağlar:
$$ \int \ell^{-m} \, d\lVert T \rVert \le c \, \mathbf{M}(T) , \qquad \int \ell^{-m} \, d\lVert \partial T \rVert \le c \, \mathbf{M}(\partial T) . $$ {#eq:fefl-good-position}
Özel olarak $\{\ell = 0\}$ kümesinin her iki ölçüsü de $0$'dır. Bu $a$'yı sabit tutalım ve $\varphi(x) = \psi(x - a)$ olsun. Bu dönüşüm $m$-iskelette değer alır ve $|\varphi(x) - x| \le \frac12 \sqrt n + |a| \le \sqrt n$ olur.

*Adım 2: itme.* $\varphi$ dönüşümü $\{\ell = 0\}$ yakınında Lipschitz değildir, bu yüzden $T$'yi katmanlara keseriz. $L = 2$ ile @eq:curr-slicing gereğince her $j \ge 0$ için öyle bir $r_j \in [2^{-j-1}, 2^{-j}]$ sayısı vardır ki
$$ \mathbf{M}(\langle T, \ell, r_j \rangle) \le 2^{j+2} \, \lVert T \rVert \big( \{ \ell \le 2^{-j} \} \big) , $$ {#eq:fefl-small-slice}
sağlanır ve $T \llcorner \{\ell \le r_j\}$ ile $(\partial T) \llcorner \{\ell \le r_j\}$ normaldir. $A_0 = \{ \ell > r_0 \}$ ve $j \ge 1$ için $A_j = \{ r_j < \ell \le r_{j-1} \}$ olsun. $A_j$ üzerinde $r_j \ge \frac14 \ell$ olur, dolayısıyla $\varphi$'nin $A_j$'nin kapanışı üzerinde Lipschitz sabiti $\frac{2 \sqrt n}{r_j}$'dir ve $A_j$ üzerinde $\frac{2 \sqrt n}{r_j} \le \frac{8 \sqrt n}{\ell}$ olur. @prop:curr-lipschitz-image gereğince
$$ \sum_j \mathbf{M}( \varphi_\#(T \llcorner A_j) ) \le \sum_j c \int_{A_j} \ell^{-m} \, d\lVert T \rVert \le c \, \mathbf{M}(T) . $$ {#eq:fefl-layers}
$\partial T$ için aynısı $m - 1$ üssüyle geçerlidir ve $\ell^{-(m-1)} \le \ell^{-m}$ olur.

$T_J = T \llcorner \{ \ell > r_J \}$, yani ilk $J + 1$ katmanın toplamı olsun. Dilimin tanımı gereğince $\partial T_J = (\partial T) \llcorner \{ \ell > r_J \} - \langle T, \ell, r_J \rangle$ olur. $h(t, x) = (1 - t) x + t \varphi(x)$ olsun. Homotopi formülü @eq:curr-homotopy şunu verir:
$$ T_J = \varphi_\# T_J - \partial h_\#( [\![0, 1]\!] \times T_J ) - h_\#( [\![0, 1]\!] \times \partial T_J ) . $$ {#eq:fefl-push}
$J \to \infty$ alırız. Dilim kaybolur: @eq:fefl-small-slice ve $2^J \le \frac{1}{r_J}$ gereğince, hem dilimin $\varphi_\#$ altındaki görüntüsünün hem de dilimin süpürdüğü akımın kütlesi en çok şudur:
$$ c \, r_J^{-(m-1)} \, \mathbf{M}( \langle T, \ell, r_J \rangle ) \le c \, r_J^{-m} \, \lVert T \rVert \big( \{ \ell \le 2^{-J} \} \big) \le c \int_{ \{ \ell \le 2^{-J} \} } \ell^{-m} \, d\lVert T \rVert \to 0 , $$
çünkü bu küme üzerinde $\ell \le 2^{-J} \le 2 r_J$ olur. @eq:fefl-push eşitliğinin diğer bütün parçaları kütlece yakınsar. $\varphi_\# T_J$ için bu, @eq:fefl-layers eşitsizliğidir. @eq:curr-affine-homotopy gereğince bir $T \llcorner A_j$ ya da $(\partial T) \llcorner A_j$ katmanının süpürdüğü akımın kütlesi, katmanın görüntüsü için olan sınırın en çok $\sqrt n$ katıdır. Demek ki
$$ T = P_0 + \partial R + S_0 , \quad \mathbf{M}(P_0) + \mathbf{M}(R) \le c \, \mathbf{M}(T) , \quad \mathbf{M}(\partial P_0) + \mathbf{M}(S_0) \le c \, \mathbf{M}(\partial T) , $$ {#eq:fefl-first-form}
burada $P_0 = \lim \varphi_\# T_J$ akımının desteği $m$-iskelettedir. $\partial P_0 = \lim \varphi_\# \partial T_J$ için sınır, $\partial T$'nin katmanlarından gelir.

*Adım 3: sabit katlılık.* $F$, bağıl içi $F^\circ$ olan bir $m$-yüz olsun, $V$ onun düzlemi olsun ve $\pi$, $V$ üzerine ortogonal izdüşüm olsun. $\zeta$, kompakt desteği $m$-iskeletle yalnızca $F^\circ$ içinde kesişen pürüzsüz bir fonksiyon olsun. O zaman $P_0 \llcorner \zeta$ normaldir ve $\pi$ ile $x \mapsto x$ dönüşümleri onun desteği üzerinde aynıdır. @prop:curr-lipschitz-image gereğince $\pi_\#(P_0 \llcorner \zeta) = P_0 \llcorner \zeta$ olur. Demek ki $F^\circ$ yakınında $P_0$ akımı, $V$ düzleminde bir akımdır. @thm:curr-top-dimension gereğince orada $[\![F]\!] \llcorner u_F$'ye eşittir; burada $u_F \in BV(F^\circ)$ ve $F^\circ$ üzerinde $|Du_F| = \lVert \partial P_0 \rVert$ olur. $(m-1)$-iskeletin ölçüsü $\mathcal{H}^m = 0$'dır, bu yüzden hiçbir şey eklemez (@thm:curr-absolute). Demek ki $P_0 = \sum_F [\![F]\!] \llcorner u_F$.

@lem:fefl-cube gereğince $\int_F |u_F(x) - u_F(y)| \, dx$ integralinin $y \in F$ üzerinden ortalaması en çok $m \, |Du_F|(F^\circ)$'dir. $|u_F(y)|$'nin ortalaması $\int_F |u_F| \, dx$'tir. Demek ki öyle bir $y \in F$ noktası vardır ki her iki sayı da kendi ortalamasının en çok $3$ katıdır. $p_F = u_F(y)$ koyarız, $u_F = 0$ ise $p_F = 0$ koyarız. O zaman
$$ |p_F| \le 3 \int_F |u_F| \, dx , \qquad \int_F |u_F - p_F| \, dx \le 3m \, |Du_F|(F^\circ) . $$ {#eq:fefl-face-value}
$P = \sum_F p_F [\![F]\!]$ ve $S = S_0 + (P_0 - P)$ olsun. $F$ üzerinden toplamak $\mathbf{M}(P) \le 3 \, \mathbf{M}(P_0)$ ve $\mathbf{M}(P_0 - P) \le 3m \, \mathbf{M}(\partial P_0)$ verir. Demek ki $P$, $R$ ve $S$ için sınırlar geçerlidir.

*$P$'nin sınırı.* $(m-1)$-yüzler üzerinden $\partial P = \sum_G q_G [\![G]\!]$ yazın. $B_G$, $G$'nin merkezi etrafında yarıçapı $\frac14$ olan yuvar olsun ve $dx^G$, $G$'nin eksenleri için $dx^i$'lerin çarpımı olsun. $\int_G \zeta = 1$ olan bir $\zeta \in C_c^\infty(B_G)$ ve $\omega = \zeta \, dx^G$ alın; $\zeta$'nın biçimi bütün $G$ için aynı olsun. Yuvar yalnızca $G$'yi içeren yüzlerle kesişir. Demek ki
$$ |q_G| = |\partial P(\omega)| = |\partial P_0(\omega) - (P_0 - P)(d\omega)| \le c \, \lVert \partial P_0 \rVert (B_G) + c \sum_{F \supset G} |Du_F|(F^\circ) . $$
Yuvarlar ayrıktır ve her $F$, $2m$ tane $G$ yüzü içerir. $G$ üzerinden toplam $\mathbf{M}(\partial P) \le c \, \mathbf{M}(\partial P_0) \le c \, \mathbf{M}(\partial T)$ olur. Demek ki $P$ normaldir ve o zaman $\partial S = \partial T - \partial P$ ile $\partial R = T - P - S$ sonlu kütlelidir.

*Destekler.* Noktalar en çok $\sqrt n$ kadar hareket eder ve bir yüzün çapı en çok $\sqrt n$'dir.

*İntegral akımlar.* $T$ integral akım olsun. $T \llcorner A_j$ ve $(\partial T) \llcorner A_j$ katmanları doğrultulabilir ve normaldir, dolayısıyla görüntüleri ve süpürdükleri akımlar doğrultulabilirdir (@prop:curr-rectifiable-image). Toplamlar, destekleri aynı kompakt kümede olmak üzere kütlece yakınsar, dolayısıyla $P_0$, $R$ ve $S_0$ doğrultulabilirdir. O zaman $u_F$'nin değerleri hemen her yerde tam sayıdır ve $y$'yi $u_F(y) \in \mathbb{Z}$ olacak şekilde seçeriz. Demek ki $P$ bir integral akımdır, $S$ doğrultulabilirdir ve $\partial S = \partial T - \partial P$ ile $\partial R = T - P - S$ de doğrultulabilirdir.
:::

$m = n$ için itmeye gerek yoktur. $P_0 = T$ ile Adım 3, $R = 0$ olmak üzere ve aynı sınırlarla $T = P + S$ verir. $m = 0$ için $T$, gerçek katlılıklı noktaların sonlu bir toplamı olsun. Her noktayı bir doğru parçası boyunca en yakın bir köşeye taşıyın. O zaman $\mathbf{M}(P) \le \mathbf{M}(T)$ ve $\mathbf{M}(R) \le \sqrt n \, \varepsilon \, \mathbf{M}(T)$ olmak üzere $T = P + \partial R$ olur.

::: pitfall pit:fefl-close
Teorem, $P$'nin $T$'ye kütlece yakın olduğunu söylemez. @ex:fefl-circle-grid içindeki çember için itme, kenarı $\frac1N$ olan her ızgarada $2\pi$ değil, $8$ kütlesini verir, çünkü ayrıtların yalnızca iki doğrultusu vardır. $T - P$ farkı yalnızca düz normda küçüktür: $\mathbf{F}(T - P) \le c \, \varepsilon \, (\mathbf{M}(T) + \mathbf{M}(\partial T))$.
:::

::: check chk:fefl-deformation
1. $n = 3$ ve $m = 2$ olsun. $x = (0.6, 0.7, 0.9)$ için $\lambda(x)$ ve $\psi(x)$ değerlerini hesaplayın. $\psi(x)$ hangi yüz üzerindedir?
2. $m$ boyutunda ispat, $\lambda^{-m}$'nin integrallenebilir olmasını kullanır. $\lambda^{-(m+1)}$ neden birim küp üzerinde integrallenebilir değildir?
3. $\partial T = 0$ ise teorem $S$ hakkında ne söyler? $\mathbf{M}(T)$, $\varepsilon^m$'ye kıyasla küçükse ve $T$ integral akım ise $P$ hakkında ne söyler?
:::
