---
title: Harnack eşitsizliği
source: content/N5-complex-analysis/08-harmonic/05-harm-harnack.md
source_hash: "0b1df593"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pozitif bir harmonik fonksiyon bir disk üzerinde çok değişemez. Değerleri merkezdeki değere bağlıdır ve sınırlar yalnızca merkezden uzaklığa göre belirlenir.

## Eşitsizlik

::: theorem thm:harm-harnack (Harnack eşitsizliği)
$u$, $D(a, R)$ üzerinde harmonik ve $u \ge 0$ olsun. O zaman $|z - a| = r < R$ için,
$$ \frac{R - r}{R + r} \, u(a) \le u(z) \le \frac{R + r}{R - r} \, u(a) . $$ {#eq:harm-harnack}
:::

::: proof
$r < \rho < R$ olsun. $w \mapsto u(a + \rho w)$ fonksiyonu $\bar{\mathbb{D}}$ kümesinin bir komşuluğunda harmoniktir. $z = a + re^{i\theta}$ yazın ve @thm:harm-poisson-formula teoremini $(r/\rho) e^{i\theta}$ noktasında uygulayın:
$$ u(z) = \frac{1}{2\pi} \int_0^{2\pi} P_{r/\rho}(\theta - t) \, u(a + \rho e^{it}) \, dt . $$
@prop:harm-kernel-properties önermesinin 1. maddesi gereğince $\frac{\rho - r}{\rho + r} \le P_{r/\rho} \le \frac{\rho + r}{\rho - r}$ olur. $u$'nun değerleri negatif değildir, bu yüzden bu sınırları integralin içine koyabiliriz. $u$'nun çember üzerindeki ortalaması, @thm:harm-mean-value gereğince $u(a)$'dır. Böylece $\frac{\rho - r}{\rho + r} u(a) \le u(z) \le \frac{\rho + r}{\rho - r} u(a)$ bulunur. $\rho \to R$ yapın.
:::

::: lean thm:harm-harnack
:::

Bu eşitsizliğe **Harnack eşitsizliği** (Harnack's inequality) denir. Sınırlar keskindir. $z = re^{i\theta}$ için $u(z) = P_r(\theta)$ fonksiyonu, yani $\operatorname{Re} \frac{1 + z}{1 - z}$, $\mathbb{D}$ üzerinde pozitif ve harmoniktir ve $u(0) = 1$'dir. Pozitif gerçek eksende üst sınıra, negatif gerçek eksende alt sınıra ulaşır. @fig:harm-harnack sınırları gösteriyor.

::: figure fig:harm-harnack {fig=n5-harm-harnack width=0.6}
$\mathbb{D}$ üzerinde $u(0) = 1$ olan pozitif harmonik fonksiyonlar için gerçek eksendeki $-0.8 \le x \le 0.8$ aralığında Harnack sınırları $\frac{1 - |x|}{1 + |x|}$ ve $\frac{1 + |x|}{1 - |x|}$ (sürekli çizgi). Bunların arasında $u = 1 + \frac{x}{2}$ (noktalı çizgi) ve $u = \operatorname{Re} \frac{1 + z}{1 - z}$ (kesikli çizgi) bulunur. İkincisi $x > 0$ için üst sınıra, $x < 0$ için alt sınıra ulaşır.
:::

## Bir Liouville teoremi

::: corollary cor:harm-liouville (Harmonik fonksiyonlar için Liouville teoremi)
$\mathbb{C}$ üzerinde tanımlı ve alttan sınırlı bir harmonik fonksiyon sabittir. $\mathbb{C}$ üzerinde tanımlı ve üstten sınırlı bir harmonik fonksiyon da sabittir.
:::

::: proof
$u \ge -c$ olsun. O zaman $u + c \ge 0$ fonksiyonu her $D(0, R)$ diski üzerinde harmoniktir. $|z| = r$ olan sabit bir $z$ için @eq:harm-harnack, her $R > r$ için $\frac{R - r}{R + r}(u(0) + c) \le u(z) + c \le \frac{R + r}{R - r}(u(0) + c)$ verir. $R \to \infty$ iken iki sınır da $u(0) + c$ değerine yakınsar, dolayısıyla $u(z) = u(0)$ olur. Üstten sınırlı bir fonksiyon için bunu $-u$ üzerine uygulayın.
:::

::: lean cor:harm-liouville
:::

İkinci bir ispat daha vardır. $\mathbb{C}$ üzerinde bir tam $f$ için $u = \operatorname{Re} f$ yazılır (@thm:harm-conjugate-exists). $u \ge -c$ ise $|e^{-f}| = e^{-u} \le e^{c}$ olur, yani $e^{-f}$ sınırlı bir tam fonksiyondur. [[liouville-theorem]] gereğince sabittir ve o zaman $u$ da sabittir.

## Harnack ilkesi

Harnack eşitsizliği, harmonik fonksiyonların artan dizilerini denetler.

::: theorem thm:harm-harnack-principle (Harnack ilkesi) {lean="none: Mathlib has no theorem on locally uniform limits of harmonic functions; the proof is long"}
$U$ bir bölge ve $u_1 \le u_2 \le \cdots$, $U$ üzerinde harmonik fonksiyonlar olsun. O zaman ya $u_n$, $U$ üzerinde yerel düzgün olarak $\infty$'a ıraksar ya da $u_n$, $U$ üzerinde yerel düzgün olarak harmonik bir fonksiyona yakınsar.
:::

::: proof
$m \ge n$ için $u_m - u_n$ fonksiyonu harmoniktir ve negatif değildir. $\bar D(a, 2\rho) \subseteq U$ olsun. $|z - a| \le \rho$ için @eq:harm-harnack, $R = 2\rho$ ve $r \le \rho$ ile şunu verir:
$$ \tfrac{1}{3} \big( u_m(a) - u_n(a) \big) \le u_m(z) - u_n(z) \le 3 \big( u_m(a) - u_n(a) \big) . $$
$A$, $\lim u_n(a)$ değerinin sonlu olduğu $a \in U$ noktalarının kümesi olsun. $a \in A$ ise sağdaki eşitsizlik, $(u_n)$ dizisinin $\bar D(a, \rho)$ üzerinde düzgün Cauchy dizisi olduğunu gösterir, dolayısıyla $A$ açıktır. $a \notin A$ ise $n = 1$ ile soldaki eşitsizlik, $u_m$ dizisinin $\bar D(a, \rho)$ üzerinde düzgün olarak $\infty$'a ıraksadığını gösterir, dolayısıyla $U \setminus A$ açıktır. $U$ bağlantılı olduğu için $A = U$ ya da $A$ boştur.

Her kompakt küme, bu türden sonlu sayıda $D(a, \rho)$ diskiyle örtülür. Bu yüzden yakınsama, sonlu bir limite ya da $\infty$'a, yerel düzgündür. İlk durumda limite $u$ deyin ve $\bar D(a, \rho) \subseteq U$ olsun. Bu disk üzerinde @thm:harm-poisson-formula gereğince her $u_n$, çember üzerindeki değerlerinin Poisson integralidir. Bu değerler düzgün yakınsar, dolayısıyla $u$, çember üzerindeki kendi değerlerinin Poisson integralidir. @eq:harm-herglotz gereğince $u$, $D(a, \rho)$ üzerinde harmoniktir.
:::

Buna **Harnack ilkesi** (Harnack's principle) denir. N1'deki, sınırlı ve artan bir sayı dizisinin yakınsadığı bilgisinin harmonik fonksiyonlar için karşılığıdır. Tek bir noktadaki sınır yeterlidir. İspat ayrıca, harmonik fonksiyonların yerel düzgün limitinin harmonik olduğunu da gösterir.

Genel bir bölgede Dirichlet problemi için Perron yöntemi (@exr:harm-perron), Harnack ilkesine dayanır. Sınır değerlerinin altında kalan bir fonksiyon ailesinin üst zarfını alır ve ilke, zarfın harmonik olduğunu gösterir.

::: check chk:harm-harnack
1. $u$, $\mathbb{D}$ üzerinde pozitif ve harmonik olsun ve $u(0) = 2$ olsun. $u(1/2)$ için sınırlar verin.
2. $\mathbb{C} \setminus \{0\}$ üzerinde $\log |z|$ fonksiyonunun ne alttan ne de üstten sınırlı olduğunu gösterin. @cor:harm-liouville neden uygulanamaz?
3. $\mathbb{D}$ üzerinde $u_n(z) = \operatorname{Re} \sum_{k = 0}^{n} z^k / 2^k$ olsun. Dizi artan mıdır? Limiti bulun.
:::
