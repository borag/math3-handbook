---
title: Kronecker lemması ve Kolmogorov güçlü yasası
source: content/P3-probability-theory/04-strong-law/05-slaw-kolmogorov.md
source_hash: "f00bf7fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:slaw-random-series güçlü yasayı bir rastgele seriye indirgedi: $\sum_k (X_k - \mu)/k$ yakınsarsa ortalamalar $\mu$'ye yakınsar. Bu adım gerçek sayılar hakkında bir olgudur ve içinde rastgelelik yoktur. Önce onu işaretli harmonik serinin tek bir yolunda görelim.

::: example ex:slaw-kronecker-signs (Bir seriden bir ortalamaya)
$\varepsilon_k$ hilesiz işaretler olsun, $u_n = \sum_{k \le n} \varepsilon_k / k$ ve $u_0 = 0$ olsun. Her işaret $\varepsilon_k = k (u_k - u_{k-1})$ biçimindedir, bu yüzden kısmi toplama şunu verir:
$$ \varepsilon_1 + \cdots + \varepsilon_n = \sum_{k \le n} k (u_k - u_{k-1}) = n u_n - \sum_{k=0}^{n-1} u_k . $$
$n$'ye bölün:
$$ \frac{\varepsilon_1 + \cdots + \varepsilon_n}{n} = u_n - \frac1n \sum_{k=0}^{n-1} u_k . $$
Seri, @thm:slaw-variance-series gereğince hemen hemen kesin yakınsar. Böyle bir yolda $u_n \to u$ olur ve $u_0, \ldots, u_{n-1}$ sayılarının ortalaması da aynı $u$'ya yakınsar. Böylece işaretlerin ortalaması $0$'a yakınsar. @fig:slaw-kronecker tek bir yol için $u_n$ değerlerini ve $u_k$ değerlerinin ortalamasını çizer: iki eğri buluşur ve aralarındaki fark işaretlerin ortalamasıdır.
:::

::: figure fig:slaw-kronecker {fig=p3-slaw-kronecker width=1.0 panels=2}
Hilesiz işaretlerin tek bir yolu, $n$ en çok $10^5$ olmak üzere $\log_{10} n$'ye karşı çizilmiştir. (a) $u_n = \sum_{k \le n} \varepsilon_k / k$ kısmi toplamları (düz çizgi) ve bunların $\frac1n \sum_{k < n} u_k$ birikimli ortalaması (kesikli çizgi): ikisi de aynı değere yerleşir. (b) Ortalamanın $u_0, \ldots, u_{n-1}$ değerlerine verdiği $1/n$ ağırlıkları, $n = 10$ ve $n = 40$ için: sabit tutulan her $u_k$ değeri, $0$'a yakınsayan bir ağırlık alır.
:::

## Kronecker lemması

::: lemma lem:slaw-kronecker (Kronecker lemması)
$0 < b_1 \le b_2 \le \cdots$ ve $b_n \to \infty$ olsun, $x_1, x_2, \ldots$ da gerçek sayılar olsun. $\sum_n x_n / b_n$ yakınsarsa şu geçerlidir:
$$ \frac{1}{b_n} \sum_{k \le n} x_k \to 0 . $$
:::

::: proof
$u_n = \sum_{k \le n} x_k / b_k$ olsun, $u_0 = 0$ ve $b_0 = 0$ alın ve $u = \lim_n u_n$ olsun. O zaman $x_k = b_k (u_k - u_{k-1})$ olur ve kısmi toplama şunu verir:
$$ \sum_{k \le n} x_k = b_n u_n - \sum_{k \le n} (b_k - b_{k-1}) u_{k-1} . $$
$k \le n$ için $w_k = (b_k - b_{k-1}) / b_n$ olsun. Bu ağırlıklar en az $0$'dır ve toplamları $1$'dir. Bu yüzden şu geçerlidir:
$$ \frac{1}{b_n} \sum_{k \le n} x_k = u_n - \sum_{k \le n} w_k u_{k-1} = (u_n - u) - \sum_{k \le n} w_k (u_{k-1} - u) . $$
İlk terim $0$'a yakınsar. İkinci terim için $\varepsilon > 0$ sabitleyin ve $k > K$ için $|u_{k-1} - u| < \varepsilon$ olacak biçimde bir $K$ seçin. $B = \max_k |u_k - u|$ olsun. $(u_k)$ yakınsak olduğu için $B$ sonludur. O zaman şu geçerlidir:
$$ \Big| \sum_{k \le n} w_k (u_{k-1} - u) \Big| \le \frac{b_K}{b_n} B + \varepsilon , $$
ve $b_n \to \infty$ olduğundan sağ taraf yeterince büyük $n$ için $2\varepsilon$'dan küçüktür.
:::

