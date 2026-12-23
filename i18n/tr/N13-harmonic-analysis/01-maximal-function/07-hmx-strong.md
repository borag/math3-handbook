---
title: "Dikdörtgenler"
source: content/N13-harmonic-analysis/01-maximal-function/07-hmx-strong.md
source_hash: "9118cc6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişkenlerin ölçekleri farklıysa bir ortalama için doğal kümeler yuvarlar değil, kenarlarının uzunlukları farklı olan dikdörtgenlerdir. Keyfî sınırlı $I_i$ açık aralıklarıyla $R = I_1 \times \dots \times I_n$ açık dikdörtgenlerini alırız, dolayısıyla kenarlar eksenlere paraleldir.

$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için **güçlü maksimal fonksiyon** (strong maximal function) şudur:
$$ M_s f(x) = \sup_{R \ni x} \frac{1}{|R|} \int_R |f(y)| \, dy . $$ {#eq:hmx-strong-maximal}
$x$ çevresindeki uzun ve ince bir dikdörtgen, $x$ çevresinde ölçüsü onunkiyle karşılaştırılabilir olan hiçbir yuvarın içinde değildir, dolayısıyla @eq:hmx-two-means gibi bir sınır yoktur.

## Her seferinde tek bir koordinat

Ortalamayı önce $y_1$'e, sonra $y_2$'ye göre alır, böyle devam ederiz ve her adımda doğru üzerindeki maksimal teoremi kullanırız. Bir $g : \mathbb{R}^n \to [0, \infty]$ Borel fonksiyonu için şunu tanımlayın:
$$ M^{(i)} g(x) = \sup_{a < x_i < b} \frac{1}{b - a} \int_a^b g(x_1, \dots, x_{i-1}, t, x_{i+1}, \dots, x_n) \, dt . $$ {#eq:hmx-coordinate}
Bu, $i$'inci eksene paralel her doğru üzerindeki merkezsiz maksimal fonksiyondur.

::: theorem thm:hmx-strong (Güçlü maksimal teorem) {lean="none: Mathlib has no strong maximal function"}
$1 < p < \infty$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman
$$ \lVert M_s f \rVert_p \le C_p^n \, \lVert f \rVert_p , \qquad C_p = 2 (2p')^{1/p} . $$ {#eq:hmx-strong-bound}
:::

::: proof
*Tek koordinat.* $M^{(i)} g$ fonksiyonu Borel'dir. Gerçekten, $x_i$ çevresindeki bir $(a, b)$ aralığı, uç noktaları rasyonel olan büyüyen aralıkların birleşimidir, dolayısıyla yalnızca rasyonel $a < b$ alabiliriz. Sabit tutulan $a < b$ için @eq:hmx-coordinate içindeki integral, Tonelli teoremi gereğince öteki koordinatların bir Borel fonksiyonudur ve $a < x_i < b$ koşulu bir Borel kümesini betimler. Sayılabilir çoklukta Borel fonksiyonunun supremumu Borel'dir.

Doğru üzerinde merkezsiz maksimal fonksiyon, @eq:hmx-uncentred-line gereğince $2$ sabitiyle zayıf sınırı sağlar. Demek ki $\frac\alpha2$ yüksekliğindeki kesim, @thm:hmx-radon teoreminin 3. maddesindeki gibi ve $N_n$'nin yerinde $2$ ile, $h \in L^p(\mathbb{R})$ için $\lVert \widetilde{M} h \rVert_p \le C_p \lVert h \rVert_p$ verir. $h \notin L^p(\mathbb{R})$ için sağ taraf sonsuzdur. Bunu $i$'inci eksene paralel her doğru üzerinde uygulayın, $p$'inci kuvvetini alın ve öteki koordinatlar üzerinden integralleyin. Tonelli teoremi, her $g \ge 0$ Borel fonksiyonu için $\lVert M^{(i)} g \rVert_p \le C_p \lVert g \rVert_p$ verir.

*Bütün koordinatlar.* $f$'nin sıfır ölçülü bir küme üzerinde değişmesi bir dikdörtgen üzerindeki hiçbir ortalamayı değiştirmez, dolayısıyla $f$'yi Borel alabiliriz. $x \in R = I_1 \times \dots \times I_n$ olsun. Bütün $y_2, \dots, y_n$ için $|f(y_1, y_2, \dots, y_n)|$'nin $y_1 \in I_1$ üzerindeki ortalaması en çok $M^{(1)}|f|(x_1, y_2, \dots, y_n)$'dir. Bu sınırın $y_2 \in I_2$ üzerindeki ortalaması en çok $M^{(2)} M^{(1)} |f| (x_1, x_2, y_3, \dots, y_n)$'dir. $n$ adımdan sonra $|f|$'nin $R$ üzerindeki ortalaması en çok $M^{(n)} \cdots M^{(1)} |f|(x)$'tir. Demek ki
$$ M_s f \le M^{(n)} \cdots M^{(1)} |f| , $$ {#eq:hmx-iterate}
ve $C_p$ sabitli $n$ sınır teoremi verir. $M_s f$ fonksiyonu Borel'dir, çünkü $\{M_s f > \alpha\}$ açık dikdörtgenlerin bir birleşimidir.
:::

::: corollary cor:hmx-strong-differentiation (Dikdörtgenlerle türev) {lean="none: the proof needs the strong maximal theorem, which this library has not stated yet"}
$1 < p \le \infty$ olsun ve $f$, $\mathbb{R}^n$ üzerinde, her kompakt $K$ için $f \in L^p(K)$ olan ölçülebilir bir fonksiyon olsun. Hemen her $x$ için, $f$'nin, kenarları eksenlere paralel olan $R \ni x$ açık dikdörtgenleri üzerindeki ortalamaları, $R$'nin çapı $0$'a giderken $f(x)$'e yakınsar.
:::

::: proof
@cor:hmx-differentiation ispatındaki gibi, $p < \infty$ ile $f \in L^p(\mathbb{R}^n)$ olduğunu varsayabiliriz. $\Lambda f(x)$, $\frac{1}{|R|} \int_R |f - f(x)| \, dy$'nin $R \ni x$ ve $\operatorname{diam} R \to 0$ için üst limiti olsun. $g \in C_c(\mathbb{R}^n)$ için yine $\Lambda f \le M_s(f - g) + |f - g|$'dir. @thm:hmx-strong ve Markov eşitsizliği gereğince $\{\Lambda f > 2\alpha\}$, ölçüsü en çok $\alpha^{-p}(C_p^{np} + 1) \lVert f - g \rVert_p^p$ olan bir kümenin içindedir. Böyle $g$'ler $L^p(\mathbb{R}^n)$'de yoğundur (@thm:lsp-dense), dolayısıyla bu, her $\alpha$ için sıfır ölçülü bir kümedir.
:::

## Birim kare

$p = 1$'de yineleme ilk adımdan sonra bozulur, çünkü $M^{(1)}|f|$ integrallenebilir değildir. Kayıp gerçektir. $f = 1_{[0, 1]^2}$ olsun. $f$'nin $I_1 \times I_2$ üzerindeki bir ortalaması, $1_{[0, 1]}$ bloğunun iki ortalamasının çarpımıdır, dolayısıyla $m = \widetilde{M} 1_{[0, 1]}$ ile $M_s f(x_1, x_2) = m(x_1) \, m(x_2)$'dir. Kısım 1.1 gereğince $[0, 1]$ üzerinde $m = 1$, $t > 1$ için $m(t) = \frac1t$ ve $t < 0$ için $m(t) = \frac{1}{1 - t}$'dir. Ayrıca $0 < \beta < 1$ için $|\{m > \beta\}| = \frac2\beta - 1$'dir. $0 < \alpha < 1$ olsun. $m(x_2) > \alpha$ olan, sabit tutulan bir $x_2$ için, $m(x_1) > \alpha / m(x_2)$ olan $x_1$'lerin kümesinin uzunluğu $\frac{2 m(x_2)}{\alpha} - 1$'dir. $m(x_2) > \alpha$ olan, uzunluğu $\frac2\alpha - 1$ olan küme üzerinde integralleriz:
$$ |\{M_s f > \alpha\}| = \frac2\alpha \Big( 1 + 2 \int_1^{1/\alpha} \frac{dt}{t} \Big) - \Big( \frac2\alpha - 1 \Big) = 1 + \frac4\alpha \log \frac1\alpha . $$ {#eq:hmx-square}
Demek ki $\alpha \, |\{M_s f > \alpha\}|$, $\alpha \to 0$ için $4 \log \frac1\alpha$ gibi büyür, oysa $\lVert f \rVert_1 = 1$'dir. $(1, 1)$ tipinde bir zayıf sınır yoktur. @fig:hmx-strong kümelerin üçünü gösterir. Bir eksen boyunca uzakta incelirler, ama $\frac1\alpha$'ya kadar uzanırlar.

::: figure fig:hmx-strong {fig=n13-hmx-strong width=0.95}
Birim kare ve $M_s 1_{[0,1]^2}$'nin $\frac12$, $\frac14$ ve $\frac18$'in üstünde olduğu kümeler. Alanları $6.55$, $23.18$ ve $67.54$'tür. Her kümenin sınırı dört hiperbol yayından ve uzunluğu $1$ olan dört doğru parçasından oluşur.
:::

Jessen, Marcinkiewicz ve Zygmund, $|f| (\log^+ |f|)^{n-1}$ sınırlı kümeler üzerinde integrallenebilirse dikdörtgenler üzerindeki ortalamaların hemen her yerde yakınsadığını ispatladı [@jessen1935]. @thm:hmx-llogl gereğince her logaritma, yinelemenin bir adım daha ilerlemesinin bedelini öder. Teoremi ispatlamıyoruz.

## Bütün yönler

Dikdörtgenler ayrıca dönebiliyorsa ne olur? $f \in L^1_{\mathrm{loc}}(\mathbb{R}^2)$ için $M_a f(x)$, $|f|$'nin, düzlemde $x$'i içeren, kenarları herhangi bir yönde olan bütün açık dikdörtgenler üzerindeki ortalamalarının supremumu olsun.

::: proposition prop:hmx-all-directions (Bütün yönlerde dikdörtgenler) {lean="none: Mathlib has no maximal function over rectangles in all directions"}
$1 \le p \le 2$ için, bütün $f \in L^p(\mathbb{R}^2)$'ler için $\lVert M_a f \rVert_p \le C \lVert f \rVert_p$ olan bir $C$ sabiti yoktur. Gerçekten, $f$ birim diskin gösterge fonksiyonuysa $\lVert M_a f \rVert_p = \infty$'dur.
:::

::: proof
$|x| \ge 2$ olsun. Düzlemi $x = (|x|, 0)$ olacak biçimde döndürün. $(-1, |x| + 1) \times (-1, 1)$ açık dikdörtgeni $x$'i ve birim diski içerir ve alanı $2(|x| + 2) \le 4|x|$'tir. Demek ki $M_a f(x) \ge \frac{\pi}{4|x|}$'tir. $|x|^{-p}$'nin $\{|x| > 2\}$ üzerindeki integrali, @prop:cvar-power-integrable ve ölçekleme gereğince, $p \le 2$ için sonsuzdur.
:::

Disk $p > 2$ için hiçbir şey söylemez. Orada cevap, her $p < \infty$ için, yine hayırdır. Bölüm 12 bunu, küçük bir kümede örtüşen birçok ince dikdörtgenle gösterir.

::: check chk:hmx-strong
1. $M_c$ merkezli kareler üzerindeki maksimal fonksiyon olmak üzere, $M_s 1_{[0, 1]^2}$ ve $M_c 1_{[0,1]^2}$'yi $(4, \frac12)$ noktasında bulun.
2. $(\frac52, 3)$ noktası, $\alpha = \frac18$ için @fig:hmx-strong içindeki kümede midir? Ya $\alpha = \frac14$ için?
3. @thm:hmx-strong teoreminin ispatı $p > 1$'i nerede kullanır?
:::
