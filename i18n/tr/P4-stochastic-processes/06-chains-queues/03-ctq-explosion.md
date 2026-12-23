---
title: "Patlama"
source: content/P4-stochastic-processes/06-chains-queues/03-ctq-explosion.md
source_hash: "1d0cec58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'teki kalma süresinin ortalaması $1 / q(x)$'tir. $\zeta$'yı bu ortalamaların sıçrama zinciri boyunca toplamıyla karşılaştırırız ve $1/0 = \infty$ alırız.

::: theorem thm:ctq-explosion (Patlama ve sıçrama zinciri) {lean="none: the criterion that the sum of the inverse jump rates is infinite needs the Laplace transform of the holding times, which is not in Lean yet"}
$R = \sum_{n=0}^{\infty} 1 / q(Y_n)$ olsun. Her başlangıç dağılımı için $\{\zeta < \infty\}$ ve $\{R < \infty\}$ olaylarının farkı sıfır ölçülü bir kümedir. Dolayısıyla zincir ancak ve ancak pozitif olasılıkla $R < \infty$ ise pozitif olasılıkla patlar.
:::

::: proof
Sıçrama zincirinin $(y_n)$ yolunu sabitleyin. $E_n = q(Y_{n-1}) S_n$ saatleri sıçrama zincirinden bağımsızdır. Dolayısıyla, yol verildiğinde, $\zeta$, dağılımları $\operatorname{Exp}(q(y_{n-1}))$ olan bağımsız $S_n$ değişkenlerinin toplamıdır. Fubini teoremi gereğince, sabit tutulan her yol için, $R < \infty$ ise hemen hemen kesin olarak $\zeta < \infty$ ve $R = \infty$ ise hemen hemen kesin olarak $\zeta = \infty$ olduğunu göstermek yeter.

$R < \infty$ olsun. Monoton yakınsaklık gereğince $\zeta$'nın ortalaması $\sum_n 1/q(y_{n-1}) = R$'dir, dolayısıyla hemen hemen kesin olarak $\zeta < \infty$'dur.

$R = \infty$ olsun. $q(y_n) = 0$ olan bir terim varsa $\zeta = \infty$'dur. Aksi hâlde $\operatorname{Exp}(q)$ dağılımlı bir değişken için $\mathbb{E}[e^{-S}] = q/(q+1) = (1 + 1/q)^{-1}$'dir. Bağımsızlık ve baskın yakınsaklık gereğince
$$ \mathbb{E}[e^{-\zeta}] = \prod_{n=0}^{\infty} \Big( 1 + \frac{1}{q(y_n)} \Big)^{-1} \le \Big( 1 + \sum_{n=0}^{\infty} \frac{1}{q(y_n)} \Big)^{-1} = 0 , $$
çünkü $a_n \ge 0$ olan $1 + a_n$ çarpanlarının çarpımı en az $1 + \sum_n a_n$'dir. Demek ki hemen hemen kesin olarak $e^{-\zeta} = 0$'dır.
:::

::: proposition prop:ctq-nonexplosion (Patlamayı önleyen koşullar) {lean="none: the proof rests on the explosion criterion through the jump chain, which is not in Lean yet"}
$x$'ten başlayan zincir, şu hâllerin her birinde hemen hemen kesin olarak patlamaz:

1. hızlar sınırlıdır, yani $\sup_y q(y) < \infty$'dur; özel olarak $S$ sonlu olduğunda böyledir;
2. $x$ durumu sıçrama zinciri için kalıcıdır.
:::

::: proof
Birinci hâlde $R$'nin her terimi en az $1 / \sup_y q(y) > 0$'dır, dolayısıyla $R = \infty$'dur. İkinci hâlde sıçrama zinciri $x$'i hemen hemen kesin olarak sonsuz kez ziyaret eder, dolayısıyla $R$'nin $1/q(x)$'e eşit sonsuz sayıda terimi vardır. Yine $R = \infty$'dur. Şimdi @thm:ctq-explosion teoremini kullanın.
:::

