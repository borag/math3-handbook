---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/11-bergman-kernel/exercises.md
source_hash: "f09bc747"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:berg-radius {level=1}
$\{ z \in \mathbb{C} : \lvert z - a \rvert < R \}$ diskinin Bergman çekirdeğini bulun.
:::

::: exercise exr:berg-center {level=1}
$a_1, \ldots, a_n > 0$ ve $\Omega = \{ z \in \mathbb{C}^n : \sum_j \lvert z_j \rvert^2 / a_j^2 < 1 \}$ olsun. $K_\Omega(0, 0)$'ı bulun ve $\Omega$'nın hacmiyle karşılaştırın.
:::

::: exercise exr:berg-product {level=2}
$\Omega_1 \subseteq \mathbb{C}^n$ ve $\Omega_2 \subseteq \mathbb{C}^m$ açık olsun ve boş olmasın. $K_{\Omega_1 \times \Omega_2}$'nin $K_{\Omega_1}$ ile $K_{\Omega_2}$'nin çarpımı olduğunu gösterin.
:::

::: exercise exr:berg-entire {level=1}
1. $A^2(\mathbb{C}^n) = \{0\}$ olduğunu gösterin.
2. $\varphi = \lvert z \rvert^2$ ağırlığı için $\mathbb{C}^n$ üzerindeki $K_\varphi$ çekirdeğini bulun.
:::

::: exercise exr:berg-punctured {level=2}
Her $f \in A^2(\Delta \setminus \{0\})$'ın $A^2(\Delta)$'daki bir fonksiyona genişlediğini gösterin. $\Delta \setminus \{0\}$'ın Bergman çekirdeği nedir?
:::

::: exercise exr:berg-triangle {level=2}
$T = \{ \lvert z \rvert < \lvert w \rvert < 1 \}$ olsun. $z^a w^b \in A^2(T)$ olan bütün $(a, b) \in \mathbb{Z}^2$'leri ve bu fonksiyonların normlarını bulun. @eq:berg-triangle çekirdeğini serisinden yeniden hesaplayın.
:::

::: exercise exr:berg-increasing {level=2}
$\Omega_1 \subseteq \Omega_2 \subseteq \cdots$, $\mathbb{C}^n$'de birleşimi $\Omega$ olan boş olmayan açık kümeler ve $w \in \Omega_1$ olsun. $K_{\Omega_\nu}(w, w) \to K_\Omega(w, w)$ olduğunu ve $\Omega$ üzerinde yerel düzgün olarak $K_{\Omega_\nu}(\cdot, w) \to K_\Omega(\cdot, w)$ olduğunu gösterin.
:::

::: exercise exr:berg-bidisc {level=2}
$r, s \in [0, 1)$ için bidiskin Bergman metriğinde $(0, 0)$'dan $(r, s)$'ye olan uzaklığı bulun.
:::

::: exercise exr:berg-isometry {level=2}
$F \colon B_n \to B_n$ holomorf ve $F(0) = 0$ olsun. Yuvarın Bergman metriğinde bütün $v$'ler için $\lvert F'(0) v \rvert_0 = \lvert v \rvert_0$ olduğunu varsayalım. $F$'nin üniter bir dönüşüm olduğunu gösterin.
:::

::: exercise exr:berg-annulus-projection {level=2}
$\{ r < \lvert z \rvert < 1 \}$ dairesel halkası üzerinde $\bar z$'nin Bergman izdüşümünü ve $\bar\partial u = d\bar z$'nin en küçük normlu çözümünü bulun.
:::

::: exercise exr:berg-one-variable {level=2}
$f$, $\operatorname{Im} w = \lvert z \rvert^2$ üzerinde, $z$ ve $u = \operatorname{Re} w$ koordinatlarında bir CR fonksiyonu olsun. $f$ yalnızca $z$'ye bağlıysa ve yalnızca $u$'ya bağlıysa $f$ hakkında ne söyleyebilirsiniz?
:::

