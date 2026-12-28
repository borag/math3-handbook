---
title: KKT teoremi
source: content/C4-optimization/03-optimality-kkt/04-kkt-theorem.md
source_hash: "cc818bd8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık olurlu küme @eq:kkt-problem içindeki gibi fonksiyonlarla verilmektedir ve @thm:kkt-variational koşulu bu fonksiyonların gradyanlarıyla yazılmalıdır. Bunun aracı Bölüm 1'deki Farkas lemmasıdır. Bu kısım boyunca $f$, $g_i$ ve $h_j$ fonksiyonları $\mathbb{R}^n$ üzerinde $C^1$ sınıfındandır ve $S$ olurlu kümedir.

## Aktif kısıtlar ve doğrusallaştırılmış koni

::: definition def:kkt-active (Aktif kısıtlar)
$x \in S$ olsun. $g_i(x) = 0$ ise $g_i(x) \le 0$ kısıtına $x$ noktasında bir **aktif kısıt** (active constraint) denir; $\mathcal{A}(x) = \{ i : g_i(x) = 0 \}$ kümesine de **aktif küme** denir. $x$ noktasındaki *doğrusallaştırılmış koni* şudur:
$$ \mathcal{F}(x) = \{ d : \langle \nabla g_i(x), d \rangle \le 0 \text{ şu değerler için: } i \in \mathcal{A}(x) , \ \langle \nabla h_j(x), d \rangle = 0 \text{ şu değerlerin her biri için: } j \} . $$
:::

::: lean def:kkt-active
:::

Aktif olmayan bir kısıtta $g_i(x) < 0$'dır ve süreklilik gereğince kısıt $x$ yakınında da sağlanır; dolayısıyla $S$'nin yerel biçimine hiçbir etkisi yoktur. Doğrusallaştırılmış koni her aktif kısıtın yerine onun teğet yarı uzayını koyar. Bu koni çokyüzlü bir konidir ve $T_S(x)$'ten farklı olarak yalnızca gradyanlardan hesaplanır. Açılış probleminin $(2, 1)$ köşesinde iki kısıt da aktiftir ve $\mathcal{F}(2, 1) = \{ d : 4d_1 + 2d_2 \le 0 , \ d_2 \le 0 \}$, yani @fig:kkt-tangent-cone içindeki resimdeki konidir.

::: proposition prop:kkt-tangent-linearized (Teğet doğrultular doğrusallaştırılmış doğrultulardır) {lean="none: the equality under LICQ needs the implicit function theorem in a form that Mathlib does not give directly"}
$x \in S$ olsun. O zaman $T_S(x) \subseteq \mathcal{F}(x)$'tir. $i \in \mathcal{A}(x)$ için $\nabla g_i(x)$ gradyanları ve her $j$ için $\nabla h_j(x)$ gradyanları doğrusal bağımsızsa $T_S(x) = \mathcal{F}(x)$'tir.
:::

::: proof
$d \in T_S(x)$ olsun; $x_k = x + t_k d_k \in S$ ve $d_k \to d$ olsun. $i \in \mathcal{A}(x)$ için şu sağlanır:
$$ 0 \ge g_i(x_k) = g_i(x) + t_k \langle \nabla g_i(x), d_k \rangle + o(t_k) = t_k \langle \nabla g_i(x), d_k \rangle + o(t_k) . $$
$t_k$'ya bölüp $k \to \infty$ alınca $\langle \nabla g_i(x), d \rangle \le 0$ bulunur. Aynı akıl yürütme $h_j(x_k) = 0$ ile $\langle \nabla h_j(x), d \rangle = 0$ verir. Demek ki $d \in \mathcal{F}(x)$'tir. İkinci iddia @exr:kkt-licq-proof alıştırmasıdır. Orada bir $d \in \mathcal{F}(x)$ verildiğinde @lem:lag-tangent-curves ile $S$ içinde hızları $d + \varepsilon u$ olan eğriler kurulur ve $\varepsilon \to 0$ alınır.
:::

İçerme kesin olabilir. $-y \le 0$ ve $y - x^3 \le 0$ kısıtlarını alın; böylece $S$, @fig:kkt-cusp içindeki resimdeki $0 \le y \le x^3$ bölgesidir. $(0, 0)$ noktasını alın. İki kısıt da aktiftir ve gradyanları $(0, -1)$ ve $(0, 1)$'dir. Dolayısıyla $\mathcal{F}(0, 0)$ bütün $x$ eksenidir. Ama $S$, $x \ge 0$ yarı düzleminde yer alır ve $T_S(0, 0)$ yalnızca $\{ (s, 0) : s \ge 0 \}$ ışınıdır. Doğrusallaştırma sivri noktayı kaybetmiştir.

