---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/07-peter-weyl-theorem/solutions.md
source_hash: "ed21c7be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pewe-opening
1. Ekvatorun üzerinde. Yatay bir eksen için $n_3 = 0$'dır, dolayısıyla @eq:pewe-first-height gereğince $n_3^2$ yüksekliği $0$'dır.
2. $n_3^2$'nin ortalamasıdır. $\mathbf{n}$'nin üç koordinatının dağılımı aynıdır ve $n_1^2 + n_2^2 + n_3^2 = 1$'dir. Demek ki ortalama $\frac13$'tür.
3. @eq:pewe-two-turns gereğince olasılık $\int_0^{\pi/2} \frac12\sin\frac\theta2 \, d\theta = 1 - \frac{\sqrt2}2 \approx 0.2929$'dur. Haar ölçüsü için $\frac1\pi(\frac\pi2 - 1) = \frac12 - \frac1\pi \approx 0.1817$'dir.
:::

::: answer chk:pewe-orthogonality
1. Schur lemması gereğince her indirgenemez temsilin boyutu $1$'dir. Demek ki bu temsil bir $G \to U(1)$ homomorfizmasıdır ve teorem, farklı $G \to U(1)$ homomorfizmalarının $L^2(G)$'de ortonormal olduğunu söyler.
2. $1$ sabiti aşikâr temsilin katsayısıdır ve $\varphi$ ona ortogonaldir.
3. $3$ sayısı, doğal sayıların karelerinin toplamı olarak yalnızca $1 + 1 + 1$ biçiminde yazılır. Demek ki $U$'nun üç indirgenemez parçası vardır ve bunların hiçbir ikisi izomorf değildir.
:::

::: answer chk:pewe-convolution
1. Değeri $\int_G h \, dg$ olan sabit fonksiyondur.
2. Her noktanın ölçüsü $\frac1N$'dir, dolayısıyla $(T_kh)(g) = \frac1N \cdot N \cdot h(g) = h(g)$'dir. Demek ki $T_k$ birim dönüşümdür. $L^2(G)$ uzayının boyutu sonlu olan $N$'dir ve orada her doğrusal dönüşüm kompakttır.
3. $(\chi_V * h)(g) = \int \chi_V(gy^{-1})\,h(y) \, dy$ ve $(h * \chi_V)(g) = \int h(y)\,\chi_V(y^{-1}g) \, dy$'dir. $gy^{-1}$ ve $y^{-1}g$ elemanları eşleniktir, çünkü $y(y^{-1}g)y^{-1} = gy^{-1}$'dir. Demek ki $\chi_V$'nin ikisindeki değeri aynıdır.
:::

::: answer chk:pewe-theorem
1. $f_j$'nin sürekli olduğunu gösteren $f_j = \lambda_j^{-1}\,k * f_j$ formülünde ve $E_j$'nin sonlu boyutlu olmasında. $T_k$'nin çekirdeğinin boyutu sonsuz olabilir.
2. $\widehat G$ sonlu ise $\mathcal{R}(G)$, sonlu sayıda $\mathcal{M}(V)$ uzayının toplamıdır, dolayısıyla sonlu boyutludur. Ama teoremin 3. maddesi gereğince $G$'nin noktalarını ayırır. Sabitleri içeren ve $n$ noktayı ayıran bir fonksiyon cebiri bu noktalarda keyfî değerler alır. Demek ki boyutu, her $n$ için, en az $n$'dir.
3. $f$, $L^2(G)$'de yoğun olan $\mathcal{R}(G)$'ye ortogonaldir. Demek ki $\lVert f \rVert = 0$'dır. $f$ sürekli olduğundan ve boş olmayan açık kümelerin ölçüsü pozitif olduğundan $f = 0$'dır.
:::

::: answer chk:pewe-faithful
1. $m$'si tek sayı olanlar. $-I$ elemanı $(-1)^m$ ile etki eder, dolayısıyla $m$ çift sayı ise çekirdek $\{I\}$ değildir. $m$ tek sayı ise, elemanları $e^{\pm it}$ olan köşegen matrisin özdeğerleri $j = m, m - 2, \dots, -m$ olmak üzere $e^{ijt}$'dir. Bunların hepsi $1$ ise, $j = 1$ bulunduğundan $e^{it} = 1$'dir. $SU(2)$'nin her elemanı köşegen bir elemana eşleniktir, dolayısıyla çekirdek $\{I\}$'dir.
2. $(z, w)$, $\mathbb{C}^2$ üzerinde, elemanları $z$ ve $w$ olan köşegen matrisle etki etsin. Boyutu $1$ olan bir temsil bir $z^aw^b$ karakteridir. $(a, b) \ne (0, 0)$ için çekirdeği bütün $(e^{ibt}, e^{-iat})$'leri içerir, $(0, 0)$ için ise çekirdek bütün gruptur. Demek ki en küçük boyut $2$'dir.
3. Schur lemması gereğince merkezin her elemanı, mutlak değeri $1$ olan bir skalerle etki eder. Demek ki merkez, $U(1)$'in kapalı bir alt grubuna izomorftur. $U(1)$'dir ya da sonlu devirli bir gruptur.
:::

::: answer chk:pewe-plancherel
1. $f$ bir sınıf fonksiyonudur, dolayısıyla $\hat f(V)$, izi $\langle \chi_V, \chi_U \rangle$ olan bir skalerdir. Buradan $\hat f(U) = \frac1{d_U}I$ ve $V \ne U$ için $\hat f(V) = 0$'dır.
2. İndirgenemez temsiller $e^{imt}$'dir ve $\hat f(V)$, $c_m$ sayısıdır. Demek ki eşitlik $\frac1{2\pi}\int_0^{2\pi} |f|^2 \, dt = \sum_m |c_m|^2$ olduğunu, yani Parseval formülünü söyler.
3. $f$ sabittir. $\varphi$ fonksiyonlarının eşlenikleri, aşikâr olmayan bütün indirgenemez temsillerin katsayılarıdır. Demek ki $f$ bunların hepsine ortogonaldir ve serisinde yalnızca aşikâr temsilin terimi kalır. O zaman $L^2(G)$'de ve süreklilik gereğince her yerde $f = \int_G f \, dg$'dir.
:::

