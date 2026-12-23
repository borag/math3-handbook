---
title: "Paley-Wiener teoremi"
source: content/N8-fourier-analysis/11-uncertainty/05-uncp-paley-wiener.md
source_hash: "e94e6e3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:uncp-compact-support gereğince bir taraftaki kompakt destek, öbür tarafta büyümesi sınırlı bir tam fonksiyon verir. Paley ve Wiener $L^2(\mathbb{R})$ için karşıtı ispatladı: tam fonksiyonun büyümesi desteği belirler.

::: definition def:uncp-exponential-type (Üstel tip)
$\tau \ge 0$ ve $F$ bir tam fonksiyon olsun. Her $\varepsilon > 0$ için şu eşitsizliği sağlayan bir $K_\varepsilon$ sabiti bulunsun:
$$ |F(z)| \le K_\varepsilon \, e^{(\tau + \varepsilon)|z|} \qquad (z \in \mathbb{C}) . $$ {#eq:uncp-type}
Böyle bir $F$'ye tipi $\tau$ olan **üstel tipte tam fonksiyon** (entire function of exponential type) denir.
:::

::: lean def:uncp-exponential-type
:::

Demek ki tipin $\tau$ olması, tipin en çok $\tau$ olması demektir. $e^{i\tau z}$, $\sin \tau z$ ve $\cos \tau z$ fonksiyonlarının tipi $\tau$, polinomların tipi $0$'dır, $e^{z^2}$'nin ise tipi yoktur.

::: theorem thm:uncp-paley-wiener (Paley-Wiener teoremi) {lean="none: Mathlib has no Paley-Wiener theorem"}
$f \in L^2(\mathbb{R})$ ve $M \ge 0$ olsun. Aşağıdakiler denktir.

1. $|\xi| > M$ olan hemen her $\xi$ için $\hat f(\xi) = 0$'dır.
2. $f(x) = F(x)$ eşitliğini hemen her $x \in \mathbb{R}$ için sağlayan, üstel tipi $2\pi M$ olan bir $F$ tam fonksiyonu vardır.

Bu durumda bütün gerçek $x, y$'ler için $|F(x + iy)| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$ olur.
:::

Buna **Paley-Wiener teoremi** (Paley-Wiener theorem) denir. Kısım 7.6'nın sözleriyle (@def:psum-band-limited), $M > 0$ olmak üzere $[-M, M]$'ye bant sınırlı fonksiyonlar, doğru üzerinde karesi integrallenebilir olan ve tipi $2\pi M$ olan bir tam fonksiyona genişleyen fonksiyonlardır. Sondaki sınır @eq:uncp-type sınırından daha güçlüdür: içinde $\varepsilon$ yoktur ve $|z|$ yerine $|y|$ vardır.

::: proof
1'den 2'ye $F$'yi bir integral olarak yazarız. 2'den 1'e $\hat f$'yi, üzerinde $e^{-2\pi i x \xi}$'nin azaldığı sanal eksen boyunca integrallerle hesaplarız.

1'den 2'ye. $\hat f$ fonksiyonu $L^2(\mathbb{R})$'dedir ve $[-M, M]$ dışında $0$'dır, dolayısıyla integrallenebilirdir. @eq:psum-band-inverse gereğince $f$, hemen her yerde şu fonksiyonla çakışır:
$$ F(z) = \int_{-M}^{M} \hat f(\xi) \, e^{2\pi i z \xi} \, d\xi . $$ {#eq:uncp-pw-integral}
$\hat f(-\xi)$'ye uygulanan @prop:uncp-compact-support gereğince $F$ tamdır. Cauchy-Schwarz eşitsizliği $|F(x + iy)| \le e^{2\pi M |y|} \int_{-M}^M |\hat f| \le \sqrt{2M} \, \lVert f \rVert \, e^{2\pi M |y|}$ sınırını verir, dolayısıyla $F$'nin tipi $2\pi M$'dir.

2'den 1'e. $\alpha > 2\pi M$ ve $|F(z)| \le K e^{\alpha |z|}$ olsun. Hemen her $\xi > \frac{\alpha}{2\pi}$ için $\hat f(\xi) = 0$ olduğunu gösteririz. $w \in \mathbb{C}$ için şunları tanımlayın:
$$ \Phi(w) = \int_0^\infty F(x) \, e^{-wx} \, dx \ \ (\operatorname{Re} w > 0) , \qquad \Psi(w) = -i \int_0^\infty F(-is) \, e^{iws} \, ds \ \ (\operatorname{Im} w > \alpha) . $$ {#eq:uncp-pw-rays}
Birinci integral $F \in L^2(\mathbb{R})$ olduğundan, ikincisi ise $|F(-is) e^{iws}| \le K e^{(\alpha - \operatorname{Im} w) s}$ olduğundan yakınsar. İki fonksiyon da holomorftur: $[0, n]$ üzerinden integraller holomorftur (@prop:cif-integral-holomorphic) ve yerel düzgün yakınsar (@thm:cif-weierstrass).

$\beta > \alpha$ ile $\operatorname{Re} w \ge \beta$ ve $\operatorname{Im} w \ge \beta$ olsun. $F(z) e^{-wz}$'nin, köşeleri $0$, $R$ ve $-iR$ olan çeyrek diskin çevresi boyunca integrali, Cauchy teoremi gereğince $0$'dır. Yayı üzerinde $0 \le \varphi \le \frac\pi2$ olmak üzere $z = R e^{-i\varphi}$'dir ve şu geçerlidir:
$$ \operatorname{Re}(wz) = R ( \operatorname{Re} w \cos\varphi + \operatorname{Im} w \sin\varphi ) \ge \beta R . $$
Demek ki yayın katkısı en çok $\frac{\pi R}{2} K e^{(\alpha - \beta) R} \to 0$'dır. İki yarıçap $\Phi(w) = \Psi(w)$ verir. Özdeşlik teoremi gereğince $\operatorname{Re} w > 0$ ve $\operatorname{Im} w > \alpha$ için $\Phi = \Psi$'dir. Köşeleri $0$, $-R$ ve $-iR$ olan çeyrek disk, aynı biçimde, $\operatorname{Re} w < 0$ ve $\operatorname{Im} w > \alpha$ için $\int_{-\infty}^0 F(x) \, e^{-wx} \, dx = -\Psi(w)$ verir.

$t > \alpha$ ve $\varepsilon > 0$ olsun; $w = \varepsilon + it$ ve $w = -\varepsilon + it$ alın. O zaman şu geçerlidir:
$$ \int_{\mathbb{R}} f(x) \, e^{-\varepsilon |x|} e^{-itx} \, dx = \Psi(\varepsilon + it) - \Psi(-\varepsilon + it) = 2 \int_0^\infty F(-is) \, e^{-ts} \sin(\varepsilon s) \, ds . $$ {#eq:uncp-pw-jump}
$|\sin \varepsilon s| \le \varepsilon s$ olduğundan sağ taraf en çok $2 \varepsilon K \int_0^\infty s \, e^{-(t - \alpha)s} \, ds = \frac{2 \varepsilon K}{(t - \alpha)^2}$'dir. Demek ki $f_\varepsilon(x) = f(x) e^{-\varepsilon|x|}$ için, her $\xi > \frac{\alpha}{2\pi}$'de, $\varepsilon \to 0$ iken $\hat f_\varepsilon(\xi) \to 0$ olur. Öte yandan baskın yakınsaklık gereğince $L^2(\mathbb{R})$'de $f_\varepsilon \to f$'dir, dolayısıyla $L^2(\mathbb{R})$'de $\hat f_\varepsilon \to \hat f$ olur. $L^2$'de yakınsaklık ölçüde yakınsaklığı gerektirir (@prop:lsp-modes), dolayısıyla bunların bir dizisi hemen her yerde yakınsar (@prop:lsp-riesz-subsequence), dolayısıyla $(\frac{\alpha}{2\pi}, \infty)$ üzerinde hemen her yerde $\hat f = 0$'dır.

$\alpha > 2\pi M$ keyfî olduğundan $(M, \infty)$ üzerinde hemen her yerde $\hat f = 0$'dır. $F(-z)$ için aynı akıl yürütme $(-\infty, -M)$'yi kapsar.
:::

Ters çevirme gereğince teorem, iki taraf yer değiştirdiğinde de geçerlidir: $f \in L^2(\mathbb{R})$, ancak ve ancak $\hat f$ üstel tipi $2\pi R$ olan bir tam fonksiyona genişliyorsa $[-R, R]$ dışında hemen her yerde $0$'dır. Bu, $L^2(\mathbb{R})$ için @prop:uncp-compact-support önermesinin karşıtıdır.

::: example ex:uncp-sinc (Bant sınırlı bir fonksiyonun büyümesi)
$f(x) = \frac{\sin \pi x}{\pi x}$ fonksiyonunun dönüşümü $\mathbf{1}_{[-1/2, 1/2]}$'dir, dolayısıyla $M = \frac12$ ve tip $\pi$'dir. Sanal eksen üzerinde $F(iy) = \frac{\sinh \pi y}{\pi y}$'dir ve şu geçerlidir:
$$ \ln F(iy) = \pi y - \ln(2\pi y) + \ln(1 - e^{-2\pi y}) \qquad (y > 0) . $$
Eğim $\pi = 2\pi M$'ye yakınsar. $\frac{\sin 2\pi x}{2\pi x}$ fonksiyonu için $M = 1$ ve eğim $2\pi$'dir (@fig:uncp-paley-wiener).
:::

::: figure fig:uncp-paley-wiener {fig=n8-uncp-paley-wiener width=0.95}
Solda: en yüksek frekansları $M = \frac12$ ve $M = 1$ olan $\frac{\sin \pi x}{\pi x}$ ve $\frac{\sin 2\pi x}{2\pi x}$ (kesikli çizgi). Sağda: ikisi için $\ln F(iy)$ ve $0$'dan geçen, eğimleri $2\pi M$ olan noktalı doğrular. $y = 2$'de değerler $3.752$ ve $9.342$'dir; bunlar $2\pi$ ve $4\pi$'nin altındadır.
:::

Distribüsyonlar için, Schwartz'a ait bir biçim vardır. $R \ge 0$ olsun. $\mathbb{R}$ üzerinde bir $T$ ılımlı distribüsyonunun desteği (@sec:lcvx-distributions) ancak ve ancak $\hat T$, bir $K$ ve bir $N$ için $|F(z)| \le K (1 + |z|)^N e^{2\pi R |\operatorname{Im} z|}$ olan bir $F$ tam fonksiyonuna genişliyorsa $[-R, R]$ içindedir. Bunu ispatlamayız; bkz. [@hormander1983, Teorem 7.3.1].

::: check chk:uncp-paley-wiener
1. $\cos^2 \pi z$'nin en küçük tipini bulun.
2. $f(x) = e^{-\pi x^2}$ olsun. Neden bant sınırı yoktur?
3. $\cos 2\pi x$ fonksiyonu, tipi $2\pi$ olan bir tam fonksiyona genişler. @thm:uncp-paley-wiener ona neden uygulanmaz?
:::
