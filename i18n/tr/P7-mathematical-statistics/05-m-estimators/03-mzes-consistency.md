---
title: Tutarlılık
source: content/P7-mathematical-statistics/05-m-estimators/03-mzes-consistency.md
source_hash: "7b568972"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ölçüt, büyük sayılar yasası gereğince her noktada yakınsar. En yüksek noktası için daha fazlası gerekir (@fig:mzes-argmax).

## Düzgün yakınsaklık

::: theorem thm:mzes-argmax (En yüksek noktanın yakınsaklığı) {lean="none: Mathlib has convergence in measure, but no theorem on estimators"}
$M_n$, bir $(\Theta, d)$ metrik uzayı üzerinde rastgele fonksiyonlar, $M \colon \Theta \to \mathbb{R}$ bir fonksiyon ve $\theta_0 \in \Theta$ olsun. Olasılıkta $\sup_\theta \lvert M_n(\theta) - M(\theta) \rvert \to 0$ olduğunu ve $\theta_0$'ın $M$'nin *ayrılmış bir maksimumu* olduğunu, yani her $\varepsilon > 0$ için şunun sağlandığını varsayın:
$$ \sup \{ M(\theta) : d(\theta, \theta_0) \ge \varepsilon \} < M(\theta_0) . $$ {#eq:mzes-separated}
$M_n(\hat\theta_n) \ge M_n(\theta_0) - o_P(1)$ ise olasılıkta $\hat\theta_n \to \theta_0$ olur.
:::

Supremum ölçülebilir değilse, ölçülebilir bir üst sınırın olasılıkta $0$'a gitmesi yeterlidir.

::: proof
$\Delta_n = \sup_\theta \lvert M_n - M \rvert$ olsun ve $R_n \ge 0$ son koşuldaki hata olsun. O zaman şu sağlanır:
$$ M(\hat\theta_n) \ge M_n(\hat\theta_n) - \Delta_n \ge M_n(\theta_0) - R_n - \Delta_n \ge M(\theta_0) - R_n - 2 \Delta_n . $$
$\varepsilon > 0$ olsun ve $\eta > 0$, @eq:mzes-separated eşitsizliğinin iki tarafının farkı olsun. $d(\hat\theta_n, \theta_0) \ge \varepsilon$ ise $M(\hat\theta_n) \le M(\theta_0) - \eta$, dolayısıyla $R_n + 2 \Delta_n \ge \eta$ olur. Bunun olasılığı $0$'a gider.
:::

::: figure fig:mzes-argmax {fig=p7-mzes-argmax width=0.8}
$\theta_0 = 0$'da ayrılmış bir maksimumu olan bir $M$ limit fonksiyonu (kalın) ve $M$ çevresindeki bir bandın içinde üç $M_n$ fonksiyonu (ince). İşaretli noktalar $M_n$'lerin en yüksek noktalarıdır. Bunlar, bandın üst kenarının, alt kenarın en yüksek noktasından (yatay çizgi) yukarıda olduğu yerde bulunur.
:::

$\Theta$ kompakt ve $M$ üstten yarı sürekliyse, yani $\limsup_{\theta' \to \theta} M(\theta') \le M(\theta)$ ise, tek olan bir maksimum ayrılmıştır. Böyle bir fonksiyonun kompakt $\{d(\theta, \theta_0) \ge \varepsilon\}$ kümesi üzerinde bir en büyük değeri vardır ve bu değer $M(\theta_0)$'dan küçüktür. Kompakt olmayan bir kümede tek olan bir maksimum ayrılmış olmayabilir ve kestirici sonsuza kaçabilir (@exr:mzes-runaway).

## Wald teoremi

Hedeften uzakta $P_n m_\theta$'nın fazla büyük olmaması yeterlidir. Abraham Wald bunu en çok olabilirlik için kullandı [@wald1949].

::: theorem thm:mzes-wald (Kompakt bir küme üzerinde tutarlılık) {lean="none: Mathlib has no theorem on the consistency of estimators"}
$\Theta$ kompakt bir metrik uzay olsun. Şunları varsayın:

1. $P$'ye göre hemen hemen her $x$ için $\theta \mapsto m_\theta(x) \in [-\infty, \infty)$ dönüşümü üstten yarı süreklidir;
2. her $\theta$ ve her küçük $r > 0$ için $m_\theta^r = \sup \{ m_{\theta'} : d(\theta', \theta) < r \}$ fonksiyonu ölçülebilirdir ve pozitif kısmının $P$ altındaki ortalaması sonludur;
3. bir $\theta$ için $P m_\theta > -\infty$.

O zaman $\theta \mapsto P m_\theta$'nın maksimum noktalarının $\Theta_0$ kümesi kompakttır ve boş değildir. Bir $\theta_0 \in \Theta_0$ için $P_n m_{\hat\theta_n} \ge P_n m_{\theta_0} - o_P(1)$ ise olasılıkta $d(\hat\theta_n, \Theta_0) \to 0$ olur.
:::

Bu, **Wald'ın tutarlılık teoremi**dir (Wald's consistency theorem). $\theta \mapsto m_\theta(x)$ her $x$ için sürekliyse 2. koşuldaki supremum ölçülebilirdir, çünkü o zaman sayılabilir yoğun bir nokta kümesi aynı supremumu verir.

