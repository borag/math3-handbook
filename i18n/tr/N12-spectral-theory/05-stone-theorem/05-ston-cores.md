---
title: "Öz tanım kümeleri ve değişmez tanım kümeleri"
source: content/N12-spectral-theory/05-stone-theorem/05-ston-cores.md
source_hash: "8f1b3306"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Öz-eşlenik bir operatör çoğu zaman önce iyi fonksiyonlardan oluşan küçük bir uzay üzerinde bilinir. Grup, bu uzayın bir öz tanım kümesi (@def:ubd-core) olup olmadığı için basit bir test verir.

::: theorem thm:ston-core (Değişmez tanım kümeleri öz tanım kümeleridir)
$A$ öz-eşlenik olsun ve $D \subset D(A)$, her gerçek $t$ için $e^{itA} D \subset D$ olan yoğun bir alt uzay olsun. O zaman $D$, $A$ için bir öz tanım kümesidir.
:::

::: proof
$U(t) = e^{itA}$ olsun; $B = A|_D$ ise yoğun tanımlı simetrik bir operatördür. $y \perp \operatorname{ran}(B + i)$, $x \in D$ ve $g(t) = \langle y, U(t) x \rangle$ olsun. @prop:ston-exp önermesinin 3. maddesi gereğince $g'(t) = \langle y, i A U(t) x \rangle$'dir ve $U(t) x \in D$ olduğundan $\langle y, (A + i) U(t) x \rangle = 0$'dır, dolayısıyla $g' = g$'dir. O zaman $g(t) = e^t g(0)$ sınırlıdır, dolayısıyla $\langle y, x \rangle = g(0) = 0$'dır ve $D$ yoğun olduğundan $y = 0$'dır. $\operatorname{ran}(B - i)$ için $g' = -g$ ve $t \to -\infty$ aynı sonucu verir.

Demek ki $\operatorname{ran}(B \pm i)$ yoğundur ve @cor:sadj-essential-criterion gereğince $B$ esasen öz-eşleniktir. $\overline B$ kapanışı öz-eşleniktir ve $\overline B \subset A$'dır, dolayısıyla $A = A^* \subset \overline B^* = \overline B$'dir. Buradan $\overline B = A$ çıkar.
:::

Önemli olan değişmezliktir: o olmadan $D(A)$'nın yoğun bir alt uzayı bir öz tanım kümesi olmayabilir; @ex:spub-periodic örneğindeki $P_0$ periyodik operatörünün tanım kümesinde $C_c^\infty(0, 1)$ böyledir ve oradaki kapanışı, $u(0) = u(1) = 0$ olan operatördür.

::: example ex:ston-cores-free (Momentum ve Laplasyen için öz tanım kümeleri)
@ex:ston-translations örneğindeki $T(s)$ ötelemeleri $C_c^\infty(\mathbb{R})$'yi kendi içine götürür; $C_c^\infty(\mathbb{R})$ ise $L^2$'de yoğundur ve $H^1(\mathbb{R})$'nin içindedir. Demek ki $C_c^\infty(\mathbb{R})$, $P = -i \, d/dx$ için bir öz tanım kümesidir; $\mathcal{S}(\mathbb{R})$ de öyledir. $H^2(\mathbb{R}^n)$ üzerinde $H = -\Delta$ için @thm:fpde-schrodinger teoreminin 2. maddesi, $e^{-itH}$'nin $\mathcal{S}(\mathbb{R}^n)$'yi kendi üzerine örten olarak götürdüğünü söyler ve $\mathcal{S}(\mathbb{R}^n) \subset H^2(\mathbb{R}^n)$ yoğundur (@prop:ftr-schwartz-dense). Demek ki $\mathcal{S}(\mathbb{R}^n)$, $-\Delta$ için bir öz tanım kümesidir ve @prop:ubd-laplacian-core önermesindeki gibi bir kesme fonksiyonu gerekmez.
:::

## Genleşmeler

Bir genleşme, bir fonksiyonu uzatır ve normunu korur. Onun altında Laplasyen ve Coulomb potansiyeli, çarpanın kuvvetleriyle ölçeklenir; bu da Bölüm 10'un virial teoremini verir.

::: proposition prop:ston-dilation (Genleşme grubu)
$L^2(\mathbb{R}^n)$ üzerinde gerçek $\theta$ için $(U(\theta) f)(x) = e^{n\theta/2} f(e^\theta x)$ olsun.

1. $U$ güçlü sürekli bir üniter gruptur.
2. $\mathcal{S}(\mathbb{R}^n)$, $D$ üretecinin bir öz tanım kümesidir ve $f \in \mathcal{S}(\mathbb{R}^n)$ için $D f = -i (x \cdot \nabla f + \frac n2 f)$'dir.
3. $\mathcal{F} U(\theta) = U(-\theta) \mathcal{F}$ ve $U(\theta) (-\Delta) U(\theta)^{-1} = e^{-2\theta} (-\Delta)$'dır. $V$, $\mathbb{R}^n$ üzerinde $r > 0$ için $V(rx) = r^{-\beta} V(x)$ olan bir Borel fonksiyonu ise $U(\theta) M_V U(\theta)^{-1} = e^{-\beta\theta} M_V$'dir.
:::

