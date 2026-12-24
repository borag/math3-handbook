---
title: Çözümler
source: content/N20-geometric-measure-theory/03-area-coarea/solutions.md
source_hash: "3e8ce2ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:arco-opening
1. $2\pi$, yani silindirin alanı. $2n \sin \frac\pi n \to 2\pi$ ve $n \big( 1 - \cos \frac\pi n \big) \le \frac{\pi^2}{2n} \to 0$ olur.
2. Eğrinin iki köşe arasındaki parçası, en az bu köşeler arasındaki doğru parçası kadar uzundur.
3. $3\pi$. $D$ içindeki her $y \ne 0$ noktasının $D$ içinde üç küpkökü vardır.
:::

::: answer chk:arco-jacobian
1. $J_L = 0$, çünkü rank $2$'den küçüktür. Görüntü bir doğrudur ve $\mathcal{H}^2(L(\mathbb{R}^2)) = 0$ olur.
2. $L L^{\mathsf T}$ çarpımı $|a|^2$ sayısıdır, dolayısıyla $J_L = |a|$ olur. Minörler $a_1$, $a_2$ ve $a_3$'tür ve aynı sonucu verirler.
3. $p = \min(m, N)$ olmak üzere $c^p$ ile çarpılır.
:::

::: answer chk:arco-area
1. $y$'nin üzerindeki iki nokta aynı küpte bulunabilir. O zaman küp bir kez sayılır.
2. $(0, 1)$ üzerinde $f' = 0$ olduğundan sol taraf $0$'dır. Noktaların sayısı yalnızca $y = f(0)$ değerinde $\infty$, bütün diğer noktalarda $0$'dır. İntegral de $0$'dır, çünkü bir noktanın ölçüsü $0$'dır.
3. Başlangıçta, türevin bulunmadığı noktaların kümesini dışarıda bıraktığı yerde. Rademacher teoremi gereğince bu kümenin ölçüsü $0$'dır, dolayısıyla görüntüsünün ölçüsü de $0$'dır.
:::

::: answer chk:arco-surfaces
1. Uzunluk $4\pi$'dir. Görüntü çemberdir ve $\mathcal{H}^1 = 2\pi$ olur. Eğri çemberi iki kez dolaşır.
2. $\sqrt{1 + |c|^2} = 5$, dolayısıyla $|c| = \sqrt{24} = 2\sqrt6$.
3. Hiçbiri. @ex:arco-archimedes gereğince bu dilimlerin hepsinin alanı $2\pi \cdot \frac12 = \pi$'dir.
:::

::: answer chk:arco-eilenberg
1. $|V_i|$ için verilen sınırda. İzodiyametrik eşitsizlik, $\mathbb{R}^k$'nin bir alt kümesinin Lebesgue ölçüsünü çapıyla karşılaştırır.
2. $s = \frac32$ ve $k = 1$ ile: hemen her $c$ için kesişimin $\mathcal{H}^{1/2}$ ölçüsü sonludur.
3. Her $y \in f(A)$ için $y$ üzerindeki dilimin en az bir noktası vardır. Dolayısıyla $|f(A)| \le \operatorname{Lip}(f)^k \, \mathcal{H}^k(A)$ olur. Bu, @prop:haus-lipschitz önermesidir ve soldaki integral katlılığı da içerir.
:::

::: answer chk:arco-coarea
1. $A$'nın gösterge fonksiyonu için Fubini teoremi, çünkü $Jf = 1$ olur.
2. Sabit fonksiyonlar için. Sağ taraf $A = \mathbb{R}^n$ için $0$ ise hemen her yerde $Df = 0$ olur. Bir Lipschitz fonksiyonu her doğru üzerinde mutlak süreklidir ve bir eksene paralel hemen hemen bütün doğrular üzerinde türevi hemen her yerde $0$'dır. Dolayısıyla fonksiyon bu doğrular üzerinde, süreklilik gereğince de bir eksene paralel bütün doğrular üzerinde sabittir.
3. Evet. Sabit $\varepsilon$ ile çarpılır ve $\varepsilon \to 0$ olur.
:::

::: answer chk:arco-level-sets
1. Sol: $|Du| = 2|x|$ ve $\int_0^1 2r \cdot 4\pi r^2 \, dr = 2\pi$. Sağ: $\{u = t\}$, yarıçapı $\sqrt{t}$ olan küredir ve $\int_0^1 4\pi t \, dt = 2\pi$ olur.
2. $2r$ en çok noktaların herhangi ikisi arasındaki en küçük uzaklık kadar olduğu sürece $V(r) = q \, \omega_n r^n$.
3. $\{d \le 0\}$ kümesi $F$'dir ve ölçüsü pozitif olabilir. $t \in (0, r)$ üzerindeki integral yalnızca $F$'nin dışındaki noktaları görür.
:::