::: proof
*Limit fonksiyonu.* $M(\theta) = P m_\theta$ olsun. $r \to 0$ iken $m_\theta^r$ fonksiyonları, 1. koşul gereğince, hemen hemen kesin olarak azalarak $m_\theta$'ya yakınsar. Ortak, integrallenebilir bir üst sınırları vardır. Bu yüzden monoton yakınsaklıkla, limit $-\infty$ olsa da, $P m_\theta^r \to M(\theta)$ olur. $d(\theta', \theta) < r$ için $M(\theta') \le P m_\theta^r$'dir. Demek ki $M$ üstten yarı süreklidir ve bir en büyük $M_0$ değeri vardır. Bu değer, 2. ve 3. koşullar gereğince sonludur. $\Theta_0 = \{M \ge M_0\}$ kümesi kapalıdır.

*Hedeften uzakta.* $\varepsilon > 0$ ve $B = \{\theta : d(\theta, \Theta_0) \ge \varepsilon\}$ olsun. $B$ boşsa ispatlanacak bir şey yoktur. Her $\theta \in B$ için $M(\theta) < M_0$'dır, bu yüzden $P m_\theta^r < M_0$ olan bir $r > 0$ vardır. Bu yuvarların sonlu sayıda olanı kompakt $B$ kümesini örter. $f_1, \ldots, f_J$ bunların $m_\theta^r$ fonksiyonları olsun. O zaman her $\theta \in B$ için $P_n m_\theta \le \max_j P_n f_j$ olur. Yine monoton yakınsaklıkla, her $j$ için $P \max(f_j, -c) < M_0 - 2 \eta$ olacak biçimde $c$ ve $\eta > 0$ vardır. $\max(f_j, -c)$ fonksiyonları integrallenebilirdir. Büyük sayılar yasası gereğince, $1$'e giden bir olasılıkla $\max_j P_n f_j < M_0 - \eta$ olur.

*Sonuç.* $m_{\theta_0}$ fonksiyonu integrallenebilirdir, bu yüzden $P_n m_{\theta_0} \to M_0$ olur. Dolayısıyla $1$'e giden bir olasılıkla $P_n m_{\hat\theta_n} \ge M_0 - \eta$'dır ve böylece $P(\hat\theta_n \in B) \to 0$ olur.
:::

En çok olabilirlik için $P = P_{\theta_0}$ olsun. $\ln p_\theta$'nın ortalaması var olmayabilir. Bu yüzden $m_\theta = \ln (p_\theta / p_{\theta_0})$ alırız; bunun $\theta$'ya göre maksimum noktaları aynıdır. $\ln t \le t - 1$ eşitsizliğini kullanırız; eşitlik yalnızca $t = 1$'dedir. $m_\theta$'nın pozitif kısmı en çok $p_\theta / p_{\theta_0}$'dır, dolayısıyla ortalaması sonludur ve $P m_\theta = - D(P_{\theta_0} \Vert P_\theta) \le P \frac{p_\theta}{p_{\theta_0}} - 1 \le 0$ olur. $P m_\theta = 0$ ise $P$'ye göre hemen hemen kesin olarak $p_\theta = p_{\theta_0}$'dır, dolayısıyla iki dağılım eşittir. Demek ki tanımlanabilir bir modelde $\theta_0$ tek maksimum noktasıdır. Böylece $\Theta$ kompaktsa ve 1. ve 2. koşullar sağlanıyorsa en çok olabilirlik kestiricileri yakınsar.

::: example ex:mzes-cauchy-consistent (Bütün doğru üzerinde bir Cauchy dağılımının merkezi)
$p_\theta(x) = \frac{1}{\pi (1 + (x - \theta)^2)}$ ve $\theta_0 = 0$ olsun. Doğru kompakt değildir, bu yüzden $\lvert \arctan \theta - \arctan \theta' \rvert$ uzaklığıyla $\pm\infty$ noktalarını ekleriz. O zaman $\theta = \pm\infty$ için değeri $-\infty$ olan $m_\theta(x) = \ln \frac{1 + x^2}{1 + (x - \theta)^2}$, $\theta$'ya göre süreklidir. En çok $\ln(1 + x^2)$'dir ve bunun ortalaması $2 \ln 2$'dir. $P m_\theta$'nın tek maksimumu $0$'dadır, bu yüzden en çok olabilirlik kestiricisi tutarlıdır. Başka bir $\theta_0$ için veriyi öteleyin.
:::

## Dışbükey ölçütler

Dışbükey bir kayıp için ne kompakt bir küme ne de bir sınır gerekir. Bir kürenin üzerinde merkezindekinden daha yüksek olan dışbükey bir fonksiyon, dışarıda da daha yüksek kalır.

::: lemma lem:mzes-convexity (Dışbükey fonksiyonlar düzgün yakınsar) {lean="none: Mathlib has continuity of convex functions, but not this lemma for random ones"}
$\Omega \subseteq \mathbb{R}^k$ açık ve dışbükey olsun. $M_n$, $\Omega$ üzerinde gerçek değerli, dışbükey rastgele fonksiyonlar olsun ve her $\theta \in \Omega$ için olasılıkta $M_n(\theta) \to M(\theta) \in \mathbb{R}$ olsun. O zaman $M$ dışbükeydir ve her kompakt $C \subset \Omega$ için olasılıkta $\sup_C \lvert M_n - M \rvert \to 0$ olur.
:::

::: proof
Üç nokta için dışbükeylik eşitsizliği $M_n$ için, dolayısıyla limitler için de sağlanır.

*Sabit fonksiyonlara indirgeme.* Her alt dizinin, boyunca supremumun hemen hemen kesin olarak $0$'a gittiği bir alt dizisinin olması yeterlidir. $D$, $\Omega$'nın rasyonel noktalarının sayılabilir kümesi olsun. Bir nokta için, verilen alt dizinin, boyunca $M_n(\theta)$'nın hemen hemen kesin olarak yakınsadığı bir alt dizisi vardır (@prop:lsp-riesz-subsequence). Köşegen yöntemiyle $D$'nin bütün noktaları için ortak bir alt dizi bulunur. Bu yüzden $f_n$, $D$ üzerinde $f_n \to M$ olan sabit dışbükey fonksiyonlar olsun. $C$ üzerinde düzgün olarak $f_n \to M$ olduğunu gösteriyoruz.

*Sınırlar.* Sonlu sayıda $Q_j'$ küpü $C$'yi örter. Burada $Q_j'$'nün merkezi $c_j \in D$ ve yarı kenarı rasyonel bir $r_j$'dir. Merkezi aynı, yarı kenarı $2 r_j$ olan $Q_j$ küpü $\Omega$'nın içindedir. $Q_j$'nin bir noktası köşelerin dışbükey bileşimidir ve köşelerde $f_n$'ler yakınsar. Demek ki bir $b$ sayısı ile her $n$ için $Q_j$ üzerinde $f_n \le b$ olur. Dışbükeylikten $f_n(\theta) \ge 2 f_n(c_j) - f_n(2 c_j - \theta) \ge 2 f_n(c_j) - b$ elde edilir. Böylece her $n$ için bütün $Q_j$'ler üzerinde $\lvert f_n \rvert \le b'$ olur.

*Eğimler.* $\theta \ne \theta'$ noktaları $Q_j'$ içinde olsun. $\theta$'dan $\theta'$'ne giden doğru parçasını $\theta'$'nün ötesine $r_j$ uzunluğu kadar uzatın. Parça $Q_j$ içinde kalır. Dışbükey bir fonksiyonun eğimleri parça boyunca artar, bu yüzden $f_n(\theta') - f_n(\theta) \le \frac{2 b'}{r_j} \lvert \theta' - \theta \rvert$ olur. Noktalar rol değiştirebilir. Demek ki bütün $f_n$'lerin bütün $Q_j'$'ler üzerinde ortak bir $L$ Lipschitz sabiti vardır. Aynı ispat, gerekirse daha büyük bir $L$ ile, $M$ için de geçerlidir.

*Sonuç.* $\varepsilon > 0$ için öyle bir sonlu $E \subset D$ kümesi seçin ki $Q_j'$'nün her noktasının, aynı küpte bulunan bir $E$ noktasına uzaklığı en çok $\varepsilon$ olsun. O zaman $\sup_C \lvert f_n - M \rvert \le 2 L \varepsilon + \max_E \lvert f_n - M \rvert$ olur ve son terim $0$'a gider.
:::

::: theorem thm:mzes-convex (Dışbükey bir ölçüt için tutarlılık) {lean="none: Mathlib has no theorem on the consistency of estimators"}
$M_n$, $M$ ve $\Omega$, @lem:mzes-convexity içindeki gibi olsun ve $M$'nin tam olarak bir en alçak noktası $\theta_0 \in \Omega$ olsun.

1. $1$'e giden bir olasılıkla $M_n$ fonksiyonunun $\Omega$'da bir en alçak noktası vardır. Öyle ölçülebilir $\hat\theta_n$'ler vardır ki bu olaylar üzerinde $M_n(\hat\theta_n) \le \inf M_n + \frac1n$ olur.
2. Ölçülebilir $\hat\theta_n$'ler $M_n(\hat\theta_n) \le \inf M_n + o_P(1)$ koşulunu sağlıyorsa olasılıkta $\hat\theta_n \to \theta_0$ olur.
:::

::: proof
$\varepsilon > 0$, merkezi $\theta_0$ ve yarıçapı $\varepsilon$ olan kapalı $B$ yuvarı $\Omega$'nın içinde kalacak kadar küçük olsun. $M$ fonksiyonu süreklidir, bu yüzden $\eta = \min_{\partial B} M - M(\theta_0) > 0$ olur. @lem:mzes-convexity gereğince $A_n = \{\sup_B \lvert M_n - M \rvert \le \eta/3\}$ olayının olasılığı $1$'e gider. $A_n$ üzerinde her $h \in \partial B$ için $M_n(h) - M_n(\theta_0) \ge \eta/3$ olur. $\theta \in \Omega$, $B$'nin dışında olsun. $\theta_0$'dan $\theta$'ya giden doğru parçası $\partial B$'yi, $0 < t < 1$ olmak üzere bir $h = (1 - t) \theta_0 + t \theta$ noktasında keser. Dışbükeylik $M_n(h) \le (1 - t) M_n(\theta_0) + t M_n(\theta)$ verir, dolayısıyla $A_n$ üzerinde şu sağlanır:
$$ M_n(\theta) - M_n(\theta_0) \ge \tfrac1t \big( M_n(h) - M_n(\theta_0) \big) \ge \tfrac\eta3 . $$ {#eq:mzes-cone}
Demek ki $A_n$ üzerinde sürekli $M_n$ fonksiyonunun $B$'de bir en alçak noktası vardır ve $B$'nin dışındaki her nokta infimumdan en az $\eta/3$ kadar yüksektir. Bu, 2. maddeyi ve 1. maddenin ilk yarısını ispatlar. 1. maddedeki seçim için $\Omega$'nın rasyonel noktalarını numaralayın. $\hat\theta_n$, bunların $M_n(\hat\theta_n) \le \max(\inf M_n, -n) + \frac1n$ koşulunu sağlayan ilki olsun. $A_n$ üzerinde infimum en az $M(\theta_0) - \frac\eta3$'tür, bu yüzden büyük $n$ için maksimum $\inf M_n$'dir.
:::

::: example ex:mzes-median-consistent (Ortancanın moment gerektirmemesi)
$\rho_\theta(x) = \lvert x - \theta \rvert - \lvert x \rvert$ olsun. İkinci terim en alçak noktaları değiştirmez ve şimdi $\lvert \rho_\theta \rvert \le \lvert \theta \rvert$'dır. Bu yüzden $P \rho_\theta$ her $P$ dağılımı için sonludur. $F$, $P$'nin dağılım fonksiyonu olmak üzere $\theta \mapsto P \rho_\theta$'nın sağ türevi $2 F(\theta) - 1$'dir. $P$'nin $\theta_0$ ortancası tekse, tek en alçak nokta odur. @thm:mzes-convex gereğince örneklem ortancası olasılıkta $\theta_0$'a yakınsar.
:::

::: check chk:mzes-consistency
1. $\mathbb{R}$ üzerinde $M(\theta) = -\theta^2/(1 + \theta^4)$ olsun. $0$'daki maksimum ayrılmış mıdır?
2. @ex:mzes-cauchy-consistent içinde $\Theta = \mathbb{R}$ için @thm:mzes-wald teoreminin hangi koşulu sağlanmaz?
3. $P$, $0$ ve $1$ noktalarının her birine $\frac12$ olasılığını versin. $\Theta = [-1, 2]$ ise @thm:mzes-wald örneklem ortancası hakkında ne söyler?
:::
