---
title: Kutupsal koordinatlar ve küre
source: content/N6-measure/11-change-of-variables-rn/04-cvar-polar.md
source_hash: "7c19daf0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde $P(r, \theta) = (r \cos\theta, r \sin\theta)$ dönüşümü, $(0, \infty) \times (0, 2\pi)$ kümesinden düzlemin $\{ (x, 0) : x \ge 0 \}$ yarı doğrusu çıkarılmış hâline giden bir $C^1$ difeomorfizmadır ve $\det DP(r, \theta) = r$ olur. @fig:cvar-polar bir hücreyi ve görüntüsünü gösteriyor. Yarı doğru sıfır ölçülü bir kümedir, bu yüzden @thm:cvar-change-of-variables ile Tonelli teoremi, $\mathbb{R}^2$ üzerindeki her ölçülebilir $f \ge 0$ ve her integrallenebilir $f$ için şunu verir:
$$ \int_{\mathbb{R}^2} f \, dm = \int_0^\infty \int_0^{2\pi} f(r \cos\theta, r \sin\theta) \, d\theta \; r \, dr $$ {#eq:cvar-polar-plane}
N2 bu formülü iki kutupsal eğri arasındaki bölgelerde sürekli fonksiyonlar için (@thm:polar-integral) ve $\mathbb{R}^3$ içinde küresel koordinatlardaki formülü de ispatlamıştı (@thm:spherical-integral). Burada $f$ herhangi bir ölçülebilir fonksiyon olabilir ve sonraki teorem aynı şeyi her $n$ boyutunda yapar.

::: figure fig:cvar-polar {fig=n6-cvar-polar width=0.9}
Solda: $(r, \theta)$ düzleminde bir ızgara ve alanı $0.5 \cdot \frac{\pi}{12} \approx 0.131$ olan $W = [2, 2.5] \times [\frac{\pi}{4}, \frac{\pi}{3}]$ hücresi. Sağda: $P(r, \theta) = (r \cos\theta, r \sin\theta)$ altındaki görüntüler. $P(W)$ daire diliminin alanı $\frac{2.5^2 - 2^2}{2} \cdot \frac{\pi}{12} \approx 0.295$ olur. Bu, $W$'nin alanı ile ortadaki yarıçap $2.25$'in çarpımıdır.
:::

$\mathbb{R}^n$ içinde, Borel kümeleriyle birlikte $S^{n-1} = \{ \xi \in \mathbb{R}^n : |\xi| = 1 \}$ birim küresini kullanırız. N2'de bir özyinelemeyle hesaplanan [[unit-ball-volume|birim yuvarın hacmi]] için $\omega_n = m(B(0, 1))$ yazarız (@thm:volume-ball). @prop:omeas-jordan gereğince yuvarın Lebesgue ölçüsü, onun Jordan içeriğidir. Her $x \ne 0$ için $x = r\xi$ yazılır; burada $r = |x| > 0$ ve $\xi = x / |x| \in S^{n-1}$ olur. $A \subseteq S^{n-1}$ üzerindeki koni $C_A = \{ r\xi : 0 < r < 1, \ \xi \in A \}$ kümesidir.

::: example ex:cvar-sector (Yaylar ve daire dilimleri)
Düzlemde $A$, birim çemberin açıları $(0, \theta)$ aralığında olan yayı olsun; burada $0 < \theta \le 2\pi$. Uzunluğu $\theta$'dır. $C_A$ konisi, yarıçapı $1$ ve açısı $\theta$ olan açık daire dilimidir ve @eq:cvar-polar-plane eşitliği $m(C_A) = \int_0^1 \theta \, r \, dr = \frac{\theta}{2}$ sonucunu verir. Yani $A$'nın uzunluğu $2 \, m(C_A)$'dır.
:::

$\mathbb{R}^n$ içinde $2$ çarpanı $n$ olur; N2 bunu ince kabuklarla bulmuştu (@rem:cov-sphere-area).

::: definition def:cvar-surface-measure (Yüzey ölçüsü)
$S^{n-1}$ üzerindeki **yüzey ölçüsü** (surface measure), $A \subseteq S^{n-1}$ Borel kümeleri için $\sigma(A) = n \, m(C_A)$ ile tanımlanır.
:::

$x \mapsto (|x|, x / |x|)$ dönüşümü süreklidir, bu yüzden $C_A$ bir Borel kümesidir. Ayrık $A$ kümelerinin konileri de ayrıktır, bu yüzden $\sigma$ bir ölçüdür ve $\sigma(S^{n-1}) = n \, m(B(0, 1) \setminus \{0\}) = n \omega_n$ olur. $n = 2$ için @ex:cvar-sector, $\sigma$'nın yay uzunluğu olduğunu gösterir.

Sonraki teorem olan **kutupsal koordinatlarda integral** (integration in polar coordinates), $\mathbb{R}^n$ üzerindeki bir integrali yarıçap üzerinden bir integrale ve küre üzerinden bir integrale ayırır.

::: theorem thm:cvar-polar (Kutupsal koordinatlarda integral)
Her Borel fonksiyonu $f : \mathbb{R}^n \to [0, \infty]$ için şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} f \, dm = \int_0^\infty \Big( \int_{S^{n-1}} f(r\xi) \, d\sigma(\xi) \Big) r^{n-1} \, dr . $$ {#eq:cvar-polar}
Aynısı her integrallenebilir Borel $f$ için de geçerlidir. $\sigma$ ölçüsü dönmeler altında değişmezdir: her $x$ için $|Rx| = |x|$ olan her doğrusal $R$ için $\sigma(R(A)) = \sigma(A)$ olur.
:::

::: proof
Plan üç adımdan oluşur. $m$ ölçüsünü $(0, \infty) \times S^{n-1}$ üzerinde bir görüntü ölçüsü olarak yazın. Bunun bir çarpım ölçüsüne eşit olduğunu, $[a, b) \times A$ kümeleri üzerinde bir kontrolle ve ölçülerin teklik ilkesiyle gösterin. Sonra çarpıma Tonelli teoremini uygulayın.

$\mathbb{R}^n \setminus \{0\}$ üzerinde $\Pi(x) = (|x|, x / |x|)$ olsun. Bu, tersi $(r, \xi) \mapsto r\xi$ olan ve $(0, \infty) \times S^{n-1}$ kümesine giden bir homeomorfizmadır. $\mathcal{A}$, $(0, \infty)$ ile $S^{n-1}$ kümelerinin Borel σ-cebirlerinin çarpımı olsun. $\Pi$ sürekli olduğundan $\mu = \Pi_* m$ görüntü ölçüsü $\mathcal{A}$ üzerinde tanımlıdır (@def:mfn-image). $\rho$, $(0, \infty)$ üzerinde $\rho(I) = \int_I r^{n-1} \, dr$ ile verilen ölçü olsun.

$0 < a < b$ ve bir Borel kümesi $A \subseteq S^{n-1}$ için $\Pi^{-1}([a, b) \times A)$ kümesi $b C_A \setminus a C_A$ kümesidir. @prop:omeas-dilation gereğince
$$ \mu([a, b) \times A) = (b^n - a^n) \, m(C_A) = \frac{b^n - a^n}{n} \, \sigma(A) = (\rho \otimes \sigma)([a, b) \times A) . $$
Bu kümeler $\mathcal{A}$'yı üreten bir π-sistemi oluşturur ve $[\frac1k, k) \times S^{n-1}$ kümelerinin ölçüsü sonludur ve bunlar bütün uzaya doğru artar. @prop:salg-sigma-finite-uniqueness gereğince $\mu = \rho \otimes \sigma$ olur.

Ters dönüşümün her $r \xi_i$ koordinatı, $\mathcal{A}$-ölçülebilir iki fonksiyonun çarpımıdır, bu yüzden @prop:fub-borel-plane gereğince $F(r, \xi) = f(r\xi)$ fonksiyonu $\mathcal{A}$-ölçülebilirdir. $\{0\}$ kümesinin ölçüsü sıfırdır, bu yüzden @prop:lint-translation ve Tonelli teoremi gereğince şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} f \, dm = \int F \, d\mu = \int_0^\infty \int_{S^{n-1}} F(r, \xi) \, d\sigma(\xi) \, d\rho(r) , $$
ve bu, @prop:radn-chain-rule gereğince @eq:cvar-polar eşitliğidir. İntegrallenebilir $f$ için $f^+$ ve $f^-$ kullanın. Son olarak $R(C_A) = C_{R(A)}$ olduğundan @prop:cvar-rotation gereğince $\sigma(R(A)) = \sigma(A)$ olur.
:::

