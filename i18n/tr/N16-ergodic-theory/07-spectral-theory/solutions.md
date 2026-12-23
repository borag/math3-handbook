---
title: "Çözümler"
source: content/N16-ergodic-theory/07-spectral-theory/solutions.md
source_hash: "63025e5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kpm-opening
1. $s_{k+n}s_k = (-1)^n$'dir, dolayısıyla $\gamma(n) = (-1)^n$'dir. Ölçü, $\frac12$'deki nokta kütlesidir.
2. $8, \dots, 15$ sayılarının $2$ tabanındaki yazılışında sırasıyla $1, 2, 2, 3, 2, 3, 3, 4$ tane 1 vardır. Terimler $-1, 1, 1, -1, 1, -1, -1, 1$'dir.
3. Hayır. Uzunlukları $1, 2, 3, \dots$ olan ve işaretleri sırayla değişen, eşit terimli bloklar alın. $s_{k+1} \ne s_k$ olan yerlerin oranı $0$'a yakınsar, dolayısıyla $\gamma(1) = 1$'dir.
:::

::: answer chk:kpm-koopman
1. Çünkü $\mathbb{T}$ içinde $\frac34 = -\frac14$'tür. $\varphi(x) = -x$ dönüşümü bir izomorfizmadır.
2. Hayır. İkisinin de özdeğerleri $1, i, -1, -i$'dir. Çember için $1$ özdeğerinin özfonksiyonları arasında bütün $e_{4k}$'ler vardır, dolayısıyla uzay sonsuz boyutludur. Dört nokta üzerinde boyutu $1$'dir.
3. Birincisi öyledir, çünkü $U_S$ üniterse $W U_S W^{-1}$ de üniterdir. Standart uzaylar için $T$, ancak ve ancak $U_T$ üniterse sıfır ölçülü kümeler farkıyla tersinirdir (@prop:mps-koopman), dolayısıyla orada ikincisi de bir spektral özelliktir. Genel olarak değildir: @prop:mps-koopman önermesinden sonraki örnekte, $U_T = 1$ olan sabit bir dönüşüm vardır.
:::

::: answer chk:kpm-herglotz
1. $\delta_0$ nokta kütlesi.
2. Her ölçü için $\lvert \hat\sigma(n) \rvert \le \int 1 \, d\sigma = \hat\sigma(0)$'dır.
3. $U^nf = e_{2^n} + e_{2^{n+1}}$ olduğundan katsayılar $n = 0$ için $2$, $n = \pm 1$ için $1$, geri kalanlar için $0$'dır. Demek ki $\sigma_f$'nin yoğunluğu $2 + 2 \cos 2\pi x = \lvert 1 + e_1(x) \rvert^2$'dir.
:::

::: answer chk:kpm-cyclic
1. $f = (1, 1)$ alın. O zaman $f$ ve $Uf = (1, -1)$, $\mathbb{C}^2$'yi gerer. $\langle U^nf, f \rangle = 1 + (-1)^n$'dir, dolayısıyla $\sigma_f = \delta_0 + \delta_{1/2}$'dir.
2. Hayır, $Z(f)$, $f$'den geçen doğrudur. Teoremde $\sigma_{f_1}$ ve $\sigma_{f_2}$'nin sıfır kümeleri $\delta_0$'ınkilerdir ve öbür vektörler $0$'dır.
3. Yoğun $d_1, d_2, \dots$ dizisinde, maksimal tipteki vektörler için ve toplamın $H$'yi doldurduğunun ispatı için.
:::

::: answer chk:kpm-dictionary
1. Bu, kütlesi $1$ olan tek bir nokta kütlesidir. @thm:kpm-wiener gereğince atomların kütlelerinin karelerinin toplamı $1$'dir. Bu kütlelerin toplamı en çok $\hat\sigma(0) = 1$'dir. $p_j \le 1$ ve $\sum p_j \le 1 = \sum p_j^2$ ise bir $p_j$, $1$'dir ve öbürleri $0$'dır.
2. $P_0f$, $f$'nin $\frac j4$ kadar dört ötelemesi üzerinden ortalamasıdır ve bu her yerde $\frac14$'tür. Demek ki $\sigma_f(\{0\}) = \frac1{16} = \big( \int f \, dm \big)^2$'dir.
3. Bunu 2. soru gösterir. Eşitlik o $f$ için geçerlidir, ama $\frac14$ kadar dönme ergodik değildir.
:::

