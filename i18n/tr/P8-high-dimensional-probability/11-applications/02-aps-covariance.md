---
title: Alt Gauss vektörünün kovaryansı
source: content/P8-high-dimensional-probability/11-applications/02-aps-covariance.md
source_hash: "f97af941"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$'in her izdüşümünün kuyruğunu o izdüşümün kendi büyüklüğüyle karşılaştırırız. Bir $K \ge 1$ sayısı için şunun sağlandığını varsayalım:
$$ \big\lVert \langle X, x \rangle \big\rVert_{\psi_2} \le K \, \big( \mathbb{E} \langle X, x \rangle^2 \big)^{1/2} \qquad \text{şu vektörlerin hepsi için: } x \in \mathbb{R}^n . $$ {#eq:aps-relative}
$X$ yerine, bir $B$ matrisiyle $BX$ koyarsak bu değişmez. Ortalaması $0$ olan bir Gauss vektörü için, her $\Sigma$ için $K = \sqrt{8/3}$ olur. $X$ izotrop ise @eq:aps-relative şunu söyler: $\lVert X \rVert_{\psi_2} \le K$. @prop:sgv-norm gereğince $X \ne 0$ için hiçbir $K < 1$ sayısı mümkün değildir.

::: theorem thm:aps-covariance (Alt Gauss vektörünün kovaryansı) {lean="none: not in Mathlib"}
$X$, @eq:aps-relative koşulunu sağlasın ve $\Sigma_N$, @eq:aps-sample ile verilen matris olsun. Her $t \ge 0$ için, en az $1 - 2e^{-t^2}$ olasılıkla şu sağlanır:
$$ \lVert \Sigma_N - \Sigma \rVert \le 8 K^2 \max\big( \sqrt a, a \big) \, \lVert \Sigma \rVert , \qquad a = \frac{n \log 9 + t^2}{N} . $$ {#eq:aps-covariance-tail}
Öyle bir $C$ sabiti vardır ki şu sağlanır:
$$ \mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^2 \Big( \sqrt{\frac nN} + \frac nN \Big) \lVert \Sigma \rVert . $$ {#eq:aps-covariance}
:::

::: proof
$\Sigma = 0$ ise hemen hemen kesin olarak $X = 0$ olur ve ispatlanacak bir şey yoktur. $\Sigma \ne 0$ olsun ve $E$, $\Sigma$'nın $k \le n$ boyutlu görüntüsü olsun.

*Adım 1: izotrop bir vektör.* $E^\perp$ uzayının bir tabanındaki $x$ için $\mathbb{E} \langle X, x \rangle^2 = \langle \Sigma x, x \rangle = 0$ olur. O hâlde hemen hemen kesin olarak $X \in E$ olur. $E$ üzerinde $\Sigma$ matrisinin yalnızca pozitif özdeğerleri vardır (@thm:spectral-real). $E$ içinde $Z = \Sigma^{-1/2} X$ ve $Z_i = \Sigma^{-1/2} X_i$ olsun, ayrıca $S_N = \frac1N \sum_i Z_i Z_i^{\mathsf T}$ olsun. O zaman $\mathbb{E} \langle Z, x \rangle^2 = 1$ ve $\lVert \langle Z, x \rangle \rVert_{\psi_2} \le K$ eşitlik ve eşitsizliği $x \in E$ birim vektörleri için sağlanır. $E$ üzerinde $\Sigma_N - \Sigma = \Sigma^{1/2} (S_N - I) \Sigma^{1/2}$ olduğundan şunu elde ederiz:
$$ \lVert \Sigma_N - \Sigma \rVert \le \lVert \Sigma \rVert \, \lVert S_N - I \rVert . $$ {#eq:aps-reduction}

*Adım 2: bir yön.* Bir $x \in E$ birim vektörünü sabit tutalım. $\langle Z_i, x \rangle^2$ değişkenlerinin $\psi_1$ normları en çok $K^2$ (@lem:sgv-product), ortalamaları ise $1$'dir. Merkezlenmiş değişkenlerin $\psi_1$ normları en çok $2K^2$ olur (@sec:sgv-psi1). @eq:sgv-bernstein-weights gereğince, $\frac1N$ ağırlıklarıyla şunu buluruz:
$$ \mathbb{P}\big( \lvert \langle (S_N - I) x, x \rangle \rvert \ge u \big) \le 2 \exp\Big( - N \min\Big( \frac{u^2}{16 K^4} , \frac{u}{4 K^2} \Big) \Big) . $$
$u = 4K^2 \max(\sqrt a, a)$ için minimumdaki her iki sayı da en az $a$'dır, bu yüzden sınır en çok $2e^{-Na}$ olur.

*Adım 3: bütün yönler.* $\mathcal{N}$, $E$'nin birim küresinin en çok $9^k \le 9^n$ noktalı bir $\frac14$-ağı olsun (@prop:rmn-volume). @eq:rmn-net-symmetric gereğince $\lVert S_N - I \rVert \le 2 \max_{x \in \mathcal{N}} \lvert \langle (S_N - I) x, x \rangle \rvert$ olur. Birleşim sınırı şunu verir:
$$ \mathbb{P}\big( \lVert S_N - I \rVert \ge 2u \big) \le 9^n \cdot 2 e^{-Na} = 2 e^{-t^2} , $$
ve @eq:aps-reduction ile birlikte bu, @eq:aps-covariance-tail eşitsizliğidir.

*Adım 4: ortalama.* $\max(\sqrt a, a) \le \sqrt a + a$ olduğundan, $Y = \lVert S_N - I \rVert / (8K^2)$ değişkeni $\mathbb{P}(Y > f(t)) \le 2e^{-t^2}$ eşitsizliğini şu fonksiyonla sağlar:
$$ f(t) = \sqrt{\frac{n \log 9}{N}} + \frac{t}{\sqrt N} + \frac{n \log 9 + t^2}{N} . $$
O hâlde $\mathbb{E} Y \le f(0) + \int_0^\infty 2e^{-t^2} f'(t) \, dt = f(0) + \sqrt{\frac{\pi}{N}} + \frac2N$ olur. Sağ taraf en çok $3.26 \sqrt{n/N} + 4.2 \, n/N$ olur ve $C = 34$ yeterlidir.
:::

Sabit bir $\eta \le 1$ doğruluğu için $K^4 n / \eta^2$ mertebesinde bir örneklem yeterlidir. Bir Gauss vektörü için $n$ ve $\eta$ bakımından bu mertebe gereklidir.

::: proposition prop:aps-covariance-lower (Mertebe doğrudur) {lean="none: not in Mathlib"}
$X$, $\mathbb{R}^n$ içinde standart bir Gauss vektörü olsun. Öyle bir evrensel $c > 0$ sabiti vardır ki bütün $n \ge 1$ ve $N \ge 1$ için şu sağlanır:
$$ \mathbb{E} \lVert \Sigma_N - I \rVert \ge c \, \Big( \sqrt{\frac nN} + \frac nN \Big) . $$ {#eq:aps-covariance-lower}
:::

İspat @exr:aps-lower alıştırmasındadır. Başka $\Sigma$ matrisleri için $n$ sayısı fazlasıyla büyük olabilir, bkz. @sec:aps-components.

::: example ex:aps-gaussian ($\mathbb{R}^{100}$ içinde bir Gauss vektörü)
$n = 100$ olsun. $N = 1000$ için @eq:aps-covariance sınırı, $C = 34$ ile, $37.7$'dir ve bu hiçbir şey söylemez. Gauss vektörleri için @thm:gcp-gaussian-matrix çok daha keskindir. Satırları $X_i$ olan matrisin bütün tekil değerleri $\sqrt N - \sqrt n - \tau$ ile $\sqrt N + \sqrt n + \tau$ arasındadır ve bu, en az $1 - 2e^{-\tau^2/2}$ olasılıkla sağlanır. O hâlde $\delta = \sqrt{n/N} + \tau/\sqrt N \le 1$ ile
$$ \lVert \Sigma_N - I \rVert \le 2\delta + \delta^2 $$ {#eq:aps-gaussian}
eşitsizliği bu olasılıkla sağlanır. $\tau = 0$ için sağ taraf $0.73$ ($N = 1000$ için) ve $0.21$ ($N = 10\,000$ için) olurdu. Her büyüklükten birer örneklem $0.68$ ve $0.20$ hatalarını verdi.
:::

@fig:aps-covariance içinde üç boyut için ortalama hata, $0.65$ ile $1$ arasında bir sayı çarpı $2\sqrt{n/N} + n/N$ kadardır. İki logaritmik ölçekte çizgilerin eğimi büyük $N$ için yaklaşık $-\frac12$'dir: bir basamak daha için yüz kat daha çok örnek gerekir.

::: figure fig:aps-covariance {fig=p8-aps-covariance width=0.75}
Standart Gauss vektörleri için $\lVert \Sigma_N - I \rVert$ hatası; boyutlar aşağıdan yukarıya $n = 10$, $40$ ve $160$, yatay eksen $N$. Her iki ölçek de logaritmiktir. Noktalar $10$ örneklemin ortalamalarıdır. Çizgiler $2\sqrt{n/N} + n/N$ değerleridir.
:::

::: check chk:aps-covariance
1. Teoremdeki hangi sayı bir $\frac14$-ağı seçimine bağlıdır?
2. $X$, $\{-1, 1\}^n$ üzerinde düzgün dağılmış olsun. Hangi $K$'yi kullanabilirsiniz?
3. Yalnızca $\lVert X \rVert_{\psi_2} \le K$ olduğunu bildiğimizi, @eq:aps-relative koşulunu ise bilmediğimizi varsayalım. Adım 2-4, $\mathbb{E} \lVert \Sigma_N - \Sigma \rVert$ için hangi sınırı verir?
:::
