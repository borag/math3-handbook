---
title: "Bir noktada yakınsaklık"
source: content/N8-fourier-analysis/02-convergence-summability/03-fejr-pointwise.md
source_hash: "591a7330"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın sonuçları Bölüm 1'deki Riemann-Lebesgue lemmasına dayanır: integrallenebilir $g$ için $|n| \to \infty$ iken $\hat g(n) \to 0$ olur. $\hat g(\pm n)$ ile bu, $N \to \infty$ iken $\int_{-\pi}^{\pi} g(t) \sin Nt \, dt \to 0$ ve $\int_{-\pi}^{\pi} g(t) \cos Nt \, dt \to 0$ verir.

## Yerelleştirme

Sinüsün toplam formülü, $D_N$'nin kapalı biçimini ikiye ayırır:
$$ D_N(t) = \frac{\sin Nt \cos \frac{t}{2} + \cos Nt \sin \frac{t}{2}}{\sin \frac{t}{2}} = \sin Nt \cot \frac{t}{2} + \cos Nt , \qquad 0 < |t| \le \pi . $$ {#eq:fejr-dirichlet-split}

::: proposition prop:fejr-localization (Yerelleştirme) {lean="none: Mathlib has no Dirichlet kernel and no localization principle"}
1. $g$, $[-\pi, \pi]$ üzerinde integrallenebilir ve $0 < \delta \le \pi$ olsun. O zaman $N \to \infty$ iken $\int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt \to 0$ olur.
2. $f$ ve $g$ çember üzerinde integrallenebilir ve $\theta$'yı içeren bir açık aralık üzerinde eşit olsun. O zaman $N \to \infty$ iken $S_N f(\theta) - S_N g(\theta) \to 0$ olur.
:::

::: proof
Madde 1. $\delta \le |t| \le \pi$ için $G(t) = g(t) \cot \frac{t}{2}$ ve $|t| < \delta$ için $G(t) = 0$ olsun; $g_\delta$ da $g$ ile $\delta \le |t| \le \pi$ kümesinin gösterge fonksiyonunun çarpımı olsun. Bu küme üzerinde $|\cot \frac{t}{2}| \le 1/\sin \frac{\delta}{2}$'dir, dolayısıyla $G$ integrallenebilirdir. @eq:fejr-dirichlet-split gereğince şu geçerlidir:
$$ \int_{\delta \le |t| \le \pi} g(t) D_N(t) \, dt = \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \int_{-\pi}^{\pi} g_\delta(t) \cos Nt \, dt , $$
ve iki integral de Riemann-Lebesgue lemması gereğince $0$'a yakınsar.

Madde 2. $(\theta - \delta, \theta + \delta)$ üzerinde $f = g$ olacak biçimde $\delta \in (0, \pi]$ seçin ve $h = f - g$ olsun. @prop:fejr-dirichlet-formula gereğince şu geçerlidir:
$$ S_N f(\theta) - S_N g(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} h(\theta - t) D_N(t) \, dt = \frac{1}{2\pi} \int_{\delta \le |t| \le \pi} h(\theta - t) D_N(t) \, dt , $$
çünkü $|t| < \delta$ için $h(\theta - t) = 0$'dır. $t \mapsto h(\theta - t)$ fonksiyonuna uygulanan madde 1, bunun $0$'a yakınsadığını gösterir.
:::

Madde 2'ye **Riemann yerelleştirme ilkesi** (Riemann localization principle) denir [@riemann1867]. @fig:fejr-localization içindeki resim bunu $w$ kare dalgası ve $(\frac{\pi}{4}, \frac{3\pi}{4})$ üzerinde $1$, başka her yerde $0$ olan $g$ fonksiyonu için gösteriyor.

::: figure fig:fejr-localization {fig=n8-fejr-localization width=0.95}
(a) $w$ kare dalgası ve $(\frac{\pi}{4}, \frac{3\pi}{4})$ üzerinde $1$'e eşit olan $g$ fonksiyonu, $S_{20} w$ ve $S_{20} g$ ile birlikte. $\frac{\pi}{2}$ yakınında iki fonksiyon çakışır. (b) $N = 20$ ve $N = 80$ için $S_N w - S_N g$ farkı. $\frac{\pi}{2}$ yakınında $0$'a yakınsar; sıçramalardan uzakta $w - g$'ye yakınsar.
:::

## Dini testi

$D_N$ çift fonksiyon olduğundan, $[-\pi, 0]$ üzerinde $t \mapsto -t$ değişken değiştirmesi @prop:fejr-dirichlet-formula içindeki integrali $[0, \pi]$ üzerine katlar. $\frac{1}{2\pi} \int_0^\pi D_N = \frac12$ ile bu, her $c$ sayısı için şunu verir:
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_0^\pi \varphi(t) D_N(t) \, dt , \qquad \varphi(t) = f(\theta + t) + f(\theta - t) - 2c . $$ {#eq:fejr-symmetric}

::: theorem thm:fejr-dini (Dini testi) {lean="none: Mathlib has no Dini test for pointwise convergence of Fourier series"}
$f$ çember üzerinde integrallenebilir, $\theta$ bir nokta, $c$ bir sayı ve $\varphi$, @eq:fejr-symmetric içindeki gibi olsun. Eğer
$$ \int_0^\pi \frac{|\varphi(t)|}{t} \, dt < \infty , $$
ise $N \to \infty$ iken $S_N f(\theta) \to c$ olur.
:::

::: proof
$(0, \pi]$ üzerinde $\sin \frac{t}{2} \ge \frac{t}{\pi}$, dolayısıyla $|\cot \frac{t}{2}| \le \frac{\pi}{t}$'dir. $0 < t \le \pi$ için $G(t) = \varphi(t) \cot \frac{t}{2}$ ve $[-\pi, 0]$ üzerinde $G = 0$ olsun. Varsayım gereğince $\int |G| \le \pi \int_0^\pi |\varphi(t)|/t \, dt < \infty$'dur, dolayısıyla $G$ integrallenebilirdir. $\varphi_+$, $(0, \pi]$ üzerinde $\varphi$, $[-\pi, 0]$ üzerinde $0$ olsun; $f$ integrallenebilir olduğundan $\varphi_+$ da integrallenebilirdir. @eq:fejr-symmetric ve @eq:fejr-dirichlet-split gereğince şu geçerlidir:
$$ S_N f(\theta) - c = \frac{1}{2\pi} \int_{-\pi}^{\pi} G(t) \sin Nt \, dt + \frac{1}{2\pi} \int_{-\pi}^{\pi} \varphi_+(t) \cos Nt \, dt , $$
ve iki integral de Riemann-Lebesgue lemması gereğince $0$'a yakınsar.
:::

Buna **Dini testi** (Dini's test) denir [@dini1880]. $f$, $\theta$'da Lipschitz ise, yani bir $K$ ve bir $\eta > 0$ ile $|t| \le \eta$ için $|f(\theta + t) - f(\theta)| \le K |t|$ ise, koşul $c = f(\theta)$ için sağlanır. O zaman $(0, \eta]$ üzerinde $|\varphi(t)|/t \le 2K$'dir ve $[\eta, \pi]$ üzerinde bu oran en çok $|\varphi(t)|/\eta$'dır; bu da integrallenebilirdir. Demek ki seri, $f$'nin türevlenebilir olduğu yerde $f(\theta)$'ya yakınsar.

::: example ex:fejr-pointwise-waves (Kare dalga ve testere dişi)
Bir $\theta \in (0, \pi)$ noktasında $w$ kare dalgası $\theta$ yakınında sabittir, dolayısıyla $c = 1$ için $t = 0$ yakınında $\varphi = 0$'dır ve Dini testi $S_N w(\theta) \to 1$ verir. $\theta \in (-\pi, 0)$ için limit $-1$'dir. $\theta = 0$'da, $0 < t < \pi$ için $w(t) + w(-t) = 0$'dır, dolayısıyla $c = 0$ için $\varphi = 0$ olur. $\theta = \pi$'de, $0 < t < \pi$ için $w(\pi + t) = -1$ ve $w(\pi - t) = 1$'dir, dolayısıyla yine $c = 0$ işe yarar.

$(-\pi, \pi)$ üzerinde $v(\theta) = \theta$ testere dişi, her $\theta \in (-\pi, \pi)$ noktasında $K = 1$ ile Lipschitz'dir, dolayısıyla $S_N v(\theta) \to \theta$ olur. $\theta = \pi$'de, $0 < t < \pi$ için $v(\pi + t) + v(\pi - t) = (t - \pi) + (\pi - t) = 0$'dır. Demek ki iki seri de her yerde tek yönlü limitlerin ortalamasına yakınsar. $\theta = \frac{\pi}{2}$'de @eq:fejr-sawtooth-sum, Leibniz serisini verir: $2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$.
:::

## Dirichlet ve Jordan'ın testi

İkinci test bunun yerine $\theta$ yakınında sınırlı değişim ister. İspatı, $D_N$'nin aralıklar üzerindeki integralleri için bir sınır gerektirir.

::: lemma lem:fejr-dirichlet-integrals (Dirichlet çekirdeğinin integralleri sınırlıdır) {lean="none: Mathlib has no Dirichlet kernel"}
$M = \sup \big\{ \big| \int_a^b D_N(t) \, dt \big| : N \ge 0, \ 0 \le a \le b \le \pi \big\}$ sayısı sonludur.
:::

::: proof
Önce, $0 \le \alpha \le \beta$ için $\big| \int_\alpha^\beta \frac{\sin u}{u} \, du \big| \le 3$'tür. $|\sin u| \le u$ olduğundan $[\alpha, \beta]$'nın $[0, 1]$ içindeki parçasının katkısı en çok $1$'dir. $A \ge 1$ olan $[A, B]$ parçası üzerinde bir kısmi integrasyon şunu verir:
$$ \int_A^B \frac{\sin u}{u} \, du = \frac{\cos A}{A} - \frac{\cos B}{B} - \int_A^B \frac{\cos u}{u^2} \, du , $$
bunun mutlak değeri en çok $\frac1A + \frac1B + (\frac1A - \frac1B) = \frac2A \le 2$'dir.

Sonra, $(0, \pi]$ üzerinde $h(t) = \frac{1}{\sin(t/2)} - \frac{2}{t}$ olsun. $h$ süreklidir ve $t \to 0$ iken $h(t) = \frac{t/2 - \sin(t/2)}{(t/2) \sin(t/2)} \to 0$ olur, çünkü pay en çok $(t/2)^3/6$'dır. Demek ki bir $H$ sayısı için $(0, \pi]$ üzerinde $|h| \le H$ olur. Şimdi $D_N(t) = \frac{2 \sin((N + \frac12) t)}{t} + h(t) \sin \big( (N + \frac12) t \big)$'dir ve $u = (N + \frac12) t$ değişken değiştirmesi şunu verir:
$$ \Big| \int_a^b D_N(t) \, dt \Big| \le 2 \Big| \int_{(N + \frac12) a}^{(N + \frac12) b} \frac{\sin u}{u} \, du \Big| + \pi H \le 6 + \pi H . $$
:::

::: theorem thm:fejr-jordan (Dirichlet ve Jordan'ın testi) {lean="none: Mathlib has no Dirichlet-Jordan test for functions of bounded variation"}
$f$ çember üzerinde gerçek değerli ve integrallenebilir olsun ve bir $\eta \in (0, \pi]$ için $f$, $[\theta - \eta, \theta + \eta]$ üzerinde sınırlı değişimli olsun. O zaman $f(\theta+)$ ve $f(\theta-)$ tek yönlü limitleri vardır ve şu geçerlidir:
$$ S_N f(\theta) \to \tfrac12 \big( f(\theta+) + f(\theta-) \big) \qquad (N \to \infty) . $$
:::

::: proof
@thm:bv-jordan gereğince $f$, $[\theta - \eta, \theta + \eta]$ üzerinde bir sabit ile iki artan fonksiyonun farkının toplamıdır. Monoton fonksiyonların tek yönlü limitleri vardır, dolayısıyla $f(\theta\pm)$ vardır. $c = \frac12 (f(\theta+) + f(\theta-))$ olsun ve $\varphi$, @eq:fejr-symmetric içindeki gibi olsun.

Adım 1: $\varphi$'nin iki parçaya ayrılması. $(0, \eta]$ üzerinde $\varphi$, $t \mapsto f(\theta + t)$ ile $t \mapsto f(\theta - t)$'nin toplamından bir sabit çıkarılarak elde edilir, dolayısıyla orada sınırlı değişimlidir ve $t \to 0+$ iken $\varphi(t) \to 0$ olur. $\varphi(0) = 0$ alın; tek bir noktadaki değişiklik değişimi sonlu bırakır ve @eq:fejr-symmetric integralini değiştirmez. $[0, \eta]$ üzerinde @thm:bv-jordan gereğince, $p$ ve $n$ artan ve $p(0) = n(0) = 0$ olmak üzere $\varphi = p - n$ olur. $p(0+)$ ve $n(0+)$ limitleri vardır ve $\varphi(0+) = 0$ olduğundan eşittir; bunlara $d$ deyin. $(0, \eta]$ üzerinde $\psi_1 = p - d$ ve $\psi_2 = n - d$, ayrıca $\psi_1(0) = \psi_2(0) = 0$ olsun. O zaman $\psi_1$ ve $\psi_2$, $[0, \eta]$ üzerinde artandır ve negatif değildir, $t \to 0+$ iken $0$'a yakınsar ve $\varphi = \psi_1 - \psi_2$ olur.

Adım 2: $0$ yakınındaki integral. $\psi$, $[0, \delta]$ üzerinde artan ve $0 \le \psi \le \varepsilon$ olsun. $\psi$ artan olduğundan $0 \le s < \varepsilon$ için $E_s = \{ t \in [0, \delta] : \psi(t) > s \}$ kümesi boştur ya da sağ ucu $\delta$ olan bir aralıktır. $\psi(t) = \int_0^\varepsilon \mathbf{1}_{E_s}(t) \, ds$ yazın. $\mathbf{1}_{E_s}(t) D_N(t)$ integrantı $[0, \delta] \times [0, \varepsilon]$ üzerinde ölçülebilirdir ve $2N + 1$ ile sınırlıdır, dolayısıyla Fubini teoremi şunu verir:
$$ \Big| \int_0^\delta \psi(t) D_N(t) \, dt \Big| = \Big| \int_0^\varepsilon \Big( \int_{E_s} D_N(t) \, dt \Big) ds \Big| \le \varepsilon M , $$
burada $M$, @lem:fejr-dirichlet-integrals içindeki sayıdır.

Adım 3: limit. $\varepsilon > 0$ olsun. Adım 1 gereğince $\psi_1(\delta) \le \varepsilon$ ve $\psi_2(\delta) \le \varepsilon$ olan bir $\delta \in (0, \eta]$ vardır. $[0, \delta]$ üzerinde $\psi_1$ ve $\psi_2$'ye uygulanan Adım 2, $\big| \frac{1}{2\pi} \int_0^\delta \varphi D_N \big| \le \frac{\varepsilon M}{\pi}$ verir. $\varphi$'yi $[-\pi, 0)$ üzerinde $0$ alarak genişletin. @prop:fejr-localization önermesinin 1. maddesi $\int_\delta^\pi \varphi D_N \to 0$ verir. Demek ki @eq:fejr-symmetric gereğince her $\varepsilon > 0$ için $\limsup_N |S_N f(\theta) - c| \le \frac{\varepsilon M}{\pi}$ olur.
:::

Buna **Dirichlet-Jordan testi** (Dirichlet-Jordan test) denir. Dirichlet onu 1829'da, sonlu sayıda maksimumu, minimumu ve sıçraması olan fonksiyonlar için ispatladı [@dirichlet1829]; Jordan da 1881'de, kavramı ortaya koyduğunda, sınırlı değişime genişletti [@jordan1881]. Karmaşık değerli bir $f$ için testi gerçek ve sanal kısımlara uygulayın.

::: check chk:fejr-pointwise
1. $(-1, 1)$ üzerinde $f = 0$ olsun ve $f$ çembere integrallenebilir herhangi bir biçimde genişletilsin. $\lim_N S_N f(0)$ nedir?
2. @thm:fejr-dini ispatında varsayım nerede, yalnızca $f$'nin integrallenebilirliği nerede kullanılır?
3. $[0, \pi)$ üzerinde $f = 1$ ve $[-\pi, 0)$ üzerinde $f = 0$ olan fonksiyon sınırlı değişimlidir. Fourier serisi $0$'da, $\frac{\pi}{2}$'de ve $\pi$'de neye yakınsar?
:::
