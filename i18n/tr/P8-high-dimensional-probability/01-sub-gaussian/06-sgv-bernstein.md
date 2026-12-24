---
title: Bernstein eşitsizliği
source: content/P8-high-dimensional-probability/01-sub-gaussian/06-sgv-bernstein.md
source_hash: "11f40db3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$ sınırının yalnızca $|\lambda| \le \frac{1}{K}$ için geçerli olması, @sec:sgv-opening kısmındaki iki rejimi açıklar. Chernoff yöntemi, $\lambda$'nın $t$ sapmasıyla orantılı olmasını ister. Küçük $t$ için bu $\lambda$'ya izin vardır ve sonuç $e^{-ct^2}$ olur. Büyük $t$ için izin verilen en iyi değer aralığın uç noktasıdır. Bu nokta $t$'ye bağlı değildir ve sonuç $e^{-ct}$ olur.

## Alt üstel terimler

::: theorem thm:sgv-bernstein (Toplamlar için Bernstein eşitsizliği) {lean="none: Mathlib has no Orlicz norm"}
$X_1, \ldots, X_n$ bağımsız, beklenen değerleri 0 ve $\lVert X_i \rVert_{\psi_1} \le K_i$ olsun; burada $K_i > 0$'dır. $V = \sum_i K_i^2$ ve $M = \max_i K_i$ olsun. O zaman her $t \ge 0$ için şu sağlanır:
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\min\Big(\frac{t^2}{4V}, \frac{t}{2M}\Big)\Big) . $$ {#eq:sgv-bernstein}
Bütün $K_i \le K$ ise $a \ne 0$ olan her $a \in \mathbb{R}^n$ vektörü için şu sağlanır:
$$ \mathbb{P}\Big(\Big|\sum_{i=1}^n a_iX_i\Big| \ge t\Big) \le 2\exp\Big(-\min\Big(\frac{t^2}{4K^2|a|^2}, \frac{t}{2K\max_i|a_i|}\Big)\Big) . $$ {#eq:sgv-bernstein-weights}
:::

Bu teoreme ve bir sonraki teoreme **toplamlar için Bernstein eşitsizliği** (Bernstein's inequality for sums) denir.

::: proof
$S = \sum_i X_i$ olsun. @prop:sgv-psi1 gereğince $0 \le \lambda \le \frac{1}{M}$ için $\mathbb{E}[e^{\lambda X_i}] \le e^{K_i^2\lambda^2}$ olur, çünkü $\frac{1}{M} \le \frac{1}{K_i}$'dir. Bağımsızlık ve Chernoff sınırı şunu verir:
$$ \mathbb{P}(S \ge t) \le e^{V\lambda^2 - \lambda t} \qquad \text{şu değerler için: } 0 \le \lambda \le \frac{1}{M} . $$
$t \le 2V/M$ ise $\lambda = t/(2V)$ değerine izin vardır ve üs $-t^2/(4V)$ olur. $t > 2V/M$ ise $\lambda = \frac{1}{M}$ alın. O zaman $V < tM/2$'dir ve üs $\frac{V}{M^2} - \frac{t}{M} < \frac{t}{2M} - \frac{t}{M} = -\frac{t}{2M}$ olur. Her iki durumda da üs en çok $-\min(t^2/(4V), t/(2M))$'dir.

İkinci sınır için birinciyi, $a_i \ne 0$ olan $a_iX_i$ değişkenlerine ve $-a_iX_i$ değişkenlerine uygulayın. Bunların normları en çok $|a_i|K$'dir.
:::

İki terim $t = 2V/M$ noktasında eşittir. Bu değer, aynı $K$ normuna sahip $n$ terim için $2nK$'dir. Her terimin varyansı $K^2$ mertebesindeyse çan, yaklaşık $\sqrt{n}$ standart sapmaya kadar uzanır. Moment üreten fonksiyon biliniyorsa doğrudan bir kestirim daha iyi sabitler verir.

::: example ex:sgv-chi-squared (Ki-kare dağılımı)
Bağımsız standart Gauss değişkenleriyle $Y = g_1^2 + \cdots + g_n^2$ olsun. O zaman $Y$, $n$ serbestlik dereceli ki-kare dağılımına sahiptir (@def:cl-chi-squared). Beklenen değeri $n$, varyansı $2n$'dir. $0 \le \lambda \le \frac{1}{4}$ için şu sağlanır:
$$ \log\mathbb{E}\big[e^{\lambda(g^2 - 1)}\big] = -\lambda - \frac{1}{2}\log(1 - 2\lambda) = \sum_{k \ge 2} \frac{(2\lambda)^k}{2k} \le \frac{1}{4}\sum_{k \ge 2}(2\lambda)^k = \frac{\lambda^2}{1 - 2\lambda} \le 2\lambda^2 . $$
Aynı üst sınır $-\frac{1}{4} \le \lambda < 0$ için de geçerlidir, çünkü orada seri en çok ilk terimi olan $\lambda^2$ kadardır. Böylece teoremin ispatı $K_i^2 = 2$ ve $M = 4$ ile işler ve şunu verir:
$$ \mathbb{P}(|Y - n| \ge t) \le 2\exp\Big(-\min\Big(\frac{t^2}{8n}, \frac{t}{8}\Big)\Big) . $$ {#eq:sgv-chi-squared}
Özel olarak $\mathbb{P}(|Y - n| \ge \delta n) \le 2e^{-\delta^2n/8}$ eşitsizliği $0 \le \delta \le 1$ için sağlanır.

$n = 100$ ve $t = 10$ için kesin kuyruk $0.232$, varyansı 200 olan Gauss kuyruğu $0.240$'a yakındır. $t = 100$ için bu iki sayı $1.2 \cdot 10^{-8}$ ve $7.7 \cdot 10^{-13}$'tür. @fig:sgv-two-regimes her iki rejimi de gösterir.
:::

::: figure fig:sgv-two-regimes {fig=p8-sgv-two-regimes width=1.0 panels=2}
İki rejim. (a) Bernstein eşitsizliğinin $\min(t^2/(4V), t/(2M))$ üssü, $V = 1$ ve $M = 1$ için (düz çizgi). Üs, $t = 2V/M = 2$ noktasına kadar parabolü, ondan sonra doğruyu izler; kesikli parçalar kullanılmaz. (b) 100 serbestlik dereceli ki-kare dağılımının $\mathbb{P}(Y \ge 100 + t)$ kuyruğu (noktalar), aynı varyanslı bir Gauss kuyruğu (kesikli çizgi) ve $\exp(-\min(t^2/800, t/8))$ sınırı (düz çizgi), logaritmik ölçekte.
:::

## Varyansı küçük olan sınırlı terimler

Sınırlı değişkenler için Hoeffding eşitsizliği varyansı kullanmaz ve seyrek görülen bir olay için çok şey kaybeder. Bernstein'ın ikinci teoremi, beklenen değerin yakınında varyansı kullanır, terimlerin sınırını ise yalnızca uzakta kullanır.

::: theorem thm:sgv-bernstein-bounded (Sınırlı terimler için Bernstein eşitsizliği) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ bağımsız, beklenen değerleri 0 ve hemen hemen kesin olarak $|X_i| \le M$ olsun. Ayrıca $\sigma^2 = \sum_i \mathbb{E}[X_i^2] > 0$ olsun. O zaman her $t \ge 0$ için şu sağlanır:
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{t^2}{2(\sigma^2 + Mt/3)}\Big) . $$ {#eq:sgv-bernstein-bounded}
:::

::: proof
$k \ge 2$ için $\mathbb{E}[X_i^k] \le M^{k-2}\,\mathbb{E}[X_i^2]$ ve $k! \ge 2 \cdot 3^{k-2}$ olur. $X_i$ sınırlı olduğundan seri düzgün yakınsar. Böylece $0 \le \lambda < 3/M$ için şunu buluruz:
$$ \mathbb{E}[e^{\lambda X_i}] = 1 + \sum_{k \ge 2} \frac{\lambda^k\,\mathbb{E}[X_i^k]}{k!} \le 1 + \frac{\lambda^2\,\mathbb{E}[X_i^2]}{2}\sum_{k \ge 2}\Big(\frac{\lambda M}{3}\Big)^{k-2} \le \exp\Big(\frac{\lambda^2\,\mathbb{E}[X_i^2]}{2(1 - \lambda M/3)}\Big) . $$
$D = \sigma^2 + Mt/3$ ve $\lambda = t/D$ olsun. O zaman $\lambda M/3 < 1$ ve $1 - \lambda M/3 = \sigma^2/D$ olur. Bu $n$ tane sınırı birbiriyle çarpın ve Chernoff sınırını kullanın. Üs en çok şu kadardır:
$$ \frac{\lambda^2\sigma^2}{2(1 - \lambda M/3)} - \lambda t = \frac{\lambda^2D}{2} - \lambda t = \frac{t^2}{2D} - \frac{t^2}{D} = -\frac{t^2}{2D} . $$
:::

Sınır, küçük $t$ için $e^{-t^2/(2\sigma^2)}$ değerine, büyük $t$ için $e^{-3t/(2M)}$ değerine yakındır. $-X_i$ için teorem, alt kuyruğu sınırlar.

::: check chk:sgv-bernstein
1. $X_i = \xi_i - 1$ olsun; burada $n$ tane $\xi_i$, beklenen değeri 1 olan bağımsız üstel değişkenlerdir. $\lVert X_i \rVert_{\psi_1} \le 4$ ile @eq:sgv-bernstein eşitsizliği hangi $t$ için $t/(2M)$ terimini kullanır?
2. Beklenen değeri 0, değerleri $[-1, 1]$ aralığında ve her birinin varyansı $0.01$ olan 10 000 bağımsız değişkenin toplamı: Hoeffding ve Bernstein sınırlarını $t = 50$ için karşılaştırın.
:::
