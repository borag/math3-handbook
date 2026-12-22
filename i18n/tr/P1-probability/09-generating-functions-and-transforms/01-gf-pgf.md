---
title: Olasılık üreten fonksiyonlar
source: content/P1-probability/09-generating-functions-and-transforms/01-gf-pgf.md
source_hash: "ac135854"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir zar atın ve gelen sayıya $X$ deyin. Altı olasılığı bir polinomun katsayıları olarak yazın:
$$ G(s) = \tfrac16 s + \tfrac16 s^2 + \tfrac16 s^3 + \tfrac16 s^4 + \tfrac16 s^5 + \tfrac16 s^6 . $$
Polinom, $X$'in bütün dağılımını taşır: $s^k$'nin katsayısı $\mathbb{P}(X = k)$'dır. Daha fazlasını da verir. $s = 1$ için katsayılar toplanır, yani $G(1) = 1$ olur. Türev $G'(s) = \frac16 (1 + 2s + 3s^2 + 4s^3 + 5s^4 + 6s^5)$'tir ve $s = 1$ için $\frac{21}{6} = 3.5$ eder. Bu, $X$'in beklenen değeridir. Sonraki kısımda bu polinom, iki zarın toplamının dağılımını da verecek.

## Tanım

@thm:lotus gereğince $G(s)$, $s^X$ rastgele değişkeninin beklenen değeridir. Bu biçim, değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alan her değişken için anlamlıdır.

::: definition def:pgf (Olasılık üreten fonksiyon)
$X$, değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alan bir rastgele değişken olsun ve $p_k = \mathbb{P}(X = k)$ olsun. $X$'in **olasılık üreten fonksiyon**u (probability generating function), serinin mutlak yakınsadığı her gerçek $s$ sayısı için şöyle tanımlanır:
$$ G_X(s) = \mathbb{E}[s^X] = \sum_{k=0}^{\infty} p_k s^k , $$
Burada $s^0 = 1$ alınır, $s = 0$ için de.
:::

::: lean def:pgf
:::

Kısaca pgf yazarız. $|s| \le 1$ için $\sum_k p_k |s|^k \le \sum_k p_k = 1$ olur. Bu yüzden seri $[-1, 1]$ üzerinde mutlak yakınsar ve [[radius-of-convergence]] $R$ en az 1'dir (@prop:ps-radius). Pgf yalnızca $X$'in dağılımına bağlıdır, bu yüzden bir dağılımın pgf'sinden de söz ederiz.