::: answer chk:kpm-discrete
1. $T^{-1}$'in özfonksiyonları $T$'ninkilerdir, özdeğerleri ise öbürlerinin tersleridir. Demek ki $T^{-1}$'in spektrumu ayrıktır. $\Lambda$ bir grup olduğundan ikisinin özdeğerleri aynıdır. $T$ bir dönmeye izomorf olduğu için $T^{-1}$ sıfır ölçülü kümeler farkıyla tanımlıdır.
2. Özdeğerler $q$'uncu birim köklerdir. Bir homomorfizma, $e^{2\pi i/q}$'daki değeriyle verilir ve bu değer bir $q$'uncu birim köktür. Demek ki $G_\Lambda$, mertebesi $q$ olan devirli gruptur ve $a$ bir üreteçtir.
3. Ayrılabilir $L^2(\mu)$ uzayı için, noktaları ayıran $B_n$ kümeleri için ve @lem:mps-inverse içinde.
:::

::: answer chk:kpm-kronecker
1. Tek noktalı bir sistem: kedi dönüşümü zayıf karıştırıcıdır, dolayısıyla $\mathcal{K}$ içinde yalnızca ölçüsü $0$ ya da $1$ olan kümeler vardır.
2. Dönme. Simit üzerinde integrali $0$ olan bir $g$ fonksiyonu için $f(x, y) = e_k(x)g(y)$'nin ölçüsünün katsayıları $e^{2\pi i nk\alpha} \hat\sigma_g(n)$'dir. Bu, $k\alpha$ kadar kaydırılmış $\sigma_g$'dir ve atomu yoktur. Demek ki özfonksiyonlar yalnızca $x$'in fonksiyonlarıdır.
3. Her fonksiyon, $1$ özdeğerli bir özfonksiyondur. Demek ki $H_d = L^2(\mu)$ ve $\mathcal{K} = \mathcal{B}$'dir.
:::

::: answer chk:kpm-lebesgue
1. Bütün $n$ için $\sigma_{f_n} = m$ alabiliriz. Sınıfların tekliği gereğince [@queffelec2010] başka her seçim, sıfır kümeleri $m$'ninkilerle aynı olan ölçüler verir.
2. Evet. $f_j$ ve $Uf_j$ fonksiyonları birlikte, $U^2$ için $f_j$'lerin rolünü oynar.
3. En büyük ortak bölen $k$, $Bk$ ve $B^{-1}k$ için aynıdır. Demek ki küme yörüngelerin bir birleşimidir. @thm:kpm-lebesgue teoreminin ispatı bunu kullanır.
:::

::: answer chk:kpm-morse
1. $\gamma(18) = \gamma(9) = \frac16$ ve $\gamma(19) = -\frac12 \big( \gamma(9) + \gamma(10) \big) = -\frac1{12}$'dir.
2. $I_4(x) = 4 \sin^2(\pi x) \sin^2(2\pi x)$'tir, dolayısıyla $I_4(\frac12) = 0$ ve $I_4(\frac13) = \frac94$'tür.
3. Toplamda modülü $1$ olan $N$ terim vardır, dolayısıyla $I_N(x) \le \frac{N^2}{N}$'dir. Bu değer, ancak ve ancak bütün $s_ke^{-2\pi i kx}$ terimleri eşitse $N$'dir. $N \ge 2$ ve $s_k = \pm 1$ için bu, sabit bir diziyle $x = 0$ ya da işaretleri sırayla değişen bir diziyle $x = \frac12$ demektir.
:::

## Çözümler

::: solution exr:kpm-three-points
$U^nf$ fonksiyonu $-n$'nin göstergesidir. Demek ki $\langle U^nf, f \rangle$, $3$, $n$'yi bölüyorsa $\frac13$, bölmüyorsa $0$'dır. Ölçü şudur:
$$ \sigma_f = \tfrac19 \big( \delta_0 + \delta_{1/3} + \delta_{2/3} \big) , $$
çünkü $1 + e^{2\pi i n/3} + e^{4\pi i n/3}$ bu durumlarda $3$ ya da $0$'dır.
:::

