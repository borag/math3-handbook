---
title: Karesel ceza yöntemi
source: content/C4-optimization/09-interior-point/01-ipm-penalty.md
source_hash: "d35b74f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yalnızca eşitlik kısıtları olan @eq:kkt-problem problemini ele alalım: $h(x) = 0$ koşuluyla $f(x)$ fonksiyonunu minimize edin. Burada $h = (h_1, \dots, h_p)$, $\mathbb{R}^n$'den $\mathbb{R}^p$'ye bir fonksiyondur. Bir ceza yöntemi kısıtı bırakır ve onun yerine kısıtın ihlali için bir bedel ister.

::: definition def:ipm-quadratic-penalty (Karesel ceza fonksiyonu)
$\rho > 0$ için problemin karesel ceza fonksiyonu şudur:
$$ P_\rho(x) = f(x) + \frac{\rho}{2} \lVert h(x) \rVert^2 . $$ {#eq:ipm-penalty}
Artan bir $\rho$ değerleri dizisi için $P_\rho$ fonksiyonunu, her seferinde bir önceki minimum noktasından başlayarak minimize eden yönteme **karesel ceza yöntemi** (quadratic penalty method) denir. Bir $g_i(x) \le 0$ eşitsizliği $\frac{\rho}{2} \max(0, g_i(x))^2$ terimini ekler.
:::

::: lean def:ipm-quadratic-penalty
:::

::: algorithm alg:ipm-penalty (Karesel ceza yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: türevleriyle birlikte $f$ ve $h$, bir başlangıç noktası $x_0$, bir ilk ceza $\rho_0 > 0$, bir $\kappa > 1$ çarpanı ve $N$ tur sayısı.
1. $x = x_0$ ve $\rho = \rho_0$ olsun
2. $k = 0, 1, \dots, N - 1$ için:
3. | $P_\rho$ fonksiyonunu $x$ noktasından başlayarak sönümlü Newton yöntemiyle (@alg:qnwt-damped-newton) minimize edin ve $x$, bulunan minimum noktası olsun
4. | $\nu = \rho \, h(x)$ olsun, bu çarpanların kestirimidir
5. | $\rho = \kappa \rho$ olsun
6. $x$ ve $\nu$ döndürün
:::

$f(x, y) = x^2 + y^2$ ve $h(x, y) = x + y - 1$ alalım. Çözüm $(\frac12, \frac12)$ noktasıdır ve orada Lagrange koşulu $2x + \nu = 0$ çarpanı $\nu^* = -1$ olarak verir. Simetri gereği $P_\rho$ fonksiyonunun minimum noktasında $x = y$ olur ve $2x + \rho (2x - 1) = 0$ denkleminden $x_\rho = y_\rho = \rho / (2 + 2\rho)$ çıkar. Bu değer $\rho = 1$, $10$, $100$ ve $1000$ için sırasıyla $0.25$, $0.4545$, $0.4950$ ve $0.4995$'tir. $P_\rho$ kuadratik olduğundan her minimizasyon tek bir Newton adımı alır (`TestPenaltyExample`). $\rho \, h(x_\rho) = -\rho / (1 + \rho)$ kestirimi $\nu^* = -1$ değerine yakınsar. @fig:ipm-penalty içindeki resim düzey eğrilerini gösterir.

::: figure fig:ipm-penalty {fig=c4-ipm-penalty width=1}
$x^2 + y^2$ fonksiyonunun $x + y = 1$ kısıtıyla ceza fonksiyonunun, $\rho = 1$, $10$ ve $100$ için, $d = 0.02$, $0.08$ ve $0.2$ değerleriyle $P_\rho = \min P_\rho + d$ düzey eğrileri. Siyah nokta $x_\rho = y_\rho = \rho/(2 + 2\rho)$ minimum noktasıdır, içi boş nokta ise gri doğru üzerindeki $(\frac12, \frac12)$ çözümüdür. Hesse matrisinin doğruya dik yönde özdeğeri $2 + 2\rho$, doğru boyunca ise $2$'dir. Bu yüzden $\rho$ büyüdükçe elipsler incelir.
:::

## Yakınsama

::: theorem thm:ipm-penalty-convergence (Ceza yönteminin yakınsaması) {lean="none: Mathlib has no convergence results for penalty methods, and the proof of all three parts is long"}
$f$ ve $h$ sürekli olsun ve $x^*$, $\{ h = 0 \}$ kümesinde $f$ fonksiyonunun bir global minimum noktası olsun. $0 < \rho_0 < \rho_1 < \dots$ ve $\rho_k \to \infty$ olsun, $x_k$ da $P_{\rho_k}$ fonksiyonunun bir global minimum noktası olsun.

1. $P_{\rho_k}(x_k)$ ve $f(x_k)$ değerleri $k$ arttıkça artar, en çok $f(x^*)$ kadardır ve $\lVert h(x_k) \rVert$ azalır.
2. $(x_k)$ dizisinin her yığılma noktası, $\{ h = 0 \}$ kümesinde $f$ fonksiyonunun bir global minimum noktasıdır.
:::

İspatın planı üç adımdan oluşur; ayrıntılar @exr:ipm-penalty-convergence-proof alıştırmasında istenir.

1. $x_k$ ve $x_{k+1}$ noktalarını $P_{\rho_k}$ ve $P_{\rho_{k+1}}$ içinde karşılaştırın ve iki eşitsizliği toplayın. Bu, sınır dışında birinci maddeyi verir.
2. $h(x^*) = 0$ olduğundan $f(x_k) + \frac{\rho_k}{2} \lVert h(x_k) \rVert^2 \le P_{\rho_k}(x^*) = f(x^*)$ olur.
3. Bir alt dizi boyunca $x_k \to \bar x$ ise ikinci adım $\lVert h(x_k) \rVert^2 \le 2 (f(x^*) - f(x_k)) / \rho_k \to 0$ verir. Böylece $h(\bar x) = 0$ ve $f(\bar x) \le f(x^*)$ olur.

Uygulamada $x_k$ bir global minimum noktası değil, bir durağan noktadır. O zaman @alg:ipm-penalty algoritmasının 4. adımındaki kestirim çarpanları verir.

::: proposition prop:ipm-penalty-multiplier (Ceza, çarpanları kestirir) {lean="none: the limit of the multipliers needs a long argument with the rank of the Jacobian matrix"}
$f$ ve $h$ fonksiyonları $C^1$ sınıfından olsun ve $h$'nin Jacobi matrisi $J(x)$ olsun. $\rho_k \to \infty$, $\nabla P_{\rho_k}(x_k) = 0$ ve $x_k \to \bar x$ olsun; burada $J(\bar x)$ matrisinin rankı $p$'dir. O zaman $\nu_k = \rho_k h(x_k)$ bir $\nu^*$ vektörüne yakınsar ve şunlar sağlanır:
$$ h(\bar x) = 0 , \qquad \nabla f(\bar x) + J(\bar x)^{\mathsf T} \nu^* = 0 . $$
:::

::: proof
@eq:ipm-penalty fonksiyonunun gradyanı $\nabla f(x_k) + J(x_k)^{\mathsf T} \nu_k = 0$ verir. $J(\bar x) J(\bar x)^{\mathsf T}$ matrisi tersinirdir, bu yüzden süreklilik gereği büyük $k$ için $J(x_k) J(x_k)^{\mathsf T}$ de tersinirdir. $J(x_k)$ ile çarpın ve çözün:
$$ \nu_k = - \big( J(x_k) J(x_k)^{\mathsf T} \big)^{-1} J(x_k) \nabla f(x_k) \to - \big( J(\bar x) J(\bar x)^{\mathsf T} \big)^{-1} J(\bar x) \nabla f(\bar x) = \nu^* . $$
Gradyan denkleminin limiti $\nabla f(\bar x) + J(\bar x)^{\mathsf T} \nu^* = 0$ olur. $(\nu_k)$ sınırlı olduğundan $h(x_k) = \nu_k / \rho_k \to 0$ olur.
:::

Demek ki $\bar x$ noktası @eq:kkt-conditions koşullarını $\nu^*$ çarpanıyla sağlar ve $h(x_k)$ yaklaşık $\nu^* / \rho_k$ kadardır. Kısıtı $\varepsilon$ toleransıyla sağlamak için yöntemin $\lVert \nu^* \rVert / \varepsilon$ mertebesinde bir $\rho$ değerine ihtiyacı vardır. Büyük bir $\rho$'nun bedeli vardır.

::: proposition prop:ipm-penalty-conditioning (Büyük cezalar kötü koşullanma verir) {lean="none: the eigenvalue bounds need spectral theory of symmetric matrices in a form that is long to use"}
$H$ simetrik bir $n \times n$ matris olsun, $J$ rankı $p < n$ ve en küçük tekil değeri $s_p > 0$ olan $p \times n$ bir matris olsun ve $\rho > 0$ olsun. $\lambda_1 \ge \dots \ge \lambda_n$, $H + \rho J^{\mathsf T} J$ matrisinin özdeğerleri olsun. O zaman $\lambda_p \ge \rho s_p^2 - \lVert H \rVert$ olur ve $\lambda_{p+1}, \dots, \lambda_n$ değerleri $[-\lVert H \rVert, \lVert H \rVert]$ aralığındadır.
:::

::: proof
$R(v)$, $H + \rho J^{\mathsf T} J$ matrisinin Rayleigh bölümü olsun. Boyutu $p$ olan, $J$'nin satır uzayında $\lVert Jv \rVert \ge s_p \lVert v \rVert$ olur, dolayısıyla $R(v) \ge -\lVert H \rVert + \rho s_p^2$ olur. Boyutu $n - p$ olan, $J$'nin sıfır uzayında $R(v) = v^{\mathsf T} H v / \lVert v \rVert^2 \le \lVert H \rVert$ olur. Courant ve Fischer teoremi (@thm:man-courant-fischer) bu iki sınırı $\lambda_p \ge \rho s_p^2 - \lVert H \rVert$ ve $\lambda_{p+1} \le \lVert H \rVert$ sonucuna çevirir. Son olarak $\rho J^{\mathsf T} J$ pozitif yarı tanımlı olduğundan $\lambda_n \ge -\lVert H \rVert$ olur.
:::

$P_\rho$ fonksiyonunun Hesse matrisi $\nabla^2 f + \sum_j \rho h_j \nabla^2 h_j + \rho J^{\mathsf T} J$ ifadesidir. İlk iki terimi, $\nu = \rho h$ noktasında Lagrange fonksiyonunun Hesse matrisini oluşturur ve bu matris @prop:ipm-penalty-multiplier gereğince sınırlı kalır. Böylece $p$ özdeğer $\rho$ gibi büyür, diğerleri sınırlı kalır ve koşul sayısı en az $\rho$ gibi büyür. Örnekte özdeğerler $2 + 2\rho$ ve $2$'dir. Newton yöntemi afin değişmezdir (@prop:qnwt-affine-invariance), bu yüzden yavaşlamaz, ama her Newton sistemi yaklaşık $\log_{10} \rho$ basamak kaybeder. Gradyan inişi ise $\rho$ kat yavaşlar.

## Kesin cezalar

Pürüzsüz olmayan bir ceza, büyük $\rho$ gereksinimini ortadan kaldırır.

::: definition def:ipm-exact-penalty ($\ell_1$ ceza fonksiyonu)
@eq:kkt-problem probleminin $\ell_1$ ceza fonksiyonu şudur:
$$ f(x) + \rho \Big( \sum_{j=1}^p \lvert h_j(x) \rvert + \sum_{i=1}^m \max(0, g_i(x)) \Big) . $$
Bu bir **kesin ceza fonksiyonu**dur (exact penalty function): @prop:ipm-exact-penalty gereğince, sonlu bir $\rho$ problemin bir çözümünü bu fonksiyonun bir minimum noktası yapar.
:::

::: lean def:ipm-exact-penalty
:::

::: proposition prop:ipm-exact-penalty (Sonlu bir ceza kesindir)
$f$ dışbükey olsun, $h(x) = Ax - b$ olsun ve $x^*$, $h(x^*) = 0$ olacak biçimde $f + \langle \nu^*, h \rangle$ Lagrange fonksiyonunu minimize etsin. $\rho \ge \lVert \nu^* \rVert_\infty$ ise $x^*$, $f + \rho \lVert h \rVert_1$ fonksiyonunu minimize eder. $\rho > \lVert \nu^* \rVert_\infty$ ise $f + \rho \lVert h \rVert_1$ fonksiyonunun her minimum noktası olurludur, dolayısıyla problemi çözer.
:::

::: proof
Her $x$ için $f(x) + \langle \nu^*, h(x) \rangle \ge f(x^*)$ ve $\lvert \langle \nu^*, h(x) \rangle \rvert \le \lVert \nu^* \rVert_\infty \lVert h(x) \rVert_1$ olur. Bu yüzden şu elde edilir:
$$ f(x) + \rho \lVert h(x) \rVert_1 \ge f(x^*) + (\rho - \lVert \nu^* \rVert_\infty) \lVert h(x) \rVert_1 \ge f(x^*) . $$
$\rho > \lVert \nu^* \rVert_\infty$ ve $h(x) \ne 0$ ise ortadaki terim $f(x^*)$ değerinden büyüktür, dolayısıyla $x$ bir minimum noktası değildir.
:::

::: lean prop:ipm-exact-penalty
:::

Örnekte $\nu^* = -1$'dir. $\rho < 1$ için $x^2 + y^2 + \rho \lvert x + y - 1 \rvert$ fonksiyonunun minimum noktası $(\frac\rho2, \frac\rho2)$ noktasıdır, $\rho \ge 1$ için ise çözüm olan $(\frac12, \frac12)$ noktasıdır. Bunun bedeli, çözümde Newton yönteminin uygulanamadığı bir kırılmadır. Sonraki kısım pürüzsüz cezayı korur ve ispattaki çarpan terimini ekler.

::: check chk:ipm-penalty
$x = 1$ koşuluyla $x^2$ fonksiyonunu minimize edin. $\nu^*$ değerini bulun. $x^2 + \rho \lvert x - 1 \rvert$ fonksiyonunun minimum noktasını $\rho = 1$ ve $\rho = 3$ için bulun ve @prop:ipm-exact-penalty ile karşılaştırın.
:::
