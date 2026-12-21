---
title: Metriklenebilir uzayların çarpımları
source: content/G1-topology/10-metrization/03-metz-products.md
source_hash: "9824e403"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki metrik uzayın çarpımı üzerinde $d_1(x_1, y_1) + d_2(x_2, y_2)$ metriği vardır ve aynısı sonlu sayıda çarpan için de işler. Sayılabilir sonsuz sayıda çarpan olduğunda toplam ıraksayabilir. Önce her metriği $1$ ile sınırlarız, sonra çarpanlara toplamı sonlu olan ağırlıklar veririz.

::: theorem thm:metz-countable-product (Sayılabilir çarpımlar)
$n \ge 0$ için $(X_n, d_n)$ metrik uzaylar olsun. $X = \prod_n X_n$ üzerinde şu fonksiyonu tanımlayın:
$$ D(x, y) = \sum_{n \ge 0} 2^{-n} \min(d_n(x_n, y_n), 1). $$
O zaman $D$, $X$ üzerinde bir metriktir ve çarpım topolojisiyle uyumludur. Yani metriklenebilir uzayların sayılabilir bir çarpımı metriklenebilirdir.
:::

::: proof
Serinin terimleri en çok $2^{-n}$ olduğu için seri yakınsar ve $D(x, y) \le 2$ olur. $\min(d_n, 1)$ fonksiyonu $X_n$ üzerinde bir metriktir: $a, b \ge 0$ için $\min(a + b, 1) \le \min(a, 1) + \min(b, 1)$ olduğundan üçgen eşitsizliği sağlanır. Pozitif ağırlıklı bu tür terimlerin toplamı simetriktir ve üçgen eşitsizliğini sağlar. Ayrıca $D(x, y) = 0$ olması her $n$ için $x_n = y_n$ olmasını gerektirir. Demek ki $D$ bir metriktir.

$D$'nin her yuvarı, merkezini içeren bir temel açık küme içerir. $r > 0$ olsun ve $2^{1 - N} < r/2$ olacak biçimde $N$ seçelim. $y$, her $n < N$ için $d_n(x_n, y_n) < r/4$ koşulunu sağlasın. $n < N$ olan terimlerin toplamı $(r/4) \sum_n 2^{-n} = r/2$'den küçüktür. $n \ge N$ olan terimlerin toplamı da en çok $\sum_{n \ge N} 2^{-n} = 2^{1 - N} < r/2$ olur. Böylece $D(x, y) < r$ elde edilir. Bu $y$'lerin kümesi $x$'i içeren bir temel açık kümedir. $D$'nin her açık yuvarı, kendi noktalarını merkez alan yuvarların birleşimidir. Bu yüzden $D$'nin her açık kümesi çarpım topolojisinde açıktır.

Her temel açık küme, her noktası için o noktayı merkez alan bir $D$ yuvarı içerir. $x \in \prod_n U_n$ olsun; burada $U_n$ açıktır ve sonlu bir $F$ kümesinin dışındaki $n$ için $U_n = X_n$ geçerlidir. $n \in F$ için $B_{d_n}(x_n, \varepsilon_n) \subseteq U_n$ olacak biçimde $0 < \varepsilon_n < 1$ seçelim ve $r$, $n \in F$ olan $2^{-n} \varepsilon_n$ sayılarının en küçüğü olsun. $D(x, y) < r$ ise $n \in F$ için $2^{-n} \min(d_n(x_n, y_n), 1) < 2^{-n} \varepsilon_n$ olur. $\varepsilon_n < 1$ olduğundan bu, $d_n(x_n, y_n) < \varepsilon_n$ verir, yani $y_n \in U_n$ olur. Böylece $B_D(x, r) \subseteq \prod_n U_n$ bulunur.
:::

::: lean thm:metz-countable-product
:::

@fig:metz-weights içindeki resim ağırlıkları gösteriyor. İlk birçok koordinatı aynı olan noktalar, sonraki koordinatları ne olursa olsun $D$'ye göre yakındır. Bu, çarpım topolojisinin bir metrik aracılığıyla görünüşüdür: bir temel açık küme sonlu sayıda koordinatı kısıtlar.