::: solution exr:kpm-mass
Kütle $\hat\sigma_f(0) = \langle f, f \rangle = \lVert f \rVert^2$'dir. Bir ölçü, ancak ve ancak kütlesi $0$ ise $0$'dır ve bu, $L^2(\mu)$ içinde $f = 0$ demektir.
:::

::: solution exr:kpm-half
Bunlar $e^{2\pi i n/2} = (-1)^n$ ve $\frac12(1 + (-1)^n)$'dir; ikincisi $n$ çift sayıyken $1$, tek sayıyken $0$'dır.
:::

::: solution exr:kpm-geometric
Sayıların toplamı sonludur, dolayısıyla yoğunluk $\sum_n 2^{-\lvert n \rvert} e^{-2\pi i nx}$'tir. @eq:kpm-markov-density içindeki gibi, bu şuna eşittir:
$$ \frac{1 - \frac14}{1 - \cos 2\pi x + \frac14} = \frac{3}{5 - 4\cos 2\pi x} . $$
En küçük değer $x = \frac12$'de $\frac13$, en büyük değer $x = 0$'da $3$'tür.
:::

::: solution exr:kpm-two-functions
$\langle U^n(f \pm g), f \pm g \rangle = \langle U^nf, f \rangle + \langle U^ng, g \rangle \pm \big( \langle U^nf, g \rangle + \langle U^ng, f \rangle \big)$ diye açarız. İki eşitliğin toplamı birinci iddiayı bütün katsayılar için, @thm:kpm-herglotz gereğince de ölçüler için verir. $Z(f) \perp Z(g)$ ise son parantez $0$'dır ve bu, ikinci iddiayı verir.

$T$ kedi dönüşümü, $k \ne 0$ ile $f = e_k$ ve $g = Uf$ olsun. O zaman $f \perp g$ ve $\sigma_f = \sigma_g = m$'dir. @exr:kpm-shifted gereğince $\sigma_{f+g}$'nin yoğunluğu $\lvert 1 + e_1 \rvert^2 = 2 + 2\cos 2\pi x$'tir ve bu, $2m$ değildir.
:::

::: solution exr:kpm-shifted
$n \ge 0$ için $\langle U^nUf, Uf \rangle = \langle UU^nf, Uf \rangle = \langle U^nf, f \rangle$'dir. Demek ki katsayılar aynıdır. $a(n) = \hat\sigma_f(n)$ olsun. $\langle U^jf, U^kf \rangle = a(j - k)$ olduğundan
$$ \langle U^n(f + Uf), f + Uf \rangle = 2a(n) + a(n + 1) + a(n - 1) = \int e_n \big( 2 + e_1 + \overline{e_1} \big) \, d\sigma_f . $$
Yoğunluk $2 + 2\cos 2\pi x = \lvert 1 + e_1(x) \rvert^2$'dir.
:::

::: solution exr:kpm-two-atoms
$\lvert \hat\sigma(n) \rvert^2 = \lvert pe^{2\pi i na} + qe^{2\pi i nb} \rvert^2 = p^2 + q^2 + 2pq \cos 2\pi n(a - b)$'dir. $z = e^{2\pi i(a - b)} \ne 1$ olsun. Kosinüslerin ortalaması $\frac1N \sum_{n<N} z^n = \frac{1 - z^N}{N(1 - z)}$'nin gerçek kısmıdır. $\lvert 1 - z \rvert = 2 \lvert \sin \pi(a - b) \rvert$ olduğundan, $\lvert \hat\sigma(n) \rvert^2$'lerin ortalamasının $p^2 + q^2$'den farkı en çok şu kadardır:
$$ \frac{2pq}{N \lvert \sin \pi(a - b) \rvert} . $$
:::

::: solution exr:kpm-two-rotations
$\beta = \alpha$ ise birim dönüşüm bir izomorfizmadır, $\beta = -\alpha$ ise $x \mapsto -x$ dönüşümü bir izomorfizmadır. Şimdi dönmeler sıfır ölçülü kümeler farkıyla izomorf olsun. @prop:kpm-spectral-properties gereğince özdeğerleri aynıdır, dolayısıyla $n \in \mathbb{Z}$ ile $\{ n\alpha \bmod 1 \} = \{ n\beta \bmod 1 \}$'dir. Demek ki $1$ modülünde $\beta = k\alpha$ ve $\alpha = l\beta$ olan $k$ ve $l$ tam sayıları vardır. O zaman $(kl - 1)\alpha$ bir tam sayıdır. $\alpha$ irrasyonel olduğundan $kl = 1$ ve $k = 1$ ya da $k = -1$'dir.
:::

