---
title: "İki fonksiyon arasında"
source: content/N11-elliptic-equations/05-maximum-principles/08-emx-iteration.md
source_hash: "602c6e77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğrusal olmayan bir denklem

Bir balık popülasyonu bir $U$ gölünde yaşar. Balıklar rastgele yüzer, kıyıya ulaşanlar kaybolur ve popülasyon, $u$ yoğunluk olmak üzere, $\mu (1 - u)$ hızıyla büyür. Durağan bir durumda
$$ -\Delta u = \mu \, u (1 - u) \ \text{ şurada: } U , \qquad u = 0 \ \text{ şurada: } \partial U . $$ {#eq:emx-logistic}
Pozitif bir çözüm var mıdır? Küçük bir gölde bütün balıkların kaybolmasını bekleriz. Denklem doğrusal değildir, ama çoğu kez bir çözümün altında ve üstünde kalan fonksiyonları tahmin edebiliriz.

$f \colon \mathbb{R} \to \mathbb{R}$ sınırlı aralıklar üzerinde Lipschitz olsun ve $U$ sınırlı olsun.
$$ -\Delta u = f(u) \ \text{ şurada: } U , \qquad u = 0 \ \text{ şurada: } \partial U $$ {#eq:emx-semilinear}
probleminin bir *zayıf çözümü*, her $v \in H_0^1(U)$ için $\int_U \nabla u \cdot \nabla v \, dx = \int_U f(u) \, v \, dx$ olan sınırlı bir $u \in H_0^1(U)$ fonksiyonudur. $\partial U$ üzerinde $\underline u \le 0$ ise ve $v \ge 0$ olan her $v \in H_0^1(U)$ için $\int_U \nabla \underline u \cdot \nabla v \, dx \le \int_U f(\underline u) \, v \, dx$ ise sınırlı bir $\underline u \in H^1(U)$ fonksiyonu @eq:emx-semilinear probleminin bir *zayıf alt çözümü*dür. Bir $\bar u$ *zayıf üst çözümü* ters yöndeki eşitsizlikleri sağlar.

::: theorem thm:emx-iteration (Bir alt çözüm ile bir üst çözüm arasında bir çözüm)
$U$ sınırlı olsun, $f$ sınırlı aralıklar üzerinde Lipschitz olsun ve $\underline u \le \bar u$, @eq:emx-semilinear probleminin bir zayıf alt çözümü ve bir zayıf üst çözümü olsun. O zaman $\underline u$ ile $\bar u$ arasında $u_{\min} \le u_{\max}$ zayıf çözümleri vardır ve $\underline u \le u \le \bar u$ olan her $u$ zayıf çözümü $u_{\min}$ ile $u_{\max}$ arasında kalır.
:::

::: proof
*Yineleme.* $J$, $\underline u$ ve $\bar u$'nun değerlerini içeren sınırlı bir aralık olsun ve $K > 0$, $f$'nin $J$ üzerindeki bir Lipschitz sabiti olsun. $g(s) = f(s) + Ks$ fonksiyonu $J$ üzerinde zayıf anlamda artandır: $s \le t$, $g(s) \le g(t)$ verir. $u_0 = \underline u$ olsun ve $u_{k+1} \in H_0^1(U)$, şu doğrusal denklemin zayıf çözümü olsun:
$$ -\Delta u_{k+1} + K u_{k+1} = g(u_k) . $$ {#eq:emx-iterates}
$u_k$'nin değerleri $J$'de olduğu sürece @thm:ewk-existence teoreminin 2. maddesi gereğince vardır, çünkü o zaman $g(u_k)$ sınırlıdır.

*Yineleme terimleri artar.* Tümevarımla hemen her yerde $\underline u \le u_k \le u_{k+1} \le \bar u$ olduğunu gösteririz. $-\Delta + K$ için @cor:emx-solvability sonucunun 1. maddesiyle karşılaştırırız. Önce $k = 0$ olsun. Zayıf anlamda $-\Delta \underline u + K \underline u \le g(\underline u) = -\Delta u_1 + K u_1$'dir. Sınırda $\underline u \le u_1$'dir, çünkü $0 \le (\underline u - u_1)_+ \le \underline u_+ + (u_1)_-$'dir ve sağ taraf $H_0^1(U)$'dadır (@prop:esb-zero-rules, madde 2 ve 3). Demek ki $u_0 = \underline u \le u_1$'dir. $u_{k-1} \le u_k$ ise $g(u_{k-1}) \le g(u_k)$'dir ve karşılaştırma $u_k \le u_{k+1}$ verir. $u_k \le \bar u$ ise $g(u_k) \le g(\bar u)$'dur. Üst çözüm $-\Delta \bar u + K \bar u \ge g(\bar u)$'yu sağlar ve önceki gibi $\partial U$ üzerinde $u_{k+1} \le \bar u$'dur. Demek ki $u_{k+1} \le \bar u$'dur.

*Limit.* $u_k(x)$ dizisi hemen her $x$ için artar ve sınırlıdır, dolayısıyla bir $u(x)$ limiti vardır. Baskın yakınsaklık gereğince $L^2(U)$'da $u_k \to u$ ve $g(u_k) \to g(u)$ olur. Gradyanlar için @eq:emx-iterates denklemlerinden ikisini birbirinden çıkarır ve $u_{k+1} - u_{j+1}$ ile test ederiz:
$$ \lVert \nabla (u_{k+1} - u_{j+1}) \rVert^2 \le \lVert g(u_k) - g(u_j) \rVert \, \lVert u_{k+1} - u_{j+1} \rVert \longrightarrow 0 \qquad (j, k \to \infty) . $$
Demek ki $(u_k)$, $H_0^1(U)$'da bir Cauchy dizisidir ve orada $u_k \to u$ olur. @eq:emx-iterates denkleminin zayıf biçiminde her terim yakınsar. Sonuç $-\Delta u + K u = g(u)$, yani $-\Delta u = f(u)$'dur.

*En küçük çözüm.* $v$, $\underline u \le v \le \bar u$ olan bir zayıf çözüm olsun. $u_k \le v$ ise $g(u_k) \le g(v)$'dir ve karşılaştırma $u_{k+1} \le v$ verir. Demek ki $u \le v$ ve $u = u_{\min}$'dir. Aynı biçimde $u_0 = \bar u$'dan başlayan yineleme azalarak $u_{\max}$'a yakınsar.
:::

Bu, **monoton yineleme**dir (monotone iteration). İki tarafa da eklenen $K$ sayısı hiçbir çözümü değiştirmez, ama $g$'yi artan yapar. $u_{\min}$ ve $u_{\max}$ fonksiyonları farklı olabilir.

N9'un araçları çözümün iki türevini verir.

::: proposition prop:emx-classical (Sınırlı zayıf çözümler klasiktir)
$f$, $\mathbb{R}$ üzerinde $C^1$ sınıfından olsun ve $u \in H^1(U)$ sınırlı ve $U$'da zayıf anlamda $-\Delta u = f(u)$ olsun. O zaman $u$, sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra, $U$ üzerinde $C^2$ sınıfındandır ve denklem her noktada sağlanır.
:::

::: proof
$n = 1$ için $u'$'nün zayıf türevi $-f(u)$'dur ve iki kez integral almak sonucu verir. $n \ge 2$ olsun ve $\Phi$, @def:pgn-phi tanımındaki temel çözüm olsun.

*Bir türev.* $B$, $\bar B \subset U$ olan bir yuvar olsun, $B$'de $g = f(u)$ ve dışarıda $g = 0$ olsun. O zaman $g$ sınırlıdır. $p(x) = \int \Phi(z) g(x - z) \, dz$ olsun. $p_j$'ler, yumuşatılmış $g_j \to g$ fonksiyonlarının potansiyelleri olsun. $0$'ın yakınında $\Phi$ ve $\partial_i \Phi$ fonksiyonları $1 \le s < \frac{n}{n-1}$ için $L^s$'dedir ve her $q < \infty$ için $L^q$'da $g_j \to g$ olur. Demek ki @eq:pgn-derivatives ve Hölder eşitsizliği gereğince $p_j$ ve $\partial_i p_j$ kompakt kümeler üzerinde düzgün yakınsar ve $p$, $C^1$ sınıfındandır. @thm:pgn-newtonian gereğince $-\Delta p_j = g_j$'dir. Bir test fonksiyonuyla çarpar ve limite geçeriz: $\psi \in C_c^\infty(B)$ için $-\int p \, \Delta \psi \, dx = \int g \psi \, dx$. Aynısı $u$ için de geçerlidir. @thm:plp-weyl gereğince $u - p$ fonksiyonu $B$'de harmoniktir. Demek ki $u$, $B$'de $C^1$ sınıfındandır.

*İki türev.* Şimdi $f(u)$, $B$'de $C^1$ sınıfındandır. $\eta \in C_c^\infty(B)$, daha küçük bir $B'$ yuvarında $\eta = 1$ ile verilsin. $\eta f(u)$'nun potansiyeli @thm:pgn-newtonian gereğince $C^2$ sınıfındandır. Önceki gibi, $u$'dan farkı $B'$'de harmoniktir. Demek ki $u$, $B'$'de $C^2$ sınıfındandır ve orada $-\Delta u = f(u)$'dur.
:::

## Gölün büyüklüğü

Birinci özfonksiyonun bir $\varepsilon \varphi_1$ katı, sınırlıysa, iyi bir alt çözümdür.

::: lemma lem:emx-bounded (Birinci özfonksiyon sınırlıdır)
$U$ sınırlı ve bağlantılı olsun ve $\varphi_1 > 0$ birinci özfonksiyon olsun. O zaman $\varphi_1$ sınırlıdır.
:::

::: proof
$\varphi_1$'i $0$ ile $H^1(\mathbb{R}^n)$'deki bir fonksiyona genişletin. $\psi \in C_c^\infty(\mathbb{R}^n)$, $\psi \ge 0$ ile verilsin ve $\varepsilon > 0$ ile $\eta = \min (\varphi_1 / \varepsilon, 1)$ olsun. O zaman $\psi \eta \in H_0^1(U)$ ve $\nabla \varphi_1 \cdot \nabla \eta \ge 0$'dır. Demek ki $\psi \eta$ ile test etmek $\int \eta \, \nabla \varphi_1 \cdot \nabla \psi \, dx \le \lambda_1 \int \varphi_1 \psi \eta \, dx$ verir. $\varepsilon \to 0$ için $\int \nabla \varphi_1 \cdot \nabla \psi \, dx \le \lambda_1 \int \varphi_1 \psi \, dx$ elde ederiz.

Buradan her yumuşatılmış $\phi = \varphi_1 * \rho_j$ fonksiyonu $\mathbb{R}^n$ üzerinde $-\Delta \phi \le \lambda_1 \phi$'yi sağlar. $(x, s) \in \mathbb{R}^{n+1}$'in $\phi(x) \, e^{\sqrt{\lambda_1} s}$ fonksiyonunun Laplasyeni $(\Delta \phi + \lambda_1 \phi) e^{\sqrt{\lambda_1} s} \ge 0$'dır, dolayısıyla alt harmoniktir. $(x, 0)$'daki değeri en çok, birim yuvar üzerindeki ortalamasıdır. Cauchy-Schwarz eşitsizliği gereğince $\phi(x) \le C \lVert \phi \rVert_{L^2(\mathbb{R}^n)} \le C \lVert \varphi_1 \rVert$'dir; burada $C$ yalnızca $n$'ye ve $\lambda_1$'e bağlıdır. $j \to \infty$ için aynı sınır $\varphi_1$ için hemen her yerde geçerlidir.
:::

::: proposition prop:emx-logistic (Lojistik denklem)
$U$ sınırlı ve bağlantılı olsun ve $\mu > 0$ olsun. @eq:emx-logistic probleminin ancak ve ancak $\mu > \lambda_1$ ise bir $u \ge 0$, $u \ne 0$ zayıf çözümü vardır. Böyle bir çözüm $U$ üzerinde $C^2$ sınıfındandır ve $0 < u < 1$'dir.
:::

::: proof
*Küçük $\mu$.* @prop:psv-first gereğince birinci özfonksiyonun $U$'da sıfırı yoktur ve $\varphi_1 > 0$ seçeriz. $u \ge 0$ bir zayıf çözüm olsun. Onun denklemini $\varphi_1$ ile, $\varphi_1$'in denklemini $u$ ile test ederiz. Bu şunu verir:
$$ \lambda_1 \int_U u \varphi_1 \, dx = \int_U \nabla u \cdot \nabla \varphi_1 \, dx = \mu \int_U u \varphi_1 \, dx - \mu \int_U u^2 \varphi_1 \, dx . $$ {#eq:emx-logistic-test}
$u \ne 0$ ise son integral pozitiftir ve $(\mu - \lambda_1) \int_U u \varphi_1 \, dx > 0$'dır. Demek ki $\mu > \lambda_1$'dir.

*Büyük $\mu$.* $\mu > \lambda_1$ olsun. $\bar u = 1$ sabiti bir üst çözümdür, çünkü $f(1) = 0$ ve $\partial U$ üzerinde $1 \ge 0$'dır. $\underline u = \varepsilon \varphi_1$ olsun. Küçük $\varepsilon > 0$ için @lem:emx-bounded gereğince $\varepsilon \varphi_1 \le 1 - \frac{\lambda_1}{\mu}$'dür ve o zaman $\lambda_1 \varepsilon \varphi_1 \le \mu \, \varepsilon \varphi_1 (1 - \varepsilon \varphi_1)$'dir. Demek ki $\varepsilon \varphi_1 \in H_0^1(U)$ bir alt çözümdür. @thm:emx-iteration gereğince $\varepsilon \varphi_1 \le u \le 1$ olan bir $u$ çözümü vardır.

*Sınırlar.* $u \ge 0$, $u \ne 0$ bir zayıf çözüm olsun. $(u - 1)_+ \in H_0^1(U)$ test fonksiyonu $\lVert \nabla (u - 1)_+ \rVert^2 = \mu \int_U u (1 - u) (u - 1)_+ \, dx \le 0$ verir. Demek ki $u \le 1$'dir. @prop:emx-classical gereğince $u$, $C^2$ sınıfındandır. $-\Delta u \ge 0$ ve $u \ge 0$'dır, dolayısıyla @cor:emx-positive gereğince $u > 0$'dır. $w = 1 - u \ge 0$ fonksiyonu $-\Delta w + \mu u \, w = 0$'ı sağlar. Demek ki $U$'da $w > 0$ ya da $w = 0$'dır. İkincisi olanaksızdır, çünkü $1$ sabiti $H_0^1(U)$'da değildir.
:::

$r$ yarıçaplı bir diskte $\lambda_1 = 5.783 / r^2$'dir. Demek ki balıklar ancak ve ancak $r > 2.405 / \sqrt\mu$ ise hayatta kalır. Pozitif çözüm aynı zamanda biriciktir (@exr:emx-logistic-unique).

::: example ex:emx-logistic (Bir kanaldaki balıklar)
$U = (0, 1)$ üzerinde $\mu = 20 > \pi^2$ olsun. $\varepsilon \le 1 - \frac{\pi^2}{20} = 0.5065$ ile $\varepsilon \sin \pi x$ bir alt çözüm, $1$ bir üst çözümdür. $[0, 1]$ üzerinde $f(s) = 20 s (1 - s)$ fonksiyonunun türevi $20 - 40 s$'dir, dolayısıyla $K = 20$ bir Lipschitz sabitidir. @fig:emx-iteration şeklindeki yineleme terimlerinin limitinin ortadaki değeri $0.5887$'dir.
:::

::: figure fig:emx-iteration {fig=n11-emx-iteration width=0.95}
$(0, 1)$ üzerinde $-u'' = 20 u (1 - u)$ için $K = 20$ ile @eq:emx-iterates denkleminin yineleme terimleri. (a) $u_0 = 0.1 \sin \pi x$'ten başlayınca artarlar. Eğriler $k = 0, 2, 4, 6, 8$'dir ve limit kesiklidir. (b) $u_0 = 1$'den başlayınca azalırlar. Eğriler $k = 0, 1, 2, 4, 8$'dir.
:::

::: pitfall pit:emx-order (Sıra gereklidir)
$U = (0, 1)$ üzerinde $f(s) = 9\pi^2 s + 1$ olsun. Çözüm yoktur: $\sin 3\pi x$ test fonksiyonu $0 = \int_0^1 \sin 3\pi x \, dx = \frac{2}{3\pi}$ verirdi. Ama $0$ bir alt çözümdür ve $\bar u = -\frac{9}{8\pi^2} \big( \cos \frac{4\pi}3 (x - \tfrac12) + \tfrac12 \big)$ bir üst çözümdür. İki uçta da $0$'dır ve $-\bar u'' - 9\pi^2 \bar u \ge 1$'dir, çünkü kosinüs en az $-\frac12$'dir. Burada $U$'da $\bar u < 0$'dır ve bu yanlış sıradır.
:::

::: check chk:emx-iteration
1. $f(s) = 20 s (1 - s)$ için ispatta $K = 0$'a neden izin yoktur?
2. $\partial U$ üzerinde $u = 0$ ile, $U$'da $-\Delta u = 1 - u^3$'ün sabit bir alt çözümünü ve sabit bir üst çözümünü bulun. Ne çıkar?
3. $\mu < 0$ için @prop:emx-logistic önermesinin birinci kısmının ispatı bozulur. Nerede? O zaman $u > 1$ için $f$'nin işareti nedir?
4. $u$, $(0, 1)$ üzerinde $\mu = 20$ için @eq:emx-logistic probleminin çözümü olsun. $u$'nun her daha büyük $\mu$ için bir alt çözüm olduğunu gösterin. Bu, çözümler hakkında ne söyler?
:::
