---
title: Çözümler
source: content/G4-manifolds/09-integration-stokes/solutions.md
source_hash: "d64b4493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stk-orientation
1. $(e_2, e_3, e_1)$ bir devirli permütasyondur ve determinantı $1$'dir, bu yüzden $(e_1, e_2, e_3)$ ile aynı yönlendirmeye sahiptir. $(e_2, e_1, e_3)$ yer değiştirmesinin determinantı $-1$'dir, bu yüzden aynı yönlendirmeye sahip değildir.
2. $\pi < t < 2\pi$ şeridinde iki harita uyuşur ve geçiş birim dönüşümdür, determinantı $1$'dir. $0 < t < \pi$ olan bir nokta için $[t, v] = [t + 2\pi, -v]$ olduğundan geçiş $(t, v) \mapsto (t + 2\pi, -v)$ olur ve determinantı $-1$'dir.
3. Evet. Antipodal $a$ dönüşümünde $da_p = -I$ vardır ve $-p$ noktasındaki dış normal $-p$'dir. Dolayısıyla $\det(-p, -v_1, -v_2, -v_3) = (-1)^4 \det(p, v_1, v_2, v_3)$ olur ve pozitif tabanlar pozitif tabanlara gider.
:::

::: answer chk:stk-volume-forms
1. $\mathbb{R}^3$ üzerinde orijinde $0$'dır, bu yüzden orada bir hacim formu değildir. $S^2$ üzerinde $v, w \in T_pS^2$ için $\det(p, v, w)$ değerini alır. Bu, @eq:dfm-area-form içindeki alan formudur ve hiçbir yerde $0$ olmaz. Dolayısıyla geri çekmesi $S^2$ üzerinde bir hacim formudur.
2. $t = 1$ doğrusunda dışa doğru vektör $\partial_t$'dir ve $(\partial_t, \partial_v)$ pozitiftir, bu yüzden doğru yukarı, $\partial_v$ yönünde gider. $t = 0$ doğrusunda dışa doğru vektör $-\partial_t$'dir ve $(-\partial_t, -\partial_v)$ pozitiftir, bu yüzden bu doğru aşağı doğru gider.
3. Dönüşüm, $\det r = -1$ olan doğrusal $r$ dönüşümünün kısıtlamasıdır ve $r(p)$ noktasındaki dış normal $r(p)$'dir. Dolayısıyla $\det(r(p), r(v), r(w)) = -\det(p, v, w)$ olur ve pozitif tabanlar negatif tabanlara gider.
:::

::: answer chk:stk-hypersurfaces
1. Hiperboloit, $f = x^2 + y^2 - z^2$ fonksiyonunun $f = 1$ seviye kümesidir ve üzerinde $\nabla f = 2(x, y, -z) \ne 0$ olur. Dolayısıyla @prop:stk-level-set-orientable gereğince $N = (x, y, -z) / \sqrt{x^2 + y^2 + z^2}$ olur.
2. $(0.5, s)$, $s > 0$ ışını çemberi $(0.5, \sqrt{3}/2)$ noktasında bir kez keser ve orada teğet değildir. Bu yüzden $W(x) = 1$ olur ve $x$ içeridedir.
3. Kapalı Möbius şeridinin sınırı vardır, bu yüzden $u_x$ dönüşümünün mod $2$ derecesi tanımsızdır ve @lem:stk-crossing lemmasının 1. maddesi geçerli olmaz. Bir yol, şeridi kesmeden kenarın etrafından dolaşarak $p + s\nu$ noktasından $p - s\nu$ noktasına gidebilir.
:::

::: answer chk:stk-integration
1. $c(t) = (\cos t, \sin t)$ için geri çekme $(\cos^2 t + \sin^2 t) \, dt = dt$ olur, dolayısıyla integral $2\pi$'dir. $c(-t)$ haritası formu $-dt$'ye geri çeker ve integral $-2\pi$ olur. Bu harita negatiftir, bu yüzden @eq:stk-change-sign eksi işaretini alır ve formun integrali yine $2\pi$ olur.
2. $G^*(dx \wedge dy) = r \, dr \wedge dt$ ve $r > 0$ olduğundan $G$ yönlendirmeyi korur. Görüntüsü, ölçüsü sıfır olan $t = 0$ yarıçapını kaçırır. Dolayısıyla $\int \omega = \int_0^{2\pi} \int_0^1 r \, dr \, dt = \pi$ olur.
3. Kompakt destekte @eq:stk-integral-sum toplamının yalnızca sonlu sayıda terimi $0$'dan farklıdır ve her biri sınırlı bir kümede sınırlı bir fonksiyonun integralidir. $\mathbb{R}$ üzerinde $\omega = dx$ için ve $\operatorname{supp} \rho_k \subseteq (k - 1, k + 1)$ olan bir birimin ayrışımı $\{\rho_k\}_{k \in \mathbb{Z}}$ için her $\int \rho_k \, dx$ pozitiftir ve toplamda sonsuz sayıda böyle terim vardır.
:::