::: answer chk:pewe-unitary
1. $d_V = 1$ ile @ex:pewe-regular gereğince bir kez. Alt uzay sabit fonksiyonlardan oluşur.
2. Kutupsal koordinatlarda $f(r, \varphi - t) = e^{imt}f(r, \varphi)$'dir. Demek ki bunlar, $\int_0^\infty |h(r)|^2 \, r \, dr < \infty$ olan $f = h(r)\,e^{-im\varphi}$ fonksiyonlarıdır.
3. @eq:pewe-integrated içindeki, $\mu_G$'nin toplam kütlesinin sonlu olmasını gerektiren $G$ üzerindeki integralde ve $k$'ye bir temsil fonksiyonuyla yaklaşmada.
:::

::: answer chk:pewe-frobenius
1. Sayı $\dim V_m^T$'dir. $T$ grubu $V_m$ üzerinde, her biri bir kez olmak üzere, $m, m - 2, \dots, -m$ ağırlıklarıyla etki eder. $0$ ağırlığı ancak ve ancak $m$ çift sayı ise bulunur. Demek ki $m$'si çift sayı olan her $V_m$ bir kez bulunur, ötekiler bulunmaz. Bu doğrudur, çünkü $SU(2)/T = S^2$'dir.
2. $H$ bütün vektörleri sabit bırakır, dolayısıyla $V$, $d_V$ kez bulunur. Bu, sol ötelemeler için @ex:pewe-regular örneğidir.
3. Sabit kalan vektörlerin uzayının boyutu, $\chi_{2l}$'nin $D$ üzerindeki ortalamasıdır (@cor:pewe-characters). Bir yarım dönme için $\chi_{2l}(180^\circ) = (-1)^l$'dir. Demek ki sayı $\frac14(2l + 1 + 3(-1)^l)$'dir. $l = 0, 1, 2, 3, 4$ için bu $1, 0, 2, 1, 3$'tür.
:::

::: answer chk:pewe-random-walk
1. $\chi_{2l}(180^\circ) = (-1)^l$, dolayısıyla $r_l = \frac{(-1)^l}{2l + 1}$'dir. Mutlak değerler $90^\circ$'lik dönmelerinkiyle aynıdır. Demek ki yürüyüşün $B_n$ sayıları ve sınırları da aynıdır.
2. Yedi. $\frac12\sqrt{B_6} \approx 0.00206$ ve $\frac12\sqrt{B_7} \approx 0.00069$'dur.
3. $0$ ya da $1$. $g$'nin $N$ üzerindeki ortalaması $V^N$ üzerine ortogonal izdüşümdür. $N$ normal olduğundan bu uzay $G$ altında değişmezdir. Demek ki $\{0\}$ ya da $V$'dir.
:::

## Alıştırmalar

::: solution exr:pewe-circle
@ex:pewe-circle-coefficients gereğince indirgenemez temsiller, $m \in \mathbb{Z}$ olmak üzere $e^{imt}$'dir ve $\mathcal{M}(V) = \mathbb{C}e^{imt}$'dir. $U(1)$ üzerindeki sürekli fonksiyonlar, $2\pi$ periyotlu sürekli fonksiyonlardır ve $\int_G f \, dg = \frac1{2\pi}\int_0^{2\pi} f \, dt$'dir.

*Peter ve Weyl.* 1\. madde: $2\pi$ periyotlu her sürekli fonksiyon, trigonometrik polinomların düzgün limitidir. 2\. madde: bu polinomlar $L^2$'de yoğundur. 3\. madde: $0 < t < 2\pi$ ise bir $m$ için $e^{imt} \ne 1$'dir; $m = 1$ bir örnektir.

*Fourier serileri.* $e^{imt}$ fonksiyonları bir tam ortonormal sistemdir. $c_m = \frac1{2\pi}\int_0^{2\pi} f(t)\,e^{-imt} \, dt$ ile $L^2$'de $f = \sum_m c_me^{imt}$ ve $\lVert f \rVert^2 = \sum_m |c_m|^2$'dir. Bir $f * h$ evrişiminin katsayıları, $f$ ve $h$'nin katsayılarının çarpımlarıdır.

*Sınıf fonksiyonları.* Grup değişmelidir, dolayısıyla her fonksiyon bir sınıf fonksiyonudur. Sonuç, teoremle aynı şeyi söyler.
:::

::: solution exr:pewe-su2-entries
Matrisin iki $\varphi$, $\psi$ elemanı için $\overline{\varphi}\,\psi$'nin ortalaması gerekir. Farklı iki eleman için çarpım, işaret farkıyla, $\cos^2\eta$, $\sin^2\eta$ ya da $\cos\eta\sin\eta$ çarpı $e^{\pm 2i\xi}$, $e^{\pm 2i\zeta}$, $e^{\pm i\xi \pm i\zeta}$ fonksiyonlarından biridir. Örneğin $a$ ve $\bar a$ elemanları için $\bar a \cdot \bar a = \cos^2\eta \, e^{-2i\xi}$'dir ve $\bar a b = \cos\eta\sin\eta \, e^{i(\zeta - \xi)}$'dir. $\xi$ ya da $\zeta$ üzerinden integral $0$'dır. Bu, @eq:pewe-orthogonality ile uyuşur, çünkü farklı elemanlar için $\langle v', v \rangle\langle w, w' \rangle = 0$'dır.

Eşit elemanlar için ortalama şudur:
$$ \int_0^{\pi/2} \cos^2\eta\,\sin 2\eta \, d\eta = \int_0^{\pi/2} 2\cos^3\eta\,\sin\eta \, d\eta = \tfrac12 , \qquad \int_0^{\pi/2} \sin^2\eta\,\sin 2\eta \, d\eta = \tfrac12 . $$
Bu, $d_V = 2$ ile $1/d_V$'dir.
:::