::: example ex:gf-pgf-examples (Örnek: klasik dağılımların pgf'leri)
$0 < p < 1$, $q = 1 - p$ ve $\lambda > 0$ olsun.

1. $X \sim \operatorname{Ber}(p)$ için $G_X(s) = q + ps$.
2. $X \sim \operatorname{Bin}(n, p)$ için binom teoremi her $s$ için $G_X(s) = \sum_{k=0}^{n} \binom{n}{k} (ps)^k q^{n-k} = (q + ps)^n$ verir.
3. $X \sim \operatorname{Poisson}(\lambda)$ için üstel seri her $s$ için $G_X(s) = \sum_{k \ge 0} e^{-\lambda} (\lambda s)^k / k! = e^{\lambda (s - 1)}$ verir.
4. $X \sim \operatorname{Geom}(p)$ için geometrik seri, $|s| < 1/q$ olmak üzere $G_X(s) = \sum_{k \ge 1} q^{k-1} p s^k = \dfrac{ps}{1 - qs}$ verir. Burada $R = 1/q$.
5. $k \ge 1$ için $p_k = \frac{6}{\pi^2 k^2}$ olsun. $\sum 1/k^2 = \pi^2/6$ olduğundan bu sayıların toplamı 1'dir. $\frac{6}{\pi^2} \sum_{k \ge 1} s^k / k^2$ pgf'si $s = 1$ için yakınsar ama $s > 1$ için yakınsamaz, bu yüzden $R = 1$.
:::

Örnek olmayan bir durum: $X$, $-1$, 0 ve 1 değerlerinin her birini $\frac13$ olasılıkla alsın. O zaman $s \ne 0$ için $\mathbb{E}[s^X] = \frac13 (s^{-1} + 1 + s)$ olur ve bu, $s$'de bir kuvvet serisi değildir. $\frac12$ ve 1 değerlerini alan bir değişken $\frac12 (\sqrt{s} + s)$ verir, bu da yine bir kuvvet serisi değildir. Pgf, sayma değişkenleri için bir araçtır. Diğer değişkenler için @sec:gf-mgf, onun yerine $\mathbb{E}[e^{tX}]$ ifadesini kullanır.

## Pgf'den olasılıklar ve momentler

@fig:gf-pgf-curve, üç Poisson dağılımının pgf'lerini $[0, 1]$ üzerinde gösteriyor. Her eğri $p_0 = G(0)$ yüksekliğinden başlar, yükselir, yukarı doğru kıvrılır ve $(1, 1)$ noktasında biter. Sonraki önerme bu olguları ispatlar ve eğrinin dağılımı belirlediğini gösterir.

::: figure fig:gf-pgf-curve {fig=p1-pgf-curve width=1}
$[0, 1]$ üzerinde olasılık üreten fonksiyonlar. (a) $\lambda = 0.5$, 1 ve 2 için $\operatorname{Poisson}(\lambda)$ dağılımının $e^{\lambda(s-1)}$ pgf'leri; $y = s$ köşegeni kesikli çizgiyle gösterilmiştir. Her eğri $p_0 = e^{-\lambda}$ noktasından başlar ve $(1, 1)$ noktasında biter. $\lambda = 2$ eğrisi köşegeni ayrıca $s \approx 0.203$ noktasında keser. (b) $\operatorname{Poisson}(2)$ pgf'sinin $s = 1$ noktasındaki teğetinin eğimi, yani beklenen değer, 2'dir.
:::

Önce, negatif olmayan katsayılı bir kuvvet serisi için $s = 1$ uç noktası yakınında bir lemmaya ihtiyacımız var. Bu, @thm:abel teoreminin sonsuz toplama da izin veren bir biçimidir.

::: lemma lem:gf-limit-at-one (1'deki limitler)
$a_k \ge 0$ olsun ve $f(s) = \sum_{k \ge 0} a_k s^k$ serisi $0 \le s < 1$ için yakınsasın. O zaman $s$ artarak 1'e yakınsarken $f(s) \to \sum_{k \ge 0} a_k$ olur; burada toplam $+\infty$ olabilir.
:::

::: proof
Her $a_k s^k$ terimi $s$ ile artar, bu yüzden $f$, $[0, 1)$ üzerinde artandır ve 1'deki limiti $L$, $[0, \infty]$ içinde vardır. Her terim en fazla $a_k$'dır, yani $f(s) \le \sum a_k$ ve $L \le \sum a_k$. $N$'yi sabitleyin. O zaman $f(s) \ge \sum_{k \le N} a_k s^k$ olur ve bu sonlu toplam, $s \to 1$ iken $\sum_{k \le N} a_k$'ya yakınsar. Böylece her $N$ için $L \ge \sum_{k \le N} a_k$ ve dolayısıyla $L \ge \sum a_k$ olur.
:::

::: lean lem:gf-limit-at-one
:::

::: proposition prop:gf-pgf-properties (Bir pgf'nin özellikleri)
$X$, değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alsın; $p_k = \mathbb{P}(X = k)$ ve pgf'si $G$ olsun.

1. $G(0) = p_0$ ve $G(1) = 1$. $[0, 1]$ üzerinde $G$ artan, dışbükey ve süreklidir ve değerleri $[p_0, 1]$ içindedir.
2. $G$'nin $(-1, 1)$ üzerinde her mertebeden türevi vardır ve her $k$ için $p_k = G^{(k)}(0) / k!$ olur.
3. $Y$ de böyle bir değişkense ve $G_X(s) = G_Y(s)$ eşitliği, $\varepsilon > 0$ olmak üzere $[0, \varepsilon)$ aralığındaki her $s$ için doğruysa, $X$ ve $Y$ aynı dağılıma sahiptir.
:::

::: proof
Madde 2. Serinin yarıçapı en az 1'dir. Bu yüzden @thm:power-series-differentiable teoremi art arda uygulandığında $(-1, 1)$ üzerinde her mertebeden türev elde edilir ve $G^{(k)}(s) = \sum_{j \ge k} j (j-1) \cdots (j - k + 1) \, p_j s^{j-k}$ olur. $s = 0$ için yalnızca $j = k$ terimi kalır, yani $G^{(k)}(0) = k! \, p_k$.

Madde 1. 0 ve 1'deki değerler tanımdan çıkar. $[0, 1)$ üzerinde $G'$ ve $G''$ negatif olmayan terimlerin toplamıdır, bu yüzden $G$ orada artan ve dışbükeydir. $[0, 1]$ üzerinde $0 \le s^k \le 1$ olduğundan $p_0 \le G(s) \le 1$ olur. 1'deki süreklilik, @lem:gf-limit-at-one lemmasının $a_k = p_k$ durumudur. Sonra $G$, $[0, 1]$ aralığının tamamında artan ve dışbükeydir, çünkü her iki özellik de uç noktadaki limite geçer.

Madde 3. $G_X$ ve $G_Y$ fonksiyonları $(0, \varepsilon)$ açık aralığında eşittir, bu yüzden her mertebeden türevleri orada eşittir. Bir kuvvet serisinin türevleri yarıçap içinde süreklidir. $s \to 0$ iken sağdan limit alın: her $k$ için $G_X^{(k)}(0) = G_Y^{(k)}(0)$ olur. Madde 2 gereğince her $k$ için $\mathbb{P}(X = k) = \mathbb{P}(Y = k)$ olur.
:::

::: lean prop:gf-pgf-properties
:::

Zar örneğinde $G'(1)$ beklenen değerdi. Aynısı her pgf için geçerlidir; yarıçap 1 olduğunda değerin yerine bir limit kullanılır.

::: proposition prop:gf-pgf-moments (Pgf'den momentler)
$X$, değerlerini $\{0, 1, 2, \ldots\}$ kümesinden alsın ve pgf'si $G$ olsun. $s$ artarak 1'e yakınsarken şu limitler geçerlidir:
$$ G'(s) \to \mathbb{E}[X] \qquad \text{ve} \qquad G''(s) \to \mathbb{E}[X (X - 1)] , $$
Burada limitler $+\infty$ olabilir. Bu limitlere $G'(1)$ ve $G''(1)$ deyin. $\mathbb{E}[X^2] < \infty$ ise şu eşitlik geçerlidir:
$$ \operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2 . $$
:::

::: proof
$0 \le s < 1$ için $G'(s) = \sum_{k \ge 1} k p_k s^{k-1}$ olur; bu, negatif olmayan katsayılı bir seridir. @lem:gf-limit-at-one gereğince limiti $\sum_k k p_k = \mathbb{E}[X]$'tir. Aynı biçimde $G''(s) = \sum_{k \ge 2} k (k-1) p_k s^{k-2}$, $\sum_k k(k-1) p_k = \mathbb{E}[X(X-1)]$'e yakınsar (@thm:lotus). $\mathbb{E}[X^2] < \infty$ ise doğrusallıkla $\mathbb{E}[X^2] = \mathbb{E}[X(X-1)] + \mathbb{E}[X]$ olur ve @prop:variance-formula, $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$ verir.
:::

::: lean prop:gf-pgf-moments
:::

$R > 1$ ise $G$, 1'de türevlenebilirdir ve limitler $G'(1)$ ve $G''(1)$ değerleridir. Aynı biçimde 1'deki $k$'inci türev, $\mathbb{E}[X (X-1) \cdots (X - k + 1)]$ faktöriyel momentini verir.

::: example ex:gf-poisson-geometric-moments (Örnek: pgf'lerden iki beklenen değer ve varyans)
$X \sim \operatorname{Poisson}(\lambda)$ için $G(s) = e^{\lambda(s-1)}$ olur, yani $G' = \lambda G$ ve $G'' = \lambda^2 G$. $s = 1$ için bunlar $\mathbb{E}[X] = \lambda$ ve $\mathbb{E}[X(X-1)] = \lambda^2$ verir. Böylece $\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$ olur; bu, @thm:poisson-mean-variance ile aynıdır.

$X \sim \operatorname{Geom}(p)$ için $G(s) = ps / (1 - qs)$ olur. Türevde bölüm kuralı şunu verir:
$$ G'(s) = \frac{p}{(1 - qs)^2} , \qquad G''(s) = \frac{2pq}{(1 - qs)^3} . $$
$s = 1$ için $1 - q = p$ olduğundan $\mathbb{E}[X] = 1/p$ ve $\mathbb{E}[X(X-1)] = 2q/p^2$ bulunur. O zaman $\operatorname{Var}(X) = \frac{2q}{p^2} + \frac{1}{p} - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$ olur. Bölüm 5'te bunun için $k^2$ içeren bir toplam gerekmişti (@prop:dl-geometric-mean-variance). Burada iki türev yeter.
:::

::: pitfall pit:gf-infinite-mean (Beklenen değer sonsuzken pgf 1'de sonlu olabilir)
Her pgf için $G(1) = 1$ olur ama $G'(1)$, $+\infty$ olabilir. $k \ge 1$ için $p_k = \frac{1}{k(k+1)}$ olsun. $\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$ olduğundan bu sayıların toplamı 1'dir. Ama $\mathbb{E}[X] = \sum_k \frac{1}{k+1} = \infty$ olur ve $s \to 1$ iken $G'(s) \to \infty$ olur. Bu yüzden yalnızca $s < 1$ için geçerli bir formülden $G'(1)$'i, limiti kontrol etmeden hesaplamayın.
:::

::: check chk:gf-pgf
1. $X$ değişkeninin pgf'si $G(s) = (1 + s)^3 / 8$'dir. Dağılımını adlandırın ve $\mathbb{P}(X = 2)$ ile $\mathbb{E}[X]$ değerlerini bulun.
2. $\{0, 1, \ldots, n\}$ kümesinde düzgün dağılan bir değişkenin pgf'sini, $s \ne 1$ için bir bölüm olarak bulun.
3. Bu fonksiyonlardan hangileri pgf'dir: (a) $s^2$; (b) $\frac12 (2 + s - s^2)$; (c) $s \, e^{s - 1}$? Her pgf için dağılımı tanımlayın.
:::
