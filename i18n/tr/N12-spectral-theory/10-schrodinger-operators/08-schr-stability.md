---
title: "Tek bir atomun kararlılığı"
source: content/N12-spectral-theory/10-schrodinger-operators/08-schr-stability.md
source_hash: "16771ecf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-Z/|x|$ alanındaki klasik bir elektron, enerjisinin hiçbir alt sınırı olmadan, çekirdeğe düşebilir. Kuantum enerjisinin bir alt sınırı vardır. @prop:schr-ground-state ve @sec:schr-hydrogen kısmının sonundaki ölçekleme gereğince
$$ -\Delta - \frac{Z}{|x|} \ge -\frac{Z^2}{4} \qquad \text{şu değerler için: } Z > 0 , $$ {#eq:schr-stability}
ve eşitlik $e^{-Z|x|/2}$ temel durumunda sağlanır. Yarıçapı $R$ olan bir yuvara sıkıştırılan $f$'nin kinetik enerjisi $1/R^2$ büyüklüğündedir ve küçük $R$ için bu, $Z/R$ potansiyel enerjisini yener: tek bir atomun kararlılığı budur.

Kato'nun yöntemi, gerçek $V_1 \in L^2(\mathbb{R}^3)$ ve $V_2 \in L^\infty(\mathbb{R}^3)$ ile her $V = V_1 + V_2$ için bir sınır verir, ama keskin bir sınır değil. $N = \lVert V_1 \rVert_2$ ve $0 < \alpha < 1$ olsun. @eq:krel-kato-bound içinde $a = \alpha/N$ ile, $V$, göreli sınırı $\alpha$ ve sabiti $b = N^4/(64\pi^2 \alpha^3) + \lVert V_2 \rVert_\infty$ olmak üzere $(-\Delta)$-sınırlıdır. @thm:krel-kato-rellich teoreminin 3. maddesi, $-\Delta \ge 0$ ile, şunu verir:
$$ -\Delta + V \ge -\frac{1}{1 - \alpha} \Big( \frac{N^4}{64 \pi^2 \alpha^3} + \lVert V_2 \rVert_\infty \Big) . $$ {#eq:schr-explicit-bound}

::: example ex:schr-growing-charge ($Z$ büyürken temel durum)
$R$ yarıçapında bölünen $V = -Z/|x|$ için $N^2 = 4\pi Z^2 R$ ve $\lVert V_2 \rVert_\infty = Z/R$'dir, dolayısıyla $N^4/(64\pi^2) = Z^4 R^2/4$'tür. $R = 1$ ve $\alpha = \frac12$ ile @eq:schr-explicit-bound, $-4Z^4 - 2Z$ verir; bu, $Z = 1$ için @ex:krel-hydrogen örneğindeki $-6$ sınırıdır. Spektrumun gerçek alt ucu $-Z^2/4$, $Z = 1, 2, 3, 10$ için $-0.25, -1, -2.25, -25$'tir, $-4Z^4 - 2Z$ ise $-6, -68, -330, -40\,020$'dir. Sınırın $Z$'ye göre mertebesi yanlıştır, çünkü sabit bir yarıçapta bölmek temel durumun $1/Z$ ölçeğini göz ardı eder. $R = 1/Z$ ve $\alpha = \frac12$ ile sınır $-2(2Z^2 + Z^2) = -6Z^2$'dir, yani mertebesi doğrudur. Hiçbir bölme, gerçek alt ucun $Z^2$ mertebesinden daha iyisini veremez.
:::

@eq:schr-explicit-bound sınırı en küçük özdeğeri denetler. Lieb ve Thirring'in eşitsizliği [@liebthirring1975] hepsini birden denetler. Öyle bir $L$ sabiti vardır ki $V \in L^2 + L^\infty$ olan ve negatif kısmı $V_- = \max(-V, 0) \in L^{5/2}(\mathbb{R}^3)$ olan her gerçek $V$ için, $-\Delta + V$'nin katlılıklarına göre yinelenen $E_1 \le E_2 \le \cdots$ negatif özdeğerleri şunu sağlar:
$$ \sum_j |E_j| \le L \int_{\mathbb{R}^3} V_-(x)^{5/2} \, dx . $$ {#eq:schr-lieb-thirring}
Hidrojen için iki taraf da sonsuzdur: $\sum_n n^2 \cdot \frac{1}{4n^2} = \infty$'dur ve $|x|^{-5/2}$ sonsuzda integrallenebilir değildir. $\frac52$ üssünü @prop:ston-dilation içindeki ölçekleme zorunlu kılar. Maddenin kararlılığını ilk olarak Dyson ve Lenard ispatladı. Lieb ve Thirring, eşitsizliğin dual bir biçimiyle, fermiyonlar için bir kinetik enerji sınırıyla, kısa bir ispat verdi. Bu ispat, $N$ elektronun ve yükleri sınırlı $K$ çekirdeğin enerjisinin en az $-C(N + K)$ olduğunu gösterir. Bunu, planlanan C39 Kuantum Çok Cisim Sistemleri cildi ele alır; [@liebseiringer2010, Bölüm 4] eşitsizliği ispatlar.

::: check chk:schr-stability
1. @eq:schr-stability eşitsizliğini kullanarak, sabit tutulan bir $y \in \mathbb{R}^3$ için $-\Delta - 1/|x| - 1/|x - y|$'nin bir alt sınırını bulun.
2. Hangi $\beta > 0$ değerleri için $\int_{|x| > 1} |x|^{-5\beta/2} \, dx$ sonludur, dolayısıyla $0$'ın yakınında kesilmiş $-|x|^{-\beta}$ potansiyeli @eq:schr-lieb-thirring koşulunu sonsuzda sağlar?
:::