::: solution exr:pewe-tensor
$v \otimes w$ tensörleri $V \otimes W$'yi gerer. Demek ki $\langle v \otimes w, g(v' \otimes w') \rangle = \langle v, gv' \rangle\langle w, gw' \rangle$ katsayıları $\mathcal{M}(V \otimes W)$'yi gerer. Bunlar, $V$ ve $W$'nin katsayılarının $\varphi\psi$ çarpımlarıdır. $\varphi \in \mathcal{M}(V)$ ve $\psi \in \mathcal{M}(W)$ fonksiyonları böyle katsayıların toplamlarıdır, dolayısıyla her $\varphi\psi$ çarpımı germenin içindedir.

$V = W = \mathbb{C}^2$ için uzay, $a$, $b$, $-\bar b$, $\bar a$ elemanlarından ikisinin çarpımlarının germesidir. Bunlar, işaret farkıyla, şu on fonksiyondur:
$$ a^2, \; b^2, \; \bar a^2, \; \bar b^2, \; ab, \; a\bar b, \; \bar ab, \; \bar a\bar b, \; a\bar a, \; b\bar b . $$
@eq:pewe-chi gereğince $V_1 \otimes V_1$'in karakteri $(2\cos\frac\theta2)^2 = 2 + 2\cos\theta = \chi_2 + \chi_0$'dır. Demek ki $V_1 \otimes V_1 \cong V_2 \oplus V_0$'dır ve $\mathcal{M}(V_1 \otimes V_1)$'in boyutu $9 + 1 = 10$'dur. Buradan on fonksiyonun bir taban olduğu çıkar. $1 = a\bar a + b\bar b$ sabiti, olması gerektiği gibi, germenin içindedir.
:::

::: solution exr:pewe-character-convolution
$\varphi = \chi_{V'}$ ile @eq:pewe-character-convolution, $\chi_V * \chi_V = \frac1{d_V}\chi_V$ ve $\widehat G$'de $V \ne V'$ için $\chi_V * \chi_{V'} = 0$ verir.

$f = \sum_V a_V\chi_V$ sonlu bir toplam olsun. O zaman $f * f = \sum_V \frac{a_V^2}{d_V}\chi_V$'dir. Karakterler bağımsızdır, dolayısıyla $f * f = f$ olması, her $V$ için $a_V^2 = d_Va_V$ olması demektir. Demek ki $a_V$, $0$ ya da $d_V$'dir. Çözümler, sonlu $F \subseteq \widehat G$ kümeleri üzerinden $\sum_{V \in F} d_V\chi_V$ toplamlarıdır.
:::

::: solution exr:pewe-abelian
$x, y \in G$ ve $c = xyx^{-1}y^{-1}$ olsun. Boyutu $1$ olan bir uzay üzerinde $x$ ve $y$ elemanları sayılarla etki eder, dolayısıyla $c$, $1$ ile etki eder. Buradan $c$ her indirgenemez temsil üzerinde birim dönüşüm olarak etki eder. @thm:pewe-peter-weyl teoreminin 3. maddesi gereğince $c = e$'dir, dolayısıyla $xy = yx$'tir.
:::

::: solution exr:pewe-finite
Her noktanın ölçüsü $\frac1N$'dir ve $L^2(G)$, $G$ üzerindeki bütün fonksiyonların uzayıdır. Boyutu $N$'dir. @thm:pewe-plancherel gereğince her $V \in \widehat G$ için $d_V^2$ elemanı olan bir tabanı vardır. Demek ki $\sum_V d_V^2 = N$'dir.

Sınıf fonksiyonu, her eşlenik sınıfı üzerinde sabit olan bir fonksiyondur. Demek ki sınıf fonksiyonlarının uzayının boyutu $c$'dir. @cor:pewe-class-functions gereğince $V \in \widehat G$ olan $\chi_V$ karakterleri onun bir tabanıdır. Demek ki $\widehat G$'nin $c$ elemanı vardır.

Üç nesnenin permütasyonlarının grubunun $N = 6$ elemanı ve üç sınıfı vardır: birim eleman, üç transpozisyon ve uzunluğu $3$ olan iki devir. $6$'yı pozitif üç doğal sayının karelerinin toplamı olarak yazmanın tek yolu $1 + 1 + 4$'tür. Demek ki boyutlar $1$, $1$ ve $2$'dir.
:::

::: solution exr:pewe-cp2
$SU(3)$ grubu polinomlar üzerinde $(gp)(z) = p(g^{-1}z)$ ile etki eder. $D = \sum_i \frac{\partial^2}{\partial z_i\partial\bar z_i}$ yazın. Bu, $\mathbb{R}^6 = \mathbb{C}^3$'ün Laplace operatörünün dörtte biridir, dolayısıyla üniter dönüşümlerle değişmelidir. Buradan $\mathcal{H}_k$'nin değişmez olduğu çıkar.

1\. $p = \sum c_{\alpha\beta}z^\alpha\bar z^\beta$ ve $q = \sum d_{\alpha\beta}z^\alpha\bar z^\beta$ için $[p, q] = \sum \alpha!\,\beta!\;\overline{c_{\alpha\beta}}\,d_{\alpha\beta}$ olsun. Bu, polinomlar üzerinde bir iç çarpımdır. Bu iç çarpım için $z_i$ ile çarpma, $\frac{\partial}{\partial z_i}$'nin adjointidir, çünkü $\varepsilon_i$, $i$ yerinde $1$ olan çoklu indis olmak üzere, $(\alpha_i + 1)\,\alpha! = (\alpha + \varepsilon_i)!$'dir. Aynısı $\bar z_i$ için geçerlidir. Demek ki $\mathcal{P}_{k-1}$'den $\mathcal{P}_k$'ye $|z|^2 = \sum_i z_i\bar z_i$ ile çarpma, $D \colon \mathcal{P}_k \to \mathcal{P}_{k-1}$'in adjointidir. Bu yüzden $D$'nin $\mathcal{H}_k$ çekirdeği, $|z|^2\mathcal{P}_{k-1}$'in $\mathcal{P}_k$'deki ortogonal tümleyenidir.

Üç değişkenli, derecesi $k$ olan $\binom{k+2}2$ tek terimli vardır, dolayısıyla $\dim\mathcal{P}_k = \binom{k+2}2^2$'dir. $|z|^2$ ile çarpma birebirdir. Demek ki
$$ \dim\mathcal{H}_k = \tbinom{k+2}2^2 - \tbinom{k+1}2^2 = \tfrac{(k+1)^2}4\big( (k + 2)^2 - k^2 \big) = (k + 1)^3 . $$

