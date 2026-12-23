---
title: "Distribüsyonlar"
source: content/N7-functional-analysis/12-schwartz-distributions/05-lcvx-distributions.md
source_hash: "29beb8a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fonksiyonların, ölçülerin, deltanın ve $1/x$'in esas değerinin hepsi, test fonksiyonları üzerinde, her kompakt küme üzerinde bir sınırı olan doğrusal dönüşümler verir.

::: definition def:lcvx-distribution (Distribüsyon)
$\Omega$ üzerinde bir **Schwartz distribüsyonu** (Schwartz distribution), $C_c^\infty(\Omega)$ üzerinde aşağıdaki özelliği taşıyan bir $u$ doğrusal fonksiyonelidir. Her kompakt $K \subseteq \Omega$ kümesi için, şu eşitsizliği sağlayan bir $C$ sabiti ve bir $m \ge 0$ tam sayısı vardır:
$$ |\langle u, \varphi \rangle| \le C \, p_m(\varphi) \qquad (\varphi \in \mathcal{D}_K) . $$ {#eq:lcvx-distribution-bound}
Burada $\langle u, \varphi \rangle$, $u$'nun $\varphi$'deki değeridir ve $p_m$, @eq:lcvx-pm normudur. $\Omega$ üzerindeki distribüsyonlar $\mathcal{D}'(\Omega)$ vektör uzayını oluşturur.
:::

::: lean def:lcvx-distribution
:::

@prop:lcvx-continuity gereğince bu sınır, $u$'nun her $\mathcal{D}_K$ Fréchet uzayı üzerinde sürekli olduğunu söyler. Buna denk olarak, $\mathcal{D}(\Omega)$'da $\varphi_j \to \varphi$ olan her dizi için $\langle u, \varphi_j \rangle \to \langle u, \varphi \rangle$ olur. Gerçekten, sınır $K$ üzerinde bozulursa $|\langle u, \varphi_m \rangle| > m \, p_m(\varphi_m)$ olan $\varphi_m \in \mathcal{D}_K$'ler vardır. O zaman $\theta_m = \varphi_m / (m \, p_m(\varphi_m))$ için, $k \le m$ iken $p_k(\theta_m) \le 1/m$, dolayısıyla $\theta_m \to 0$ olur, oysa $|\langle u, \theta_m \rangle| > 1$'dir.

## Fonksiyonlar ve ölçüler

$g \in L^1_{\mathrm{loc}}(\Omega)$ olsun, yani $g$, $\Omega$'nın her kompakt alt kümesi üzerinde integrallenebilir olsun. O zaman
$$ \langle u_g, \varphi \rangle = \int_\Omega g(x) \, \varphi(x) \, dx $$
bir distribüsyon tanımlar ve $\mathcal{D}_K$ üzerinde $|\langle u_g, \varphi \rangle| \le \big( \int_K |g| \big) \, p_0(\varphi)$ olur. Sıradaki önerme gereğince $u_g$, $g$'yi belirler, bu yüzden $u_g$ yerine $g$ yazarız. $K_j$, @thm:lcvx-mollifier-density teoreminin ispatındaki gibi olsun.

::: proposition prop:lcvx-function-determined (Distribüsyon, fonksiyonu belirler)
$g \in L^1_{\mathrm{loc}}(\Omega)$ olsun ve her $\varphi \in C_c^\infty(\Omega)$ için $\int g \varphi \, dx = 0$ olsun. O zaman hemen her yerde $g = 0$'dır. Demek ki $u_{g_1} = u_{g_2}$ olması, ancak ve ancak hemen her yerde $g_1 = g_2$ ise geçerlidir.
:::

::: proof
$j$'yi sabitleyin, $0$ ile genişletilmiş olarak $G = g \, \mathbf{1}_{K_{j+1}}$ olsun ve $0 < \varepsilon \le 1/(j (j + 1))$ olsun. $x \in K_j$ için $B(x, \varepsilon)$ yuvarı $K_{j+1}$ içindedir ve $y \mapsto \rho_\varepsilon(x - y)$, $\Omega$ üzerinde bir test fonksiyonudur. Buradan şu çıkar:
$$ G * \rho_\varepsilon(x) = \int g(y) \, \rho_\varepsilon(x - y) \, dy = 0 . $$
@prop:ldiff-approximate-identity gereğince hemen her $x \in K_j$ için $G * \rho_\varepsilon(x) \to G(x) = g(x)$ olur. Demek ki $K_j$ üzerinde ve $K_j$'lerin birleşimi olan $\Omega$ üzerinde hemen her yerde $g = 0$'dır.
:::

::: lean prop:lcvx-function-determined
:::

$a \in \Omega$ için $\delta_a$ **Dirac delta distribüsyonu** (Dirac delta distribution) şudur:
$$ \langle \delta_a , \varphi \rangle = \varphi(a) , $$
ve $|\langle \delta_a, \varphi \rangle| \le p_0(\varphi)$ olur. $\delta_0$ yerine $\delta$ yazarız. Bu, N6'nın Dirac ölçüsünün test fonksiyonları üzerindeki etkisidir ve bir fonksiyon değildir. Bir $g \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ her $\varphi$ için $\int g \varphi \, dx = \varphi(0)$ eşitliğini sağlasaydı, $\mathbb{R}^n \setminus \{0\}$ üzerinde @prop:lcvx-function-determined hemen her yerde $g = 0$ ve sonra $\psi(0) = 0$ verirdi; bu yanlıştır.

$\Omega$ üzerinde bir $\mu$ Radon ölçüsü (@def:rmk-radon), $|\langle \mu, \varphi \rangle| \le \mu(K) \, p_0(\varphi)$ olmak üzere $\langle \mu, \varphi \rangle = \int \varphi \, d\mu$ distribüsyonunu verir. Aynı distribüsyonu veren iki Radon ölçüsü, @thm:lcvx-mollifier-density teoreminin 3. maddesi gereğince $C_c(\Omega)$ üzerinde aynıdır, dolayısıyla @thm:rmk-riesz gereğince eşittir.

## 1/x'in esas değeri

$1/x$ fonksiyonu $0$'ın yakınında integrallenebilir değildir, ama tek fonksiyon olmasından gelen simetrisi bir distribüsyon verir.

::: proposition prop:lcvx-principal-value (1/x'in esas değeri)
$\varphi \in C_c^\infty(\mathbb{R})$ olsun ve desteği $[-R, R]$ içinde olsun. Şu limit
$$ \Big\langle \operatorname{pv} \frac{1}{x} , \varphi \Big\rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx $$ {#eq:lcvx-pv}
vardır, $\int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$'e eşittir ve mutlak değeri en çok $2 R \sup |\varphi'|$'dür. Demek ki @eq:lcvx-pv, $\mathbb{R}$ üzerinde bir distribüsyon tanımlar.
:::

::: proof
$(-\infty, -\varepsilon]$ üzerinde $x \mapsto -x$ değişken değişikliği şunu verir:
$$ \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_\varepsilon^R \frac{\varphi(x) - \varphi(-x)}{x} \, dx . $$
Ortalama değer teoremi gereğince $|\varphi(x) - \varphi(-x)| \le 2 x \sup |\varphi'|$'dür. Demek ki integrand $2 \sup |\varphi'|$ ile sınırlıdır ve limit, belirtilen sınırla birlikte vardır; bu sınır, $C = 2 R$ ve $m = 1$ ile @eq:lcvx-distribution-bound sınırıdır.
:::

::: lean prop:lcvx-principal-value
:::

Bu distribüsyona **1/x'in esas değeri** (principal value of 1/x) denir. @fig:lcvx-principal-value içindeki resim düşünceyi gösteriyor: boşluğun yakınında, iki yandaki büyük değerler birbirini neredeyse götürür.

::: figure fig:lcvx-principal-value {fig=n7-lcvx-principal-value width=0.95}
Solda: $\varepsilon = 0.2$ için, $(-\varepsilon, \varepsilon)$ aralığı çıkarılmış olarak $1/x$'in grafiği. Sağda: $\varphi(0) \ne 0$ olan bir $\varphi$ test fonksiyonu için $\varphi(x)/x$ değerleri. Boşluğun iki yanındaki boyalı alanların işaretleri zıttır.
:::

## Bir distribüsyonun mertebesi

@eq:lcvx-distribution-bound sınırında $m$ tam sayısı $K$'ye bağlı olabilir. Sınır, $C$ sabiti $K$'ye bağlı olmak üzere, her $K$ üzerinde bu $m$ ile geçerliyse distribüsyonun mertebesi en çok $m$'dir. Böyle en küçük $m$'ye ya da $\infty$'a **distribüsyonun mertebesi** (order of a distribution) denir. $1/x$'in esas değerinin mertebesi en çok $1$'dir.

Kompakt bir $K \subseteq \Omega$ ve $K_{2 s} \subseteq \Omega$ olan bir $s > 0$ için $\chi = \mathbf{1}_{K_s} * \rho_s$ fonksiyonu, @thm:lcvx-mollifier-density teoreminin 1. maddesi gereğince, $0 \le \chi \le 1$ olan, $K$ üzerinde $\chi = 1$ olan ve desteği $K_{2 s}$ içinde kalan bir test fonksiyonudur. Ona kesme fonksiyonu deriz.

::: proposition prop:lcvx-order (Mertebesi 0 ve sonsuz olan distribüsyonlar)
1. $L^1_{\mathrm{loc}}(\Omega)$'daki bir fonksiyonun, bir Radon ölçüsünün ya da bir $\delta_a$ deltasının distribüsyonunun mertebesi $0$'dır.
2. $\mathbb{R}$ üzerindeki $\langle u, \varphi \rangle = \sum_{k \ge 1} \varphi^{(k)}(k)$ distribüsyonunun mertebesi sonsuzdur.
:::

::: proof
1\. madde yukarıdaki sınırlardır. 2\. maddede, $K \subseteq [-N, N]$ ise $\mathcal{D}_K$ üzerinde $|\langle u, \varphi \rangle| \le N \, p_N(\varphi)$ olur. $u$'nun mertebesinin en çok $m$ olduğunu ve $k = m + 1$ için $[k - 1, k + 1]$ üzerindeki sabitin $C$ olduğunu varsayın. $\chi$, $0$'ın yakınında $\chi = 1$ olan ve desteği $(-1, 1)$ içinde kalan bir kesme fonksiyonu olmak üzere $\theta(x) = \chi(x) \, x^k / k!$ olsun. $0 < r \le 1$ için $\varphi_r(x) = r^k \theta((x - k)/r)$ test fonksiyonunun desteği $(k - 1, k + 1)$ içindedir, dolayısıyla $\langle u, \varphi_r \rangle = \theta^{(k)}(0) = 1$ olur. $j \le m$ mertebeli türevleri $r^{k - j} \theta^{(j)}((x - k)/r)$'dir, dolayısıyla $p_m(\varphi_r) \le r \, p_m(\theta)$ olur. O zaman her $r$ için $1 \le C r \, p_m(\theta)$ olur; bu yanlıştır.
:::

::: lean prop:lcvx-order
:::

## Bir distribüsyonun desteği

Desteği $V$ içinde olan her $\varphi$ için $\langle u, \varphi \rangle = 0$ ise $u$ distribüsyonu açık $V \subseteq \Omega$ kümesi üzerinde sıfırdır. Bir $u$ için, $\operatorname{supp} u$ diye yazılan **distribüsyonun desteği** (support of a distribution), $\Omega$'nın, $u$'nun üzerinde sıfır olduğu hiçbir açık komşuluğu bulunmayan noktalarının kapalı kümesidir.

::: lemma lem:lcvx-local (Sıfır olmak yereldir)
$u \in \mathcal{D}'(\Omega)$, bir açık kümeler ailesinin her kümesi üzerinde sıfırsa birleşimleri üzerinde de sıfırdır. Özel olarak $u$, $\Omega \setminus \operatorname{supp} u$ üzerinde sıfırdır.
:::

::: proof
$\varphi$'nin $K$ desteği birleşimin içinde olsun. Her $x \in K$'nin, ailenin bir kümesinin içinde olan bir $B(x, 2 r)$ yuvarı vardır ve sonlu sayıda $B(x_l, r_l)$ yuvarı $K$'yi örter. $\eta_l(y) = \psi((y - x_l)/r_l)$ test fonksiyonlarının destekleri ailenin kümelerinin içindedir ve $\eta = \sum_l \eta_l$, yuvarların $U$ birleşimi üzerinde pozitiftir. $U$ üzerinde $\varphi_l = \varphi \, \eta_l / \eta$ ve $\Omega \setminus K$ üzerinde $\varphi_l = 0$ olsun. Formüller $U \setminus K$ üzerinde aynı değeri verir, dolayısıyla $\varphi_l$ pürüzsüzdür. O zaman $\varphi = \sum_l \varphi_l$ ve $\langle u, \varphi_l \rangle = 0$ olur.
:::

::: lean lem:lcvx-local
:::

Sürekli bir $g$ için @prop:lcvx-function-determined, $u_g$'nin $V$ üzerinde ancak ve ancak $V$ üzerinde $g = 0$ ise sıfır olduğunu gösterir. Demek ki $\operatorname{supp} u_g = \operatorname{supp} g$ olur.

::: proposition prop:lcvx-point-support (Desteği bir nokta olan distribüsyonlar) {lean="none: the proof needs the Taylor formula in several variables with bounds for all the derivatives of the remainder, which Mathlib does not have"}
$u \in \mathcal{D}'(\mathbb{R}^n)$ ve $\operatorname{supp} u \subseteq \{0\}$ olsun. O zaman şu eşitliği sağlayan bir $m$ ve $c_\alpha$ sabitleri vardır:
$$ \langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0) \qquad (\varphi \in C_c^\infty(\mathbb{R}^n)) . $$
:::

::: proof
$C$ ve $m$, $K = \overline{B}(0, 1)$ için @eq:lcvx-distribution-bound sınırının sabitleri olsun. $B(0, \frac12)$ üzerinde $\chi = 1$ olan ve desteği $K$ içinde kalan bir $\chi$ kesme fonksiyonu alın ve $0 < r \le 1$ için $\chi_r(x) = \chi(x/r)$ olsun.

Önce her $|\alpha| \le m$ için $\partial^\alpha \varphi(0) = 0$ olsun. @lem:lcvx-local gereğince $\langle u, (1 - \chi_r) \varphi \rangle = 0$'dır. Buradan $|\langle u, \varphi \rangle| = |\langle u, \chi_r \varphi \rangle| \le C \, p_m(\chi_r \varphi)$ çıkar. $|\beta| \le m$ için Leibniz kuralı $\partial^\beta (\chi_r \varphi)$'yi, $|x| > r$ için sıfır olan $\partial^{\beta - \gamma} \chi_r \, \partial^\gamma \varphi$ terimlerinin bir toplamı olarak yazar. Burada $|\partial^{\beta - \gamma} \chi_r| \le r^{-|\beta - \gamma|} p_m(\chi)$'dir. $\partial^\gamma \varphi$'nin mertebesi en çok $m - |\gamma|$ olan türevleri $0$'da sıfırdır. Gerçek ve sanal kısımlar için $m - |\gamma|$ mertebeli Taylor formülü (@thm:taylor-higher-order-rn), ya da $|\gamma| = m$ ise ortalama değer teoremi, $|x| \le 1$ için $|\partial^\gamma \varphi(x)| \le A |x|^{m + 1 - |\gamma|}$ verir; burada $A$; $n$, $m$ ve $p_{m+1}(\varphi)$'ye bağlıdır. Demek ki her terim en çok $r^{m + 1 - |\beta|} \le r$'nin bir sabit katıdır. Buradan $r \to 0$ iken $p_m(\chi_r \varphi) \to 0$ ve $\langle u, \varphi \rangle = 0$ çıkar.

Genel bir $\varphi$ için bunu $\varphi - \chi \sum_{|\alpha| \le m} \partial^\alpha \varphi(0) \, x^\alpha / \alpha!$'e uygulayın. Demek ki $c_\alpha = \langle u, \chi x^\alpha \rangle / \alpha!$ ile $\langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0)$ olur.
:::

## Bilgisayarda eşleşme

Bilgisayarda eşleşmeyi kuadratürle hesaplarız. Esas değer için, @prop:lcvx-principal-value önermesinin tekil noktası olmayan simetrik biçimini kullanırız.

::: algorithm alg:lcvx-pairing (Bir distribüsyonun bir test fonksiyonuyla eşleşmesi)
1. girdi: desteği $[-R, R]$ içinde olan bir $\varphi$ test fonksiyonu, alt aralıkların $N$ sayısı ve bir distribüsyon: bir $g$ yoğunluğu, bir $c \, \delta_a$ nokta kütlesi ya da $\operatorname{pv} \frac{1}{x}$
2. bir nokta kütlesi için $c \, \varphi(a)$'yı döndürün
3. bir yoğunluk için $h = 2 R / N$ ve $x_i = -R + (i + \frac12) h$ olsun ve $h \sum_{i < N} g(x_i) \varphi(x_i)$'yi döndürün
4. esas değer için $h = R/N$ ve $x_i = (i + \frac12) h$ olsun ve $h \sum_{i < N} (\varphi(x_i) - \varphi(-x_i)) / x_i$'yi döndürün
:::

```go file=examples/N7/distrib/distrib.go region=pairing
switch d.Kind {
case Point:
    return d.C * phi(d.A)
case Density:
    h := 2 * r / float64(n)
    s := 0.0
    for i := range n {
        x := -r + (float64(i)+0.5)*h
        s += d.G(x) * phi(x)
    }
    return h * s
default:
    h := r / float64(n)
    s := 0.0
    for i := range n {
        x := (float64(i) + 0.5) * h
        s += (phi(x) - phi(-x)) / x
    }
    return h * s
}
```

4\. adımda orta noktalar pozitiftir, dolayısıyla oran hiçbir zaman $x = 0$'da alınmaz.

::: check chk:lcvx-distributions
1. $\varphi \mapsto \varphi'(0)^2$ bir distribüsyon mudur? $\varphi \mapsto \int_0^1 \varphi'(x) \, dx$ bir distribüsyon mudur?
2. $\varphi \mapsto \int_0^1 \varphi(x) \, dx + \varphi(3)$ distribüsyonunun desteğini bulun.
3. Çift bir $\varphi$ test fonksiyonu için $\langle \operatorname{pv} \frac1x, \varphi \rangle$'yi hesaplayın.
:::
