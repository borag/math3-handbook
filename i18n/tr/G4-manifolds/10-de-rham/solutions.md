---
title: Çözümler
source: content/G4-manifolds/10-de-rham/solutions.md
source_hash: "43a0fefe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drc-definition
1. Ayrık birleşim üzerindeki bir form, her parça üzerinde birer formdan oluşan bir ikilidir. Bu yüzden $H^0 \cong \mathbb{R}^2$ olur: her bileşen için bir sabit. @ex:drc-line ve @prop:drc-circle gereğince $H^1 \cong H^1(\mathbb{R}) \oplus H^1(S^1) = 0 \oplus \mathbb{R} = \mathbb{R}$ olur.
2. Evet. $\eta - \omega = d(\cos\theta)$ tamdır. $[\omega] \wedge [\eta]$ çarpımı, boyutu $1$ olan bir manifold üzerinde bir $2$-formun sınıfıdır, dolayısıyla $0$'dır.
3. $F^*d\theta = d(3\theta) = 3 \, d\theta$, yani $F^*[d\theta] = 3[d\theta]$.
:::

::: answer chk:drc-homotopy
1. $\mathbb{R}^n$ ve her açık yuvar yıldız biçimlidir. @thm:drc-poincare-lemma gereğince $H^0 \cong \mathbb{R}$ ve $k \ge 1$ için $H^k = 0$ olur.
2. $i \colon S^2 \to \mathbb{R}^3 \setminus \{0\}$ içerme dönüşümü ve $r(x) = x / |x|$ olsun. O zaman $r \circ i = \mathrm{id}$ olur ve @eq:pou-step ile verilen $h$ basamak fonksiyonuyla $H(x, t) = (1 - h(t))x + h(t) \, x/|x|$, $\mathrm{id}$'den $i \circ r$'ye giden ve $0$'a uğramayan bir homotopidir. @thm:drc-homotopy-invariance gereğince $i^*$ bir izomorfizmadır. $(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy) / |x|^3$ formu kapalıdır ve alan formuna kısıtlanır.
3. $i_{\partial_t}(t \, dt \wedge dx) = t \, dx$, yani $K\omega = \int_0^1 t \, dt \; dx = \frac{1}{2} dx$. @eq:drc-homotopy-formula için kontrol olarak: $d\omega = 0$, $dK\omega = 0$ ve $i_1^*\omega = i_0^*\omega = 0$, çünkü $dt$ geri çekilince $0$ olur.
:::

::: answer chk:drc-mayer-vietoris
1. $\sigma$, $A$ üzerinde $s_A$, $B$ üzerinde $s_B$ olsun. Saat yönünün tersine giderken $\rho_U$, $A$ içinde $0$'dan $1$'e çıkar, $B$ içinde $1$'den $0$'a iner. Bu yüzden $\int_{S^1} \delta[\sigma] = s_A - s_B$ olur. İntegral $H^1(S^1)$ üzerinde bir izomorfizma olduğundan $\delta$'nın çekirdeği $s_A = s_B$ olan sabitlerdir. Bunlar $H^0(U) \oplus H^0(V)$'nin görüntüsüdür.
2. O zaman $U \cap V = \emptyset$ olur, bütün grupları $0$'dır ve dizi her $k$ için $H^k(M) \cong H^k(U) \oplus H^k(V)$ verir.
3. $p \in U \setminus V$ olsun. O zaman $p \notin \operatorname{supp}\rho_V$ olur ve bu küme kapalıdır; dolayısıyla $\rho_V\sigma$, $p$ yakınında $0$'dır ve $0$ ile genişletme pürüzsüzdür. $\rho_U$ fonksiyonu $p$ yakınında $1$'dir, bu yüzden $\rho_U\sigma$ orada $0$'a yakınsamaz ve $\sigma$, $p$'de tanımlı değildir.
:::

