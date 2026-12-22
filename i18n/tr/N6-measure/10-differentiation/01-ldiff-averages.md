---
title: Yuvarlar üzerinde ortalamalar
source: content/N6-measure/10-differentiation/01-ldiff-averages.md
source_hash: "4a192b46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid normu $|x|$ ile $\mathbb{R}^n$ uzayında, $B(x, r) = \{ y : |y - x| < r \}$ kümesi $x$ merkezli ve $r > 0$ yarıçaplı açık yuvar olsun. @prop:omeas-dilation gereğince $m(B(x, r)) = r^n m(B(0, 1))$ olur. $\mathbb{R}$ üzerinde yuvar, uzunluğu $2r$ olan $(x - r, x + r)$ aralığıdır. $f$ fonksiyonunun her yuvar üzerindeki ortalamasını almak için $f$ sınırlı kümeler üzerinde integrallenebilir olmalıdır, ama $\mathbb{R}^n$'nin tamamında olması gerekmez.

::: definition def:ldiff-locally-integrable (Yerel integrallenebilir fonksiyon)
Ölçülebilir bir $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonu için her kompakt $K \subseteq \mathbb{R}^n$ kümesinde $\int_K |f| \, dm < \infty$ ise $f$'ye **yerel integrallenebilir** (locally integrable) denir. Bu fonksiyonlar $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ uzayını oluşturur.
:::

Sürekli fonksiyonlar yerel integrallenebilirdir. $1 \le p \le \infty$ için her $f \in L^p(\mathbb{R}^n)$ fonksiyonu da, $K$ üzerinde Hölder eşitsizliği gereğince yerel integrallenebilirdir (@thm:lsp-holder). $\mathbb{R}$ üzerinde $1 / |x|$ fonksiyonu böyle değildir, çünkü $[-1, 1]$ üzerindeki integrali sonsuzdur. $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, $x \in \mathbb{R}^n$ ve $r > 0$ için $f$'nin $B(x, r)$ üzerindeki ortalaması şudur:
$$ A_r f(x) = \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm . $$ {#eq:ldiff-average}
$\mathbb{R}$ üzerinde bu, $h = r$ ile Bölüm 1'deki $A_h f$ pencere ortalamasıdır, çünkü pencerenin iki ucu sıfır ölçülü bir küme oluşturur. @fig:ldiff-averages onu bir dikdörtgenin yüksekliği olarak gösterir.

::: figure fig:ldiff-averages {fig=n6-ldiff-averages width=0.95}
Solda: $f(x) = 1 + \frac12 \sin 3x + \frac{x}{4}$ sürekli fonksiyonu (mürekkep rengi) ve $x_0 = 1$, $r = 0.6$ için $(x_0 - r, x_0 + r)$ penceresi üzerindeki, $f$'nin altındaki bölgeyle aynı alana sahip dikdörtgen. Yüksekliği $A_r f(x_0) \approx 1.288$'dir. Sağda: $r$'ye karşı $A_r f(x_0)$ (vurgu rengi). Bu değer $f(x_0) \approx 1.321$'e yakınsar ve $f(x_0) \pm \omega(r)$ kesikli eğrileri arasında kalır. Burada $\omega(r)$, pencere üzerinde $|f(y) - f(x_0)|$ değerinin en büyüğüdür.
:::

::: proposition prop:ldiff-continuous-averages (Sürekli fonksiyonların ortalamaları)
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olsun.

1. Her $r > 0$ için $x \mapsto A_r f(x)$ fonksiyonu $\mathbb{R}^n$ üzerinde süreklidir.
2. $f$, $x$ noktasında sürekli ise $r \to 0$ iken $A_r f(x) \to f(x)$ olur.
3. $f$ düzgün sürekli ise $r \to 0$ iken $A_r f$, $\mathbb{R}^n$ üzerinde $f$'ye düzgün yakınsar.
:::

::: proof
$\int_{B(x, r)} f(x) \, dy = f(x) \, m(B(x, r))$ olduğundan
$$ |A_r f(x) - f(x)| \le \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy \le \sup_{|y - x| < r} |f(y) - f(x)| . $$ {#eq:ldiff-average-error}
$f$, $x$ noktasında sürekli ise supremum $0$'a yakınsar; $f$ düzgün sürekli ise bu yakınsama $x$'e göre düzgündür. Bu, madde 2 ile 3'ü ispatlar.

Madde 1 için $x_k \to x$ olsun. $\{ y : |y - x| = r \}$ küresi, her küçük $\delta > 0$ için $B(x, r + \delta) \setminus B(x, r - \delta)$ kümesinin içindedir. Bu kümenin ölçüsü $((r + \delta)^n - (r - \delta)^n) \, m(B(0, 1))$'dir. Demek ki küre sıfır ölçülüdür ve küre dışındaki $y$ için $\mathbf{1}_{B(x_k, r)}(y) \to \mathbf{1}_{B(x, r)}(y)$ olur. $|x_k - x| < 1$ iken $f \mathbf{1}_{B(x_k, r)}$ fonksiyonları, integrallenebilir olan $|f| \mathbf{1}_{B(x, r + 1)}$ ile sınırlıdır. Baskın yakınsaklık (@thm:mct-dominated) $\int_{B(x_k, r)} f \to \int_{B(x, r)} f$ sonucunu verir. Ayrıca $m(B(x_k, r)) = m(B(x, r))$'dir.
:::

Sıçraması olan bir fonksiyon için limit $f(x)$'ten farklı olabilir: $f = \mathbf{1}_{[0, 1]}$ için $r \le 1$ iken $A_r f(0) = \frac12$ olur (@fig:riem-milestone). Ortalamalar sıfır ölçülü kümeleri de görmez. $f = \mathbf{1}_{\mathbb{Q}}$ için her ortalama $0$'dır, bu yüzden her rasyonel $x$ noktasında limit $0 \ne f(x)$ olur. Umabileceğimiz en iyi sonuç, hemen her $x$ için limitin $f(x)$'e eşit olmasıdır.

::: check chk:ldiff-averages
1. $\mathbb{R}$ üzerinde $f(x) = x^2$ için $A_r f(x)$ değerini bulun.
2. $\mathbb{R}^2$ içinde $f$, $\{ (y_1, y_2) : y_1 \ge 0 \}$ yarı düzleminin gösterge fonksiyonu olsun. $A_r f(0)$ değerini bulun.
3. $|x|^{-1/2}$ fonksiyonu $\mathbb{R}$ üzerinde yerel integrallenebilir midir?
:::