2\. $H$'nin elemanları, $A \in U(2)$ ve $(3, 3)$ yerinde $(\det A)^{-1}$ elemanı olan blok matrislerdir. $H$, $p \in \mathcal{P}_k$'yi sabit bıraksın. $p_{jl}$, $z_1, z_2, \bar z_1, \bar z_2$'nin, $z$'de derecesi $k - j$ ve $\bar z$'de derecesi $k - l$ olan bir polinomu olmak üzere $p = \sum_{j,l} p_{jl}\,z_3^j\bar z_3^l$ yazın. $A = e^{it}I$ olan eleman $(j, l)$ terimini $e^{-it((k-j) - (k-l))}e^{2it(j-l)} = e^{3it(j-l)}$ ile çarpar. Demek ki yalnızca $j = l$ olan terimler bulunur. $A \in SU(2)$ olan elemanlar $p_{jj}$'nin $SU(2)$ altında değişmez olduğunu gösterir. Bu grup her $|z_1|^2 + |z_2|^2 = r^2$ küresi üzerinde geçişlidir. Demek ki $p_{jj}$ yalnızca $r$'ye bağlıdır ve $2(k - j)$. dereceden homojendir. Buradan $p_{jj} = c_j\,(|z_1|^2 + |z_2|^2)^{k-j}$'dir. Tersine, $0 \le j \le k$ olan $k + 1$ tane $|z_3|^{2j}(|z_1|^2 + |z_2|^2)^{k-j}$ polinomunu $H$ sabit bırakır ve bunlar bağımsızdır.

3\. Bir $p \in \mathcal{P}_k$ polinomu $p(e^{it}z) = p(z)$ eşitliğini sağlar. Demek ki $S^5$ birim küresi üzerindeki değerleri $\mathbb{CP}^2$ üzerinde bir fonksiyondur, yani $L^2(G/H)$'deki $g \mapsto p(g\mathbf{e}_3)$ fonksiyonudur. $\mathcal{P}_k$'den fonksiyonlara bu dönüşüm birebir bir $G$-dönüşümüdür, çünkü $p$ homojendir ve $\mathbb{C}^3$ üzerinde $0$ olan bir polinom $0$'dır. $S^5$ üzerinde $|z|^2 = 1$'dir. 1\. adım gereğince $\mathcal{P}_k$'nin fonksiyonları $\mathcal{H}_0, \dots, \mathcal{H}_k$'ninkilerin toplamıdır.

$S^5$ üzerindeki $\mathcal{P}_k$ uzaylarının birleşimi, sabitleri ve eşlenikleri içeren bir cebirdir. $\mathbb{CP}^2$'nin noktalarını ayırır, çünkü birim bir $z$ vektörü için $z_i\bar z_j$ sayıları $\mathbb{C}z$ doğrusu üzerine izdüşümün elemanlarıdır. @thm:sw-complex gereğince $C(\mathbb{CP}^2)$'de, dolayısıyla $L^2(\mathbb{CP}^2)$'de yoğundur.