::: answer chk:drc-spheres-tori
1. $\mathbb{R}^3 \setminus \{0\}$ kümesinin grupları $S^2$'nin gruplarıdır (@chk:drc-homotopy): $\mathbb{R}, 0, \mathbb{R}$. $x \mapsto x / |x|$ radyal dönüşümü, merkezi çıkarılmış kapalı yuvarın sınır küresi üzerine bir deformasyonudur; bu yüzden bu kümenin grupları da aynıdır.
2. @eq:drc-kunneth gereğince bir çarpımın Betti sayıları, $\sum_k b_k t^k$ polinomlarının çarpımının katsayılarıdır. $t = -1$ için bu, $\chi(M \times N) = \chi(M)\chi(N)$ verir. Böylece $\chi(T^3) = 0$ ve $\chi(S^2 \times S^2) = 4$ olur.
3. $d(\cos\theta \, d\theta) = -\sin\theta \, d\theta \wedge d\theta = 0$ ve $d(3 \, d\varphi) = 0$. $\cos\theta \, d\theta = d(\sin\theta)$ olduğundan $[\omega] = 0 \cdot [d\theta] + 3[d\varphi]$ olur. $\int_a \omega = 0$ ve $\int_b \omega = 6\pi$ periyotları @prop:drc-torus içinde aynı sonucu verir.
:::

::: answer chk:drc-projective
1. Hayır. $a^*$, $x$, $dy$ ve $dz$'nin işaretlerini değiştirir; bu yüzden $a^*(x \, dy \wedge dz) = -x \, dy \wedge dz$ olur, diğer terimler için de aynıdır. Böylece $a^*\sigma = -\sigma$ olur; @prop:drc-projective önermesinin $n = 2$ için gerektirdiği de budur.
2. $\mathbb{R}P^4$ için $1, 0, 0, 0, 0$ ve $\chi = 1$'dir. $\mathbb{R}P^5$ için $1, 0, 0, 0, 0, 1$ ve $\chi = 0$'dır.
3. $S^1 \times \mathbb{R}P^2$ kompakt ve bağlantılıdır, boyutu $3$'tür. Yönlendirilebilir değildir: onun bir yönlendirmesi ile $S^1$'in yönlendirmesi $\mathbb{R}P^2$'yi yönlendirirdi; $(\partial_\theta, v, w)$ pozitif olduğunda $(v, w)$ pozitif alınırdı. Bu yüzden @thm:drc-top-cohomology teoreminin madde 2'si gereğince $H^3 = 0$ olur.
:::

::: answer chk:drc-degree
1. $S^1$ üzerinde $\bar{z} = z^{-1}$ olur; yani dönüşüm $z \mapsto z^{-1}$'dir ve kaldırması $\theta \mapsto -\theta$'dır. Derece $-1$'dir.
2. $w$ görüntüde değilse $w$ ters görüntüsü olmayan bir regüler değerdir ve @prop:drc-degree-count, $\deg F = 0$ verir. $S^1$ üzerinde kaldırması $\theta \mapsto 2\pi \sin\theta$ olan dönüşümün derecesi $0$'dır, çünkü kaldırma periyodiktir. Dönüşüm örtendir, çünkü kaldırma $[-2\pi, 2\pi]$ içindeki bütün değerleri alır.
3. Birim küre için $N$ birim dönüşümdür, derecesi $1$'dir. Kontrol olarak $K = 1$ ve $\int K \, dA = 4\pi = \operatorname{Vol}(S^2)$.
:::

::: answer chk:drc-de-rham-theorem
1. $a$ üzerinde $\varphi$ sabittir ve $\int_0^{2\pi} (2 + \cos\theta) \, d\theta = 4\pi$. $b$ üzerinde $\int_0^{2\pi} -d\varphi = -2\pi$. $a + b$ üzerinde integral $4\pi - 2\pi = 2\pi$ olur.
2. Kesişim, iki kutbu çıkarılmış $S^2$'dir; bir dairesel halkadır. $H^1$ grubu $\mathbb{R}$ olduğundan bu küme $\mathbb{R}^2$'ye difeomorf değildir.
3. @prop:drc-poincare-duality gereğince $b_3 = b_1 = 0$ ve $b_4 = b_0 = 1$. Böylece $\chi = 1 - 0 + 5 - 0 + 1 = 7$ olur.
:::