::: answer chk:arco-cauchy
1. Bir diskin gölgelerinin uzunluğu $2r$'dir ve $\pi \cdot 2r$ diskin çevresidir. Dışbükey bir çokgen için çevre, gölgelerin ortalama uzunluğunun $\pi$ katıdır.
2. Hepsi. Ortalama gölge, alanın dörtte biridir.
3. Yalnızca $c$ sabitini, yani $|\nu \cdot e|$'nin küre üzerindeki integralini bulmak için. Doğrudan bir hesap da aynı işi görürdü.
:::

::: answer chk:arco-computing
1. Farkları bir hücrenin tam genişliği boyunca alır. $h$ ve $k$ ile bölünen bu farklar türevlere yakınsar, dolayısıyla $C^1$ sınıfından bir dönüşüm için toplam integrale yakınsar.
2. $2\pi t$. Uzunluklar $2\pi\tau$'dur ve ağırlık $t$ çevresinde simetriktir.
3. $0$ değerini. Düzey kümesi boşsa bu doğrudur, şerit ızgara için fazla inceyse yanlıştır.
:::

## Alıştırmalar

::: solution exr:arco-three-jacobians
*Birinci matris.* $L L^{\mathsf T} = 9 + 16 = 25$, dolayısıyla $J_L = 5$. Minörler $3$ ve $4$'tür.

*İkinci matris.* Sütunların uzunluğu $3$'tür ve sütunlar ortogonaldir: $2 + 2 - 4 = 0$. Dolayısıyla $L^{\mathsf T} L = 9 I$ ve $J_L = 9$ olur. Minörler $1 - 4 = -3$, $-2 - 4 = -6$ ve $-4 - 2 = -6$'dır ve $9 + 36 + 36 = 81$ olur.

*Üçüncü matris.* $L L^{\mathsf T} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ matrisinin determinantı $3$'tür, dolayısıyla $J_L = \sqrt3$. Minörler $1$, $1$ ve $1$'dir.
:::

::: solution exr:arco-helix
Hız $|\gamma'(t)| = \sqrt{a^2 + b^2}$'dir, dolayısıyla uzunluk $4\pi \sqrt{a^2 + b^2}$ olur. $b \ne 0$ için üçüncü koordinat $\gamma$'nın birebir olduğunu gösterir ve uzunluk, görüntünün $\mathcal{H}^1$ ölçüsüdür (@prop:arco-surfaces). $b = 0$ için görüntü, $\mathcal{H}^1 = 2\pi a$ olan bir çemberdir ve uzunluk $4\pi a$'dır. Dolayısıyla ikisi ancak ve ancak $b \ne 0$ ise aynıdır.
:::

::: solution exr:arco-cone
$u(x) = \frac{h}{r} |x|$ fonksiyonu Lipschitz'dir ve $x \ne 0$ için $|Du| = \frac hr$ olur. @eq:arco-graph gereğince alan şudur:
$$ \pi r^2 \sqrt{1 + \tfrac{h^2}{r^2}} = \pi r \sqrt{r^2 + h^2} . $$
$u$ uç noktada türevlenebilir değildir. Bu bir tek noktadır, yani ölçüsü $0$ olan bir kümedir ve Lipschitz dönüşümleri için alan formülü onu göz ardı eder.
:::

::: solution exr:arco-cylinder
Dolu silindir, alanı $2\pi r^2 + 2\pi r h$ olan dışbükey bir cisimdir. Bunun dörtte biri ortalama gölge $\frac{\pi r (r + h)}{2}$'dir.

*Bir yön.* $e$, eksenle $\varphi \in [0, \pi]$ açısı yapsın. İki disk üzerinde $|\nu \cdot e| = |\cos \varphi|$ olur. Yan yüzde $\nu$ yataydır ve $e$'nin yatay kısmından $\theta$ açısı kadar uzakta $|\nu \cdot e| = \sin \varphi \, |\cos \theta|$ olur. Dolayısıyla @eq:arco-shadow gereğince gölge şudur:
$$ \tfrac12 \Big( 2 \pi r^2 |\cos \varphi| + rh \sin \varphi \int_0^{2\pi} |\cos \theta| \, d\theta \Big) = \pi r^2 |\cos \varphi| + 2rh \sin \varphi . $$
*Ortalama.* @ex:arco-archimedes gereğince $z = \cos \varphi$ yüksekliği $[-1, 1]$ üzerine düzgün yayılır. $|z|$'nin ortalaması $\frac12$, $\sqrt{1 - z^2}$'nin ortalaması $\frac\pi4$'tür. Bu, $\frac{\pi r^2}{2} + \frac{\pi rh}{2}$ verir.
:::

