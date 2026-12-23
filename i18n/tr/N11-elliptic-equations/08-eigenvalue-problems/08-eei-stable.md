---
title: "Kararlı çözümler ve De Giorgi'nin sanısı"
source: content/N11-elliptic-equations/08-eigenvalue-problems/08-eei-stable.md
source_hash: "83aec7e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Enerjinin ikinci türevi

İki metal ya da bir alaşımın iki fazı ince bir tabakada buluşur. Bir model, değerleri fazların birinde $1$'e, ötekinde $-1$'e yakın olan bir $u$ fonksiyonunu ve şu enerjiyi kullanır:
$$ E(u) = \int \Big( \frac12 |\nabla u|^2 + \frac14 (1 - u^2)^2 \Big) \, dx . $$ {#eq:eei-allen-cahn-energy}
Birinci terim dik tabakaları, ikincisi fazlar arasındaki değerleri sevmez. Bir kritik nokta **Allen-Cahn denklemi**ni (Allen-Cahn equation) sağlar [@allencahn1979]:
$$ -\Delta u = u - u^3 . $$ {#eq:eei-allen-cahn}
Doğada, küçük bir bozulmanın yok etmediği kritik noktaları görürüz. Bu yüzden ikinci türeve bakarız.

$f$, $\mathbb{R}$ üzerinde $C^1$ sınıfından ve $U \subset \mathbb{R}^n$, sınırlı olsun olmasın, açık olsun. $-\Delta u = f(u)$'nun bir çözümü ve kompakt destekli bir $\xi$ bozulması için $u + s\xi$'nin enerjisinin $s = 0$'daki ikinci türevi $\int ( |\nabla \xi|^2 - f'(u) \xi^2 )$'dir.

::: definition def:eei-stable (Kararlı çözümler)
$U$'da $-\Delta u = f(u)$'nun $C^2$ sınıfından bir $u$ çözümü, şu sağlanıyorsa bir **kararlı çözüm**dür (stable solution):
$$ \int_U |\nabla \xi|^2 \, dx \ge \int_U f'(u) \, \xi^2 \, dx \qquad \text{şunların hepsi için: } \xi \in C_c^\infty(U) . $$ {#eq:eei-stable}
:::

$U$ sınırlıysa ve $f'(u)$ sınırlıysa @eq:eei-stable, @eq:eei-minmax gereğince, $U$'da $-\Delta - f'(u)$'nun birinci özdeğerinin $\ge 0$ olduğunu söyler. Birinci özdeğer pozitif fonksiyonlar üzerine bir ifadedir ve kullandığımız test budur.

::: proposition prop:eei-positive-stable (Pozitif bir fonksiyon kararlılığı ispatlar)
$u$, $U$ üzerinde $-\Delta u = f(u)$ ile $C^2$ sınıfından olsun. $U$ üzerinde $C^2$ sınıfından, $-\Delta v \ge f'(u) v$ olan bir $v > 0$ fonksiyonu varsa $u$ kararlıdır.
:::

::: proof
$\xi \in C_c^\infty(U)$ olsun. Eşitsizliği $\xi^2 / v \ge 0$ ile çarpın ve kısmi integrasyon uygulayın:
$$ \int_U f'(u) \, \xi^2 \, dx \le \int_U \nabla v \cdot \nabla \frac{\xi^2}{v} \, dx = \int_U \Big( 2 \xi \nabla \xi \cdot \frac{\nabla v}{v} - \xi^2 \frac{|\nabla v|^2}{v^2} \Big) \, dx \le \int_U |\nabla \xi|^2 \, dx , $$
çünkü $a = \nabla \xi$ ve $b = \xi \nabla v / v$ ile $2 a \cdot b - |b|^2 \le |a|^2$'dir.
:::

$f$, $C^\infty$ sınıfından olsun ve $u$, $\mathbb{R}^n$'de bir yönde artan bir çözüm olsun: $\partial_n u > 0$. @prop:esc-semilinear gereğince $u$, $C^\infty$ sınıfındandır, dolayısıyla denklemin türevini alabiliriz: $v = \partial_n u$, $-\Delta v = f'(u) v$'yi sağlar. Demek ki $u$ kararlıdır.

::: example ex:eei-log (Kararlılık boyuta bağlıdır)
$n \ge 3$ için $v = |x|^{-(n-2)/2}$ fonksiyonu $\mathbb{R}^n \setminus \{0\}$'da $-\Delta v = \frac{(n-2)^2}{4} \, |x|^{-2} v$'yi sağlar. İspattaki hesap şunu verir:
$$ \int |\nabla \xi|^2 \, dx \ge \frac{(n-2)^2}{4} \int \frac{\xi^2}{|x|^2} \, dx \qquad \text{şunların hepsi için: } \xi \in C_c^\infty(\mathbb{R}^n \setminus \{0\}) . $$ {#eq:eei-hardy}
Bu, Hardy eşitsizliğidir. Sabit en iyisidir: $\xi = |x|^{-(n-2)/2} \, \psi(\log |x|)$ için iki integralin oranı $\frac{(n-2)^2}{4} + \int \psi'^2 / \int \psi^2$'dir ve son kesir istediğimiz ölçüde küçüktür.

Şimdi $u = -2 \log |x|$ olsun. $f(s) = 2(n-2) e^s$ ile $-\Delta u = \frac{2(n-2)}{|x|^2} = f(u)$'yu sağlar ve $f'(u) = f(u)$'dur. Demek ki $u$, ancak ve ancak $2(n-2) \le \frac{(n-2)^2}{4}$ ise, yani $n \ge 10$ ise kararlıdır. Bu sınırsız çözüm kararlıdır, ama yalnızca yüksek boyutlarda.
:::

Bu örnek, doğru olabilecek şey için bir sınırdır. $U$ sınırlı ve sınırı pürüzsüz olsun ve $f \ge 0$, $f(s)/s \to \infty$ ile artan ve dışbükey olsun. Cabré, Figalli, Ros-Oton ve Serra 2020'de, $\bar U$ üzerinde $C^2$ sınıfından ve $\partial U$ üzerinde $u = 0$ olan kararlı çözümlerin, $n \le 9$ ise, yalnızca $U$ ve $f$'ye bağlı bir sınırı olduğunu ispatladılar [@cabre2020]. Bunu ispatlamıyoruz.

## Tek bir değişken yeter

::: example ex:eei-layer (Profil)
@eq:eei-allen-cahn denkleminin yalnızca $y$'ye bağlı olan ve $-1$'den $1$'e giden bir çözümünü arayın. $-g'' = g - g^3$'tür. $g'$ ile çarpın ve integral alın: $\frac12 g'^2 = \frac14 (1 - g^2)^2$; burada sabit $0$'dır, çünkü sonsuzda $g' \to 0$ ve $g^2 \to 1$'dir. Demek ki $g' = \frac{1}{\sqrt2} (1 - g^2)$ ve
$$ g(y) = \tanh \frac{y - y_0}{\sqrt2} . $$ {#eq:eei-profile}
Birim alan başına enerjisi $\int_{-\infty}^\infty g'^2 \, dy = \int_{-1}^1 \frac{1 - g^2}{\sqrt2} \, dg = \frac{2 \sqrt2}{3} = 0.9428$'dir. Bu sayı tabakanın yüzey gerilimidir.
:::

1978'de De Giorgi şunu sordu [@degiorgi1979]: $u$, @eq:eei-allen-cahn denkleminin $\mathbb{R}^n$'nin tümünde $\partial_n u > 0$ olan sınırlı bir çözümü olsun. En azından $n \le 8$ için, $u$'nun düzey kümeleri hiperdüzlem midir? O zaman $u$, bir yönde @eq:eei-profile profilidir. Bunu düzlemde ispatlıyoruz. Araç, hakkında hemen hemen hiçbir şey bilmediğimiz bir ağırlığı olan bir denklem için Liouville türünden bir teoremdir.

::: lemma lem:eei-liouville (Ağırlıklı bir Liouville teoremi)
$\mathbb{R}^n$ üzerinde $\varphi > 0$, $C^1$ sınıfından ve $\sigma$, $C^2$ sınıfından olsun ve $\operatorname{div}(\varphi^2 \nabla \sigma) = 0$ olsun. Şunu sağlayan bir $C$ sabiti olduğunu varsayın:
$$ \int_{B_R} \varphi^2 \sigma^2 \, dx \le C R^2 \qquad \text{şunların hepsi için: } R \ge 1 . $$ {#eq:eei-growth}
O zaman $\sigma$ sabittir.
:::

::: proof
$\eta$, $B_R$ üzerinde $\eta = 1$, $B_{2R}$'nin dışında $\eta = 0$ ve $|\nabla \eta| \le \frac1R$ olan bir Lipschitz fonksiyonu olsun. Denklemi $\eta^2 \sigma$ ile çarpın ve kısmi integrasyon uygulayın:
$$ I = \int \eta^2 \varphi^2 |\nabla \sigma|^2 \, dx = -2 \int \eta \, \varphi^2 \sigma \, \nabla \eta \cdot \nabla \sigma \, dx \le 2 \Big( \int_{B_{2R} \setminus B_R} \eta^2 \varphi^2 |\nabla \sigma|^2 \, dx \Big)^{1/2} \Big( \int \varphi^2 \sigma^2 |\nabla \eta|^2 \, dx \Big)^{1/2} . $$
@eq:eei-growth gereğince son çarpan en çok $2 \sqrt C$'dir. Öteki çarpan en çok $I^{1/2}$'dir, dolayısıyla bütün $R$'ler için $I \le 16 C$'dir. Bu yüzden $\int_{\mathbb{R}^n} \varphi^2 |\nabla \sigma|^2 \, dx$ sonludur. O zaman onun $B_{2R} \setminus B_R$ üzerindeki parçası $R \to \infty$ için $0$'a gider ve eşitsizlik $I \to 0$ verir. Demek ki $\nabla \sigma = 0$'dır.
:::

Düzlemde bu, bütün soruyu karara bağlar. Bir yönde artan bütün sınırlı çözümlerin profili @fig:eei-profile içindekidir.

::: theorem thm:eei-de-giorgi-plane (Düzlemde De Giorgi'nin sanısı)
$u$, $\mathbb{R}^2$'de $-\Delta u = u - u^3$'ün $C^2$ sınıfından, $\partial_y u > 0$ olan sınırlı bir çözümü olsun. O zaman $e_2 > 0$ olan bir $e$ birim vektörü ve şunu sağlayan bir $s_0$ sayısı vardır:
$$ u(z) = \tanh \frac{z \cdot e - s_0}{\sqrt2} \qquad \text{şunların hepsi için: } z \in \mathbb{R}^2 . $$
:::

::: proof
@prop:esc-semilinear gereğince $u$, $C^\infty$ sınıfındandır. $1$ yarıçaplı her yuvarda $R = 1$ ile @prop:emx-bernstein gereğince $u$'nun gradyanı düzlemde sınırlıdır.

*Tek bir yön.* $\varphi = u_y > 0$ ve $\sigma = u_x / u_y$ olsun. $u_x$ de $u_y$ de $-\Delta w = f'(u) w$ doğrusal denklemini sağlar. Demek ki
$$ \operatorname{div}(\varphi^2 \nabla \sigma) = \operatorname{div}(u_y \nabla u_x - u_x \nabla u_y) = u_y \Delta u_x - u_x \Delta u_y = 0 . $$
$\varphi \sigma = u_x$ sınırlı olduğundan $\int_{B_R} \varphi^2 \sigma^2 \le C R^2$'dir. $2$ boyutunu kullandığımız yer burasıdır. @lem:eei-liouville gereğince $\sigma$ bir $\kappa$ sabitidir. Demek ki $\nabla u = u_y \, (\kappa, 1)$'dir ve $u$, $e = (\kappa, 1) / \sqrt{1 + \kappa^2}$'ye dik doğrular üzerinde sabittir. Bu yüzden bir değişkenli, $g' > 0$ olan bir $g$ fonksiyonuyla $u(z) = g(z \cdot e)$'dir ve $-g'' = g - g^3$'tür.

*Profil.* $g$ sınırlı ve artandır, dolayısıyla $-\infty$ ve $\infty$'da $g_- < g_+$ limitleri vardır. $\frac12 g'^2 - \frac14 (1 - g^2)^2$ fonksiyonunun türevi $g' (g'' + g - g^3) = 0$'dır, dolayısıyla bir $h$ sabitidir. $g$ sınırlı olduğundan $g'(s_j) \to 0$ olan $s_j \to \infty$ noktaları vardır ve aynısı $-\infty$'da geçerlidir. Demek ki $h = -\frac14 (1 - g_\pm^2)^2$'dir. Ayrıca $g''$, $g_\pm^3 - g_\pm$'ye yakınsar ve bu limit $0$'dır, çünkü aksi hâlde $g'$ sınırsız olurdu. Demek ki $g_\pm \in \{ -1, 0, 1 \}$'dir. $0$ değeri $h = -\frac14$, $\pm 1$ değerleri $h = 0$ verir. Bu yüzden $g_- = -1$, $g_+ = 1$ ve $h = 0$'dır ve @ex:eei-layer $g$'yi verir.
:::

::: figure fig:eei-profile {fig=n11-eei-profile width=0.95}
(a) $\tanh(s / \sqrt2)$ profili, kesiksiz, ve integrali $0.9428$ olan enerji yoğunluğu, kesikli. (b) $u(x, y) = \tanh \frac{x + 2y}{\sqrt{10}}$'un $-0.9$, $-0.5$, $0$, $0.5$ ve $0.9$ değerleri için düzey eğrileri. Bunlar $e$ vektörüne dik, paralel doğrulardır.
:::

İspatın birinci yarısı $C^\infty$ sınıfından her $f$ için geçerlidir. $n = 3$ için @eq:eei-growth içindeki integral $R^3$ gibi büyüyebilir ve enerjinin yuvarlardaki daha iyi bir sınırı gerekir (@exr:eei-three-dimensions).

Bugünkü durum şöyledir. Ghoussoub ve Gui $n = 2$ durumunu 1998'de [@ghoussoubgui1998], Ambrosio ve Cabré $n = 3$ durumunu 2000'de [@ambrosiocabre2000] ispatladılar. $4 \le n \le 8$ için Savin onu 2009'da, $x_n \to \pm \infty$ için $u \to \pm 1$ ek koşulu altında ispatladı [@savin2009]. $n \ge 9$ için yanlıştır: del Pino, Kowalczyk ve Wei 2011'de bir karşı örnek kurdular [@delpino2011]. $8$ sayısı, $u$'nun düzey kümelerinin büyük ölçeklerde benzediği minimal yüzeylerden gelir.

::: check chk:eei-stable
1. @eq:eei-allen-cahn denkleminin $\mathbb{R}^n$'deki $u = 0$ sabit çözümü kararlı mıdır? $u = 1$ kararlı mıdır?
2. $(0, l)$ üzerinde $u = 0$'ı @eq:eei-allen-cahn denkleminin sıfır sınır değerleriyle bir çözümü olarak ele alın. Hangi $l$ için kararlıdır?
3. @eq:eei-profile profilinin kararlı olduğunu @prop:eei-positive-stable ile gösterin.
4. @thm:eei-de-giorgi-plane teoreminin ispatı $\partial_y u > 0$'ı nerede kullanır?
:::