::: lean lem:slaw-kronecker
:::

İspat, sabit tutulan her terimin ağırlığı $0$'a yakınsadığında, $w_k$ ağırlıklı bir ortalamanın limiti koruduğunu gösterir. Bu sonuca **Kronecker lemması** (Kronecker's lemma) denir. @fig:slaw-kronecker içindeki ağırlıklar, $w_k = 1/n$ olan $b_k = k$ durumudur.

## Kolmogorov güçlü yasası

::: theorem thm:slaw-kolmogorov (Kolmogorov güçlü yasası)
$X_1, X_2, \ldots$ sonlu varyanslı bağımsız rastgele değişkenler olsun ve şu koşul sağlansın:
$$ \sum_n \frac{\operatorname{Var}(X_n)}{n^2} < \infty . $$
O zaman hemen hemen kesin olarak $\frac1n \sum_{k \le n} (X_k - \mathbb{E}[X_k]) \to 0$ olur.
:::

::: proof
$(X_k - \mathbb{E}[X_k])/k$ değişkenleri bağımsızdır, ortalamaları $0$'dır ve varyansları $\operatorname{Var}(X_k)/k^2$'dir. Bu varyansların toplamı sonludur, bu yüzden $\sum_k (X_k - \mathbb{E}[X_k])/k$ serisi @thm:slaw-variance-series gereğince hemen hemen kesin yakınsar. Bu olay üzerinde, $b_k = k$ ve $x_k = X_k - \mathbb{E}[X_k]$ ile @lem:slaw-kronecker istenen sonucu verir.
:::

::: lean thm:slaw-kolmogorov
:::

