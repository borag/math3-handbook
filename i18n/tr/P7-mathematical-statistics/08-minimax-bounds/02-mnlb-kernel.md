---
title: Çekirdek yoğunluk kestirimleri
source: content/P7-mathematical-statistics/08-minimax-bounds/02-mnlb-kernel.md
source_hash: "3ebace02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bant genişliği, yanlılık ile varyans arasında bir denge kurar. Toplamlarının ne kadar küçük olabileceği yoğunluğun pürüzsüzlüğüne bağlıdır.

## Pürüzsüz fonksiyonların bir sınıfı

::: definition def:mnlb-holder (Hölder sınıfı)
$\beta > 0$ ve $L > 0$ olsun ve $l$, $\beta$'dan kesin küçük olan en büyük tam sayı olsun. Bir $I$ aralığı üzerindeki $\Sigma(\beta, L)$ **Hölder sınıfı** (Hölder class), $l$. mertebeden $g^{(l)}$ türevi var olan ve aşağıdaki koşulu sağlayan bütün $g$ fonksiyonlarının $I$ üzerindeki kümesidir:
$$ \lvert g^{(l)}(x) - g^{(l)}(y) \rvert \le L \lvert x - y \rvert^{\beta - l} , \qquad x, y \in I . $$ {#eq:mnlb-holder}
$\mathcal{P}(\beta, L)$, $\mathbb{R}$ üzerinde $\Sigma(\beta, L)$'de bulunan bütün olasılık yoğunluklarının kümesi olsun.
:::

$\beta = 1$ için $l = 0$'dır ve sınıfta Lipschitz sabiti $L$ olan fonksiyonlar vardır. $\beta = 2$ için $l = 1$'dir ve $g'$ türevinin Lipschitz sabiti $L$'dir. $\lvert g'' \rvert \le L$ olan her fonksiyon ona aittir. Burada $g^{(0)} = g$'dir.

$x, x + u \in I$ için Taylor formülünün hatası şunu sağlar:
$$ \Big\lvert g(x + u) - \sum_{j=0}^{l} \frac{g^{(j)}(x)}{j!} u^j \Big\rvert \le \frac{L}{l!} \lvert u \rvert^\beta . $$ {#eq:mnlb-taylor}
$l = 0$ için bu, tanımın kendisidir. $l \ge 1$ için, terimleri $l - 1$. mertebeye kadar olan Taylor formülünün son terimi, $x$ ile $x + u$ arasındaki bir $\xi$ noktasıyla, $g^{(l)}(\xi) u^l / l!$'dir ve $\lvert g^{(l)}(\xi) - g^{(l)}(x) \rvert \le L \lvert u \rvert^{\beta - l}$'dir.

## Yanlılığın daha çoğunu gideren çekirdekler

Bundan sonra bir çekirdek, $\mathbb{R}$ üzerinde $\int K = 1$ olan integrallenebilir bir $K$ fonksiyonudur. Negatif değerler alabilir. Şöyle yazarız:
$$ \hat f_h(x) = \frac{1}{nh} \sum_{i=1}^n K \Big( \frac{X_i - x}{h} \Big) . $$ {#eq:mnlb-kernel-estimate}
Simetrik bir çekirdek için bu, P2'nin formülüdür.

$\int \lvert u \rvert^m \lvert K(u) \rvert \, du < \infty$ ise ve aşağıdaki koşul sağlanıyorsa $K$ çekirdeği bir **$m$. mertebeden çekirdek**tir (kernel of order $m$):
$$ \int u^j K(u) \, du = 0 , \qquad j = 1, \ldots, m - 1 . $$ {#eq:mnlb-order}
Bazı kitaplar buna $m - 1$. mertebe der. Varyansı sonlu olan simetrik bir yoğunluğun mertebesi $2$'dir.

::: proposition prop:mnlb-kernels (Her mertebeden çekirdekler) {lean="none: Mathlib has no kernels with vanishing moments"}
Her $m \ge 1$ için $[-1, 1]$ dışında $0$ olan, $m$. mertebeden sınırlı bir çekirdek vardır. $m \ge 3$ için $m$. mertebeden her çekirdek, uzunluğu pozitif olan bir küme üzerinde negatiftir.
:::

::: proof
$\varphi_0, \ldots, \varphi_{m-1}$, dereceleri $0, \ldots, m - 1$ olan ve $L^2[-1, 1]$'de ortonormal olan polinomlar olsun. Bunları Gram-Schmidt yöntemi verir. Şunu koyun:
$$ K(u) = \sum_{k=0}^{m-1} \varphi_k(0) \, \varphi_k(u) \quad \text{şunlar için: } \lvert u \rvert \le 1 , \qquad K(u) = 0 \quad \text{öteki durumda.} $$ {#eq:mnlb-legendre}
Derecesi $m$'den küçük olan bir $q$ polinomu, izdüşümlerinin toplamıdır: $q = \sum_k \big( \int_{-1}^1 q \varphi_k \big) \varphi_k$. Demek ki $\int q K = \sum_k \varphi_k(0) \int_{-1}^1 q \varphi_k = q(0)$ olur. $q = 1$ için bu $\int K = 1$'dir, $1 \le j < m$ olan $q = u^j$ için ise @eq:mnlb-order koşuludur.

$m \ge 3$ olsun. O zaman $\int u^2 K(u) \, du = 0$'dır. Hemen hemen her yerde $K \ge 0$ ise hemen hemen her yerde $K = 0$'dır ve $\int K = 1$ sağlanmaz.
:::

::: example ex:mnlb-order-four (4. mertebeden bir çekirdek)
$m = 3$ için $\varphi_0^2 = \frac12$ sabiti ve $\varphi_2(u) = \sqrt{\frac52} \cdot \frac{3 u^2 - 1}{2}$ polinomu, $\varphi_1(0) = 0$ ile, şunu verir:
$$ K(u) = \frac12 - \frac58 (3 u^2 - 1) = \frac{9 - 15 u^2}{8} , \qquad \lvert u \rvert \le 1 . $$
Simetri gereğince üçüncü moment de $0$'dır, dolayısıyla mertebe $4$'tür. $\frac{15}{32} (1 - u^2)(3 - 7 u^2)$ çekirdeğinin mertebesi de $4$'tür ve sıçraması yoktur (@fig:mnlb-kernels). $1000$ normal gözlem ve en iyi bant genişliği olan $1.53$ için integralli hata kareler ortalaması $0.00066$'dır. Mertebesi $2$ olan $\frac34 (1 - u^2)$ çekirdeğininki en iyi durumda $0.00098$'dir.
:::

::: figure fig:mnlb-kernels {fig=p7-mnlb-kernels width=0.95 panels=2}
İki çekirdek ve kestirimleri. (a) Mertebesi $2$ olan $\frac34 (1 - u^2)$ çekirdeği (kesikli) ve mertebesi $4$ olan, aralığının uçları yakınında negatif olan $\frac{15}{32}(1 - u^2)(3 - 7u^2)$ çekirdeği (düz çizgi). (b) $h = 1.5$ bant genişliği için iki kestirimin de $E \hat f_h$ ortalaması ve normal yoğunluk (noktalı). $4$. mertebe için ortalama (düz çizgi), yoğunluğu $2$. mertebe için olan ortalamadan (kesikli) daha yakından izler.
:::

Böyle bir çekirdekle bir kestirim bazı noktalarda negatif olabilir. $f \ge 0$ olduğundan o zaman pozitif kısmı $f(x)$'e daha yakındır.

::: lemma lem:mnlb-bounded (Sınıfın yoğunlukları sınırlıdır) {lean="none: Mathlib has no kernel estimates of densities"}
Yalnızca $\beta$'ya ve $L$'ye bağlı olan ve bütün $f \in \mathcal{P}(\beta, L)$ ve bütün $x$ için $f(x) \le F$ olan bir $F$ sayısı vardır.
:::

::: proof
$K$, @prop:mnlb-kernels önermesindeki $l + 1$. mertebeden çekirdek olsun. @eq:mnlb-order ve @eq:mnlb-taylor gereğince $\big\lvert \int K(u) \big( f(x + u) - f(x) \big) \, du \big\rvert \le \frac{L}{l!} \int \lvert u \rvert^\beta \lvert K \rvert$ olur. $f$ bir yoğunluk olduğundan $\int K(u) f(x + u) \, du \le \sup \lvert K \rvert$'dir. Demek ki $f(x) \le \sup \lvert K \rvert + \frac{L}{l!} \int \lvert u \rvert^\beta \lvert K \rvert$ olur.
:::

## Bir çekirdek kestiriminin hızı

::: theorem thm:mnlb-kernel-upper (Bir noktada üst sınır) {lean="none: Mathlib has no kernel estimates of densities"}
$K$, mertebesi $m \ge \beta$ olan ve $\int K^2 < \infty$ olan bir çekirdek olsun ve $X_1, \ldots, X_n$, yoğunlukları $f \in \mathcal{P}(\beta, L)$ olan bağımsız değişkenler olsun. O zaman her $h > 0$ ve her $x$ için şu sağlanır:
$$ E \big( \hat f_h(x) - f(x) \big)^2 \le A^2 h^{2\beta} + \frac{B}{nh} , $$ {#eq:mnlb-bias-variance}
burada $A = \frac{L}{l!} \int \lvert u \rvert^\beta \lvert K \rvert$ ve $B = F \int K^2$ yalnızca $\beta$, $L$ ve $K$'ye bağlıdır. $h = n^{-1/(2\beta + 1)}$ için şunu elde ederiz:
$$ \sup_{f \in \mathcal{P}(\beta, L)} \, \sup_{x \in \mathbb{R}} \, E \big( \hat f_h(x) - f(x) \big)^2 \le (A^2 + B) \, n^{-2\beta/(2\beta + 1)} . $$ {#eq:mnlb-upper-rate}
:::

::: proof
*Yanlılık.* $z = x + h u$ değişken değiştirmesi $E \hat f_h(x) = \frac1h \int K \big( \frac{z - x}{h} \big) f(z) \, dz = \int K(u) f(x + hu) \, du$ verir. $l \le m - 1$ olduğundan $K$'nin $1, \ldots, l$. momentleri $0$'dır. Demek ki $K$ ile çarpımının integrali $f(x)$ olan Taylor polinomunu çıkarabiliriz. @eq:mnlb-taylor gereğince şu sağlanır:
$$ \lvert E \hat f_h(x) - f(x) \rvert \le \int \lvert K(u) \rvert \, \frac{L}{l!} \lvert h u \rvert^\beta \, du = A h^\beta . $$
$\lvert u \rvert^\beta \le 1 + \lvert u \rvert^m$ olduğundan integral sonludur.

*Varyans.* Kestirim, dağılımları aynı olan $n$ bağımsız terimin ortalamasıdır. Demek ki şu sağlanır:
$$ \operatorname{Var} \hat f_h(x) \le \frac{1}{n h^2} E K \Big( \frac{X_1 - x}{h} \Big)^2 = \frac{1}{nh} \int K(u)^2 f(x + hu) \, du \le \frac{F \int K^2}{nh} . $$
$h = n^{-1/(2\beta + 1)}$ ile hem $h^{2\beta}$ hem $\frac{1}{nh}$, $n^{-2\beta/(2\beta + 1)}$'e eşittir.
:::

Hız $\beta = 1$ için $n^{-2/3}$, $\beta = 2$ için $n^{-4/5}$'tir ve büyük $\beta$ için $n^{-1}$'e yaklaşır. @eq:mnlb-upper-rate sınırının sınırlı bir aralık üzerinden integralini alırsak integralli hata için aynı hızı elde ederiz. @fig:mnlb-bandwidths $h$'nin etkisini gösteriyor.

::: figure fig:mnlb-bandwidths {fig=p7-mnlb-bandwidths width=0.95 panels=3}
$n = 200$ olan tek bir örneklemden normal çekirdekle üç kestirim (düz çizgi) ve iki normal yoğunluğun bir karışımı olan gerçek yoğunluk (kesikli). (a) $0.08$ bant genişliği fazla küçüktür. (b) $0.35$ bant genişliği küçük bir hata verir. (c) $1.2$ bant genişliği iki tepeyi gizler.
:::

## Tek bir yoğunluk için sabit

::: proposition prop:mnlb-mise (Tek bir yoğunluğun integralli hatası) {lean="none: Mathlib has no kernel estimates of densities"}
$K$, $\int K^2 < \infty$ ve $\kappa = \int u^2 K(u) \, du \neq 0$ olan, $2$. mertebeden bir çekirdek olsun. $f$, $\int f^2 < \infty$ olan ve $f'$ türevi, $0 < \int (f'')^2 < \infty$ olmak üzere, mutlak sürekli olan bir yoğunluk olsun. $h \to 0$ ve $nh \to \infty$ ise şu sağlanır:
$$ E \int (\hat f_h - f)^2 \, dx = \frac{\int K^2}{nh} + \frac{h^4}{4} \kappa^2 \int (f'')^2 \, dx + o \Big( \frac{1}{nh} + h^4 \Big) . $$ {#eq:mnlb-mise}
:::

::: proof
Varyansın integrali $\frac{1}{nh} \int K^2 - \frac1n \int (E \hat f_h)^2$'dir. $E \hat f_h = \int K(u) f(\cdot + hu) \, du$'nun $L^2$'deki normu, $f$'ninkinin en çok $\int \lvert K \rvert$ katıdır, dolayısıyla ikinci terim $O(\frac1n) = o(\frac{1}{nh})$'dir.

İntegral kalanlı Taylor formülü ve $\int u K = 0$, yanlılık için şunu verir:
$$ E \hat f_h(x) - f(x) = h^2 \int \!\! \int_0^1 K(u) u^2 (1 - t) f''(x + t h u) \, dt \, du . $$
Ötelemeler $L^2$'de süreklidir, dolayısıyla baskın yakınsaklık gereğince çift katlı integral $L^2$'de $\frac{\kappa}{2} f''$'ye gider. Bu, ikinci terimi verir.
:::

$R = \int K^2$ ve $S = \kappa^2 \int (f'')^2$ olmak üzere, iki ana terimin $\frac{R}{nh} + \frac{h^4 S}{4}$ toplamı şurada en küçüktür:
$$ h = \Big( \frac{R}{S n} \Big)^{1/5} , \qquad \text{ve değeri şudur: } \; \tfrac54 R^{4/5} S^{1/5} \, n^{-4/5} . $$ {#eq:mnlb-best-bandwidth}
Normal çekirdek ve $N(\mu, \sigma^2)$ dağılımı için $R = \frac{1}{2 \sqrt\pi}$ ve $S = \frac{3}{8 \sqrt\pi \, \sigma^5}$'tir. Demek ki $h = \big( \frac43 \big)^{1/5} \sigma n^{-1/5}$'tir ve $\big( \frac43 \big)^{1/5} = 1.0592$, P2'deki kuralın $1.06$ çarpanıdır.

::: example ex:mnlb-exact-errors (Limite ne kadar çabuk ulaşılır?)
$\sigma = 1$ için @eq:mnlb-best-bandwidth içindeki sabit $0.3329$'dur. Birinci tablodaki kesin hataların $n^{4/5}$ katı, $n = 100$, $1000$ ve $10\,000$ için $0.2154$, $0.2586$ ve $0.2865$, $n = 10^7$ için $0.3215$'tir. Demek ki limit yavaş gelir. Ama $n = 100$ için $1.06 \, n^{-1/5}$ bant genişliği $0.00545$, en iyisi ise $0.00541$ verir.
:::

::: check chk:mnlb-kernel
1. $\lvert x \rvert$, $\beta = 1$ için $\mathbb{R}$ üzerinde bir $\Sigma(\beta, 1)$ sınıfında mıdır? $\beta = 2$ için?
2. @thm:mnlb-kernel-upper $\beta = \frac12$ için hangi hızı verir ve çekirdeğin hangi $m$ mertebesi yeterlidir?
3. $\frac{9 - 15u^2}{8}$ çekirdeği için $\int K^2$'yi yeni bir integral almadan, $\int q K = q(0)$ kuralıyla hesaplayın.
:::
