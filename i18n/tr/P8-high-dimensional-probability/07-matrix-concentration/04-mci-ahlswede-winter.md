---
title: Her seferinde bir toplanan
source: content/P8-high-dimensional-probability/07-matrix-concentration/04-mci-ahlswede-winter.md
source_hash: "c7bf66c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Golden-Thompson eşitsizliği, bir toplamın üstel momenti için ilk sınırı verir. Bir olguya daha ihtiyacımız var. Pozitif yarı tanımlı $P$ ve $Q$ için
$$ 0 \le \operatorname{tr}(PQ) \le \lVert Q \rVert \operatorname{tr} P , $$ {#eq:mci-trace-norm}
eşitsizlikleri, $0 \preceq Q \preceq \lVert Q \rVert I$ olduğundan, @lem:mci-order-rules, madde 4 gereğince geçerlidir.

::: theorem thm:mci-ahlswede-winter (Ahlswede ve Winter) {lean="none: rests on the Golden-Thompson inequality"}
$X_1, \ldots, X_N$ bağımsız rastgele simetrik $n \times n$ matrisler olsun ve her $e^{X_i}$ matrisinin elemanları integrallenebilir olsun. O zaman şu geçerlidir:
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_{i=1}^N X_i \Big) \le n \prod_{i=1}^N \lVert \mathbb{E} e^{X_i} \rVert . $$ {#eq:mci-ahlswede-winter}
:::

::: proof
$S_k = X_1 + \cdots + X_k$ ve $S_0 = 0$ olsun. @thm:mci-golden-thompson gereğince $\operatorname{tr} e^{S_k} \le \operatorname{tr}(e^{S_{k-1}} e^{X_k})$ olur ve sağ taraf en az $0$'dır. $S_{k-1}$ ve $X_k$ matrisleri bağımsızdır. Bu yüzden Tonelli teoremi (@thm:fub-tonelli) gereğince, $S_{k-1}$'in değerini sabit tutup önce $X_k$ üzerinden beklenen değer alabiliriz. İz, $e^{X_k}$'ye göre doğrusaldır ve @eq:mci-trace-norm şunu verir:
$$ \mathbb{E} \operatorname{tr} e^{S_k} \le \mathbb{E} \operatorname{tr}\big( e^{S_{k-1}} \, \mathbb{E} e^{X_k} \big) \le \lVert \mathbb{E} e^{X_k} \rVert \, \mathbb{E} \operatorname{tr} e^{S_{k-1}} . $$
Bunu $k = N, \ldots, 1$ için kullanın. Sonunda $\operatorname{tr} e^{S_0} = \operatorname{tr} I = n$ olur.
:::

Rastgele işaretli $X_i = \lambda \varepsilon_i A_i$ matrisleri için $\mathbb{E} e^{X_i} = \cosh(\lambda A_i)$ beklenen değerinin normu en çok $e^{\lambda^2 \lVert A_i \rVert^2/2}$ olur, çünkü her $x$ sayısı için $\cosh x \le e^{x^2/2}$ geçerlidir. $A_i$'lerin hepsi birden $0$ değilse, $\lambda = t / \sum_i \lVert A_i \rVert^2$ ile @prop:mci-laplace şunu verir:
$$ \mathbb{P}\Big( \Big\lVert \sum_i \varepsilon_i A_i \Big\rVert \ge t \Big) \le 2n \exp\Big( - \frac{t^2}{2 \sum_i \lVert A_i \rVert^2} \Big) \qquad (t > 0) . $$ {#eq:mci-aw-signs}

Bu, $\lVert A_i \rVert$ sayılarıyla ve bir $n$ çarpanıyla yazılmış Hoeffding eşitsizliğidir. Ama $\sum_i \lVert A_i \rVert^2$ parametresi sık sık fazla büyüktür.

::: example ex:mci-aw-loss (Bir $n$ çarpanı kadar kayıp)
$N = n$ ve $A_i = e_i e_i^{\mathsf T}$ olsun. O zaman $\sum_i \lVert A_i \rVert^2 = n$ olur ve @eq:mci-aw-signs yalnızca en az $\sqrt{n \log n}$ mertebesindeki $t$ için bir şey söyler. Gerçekte ise $\lVert \sum_i \varepsilon_i A_i \rVert = 1$ olur. $\sum_i A_i^2 = I$ matrisinin normu $1$'dir.
:::

İspatın $k$ numaralı adımında $\mathbb{E} e^{X_k}$'nin normu, $X_k$ için en kötü yönü alır. Örnekte her toplananın kendi yönü vardır ve ispat, en kötü durumları sanki birlikte ortaya çıkıyorlarmış gibi toplar. $\prod_i \lVert \mathbb{E} e^{X_i} \rVert$ sayısı $\exp\big( \sum_i \lambda_{\max}(\log \mathbb{E} e^{X_i}) \big)$ sayısına eşittir. En büyük özdeğerlerin toplamı yerine toplamın en büyük özdeğerini istiyoruz:
$$ \mathbb{E} \operatorname{tr} \exp\Big( \sum_i X_i \Big) \le \operatorname{tr} \exp\Big( \sum_i \log \mathbb{E} e^{X_i} \Big) . $$ {#eq:mci-wish}
$N = 1$ için bu bir eşitliktir. $N = 2$ için Golden-Thompson eşitsizliği, sınır olarak $\operatorname{tr}\big( \mathbb{E} e^{X_1} \, \mathbb{E} e^{X_2} \big)$ sayısını verir. Aynı eşitsizlik gereğince bu sayı en çok değil, en az @eq:mci-wish eşitsizliğinin sağ tarafı kadardır. Bu yüzden @eq:mci-wish yeni bir fikir gerektirir.

::: check chk:mci-ahlswede-winter
1. $N = 1$ ve $X_1 = 0$ için @eq:mci-ahlswede-winter eşitsizliğinin her iki tarafını hesaplayın.
2. $X_1, \ldots, X_N$ bağımsız ve köşegen olsun. Matrisler için hiçbir eşitsizlik kullanmadan $\mathbb{E} \operatorname{tr} \exp(\sum_i X_i)$ için hangi sınırı elde edersiniz?
3. @eq:mci-ahlswede-winter eşitsizliğinin sağ tarafı için $e^{X_i}$'nin elemanları neden integrallenebilir olmalıdır?
:::