::: solution exr:kpm-morse-limit
@eq:kpm-morse-rules gereğince her $k$ için $\gamma(2^k) = \gamma(1) = -\frac13$'tür. Aynı biçimde $\gamma(5 \cdot 2^k) = \gamma(5) = -\frac12 \big( \gamma(2) + \gamma(3) \big) = 0$'dır.
:::

::: solution exr:kpm-riemann-lebesgue
1. $\rho$ yoğunluk ve $\varepsilon > 0$ olsun. Sürekli fonksiyonlar $L^1(\mathbb{T})$ içinde (@thm:rmk-cc-dense), trigonometrik polinomlar $C(\mathbb{T})$ içinde düzgün (@cor:sw-trigonometric) yoğundur. Demek ki $\int \lvert \rho - p \rvert \, dm \le \varepsilon$ olan bir $p$ trigonometrik polinomu vardır. Büyük $\lvert n \rvert$ için $e_np$'nin integrali $0$'dır, dolayısıyla $\lvert \hat\sigma(n) \rvert \le \int \lvert \rho - p \rvert \, dm \le \varepsilon$'dur.
2. $h \in L^2_0(\mu)$ olsun. O zaman $\sigma_h \ll \sigma_f \ll m$'dir, çünkü $f$ maksimal tiptedir. @thm:radn-radon-nikodym gereğince $\sigma_h$'nin yoğunluğu vardır ve 1. madde gereğince katsayıları $0$'a yakınsar. @prop:kpm-dictionary önermesinin 4. maddesi gereğince $T$ karıştırıcıdır.
:::

::: solution exr:kpm-multiplicative
Sistemler $(X, \mathcal{B}, \mu, T)$ ve $(Y, \mathcal{C}, \nu, S)$ olsun.

*Kümeler.* $u = W1$ fonksiyonu bütün sınırlı $g$ için $u \cdot Wg = Wg$ eşitliğini sağlar. $Wg$ fonksiyonları bütün sınırlı fonksiyonlardır, dolayısıyla $u = 1$'dir. $C \in \mathcal{C}$ için $h = W1_C$ fonksiyonu $h^2 = h$'yi sağlar, dolayısıyla bir $\Phi(C) \in \mathcal{B}$ kümesi için $h = 1_{\Phi(C)}$'dir. Ayrıca $\mu(\Phi(C)) = \langle W1_C, W1 \rangle = \nu(C)$'dir. Çarpım kuralı, sıfır ölçülü kümeler farkıyla $\Phi(C \cap C') = \Phi(C) \cap \Phi(C')$ verir.

*Noktaların bir dönüşümü.* $C_1, C_2, \dots$, $Y$'nin noktalarını ayıran Borel kümeleri olsun. Değerleri $\{0, 1\}^{\mathbb{N}}$ içinde olan $\kappa(y) = (1_{C_i}(y))_i$ ve $\psi(x) = (1_{\Phi(C_i)}(x))_i$ olsun. $\kappa_*\nu$ ve $\psi_*\mu$ ölçüleri, birinci adım gereğince, $F$ sonlu olmak üzere $\{ z : z_i = 1 \text{ şunlar için: } i \in F \}$ kümelerinde aynıdır. Bu kümeler, Borel kümelerini üreten bir π-sistemi oluşturur, dolayısıyla $\kappa_*\nu = \psi_*\mu$'dür. $\kappa$ dönüşümü birebirdir. @lem:mps-inverse gereğince, $\kappa(Y_1)$ bir Borel kümesi ve $\kappa^{-1}$ onun üzerinde ölçülebilir olacak biçimde, ölçüsü $1$ olan bir $Y_1$ Borel kümesi vardır. Ölçüsü $1$ olan $\psi^{-1}(\kappa(Y_1))$ kümesi üzerinde $\varphi = \kappa^{-1} \circ \psi$ olsun. O zaman $\varphi_*\mu = \nu$'dür ve her $i$ için hemen her yerde $1_{C_i} \circ \varphi = W1_{C_i}$'dir.