::: definition def:cvar-radial (Radyal fonksiyon)
$\mathbb{R}^n$ üzerindeki bir $f$ fonksiyonu, her $x \ne 0$ için $f(x) = f_0(|x|)$ olacak şekilde $(0, \infty)$ üzerinde bir $f_0$ fonksiyonu varsa **radyal** (radial) fonksiyondur.
:::

Radyal bir Borel $f \ge 0$ için @eq:cvar-polar içindeki iç integral $f_0(r) \, \sigma(S^{n-1})$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} f \, dm = n \omega_n \int_0^\infty f_0(r) \, r^{n-1} \, dr . $$ {#eq:cvar-radial}

::: proposition prop:cvar-power-integrable ($|x|$'in kuvvetleri)
$a \in \mathbb{R}$ olsun. $|x|^{-a}$ fonksiyonu $B(0, 1)$ birim yuvarı üzerinde ancak ve ancak $a < n$ ise integrallenebilirdir ve bu durumda integrali $\frac{n \omega_n}{n - a}$ olur. $\{ |x| > 1 \}$ kümesinde ancak ve ancak $a > n$ ise integrallenebilirdir ve bu durumda integrali $\frac{n \omega_n}{a - n}$ olur.
:::

::: proof
@eq:cvar-radial gereğince yuvar üzerindeki integral $n \omega_n \int_0^1 r^{n - 1 - a} \, dr$ olur ve bu, ancak ve ancak $n - 1 - a > -1$ ise sonludur. $\{ |x| > 1 \}$ üzerindeki integral $n \omega_n \int_1^\infty r^{n - 1 - a} \, dr$ olur ve ancak ve ancak $n - 1 - a < -1$ ise sonludur.
:::

Yani $|x|^{-1}$ düzlemde $0$ yakınında integrallenebilirdir ama doğruda değildir. $0$ yakınında ne kadar çok yer varsa, integrallenebilir bir fonksiyon orada o kadar büyük bir tekillik taşıyabilir.

::: check chk:cvar-polar
1. Yarıçapı $R$ olan dairenin alanını bulmak için @eq:cvar-polar-plane eşitliğini kullanın.
2. Hangi $a$ değerleri için $|x|^{-a}$, bütün $\mathbb{R}^n$ üzerinde integrallenebilirdir?
3. $A = \{ \xi \in S^{n-1} : \xi_n > 0 \}$ yarım küresi için $\sigma(A)$ değerini bulun.
:::