::: proof
*Madde 1.* @exr:ston-dilation-unitary gereğince her $U(\theta)$ üniterdir ve $U(\theta + \varphi) = U(\theta) U(\varphi)$'dir. Desteği $|x| \le r$ içinde olan $f \in C_c(\mathbb{R}^n)$ için, $|\theta| \le 1$ olan $U(\theta) f$'lerin desteği $|x| \le e r$ içindedir ve bunlar $f$'ye düzgün, dolayısıyla $L^2$'de yakınsar. Bir $3\varepsilon$ argümanı bunu her $f$'ye genişletir.

*Madde 2.* Genleşmeler $\mathcal{S}(\mathbb{R}^n)$'yi kendi üzerine örten olarak götürür. $f \in \mathcal{S}(\mathbb{R}^n)$ için zincir kuralı şunu verir:
$$ \frac{\partial}{\partial\theta} (U(\theta) f)(x) = e^{n\theta/2} ( \frac n2 f(e^\theta x) + e^\theta x \cdot \nabla f(e^\theta x) ) = (U(\theta) g)(x) , \qquad g = x \cdot \nabla f + \frac n2 f \in \mathcal{S} . $$
Demek ki noktasal olarak $U(\theta) f - f = \int_0^\theta U(\varphi) g \, d\varphi$'dir; bu $L^2$'de de geçerlidir, çünkü iki tarafın da her $y \in C_c(\mathbb{R}^n)$ ile iç çarpımı $\int_0^\theta \langle y, U(\varphi) g \rangle \, d\varphi$'dir (birincisi için @thm:fub-fubini gereğince). Buradan $L^2$'de $(U(\theta) f - f)/\theta = \frac1\theta \int_0^\theta U(\varphi) g \, d\varphi \to g$ olur, dolayısıyla $f \in D(D)$ ve $i D f = g$'dir. $\mathcal{S}(\mathbb{R}^n)$ uzayı yoğun ve değişmezdir, dolayısıyla @thm:ston-core gereğince bir öz tanım kümesidir.

*Madde 3.* Dönüşümde $x \mapsto e^{-\theta} x$ değişken değiştirmesi $\widehat{U(\theta) f}(\xi) = e^{-n\theta/2} \hat f(e^{-\theta} \xi) = (U(-\theta) \hat f)(\xi)$ verir. O zaman $\mathcal{F} U(\theta) (-\Delta) U(-\theta) \mathcal{F}^{-1} = U(-\theta) M_{4\pi^2 |\xi|^2} U(\theta)$'dır; bu, genleşmelerin koruduğu $\{ \hat f : |\xi|^2 \hat f \in L^2 \}$ tanım kümesi üzerinde $4\pi^2 |e^{-\theta} \xi|^2 = e^{-2\theta} 4\pi^2 |\xi|^2$ ile çarpar. Son olarak $(U(\theta) M_V U(-\theta) f)(x) = e^{n\theta/2} V(e^\theta x) e^{-n\theta/2} f(x) = e^{-\beta\theta} V(x) f(x)$'tir.
:::

Demek ki $U(\theta)$, $V$'nin $-\beta$ dereceli homojen olduğu (Coulomb için $\beta = 1$) $H = -\Delta + V$'yi $e^{-2\theta}(-\Delta) + e^{-\beta\theta} V$'ye dönüştürür. Bir $\psi$ özvektörü için $\langle U(\theta) \psi, H U(\theta) \psi \rangle$'nin $0$'daki $\theta$-türevi $0$ olmalıdır; bu da $2 \langle \psi, -\Delta \psi \rangle = \beta \langle \psi, -V \psi \rangle$ verir; Bölüm 10 bu virial teoremini ispatlar. @fig:ston-dilation içindeki resim bir tümseğin genleşmelerini gösteriyor.

::: figure fig:ston-dilation {fig=n12-ston-dilation width=0.95}
(a) $f(x) = (1 - x^2)^2$ tümseği ve $\theta = \pm 0.5$ için $U(\theta) f$. (b) $|U(\theta) f|^2$ yoğunlukları; hepsinin alanı $\frac{256}{315}$'tir.
:::

::: check chk:ston-cores
1. $f \in \mathcal{S}(\mathbb{R})$ gerçek olsun. $D$, @prop:ston-dilation önermesindeki gibi olmak üzere, $\langle f, D f \rangle = 0$ olduğunu gösterin.
2. $L^2(\mathbb{R})$'nin alt uzayı olarak $C_c^\infty(0, \infty)$'un genleşmeler altında değişmez olduğunu, ötelemeler altında ise değişmez olmadığını gösterin.
:::