::: answer chk:drc-link-g3
1. $\chi = 1 - 1 + 0 = 0$, yani $16 - 48 + F = 0$ ve $F = 32$. Kontrol olarak her üçgenin $3$ ayrıtı vardır ve her ayrıt $2$ üçgen üzerindedir; bu yüzden $3F = 2E = 96$.
2. $\chi(\Sigma_3) = -4$, dolayısıyla @eq:drc-gauss-map-degree gereğince $\deg N = \frac{1}{2}\chi = -2$ olur.
3. $\int_{T^2} K \, dA = 2\pi\chi(T^2) = 0$. @thm:drc-top-cohomology teoreminin madde 1'indeki bire birliği $T^2$ için ispatlayan @prop:drc-torus gereğince sınıf $0$'dır; yani $K \, dA$ tamdır. Dış kısmın pozitif eğriliği ile iç kısmın negatif eğriliği birbirini götürür.
:::

## Alıştırmalar

::: solution exr:drc-two-circles
$H^0 \cong \mathbb{R}^2$; tabanı, bir çember üzerinde $1$, öbürü üzerinde $0$ olan fonksiyonlardır. Bir $1$-form, $1$-formların bir ikilisidir; bu yüzden @prop:drc-circle gereğince $H^1 \cong H^1(S^1) \oplus H^1(S^1) \cong \mathbb{R}^2$ olur. Bir taban, $(d\theta, 0)$ sınıfı ile $(0, d\theta)$ sınıfıdır.
:::

::: solution exr:drc-winding-twice
Yerel olarak $\theta \circ \gamma(t) = 2t + c$ olur, yani $\gamma^* d\theta = 2 \, dt$ ve $\int_\gamma d\theta = 4\pi$. $[0, \pi]$ ve $[\pi, 2\pi]$ yarılarının her biri, birim çemberin yönü koruyan bir yeniden parametrizasyonudur. Böylece $\int_\gamma \omega = 2\int_{S^1} \omega = 2$ olur.
:::

::: solution exr:drc-circle-cube
$F$'nin kaldırması $\theta \mapsto 3\theta$'dır; yani $F^*d\theta = 3 \, d\theta$ ve $\int_{S^1} F^*d\theta = 6\pi = 3 \int_{S^1} d\theta$. Böylece $\deg F = 3$. $1$'in ters görüntüleri, birimin üç küp köküdür. Her birinde kaldırmanın türevi $3 > 0$'dır; yani her biri $+1$ sayılır ve toplam $3$ olur.
:::

::: solution exr:drc-punctured-plane
1. $P^*\omega$ kapalıdır, çünkü $d$ geri çekmeyle yer değiştirir (@thm:dfm-pullback-d). $(0, \infty) \times \mathbb{R}$ yarı düzlemi dışbükeydir, dolayısıyla $(1, 0)$ noktasına göre yıldız biçimlidir ve $(1, 0)$ merkezli @eq:drc-ray-primitive ilkeli ile @thm:drc-poincare-lemma gereğince $P^*\omega = dg$ olur.
2. $\tau(r, t) = (r, t + 2\pi)$ olsun. $P \circ \tau = P$ olduğundan $d(g \circ \tau) = \tau^*P^*\omega = P^*\omega = dg$ olur. Bu yüzden $g \circ \tau - g$, bağlantılı yarı düzlemde sabittir. $r = 1$'de bu fark $\int_0^{2\pi} \frac{\partial g}{\partial t}(1, t) \, dt = \int_{S^1} \omega = 0$'dır. Böylece $f(P(r, t)) = g(r, t)$ bir $f$ fonksiyonu tanımlar. $P$ yerel bir difeomorfizma olduğundan $f$ pürüzsüzdür ve $P^*(df) = dg = P^*\omega$ olduğundan $df = \omega$ çıkar.
3. $[\omega] \mapsto \int_{S^1} \omega$ dönüşümü iyi tanımlıdır, çünkü tam formların kapalı eğriler üzerindeki integrali $0$'dır (@prop:stk-exact-zero). Doğrusaldır ve $d\theta$'nın integrali $2\pi$ olduğundan örtendir. Madde 1 ve 2, çekirdeğinin $0$ olduğunu gösterir.
:::

