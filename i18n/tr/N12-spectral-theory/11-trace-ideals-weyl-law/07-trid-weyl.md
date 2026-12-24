---
title: "Karamata ve Weyl"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/07-trid-weyl.md
source_hash: "5b74c7d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Isı izi, $dN$'nin Laplace dönüşümüdür. Tauber türü bir teorem, $dN \ge 0$'ı kullanarak dönüşümden $N$'ye geri döner.

::: theorem thm:trid-karamata (Karamata Tauber teoremi)
$N : [0, \infty) \to [0, \infty)$, $N(0) = 0$ olan azalmayan bir fonksiyon, $\alpha > 0$ ve $C \ge 0$ olsun ve $t > 0$ için $Z(t) = \int_0^\infty e^{-t\lambda} \, dN(\lambda)$'nın sonlu olduğunu ve $t \to 0$ iken $t^\alpha Z(t) \to C$ olduğunu varsayalım. O zaman $\lambda \to \infty$ iken $N(\lambda) / \lambda^\alpha \to C / \Gamma(\alpha + 1)$ olur.
:::

::: proof
$t > 0$ için $\nu_t$, $[0, \infty)$ üzerinde $\int \varphi \, d\nu_t = t^\alpha \int \varphi(t\lambda) \, dN(\lambda)$ olan pozitif ölçü ve $d\nu = \frac{C}{\Gamma(\alpha)} x^{\alpha - 1} dx$ olsun. $s > 0$ için $\int e^{-sx} \, d\nu_t = s^{-\alpha} (st)^\alpha Z(st) \to C s^{-\alpha} = \int e^{-sx} \, d\nu$ olur. Doğrusallık gereğince her $P$ polinomu için $\int P(e^{-x}) e^{-x} \, d\nu_t \to \int P(e^{-x}) e^{-x} \, d\nu$'dür. $e^{-1} \le y \le 1$ için $g(y) = 1/y$ ve $0 \le y < e^{-1}$ için $g(y) = 0$ olsun; böylece $g(e^{-x}) e^{-x} = \mathbf{1}_{[0, 1]}(x)$'tir ve $t^\alpha N(1/t)$, $N$'nin $1/t$'deki sıçraması farkıyla $\nu_t([0, 1])$'dir; ispat $[0, 1)$ için de aynı biçimde işler.

$\varepsilon > 0$ olsun. $[0, 1]$ üzerinde, $g$'den yalnızca $e^{-1}$'in yakınında farklı olan, değerleri $[0, e]$'de olan ve $\int (h_2 - h_1)(e^{-x}) e^{-x} \, d\nu = \frac{C}{\Gamma(\alpha)} \int_0^1 (h_2 - h_1)(y) (\log \tfrac1y)^{\alpha - 1} \, dy < \varepsilon$'u sağlayan sürekli $h_1 \le g \le h_2$ fonksiyonları vardır. @thm:sw-weierstrass gereğince $[0, 1]$ üzerinde $h_1 - 2\varepsilon \le P_1 \le h_1$ ve $h_2 \le P_2 \le h_2 + 2\varepsilon$ olan $P_1, P_2$ polinomları vardır. $\nu_t \ge 0$ olduğundan $\nu_t([0, 1])$, $\int P_1(e^{-x}) e^{-x} \, d\nu_t$ ile $\int P_2(e^{-x}) e^{-x} \, d\nu_t$ arasındadır. $t \to 0$ alın. $c = \int e^{-x} \, d\nu = C$ ile iki tarafın limitlerinin $\nu([0, 1]) = \frac{C}{\alpha \Gamma(\alpha)} = \frac{C}{\Gamma(\alpha + 1)}$'den farkı en çok $\varepsilon + 2c\varepsilon$'dur. $\varepsilon$ keyfî olduğundan $t^\alpha N(1/t) \to C / \Gamma(\alpha + 1)$ olur.
:::