::: answer chk:stk-stokes
1. Burada $d\omega = \cos t \, dt$ ve $\int_0^{2\pi} \cos t \, dt = 0$'dır. Sınır, $+1$ işaretli $\{2\pi\}$ ile $-1$ işaretli $\{0\}$'dır, dolayısıyla sağ taraf $\sin 2\pi - \sin 0 = 0$ olur.
2. $d\omega = -dy \wedge dx = dx \wedge dy$ olduğundan sol taraf $\pi$ alanıdır. @prop:stk-boundary-sphere gereğince çember saat yönünün tersine gider ve $c^*\omega = \sin^2 t \, dt$ olur, integrali $\pi$'dir.
3. Evet. Çember, sınırı olmayan kompakt bir manifolddur ve $\int_{S^1} (x \, dy - y \, dx) = 2\pi \ne 0$ olduğundan form tam değildir.
:::

::: answer chk:stk-classical
1. $\operatorname{div} \mathbf{F} = 3$ olduğundan akı $3 \cdot \frac{4}{3}\pi = 4\pi$ olur.
2. $(1, 0, h)$ noktasında normal $e_1$'dir ve yan yüzün üst ayrıtındaki dışa doğru vektör $e_3$'tür. Pozitif teğet $v$ için $\det(e_1, e_3, v) > 0$ olur, dolayısıyla $v = -e_2$ olur. Bu, yukarıdan bakınca saat yönündedir.
3. Formun $d\big(\frac12(x \, dy - y \, dx)\big) = dx \wedge dy$ türevi vardır ve $\frac12 \int_{S^1} (x \, dy - y \, dx) = \frac12 \cdot 2\pi = \pi$ olur.
:::

::: answer chk:stk-riemannian
1. $\det g = \cosh^2 u$ olduğundan $dV_g = \cosh u \, du \wedge dv$ olur.
2. $\sqrt{g} = \sin\varphi$ ve $g^{\varphi\varphi} = 1$ ile $\Delta f = \frac{1}{\sin\varphi} \partial_\varphi(\sin\varphi \cdot (-\sin\varphi)) = -2\cos\varphi$ olur. Bu, @ex:stk-cap örneğindeki gibi $\Delta z = -2z$'dir.
3. $\partial M = \varnothing$ ile @thm:stk-divergence gereğince. Ayrıca Cartan formülüne göre $(\operatorname{div} X) \, dV_g = \mathcal{L}_X dV_g = d(i_X dV_g)$ olur ve bu tamdır, dolayısıyla @prop:stk-exact-zero uygulanır.
:::

## Alıştırmalar

::: solution exr:stk-circle-xdy
$c$ haritası $\int_0^{2\pi} \cos^2 t \, dt = \pi$ verir. İkinci harita pozitiftir ve bir noktayı kaçırır, bu yüzden @lem:stk-null-sets uygulanır ve geri çekme $2\cos^2 2t \, dt$ olur, $\int_0^{\pi} 2\cos^2 2t \, dt = \pi$'dir. $P = 0$ ve $Q = x$ ile @prop:stk-green gereğince integral, diskin alanı olan $\pi$'dir.
:::

::: solution exr:stk-annulus
1. $(2, 0)$ noktasında dışa doğru vektör $e_1$'dir ve $v = e_2$ için $(e_1, v)$ pozitiftir. $(1, 0)$ noktasında dışa doğru vektör $-e_1$'dir ve $v = -e_2$ için $(-e_1, v)$ pozitiftir. Dolayısıyla dış çember saat yönünün tersine, iç çember saat yönünde gider.
2. $d(x \, dy) = dx \wedge dy$ olduğundan sol taraf $4\pi - \pi = 3\pi$ olur. Dış çember $\int_0^{2\pi} 4\cos^2 t \, dt = 4\pi$ verir ve saat yönündeki iç çember $-\pi$ verir. Toplam $3\pi$'dir.
:::