::: solution exr:drc-antipodal-s2
1. @chk:drc-projective içindeki gibi $a^*\sigma = -\sigma$. $\sigma$ formu $S^2$'nin alan formudur ve $\int_{S^2} \sigma = 4\pi \ne 0$. Böylece $\int a^*\sigma = -\int \sigma$ ve $\deg a = -1$ olur.
2. $(0, 0, 1)$'in tek ters görüntüsü $p = (0, 0, -1)$'dir ve $da_p = -\mathrm{id}$. $n$ dış normal olmak üzere, $T_pS^2$'nin bir $(u, v)$ tabanı, $\mathbb{R}^3$ içinde $(n(p), u, v)$ pozitif ise pozitiftir. Şimdi $n(-p) = -n(p)$ olduğundan $\big(n(-p), -u, -v\big)$ üçlüsü, $(n(p), u, v)$'ye $-\mathrm{id}_{\mathbb{R}^3}$ uygulanmış hâlidir. Determinantının işareti $(-1)^3 = -1$'dir. Bu yüzden $a$, $p$'de yönlendirmeyi ters çevirir ve $\deg a = -1$ olur.
:::

::: solution exr:drc-torus-mv
$U$, $V$ kümelerinin ve $U \cap V$'nin iki parçasının dördü de bağlantılı silindirlerdir. Dolayısıyla dizi $0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R}^2 \to H^1(T^2) \to \mathbb{R}^2 \to \mathbb{R}^2$ olur. İlk dönüşüm $c \mapsto (c, c)$'dir, rankı $1$'dir. İkincisi $(a, b) \mapsto (b - a, b - a)$'dır, rankı $1$'dir. Tamlık gereğince $\delta$'nın çekirdeğinin boyutu $1$'dir; yani $\delta$'nın rankı $2 - 1 = 1$ olur. $H^1(U) \oplus H^1(V) \to H^1(U \cap V)$ dönüşümü, $[d\varphi]$ tabanında yine $(a, b) \mapsto (b - a, b - a)$'dır ve çekirdeğinin boyutu $1$'dir. Bu çekirdek $H^1(T^2)$'nin görüntüsüdür; $H^1(T^2) \to \mathbb{R}^2$'nin çekirdeği ise $\delta$'nın görüntüsüdür. Böylece $\dim H^1(T^2) = 1 + 1 = 2$ olur.
:::

::: solution exr:drc-poincare-one
1. İntegral işareti altında türev almak $\partial_j f(x) = \int_0^1 \big( \sum_i t \, x^i \, \partial_j a_i(tx) + a_j(tx) \big) \, dt$ verir. $\partial_j a_i = \partial_i a_j$ ile integrand, $\sum_i t \, x^i \, \partial_i a_j(tx) + a_j(tx) = \frac{d}{dt}\big( t \, a_j(tx) \big)$ olur. Böylece $\partial_j f(x) = 1 \cdot a_j(x) - 0 = a_j(x)$.
2. $f(x, y) = \int_0^1 \big( 2t^2 xy \cdot x + t^2 x^2 \cdot y \big) \, dt = \int_0^1 3t^2 x^2 y \, dt = x^2 y$. Kontrol olarak $d(x^2 y) = 2xy \, dx + x^2 \, dy$.
3. Orijin çıkarılan ışın üzerindedir; bu yüzden $0$'dan çıkan doğru parçaları tanım kümesinde değildir ve formülün anlamı yoktur. $(1, 0)$'dan tanım kümesinin bir noktasına giden her doğru parçası ışına uğramaz. $\theta \in (-\pi, \pi)$ açısı, $\theta(x, y) = 2\arctan\big( y / (x + \sqrt{x^2 + y^2}) \big)$, pürüzsüz bir ilkeldir. Bu, $(1, 0)$ merkezli formülün verdiği ilkeldir.
:::

