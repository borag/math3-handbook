---
title: Minimaks kuralları hesaplamak
source: content/P7-mathematical-statistics/02-decision-theory/09-dcsn-computing.md
source_hash: "8af75163"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dcsn-minimax-finite teoreminin ispatı en elverişsiz önseli bulmaz. Bu kısım onu tekrarlanan bir oyunla hesaplar.

## Tekrarlı oyun

$k \ge 2$ olmak üzere $\Theta = \{\theta_1, \ldots, \theta_k\}$ olsun, $\delta_1, \ldots, \delta_J$ sonlu sayıda kural olsun ve bütün $R(\theta_i, \delta_j)$ riskleri $[0, 1]$ içinde olsun. Oyunculardan biri bir önsel tutar ve risklerin büyük olduğu parametrelere üstel çarpanlarla daha çok ağırlık verir [@arorahazankale2012]. Öteki oyuncu her önsele en iyi bir kuralla karşılık verir.

::: algorithm alg:dcsn-least-favorable (Çarpımsal ağırlıklarla en elverişsiz bir önsel)
Girdi: $R(\theta_i, \delta_j)$ riskleri, $N$ tur sayısı. Çıktı: bir $\bar\pi$ önseli, rastgeleleştirilmiş bir $\bar\delta$ kuralı ve $V_- \le V_+$ sınırları.

1. $\eta = \sqrt{8 \ln k/N}$ ve $i = 1, \ldots, k$ için $G_i = 0$ olsun.
2. Her $t = 1, \ldots, N$ turunda $\pi^{(t)}_i = e^{\eta G_i} / \sum_l e^{\eta G_l}$ olsun. $\pi^{(t)}$ önseli için Bayes riski en küçük olan bir $\delta_{j_t}$ kuralı bulun. Her $i$ için $G_i$'ye $R(\theta_i, \delta_{j_t})$ ekleyin.
3. $\bar\pi = \frac1N \sum_t \pi^{(t)}$ olsun. $\bar\delta$, $\delta_j$ kuralını $\frac1N \, \lvert \{t : j_t = j\} \rvert$ olasılıkla seçsin.
4. $V_- = \min_j r(\bar\pi, \delta_j)$ ve $V_+ = \max_i R(\theta_i, \bar\delta) = \max_i \frac{G_i}{N}$ değerlerini döndürün.
:::

```go file=examples/P7/risk/risk.go region=play
for range rounds {
    p := weights(total, eta)
    j := best(risk, p)
    share[j] += 1 / n
    for i := range p {
        prior[i] += p[i] / n
        total[i] += risk[j][i]
    }
}
```