::: solution exr:arco-revolution
$\theta \in [0, 2\pi)$, $z \in [a, b]$ için $f(\theta, z) = (\rho(z) \cos \theta, \rho(z) \sin \theta, z)$ olsun. $\rho$ sınırlı olduğundan $f$ orada Lipschitz'dir. Şu vektörler
$$ \partial_\theta f = \rho \, (-\sin \theta, \cos \theta, 0) , \qquad \partial_z f = (\rho' \cos \theta, \rho' \sin \theta, 1) $$
ortogonaldir, dolayısıyla hemen her yerde $Jf = \rho \sqrt{1 + \rho'^2}$ olur. $\rho(z) > 0$ olan kısımda dönüşüm birebirdir ve alan formülü integrali verir. $\rho(z) = 0$ olan kısmın görüntüsü eksenin içindedir, yani $\mathcal{H}^2$ ölçüsü $0$ olan bir kümedir ve integrale $0$ ekler.

$\rho(z) = |z|$ için $z \ne 0$ iken $\rho'^2 = 1$ olur. Alan $2\pi \sqrt2 \int_{-1}^1 |z| \, dz = 2\sqrt2 \, \pi$'dir. Yüzey bir çift konidir ve @exr:arco-cone alıştırması $r = h = 1$ ile her yarı için $\sqrt2 \, \pi$ verir.
:::

::: solution exr:arco-constant
*Kısım 1.* $E$ üzerinde $f = c$ olsun. $E$'nin $y$ üzerindeki noktalarının sayısı $y \ne c$ için $0$'dır. $m \ge 1$ olduğundan tek bir nokta olan $c$'nin $\mathcal{H}^m$ ölçüsü $0$'dır. Dolayısıyla $c$ üzerindeki noktaların sayısı sonsuz olabilse de @eq:arco-area gereğince $\int_E Jf = 0$ olur. $Jf \ge 0$ olduğundan $Jf$, $E$ üzerinde hemen her yerde $0$'dır.

*Kısım 2.* Sol: $(-1, 0)$ ve $(1, 2)$ üzerinde $|u'| = 1$, $(0, 1)$ üzerinde $u' = 0$ olur. İntegral $2$'dir. Sağ: $0 < y \le 1$ için $-y$ ve $1 + y$ olmak üzere iki nokta vardır. $y = 0$ için sonsuz çoklukta nokta vardır, ama $\{0\}$ kümesinin ölçüsü $0$'dır. Dolayısıyla integral $\int_0^1 2 \, dy = 2$ olur.
:::

::: solution exr:arco-ball
*$0$ noktasına uzaklık.* Burada $x \ne 0$ için $|Df| = 1$ olur. $A$ birim yuvarı için $r \in (0, 1)$ üzerindeki dilim, yarıçapı $r$ olan küredir ve @prop:haus-scaling gereğince ölçüsü $s_n r^{n-1}$'dir. Dolayısıyla $\omega_n = \int_0^1 s_n r^{n-1} \, dr = \frac{s_n}{n}$ olur.

*Birinci koordinat.* Yine $|Df| = 1$ olur. Birim yuvarın $t \in (-1, 1)$ üzerindeki dilimi, boyutu $n - 1$ ve yarıçapı $\sqrt{1 - t^2}$ olan bir yuvardır. Ölçüsü $\omega_{n-1} (1 - t^2)^{(n-1)/2}$'dir ve koalan formülü ikinci denklemi verir.

*Üç boyut.* $\omega_3 = \pi \int_{-1}^1 (1 - t^2) \, dt = \frac{4\pi}{3}$ ve $s_3 = 3 \omega_3 = 4\pi$.
:::

::: solution exr:arco-riesz
$L$, $u$'nun sabiti olsun. @eq:arco-graph ve @eq:arco-change-injective gereğince şu elde edilir:
$$ \int_M |z|^{-s} \, d\mathcal{H}^m = \int_B \big( |x|^2 + u(x)^2 \big)^{-s/2} \sqrt{1 + |Du|^2} \, dx . $$
$|u(x)| \le L|x|$ olduğundan birinci çarpan $(1 + L^2)^{-s/2} |x|^{-s}$ ile $|x|^{-s}$ arasındadır. İkincisi $1$ ile $\sqrt{1 + L^2}$ arasındadır. Dolayısıyla integral ancak ve ancak $\int_B |x|^{-s} \, dx = m \omega_m \int_0^1 r^{m-1-s} \, dr$ sonlu ise sonludur. Bu, ancak ve ancak $s < m$ ise geçerlidir.

$m = 2$ ve $u(x) = |x|$ için birinci çarpan $2^{-s/2} |x|^{-s}$, ikincisi $\sqrt2$'dir. Dolayısıyla $0 \le s < 2$ için şu elde edilir:
$$ \int_M |z|^{-s} \, d\mathcal{H}^2 = 2^{(1-s)/2} \cdot 2\pi \int_0^1 r^{1-s} \, dr = \frac{2^{(3-s)/2} \, \pi}{2 - s} . $$
$s = 0$ için bu $\sqrt2 \, \pi$, yani koninin alanıdır.
:::

::: solution exr:arco-critical
*Kısım 1.* $Z$ kümesi bir Borel kümesidir (@lem:lipf-borel) ve $\int_Z |Du| = 0$ olur. $A = Z$ ile @eq:arco-level-sets gereğince $\mathcal{H}^1(Z \cap \{u = t\})$'nin $t$ üzerindeki integrali $0$'dır. Dolayısıyla hemen her $t$ için uzunluk $0$'dır.

*Kısım 2.* $K = C \times C$ kümesi kompakttır, çünkü $(a_k, b_k) \mapsto \sum_k (a_k, b_k) 3^{-k}$ dönüşümü, sonlu kümelerin kompakt bir çarpımı üzerinde süreklidir. $p \ne p'$, $K$'nin noktaları olsun ve $k$, bunların $(a_k, b_k)$ basamaklarının farklı olduğu ilk indis olsun. O zaman koordinatlardan biri en az şu kadar farklıdır:
$$ 3^{-k} - \sum_{j > k} 3^{-j} = \tfrac12 \, 3^{-k} . $$
Dolayısıyla $|p - p'| \ge \frac12 3^{-k}$ olur ve basamaklar biriciktir. $2a_j + b_j$ basamakları $\{0, 1, 2, 3\}$ kümesindedir, bu yüzden $|v(p) - v(p')| \le \sum_{j \ge k} 3 \cdot 4^{-j} = 4 \cdot 4^{-k}$ olur. İkisi birlikte şunu verir:
$$ \frac{|v(p) - v(p')|}{|p - p'|} \le 8 \big( \tfrac34 \big)^k . $$
$|p - p'| \to 0$ ise $k \to \infty$ olur ve oran düzgün olarak $0$'a yakınsar. Dolayısıyla $F = K$ ve $L = 0$ ile @thm:lipf-whitney, $K$ üzerinde $g = v$ ve $Dg = 0$ olan bir $g \in C^1(\mathbb{R}^2)$ verir. $g$'yi, $K$'nin yakınında $1$ olan kompakt destekli pürüzsüz bir fonksiyonla çarpın. $u$ çarpımı Lipschitz'dir, $K$ üzerinde $Du = 0$ olur ve $u(K) = v(K)$, $4$ tabanında bir açılımı olan bütün sayıların kümesi, yani $[0, 1]$ aralığıdır.

Dolayısıyla kritik değerler bir aralığı doldurabilir. Kısım 1 yalnızca düzey çizgilerinin çoğunun kritik kümeyle uzunluğu $0$ olan bir kümede kesiştiğini söyler.
:::

::: solution exr:arco-crofton
*Bir doğru parçası.* $S$, uzunluğu $\ell$ olan bir doğru parçası, $\tau$ da onun boyunca birim vektör olsun. $\pi_e$ izdüşümü onu uzunluğu $\ell |\tau \cdot \tau_e|$ olan bir doğru parçasına gönderir; burada $\tau_e$, $e^\perp$'nin bir birim vektörüdür. $\tau$, $e$'ye paralel değilse $\pi_e$, $S$ üzerinde birebirdir. Dolayısıyla içteki integral gölgenin uzunluğudur. $\tau$, $e$'ye paralelse her ikisi de $0$'dır, çünkü gölge bir noktadır. $e$ çemberi bir kez dolaştığında $\tau_e$ de bir kez dolaşır ve şu elde edilir:
$$ \int_{S^1} \mathcal{H}^1(\pi_e(S)) \, d\sigma(e) = \ell \int_0^{2\pi} |\cos \theta| \, d\theta = 4 \ell . $$

*Birleşim.* $S_1, \dots, S_j$ doğru parçaları olsun. Ortak noktaların sonlu kümesi dışında, $\Gamma$'nın $q$ üzerindeki noktalarının sayısı $S_i$'ler için bulunan sayıların toplamıdır. Sonlu kümenin gölgesinin ölçüsü her $e$ için $0$'dır. $S_i$'ler için denklemleri toplayın.

*Dışbükey çokgenler.* $\Gamma$, iç noktaları olan dışbükey bir $K$ çokgeninin sınırı ise içteki sayı, gölgedeki hemen her $q$ için $2$'dir. Dolayısıyla $2 \int_{S^1} \mathcal{H}^1(\pi_e(K)) \, d\sigma(e) = 4\ell$ olur. Bu, $n = 2$ için @eq:arco-cauchy formülüdür; burada $\omega_1 = 2$'dir. Başka $\Gamma$ kümeleri için gölgelerin integrali daha küçük olabilir ve noktaların sayısı gereklidir.
:::

::: solution exr:arco-pappus
*Cisim.* $H \times \mathbb{R}$ üzerindeki $F(\rho, z, \theta) = (\rho \cos \theta, \rho \sin \theta, z)$ dönüşümü için, @ex:arco-plane-maps örneğindeki gibi, $JF = \rho$ olur. Dönüşüm $A \times [0, 2\pi)$ üzerinde birebirdir ve görüntü cisimdir. Dolayısıyla cismin hacmi şudur:
$$ \int_0^{2\pi} \int_A \rho \, d\rho \, dz \, d\theta = 2\pi \int_A \rho = 2\pi \bar\rho_A |A| , \qquad \bar\rho_A = \frac{1}{|A|} \int_A \rho . $$
*Yüzey.* $\gamma = (\rho, z)$ ve $[a, b] \times [0, 2\pi)$ üzerinde $f(s, \theta) = (\rho(s) \cos \theta, \rho(s) \sin \theta, z(s))$ olsun. $\partial_s f$ vektörünün uzunluğu $|\gamma'|$'dür, $\partial_\theta f$ ise ona ortogonaldir ve uzunluğu $\rho$'dur. $\gamma$ birebir ve $\rho > 0$ olduğundan dönüşüm birebirdir. Dolayısıyla alan $2\pi \int_a^b \rho |\gamma'| \, ds = 2\pi \bar\rho_\gamma \ell$ olur; burada $\bar\rho_\gamma = \frac1\ell \int_a^b \rho |\gamma'| \, ds$ uzunluk üzerinden ortalamadır. $[a, b)$ üzerinde birebir olan kapalı bir eğri için de aynı formül geçerlidir, çünkü bir çemberin $\mathcal{H}^2$ ölçüsü $0$'dır.

*Simit.* Yarıçapı $a$ olan ve merkezi $R > a$ uzaklığında bulunan bir disk ya da çember için simetri gereğince her iki ortalama da $R$'dir. Hacim $2\pi R \cdot \pi a^2 = 2\pi^2 a^2 R$, alan ise @eq:arco-torus formülündeki gibi $2\pi R \cdot 2\pi a = 4\pi^2 a R$'dir.
:::

::: solution exr:arco-graph-two
$x \mapsto (x, u(x))$ dönüşümünün türevinin satırları $(1, 0)$, $(0, 1)$, $Dv$ ve $Dw$'dir. Altı minörü $1$, sonra işaret farkıyla $v$ ve $w$'nin dört kısmi türevi ve $\det Du$'dur. @eq:arco-minors gereğince şu elde edilir:
$$ \mathcal{H}^2(\text{grafik}) = \int_U \sqrt{1 + |Dv|^2 + |Dw|^2 + (\det Du)^2} \, dx . $$
Dönüşüm birebirdir ve @thm:arco-area, açık bir küme üzerinde $C^1$ sınıfından bir dönüşüme izin verir.

$u(z) = z^2$ için türev, $2|z|$ çarpanıyla bir uzatmayla birlikte bir dönmedir. Dolayısıyla $|Dv| = |Dw| = 2|z|$ ve $\det Du = 4|z|^2$ olur. Kök $\sqrt{1 + 8|z|^2 + 16|z|^4} = 1 + 4|z|^2$'dir. Alan $\pi + 2\pi = 3\pi$ olur. Bu durumda alan, tanım kümesinin alanı ile görüntünün katlılıkla alınan alanının toplamıdır.
:::

::: solution exr:arco-quartic
*Sınır.* $q = \sqrt{t}$ ve $x^2 - 1 = q \cos s$, $y = q \sin s$ olsun. O zaman şu elde edilir:
$$ |Du|^2 = 16 x^2 (x^2 - 1)^2 + 4y^2 = 16 (1 + q \cos s) \, q^2 \cos^2 s + 4 q^2 \sin^2 s \le 16 (1 + q) \, q^2 . $$
$s = 0$ için eşitlik geçerlidir. Dolayısıyla $\delta = 8h \sqrt{t(1 + q)}$, $2h \max |Du|$'ya eşittir.

*Parametrizasyon.* $x > 0$ olan kısımda $x' = -\frac{q \sin s}{2x}$ ve $y' = q \cos s$ olur. Çizginin dört çeyreğinin uzunlukları eşittir ve toplam şudur:
$$ 4 \int_0^{s_1} \sqrt{ \frac{t \sin^2 s}{4(1 + q \cos s)} + t \cos^2 s } \; ds , $$
burada $t \le 1$ için $s_1 = \pi$, $t \ge 1$ için $\cos s_1 = -\frac1q$'dur. $t > 1$ için integral, $x = 0$ olan $s_1$ noktasında has değildir. $s = s_1 \sin v$ değişken değişimi tekilliği giderir.

*Sayılar.* $[-\frac72, \frac72]^2$ karesi üzerinde $h = \frac1{100}$ ve bu $\delta$ ile bölümün programı şunları verir (yuvarlanmış)

| $t$ | $\delta$ | ızgara | integral |
| --- | --- | --- | --- |
| $\frac14$ | $0.049$ | $4.875$ | $4.878$ |
| $1$ | $0.113$ | $10.101$ | $10.479$ |
| $2$ | $0.176$ | $10.952$ | $10.950$ |
| $4$ | $0.277$ | $13.353$ | $13.355$ |

$t = 1$ düzeyi çok daha kötüdür. Çizgi, iki ilmeğinin birleştiği $0$ kritik noktasından geçer. Bu düzeyin altında çizginin iki parçası, üstünde bir parçası vardır. Uzunluk $t = 1$'in her iki yanında, yaklaşık olarak $\sqrt{|t - 1|}$'in bir katı kadar daha küçüktür: $t = 0.99$'da $0.177$, $t = 1.01$'de $0.244$ kadar daha küçüktür. Dolayısıyla @eq:arco-strip formülünde $t - \delta$ ile $t + \delta$ arasındaki düzeyler üzerinden ortalama, yaklaşık olarak $\sqrt{\delta}$'nın bir katı kadar fazla küçüktür. Aynı $\delta$ ile daha ince bir ızgara işe yaramaz.
:::

::: solution exr:arco-eilenberg-ball
Fubini teoremi gereğince sol taraf $\omega_n$'dir. Sağda $\operatorname{Lip}(f) = 1$ ve $\mathcal{H}^n(A) = \omega_n$ olur, dolayısıyla sağ taraf $\omega_{n-k} \omega_k$'dir. Oran şudur:
$$ \frac{\omega_n}{\omega_{n-k} \, \omega_k} = \frac{\pi}{4} \ \text{ şunun için: } (2, 1) , \qquad \frac{4\pi/3}{\pi \cdot 2} = \frac23 \ \text{ şunun için: } (3, 1) . $$
$\mathbb{R}^n$'nin birim yuvarı, $\mathbb{R}^k$ ve $\mathbb{R}^{n-k}$'nin birim yuvarlarının çarpımının içindedir. Bu çarpımın ölçüsü $\omega_k \omega_{n-k}$'dir. $(\frac{4}{5} e_1, \frac{4}{5} e_1)$ noktası çarpımın bir iç noktasıdır ve kapalı yuvarın dışındadır. Dolayısıyla farkın ölçüsü pozitiftir ve oran $1$'den küçüktür.

$0 < |A| < \infty$ olan herhangi bir ölçülebilir $A$ için sol taraf Fubini teoremi gereğince $|A|$, sağ taraf ise $\frac{\omega_{n-k} \omega_k}{\omega_n} |A|$'dır. Dolayısıyla oran aynıdır.
:::

::: solution exr:arco-tube-boundary
*Kısım 1.* @prop:arco-tubes gereğince hemen her $r$ için $V'(r) = \mathcal{H}^{n-1}(\{d = r\})$ olur. $\{d \le r\}$'nin sınırı $\{d = r\}$'nin içindedir, çünkü $\{d < r\}$ açıktır. $d(x) = r > 0$ olsun ve $d$, $x$'te türevlenebilir olsun. Gradyan bir $e$ birim vektörüdür, dolayısıyla küçük $\tau > 0$ için $d(x + \tau e) = r + \tau + o(\tau) > r$ olur. Bu yüzden $x$, $\{d \le r\}$'nin bir sınır noktasıdır. $F$'nin dışında $d$'nin türevlenebilir olmadığı noktalar, ölçüsü $0$ olan bir $Z$ kümesi oluşturur. @lem:arco-slices gereğince hemen her $r$ için $\mathcal{H}^{n-1}(Z \cap \{d = r\}) = 0$ olur. Bu $r$'ler için iki kümenin ölçüsü aynıdır.

*Kısım 2.* $F = \{p_1, \dots, p_q\}$ ve $\lambda > 1$ olsun. $x \in \{d = \lambda r\}$ olsun, $p_i$, $x$'e en yakın bir nokta olsun ve $x' = p_i + \frac1\lambda (x - p_i)$ koyalım. O zaman $|x' - p_i| = r$ olur. Herhangi bir $j$ için şu geçerlidir:
$$ |x' - p_j| \ge |x - p_j| - |x - x'| \ge \lambda r - (\lambda - 1) r = r . $$
Dolayısıyla $d(x') = r$ olur ve $p_i$, $x'$ noktasına en yakın biricik noktadır. $j \ne i$ için eşitlik, $|x - p_j| = \lambda r$ olmasını ve $x'$ noktasının $x$'ten $p_j$'ye giden doğru parçası üzerinde bulunmasını gerektirir. O zaman $p_j$ ve $p_i$, $x$'ten çıkan aynı ışın üzerinde aynı uzaklıktadır ve $p_j = p_i$ olur.

$D_i$, $\{d = r\}$'nin en yakın biricik noktası $p_i$ olan noktalarının kümesi olsun. Bu kümeler ayrık Borel kümeleridir ve $h_i(y) = p_i + \lambda(y - p_i)$ ölçeklemeleri bunların birleşimini $\{d = \lambda r\}$'yi içeren bir küme üzerine gönderir. Dolayısıyla şu elde edilir:
$$ P(\lambda r) \le \sum_i \mathcal{H}^{n-1}(h_i(D_i)) = \lambda^{n-1} \sum_i \mathcal{H}^{n-1}(D_i) \le \lambda^{n-1} P(r) . $$
$(\lambda r)^{n-1}$ ile bölün. $P(r)$ değeri sonludur, çünkü $\{d = r\}$ sonlu sayıda kürenin içindedir.
:::

::: solution exr:arco-superlevel
$\{a < u \le b\}$'nin $Du$'nun var olduğu ve $0$ olmadığı noktalarında $g = \frac{1}{|Du|}$, başka yerlerde $g = 0$ olsun. Bu, $\ge 0$ olan ölçülebilir bir fonksiyondur. Varsayım gereğince $\{a < u \le b\}$'nin hemen her noktasında $g \, |Du| = 1$ olur. Dolayısıyla @cor:arco-coarea-change şunu verir:
$$ V(a) - V(b) = |\{a < u \le b\}| = \int_{\mathbb{R}^n} g \, |Du| \, dx = \int_a^b \Big( \int_{\{u = t\}} g \, d\mathcal{H}^{n-1} \Big) dt . $$
Sol taraf sonludur. Dolayısıyla içteki integral $t \in [a, b]$'nin integrallenebilir bir fonksiyonudur ve $V$, $[a, b]$ üzerinde mutlak süreklidir. $V'$ için formül @thm:ldiff-ftc teoreminden çıkar. @prop:arco-level-sets önermesinin 3 numaralı maddesi gereğince $Du$'nun $0$ olduğu ya da var olmadığı noktaların ölçüsü hemen her düzey kümesi üzerinde $0$'dır, dolayısıyla orada hemen her yerde $g = \frac{1}{|Du|}$ olur.

*Örnek.* $0 < t < 1$ için $\{u > t\}$ kümesi, yarıçapı $\sqrt{1 - t}$ olan yuvardır ve $V(t) = \frac{4\pi}{3} (1 - t)^{3/2}$ olur. Dolayısıyla $-V'(t) = 2\pi \sqrt{1 - t}$'dir. Düzey kümesi, alanı $4\pi (1 - t)$ olan bir küredir ve üzerinde $|Du| = 2|x| = 2\sqrt{1 - t}$ olur. Oran aynıdır. $t \ge 1$ için her iki taraf da $0$'dır.

*Düz bir parça.* En az bir $t > 0$ için $|\{u = t\}| = m > 0$ ise $V$'nin $t$'deki soldan limiti $|\{u \ge t\}| = V(t) + m$'dir. Dolayısıyla $V$, $m$ kadar aşağı sıçrar ve mutlak sürekli değildir. @exr:lipf-level gereğince böyle bir düzey kümesi üzerinde hemen her yerde $Du = 0$ olur.
:::

::: solution exr:arco-lean
Birinci önerme Mathlib'in bir teoremidir. İkinci önerme için $g = 1$ alın. O zaman $|\det f'(x)|$'in $S$ üzerindeki integrali $0$'dır, dolayısıyla determinant $S$'nin hemen her noktasında $0$'dır. $\mathbb{R}^n$'nin kendi içine birebir bir doğrusal dönüşümünün determinantı $0$'dan farklıdır. Dolayısıyla hemen hemen hiçbir nokta $S$'de değildir. İspat, ötelemeler altında değişmez olan bir ölçüyle donatılmış sonlu boyutlu her gerçek normlu uzayda işler.

```lean
import Mathlib.MeasureTheory.Function.Jacobian

open MeasureTheory Set

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [FiniteDimensional ℝ E] [MeasurableSpace E] [BorelSpace E]
  (μ : Measure E) [μ.IsAddHaarMeasure] {S : Set E} {f : E → E}
  {f' : E → E →L[ℝ] E}

theorem area_injective (hS : MeasurableSet S)
    (hf' : ∀ x ∈ S, HasFDerivWithinAt f (f' x) S x)
    (hf : InjOn f S) (g : E → ENNReal) :
    ∫⁻ y in f '' S, g y ∂μ =
      ∫⁻ x in S, ENNReal.ofReal |(f' x).det| * g (f x) ∂μ :=
  lintegral_image_eq_lintegral_abs_det_fderiv_mul μ hS hf' hf g

theorem null_of_null_image (hS : MeasurableSet S)
    (hf' : ∀ x ∈ S, HasFDerivWithinAt f (f' x) S x)
    (hf : InjOn f S) (hinj : ∀ x ∈ S, Function.Injective (f' x))
    (h0 : μ (f '' S) = 0) : μ S = 0 := by
  have h1 := lintegral_abs_det_fderiv_eq_addHaar_image μ hS hf' hf
  rw [h0, lintegral_eq_zero_iff'
    (aemeasurable_ofReal_abs_det_fderivWithin μ hS hf')] at h1
  have h2 := (ae_restrict_iff' hS).1 h1
  have h3 : ∀ᵐ x ∂μ, x ∉ S := by
    filter_upwards [h2] with x hx hxS
    have h4 : (f' x).det = 0 := by
      simpa [ENNReal.ofReal_eq_zero] using hx hxS
    have h5 := (LinearMap.bot_lt_ker_of_det_eq_zero h4).ne'
    exact h5 (LinearMap.ker_eq_bot.2 (hinj x hxS))
  simpa [ae_iff] using h3
```
:::

::: solution exr:arco-weyl
$T_\rho = \{ x : d(x, M) \le \rho \}$ olsun. $M \times (-\varepsilon, \varepsilon)$ üzerinde $\Phi(p, \tau) = p + \tau N(p)$ olsun. $p$'deki normal uzay $\mathbb{R} N(p)$'dir, dolayısıyla @thm:vbd-tubular gereğince $\Phi$, $\{ d(\cdot, M) < \varepsilon \}$ kümesi üzerine bir difeomorfizmadır.

*Görüntü.* $0 < r < \varepsilon$ için $\Phi(M \times [-r, r]) = T_r$ olur. $\Phi(p, \tau)$ noktasının $M$'ye uzaklığı en çok $|\tau|$'dur. Tersine, $d(x, M) \le r$ olsun ve $p \in M$ en yakın bir nokta olsun. $M$ üzerindeki $|x - \cdot|^2$ fonksiyonunun $p$'de bir minimumu vardır, dolayısıyla $x - p$, $T_pM$'ye ortogonaldir. Dolayısıyla $x = \Phi(p, \tau)$ ve $|\tau| = |x - p| \le r$ olur.

*Jacobi determinantı.* $|N|^2 = 1$ olduğundan $S_p = dN_p$ türevi $T_pM$'yi kendi içine gönderir. $\psi$, açık bir $W \subset \mathbb{R}^2$ kümesi üzerinde tanımlı, bir haritanın tersi olsun ve $F(w, \tau) = \Phi(\psi(w), \tau)$ olsun. $p = \psi(w)$ ile $DF$'nin sütunları şunlardır:
$$ (I + \tau S_p) \, \partial_1 \psi , \qquad (I + \tau S_p) \, \partial_2 \psi , \qquad N(p) . $$
İlk ikisi $M$'ye $p$'de teğettir, üçüncüsü ise onlara ortogonal bir birim vektördür. Dolayısıyla $JF = |\det(I + \tau S_p)| \, J\psi$ olur. Bir düzlemin $S_p$ doğrusal dönüşümü için şu geçerlidir:
$$ \det(I + \tau S_p) = 1 + \tau \operatorname{tr} S_p + \tau^2 K(p) . $$
$|\tau| < \varepsilon$ için bu $0$ değildir, çünkü $\Phi$ bir difeomorfizmadır. $\tau = 0$ için $1$'dir ve $\tau$'ya göre süreklidir, dolayısıyla pozitiftir.

*Hacim.* $M$'yi, her biri bir haritanın tanım kümesinde bulunan sonlu sayıda ayrık $M_i$ Borel kümesine ayırın. $\Phi(M_i \times [-r, r])$ kümeleri ayrıktır ve birleşimleri $T_r$'dir. $F$ için @thm:arco-area ve $\psi$ için @eq:arco-change-injective gereğince şu elde edilir:
$$ |T_r| = \int_M \int_{-r}^{r} \big( 1 + \tau \operatorname{tr} S_p + \tau^2 K(p) \big) \, d\tau \, d\mathcal{H}^2(p) = \int_M \Big( 2r + \frac{2r^3}{3} K \Big) d\mathcal{H}^2 . $$
Bütün fonksiyonlar süreklidir ve $M$ kompakt olduğundan $\mathcal{H}^2(M) < \infty$ olur. Bu, @eq:arco-weyl formülüdür.

*Küre.* $a$ yarıçapı için $N(p) = \frac pa$ olsun. O zaman $S_p = \frac1a I$ ve $K = \frac{1}{a^2}$ olur, dolayısıyla $\int K = 4\pi$'dir. Formül $8\pi a^2 r + \frac{8\pi r^3}{3}$ verir. $r < a$ için tüp, hacmi $\frac{4\pi}{3} \big( (a + r)^3 - (a - r)^3 \big) = \frac{4\pi}{3} (6a^2 r + 2r^3)$ olan bir kabuktur; bu aynı sayıdır.

*Simit.* $r < a$ ve $a + r < R$ için tüp, yarı düzlemdeki yarıçapları $a - r$ ve $a + r$ olan bir halkadan elde edilir. @exr:arco-pappus gereğince hacmi $2\pi R \cdot 4\pi a r = 8\pi^2 a R r$'dir. Bu, $4\pi^2 aR$ alanının $2r$ katıdır ve $r^3$ terimi yoktur. Dolayısıyla simit için $\int K = 0$ olur.
:::