::: solution exr:drc-klein
1. @lem:drc-invariant ispatı değişmeden uygulanır. $\pi \colon T^2 \to K$ bölüm dönüşümü yerel bir difeomorfizmadır ve $\pi^*$, $\Omega^k(K)$'yı $g$-değişmez formlar üzerine bire bir gönderir. $\pi^*\omega = d\eta$ ise $\pi^*\omega = d\big( \frac{1}{2}(\eta + g^*\eta) \big)$ olur ve ortalaması alınmış form değişmezdir; yani $K$ üzerindeki bir formun $\pi^*$ ile geri çekmesidir. Böylece $\pi^* \colon H^k(K) \to H^k(T^2)$ bire birdir ve görüntüsü değişmez sınıflardır.
2. $g^*d\theta = d\theta$ ve $g^*d\varphi = -d\varphi$. Bu yüzden $g^*$, $H^1(T^2)$ üzerinde $\operatorname{diag}(1, -1)$'dir ve $g^*[d\theta \wedge d\varphi] = -[d\theta \wedge d\varphi]$.
3. Değişmez sınıflar $0$ derecesinde $\mathbb{R}$, $1$ derecesinde $\mathbb{R}[d\theta]$ ve $2$ derecesinde $0$'dır. Yani Betti sayıları $1, 1, 0$'dır. Kompakt, bağlantılı, yönlendirilmiş bir yüzeyin @thm:drc-top-cohomology gereğince $H^2 \cong \mathbb{R}$ olur; dolayısıyla $K$ yönlendirilemez.
:::

::: solution exr:drc-points-removed
1. $m = 1$ için $\mathbb{R}^n \setminus \{p\}$ kümesinin grupları, @ex:drc-punctured içindeki gibi $S^{n-1}$'in gruplarıdır. $m \ge 2$ için, birinci koordinatlar farklı olacak şekilde döndürün; birinci koordinatı en büyük olan nokta $p_m$ olsun. $c$'yi $p_m$'nin birinci koordinatı ile diğerlerininki arasında seçin ve $\epsilon > 0$ küçük olsun. $U = \{x_1 < c + \epsilon\} \setminus \{p_1, \dots, p_{m-1}\}$ ve $V = \{x_1 > c\} \setminus \{p_m\}$ olsun. Bir yarı uzay $\mathbb{R}^n$'ye difeomorftur; bu yüzden $U$, $m - 1$ noktası çıkarılmış $\mathbb{R}^n$'dir ve $V$, bir noktası çıkarılmış $\mathbb{R}^n$'dir. $U \cap V$ bir dilimdir ve grupları bir noktanınkilerle aynıdır. $n \ge 2$ olduğundan bütün kümeler bağlantılıdır. Dolayısıyla $H^0(U) \oplus H^0(V) \to H^0(U \cap V)$ örtendir ve @eq:drc-mayer-vietoris, $k \ge 1$ için $H^k(M) \cong H^k(U) \oplus H^k(V)$ verir. Tümevarımla $H^{n-1}(M) \cong \mathbb{R}^{m-1} \oplus \mathbb{R} = \mathbb{R}^m$ olur ve pozitif dereceli diğer gruplar $0$'dır.
2. $C_j$, $p_j$ etrafında, başka hiçbir $p_i$ içermeyen bir dairedeki küçük bir çember olsun. $\theta_i$, $p_i$ etrafındaki açı olsun. $d\theta_i$ formu kapalıdır ve $i = j$ için $\int_{C_j} d\theta_i = 2\pi$. $i \ne j$ için $d\theta_i$, $p_j$ etrafındaki dairede tamdır; bu yüzden integral $0$'dır. Böylece $H^1(M) \to \mathbb{R}^m$, $[\omega] \mapsto \big( \int_{C_j} \omega \big)_j$ doğrusal dönüşümü örtendir. İki uzayın boyutu da $m$'dir; dolayısıyla dönüşüm bire birdir: bütün bu integralleri $0$ olan kapalı bir form tamdır. Karşıtı @prop:stk-exact-zero önermesidir.
:::