*Bütün $g \in L^2(\nu)$ için $Wg = g \circ \varphi$.* Bu, $1_{C_i}$'lerin çarpımları için, dolayısıyla $C_i$'lerin sonlu kesişimlerinin göstergeleri için geçerlidir. Bu kümeler bir π-sistemi oluşturur. Göstergeleri bu eşitliği sağlayan kümeler, doğrusallık ve limitler gereğince bir λ-sistemi oluşturur. Demek ki eşitlik, $C_i$'lerin ürettiği σ-cebirin bütün kümeleri için geçerlidir (@thm:salg-pi-lambda). $Y_1$ üzerinde bu σ-cebir bütün Borel kümelerini içerir, çünkü $\kappa^{-1}$ ölçülebilirdir. Demek ki eşitlik bütün göstergeler için, doğrusallık ve süreklilik gereğince de bütün $g$ için geçerlidir.

*Dönüşümler değişmelidir.* Bütün $i$ için hemen her yerde $1_{C_i} \circ \varphi \circ T = U_TW1_{C_i} = WU_S1_{C_i} = 1_{C_i} \circ S \circ \varphi$'dir. $C_i$'ler noktaları ayırır, dolayısıyla hemen her yerde $\varphi \circ T = S \circ \varphi$'dir.

*Birebirlik.* $W^{-1}$ için aynı kurma, $W^{-1}f = f \circ \varphi'$ olan bir $\varphi'$ verir. O zaman her $f \in L^2(\mu)$ için hemen her yerde $f = WW^{-1}f = f \circ \varphi' \circ \varphi$'dir. $X$'in noktalarını ayıran kümelerin göstergeleriyle bu, hemen hemen her $x$ için $\varphi'(\varphi(x)) = x$ verir.

*Son.* $X_0$, bütün $n \ge 0$ için hem $\varphi(T^{n+1}x) = S\varphi(T^nx)$ hem $\varphi'(\varphi(T^nx)) = T^nx$ eşitliğinin geçerli olduğu $x$'lerin kümesi olsun. Bunun ölçüsü $1$ olan bir $X_0'$ Borel alt kümesi vardır ve $\varphi$ onun üzerinde birebirdir. @lem:mps-inverse ile $X_1 \subseteq X_0'$ seçin ve $X_2 = \bigcap_{n \ge 0} T^{-n}X_1$ olsun. @thm:kpm-halmos-von-neumann teoreminin ispatındaki gibi, $\varphi : X_2 \to \varphi(X_2)$ sıfır ölçülü kümeler farkıyla bir izomorfizmadır.
:::

::: solution exr:kpm-odometer
$k \ge 0$ ve $0 \le j < 2^k$ için, $r_k(x) = x_0 + 2x_1 + \dots + 2^{k-1}x_{k-1}$ olmak üzere $u_{j,k}(x) = e^{2\pi i j r_k(x)/2^k}$ olsun. $2^k$ modülünde $r_k(\tau(x)) \equiv r_k(x) + 1$ olduğundan $u_{j,k} \circ \tau = e^{2\pi i j/2^k}u_{j,k}$'dir. Demek ki mertebesi bir $2^k$ olan her birim kök bir özdeğerdir. Sabit tutulan $k$ için $2^k$ fonksiyonun özdeğerleri birbirinden farklıdır, dolayısıyla bu fonksiyonlar bağımsızdır. İlk $k$ basamağın bütün fonksiyonlarının, boyutu $2^k$ olan uzayını gererler. Bu uzaylar birlikte $L^2(m)$ içinde yoğundur, dolayısıyla $\tau$'nun spektrumu ayrıktır. Başka bir özdeğeri olan bir özfonksiyon bütün $u_{j,k}$'lere ortogonal olurdu, dolayısıyla böyle bir özfonksiyon yoktur.
:::

::: solution exr:kpm-factor
$\varphi : X \to Y$, $T$'den $S$'ye bir çarpan dönüşümü olsun ve $T$'nin spektrumu ayrık olsun. $Vg = g \circ \varphi$ dönüşümü, $L^2(\nu)$'nün, $L^2(\mu)$'nün kapalı bir $M$ alt uzayı üzerine, $U_TV = VU_S$ olan bir izometrisidir. $f = Vg$ olsun. @thm:bkh-von-neumann gereğince $P_af$, $\frac1N \sum_{n<N} e^{-2\pi i na}U_T^nf$'nin limitidir ve bütün bu ortalamalar $M$ içindedir. Demek ki $P_af \in M$'dir ve $U_Sg_a = e^{2\pi i a}g_a$ ile $P_af = Vg_a$'dır.

