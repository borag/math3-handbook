---
title: "Dirichlet Laplasyeni"
source: content/N12-spectral-theory/06-quadratic-forms/05-qfrm-dirichlet.md
source_hash: "c2247214"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U \subset \mathbb{R}^n$ boş olmayan açık bir küme olsun. $C_c^\infty(U)$ üzerindeki $-\Delta$ operatörü, $\langle u, -\Delta u \rangle = \int_U |\nabla u|^2 \ge 0$ ile $L^2(U)$'da simetriktir, dolayısıyla bir Friedrichs genişlemesi vardır.

::: definition def:qfrm-dirichlet-laplacian (Dirichlet Laplasyeni)
Açık bir $U \subset \mathbb{R}^n$ kümesi için, $C_c^\infty(U)$ üzerindeki $-\Delta$'nın Friedrichs genişlemesine $U$'nun **Dirichlet Laplasyeni** (Dirichlet Laplacian) denir ve bu, $-\Delta_U$ ile gösterilir. Form tanım kümesi $Q_U$, kapalı formu $q_U$ olarak yazılır.
:::

$U = \mathbb{R}^n$ için, $C_c^\infty(\mathbb{R}^n)$ üzerindeki $-\Delta$ esasen öz-eşleniktir ve kapanışı $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$'dır (@prop:sadj-laplacian), dolayısıyla @prop:sadj-maximal gereğince $-\Delta_{\mathbb{R}^n}$ bu kapanıştır, yani $4\pi^2 |\xi|^2$ çarpanıdır (@prop:spub-laplacian). @thm:qfrm-representation teoreminin 3. maddesi, $q(u) = \int 4\pi^2 |\xi|^2 |\hat u|^2 \, d\xi = \int |\nabla u|^2$ ile $Q_{\mathbb{R}^n} = H^1(\mathbb{R}^n)$ verir.