::: figure fig:kkt-cusp {fig=c4-kkt-cusp width=0.7}
Orijinde sivri noktası olan $0 \le y \le x^3$ olurlu kümesi (renkli). İki aktif kısıtın $(0, -1)$ ve $(0, 1)$ gradyanları aşağı ve yukarı yönelir, dolayısıyla bütün bileşimleri $y$ ekseni üzerindedir. $f(x, y) = x$ amaç fonksiyonunun $-\nabla f = (-1, 0)$ vektörü sola yönelir, yani onların gerdiği doğrunun dışındadır.
:::

## Kısıt nitelemeleri

Bir **kısıt nitelemesi** (constraint qualification), kısıtlar üzerine bir noktada konan ve doğrusallaştırmayı çarpanların var olmasına yetecek kadar sadık kılan bir koşuldur. $f$'yi içermez. En çok kullanılan iki tanesi aşağıdadır.

::: definition def:kkt-licq (LICQ)
$i \in \mathcal{A}(x)$ için $\nabla g_i(x)$ gradyanları ve $j = 1, \dots, p$ için $\nabla h_j(x)$ gradyanları doğrusal bağımsızsa $x \in S$ noktasında **doğrusal bağımsızlık kısıt nitelemesi** (linear independence constraint qualification) ya da **LICQ** sağlanır.
:::

::: lean def:kkt-licq
:::

::: definition def:kkt-mfcq (MFCQ)
$\nabla h_j(x)$ gradyanları doğrusal bağımsızsa ve şu koşulları sağlayan bir $d$ varsa $x \in S$ noktasında **Mangasarian-Fromovitz kısıt nitelemesi** (Mangasarian-Fromovitz constraint qualification) ya da **MFCQ** sağlanır:
$$ \langle \nabla g_i(x), d \rangle < 0 \text{ şu değerler için: } i \in \mathcal{A}(x) , \qquad \langle \nabla h_j(x), d \rangle = 0 \text{ şu değerlerin her biri için: } j . $$
:::

::: lean def:kkt-mfcq
:::

MFCQ'nun $d$ yönü her aktif eşitsizliğin kesin olarak içine, denklemlerin ise boyunca yönelir. Yalnızca eşitsizlikler varken MFCQ, Gordan teoremi (@cor:cvxs-gordan) gereğince, aktif gradyanların $\lambda \ge 0$ ve $\lambda \ne 0$ olmak üzere $\sum \lambda_i \nabla g_i(x) = 0$ biçiminde hiçbir bileşiminin olmamasını ister. Sivri noktada $(0, -1) + (0, 1) = 0$'dır, dolayısıyla iki koşul da bozulur. Açılış probleminin $(2, 1)$ köşesinde $(4, 2)$ ve $(0, 1)$ gradyanları bağımsızdır, dolayısıyla LICQ sağlanır.

## Teorem

