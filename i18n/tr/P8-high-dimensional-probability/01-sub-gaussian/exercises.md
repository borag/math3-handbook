---
title: Alıştırmalar
source: content/P8-high-dimensional-probability/01-sub-gaussian/exercises.md
source_hash: "c0bcb30e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:sgv-constant {level=1}
1 olasılıkla $X = a$ olsun. $\lVert X \rVert_{\psi_2}$ ve $\lVert X \rVert_{\psi_1}$ değerlerini bulun. $\lVert X - \mathbb{E}[X] \rVert_{\psi_2}$ nedir?
:::

::: exercise exr:sgv-sixes {level=1}
Hilesiz bir zarı 600 kez atın. En az 140 altı gelmesi olasılığını Chebyshev, Hoeffding ve Bernstein eşitsizlikleriyle sınırlayın. Kesin değer $1.7 \cdot 10^{-5}$'tir. Her sınır zarın hangi özelliğini kullanır?
:::

::: exercise exr:sgv-which {level=1}
$X$ standart bir Gauss değişkeni olsun. $X$, $X^2$ ve $e^X$ değişkenlerinden hangileri alt Gauss, hangileri alt üsteldir?
:::

::: exercise exr:sgv-best-lambda {level=1}
@thm:sgv-bernstein ispatında, her $t \ge 0$ için $V\lambda^2 - \lambda t$ ifadesinin $0 \le \lambda \le \frac{1}{M}$ üzerindeki minimumunu bulun. Teoremdeki daha basit $-\frac{t}{2M}$ üssü yüzünden büyük $t$ için ne kadar kayıp olur?
:::

::: exercise exr:sgv-tails-moments {level=2}
@thm:sgv-equivalence içindeki “(1), (2)'yi verir” iddiasını ispatlayın: bütün $t \ge 0$ için $\mathbb{P}(|X| \ge t) \le 2e^{-t^2/K^2}$ ise, $p \ge 2$ için $\lVert X \rVert_{L^p} \le K\sqrt{p}$ ve $1 \le p < 2$ için $\lVert X \rVert_{L^p} \le K\sqrt{2p}$ olur.
:::

::: exercise exr:sgv-uniform {level=2}
$X$, $[-1, 1]$ üzerinde düzgün dağılımlı olsun ve $z = \lVert X \rVert_{\psi_2}^{-2}$ olsun. $\sum_{k \ge 1} \frac{z^k}{k!\,(2k + 1)} = 1$ olduğunu gösterin ve $k \le 6$ olan terimleri kullanarak $\lVert X \rVert_{\psi_2}$ değerini iki doğru ondalık basamakla bulun. Bunu $|X| \le 1$ olan bütün değişkenler için geçerli sınırla karşılaştırın.
:::

::: exercise exr:sgv-psi1-proof {level=2}
@prop:sgv-psi1 önermesinin kalan kısımlarını, orada belirtilen sabitlerle ispatlayın: (3), (1)'i verir; (1), (2)'yi verir; (2), (3)'ü verir; (1), (3)'ü verir; (4) ise beklenen değerin 0 olduğunu ve (1)'i verir.
:::

::: exercise exr:sgv-poisson-lower {level=2}
$X$, beklenen değeri $\mu > 0$ olan Poisson dağılımına sahip olsun. $0 \le t \le \mu$ için $\mathbb{P}(X \le \mu - t) \le e^{-t^2/(2\mu)}$ olduğunu gösterin. Üst kuyruk daha ağırdır (@prop:sgv-poisson). Sınırı, $\mu = 100$ için $\mathbb{P}(X \le 60)$ olasılığının $1.1 \cdot 10^{-5}$ kesin değeriyle karşılaştırın.
:::

::: exercise exr:sgv-nonnegative {level=2}
$X_1, \ldots, X_n$ bağımsız ve negatif olmayan değişkenler olsun ve $0 < \mathbb{E}[X_i^2] < \infty$ sağlansın. $m = \sum_i \mathbb{E}[X_i]$ ve $B = \sum_i \mathbb{E}[X_i^2]$ olsun. $t \ge 0$ için $\mathbb{P}(\sum_i X_i \le m - t) \le e^{-t^2/(2B)}$ olduğunu gösterin. Üst kuyruk için neden böyle bir sınır olamaz?
:::

::: exercise exr:sgv-median-of-means {level=2}
$X_1, \ldots, X_{km}$ bağımsız ve aynı dağılımlı, beklenen değeri $\mu$ ve varyansı $\sigma^2$ olan değişkenler olsun; burada yalnızca varyansın sonlu olduğu bilinmektedir. Bunları $m$ değişkenlik $k$ bloğa ayırın, her bloğun ortalamasını alın ve $\hat\mu$, bu $k$ ortalamanın bir ortancası olsun.

1. $\mathbb{P}(|\hat\mu - \mu| > 2\sigma/\sqrt{m}) \le e^{-k/8}$ olduğunu gösterin.
2. $0 < \delta < 1$, $k = \lceil 8\log\frac{1}{\delta} \rceil$ ve $n = km$ olsun. En az $1 - \delta$ olasılıkla $|\hat\mu - \mu| \le 2\sigma\sqrt{k/n}$ olduğunu gösterin. Bunu, Chebyshev eşitsizliğinin $n$ değişkenin sıradan ortalaması için verdiği sınırla karşılaştırın.
:::

