---
title: "Cebire dönüşen denklemler"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/01-fpde-examples.md
source_hash: "948bebb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dönüşüm, $\partial_j$'yi $2\pi i \xi_j$ ile çarpmaya çevirir (@prop:tdis-rules). Demek ki $\Delta = \partial_1^2 + \dots + \partial_n^2$ Laplace operatörünü $\sum_j (2\pi i \xi_j)^2 = -4\pi^2 |\xi|^2$ ile çarpmaya çevirir.

## Dört denklem

$u(x, t)$, $x \in \mathbb{R}^n$'ye ve bir $t$ zamanına bağlı olsun. Dönüşümü, her sabit $t$ için, yalnızca $x$'e göre alır ve sonuç için $\hat u(\xi, t)$ yazarız. Tablo bölümün dört denklemini gösterir. Üçüncüsünde $n = 1$'dir ve zamanın yerini ikinci bir $y > 0$ uzay değişkeni alır.

| Denklem | $\xi$ frekansında | $\hat f(\xi)$'nin çarpanı |
| --- | --- | --- |
| ısı, $u_t = \Delta u$ | $\hat u_t = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 t \lvert\xi\rvert^2}$ |
| dalgalar, $u_{tt} = \Delta u$ | $\hat u_{tt} = -4\pi^2 \lvert\xi\rvert^2 \hat u$ | $\cos(2\pi t \lvert\xi\rvert)$ |
| Laplace, $u_{xx} + u_{yy} = 0$ | $\hat u_{yy} = 4\pi^2 \xi^2 \hat u$ | $e^{-2\pi y \lvert\xi\rvert}$ |
| Schrödinger, $i u_t + \Delta u = 0$ | $\hat u_t = -4\pi^2 i \lvert\xi\rvert^2 \hat u$ | $e^{-4\pi^2 i t \lvert\xi\rvert^2}$ |

Her satırda $f$, $u$ fonksiyonunun $t = 0$'daki ya da $y = 0$'daki hâlidir. Dalgaların denklemi $t$'ye göre ikinci mertebedendir, dolayısıyla $t = 0$'daki $u_t = g$ başlangıç hızına da ihtiyaç duyar. Tablo $g = 0$ için çözümü gösterir. Laplace denkleminin her $\xi \ne 0$'da iki çözümü vardır. Öbürü, $e^{2\pi y |\xi|}$, $|\xi|$'nin her kuvvetinden daha hızlı büyür ve onu atarız. @sec:fpde-half-plane, $u$ üzerindeki hangi koşulun buna izin verdiğini söyler.

::: example ex:fpde-transport (Saf taşınma)
$c \in \mathbb{R}$ olsun ve doğru üzerinde $u(x, 0) = f(x)$ ile $u_t + c \, u_x = 0$ olsun. $\xi$ frekansında bu $\hat u_t = -2\pi i c \xi \, \hat u$'dur, dolayısıyla $\hat u(\xi, t) = e^{-2\pi i c t \xi} \hat f(\xi)$ olur. Ötelemeler için kural (@prop:tdis-rules) gereğince bu, $u(x, t) = f(x - ct)$'nin dönüşümüdür. $f$'nin grafiği $c$ hızıyla hareket eder ve biçimini korur.
:::

## Çözüm nedir

$f \in \mathcal{S}(\mathbb{R}^n)$ için denklemi klasik anlamda kontrol edeceğiz. Daha pürüzlü veriler için $u(t)$'nin her $t$ için bir ılımlı distribüsyon olmasına izin veririz. $t$ bir $J$ aralığında olmak üzere $u(t)$ ailesine, $|u(t)(\psi)| \le C q_N(\psi)$ eşitsizliğini her $t \in J$ ve her $\psi \in \mathcal{S}(\mathbb{R}^n)$ için sağlayan $C$ ve $N$ varsa *sınırlı* deriz. Burada $q_N$, @eq:tdis-qn içindeki yarı normlar toplamıdır. $u'(t)$ türevi eşleşmeden sonra alınır: $u'(t)(\psi)$, $u(t)(\psi)$ sayısının türevidir.

::: lemma lem:fpde-product (Bir çarpım kuralı) {lean="none: Mathlib has no differentiable families of tempered distributions"}
$t \in J$ için $v(t) \in \mathcal{S}'(\mathbb{R}^n)$ sınırlı bir aile olsun. $t \mapsto v(t)(\psi)$, her $\psi \in \mathcal{S}(\mathbb{R}^n)$ için $J$ üzerinde sürekli ve $s \in J$'de, $v'(s)(\psi)$ türeviyle, türevlenebilir olsun. $\varphi_t \in \mathcal{S}(\mathbb{R}^n)$ ve $t \to s$ iken $\mathcal{S}(\mathbb{R}^n)$'de $\frac{\varphi_t - \varphi_s}{t - s} \to \varphi_s'$ olsun. O zaman $t \mapsto v(t)(\varphi_t)$'nin $s$'deki türevi $v'(s)(\varphi_s) + v(s)(\varphi_s')$'dür.
:::

::: proof
$t \ne s$ için şu geçerlidir:
$$ \frac{v(t)(\varphi_t) - v(s)(\varphi_s)}{t - s} = v(t) \Big( \frac{\varphi_t - \varphi_s}{t - s} - \varphi_s' \Big) + v(t)(\varphi_s') + \frac{v(t)(\varphi_s) - v(s)(\varphi_s)}{t - s} . $$
Birinci terim, $\mathcal{S}(\mathbb{R}^n)$'de $0$'a yakınsayan bir fonksiyonun $C q_N(\cdot)$ değerini aşmaz. İkincisi süreklilik gereğince $v(s)(\varphi_s')$'ye, üçüncüsü $v'(s)(\varphi_s)$'ye yakınsar.
:::

Her denklem için $\hat u(t)$'yi, denklemi her frekansta geriye doğru çözen bir $\varphi_t$ fonksiyonuyla test ederiz. O zaman türev $0$'dır ve veriler $\hat u(t)$'yi belirler.

::: check chk:fpde-examples
1. Doğru üzerinde $u_t = u_{xxx}$ için $\hat f(\xi)$'nin çarpanını bulun. Mutlak değeri nedir?
2. Tablonun hangi çarpanlarının mutlak değeri her $\xi$ için $1$'dir? Hangileri $|\xi| \to \infty$ iken $0$'a yakınsar?
3. $u_t = \Delta u - u$'nun $x$'e göre dönüşümünü alın ve onu çözün.
:::
