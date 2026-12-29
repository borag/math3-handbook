---
title: "Bergman metriği"
source: content/N15-several-complex-variables/11-bergman-kernel/04-berg-metric.md
source_hash: "4445f51e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:berg-transform gereğince biholomorf bir $F \colon \Omega \to \Omega'$ dönüşümü, $k_\Omega(z) = K_\Omega(z, z)$ fonksiyonunu yalnızca bir çarpanla değiştirir:
$$ \log k_\Omega = \log k_{\Omega'} \circ F + \log \lvert \det F' \rvert^2 . $$ {#eq:berg-log}
Son terim yerel olarak holomorf bir fonksiyonun gerçek kısmıdır. Demek ki bütün $\partial^2 / \partial z_j \partial \bar z_k$ türevleri 0'dır ve $\log k_\Omega$'nın karışık ikinci türevleri $F$ altında, bir metrik gibi, yalnızca zincir kuralıyla değişir.

::: definition def:berg-metric (Bergman metriği) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$ boş olmayan sınırlı bir açık küme olsun. $\Omega$'nın **Bergman metriği** (Bergman metric), şu matris ve şu uzunlukla verilir:
$$ g_{j\bar k}(z) = \frac{\partial^2 \log k_\Omega}{\partial z_j \, \partial \bar z_k}(z) , \qquad \lvert v \rvert_z = \Bigl( \sum_{j,k=1}^n g_{j\bar k}(z) \, v_j \bar v_k \Bigr)^{1/2} \quad (v \in \mathbb{C}^n) . $$ {#eq:berg-metric}
:::

Demek ki $\lvert v \rvert_z^2$, $\log k_\Omega$'nın $z$'deki Levi formudur. $\Omega$ sınırlı olduğundan $k_\Omega > 0$'dır. Matrisi yerel olarak, gerçek bir $u$ fonksiyonu için $\partial_j \bar\partial_k u$ olan Hermitsel bir metriğe Kähler metriği denir; demek ki Bergman metriği bir Kähler metriğidir.

::: theorem thm:berg-metric (Pozitif ve değişmez) {lean="none: not in Mathlib"}
$\Omega, \Omega' \subset \mathbb{C}^n$ sınırlı ve açık olsun ve boş olmasın.

1. $z \in \Omega$ ve $v \in \mathbb{C}^n$ için şu geçerlidir:
$$ \lvert v \rvert_z^2 = \frac{1}{k_\Omega(z)} \, \max \Bigl\{ \Bigl\lvert \sum_{j=1}^n v_j \frac{\partial f}{\partial z_j}(z) \Bigr\rvert^2 : f \in A^2(\Omega), \ f(z) = 0, \ \lVert f \rVert \le 1 \Bigr\} , $$ {#eq:berg-metric-max}
ve bu, $v \ne 0$ için pozitiftir.
2. $F \colon \Omega \to \Omega'$ biholomorf ise bütün $z \in \Omega$ ve $v \in \mathbb{C}^n$ için $\lvert F'(z) v \rvert_{F(z)} = \lvert v \rvert_z$'dir.
3. $G_\Omega = \det(g_{j\bar k}) / k_\Omega$ fonksiyonu, böyle $F$'ler için $G_\Omega = G_{\Omega'} \circ F$'yi sağlar.
:::

::: proof
*Madde 1.* $\partial_v f = \sum_j v_j \partial f / \partial z_j$ yazalım. @prop:hsev-estimates ve @eq:berg-compact gereğince $f \mapsto \partial_v f(z)$ fonksiyoneli $A^2(\Omega)$ üzerinde sınırlıdır. Demek ki şunu sağlayan bir $D_v \in A^2(\Omega)$ vardır:
$$ \partial_v f(z) = (D_v, f) \qquad \text{şu fonksiyonların hepsi için: } f \in A^2(\Omega) . $$ {#eq:berg-derivative}
$f = K_w$ alıp karmaşık eşleniğe geçersek $D_v(w) = (K_w, D_v) = \overline{\partial_v K_w(z)}$ elde ederiz. $\overline{K_\Omega(z, w)} = K_\Omega(w, z)$ olduğundan bu şudur:
$$ D_v(w) = \sum_k \bar v_k \frac{\partial K_\Omega(w, z)}{\partial \bar z_k} . $$ {#eq:berg-dv}
Çekirdek birinci değişkene göre holomorf, ikinciye göre antiholomorftur. Demek ki @eq:berg-dv eşitliğinin $w = z$'deki hâli ve $w$'ye göre türevi şunu verir:
$$ (K_z, D_v) = \sum_k \bar v_k \frac{\partial k_\Omega}{\partial \bar z_k}(z) , \qquad \lVert D_v \rVert^2 = \partial_v D_v(z) = \sum_{j,k} v_j \bar v_k \frac{\partial^2 k_\Omega}{\partial z_j \partial \bar z_k}(z) . $$
Bir logaritmanın Levi formu $\sum v_j \bar v_k \bigl( \frac{\partial_j \bar\partial_k k_\Omega}{k_\Omega} - \frac{\partial_j k_\Omega \, \bar\partial_k k_\Omega}{k_\Omega^2} \bigr)$'dir. $k_\Omega(z) = \lVert K_z \rVert^2$ ile şunu elde ederiz:
$$ \lvert v \rvert_z^2 = \frac{1}{\lVert K_z \rVert^2} \Bigl( \lVert D_v \rVert^2 - \frac{\lvert (K_z, D_v) \rvert^2}{\lVert K_z \rVert^2} \Bigr) = \frac{\lVert D_v^\perp \rVert^2}{\lVert K_z \rVert^2} , $$ {#eq:berg-perp}
burada $D_v^\perp$, $D_v$'nin $K_z$'ye ortogonal parçasıdır. $f(z) = 0$ koşulu, $f$'nin $K_z$'ye ortogonal olduğunu söyler. Böyle $f$'ler için $\partial_v f(z) = (D_v^\perp, f)$'dir ve $\lVert f \rVert \le 1$ için en büyük mutlak değer $\lVert D_v^\perp \rVert$'dir.

$v \ne 0$ için $f(\zeta) = \sum_j \bar v_j (\zeta_j - z_j)$ polinomu $A^2(\Omega)$'dadır. Onun için $f(z) = 0$ ve $\partial_v f(z) = \lvert v \rvert^2 > 0$'dır. Demek ki maksimum pozitiftir.

*Madde 2.* Yerel olarak, $h$ holomorf olmak üzere $\log \lvert \det F' \rvert^2 = 2 \operatorname{Re} h$'dir, dolayısıyla Levi formu 0'dır. @eq:plsh-levi-map formülünü @eq:berg-log eşitliğine uygulayın.

*Madde 3.* Matrislerle 2. madde $g_\Omega = {}^t F' \, (g_{\Omega'} \circ F) \, \overline{F'}$ der. Demek ki $\det g_\Omega = \lvert \det F' \rvert^2 \det g_{\Omega'} \circ F$'dir. $k_\Omega$ fonksiyonunda da aynı çarpan vardır.
:::

::: example ex:berg-metric-ball (Yuvar ve polidisk)
$B_n$ üzerinde $\log k = \text{sabit} - (n+1) \log(1 - \lvert z \rvert^2)$'dir ve @eq:plsh-ball şunu verir:
$$ \lvert v \rvert_z^2 = (n+1) \Bigl( \frac{\lvert v \rvert^2}{1 - \lvert z \rvert^2} + \frac{\lvert \langle v, z \rangle \rvert^2}{(1 - \lvert z \rvert^2)^2} \Bigr) . $$ {#eq:berg-metric-ball}
Bu metriği taşıyan yuvara, sabit bir çarpan farkıyla, karmaşık hiperbolik uzay denir. $\Delta^n$ üzerinde $\lvert v \rvert_z^2 = \sum_j \frac{2 \lvert v_j \rvert^2}{(1 - \lvert z_j \rvert^2)^2}$ elde ederiz.

$z \ne 0$ için @eq:berg-metric-ball içindeki matrisin bir özdeğeri, $z$ yönündeki $v$ için, $(n+1) (1 - \lvert z \rvert^2)^{-2}$'dir ve öteki $n - 1$ özdeğer $(n+1) (1 - \lvert z \rvert^2)^{-1}$'dir. Demek ki determinant, $z = 0$ için de, $(n+1)^n (1 - \lvert z \rvert^2)^{-n-1}$'dir. Bunda $1 - \lvert z \rvert^2$'nin kuvveti $k$'dekiyle aynıdır ve $G_{B_n}$ bir sabittir. Aynı biçimde $G_{\Delta^n}$ de bir sabittir:
$$ G_{B_n} = \frac{(n+1)^n \, \pi^n}{n!} , \qquad G_{\Delta^n} = 2^n \pi^n . $$ {#eq:berg-invariant}
$n = 2$ için bunlar $\frac92 \pi^2 = 44.4$ ve $4 \pi^2 = 39.5$'tir.
:::

Bu, @thm:hsev-poincare teoreminin ikinci bir ispatını verir: $n \ge 2$ için yuvar ve polidisk biholomorf değildir. 3. madde gereğince iki sayının farklı olması yeterlidir. $1, \ldots, n$ sayılarının ortalaması $\frac{n+1}{2}$'dir. Hepsi birbirine eşit değildir, dolayısıyla geometrik ortalamaları daha küçüktür: $n! < \bigl( \frac{n+1}{2} \bigr)^n$. Buradan $G_{B_n} > G_{\Delta^n}$ çıkar.

@fig:berg-metric diskin metriğini gösteriyor: $\lvert v \rvert_z = \sqrt2 \, \lvert v \rvert / (1 - \lvert z \rvert^2)$.

::: figure fig:berg-metric {fig=n15-berg-metric width=0.55}
Diskin Bergman metriğinde aynı $\frac{\log 2}{\sqrt 2} = 0.490$ yarıçaplı çemberler, merkezleriyle birlikte. $0$ çevresindeki çemberin Öklid yarıçapı $\frac13$'tür.
:::

## Uzaklık ve tamlık

$\Omega$ sınırlı bir bölge olsun. Parçalı $C^1$ bir $\gamma \colon [0, 1] \to \Omega$ eğrisinin uzunluğu $\int_0^1 \lvert \gamma'(t) \rvert_{\gamma(t)} \, dt$'dir. $d_\Omega(z, w)$ uzaklığı, $z$'den $w$'ye giden bütün böyle eğrilerin uzunluklarının infimumudur. Kompakt bir $Q \subset \Omega$ kümesi üzerinde, $\lvert v \rvert = 1$ için $\lvert v \rvert_z$ fonksiyonunun pozitif bir minimumu ve sonlu bir maksimumu vardır. Demek ki şunu sağlayan $c, C > 0$ sayıları vardır:
$$ c \, \lvert v \rvert \le \lvert v \rvert_z \le C \, \lvert v \rvert \qquad \text{şunlar için: } z \in Q , \ v \in \mathbb{C}^n . $$ {#eq:berg-comparable}
$a$ çevresindeki $r$ yarıçaplı kapalı $Q$ Öklid yuvarı $\Omega$'nın içinde olsun. $a$'dan $z$'ye giden bir eğri ya $Q$'da kalır ya da $Q$'da Öklid uzunluğu $r$ olan bir parçası vardır. Demek ki $d_\Omega(a, z) \ge c \min(\lvert z - a \rvert, r)$ ve $z \in Q$ için $d_\Omega(a, z) \le C \lvert z - a \rvert$'dir. O hâlde $d_\Omega$ bir uzaklıktır ve $\Omega$'da yakınsak dizileri Öklid uzaklığınınkilerle aynıdır. $d_\Omega$ için her Cauchy dizisi $\Omega$'nın bir noktasına yakınsıyorsa metriğe tam diyoruz.

::: lemma lem:berg-line (Birim vektörlere dönüşüm) {lean="none: not in Mathlib"}
$\Omega$ sınırlı bir bölge ve $e_z = K_z / \lVert K_z \rVert$ olsun. $z, w \in \Omega$ için $\lvert c \rvert = 1$ ve $\lVert e_z - c \, e_w \rVert \le d_\Omega(z, w)$ olan bir $c$ sayısı vardır.
:::

::: proof
$\gamma$, $\Omega$'da $z$'den $w$'ye giden bir $C^1$ eğrisi ve $y(t) = K_{\gamma(t)}$ olsun. $D_{v}$, $\gamma(t)$ noktasında @eq:berg-derivative içindeki vektör olsun. $\lVert f \rVert \le 1$ olan $f \in A^2(\Omega)$ için şu geçerlidir:
$$ (y(t), f) = f(\gamma(t)) , \qquad (D_{\gamma'(t)}, f) = \sum_j \gamma_j'(t) \frac{\partial f}{\partial z_j}(\gamma(t)) = \frac{d}{dt} f(\gamma(t)) . $$
@prop:hsev-estimates ve @eq:berg-compact gereğince bütün bu $f$'lerin birinci ve ikinci türevlerinin eğri yakınında ortak bir üst sınırı vardır. Demek ki $\frac{d}{dt} f(\gamma(t))$, $t$'ye göre süreklidir, hem de $f$'ye göre düzgün olarak. O hâlde $y$, $A^2(\Omega)$'da $y'(t) = D_{\gamma'(t)}$ olan bir $C^1$ eğrisidir.

$e(t) = y(t) / \lVert y(t) \rVert$ olsun. $\lVert e \rVert^2 = 1$'in türevi, gerçek ve sürekli bir $\kappa$ fonksiyonuyla $(e, e') = i \kappa(t)$ verir. $x(t) = \exp\bigl( -i \int_0^t \kappa \bigr) e(t)$ alın. O zaman $x'$, mutlak değeri 1 olan bir çarpan farkıyla, $e' - i \kappa e$ vektörüdür. Bu, $e'$'nün $e$'ye ortogonal parçasıdır, dolayısıyla $D_{\gamma'}^\perp / \lVert y \rVert$'dir. @eq:berg-perp gereğince $\lVert x'(t) \rVert = \lvert \gamma'(t) \rvert_{\gamma(t)}$'dir. Demek ki $\lVert x(1) - x(0) \rVert$ en çok $\gamma$'nın uzunluğudur. Parçalı $C^1$ bir eğri için $x$'in parçalarını, her birini mutlak değeri 1 olan sabit bir çarpanla çarparak, birleştirin. Burada $x(0) = e_z$'dir ve $\lvert c' \rvert = 1$ olmak üzere $x(1) = c' e_w$'dir. Demek ki $e_z$'nin $\{ c \, e_w : \lvert c \rvert = 1 \}$ kompakt kümesine uzaklığı en çok her eğrinin uzunluğudur, dolayısıyla en çok $d_\Omega(z, w)$'dir. Bir $c$ bu uzaklığa ulaşır.
:::

::: proposition prop:berg-complete (Tamlık için bir ölçüt) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$, her $f \in A^2(\Omega)$ için şunu sağlayan sınırlı bir bölge olsun:
$$ \frac{\lvert f(z) \rvert^2}{K_\Omega(z, z)} \to 0 \qquad \text{şunun için: } z \to \partial\Omega . $$ {#eq:berg-criterion}
O zaman $\Omega$'nın Bergman metriği tamdır. $z \to \partial\Omega$ iken $K_\Omega(z, z) \to \infty$ ise ve $A^2(\Omega)$'daki sınırlı fonksiyonlar $A^2(\Omega)$'da yoğunsa koşul sağlanır.
:::

::: proof
$(z_\nu)$, $d_\Omega$ için $\Omega$'da yakınsamayan bir Cauchy dizisi olsun. Yakınsak bir alt dizisi olan bir Cauchy dizisi yakınsar, dolayısıyla hiçbir alt dizi $\Omega$'da yakınsamaz. $\overline\Omega$ kompakt olduğundan $z_\nu \to \partial\Omega$'dır. $d_\Omega(z_\nu, z_{\nu+1}) \le 2^{-\nu}$ olan bir alt diziye geçiyoruz. @lem:berg-line gereğince, mutlak değeri 1 olan $c_\nu$ sayılarını birbiri ardınca, $x_\nu = c_\nu e_{z_\nu}$ için $\lVert x_\nu - x_{\nu+1} \rVert \le 2^{-\nu}$ olacak biçimde seçebiliriz. Demek ki $(x_\nu)$, $A^2(\Omega)$'da bir $e$ birim vektörüne yakınsar. Her $f \in A^2(\Omega)$ için şu geçerlidir:
$$ \frac{\lvert f(z_\nu) \rvert^2}{K_\Omega(z_\nu, z_\nu)} = \lvert (e_{z_\nu}, f) \rvert^2 = \lvert (x_\nu, f) \rvert^2 \to \lvert (e, f) \rvert^2 . $$
Varsayım gereğince limit her $f$ için 0'dır. Ama $f = e$ için 1'dir.

Son cümle için $f \in A^2(\Omega)$ ve $\varepsilon > 0$ olsun. $\lVert f - h \rVert \le \varepsilon$ olan sınırlı bir $h \in A^2(\Omega)$ seçin. O zaman $\lvert f(z) \rvert \le \varepsilon \sqrt{K_\Omega(z, z)} + \sup \lvert h \rvert$'dir. $\sqrt{K_\Omega(z, z)}$'ye bölün ve $z \to \partial\Omega$ alın.
:::

Kısım 11.3'ün yuvarı, polidiski, $E$ elipsoidi ve $A$ dairesel halkası üzerinde çekirdek sınırda sonsuza gider. $A$ için bu, @eq:berg-annulus içinde görülür. $t = \lvert z \rvert^2$ ile bütün terimler pozitiftir ve iki seriden biri $t = 1$'de, öteki $t = r^2$'de ıraksar. $A^2(\Omega)$'daki tek terimlilerin sonlu toplamları sınırlıdır ve yoğundur. Demek ki bu dört bölgenin metrikleri tamdır.

Merkezi çıkarılmış diskin çekirdeği $\Delta$'nınkidir, dolayısıyla metriği de $\Delta$'nınkidir. $\nu \ge 2$ olan $\frac1\nu$ noktaları bu bölgede limiti olmayan bir Cauchy dizisidir ve metrik tam değildir. Burada $0$ sınır noktasında $K(z, z) \to \frac1\pi$'dir.

::: check chk:berg-metric
1. $\Delta$'nın Bergman metriğinde $0$'dan $\frac12$'ye olan uzaklığı hesaplayın. Doğru parçasının en kısa eğri olduğunu kullanabilirsiniz.
2. $B_2$ üzerinde $(\frac12, 0)$ noktasında, $v = (1, 0)$ için ve $v = (0, 1)$ için $\lvert v \rvert_z^2$'yi hesaplayın.
3. Merkezi çıkarılmış disk için @eq:berg-criterion koşulunun sağlanmadığını hangi $f$ fonksiyonu gösterir?
:::