::: exercise exr:sgv-gaussian-max {level=3}
@prop:sgv-gaussian-maximum önermesini ispatlayın. $u \ge 0$ için $\mathbb{P}(g \ge u) \ge \frac{1}{\sqrt{2\pi}}e^{-(u + 1)^2/2}$ eşitsizliğini kullanın ve maksimumun negatif olduğu olaya dikkat edin.
:::

::: exercise exr:sgv-khinchin-l1 {level=3}
$\varepsilon_i$'ler bağımsız rastgele işaretler olmak üzere $S = \sum_i a_i\varepsilon_i$ olsun.

1. $\mathbb{E}[S^4] = 3|a|^4 - 2\sum_i a_i^4$ olduğunu gösterin ve buradan $\mathbb{E}|S| \ge |a|/\sqrt{3}$ sonucunu çıkarın.
2. $c(K)$, @thm:sgv-khinchin içinde $p = 1$ için $\mathbb{E}|S| \ge c(K)|a|$ eşitsizliğinin geçerli olduğu en büyük sabit olsun. @eq:sgv-three-points yardımıyla, $K \to \infty$ iken $c(K)$'nin 0'a yakınsadığını gösterin.
:::

::: exercise exr:sgv-boosting {level=3}
Rastgeleleştirilmiş bir program bir soruya evet ya da hayır diye cevap veriyor. Cevabı $\frac{1}{2} + \delta$ olasılıkla doğrudur; burada $0 < \delta < \frac{1}{2}$. Programı, $N$ tek olmak üzere, bağımsız olarak $N$ kez çalıştırın ve cevapların çoğunluğunu alın.

1. Çoğunluğun en çok $e^{-2\delta^2N}$ olasılıkla yanlış olduğunu gösterin. $0 < \eta < 1$ olsun. En çok $\eta$ hata için kaç çalıştırma yeterlidir?
2. Çoğunluğun en çok $\frac{1}{2} + \delta\sqrt{N}$ olasılıkla doğru olduğunu gösterin. Demek ki madde 1'deki $\delta^{-2}$ mertebesi gereklidir.
:::

::: exercise exr:sgv-sparse-degrees {level=3}
@prop:sgv-degrees önermesinin 2. maddesini ispatlayın. Derecesi $k$ olan köşelerin sayısı $Y$'nin varyansını hesaplayın ve $D_1 = D_2 = k$ olayını 1 ve 2 köşeleri arasındaki ayrıta göre ayırın.
:::

::: exercise exr:sgv-kearns-saul {level=3}
$\xi$, $p$ olasılıkla 1 ve $1 - p$ olasılıkla 0 olsun; burada $0 < p < 1$ ve $p \ne \frac{1}{2}$. $c(p) = \frac{1 - 2p}{4}\big/\log\frac{1 - p}{p}$ olmak üzere, bütün $\lambda \in \mathbb{R}$ için $\mathbb{E}[e^{\lambda(\xi - p)}] \le e^{c(p)\lambda^2}$ olduğunu ve daha küçük hiçbir sabitin yetmediğini gösterin. Hoeffding eşitsizliği her $p$ için $c = \frac{1}{8}$ kullanır. Bir binom değişkeninin kuyruğu için üs, $p = 0.01$ iken nasıl iyileşir?
:::

::: exercise exr:sgv-best-constant {level=4 source=latalaoleszkiewicz1994}
$\varepsilon_i$'ler bağımsız rastgele işaretler olmak üzere $S = \sum_{i=1}^n a_i\varepsilon_i$ olsun. $\mathbb{E}|S| \ge \frac{1}{\sqrt{2}}|a|$ olduğunu ve $\frac{1}{\sqrt{2}}$ sabitinin en iyi sabit olduğunu ispatlayın. $x \in \{-1, 1\}^n$ için $f(x) = |\sum_i a_ix_i|$ fonksiyonunu $w_A(x) = \prod_{i \in A}x_i$ çarpımlarının bir bileşimi olarak yazın ve $Lf(x) = \frac{1}{2}\sum_i (f(x) - f(x^{(i)}))$ operatörünü inceleyin; burada $x^{(i)}$, $x$'in $i$ koordinatının işareti değiştirilmiş hâlidir.
:::

::: exercise exr:sgv-ratio {level=2 compute=true}
$\mathbb{P}(S \ge k)$ kesin kuyruğunun Bennett sınırına oranını, dağılımı $\operatorname{Bin}(n, p)$ olan $S$ için hesaplayın. $p = 0.5, 0.1, 0.01$ ve $n = 100, 1000, 10\,000$ alın; $k$ olarak da, $z = 2$ ve $z = 4$ için, beklenen değerin en az $z$ standart sapma üstünde olan en küçük tam sayıyı alın. Oranları $\frac{1}{z\sqrt{2\pi}}$ ile karşılaştırın ve gördüğünüzü açıklayın.
:::

::: exercise exr:sgv-lean-sign {level=2 lean=true}
Rastgele bir işaretin moment üreten fonksiyonunun $\cosh\lambda$ olduğunu ve bunun en çok $e^{\lambda^2/2}$ olduğunu Lean'de ispatlayın. Dağılım, iki nokta kütlesinin toplamıdır. İkinci iddia Mathlib'de `Real.cosh_le_exp_half_sq` adıyla vardır.

```lean
open MeasureTheory

example (l : ℝ) :
    ∫ x, Real.exp (l * x)
        ∂((1 / 2 : ENNReal) • Measure.dirac 1 + (1 / 2 : ENNReal) • Measure.dirac (-1))
      = Real.cosh l ∧ Real.cosh l ≤ Real.exp (l ^ 2 / 2) := by
  sorry
```
:::