1\. adımdaki ayrışım $G$ altında değişmezdir ve $|z|^2$ değişmezdir. Demek ki $\dim\mathcal{H}_k^H = \dim\mathcal{P}_k^H - \dim\mathcal{P}_{k-1}^H = (k + 1) - k = 1$'dir. $\mathcal{H}_k$'nin her indirgenemez $W$ parçası $L^2(G/H)$'de bulunur, dolayısıyla @thm:pewe-frobenius gereğince $W^H \ne \{0\}$'dır. $\dim\mathcal{H}_k^H = 1$ olduğundan yalnız bir parça vardır ve $\mathcal{H}_k$ indirgenemezdir. $k \ne k'$ için boyutlar farklıdır, dolayısıyla $\mathcal{H}_k \not\cong \mathcal{H}_{k'}$'dür. Schur lemması gereğince $\mathcal{H}_k$'nin $\mathcal{H}_{k'}$'ye ortogonal izdüşümü $0$'dır. Demek ki uzaylar ikişer ikişer ortogonaldir.
:::

::: solution exr:pewe-random-angle
Bir adımın dağılımı eşleme altında değişmezdir. $\chi_{2l}$'nin ortalaması, açı üzerinden ortalamadır, dolayısıyla
$$ r_l = \frac1{2l + 1}\int_0^\pi \chi_{2l}(\theta)\,w(\theta) \, d\theta . $$
$w = \frac1\pi$ için $\chi_{2l}$'nin bütün $2\cos j\theta$ terimlerinin integrali $0$'dır. Demek ki $r_l = \frac1{2l + 1}$'dir. Bunlar, $90^\circ$'lik dönmelerin çarpanlarının mutlak değerleridir. Demek ki $B_n$ ve sınır aynıdır.

Bütün $l \ge 1$ için $r_l = 0$ olsun. $w_0 = (1 - \cos\theta)/\pi$ fonksiyonu, Haar ölçüsüne ait olduğundan, bu özelliği taşır. Demek ki bütün $l \ge 0$ için $\int \chi_{2l}w \, d\theta = \int \chi_{2l}w_0 \, d\theta$'dır. $\chi_0$ ve $\chi_{2l} - \chi_{2l-2} = 2\cos l\theta$ fonksiyonları $\cos\theta$'nın bütün polinomlarını gerer ve @cor:sw-trigonometric gereğince bunlar $[0, \pi]$ üzerindeki sürekli fonksiyonlar içinde yoğundur. Demek ki $w$ ve $w_0$ her sürekli fonksiyona aynı integrali verir ve hemen hemen her yerde $w = w_0$'dır. $l \ge 1$ olan bütün çarpanlar yalnızca $(1 - \cos\theta)/\pi$ yoğunluğu için $0$'dır. O zaman tek bir adımın dağılımı daha şimdiden $\mu_G$'dir.
:::

::: solution exr:pewe-countable
@cor:pewe-faithful gereğince $G$'yi $U(n)$'nin kapalı bir alt grubu olarak alabiliriz. $Q$, $g_{ij}$ ve $\overline{g_{ij}}$ elemanlarının, katsayılarının gerçek ve sanal kısımları rasyonel olan bütün polinomlarının kümesi olsun. Bu küme sayılabilirdir. Keyfî karmaşık katsayılı polinomlar, sabitleri ve eşlenikleri içeren ve $G$'nin noktalarını ayıran bir cebirdir. Demek ki @thm:sw-complex gereğince $C(G)$'de yoğundurlar. Elemanların mutlak değeri en çok $1$'dir. Demek ki katsayılardaki küçük bir değişiklik, polinomu maksimum normunda az değiştirir ve $Q$ da $C(G)$'de yoğundur.

@thm:rmk-cc-dense gereğince $C(G)$, $L^2(G)$'de yoğundur, dolayısıyla $Q$, $L^2(G)$'de yoğundur. $Q$'yu bir diziye dizin ve kendisinden önceki elemanların doğrusal bileşimi olan her elemanı atın. Sonra Gram ile Schmidt'in yöntemini uygulayın. Sonuç, germesi yoğun olan sayılabilir bir ortonormal sistemdir, dolayısıyla tamdır.
:::

::: solution exr:pewe-infinite-torus
$G$'nin bir elemanı, $S^1$'de bir $z = (z_1, z_2, \dots)$ dizisidir. $m = (m_1, \dots, m_r) \in \mathbb{Z}^r$ için $\chi_m(z) = z_1^{m_1} \cdots z_r^{m_r}$ fonksiyonu sürekli bir $G \to U(1)$ homomorfizmasıdır. Böyle fonksiyonların çarpımları ve eşlenikleri yine bu türdendir ve bu fonksiyonlar $G$'nin noktalarını ayırır. Demek ki germeleri @thm:sw-complex gereğince $C(G)$'de, dolayısıyla $L^2(G)$'de yoğundur.

$G$ değişmelidir, dolayısıyla her indirgenemez temsilin boyutu $1$'dir. Bunlardan biri hiçbir $\chi_m$'ye izomorf olmasaydı, karakteri bütün $\chi_m$'lere ortogonal olurdu ve $0$ olurdu. Bu bir çelişkidir. Demek ki $\widehat G$, bütün $r$'ler için $\chi_m$'lerin kümesidir.

Sonlu boyutlu bir $V$ temsili, sonlu sayıda $\chi_m$'nin toplamıdır. Demek ki öyle bir $r$ vardır ki $V$ üzerinde yalnızca $z_1, \dots, z_r$ koordinatları etki eder. $z_{r+1} = -1$ olan ve öteki bütün koordinatları $1$ olan eleman birim dönüşüm olarak etki eder. Demek ki $V$ sadık değildir.
:::

::: solution exr:pewe-even
$\varphi$, $SO(3)$'ün bir $V$ temsilinin bir katsayısı ise $\varphi \circ \rho$, $SU(2)$'nin $\rho$ aracılığıyla $V$ üzerindeki temsilinin bir katsayısıdır. $\rho(-g) = \rho(g)$ olduğundan çift fonksiyondur. $\rho$ örten olduğundan dönüşüm birebirdir.

$\psi \in \mathcal{R}(SU(2))$ çift fonksiyon olsun ve $\psi_m \in \mathcal{M}(V_m)$ ile $\psi = \sum_m \psi_m$ yazın. $-I$, $V_m$ üzerinde $(-1)^m$ ile etki ettiğinden $\psi_m(-g) = (-1)^m\psi_m(g)$'dir. Demek ki $0 = \psi(g) - \psi(-g) = 2\sum_{m \text{ tek sayı}} \psi_m(g)$'dir. $\psi_m$'ler ikişer ikişer ortogonaldir, dolayısıyla $m$ tek sayı ise $\psi_m = 0$'dır. $m$ çift sayı ise $V_m$ temsili $SO(3)$'ün bir temsilinden gelir, dolayısıyla $\varphi_m \in \mathcal{R}(SO(3))$ olmak üzere $\psi_m = \varphi_m \circ \rho$'dur. Buradan $\psi = \big( \sum_m \varphi_m \big) \circ \rho$'dur.

Aynı biçimde $\mathcal{R}(SU(2))$'deki, tek olan bir fonksiyon, $m$'si tek sayı olan $V_m$'lerin katsayılarının bir toplamıdır ve bütün bu katsayılar tek fonksiyondur. Demek ki tam olarak $m$'si tek sayı olan, yani boyutu çift sayı olan $V_m$'ler bulunur.
:::

::: solution exr:pewe-limit
@lem:pewe-small-kernel gereğince her $j \ge 1$ için, çekirdeği $e$ merkezli $\frac1j$ yarıçaplı yuvarın içinde kalan bir $U_j$ temsili vardır. $N_j$, $U_1 \oplus \dots \oplus U_j$'nin çekirdeği olsun. Bunlar $N_j \supseteq N_{j+1}$ olan kapalı normal alt gruplardır ve $\bigcap_j N_j = \{e\}$'dir. Değişmez bir iç çarpımla, $G/N_j$'den üniter bir gruba birebir ve sürekli bir homomorfizma elde ederiz. $G/N_j$ kompakttır, dolayısıyla bu, kapalı bir alt grup ve kompakt bir Lie grubu olan görüntüsü üzerine bir homeomorfizmadır (@thm:gsub-closed-subgroup).

$L$, alıştırmadaki dizilerin grubu olsun; onu $G/N_j$ gruplarının çarpımının bir alt uzayı olarak alırız. $\Phi(g) = (gN_1, gN_2, \dots)$ dönüşümü $L$'ye giden sürekli bir homomorfizmadır. Çekirdeği $\bigcap_j N_j = \{e\}$'dir, dolayısıyla $\Phi$ birebirdir.

$\Phi$ örtendir: $(x_j) \in L$ olsun. Her $x_j$, $N_j$'nin bir yan kümesidir, dolayısıyla $G$'nin boş olmayan kompakt bir alt kümesidir. $x_{j+1}$'in $x_j$'ye gitmesi $x_{j+1} \subseteq x_j$ demektir. Demek ki $x_1 \supseteq x_2 \supseteq \cdots$ boş olmayan kompakt kümelerdir ve kesişimleri bir $g$ içerir. O zaman bütün $j$'ler için $gN_j = x_j$'dir.

Demek ki $\Phi$, kompakt bir uzaydan bir Hausdorff uzayına giden sürekli, birebir örten bir dönüşümdür. Tersi süreklidir.
:::

::: solution exr:pewe-uniform
Dizi düzgün dağılımlı olsun ve $\varphi$, aşikâr olmayan indirgenemez bir temsilin bir katsayısı olsun. O zaman $\varphi$ sabitlere ortogonal olduğundan $\int_G \varphi \, dg = 0$'dır. Demek ki $\varphi(x_n)$'nin ortalamaları $0$'a yakınsar.

Tersine, bütün bu $\varphi$'ler için ortalamalar $0$'a yakınsasın. $1$ sabiti için bütün ortalamalar $1$'dir. Her $\psi \in \mathcal{R}(G)$, $1$'in ve bu türden $\varphi$ fonksiyonlarının doğrusal bileşimidir, dolayısıyla $\frac1N\sum_{n \le N} \psi(x_n) \to \int_G \psi \, dg$'dir. $f \in C(G)$ ve $\varepsilon > 0$ için $\lVert f - \psi \rVert_\infty \le \varepsilon$ olan bir $\psi \in \mathcal{R}(G)$ seçin (@thm:pewe-peter-weyl). O zaman
$$ \Big| \frac1N\sum_{n \le N} f(x_n) - \int_G f \, dg \Big| \le 2\varepsilon + \Big| \frac1N\sum_{n \le N} \psi(x_n) - \int_G \psi \, dg \Big| , $$
ve büyük $N$ için sağ taraf $3\varepsilon$'dan küçüktür.

$x = e^{i\alpha} \in U(1)$ ve $m \ne 0$ için $x^{mn}$'nin ortalamaları gerekir. $x^m \ne 1$ ise $\big| \sum_{n \le N} x^{mn} \big| \le 2/|x^m - 1|$'dir ve ortalamalar $0$'a yakınsar. $x^m = 1$ ise bütün ortalamalar $1$'dir. Demek ki $x, x^2, x^3, \dots$, ancak ve ancak $x$ bir birim kök değilse, yani $\frac\alpha{2\pi}$ irrasyonel ise düzgün dağılımlıdır.
:::

::: solution exr:pewe-dense
1\. $x$'in kuvvetleri birbiriyle değişmelidir. Yoğun olsalardı, süreklilik gereğince $SU(2)$'nin bütün elemanları birbiriyle değişmeli olurdu. Ama $ij = k$ ve $ji = -k$'dir.

2\. $(3 + 4i)^2 = -7 + 24i = (3 + 4i) + 5(-2 + 4i)$'dir. $u$'nun koordinatları tam sayı olmak üzere $(3 + 4i)^n = (3 + 4i) + 5u$ olsun. O zaman
$$ (3 + 4i)^{n+1} = (3 + 4i)^2 + 5u(3 + 4i) = (3 + 4i) + 5\big( -2 + 4i + u(3 + 4i) \big) . $$
Demek ki tümevarımla, $n \ge 1$ olan bütün $(3 + 4i)^n - (3 + 4i)$'lerin koordinatları $5$'e bölünür. $n \ge 1$ ile $a^n = 1$ olsaydı, $(3 + 4i)^n = 5^n$'nin koordinatları $5$'e bölünürdü, $3 + 4i$'ninkiler de bölünürdü. Bu yanlıştır.

Demek ki $a = e^{i\alpha}$ bir birim kök değildir. @exr:pewe-uniform gereğince kuvvetleri $C_i = \{\cos t + i\sin t\}$ çemberi üzerinde düzgün dağılımlıdır, dolayısıyla orada yoğundur. $i$ yerine $j$ ile aynı hesap, $b$'nin kuvvetlerinin $C_j = \{\cos t + j\sin t\}$'de yoğun olduğunu gösterir.

$H$, $n \in \mathbb{Z}$ olan $a^n$ ve $b^n$ kuvvetlerinin bütün çarpımlarının kümesinin kapanışı olsun. Bu küme bir alt gruptur, dolayısıyla $H$ kapalı bir alt gruptur ve bir Lie grubudur (@thm:gsub-closed-subgroup). $C_i$ ve $C_j$'yi içerir. Demek ki Lie cebiri $i$ ve $j$'yi, ayrıca $[i, j] = ij - ji = 2k$'yi içerir. Bu, $SU(2)$'nin Lie cebirinin tamamıdır, dolayısıyla $H$, $1$'in bir komşuluğunu içerir. Buradan $H$ açıktır. $H$ kapalıdır da ve $SU(2) = S^3$ bağlantılıdır. Demek ki $H = SU(2)$'dir. $a^{-1}$ ve $b^{-1}$ pozitif kuvvetlerin limitleri olduğundan negatif kuvvetler gerekli değildir.
:::

::: solution exr:pewe-tannaka
*Adım 1: toplamlar ve sabit kalan vektörler.* $V$ ve $V'$'nün $V \oplus V'$'ye içerme dönüşümleri $G$-dönüşümleridir. Demek ki $u_{V \oplus V'} = u_V \oplus u_{V'}$'dür. Her $g \in G$, $W$ üzerinde birim dönüşüm olarak etki ediyorsa her $w \in W$ bir $\mathbb{C} \to W$, $c \mapsto cw$ $G$-dönüşümü verir. Demek ki $u_Ww = w$ ve $u_W = I$'dır.

*Adım 2: $u_V$ üniterdir.* $V$ üzerinde değişmez bir iç çarpım seçin. $s(\bar v \otimes w) = \langle v, w \rangle$ olan $s \colon \overline V \otimes V \to \mathbb{C}$ dönüşümü doğrusaldır ve bir $G$-dönüşümüdür. Demek ki
$$ \langle u_Vv, u_Vw \rangle = s\big( u_{\overline V}\bar v \otimes u_Vw \big) = s\big( u_{\overline V \otimes V}(\bar v \otimes w) \big) = u_{\mathbb{C}}\,s(\bar v \otimes w) = \langle v, w \rangle . $$

*Adım 3: bir $g$ için $u_V = \rho(g)$'dir.* Burada $\rho \colon G \to U(V)$ temsildir. $K = \rho(G)$ ve $u = u_V$ olsun ve $u \notin K$ olduğunu varsayın. O zaman $K$ ve $Ku$, $U(V)$'nin ayrık kompakt alt kümeleridir. $K$ üzerinde $0$, $Ku$ üzerinde $1$ olan fonksiyon $K \cup Ku$ üzerinde süreklidir. @thm:sw-complex gereğince matris elemanlarının ve eşleniklerinin, $K$ üzerinde $|F| \le \frac14$ ve $Ku$ üzerinde $|F - 1| \le \frac14$ olan bir $F$ polinomu vardır.

@prop:pewe-algebra önermesinin ispatındaki gibi, $V$ ve $\overline V$'nin kopyalarının tensör çarpımlarının ve aşikâr $\mathbb{C}$ temsillerinin öyle bir $W$ toplamı ve öyle $p, q \in W$ vardır ki
$$ F(x) = \langle p, x_Wq \rangle \qquad \text{şu elemanların her biri için: } x \in U(V) . $$
Burada $x_W$, $V$ üzerinde $x$'ten, $\overline V$ üzerinde $\bar x$'ten ve $\mathbb{C}$ üzerinde $1$'den elde ettiğimiz, $W$ üzerindeki dönüşümdür. $x = \rho(g)$ için bu $g|_W$'dir. $x = u$ için, varsayımlar ve Adım 1 gereğince, $u_W$'dir. Demek ki $x = \rho(g)u$ için $g|_Wu_W$'dir.

$P = \int_G g|_W \, dg$ ortalaması, sabit kalan vektörlerin $W^G$ uzayı üzerine izdüşümdür ve bir $G$-dönüşümüdür. Demek ki $Pu_W = u_WP$'dir ve Adım 1 gereğince $u_WP = P$'dir. Buradan
$$ \int_G F(\rho(g)u) \, dg = \langle p, Pu_Wq \rangle = \langle p, Pq \rangle = \int_G F(\rho(g)) \, dg . $$
Sol tarafın $1$'e uzaklığı en çok $\frac14$, sağ tarafın $0$'a uzaklığı en çok $\frac14$'tür. Bu bir çelişkidir. Demek ki $u_V \in \rho(G)$'dir.

*Adım 4: bütün $V$'ler için aynı $g$.* Her $V$ için $K_V$, $g|_V = u_V$ olan bütün $g \in G$'lerin kümesi olsun. Kapalıdır ve Adım 3 gereğince boş değildir. Adım 1 gereğince $K_{V_1} \cap \dots \cap K_{V_r} = K_{V_1 \oplus \dots \oplus V_r}$'dir, dolayısıyla bu kümelerden seçilen herhangi sonlu sayıda kümenin ortak bir noktası vardır. $G$ kompakt olduğundan hepsinin ortak bir $g$ noktası vardır. O zaman bütün $V$'ler için $u_V = g|_V$'dir.

*Teklik.* $g$ ve $g'$ bu özelliği taşıyorsa $g^{-1}g'$ her $V$ üzerinde birim dönüşüm olarak etki eder. Demek ki @thm:pewe-peter-weyl teoreminin 3. maddesi gereğince $g = g'$'dür.
:::

::: solution exr:pewe-planes
$h$ bir adım ve $T = \operatorname{tr} h = n - 2a$ olsun. $h$'yi $O(n)$'nin bir elemanıyla eşlersek $h$'nin dağılımı değişmez. $n \ge 10$ alırız.

1\. $h$'nin $\mathbb{C}^n$ üzerindeki ortalaması $O(n)$ ile değişmelidir. Elemanları $\pm 1$ olan bütün köşegen matrislerle değişmeli olan bir matris köşegendir. Permütasyon matrisleriyle de değişmeli ise bir skalerdir. Demek ki ortalama, $r_1 = 1 - \frac{2a}n$ ile $r_1I$'dır. Adımlar bağımsızdır, dolayısıyla çarpımın ortalaması $r_1^mI$'dır ve bunun $nr_1^m$ izi $T_m$'nin ortalamasıdır.

2\. $\mathbb{C}^n \otimes \mathbb{C}^n$'yi $n \times n$ $X$ matrisleriyle özdeşleştirin; burada $h$, $hXh^{\top}$ ile etki eder. Bu etkinin izi $T^2$'dir. Değişmez üç parça $\mathbb{C}I$, çarpık simetrik matrislerin $\Lambda$ uzayı ve izi $0$ olan simetrik matrislerin $S$ uzayıdır. $Q$, $h$'nin etkisinin ortalaması olsun.

*$Q$, $\Lambda$ üzerinde bir skalerdir.* Elemanları $\varepsilon_i = \pm 1$ olan köşegen matris $E_{ij} - E_{ji}$'yi $\varepsilon_i\varepsilon_j$ ile çarpar. $\varepsilon$'un bu fonksiyonları, farklı $i < j$ çiftleri için farklıdır. Demek ki $Q$ bu tabanda köşegendir. Permütasyon matrisleri tabanı işaret farkıyla permüte eder, dolayısıyla bütün köşegen elemanlar eşittir.

*$Q$, $S$ üzerinde bir skalerdir.* Aynı biçimde $Q$, $i < j$ olan $E_{ij} + E_{ji}$'lerin germesi üzerinde bir $s$ skaleridir. İlk iki koordinatın düzleminde $45^\circ$'lik dönme $E_{11} - E_{22}$'yi $E_{12} + E_{21}$'e götürür. Demek ki $E_{11} - E_{22}$ üzerinde de $Q = s$'dir ve permütasyonlarla her $E_{ii} - E_{jj}$ üzerinde de böyledir. Bu matrisler, izi $0$ olan köşegen matrisleri gerer.

*Skalerler.* $h$'nin özdeğerleri $e^{i\theta}$, $e^{-i\theta}$ ve $n - 2$ kez $1$'dir. $\Lambda$ ve $S$ üzerindeki izler, iki özdeğerin çarpımlarının toplamlarıdır. $d_\Lambda = \frac{n(n-1)}2$ ve $d_S = \frac{(n-1)(n+2)}2$ ile bunlar $d_\Lambda - 2(n - 2)a$ ve
$$ d_S - 2(1 - \cos 2\theta) - 2(n - 2)a = d_S - 2a(n + 2 - 2a) , $$
sayılarıdır, çünkü $1 - \cos 2\theta = 2\sin^2\theta = 2a(2 - a)$'dır. Demek ki skalerler
$$ r_\Lambda = 1 - \frac{4a(n - 2)}{n(n - 1)} , \qquad r_S = 1 - \frac{4a(n + 2 - 2a)}{(n - 1)(n + 2)} , $$
sayılarıdır ve $T_m^2$'nin ortalaması $1 + d_\Lambda r_\Lambda^m + d_Sr_S^m$'dir.

3\. *Varyans için bir sınır.* $r_1^2 = 1 - \frac{4a}n + \frac{4a^2}{n^2}$ ve $0 < a \le 2$'dir. Bir hesap şunları verir:
$$ r_\Lambda - r_1^2 = \frac{4a}{n(n - 1)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} , \qquad r_S - r_1^2 = -\frac{4a}{n(n - 1)} + \frac{8a^2}{(n - 1)(n + 2)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} . $$
$n \ge 10$ için $r_1$, $r_\Lambda$ ve $r_S$ sayıları pozitiftir. Demek ki hem $r_\Lambda^m$ hem $r_S^m$ en çok şudur:
$$ r_1^{2m}\Big( 1 + \frac{16}{n^2r_1^2} \Big)^m \le r_1^{2m}\exp\Big( \frac{16m}{n^2r_1^2} \Big) . $$
$m \le \frac{n\log n}{2a}$ olduğundan, $n \to \infty$ iken üs $0$'a yakınsar. $M_n = nr_1^m$, $T_m$'nin ortalaması olsun. $d_\Lambda + d_S = n^2 - 1$ olduğundan $T_m$'nin varyansı, $\delta_n \to 0$ ile, en çok $1 + \delta_nM_n^2$'dir.

*Ortalama.* $\log M_n = \log n + m\log(1 - \frac{2a}n) = \log n - \frac{2am}n + O(\frac m{n^2})$'dir. $m$'nin seçimi gereğince bu $c$'ye yakınsar. Demek ki $M_n \to e^c$'dir.

*Haar ölçüsü.* Dağılımı bu olan rastgele $g \in SO(n)$ için, iki yerinde $-1$ olan bir köşegen matrisle soldan çarpın. Bu, $g_{ii}$'nin ortalamasının $0$ olduğunu, $i \ne j$ için $g_{ii}g_{jj}$'ninkinin de $0$ olduğunu gösterir. $g_{ii}^2$'nin ortalaması $\frac1n$'dir. Demek ki izin ortalaması $0$, varyansı $1$'dir.

*Test.* $A$, izi $\frac12M_n$'den büyük olan dönmelerin kümesi olsun. Chebyshev eşitsizliği gereğince $\mu_{SO(n)}(A) \le 4/M_n^2$'dir. $T_m \le \frac12M_n$ olmasının olasılığı en çok $4(1 + \delta_nM_n^2)/M_n^2$'dir. Demek ki uzaklık en az $1 - \frac8{M_n^2} - 4\delta_n$'dir ve bu $1 - 8e^{-2c}$'ye yakınsar.
:::

::: solution exr:pewe-sixty
@eq:pewe-chi gereğince $(2l + 1)r_l = \sin((2l + 1)30^\circ)/\sin 30^\circ$'dir. Bu sayılar $6$ periyoduyla yinelenir: $1, 2, 1, -1, -2, -1$. Demek ki $l = 0, \dots, 11$ için çarpanlar şunlardır:
$$ 1, \; \tfrac23, \; \tfrac15, \; -\tfrac17, \; -\tfrac29, \; -\tfrac1{11}, \; \tfrac1{13}, \; \tfrac2{15}, \; \tfrac1{17}, \; -\tfrac1{19}, \; -\tfrac2{21}, \; -\tfrac1{23} . $$
$n = 1$ için $B_1 = \sum_{l \ge 1} ((2l + 1)r_l)^2$ toplamı sonsuzdur ve sınır yoktur. `Bound` fonksiyonu öteki değerleri verir:

| $n$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\frac12\sqrt{B_n}$ | $0.7566$ | $0.4483$ | $0.2965$ | $0.1975$ | $0.1317$ | $0.0878$ | $0.0585$ | $0.0390$ | $0.0260$ |

Demek ki sınıra göre uzaklık $9$ dönmeden sonra en çok $0.05$'tir. $90^\circ$'lik dönmelerle sınır üç dönmeden sonra $0.0606$, dört dönmeden sonra $0.0190$'dır, dolayısıyla dört dönme yeter. Bunun nedeni $r_1$ çarpanıdır: $60^\circ$ için $\frac23$, $90^\circ$ için $\frac13$'tür.
:::

::: solution exr:pewe-lean
$g$ ile birlikte $hg$ de $G$'nin bütün elemanlarını dolaştığından, her $h \in G$, $s = \sum_g \rho(g)v$ toplamını sabit bırakır. Demek ki $s = 0$ ve $\sum_g f(\rho(g)v) = f(s) = 0$'dır. $V$ indirgenemez ve aşikâr olmayan bir temsil ve $f(w) = \langle u, w \rangle$ ise bu, $\langle u, gv \rangle$ matris katsayısının ortalamasının $0$ olduğunu söyler.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.RepresentationTheory.Basic

example {G V : Type*} [Group G] [Fintype G] [AddCommGroup V] [Module ℂ V]
    (ρ : Representation ℂ G V) (h0 : ∀ w, (∀ g, ρ g w = w) → w = 0)
    (f : V →ₗ[ℂ] ℂ) (v : V) : ∑ g, f (ρ g v) = 0 := by
  have h : ∑ g, ρ g v = 0 := by
    apply h0
    intro k
    rw [map_sum, ← Equiv.sum_comp (Equiv.mulLeft k) (fun g => ρ g v)]
    simp [map_mul]
  rw [← map_sum, h, map_zero]
```
:::
