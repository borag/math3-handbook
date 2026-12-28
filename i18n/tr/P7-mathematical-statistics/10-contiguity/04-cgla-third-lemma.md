---
title: Le Cam'ın üçüncü lemması
source: content/P7-mathematical-statistics/10-contiguity/04-cgla-third-lemma.md
source_hash: "a0954b02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir istatistiğin $P_n$ altındaki limit dağılımını biliyoruz. $Q_n$ altındaki limit dağılımı nedir?

## Genel formül

$Q(p = 0) = 0$ olan sabit iki dağılım için cevap @eq:cgla-split eşitliğidir: $Q(X \in B) = E_P [ \mathbf{1}_B(X) \frac{dQ}{dP} ]$. Aynı formülün limitte de geçerli olduğunu **Le Cam'ın üçüncü lemması** (Le Cam's third lemma) söyler.

::: theorem thm:cgla-third-lemma (Le Cam'ın üçüncü lemması) {lean="none: not in Mathlib"}
$Q_n$, $P_n$'ye bitişik olsun. $X_n$, değerleri $\mathbb{R}^m$'de olan istatistikler olsun ve $P_n$ altında $(X_n, \frac{dQ_n}{dP_n}) \Rightarrow (X, V)$ olsun. O zaman
$$ R(B) = E \big[ \mathbf{1}_B(X) \, V \big] , \qquad B \subseteq \mathbb{R}^m \text{ Borel kümesi} , $$ {#eq:cgla-third}
bir olasılık dağılımıdır ve $Q_n$ altında $X_n \Rightarrow R$ olur.
:::

::: proof
@thm:cgla-first-lemma gereğince $E V = 1$'dir, ayrıca $V \ge 0$'dır. Demek ki $R$, monoton yakınsaklık gereğince, bir olasılık dağılımıdır. Her sınırlı Borel $f$ fonksiyonu için $\int f \, dR = E [f(X) V]$'dir. Bu önce göstergeler, sonra basit fonksiyonlar ve onların düzgün limitleri için geçerlidir.

$f$ sınırlı ve sürekli, $\lvert f \rvert \le C$ olsun ve, $P_n$'nin yoğunluğu $p_n$ olmak üzere, $L_n = dQ_n/dP_n$ olsun. @eq:cgla-split gereğince şu sağlanır:
$$ E_{Q_n} f(X_n) = E_{P_n} \big[ f(X_n) L_n \big] + E_{Q_n} \big[ f(X_n) \, \mathbf{1} \{ p_n = 0 \} \big] . $$
$\{p_n = 0\}$ kümelerinin $P_n$ altındaki olasılığı $0$'dır. Bitişiklik gereğince $Q_n$ altındaki olasılıkları $0$'a gider, dolayısıyla son terim de $0$'a gider.

$(x, v) \mapsto f(x) v$ fonksiyonu süreklidir. Demek ki $P_n$ altında $f(X_n) L_n \Rightarrow f(X) V$ olur. Bu değişkenler düzgün integrallenebilirdir. Bunu görmek için $\varepsilon > 0$ olsun ve $\delta$ ile $n_0$'ı @lem:cgla-epsilon lemmasından alın. @eq:cgla-tight gereğince $K > \frac1\delta$ için $P_n(L_n > K) < \delta$'dır. Buradan şu çıkar:
$$ E_{P_n} \big[ L_n \, \mathbf{1} \{ L_n > K \} \big] \le Q_n(L_n > K) < \varepsilon \qquad \text{şunun için: } n \ge n_0 , $$
Burada $L_n$'ye $\{p_n = 0\}$ üzerinde $0$ değerini veririz. Sonlu sayıdaki öteki $L_n$ integrallenebilirdir ve $\lvert f(X_n) L_n \rvert \le C L_n$'dir. @prop:wconv-ui-means gereğince $E_{P_n} [f(X_n) L_n] \to E[f(X) V] = \int f \, dR$ olur.
:::

Teorem bir alt dizi boyunca da geçerlidir: onu alt dizideki dağılımlara uygulayın.

## Normal durum

::: corollary cor:cgla-shift (Ortalama kovaryans kadar kayar) {lean="none: rests on thm:cgla-third-lemma"}
$X_n$, değerleri $\mathbb{R}^m$'de olan istatistikler olsun ve $P_n$ altında şu sağlansın:
$$ \begin{pmatrix} X_n \\ \ln \frac{dQ_n}{dP_n} \end{pmatrix} \Rightarrow N \bigg( \begin{pmatrix} \mu \\ -\frac12 \sigma^2 \end{pmatrix} , \begin{pmatrix} \Sigma & \tau \\ \tau^{\mathsf T} & \sigma^2 \end{pmatrix} \bigg) . $$ {#eq:cgla-joint}
O zaman diziler karşılıklı bitişiktir ve $Q_n$ altında şu sağlanır:
$$ X_n \Rightarrow N(\mu + \tau, \Sigma) . $$ {#eq:cgla-shift}
Ortak normal dağılım tekil olabilir.
:::

::: proof
@cor:cgla-log-normal gereğince diziler karşılıklı bitişiktir. $(X, W)$'nin dağılımı @eq:cgla-joint içindeki limit dağılımı olsun. Dönüşüm teoremi gereğince $(X_n, \frac{dQ_n}{dP_n}) \Rightarrow (X, e^W)$ olur. Demek ki $Q_n$ altındaki limit dağılımı $R(B) = E[\mathbf{1}_B(X) e^W]$'dir.

$\sigma = 0$ ise $W = 0$ ve $\tau = 0$'dır ve $R$, $X$'in dağılımıdır. $\sigma > 0$ olsun. O zaman
$$ X = \mu + \frac{\tau}{\sigma^2} \big( W + \tfrac12 \sigma^2 \big) + Y , \qquad Y \sim N \Big( 0, \, \Sigma - \frac{\tau \tau^{\mathsf T}}{\sigma^2} \Big) , $$
yazabiliriz; burada $Y$, $W$'den bağımsızdır, çünkü $Y$ ile $W$ birlikte normaldir ve kovaryansları $0$'dır. $e^W$ ağırlığının ortalaması $1$'dir ve yalnızca $W$'ye bağlıdır. Demek ki $Y$'nin dağılımını değiştirmez ve $Y$ ile $W$ bağımsız kalır. $w - (w + \frac12 \sigma^2)^2/(2 \sigma^2) = - (w - \frac12 \sigma^2)^2/(2 \sigma^2)$ olduğundan, $W$'nin dağılımını $N(\frac12 \sigma^2, \sigma^2)$'ye dönüştürür. Demek ki $e^W$ ağırlığıyla toplamın ilk parçasının ortalaması $\mu + \tau$, kovaryans matrisi $\tau \tau^{\mathsf T}/\sigma^2$'dir. $Y$ ile birlikte bu, $N(\mu + \tau, \Sigma)$'dır.
:::

Yalnızca ortalama kayar. $\tau$ ötelemesi, istatistiğin oranın logaritmasıyla kovaryansıdır. $\tau = 0$ ise istatistiğin limit dağılımı iki dizi altında aynıdır. $\ln \frac{dQ_n}{dP_n}$ istatistiğinin kendisi için öteleme $\sigma^2$'dir, dolayısıyla $Q_n$ altında $N(+\frac12 \sigma^2, \sigma^2)$'ye yakınsar.

::: example ex:cgla-coin-shift (Yine para)
@ex:cgla-coin içinde $X_n = Z_n$ olsun. $P_n$ altında $(Z_n, \ln \frac{dQ_n}{dP_n})$ çifti $(Z, 2hZ - 2h^2)$'ye yakınsar. Bu dağılım, $\Sigma = 1$, $\sigma^2 = 4h^2$ ve $\tau = 2h$ ile, tekildir. Demek ki $Q_n$ altında $Z_n \Rightarrow N(2h, 1)$ olur. Bu, @sec:cgla-opening içindeki limit dağılımıdır, bu kez yeni bir merkezî limit teoremi olmadan.
:::

::: example ex:cgla-sign (Normal verinin işaretleri)
$P_n$ ve $Q_n$, $N(0, 1)$'den ve $N(h/\sqrt n, 1)$'den gelen $n$ değerin dağılımları olsun. $\hat p$ pozitif değerlerin payı olmak üzere $X_n = \sqrt n \, (\hat p - \frac12)$ olsun. @eq:cgla-normal-ratio gereğince şu sağlanır:
$$ \Big( X_n , \, \ln \frac{dQ_n}{dP_n} \Big) = \frac{1}{\sqrt n} \sum_{i=1}^n \big( \mathbf{1} \{ X_i > 0 \} - \tfrac12 , \; h X_i \big) - \big( 0 , \tfrac12 h^2 \big) . $$
Vektörler için merkezî limit teoremi (@thm:lind-multivariate) gereğince bu, $\Sigma = \frac14$, $\sigma^2 = h^2$ olan ve $\tau$ değeri şu olan bir normal dağılıma yakınsar:
$$ \tau = h \, E \big[ X_1 \mathbf{1} \{ X_1 > 0 \} \big] = h \, \varphi_0(0) = 0.3989 \, h . $$
Demek ki $Q_n$ altında $\sqrt n \, (\hat p - \frac12) \Rightarrow N(0.3989 \, h, \frac14)$ olur. $\frac12$ standart sapması birim alınırsa ortalama $0.7979 \, h$'dir; $\sqrt n \, \bar X$ için ise $h$'dir. @fig:cgla-third-lemma lemmayı ağırlıkların bir değişimi olarak gösterir.
:::

::: figure fig:cgla-third-lemma {fig=p7-cgla-third-lemma width=0.98 panels=2}
$h = 1$ ile, $N(0, 1)$'den gelen $100$ değerlik $300$ örneklem için @ex:cgla-sign içindeki çiftler. Yatay eksen $\sqrt n \, (\hat p - \frac12)$, düşey eksen $\ln (dQ_n/dP_n)$'dir. (a) Her örneklemin ağırlığı aynıdır. (b) Her noktanın alanı olabilirlik oranıyla orantılıdır. Çarpı işareti (a) panelinde noktaların ortalamasını, (b) panelinde ağırlıklı ortalamayı belirtir. Yatay koordinatı $0$ yakınından $\tau = 0.399$ ötelemesinin yakınına kayar.
:::

::: check chk:cgla-third-lemma
1. $P_n$ altında $(X_n, \ln \frac{dQ_n}{dP_n})$, ortalamaları $0$ ve $-2$, varyansları $1$ ve $4$, korelasyonu $\frac12$ olan bir normal dağılıma yakınsasın. $X_n$'nin $Q_n$ altındaki limit dağılımını bulun.
2. @ex:cgla-sign içinde, $\hat p$'nin $\frac12$'den büyük olmasının $Q_n$ altındaki olasılığının limiti nedir?
3. @thm:cgla-third-lemma teoremi bitişiklik olmadan neden yanlıştır?
:::
