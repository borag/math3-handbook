---
title: "Çözümler"
source: content/G8-riemannian-geometry/07-second-variation/solutions.md
source_hash: "363a1194"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:svar-opening
1. $L = 2$ için $\frac12 (\frac{\pi^2}{4} - 1) = 0.7337$, $L = 2\pi$ için $\frac{\pi}{2} (\frac14 - 1) = -1.1781$'dir.
2. Aynı hesap $\frac{\varepsilon^2 L}{4} \big( \frac{4\pi^2}{L^2} - 1 \big)$ verir. İtme, $L > 2\pi$ için yayı kısaltır.
3. Uzunluk $\int_0^L \sqrt{1 + u'^2} \, dt = L + \frac{\varepsilon^2 \pi^2}{4L} + O(\varepsilon^4)$'tür. Negatif terim yoktur.
:::

::: answer chk:svar-second
1. Burada $R = 0$ ve $I(V, V) = \int_0^L \frac{\pi^2}{L^2} \cos^2 \frac{\pi t}{L} \, dt = \frac{\pi^2}{2L}$'dir ve $\ell = 1$'dir.
2. $V^\perp = 0$'dır, dolayısıyla uzunluğun ikinci varyasyonu $0$'dır. Enerji için $I(V, V) = \ell^2 \int_a^b \varphi'^2 \, dt$'dir; burada $\ell$ hızdır.
3. $A$ çemberi tamamen jeodeziktir ve $V$, $b$ ucunda $0$'dır. Dolayısıyla uç terimleri $0$'dır ve ikinci varyasyon $\int_0^b \big( \frac{\pi^2}{4b^2} \sin^2 \frac{\pi t}{2b} - \cos^2 \frac{\pi t}{2b} \big) dt = \frac{b}{2} \big( \frac{\pi^2}{4b^2} - 1 \big)$'dir. $b > \frac{\pi}{2}$ için, yani $A$'nın kutbunun arkasında negatiftir.
:::

::: answer chk:svar-jacobi
1. $w = tE$ ve $J = tE$'dir. Dolayısıyla $I(V, V) = \int_0^1 4t^2 \, dt = \frac43$ ve $I(J, J) = 1$'dir.
2. Hayır. İlk eşlenik nokta $\frac{\pi}{2} = 1.5708 < 1.6$ uzunluğundadır (@ex:jac-cpn), dolayısıyla @thm:svar-jacobi uygulanır.
3. Evet, silindirde olduğu gibi. Hayır: eşlenik nokta yoktur (@prop:jac-nonpositive), dolayısıyla @prop:svar-near gereğince yakındaki eğriler arasında en kısadır.
:::

::: answer chk:svar-index
1. $\mathbb{R}^n$'de $0$'dır. $S^2 \times \mathbb{R}$'de eşlenik noktalar $\pi$, $2\pi$ ve $3\pi < 10$'dadır. Her birinin katlılığı $1$'dir, çünkü $\mathbb{R}$ yönü sıfırı olmayan $tE$ alanlarını verir. Dolayısıyla indeks $3$'tür.
2. İçerideki biricik eşlenik nokta $\pi$'dedir, dolayısıyla indeks $3$'tür. Uç, $3$ katlılığıyla eşleniktir; bu, sıfır uzayının boyutudur.
3. $t_*$'ın solundaki adımda, $t_* = b$ ile: $t_*$'daki indeks, ondan kısa süre öncekiyle aynıdır. $t_*$'daki sıfır uzayı yalnızca $t > t_*$ için sayılır.
:::

::: answer chk:svar-cut
1. Her $\xi$ için $c(\xi) = \infty$ ve $\operatorname{Cut}(p) = \emptyset$'dir, çünkü bütün jeodezikler en kısadır.
2. $0$'dan $(\frac12, 0)$'a ve $(-\frac12, 0)$'a giden doğru parçaları. Birlikte $x_2 = 0$ çemberini, uzunluğu $1$ olan bir kapalı jeodeziği oluştururlar.
3. $p$'nin her kesim noktası, her en kısa jeodezik boyunca $p$'ye eşleniktir, dolayısıyla varsayım sağlanmaz. Ayrıca ikiden çok en kısa jeodezik vardır.
:::

::: answer chk:svar-bonnet-myers
1. $3k = 12$'den $k = 4$ ve $\operatorname{diam} M \le \frac{\pi}{2}$ elde ederiz.
2. $n = 1$ için $\operatorname{Ric} = 0$'dır, dolayısıyla @eq:svar-ric-bound her $k$ için geçerlidir. Ama $\mathbb{R}$ tamdır ve kompakt değildir.
3. @eq:svar-ric-bound koşulunu sağlayan bir $k > 0$ yoktur, çünkü $\mathbb{R}$ yönündeki $v$ için $\operatorname{Ric}(v, v) = 0$'dır.
:::

::: answer chk:svar-sharp
1. Burada $\operatorname{Ric} = \frac14 g$ ve $n = 4$'tür, dolayısıyla $k = \frac{1}{12}$'dir. Sınır $\pi \sqrt{12} = 10.883$, çap $2\pi \sqrt2 = 8.886$'dır.
2. Birim vektörler üzerinde $\operatorname{Ric}$'in en küçük değeri, $S^2$ çarpanı üzerinde, $1$'dir. $n = 5$ olduğundan olabilecek en büyük $k$, $\frac14$'tür.
3. Grup değişmelidir, dolayısıyla merkezi simidin tamamıdır ve bu sonsuzdur.
:::

::: answer chk:svar-synge
1. $K = 0$'dır, dolayısıyla $I(E, E) = 0$'dır. Paralel ilmeklerin hepsinin uzunluğu aynıdır.
2. $S^n$ üzerinde birim dönüşümdür: $\mathbb{R}^{n+1}$'in, çemberin düzlemine ortogonal olan sabit vektörleri paralel alanlardır. $\mathbb{R}P^n$'nin en kısa kapalı jeodeziği $x$'ten $-x$'e giden bir yarım çembere yükselir. $-x$'teki $e$ vektörünün ve $x$'teki $-e$ vektörünün görüntüsü aynıdır. Dolayısıyla $Q = -1$'dir.
3. Yüzeyler kompakt ve gömülü, $M$ de bağlantılı ise @thm:svar-frankel gereğince hayır: $2 + 2 \ge 4$.
:::

::: answer chk:svar-computing
1. Alan $0$'dan $1$'e doğrusal olarak yükselir ve $0$'a geri iner. Dolayısıyla $\int |V'|^2 \, dt = \frac{4}{L}$ ve $\int |V|^2 \, dt = \frac{L}{3}$'tür. Demek ki $L > 2\sqrt3 = 3.4641$ için $I(V, V) = \frac{4}{L} - \frac{L}{3} < 0$'dır. Gerçek sınır $\pi$'dir.
2. $p$'den çıkan bütün jeodezikler $\pi$ uzunluğundan sonra $-p$'de buluşur. Dolayısıyla bütün $\beta$'lar için $F(\alpha, \pi) = F(\beta, \pi)$'dir. Çözüm yalıtılmış değildir ve orada $\beta$ yönündeki türev $0$'dır. Newton yönteminin denklemlerinin biricik bir çözümü yoktur.
3. Başlangıç, daha kısa jeodezikten uzaktır. Newton yöntemi başarısız olabilir ya da daha kısa olmayan başka bir jeodezik bulabilir. O zaman program daha kısa bir jeodezik görmez ve $c$ fazla büyük çıkar.
:::

## Alıştırmalar

::: solution exr:svar-length-four
@eq:svar-sphere-length gereğince değişim $\big( \frac{\pi^2}{16} - 1 \big) \varepsilon^2 = -0.383150 \cdot 0.01 = -0.003832$'dir. Kesin değişim $3.996175 - 4 = -0.003825$'tir. $7 \cdot 10^{-6}$ farkının mertebesi, küçük bir sabitle çarpılmış olarak, $\varepsilon^4 = 10^{-4}$'ünkidir.
:::

::: solution exr:svar-sphere-radius
Bütün kesit eğrilikleri $\frac{1}{r^2}$'dir, dolayısıyla $\operatorname{Ric}(v, v) = \frac{n-1}{r^2} |v|^2$ ve $k = \frac{1}{r^2}$'dir. Sınır $\pi r$'dir. Bu, karşılıklı iki noktanın uzaklığıdır, dolayısıyla çapa eşittir.
:::

::: solution exr:svar-index-seven
Burada $n - 1 = 3$'tür. $2\pi < 7 < 3\pi$ olduğundan içerideki eşlenik noktalar $\pi$'de ve $2\pi$'dedir. Dolayısıyla indeks $6$'dır. En az $10$ olan bir indeks, içeride dört eşlenik nokta gerektirir, dolayısıyla $L > 4\pi = 12.566$'dır. O zaman indeks en az $12$'dir. $3\pi < L \le 4\pi$ için $9$'dur.
:::

::: solution exr:svar-which
$\pi_1(S^1 \times S^3) \cong \mathbb{Z}$ ve $\pi_1(T^3) \cong \mathbb{Z}^3$ grupları sonsuzdur. Demek ki @cor:svar-betti gereğince bu iki kompakt manifoldun böyle bir metriği yoktur. $S^2 \times S^2$ üzerindeki yuvarlak metriklerin çarpımı için $\operatorname{Ric} = g$'dir (@ex:rcur-einstein-product).
:::

::: solution exr:svar-surface
1. $V$ alanı $\gamma'$'ye ortogonaldir, $\ell = 1$'dir ve uçlar sabittir. $V' = f'E$'dir ve $E, \gamma'$ teğet düzlemin bir ortonormal tabanı olduğundan $\langle R_\gamma V, V \rangle = f^2 K$'dir. Dolayısıyla @eq:svar-length iddiayı verir.
2. Ekvator boyunca $J(0) = 0$ olan Jacobi alanları $\sin\frac{t}{c} \, E$'nin katlarıdır (@ex:jac-spheroid). İlk eşlenik nokta $c\pi$ uzunluğundadır. Demek ki bir yay, $c\pi$'den küçük bir uzunluk için yakındaki eğriler arasında en kısadır (@prop:svar-near), $c\pi$'den büyük bir uzunluk için ise değildir (@thm:svar-jacobi).

    $c < 1$ için yarım ekvatorun uzunluğu $\pi > c\pi$'dir, dolayısıyla en kısa değildir. $c \ge 1$ için en kısadır. Gerçekten, sferoitten küreye $(x, y, z) \mapsto (x, y, \frac{z}{c})$ dönüşümü hiçbir eğriyi uzatmaz. Dolayısıyla ekvatorun karşılıklı iki noktasının uzaklığı en az, küre üzerindeki $\pi$ uzaklıklarıdır. Demek ki cevap $c < 1$'dir.
:::

::: solution exr:svar-cut-examples
*Silindir.* Uzunluğu $2\pi$ olan çemberler ve $p = (0, 0)$ alın; $\theta$ açı, $h$ yükseklik olsun. $p$'den $|\theta| \le \pi$ olan $(\theta, h)$'ye uzaklık $\sqrt{\theta^2 + h^2}$'dir. $t(\cos\beta, \sin\beta)$ jeodeziği tam olarak $t|\cos\beta| \le \pi$ olduğu sürece en kısadır. Demek ki $\operatorname{Cut}(p)$, $p$'nin karşısındaki $\theta = \pi$ doğrusudur ve iki düşey yönde $c = \infty$'dur. Geri kalan, $\mathbb{R}^2$'ye difeomorf olan $(-\pi, \pi) \times \mathbb{R}$ şerididir.

*Projektif düzlem.* Jeodezikler büyük çemberlerin görüntüleridir. Küre üzerinde $x$'ten $t \le \pi$ açısındaki bir nokta için görüntülerin uzaklığı $\min(t, \pi - t)$'dir. Demek ki her yönde $c = \frac{\pi}{2}$'dir. Kesim noktaları kümesi, $x$'e ortogonal olan büyük çemberin görüntüsüdür; bu bir projektif doğrudur. Geri kalan, açık bir yarım kürenin görüntüsüdür; bu açık bir disktir.
:::

::: solution exr:svar-cut-symmetric
$\ell = c(\xi)$, $\gamma = \gamma_\xi$ ve $q = \gamma(\ell)$ olsun ve $\sigma(t) = \gamma(\ell - t)$, $q$'dan çıkan ters çevrilmiş jeodezik olsun. $\gamma$ jeodeziği $p$'den $q$'ya en kısadır, dolayısıyla $\sigma$, $q$'dan $p$'ye en kısadır. Dolayısıyla kesim uzaklığı en az $\ell$'dir. @thm:svar-cut-characterization teoreminin 1\. maddesi gereğince iki durum vardır.

- $q$, $\gamma$ boyunca $p$'ye eşleniktir. O zaman $p$, $\sigma$ boyunca $q$'ya eşleniktir (@exr:jac-conjugate-symmetric).
- $p$'den $q$'ya ikinci bir en kısa jeodezik vardır. Ters çevrildiğinde, $q$'dan $p$'ye uzunluğu $\ell$ olan ve $\sigma$'dan farklı bir jeodeziktir.

İki durumda da teoremin $q$'da uygulanan 2\. maddesi, $\sigma$ boyunca kesim uzaklığının en çok $\ell$ olduğunu gösterir. Demek ki $\ell$'dir ve $p = \sigma(\ell)$ kesim noktasıdır.
:::

::: solution exr:svar-quotients
$M = S^n/\Gamma$, $\pi \colon S^n \to M$'yi bir yerel izometri yapan metrikle verilsin. Bu metrik için $K = 1$'dir, dolayısıyla $\operatorname{diam} M \le \pi$'dir. $M$ kompakt olduğundan $d(\pi(x), \pi(y)) = \operatorname{diam} M$ olan $x, y \in S^n$ vardır. Her $\tau \in \Gamma$ için, $x$'ten $\tau y$'ye bir en kısa eğrinin izdüşümünün uzunluğu aynıdır. Dolayısıyla $d(x, \tau y) \ge \operatorname{diam} M$'dir.

$\operatorname{diam} M = \pi$ olduğunu varsayalım. O zaman $d(x, \tau y) = \pi$'dir, dolayısıyla her $\tau \in \Gamma$ için $\tau y = -x$'tir. $\tau = 1$ için bu, $y = -x$'tir. Demek ki bütün $\tau$'lar için $\tau y = y$'dir ve $\Gamma$'nın yalnız bir elemanı vardır. Bu bir çelişkidir. Dolayısıyla $\operatorname{diam} M < \pi$'dir.
:::

::: solution exr:svar-two-closed
$\alpha$ ve $\beta$ kapalı jeodezikler olsun ve görüntülerinin ayrık olduğunu varsayalım. Görüntüler kompakttır, dolayısıyla uzaklığı en küçük $\ell > 0$ olan bir $p = \alpha(u)$, $q = \beta(v)$ çifti vardır. $\gamma \colon [0, \ell] \to M$, $p$'den $q$'ya birim hızlı bir en kısa jeodezik olsun (@thm:hori-hopf-rinow).

$A$, $\alpha$'nın $u$ çevresindeki kısa bir parçasının görüntüsü, $B$ ise $\beta$'nın $v$ çevresindeki kısa bir parçasının görüntüsü olsun. Bunlar gömülü eğrilerdir ve tamamen jeodeziktir. $A$'dan $B$'ye hiçbir eğri $\ell$'den kısa değildir. Dolayısıyla $\gamma$ ikisine de ortogonaldir (@cor:rgeo-perpendicular). $E$, $\gamma$ boyunca $E \perp \gamma'$ olan bir paralel birim alan olsun. Boyut $2$'dir, dolayısıyla $E(0)$, $A$'ya, $E(\ell)$ ise $B$'ye teğettir. Demek ki küçük $s$ için $c_s(t) = \exp(sE(t))$ eğrileri $A$'dan $B$'ye gider. @thm:svar-frankel teoreminin ispatındaki gibi, uzunluğun birinci varyasyonu $0$, ikincisi $-\int_0^\ell K \, dt < 0$'dır. Dolayısıyla küçük $s \ne 0$ için $c_s$, $\ell$'den kısadır. Bu bir çelişkidir.
:::

::: solution exr:svar-ricci-decay
$M$'nin kompakt olmadığını varsayalım. @prop:hori-ray gereğince $p$'den çıkan bir $\gamma$ ışını, yani $d(\gamma(s), \gamma(t)) = |s - t|$ olan birim hızlı bir jeodezik vardır. Dolayısıyla $\gamma(t)$ noktasının $p$'ye uzaklığı $t$'dir.

$\alpha^2 + \frac14 < c$ olan bir $\alpha > 0$ seçin. $a = r_0$, $b = a e^{\pi/\alpha}$ ve $f(t) = \sqrt{t} \sin(\alpha \log\frac{t}{a})$ olsun. O zaman $f(a) = f(b) = 0$'dır. $f$ fonksiyonu, $\mu = \frac12 + i\alpha$ ile $\sqrt{t/a} \, e^{i\alpha \log(t/a)} = (t/a)^\mu$'nün $\sqrt{a}$ katının sanal kısmıdır ve $\mu(\mu - 1) = -(\alpha^2 + \frac14)$'tür. Dolayısıyla
$$ f'' = -\Big( \alpha^2 + \frac14 \Big) \frac{f}{t^2} . $$
$E_2, \dots, E_n$, $\gamma$ boyunca $\gamma'(t)^\perp$'nin bir ortonormal tabanını oluşturan paralel alanlar olsun. $[a, b]$ üzerinde kısmi integrasyon şunu verir:
$$ \sum_{i=2}^{n} I(fE_i, fE_i) = \int_a^b \big( (n-1) f'^2 - \operatorname{Ric}(\gamma', \gamma') f^2 \big) dt \le (n-1) \int_a^b \Big( \alpha^2 + \frac14 - c \Big) \frac{f^2}{t^2} \, dt < 0 . $$
Demek ki bir $I(fE_i, fE_i)$ negatiftir. @cor:svar-minimum gereğince $\gamma$, $\gamma(a)$'dan $\gamma(b)$'ye en kısa değildir. Bu, $\gamma$'nın bir ışın olmasıyla çelişir.

*$\frac14$ sayısı yetmez.* @ex:svar-paraboloid içindeki paraboloit kompakt değildir ve $n = 2$'dir, dolayısıyla $\operatorname{Ric} = Kg$'dir. En alçak $p$ noktasının, eksene uzaklığı $r$ olan noktalara uzaklığı $s$'dir. $s^2 K \ge \frac14$ ancak ve ancak $2s \ge 1 + r^2$ ise sağlanır; bu da şu demektir:
$$ \operatorname{arsinh} r \ge 1 + r^2 - r\sqrt{1 + r^2} . $$
Sağ taraf $\sqrt{1 + r^2} \, (\sqrt{1 + r^2} - r) = \frac{\sqrt{1 + r^2}}{\sqrt{1 + r^2} + r} \le 1$'dir. Demek ki alıştırmanın koşulu, $r \ge \sinh 1$ olan bütün noktalarda $c = \frac14$ ile sağlanır.
:::

::: solution exr:svar-weinstein
$\varphi$'nin sabit noktası olmadığını varsayalım. $x \mapsto d(x, \varphi(x))$ fonksiyonu kompakt $M$ üzerinde süreklidir. Dolayısıyla bir $p$ noktasında aldığı en küçük bir $\ell > 0$ değeri vardır. $\gamma \colon [0, \ell] \to M$, $p$'den $\varphi(p)$'ye birim hızlı bir en kısa jeodezik olsun.

*Hız vektörü.* $d\varphi_p \gamma'(0) = \gamma'(\ell)$ olduğunu gösteriyoruz. $0 < t < \ell$ ile $x = \gamma(t)$ olsun. $\gamma$ boyunca $x$'ten $\varphi(p)$'ye, sonra $\varphi \circ \gamma$ boyunca $\varphi(x)$'e gidin. Bu yolun uzunluğu $(\ell - t) + t = \ell$'dir. $d(x, \varphi(x)) \ge \ell$ olduğundan bu bir en kısa eğridir. Dolayısıyla $\varphi(p)$'de köşesi yoktur (@cor:rgeo-shortest-is-geodesic). İddia budur.

*Bir paralel alan.* $P \colon T_pM \to T_{\varphi(p)}M$, $\gamma$ boyunca paralel taşıma olsun. $A = P^{-1} \circ d\varphi_p$ dönüşümü $T_pM$'nin bir ortogonal dönüşümüdür. $P$ de $d\varphi_p$ de yönü korur, dolayısıyla $\det A = 1$'dir. İlk adım gereğince $A\gamma'(0) = \gamma'(0)$'dır. Dolayısıyla $A$, $\gamma'(0)^\perp$'yi $1$ determinantıyla kendisine götürür. Bu uzayın boyutu, tek sayı olan $n - 1$'dir. $1$ onun üzerinde bir özdeğer olmasaydı determinant, @thm:svar-synge teoreminin ispatındaki gibi, $(-1)^{n-1} = -1$ olurdu. Demek ki $Ae = e$ olan bir $e \perp \gamma'(0)$ birim vektörü vardır. $E(0) = e$ olan $E$ paralel alanı için $E(\ell) = Pe = d\varphi_p e$'dir.

*Daha kısa eğriler.* $c_s(t) = \exp(sE(t))$ ve $x_s = \exp_p(se)$ olsun. O zaman $c_s$, $x_s$'den $\exp(s \, d\varphi_p e) = \varphi(x_s)$'ye gider. $E \perp \gamma'$ olduğundan uzunluğun birinci varyasyonu $0$'dır ve $Z = 0$'dır. @eq:svar-length gereğince ikinci varyasyon $-\int_0^\ell K(E, \gamma') \, dt < 0$'dır. Dolayısıyla küçük $s \ne 0$ için $d(x_s, \varphi(x_s)) < \ell$'dir. Bu bir çelişkidir.

*Synge teoremi.* $M$ kompakt, bağlantılı ve yönlendirilmiş, $K > 0$ ve $n$ çift sayı olsun. @prop:rmet-covering-metric içindeki metrikle $\tilde{M}$ evrensel örtüsü, @cor:svar-finite-group sonucunun ispatındaki gibi, kompakttır. Yönlendirmenin yükseltmesiyle yönlendirilmiştir ve $K > 0$'dır. Bir $\tau$ güverte dönüşümü $\tilde{M}$'nin bir izometrisidir. Yönü korur, çünkü izdüşüm yönü korur ve $\tau$ onu değiştirmez. Demek ki $\tau$'nun bir sabit noktası vardır ve dolayısıyla $\tau = 1$'dir. @thm:covr-deck-group gereğince $\pi_1(M)$ aşikârdır.
:::

::: solution exr:svar-minimal
$A$ ve $B$ hiperyüzeyler olsun ve $A \cap B = \emptyset$ olduğunu varsayalım. @thm:svar-frankel teoreminin ispatındaki gibi, $\ell = d(A, B) > 0$ ile $p \in A$'dan $q \in B$'ye birim hızlı bir $\gamma \colon [0, \ell] \to M$ en kısa jeodeziği vardır. $A$'ya ve $B$'ye ortogonaldir. Dolayısıyla $T_pA = \gamma'(0)^\perp$ ve $T_qB = \gamma'(\ell)^\perp$'dir. $E_2, \dots, E_n$, $\gamma$ boyunca $\gamma'(t)^\perp$'nin bir ortonormal tabanını oluşturan paralel alanlar olsun. O zaman bütün $E_i(0)$'lar $A$'ya, bütün $E_i(\ell)$'ler $B$'ye teğettir.

*Varyasyonlar.* $i$'yi sabit tutun. $A$'da $s = 0$'daki hız vektörü $E_i(0)$ olan bir eğri ve $B$'de hız vektörü $E_i(\ell)$ olan bir eğri seçin. Bunları küçük $s$ için $\exp_p(u(s))$ ve $\exp_q(w(s))$ olarak yazın. $P_t$, $\gamma$ boyunca $\gamma(t)$'ye paralel taşıma olsun ve şöyle olsun:
$$ f(s, t) = \exp_{\gamma(t)} \Big( sE_i(t) + \Big(1 - \frac{t}{\ell}\Big) P_t\big( u(s) - sE_i(0) \big) + \frac{t}{\ell} P_t\big( w(s) - sE_i(\ell) \big) \Big) . $$
$c_s = f(s, \cdot)$ eğrileri $A$'dan $B$'ye gider. $u(s) - sE_i(0)$ ve $w(s) - sE_i(\ell)$ vektörlerinin $s = 0$'daki türevi $0$'dır, dolayısıyla varyasyon alanı $E_i$'dir.

*Toplam.* $L(c_s) \ge \ell = L(c_0)$'dır. Dolayısıyla uzunluğun ikinci varyasyonu negatif değildir. @eq:svar-length ve @eq:svar-ends gereğince bu ikinci varyasyon şudur:
$$ -\int_0^\ell K(E_i, \gamma') \, dt + \langle \mathrm{II}_B(E_i, E_i), \gamma' \rangle(\ell) - \langle \mathrm{II}_A(E_i, E_i), \gamma' \rangle(0) \ge 0 . $$
$\mathrm{II}_B(E_i, E_i)$'nin $i$ üzerinden toplamı, $B$'nin $q$'daki ortalama eğrilik vektörüdür ve bu $0$'dır. $p$'de $A$ için de aynısı geçerlidir. Dolayısıyla $i$ üzerinden toplam $-\int_0^\ell \operatorname{Ric}(\gamma', \gamma') \, dt \ge 0$'dır. Bu, $\operatorname{Ric} > 0$ ile çelişir.
:::

::: solution exr:svar-cpn-index
@ex:jac-cpn gereğince, $J(0) = 0$ olan normal Jacobi alanlarının, değerleri her anda ortogonal olan bir tabanı vardır. Birinin uzunluğu $\frac12 |\sin 2t|$, ikisinin uzunluğu $|\sin t|$'dir. Demek ki bir bileşim bir $t > 0$ anında ancak ve ancak içindeki her alan sıfır oluyorsa sıfır olur.

- $t = \frac{\pi}{2}, \frac{3\pi}{2}, \frac{5\pi}{2}, \dots$ için yalnızca birinci alan sıfır olur. Katlılık $1$'dir.
- $t = \pi, 2\pi, \dots$ için üçü de sıfır olur. Katlılık $3$'tür.

@thm:svar-morse-index gereğince uzunluğu $L$ olan bir jeodeziğin indeksi şudur:
$$ \#\{j \ge 1 : j\tfrac{\pi}{2} < L\} + 2 \cdot \#\{j \ge 1 : j\pi < L\} . $$
$L = 2$ için içeride yalnızca $\frac{\pi}{2} = 1.571$ vardır ve indeks $1$'dir. $L = 4$ için $\frac{\pi}{2}$ ve $\pi = 3.142$ noktaları içeridedir, $\frac{3\pi}{2} = 4.712$ değildir. İndeks $1 + 3 = 4$'tür. Program aynı sayıları bulur.
:::

::: solution exr:svar-cut-topology
@thm:svar-cut-domain gereğince $c$ sonludur ve @lem:svar-cut-continuous gereğince süreklidir. $e$, $\exp_p$'nin $\bar\Omega_p$'ye kısıtlaması olsun.

1. $S_p \to M$, $\xi \mapsto \exp_p(c(\xi)\xi)$ dönüşümü süreklidir ve görüntüsü $\operatorname{Cut}(p)$'dir. $n \ge 2$ için $S_p$ küresi bağlantılıdır. Dolayısıyla $\operatorname{Cut}(p)$ bağlantılıdır.
2. $0 < t \le c(\xi)$ olan $x = \exp_p(t\xi) \ne p$ ve $0 \le s \le 1$ için şöyle olsun:
$$ H_s(x) = \exp_p\big( ((1 - s)t + s \, c(\xi)) \, \xi \big) . $$
Bu, $t\xi$'nin seçimine bağlı değildir: $x \notin \operatorname{Cut}(p)$ ise görüntüsü $x$ olan yalnız bir $t\xi \in \bar\Omega_p$ vardır. $x \in \operatorname{Cut}(p)$ ise $t = c(\xi)$ ve $H_s(x) = x$'tir. $H_0(x) = x$ ve $H_1(x) \in \operatorname{Cut}(p)$'dir. Ayrıca $H_s(x) \ne p$'dir, çünkü vektörün uzunluğu $(0, c(\xi)]$'dedir.

    *Süreklilik.* $1 \times e \colon [0, 1] \times \bar\Omega_p \to [0, 1] \times M$ dönüşümü, kompakt bir uzaydan bir Hausdorff uzayı üzerine süreklidir. Dolayısıyla kapalıdır. $[0, 1] \times (M \setminus \{p\})$'nin ters görüntüsü $[0, 1] \times (\bar\Omega_p \setminus \{0\})$'dır ve ona kısıtlama da kapalıdır. Demek ki $[0, 1] \times (M \setminus \{p\})$'den bir dönüşüm, $1 \times e$ ile bileşkesi sürekliyse süreklidir. $H$ için bu bileşke $(s, t\xi) \mapsto \exp_p(((1 - s)t + s \, c(\xi))\xi)$'dir ve bu süreklidir.
3. @thm:svar-cut-domain gereğince $\bar\Omega_p$, sınır küresi $\{c(\xi)\xi\}$ olmak üzere, kapalı yuvara homeomorftur. $e$ dönüşümü sınırı $\operatorname{Cut}(p)$'nin biricik noktasına götürür ve $\Omega_p$'den geri kalana birebir örten bir dönüşümdür. Dolayısıyla, sınırı tek bir noktaya yapıştırılmış yuvardan $M$ üzerine sürekli, birebir örten bir dönüşüm verir. Birinci uzay kompakttır ve $M$ Hausdorff'tur, dolayısıyla bu bir homeomorfizmadır. Sınırı tek bir noktaya yapıştırılmış yuvar $S^n$'ye homeomorftur.
:::

::: solution exr:svar-myers-ricci
1. $v$ bir birim vektör ve $v = e_1, \dots, e_n$ bir ortonormal taban olsun. O zaman $\operatorname{Ric}(v, v) = \sum_{i \ge 2} K(e_i, v) \ge (n - 1)k$'dir. Karşıtı yanlıştır: $S^2 \times S^2$ için $\operatorname{Ric} = g$'dir, dolayısıyla @eq:svar-ric-bound, $k = \frac13$ ile sağlanır. Ama her çarpandan bir vektör içeren bir düzlem için $K = 0$'dır.
2. $q \ne p$ için $p$'den $q$'ya bir $\gamma$ en kısa jeodeziği vardır. @thm:svar-bonnet-myers teoreminin ispatı, $\operatorname{Ric}$ için sınırı yalnızca $\gamma$ boyunca kullanır. Dolayısıyla $d(p, q) \le \frac{\pi}{\sqrt{k}}$'dir. Üçgen eşitsizliği gereğince iki noktanın uzaklığı en çok $\frac{2\pi}{\sqrt{k}}$'dir. Demek ki $M$ sınırlıdır ve @thm:hori-hopf-rinow gereğince kompakttır.
3. $M$'nin kompakt olmadığını varsayalım. @prop:hori-ray gereğince $p$'den çıkan bir $\gamma$ ışını vardır. Herhangi iki noktası arasında en kısadır. Dolayısıyla @thm:svar-jacobi gereğince $t > 0$ olan hiçbir $\gamma(t)$, $p$'ye eşlenik değildir. Demek ki @prop:jac-radial içindeki simetrik $U$ matrisi bütün $t > 0$ için vardır. $u = \operatorname{tr} U$ olsun. $R_\gamma$'nın izi $\operatorname{Ric}(\gamma', \gamma')$'dür ve özdeğerler için Cauchy ve Schwarz eşitsizliği gereğince $\operatorname{tr} U^2 \ge \frac{u^2}{n - 1}$'dir. Dolayısıyla @eq:jac-radial eşitliğinin izi şunu verir:
$$ u' \le -\frac{u^2}{n - 1} - \operatorname{Ric}(\gamma', \gamma') . $$
Varsayım gereğince, öyle bir $t_1 \ge 1$ vardır ki bütün $t \ge t_1$ için $\int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau \ge 1 + u(1)$'dir. $1$'den $t$'ye integral alıyoruz. $t \ge t_1$ için
$$ -u(t) \ge -u(1) + \int_1^t \operatorname{Ric}(\gamma', \gamma') \, d\tau + \frac{1}{n - 1} \int_1^t u^2 \, d\tau \ge G(t) , \qquad G(t) = 1 + \frac{1}{n - 1} \int_{t_1}^t u^2 \, d\tau . $$
$G \ge 1$ olduğundan $G' = \frac{u^2}{n - 1} \ge \frac{G^2}{n - 1}$ elde ederiz. Dolayısıyla $\big( \frac{1}{G} \big)' \le -\frac{1}{n - 1}$ ve $\frac{1}{G(t)} \le 1 - \frac{t - t_1}{n - 1}$'dir. $t = t_1 + n - 1$ için sağ taraf $0$'dır, ama $\frac{1}{G} > 0$'dır. Bu bir çelişkidir.
:::

::: solution exr:svar-negative-closed
1. *Varlık.* @thm:hori-closed-geodesic gereğince sınıf bir kapalı jeodezik içerir.

    *Yükseltmeler.* $\gamma_0$ ve $\gamma_1$ sınıftaki iki kapalı jeodezik olsun. İkisine de $1$ periyodunu veriyoruz, dolayısıyla hızları $\ell_0, \ell_1 > 0$ sabitleridir. $\pi \colon \tilde{M} \to M$, $\pi$'yi bir yerel izometri yapan metrikle evrensel örtü olsun. $\gamma_0$'dan $\gamma_1$'e ilmeklerin bir homotopisini, $[0, 1] \times \mathbb{R}$ üzerinde bir $\tilde{H}(s, u)$ dönüşümüne yükseltiyoruz. Her $s$ için $\tilde{H}(s, u + 1) = \tau_s \tilde{H}(s, u)$ olan yalnız bir $\tau_s$ güverte dönüşümü vardır. $s$'ye sürekli olarak bağlıdır, dolayısıyla sabittir: $\tau_s = \tau$. Demek ki $\tilde\gamma_i(u) = \tilde{H}(i, u)$ yükseltmeleri $\tilde\gamma_i(u + 1) = \tau \tilde\gamma_i(u)$ eşitliğini sağlar.

    *$\tilde{M}$'deki jeodezikler.* @cor:hori-covering-complete gereğince $\tilde{M}$ tamdır. $x \in \tilde{M}$ olsun. @prop:jac-nonpositive ve @thm:jac-conjugate-critical gereğince $\exp_x$ bir yerel difeomorfizmadır. $T_x\tilde{M}$'ye $\exp_x$'i bir yerel izometri yapan metriği verin. $0$'dan geçen doğrular bütün zamanlar için tanımlı jeodeziklerdir, dolayısıyla @thm:hori-hopf-rinow gereğince bu metrik tamdır. @thm:hori-covering gereğince $\exp_x$ bir örtü dönüşümüdür ve $\tilde{M}$ basit bağlantılı olduğundan bir difeomorfizmadır. Demek ki iki $x, y$ noktasını $[0, 1]$ üzerinde tam olarak bir jeodezik birleştirir. Bu jeodezik $x$'e ve $y$'ye pürüzsüz olarak bağlıdır: $T\tilde{M}$'den $\tilde{M} \times \tilde{M}$'ye $(x, v) \mapsto (x, \exp_x v)$ dönüşümü birebir örtendir ve türevi her yerde tersinirdir.

    *Enerji.* $\sigma_u \colon [0, 1] \to \tilde{M}$, $\tilde\gamma_0(u)$'dan $\tilde\gamma_1(u)$'ya giden jeodezik, $V_u = \partial_u \sigma_u$ ve $e(u) = E(\sigma_u)$ olsun. $\tau$ izometrisi $\sigma_u$'yu $\sigma_{u+1}$'e götürür, dolayısıyla $e(u + 1) = e(u)$'dur. Her $u$'da @eq:svar-energy formülünü kullanıyoruz. (İspatı $\ell > 0$ olmasını gerektirmez, dolayısıyla $\sigma_u$ sabit olabilir.) $u \mapsto \tilde\gamma_i(u)$ eğrileri jeodeziktir, dolayısıyla uçlarda $Z = 0$'dır. Demek ki
$$ e''(u) = I(V_u, V_u) = \int_0^1 \big( |V_u'|^2 - \langle R_{\sigma_u} V_u, V_u \rangle \big) dt \ge 0 . $$
    Dışbükey ve periyodik bir fonksiyon sabittir. Dolayısıyla $e'' = 0$'dır ve iki terim de sıfır olur: $V_u' = 0$ ve $\langle R_{\sigma_u} V_u, V_u \rangle = 0$. $K < 0$ olduğundan ikincisi, $V_u$ ile $\sigma_u'$'nün her $t$'de doğrusal bağımlı olduğu anlamına gelir.

    *Sonuç.* $e = 0$ ise $\tilde\gamma_0 = \tilde\gamma_1$'dir. $e > 0$ olsun ve $u = 0$ alın. $V_0$ alanı paraleldir ve $V_0(0) = \tilde\gamma_0'(0) \ne 0$'dır. Dolayısıyla $\lambda \ne 0$ sabitiyle $V_0 = \lambda \sigma_0'$'dür. O zaman $\sigma_0$ ve $\tilde\gamma_0$'ın ortak noktalarındaki doğrultusu aynıdır. Dolayısıyla $\sigma_0(t) = \tilde\gamma_0(t/\lambda)$ ve $a = \frac{1}{\lambda}$ ile $\sigma_0(1) = \tilde\gamma_0(a)$'dır. Ayrıca $\tilde\gamma_1'(0) = V_0(1) = \lambda \sigma_0'(1) = \tilde\gamma_0'(a)$'dır. Demek ki $\tilde\gamma_1(0) = \tilde\gamma_0(a)$ ve $\tilde\gamma_1'(0) = \tilde\gamma_0'(a)$'dır. Ortak bir hız vektörü olan iki jeodezik eşittir. Dolayısıyla bütün $u$'lar için $\tilde\gamma_1(u) = \tilde\gamma_0(u + a)$ ve $\gamma_1(u) = \gamma_0(u + a)$'dır.
2. $V(L) = V(0)$ olan bir normal $V$ alanı için $\langle R_\gamma V, V \rangle = K |\gamma'|^2 |V|^2 \le 0$'dır. Dolayısıyla $I(V, V) \ge 0$'dır ve indeks $0$'dır.
3. $\gamma$'nın hızı birim olsun. $N$, $\gamma$ boyunca $\gamma', N$'nin pozitif bir taban olduğu birim normal alan olsun. $\gamma'$ paralel olduğundan ve taşıma uzunlukları, açıları ve yönü koruduğundan $N$ paraleldir. Kapanır: $N(L) = N(0)$. Dolayısıyla $I(N, N) = -\int_0^L K \, dt < 0$'dır ve indeks en az $1$'dir.
:::

::: solution exr:svar-ellipsoid-index
`examples/G8/variation` içindeki `TestIndexEllipsoid` bunu yapar. Jeodezik boyunca eğrilik, uzunluğu en çok $0.05$ olan adımlarla hesaplanır ve ikiye bölme $10^{-6}$ uzunluğundaki bir aralıkta durur. Uzunluklar yuvarlanmıştır.

| Yön | İlk eşlenik nokta | İlk negatif özdeğer | Fark |
| --- | --- | --- | --- |
| $0$ | $4.66492$ | $4.66497$ | $5.6 \cdot 10^{-5}$ |
| $0.6283$ | $4.36958$ | $4.36965$ | $7.6 \cdot 10^{-5}$ |
| $1.2566$ | $3.26754$ | $3.26760$ | $6.0 \cdot 10^{-5}$ |
| $1.8850$ | $2.96663$ | $2.96667$ | $4.3 \cdot 10^{-5}$ |
| $2.5133$ | $3.67282$ | $3.67288$ | $5.2 \cdot 10^{-5}$ |
| $3.1416$ | $4.32354$ | $4.32359$ | $5.0 \cdot 10^{-5}$ |
| $3.7699$ | $4.13384$ | $4.13388$ | $4.0 \cdot 10^{-5}$ |
| $4.3982$ | $3.62371$ | $3.62374$ | $3.2 \cdot 10^{-5}$ |
| $5.0265$ | $3.48184$ | $3.48187$ | $3.1 \cdot 10^{-5}$ |
| $5.6549$ | $4.05263$ | $4.05268$ | $4.4 \cdot 10^{-5}$ |

Özdeğer her yönde eşlenik noktadan biraz sonra gelir. İntegraller tam olarak hesaplanırsa bu böyle olmak zorundadır: eşlenik noktadan önce $I$, $\mathcal{V}$ üzerinde, parçalı doğrusal alanlar üzerinde de pozitif tanımlıdır. Fark, parçaların sayısının sonlu olmasından gelir.
:::

::: solution exr:svar-lean
$\pi < L\sqrt{k}$'nin karesini alarak $\pi^2 < L^2 k$ elde ederiz, dolayısıyla $\pi^2/L^2 < k$'dir. Gerisi bir çarpımın işaretidir.

```lean
example (L k : ℝ) (hk : 0 < k) (hL : Real.pi / Real.sqrt k < L) :
    L * (Real.pi ^ 2 / L ^ 2 - k) / 2 < 0 := by
  have hs : 0 < Real.sqrt k := Real.sqrt_pos.2 hk
  have hL0 : 0 < L := lt_trans (div_pos Real.pi_pos hs) hL
  have h : Real.pi < L * Real.sqrt k := (div_lt_iff₀ hs).1 hL
  have h2 : Real.pi ^ 2 < k * L ^ 2 := by
    have h3 := pow_lt_pow_left₀ h Real.pi_pos.le two_ne_zero
    rw [mul_pow, Real.sq_sqrt hk.le] at h3
    linarith
  have h4 : Real.pi ^ 2 / L ^ 2 < k := (div_lt_iff₀ (by positivity)).2 h2
  have h5 : L * (Real.pi ^ 2 / L ^ 2 - k) < 0 := mul_neg_of_pos_of_neg hL0 (by linarith)
  linarith
```
:::
