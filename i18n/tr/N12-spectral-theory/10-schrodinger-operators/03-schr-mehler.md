---
title: "Mehler formülü"
source: content/N12-spectral-theory/10-schrodinger-operators/03-schr-mehler.md
source_hash: "374fa2d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:schr-oscillator-spectrum gereğince $t > 0$ için $e^{-t \bar H} u = \sum_n e^{-(2n+1)t} \langle \varphi_n, u \rangle \varphi_n$'dir. Çekirdeği açık biçimde bellidir. Araç, $\varphi_n$'lerin üreteç fonksiyonudur: $s \in \mathbb{C}$ için şöyle olsun:
$$ g_s(x) = \pi^{-1/4} \exp\Big( -\frac{x^2}{2} + \sqrt 2 \, s x - \frac{s^2}{2} \Big) . $$ {#eq:schr-coherent}

::: lemma lem:schr-generating (Üreteç fonksiyon)
Her $s \in \mathbb{C}$ için, $L^2(\mathbb{R})$'de $g_s = \sum_{n \ge 0} \frac{s^n}{\sqrt{n!}} \varphi_n$'dir.
:::

::: proof
$g_s \in \mathcal{S}(\mathbb{R})$ ve $g_s' = (-x + \sqrt 2 s) g_s$'dir, dolayısıyla $a g_s = s g_s$'dir. @eq:schr-phi gereğince $\langle \varphi_n, g_s \rangle = \langle \varphi_0, a^n g_s \rangle / \sqrt{n!} = s^n \langle \varphi_0, g_s \rangle / \sqrt{n!}$'dir. Son olarak $\langle \varphi_0, g_s \rangle = \pi^{-1/2} \int e^{-x^2 + \sqrt 2 s x - s^2/2} \, dx = 1$'dir, çünkü gerçek $b$ için $\int e^{-x^2 + bx} \, dx = \sqrt\pi \, e^{b^2/4}$'tür ve iki taraf da $b$'nin tam fonksiyonlarıdır. $\varphi_n$'ler bir taban oluşturduğundan açılım geçerlidir.
:::

::: theorem thm:schr-mehler (Mehler formülü)
$t > 0$ için $e^{-t \bar H}$, şu çekirdekle $(e^{-t \bar H} u)(x) = \int K_t(x, y) u(y) \, dy$ integral operatörüdür:
$$ K_t(x, y) = \frac{1}{\sqrt{2\pi \sinh 2t}} \exp\Big( -\frac{(x^2 + y^2) \cosh 2t - 2xy}{2 \sinh 2t} \Big) . $$ {#eq:schr-mehler}
:::

::: proof
$c = \cosh 2t$, $\sigma = \sinh 2t$ ve $w = e^{-2t}$ olsun. $c > 1$ olduğundan üsteki kuadratik form pozitif tanımlıdır, dolayısıyla $K_t \in L^2(\mathbb{R}^2)$ sınırlı bir $T$ operatörü tanımlar. $T$ ile $e^{-t \bar H}$'nin her $g_s$ üzerinde uyuştuğunu gösteriyoruz.

@lem:schr-generating ve @cor:schr-oscillator-spectrum gereğince
$$ e^{-t \bar H} g_s = \sum_n \frac{s^n e^{-(2n+1)t}}{\sqrt{n!}} \varphi_n = e^{-t} g_{ws} . $$
Öte yandan $K_t(x, y) g_s(y)$'nin üssü şunlarla $-A y^2 + B y + C$'dir:
$$ A = \frac{c + \sigma}{2\sigma} = \frac{e^{2t}}{2\sigma} , \qquad B = \frac{x}{\sigma} + \sqrt 2 s , \qquad C = -\frac{c x^2}{2\sigma} - \frac{s^2}{2} . $$
Demek ki $(T g_s)(x) = (2\pi\sigma)^{-1/2} \pi^{-1/4} \sqrt{\pi / A} \, e^{B^2/(4A) + C}$'dir. Burada $\sqrt{\pi/A} = \sqrt{2\pi\sigma} \, e^{-t}$'dir ve $1/(4A) = w\sigma/2$ şunu verir:
$$ \frac{B^2}{4A} + C = \frac{w - c}{2\sigma} x^2 + \sqrt 2 \, w s x + \Big( w \sigma - \frac12 \Big) s^2 = -\frac{x^2}{2} + \sqrt 2 (ws) x - \frac{(ws)^2}{2} , $$
çünkü $c - w = \sigma$ ve $w \sigma = \frac12 (1 - w^2)$'dir. Demek ki $T g_s = e^{-t} g_{ws} = e^{-t \bar H} g_s$'dir.

$g_s$'ler yoğun bir alt uzay gerer: bütün $s$'ler için $\langle f, g_s \rangle = 0$ ise $\sum_n s^n \langle f, \varphi_n \rangle / \sqrt{n!}$ tam fonksiyonu özdeş olarak sıfırdır, dolayısıyla $f = 0$'dır. O hâlde $T = e^{-t \bar H}$'dir.
:::

Buna **Mehler formülü** (Mehler's formula) denir [@mehler1866]. Kareye tamamlayınca üs $-\frac{(x - y)^2}{2 \sinh 2t} - \frac{x^2 + y^2}{2} \tanh t$ olur, çünkü $(\cosh 2t - 1)/\sinh 2t = \tanh t$'dir; ayrıca $K_t > 0$'dır.

::: example ex:schr-heat-times (Küçük ve büyük zamanlar)
*Küçük $t$.* Yukarıdaki biçim gereğince $K_t(x, y)$, $(2\pi \sinh 2t)^{-1/2} e^{-(x - y)^2/(2 \sinh 2t)}$ çarpı $e^{-(x^2 + y^2) (\tanh t)/2}$'dir. $t \to 0$ iken $\sinh 2t = 2t (1 + O(t^2))$'dir, dolayısıyla birinci çarpan, $|x - y| \le 1$ için düzgün olarak $1$'e yakınsayan bir çarpan farkıyla, $-\frac{d^2}{dx^2}$'nin $(4\pi t)^{-1/2} e^{-(x - y)^2/(4t)}$ serbest ısı çekirdeğidir. İkinci çarpan sınırlı kümeler üzerinde düzgün olarak $1$'e yakınsar. Kısa zamanlarda parçacık potansiyeli hissetmez.

*Büyük $t$.* $t \to \infty$ iken $\sinh 2t = \frac12 e^{2t} (1 + O(e^{-4t}))$ ve $\tanh t \to 1$'dir, dolayısıyla sabit tutulan $x, y$ için
$$ K_t(x, y) = e^{-t} \pi^{-1/2} e^{-(x^2 + y^2)/2} \big( 1 + O(e^{-2t}) \big) = e^{-t} \varphi_0(x) \varphi_0(y) + O(e^{-3t}) $$
geçerlidir. $t = 1$'de çekirdek bu çarpıma şimdiden yakındır (@fig:schr-mehler).
:::

::: figure fig:schr-mehler {fig=n12-schr-mehler width=0.95}
@eq:schr-mehler içindeki $K_t(x, y)$ çekirdeği, $-3 \le x, y \le 3$ üzerinde. (a) $t = 0.1$'de köşegen boyunca bir sırttır, serbest ısı çekirdeğine yakındır. (b) $t = 1$'de $e^{-t} \varphi_0(x) \varphi_0(y)$'ye yakındır; yüksekliği yaklaşık $0.21$ olan yuvarlak bir tümsektir.
:::

::: proposition prop:schr-mehler-trace (Isı çekirdeğinin izi)
$t > 0$ için $e^{-t \bar H}$ iz sınıfındandır ve
$$ \operatorname{tr} e^{-t \bar H} = \sum_{n \ge 0} e^{-(2n+1)t} = \frac{1}{2 \sinh t} = \int K_t(x, x) \, dx . $$
:::

Bunu @exr:schr-mehler-trace ispatlar. $t \to 0$ iken iz $\frac{1}{2t} + O(t)$'dir; bu, uzunluğu $2$ olan her aralıkta tek bir özdeğer bulunmasını yansıtır.

::: check chk:schr-mehler
1. $K_t(x, y) = K_t(y, x)$ olduğunu ve $x = 0$'da $\int K_t(x, y) \varphi_0(y) \, dy = e^{-t} \varphi_0(x)$ olduğunu kontrol edin.
2. @eq:schr-mehler eşitliğini kullanarak $K_t(x, x) \le (2\pi \sinh 2t)^{-1/2}$ olduğunu gösterin.
:::
