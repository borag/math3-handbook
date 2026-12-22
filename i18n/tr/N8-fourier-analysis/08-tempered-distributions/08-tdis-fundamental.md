---
title: "Temel çözümler"
source: content/N8-fourier-analysis/08-tempered-distributions/08-tdis-fundamental.md
source_hash: "2a533186"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L = \sum_{|\alpha| \le m} a_\alpha \partial^\alpha$, $\mathbb{R}^n$ üzerinde sabit katsayılı bir diferansiyel operatör ve $P(\xi) = \sum_\alpha a_\alpha (2\pi i \xi)^\alpha$ olsun. N7'de $L$'nin bir temel çözümü (@def:lcvx-fundamental), $LE = \delta$ olan bir $E$ distribüsyonudur; o zaman $f \in C_c^\infty(\mathbb{R}^n)$ için $u = E * f$, $Lu = f$ denklemini çözer. Ilımlı bir $E$ için @prop:tdis-rules ve $\hat \delta = 1$ denklemi şuna dönüştürür:
$$ P(\xi) \, \hat E = 1 . $$ {#eq:tdis-division}
Demek ki bir polinoma bölmemiz gerekir. $1/P$ yerel integrallenebilirse ve bir $m$ için $(1 + |\xi|^2)^{-m} / P$ integrallenebilirse $1/P$ bir ılımlı distribüsyondur ve $\hat E = 1/P$ bir çözümdür. $1/P$, $P$'nin bir sıfırının yakınında integrallenebilir değilse daha çok iş gerekir.

## $1 - \Delta$ operatörü

$L = 1 - \Delta$ için $P(\xi) = 1 + 4\pi^2 |\xi|^2 \ge 1$'dir, dolayısıyla bölme güvenlidir. Bölüm 5, doğru üzerinde $u - u'' = f$ denklemini $\frac12 e^{-|x|}$ çekirdeğiyle çözdü ve $\mathbb{R}^3$ için olan çekirdeği haber verdi.

::: proposition prop:tdis-helmholtz (Uzayda $1 - \Delta$'nın çekirdeği) {lean="none: Mathlib has no kernel of the operator 1 minus the Laplacian"}
1. $a > 0$ olsun. $\mathbb{R}^3$ üzerindeki $E_a(x) = \frac{e^{-a|x|}}{4\pi |x|}$ fonksiyonu integrallenebilirdir ve $\hat E_a(\xi) = \frac{1}{a^2 + 4\pi^2 |\xi|^2}$'dir. $a^2 E - \Delta E = \delta$ olan $E \in \mathcal{S}'(\mathbb{R}^3)$ yalnızca budur.
2. $f \in \mathcal{S}(\mathbb{R}^3)$ olsun. $u - \Delta u = f$ olan $u \in \mathcal{S}'(\mathbb{R}^3)$ yalnızca şu fonksiyondur:
$$ u(x) = \int_{\mathbb{R}^3} \frac{e^{-|x - y|}}{4\pi |x - y|} \, f(y) \, dy , $$ {#eq:tdis-helmholtz}
ve $u \in \mathcal{S}(\mathbb{R}^3)$'tür.
:::

::: proof
Madde 1. Kutupsal koordinatlarda $\int E_a = \int_0^\infty r e^{-ar} \, dr = a^{-2}$'dir; bu, $\xi = 0$ için iddiadır. $\rho = |\xi| > 0$ olsun. Kutup ekseni $\xi$ boyunca alınınca, $e^{-2\pi i x \cdot \xi}$'nin $|x| = r$ küresi üzerindeki integrali şudur:
$$ 2\pi r^2 \int_0^\pi e^{-2\pi i r \rho \cos \theta} \sin \theta \, d\theta = 4\pi r^2 \, \frac{\sin 2\pi r \rho}{2\pi r \rho} . $$
Buradan $\hat E_a(\xi) = \frac{1}{2\pi\rho} \int_0^\infty e^{-ar} \sin(2\pi \rho r) \, dr = \frac{1}{2\pi \rho} \cdot \frac{2\pi \rho}{a^2 + 4\pi^2 \rho^2}$ çıkar. Demek ki $(a^2 + 4\pi^2 |\xi|^2) \hat E_a = 1$'dir; bu, ters dönüşümden sonra $a^2 E_a - \Delta E_a = \delta$ olur. $(a^2 + 4\pi^2|\xi|^2)^{-1}$ yavaş artan bir fonksiyondur. Demek ki her $E$ çözümü $\hat E = (a^2 + 4\pi^2|\xi|^2)^{-1}$ eşitliğini sağlar ve @thm:tdis-isomorphism gereğince $E = E_a$'dır.

Madde 2. Aynı yolla $u - \Delta u = f$ olması, ancak ve ancak $\hat u = (1 + 4\pi^2 |\xi|^2)^{-1} \hat f$ ise geçerlidir. Bu fonksiyon $\mathcal{S}(\mathbb{R}^3)$'tedir, dolayısıyla $u$ da öyledir. Evrişim teoremi (@thm:ftr-convolution) gereğince bu, $E_1 * f$'nin dönüşümüdür.
:::

$|x| = 1$'de $E_1$ çekirdeğinin değeri $0.0293$'tür. $e^{-|x|}$ çarpanı onu, orada değeri $0.0796$ olan $\frac{1}{4\pi|x|}$'ten çok daha hızlı azaltır (@fig:tdis-helmholtz).

::: figure fig:tdis-helmholtz {fig=n8-tdis-helmholtz width=0.85}
$\mathbb{R}^3$ üzerinde, $r = |x|$'in fonksiyonları olarak, $1 - \Delta$'nın $\frac{e^{-r}}{4\pi r}$ çekirdeği (düz çizgi) ve $-\Delta$'nın $\frac{1}{4\pi r}$ çekirdeği (kesikli çizgi). İkisinin $0$'daki tekilliği aynıdır. $r = 1$'deki değerleri $0.0293$ ve $0.0796$'dır.
:::

## Laplace operatörü

Şimdi $a \to 0$ olsun. $r^{-1}$ ve $r^{-2}$, $0$'ın yakınında $r^2 \, dr$'ye göre integrallenebilir olduğundan $\mathbb{R}^3$ üzerinde $\frac{1}{4\pi|x|}$ ve $\frac{1}{4\pi^2|\xi|^2}$ fonksiyonları yerel integrallenebilirdir. Bunlar $E_a$ ve $\hat E_a$'yı üstten sınırlar. Baskın yakınsaklık gereğince $\mathcal{S}'(\mathbb{R}^3)$'te $E_a \to \frac{1}{4\pi|x|}$ ve $\hat E_a \to \frac{1}{4\pi^2|\xi|^2}$ olur. Dönüşüm zayıf-yıldız süreklidir (@thm:tdis-isomorphism), dolayısıyla şunlar geçerlidir:
$$ \widehat{\frac{1}{4\pi |x|}} = \frac{1}{4\pi^2 |\xi|^2} , \qquad -\Delta \, \frac{1}{4\pi|x|} = \delta \quad \text{şu uzayda: } \mathbb{R}^3 . $$ {#eq:tdis-newton}
Bu, N7'nin Gauss teoremiyle bulduğu temel çözümdür (@thm:lcvx-fundamental-laplace). N7 onu $\Delta$ için, $\Delta \big( -\frac{1}{4\pi|x|} \big) = \delta$ biçiminde yazar.

Yöntemin iki sınırı vardır. $\mathbb{R}^2$ ve $\mathbb{R}$ üzerinde $\frac{1}{4\pi^2|\xi|^2}$ fonksiyonu $0$'ın yakınında integrallenebilir değildir, dolayısıyla @eq:tdis-function yoluyla bir distribüsyon değildir. $-\Delta$ için temel çözümler vardır, $-\frac{1}{2\pi} \log |x|$ ve $-\frac12 |x|$, ama bölme onları vermez. Ayrıca $4\pi^2|\xi|^2$, $0$'da sıfırdır, dolayısıyla $\mathbb{R}^3$ üzerinde birden çok çözüm vardır. @exr:tdis-liouville, herhangi iki ılımlı çözümün farkının bir polinom olduğunu gösterir.

## Bir ılımlı distribüsyon nedir?

Bütün örneklerimiz fonksiyonlardan türev almayla gelir. $\mathbb{R}$ üzerindeki delta $\max(x, 0)$'ın ikinci türevidir, $\operatorname{pv} \frac1x$ ise sürekli $x \log|x| - x$ fonksiyonunun ikinci türevidir. Genel durum da budur.

::: theorem thm:tdis-structure (Ilımlı distribüsyonların yapısı) {lean="none: Mathlib has no structure theorem for tempered distributions"}
$\mathbb{R}^n$ üzerindeki bir $T$ distribüsyonu, ancak ve ancak bir $\alpha$ çoklu indisi ve $\mathbb{R}^n$ üzerinde, bir $C$ ve bir $m$ için $|g(x)| \le C(1 + |x|^2)^m$ olan sürekli bir $g$ fonksiyonu için $T = \partial^\alpha g$ ise ılımlıdır.
:::

Bir yönü @prop:tdis-examples ile @prop:tdis-operations birlikte verir. Öbür yön Schwartz'ın bir teoremidir ve [@schwartz1950, Bölüm VII] içinde ispatlanmıştır; @exr:tdis-schwartz-structure doğru üzerinde bir ispata götürür.

::: check chk:tdis-fundamental
1. $\int_{\mathbb{R}^3} \frac{e^{-|x|}}{4\pi|x|} \, dx$'i integral almadan hesaplamak için @prop:tdis-helmholtz önermesini kullanın.
2. $\frac{1}{|\xi|^2}$, $\mathbb{R}^4$ üzerinde yerel integrallenebilir midir?
3. $a > 0$ olsun. $\mathbb{R}$ üzerinde $-u'' - a^2 u = \delta$ için @eq:tdis-division neden $\hat u$'yu bir fonksiyon olarak vermez?
:::
