---
title: İstatistikte alt sınırlar
source: content/P5-information-theory/08-fano-converse/07-cnvs-minimax.md
source_hash: "3d3a5459"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir laboratuvarda 100 makine var. Her makine bir denemede, kendine özgü ve bilinmeyen bir olasılıkla bozuluyor ve her biri 1000 kez test ediliyor. Bu 100 olasılığı ne kadar iyi bilebiliriz? Doğal kestirim, her makine için bozulmaların sıklığını alır. Bütün verilere birlikte bakan akıllıca bir yöntem çok daha iyi olabilir mi?

Fano eşitsizliği zekice bir yolla cevap verir. Birbirinden uzak olan birkaç mümkün olasılık vektörü seçin. Bir kestirici her zaman gerçeğe yakın olsaydı, bu vektörlerden hangisinin gerçek olduğunu bize söylerdi. Ama veri bunun için yeterince bit taşımıyor olabilir.

Bir metrik uzayın, simetrik olan, üçgen eşitsizliğini sağlayan ve ancak ve ancak noktalar eşitse 0 olan bir $\rho$ uzaklığıyla birlikte bir $\Theta$ kümesi olduğunu hatırlayın. *Kestirici*, bütün verilerin kümesinden $\Theta$'ya bir $T$ fonksiyonudur.

