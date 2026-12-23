---
title: "En büyük ortalama"
source: content/N13-harmonic-analysis/01-maximal-function/01-hmx-opening.md
source_hash: "66f9a962"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için N6'nın [[hardy-littlewood-maximal-function|maksimal fonksiyonu]] şudur:
$$ Mf(x) = \sup_{r > 0} \frac{1}{|B_r(x)|} \int_{B_r(x)} |f(y)| \, dy . $$ {#eq:hmx-centred}
Yuvarlarının merkezi $x$'tir. Yuvar $x$'i içinde herhangi bir yerde içerebiliyorsa merkezsiz maksimal fonksiyonu elde ederiz:
$$ \widetilde{M}f(x) = \sup_{B \ni x} \frac{1}{|B|} \int_{B} |f(y)| \, dy , $$ {#eq:hmx-uncentred}
burada $B$, $x$'i içeren açık yuvarları dolaşır. İkinci supremum daha çok yuvar üzerindendir, dolayısıyla $Mf \le \widetilde{M}f$'dir. Öteki yönde, $x$'i içeren $r$ yarıçaplı bir $B$ yuvarı, ölçüsü $2^n |B|$ olan $B_{2r}(x)$'in içindedir. Demek ki
$$ Mf(x) \le \widetilde{M}f(x) \le 2^n Mf(x) . $$ {#eq:hmx-two-means}

## Blok

$n = 1$ ve $f = 1_{[0, 1]}$ olsun. $x > 1$ olsun. $(x - r, x + r)$ aralığı $r > x - 1$ için blokla kesişir. $x - 1 < r \le x$ için ortalama $\frac12 - \frac{x - 1}{2r}$'dir ve bu, $r$ ile büyür. $r \ge x$ için $\frac{1}{2r}$'dir ve bu düşer. Demek ki en iyi yarıçap $r = x$'tir ve $Mf(x) = \frac{1}{2x}$'tir. $0 < x < 1$ için kısa bir aralık bloğun içindedir, dolayısıyla $Mf(x) = 1$'dir. Simetri gereğince $Mf(x) = Mf(1 - x)$'tir.

$\alpha < \frac12$ olsun. $x > 1$ için $Mf(x) > \alpha$ olması ancak ve ancak $x < \frac{1}{2\alpha}$ ise geçerlidir. Simetrik parçayla birlikte $\{Mf > \alpha\}$ kümesi, $1 - \frac{1}{2\alpha}$'dan $\frac{1}{2\alpha}$'ya giden, uzunluğu $\frac1\alpha - 1$ olan aralıktır.

Merkezsiz fonksiyon ve $x > 1$ için, $x$'i içeren ve uzunluğunun bir $s \le 1$ parçası blokta olan bir aralık $x - 1 + s$'den uzundur. $\frac{s}{x - 1 + s}$ oranı $s$ ile büyür, dolayısıyla supremum $\frac1x$'tir. $(0, x + \varepsilon)$ aralıkları ona yaklaşır. Demek ki $x > 1$ için $\widetilde{M}f(x) = \frac1x$ ve $0 < \alpha < 1$ için $|\{\widetilde{M}f > \alpha\}| = \frac2\alpha - 1$'dir. $\alpha = \frac14$'te iki uzunluk, @fig:hmx-opening içindeki gibi, $3$ ve $7$'dir.

## Bloğun gösterdiği

Bloğun $L^1$'deki normu $1$'dir. Demek ki $|\{Mf > \alpha\}| \le \frac{C}{\alpha} \lVert f \rVert_1$ biçimindeki bir [[weak-type-inequality|zayıf tip eşitsizliği]], merkezli aralıklar için $C \ge 1$, bütün aralıklar için $C \ge 2$ gerektirir. Bütün aralıklar için $2$'nin yettiğini ispatlarız. Merkezli aralıklar için de en iyi sabit bilinir ve garip bir sayıdır: @exr:hmx-melas.

$Mf$'nin doğru üzerindeki integrali burada sonsuzdur. @prop:ldiff-maximal-not-integrable gereğince bu, her $f \ne 0$ için olur. Demek ki $M$, $L^1$'in hiçbir $f \ne 0$ elemanını $L^1$'e götürmez.

Bölüm boyunca bizi üç soru götürür.

1. *Hangi ortalamalar?* Küpler, dyadik küpler, dikdörtgenler ya da azalan bir çekirdek yuvarların yerini alabilir mi?
2. *Hangi ölçü?* N6'nın ispatı ve @eq:hmx-two-means, $|B_{2r}| = 2^n |B_r|$ olmasını kullanır ve genel bir ölçünün böyle bir özelliği yoktur.
3. *$p = 1$'de ne kalır?* Zayıf sınır kalır, ama $Mf$ hangi $f$'ler için bir yuvar üzerinde integrallenebilirdir?

::: check chk:hmx-opening
1. $f = 1_{[0, 1]}$ için $x = 5$'te $Mf(x)$ ve $\widetilde{M}f(x)$'i bulun.
2. $f = 1_{[0, 1]}$ olsun. Hangi $x$'ler için $Mf(x) = f(x)$'tir?
3. $r > 0$ ile $g(x) = f(rx)$ olsun. $Mg$'yi $Mf$ ile ifade edin. $f$ için zayıf sınır $g$ için ne söyler?
:::