::: solution exr:stk-rp1
Tek sayı olan $n = 1$ için @prop:stk-projective yönlendirilebilirliği verir. İkinci yolda, $t \mapsto t + \pi$ dönüşümü $(\cos t, \sin t)$ noktasını negatifine götürür ve $(\cos 2t, \sin 2t)$ noktasını sabit bırakır, dolayısıyla dönüşüm iyi tanımlıdır. Birebir ve örtendir. $\mathbb{R}P^1$ üzerindeki $t \in (\alpha, \alpha + \pi)$ haritasında ve $S^1$ üzerindeki bir açı haritasında $t \mapsto 2t$ olur, bu bir yerel difeomorfizmadır. Dolayısıyla $\mathbb{R}P^1$, yönlendirilebilir olan $S^1$ ile difeomorftur.
:::

::: solution exr:stk-preserving
$S^1$'in antipodal dönüşümü $\pi$ kadar dönmedir ve yönlendirmeyi korur. $S^2$'nin yansıması onu tersine çevirir (@sec:stk-volume-forms, Kendinizi sınayın, 3. soru). $T^2$'nin yer değiştirmesinin açı haritalarında Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dir, determinantı $-1$'dir, bu yüzden yönlendirmeyi tersine çevirir. Son dönüşümün matrisi $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$'dir ve determinantı $1$'dir, dolayısıyla yönlendirmeyi korur.
:::

::: solution exr:stk-rp2-mobius
1. $[p]$ noktası, $p = (x, y, z) \in S^2$ için ancak ve ancak $z^2 < 1/2$ ise $C$ içinde değildir, yani $p$ ve $-p$ noktaları $|z| < 1/\sqrt{2}$ kuşağında yer alır.
2. $z(v) = \tanh(v)/\sqrt{2}$ ve $\Psi(t, v) = \big(\sqrt{1 - z^2} \cos\frac{t}{2}, \sqrt{1 - z^2} \sin\frac{t}{2}, z\big)$ olsun. O zaman $\Psi(t + 2\pi, -v) = -\Psi(t, v)$ olur, dolayısıyla $\pi \circ \Psi$ bir $E_1 \to \mathbb{R}P^2 \setminus C$ dönüşümü verir. Bu dönüşüm örtendir. $\mathbb{R}^2$'nin iki noktası ancak ve ancak $(t, v) \mapsto (t + 2\pi, -v)$ dönüşümünün bir kuvveti kadar farklıysa aynı görüntüye sahiptir, dolayısıyla dönüşüm birebirdir. $\Psi$ bu kuşağa bir daldırma ve $\pi$ bir yerel difeomorfizma olduğundan, dönüşüm bir yerel difeomorfizmadır.
3. Yönlendirilebilir bir manifoldun açık alt kümesi, kısıtlanmış yönlendirmeyle yönlendirilebilirdir. 2. madde ve @prop:stk-mobius gereğince $\mathbb{R}P^2 \setminus C$ yönlendirilebilir değildir, dolayısıyla $\mathbb{R}P^2$ de değildir.
:::

::: solution exr:stk-sphere-radius
1. $p \in S_r$ noktasında dış birim normal $p / r$'dir ve $\Phi_p(v, w) = \det(p, v, w) = r \det(p/r, v, w)$ olur, bu da alan formunun $r$ katıdır.
2. $d\Phi = 3 \, dx \wedge dy \wedge dz$ olduğundan @prop:stk-gauss gereğince alan $\frac{1}{r} \cdot 3 \cdot \frac{4}{3}\pi r^3 = 4\pi r^2$ olur. Küresel haritada alan formu $r^2 \sin\varphi \, d\varphi \wedge d\theta$'dır ve integrali aynıdır.
3. 2\. madde gereğince integral $r \cdot 4\pi r^2 / r^3 = 4\pi$ olur. $\mathbb{R}^3 \setminus \{0\}$ üzerindeki $\eta = \Phi / |x|^3$ formu $S_r$ üzerine $\Phi / r^3$ olarak kısıtlanır. $f = |x|^{-3}$ ile $d(f\Phi) = (x \cdot \nabla f + 3f) \, dx \wedge dy \wedge dz = 0$ olur, çünkü $f$ $-3$ dereceli homojendir. Kabuğun sınırı, dış yönlendirmeli $S_{r_2}$ ile iç yönlendirmeli $S_{r_1}$'dir. Dolayısıyla @thm:stk-stokes gereğince $0 = \int_{S_{r_2}} \eta - \int_{S_{r_1}} \eta$ olur.
:::

