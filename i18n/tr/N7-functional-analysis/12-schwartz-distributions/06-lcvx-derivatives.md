---
title: "Türevler ve yakınsama"
source: content/N7-functional-analysis/12-schwartz-distributions/06-lcvx-derivatives.md
source_hash: "8617103d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısmi integrasyon bir türevi, bir işaretle, test fonksiyonuna aktarır. Bir distribüsyon için bu, tanımın kendisidir.

::: definition def:lcvx-derivative (Bir distribüsyonun türevi)
$u \in \mathcal{D}'(\Omega)$ olsun ve $\alpha$ bir çoklu indis olsun. $u$'nun $\alpha$ mertebeli türevi, yani **distribüsyonun türevi** (derivative of a distribution), şudur:
$$ \langle \partial^\alpha u , \varphi \rangle = (-1)^{|\alpha|} \langle u , \partial^\alpha \varphi \rangle \qquad (\varphi \in C_c^\infty(\Omega)) . $$ {#eq:lcvx-derivative}
:::

::: lean def:lcvx-derivative
:::

$\mathcal{D}_K$ üzerinde $|\langle u, \varphi \rangle| \le C p_m(\varphi)$ ise orada $|\langle \partial^\alpha u, \varphi \rangle| \le C p_{m + |\alpha|}(\varphi)$ olur. Demek ki her distribüsyonun her mertebeden türevi vardır ve $\partial^\alpha \partial^\beta u = \partial^{\alpha + \beta} u$'dur. $g \in C^k(\Omega)$ ve $|\alpha| \le k$ ise, kısmi integrasyon ve Fubini teoremi gereğince, $\partial^\alpha u_g = u_{\partial^\alpha g}$ olur.

$\mathbb{R}$ üzerinde $\langle \delta', \varphi \rangle = - \varphi'(0)$ ve genel olarak $\langle \partial^\alpha \delta, \varphi \rangle = (-1)^{|\alpha|} \partial^\alpha \varphi(0)$'dır. Demek ki @prop:lcvx-point-support gereğince desteği $0$ noktası olan bir distribüsyon, sonlu bir $\sum_{|\alpha| \le m} (-1)^{|\alpha|} c_\alpha \, \partial^\alpha \delta$ toplamıdır.

## Sıçramalar, köşeler ve logaritmalar

$H = \mathbf{1}_{(0, \infty)}$, $\mathbb{R}$ üzerindeki Heaviside fonksiyonu olsun.

::: proposition prop:lcvx-heaviside (Doğru üzerinde üç türev)
1. $H' = \delta$.
2. $\big( \frac12 |x| \big)' = \frac12 \operatorname{sign} x$ ve $\big( \frac12 |x| \big)'' = \delta$.
3. $(\log |x|)' = \operatorname{pv} \frac{1}{x}$.
:::

::: proof
Madde 1. $\langle H', \varphi \rangle = - \int_0^\infty \varphi'(x) \, dx = \varphi(0)$'dır.

Madde 2. Her yarı doğru üzerinde kısmi integrasyon yapın. Sınır terimleri sıfırdır; $0$'da bunun nedeni $x$ çarpanıdır:
$$ - \int_0^\infty \frac{x}{2} \varphi'(x) \, dx = \int_0^\infty \frac12 \varphi(x) \, dx , \qquad - \int_{-\infty}^0 \frac{-x}{2} \varphi'(x) \, dx = - \int_{-\infty}^0 \frac12 \varphi(x) \, dx . $$
Demek ki $(\frac12 |x|)' = \frac12 \operatorname{sign} x = H - \frac12$ olur ve 1. madde $(\frac12 |x|)'' = H' = \delta$ verir.

Madde 3. $\log |x|$ fonksiyonu yerel integrallenebilirdir, dolayısıyla baskın yakınsaklık gereğince şu geçerlidir:
$$ \langle (\log |x|)', \varphi \rangle = - \int \log |x| \, \varphi'(x) \, dx = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx . $$
$[\varepsilon, \infty)$ ve $(-\infty, -\varepsilon]$ üzerinde kısmi integrasyon şunu verir:
$$ - \int_{|x| \ge \varepsilon} \log |x| \, \varphi'(x) \, dx = \log \varepsilon \, \big( \varphi(\varepsilon) - \varphi(-\varepsilon) \big) + \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx . $$
Birinci terim en çok $2 \varepsilon |\log \varepsilon| \sup |\varphi'|$'dür ve bu, $0$'a yakınsar. İkincisi $\langle \operatorname{pv} \frac1x, \varphi \rangle$'ye yakınsar.
:::

::: lean prop:lcvx-heaviside
:::

2\. madde yine @eq:lcvx-corner eşitliğidir. Türev, bir sıçramayı bir delta olarak, bir köşeyi ise türevin bir sıçraması olarak görür (@exr:lcvx-jump).

## Pürüzsüz fonksiyonlarla çarpma

$a \in C^\infty(\Omega)$ ve $u \in \mathcal{D}'(\Omega)$ olsun. Çarpım şudur:
$$ \langle a u , \varphi \rangle = \langle u , a \varphi \rangle . $$
Bu bir distribüsyondur, çünkü Leibniz kuralı gereğince $\mathcal{D}_K$ üzerinde $p_m(a \varphi) \le c \, p_m(\varphi)$ olur. $u = u_g$ için $a g$'dir. Leibniz kuralı geçerlidir:
$$ \langle \partial_j (a u), \varphi \rangle = - \langle u, a \, \partial_j \varphi \rangle = - \langle u, \partial_j (a \varphi) - (\partial_j a) \varphi \rangle = \langle a \, \partial_j u + (\partial_j a) u , \varphi \rangle . $$
Delta için $a \delta = a(0) \delta$'dır. İki distribüsyonun genel olarak bir çarpımı yoktur: $(n \mathbf{1}_{[0, 1/n]})^2$'nin limiti yoktur.

## Distribüsyonların yakınsaması

Her $\varphi$ test fonksiyonu için $\langle u_j, \varphi \rangle \to \langle u, \varphi \rangle$ ise bir $u_j \in \mathcal{D}'(\Omega)$ dizisi $u$'ya yakınsar. Buna **distribüsyonların yakınsaması** (convergence of distributions) denir. İki olgu onu kullanmayı kolaylaştırır.

1. $u_j \to u$ ise, $\varphi$ yerine $\partial^\alpha \varphi$ ile @eq:lcvx-derivative gereğince, her $\alpha$ için $\partial^\alpha u_j \to \partial^\alpha u$ olur.
2. $\langle u_j, \varphi \rangle$ her $\varphi$ için yakınsıyorsa, her $\mathcal{D}_K$ Fréchet uzayı üzerinde $Y = \mathbb{C}$ ile @thm:lcvx-frechet-baire teoreminin 2. maddesi gereğince, limitler bir distribüsyon tanımlar.

Demek ki yakınsak bir distribüsyon serisinin türevi, hiçbir düzgün yakınsaklık koşulu olmadan, terim terim alınabilir.

::: proposition prop:lcvx-limits (İki limit)
$\mathbb{R}$ üzerinde, $n \to \infty$ iken:

1. $\mathcal{D}'(\mathbb{R})$'de $\sin(n x) \to 0$;
2. $\mathcal{D}'(\mathbb{R})$'de $n \mathbf{1}_{[0, 1/n]} \to \delta$.
:::

::: proof
Madde 1. Kısmi integrasyon şunu verir:
$$ \Big| \int \sin(n x) \, \varphi(x) \, dx \Big| = \Big| \frac1n \int \cos(n x) \, \varphi'(x) \, dx \Big| \le \frac1n \int |\varphi'| \, dx , $$
ve sağ taraf $0$'a yakınsar.

Madde 2. $n \int_0^{1/n} dx = 1$ olduğundan şu geçerlidir:
$$ \Big| n \int_0^{1/n} \varphi(x) \, dx - \varphi(0) \Big| \le n \int_0^{1/n} |\varphi(x) - \varphi(0)| \, dx \le \sup_{0 \le x \le 1/n} |\varphi(x) - \varphi(0)| , $$
ve $\varphi$ sürekli olduğundan sağ taraf $0$'a yakınsar.
:::

::: lean prop:lcvx-limits
:::

@fig:lcvx-delta içindeki resim 2. maddeyi ve genişliği küçülen Gauss fonksiyonlarını (@exr:lcvx-approx-identity) gösteriyor. @fig:lcvx-sin içindeki resim 1. maddeyi gösteriyor: $\sin(n x)$ yalnızca $\pi$'nin katlarında yakınsar, yine de eşleşmeler $0$'a yakınsar.

::: figure fig:lcvx-delta {fig=n7-lcvx-delta width=0.95}
Solda: $n = 1$, $4$ ve $16$ için, her birinin alanı $1$ olan $n \mathbf{1}_{[0, 1/n]}$ fonksiyonları. Sağda: $s = 1$, $0.3$ ve $0.1$ için $e^{-x^2/(2 s^2)} / (s \sqrt{2 \pi})$ Gauss fonksiyonları.
:::

::: figure fig:lcvx-sin {fig=n7-lcvx-sin width=0.95}
Solda: bir $\varphi$ test fonksiyonu için $\sin(20 x) \, \varphi(x)$ çarpımı; $\pm \varphi$ kesikli çizilmiş zarflardır. Sağda: $n = 1, \dots, 30$ için $\int \sin(n x) \, \varphi(x) \, dx$ eşleşmesi.
:::

## Dirac tarağı

$k \in \mathbb{Z}$ olmak üzere $2 \pi k$ noktalarındaki deltaların toplamı bir $\sum_k \delta_{2 \pi k}$ distribüsyonudur, çünkü bir test fonksiyonunun desteğinde bu noktalardan yalnızca sonlu sayıda vardır. Bu distribüsyon trigonometrik polinomların bir limitidir:
$$ \frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x} \to \sum_{k \in \mathbb{Z}} \delta_{2 \pi k} \qquad \text{uzay: } \mathcal{D}'(\mathbb{R}) \text{, limit: } N \to \infty . $$ {#eq:lcvx-comb}
Bunu ispatsız ifade ediyoruz. $\varphi$ ile eşleşmesi alındığında bu, N8'in ispatladığı $\sum_k \varphi(2 \pi k) = \frac{1}{2 \pi} \sum_k \int \varphi(x) e^{i k x} \, dx$ Poisson toplama formülüdür. @fig:lcvx-comb içindeki resim kısmi toplamları gösteriyor. Bunlar $2 \pi k$ noktalarında büyür ve arada salınır.

::: figure fig:lcvx-comb {fig=n7-lcvx-comb width=0.95}
$N = 3$ ve $N = 10$ için, $[-8, 8]$ üzerinde $\frac{1}{2 \pi} \sum_{|k| \le N} e^{i k x}$ kısmi toplamları. $0$ ve $\pm 2 \pi$'deki tepelerin yükseklikleri $(2 N + 1)/(2 \pi)$'dir.
:::

::: check chk:lcvx-derivatives
1. $\langle \delta'', \varphi \rangle$ ve $\langle x \delta'', \varphi \rangle$'yi hesaplayın. $x \delta''$'yü $\delta'$ cinsinden yazın.
2. $\mathbb{R}$ üzerinde $|x|$'in ikinci türevini distribüsyon olarak bulun.
3. $\cos(n x)$, $\mathcal{D}'(\mathbb{R})$'de yakınsar mı? $n \cos(n x)$ yakınsar mı?
:::
