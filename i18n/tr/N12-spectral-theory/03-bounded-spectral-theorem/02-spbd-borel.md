---
title: Borel fonksiyonel hesabı
source: content/N12-spectral-theory/03-bounded-spectral-theorem/02-spbd-borel.md
source_hash: "26dd78e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $A \in B(\mathcal{H})$ öz-eşleniktir ve $K = \sigma(A)$, $\mathbb{R}$'nin boş olmayan kompakt bir alt kümesidir (@thm:sptr-self-adjoint). @thm:gelf-functional-calculus gereğince her $f \in C(K)$ bir $f(A)$ operatörü verir; $f \mapsto f(A)$ doğrusal ve çarpımsaldır ve $\overline{f}(A) = f(A)^*$, $1(A) = I$, $\lambda(A) = A$ ve $\lVert f(A) \rVert = \max_K |f|$ olur. Polinomlar $C(K)$ içinde yoğun olduğundan (@thm:sw-stone-weierstrass), $K$ üzerinde düzgün olarak $p_n \to f$ olan polinomlar nasıl seçilirse seçilsin $f(A)$, $p_n(A)$'nın norm limitidir.

## Bir vektörün spektral ölçüsü

$f \in C(K)$ gerçek ve $f \ge 0$ olsun, $g = \sqrt f \in C(K)$ olsun. O zaman $f(A) = g(A)^2 = g(A)^* g(A)$'dır, dolayısıyla şu geçerlidir:
$$ \langle x, f(A) x \rangle = \lVert g(A) x \rVert^2 \ge 0 . $$
Demek ki $f \mapsto \langle x, f(A) x \rangle$, $C(K)$ üzerinde pozitif doğrusal bir fonksiyoneldir ve @thm:rmk-riesz onu bir ölçüye dönüştürür.

