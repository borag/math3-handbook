---
title: Bir üstel ailede koşullu dağılımlar
source: content/P7-mathematical-statistics/01-models-sufficiency/08-smod-conditional.md
source_hash: "ae047043"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sık sık bizi bir sayı ilgilendirir, parametrenin geri kalanı ise işi zorlaştırır. Bir üstel ailede koşullama geri kalanı ortadan kaldırır.

::: theorem thm:smod-conditional-family (Koşullama bir parametreyi kaldırır) {lean="none: Mathlib has no exponential families"}
$\{P_{\theta,\zeta} : (\theta, \zeta) \in \Omega\}$, $\emptyset \ne \Omega \subseteq \mathbb{R} \times \mathbb{R}^k$ olmak üzere, yoğunlukları şunlar olan bir üstel aile olsun:
$$ \exp\big( \theta \, U(x) + \langle \zeta, T(x) \rangle - A(\theta, \zeta) \big) \, h(x) , \qquad U \colon \mathcal{X} \to \mathbb{R} , \quad T \colon \mathcal{X} \to \mathbb{R}^k . $$
$(\theta_0, \zeta_0) \in \Omega$ noktasını sabitleyin, $\Theta_1$, $\Omega$'da görülen bütün $\theta$'ların kümesi olsun ve $\lambda(t, \cdot)$, $U$'nun $P_{\theta_0, \zeta_0}$ altında $T$ verildiğinde düzenli bir koşullu dağılımı olsun. $m_\theta(t) = \int e^{(\theta - \theta_0) u} \, \lambda(t, du)$ alın.

