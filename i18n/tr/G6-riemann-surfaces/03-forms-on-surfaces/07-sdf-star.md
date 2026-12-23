---
title: "Yıldız operatörü ve iç çarpım"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/07-sdf-star.md
source_hash: "b3428dc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Riemann yüzeyi üzerinde teğet vektörlerin uzunluklarının anlamı yoktur, ama açıların vardır, çünkü geçiş dönüşümleri konformdur. Bu, bir kovektörü bir dik açı döndürmeye ve $|\omega|^2$'nin yüzey üzerindeki integralini tanımlamaya yeter.

## 1-formlar üzerinde yıldız operatörü

Boyutu $n$ olan yönlendirilmiş bir iç çarpım uzayında [[hodge-star|Hodge yıldızı]] $\Lambda^k V$'yi $\Lambda^{n - k} V$'ye gönderir (@def:wedge-hodge-star). $n = 2$ ve $k = 1$ için $e_1, e_2$ pozitif bir ortonormal taban olsun. O zaman $\star e_1 = e_2$ ve $\star e_2 = - e_1$'dir: yıldız, $+\pi/2$ açısıyla dönmedir. Bunun için açılar ve bir yönlendirme gerekir, uzunluklar gerekmez (@fig:sdf-star).

::: definition def:sdf-star (Yıldız operatörü) {lean="none: Mathlib has no differential forms on a manifold, so it has no star operator on them"}
$X$ bir Riemann yüzeyi olsun. *Yıldız operatörü*, $X$ üzerindeki bir $\omega$ $1$-formunu, her $z = x + iy$ haritasında şöyle olan $\star \omega$ $1$-formuna gönderir:
$$ \star (P \, dx + Q \, dy) = - Q \, dx + P \, dy . $$ {#eq:sdf-star}
@prop:sdf-star-conformal gereğince bu, haritaya bağlı değildir.
:::

Demek ki $\star dx = dy$ ve $\star dy = - dx$, $\star \star = -1$'dir ve $\star$, pürüzsüz fonksiyonlar üzerinde doğrusaldır. Doğrusallık gereğince
$$ \star dz = dy - i \, dx = - i \, dz , \qquad \star d\bar{z} = dy + i \, dx = i \, d\bar{z} . $$ {#eq:sdf-star-dz}

::: proposition prop:sdf-star-conformal (Yıldız yalnızca karmaşık yapıya bağlıdır) {lean="none: the statement uses the star operator on forms on a surface, which Mathlib does not have"}
1. @eq:sdf-star eşitliğindeki $\star \omega$ formu bütün haritalarda aynıdır. Bu form $- i \, \omega^{1,0} + i \, \omega^{0,1}$'dir.
2. Holomorf bir $F \colon X \to Y$ dönüşümü için $F^*(\star \omega) = \star F^* \omega$'dır.
3. $m$, $X$ üzerinde, her haritada bir $\lambda > 0$ fonksiyonuyla $\lambda \, (dx^2 + dy^2)$ olan bir Riemann metriği olsun. $m$'nin kovektörler üzerindeki Hodge yıldızı $\star$'dır.
:::

::: proof
1. @eq:sdf-star-dz gereğince $\star$, $(1, 0)$ tipindeki formları $-i$ ile, $(0, 1)$ tipindekileri $i$ ile çarpar. $\omega$'nın iki parçası haritaya bağlı değildir.
2. $F^*$ tipleri korur, dolayısıyla bu, 1. maddeden çıkar.
3. $m$ için $\sqrt{\lambda} \, dx$ ve $\sqrt{\lambda} \, dy$ kovektörleri pozitif bir ortonormal taban oluşturur. Demek ki Hodge yıldızı $\sqrt{\lambda} \, dx$'i $\sqrt{\lambda} \, dy$'ye ve $\sqrt{\lambda} \, dy$'yi $- \sqrt{\lambda} \, dx$'e gönderir. $\sqrt{\lambda}$'ya bölmek @eq:sdf-star eşitliğini verir.
:::

::: figure fig:sdf-star {fig=g6-sdf-star width=0.9}
Yıldız operatörü, $(P, Q)$ oku olarak çizilen her $P \, dx + Q \, dy$ kovektörünü bir dik açı döndürür. (a) Sekiz noktada $\omega = x \, dx + y \, dy$ formu; $\star \omega = - y \, dx + x \, dy$ vurgu rengindedir. (b) Aynı iki form, bir çeyrek düzlemin $w = z^2/2$ haritasında. Dik açılar korunur.
:::

Bir haritada gerçek bir $f$ fonksiyonu için $\star df = - f_y \, dx + f_x \, dy$'dir. Demek ki $d \star df = (f_{xx} + f_{yy}) \, dx \wedge dy$'dir ve bu, @eq:sdf-laplace gereğince $2 i \, \partial \bar{\partial} f$'dir. O hâlde $\star df$ kapalı olduğunda $f$ harmoniktir.

## İç çarpım

$\omega = P \, dx + Q \, dy$ ve $\eta = R \, dx + S \, dy$, karmaşık katsayılı $1$-formlar olsun. O zaman $\star \bar{\eta} = - \bar{S} \, dx + \bar{R} \, dy$ ve
$$ \omega \wedge \star \bar{\eta} = (P \bar{R} + Q \bar{S}) \, dx \wedge dy . $$ {#eq:sdf-pointwise}

::: definition def:sdf-inner-product (1-formların iç çarpımı) {lean="none: the definition integrates 2-forms over the surface, and Mathlib has no differential forms on a manifold"}
$X$ bir Riemann yüzeyi olsun. $X$ üzerinde kompakt destekli pürüzsüz $\omega$ ve $\eta$ $1$-formları için
$$ \langle \omega, \eta \rangle = \int_X \omega \wedge \star \bar{\eta} , \qquad \| \omega \| = \sqrt{\langle \omega, \omega \rangle} . $$ {#eq:sdf-inner-product}
:::

$X$ kompakt ise her formun desteği kompakttır ve iç çarpım $X$ üzerindeki bütün pürüzsüz $1$-formlar için tanımlıdır. @eq:sdf-pointwise gereğince iç çarpım $\omega$'ya göre doğrusaldır, $\langle \eta, \omega \rangle = \overline{\langle \omega, \eta \rangle}$'dır ve $\langle \omega, \omega \rangle$ yerel olarak $(|P|^2 + |Q|^2) \, dx \wedge dy$'nin integralidir. Haritalar pozitiftir, dolayısıyla $\langle \omega, \omega \rangle \geq 0$'dır. Bu yalnızca $\omega = 0$ için $0$'dır, çünkü integrand süreklidir. Demek ki bu, kompakt destekli pürüzsüz $1$-formların uzayı üzerinde bir iç çarpımdır. Bölüm 4 bu uzayı tamlar. Desteği bir haritada kompakt olan gerçek bir $f$ fonksiyonu için $\| df \|^2 = \int (f_x^2 + f_y^2) \, dx \, dy$'dir, yani Dirichlet integralidir. Yıldız iç çarpımı korur, $\langle \star \omega, \star \eta \rangle = \langle \omega, \eta \rangle$, çünkü $(P, Q)$'yu $(-Q, P)$'ye götürür.

::: theorem thm:sdf-positivity (Pozitiflik) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
$\omega$, bir $X$ Riemann yüzeyi üzerinde $(1, 0)$ tipinde, kompakt destekli pürüzsüz bir $1$-form olsun. O zaman
$$ \| \omega \|^2 = i \int_X \omega \wedge \bar{\omega} . $$ {#eq:sdf-positivity}
$X$ kompakt ve $\omega \neq 0$, $X$ üzerinde holomorf bir diferansiyel ise $i \int_X \omega \wedge \bar{\omega} > 0$'dır.
:::

::: proof
$\bar{\omega}$ formunun tipi $(0, 1)$'dir, dolayısıyla @prop:sdf-star-conformal gereğince $\star \bar{\omega} = i \bar{\omega}$'dır. Bu, @eq:sdf-positivity eşitliğini verir. $X$ kompakt ise her holomorf diferansiyel pürüzsüz ve kompakt desteklidir, dolayısıyla $\omega \neq 0$ için $\| \omega \|^2 > 0$'dır.
:::

Bir haritada, $\omega = f \, dz$ ile, @eq:sdf-area eşitliği $i \, \omega \wedge \bar{\omega} = 2 |f|^2 \, dx \wedge dy$ verir.

::: proposition prop:sdf-orthogonal (Tiplerin ortogonalliği) {lean="none: the statement uses the inner product of 1-forms on a surface, which Mathlib does not have"}
$\omega$'nın tipi $(1, 0)$, $\eta$'nın tipi $(0, 1)$ olsun ve ikisi de $X$ üzerinde pürüzsüz ve kompakt destekli olsun. O zaman $\langle \omega, \eta \rangle = 0$'dır. Özel olarak, kompakt bir yüzey üzerinde holomorf diferansiyeller *antiholomorf* diferansiyellere, yani $\theta \in \Omega(X)$ olmak üzere $\bar{\theta}$ formlarına ortogonaldir.
:::

::: proof
$\bar{\eta}$ formunun tipi $(1, 0)$'dır, dolayısıyla $\star \bar{\eta} = - i \bar{\eta}$'nın tipi de $(1, 0)$'dır. $(1, 0)$ tipinde iki formun kama çarpımı $0$'dır.
:::

Demek ki kompakt bir yüzey üzerinde $\Omega(X) \cap \overline{\Omega(X)} = 0$'dır ve $\Omega(X) \oplus \overline{\Omega(X)}$ toplamı kapalı formlardan oluşur. @exr:sdf-upper-bound, bu toplamdaki sıfırdan farklı hiçbir formun pürüzsüz bir $F$ fonksiyonu için $dF$ olmadığını gösterir. Bölüm 4, toplamın karmaşık katsayılı birinci kohomolojinin tümünü doldurduğunu ispatlar.

::: example ex:sdf-norms (İki yüzey üzerinde normlar)
$X = \mathbb{C}/\Lambda$ üzerinde $\| dz \|^2 = 2 \int_X dx \wedge dy$'dir, yani bir periyot paralelkenarının alanının iki katıdır. $\operatorname{Im}(\omega_2/\omega_1) > 0$ olan $\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ için bu $2 \operatorname{Im}(\bar{\omega}_1 \omega_2)$'dir. Demek ki normu periyotlar verir; Bölüm 7 bunu bütün kompakt yüzeylere genişletir.

$y^2 = x^5 - 1$ üzerinde $\zeta = e^{2 \pi i/5}$ ve afin eğrinin bir otomorfizması olan $\sigma(x, y) = (\zeta x, y)$ alın. Bu, $\infty$'a genişler ve orada $(u, v) \mapsto (\zeta^{-1} u, \zeta^{-3} v)$ olarak okunur. $\omega = dx/y$ ve $\eta = x \, dx/y$ olsun. O zaman $\sigma^* \omega = \zeta \omega$ ve $\sigma^* \eta = \zeta^2 \eta$ olur. $\sigma$ biholomorf olduğundan @prop:sdf-star-conformal gereğince iç çarpımı korur. Demek ki $\langle \omega, \eta \rangle = \zeta \, \overline{\zeta^2} \, \langle \omega, \eta \rangle = \zeta^{-1} \langle \omega, \eta \rangle$ ve $\langle \omega, \eta \rangle = 0$'dır.
:::

::: check chk:sdf-star
1. $\mathbb{C} \setminus \{ 0 \}$ üzerinde $\star (dz/z)$'yi kutupsal koordinatlarda hesaplayın ve $\star (dr/r)$ ile $\star d\theta$'yı buradan okuyun.
2. $\omega = P \, dx + Q \, dy$ gerçek olsun. $\omega + i \star \omega$'nın tipinin $(1, 0)$ olduğunu gösterin ve onu $dz$'nin bir katı olarak bulun.
3. $\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ kare simidi üzerinde $\| dx \|$'i ve $\langle dx, dz \rangle$'yi bulun.
:::
