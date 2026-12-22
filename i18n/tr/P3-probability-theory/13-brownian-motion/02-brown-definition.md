---
title: Gauss süreçleri ve tanım
source: content/P3-probability-theory/13-brownian-motion/02-brown-definition.md
source_hash: "159081ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:brown-walk-fdd içindeki limitler, kovaryansı $\min(t_i, t_j)$ olan Gauss vektörleridir. Sonlu alt aileleri hep Gauss vektörü olan bir rastgele değişken ailesinin bir adı vardır.

::: definition def:brown-gaussian-process (Gauss süreci)
$T$ bir küme olsun. Tek bir olasılık uzayındaki rastgele değişkenlerin bir $(X_t)_{t \in T}$ ailesinde her $t_1, \ldots, t_m \in T$ için $(X_{t_1}, \ldots, X_{t_m})$ vektörü bir Gauss vektörü (@def:lind-gaussian-vector) ise bu aileye **Gauss süreci** (Gaussian process) denir. Ailenin ortalama fonksiyonu $\mu(t) = \mathbb{E} X_t$, kovaryans fonksiyonu ise $c(s, t) = \operatorname{Cov}(X_s, X_t)$ fonksiyonudur.
:::

Bir Gauss vektörünün dağılımı, ortalaması ve kovaryansı ile belirlenir. Bu yüzden $\mu$ ve $c$, $\mathbb{P}\big((X_{t_1}, \ldots, X_{t_m}) \in A\big)$ biçimindeki bütün dağılımları, yani sürecin sonlu boyutlu dağılımlarını belirler. Kovaryans fonksiyonu pozitif yarı tanımlıdır: $a_1, \ldots, a_m \in \mathbb{R}$ için
$$ \sum_{i, j} a_i a_j \, c(t_i, t_j) = \operatorname{Var}\Big( \sum_i a_i X_{t_i} \Big) \ge 0 . $$
Tersine, $\mu$ bir fonksiyon, $c$ de $T \times T$ üzerinde pozitif yarı tanımlı simetrik bir fonksiyon olsun. $t_1, \ldots, t_m$ için $N\big((\mu(t_i)), (c(t_i, t_j))\big)$ dağılımını alın. Bu dağılım, @prop:lind-gaussian-linear önermesinin 1. maddesi gereğince vardır. Bu dağılımlar tutarlıdır, çünkü bir Gauss vektörünün alt vektörü, kovaryansı alt matris olan bir Gauss vektörüdür. Sayılabilir $T$ için Kolmogorov genişleme teoremi (@thm:indep-kolmogorov-extension), ortalaması $\mu$ ve kovaryansı $c$ olan bir Gauss süreci verir. Aynı ispat her $T$ kümesi için işler [@durrett2019].