::: solution exr:stk-torus-angles
1. $(0, 2\pi)^2$ üzerindeki $\psi$ haritası, ölçüsü sıfır olan iki çemberi kaçırır. Bir hesap $\psi_u \times \psi_v = r(R + r\cos v)(\cos u \cos v, \sin u \cos v, \sin v)$ verir, bu $N$'nin pozitif bir katıdır, dolayısıyla $\psi$ pozitiftir. @lem:stk-null-sets gereğince $\int_T du \wedge dv = 4\pi^2$ olur.
2. $\mu(\psi_u, \psi_v) = \det(N, \psi_u, \psi_v) = |\psi_u \times \psi_v|$ olduğundan $\mu = r(R + r\cos v) \, du \wedge dv$ olur. O zaman $\int_T z^2 \mu = \int_0^{2\pi} \int_0^{2\pi} r^3 \sin^2 v \, (R + r\cos v) \, du \, dv = 2\pi^2 R r^3$ olur, çünkü $\int_0^{2\pi} \sin^2 v \cos v \, dv = 0$'dır.
3. $du \wedge dv = d\eta$ olsaydı @prop:stk-exact-zero gereğince $\int_T du \wedge dv = 0$ olurdu, bu da 1. maddeyle çelişir.
:::

::: solution exr:stk-green-area
1. $(a\cos t, b\sin t)$ ile $x \, dy - y \, dx = ab \, dt$ olur, dolayısıyla alan $\frac12 \cdot 2\pi ab = \pi ab$'dir.
2. Kutupsal koordinatlarda $x \, dy - y \, dx = r^2 \, dt$ olur, dolayısıyla alan $\frac12 \int_0^{2\pi} (1 + \cos t)^2 \, dt = \frac12 (2\pi + \pi) = \frac{3\pi}{2}$'dir. Sivri noktadaki $\epsilon$ yarıçaplı diski çıkarın. Geri kalan $D_\epsilon$ kümesinin sınırında iki köşe vardır ve Green formülü, @exr:stk-square-corners alıştırmasındaki gibi onun üzerinde geçerlidir. $\epsilon \to 0$ iken $D_\epsilon$'nin alanı $D$'nin alanına yaklaşır ve küçük yay üzerindeki integral en çok $\frac12 \epsilon^2 \cdot 2\pi$ olur, bu da $0$'a yaklaşır.
:::

::: solution exr:stk-s3-volume
1. $\psi_\eta = (-\sin\eta \cos a, -\sin\eta \sin a, \cos\eta \cos b, \cos\eta \sin b)$, $\psi_a = \cos\eta \, (-\sin a, \cos a, 0, 0)$ ve $\psi_b = \sin\eta \, (0, 0, -\sin b, \cos b)$'dir. İç çarpımları $0$'dır ve uzunlukları $1$, $\cos\eta$ ve $\sin\eta$'dır. Dolayısıyla $\sqrt{\det g} = \cos\eta \sin\eta$ olur.
2. @lem:stk-null-sets gereğince $\operatorname{Vol}(S^3) = (2\pi)^2 \int_0^{\pi/2} \cos\eta \sin\eta \, d\eta = 4\pi^2 \cdot \frac12 = 2\pi^2$ olur.
:::

::: solution exr:stk-green-sphere
1. $\int_{S^2} z^2 \, dA = \int_0^{2\pi} \int_0^{\pi} \cos^2\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{2}{3} = \frac{4\pi}{3}$.
2. $f = h = z$ ve sınır olmadan @eq:stk-green-first gereğince $\int_{S^2} |\operatorname{grad} z|^2 \, dA = -\int_{S^2} z \, \Delta z \, dA = 2 \int_{S^2} z^2 \, dA = \frac{8\pi}{3}$ olur. Ayrıca $|\operatorname{grad} z|^2 = 1 - z^2$ ve $\int_{S^2} (1 - z^2) \, dA = 4\pi - \frac{4\pi}{3} = \frac{8\pi}{3}$'tür.
:::