::: figure fig:metz-weights {fig=g1-metz-weights width=0.85}
Bir çarpımın iki noktası için $D(x, y)$'nin terimleri. $n$ koordinatının çubuğunun yüksekliği $2^{-n} \min(d_n(x_n, y_n), 1)$'dir ve kesikli $2^{-n}$ sınırının altında kalır. $N$'den sonraki koordinatlar toplama en çok $2^{1 - N}$ katar.
:::

::: example ex:metz-products (Metriklenebilir çarpımlar)
$\mathbb{R}^{\mathbb{N}}$, $[0, 1]^{\mathbb{N}}$, $\{ 0, 1 \}^{\mathbb{N}}$ ve $\mathbb{N}^{\mathbb{N}}$ uzayları metriklenebilirdir. $\{ 0, 1 \}^{\mathbb{N}}$ üzerinde metrik $D(x, y) = \sum_n 2^{-n} |x_n - y_n|$ olur. İlk farkı $k$ koordinatında olan noktalar için $2^{-k} \le D(x, y) \le 2^{1-k}$ geçerlidir.
:::

## Sayılamaz çarpımlar

@prop:metz-necessary içindeki her özellik bir testtir ve sayılamaz bir çarpım birinci sayılabilirlik testini geçemez.

::: proposition prop:metz-uncountable-product (Sayılamaz çarpımlar)
$I$ sayılamaz olmak üzere $X = \prod_{i \in I} X_i$ olsun ve her $X_i$ en az iki noktalı bir Hausdorff uzayı olsun. O zaman $X$ hiçbir noktada birinci sayılabilir değildir, dolayısıyla $X$ metriklenebilir değildir.
:::

::: proof
$x \in X$ noktasını sabitleyelim. Her $i$ için $y_i \ne x_i$ olacak biçimde $y_i \in X_i$ ve $y_i \notin U_i$ olacak biçimde $x_i \in U_i$ açık kümesi seçelim; Hausdorff özelliği bunu sağlar. $W_1, W_2, \dots$, $x$'in komşulukları olsun. Her $W_k$, $x$'i içeren ve sonlu bir $F_k$ kümesindeki koordinatları kısıtlayan bir temel açık küme içerir. $F_k$ kümelerinin birleşimi sayılabilirdir, bu yüzden hepsinin dışında kalan bir $j \in I$ vardır. $V = \{ z : z_j \in U_j \}$ kümesi $x$'in bir komşuluğudur. $z$, $j$ dışındaki her koordinatta $x$ ile aynı olsun ve $z_j = y_j$ olsun. O zaman $z$, her $W_k$ içindeki temel kümede yer alır ve $z \notin V$ olur. Dolayısıyla hiçbir $W_k$, $V$ içinde değildir ve $W_k$ kümeleri $x$ noktasında bir komşuluk tabanı oluşturmaz.
:::

Demek ki $\{ 0, 1 \}^{\mathbb{R}}$ ve $[0, 1]^{\mathbb{R}}$, metriklenebilir olmayan kompakt Hausdorff uzaylarıdır. Bu önerme, @thm:metz-countable-product ile birlikte çarpımlar için soruyu yanıtlar: boş olmayan metriklenebilir uzayların bir çarpımı, ancak ve ancak sayılabilir sayıda çarpan dışındaki bütün çarpanlar tek noktalıysa metriklenebilirdir.

::: check chk:metz-products
1. $\{ 0, 1 \}^{\mathbb{N}}$ içinde $x = (0, 0, 0, \dots)$ ve $y = (0, 1, 0, 0, \dots)$ olsun. $D(x, y)$ değerini bulun.
2. @thm:metz-countable-product ispatı neden $d_n$ yerine $\min(d_n, 1)$ kullanıyor?
3. Tek noktalı bir uzayın $\aleph_1$ kopyasının çarpımı metriklenebilir midir?
:::
