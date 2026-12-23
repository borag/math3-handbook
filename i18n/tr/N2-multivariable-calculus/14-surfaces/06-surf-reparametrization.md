---
title: Parametrizasyondan bağımsızlık
source: content/N2-multivariable-calculus/14-surfaces/06-surf-reparametrization.md
source_hash: "42f9c663"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin birçok parametrizasyonu vardır. Birim kürenin üst yarısı, @ex:surf-sphere örneğindeki küresel yamanın bir parçasıdır ve aynı zamanda birim disk üzerinde $\sqrt{1 - x^2 - y^2}$ fonksiyonunun grafiğidir. Alanı, yüzey integralini ve akıyı bir yama ile tanımladık. Bu yüzden bulunan sayıların yamaya değil yüzeye ait olduğunu göstermeliyiz. Eğriler için bunu @thm:line-integral-reparametrization ile göstermiştik. Yüzeyler için araç, Bölüm 11'deki değişken değiştirme teoremidir.

## Parametreleri değiştirmek

$\mathbf{r}$, $D$ üzerinde bir regüler yüzey yaması olsun ve $D \subseteq U$ olan bir açık küme $U$ üzerinde tanımlı olsun. $\tilde{U}$ bir açık küme olsun ve $\boldsymbol{\phi} \colon \tilde{U} \to U$ bir difeomorfizma (@def:diffeomorphism) olsun, yani tersi de $C^1$ sınıfından olan, $C^1$ sınıfından bir birebir örten dönüşüm. $\boldsymbol{\phi}(s, t) = (u(s, t), v(s, t))$ yazarız. $\tilde{D} \subseteq \tilde{U}$, $\boldsymbol{\phi}(\tilde{D}) = D$ olan bir bölge olsun. O zaman
$$ \tilde{\mathbf{r}} = \mathbf{r} \circ \boldsymbol{\phi} , \qquad \tilde{\mathbf{r}}(s, t) = \mathbf{r}\big( u(s, t), \ v(s, t) \big) , $$
$\tilde{D}$ üzerinde, aynı $S$ görüntüsüne sahip bir parametrize yüzeydir. Ona $\mathbf{r}$'nin bir [yeniden parametrizasyon]{.idx}u deriz.