::: solution exr:drc-genus-two
1. $W = T^2 \setminus \{p\}$ ve $D$, $p$ etrafında bir daire olsun. O zaman $W \cap D = D \setminus \{p\}$ olur ve grupları $\mathbb{R}, \mathbb{R}, 0$'dır. Dizi $0 \to \mathbb{R} \to H^0(W) \oplus \mathbb{R} \to \mathbb{R}$ ile başlar ve $W$ bağlantılı olduğundan son dönüşüm örtendir; sonraki $\delta$ ise $0$'dır. Geri kalan $0 \to H^1(T^2) \to H^1(W) \to H^1(D \setminus \{p\}) \xrightarrow{\delta} H^2(T^2) \to H^2(W) \to 0$ olur. Delinmiş dairede $\sigma = d\theta / 2\pi$ olsun. @eq:drc-connecting gereğince $\delta[\sigma]$, $d\rho_W \wedge \sigma$ formunun sınıfıdır. Kutupsal koordinatlarda $\rho_W$, $p$ yakınında $0$'dan $1$'e çıkar; bu yüzden integral $1$'dir. Böylece $\delta \ne 0$ olur, $\delta$, $\mathbb{R}$ üzerine örtendir ve $H^2(W) = 0$ olur. O zaman $H^1(W) \to H^1(D \setminus \{p\})$ dönüşümü $0$'dır; dolayısıyla $H^1(W) \cong H^1(T^2) \cong \mathbb{R}^2$.
2. $\bar{D}$, $p$ etrafında yarıçapı $1$ olan ve yarıçapı $2$ olan bir $D_2$ dairesinin içinde kalan kapalı bir daire olsun. $(0, 2)$ aralığını $(1, 2)$ aralığı üzerine gönderen ve $2$ yakınında $\phi(r) = r$ olan, pürüzsüz artan bir $\phi$ seçin. $D_2 \setminus \{p\}$ üzerinde $re^{i\theta} \mapsto \phi(r)e^{i\theta}$ olan ve $D_2$ dışında birim dönüşüm olan dönüşüm, $T^2 \setminus \{p\}$'den $T^2 \setminus \bar{D}$ üzerine bir difeomorfizmadır.
3. $U$ ile $V$'nin grupları $\mathbb{R}, \mathbb{R}^2, 0$, $U \cap V$'nin grupları ise $\mathbb{R}, \mathbb{R}, 0$'dır. Hepsi bağlantılıdır; bu yüzden yine ilk $\delta$ $0$'dır. Dizi $0 \to H^1(\Sigma_2) \to \mathbb{R}^4 \to \mathbb{R} \xrightarrow{\delta} H^2(\Sigma_2) \to 0$ olarak sürer. Böylece $\delta$ örtendir ve $H^2(\Sigma_2) \ne 0$ olduğundan $\delta \ne 0$ olur. $\mathbb{R}$ üzerinde sıfırdan farklı bir doğrusal dönüşüm bire birdir; dolayısıyla $H^2(\Sigma_2) \cong \mathbb{R}$. Bu yüzden $\mathbb{R}^4 \to \mathbb{R}$ dönüşümü $0$'dır ve $H^1(\Sigma_2) \cong \mathbb{R}^4$ olur. Böylece $b_1(\Sigma_2) = 4$ ve $b_2(\Sigma_2) = 1$.
:::

