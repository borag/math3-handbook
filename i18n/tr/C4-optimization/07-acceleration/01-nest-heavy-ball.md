---
title: Ağır top
source: content/C4-optimization/07-acceleration/01-nest-heavy-ball.md
source_hash: "7d3fec29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

[[gradient-descent|Gradyan inişi]] geçmişi unutur: $x_k$ noktasından atılan adım yalnızca $\nabla f(x_k)$ değerini kullanır. Uzun bir vadide yinelemeler bir yamaçtan öbürüne savrulur ve vadinin tabanı boyunca yavaş ilerler. Polyak'ın fikri, önceki adımın bir kısmını korumaktır [@polyak1964]. Vadiyi enine kesen adımlar işaret değiştirir ve birbirini götürür, taban boyunca giden adımlar ise toplanır.

## Yöntem

::: definition def:nest-heavy-ball (Ağır top yöntemi)
$f$ türevlenebilir olsun, $\alpha > 0$ ve $0 \le \beta < 1$ olsun ve $x_0$ bir başlangıç noktası olsun. $x_{-1} = x_0$ alıp $k = 0, 1, 2, \dots$ için şu adımları atan yönteme **ağır top yöntemi** (heavy ball method) denir:
$$ x_{k+1} = x_k - \alpha \nabla f(x_k) + \beta (x_k - x_{k-1}) . $$ {#eq:nest-heavy-ball}
$\beta (x_k - x_{k-1})$ terimine **momentum** denir, $\beta$ sayısı da onun katsayısıdır.
:::

::: lean def:nest-heavy-ball
:::

Yönteme momentum yöntemi de denir. $\beta = 0$ için yöntem, $\alpha$ adım uzunluklu gradyan inişidir. Ad, $f$'nin grafiği üzerinde yuvarlanan ve katsayısı $a > 0$ olan bir sürtünmeyle yavaşlayan birim kütleli bir toptan gelir:
$$ \ddot x(t) + a \dot x(t) + \nabla f(x(t)) = 0 . $$ {#eq:nest-heavy-ball-ode}
Türevleri, $h$ zaman adımıyla $(x_{k+1} - 2x_k + x_{k-1})/h^2$ ve $(x_k - x_{k-1})/h$ farklarıyla değiştirin ve $x_{k+1}$ için çözün. Sonuç, $\alpha = h^2$ ve $\beta = 1 - ah$ olan @eq:nest-heavy-ball denklemidir. @fig:nest-heavy-ball içindeki resim tek değişkenli bir vadideki topu gösterir.

::: figure fig:nest-heavy-ball {fig=c4-nest-heavy-ball width=1}
$f(x) = \frac12 x^2$ üzerinde $\alpha = 0.1$ ve $\beta = 0.7$ ile, $x_0 = x_{-1} = 2$ noktasından başlayan ağır top. (a) $f$ grafiği üzerinde $x_0, \dots, x_{10}$ konumları: $2$, $1.8$, $1.48$, $1.108$ ve devamı. Top tabanı $x_6$ ile $x_7$ arasında geçer ve $x_{10} = -0.308$ noktasına tırmanır. (b) Ağır top ile aynı adımlı gradyan inişinin, yani $x_k = 2 \cdot 0.9^k$ dizisinin karşılaştırması. Ağır topun genliği $0.837^k$ gibi küçülür.
:::

@fig:nest-heavy-ball içindeki örnekte indirgeme bağıntısı $x_{k+1} = 1.6 x_k - 0.7 x_{k-1}$ olur. Bu bağıntının $z^2 - 1.6 z + 0.7$ karakteristik polinomunun modülü $\sqrt{0.7} \approx 0.837$ olan iki karmaşık kökü vardır; bu yüzden $x_k$ sönümlü bir salınımdır.

::: algorithm alg:nest-heavy-ball (Ağır top yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, bir $x_0$ başlangıç noktası, bir $\alpha > 0$ adımı, bir $\beta \in [0, 1)$ momentumu ve bir $n$ adım sayısı.
1. $x = x_0$ ve $x_{\text{prev}} = x_0$ olsun; $f(x)$ ve $\lVert \nabla f(x) \rVert$ değerlerini kaydedin
2. $k = 0, 1, \dots, n - 1$ için:
3. | $g = \nabla f(x)$ olsun
4. | $x_{\text{new}} = x - \alpha g + \beta (x - x_{\text{prev}})$ olsun, sonra $x_{\text{prev}} = x$ ve $x = x_{\text{new}}$ olsun
5. | $f(x)$ ve $\lVert \nabla f(x) \rVert$ değerlerini kaydedin
6. $x$ ve kaydı döndürün
:::

Her adım bir gradyana mal olur. `examples/C4/accel/` içindeki `HeavyBall` fonksiyonunun döngü gövdesi şöyledir:

```go file=examples/C4/accel/accel.go region=heavy-ball
for i := range x {
    next := x[i] - alpha*g[i] + beta*(x[i]-prev[i]) // a gradient step plus the momentum β (x_k − x_{k−1})
    prev[i], x[i] = x[i], next
}
```

## Kuadratik bir fonksiyonda ağır top

$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun; burada $A$ simetriktir ve özdeğerleri $0 < \mu \le L$ olmak üzere $[\mu, L]$ aralığındadır. O zaman $\nabla f(x) = A (x - x^*)$ olur ve $e_k = x_k - x^*$ hataları $e_{k+1} = \big( (1 + \beta) I - \alpha A \big) e_k - \beta e_{k-1}$ eşitliğini sağlar. $(e_k, e_{k-1})$ çiftlerinde bu, birinci mertebeden bir indirgeme bağıntısıdır:
$$ \begin{pmatrix} e_{k+1} \\ e_k \end{pmatrix} = T \begin{pmatrix} e_k \\ e_{k-1} \end{pmatrix} , \qquad T = \begin{pmatrix} (1 + \beta) I - \alpha A & -\beta I \\ I & 0 \end{pmatrix} . $$ {#eq:nest-pair}
Yani $(e_k, e_{k-1}) = T^k (e_0, e_0)$ olur ve Gelfand formülü (@thm:man-gelfand) gereğince hız, $\rho(T)$ [[spectral-radius|spektral yarıçap]]ıdır.

$Q$ ortogonal olsun ve $Q^{\mathsf T} A Q = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olsun. $T$ matrisini $\operatorname{diag}(Q, Q)$ ile eşleyin ve $i$ ile $n + i$ koordinatlarını yan yana koyun. Sonuç, blokları şu $2 \times 2$ matrisler olan bir blok köşegen matristir:
$$ M(\lambda_i) = \begin{pmatrix} 1 + \beta - \alpha \lambda_i & -\beta \\ 1 & 0 \end{pmatrix} , \qquad i = 1, \dots, n . $$ {#eq:nest-block}
Böylece $T$ matrisinin özdeğerleri şu karakteristik polinomların kökleridir:
$$ z^2 - (1 + \beta - \alpha \lambda) z + \beta , \qquad \lambda = \lambda_1, \dots, \lambda_n . $$ {#eq:nest-char}
İki kökün çarpımı $\beta$'dır. $(1 + \beta - \alpha \lambda)^2 \le 4\beta$ olduğunda kökler karmaşık eşleniktir ya da eşittir ve ikisinin de modülü $\sqrt{\beta}$'dır.

::: theorem thm:nest-heavy-ball-quadratic (Kuadratik bir fonksiyonda ağır topun hızı) {lean="none: the proof needs the spectral analysis of the iteration matrix, which Mathlib does not have for this method"}
$f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ olsun; burada $A$ simetriktir ve bütün özdeğerleri $0 < \mu \le L$ olmak üzere $[\mu, L]$ aralığındadır. $\kappa = L / \mu$ olsun. Ağır top yöntemini şu parametrelerle çalıştırın:
$$ \alpha = \frac{4}{(\sqrt{L} + \sqrt{\mu})^2} , \qquad \beta = \Big( \frac{\sqrt{L} - \sqrt{\mu}}{\sqrt{L} + \sqrt{\mu}} \Big)^2 . $$ {#eq:nest-heavy-ball-parameters}
O zaman @eq:nest-pair içindeki $T$ matrisinin her özdeğerinin modülü $\sqrt{\beta}$'dır, dolayısıyla şu eşitlik geçerlidir:
$$ \rho(T) = \sqrt{\beta} = \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} . $$
Her $\varepsilon > 0$ için, $A$ ve $\varepsilon$'a bağlı olan ama $x_0$'a bağlı olmayan ve her $k$ için $\lVert x_k - x^* \rVert \le C_\varepsilon (\rho(T) + \varepsilon)^k \lVert x_0 - x^* \rVert$ koşulunu sağlayan bir $C_\varepsilon$ sabiti vardır.
:::

::: proof
$s = \sqrt{L} + \sqrt{\mu}$ ve $d = \sqrt{L} - \sqrt{\mu}$ yazalım; o zaman $\alpha = 4/s^2$ ve $\beta = d^2/s^2$ olur. $s^2 + d^2 = 2(L + \mu)$ olduğundan @eq:nest-char içindeki orta katsayı şudur:
$$ c(\lambda) = 1 + \beta - \alpha \lambda = \frac{2(L + \mu) - 4\lambda}{s^2} . $$
Bu katsayı $\lambda$'ya göre doğrusaldır; $c(\mu) = 2(L - \mu)/s^2 = 2d/s = 2\sqrt{\beta}$ ve $c(L) = -2\sqrt{\beta}$ olur. Yani $[\mu, L]$ üzerinde $c(\lambda)^2 \le 4\beta$ geçerlidir. $c(\lambda)^2 = 4\beta$ ise kök, $\pm\sqrt{\beta}$ çift katlı köküdür. Aksi hâlde kökler $\frac12 \big( c(\lambda) \pm i \sqrt{4\beta - c(\lambda)^2} \big)$ olur ve modülün karesi $\frac14 \big( c(\lambda)^2 + 4\beta - c(\lambda)^2 \big) = \beta$ olur. Böylece $\rho(T) = \sqrt{\beta} = d/s$ olur ve $d$ ile $s$'yi $\sqrt{\mu}$'ye bölmek $(\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1)$ değerini verir. $C_\varepsilon$ ile verilen sınır Gelfand formülünden çıkar; ayrıntılar @exr:nest-heavy-ball-proof alıştırmasındadır.
:::

@fig:nest-spectral içindeki resimde momentum, özdeğerleri gerçek eksenin dışına taşır; en iyi $2/(\mu + L)$ adımıyla gradyan inişi ise onları gerçek eksende tutar (@prop:gdes-optimal-step).

::: figure fig:nest-spectral {fig=c4-nest-spectral width=0.7}
$\mu = 1$ ve $L = 100$ için, $\alpha = \frac{4}{121}$ ve $\beta = \frac{81}{121}$ ile, $[1, 100]$ aralığındaki $25$ $\lambda$ değeri için $T$ matrisinin özdeğerleri (dolu noktalar). Özdeğerler, $\lambda = 1$ için çift katlı özdeğer $\frac{9}{11}$ değerinden $\lambda = 100$ için $-\frac{9}{11}$ değerine kadar eşlenik çiftler hâlinde ilerler. İçi boş noktalar, $\frac{2}{101}$ adımıyla gradyan inişinin özdeğerleridir ve $[-\frac{99}{101}, \frac{99}{101}]$ aralığındadır. Sürekli çizgili çemberin yarıçapı $\frac{9}{11}$'dir, birim çember kesikli çizgilidir.
:::

Hatanın bir ondalık basamağı ağır topla $\log 10 / \log \frac{11}{9} \approx 11.5$ adıma, en iyi adımlı gradyan inişiyle ise $\log 10 / \log \frac{101}{99} \approx 115$ adıma mal olur. Büyük $\kappa$ için çarpanlar yaklaşık $1 - 2/\sqrt{\kappa}$ ve $1 - 2/\kappa$ değerleridir: momentum $\kappa$ yerine $\sqrt{\kappa}$ koyar. $\kappa = 100$ olan vadide $(1, 1)$ noktasından başlayınca ağır top $f$ değerini $69$ adımda $10^{-6}$'nın altına indirir; $1/L$ adımlı gradyan inişi için bu $653$ adımdır (`TestCounts`). Boyut büyüdükçe, $\mu$ ve $L$ sabitli kuadratik fonksiyonların hepsinde birden başka hiçbir $(\alpha, \beta)$ çifti daha iyi sonuç vermez; bu, bir sonraki kısımdaki @thm:nest-lower-strong alt sınırından çıkar.

## Ağır topun başarısız olduğu bir fonksiyon

Kuadratik bir fonksiyonda $T$ matrisi her adımda aynıdır. Diğer fonksiyonlarda matris değişir ve tek tek matrislerin özdeğerleri çarpımı kontrol etmez. Lessard, Recht ve Packard tek değişkenli bir örnek buldu [@lessard2016].

::: proposition prop:nest-heavy-ball-fails (Ağır top döngüye girebilir) {lean="none: the claim needs a long analysis of the iterates on a piecewise quadratic function"}
$f : \mathbb{R} \to \mathbb{R}$ şu fonksiyon olsun:
$$ f(x) = \begin{cases} \frac{25}{2} x^2 , & x < 1 , \\ \frac12 x^2 + 24 x - 12 , & 1 \le x < 2 , \\ \frac{25}{2} x^2 - 24 x + 36 , & x \ge 2 . \end{cases} $$ {#eq:nest-lrp}
O zaman $f$, $\mu = 1$ ile kuvvetli dışbükeydir, $L = 25$ ile L-pürüzsüzdür ve $x^* = 0$'dır. @eq:nest-heavy-ball-parameters parametreleri $\alpha = \frac19$ ve $\beta = \frac49$ olur. Bu parametrelerle ağır top yönteminin $3$ periyotlu şu döngüsü vardır:
$$ \frac{792}{1225} \;\to\; -\frac{2208}{1225} \;\to\; \frac{2592}{1225} \;\to\; \frac{792}{1225} \;\to\; \cdots $$
Bu döngü $x_{-1} = \frac{2592}{1225}$ ve $x_0 = \frac{792}{1225}$ değerlerinden başlar; dolayısıyla yöntem bazı başlangıçlardan yakınsamaz. $1/L$ adımlı gradyan inişi her başlangıçtan yakınsar.
:::

::: proof
Türev, $x < 1$ için $f'(x) = 25x$, $[1, 2)$ üzerinde $x + 24$ ve $x \ge 2$ için $25x - 24$'tür. Parçalar $1$ ve $2$ noktalarında uyuşur, dolayısıyla $f'$ süreklidir ve eğimler $25$, $1$ ve $25$'tir. Yani $x \ne y$ için $(f'(x) - f'(y))/(x - y) \in [1, 25]$ olur. Üst sınır, $f'$ fonksiyonunu $25$ sabitiyle Lipschitz yapar. Alt sınır, $f'(x) - x$ fonksiyonunu azalmayan yapar, dolayısıyla $f(x) - \frac12 x^2$ dışbükeydir. Ayrıca $f'(0) = 0$'dır. $\sqrt{L} = 5$ ve $\sqrt{\mu} = 1$ ile $\alpha = \frac{4}{36} = \frac19$ ve $\beta = (\frac46)^2 = \frac49$ buluruz.

$a = \frac{792}{1225}$, $b = -\frac{2208}{1225}$ ve $c = \frac{2592}{1225} \approx 2.116$ yazalım. $x_k < 1$ için adım $x_{k+1} = x_k - \frac{25}{9} x_k + \frac49 (x_k - x_{k-1}) = -\frac{12 x_k + 4 x_{k-1}}{9}$ olur.

1. $(x_{k-1}, x_k) = (c, a)$ çiftinden: $x_{k+1} = -\frac{12 \cdot 792 + 4 \cdot 2592}{9 \cdot 1225} = -\frac{19872}{9 \cdot 1225} = b$.
2. $(a, b)$ çiftinden: $x_{k+1} = -\frac{12 \cdot (-2208) + 4 \cdot 792}{9 \cdot 1225} = \frac{23328}{9 \cdot 1225} = c$.
3. $(b, c)$ çiftinden, $c \ge 2$ olduğundan: $x_{k+1} = c - \frac{25c - 24}{9} + \frac49 (c - b) = \frac{-12c + 24 - 4b}{9} = \frac{-31104 + 29400 + 8832}{9 \cdot 1225} = \frac{7128}{9 \cdot 1225} = a$.

Yani yinelemeler sonsuza kadar $a, b, c$ değerlerini tekrarlar. Gradyan inişi için @thm:gdes-strong-rate, $f(x_k) - f^* \le (1 - \frac{1}{25})^k (f(x_0) - f^*)$ eşitsizliğini verir.
:::

$x_0 = x_{-1} = 3.3$ noktasından başlayınca yinelemeler yaklaşık $0.6465$, $-1.8024$ ve $2.1159$ değerlerinden geçerek aynı döngüye yaklaşır; $\frac{1}{25}$ adımlı gradyan inişi ise yakınsar (`TestHeavyBallCycles`). Demek ki ağır topun hızı kuadratik fonksiyonlara ait bir olgudur, kuvvetli dışbükey L-pürüzsüz fonksiyonlar sınıfı için bir güvence değildir. @sec:nest-method kısmındaki Nesterov yöntemi gradyanı momentumun ulaştığı noktada alır ve bu değişiklikle hızlanma bütün sınıf için geçerli olur.

::: check chk:nest-heavy-ball
$\lambda > 0$ olmak üzere tek değişkenli $f(x) = \frac12 \lambda x^2$ fonksiyonunu alın ve ağır topu $\alpha$ adımı ve $\beta$ momentumuyla çalıştırın. $2 \times 2$ yineleme matrisini yazın. $\lambda = 4$, $\alpha = \frac14$ ve $\beta = \frac14$ için özdeğerlerini ve spektral yarıçapını bulun. $\frac14$ adımlı gradyan inişiyle karşılaştırın.
:::