::: lemma lem:surf-normal-reparametrization (Parametre değişiminde normal)
Bu durumda,
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \det D\boldsymbol{\phi}(s, t) \; \big( \mathbf{r}_u \times \mathbf{r}_v \big)\big( \boldsymbol{\phi}(s, t) \big) . $$ {#eq:surf-normal-reparametrization}
:::

::: proof
Zincir kuralıyla (@thm:chain-rule-rn), $\mathbf{r}_u$ ve $\mathbf{r}_v$ değerleri $\boldsymbol{\phi}(s, t)$ noktasında alınarak,
$$ \tilde{\mathbf{r}}_s = u_s \, \mathbf{r}_u + v_s \, \mathbf{r}_v , \qquad \tilde{\mathbf{r}}_t = u_t \, \mathbf{r}_u + v_t \, \mathbf{r}_v . $$
Vektörel çarpım her çarpanda doğrusaldır (@prop:cross-rules), bu yüzden
$$ \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = u_s u_t \, \mathbf{r}_u \times \mathbf{r}_u + u_s v_t \, \mathbf{r}_u \times \mathbf{r}_v + v_s u_t \, \mathbf{r}_v \times \mathbf{r}_u + v_s v_t \, \mathbf{r}_v \times \mathbf{r}_v . $$
İlk ve son terim $\mathbf{0}$'dır ve $\mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$ olur. Geriye $(u_s v_t - v_s u_t) \, \mathbf{r}_u \times \mathbf{r}_v$ kalır ve $u_s v_t - v_s u_t$, $\boldsymbol{\phi}$'nin Jacobi matrisinin determinantıdır.
:::

::: lean lem:surf-normal-reparametrization
:::

Bir difeomorfizma için her noktada $\det D\boldsymbol{\phi} \ne 0$ olur, çünkü zincir kuralına göre $D\boldsymbol{\phi}$'nin tersi $D(\boldsymbol{\phi}^{-1})$'dir. Böylece lemma, $\tilde{\mathbf{r}}$'nin yine bir regüler yüzey yaması olduğunu ve iki yamanın normallerinin aynı doğru üzerinde durduğunu gösterir. $\det D\boldsymbol{\phi} > 0$ olan yerlerde aynı yöndedirler, $\det D\boldsymbol{\phi} < 0$ olan yerlerde zıt yöndedirler.

## Alan ve yüzey integralleri

::: theorem thm:surface-area-reparametrization (Alan parametrizasyona bağlı değildir)
Lemmadaki durumda, $f$, $S$ üzerinde sürekli bir fonksiyon olsun. O zaman
$$ \iint_{\tilde{D}} f\big( \tilde{\mathbf{r}}(s, t) \big) \, \lVert \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \rVert \, dA = \iint_D f\big( \mathbf{r}(u, v) \big) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$
Özellikle $f = 1$ için iki yama aynı alanı verir.
:::

::: proof
$g(u, v) = f(\mathbf{r}(u, v)) \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$ olsun; bu, $D$ üzerinde sürekli bir fonksiyondur. @eq:surf-normal-reparametrization gereğince soldaki integrand şudur:
$$ f\big( \mathbf{r}(\boldsymbol{\phi}(s, t)) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \big( \boldsymbol{\phi}(s, t) \big) = g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| . $$
Değişken değiştirme teoremine (@thm:change-of-variables) göre bunun $\tilde{D}$ üzerindeki integrali, $g$'nin $\boldsymbol{\phi}(\tilde{D}) = D$ üzerindeki integralidir.
:::

::: lean thm:surface-area-reparametrization
:::

Alan elemanı $d\tilde{S} = dS$ biçiminde dönüşür: lemmadaki $|\det D\boldsymbol{\phi}|$ çarpanı, $\boldsymbol{\phi}$'nin parametre tanım kümesinin alanını büyüttüğü çarpanın aynısıdır ve değişken değiştirme teoremi onu ortadan kaldırır.

## Akı

Akıda determinantın işareti korunur, çünkü integrand uzunluğu değil, $\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t$ vektörünün kendisini içerir.

::: theorem thm:flux-reparametrization (Akı parametrizasyona bağlı değildir)
Lemmadaki durumda, $\mathbf{F}$, $S$'yi içeren bir açık küme üzerinde sürekli bir vektör alanı olsun. $\tilde{D}$ yol bağlantılı olsun. O zaman $\det D\boldsymbol{\phi}$, $\tilde{D}$'nin bütün noktalarında aynı işaretlidir ve şu eşitlik geçerlidir:
$$ \iint_{\tilde{D}} \mathbf{F}(\tilde{\mathbf{r}}) \cdot \big( \tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t \big) \, dA = \pm \iint_D \mathbf{F}(\mathbf{r}) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA , $$
burada $\det D\boldsymbol{\phi} > 0$ ise işaret $+$, $\det D\boldsymbol{\phi} < 0$ ise işaret $-$'dir.
:::

::: proof
$\det D\boldsymbol{\phi}$ fonksiyonu sürekli ve yol bağlantılı $\tilde{D}$ kümesi üzerinde hiçbir yerde 0 değildir. Bu yüzden ara değer teoremine (@prop:path-connected-ivt) göre tek bir işareti vardır. Bu işaret $\varepsilon = \pm 1$ olsun, yani $\det D\boldsymbol{\phi} = \varepsilon \, |\det D\boldsymbol{\phi}|$. $g(u, v) = \mathbf{F}(\mathbf{r}(u, v)) \cdot (\mathbf{r}_u \times \mathbf{r}_v)$ olsun. Lemma gereğince soldaki integrand şudur:
$$ \det D\boldsymbol{\phi}(s, t) \; g\big( \boldsymbol{\phi}(s, t) \big) = \varepsilon \, g\big( \boldsymbol{\phi}(s, t) \big) \, \big| \det D\boldsymbol{\phi}(s, t) \big| , $$
ve değişken değiştirme teoremi bunun integralini $\varepsilon \iint_D g \, dA$ yapar.
:::

::: lean thm:flux-reparametrization
:::

Demek ki akı yalnızca yüzeye ve onun yönlendirmesine bağlıdır. Aynı yönlendirmeyi indükleyen, yani $\det D\boldsymbol{\phi} > 0$ olan iki yama aynı akıyı verir. Zıt yönlendirmeli iki yama zıt işaretli akılar verir.

::: example ex:surf-swap-parameters (Parametreleri değiştirmek)
$\tilde{\mathbf{r}}(s, t) = \mathbf{r}(t, s)$ olsun; böylece $\boldsymbol{\phi}(s, t) = (t, s)$ ve $\det D\boldsymbol{\phi} = -1$ olur. O zaman $\tilde{\mathbf{r}}_s \times \tilde{\mathbf{r}}_t = \mathbf{r}_v \times \mathbf{r}_u = -\mathbf{r}_u \times \mathbf{r}_v$ olur. Parametrelerin sırası yönlendirmeyi belirler. Küre, $(\varphi, \theta)$ yerine $(\theta, \varphi)$ parametreleriyle alınınca normali içe doğru olur ve @ex:surf-radial-flux örneğinde $-4\pi a^3$ akısını verir.
:::

## Kötü noktaları olan iki yama

Teoremler açık bir küme üzerinde bir difeomorfizma ister ve yarım kürenin iki yaması bu biçimde ilişkili değildir. Küresel yamadan grafiğe giden $(\varphi, \theta) \mapsto (\sin\varphi \cos\theta, \sin\varphi \sin\theta)$ parametre değişimi, yarıçapı $\sin\varphi$ olan kutupsal koordinatlardır. $\varphi = 0$ kenarında birebir değildir ve determinantı $\sin\varphi \cos\varphi$, $\varphi = 0$ ve $\varphi = \pi/2$ kenarlarında 0'dır. Bölüm 11'deki değişken değiştirme teoremi, içeriği sıfır olan bir küme üzerinde böyle kötü noktalara izin verir ve yukarıdaki iki teorem de aynı ispatla izin verir. Burada grafik yamasının ikinci bir sorunu da vardır.

::: example ex:surf-hemisphere-graph (Grafik olarak yarım küre)
$a$ yarıçaplı kürenin üst yarısı, $a$ yarıçaplı disk üzerinde $f(x, y) = \sqrt{a^2 - x^2 - y^2}$ fonksiyonunun grafiğidir. O zaman $f_x = -x/f$ ve $f_y = -y/f$ olur, dolayısıyla
$$ \sqrt{1 + f_x^2 + f_y^2} = \sqrt{\frac{f^2 + x^2 + y^2}{f^2}} = \frac{a}{\sqrt{a^2 - x^2 - y^2}} . $$
Bu fonksiyon, $f$'nin türevinin olmadığı $x^2 + y^2 = a^2$ çemberinin yakınında sınırlı değildir. Bu yüzden grafik, kapalı disk üzerinde bir yama değildir. $b < a$ yarıçaplı daha küçük disk üzerinde kutupsal koordinatlar şunu verir:
$$ \int_0^{2\pi} \int_0^b \frac{a \, r}{\sqrt{a^2 - r^2}} \, dr \, d\theta = 2\pi a \big( a - \sqrt{a^2 - b^2} \big) . $$
$b \to a$ iken bu, @prop:sphere-area gereğince yarım kürenin alanı olan $2\pi a^2$'ye yakınsar. Grafik doğru alanı bir limit olarak, yani has olmayan bir integral olarak verir.
:::

## Bir yüzeyin teğet düzlemi

Şimdi @sec:surf-normal kısmındaki bir akıl yürütmeyi tamamlayabiliriz. $\mathbf{p}$, bir $S$ yüzeyinin pürüzsüz bir noktası olsun. $\mathbf{r}$ ve $\tilde{\mathbf{r}}$, her biri tanım kümesinde birebir olan ve $S$'nin $\mathbf{p}$'ye yakın bütün noktalarını örten iki regüler yama olsun. $\mathbf{p}$'nin yakınında $\boldsymbol{\phi} = \mathbf{r}^{-1} \circ \tilde{\mathbf{r}}$ dönüşümü, bir yamanın parametrelerini ötekinin parametrelerine çevirir. Bölüm 8'deki ters fonksiyon teoremi (@thm:inverse-function), $\boldsymbol{\phi}$'nin $\mathbf{p}$'nin parametreleri çevresindeki açık kümeler arasında bir difeomorfizma olduğunu gösterir. Ayrıntıları vermiyoruz. O zaman @lem:surf-normal-reparametrization, $\mathbf{p}$ noktasındaki iki normalin birbirinin katı olduğunu gösterir. Böylece iki yama $\mathbf{p}$ noktasında aynı teğet düzlemi ve aynı $\pm \mathbf{n}$ birim normal çiftini verir.

::: check chk:surf-reparametrization
1. $\mathbf{r}$, birim disk üzerinde $(x, y, x^2 + y^2)$ grafik yaması olsun ve $[0, 1] \times [0, 2\pi]$ üzerinde $\tilde{\mathbf{r}}(r, \theta) = \mathbf{r}(r\cos\theta, r\sin\theta)$ olsun. $\tilde{\mathbf{r}}_r \times \tilde{\mathbf{r}}_\theta$ vektörünü hesaplayın ve @lem:surf-normal-reparametrization lemmasını $\det D\boldsymbol{\phi} = r$ ile kontrol edin.
2. $\tilde{\mathbf{r}}$, paraboloidin yukarı mı aşağı mı yönlendirmesini indükler?
:::
