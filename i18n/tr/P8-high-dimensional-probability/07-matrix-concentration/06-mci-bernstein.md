---
title: Eşitsizlikler
source: content/P8-high-dimensional-probability/07-matrix-concentration/06-mci-bernstein.md
source_hash: "a1a45809"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:mci-master-tail içinde sınırlanacak yalnızca $\log \mathbb{E} e^{\lambda X_i}$ matrisleri kaldı. Sayılar için klasik eşitsizliklerin her biri $e^{\lambda x}$ fonksiyonunu daha basit bir fonksiyonla sınırlar ve @lem:mci-order-rules içindeki madde 3 bu sınırı matrislere taşır.

::: theorem thm:mci-bernstein (Matris Bernstein eşitsizliği) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$, $\mathbb{E} X_i = 0$ ve hemen hemen kesin olarak $\lVert X_i \rVert \le M$ koşullarını sağlayan bağımsız rastgele simetrik $n \times n$ matrisler olsun. $S = \sum_i X_i$ ve $\sigma^2 = \lVert \sum_i \mathbb{E} X_i^2 \rVert > 0$ olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le n \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) , $$ {#eq:mci-bernstein-one}
ve
$$ \mathbb{P}\big( \lVert S \rVert \ge t \big) \le 2n \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) . $$ {#eq:mci-bernstein}
:::

Bu eşitsizliğe **matris Bernstein eşitsizliği** (matrix Bernstein inequality) denir. $\sigma = 0$ ise her $i$ için $\mathbb{E} \operatorname{tr} X_i^2 = 0$ olur ve hemen hemen kesin olarak $S = 0$ olur. $n = 1$ için @eq:mci-bernstein-one sınırı @thm:sgv-bernstein-bounded ile aynıdır.

::: proof
$0 < \lambda < 3/M$ ve $g = \frac{\lambda^2/2}{1 - \lambda M/3}$ olsun. $k \ge 2$ için $k! \ge 2 \cdot 3^{k-2}$ olduğundan, $\lvert x \rvert \le M$ koşulunu sağlayan bir $x$ sayısı şunu sağlar:
$$ e^{\lambda x} \le 1 + \lambda x + \frac{\lambda^2 x^2}{2} \sum_{k \ge 2} \Big( \frac{\lambda M}{3} \Big)^{k-2} = 1 + \lambda x + g x^2 . $$
Demek ki $e^{\lambda X_i} \preceq I + \lambda X_i + g X_i^2$. Sıralama kuadratik formlarla tanımlanır, bu yüzden beklenen değer alınınca korunur. $1 + x \le e^x$ ile şunu buluruz:
$$ \mathbb{E} e^{\lambda X_i} \preceq I + g \, \mathbb{E} X_i^2 \preceq e^{g \mathbb{E} X_i^2} , \qquad \log \mathbb{E} e^{\lambda X_i} \preceq g \, \mathbb{E} X_i^2 , $$
burada son adım @thm:mci-log-monotone gereğincedir. $V = \sum_i \mathbb{E} X_i^2$ olsun. $i$ üzerinden toplarız ve @prop:mci-trace-monotone sonucunu @thm:mci-master içinde kullanırız:
$$ \mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} e^{gV} \le n e^{g \sigma^2} . $$ {#eq:mci-bernstein-moment}
$t > 0$ için $\lambda = t/(\sigma^2 + Mt/3)$ alalım. O zaman $1 - \lambda M/3 = \sigma^2/(\sigma^2 + Mt/3)$ ve $g \sigma^2 = \lambda t/2$ olur. Böylece @prop:mci-laplace, $n e^{-\lambda t/2}$ sınırını verir ve bu @eq:mci-bernstein-one sınırıdır. $-X_i$ matrisleri aynı varsayımları sağlar ve birleşim sınırı (@thm:union-bound) @eq:mci-bernstein eşitsizliğini verir. $t = 0$ için her iki sınır da en az $1$ olur.
:::

Artık $\sigma^2$ toplamın normudur, normların toplamı değildir. @ex:mci-aw-loss içinde değeri $1$'dir, $n$ değildir.

::: corollary cor:mci-expectation (Normun beklenen değeri) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$, @thm:mci-bernstein içindeki gibi olsun; burada $\sigma = 0$ olmasına izin verilir. O zaman
$$ \mathbb{E} \lVert S \rVert \le \sigma \sqrt{2 \log(2n)} + \frac M3 \log(2n) . $$ {#eq:mci-expectation}
$\mathbb{E} \lambda_{\max}(S)$ için aynı sınır, $n$ sayısı $2n$'nin yerine konarak geçerlidir.
:::

::: corollary cor:mci-rectangular (Dikdörtgen matrisler) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$, $\mathbb{E} X_i = 0$ ve hemen hemen kesin olarak $\lVert X_i \rVert \le M$ koşullarını sağlayan bağımsız rastgele $m \times n$ matrisler olsun. $\sigma^2$, $\lVert \sum_i \mathbb{E} X_i X_i^{\mathsf T} \rVert$ ile $\lVert \sum_i \mathbb{E} X_i^{\mathsf T} X_i \rVert$ sayılarının büyük olanı olsun. O zaman $\sigma > 0$ için @eq:mci-bernstein ve ayrıca @eq:mci-expectation, $S = \sum_i X_i$ için, $m + n$ sayısı $2n$'nin yerine konarak geçerlidir.
:::

İspatlar @exr:mci-expectation ve @exr:mci-rectangular alıştırmalarındadır. İkincisi $X$ ile $X^{\mathsf T}$ matrislerini, iki köşegen bloğu sıfır olan $m + n$ mertebeli simetrik bir matrise yerleştirir. @fig:mci-bernstein iki sınırı bir simülasyonla karşılaştırıyor.

::: figure fig:mci-bernstein {fig=p8-mci-bernstein width=0.85}
Rastgele işaretler ve rastgele $j \ne k$ ikilileri için $1000$ tane $\pm(e_j e_k^{\mathsf T} + e_k e_j^{\mathsf T})$ matrisinin toplamı; burada $n = 50$. Düz çizgi, $2000$ çekiliş içinde $\lVert S \rVert \ge t$ olanların oranıdır. Kesikli çizgi, $1$'de kesilmiş @eq:mci-bernstein sınırıdır. Noktalı çizgi @eq:mci-expectation sınırının bulunduğu yerdedir.
:::

Rastgele işaretler için $M$ içeren bir terim gerekmez.

::: theorem thm:mci-khinchin (Matris Khinchin eşitsizliği) {lean="none: rests on Lieb's concavity theorem"}
$A_1, \ldots, A_N$ simetrik $n \times n$ matrisler ve $\sigma^2 = \lVert \sum_i A_i^2 \rVert > 0$ olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\Big( \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \ge t \Big) \le 2n \, e^{-t^2/(2\sigma^2)} , \qquad \mathbb{E} \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \le \sigma \sqrt{2 \log(2n)} . $$ {#eq:mci-khinchin}
İşaretlerin yerine bağımsız $N(0, 1)$ değişkenleri konduğunda da aynısı doğrudur.
:::

Bu eşitsizliğe operatör normu için **matris Khinchin eşitsizliği** (matrix Khinchin inequality) denir. İspatı @exr:mci-khinchin alıştırmasındadır. Pozitif yarı tanımlı toplananlar için üçüncü bir fonksiyon, spektrumun her iki ucu için bir sınır verir.

::: theorem thm:mci-chernoff (Matris Chernoff eşitsizliği) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$, hemen hemen kesin olarak $\lVert X_i \rVert \le M$ koşulunu sağlayan bağımsız rastgele pozitif yarı tanımlı $n \times n$ matrisler olsun; burada $M > 0$. $S = \sum_i X_i$ olsun ve $\mu_+$ ile $\mu_-$, sırasıyla $\mathbb{E} S$ matrisinin en büyük ve en küçük özdeğeri olsun. O zaman
$$ \begin{aligned} \mathbb{P}\big( \lambda_{\max}(S) \ge (1 + \delta) \mu_+ \big) &\le n \Big( \frac{e^{\delta}}{(1 + \delta)^{1 + \delta}} \Big)^{\mu_+/M} & &(\delta > 0) , \\ \mathbb{P}\big( \lambda_{\min}(S) \le (1 - \delta) \mu_- \big) &\le n \Big( \frac{e^{-\delta}}{(1 - \delta)^{1 - \delta}} \Big)^{\mu_-/M} & &(0 < \delta < 1) . \end{aligned} $$ {#eq:mci-chernoff}
:::

Bu eşitsizliğe **matris Chernoff eşitsizliği** (matrix Chernoff inequality) denir.

::: proof
$\lambda \ne 0$ ve $\varphi = (e^{\lambda M} - 1)/M$ olsun. Dışbükey $e^{\lambda x}$ fonksiyonu $[0, M]$ üzerinde kirişinin altındadır, bu yüzden orada $e^{\lambda x} \le 1 + \varphi x$ olur. Son ispattaki gibi $\log \mathbb{E} e^{\lambda X_i} \preceq \varphi \, \mathbb{E} X_i$ ve $\mathbb{E} \operatorname{tr} e^{\lambda S} \le \operatorname{tr} e^{\varphi \mathbb{E} S}$ elde ederiz.

$\lambda = \frac1M \log(1 + \delta)$ için $\varphi = \delta/M > 0$ olur ve iz en çok $n e^{\varphi \mu_+}$ olur. @prop:mci-laplace gereğince birinci olasılık en çok $n \exp\big( - \lambda (1 + \delta) \mu_+ + \delta \mu_+/M \big)$ olur. $\lambda = \frac1M \log(1 - \delta)$ için $\varphi = -\delta/M < 0$ olur ve iz en çok $n e^{\varphi \mu_-}$ olur. @prop:mci-laplace sonucunu $-S$ için, $-\lambda > 0$ parametresi ve $-(1 - \delta) \mu_-$ düzeyi ile kullanın.
:::

::: example ex:mci-coupons (Kupon toplama)
$J_1, \ldots, J_N$ bağımsız ve $\{1, \ldots, n\}$ üzerinde düzgün dağılımlı, $X_i = e_{J_i} e_{J_i}^{\mathsf T}$ olsun. O zaman $S$ köşegendir ve $j$ numaralı köşegen elemanı, $j$ kuponunun çekiliş sayısını verir. Burada $M = 1$ ve $\mathbb{E} S = \frac Nn I$ olur. $\lambda_{\min}(S) > 0$ olduğunda koleksiyon tamamdır. @eq:mci-chernoff içinde $\delta \to 1$ iken taban $e^{-1}$'e yakınsar, dolayısıyla
$$ \mathbb{P}\big( \lambda_{\min}(S) = 0 \big) \le n e^{-N/n} . $$
$N \ge n (\log n + 3)$ için bu en çok $e^{-3} \approx 0.050$ olur. $\eta > 0$ sayısını sabit tutalım. $N \le (1 - \eta) n \log n$ çekilişle koleksiyon, $1$'e yakınsayan bir olasılıkla eksiktir (@exr:mci-coupons).
:::

::: check chk:mci-bernstein
1. Bütün $X_i$ matrislerinin dağılımı aynı olsun. $\sigma^2$ nedir ve $S/N$ için @eq:mci-expectation sınırı nedir?
2. @eq:mci-bernstein sınırı $t \le \sigma \sqrt{2 \log(2n)}$ için neden işe yaramaz?
3. Bütün $X_i$ matrisleri $0$ ise @eq:mci-chernoff içindeki ilk satır ne söyler?
:::
