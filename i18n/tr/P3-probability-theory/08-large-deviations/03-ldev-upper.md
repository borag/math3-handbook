---
title: Cramér üst sınırı
source: content/P3-probability-theory/08-large-deviations/03-ldev-upper.md
source_hash: "8df5ea9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1'deki Chernoff sınırı, moment üreten fonksiyonu sonlu olan her dağılım için geçerlidir. @def:ldev-rate içindeki oran fonksiyonuyla düzgün bir biçim alır ve yarı doğrulardan bütün kapalı kümelere genişler.

## Bir zar

$S_n$, $n$ hilesiz zarın toplamı olsun; ortalaması $3.5n$'dir. Zarların ortalamasının $4$ ya da daha fazla olması ne kadar olasıdır? Go fonksiyonu `DieTail`, her seferinde bir zar ekleyerek $S_n$ dağılımını kesin olarak hesaplar ve kuyruğunu toplar. Zarın $4$'teki oranı $I(4) = 0.043253$'tür; bunu @sec:ldev-sanov içinde hesaplıyoruz ve orada bir göreli entropi olarak çıkıyor.

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| $\mathbb{P}(S_n \ge 4n)$ | $0.20497$ | $0.0018230$ | $7.7042 \times 10^{-21}$ |
| $e^{-n I(4)}$ | $0.64886$ | $0.013229$ | $1.6420 \times 10^{-19}$ |
| $-\frac1n \log \mathbb{P}(S_n \ge 4n)$ | $0.1585$ | $0.0631$ | $0.0463$ |

Her sütunda sınır kesin değerin üstündedir ve son satırdaki üs, $0.043253$'e yukarıdan yaklaşır. Sonraki teorem, ilk olguyu bütün $n$ ve bütün dağılımlar için ispatlar.

## Her n için sınır

::: theorem thm:ldev-upper (Cramér üst sınırı)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun; kümülant üreten fonksiyonu $\Lambda$ olsun, $0$ noktası $D_\Lambda$ kümesinin içinde olsun, ortalaması $m$ ve oran fonksiyonu $I$ olsun. $S_n = X_1 + \cdots + X_n$ olsun. Her $n \ge 1$ için:

1. Her $x \ge m$ için $\mathbb{P}(S_n \ge nx) \le e^{-n I(x)}$;
2. Her $x \le m$ için $\mathbb{P}(S_n \le nx) \le e^{-n I(x)}$;
3. Her kapalı $F \subseteq \mathbb{R}$ kümesi için $\mathbb{P}(S_n / n \in F) \le 2 e^{-n I(F)}$; burada $I(F) = \inf_{x \in F} I(x)$.
:::

::: proof
1. Chernoff sınırına (@thm:chernoff-bound) göre her $\theta \ge 0$ için
$$ \mathbb{P}(S_n \ge nx) \le e^{-n\theta x} \, \mathbb{E}[e^{\theta X_1}]^n = e^{-n(\theta x - \Lambda(\theta))} . $$
Sağ tarafın $\theta \ge 0$ üzerindeki infimumunu alın. @prop:ldev-rate-properties önermesinin 3. maddesine göre $x \ge m$ için $\sup_{\theta \ge 0} (\theta x - \Lambda(\theta)) = I(x)$'tir.
2. $-X_i$ değişkenlerinin kümülant üreten fonksiyonu $\theta \mapsto \Lambda(-\theta)$, ortalaması $-m$ ve oran fonksiyonu $x \mapsto I(-x)$'tir. 1. maddeyi bunlara $-x \ge -m$ noktasında uygulayın.
3. $m \in F$ ise $I(F) = I(m) = 0$ olur ve $2$ sınırı geçerlidir. Değilse açık küme $\mathbb{R} \setminus F$, $m$ noktasını içerir. $x_+ = \inf (F \cap [m, \infty))$ ve $x_- = \sup (F \cap (-\infty, m])$ olsun; küme boşsa $x_+ = \infty$ ya da $x_- = -\infty$ alın. $F$ kapalı olduğundan, $x_+$ ve $x_-$ sonlu olduklarında $F$ içindedir ve $F \subseteq (-\infty, x_-] \cup [x_+, \infty)$ olur. 1. ve 2. maddelere göre
$$ \mathbb{P}(S_n / n \in F) \le \mathbb{P}(S_n \le n x_-) + \mathbb{P}(S_n \ge n x_+) \le e^{-n I(x_-)} + e^{-n I(x_+)} \le 2 e^{-n I(F)} , $$
burada ucu sonsuz olan terim $0$'dır.
:::

İspat kısadır ama bir limitten fazlasını verir: sınır her $n$ için geçerlidir; 1. ve 2. maddelerde sabit $1$, 3. maddede sabit $2$'dir. Yani bir program ya da bir istatistikçi bunu sonlu bir örneklem için güvence olarak kullanabilir. Zar için bu, $1000$ atışın ortalamasının $4$ ya da daha fazla olma olasılığının en çok $1.6 \times 10^{-19}$ olduğunu söyler.

3\. madde, @sec:ldev-cramer içindeki büyük sapmalar ilkesinin ihtiyaç duyduğu biçimdir. $\limsup_n \frac1n \log \mathbb{P}(S_n/n \in F) \le -I(F)$ olduğunu söyler. $I(F)$ oranını, $F$ içinde $I$ anlamında ortalamaya en yakın nokta belirler; $F$'nin diğer noktaları üssü değiştirmez.

## Daha zayıf bir oran olarak Hoeffding sınırı

$a \le X \le b$ olsun. Hoeffding lemması (@lem:lln-hoeffding-lemma), $X - m$ için $\Lambda(\theta) \le \theta m + \theta^2 (b - a)^2 / 8$ verir. Daha büyük bir $\Lambda$, @eq:ldev-rate içindeki supremumu küçültür, dolayısıyla
$$ I(x) \ge \sup_\theta \Big( \theta (x - m) - \frac{\theta^2 (b - a)^2}{8} \Big) = \frac{2 (x - m)^2}{(b - a)^2} . $$ {#eq:ldev-hoeffding-rate}
Hoeffding eşitsizliği (@thm:hoeffding), bu daha küçük oranla yazılmış Cramér sınırıdır. Dağılıma değil yalnızca $[a, b]$ aralığına ihtiyaç duyar; gücü buradadır. Hilesiz bir madenî para için iki oran neredeyse aynıdır: $2(0.1)^2 = 0.02$ ve $I(0.6) = 0.020136$. Tura olasılığı $0.1$ olan bir parada ise aynı değildir; bunu @exr:ldev-hoeffding-weak gösterir.

::: check chk:ldev-upper
1. Ortalaması $100$ olan Poisson dağılımlı $N$ için $\mathbb{P}(N \ge 200)$ olasılığını sınırlamak üzere @thm:ldev-upper teoreminin 1. maddesini Poisson oranıyla kullanın.
2. Zar için $F = (-\infty, 2] \cup [5, \infty)$ olsun. 3. maddenin ispatı hangi iki sayıyı, $x_-$ ve $x_+$'yı, kullanır?
3. Teorem 1. maddede neden $x \ge m$ ister? $x < m$ için Chernoff sınırı ne verir?
:::