$T$'nin spektrumu ayrık olduğundan $f$, $P_af \ne 0$ olan sayılabilir sayıda $a$ üzerinden $P_af$'lerin toplamıdır. $V^{-1}$'i uygularız ve $g$'nin, $g_a$'ların toplamı olduğunu görürüz. Demek ki $S$'nin özfonksiyonları yoğun bir alt uzay gerer. $T$'nin ergodik olduğunu kullanmadık.
:::

::: solution exr:kpm-splitting
@prop:kpm-dictionary önermesindeki $\sigma_f(\{a\}) = \lVert P_af \rVert^2$ eşitliğini kullanırız.

*1, 2'yi verir.* $f \in H_c$ olsun. O zaman $P_af \in H_d$'dir, dolayısıyla her $a$ için $\lVert P_af \rVert^2 = \langle P_af, f \rangle = 0$'dır.

*2, 1'i verir.* $h$, $e^{2\pi i a}$ özdeğerli bir özfonksiyon olsun. O zaman $\langle f, h \rangle = \langle P_af, h \rangle = 0$'dır, çünkü $P_af = 0$'dır. Demek ki $f$, $H_d$'ye ortogonaldir.

*3, 2'yi verir.* $g = f$ ile yoğunlukta $\hat\sigma_f(n) \to 0$ elde ederiz. Sayılar sınırlıdır, dolayısıyla @lem:wmx-density-one gereğince $\lvert \hat\sigma_f(n) \rvert^2$'lerin ortalamaları $0$'a yakınsar. @thm:kpm-wiener gereğince atom yoktur.

*2, 3'ü verir.* $M$, $\frac1N \sum_{n<N} \lvert \langle U^nf, g \rangle \rvert \to 0$ olan $g$'lerin kümesi olsun. @lem:wmx-density-one gereğince bu, yoğunlukta $0$'a yakınsamayla aynıdır. $M$ doğrusal bir alt uzaydır ve $\lvert \langle U^nf, g - g' \rangle \rvert \le \lVert f \rVert \lVert g - g' \rVert$ olduğundan kapalıdır. @thm:kpm-wiener ve lemma gereğince $f \in M$'dir. $k \ge 0$ ve $n \ge k$ için $\langle U^nf, U^kf \rangle = \langle U^{n-k}f, f \rangle$'dir, dolayısıyla $U^kf \in M$'dir. $g$, $n \ge 0$ olan bütün $U^nf$'lere ortogonalse yine $g \in M$'dir. Demek ki $M$, $U^kf$'lerin kapalı germesini ve onun ortogonal tümleyenini içerir ve $M = L^2(\mu)$'dür.
:::