::: solution exr:drc-fixed-points
1. $H(x, t) = \big( (1 - t)F(x) - t x \big) / \big| (1 - t)F(x) - t x \big|$ olsun. Payda yalnızca $(1 - t)F(x) = t x$ olduğunda $0$ olur. İkisi de birim vektör olduğundan bu durumda $t = \frac{1}{2}$ ve $F(x) = x$ olur; bu hariç tutulmuştur. Böylece $H$, $F$'den antipodal dönüşüme giden pürüzsüz bir homotopidir ve @thm:drc-homotopy-invariance ile @prop:drc-antipodal gereğince $\deg F = (-1)^{n+1}$ olur.
2. $(1 - t)F(x) + t x$ ile aynı argüman, $F$'den birim dönüşüme bir homotopi verir; yani $\deg F = 1$.
3. $F$'nin bu iki noktadan hiçbiri yoksa madde 1 gereğince $\deg F = (-1)^{n+1} = -1$ ve madde 2 gereğince $\deg F = 1$ olur.
:::

::: solution exr:drc-derham1931
1. @eq:drc-de-rham-map gereğince birinci önerme, $I[\omega] = 0$ olmasının $[\omega] = 0$ olmasını gerektirdiğini söyler: $I$ bire birdir. Bir $H_k(M; \mathbb{R}) \to \mathbb{R}$ doğrusal dönüşümü, bir taban üzerindeki değerleriyle verilir. Dolayısıyla ikinci önerme $I$'nın örten olduğunu söyler.
2. $\omega = \frac{c_1}{2\pi} d\theta + \frac{c_2}{2\pi} d\varphi$. Kapalı bir $\omega$'nın $a$ ve $b$ üzerindeki periyotları $0$ ise @prop:drc-torus içindeki formül gereğince $[\omega] = 0$ olur; yani $\omega$ tamdır.
3. Bunlar, $S^2$ üzerindeki her kapalı $1$-formun tam olduğunu söyler. $U$ ve $V$, kuzey kutbu ve güney kutbu çıkarılmış $S^2$ olsun. İkisi de $\mathbb{R}^2$'ye difeomorftur ve $U \cap V$ bir dairesel halkadır. $H^0(U) \oplus H^0(V) \to H^0(U \cap V) \xrightarrow{\delta} H^1(S^2) \to H^1(U) \oplus H^1(V) = 0$ içinde ilk dönüşüm örtendir. Böylece $\delta = 0$ ve $H^1(S^2) = 0$ olur.
:::

::: solution exr:drc-bott1982
1. $m$ kümeden oluşan bir iyi örtüsü olan bütün manifoldlar için $m$ üzerinden tümevarım kullanın. $m = 1$ için $M \cong \mathbb{R}^n$. Adım için $U = U_1 \cup \dots \cup U_{m-1}$ ve $V = U_m$ olsun. $i < m$ için $U_i \cap U_m$ kümeleri $U \cap V$'yi örter ve bunların boş olmayan her kesişimi $U_i$'lerin bir kesişimidir. Böylece en çok $m - 1$ kümeden oluşan iyi bir örtü oluştururlar. @eq:drc-mayer-vietoris içinde $H^k(M)$'deki tamlık gereğince $\dim H^k(M) \le \dim H^{k-1}(U \cap V) + \dim H^k(U) + \dim H^k(V)$ olur ve bu, tümevarımla sonludur.
2. $f$ kompakt destekliyse $\int_{\mathbb{R}} f' \, dx = 0$ olur; yani $\int$, $H^1_c(\mathbb{R})$ üzerinde tanımlıdır. Bir tümsek fonksiyonunun integrali sıfırdan farklı olduğundan dönüşüm örtendir. $\omega = g \, dx$ kompakt destekli ve $\int g = 0$ olsun. O zaman $f(x) = \int_{-\infty}^x g$, desteğin solunda $0$'dır ve sağında $\int g = 0$'dır. Böylece $f$ kompakt desteklidir ve $df = \omega$ olur.
3. Her $g \, dx$, $\int_0^x g$'nin $d$'sidir; yani $H^1(\mathbb{R}) = 0$. Madde 2'deki ilkel, $\int g \ne 0$ iken kompakt destekli değildir. $H^1_c(\mathbb{R})$ ile $H^0(\mathbb{R})$'nin $([\omega], [f]) \mapsto \int_{\mathbb{R}} f \omega$ eşleşmesi mükemmeldir. Kompakt olmayan bir manifoldda dualite $H^k$ ile $H^{n-k}_c$'yi eşler.
:::

