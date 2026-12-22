---
title: "İşlemler"
source: content/N8-fourier-analysis/08-tempered-distributions/03-tdis-operations.md
source_hash: "e74c705e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İşaret fonksiyonunun türevi nedir? Türevlenebilir, polinom hızıyla büyüyen ve $g'$ türevi de aynı türden olan bir $g$ fonksiyonu için kısmi integrasyon $\int g' \varphi = -\int g \varphi'$ verir. Sağ taraf $g$'nin türevini gerektirmez. $g = \operatorname{sgn}$ için sağ taraf şudur:
$$ -\int_0^\infty \varphi'(x) \, dx + \int_{-\infty}^0 \varphi'(x) \, dx = 2 \varphi(0) . $$ {#eq:tdis-sign-derivative}
Demek ki $\operatorname{sgn}$'nin türevi $2\delta$ olmalıdır. $\mathcal{S}'(\mathbb{R}^n)$ üzerindeki bütün işlemler bu kalıptan gelir.

## İşlemi test fonksiyonuna taşımak

$A : \mathcal{S}(\mathbb{R}^n) \to \mathcal{S}(\mathbb{R}^n)$ doğrusal olsun ve her $N$ için, bütün $\varphi$'lerde $q_N(A\varphi) \le C q_M(\varphi)$ olacak biçimde $C$ ve $M$ bulunduğunu varsayın. $T$, $|T(\varphi)| \le C' q_N(\varphi)$ sınırıyla ılımlıysa $|T(A \varphi)| \le C C' q_M(\varphi)$ olur. Demek ki $\varphi \mapsto T(A\varphi)$ yine ılımlıdır. Dört $A$ dönüşümü kullanırız.

::: proposition prop:tdis-operations (Türevler, çarpımlar, ötelemeler, doğrusal dönüşümler) {lean="none: Mathlib has derivatives and products with functions of temperate growth, but not translations and linear changes of variables of tempered distributions"}
$T \in \mathcal{S}'(\mathbb{R}^n)$, $\beta$ bir çoklu indis, $g$ yavaş artan bir fonksiyon, $h \in \mathbb{R}^n$ ve $B$ tersinir bir gerçek $n \times n$ matrisi olsun. Aşağıdakiler ılımlı distribüsyonlardır.

1. $(\partial^\beta T)(\varphi) = (-1)^{|\beta|} \, T(\partial^\beta \varphi)$ olan $\partial^\beta T$ türevi.
2. $(g T)(\varphi) = T(g \varphi)$ olan $g T$ çarpımı.
3. $\varphi$'yi $T(\varphi(\cdot + h))$'ye götüren $T(\cdot - h)$ ötelemesi.
4. $\varphi$'yi $|\det B|^{-1} \, T(\varphi(B^{-1} \, \cdot))$'ye götüren $T(B \, \cdot)$ bileşkesi.

$T$, @prop:tdis-examples önermesinin 1. maddesindeki gibi bir $f$ fonksiyonuysa 2-4. maddeler $gf$, $f(x - h)$ ve $f(Bx)$ fonksiyonlarını verir. $f$ fonksiyonu $C^1$ ise ve $f$ ile $\partial_j f$ polinomlarla sınırlıysa 1. madde $\partial_j f$ fonksiyonunu verir. Ayrıca $\partial_j (g T) = (\partial_j g) \, T + g \, \partial_j T$ olur.
:::

::: proof
Sınırı her $A$ için kontrol ederiz. $\partial^\beta$ için $q_N(\partial^\beta \varphi) \le q_{N + |\beta|}(\varphi)$'dir. Çarpım için, Leibniz kuralı ve @eq:tdis-temperate, $|x^\alpha \partial^\beta(g \varphi)|$'yi $\gamma \le \beta$ olan $C (1 + |x|^2)^{m + |\alpha|} |\partial^\gamma \varphi|$ terimlerinin sonlu bir toplamıyla sınırlar; bunları da @eq:tdis-weight $C' q_M(\varphi)$ ile sınırlar. Öteleme için $x^\alpha = ((x + h) - h)^\alpha$, $x + h$'nin bir polinomudur. Demek ki $\varphi(\cdot + h)$'nin yarı normları $\varphi$'ninkilerle sınırlıdır. $B$ için sınırı zincir kuralı ve $|x| \le \lVert B \rVert \, |B^{-1} x|$ verir.

$T = f$ bir fonksiyonsa 2. madde @eq:tdis-function eşitliğidir, 3 ve 4. maddeler de değişken değişiklikleridir. 1\. maddede, $f \varphi$ ve onun $x_j$'ye göre türevi integrallenebilir olduğundan $\int \partial_j (f \varphi) \, dx = 0$'dır. Bu, $-\int f \, \partial_j \varphi = \int (\partial_j f) \, \varphi$ verir. Son olarak $(\partial_j (gT))(\varphi) = -T(g \, \partial_j \varphi) = -T(\partial_j(g \varphi)) + T((\partial_j g) \varphi)$ olur; bu, çarpım kuralıdır.
:::

$C_c^\infty(\mathbb{R}^n)$ üzerinde türev, @def:lcvx-derivative tanımındaki türevdir. @eq:tdis-sign-derivative gereğince $\mathcal{S}'(\mathbb{R})$'de $\operatorname{sgn}' = 2\delta$'dır. $\mathbb{R}$ üzerinde dört çarpım şunlardır:
$$ x \, \delta = 0 , \qquad x \, \delta' = -\delta , \qquad x \operatorname{pv} \tfrac1x = 1 , \qquad g \, \delta_a = g(a) \, \delta_a . $$ {#eq:tdis-products}
İkincisi için $(x \delta')(\varphi) = -(x\varphi)'(0) = -\varphi(0)$'dır. Üçüncüsü için $\operatorname{pv} \frac1x$'in $x \varphi$'deki değeri $\int_0^\infty (\varphi(x) + \varphi(-x)) \, dx = \int \varphi$'dir.

Yalnızca yavaş artan fonksiyonlarla çarpılabilir. @eq:tdis-products kurallarını sağlayan, birleşmeli ve değişmeli bir çarpım olsaydı $(\delta \cdot x) \cdot \operatorname{pv} \frac1x = 0$ olurdu, oysa $\delta \cdot (x \cdot \operatorname{pv} \frac1x) = \delta$ olurdu.

## Bir Schwartz fonksiyonuyla evrişim

Bir $f$ fonksiyonu ve $\varphi \in \mathcal{S}(\mathbb{R}^n)$ için evrişim $\int f(y) \varphi(x - y) \, dy$, yani $f$'nin $y \mapsto \varphi(x - y)$ test fonksiyonundaki değeridir. $T \in \mathcal{S}'(\mathbb{R}^n)$ için, N7'deki gibi, şöyle tanımlarız:
$$ (T * \varphi)(x) = T\big( \varphi(x - \cdot) \big) , \qquad x \in \mathbb{R}^n . $$ {#eq:tdis-convolution}
Örneğin $\delta_a * \varphi = \varphi(\cdot - a)$'dır. $\tilde \varphi(y) = \varphi(-y)$ yazarız.

::: proposition prop:tdis-convolution-smooth (Evrişim pürüzsüzdür) {lean="none: Mathlib has no convolution of a tempered distribution with a Schwartz function"}
$T \in \mathcal{S}'(\mathbb{R}^n)$ ve $\varphi \in \mathcal{S}(\mathbb{R}^n)$ olsun.

1. $T * \varphi$ fonksiyonunun her mertebeden türevi vardır ve bu fonksiyon yavaş artandır. Her $\beta$ için $\partial^\beta (T * \varphi) = T * \partial^\beta \varphi = (\partial^\beta T) * \varphi$ olur.
2. Bir ılımlı distribüsyon olarak, her $\psi \in \mathcal{S}(\mathbb{R}^n)$ için $(T * \varphi)(\psi) = T(\tilde \varphi * \psi)$ olur.
:::

::: proof
Madde 1. $\theta \in \mathcal{S}(\mathbb{R}^n)$ için $|T(\theta)| \le C q_N(\theta)$ olsun. $1 + |y| \le (1 + |x|)(1 + |x - y|)$ olduğundan $|\alpha| \le N$ için şu geçerlidir:
$$ |y^\alpha| \le (1 + |x|)^N (1 + |x - y|)^N . $$ {#eq:tdis-shift}
Buradan @eq:tdis-weight gereğince $q_N(\varphi(x - \cdot)) \le C' (1 + |x|)^N q_{2N}(\varphi)$ olur ve şu çıkar:
$$ |(T * \varphi)(x)| \le C'' \, (1 + |x|)^N q_{2N}(\varphi) . $$ {#eq:tdis-growth}
$e_j$ yönündeki türev için $0 < |t| \le 1$ olsun ve şöyle tanımlayalım:
$$ \theta_t(y) = \tfrac1t \big( \varphi(x + t e_j - y) - \varphi(x - y) \big) - \partial_j \varphi(x - y) . $$
Taylor formülü gereğince $|\partial^\gamma \theta_t(y)| \le 2|t| \, \sup_{|r| \le 1} |\partial_j^2 \partial^\gamma \varphi(x - y + r e_j)|$'dir. @eq:tdis-shift ile birlikte bu, $q_N(\theta_t) \le C''' |t| (1 + |x|)^N q_{2N + 2}(\varphi)$ verir ve sağ taraf $t$ ile birlikte $0$'a yakınsar. Demek ki $T(\theta_t) \to 0$ olur; bu, $\partial_j (T * \varphi)(x)$'in var olduğunu ve $(T * \partial_j \varphi)(x)$'e eşit olduğunu söyler. $\varphi$ yerine $\partial_j \varphi$ için @eq:tdis-growth gereğince ve mertebe üzerinden tümevarımla, bütün türevler vardır ve en çok $(1 + |x|)^N$ gibi büyür. Son olarak $\partial_{y_j} \big( \varphi(x - y) \big) = -(\partial_j \varphi)(x - y)$ eşitliği $(\partial_j T) * \varphi = T * \partial_j \varphi$ verir.

Madde 2. $T$'yi $\int T(\varphi(x - \cdot)) \, \psi(x) \, dx$ integralinin dışına taşımamız gerekir. $t > 0$ için $S_t$ şu olsun:
$$ S_t(y) = t^n \sum_{k \in \mathbb{Z}^n} \psi(t k) \, \varphi(t k - y) , $$
bu, $\int \psi(x) \varphi(x - y) \, dx = (\tilde \varphi * \psi)(y)$ için bir Riemann toplamıdır. Sabit $\alpha$ ve $\beta$ için $F_y(x) = y^\alpha \partial_y^\beta \big( \psi(x) \varphi(x - y) \big)$'yi ele alın. @eq:tdis-shift ve $\psi$'nin azalması gereğince $|F_y(x)|$ ve $|\nabla_x F_y(x)|$, $M$ sayısı $y$'den bağımsız olmak üzere, en çok $M (1 + |x|^2)^{-n}$'dir. Demek ki $S_t$'nin serisi her yarı normda yakınsar. Kenarı $t \le 1$ olan bir küp üzerinde $F_y$'nin değerleri arasındaki fark, en çok en büyük gradyanın $\sqrt n \, t$ katıdır. Küpler üzerinden toplam $\lVert S_t - \tilde \varphi * \psi \rVert_{\alpha, \beta} \le C M t$ verir. Buradan $\mathcal{S}(\mathbb{R}^n)$'de $S_t \to \tilde \varphi * \psi$ olur ve şu çıkar:
$$ T(\tilde \varphi * \psi) = \lim_{t \to 0} T(S_t) = \lim_{t \to 0} t^n \sum_k \psi(tk) \, (T * \varphi)(tk) = \int \psi \, (T * \varphi) \, dx . $$
Son adım geçerlidir, çünkü 1. madde gereğince $\psi \, (T * \varphi)$, $\mathcal{S}(\mathbb{R}^n)$'dedir.
:::

## Zayıf-yıldız yakınsama

Normlu bir uzayın dualinde olduğu gibi (@def:wtop-weak-star), $\mathcal{S}'(\mathbb{R}^n)$'nin zayıf-yıldız topolojisi, açık kümeleri şu kümelerin birleşimleri olan topolojidir:
$$ V(T; \varphi_1, \dots, \varphi_r; \varepsilon) = \{ S \in \mathcal{S}'(\mathbb{R}^n) : |S(\varphi_i) - T(\varphi_i)| < \varepsilon \text{, şu indisler için: } i = 1, \dots, r \} , $$ {#eq:tdis-weak-star}
burada $T \in \mathcal{S}'(\mathbb{R}^n)$, $\varphi_1, \dots, \varphi_r \in \mathcal{S}(\mathbb{R}^n)$ ve $\varepsilon > 0$'dır. Bir $T_k$ dizisi ya da ağı bu topolojide ancak ve ancak her $\varphi \in \mathcal{S}(\mathbb{R}^n)$ için $T_k(\varphi) \to T(\varphi)$ ise $T$'ye yakınsar. $\mathcal{S}'(\mathbb{R}^n)$'de $T_k \to T$ yazarız.

@eq:tdis-gauss-limit gereğince $\delta \to 0$ iken $\mathcal{S}'(\mathbb{R})$'de $G_\delta \to \delta_0$ olur. Riemann-Lebesgue lemması (@thm:ftr-riemann-lebesgue) gereğince, her fonksiyonun mutlak değeri $1$ olduğu hâlde, $k \to \infty$ iken $e^{2\pi i k x} \to 0$ olur. Hemen her yerde $g_k \to g$ ise ve @prop:tdis-examples önermesinin 1. maddesindeki gibi, $k$'ye bağlı olmayan bir $G$ ile $|g_k| \le G$ ise, baskın yakınsaklık gereğince $\mathcal{S}'(\mathbb{R}^n)$'de $g_k \to g$ olur.

@prop:tdis-operations önermesindeki işlemler limitleri korur: $T_k \to T$ ise her $\varphi$ için $T_k(A \varphi) \to T(A \varphi)$ olur. Demek ki her zaman $\partial^\beta T_k \to \partial^\beta T$'dir. Fonksiyonlarda $g_k$'nin yakınsaması $g_k'$ hakkında hiçbir şey söylemez. $\mathcal{S}'$'de ise söyler.

::: check chk:tdis-operations
1. $\mathbb{R}$ üzerinde $x^2 \delta''$'yü hesaplayın.
2. $t > 0$ için, $\mathbb{R}^n$ üzerindeki $\delta(t \, \cdot)$ bileşkesinin $t^{-n} \delta$ olduğunu gösterin.
3. $T = 1$ için, bir de $\mathbb{R}$ üzerinde $T = x$ için $T * \varphi$ nedir?
:::