::: solution exr:kpm-wiener-wintner
1. $1 + a_j\cos 2\pi n_jx = 1 + \frac{a_j}2(e_{n_j} + e_{-n_j})$ yazar ve çarparız. Yoğunluk, $n = \sum \varepsilon_j3^j$ olmak üzere, bütün $\varepsilon \in \{-1, 0, 1\}^J$ üzerinden $\prod_{j \le J} (\frac{a_j}2)^{\lvert \varepsilon_j \rvert} \, e_n$ terimlerinin toplamıdır. Farklı $\varepsilon$'lar farklı $n$ verir: $j$, ikisinin ayrıldığı ilk yer olsun. O zaman iki toplam $3^{j+1}$ modülünde farklıdır. Demek ki $n = \sum_{j \le J} \varepsilon_j3^j$ ise $\hat\sigma_J(n) = \prod_j (\frac{a_j}2)^{\lvert \varepsilon_j \rvert}$'dir ve öbür bütün $n$'ler için $0$'dır. Özel olarak kütle $1$'dir. Sabit tutulan $n$ için katsayı bir $J$'den itibaren değişmez. Limitler pozitif tanımlı bir liste oluşturur, dolayısıyla @thm:kpm-herglotz gereğince bir $\sigma$ ölçüsünün katsayılarıdır. @prop:kpm-periodogram önermesindeki gibi $\sigma_J$ ölçüleri $\sigma$'ya zayıf yakınsar.
2. $\hat\sigma(n) \ne 0$ ise ve $J$, $\varepsilon_J \ne 0$ olan son yer ise $\lvert \hat\sigma(n) \rvert \le \frac{\lvert a_J \rvert}2$ ve $\lvert n \rvert \le 3^{J+1}$'dir. $\lvert n \rvert \to \infty$ iken $J \to \infty$'dur, dolayısıyla $\hat\sigma(n) \to 0$ olur. @thm:kpm-wiener gereğince $\sigma$'nın atomu yoktur.
3. $u_j(x) = \cos 2\pi n_jx$ olsun. $j \ne k$ için 1. madde $\int u_j \, d\sigma = \frac{a_j}2$ ve $\int u_ju_k \, d\sigma = \frac{a_ja_k}4$ verir. Demek ki $v_j = u_j - \frac{a_j}2$ fonksiyonları $L^2(\sigma)$ içinde ikişer ikişer ortogonaldir ve normları en çok $1$'dir. $u_j$'ler $L^2(m)$ içinde ikişer ikişer ortogonaldir ve normları en çok $1$'dir.

   $a_1 \ne 0$ olduğunu varsayabiliriz: değilse bütün toplamları $a_j \ne 0$ olan ilk $j$'den başlatın. $A_j = a_1^2 + \dots + a_j^2$ ve $c_j = \frac{a_j}{A_j}$ olsun. O zaman $\sum c_j^2 < \infty$'dur, çünkü $j \ge 2$ için $c_j^2 \le \frac1{A_{j-1}} - \frac1{A_j}$'dir. Ama $\sum c_ja_j = \infty$'dur: her $i$ için, $i < j \le J$ olan $\frac{a_j^2}{A_j}$ terimlerinin toplamı en az $\frac{A_J - A_i}{A_J}$'dir ve bu, $1$'e yakınsar.

   Demek ki $\sum c_ju_j$, $L^2(m)$ içinde, $\sum c_jv_j$ ise $L^2(\sigma)$ içinde yakınsar. Birinci serinin $J_i$'ye kadar olan kısmi toplamları $m$ için hemen her yerde, ikincininkiler $\sigma$ için hemen her yerde yakınsayacak biçimde $J_1 < J_2 < \cdots$ vardır. $B$, birinci kısmi toplamların yakınsadığı noktaların kümesi olsun; o zaman $m(\mathbb{T} \setminus B) = 0$'dır. İki kısmi toplamın farkı $\frac12 \sum_{j \le J_i} c_ja_j \to \infty$'dur. Demek ki ikinciler $B$'nin hiçbir noktasında yakınsamaz ve $\sigma(B) = 0$'dır. Buna göre $\sigma \perp m$'dir.
4. $a_j = j^{-1/2}$ alın. $U$, $L^2(\mathbb{T}, \sigma)$ üzerinde $e_1$ ile çarpma olsun. $\langle U^n\varphi, \psi \rangle = \int e_n\varphi\overline{\psi} \, d\sigma$'dır. $\varphi = e_j$ ve $\psi = e_k$ için bu, $\hat\sigma(n + j - k) \to 0$'dır. Bu fonksiyonlar yoğun bir alt uzay gerer, dolayısıyla bütün $\varphi$ ve $\psi$ için $\langle U^n\varphi, \psi \rangle \to 0$ olur. Ama $\sigma_\varphi$'nin $\sigma$'ya göre yoğunluğu $\lvert \varphi \rvert^2$'dir, dolayısıyla her $\varphi$ için $m$'ye göre tekildir.
:::

::: solution exr:kpm-every-group
$G_\Lambda$, @sec:kpm-discrete kısmındaki gibi $\Lambda \to \mathbb{S}^1$ homomorfizmalarının grubu ve $a \in G_\Lambda$ kapsama olsun. @lem:uqe-closure gereğince $\{ a^n : n \ge 1 \}$ kümesinin $G$ kapanışı, $a$'yı içeren kompakt değişmeli metrik bir gruptur. @thm:uqe-group-rotation gereğince $G$'nin $R_a$ dönmesi, $G$'nin Haar ölçüsü için ergodiktir.