::: solution exr:stk-square-corners
1. Alt, sağ, üst ve sol kenarlarda dışa doğru vektörler sırasıyla $-e_2$, $e_1$, $e_2$ ve $-e_1$'dir. Dolayısıyla alt kenar sağa, sağ kenar yukarı, üst kenar sola ve sol kenar aşağı gider: sınır saat yönünün tersine gider.
2. $d\omega = (\partial_x R - \partial_y P) \, dx \wedge dy$ olur. Fubini ve analizin temel teoremi gereğince $\int_Q \partial_x R = \int_0^1 (R(1, y) - R(0, y)) \, dy$ olur. Bu, $R \, dy$ formunun sağ kenar ile aşağı doğru gidilen sol kenar üzerindeki integralidir. $R \, dy$ formu yatay kenarlarda $0$'dır. Aynı biçimde $-\int_Q \partial_y P = \int_0^1 P(x, 0) \, dx - \int_0^1 P(x, 1) \, dx$ olur, bu da $P \, dx$ formunun alt kenar ile sola doğru gidilen üst kenar üzerindeki integralidir.
3. $\omega = \sum_i f_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$ yazın, böylece $d\omega = \sum_i (-1)^{i - 1} \partial_i f_i \, dx^1 \wedge \dots \wedge dx^n$ olur. $x^i = 0$ ve $x^i = 1$ yüzlerinde yalnızca $f_i$ terimi $0$'dan farklıdır. $\pm e_i$ dışa doğru vektörü $i - 1$ vektörün önünden geçerek öne gelir, bu yüzden bu yüzler $x^j$, $j \ne i$ koordinatlarında $(-1)^i$ ve $(-1)^{i - 1}$ işaretlerini alır. $x^i$ üzerinde Fubini, $\int (-1)^{i-1} \partial_i f_i = (-1)^{i-1} \int (f_i|_{x^i = 1} - f_i|_{x^i = 0})$ verir, bu da iki yüz üzerindeki toplamdır.
:::

::: solution exr:stk-lie-orientable
1. $L_g$, tersi $L_{g^{-1}}$ olan bir difeomorfizmadır, dolayısıyla $d(L_g)_e$ bir izomorfizmadır ve $E_i(g) = d(L_g)_e E_i(e)$ bir tabandır.
2. Bir haritada, pürüzsüz $E_1, \dots, E_n$ alanlarının bileşenleri her noktada tersinir olan pürüzsüz bir matris oluşturur. Tersinin satırları, $\theta^i(E_j) = \delta^i_j$ olan pürüzsüz $1$-formlar $\theta^i$ verir. O zaman $\mu = \theta^1 \wedge \dots \wedge \theta^n$ için $\mu(E_1, \dots, E_n) = 1$ olur, dolayısıyla $\mu$ bir hacim formudur ve @thm:stk-volume-form-orientable gereğince $G$ yönlendirilebilirdir.
3. $SO(3)$ bir Lie grubudur, dolayısıyla yönlendirilebilirdir. @thm:smf-so3 ve @prop:smf-so3-ball onu $\mathbb{R}P^3$ ile özdeşleştirir, $3$ tek sayı olduğundan bu, @prop:stk-projective gereğince yönlendirilebilirdir.
:::