1. Öyle bir $N \subset \mathbb{R}^k$ kümesi vardır ki $T \in N$ model için sıfır kümesidir ve bütün $\theta \in \Theta_1$ ile bütün $t \notin N$ için $m_\theta(t) < \infty$ olur. Her $\theta \in \Theta_1$ ve $(\theta, \zeta) \in \Omega$ olan her $\zeta$ için $U$'nun $T = t$ verildiğinde koşullu dağılımı, $t \notin N$ için şudur:
$$ \kappa_\theta(t, du) = \frac{e^{(\theta - \theta_0) u}}{m_\theta(t)} \, \lambda(t, du) . $$ {#eq:smod-conditional}
Bu, $\theta$'ya göre, $\zeta$'yı içermeyen bir üstel ailedir.
2. Her sabit $\theta \in \Theta_1$ için $T$'nin $P_{\theta,\zeta}$ altındaki dağılımları, doğal parametresi $\zeta$ olan bir üstel aile oluşturur.
:::

::: proof
$P_{\theta_0, \zeta_0}$ için $P_0$, $T$'nin onun altındaki dağılımı için $P_0^T$ yazın. $\lambda$ çekirdeği @thm:cexp-regular-exists gereğince vardır. $(\theta, \zeta) \in \Omega$ için yoğunlukların oranı, bir $c > 0$ sabitiyle $\frac{dP_{\theta,\zeta}}{dP_0} = c \, e^{(\theta - \theta_0) U + \langle \zeta - \zeta_0, T \rangle}$'dir. @thm:cexp-disintegration gereğince $B \subseteq \mathbb{R}$ ve $C \subseteq \mathbb{R}^k$ Borel kümeleri için şu geçerlidir:
$$ P_{\theta,\zeta}(U \in B, \, T \in C) = \int_C c \, e^{\langle \zeta - \zeta_0, t \rangle} \Big( \int_B e^{(\theta - \theta_0) u} \, \lambda(t, du) \Big) P_0^T(dt) . $$ {#eq:smod-joint-law}
$B = \mathbb{R}$ için bu, $T$'nin dağılımının $P_0^T$'ye göre yoğunluğunun $c \, e^{\langle \zeta - \zeta_0, t \rangle} m_\theta(t)$ olduğunu söyler; bu, 2. maddedir. İntegrali $1$'dir, dolayısıyla $P_0^T$'ye göre hemen her $t$ için $m_\theta(t) < \infty$ olur.

Sıfır kümesi hâlâ $\theta$'ya bağlı olabilir. Her $t$ için $\{\theta : m_\theta(t) < \infty\}$ kümesi, $\lambda(t, \cdot)$ ölçüsü için @prop:smod-natural-space gereğince bir aralıktır. $\Theta_1$'in her noktası $D$'de ya da $D$'nin iki noktası arasında olacak şekilde sayılabilir bir $D \subseteq \Theta_1$ kümesi seçin. $N$, bir $\theta \in D$ için $m_\theta(t) = \infty$ olan bütün $t$'lerin kümesi olsun. Bu bir sıfır kümesidir ve $t \notin N$ için, $\theta \in \Theta_1$ olan bütün $m_\theta(t)$ değerleri sonludur. Bunlar aynı zamanda pozitiftir. $\kappa_\theta$, $t \notin N$ için @eq:smod-conditional içindeki gibi, $t \in N$ için $0$ noktasındaki nokta kütlesi olsun. @eq:smod-joint-law ve 2. madde gereğince şu geçerlidir:
$$ \begin{aligned} P_{\theta,\zeta}(U \in B, \, T \in C) &= \int_C \kappa_\theta(t, B) \, c \, e^{\langle \zeta - \zeta_0, t \rangle} m_\theta(t) \, P_0^T(dt) \\ &= \int_C \kappa_\theta(t, B) \, P_{\theta,\zeta}^T(dt) . \end{aligned} $$
Demek ki $\kappa_\theta$, aynı anda her $\zeta$ için, $U$'nun $T$ verildiğinde düzenli bir koşullu dağılımıdır.
:::

::: example ex:smod-two-poisson (İki Poisson sayımı)
$X_1$ ve $X_2$, ortalamaları $\lambda_1$ ve $\lambda_2$ olan bağımsız Poisson sayımları olsun. Üs, $\theta = \ln(\lambda_1/\lambda_2)$ ve $\zeta = \ln \lambda_2$ ile $x_1 \ln \lambda_1 + x_2 \ln \lambda_2 = \theta x_1 + \zeta (x_1 + x_2)$'dir. $\theta_0 = 0$ için $X_1$'in $t$ toplamı verildiğinde koşullu dağılımı, iki kutuyla @eq:smod-given-sum gereğince, deneme sayısı $t$ ve olasılığı $\frac12$ olan binom dağılımıdır. @eq:smod-conditional gereğince $\theta$ için ağırlıklar $\binom{t}{u} e^{\theta u}$ ile orantılıdır. Bu, deneme sayısı $t$ ve olasılığı $e^\theta/(1 + e^\theta) = \lambda_1/(\lambda_1 + \lambda_2)$ olan binom dağılımıdır.
:::

::: example ex:smod-table (Dört hücreli bir tablo)
Bir tedavinin $20$ hastadan $12$'sine, bir plasebonun ise $20$ hastadan $5$'ine iyi geldiğini varsayın. $X$ ve $Y$ başarı sayıları bağımsız ve olasılıkları $p$ ve $p'$ olan binom dağılımlı olsun. Üs $\theta x + \zeta (x + y)$'dir; burada $\zeta = \ln \frac{p'}{1 - p'}$'dir ve $\psi = e^\theta = \frac{p/(1 - p)}{p'/(1 - p')}$ bahis oranlarının oranıdır. $X + Y = 17$ verildiğinde tablonun bütün kenar toplamları sabittir ve $0 \le x \le 17$ için şu geçerlidir:
$$ P(X = x \mid X + Y = 17) = \frac{1}{m(\psi)} \binom{20}{x} \binom{20}{17 - x} \psi^x . $$ {#eq:smod-table}
$\psi = 1$ için ortalama $8.5$'tir, $12$ değerinin olasılığı $0.0220$, $12$ ya da daha büyük bir değerin olasılığı $0.0268$'dir. @fig:smod-conditional dağılımı $\psi$'nin üç değeri için gösteriyor.
:::

::: figure fig:smod-conditional {fig=p7-smod-conditional width=0.95 panels=3}
Kenar toplamları verildiğinde tablonun ilk hücresinin dağılımı; bahis oranlarının oranı $\psi = 1$, $3$ ve $4.5$ için. $4.5$ değeri, tablonun kendi bahis oranlarının oranıdır. Koyu renkli sütun, gözlenen $12$ değerini gösterir. Ortalamalar $8.5$, $11.2$ ve $12.1$'dir.
:::

::: example ex:smod-normal-given-squares (Kareler toplamı verildiğinde normal bir örneklem)
$n \ge 2$ olmak üzere $N(m, \sigma^2)$'den alınan bir örneklem için üs, $U = \sum_i x_i$, $\theta = m/\sigma^2$, $T = \sum_i x_i^2$ ve $\zeta = -\frac{1}{2\sigma^2}$ ile $\theta U + \zeta T$'dir. $m = 0$ için dağılım dönmeler altında değişmezdir, dolayısıyla $T = t$ verildiğinde örneklem, yarıçapı $\sqrt t$ olan küre üzerinde düzgün dağılımlıdır. O zaman $W = U/\sqrt{nT}$, birim küre üzerinde düzgün dağılımlı bir noktanın bir koordinatıdır ve yoğunluğu $(-1, 1)$ üzerinde $(1 - w^2)^{(n-3)/2}$ ile orantılıdır. Genel $\theta$ için $W$'nin $T = t$ verildiğinde koşullu yoğunluğu $e^{\theta \sqrt{nt} \, w} (1 - w^2)^{(n-3)/2}$ ile orantılıdır ve $\zeta$'yı içermez.
:::

$\theta = 0$ için, yani eşit hızlar, etkisiz bir tedavi ya da $0$ ortalaması için, $U$'nun $T$ verildiğinde dağılımı tamamen bilinir. Bölüm 4 en iyi yansız testlerini bu gerçekten kurar.

::: check chk:smod-conditional
1. Toplamı $6$ olan iki Poisson sayımı ve $\theta = \ln 2$ için $X_1 = 6$'nın koşullu olasılığını bulun.
2. @ex:smod-table içinde iki sütunun yerini değiştirin; böylece $X$ başarısızlıkları sayar. $\psi$'ye ne olur?
3. Teoremde $\lambda(t, \cdot)$ neden $\mu$ altında değil de modelin bir dağılımı altında alınır?
:::
