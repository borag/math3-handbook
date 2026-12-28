---
title: "Ilımlı distribüsyonlar uzayı"
source: content/N8-fourier-analysis/08-tempered-distributions/02-tdis-definition.md
source_hash: "e7eb1bf4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{S}(\mathbb{R}^n)$ üzerindeki bir fonksiyonel, ancak test fonksiyonundaki küçük değişiklikler değerini az değiştiriyorsa işe yarar. Küçük değişikliğin ne olduğunu @eq:ftr-seminorm içindeki $\lVert \varphi \rVert_{\alpha, \beta} = \sup |x^\alpha \partial^\beta \varphi|$ Schwartz yarı normları söyler. Bir $N \ge 0$ tam sayısı için bunlardan sonlu sayıda olanını şurada toplarız:
$$ q_N(\varphi) = \sum_{|\alpha| \le N, \, |\beta| \le N} \lVert \varphi \rVert_{\alpha, \beta} . $$ {#eq:tdis-qn}
O zaman $q_0 \le q_1 \le q_2 \le \cdots$ olur ve $\mathcal{S}(\mathbb{R}^n)$'de $\varphi_k \to \varphi$ olması, ancak ve ancak her $N$ için $q_N(\varphi_k - \varphi) \to 0$ ise geçerlidir. $(1 + |x|^2)^m$, $|\alpha| \le m$ olan $x^{2\alpha}$ tek terimlilerinin katlarının bir toplamı olduğundan, şu eşitsizliği sağlayan $C_m$ sabitleri vardır:
$$ (1 + |x|^2)^m \, |\partial^\beta \varphi(x)| \le C_m \, q_N(\varphi) , \qquad N \ge \max(2m, |\beta|) . $$ {#eq:tdis-weight}

## Tanım

Kısım 8.1'in iki fonksiyonelinin de tek bir $q_N$ ile bir sınırı vardır. Delta için $|\varphi(0)| \le \sup |\varphi| = q_0(\varphi)$'dir. $\mathbb{R}$ üzerindeki $1$ sabiti için, $m = 1$ ile @eq:tdis-weight şunu verir: $\big| \int \varphi \big| \le C_1 q_2(\varphi) \int \frac{dx}{1 + x^2} = \pi C_1 q_2(\varphi)$.

::: definition def:tdis-tempered (Ilımlı distribüsyon)
$\mathbb{R}^n$ üzerinde bir **ılımlı distribüsyon** (tempered distribution), şu eşitsizliği sağlayan bir $C$ sabiti ve bir $N \ge 0$ tam sayısı bulunan bir $T : \mathcal{S}(\mathbb{R}^n) \to \mathbb{C}$ doğrusal fonksiyonelidir:
$$ |T(\varphi)| \le C \, q_N(\varphi) \qquad \text{şu fonksiyonların her biri için: } \varphi \in \mathcal{S}(\mathbb{R}^n) . $$ {#eq:tdis-bound}
$\mathbb{R}^n$ üzerindeki ılımlı distribüsyonlar $\mathcal{S}'(\mathbb{R}^n)$ vektör uzayını oluşturur.
:::

::: lean def:tdis-tempered
:::

Bu sınır süreklilikle aynı şeydir: $\mathcal{S}(\mathbb{R}^n)$ üzerindeki bir $T$ doğrusal fonksiyoneli, ancak ve ancak $\mathcal{S}(\mathbb{R}^n)$'de $\varphi_k \to \varphi$ olması $T(\varphi_k) \to T(\varphi)$ olmasını gerektiriyorsa ılımlıdır. @eq:tdis-bound geçerliyse $|T(\varphi_k) - T(\varphi)| \le C q_N(\varphi_k - \varphi) \to 0$ olur. Sınır her $C = N = k$ çifti için bozuluyorsa $|T(\varphi_k)| > k \, q_k(\varphi_k)$ olan $\varphi_k$'ler vardır. O zaman $q_k(\varphi_k) > 0$'dır ve $\theta_k = \varphi_k / (k \, q_k(\varphi_k))$ için, $k \ge N$ iken $q_N(\theta_k) \le \frac1k$ olur. Demek ki $\theta_k \to 0$ olur, oysa $|T(\theta_k)| > 1$'dir.

## Ilımlı distribüsyonlar birer distribüsyondur

$\mathbb{R}^n$ üzerinde, @def:lcvx-distribution anlamında bir distribüsyon, $C_c^\infty(\mathbb{R}^n)$ üzerinde, her kompakt $K$ kümesi üzerinde bir sınırı olan bir $u$ doğrusal fonksiyonelidir. Desteği $K$ içinde olan $\varphi$'ler için $|u(\varphi)|$, en çok bir $p_m(\varphi) = \max_{|\beta| \le m} \sup |\partial^\beta \varphi|$ normunun bir sabit katıdır. Burada sabit ve $m$, $K$'ye bağlı olabilir.

::: lemma lem:tdis-dense (Test fonksiyonları yoğundur) {lean="none: Mathlib has no density of test functions in the Schwartz space"}
$\chi \in C_c^\infty(\mathbb{R}^n)$, birim yuvar üzerinde $\chi = 1$ olan bir fonksiyon ve $\varphi \in \mathcal{S}(\mathbb{R}^n)$ olsun. O zaman $\varphi_R(x) = \chi(x/R) \, \varphi(x)$, $R \to \infty$ iken $\mathcal{S}(\mathbb{R}^n)$'de $\varphi$'ye yakınsar.
:::

::: proof
$R \ge 1$ olsun. Leibniz kuralı gereğince $\partial^\beta (\varphi_R - \varphi)$; $(\chi(x/R) - 1) \, \partial^\beta \varphi$ ile, $0 \ne \gamma \le \beta$ olan $c \, R^{-|\gamma|} (\partial^\gamma \chi)(x/R) \, \partial^{\beta - \gamma} \varphi$ terimlerinin sonlu bir toplamının toplamıdır. Bütün bu terimler $|x| < R$ için sıfırdır ve birinci çarpanları bir sabitle sınırlıdır. $|x| \ge R$ için $1 \le |x|^2 / R^2$'dir. Demek ki $|x^\alpha \partial^\beta (\varphi_R - \varphi)(x)|$ en çok $\frac{C}{R^2} \sum_{\gamma \le \beta} |x|^2 |x^\alpha \, \partial^{\gamma} \varphi(x)|$'tir; bu da $N = |\alpha| + |\beta| + 2$ ile en çok $\frac{C'}{R^2} \, q_N(\varphi)$'dir.
:::

$T$, @eq:tdis-bound sınırıyla ılımlı olsun ve $K$, yarıçapı $R \ge 1$ olan yuvarın içinde olsun. Desteği $K$ içinde olan bir $\varphi \in C_c^\infty(\mathbb{R}^n)$ için, $|\alpha|, |\beta| \le N$ olduğunda $|x^\alpha \partial^\beta \varphi| \le R^N p_N(\varphi)$ olur. Demek ki $|T(\varphi)| \le C' R^N p_N(\varphi)$'dir ve $T$'nin $C_c^\infty(\mathbb{R}^n)$'ye kısıtlaması bir distribüsyondur. Kısıtlama hiçbir şey kaybettirmez: $C_c^\infty(\mathbb{R}^n)$ üzerinde $T_1 = T_2$ ise, @lem:tdis-dense gereğince her $\varphi \in \mathcal{S}(\mathbb{R}^n)$ için $T_1(\varphi) = \lim T_1(\varphi_R) = \lim T_2(\varphi_R) = T_2(\varphi)$ olur. Demek ki $\mathcal{S}'(\mathbb{R}^n)$, bütün distribüsyonların $\mathcal{D}'(\mathbb{R}^n)$ uzayının bir alt uzayıdır; N7'nin haber verdiği daha küçük sınıf budur. Test fonksiyonlarında kapsama ters yöndedir: $C_c^\infty(\mathbb{R}^n) \subset \mathcal{S}(\mathbb{R}^n)$. Daha çok test fonksiyonu, daha az fonksiyonel demektir (@fig:tdis-classes).

::: figure fig:tdis-classes {fig=n8-tdis-classes width=0.9}
Solda: $C_c^\infty$ test fonksiyonları, $e^{-\pi x^2}$ Gauss fonksiyonunu da içeren $\mathcal{S}$ Schwartz uzayının içindedir. Sağda: fonksiyoneller ters yönde iç içedir. Her ılımlı distribüsyon bir distribüsyondur; $e^x$ ise ılımlı olmayan bir distribüsyondur.
:::

## Örnekler

Her $\varphi \in \mathcal{S}(\mathbb{R}^n)$ için $g \varphi$ integrallenebilir olan ölçülebilir bir $g$ fonksiyonu şu fonksiyoneli verir:
$$ T_g(\varphi) = \int_{\mathbb{R}^n} g(x) \, \varphi(x) \, dx . $$ {#eq:tdis-function}

::: proposition prop:tdis-examples (Fonksiyonlar, ölçüler ve esas değer) {lean="none: this library has only the delta and the functions of `L^p`, not the general measures and the principal value"}
Aşağıdakiler ılımlı distribüsyonlardır.

1. Bir $m$ için $(1 + |x|^2)^{-m} g$ integrallenebilir olan, ölçülebilir bir $g$ için $T_g$. $1 \le p \le \infty$ olmak üzere her $g \in L^p(\mathbb{R}^n)$ böyledir. $T_{g_1} = T_{g_2}$ ise hemen her yerde $g_1 = g_2$'dir.
2. Bir $m$ için $\int (1 + |x|^2)^{-m} \, d\mu < \infty$ olan bir $\mu \ge 0$ Borel ölçüsü için $\mu(\varphi) = \int \varphi \, d\mu$. Her sonlu ölçü ve bir $a$ noktasındaki $\delta_a(\varphi) = \varphi(a)$ deltası böyledir.
3. $\mathbb{R}$ üzerinde, $\varphi$'yi $\lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$'e götüren $\operatorname{pv} \frac1x$ esas değeri.
:::

::: proof
Madde 1 ve 2. $\beta = 0$ ile @eq:tdis-weight gereğince $\int |g \varphi| \le C_m \, q_{2m}(\varphi) \int (1 + |x|^2)^{-m} |g| \, dx$ olur. $\mu$ için sınır, $|g| \, dx$ yerine $d\mu$ ile aynıdır. $g \in L^p$ ise $2m > n$ alın. O zaman $(1 + |x|^2)^{-m}$ sınırlıdır ve kutupsal koordinatlar (@thm:cvar-polar) gereğince integrallenebilirdir, dolayısıyla $L^{p'}$'dedir ve Hölder eşitsizliği (@thm:lsp-holder) uygulanır.

$T_{g_1} = T_{g_2}$ ve $g = g_1 - g_2$ olsun. O zaman $g$ her yuvar üzerinde integrallenebilirdir ve her $\varphi \in C_c^\infty(\mathbb{R}^n)$ için $\int g \varphi = 0$'dır. @lem:tdis-dense lemmasındaki gibi bir $\chi$ için, integrallenebilir $f = \chi(\cdot/R) \, g$ fonksiyonu bütün $x$'ler ve her $\rho_\varepsilon$ yumuşatıcısı (@def:lsp-mollifier) için $\int f(y) \, \rho_\varepsilon(x - y) \, dy = 0$ eşitliğini sağlar. Bu evrişimler @prop:lsp-mollify gereğince $L^1$'de $f$'ye yakınsar. Demek ki hemen her yerde $f = 0$'dır ve her $R$ için, yarıçapı $R$ olan yuvar üzerinde hemen her yerde $g = 0$'dır.

Madde 3. $x \ge \varepsilon$ ve $x \le -\varepsilon$ üzerindeki iki integralin toplamı $\int_\varepsilon^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$'tir. Gerçek ve sanal kısımlara uygulanan ortalama değer teoremi gereğince integrandın mutlak değeri en çok $4 \sup |\varphi'|$'dür. $x \ge 1$ için en çok $\frac{2}{x^2} \sup |y \varphi(y)|$'dir. Demek ki limit vardır ve mutlak değeri en çok $4 \sup |\varphi'| + 2 \sup |y \varphi(y)| \le 4 q_1(\varphi)$'dir.
:::

1\. madde gereğince $T_g$ yerine $g$ yazabiliriz ve bundan sonra böyle yaparız. $\frac1x$ fonksiyonu $0$'ın yakınında integrallenebilir değildir, dolayısıyla onun yerini esas değer alır.

::: definition def:tdis-temperate-growth (Yavaş artma)
$\mathbb{R}^n$ üzerinde bir **yavaş artan fonksiyon** (function of temperate growth), her mertebeden türevi olan ve her $\beta$ çoklu indisi için şu eşitsizliği sağlayan $C$ ve $m$ sayıları bulunan bir $g : \mathbb{R}^n \to \mathbb{C}$ fonksiyonudur:
$$ |\partial^\beta g(x)| \le C \, (1 + |x|^2)^m \qquad \text{her nokta için: } x . $$ {#eq:tdis-temperate}
:::

::: lean def:tdis-temperate-growth
:::

$C$ ve $m$ sayıları $\beta$'ya bağlı olabilir. Polinomlar yavaş artan fonksiyonlardır; $e^{2\pi i a \cdot x}$ ve gerçek $s$ için $(1 + |x|^2)^{s/2}$ de öyledir. $k$ mertebeli türevleri $|x|^k$ gibi büyüdüğü hâlde $e^{i\pi |x|^2}$ de öyledir. $\mathbb{R}$ üzerindeki $\sin(e^x)$ fonksiyonu pürüzsüz ve sınırlıdır, ama $e^x \cos(e^x)$ türevi bir polinomla sınırlı değildir. Demek ki yavaş artan bir fonksiyon değildir. @prop:tdis-examples önermesinin 1. maddesi gereğince her yavaş artan fonksiyon bir ılımlı distribüsyondur.

## Ilımlı olmayan bir distribüsyon

$e^x$ fonksiyonu sınırlı aralıklar üzerinde integrallenebilirdir, dolayısıyla $u(\varphi) = \int e^x \varphi(x) \, dx$, $\mathbb{R}$ üzerinde bir distribüsyondur. $C_c^\infty(\mathbb{R})$ üzerinde $u$ ile çakışan hiçbir ılımlı distribüsyon olmadığını gösteriyoruz. $u$'nun ılımlı bir genişlemesi integralle verilmek zorunda değildir. Bu yüzden $C_c^\infty(\mathbb{R})$'de, her @eq:tdis-bound sınırını bozan test fonksiyonları gerekir.

$\psi \in C_c^\infty(\mathbb{R})$; $\psi \ge 0$, $\psi \ne 0$ ve desteği $[0, 1]$ içinde olacak biçimde alınsın ve $k = 1, 2, \dots$ için $\varphi_k(x) = e^{-k/2} \psi(x - k)$ olsun. Destek üzerinde $|x| \le k + 1$'dir, dolayısıyla her $N$ için $q_N(\varphi_k) \le C_N e^{-k/2} (k + 1)^N \to 0$ olur. Demek ki $\mathcal{S}(\mathbb{R})$'de $\varphi_k \to 0$ olur. Ama şu geçerlidir:
$$ u(\varphi_k) = e^{-k/2} \int e^x \psi(x - k) \, dx = e^{k/2} \int_0^1 e^x \psi(x) \, dx \to \infty . $$ {#eq:tdis-not-tempered}
$C_c^\infty(\mathbb{R})$ üzerinde $T = u$ olan ılımlı bir $T$ için $T(\varphi_k) \to 0$ olurdu. @fig:tdis-not-tempered içindeki resim, $\int_0^1 e^x \psi = 0.6389$ olan, $(0, 1)$ üzerinde $\psi(x) = e^{4 - 1/(x(1 - x))}$ durumunu gösteriyor. $k = 2, 4, 6, 8$ için $u(\varphi_k)$ değerleri $1.7367$, $4.7207$, $12.8323$ ve $34.8818$'dir.

::: figure fig:tdis-not-tempered {fig=n8-tdis-not-tempered width=0.95}
Solda: $k = 0, \dots, 4$ için, yükseklikleri $e^{-k/2}$ olan $\varphi_k(x) = e^{-k/2} \psi(x - k)$ test fonksiyonları. Sağda: $u(\varphi_k)$ alanları $e^{k/2}$ gibi büyüyen $e^x \varphi_k(x)$ çarpımları.
:::

Ilımlı olmamanın tek nedeni büyük değerler değildir ve büyüklük salınımla gizlenebilir. @exr:tdis-not-tempered, birçok noktada $e^x$ kadar büyük olduğu hâlde $e^x \cos(e^x)$'in ılımlı olduğunu gösterir.

::: check chk:tdis-definition
1. $\mathbb{R}$ üzerinde $T(\varphi) = \varphi'(2)$ için @eq:tdis-bound sınırındaki $C$ ve $N$'yi bulun.
2. $\log |x|$, $\mathbb{R}$ üzerinde bir ılımlı distribüsyon mudur?
3. $x \in \mathbb{R}$ için $e^{-x}$ yavaş artan bir fonksiyon mudur? $e^{ix^3}$ öyle midir?
:::