Destek hattındaki arayanların sayısının hızları en çok $\lambda + 3 \mu$'dür, dolayısıyla bu zincir patlayamaz.

::: example ex:ctq-births (n hızıyla ve n kare hızıyla doğumlar)
$1$'den başlayan Yule süreci için $R = \sum_n 1/n = \infty$'dur, dolayısıyla süreç patlamaz. $n^2$ doğum hızları için $R = \sum_n 1/n^2 = \pi^2 / 6$'dır. Bu zincir hemen hemen kesin olarak patlar (@fig:ctq-explosion) ve $\mathbb{E}_1[\zeta] = \pi^2/6 \approx 1.645$'tir. $1$ tohumuyla, $1000$ durumuna kadar giden $4000$ yolluk bir çalıştırmada son sıçrama zamanının ortalaması $1.623$ oldu ve yolların $0.737$ oranındaki kısmı $2$ anından önce bitti.
:::

::: figure fig:ctq-explosion {fig=p4-ctq-explosion width=1.0}
$n^2$ hızlı saf doğum zincirinin $1$'den başlayan, simüle edilmiş sekiz yolu, numpy tohumu $5$ ile, logaritmik ölçekte. Her yol, noktalı bir çizgiyle işaretlenen kendi patlama zamanında sonsuza gider. Sekiz yolun altısı, gri çizginin işaretlediği $2$ anından önce patlar.
:::

$1$'den başlayan Yule sürecindeki $N_t$ sayısı, ortalaması $e^t$ olan bir geometrik dağılıma sahiptir (@exr:ctq-yule-geometric). Yolları, rastgele bir çarpanla, $e^t$ gibi büyür.

::: proposition prop:ctq-yule (Yule sürecinin büyümesi) {lean="none: the law of the Yule process needs the forward equations, which are not in Lean yet"}
$N$, hızı $1$ olan ve $1$'den başlayan Yule süreci olsun. O zaman $t \to \infty$ iken hemen hemen kesin olarak $e^{-t} N_t \to W$'dir; burada $W \sim \operatorname{Exp}(1)$'dir.
:::

İspat @exr:ctq-yule-limit alıştırmasıdır. Rastgele $W$ çarpanını ilk birkaç doğum belirler. Ondan sonra çok sayıdaki birey, rastgeleliği ortalama alarak giderir (@fig:ctq-yule).

::: figure fig:ctq-yule {fig=p4-ctq-yule width=1.0 panels=2}
$1$'den başlayan, simüle edilmiş altı Yule yolu, numpy tohumu $2$ ile. (a) Logaritmik ölçekte $N_t$ sayısı; $e^t$ ortalaması kesikli çizgidir. (b) Aynı yollar için $e^{-t} N_t$ oranı; bu oran rastgele bir limite oturur.
:::

Sıçrama zincirini izlemek güç olduğunda, patlamanın olmadığına bir test fonksiyonu karar verir. $V \ge 0$'ın, her sınırın altındaki değerleri yalnızca sonlu sayıda durumda aldığını ve bir $c > 0$ sabitiyle
$$ \sum_{y} q(x, y) V(y) \le c \, V(x) \quad \text{her bir durum için: } x \in S , $$ {#eq:ctq-drift-condition}
olduğunu varsayın. O zaman zincir patlamaz (@exr:ctq-explosion-drift). Bu, Bölüm 3'ün sürüklenme koşullarının sürekli zamandaki biçimidir.

::: check chk:ctq-explosion
1. $b_n = n^{3/2}$ olan saf doğum zinciri patlar mı? Ya $b_n = 5n + 7$ olan?
2. Bir yolunun patlamama olasılığı pozitif olan, patlamalı bir zincir verin.
3. İndirgenemez bir zincirin sıçrama zinciri kalıcı, hızları sınırsızdır. Bu zincir patlayabilir mi?
:::