::: theorem thm:cnvs-minimax (Fano yöntemi) {lean="none: not in Mathlib"}
$M \ge 2$ olmak üzere $\theta_1, \ldots, \theta_M$, bir $(\Theta, \rho)$ metrik uzayının, bütün $i \ne j$ için $\rho(\theta_i, \theta_j) \ge 2s$ olan noktaları olsun; burada $s > 0$'dır. $P_1, \ldots, P_M$ sonlu bir küme üzerinde dağılımlar olsun; $P_j$, gerçek $\theta_j$ ise $Z$ verisinin dağılımıdır. O zaman her $T$ kestiricisi şunu sağlar:
$$ \max_{1 \le j \le M} \mathbb{E}_j \big[ \rho(T(Z), \theta_j) \big] \ge s \, \Big( 1 - \frac{I + 1}{\log M} \Big) , $$ {#eq:cnvs-minimax}
burada $\mathbb{E}_j$, $Z$'nin dağılımı $P_j$ ise ortalamadır ve $I$, $Z$ ile düzgün dağılan bir indis arasındaki bilgidir. Ayrıca
$$ I \le \frac1{M^2} \sum_{i=1}^M \sum_{j=1}^M D(P_i \,\Vert\, P_j) . $$ {#eq:cnvs-pairs}
:::

::: proof
$J$ indisi $\{1, \ldots, M\}$ üzerinde düzgün dağılsın ve $J = j$ verildiğinde $Z$'nin dağılımı $P_j$ olsun. Kestiriciyi $J$'nin bir tahminine dönüştürürüz. $\hat J$, $T(Z)$'ye en yakın $\theta_i$ noktasının indisi, birkaç tane varsa böyle indislerin en küçüğü olsun.

*Yanlış bir tahmin pahalıdır.* $\rho(T(Z), \theta_j) < s$ olduğunu varsayalım. $i \ne j$ için üçgen eşitsizliği $\rho(T(Z), \theta_i) \ge 2s - \rho(T(Z), \theta_j) > s$ verir. Demek ki $\theta_j$ tek en yakın noktadır ve $\hat J = j$'dir. Başka bir deyişle $\hat J \ne j$ ise $\rho(T(Z), \theta_j) \ge s$'dir. @thm:markov-inequality gereğince
$$ \mathbb{E}_j \big[ \rho(T(Z), \theta_j) \big] \ge s \, P_j(\hat J \ne j) . $$

*Birçok tahmin yanlıştır.* $M$ ortalamanın en büyüğü en az bunların ortalaması kadardır. Bu, en az $s \cdot \mathbb{P}(\hat J \ne J)$'dir ve $J \to Z \to \hat J$ için @cor:cnvs-uniform-guess, @eq:cnvs-minimax eşitsizliğini verir.

*$I$ için sınır.* $\bar P = \frac1M \sum_i P_i$, $Z$'nin dağılımı olsun. @eq:mutu-mean-divergence gereğince $I = \frac1M \sum_j D(P_j \,\Vert\, \bar P)$'dir. Iraksama ikinci dağılıma göre dışbükeydir ($p_1 = p_2$ ile, $M - 1$ kez kullanılan @thm:mutu-jointly-convex), bu yüzden $D(P_j \,\Vert\, \bar P) \le \frac1M \sum_i D(P_j \,\Vert\, P_i)$'dir.
:::

Fano eşitsizliğinin bu kullanımı **Fano yöntemi** (Fano's method) olarak bilinir. @eq:cnvs-minimax eşitsizliğinin sol tarafı en kötü durumla ilgilidir. Öyle olmak zorundadır, çünkü $T = \theta_1$ sabit kestiricisi, gerçek rastlantıyla $\theta_1$ ise kusursuzdur.

@fig:cnvs-packing çatışmayı gösteriyor. Yanlış bir tahminin büyük bir $s$ uzaklığına mal olması için noktalar birbirinden uzak olmalıdır. $\log M$'nin büyük olması için sayıları çok olmalıdır. Ama verinin az şey söylemesi için dağılımları birbirine yakın olmalıdır.

::: figure fig:cnvs-packing {fig=p5-cnvs-packing width=1.0}
$s$ yarıçaplı diskleriyle ayrık duran noktalar. İki noktanın uzaklığı en az $2s$'dir. $T$ kestirimi bir noktanın diskinin içindeyse bu nokta tek en yakın noktadır. Bütün disklerin dışındaki bir kestirimin gerçek noktaya uzaklığı en az $s$'dir.
:::

## Birçok para

Yöntemi, bilinmeyen $\theta = (\theta_1, \ldots, \theta_d)$ olasılıkları olan $d$ madenî para için kullanıyoruz. Her para $n$ kez atılır ve bütün atışlar bağımsızdır. Bir kestirimin hatası paralar üzerinden toplamdır: $\rho(T, \theta) = \sum_i |T_i - \theta_i|$.

Önce birçok noktaya ihtiyacımız var. Bileşenleri $1$ ve $-1$ olan iki vektör $\frac d4$'ten çok yerde farklıysa onlara *birbirinden uzak* deyin.

::: lemma lem:cnvs-sign-vectors (Birbirinden uzak birçok vektör) {lean="none: not in Mathlib"}
Her $d \ge 1$ için $\{-1, 1\}^d$ içinde, herhangi ikisi birbirinden uzak olan en az $e^{d/8}$ vektör vardır.
:::

::: proof
Bir $v$ vektörü sabitleyin ve $u$'yu $2^d$ vektörden düzgün dağılımla seçin. $u$ ile $v$'nin farklı olduğu yerlerin $S$ sayısı, ortalaması $\frac d2$ olan $d$ bağımsız hilesiz bitin toplamıdır. @thm:hoeffding gereğince $\mathbb{P}(S \le \frac d4) \le e^{-2 (d/4)^2 / d} = e^{-d/8}$'dir. Demek ki en çok $2^d e^{-d/8}$ vektör $v$'den uzak değildir ve $v$'nin kendisi bunlardan biridir.

Şimdi açgözlü biçimde seçin. Herhangi bir vektör alın, ondan uzak olmayan bütün vektörleri çıkarın ve geri kalanlarla tekrarlayın. Her adım en çok $2^d e^{-d/8}$ vektör çıkarır, dolayısıyla en az $e^{d/8}$ adım vardır.
:::

::: example ex:cnvs-coins ($d$ bilinmeyen olasılığın bedeli)
*Dağılımlar.* Lemmadan $M \ge e^{d/8}$ tane $v$ vektörü ve bir $0 < \eta < \frac12$ sayısı alın. İndisi $v$ olan paraların olasılıkları $\frac12 + \eta v_i$'dir. Böyle iki nokta $\frac d4$'ten çok yerde $2\eta$ kadar farklıdır, bu yüzden uzaklıkları $\frac{\eta d}2$'den büyüktür ve $s = \frac{\eta d}4$ alabiliriz.

*Bilgi.* $Z$ verisi $nd$ bittir, bu yüzden $H(Z) \le nd$'dir. $v$ verildiğinde bunlar, her birinin entropisi $h(\frac12 + \eta)$ olan $nd$ bağımsız bittir. Demek ki
$$ I \le nd \, \big( 1 - h(\tfrac12 + \eta) \big) \le 4 \eta^2 nd \log e . $$ {#eq:cnvs-coins-information}
Son adım için $1 - h(\frac12 + \eta)$'nın, $p = (\frac12 + \eta, \frac12 - \eta)$ dağılımı altında $\log (2 p(z))$'nin ortalaması olduğuna dikkat edin. @thm:jensen gereğince bu en çok $\log \sum_z 2 p(z)^2 = \log (1 + 4 \eta^2)$'dir ve $\ln (1 + u) \le u$'dur.

*$\eta$'nın seçimi.* $\eta = \frac1{8 \sqrt n}$ olsun. O zaman $I \le \frac d{16} \log e$ ve $\log M \ge \frac d8 \log e$'dir. Demek ki
$$ \frac{I + 1}{\log M} \le \frac12 + \frac8{d \log e} \le \frac34 \qquad \text{şu durumda: } d \ge 23 . $$
@thm:cnvs-minimax gereğince her kestirici için, şunu sağlayan $\theta$ olasılıkları vardır:
$$ \mathbb{E}_\theta \Big[ \sum_{i=1}^d |T_i - \theta_i| \Big] \ge \frac{\eta d}4 \cdot \frac14 = \frac1{128} \cdot \frac d{\sqrt n} \qquad (d \ge 23, \ n \ge 1) . $$ {#eq:cnvs-coins}
:::

Sıklıklar, hatası en çok $\frac d{2 \sqrt n}$ olan bir kestiricidir. Gerçekten, bir sıklığın varyansı $\frac{\theta_i (1 - \theta_i)}n \le \frac1{4n}$'dir ve @thm:jensen gereğince $\theta_i$'den ortalama uzaklığı en çok bunun kareköküdür. Demek ki, bütün $d \ge 23$ ve bütün $n$ için, en kötü durumda hiçbir yöntem sıklıkları 64'ten büyük bir çarpanla geçemez. Hata $\frac d{\sqrt n}$ mertebesindedir ve hiçbir fikir bu mertebeyi değiştiremez.

$d = 100$ ve $n = 1000$ için sıklıkların hatası en çok 1.58'dir ve @eq:cnvs-coins en az 0.0247 verir. Son adımlarda bir şeyler kaybettik. Teoremin kendisi, $M \ge 268\,338$ vektörle, @eq:cnvs-coins-information içindeki birinci sınırla ve $\eta = 0.0044$ ile 0.0698 verir. Bu yöntemin sabiti zayıftır, ama $d$ ve $n$'ye göre mertebe doğrudur.

Az sayıda para için yöntem hiçbir şey söylemez. Lemmanın vaat ettiği vektör sayısı için $\log M = \frac d8 \log e$'dir ve bu, $d \le 5$ için 1'in altındadır. O zaman @eq:cnvs-minimax eşitsizliğinin sağ tarafı negatiftir. Tek bir para için iki dağılımı karşılaştırmak daha iyidir.

::: check chk:cnvs-minimax
1. $M = 1024$ noktanın ikişer ikişer uzaklıkları en az 0.2 ve $I = 4$ bit olsun. Hangi alt sınırı elde edersiniz?
2. Bütün $P_j$ dağılımları eşitse @thm:cnvs-minimax ne söyler? Hiçbir kestiricinin neden daha iyisini yapamayacağını teoremi kullanmadan açıklayın.
3. @ex:cnvs-coins içinde her para 4 kat sık atılıyor. Alt sınır nasıl değişir?
:::
