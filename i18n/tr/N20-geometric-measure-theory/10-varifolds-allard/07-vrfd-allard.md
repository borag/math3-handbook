---
title: Allard teoremi
source: content/N20-geometric-measure-theory/10-varifolds-allard/07-vrfd-allard.md
source_hash: "924ba56c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son kısımdaki $f$ Lipschitz fonksiyonu neredeyse harmoniktir. Harmonik bir fonksiyonun $0$'da bir teğet düzlemi vardır ve $0$ yakınında fonksiyon bu düzlemden ikinci mertebeden bir hızla ayrılır. Bu yüzden varifoldun küçük bir yuvardaki fazlalığı, biraz farklı bir düzleme göre, çok daha küçüktür. Bu adım yinelenebilir ve ispatın tamamı budur. İzlenen şema, N11, Kısım 12.7'de eliptik sistemlerin kısmi düzenliliği için kullanılan şemadır.

## Fonksiyon neredeyse harmoniktir

::: lemma lem:vrfd-nearly-harmonic (Neredeyse harmonik) {lean="none: Mathlib has no varifolds"}
$V$, $E$, $D$ ve $f$, $r = 1$ ve $L = 1$ ile @lem:vrfd-lipschitz-approximation içindeki gibi olsun. Öyle bir $C = C(n, m)$ vardır ki her $e \in T^\perp$ birim vektörü ve her $\zeta \in C_c^1(D)$ için şu geçerlidir:
$$ \Big| \int_D \nabla (f \cdot e) \cdot \nabla \zeta \, dz \Big| \le C (E + \Lambda) \sup |\nabla \zeta| . $$ {#eq:vrfd-nearly-harmonic}
:::

::: proof
$\chi \in C_c^1(T^\perp)$ fonksiyonu $|w| \le \frac18$ için $1$, $|w| \ge \frac{3}{16}$ için $0$ olsun. $X(y) = \zeta(P_T y) \chi(P_{T^\perp} y) e$ alanının $Z$ içinde kompakt desteği vardır. @lem:vrfd-lipschitz-approximation içindeki madde 4 gereğince $M \cap Z$ yakınında $\chi = 1$ olur. Orada $DX = e \otimes \nabla \zeta$ ve $\nabla \zeta \in T$ olduğundan şu elde edilir:
$$ \operatorname{div}_S X = \nabla \zeta \cdot P_S e = \nabla \zeta \cdot (P_S - P_T) e . $$ {#eq:vrfd-vertical-field}

*İyi küme üzerinde.* Hemen her $y \in G$ noktasında düzlem, $A = Df(P_T y)$ olmak üzere $S = \{ v + Av \}$ düzlemidir. $P_S e$'nin $T$ içindeki parçası $(1 + A^T A)^{-1} A^T e$ vektörüdür: $e - v - Av$ vektörünü $S$'ye ortogonal yapan $v$ vektörü $A^T e = v + A^T A v$ eşitliğini sağlar. Grafiğin alan elemanı $\sqrt{\det(1 + A^T A)}$ olur. $|A|$ sınırlı olduğundan $\sqrt{\det(1 + A^T A)} \, (1 + A^T A)^{-1}$ matrisinin birim matristen farkı en çok $C |A|^2$ kadardır. Ayrıca $A^T e = \nabla(f \cdot e)$ olur. Katlılık $1$'dir, dolayısıyla
$$ \Big| \int_{G \times \mathbf{G}(n, m)} \operatorname{div}_S X \, dV - \int_{D \cap P_T(G)} \nabla (f \cdot e) \cdot \nabla \zeta \, dz \Big| \le C \sup |\nabla \zeta| \int_D |Df|^2 \, dz \le C E \sup |\nabla \zeta| $$
kestirimi @eq:vrfd-energy gereğince geçerlidir.

*Geri kalan üzerinde.* $Z \setminus G$ üzerinde @eq:vrfd-vertical-field ile verilen integrant en çok $C |\nabla \zeta|$ olur, $D \setminus P_T(G)$ üzerinde ise $|\nabla (f \cdot e)| \le 1$ olur. Her iki kümenin de ölçüsü en çok $C E$'dir. Bu yüzden $\int_D \nabla(f \cdot e) \cdot \nabla \zeta \, dz$ ile $\delta V(X)$ arasındaki fark en çok $C E \sup |\nabla \zeta|$ kadardır. Son olarak $|\delta V(X)| \le \Lambda \int |X| \, d\lVert V \rVert \le C \Lambda \sup |\zeta| \le C \Lambda \sup |\nabla \zeta|$ olur.
:::

Sonraki ispatlar, harmonik fonksiyonlar hakkında N9'daki sonuçları kullanır. $m = 1$ için harmonik fonksiyonlar afindir ve bu sonuçlar açıktır.

::: lemma lem:vrfd-harmonic-approximation (Harmonik yaklaşım) {lean="none: a compactness argument in a Sobolev space of a disc, which Mathlib does not have in 2026"}
$D$, $\mathbb{R}^m$ içinde açık bir disk ve $k \ge 1$ olsun. Her $\tau > 0$ için aşağıdaki özelliği taşıyan bir $\kappa > 0$ vardır. $u \colon D \to \mathbb{R}^k$ Lipschitz olsun, $\int_D |Du|^2 \le 1$ ve şu koşul sağlansın:
$$ \Big| \int_D \nabla u_i \cdot \nabla \zeta \, dz \Big| \le \kappa \sup |\nabla \zeta| \qquad \text{şunların hepsi için: } \zeta \in C_c^1(D) , \ i \le k . $$ {#eq:vrfd-almost-weak}
O zaman $\int_D |Dh|^2 \le 1$ ve $\int_D |u - h|^2 \le \tau$ olacak şekilde harmonik bir $h \colon D \to \mathbb{R}^k$ fonksiyonu vardır.
:::

::: proof
Bir $\tau$ için böyle bir $\kappa$ olmadığını varsayalım. O zaman $\kappa = \frac1j$ ile @eq:vrfd-almost-weak koşulunu sağlayan ama böyle bir $h$'si olmayan $u_j$ fonksiyonları vardır. $u_j$'den bir sabit çıkaralım, öyle ki $D$ üzerindeki ortalaması $0$ olsun; bununla bir şey kaybetmeyiz, çünkü bu sabiti $h$'ye yeniden ekleyebiliriz. @cor:esm-sobolev-poincare gereğince fonksiyonlar $W^{1,2}(D)$ içinde sınırlıdır ve @thm:esm-rellich-kondrachov gereğince bir alt dizi $L^2(D)$ içinde bir $h$ fonksiyonuna yakınsar. $\varphi \in C_c^\infty(D)$ için şu geçerlidir:
$$ \int_D h_i \, \Delta \varphi \, dz = \lim_j \int_D u_{j,i} \, \Delta \varphi \, dz = - \lim_j \int_D \nabla u_{j,i} \cdot \nabla \varphi \, dz = 0 . $$
@thm:plp-weyl gereğince $h$'yi bir sıfır kümesi üzerinde değiştirerek harmonik yapabiliriz. Matris değerli bir $g \in C_c^\infty(D)$ fonksiyonu için, limitin her iki tarafında kısmi integrasyonla, $\int_D Dh : g = \lim_j \int_D Du_j : g \le (\int_D |g|^2)^{1/2}$ olur. Dolayısıyla $\int_D |Dh|^2 \le 1$ olur. Büyük $j$ için $h$ fonksiyonu $\int_D |u_j - h|^2 \le \tau$ eşitsizliğini sağlar, bu bir çelişkidir.
:::

@fig:vrfd-harmonic minimal bir grafiği harmonik bir fonksiyonla karşılaştırır.

::: figure fig:vrfd-harmonic {fig=n20-vrfd-harmonic width=0.95}
(a) Grafiği minimal bir yüzey olan $u = \log \frac{\cos x_2}{\cos x_1}$ fonksiyonu, yarıçapı $1.3$ olan bir diskin bir çapı boyunca. Kesikli eğri, çember üzerinde aynı değerleri alan harmonik fonksiyondur. (b) Diskin üç büyüklüğü için iki fonksiyonun farkı. Bu fark, fonksiyonların kendisinden çok daha hızlı azalır.
:::

## Fazlalık azalır

::: theorem thm:vrfd-decay (Fazlalığın azalması) {lean="none: Mathlib has no varifolds"}
$0 < \alpha < 1$ olsun. Yalnızca $n, m, \alpha$'ya bağlı olan ve aşağıdaki özelliği taşıyan $\theta \in (0, \frac{1}{16}]$, $\delta > 0$, $K \ge 1$ ve $C$ sayıları vardır. $V$, $B(x, r)$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir integral varifold olsun, $x$ noktası $\lVert V \rVert$'nin desteğinde bulunsun ve $\Lambda r \le \delta$, $\lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m$ ve $E(x, r, T) \le \delta$ olsun. Şöyle yazalım:
$$ \Phi(x, r, T) = E(x, r, T) + K (\Lambda r)^2 . $$ {#eq:vrfd-phi}
O zaman şunları sağlayan bir $T' \in \mathbf{G}(n, m)$ vardır:
$$ \Phi(x, \theta r, T') \le \theta^{2\alpha} \, \Phi(x, r, T) , \qquad |P_{T'} - P_T| \le C \, \Phi(x, r, T)^{1/2} . $$ {#eq:vrfd-decay}
:::

$E(x, r, T) \ge K (\Lambda r)^2$ ise $E(x, \theta r, T') \le 2 \theta^{2\alpha} E(x, r, T)$ olur. Fazlalık bundan küçükse büyüyebilir, ama $2 K (\Lambda r)^2$'nin altında kalır; bu sayının kendisi de $r^2$ ile azalır. Durağan bir varifold için fazlalık her adımda $\theta^{2\alpha}$ çarpanıyla azalır.

::: proof
$x = 0$ ve $r = 1$ olsun. $r = 1$'deki sayılar için $E$ ve $\Phi$ yazalım. $\Phi = 0$ ise $T' = T$ alalım. Bu yüzden bundan sonra $\Phi > 0$ olsun. Bu ispattaki $C, C_1, C_2$ sabitleri yalnızca $n$ ve $m$'ye bağlıdır. Önce $\theta$'yı, sonra bir $\tau$ sayısını, sonra $K$'yi, sonra $h$'yi ve en son $\delta$'yı sabitleriz.

*Harmonik fonksiyon.* $f$'yi $L = 1$ ve $h$ ile @lem:vrfd-lipschitz-approximation sonucundan alalım. @eq:vrfd-energy gereğince öyle bir $C_1 \ge 1$ vardır ki $a = (C_1 \Phi)^{1/2}$ için $\int_D |Df|^2 \le a^2$ olur. $u = \frac fa$ fonksiyonu $\int_D |Du|^2 \le 1$ eşitsizliğini sağlar. @lem:vrfd-nearly-harmonic gereğince bu fonksiyon @eq:vrfd-almost-weak koşulunu şu sayıyla sağlar:
$$ \kappa = \frac{C (E + \Lambda)}{a} \le C (E^{1/2} + K^{-1/2}) , $$
çünkü $a^2 \ge E$ ve $a^2 \ge K \Lambda^2$'dir. Büyük $K$ ve küçük $\delta$ için bu sayı, verilen $\tau \le 1$ için @lem:vrfd-harmonic-approximation sonucunun gerektirdiği kadar küçüktür. Dolayısıyla $\int_D |DH|^2 \le 1$ ve $\int_D |u - H|^2 \le \tau$ olacak şekilde harmonik bir $H \colon D \to T^\perp$ vardır.

*Teğet düzlemi.* $l(z) = H(0) + DH(0) z$ olsun. $H$'nin türevleri harmoniktir. @thm:plp-mean-value ve @prop:plp-gradient gereğince $H$'nin birinci ve ikinci türevleri, yarıçapı $\frac18$ olan diskte $C$ ile sınırlıdır. Bu yüzden $|z| < 2\theta \le \frac18$ için $|H - l| \le C \theta^2$ olur ve şu elde edilir:
$$ \int_{\{ |z| < 2\theta \}} |f - a l|^2 \, dz \le 2 a^2 \tau + C a^2 \theta^{m + 4} . $$ {#eq:vrfd-affine-error}
Ayrıca $|f| \le h$ olduğundan $a |H(0)| \le C (h + a)$ olur. $p = a H(0) \in T^\perp$ ve $T' = \{ v + a DH(0) v : v \in T \}$ olsun. @eq:vrfd-slope-tilt gereğince $|P_{T'} - P_T| \le \sqrt2 \, a |DH(0)| \le C a$ olur. Bu, @eq:vrfd-decay ifadesinin ikinci kısmıdır.

*Yükseklik.* $y \in B(0, 2\theta)$ için $v = P_T y$ olsun. $v + a DH(0) v$ vektörü $T'$ içindedir ve $y - p$'den farkı $P_{T^\perp} y - a l(v)$ olur. Dolayısıyla
$$ |P_{T'^\perp}(y - p)| \le |P_{T^\perp} y - a l(P_T y)| . $$ {#eq:vrfd-new-height}
$y \in G$ için sağ taraf, $|f - al|$'nin $P_T y$'deki değeridir. Diğer $y \in M$ noktaları için en çok $C(h + a)$ olur ve bu noktaların ağırlığı en çok $C E \le C a^2$'dir. Grafiğin alan elemanı sınırlıdır. @eq:vrfd-affine-error ile şunu elde ederiz:
$$ \int_{B(0, 2\theta)} |P_{T'^\perp}(y - p)|^2 \, d\lVert V \rVert \le C a^2 \big( \tau + \theta^{m+4} + h^2 + a^2 \big) . $$ {#eq:vrfd-height-small}

*Eğime dönüş.* Monotonluk gereğince $\lVert V \rVert(B(0, 2\theta)) \le C \theta^m$ olur. Şimdi @lem:vrfd-caccioppoli, $B(0, 2\theta)$ yuvarında $z = p$ ile şunu verir:
$$ E(0, \theta, T') \le C \theta^{-m-2} a^2 \big( \tau + \theta^{m+4} + h^2 + a^2 \big) + C \Lambda^2 \theta^2 . $$
$\tau = \theta^{m+4}$, $h^2 \le \theta^{m+4}$ ve $a^2 \le \theta^{m+4}$ olsun. Son sınır küçük $\delta$ için geçerlidir, çünkü $a^2 \le C_1(\delta + K \delta^2)$ olur. O zaman $E(0, \theta, T') \le C_2 \theta^2 (\Phi + \Lambda^2)$ ve
$$ \Phi(0, \theta, T') \le C_2 \theta^2 \Phi + (C_2 + K) \theta^2 \Lambda^2 \le (2 C_2 + 1) \, \theta^2 \Phi , $$
çünkü $K \ge 1$ ve $K \Lambda^2 \le \Phi$'dir. $\alpha < 1$ olduğundan $\theta$'yı başta $(2 C_2 + 1) \theta^2 \le \theta^{2\alpha}$ olacak kadar küçük seçebiliriz. $C_2$ sabiti $\theta$'ya da $K$'ye de bağlı değildir.
:::

@fig:vrfd-decay üç örnek için azalmayı gösterir. Pürüzsüz bir yüzeyde hız $r^2$'dir. $2$'nin altındaki her üsse @thm:vrfd-decay ile ulaşılır ve $r^2$'den daha iyi bir hız @ex:vrfd-saddle içindeki eyer için yanlıştır. Varifoldun köşe yaptığı bir noktada fazlalık hiç azalmaz.

::: figure fig:vrfd-decay {fig=n20-vrfd-decay width=0.8}
$B(0, r)$ içindeki fazlalığın $r$'ye göre çizimi; her iki eksen logaritmik ölçektedir ve her $r$ için en iyi düzlem alınmıştır. Minimal bir grafiğin eğimi $2$'dir. $|x|^{3/2}$'nin grafiğinin eğimi $1$'dir ve eğriliği sınırlı değildir. Aralarındaki açılar $120°$ olan üç doğru parçası için fazlalık sabittir.
:::

## Teorem

::: theorem thm:vrfd-allard (Allard) {lean="none: Mathlib has no varifolds"}
$0 < \alpha < 1$ olsun. Yalnızca $n, m, \alpha$'ya bağlı olan ve aşağıdaki özelliği taşıyan $\delta > 0$ ve $C$ vardır. $V$, $B(x, r)$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir integral varifold olsun ve $x$, $\lVert V \rVert$'nin $M$ desteğinde bulunsun. En az bir $T \in \mathbf{G}(n, m)$ için şunların geçerli olduğunu varsayalım:
$$ \Lambda r \le \delta , \qquad \lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m , \qquad E(x, r, T) \le \delta . $$ {#eq:vrfd-allard-hypothesis}
$D = \{ z \in x + T : |z - x| < \frac r4 \}$ ve $Z = \{ y : |P_T(y - x)| < \frac r4 , \, |P_{T^\perp}(y - x)| < \frac r4 \}$ olsun. O zaman $C^{1, \alpha}$ sınıfından bir $f \colon D \to T^\perp$ fonksiyonu vardır, öyle ki
$$ M \cap Z = \{ z + f(z) : z \in D \} , $$ {#eq:vrfd-allard-graph}
$V$'nin $Z$ içindeki katlılığı $1$'dir ve bütün $z, z' \in D$ için şu geçerlidir:
$$ |Df(z)| + r^\alpha \, \frac{|Df(z) - Df(z')|}{|z - z'|^\alpha} \le C \big( E(x, r, T) + (\Lambda r)^2 \big)^{1/2} . $$ {#eq:vrfd-allard-bound}
:::

Bu, sınırlı bir ortalama eğrilik için **Allard düzgünlük teoremi**dir (Allard's regularity theorem). [@allard1972] içindeki teorem, $p > m$ olmak üzere, ağırlığa göre $L^p$ içinde olan bir ortalama eğriliğe izin verir.

::: proof
$x = 0$, $r = 1$, $\mu = \lVert V \rVert$ ve $\Phi_0 = E(0, 1, T) + \Lambda^2$ olsun. $\theta, \delta_1, K$, @thm:vrfd-decay içindeki sabitler olsun. $C$ sabitleri $n, m, \alpha$'ya bağlıdır.

*Adım 1: her noktada azalma.* $y \in M \cap \overline{B}(0, \frac12)$ ve $r_i = \frac18 \theta^i$ olsun. $\delta$ küçükse @lem:vrfd-flat içindeki madde 3, bütün $s \le \frac18$ için $\mu(B(y, s)) \le (1 + \delta_1) \omega_m s^m$ verir. Dolayısıyla kütle üzerindeki varsayım $y$'de bütün $r_i$ için geçerlidir. $T_0 = T$ olsun. O zaman $E(y, \frac18, T) \le 8^m E(0, 1, T)$ ve $\Phi(y, r_0, T_0) \le C \Phi_0$ olur. Küçük $\delta$ için bu en çok $\delta_1$'dir. Dolayısıyla @thm:vrfd-decay, birbiri ardına, şunları sağlayan $T_1, T_2, \dots$ düzlemlerini verir:
$$ \Phi(y, r_i, T_i) \le C \theta^{2 \alpha i} \Phi_0 , \qquad |P_{T_{i+1}} - P_{T_i}| \le C \theta^{\alpha i} \Phi_0^{1/2} . $$ {#eq:vrfd-iteration}
Birinci sınır fazlalığın $\delta_1$'in altında kaldığını gösterir, bu yüzden yineleme durmaz. İkincisi bir geometrik seri verir. Dolayısıyla $T_i$'ler, $|P_{T(y)} - P_{T_i}| \le C \theta^{\alpha i} \Phi_0^{1/2}$ olacak şekilde bir $T(y)$ düzlemine yakınsar. Bir $s \le \frac18$ yarıçapı, bir $i$ için $r_{i+1}$ ile $r_i$ arasındadır. Buradan şu çıkar:
$$ E(y, s, T(y)) \le C s^{2\alpha} \Phi_0 \quad \text{şunun için: } 0 < s \le \tfrac18 , \qquad |P_{T(y)} - P_T| \le C \Phi_0^{1/2} . $$ {#eq:vrfd-all-scales}

*Adım 2: bir Lipschitz grafik.* @eq:vrfd-all-scales kestiriminden bütün $y \in M \cap \overline{B}(0, \frac12)$ ve $0 < s \le \frac18$ için $E(y, s, T) \le C \Phi_0$ elde ederiz. Küçük $\delta$ için bu, $L = 1$ ve $h = \frac{1}{16}$ için @lem:vrfd-lipschitz-approximation içindeki $\eta$ sayısından büyük değildir. Dolayısıyla iyi küme $M \cap \overline{B}(0, \frac12)$'nin tamamıdır. Bu lemmanın 5 ve 3 numaralı maddeleri gereğince $M \cap Z$, $D$ üzerinde $\operatorname{Lip}(f) \le 1$ olan bir $f$ fonksiyonunun grafiğidir ve katlılık $1$'dir.

*Adım 3: teğet düzlemler.* @cor:hcov-lebesgue-points gereğince hemen her $y \in M \cap Z$, sınırlı $y' \mapsto P_{T_{y'}M}$ fonksiyonunun bir Lebesgue noktasıdır. $|P_{T_{y'}M} - P_{T(y)}|^2$'nin $B(y, s)$ üzerindeki ortalaması @eq:vrfd-all-scales gereğince $0$'a yakınsar. Dolayısıyla hemen her $y \in M \cap Z$ için $T_yM = T(y)$ olur.

*Adım 4: Hölder sürekliliği.* $y, y' \in M \cap Z$ ve $d = |y - y'| \le \frac{1}{16}$ olsun. O zaman $B(y, d) \subset B(y', 2d)$ olur ve @eq:vrfd-lower-mass gereğince $c = c(m) > 0$ ile $\mu(B(y, d)) \ge c d^m$ olur. $|P_{T(y)} - P_{T(y')}|^2 \le 2 |P_S - P_{T(y)}|^2 + 2 |P_S - P_{T(y')}|^2$ eşitsizliğinin $B(y, d)$ üzerinde integralini alalım:
$$ |P_{T(y)} - P_{T(y')}|^2 \le C \big( E(y, d, T(y)) + 2^m E(y', 2d, T(y')) \big) \le C d^{2\alpha} \Phi_0 . $$ {#eq:vrfd-holder-planes}
$d > \frac{1}{16}$ için aynı sınır @eq:vrfd-all-scales kestiriminin ikinci kısmından çıkar. $y = z + f(z)$ için $T(y)$ düzlemi $T$'ye yakındır, bu yüzden bir $A(z)$ doğrusal dönüşümünün $\{ v + A(z) v : v \in T \}$ grafiğidir. $T$'ye yakın düzlemler için bu dönüşüm izdüşümün pürüzsüz bir fonksiyonudur ve $T$ için $0$'dır. $d \le 2 |z - z'|$ olur. Dolayısıyla
$$ |A(z)| \le C \Phi_0^{1/2} , \qquad |A(z) - A(z')| \le C |z - z'|^\alpha \Phi_0^{1/2} \qquad \text{şunlar için: } z, z' \in D . $$

*Adım 5: türev.* $f$ fonksiyonu Lipschitz'dir ve Adım 3 gereğince $D$ içinde hemen her yerde $Df = A$ olur. Yumuşatılmış $f_\varepsilon$ fonksiyonlarının türevleri $A_\varepsilon$'dur ve $A$ sürekli olduğundan $D$'nin kompakt alt kümeleri üzerinde düzgün olarak $A_\varepsilon \to A$ olur. Dolayısıyla $f$, $C^1$ sınıfındandır ve her noktada $Df = A$ olur.
:::

İspatın işlemesini sağlayan, kestirimin yalnızca $x$'te değil, $M$'nin $x$ yakınındaki her noktasında geçerli olmasıdır. Kütle sınırı, biraz daha büyük bir sabitle, monotonluk ve kompaktlık yoluyla bu noktalara geçer.

$V$ durağansa $f$, minimal yüzey sisteminin gradyanı Hölder sürekli olan bir zayıf çözümüdür. O zaman doğrusal eliptik denklemler teorisi $f$'nin $C^\infty$ sınıfından olduğunu gösterir. Buna ihtiyacımız yok.

::: pitfall pit:vrfd-hypotheses (Kütle, katlılık ve eğrilik gereklidir)
*Kütle.* Aralarındaki uzaklık küçük olan iki düzlemin fazlalığı $0$'dır ve bunlar bir düzlem üzerinde bir grafik değildir. $0$'dan geçen ve aralarındaki açı küçük olan iki düzlemin fazlalığı küçüktür ve $0$ bir tekil noktadır. Her iki durumda da kütle yaklaşık $2 \omega_m r^m$'dir.

*Tam sayı katlılık.* $V$, katlılığı $\frac12$ olan iki düzlem olsun. Kütle şimdi yaklaşık $\omega_m r^m$'dir, $V$ durağandır ve sonuç geçerli olmaz. İspat, destek üzerinde yoğunluğun en az $1$ olmasını @eq:vrfd-lower-mass içinde kullanır.

*Ortalama eğrilik.* Üzerine yarıçapı $\rho$ olan birçok küçük küre yerleştirilmiş bir düzlemin kütlesi ve fazlalığı, kürelerin toplam alanı küçükse düzleminkilere yakındır. $\Lambda r \le \delta$ sınırı bunları dışlar, çünkü bir küre için $|\vec H| = \frac m\rho$ olur.
:::

Fazlalık üzerindeki koşul atılabilir. Kütle en çok $(1 + \delta) \omega_m r^m$ ise fazlalığı küçük olan bir düzlem vardır. Bu biçimi ifade edelim.

::: theorem thm:vrfd-allard-mass (Allard, yalnızca kütleyle) {lean="none: Mathlib has no varifolds"}
$0 < \alpha < 1$ olsun. Yalnızca $n, m, \alpha$'ya bağlı öyle bir $\delta > 0$ vardır ki aşağıdaki geçerlidir. $V$, $B(x, r)$ içinde ortalama eğriliği $\Lambda$ ile sınırlı bir integral varifold olsun, $x$ noktası $V$'nin desteğinde bulunsun, $\Lambda r \le \delta$ ve $\lVert V \rVert(B(x, r)) \le (1 + \delta) \, \omega_m r^m$ olsun. O zaman $\lVert V \rVert$'nin $B(x, \frac r2)$ içindeki desteği, $m$ boyutlu bir düzlem üzerinde $C^{1,\alpha}$ sınıfından bir fonksiyonun grafiğinin bir parçasıdır.
:::

İspatlar [@allard1972] içinde ve başka yöntemlerle [@dephilippisgasparettoschulze2024] içinde bulunur. [@delellis2018] ders notları, sınırlı ortalama eğrilik ve küçük fazlalık içeren bir biçimi ispatlar. Bu biçimden bizimkine giden bir yol @thm:vrfd-integral-compactness teoremini kullanır. Karşı örneklerden oluşan bir dizinin, oranı sabit $1$ olan durağan bir integral limiti vardır ve bu limitin bir düzlem olduğu gösterilir.

::: check chk:vrfd-allard
1. @thm:vrfd-decay teoreminin ispatında düzlem neden $T$'den $T'$'ye değişmek zorundadır?
2. @thm:vrfd-allard teoreminin ispatının hangi adımı $\alpha = 1$ için geçersiz olur?
3. $B(0, 1)$ içindeki durağan bir integral varifoldun $0$'daki yoğunluğu $1$'dir. Buradan $0$'ın, içinde $V$'nin $C^1$ sınıfından bir grafik olduğu bir komşuluğunun bulunduğu çıkar mı?
:::
