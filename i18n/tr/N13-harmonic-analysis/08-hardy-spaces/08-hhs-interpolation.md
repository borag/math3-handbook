---
title: "$H^1$ ile $L^2$ arasında"
source: content/N13-harmonic-analysis/08-hardy-spaces/08-hhs-interpolation.md
source_hash: "ad43e298"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir doğrusal operatör $L^2$ üzerinde ve $H^1$'den $L^1$'e sınırlı olsun. $1 < p < 2$ için $L^p$ üzerinde sınırlı mıdır? Bölüm 2'nin teoremleri bunu söylemez, çünkü $L^1$'in tümü üzerinde bir sınır gerektirirler.

::: theorem thm:hhs-interpolation ($H^1$ ile $L^2$ arasında interpolasyon) {lean="none: new; Mathlib has no Hardy spaces of functions on the space"}
$T$, $L^2(\mathbb{R}^n)$ üzerinde bir doğrusal operatör olsun ve $A_1, A_2 > 0$ olmak üzere $f \in L^2$ için $\lVert Tf \rVert_2 \le A_2 \lVert f \rVert_2$, $f \in L^2 \cap H^1$ için $\lVert Tf \rVert_1 \le A_1 \lVert f \rVert_{H^1}$ olsun. O zaman $1 < p < 2$ için
$$ \lVert Tf \rVert_p \le C \, A_1^{2/p - 1} \, A_2^{2 - 2/p} \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) $$ {#eq:hhs-interpolation}
olur; burada $C$ yalnızca $n$ ve $p$'ye bağlıdır. Demek ki $T$'nin $L^p(\mathbb{R}^n)$'ye yalnız bir sürekli genişlemesi vardır.
:::

Bölüm 4'teki gibi $f$'yi her $\alpha$ yüksekliğinde bir $g$ parçasına ve ortalamaları $0$ olan bir $b$ parçasına keseriz, ama şimdi $b$'nin $H^1$'deki normunu sınırlarız. Küpleri $|f|^q$'nun ortalamalarıyla seçersek $b$'nin parçaları, $q > 1$ olmak üzere, $L^q$ atomlarının katlarıdır.

::: proof
$q = \frac{1 + p}{2}$ olsun, böylece $1 < q < p$'dir. $M_d$ dyadik maksimal fonksiyonuyla $Nf = (M_d (|f|^q))^{1/q}$ olsun. $|f|^q \in L^{p/q}$ olduğundan @eq:hmx-dyadic-lp, $\lVert Nf \rVert_p \le C \lVert f \rVert_p$ verir. $\beta > 0$ olsun; onu sonda seçeriz.

*$\alpha$ yüksekliğindeki parçalar.* $Q_1, Q_2, \dots$, üzerlerindeki $|f|^q$ ortalaması $(\beta \alpha)^q$'nun üstünde olan maksimal dyadik küpler olsun. $Q$ üzerindeki ortalama Hölder eşitsizliği gereğince en çok $|Q|^{-q/p} \lVert f \rVert_p^q$'dur, dolayısıyla böyle küplerin kenarları sınırlıdır ve maksimal küpler vardır. Bunlar ayrıktır ve birleşimleri $\{Nf > \beta \alpha\}$'dır. $Q_k$'nin öncülü üzerindeki ortalama en çok $(\beta \alpha)^q$'dur, dolayısıyla $Q_k$ üzerindeki ortalama en çok $2^n (\beta \alpha)^q$'dur. $b_k = (f - f_{Q_k}) \, 1_{Q_k}$, $b = \sum_k b_k$ ve $g = f - b$ olsun. O zaman $\int b_k = 0$ ve $\big( \frac{1}{|Q_k|} \int |b_k|^q \big)^{1/q} \le 2 \cdot 2^{n/q} \beta \alpha$'dır. Demek ki $b_k$, $Q_k$ üzerindeki bir $L^q$ atomunun $2^{n+1} \beta \alpha |Q_k|$ katıdır ve @prop:hhs-l2-atoms gereğince
$$ \lVert b \rVert_{H^1} \le C \beta \alpha \sum_k |Q_k| = C \beta \alpha \, |\{Nf > \beta \alpha\}| . $$ {#eq:hhs-bad-norm}
Ayrıca $\lVert b \rVert_2 \le 2 \lVert f \rVert_2$'dir, dolayısıyla $b$ ve $g$, $L^2$'dedir. $\{Nf > \beta \alpha\}$ üzerinde $|g| \le 2^n \beta \alpha$, başka yerde $g = f$ ve hemen her yerde $|f| \le Nf \le \beta \alpha$'dır.

*Bütün yükseklikler üzerinden toplam.* $\{|Tf| > \alpha\}$, $\{|Tg| > \frac\alpha2\} \cup \{|Tb| > \frac\alpha2\}$'nin içinde olduğundan Markov eşitsizliği ve iki varsayım şunu verir:
$$ |\{|Tf| > \alpha\}| \le \frac{4 A_2^2}{\alpha^2} \int_{\{Nf \le \beta \alpha\}} |f|^2 \, dx + C \big( A_2^2 \beta^2 + A_1 \beta \big) \, |\{Nf > \beta \alpha\}| . $$
$p \alpha^{p-1}$ ile çarpar ve $\alpha$ üzerinden integral alırız (@eq:hmx-layer-cake). Birinci terimde Tonelli teoremi $\alpha \ge Nf / \beta$ üzerinden integrali verir ve bu, $p < 2$ olduğundan yakınsar:
$$ \int |f|^2 \int_{Nf / \beta}^\infty p \alpha^{p-3} \, d\alpha \, dx = \frac{p}{2 - p} \, \beta^{2-p} \int |f|^2 (Nf)^{p-2} \, dx \le \frac{p}{2 - p} \, \beta^{2-p} \, \lVert Nf \rVert_p^p . $$
$p \alpha^{p-1} |\{Nf > \beta \alpha\}|$'nin integrali $\beta^{-p} \lVert Nf \rVert_p^p$'dir. Birlikte $\lVert Tf \rVert_p^p \le C (A_2^2 \, \beta^{2-p} + A_1 \, \beta^{1-p}) \lVert f \rVert_p^p$'dir. $\beta = A_1 / A_2^2$ için iki terim de $A_1^{2-p} A_2^{2p-2}$'dir. $p$'inci dereceden kökü alın.
:::

@fig:hhs-chart içinde $H^1$, $L^1$'in yerini alır; @thm:hbm-interpolation teoreminde BMO'nun $L^\infty$'un yerini alması gibi.

::: figure fig:hhs-chart {fig=n13-hhs-chart width=0.95}
$\frac1p$ ekseni üzerinde uzaylar: $0$'da BMO, $0 < \frac1p < 1$ için $L^p$, $1$'de $H^1$ ve sağda $p < 1$ olan $H^p$. Oradaki sayılar, $n = 1$ ise atomlarının $0$ olması gereken momentlerini sayar.
:::

## 1'in altındaki üsler

$0 < p < 1$ için $H^p(\mathbb{R}^n)$ distribüsyonlarla tanımlanır. $\int \Phi = 1$ olan tek bir $\Phi$ Schwartz fonksiyonu için $M_\Phi f \in L^p$ olan $f \in \mathcal{S}'(\mathbb{R}^n)$'lerden oluşur. Bütün $\Phi$'ler aynı uzayı verir [@feffermanstein1972]. $Q$ üzerindeki bir $H^p$ atomu $Q$'nun dışında $0$'dır ve şunları sağlar:
$$ |a| \le |Q|^{-1/p} , \qquad \int x^\gamma \, a(x) \, dx = 0 \quad \text{şu değerler için: } |\gamma| \le n \Big( \frac1p - 1 \Big) . $$ {#eq:hhs-p-atoms}
Her $f \in H^p$, distribüsyonlar anlamında, atomların bir $\sum_j c_j a_j$ toplamıdır ve $\big( \sum_j |c_j|^p \big)^{1/p}$'nin infimumu $\lVert M_\Phi f \rVert_p$'ye denktir [@coifman1974; @latter1978].

$a$'nın, mertebesi en çok $m$ olan momentleri $0$ ise Taylor formülü büyük $|x|$ için $M_\Phi a(x) \le C |x|^{-n-m-1}$ verir ve $m + 1 > n(\frac1p - 1)$ ise bu sınır sonsuzda $L^p$'dedir.

::: check chk:hhs-interpolation
1. İspat neden $|f|$'yi değil de $q > 1$ olan $|f|^q$'yu kullanır?
2. Doğru üzerindeki bir $H^{1/2}$ atomunun kaç momenti $0$'dır? Düzlemdeki bir $H^{1/2}$ atomunun kaç momenti $0$'dır?
3. @eq:hhs-interpolation, $T = I$ için hangi sınırı verir?
:::