::: exercise exr:berg-flat-piece {level=2}
$M = \{ \operatorname{Im} w = 0 \} \subset \mathbb{C}^2$ ve $h \colon \mathbb{R} \to \mathbb{R}$, $C^\infty$ sınıfından olsun. $f(z, w) = h(\operatorname{Re} w)$'nin $M$ üzerinde bir CR fonksiyonu olduğunu gösterin. $f$'nin $0$ yakınında, $\{ \operatorname{Im} w \ge 0 \}$ üzerinde sürekli ve $\operatorname{Im} w > 0$ için holomorf olan bir fonksiyona genişlediğini varsayalım. $h$'nin $0$ yakınında gerçek analitik olduğunu gösterin.
:::

::: exercise exr:berg-moments {level=2}
$S$, $\mathbb{C}^2$'deki birim küre, $\sigma$ onun yüzey ölçüsü ve $f$, $S$ üzerinde $C^\infty$ sınıfından bir CR fonksiyonu olsun.

1. $(a, b) \ne (0, 0)$ olan bütün $a, b \ge 0$ tam sayıları için $\int_S f \, z^a w^b \, d\sigma = 0$ olduğunu gösterin.
2. Bu koşulun yeterli olmadığını gösterin: $S$ üzerinde 1. maddenin koşulunu sağlayan ve CR fonksiyonu olmayan pürüzsüz bir fonksiyon bulun.
:::