::: theorem thm:kkt-licq (Karush, Kuhn ve Tucker teoremi) {lean="none: Mathlib has Lagrange multipliers only for equality constraints, with no sign result for inequality constraints"}
$x^*$, @eq:kkt-problem probleminin LICQ'nun sağlandığı bir yerel minimum noktası olsun. O zaman şu koşulları sağlayan $\lambda \in \mathbb{R}^m$ ve $\nu \in \mathbb{R}^p$ vardır ve bunlar tektir:
$$ \begin{aligned} & \nabla f(x^*) + \textstyle\sum_{i=1}^m \lambda_i \nabla g_i(x^*) + \sum_{j=1}^p \nu_j \nabla h_j(x^*) = 0 , \\ & g_i(x^*) \le 0 , \quad h_j(x^*) = 0 , \quad \lambda_i \ge 0 , \quad \lambda_i \, g_i(x^*) = 0 \quad \text{şu değerlerin her biri için: } i, j . \end{aligned} $$ {#eq:kkt-conditions}
:::

::: proof
İspat dört adımdan oluşur.

1. *Hiçbir teğet doğrultu yokuş aşağı inmez.* @thm:kkt-variational teoreminin 1. maddesi gereğince her $d \in T_S(x^*)$ için $\langle \nabla f(x^*), d \rangle \ge 0$'dır.
2. *Teğet doğrultular doğrusallaştırılmış doğrultulardır.* LICQ ve @prop:kkt-tangent-linearized gereğince $T_S(x^*) = \mathcal{F}(x^*)$'tir. Dolayısıyla hiçbir $d$, $i \in \mathcal{A}(x^*)$ için $\langle \nabla g_i(x^*), d \rangle \le 0$, her $j$ için $\langle \nabla h_j(x^*), d \rangle = 0$ ve $\langle \nabla f(x^*), d \rangle < 0$ koşullarını birlikte sağlamaz.
3. *Farkas lemması.* $A$, sütunları $i \in \mathcal{A}(x^*)$ için $-\nabla g_i(x^*)$ ile her $j$ için $-\nabla h_j(x^*)$ ve $\nabla h_j(x^*)$ olan matris, $b = \nabla f(x^*)$ olsun. $A^{\mathsf T} d \ge 0$, $b^{\mathsf T} d < 0$ sistemi 2. adımdaki sistemdir ve çözümü yoktur. @thm:cvxs-farkas gereğince öbür sistemin bir çözümü vardır: $i \in \mathcal{A}(x^*)$ için $\lambda_i \ge 0$ ve $\alpha_j, \beta_j \ge 0$ sayıları vardır ve şu sağlanır:
$$ \nabla f(x^*) = - \textstyle\sum_{i \in \mathcal{A}(x^*)} \lambda_i \nabla g_i(x^*) - \sum_j (\alpha_j - \beta_j) \nabla h_j(x^*) . $$
4. *Aktif olmayan kısıtlar.* $\nu_j = \alpha_j - \beta_j$ ve $i \notin \mathcal{A}(x^*)$ için $\lambda_i = 0$ alın. O zaman @eq:kkt-conditions içindeki ilk satır sağlanır. $x^* \in S$ olduğundan olurluluk sağlanır ve $g_i(x^*) = 0$ ya da $\lambda_i = 0$ olduğundan $\lambda_i g_i(x^*) = 0$'dır. İki $(\lambda, \nu)$ seçimi de koşulları sağlıyorsa, farkları LICQ'daki gradyanların sıfıra eşit bir bileşimini verir, dolayısıyla fark sıfırdır.
:::

::: definition def:kkt-point (KKT noktası)
@eq:kkt-conditions koşulları [[karush-kuhn-tucker-conditions|KKT koşulları]]dır; bir $(\lambda, \nu)$ ile bu koşulları sağlayan bir $x^*$ noktasına **KKT noktası** (KKT point) denir. $\lambda_i$ ve $\nu_j$ sayıları onun çarpanlarıdır. Son koşul olan $\lambda_i g_i(x^*) = 0$ koşuluna **tamamlayıcı gevşeklik** (complementary slackness) denir: her $i$ için ya kısıt aktiftir ya da çarpanı sıfırdır.
:::

::: lean def:kkt-point
:::

Şu Lagrange fonksiyonuyla
$$ \mathcal{L}(x, \lambda, \nu) = f(x) + \sum_{i=1}^m \lambda_i g_i(x) + \sum_{j=1}^p \nu_j h_j(x) , $$ {#eq:kkt-lagrange-function}
@eq:kkt-conditions içindeki ilk satır $\nabla_x \mathcal{L}(x^*, \lambda, \nu) = 0$ demektir. Yalnızca eşitlik kısıtları varken bu, çarpanların işareti değiştirilmiş olarak N2'deki Lagrange teoremidir (@thm:lagrange-several-constraints). Yeni olan, $\lambda_i \ge 0$ işareti ve tamamlayıcı gevşekliktir. Teorem, N2, Kısım 9.5'te (@rem:lag-kkt) verilen sözü yerine getirir ve $x^*$ noktasında yalnızca LICQ ister.

İşaretin bir resmi vardır. Yalnızca eşitsizlikler varken koşul, $\lambda_i \ge 0$ ile $-\nabla f(x^*) = \sum_{i \in \mathcal{A}} \lambda_i \nabla g_i(x^*)$ olduğunu söyler. Dolayısıyla $-\nabla f(x^*)$, @fig:kkt-gradient-cone içindeki resimde olduğu gibi, aktif kısıtların dış normallerinin gerdiği koninin içindedir. Bu koni, doğrusallaştırılmış kümenin normal konisidir. $-\nabla f(x^*)$ onun dışında olsaydı Farkas lemması $\mathcal{F}(x^*)$ içinde yokuş aşağı inen bir yön verirdi. Bir kısıt nitelemesi altında böyle bir yön $S$'ye teğettir.

::: figure fig:kkt-gradient-cone {fig=c4-kkt-gradient-cone width=0.7}
Açılış bölgesinin $(2, 1)$ köşesi. İki aktif kısıtın $(4, 2)$ ve $(0, 1)$ gradyanları renkli koniyi gerer ve $-\nabla f = (1, 2)$, $\frac14 (4, 2) + \frac32 (0, 1)$ olarak bu koninin içindedir.
:::

Çarpanlar fiyatları da ölçer. $g_i(x) \le 0$ kısıtını $g_i(x) \le \varepsilon$ olarak gevşetin. Minimum noktası $\varepsilon$ ile türevlenebilir biçimde değişiyorsa ve aktif küme değişmiyorsa, N2'deki @prop:lag-multiplier-rate önermesinin akıl yürütmesi optimal değerin $-\lambda_i$ hızıyla değiştiğini gösterir. Açılış probleminde $\lambda = (\frac14, \frac32)$'dir. Kesmeyi $y \le 1 + \varepsilon$ olarak gevşetmenin değeri, diski $x^2 + y^2 \le 5 + \varepsilon$ olarak gevşetmenin değerinin altı katıdır; @exr:kkt-price alıştırmasında birinci hız kesin olarak kontrol edilir. Aktif olmayan bir kısıtın fiyatı $0$'dır; bu yine tamamlayıcı gevşekliktir.

## Nitelemesiz durum

Sivri noktada $f(x, y) = x$ fonksiyonunu minimize edin. Minimum noktası $(0, 0)$'dır ve @eq:kkt-conditions için $(1, 0) + \lambda_1 (0, -1) + \lambda_2 (0, 1) = 0$ gerekirdi; bu imkânsızdır. Yine de bir şey doğru kalır, ama $f$ için sıfır olabilen bir çarpanla.

::: theorem thm:kkt-fritz-john (Fritz John koşulları) {lean="none: Mathlib has Lagrange multipliers only for equality constraints, with no sign result for inequality constraints"}
$x^*$, @eq:kkt-problem probleminin bir yerel minimum noktası olsun. O zaman en az biri sıfırdan farklı olan $\lambda_0 \ge 0$, $\lambda \in \mathbb{R}^m$ ve $\nu \in \mathbb{R}^p$ vardır; bunlar için $\lambda \ge 0$, her $i$ için $\lambda_i g_i(x^*) = 0$ ve şu eşitlik sağlanır:
$$ \lambda_0 \nabla f(x^*) + \textstyle\sum_{i=1}^m \lambda_i \nabla g_i(x^*) + \sum_{j=1}^p \nu_j \nabla h_j(x^*) = 0 . $$
:::

::: proof
$\nabla h_j(x^*)$ gradyanları doğrusal bağımlıysa, $\sum_j \nu_j \nabla h_j(x^*) = 0$ olan sıfırdan farklı bir $\nu$ ile $\lambda_0 = 0$, $\lambda = 0$ istenen koşulları sağlar. Gradyanların bağımsız olduğunu varsayın. İlk olarak, hiçbir $d$ şu koşulları sağlamaz:
$$ \langle \nabla f(x^*), d \rangle < 0 , \qquad \langle \nabla g_i(x^*), d \rangle < 0 \text{ şu değerler için: } i \in \mathcal{A}(x^*) , \qquad \langle \nabla h_j(x^*), d \rangle = 0 \text{ şu değerlerin her biri için: } j . $$
Gerçekten, böyle bir $d \ne 0$ için $p < n$'dir ve @lem:lag-tangent-curves, $\{ h = 0 \}$ içinde $\gamma(0) = x^*$ ve $\gamma'(0) = d$ olan bir $C^1$ $\gamma$ eğrisi verir. $p = 0$ için $\gamma(t) = x^* + t d$ alın. Küçük $t > 0$ için aktif $g_i(\gamma(t)) = t \langle \nabla g_i(x^*), d \rangle + o(t)$ değerleri negatiftir, aktif olmayanlar negatif kalır ve $f(\gamma(t)) < f(x^*)$'dır. Bu, $x^*$'ın minimum noktası olmasıyla çelişir.

$V = \{ d : \langle \nabla h_j(x^*), d \rangle = 0 \text{ şu değerlerin her biri için: } j \}$ olsun ve $P$, $V$ üzerine dik izdüşüm olsun. $P$ simetriktir, dolayısıyla $\langle a, P d \rangle = \langle P a, d \rangle$'dir ve her $d$ için $P d \in V$'dir. Bu yüzden hiçbir $d \in \mathbb{R}^n$, $a = \nabla f(x^*)$ ve $i \in \mathcal{A}(x^*)$ olmak üzere $a = \nabla g_i(x^*)$ vektörlerinin hepsi için $\langle P a, d \rangle < 0$ sağlamaz. Gordan teoremi (@cor:cvxs-gordan) gereğince, $w = \lambda_0 \nabla f(x^*) + \sum_{i \in \mathcal{A}} \lambda_i \nabla g_i(x^*)$ için $P w = 0$ olacak biçimde, en az biri sıfırdan farklı olan $\lambda_0 \ge 0$ ve $i \in \mathcal{A}(x^*)$ için $\lambda_i \ge 0$ sayıları vardır. O zaman $w$, $V$'ye diktir, dolayısıyla $-\sum_j \nu_j \nabla h_j(x^*)$ biçiminde bir bileşimdir. Aktif olmayan $i$ için $\lambda_i = 0$ alın.
:::

@thm:kkt-fritz-john içindeki koşullara **Fritz John koşulları** (Fritz John conditions) denir. $\lambda_0 > 0$ ise ona bölünerek KKT koşulları elde edilir. $\lambda_0 = 0$ ise koşullar $f$ hakkında hiçbir şey söylemez. Sivri noktada bir çarpan farkıyla tek seçim $\lambda_0 = 0$ ve $\lambda_1 = \lambda_2 = 1$'dir. Bir kısıt nitelemesi, tam da $\lambda_0 = 0$ durumunu dışlayan şeydir.

::: proposition prop:kkt-mfcq (MFCQ çarpanları verir) {lean="none: the main part needs the KKT theorem under a constraint qualification, which Mathlib does not have"}
1. $x \in S$ noktasında LICQ sağlanıyorsa $x$ noktasında MFCQ da sağlanır.
2. Bir $x^*$ yerel minimum noktasında MFCQ sağlanıyorsa $x^*$ bir KKT noktasıdır.
:::

::: proof
1. LICQ gereğince, satırları $i \in \mathcal{A}(x)$ için $\nabla g_i(x)$ ve $\nabla h_j(x)$ olan matrisin satır rankı tamdır. Dolayısıyla $\langle \nabla g_i(x), d \rangle = -1$ ve $\langle \nabla h_j(x), d \rangle = 0$ koşullarını isteyen sistemin bir $d$ çözümü vardır ve bu $d$ MFCQ'yu sağlar.
2. @thm:kkt-fritz-john çarpanlarını alın ve $\lambda_0 = 0$ olduğunu varsayın. Eşitliğin MFCQ'daki $d$ ile iç çarpımını alın. $\nu$ terimleri sıfır olur ve aktif olmayan $\lambda_i$ sıfırdır, dolayısıyla $\sum_{i \in \mathcal{A}} \lambda_i \langle \nabla g_i(x^*), d \rangle = 0$'dır. Her terim $\le 0$ olduğundan her $\lambda_i = 0$'dır. O zaman $\sum_j \nu_j \nabla h_j(x^*) = 0$'dır ve bağımsızlık gereğince $\nu = 0$'dır. Bütün çarpanlar sıfırdır; bu bir çelişkidir. Demek ki $\lambda_0 > 0$'dır.
:::

MFCQ altında çarpanların tek olması gerekmez. Orijinde $-x \le 0$, $-y \le 0$ ve $-x - y \le 0$ kısıtları için üç gradyan doğrusal bağımlıdır, dolayısıyla LICQ bozulur, ama $d = (1, 1)$ MFCQ'yu sağlar (@exr:kkt-mfcq-not-licq).

::: check chk:kkt-theorem
“$x + y \ge 2$ kısıtıyla $x^2 + y^2$'yi minimize edin” problemini KKT koşullarıyla çözün. Önce kısıtı $g(x, y) \le 0$ biçiminde yazın. Sonra $\lambda = 0$ durumunu ve kısıtın aktif olduğu durumu deneyin.
:::
