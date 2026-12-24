---
title: "Merdiven operatörleri"
source: content/N12-spectral-theory/10-schrodinger-operators/02-schr-ladder.md
source_hash: "ee873d80"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce $\mathcal{S}(\mathbb{R})$ üzerinde alınan $H = -\frac{d^2}{dx^2} + x^2$ operatörüne **kuantum harmonik salınıcı** (quantum harmonic oscillator) denir. $\mathcal{S}(\mathbb{R})$ üzerinde şöyle olsun:
$$ a = \frac{1}{\sqrt 2} \Big( x + \frac{d}{dx} \Big) , \qquad a^* = \frac{1}{\sqrt 2} \Big( x - \frac{d}{dx} \Big) . $$ {#eq:schr-ladder}
İkisi de $\mathcal{S}(\mathbb{R})$'yi kendi içine götürür ve kısmi integrasyon $f, g \in \mathcal{S}(\mathbb{R})$ için $\langle a f, g \rangle = \langle f, a^* g \rangle$ verir. $a$ operatörüne **yok etme operatörü** (annihilation operator), $a^*$'a **yaratma operatörü** (creation operator) denir; ikisi birlikte merdiven operatörleridir. N8, @eq:uncp-ladder içindeki $C, D$ çiftini kullandı; bu, bir ölçek değişikliğinden sonra aynı çifttir.

::: proposition prop:schr-ladder (Merdiven operatörleri)
$\mathcal{S}(\mathbb{R})$ üzerinde, $[a, a^*] = a a^* - a^* a$ ile:

1. $[a, a^*] = 1$;
2. $H = 2 a^* a + 1 = 2 a a^* - 1$;
3. $H a^* = a^* (H + 2)$ ve $H a = a (H - 2)$.
:::

::: proof
$f \in \mathcal{S}(\mathbb{R})$ için
$$ 2 a a^* f = (x + \tfrac{d}{dx})(x f - f') = x^2 f - x f' + f + x f' - f'' = -f'' + x^2 f + f , $$
$$ 2 a^* a f = (x - \tfrac{d}{dx})(x f + f') = x^2 f + x f' - f - x f' - f'' = -f'' + x^2 f - f . $$
Farkları 1. maddeyi, her satır da 2. maddenin bir biçimini verir. 3. madde için, 1. ve 2. maddeler $H a^* = 2 a^* (a a^*) + a^* = 2 a^* (a^* a + 1) + a^* = a^* (H + 2)$ ve $H a = (2 a a^* - 1) a = a (2 a^* a - 1) = a (H - 2)$ verir.
:::

3\. madde merdivendir: $H f = \lambda f$ ise $H a^* f = (\lambda + 2) a^* f$ ve $H a f = (\lambda - 2) a f$'dir. Aşağı inmek bir yerde durmak zorundadır, çünkü $f \ne 0$ için $\langle f, H f \rangle = \lVert f' \rVert^2 + \lVert x f \rVert^2 > 0$'dır. $a \varphi_0 = 0$ olan bir fonksiyonda durur, yani $\varphi_0' = -x \varphi_0$'dır, dolayısıyla, $\int e^{-x^2} \, dx = \sqrt\pi$ ile normlanınca, $\varphi_0(x) = \pi^{-1/4} e^{-x^2/2}$'dir. Yukarı çıkmak için şöyle olsun:
$$ \varphi_n = \frac{1}{\sqrt{n!}} (a^*)^n \varphi_0 , \qquad n \ge 0 . $$ {#eq:schr-phi}
O zaman tanım gereğince $a^* \varphi_n = \sqrt{n+1} \, \varphi_{n+1}$, tümevarımla da $a \varphi_n = \sqrt n \, \varphi_{n-1}$'dir: 1. madde gereğince
$$ a \varphi_{n+1} = \frac{(a^* a + 1) \varphi_n}{\sqrt{n+1}} = \frac{\sqrt n \, a^* \varphi_{n-1} + \varphi_n}{\sqrt{n+1}} = \sqrt{n+1} \, \varphi_n . $$
Demek ki $H \varphi_n = (2 a^* a + 1) \varphi_n = (2n + 1) \varphi_n$ ve $\lVert \varphi_{n+1} \rVert^2 = \langle \varphi_n, a a^* \varphi_n \rangle / (n + 1) = \lVert \varphi_n \rVert^2$'dir. Simetrik $H$'nin farklı özdeğerler için özvektörleri ortogonaldir, dolayısıyla $\varphi_n$'ler ortonormaldir. @eq:plch-hermite-step gereğince, N8'in $H_n$ Hermite polinomları için $(x - \frac{d}{dx})(H_n(x) e^{-x^2/2}) = H_{n+1}(x) e^{-x^2/2}$'dir, dolayısıyla
$$ \varphi_n(x) = \big( 2^n n! \sqrt\pi \big)^{-1/2} H_n(x) \, e^{-x^2/2} . $$ {#eq:schr-hermite}
Bu Hermite fonksiyonları, @def:plch-hermite tanımının $e^{-\pi x^2}$'ye ait olan $h_n$'leri değildir. @fig:schr-ladder onları düzeylerinin üzerinde gösteriyor.

::: figure fig:schr-ladder {fig=n12-schr-ladder width=0.95}
$x^2$ potansiyeli, $n = 0, \ldots, 4$ için $2n + 1$ düzeyleri ve her düzeyin üzerine ölçekli çizilmiş $\varphi_n$ Hermite fonksiyonu. Sağdaki oklar, bir düzeyi $2$ kadar yükselten $a^*$ ve onu alçaltan $a$'dır; $a$, $\varphi_0$'ı $0$'a gönderir.
:::

::: example ex:schr-first-hermite (İlk üç Hermite fonksiyonu)
$\varphi_0 = \pi^{-1/4} e^{-x^2/2}$ ve $\varphi_0' = -x \varphi_0$'dan $\varphi_1 = a^* \varphi_0 = \frac{1}{\sqrt 2} (x \varphi_0 + x \varphi_0) = \sqrt 2 \, x \varphi_0$ elde edilir. Sonra $(x - \frac{d}{dx})(x \varphi_0) = x^2 \varphi_0 - \varphi_0 + x^2 \varphi_0 = (2x^2 - 1) \varphi_0$'dır, dolayısıyla
$$ \varphi_1(x) = \frac{\sqrt 2 \, x}{\pi^{1/4}} e^{-x^2/2} , \qquad \varphi_2(x) = \frac{a^* \varphi_1}{\sqrt 2} = \frac{2x^2 - 1}{\sqrt 2 \, \pi^{1/4}} e^{-x^2/2} . $$
Bunlar, $H_1 = 2x$ ve $H_2 = 4x^2 - 2$ için @eq:schr-hermite ile uyuşur.
:::

N8, spektrumda başka hiçbir şey olmadığını gösterir. $(V f)(y) = (2\pi)^{-1/4} f(y / \sqrt{2\pi})$ olsun. $y = \sqrt{2\pi} \, x$ değişken değiştirmesi, $V$'nin $L^2(\mathbb{R})$ üzerinde üniter olduğunu ve $\mathcal{S}(\mathbb{R})$'yi kendi üzerine örten biçimde götürdüğünü gösterir. @prop:uncp-oscillator ve @prop:spub-oscillator önermelerinin operatörü olan $A = -\frac{d^2}{dx^2} + 4\pi^2 x^2$ için zincir kuralı, $\mathcal{S}(\mathbb{R})$ üzerinde $V A V^{-1} = 2\pi H$ verir. @def:plch-hermite gereğince $V e_n$, $H_n(y) e^{-y^2/2}$'nin pozitif bir katı ve bir birim vektördür, dolayısıyla $V e_n = \varphi_n$'dir.

::: corollary cor:schr-oscillator-spectrum (Salınıcının spektrumu)
$\mathcal{S}(\mathbb{R})$ üzerindeki $H$'nin $\bar H$ kapanışı öz-eşleniktir. $\varphi_n$'ler $L^2(\mathbb{R})$'nin bir ortonormal tabanını oluşturur, $\bar H \varphi_n = (2n + 1) \varphi_n$'dir ve
$$ \sigma(\bar H) = \{ 2n + 1 : n \ge 0 \} , $$
burada her özdeğer basittir. Bir $f$ Borel fonksiyonu için, $D(f(\bar H)) = \{ u : \sum_n |f(2n + 1)|^2 |\langle \varphi_n, u \rangle|^2 < \infty \}$ üzerinde $f(\bar H) u = \sum_{n \ge 0} f(2n + 1) \langle \varphi_n, u \rangle \varphi_n$'dir.
:::

::: proof
$V$, $\mathcal{S}(\mathbb{R})$ üzerindeki $A$'nın grafiğini $2\pi H$'nin grafiğine örten biçimde götürür, dolayısıyla kapanışları da birbirine götürür ve $\bar H = (2\pi)^{-1} V \bar A V^{-1}$'dir. @prop:spub-oscillator gereğince $\bar A$, $e_n$ özvektörleri, $2\pi(2n + 1)$ özdeğerleri ve bunlara karşılık gelen spektrum ve fonksiyonel hesapla öz-eşleniktir; $V$, $V e_n = \varphi_n$ ile, bunu taşır. $e_n$'ler bir taban oluşturduğundan (@thm:plch-hermite-basis) $\varphi_n$'ler de bir taban oluşturur. $2n + 1$ için bir özvektör, $m \ne n$ olan her $\varphi_m$'ye ortogonaldir, dolayısıyla $\varphi_n$'nin bir katıdır.
:::

Kuantum mekaniğinde $2n + 1$, $n$ numaralı durumun enerjisidir ve $a^*$, enerjisi $2$ olan bir kuantum ekler.

::: check chk:schr-ladder
1. $x \varphi_n = \frac{1}{\sqrt 2} \big( \sqrt n \, \varphi_{n-1} + \sqrt{n+1} \, \varphi_{n+1} \big)$ olduğunu gösterin.
2. $L^2(\mathbb{R})$'deki hiçbir $f \ne 0$ neden $a^* f = 0$'ı sağlamaz?
:::