::: solution exr:stk-klein-cover
1. Bir hesap $a b a^{-1} = b^{-1}$ verir, dolayısıyla grubun her elemanı $(t, v) \mapsto (t + 2\pi k, (-1)^k v + 2\pi l)$ biçimindedir ve Jacobi determinantı $(-1)^k$'dir. $(-1)^k$ değerine giden dönüşüm, $\{\pm 1\}$ üzerine bir homomorfizmadır. Çekirdeği, yani $k$ çift olan elemanlar, indeksi $2$ olan ve $a^2(t, v) = (t + 4\pi, v)$ ile $b$ tarafından üretilen alt gruptur.
2. Çekirdek, $4\pi\mathbb{Z} \times 2\pi\mathbb{Z}$ kadar ötelemelerin grubudur, dolayısıyla bölüm bir simittir. Onun $[t, v]$ noktasını $([t, v]_K, o)$ noktasına gönderin; burada $o$, $\mathbb{R}^2$'nin standart yönlendirmesinin görüntüsüdür. Çekirdek bu yönlendirmeyi korur, dolayısıyla dönüşüm iyi tanımlıdır. $a$ elemanı yönlendirmeyi tersine çevirir, bu yüzden iki ters görüntü $[t, v]$ ve $[t + 2\pi, -v]$ iki farklı yönlendirmeye gider ve dönüşüm birebir ve örtendir. Haritalarda, @ex:stk-projective-cover örneğindeki gibi birim dönüşümdür.
3. Evet. $\widetilde{M}$'nin bir $U$ bileşeni olduğunu varsayın. Bağlantılı bir $V$ harita tanım kümesi üzerinde, $V^\pm$ kümelerinin her biri bağlantılıdır, dolayısıyla ya $U$ içinde yer alır ya da $U$'yu kaçırır. Bu yüzden $\pi^{-1}(p) \cap U$ noktalarının sayısı yerel olarak sabittir ve $M$ üzerinde sabittir. Sayı $2$ ise $U = \widetilde{M}$ olur. Sayı $1$ ise $p \mapsto$ $p$ üzerindeki $U$ noktasının yönlendirmesi, $M$'nin var olmayan sürekli bir yönlendirmesi olurdu.
:::

::: solution exr:stk-outward-normal
1. Ayırma teoremi gereğince $p$, iki bileşenin de sınır noktasıdır. $C$ silindirinde, $p$'de grafiğin üstündeki ve altındaki noktalar iki bağlantılı küme oluşturur ve her bileşen bunlardan birini keser. Dolayısıyla iki küme farklı bileşenlerde yer alır ve iki birim normalden tam biri sınırsız bileşene doğru bakar.
2. $C$ içinde, grafiğin üstündeki küme sınırsız bileşende yer alsın. $q \in M \cap C$ için $(-\nabla h, 1) / \sqrt{1 + |\nabla h|^2}$ normali grafiğin üstüne bakar, dolayısıyla $N(q)$'dur. Bu normal $q$'ya göre süreklidir.
3. @thm:stk-jordan-brouwer ispatı @thm:stk-compact-hypersurface teoreminin normal alanından başlar, dolayısıyla bu ispat döngüseldir. Döngüyü kırmak için ayırma teoremini normal alan olmadan ispatlayın. @lem:stk-crossing lemmasının 3. maddesi gereğince $W(p + s\nu) \ne W(p - s\nu)$ olduğundan en az iki bileşen vardır. En çok iki bileşen vardır, çünkü iki yerel tarafı $p$'deki iki yerel tarafın bileşenlerinde olan $q \in M$ noktaları kümesi $M$ içinde hem açık hem kapalıdır. Bu yol, Samelson'ın ispatındaki gibi lemmanın 3. maddesini kullanır.
:::

::: solution exr:stk-katz1979
1. 8\. soru, bir $\mathbf{F} = (X, Y, Z)$ alanı, $\mathbf{N}$ normaline sahip sınırlı bir $S$ yüzeyi ve onun kenarı için $\iint_S (\operatorname{curl} \mathbf{F}) \cdot \mathbf{N} \, dA = \int_{\partial S} \mathbf{F} \cdot \mathbf{T} \, ds$ olduğunu göstermeyi ister. @prop:stk-classical-stokes dilinde bu, $\int_S d\omega_{\mathbf{F}} = \int_{\partial S} \omega_{\mathbf{F}}$'dir.
2. Klasik ifadeler, yüzeyin iki yüzlü ve kompakt olduğunu, yüzeyin ve kenarının pürüzsüz olduğunu ve kenarın yönünün normalle nasıl eşleştiğini açıkça söylemez. @thm:stk-stokes teoremi, sınırı olan yönlendirilmiş bir manifold ve kompakt destekli bir form ister ve @def:stk-boundary-orientation yönü belirler: dışa doğru vektör önce gelir.
3. $\mathbf{F} = (P, Q, R)$ için Ostrogradsky formülü $\iiint_D \operatorname{div} \mathbf{F} \, dV = \iint_{\partial D} (P \cos\lambda + Q \cos\mu + R \cos\nu) \, dA$'dır; burada $\cos\lambda$, $\cos\mu$ ve $\cos\nu$, $\mathbf{N}$'nin bileşenleridir. @lem:stk-dictionary gereğince sağ taraf $\int_{\partial D} \Phi_{\mathbf{F}}$, sol taraf $\int_D d\Phi_{\mathbf{F}}$'dir.
:::