::: solution exr:drc-compute-betti
1. $3 \times 4$ karelik simidin Betti sayıları her iki cisim üzerinde $1, 2, 1$'dir. Klein şişesi için $\mathbb{Q}$ üzerinde $1, 1, 0$ ve $\mathbb{Z}/2$ üzerinde $1, 2, 1$'dir. @exr:drc-klein içindeki de Rham grupları $\mathbb{Q}$ sütunuyla uyuşur. $\mathbb{Z}/2$ üzerinde Klein şişesi bir simit gibi görünür, çünkü $2$ modülünde yönlendirmenin rolü yoktur.
2. Sekizyüzlünün Betti sayıları her iki cisim üzerinde, dörtyüzlüde olduğu gibi $1, 0, 1$'dir. İkisi de $S^2$'yi üçgenler ve Betti sayıları üçgenlemeye bağlı değildir.
3. $4$-simpleksin sınırının Betti sayıları her iki cisim üzerinde $1, 0, 0, 1$'dir; @thm:drc-spheres teoremi de $S^3$ için bunu verir.
:::

::: solution exr:drc-compute-degree
1. $z^2\bar{z} = |z|^2 z$ için `Degree`, pozitif işaretli bir ters görüntü bulur: $w = 3$ için $3^{1/3} \approx 1.4422$, $w = 1 + 2i$ için $\approx 0.5848 + 1.1696i$. Dönüşüm her ışını uzatır, dolayısıyla derece $1$'dir. $(z^3 - 1)/(z^2 + 4)$ için pozitif işaretli üç ters görüntü bulur; örneğin $w = 3$ için $3.8686$ ve $-0.4343 \pm 1.7809i$. $w = 1 + 2i$ için bunlar $2.1975 + 1.6563i$, $-1.0099 + 1.9157i$ ve $-0.1876 - 1.5719i$'dir. Dönüşüm holomorftur; dolayısıyla $\det dF = |F'|^2 > 0$ ve derece $3$'tür.
2. $F(z) = z(1 + 0.1/|z|^2)$ her ışını kendi içine, $r \mapsto r + 0.1/r$ ile gönderir. $w = 3$ için ters görüntüler, işareti $-1$ olan $0.0337$ ve işareti $+1$ olan $2.9663$'tür. $w = 1 + 2i$ için bunlar $0.0204 + 0.0408i$ ve $0.9796 + 1.9592i$'dir; yine $-1$ ve $+1$. $w = 0.5i$ için ters görüntü yoktur, çünkü $r + 0.1/r \ge 2\sqrt{0.1} \approx 0.632$. Her sayım $0$ verir. $\infty$'un ters görüntüleri $0$ ve $\infty$'dur. $0$ yakınında $F$, yönlendirmeyi ters çeviren $0.1/\bar{z}$ dönüşümüne yakındır; $\infty$ yakınında ise $z$ dönüşümüne yakındır. Böylece $\deg F = 0$.
:::

::: solution exr:drc-lean
```lean
example (f : ℝ → ℝ) (s : Set ℝ) (hs : IsOpen s) (hc : IsPreconnected s)
    (hf : DifferentiableOn ℝ f s) (h0 : ∀ x ∈ s, deriv f x = 0) {x y : ℝ}
    (hx : x ∈ s) (hy : y ∈ s) : f x = f y := by
  exact hs.is_const_of_deriv_eq_zero hc hf (fun z hz => h0 z hz) hx hy
```
Lemma `s.EqOn (deriv f) 0` koşulunu ister; yani $s$'nin her noktasında $f' = 0$. `h0` hipotezi bunu verir.
:::