::: proposition prop:dcsn-play (N turdan sonraki fark) {lean="none: Mathlib has Hoeffding's lemma, but no repeated games"}
$V$, $\delta_1, \ldots, \delta_J$ kurallarının rastgeleleştirilmiş karışımlarının en büyük risklerinin en küçüğü olsun. @alg:dcsn-least-favorable içindeki sayılar şunu sağlar:
$$ V_- \le V \le V_+ \le V_- + \sqrt{\frac{\ln k}{2N}} . $$ {#eq:dcsn-gap}
:::

::: proof
Bir karışımın en büyük riski, en az $\bar\pi$ için Bayes riski kadardır ve bu da en az $V_-$'dir. $\bar\delta$ kuralı, en büyük riski $V_+$ olan bir karışımdır. Bu, ilk iki eşitsizliği ispatlar.

$G_i^{(t)}$, $G_i$'nin $t$ turdan sonraki değeri olsun ve $W_t = \sum_i e^{\eta G_i^{(t)}}$ olsun. O zaman $W_0 = k$ ve $W_t/W_{t - 1} = \sum_i \pi^{(t)}_i e^{\eta R(\theta_i, \delta_{j_t})}$'dir. Bu, değerleri $[0, 1]$'de ve ortalaması $\rho_t = r(\pi^{(t)}, \delta_{j_t})$ olan bir $Y$ değişkeni için $e^{\eta Y}$'nin ortalamasıdır. $Y - \rho_t$ için @lem:lln-hoeffding-lemma gereğince bu, en çok $e^{\eta \rho_t + \eta^2/8}$'dir. Bütün turlar üzerinden çarpın ve $W_N \ge e^{\eta N V_+}$ eşitsizliğini kullanın:
$$ \eta N V_+ \le \ln k + \eta \sum_{t = 1}^N \rho_t + \frac{\eta^2 N}{8} . $$
$\delta_{j_t}$, $\pi^{(t)}$ için en iyi bir kural olduğundan her $j$ için $\rho_t \le r(\pi^{(t)}, \delta_j)$'dir. $t$ üzerinden ortalama, her $j$ için $\frac1N \sum_t \rho_t \le r(\bar\pi, \delta_j)$ verir, dolayısıyla bu ortalama en çok $V_-$'dir. Buradan $V_+ \le V_- + \frac{\ln k}{\eta N} + \frac{\eta}{8}$ çıkar. Seçilen $\eta$ için iki terim de $\sqrt{\ln k/(8N)}$'dir.
:::

Olasılıkları $\frac12$ ve $\frac34$ olan paralar ve üç atışın rastgeleleştirilmemiş $16$ testi için $N = 100\,000$ tur $V_- = 0.3382$ ve $V_+ = 0.3383$ verir. Kesin değer $\frac{23}{68} = 0.33824$'tür. Önsel $\bar\pi = (0.529, 0.471)$'dir. Paylar, @ex:dcsn-coin içindeki gibi, $m = 3$ için $0.431$ ve $m = 2$ için $0.569$'dur. Fark için @eq:dcsn-gap sınırı $0.0019$'dur. Kesin cevaplar için bir doğrusal program çözülür.

## Bir aralıkta normal bir ortalama

$X$'in dağılımı $N(\theta, 1)$ olsun; $\theta$'nın $[-m, m]$ içinde olduğu bilinsin ve kayıp kare hata olsun.

$m$ ve $-m$ noktalarının her birinde kütlesi $\frac12$ olan önseli alın. Olabilirlikler $e^{mx}$ ve $e^{-mx}$ ile orantılıdır, dolayısıyla sonsal ortalama $\delta_m(x) = m \tanh(mx)$'tir. Riski iki uçta aynıdır. Aralığın içinde daha büyük değilse $\delta_m$, @thm:dcsn-minimax gereğince minimakstır. Riski sayısal integrasyonla hesaplıyoruz.

| $m$ | $\delta_m$'nin $\pm m$ noktasındaki riski | $\delta_m$'nin $0$ noktasındaki riski | en iyi $cX$ kuralı | $\delta_m$'nin en büyük riski |
| --- | --- | --- | --- | --- |
| $0.5$ | $0.1990$ | $0.0434$ | $0.2000$ | uçlarda |
| $1$ | $0.4496$ | $0.3943$ | $0.5000$ | uçlarda |
| $1.5$ | $0.4438$ | $1.2165$ | $0.6923$ | $0$ noktasında |

$cX$ kuralının riski $c^2 + (1 - c)^2 \theta^2$'dir. Bunun $[-m, m]$ üzerindeki en büyük değeri $c = \frac{m^2}{1 + m^2}$ için en küçüktür ve o zaman dördüncü sütundaki $\frac{m^2}{1 + m^2}$'dir. George Casella ve William Strawderman, $m_0 \approx 1.0567$ olmak üzere $m \le m_0$ için $\delta_m$'nin minimaks olduğunu ispatladı [@casellastrawderman1981]. $m = 1.5$ için $0$ noktasındaki risk, $X$'in kendi riskinden bile büyüktür (@fig:dcsn-bounded-mean). @exr:dcsn-three-points içinde, $0$'da üçüncü bir noktası olan bir önsel $0.556$'ya yakın bir minimaks değer verir.

::: figure fig:dcsn-bounded-mean {fig=p7-dcsn-bounded-mean width=1.0 panels=2}
(a) $m = 0.5$, $1$ ve $1.5$ için $m \tanh(mx)$ kuralları. Noktalı doğru $x$ kuralıdır. (b) $\lvert \theta \rvert \le m$ için riskleri. $m = 0.5$ ve $m = 1$ için risk aralığın uçlarında en büyüktür (noktalar). $m = 1.5$ için $0$ noktasında en büyüktür.
:::

::: check chk:dcsn-computing
1. $k = 2$ ise ve farkın en çok $0.001$ olması gerekiyorsa @eq:dcsn-gap kaç tur ister?
2. Bir problemin riskleri $[0, 5]$ içindedir. @alg:dcsn-least-favorable nasıl kullanılır ve fark için sınır nedir?
3. $\lvert \delta_m(x) \rvert < m$ olduğunu ve $x \to 0$ iken $\delta_m(x)/x \to m^2$ olduğunu gösterin. Bunu küçük $m$ için en iyi $cX$ kuralıyla karşılaştırın.
:::