Genel $U$ için her $u \in C_c^\infty(U)$'yu $0$ ile genişletin; form normu $-\Delta_{\mathbb{R}^n}$'ninkidir. Demek ki $Q_U$, $C_c^\infty(U)$'nun $H^1(\mathbb{R}^n)$'deki kapanışıdır (@def:tdis-sobolev) ve onun üzerinde $q_U(u) = \int |\nabla u|^2$'dir. Elemanları, $U$ dışında $0$ olan fonksiyonların $L^2$ limitleri olarak, $U$'nun dışında hemen her yerde $0$'dır, dolayısıyla $U$'ya kısıtlama $Q_U$'yu $L^2(U)$'nun bir alt uzayıyla özdeşleştirir; iki resim arasında serbestçe geçeriz. $S^*$, distribüsyon anlamındaki Laplasyeni $L^2(U)$'da olan $v \in L^2(U)$'lar üzerindeki $-\Delta$ operatörü olmak üzere, @thm:qfrm-friedrichs teoreminin 3. maddesi gereğince şunlar geçerlidir:
$$ D(-\Delta_U) = \{ v \in Q_U : \Delta v \in L^2(U) \} , \qquad -\Delta_U v = -\Delta v . $$ {#eq:qfrm-dirichlet-domain}
Demek ki “sınırda $u = 0$” sözü, $u$'nun $U$'da kompakt destekli fonksiyonların bir enerji limiti olduğu anlamına gelir; sınırın pürüzsüz olması gerekmez. L biçimli bölgede tanım kümesi, @sec:qfrm-opening kısmının $v$ fonksiyonunu içerir (@chk:qfrm-dirichlet).

## Sınırlı kümeler

::: lemma lem:qfrm-compact-embedding (Kompakt gömme)
$U$ sınırlı olsun. O zaman form normlu $Q_U$'nun $L^2(U)$ içine kapsama dönüşümü kompakttır.
:::

::: proof
@thm:lsp-kolmogorov-riesz teoremini, $p = 2$ ile, $Q_U$'nun $\mathbb{R}^n$ üzerinde fonksiyonlar olarak alınan $\mathcal{F}$ birim yuvarı için kontrol ediyoruz. Bu küme $L^2$'de sınırlıdır ve elemanları sınırlı $U$ kümesinin dışında $0$'dır. Ötelemeler için, $\tau_h u - u$'nun dönüşümü $(e^{-2\pi i h \cdot \xi} - 1) \hat u$'dur ve $|e^{-2\pi i h \cdot \xi} - 1| \le 2\pi |h| |\xi|$'dir, dolayısıyla Plancherel teoremi gereğince şu geçerlidir:
$$ \lVert \tau_h u - u \rVert^2 \le 4\pi^2 |h|^2 \int |\xi|^2 |\hat u|^2 \, d\xi = |h|^2 \int |\nabla u|^2 \le |h|^2 . $$
Demek ki $\mathcal{F}$, $L^2(\mathbb{R}^n)$'de, dolayısıyla $L^2(U)$'da tümüyle sınırlıdır.
:::

::: theorem thm:qfrm-dirichlet-compact (Sınırlı bir kümenin özfonksiyonları)
$U$ sınırlı olsun. O zaman $-\Delta_U$'nun rezolventi kompakttır. $L^2(U)$'da, $-\Delta_U e_k = \lambda_k e_k$ ve $0 < \lambda_1 \le \lambda_2 \le \cdots \to \infty$ olan bir tam ortonormal $(e_k)$ dizisi vardır ve şu geçerlidir:
$$ \lambda_1 = \min \Big\{ \int |\nabla u|^2 : u \in Q_U , \ \lVert u \rVert = 1 \Big\} , $$
bu minimuma $u = e_1$'de ulaşılır. $U$, aralarındaki uzaklık $a$ olan iki paralel hiperdüzlemin arasındaysa $\lambda_1 \ge \pi^2 / a^2$'dir.
:::

::: proof
$G = (1 - \Delta_U)^{-1}$ rezolventi, @thm:qfrm-representation teoreminin ispatındaki, $\lVert G f \rVert_q \le \lVert f \rVert$ olan $G$'dir, dolayısıyla @lem:qfrm-compact-embedding gereğince kompakttır. @thm:spub-compact-resolvent özvektörleri, @thm:qfrm-representation teoreminin 1. maddesi ise, $q_U(e_1) = \langle e_1, -\Delta_U e_1 \rangle = \lambda_1$ ile, $\lambda_1$ formülünü verir.

$U$'yu $\{ 0 < x_1 < a \}$ içine taşıyın. $u \in C_c^\infty(U)$ alalım ve $x' = (x_2, \ldots, x_n)$'yi sabit tutalım; ölçeklenmiş @ex:qfrm-friedrichs-interval, $\int_0^a |\partial_1 u|^2 \, dx_1 \ge \frac{\pi^2}{a^2} \int_0^a |u|^2 \, dx_1$ verir. $x'$ üzerinden integral almak, formun öz tanım kümesi $C_c^\infty(U)$ üzerinde $q_U(u) \ge \frac{\pi^2}{a^2} \lVert u \rVert^2$ verir, dolayısıyla $\lambda_1 \ge \pi^2 / a^2$'dir. Sınırlı bir $U$ böyle iki hiperdüzlemin arasındadır, dolayısıyla $\lambda_1 > 0$'dır.
:::

::: proposition prop:qfrm-domain-inclusion (Bölgeye göre monotonluk)
$U \subset V$ açık olsun. $0$ ile genişletme, $q_V(u) = q_U(u)$ olmak üzere, $Q_U$'yu $Q_V$ içine götürür ve $\inf \sigma(-\Delta_V) \le \inf \sigma(-\Delta_U)$'dur.
:::

İspat @exr:qfrm-domain-inclusion alıştırmasıdır. Bölüm 9, eşitsizliği min-maks ilkesiyle her özdeğere genişletir.

::: example ex:qfrm-box (Bir kutu)
$R = (0, a_1) \times \cdots \times (0, a_n)$ olsun ve $k_j \ge 1$ olan $k = (k_1, \ldots, k_n)$ için şunları alalım:
$$ e_k(x) = \prod_{j=1}^n \sqrt{2 / a_j} \, \sin(k_j \pi x_j / a_j) , \qquad \lambda_k = \pi^2 \sum_{j=1}^n \frac{k_j^2}{a_j^2} . $$
Her çarpan, $\varphi_{j, m} \in C_c^\infty(0, a_j)$ fonksiyonlarının bir $H^1$ limitidir (@ex:qfrm-friedrichs-interval) ve $\prod_j \varphi_{j, m}(x_j) \in C_c^\infty(R)$ çarpımları $H^1$'de $e_k$'ye yakınsar. Demek ki $e_k \in Q_R$'dir ve @eq:qfrm-dirichlet-domain gereğince $e_k \in D(-\Delta_R)$'dir. $e_k$'ler tamdır. Bütün $k$'ler için $f \perp e_k$ ise Fubini teoremi gereğince $x_1 \mapsto \int f(x_1, x') \prod_{j \ge 2} \sin(k_j \pi x_j / a_j) \, dx'$, her $\sin(k_1 \pi x_1 / a_1)$'e ortogonaldir. Demek ki sinüs serisinin tamlığı gereğince ($(0, a_1)$'e ölçeklenmiş @ex:spub-dirichlet-interval) bu fonksiyon $0$'dır ve $n$ üzerinde tümevarım $f = 0$ verir. Birim kare için özdeğerler $\pi^2 (j^2 + k^2)$'dir (@fig:qfrm-dirichlet-square).
:::

::: figure fig:qfrm-dirichlet-square {fig=n12-qfrm-dirichlet-square width=0.95}
Birim karenin ilk altı Dirichlet özfonksiyonu $\sin j\pi x \sin k\pi y$, $(j, k) = (1, 1), (1, 2), (2, 1), (2, 2), (1, 3), (3, 1)$ için; her karenin altında $\pi^2 (j^2 + k^2)$ özdeğeri vardır, işaretler iki renkle, düğüm çizgileri siyahla gösterilmiştir.
:::

::: example ex:qfrm-disk (Disk, yalnızca adıyla)
Birim disk için değişkenlerine ayırma, $j_{m,k}$, $J_m$ Bessel fonksiyonunun $k$-inci pozitif sıfırı olmak üzere, $J_m(j_{m,k} r) \cos m\theta$ ve $J_m(j_{m,k} r) \sin m\theta$ özfonksiyonlarını ve $j_{m,k}^2$ özdeğerlerini verir; bunu ispatlamıyoruz. Birincisi $j_{0,1}^2 \approx 5.7832$'dir ve aynı alanlı karenin $2\pi$ değerinin altındadır. Faber ve Krahn eşitsizliği gereğince, aynı alanlı bölgeler arasında birinci özdeğeri en küçük olan disktir.
:::

::: example ex:qfrm-punctured (Uzaydan bir nokta çıkarmak)
$n \ge 2$ ile $U = \mathbb{R}^n \setminus \{0\}$ olsun; o zaman $L^2(U) = L^2(\mathbb{R}^n)$'dir. $0 \le \eta_\varepsilon \le 1$, $0$ yakınında $\eta_\varepsilon = 1$, desteği $\varepsilon$ yarıçaplı yuvarın içinde ve $\int |\nabla \eta_\varepsilon|^2 \to 0$ olan $\eta_\varepsilon \in C_c^\infty(\mathbb{R}^n)$ seçin. $n \ge 3$ için, desteği birim yuvarın içinde olan, $0 \le \eta \le 1$ ve $0$ yakınında $\eta = 1$ olan pürüzsüz bir $\eta$'yı sabit tutun ve $\eta_\varepsilon(x) = \eta(x / \varepsilon)$ alın; o zaman $\int |\nabla \eta_\varepsilon|^2 = \varepsilon^{n-2} \int |\nabla \eta|^2$'dir. $n = 2$ için, $\varepsilon < 1$ ile $\eta_\varepsilon(x) = \psi(\log |x| / \log \varepsilon)$ alın; burada $\psi$ pürüzsüzdür, $(-\infty, 1]$ üzerinde $0$, $[2, \infty)$ üzerinde $1$'dir. O zaman $|x| \le \varepsilon^2$ için $\eta_\varepsilon = 1$, $|\nabla \eta_\varepsilon| \le \lVert \psi' \rVert_\infty / (|x| \log(1/\varepsilon))$ ve şu geçerlidir:
$$ \int |\nabla \eta_\varepsilon|^2 \le \frac{\lVert \psi' \rVert_\infty^2}{\log^2 (1/\varepsilon)} \int_{\varepsilon^2 < |x| < \varepsilon} \frac{dx}{|x|^2} = \frac{2\pi \lVert \psi' \rVert_\infty^2}{\log (1/\varepsilon)} \to 0 . $$
$\varphi \in C_c^\infty(\mathbb{R}^n)$ için $(1 - \eta_\varepsilon) \varphi$ fonksiyonu $C_c^\infty(U)$'dadır ve $\lVert \nabla(\eta_\varepsilon \varphi) \rVert \le \lVert \nabla \varphi \rVert_\infty \lVert \eta_\varepsilon \rVert + \lVert \varphi \rVert_\infty \lVert \nabla \eta_\varepsilon \rVert$ olduğundan $H^1$'de $\eta_\varepsilon \varphi \to 0$'dır. Demek ki $Q_U$, formun öz tanım kümesi $C_c^\infty(\mathbb{R}^n)$'yi içerir, $Q_U = H^1(\mathbb{R}^n)$'dir ve @thm:qfrm-representation gereğince $-\Delta_U = -\Delta_{\mathbb{R}^n}$'dir: bir zar bir noktayı hissetmez. $n = 1$ için bu geçersizdir: $u(0)$, $H^1(\mathbb{R})$ üzerinde süreklidir (@ex:qfrm-point-form), dolayısıyla $Q_U$, $\{ u \in H^1(\mathbb{R}) : u(0) = 0 \}$ içindedir. $Q_U$ bu kümenin tamamıdır, çünkü @exr:qfrm-half-line-friedrichs gereğince böyle bir $u$'nun her yarı doğruya kısıtlaması, o yarı doğru üzerindeki test fonksiyonlarının bir $H^1$ limitidir. Demek ki $-\Delta_U$, Bölüm 4'ün $A_D^{+}$ yarı doğru operatörünün iki kopyasının toplamıdır.
:::

Neumann koşulu daha büyük bir form tanım kümesi gerektirir. $H^1(R)$, distribüsyon anlamındaki $\partial_j u$ türevleri $L^2(R)$'de olan $u \in L^2(R)$'lerin kümesi olsun.

::: proposition prop:qfrm-neumann-box (Bir kutunun Neumann Laplasyeni)
$R$, @ex:qfrm-box örneğinin kutusu olsun ve $k_j \ge 0$ için, $k_j = 0$ iken $\nu_j = a_j^{-1/2}$ ve $k_j \ge 1$ iken $\nu_j = (2/a_j)^{1/2}$ olmak üzere $c_k(x) = \prod_j \nu_j \cos(k_j \pi x_j / a_j)$ ve $\mu_k = \pi^2 \sum_j k_j^2 / a_j^2$ olsun.

1. $c_k$'ler $L^2(R)$'de bir tam ortonormal dizi oluşturur.
2. $u \in L^2(R)$, ancak ve ancak $\sum_k \mu_k |\langle c_k, u \rangle|^2 < \infty$ ise $H^1(R)$'dedir ve o zaman $\int_R |\nabla u|^2 = \sum_k \mu_k |\langle c_k, u \rangle|^2$'dir.
3. $H^1(R)$ üzerindeki $\int_R |\nabla u|^2$ formu kapalıdır. Operatörü olan $-\Delta_R^N$ Neumann Laplasyeninin özvektörleri, özdeğerleri $\mu_k$ olan $c_k$'lerdir, alt sınırı $0$'dır ve rezolventi kompakttır.
:::

İspat @exr:qfrm-neumann-box alıştırmasıdır. Formun hiçbir sınır koşulu yoktur, yine de $D(-\Delta_R^N)$ yüzlerde $\partial_\nu u = 0$ koşulunu, yani bir doğal koşulu sağlar.

Gerçek bir fonksiyonun küçük değerlerini kesmek için, $\varepsilon > 0$ olmak üzere, şunu kullanırız:
$$ G_\varepsilon(s) = \operatorname{sign}(s) \, g_\varepsilon(|s|) , \qquad g_\varepsilon(r) = \begin{cases} 0 , & r \le \varepsilon , \\ (r - \varepsilon)^2 / (2\varepsilon) , & \varepsilon \le r \le 2\varepsilon , \\ r - \frac32 \varepsilon , & r \ge 2\varepsilon . \end{cases} $$ {#eq:qfrm-cutoff}
O zaman $G_\varepsilon$, $0 \le G_\varepsilon' \le 1$ ile $C^1$ sınıfındandır, $[-\varepsilon, \varepsilon]$ üzerinde $G_\varepsilon = 0$'dır ve $|G_\varepsilon(s) - s| \le 2\varepsilon$'dur.

::: check chk:qfrm-dirichlet
1. $v = \chi w$, @sec:qfrm-opening kısmındaki gibi L biçimli bölge üzerinde olsun. $v \in Q_U$ olduğunu gösterin: $G_\varepsilon$, @eq:qfrm-cutoff içindeki gibi olmak üzere, $\chi G_\varepsilon(w)$ fonksiyonları $U$'da kompakt destekli $C^1$ fonksiyonlarıdır ve gradyanları $L^2$'de yakınsar.
2. İçindeki $(-1, 1) \times (0, 1)$ dikdörtgeni ve çevresindeki $(-1, 1)^2$ karesiyle, @prop:qfrm-domain-inclusion gereğince, L biçimli bölgenin $\lambda_1$ özdeğerinin $\pi^2 / 2$ ile $5\pi^2 / 4$ arasında olduğunu gösterin.
:::
