---
title: "Test fonksiyonlarıyla geçicilik"
source: content/P4-stochastic-processes/03-harmonic-drift/04-drift-transience.md
source_hash: "363104c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:drift-recurrence-superharmonic ile geçiciliği ispatlamak için her durumda üst harmonik olan bir fonksiyona ihtiyacımız var. Bir eşitsizliği uzaklarda kontrol etmek ve orijinin yakınındaki sonlu bir durum kümesini göz ardı etmek daha kolaydır. Bu kısım, sonlu bir kümenin zarar vermediğini gösterir.

::: proposition prop:drift-transience-criterion (Bir test fonksiyonuyla geçicilik) {lean="none: the proof rests on superharmonic functions along a path, which is not in Lean yet"}
$P$ indirgenemez olsun. $P$ ancak ve ancak şu koşulları sağlayan sonlu ve boş olmayan bir $F \subseteq S$ kümesi ile sınırlı bir $f : S \to \mathbb{R}$ fonksiyonu varsa geçicidir: $f$, $S \setminus F$ üzerinde üst harmoniktir ve bir $x_0 \notin F$ için $f(x_0) < \min_F f$'dir.
:::

::: proof
$F$, $f$ ve $x_0$ verilmiş olsun ve $P$'nin kalıcı olduğunu varsayın. $|f| \le M$ ve $V = f + M \ge 0$ olsun. Kalıcılık gereğince $\mathbb{P}_{x_0}$ altında hemen hemen kesin olarak $\tau_F < \infty$'dur. Demek ki @eq:drift-stopped şunu verir:
$$ \min_F V \le \mathbb{E}_{x_0}\big[V(X_{\tau_F})\big] \le V(x_0) < \min_F V , $$
bu bir çelişkidir.

Tersine, $P$ geçici olsun. Bir $a$ durumunu sabitleyin ve $F = \{a\}$, $f(x) = \mathbb{P}_x(\tau_a < \infty)$ olsun. Bu $f$ sınırlıdır, $a$ dışında harmoniktir ve $f(a) = 1$'dir. $f = 1$ ise $\mathbb{P}_a(\tau_a^+ < \infty) = Pf(a) = 1$ olur ve $a$ kalıcıdır. Demek ki bir $x_0 \ne a$ için $f(x_0) < 1$'dir.
:::