::: exercise exr:berg-compute {level=2 compute=true}
$E = \{ \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ ve $p = (\frac{\sqrt3}{2}, \frac{1}{\sqrt2}) \in \partial E$ olsun.

1. $p$'deki dış normali, @thm:berg-boundary içindeki $\lambda$ özdeğerini ve limiti bulun.
2. Bir Reinhardt bölgesinin çekirdeğini tek terimlilerinin normlarından hesaplayan bir program yazın. $d = 0.1$ ve $d = 0.01$ için $d^3 K_E(p - d\nu, p - d\nu)$'yü hesaplayın ve @eq:berg-ellipsoid ile ve limitle karşılaştırın.
:::

::: exercise exr:berg-annulus-zeros {level=3}
$0 < r \le \frac{1}{10}$ ve $A = \{ r < \lvert z \rvert < 1 \}$ olsun. $g(t)$, @eq:berg-annulus eşitliğinin sağ tarafı olsun.

1. $g(-r) > 0$ olduğunu gösterin. $r \log \frac1r < \frac14 (1 - r^2)$ olduğunu kullanın.
2. $x \to 1$ için $g(-x)$'in limitinin negatif olduğunu gösterin.
3. $K_A(z, -z) = 0$ olan bir $z \in A$ olduğu sonucuna varın. $A$'nın, çekirdeği sıfırsız olan bir bölgeye biholomorf olmadığını gösterin.
:::

::: exercise exr:berg-proper {level=3}
$F \colon \Omega \to \Omega'$, $\mathbb{C}^n$'nin boş olmayan açık kümeleri arasında holomorf olsun. $\Omega'$'nün her noktasının, $\det F'(z) \ne 0$ olan en çok $m$ tane $z$ ters görüntüsü olduğunu varsayalım.

1. Bütün $z \in \Omega$ için $\lvert \det F'(z) \rvert^2 \, K_{\Omega'}(F(z), F(z)) \le m \, K_\Omega(z, z)$ olduğunu gösterin.
2. $F(z, w) = (z, w^2)$, $E = \{ \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ elipsoidinden $B_2$'ye olsun. $K_E$'nin $w$'ye göre tek fonksiyon olan kısmının şu olduğunu gösterin:
$$ \frac12 \bigl( K_E((z, w), (z', w')) - K_E((z, w), (z', -w')) \bigr) = 2 w \overline{w'} \, K_{B_2}\bigl( F(z, w), F(z', w') \bigr) , $$
ve bunu @eq:berg-ellipsoid ile kontrol edin.
:::

::: exercise exr:berg-wong {level=4 source=sukhov2019}
*Wong-Rosay teoremi.* $\Omega \subset \mathbb{C}^n$ bağlantılı ve güçlü sözde dışbükey bir bölge olsun. Bir $a \in \Omega$ noktası ve $\Omega$'nın, $F_\nu(a)$ bir $p \in \partial\Omega$ noktasına yaklaşan $F_\nu$ otomorfizmaları olduğunu varsayalım. $\Omega$'nın $B_n$'ye biholomorf olduğunu şu adımlarla gösterin.

1. $\Psi \colon B_n \to B_n$ holomorf ve $\Psi(0) = 0$ olsun. $\lvert \det \Psi'(0) \rvert \le 1$ olduğunu ve eşitliğin yalnızca $\Psi$ üniter ise sağlandığını gösterin.
2. $D$ bir bölge ve $G \colon D \to \mathbb{C}^n$, $G(D) \subseteq \overline\Omega$ olan holomorf bir dönüşüm olsun. $G(D) \subseteq \Omega$ olduğunu ya da $G$'nin sabit olduğunu gösterin. Yerel düzgün olarak $F_\nu \to p$ olduğu sonucuna varın.
3. @thm:berg-boundary teoreminin ispatında $\varepsilon$, $M$, $C$ sayıları ve $U$ ile $V$'nin büyüklüğü, $p$ yakınındaki bütün $q$ sınır noktaları için aynı seçilebilir. Bunu açıklayın. $q$, $F_\nu(a)$'ya en yakın sınır noktası olsun; iç ve dış modeli kullanarak $g_\nu(0) = a$ olan $g_\nu \colon B_n \to \Omega$ dönüşümlerini ve $\Omega$'nın büyük parçalarından $B_n$'ye, $H_\nu(a) = 0$ olan $H_\nu$ dönüşümlerini kurun. Bunları, $\varepsilon \to 0$ yavaşça olursa $\lvert \det (H_\nu \circ g_\nu)'(0) \rvert \to 1$ olacak biçimde seçin.
4. $g$ ve $H$ limitlerine geçin ve $H$'nin $\Omega$'dan $B_n$ üzerine biholomorf olduğunu gösterin.
:::

::: exercise exr:berg-lean {level=2 lean=true}
$H$, sonlu bir $(b_i)$ ortonormal tabanı olan karmaşık bir Hilbert uzayı ve $\mathrm{ev}$, $H$'den $X \to \mathbb{C}$ fonksiyonlarına doğrusal bir dönüşüm olsun. $k_w = \sum_i \overline{\mathrm{ev}(b_i)(w)} \, b_i$ alın. Lean'de şunları ispatlayın:

1. bütün $f \in H$ için $\langle k_w, f \rangle = \mathrm{ev}(f)(w)$'dir;
2. $\mathrm{ev}(k_w)(z) = \sum_i \mathrm{ev}(b_i)(z) \, \overline{\mathrm{ev}(b_i)(w)}$'dir;
3. Madde 1'deki özelliği taşıyan tek vektör $k_w$'dir.
:::

## Konuşalım

- Bergman çekirdeği bütün bölge üzerindeki integrallerle tanımlanır. Bir sınır noktasındaki büyümesi neden yalnızca sınırın bu noktanın yakınındaki kısmına bağlıdır? Bunu hangi araç sağlar?
- Bir arkadaşınız şöyle diyor: “Bir CR fonksiyonu, gerçek boyutu tek sayı olan bir küme üzerinde tanımlıdır. Demek ki holomorf fonksiyonlarla hiçbir ilgisi yoktur.” Bu bölümün hangi teoremleri buna cevap verir ve bunların neye ihtiyacı vardır?
- Lewy denkleminin katsayıları polinomdur ve yine de bazı pürüzsüz sağ taraflar için çözümü yoktur. Her doğrusal denklemin yerel çözümleri olduğuna inanan bir fizikçiye ne söylerdiniz?