$\lambda \in \Lambda$ için $G$ üzerinde $\chi_\lambda(y) = y(\lambda)$ olsun. O zaman $\chi_\lambda(ay) = a(\lambda)y(\lambda) = \lambda\chi_\lambda(y)$'dir, dolayısıyla $\lambda$ bir özdeğerdir. $\chi_\lambda$'ların germesi $1$'i içerir, çarpımlar ve eşlenikler altında kapalıdır ve $G$'nin noktalarını ayırır. @thm:sw-complex gereğince $C(G)$ içinde, dolayısıyla $L^2$ içinde yoğundur. Demek ki sistemin spektrumu ayrıktır. Özdeğeri $\Lambda$'nın dışında olan bir özfonksiyon bütün $\chi_\lambda$'lara ortogonal olurdu, dolayısıyla $\Lambda$ bütün özdeğerleri içerir.
:::

::: solution exr:kpm-rudin-shapiro
Periodogramın en büyük değeri $2.00$'dır ve değerlerin en büyük yüzde biri, toplamın yüzde $2.0$'ını oluşturur. Demek ki eğri düzdür. Thue-Morse dizisi için bu iki sayı $279$ ve yüzde $45$'tir (`examples/N16/spectral` içindeki `RudinShapiro` ve `ThueMorse`).

*Sınırın ispatı.* $z$, $\lvert z \rvert = 1$ olan bir karmaşık sayı ve $P_m = \sum_{k<2^m} r_kz^k$ olsun. $Q_m$, $k \ge 2^{m-1}$ olan terimlerin ters işaretli olduğu aynı toplam ve $Q_0 = 1$ olsun. $j < 2^m$ için $2^m + j$ sayısında $11$, ancak ve ancak $j \ge 2^{m-1}$ ise $j$'dekinden bir kez fazla geçer. Demek ki $\sum_{j<2^m} r_{2^m+j}z^j = Q_m$'dir ve
$$ P_{m+1} = P_m + z^{2^m}Q_m , \qquad Q_{m+1} = P_m - z^{2^m}Q_m . $$
Paralelkenar kuralı gereğince $\lvert P_{m+1} \rvert^2 + \lvert Q_{m+1} \rvert^2 = 2 \lvert P_m \rvert^2 + 2 \lvert Q_m \rvert^2$'dir. $\lvert P_0 \rvert^2 + \lvert Q_0 \rvert^2 = 2$ olduğundan her $m$ için toplam $2^{m+1}$'dir. Demek ki $N = 2^m$ için $I_N = \frac{\lvert P_m \rvert^2}{2^m} \le 2$'dir.

Rudin 1959'da, bütün $N$ uzunluklarındaki toplamlar için $c\sqrt N$ biçiminde bir sınır ispatladı [@rudin1959].
:::

::: solution exr:kpm-lean
Mathlib'in iç çarpımı ikinci bileşende doğrusaldır. Demek ki $a(n)$, `inner ℂ f ((U ^ n) f)`'dir.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic
import Mathlib.Analysis.InnerProductSpace.LinearMap

open scoped ComplexConjugate

variable {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H]

theorem correlation_shift (U : H ≃ₗᵢ[ℂ] H) (f : H) (i j : ℤ) :
    inner ℂ f ((U ^ (i - j)) f) = inner ℂ ((U ^ j) f) ((U ^ i) f) := by
  have h : (U ^ i) f = (U ^ j) ((U ^ (i - j)) f) := by
    have e : U ^ i = U ^ j * U ^ (i - j) := by
      rw [← zpow_add, add_sub_cancel]
    rw [e]
    rfl
  rw [h, LinearIsometryEquiv.inner_map_map]

theorem positive_definite (U : H ≃ₗᵢ[ℂ] H) (f : H) (s : Finset ℤ)
    (c : ℤ → ℂ) :
    ∑ i ∈ s, ∑ j ∈ s, c i * conj (c j) * inner ℂ f ((U ^ (i - j)) f)
      = (‖∑ i ∈ s, c i • (U ^ i) f‖ : ℂ) ^ 2 := by
  rw [← Complex.coe_algebraMap, ← inner_self_eq_norm_sq_to_K (𝕜 := ℂ),
    inner_sum]
  refine Finset.sum_congr rfl fun i _ => ?_
  rw [sum_inner]
  refine Finset.sum_congr rfl fun j _ => ?_
  rw [correlation_shift, inner_smul_left, inner_smul_right]
  ring
```

Birinci teorem $U^j$'yi bir bileşenden öbürüne taşır. İkincisi, $\sum_i c_i U^i f$'nin normunun karesini açar. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