$f \ge 0$ için @eq:drift-stopped eşitsizliği daha fazlasını, herhangi bir durumdan $F$'ye gelme olasılığı için bir sınır verir:
$$ \mathbb{P}_x(\tau_F < \infty) \le \frac{f(x)}{\min_F f} . $$ {#eq:drift-escape}

## Uzayda rastgele yürüyüş

P1, $\mathbb{Z}^3$ üzerindeki basit rastgele yürüyüşün geçici olduğunu, her uzunluktaki yolların sayısı için sınırlarla ispatladı (@thm:polya-recurrence). @fig:drift-zd içindeki resimde, simüle edilen yürüyüşlerden $0$'a geri dönmüş olanların oranı $d = 3$ için yatıklaşır. Bir test fonksiyonu bunu saymadan ve her $d \ge 3$ boyutunda birden ispatlar.

::: figure fig:drift-zd {fig=p4-drift-zd width=1.0}
$\mathbb{Z}^d$ üzerinde $0$'dan başlayan $20\,000$ basit rastgele yürüyüşten, $n$ anına kadar $0$'a geri dönmüş olanların oranı, $d = 1$, $2$ ve $3$ için, numpy tohumu $11$. $n = 10^4$ anında oranlar $0.99$, $0.74$ ve $0.34$'tür. Kesikli çizgi, uzaydaki $0.3405$ dönüş olasılığıdır (P1, Kısım 12.5).
:::

Fonksiyon nereden geliyor? $\mathbb{Z}^d$ üzerindeki yürüyüş için
$$ Pf(x) - f(x) = \frac{1}{2d} \sum_{i=1}^{d} \big( f(x + e_i) + f(x - e_i) - 2 f(x) \big) , $$ {#eq:drift-discrete-laplacian}
burada $e_1, \ldots, e_d$ birim vektörlerdir. Her terim bir ikinci farktır ve $f$ yavaş değiştiğinde $\partial_i^2 f(x)$'e yakındır. Demek ki $Pf - f$, $f$'nin Laplasyeninin $\frac{1}{2d}$ katına yakındır. $\mathbb{R}^d \setminus \{0\}$ üzerinde $g(z) = |z|^{-\alpha}$ için
$$ \partial_i^2 g(z) = -\alpha |z|^{-\alpha - 2} + \alpha (\alpha + 2) z_i^2 |z|^{-\alpha - 4} , \qquad \sum_{i=1}^{d} \partial_i^2 g(z) = \alpha (\alpha + 2 - d) |z|^{-\alpha - 2} . $$ {#eq:drift-power-laplacian}
$0 < \alpha < d - 2$ için toplam negatiftir ve yaklaşımın hatası için yer vardır.

::: proposition prop:drift-zd (Kafes üzerindeki basit rastgele yürüyüş) {lean="none: the proof needs a Taylor estimate of a power of the norm along the simple walk on the lattice, a long estimate that is not in Lean yet"}
$d \ge 3$ ve $0 < \alpha < d - 2$ olsun, örneğin $\alpha = (d - 2)/2$. $x \ne 0$ olan $x \in \mathbb{Z}^d$ için $f(x) = |x|^{-\alpha}$ ve $f(0) = 1$ olsun. Öyle bir $R$ sayısı vardır ki $f$, basit rastgele yürüyüş için $\{x : |x| \ge R\}$ üzerinde üst harmoniktir. Özel olarak, yürüyüş geçicidir.
:::

::: proof
$|x| \ge 2$ olsun ve $i$'yi sabitleyin. $|t| \le 1$ olan $x + te_i$ noktaları $|x + te_i| \ge |x| - 1 \ge |x|/2$ koşulunu sağlar. $\phi(t) = g(x + te_i) + g(x - te_i)$ olsun. O zaman $\phi'(0) = 0$'dır, dolayısıyla Taylor formülü, şu eşitliği sağlayan bir $\theta \in (0, 1)$ verir:
$$ f(x + e_i) + f(x - e_i) - 2 f(x) = \phi(1) - \phi(0) = \tfrac12 \phi''(\theta) = \tfrac12 \big( \partial_i^2 g(x + \theta e_i) + \partial_i^2 g(x - \theta e_i) \big) . $$
$g$'nin üçüncü türevleri $0$ dışında süreklidir ve $-\alpha - 3$ dereceden homojendir. Demek ki mutlak değerce en çok $C |z|^{-\alpha - 3}$'tür; burada $C$, onların birim küre üzerindeki en büyük mutlak değeridir. Ortalama değer teoremi gereğince sağ taraf $\partial_i^2 g(x)$'ten en çok $C (|x|/2)^{-\alpha - 3}$ kadar farklıdır. $i$ üzerinden toplarız ve @eq:drift-power-laplacian eşitliğini kullanırız:
$$ Pf(x) - f(x) = \frac{1}{2d} \Big( \alpha (\alpha + 2 - d) |x|^{-\alpha - 2} + \varepsilon(x) \Big) , \qquad |\varepsilon(x)| \le d \, C \, 2^{\alpha + 3} |x|^{-\alpha - 3} . $$
Birinci terim negatiftir ve $|x| \to \infty$ iken $|\varepsilon(x)| / |x|^{-\alpha - 2}$ oranı $0$'a yakınsar. Demek ki büyük bir $R \ge 2$ için, $|x| \ge R$ olduğunda $Pf(x) < f(x)$'tir.

$F = \{x \in \mathbb{Z}^d : |x| < R\}$ olsun. Bu küme sonludur ve $0$'ı içerir. $0 < f \le 1$ ve $\min_F f \ge R^{-\alpha} > 0$'dır. $|x| \to \infty$ iken $f(x) \to 0$ olduğundan bir $x_0 \notin F$ için $f(x_0) < \min_F f$'dir. @prop:drift-transience-criterion gereğince yürüyüş geçicidir.
:::

$f(0) = 1$ değeri bir seçimdir. Sürüklenmeyi yalnızca $0$'da ve onun $2d$ komşusunda değiştirir ve bu noktalar $F$'dedir. $d = 3$ ve $\alpha = \frac12$ için, Kısım 3.5'teki Go fonksiyonu `Drift`, $|x_i| \le 40$ olan her noktada $Pf < f$ bulur; $0$ noktası ile $\pm 2 e_i$ biçimindeki altı nokta bunun dışındadır. $0$'da $Pf = f$'dir ve $\pm 2 e_i$'de $Pf - f$ farkı yaklaşık $0.0016$'dır (@fig:drift-test-function).

::: figure fig:drift-test-function {fig=p4-drift-test-function width=1.0 panels=2}
$\mathbb{Z}^3$ üzerindeki yürüyüş için test fonksiyonları. (a) $(x_1, x_2, 0)$ noktaları üzerinde, $f(0) = 1$ ile $|x|^{-1/2}$ fonksiyonu. $\pm 2 e_i$ noktaları dışında üst harmoniktir; noktalar $0$'ı ve bunların üçünü işaretler. (b) $|x|^{-1}$ için $Pf - f$'nin işareti bölgeden bölgeye değişir: pozitif olduğu yerde dolu bir nokta, negatif olduğu yerde bir halka ve $0$ olduğu merkezde bir halka vardır.
:::

::: pitfall pit:drift-critical-power (Harmonik kuvvet)
$|z|^{2 - d}$ fonksiyonu $\mathbb{R}^d \setminus \{0\}$ üzerinde harmoniktir ve doğal seçim gibi görünür. Ama $\alpha = d - 2$ için ispattaki ana terim $0$'dır ve $Pf - f$'nin işareti hatanın işaretidir. $d = 3$ için bu fark $(4, 0, 0)$'da yaklaşık $0.00058$, $(2, 2, 2)$'de ise $-0.00074$'tür. Eksen üzerinde her $n \ge 2$'de pozitiftir, çünkü
$$ \frac{1}{n + 1} + \frac{1}{n - 1} + \frac{4}{\sqrt{n^2 + 1}} \ge \frac2n \Big( 1 + \frac{1}{n^2} + \frac{1}{n^4} \Big) + \frac4n \Big( 1 - \frac{1}{2 n^2} \Big) > \frac6n . $$
Demek ki $|x|^{-1}$, hangi sonlu küme alınırsa alınsın, onun dışında üst harmonik değildir (@fig:drift-test-function (b)) ve ispat $\alpha < d - 2$ koşuluna ihtiyaç duyar.
:::

::: check chk:drift-transience
1. $p = 0.6$ olan, $\mathbb{N}$ üzerindeki yürüyüş geçicidir. @prop:drift-transience-criterion için bir $F$ kümesi ve bir $f$ fonksiyonu verin.
2. @prop:drift-zd önermesinin ispatı $d = 2$ için nerede bozulur?
3. $f(x_0) < \min_F f$ koşulu neden @prop:drift-transience-criterion içinde bulunmak zorundadır?
:::