Bu teoreme **Kolmogorov güçlü yasası** (Kolmogorov's strong law) denir. Değişkenlerin aynı dağılımlı olmasını gerektirmez ve varyanslar büyüyebilir.

::: example ex:slaw-growing-terms (Büyüyen terimler)
$X_n = \varepsilon_n n^{0.4}$ olsun, işaretler hilesiz olsun. $n^{0.8}$ varyansları büyür ama $\sum_n n^{0.8}/n^2 = \sum_n n^{-1.2} < \infty$ olur. Böylece hemen hemen kesin olarak $S_n / n \to 0$ olur. $X_n = \varepsilon_n n^{a}$ için koşul $a < \frac12$ olduğunda sağlanır. $a = \frac12$ için koşul sağlanmaz ve sonuç da bozulur: $\operatorname{Var}(S_n / n) = (n+1)/(2n) \to \frac12$ olur ve Bölüm 7, $S_n / n$ değişkeninin varyansı $\frac12$ olan bir normal dağılıma yakın olduğunu gösterir. Yine de koşul gerekli değildir: @exr:slaw-not-necessary alıştırmasında koşulun sağlanmadığı ama $S_n / n \to 0$ olduğu bir dizi vardır.
:::

::: example ex:slaw-varying-coins (Yanlılığı değişen madenî paralar)
$X_n$, $\mathbb{P}(X_n = 1) = p_n$ olan bağımsız gösterge değişkenleri olsun; $p_n \in [0, 1]$ sayıları keyfî olsun. O zaman $\operatorname{Var}(X_n) \le \frac14$ olur, bu yüzden şu geçerlidir:
$$ \frac{X_1 + \cdots + X_n}{n} - \frac{p_1 + \cdots + p_n}{n} \to 0 \quad \text{hemen hemen kesin olarak.} $$
Yanlılıkların limiti olmasa bile tura gelme sıklığı ortalama yanlılığı izler.
:::

## Kesme yoluyla bağımsız ve aynı dağılımlı durum

Sonlu ortalaması olup varyansı olmayan, bağımsız ve aynı dağılımlı bir dizi için @thm:slaw-kolmogorov doğrudan uygulanamaz. $n$'inci terimi $n$ düzeyinde kesmek bunu onarır. Sonuç, N6'nın güçlü yasasının (@thm:fub-strong-law) karşılıklı bağımsız değişkenler için ikinci bir ispatıdır.

::: proposition prop:slaw-iid-truncation (Kesme yoluyla güçlü yasa)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{E}[|X_1|] < \infty$ olsun ve ortalaması $\mu$ olsun. O zaman hemen hemen kesin olarak $S_n / n \to \mu$ olur.
:::

::: proof
$Y_n = X_n \mathbf{1}\{|X_n| \le n\}$ olsun; bu, $n$ düzeyinde kesmedir (@def:slaw-truncation).

Adım 1. N6'nın kuyruk formülüne (@prop:fub-tail-formula) göre şu geçerlidir:
$$ \sum_{n \ge 1} \mathbb{P}(|X_n| > n) = \sum_{n \ge 1} \mathbb{P}(|X_1| > n) \le \int_0^\infty \mathbb{P}(|X_1| > t) \, dt = \mathbb{E}[|X_1|] < \infty . $$
@thm:borel-cantelli-first gereğince, hemen hemen kesin olarak yeterince büyük her $n$ için $X_n = Y_n$ olur. Böylece hemen hemen kesin olarak $\frac1n \sum_{k \le n} (X_k - Y_k) \to 0$ olur.

Adım 2. $y > 0$ için $\sum_{n \ge \max(y, 1)} 1/n^2 \le 2 / \max(y, 1)$ olur. Gerçekten, $m \ge 1$ için $\sum_{n \ge m} 1/n^2 \le 1/m^2 + 1/m \le 2/m$ olur ve $m \ge \max(y, 1)$ koşulunu sağlayan en küçük $m$ doğal sayısı $2/m \le 2/\max(y, 1)$ eşitsizliğini sağlar. Böylece, toplamla beklenen değerin yerini değiştiren @prop:mct-series gereğince şu geçerlidir:
$$ \sum_n \frac{\operatorname{Var}(Y_n)}{n^2} \le \sum_n \frac{\mathbb{E}[X_1^2 \mathbf{1}\{|X_1| \le n\}]}{n^2} = \mathbb{E}\Big[ X_1^2 \sum_{n \ge \max(|X_1|, 1)} \frac{1}{n^2} \Big] \le \mathbb{E}\Big[ \frac{2 X_1^2}{\max(|X_1|, 1)} \Big] \le 2 \, \mathbb{E}[|X_1|] . $$
@thm:slaw-kolmogorov gereğince hemen hemen kesin olarak $\frac1n \sum_{k \le n} (Y_k - \mathbb{E}[Y_k]) \to 0$ olur.

Adım 3. $|X_1|$ sınırıyla baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince $\mathbb{E}[Y_k] = \mathbb{E}[X_1 \mathbf{1}\{|X_1| \le k\}] \to \mu$ olur. Böylece, @lem:slaw-kronecker ispatının sonundaki akıl yürütmenin aynısıyla, $\frac1n \sum_{k \le n} \mathbb{E}[Y_k]$ ortalamaları da $\mu$'ye yakınsar. Üç adım $S_n / n \to \mu$ sonucunu verir.
:::

::: lean prop:slaw-iid-truncation
:::

::: example ex:slaw-pareto-means (Sonlu ortalamalı bir Pareto dağılımı)
$X$, $x \ge 1$ için $\mathbb{P}(X > x) = x^{-1.5}$ olan Pareto dağılımlı olsun. Ortalaması $3$'tür ve varyansı sonsuzdur. Adım 1'deki $\sum_{n \ge 1} \mathbb{P}(X > n) = \sum_n n^{-1.5} = \zeta(1.5) = 2.612$ değeri $\mathbb{E}[X] = 3$'ten küçüktür. Program, $17$, $18$ ve $19$ tohumları için birikimli ortalamaları yazdırır:

| tohum | $n = 10^2$ | $10^4$ | $10^6$ |
| --- | --- | --- | --- |
| $17$ | $2.171$ | $2.993$ | $2.984$ |
| $18$ | $3.628$ | $2.838$ | $2.996$ |
| $19$ | $2.626$ | $2.933$ | $2.952$ |

Ortalamalar $3$'e yakınsar ama yavaş yakınsar. $n = 10^6$ için üçü de $3$'ün biraz altındadır: ortalamayı yukarı çeken nadir büyük değerlerin bir kısmı henüz ortaya çıkmamıştır.
:::

N6'daki Etemadi ispatı yalnızca ikişerli bağımsızlık ister, bu ispat ise maksimal eşitsizlik için karşılıklı bağımsızlık ister. Buna karşılık seri yöntemi, Etemadi yönteminin kapsamadığı, farklı dağılımlı değişkenler için @thm:slaw-kolmogorov sonucunu verir.

::: check chk:slaw-kolmogorov
1. @lem:slaw-kronecker lemmasını $b_n = n$ ve $x_n = (-1)^n$ ile uygulayın. Lemma ne söyler?
2. $X_n$ bağımsız olsun, ortalaması $0$ ve $\operatorname{Var}(X_n) = \sqrt{n}$ olsun. Hemen hemen kesin olarak $S_n / n \to 0$ olur mu?
3. @prop:slaw-iid-truncation ispatında, $n$ düzeyi yerine sabit bir $c$ düzeyinde kesme yapılırsa ne ters gider?
:::