$T = [0, \infty)$ ve $c(s, t) = \min(s, t)$ için pozitifliğin kısa bir ispatı vardır. $\min(s, t) = \int_0^\infty \mathbf{1}_{[0, s]}(u) \mathbf{1}_{[0, t]}(u) \, du$ olduğundan
$$ \sum_{i, j} a_i a_j \min(t_i, t_j) = \int_0^\infty \Big( \sum_i a_i \mathbf{1}_{[0, t_i]}(u) \Big)^2 du \ge 0 . $$ {#eq:brown-min-psd}
@fig:brown-covariance, $\min(s, t)$ fonksiyonunu çizer ve onu yürüyüşlerle karşılaştırır.

::: figure fig:brown-covariance {fig=p3-brown-covariance width=1.0 panels=2}
$\min(s, t)$ kovaryansı, numpy tohumu $2$ ile. (a) $[0, 1]^2$ karesi $\min(s, t)$ değerine göre gölgelendirilmiştir, büyük değerler daha koyudur. $\frac14$, $\frac12$ ve $\frac34$ düzey eğrileri de çizilmiştir. Her düzey eğrisinin köşegen üzerinde bir köşesi vardır. (b) $s = \frac14, \frac12, \frac34$ için $t \mapsto \min(s, t)$ kesitleri. Noktalar, $t = k/8$ anlarında $20\,000$ yürüyüş üzerinden $W_{64}(s)$ ve $W_{64}(t)$ değerlerinin örneklem kovaryanslarıdır.
:::

## Brown hareketi

::: definition def:brown-brownian (Brown hareketi)
Rastgele değişkenlerin bir $(B_t)_{t \ge 0}$ ailesi şu iki koşulu sağlıyorsa bu aileye **Brown hareketi** (Brownian motion) denir:

1. ortalaması $0$ ve kovaryansı $\operatorname{Cov}(B_s, B_t) = \min(s, t)$ olan bir Gauss sürecidir ve
2. hemen hemen her $\omega$ için $t \mapsto B_t(\omega)$ yolu $[0, \infty)$ üzerinde süreklidir.
:::

$\operatorname{Var} B_0 = 0$ olduğundan hemen hemen kesin olarak $B_0 = 0$ olur. Standart denk tanım artımları kullanır.

::: proposition prop:brown-increments (Artımlarıyla Brown hareketi)
$(B_t)_{t \ge 0}$ rastgele değişkenlerin bir ailesi olsun. O zaman @def:brown-brownian tanımının 1. maddesi, ancak ve ancak hemen hemen kesin olarak $B_0 = 0$ ise ve her $0 = t_0 < t_1 < \cdots < t_m$ için $B_{t_i} - B_{t_{i-1}}$ artımları bağımsız ve dağılımları $N(0, t_i - t_{i-1})$ ise sağlanır.
:::

::: proof
Önce 1. madde sağlansın. Artımlar vektörü, $(B_{t_0}, \ldots, B_{t_m})$ vektörünün doğrusal bir görüntüsüdür. Bu yüzden @prop:lind-gaussian-linear önermesinin 2. maddesi gereğince Gauss vektörüdür. Varyansları $t_i - 2 t_{i-1} + t_{i-1} = t_i - t_{i-1}$ olur. $i < j$ için $t_{i-1} < t_i \le t_{j-1} < t_j$ olduğundan
$$ \operatorname{Cov}(B_{t_i} - B_{t_{i-1}}, B_{t_j} - B_{t_{j-1}}) = t_i - t_i - t_{i-1} + t_{i-1} = 0 . $$
@prop:lind-uncorrelated-independent gereğince artımlar bağımsızdır.

Tersine, bağımsız normal değişkenler bir Gauss vektörü oluşturur, çünkü vektörün karakteristik fonksiyonu $e^{-u_i^2 (t_i - t_{i-1})/2}$ çarpanlarının çarpımıdır. $0 < t_1 < \cdots < t_m$ için $(B_{t_1}, \ldots, B_{t_m})$ vektörü, artımların, köşegenin altında birler bulunan matris altındaki görüntüsüdür. Dolayısıyla @prop:brown-walk-fdd ispatının sonundaki hesaba göre, kovaryansı $\min(t_i, t_j)$ olan bir Gauss vektörüdür. Sonlu her zaman kümesi, $B_0 = 0$ eklenerek bu biçimde sıralanır.
:::

Yani $s < t$ için $B_t - B_s \sim N(0, t - s)$ olur. $h$ süresindeki artımın büyüklüğü $\sqrt{h}$'dir ve bu, küçük $h$ için $h$'den çok daha büyüktür. Bu, yolların pürüzlü olduğunu şimdiden düşündürür. Mathlib'de tanımın 1. maddesi `ProbabilityTheory.IsPreBrownianReal` ile verilir, `IsBrownianReal` ise sürekli yolları ekler.

## Süreklilik ayrı bir koşuldur

Sonlu boyutlu dağılımlar, yolların sürekli olup olmadığını belirlemez. $B$ bir Brown hareketi olsun. $U$, $[0, 1]$ üzerinde düzgün dağılımlı ve $B$'den bağımsız olsun. Şunu tanımlayın:
$$ B'_t = B_t + \mathbf{1}_{\{t = U\}} . $$
Her sabit $t$ için $\mathbb{P}(B'_t \ne B_t) = \mathbb{P}(U = t) = 0$ olur. Bu yüzden her $(B'_{t_1}, \ldots, B'_{t_m})$ sonlu ailesi hemen hemen kesin olarak $(B_{t_1}, \ldots, B_{t_m})$'ye eşittir ve $B'$ 1. maddeyi sağlar. Ama $B'$ yollarının hemen hiçbiri sürekli değildir, çünkü her yol $U$ anında $1$ kadar sıçrar.

Kolmogorov teoreminin kurduğu süreç, çarpım σ-cebiri ile $\mathbb{R}^{[0, \infty)}$ üzerinde yaşar. Bu σ-cebirdeki her olay, sayılabilir çoklukta andaki değerlerle belirlenir, çünkü bu tür olaylar silindirleri içeren bir σ-cebir oluşturur. Sürekli fonksiyonlar kümesi bu türden değildir. Bu yüzden o inşa sürekli yollar veremez. Doğrudan bir inşa gerekir; @sec:brown-levy kısmı böyle bir inşa verir.

::: check chk:brown-definition
1. $B$ bir Brown hareketi olsun. $B_3 - B_1$ dağılımını ve $B_1$ ile $B_3 - B_1$ kovaryansını bulun.
2. $c(s, t) = \max(s, t)$ fonksiyonu $[0, \infty)$ üzerinde pozitif yarı tanımlı mıdır? $1$ ve $2$ anlarını $a = (1, -1)$ ile test edin.
3. $Z \sim N(0, 1)$ için $X_t = tZ$ olsun. $X$ bir Gauss süreci midir? Kovaryansını bulun ve neden bir Brown hareketi olmadığını söyleyin.
:::