Karamata'nın 1931'de bulduğu kısa ispatıyla verdiğimiz bu teoreme **Karamata Tauber teoremi** (Karamata's Tauberian theorem) denir [@karamata1931]. Hiçbir hız vermez ve $N$'nin azalmayan olmasını gerektirir (@exr:trid-karamata-monotone).

::: theorem thm:trid-weyl-law (Weyl yasası)
$|U| < \infty$ olan her $U \subset \mathbb{R}^n$ açık kümesi için şu geçerlidir:
$$ N(\lambda, -\Delta_U) \sim \frac{\omega_n |U|}{(2\pi)^n} \, \lambda^{n/2} \qquad (\lambda \to \infty) . $$ {#eq:trid-weyl}
:::

::: proof
$Z_U(t) = \operatorname{tr} e^{t\Delta_U}$ olsun. @prop:trid-heat-upper gereğince $(4\pi t)^{n/2} Z_U(t) \le |U|$'dur. $\varepsilon > 0$ olsun. $U$, içleri ayrık olan kapalı ızgara küplerinin sayılabilir bir birleşimidir ve bunlardan sonlu tanesinin içleri, $|W| > |U| - \varepsilon$ olan açık bir $W \subset U$ oluşturur. @cor:mmax-monotone sonucunun 2. maddesi gereğince her $k$ için $\lambda_k(-\Delta_U) \le \lambda_k(-\Delta_W)$'dir, dolayısıyla $Z_U(t) \ge Z_W(t)$'dir. Kenarı $s$ olan bir küp için $|\{d < \rho\}| = s^n - (s - 2\rho)^n \le 2n s^{n - 1} \rho$'dur, dolayısıyla $W$, @thm:trid-heat-trace teoreminin varsayımını sağlar ve $\liminf_{t \to 0} (4\pi t)^{n/2} Z_U(t) \ge |W| > |U| - \varepsilon$ olur. Böylece $t^{n/2} Z_U(t) \to (4\pi)^{-n/2} |U|$'dur. $\alpha = n/2$ ile @thm:trid-karamata, $N(\lambda) \sim |U| \lambda^{n/2} / ((4\pi)^{n/2} \Gamma(n/2 + 1))$ verir ve $\omega_n = \pi^{n/2} / \Gamma(n/2 + 1)$ bunu @eq:trid-weyl bağıntısına çevirir.
:::

Birim disk için @eq:trid-weyl, $N(\lambda) \sim \lambda/4$ olur (@fig:trid-karamata).

::: figure fig:trid-karamata {fig=n12-trid-karamata width=0.95}
Birim disk. (a) $\lambda/4$ (kesikli) ve $\lambda/4 - \sqrt\lambda/2$ (noktalı) ile birlikte $N(\lambda)$. (b) $\pi$ limiti (noktalı) ve $\pi - \pi\sqrt{\pi t}$ sınır düzeltmesi (kesikli) ile birlikte, $t$'ye karşı $4\pi t \operatorname{tr} e^{t\Delta_U}$.
:::

::: example ex:trid-disks (Sonsuz sayıda disk)
$U$, $k \ge 1$ olmak üzere yarıçapı $1/k$, merkezi $(2k, 0)$ olan ayrık $D_k$ disklerinin birleşimi olsun. $U$ sınırsızdır, sınırının uzunluğu sonsuzdur ve $|U| = \sum_k \pi / k^2 = \pi^3/6$'dır. Demek ki @eq:trid-weyl, $N(\lambda) \sim \pi^2 \lambda / 24$ verir. Bunu doğrudan kontrol etmek için, $D_k$'nin özdeğerlerinin $D_1$'inkilerin $k^2$ katı olduğuna, dolayısıyla $N_U(\lambda) = \sum_k N_{D_1}(\lambda / k^2)$ olduğuna dikkat edin. $t = 1/\mu$ ile @prop:trid-heat-upper gereğince $N_{D_1}(\mu) \le e^{t\mu} Z_{D_1}(t) \le e\mu/4$'tür, dolayısıyla $\sum_k N_{D_1}(\lambda/k^2)/\lambda$'nın terimleri en çok $e/(4k^2)$'dir. $N_{D_1}(\mu)/\mu \to 1/4$ olduğundan baskın yakınsaklık $N_U(\lambda)/\lambda \to \sum_k 1/(4k^2) = \pi^2/24$ verir.
:::

Sınırı pürüzsüz olan ve içinde periyodik bilardo yolları sıfır ölçülü bir küme oluşturan sınırlı bir bölge için şu geçerlidir:
$$ N(\lambda) = \frac{\omega_n |U|}{(2\pi)^n} \lambda^{n/2} - \frac{\omega_{n-1} |\partial U|}{4 (2\pi)^{n-1}} \lambda^{(n-1)/2} + o(\lambda^{(n-1)/2}) , $$
bu, Ivrii'nin bir teoremidir [@ivrii1980]. Disk için ikinci terim, @fig:trid-karamata içindeki gibi, $-\sqrt\lambda/2$'dir.

::: check chk:trid-weyl
1. @eq:trid-weyl, $k \to \infty$ iken $\lambda_k$ hakkında ne söyler?
2. @thm:trid-karamata teoreminin ispatında $\nu_t \ge 0$ nerede kullanılır?
:::