::: solution exr:stk-samelson1969
1. Kompaktlık, yakınsak bir alt dizi aracılığıyla @lem:stk-crossing lemmasının 2. maddesindeki düzgün $s_0$ değerini verir. $M$ kapalı bir alt küme ise aynı argüman $M \cap \bar B_k$ üzerinde, $k$ yarıçaplı $B_k$ yuvarındaki $M$ noktaları için işe yarayan bir $s_k > 0$ sabiti verir. $M \cap \bar B_k$ üzerinde $s_0(p) \le s_{k+1}$ olan ve bir birimin ayrışımıyla kurulan sürekli bir fonksiyon, $s_0$'ın yerini alır. $W$ sayımı da kompaktlık kullanır, çünkü $\deg_2 u_x$ için $M$'nin kompakt olması gerekir. Kapalı bir $M$ için bunu, sabit bir noktadan başlayan bir yolun kesişimlerinin paritesiyle değiştirin; bu, uçları sabit tutan homotopilerde değişmezdir.
2. Açık şerit, @eq:surf-mobius altında $|v| < 1/2$ kümesinin görüntüsüdür. $v \to 1/2$ iken $\mathbf{r}(u, v)$ noktaları, açık şeritte olmayan kenar noktalarına yakınsar. Dolayısıyla şerit kapalı değildir.
3. $\mathbb{R}P^2$ kompakttır, dolayısıyla görüntüsü kompakt ve kapalıdır. Görüntü gömülü bir altmanifold olsaydı, sınırı olmayan kompakt bir hiperyüzey olurdu ve @thm:stk-compact-hypersurface gereğince yönlendirilebilirdi. Bir difeomorfizma yönlendirmeyi geri taşır, bu da @prop:stk-projective ile çelişir.
:::

::: solution exr:stk-compute
1. $\operatorname{div} \mathbf{F} = 3x^2$ ve $\iiint_{|x| \le 1} 3x^2 \, dV = \int_0^1 r^2 \cdot 4\pi r^2 \, dr = \frac{4\pi}{5}$'tir. `SphereIntegral` bu değeri yuvarlama hatası farkıyla verir, `TestSphereExact` bunu kontrol eder.
2. Derecesi en çok $4$ olan $20$ rastgele alan için (tohum $1$), $12$ düğümlü $8$ panelle en büyük fark yaklaşık $1.5 \times 10^{-14}$'tür. Haritalardaki integrandlar pürüzsüzdür, bu yüzden Gauss-Legendre kuralının hatası düğüm sayısıyla hızla düşer.
3. Açı haritası pozitiftir ve yüzey, haritada çıkarılan diskin dışındadır. Dolayısıyla çemberdeki dışa doğru vektör diske doğru bakar ve çember, @exr:stk-annulus alıştırmasının iç çemberi gibi saat yönünde gider. Bu yüzden kod, saat yönünün tersindeki integralin eksilisini alır. Delik üzerindeki ve tümleyeni üzerindeki iki tarafın toplamı $\int_T d\omega = 0$'dır.
4. Hata, $2$ düğümlü $1$ panelle $-7.2$, $4$ düğümle $-1.8 \times 10^{-3}$ ve $6$ düğümle $-6.6 \times 10^{-8}$'dir. $6$ düğümlü $2$ panelden itibaren $-7.6 \times 10^{-9}$ civarında kalır (bağıl $3.4 \times 10^{-11}$); bu, `SO3Density` içindeki sonlu farkların hatasıdır. `TestSO3` yoğunluğu yalnızca bir noktada, hacmi ise $10^{-8}$ hassasiyetle kontrol eder.
:::

::: solution exr:stk-lean
```lean
example (f f' : ℝ → ℝ) (a b : ℝ) (hf : ∀ x ∈ Set.uIcc a b, HasDerivAt f (f' x) x)
    (hint : IntervalIntegrable f' MeasureTheory.volume a b) :
    ∫ x in a..b, f' x = f b - f a := by
  exact intervalIntegral.integral_eq_sub_of_hasDerivAt hf hint
```
Dosya Mathlib ile kontrol edildi.
:::