::: definition def:spbd-spectral-measure (Spektral ölçü)
$x \in \mathcal{H}$ olsun. $x$'in $A$ için **spektral ölçü**sü (spectral measure), $K$ üzerinde şu koşulu sağlayan $\mu_x$ Radon ölçüsüdür:
$$ \langle x, f(A) x \rangle = \int_K f \, d\mu_x \qquad \text{şu fonksiyonların her biri için: } f \in C(K) . $$ {#eq:spbd-spectral-measure}
:::

$f = 1$ ile $\mu_x(K) = \lVert x \rVert^2$ olur. Elverişli olduğunda $\mu_x$'i $\mathbb{R}$'nin Borel kümelerine $0$ ile genişletiriz. $\mathbb{R}$, $\mathbb{C}$ ve bunların kompakt alt kümeleri için her açık küme $\sigma$-kompakttır, dolayısıyla oradaki her sonlu Borel ölçüsü bir Radon ölçüsüdür (@thm:rmk-regular). @thm:rmk-riesz teoremindeki teklikle birlikte bu, baştan sona kullandığımız ilkeyi verir: $K$ üzerinde bütün sürekli fonksiyonların integralleri aynı olan iki sonlu pozitif Borel ölçüsü eşittir. Sonlu pozitif ölçülerin karmaşık bir bileşimi de bu integrallerle belirlenir: katsayıları gerçek ve sanal kısımlarına ayırın ve negatif terimleri öbür tarafa geçirin.

::: example ex:spbd-matrix-measure
$A x = \lambda x$ ise polinomlar için $p(A) x = p(\lambda) x$ ve yukarıdaki limitle $f \in C(K)$ için $f(A) x = f(\lambda) x$ olur. Demek ki $\mu_x = \lVert x \rVert^2 \delta_\lambda$'dır. Farklı $\lambda_j$ özdeğerleri ve özuzayları üzerine $P_j$ izdüşümleriyle öz-eşlenik bir $A = \sum_j \lambda_j P_j$ matrisi için buradan $\mu_x = \sum_j \lVert P_j x \rVert^2 \delta_{\lambda_j}$ çıkar. Köşegeninde $2$, köşegenin yanlarında $-1$ olan $4 \times 4$ matrisin özdeğerleri $2 - 2 \cos \frac{k\pi}{5}$, birim özvektörleri $\sqrt{2/5} \, (\sin \frac{jk\pi}{5})_{j}$'dir, dolayısıyla $\mu_{e_1}$'in, kütleleri $\frac25 \sin^2 \frac{k\pi}{5}$ olan dört atomu vardır (@fig:spbd-riesz).
:::

::: figure fig:spbd-riesz {fig=n12-spbd-riesz width=0.8}
Köşegeninde $2$, köşegenin yanlarında $-1$ olan $4 \times 4$ matris için $e_1$'in spektral ölçüsü. Atomlar $2 - 2 \cos \frac{k\pi}{5} \approx 0.38, 1.38, 2.62, 3.62$ noktalarındadır, kütleleri $0.138, 0.362, 0.362, 0.138$'dir.
:::

$x, y \in \mathcal{H}$ için şöyle tanımlayalım:
$$ \mu_{x, y} = \frac14 \sum_{k=0}^{3} i^{-k} \mu_{x + i^k y} . $$
$\langle x + i^k y, f(A)(x + i^k y) \rangle$'yi açmak, $f \in C(K)$ için $\int f \, d\mu_{x, y} = \langle x, f(A) y \rangle$ ve $\mu_{x, x} = \mu_x$ olduğunu gösterir. Yukarıdaki ilke gereğince $\mu_{x, y}$, $y$'ye göre doğrusaldır, $\mu_{y, x} = \overline{\mu_{x, y}}$ ve $\mu_{cx} = |c|^2 \mu_x$ olur: her durumda sürekli fonksiyonların iki tarafa göre integralleri aynıdır. Örneğin gerçek $f$ için $\int f \, d\mu_{y, x} = \langle y, f(A) x \rangle = \overline{\langle x, f(A) y \rangle}$'dir.

## Sınırlı Borel fonksiyonları

$B_b(K)$, $\lVert f \rVert_\infty = \sup_K |f|$ ile, $K$ üzerindeki sınırlı Borel fonksiyonları olsun.

::: theorem thm:spbd-borel-calculus (Borel fonksiyonel hesabı)
Her $f \in B_b(K)$ için şu koşulu sağlayan tek bir $f(A) \in B(\mathcal{H})$ vardır:
$$ \langle x, f(A) y \rangle = \int_K f \, d\mu_{x, y} \qquad \text{şu vektörlerin hepsi için: } x, y \in \mathcal{H} . $$ {#eq:spbd-borel}
Sürekli $f$ için bu, @thm:gelf-functional-calculus teoremindeki operatördür ve şunlar geçerlidir:

1. $f \mapsto f(A)$ doğrusal ve çarpımsaldır, $\overline{f}(A) = f(A)^*$ ve $\lVert f(A) \rVert \le \lVert f \rVert_\infty$ olur;
2. her $x$ için $\lVert f(A) x \rVert^2 = \int_K |f|^2 \, d\mu_x$ olur;
3. $K$ üzerinde noktasal olarak $f_n \to f$ ve $\sup_n \lVert f_n \rVert_\infty < \infty$ ise her $x$ için $f_n(A) x \to f(A) x$ olur;
4. $B \in B(\mathcal{H})$, $A$ ile değişmeliyse $B$, $f(A)$ ile değişmelidir.
:::

::: proof
*Sınır.* Bir $\Omega \subseteq K$ Borel kümesini sabit tutalım. $(x, y) \mapsto \mu_{x, y}(\Omega)$ formu $y$'ye göre doğrusal, $x$'e göre eşlenik doğrusaldır ve $\mu_{x, x}(\Omega) = \mu_x(\Omega) \ge 0$'dır. Demek ki onun için Cauchy-Schwarz eşitsizliği geçerlidir: $|\mu_{x, y}(\Omega)|^2 \le \mu_x(\Omega) \mu_y(\Omega)$. Ayrık $\Omega_j$ kümeleriyle basit bir $s = \sum_j c_j \chi_{\Omega_j}$ fonksiyonu için bu eşitsizlik ve toplamlar için Cauchy-Schwarz eşitsizliği şunu verir:
$$ \Big| \int s \, d\mu_{x, y} \Big| \le \lVert s \rVert_\infty \sum_j \mu_x(\Omega_j)^{1/2} \mu_y(\Omega_j)^{1/2} \le \lVert s \rVert_\infty \lVert x \rVert \lVert y \rVert . $$
Her $f \in B_b(K)$, $\lVert s \rVert_\infty \le \lVert f \rVert_\infty$ olan basit $s$ fonksiyonlarının düzgün limitidir ve integraller yakınsar, dolayısıyla $|\int f \, d\mu_{x, y}| \le \lVert f \rVert_\infty \lVert x \rVert \lVert y \rVert$ olur.

*Varlık.* $y$'yi sabit tutalım. $x \mapsto \overline{\int f \, d\mu_{x, y}}$ dönüşümü doğrusal ve sınırlıdır, dolayısıyla @thm:hilb-riesz-frechet gereğince, $\lVert w \rVert \le \lVert f \rVert_\infty \lVert y \rVert$ olan tek bir $w$ için $x \mapsto \langle w, x \rangle$ dönüşümüdür. $f(A) y = w$ diyelim. O zaman @eq:spbd-borel geçerlidir, $f(A)$'yı belirler ve $f(A)$, $\lVert f(A) \rVert \le \lVert f \rVert_\infty$ ile, $y$'ye ve $f$'ye göre doğrusaldır. Sürekli $f$ için @thm:gelf-functional-calculus teoremindeki operatör @eq:spbd-borel eşitliğini sağlar, dolayısıyla ikisi aynıdır. Eşlenik: $\langle x, \overline{f}(A) y \rangle = \int \overline{f} \, d\mu_{x, y} = \overline{\int f \, d\mu_{y, x}} = \overline{\langle y, f(A) x \rangle} = \langle f(A) x, y \rangle$.

*Çarpımlar.* $g$ sürekli olsun. $h \in C(K)$ için şu geçerlidir:
$$ \int h \, d\mu_{x, g(A) y} = \langle x, h(A) g(A) y \rangle = \langle x, (h g)(A) y \rangle = \int h g \, d\mu_{x, y} , $$
dolayısıyla $\mu_{x, g(A) y} = g \mu_{x, y}$, yani yoğunluğu $g$ olan ölçüdür. Bir $f$ Borel fonksiyonunun integralini almak $\langle x, f(A) g(A) y \rangle = \langle x, (fg)(A) y \rangle$ verir. Demek ki $g$ sürekli olduğunda $(f g)(A) = f(A) g(A)$'dır. O zaman $h \in C(K)$ için şu geçerlidir:
$$ \int h \, d\mu_{f(A)^* x, y} = \langle x, f(A) h(A) y \rangle = \int f h \, d\mu_{x, y} , $$
dolayısıyla $\mu_{f(A)^* x, y} = f \mu_{x, y}$ olur. Bir $g$ Borel fonksiyonu için bu, $\langle x, f(A) g(A) y \rangle = \langle f(A)^* x, g(A) y \rangle = \int g f \, d\mu_{x, y} = \langle x, (fg)(A) y \rangle$ verir.

*2. ve 3. madde.* $\lVert f(A) x \rVert^2 = \langle x, f(A)^* f(A) x \rangle = \langle x, |f|^2(A) x \rangle = \int |f|^2 \, d\mu_x$ olur. 3. maddenin varsayımı altında $|f_n - f|^2$ sınırlıdır ve noktasal olarak $0$'a yakınsar, $\mu_x$ de sonludur; dolayısıyla @thm:mct-dominated gereğince $\lVert f_n(A) x - f(A) x \rVert^2 = \int |f_n - f|^2 \, d\mu_x \to 0$ olur.

*4. madde.* $B$, her $p(A)$ ile, dolayısıyla $h \in C(K)$ olmak üzere her $h(A)$ ile değişmelidir. Demek ki $\int h \, d\mu_{x, B y} = \langle B^* x, h(A) y \rangle = \int h \, d\mu_{B^* x, y}$ ve $\mu_{x, B y} = \mu_{B^* x, y}$ olur. $f$'nin integralini almak $\langle x, f(A) B y \rangle = \langle x, B f(A) y \rangle$ verir.
:::

$B_b(K)$ üzerindeki $f \mapsto f(A)$ dönüşümüne $A$'nın **Borel fonksiyonel hesabı** (Borel functional calculus) denir. İspat yalnızca sürekli hesabı kullandı: $C(K)$'den $B(\mathcal{H})$'ye, $\overline{f}(A) = f(A)^*$, $1(A) = I$ ve $\lVert f(A) \rVert \le \lVert f \rVert_\infty$ olan doğrusal ve çarpımsal bir $f \mapsto f(A)$ dönüşümü. Herhangi bir kompakt $K \subseteq \mathbb{C}$ ve böyle herhangi bir dönüşüm için aynı akıl yürütme, $K$ üzerinde $\mu_{x, y}$ ölçülerini ve $B_b(K)$'ye, 1-3. maddeleri sağlayan bir genişleme verir. @sec:spbd-normal bunu normal operatörler için kullanır.

::: pitfall
$\lVert f(A) \rVert \le \lVert f \rVert_\infty$ sınırındaki eşitsizlik Borel $f$ için kesin olabilir, oysa sürekli $f$ için bir eşitliktir. $L^2[0, 1]$ üzerindeki $M_x$ için hiçbir $\mu_u$ spektral ölçüsünün atomu yoktur (@ex:spbd-position); dolayısıyla $f = \chi_{\{1/2\}}$ için, $\lVert f \rVert_\infty = 1$ olduğu hâlde, bütün $u$ için $\lVert f(M_x) u \rVert^2 = \mu_u(\{\frac12\}) = 0$ ve $f(M_x) = 0$ olur.
:::

::: check chk:spbd-borel
1. $\lVert x \rVert = 2$ ile $A x = 3 x$ olsun. $\mu_x$'i ve $f \in B_b(K)$ için $f(A) x$'i bulun.
2. Her $x$ için $\mu_x(N) = 0$ olan bir $N$ Borel kümesinin dışında $f = g$ olsun. $f(A) = g(A)$ olduğunu gösterin.
:::
