---
title: Bağımlı p-değerleri
source: content/P7-mathematical-statistics/09-multiple-testing/05-mltp-dependence.md
source_hash: "0496d4f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Denemede her hasta on beş karşılaştırmanın hepsine veri verir, bu yüzden p-değerleri bağımlıdır. Pozitif bağımlılığın bir türü için @thm:mltp-bh teoreminin sınırı yine geçerlidir; herhangi bir bağımlılık için ise daha küçük bir düzey onu onarır.

## Pozitif bağımlılık

Bir $D \subset [0, 1]^m$ kümesi, $x \in D$ ve her koordinatta $x \le y$ olması $y \in D$ olmasını gerektiriyorsa *artandır*. $p = (p_1, \ldots, p_m)$ olsun.

::: definition def:mltp-prds (Pozitif regresyon bağımlılığı)
Her $i \in I_0$ ve her artan $D \subset [0, 1]^m$ Borel kümesi için, hemen hemen kesin olarak $P(p \in D \mid p_i) = h(p_i)$ olan, azalmayan bir $h \colon [0, 1] \to [0, 1]$ fonksiyonu varsa, p-değerlerinin doğru olanlar üzerinde **pozitif regresyon bağımlılığı** (positive regression dependence) vardır.
:::

Sözle: doğru bir p-değeri daha büyükse ötekiler de daha büyük olma eğilimindedir. Bağımsız p-değerleri, Benjamini ve Yekutieli'nin bu koşulunu sağlar [@benjaminiyekutieli2001]. İspat, $p_i$'nin verilen bir değerinin yerine $p_i \le u$ koşuluna ihtiyaç duyar.

::: lemma lem:mltp-below (Bir değerden bir üst sınıra) {lean="none: not in Mathlib"}
p-değerleri @def:mltp-prds koşulunu sağlasın, $D$ artan ve $i \in I_0$ olsun. $u \le v$ ve $P(p_i \le u) > 0$ ise $P(p \in D \mid p_i \le u) \le P(p \in D \mid p_i \le v)$'dir.
:::

::: proof
Sol taraf $a = E[h(p_i) \mid p_i \le u]$'dur, dolayısıyla $a \le h(u)$'dur. $P(u < p_i \le v) > 0$ olsun; değilse iki taraf eşittir. O zaman $b = E[h(p_i) \mid u < p_i \le v] \ge h(u) \ge a$'dır. Sağ taraf $a$ ile $b$'nin ağırlıklı bir ortalamasıdır, dolayısıyla en az $a$'dır.
:::

::: theorem thm:mltp-prds (Benjamini ve Yekutieli, pozitif bağımlılık) {lean="none: not in Mathlib"}
Doğru p-değerleri geçerli olsun ve p-değerlerinin doğru olanlar üzerinde pozitif regresyon bağımlılığı olsun. O zaman $q$ düzeyindeki @alg:mltp-bh yönteminin yanlış keşif oranı en çok $\frac{q \, m_0}{m}$'dir.
:::

::: proof
$0 \le k \le m$ için $t_k = \frac{q k}{m}$ ve $D_k = \{R \le k\}$ olsun. Bir p-değeri artarsa $R$ artmaz. Demek ki $D_k$, $p$'nin değerlerinin artan bir kümesidir. $i \in I_0$ olsun. $R = k$ ise $H_i$ ancak ve ancak $p_i \le t_k$ ise reddedilir. Demek ki $H_i$'nin orandaki payı $e_i = \sum_{k = 1}^m \frac1k \, P(R = k, \, p_i \le t_k)$'dır. $k_0$, $P(p_i \le t_k) > 0$ olan en küçük $k$ olsun. Böyle bir $k$ yoksa $e_i = 0$'dır. $k < k_0$ olan terimler $0$'dır. $k \ge k_0$ için $P(p_i \le t_k) \le t_k = \frac{q k}{m}$'dir ve bu yüzden şu sağlanır:
$$ e_i \le \frac{q}{m} \sum_{k = k_0}^m \Big( P(D_k \mid p_i \le t_k) - P(D_{k - 1} \mid p_i \le t_k) \Big) . $$
@lem:mltp-below gereğince $k > k_0$ için $P(D_{k-1} \mid p_i \le t_k) \ge P(D_{k - 1} \mid p_i \le t_{k - 1})$'dir. Bu değiştirmeden sonra toplam teleskopiktir. Değeri en çok $P(D_m \mid p_i \le t_m) = 1$'dir. Demek ki $e_i \le \frac{q}{m}$'dir ve $I_0$ üzerinden toplam en çok $\frac{q m_0}{m}$'dir.
:::

## Normal istatistikler

::: proposition prop:mltp-gaussian-prds (Normal istatistikler, tek yönlü testler) {lean="none: not in Mathlib"}
$\mathbb{R}^m$'de $X \sim N(\mu, \Sigma)$ ve bütün $i$'ler için $\Sigma_{ii} = 1$ olsun. $H_i$ hipotezi $\mu_i \le 0$ olduğunu söylesin ve $p_i = 1 - \Phi(X_i)$ olsun. Her $i \in I_0$ ve her $j$ için $\Sigma_{ij} \ge 0$ ise p-değerlerinin doğru olanlar üzerinde pozitif regresyon bağımlılığı vardır.
:::

::: proof
$i \in I_0$ olsun ve bütün $j$'ler için $W_j = X_j - \mu_j - \Sigma_{ij} (X_i - \mu_i)$ olsun. $(X_i, W)$ vektörü Gauss vektörüdür (@prop:lind-gaussian-linear) ve $\operatorname{Cov}(W_j, X_i) = \Sigma_{ij} - \Sigma_{ij} = 0$'dır. Demek ki $W$, $X_i$'den bağımsızdır (@prop:lind-uncorrelated-independent).

$D$ artan olsun. $p \in D$ olayı, $X$'in şu özelliği olan bir $D'$ kümesinde olduğunu söyler: $x \in D'$ ve $y \le x$ olması $y \in D'$ olmasını gerektirir. @thm:cexp-disintegration gereğince $P(X \in D' \mid X_i = x)$'in bir sürümü şudur:
$$ P \big( (\mu_j + \Sigma_{ij} (x - \mu_i) + W_j)_{j \le m} \in D' \big) . $$
$\Sigma_{ij} \ge 0$ olduğundan bütün koordinatlar $x$'e göre azalmayandır. Demek ki bu olasılık $x$'e göre artmayandır. $p_i = 1 - \Phi(X_i)$, $X_i$'ye göre azalan olduğundan, olasılık $p_i$'nin azalmayan bir fonksiyonudur.
:::

Bir örnek, birkaç tedaviyi tek bir kontrol grubuyla karşılaştıran bir denemedir. Bu grubun kötü bir sonucu bütün tedavileri birden iyi gösterir, dolayısıyla korelasyonlar pozitiftir.

Teorem yalnızca bir ortalamayı sınırlar. @fig:mltp-dependence içinde ortalamalar $0.040$ ve $0.035$'tir. Ama pay, bağımsız istatistikler için $0.005$, bağımlı olanlar için $0.053$ olasılıkla $0.2$'yi aşar.

::: figure fig:mltp-dependence {fig=p7-mltp-dependence width=0.8}
$20\,000$ simüle edilmiş çalışmada, $q = 0.05$ ve $80$'i doğru hipotez olan $100$ tek yönlü test için, yanlış keşif payının $x$'i aşma olasılığı. Siyah: bağımsız istatistikler. Renkli: bütün korelasyonlar $0.5$.
:::

## Herhangi bir bağımlılık

$q$ yerine $\frac{q}{s_m}$ düzeyiyle uygulanan @alg:mltp-bh yöntemine **Benjamini-Yekutieli yöntemi** (Benjamini-Yekutieli procedure) denir.

::: theorem thm:mltp-by (Benjamini ve Yekutieli, herhangi bir bağımlılık) {lean="none: not in Mathlib"}
Doğru p-değerleri geçerli, bütün p-değerlerinin ortak dağılımı keyfî olsun. O zaman $q$ düzeyindeki Benjamini-Yekutieli yönteminin yanlış keşif oranı en çok $\frac{q \, m_0}{m}$'dir.
:::

::: proof
$\alpha = \frac{q}{s_m}$ olsun ve $g$, @eq:mltp-weight içindeki fonksiyon olsun. $R = k \ge 1$ ise reddedilen her $p_i$ en çok $\frac{k \alpha}{m}$'dir, dolayısıyla $\frac1R \le g(p_i)$'dir. Bu yüzden yanlış keşif payı en çok $\sum_{i \in I_0} g(p_i)$'dir. @eq:mltp-weight-mean gereğince bu toplamın ortalaması en çok $m_0 \cdot \frac{\alpha s_m}{m} = \frac{q \, m_0}{m}$'dir.
:::

Demek ki $q$ düzeyinin kendisiyle @alg:mltp-bh yönteminin oranı, herhangi bir bağımlılık için en çok $\frac{q \, m_0 s_m}{m}$'dir. $s_m$ çarpanı ortaya çıkabilir: $q s_m \le 1$ ise, bütün hipotezleri doğru alın ve @prop:mltp-simes-worst önermesindeki dağılımı kullanın. Deneme için $\frac{0.05}{3.3182} = 0.0151$ düzeyi üç sonuç bırakır.

## İki yönlü testler

Yine $X \sim N(\mu, \Sigma)$ olsun, ama $H_i$ hipotezi $\mu_i = 0$ olduğunu söylesin ve $p_i = 2 \Phi(-\lvert X_i \rvert)$ olsun. O zaman @def:mltp-prds koşulu, pozitif korelasyonlar için bile, genel olarak sağlanmaz. Yaklaşık yirmi yıl boyunca, $q$'nun bütün $\Sigma$'lar için yine bir sınır olduğu yaygın bir sanıydı. 2026'da Edgar Dobriban bunun yanlış olduğunu gösterdi [@dobriban2026]. Örneğinde $q = 0.01$'dir ve istatistiklerin ortak bir normal faktörü vardır. $96 N$'si doğru hipotez olan $m = 100 N$ test vardır ve bütün büyük $N$'ler için yanlış keşif oranı $0.0104$'ün üstündedir. @exr:mltp-factor alıştırmasının programı bu oranın limitini hesaplar.

Aynı yılın iki ön baskısı, küçük $q$ için aşımı ölçer. Lihua Lei ortak bir faktörlü örnekler kurar [@lei2026]. Bunların oranları
$$ \frac{q \sqrt{\ln (1 / q)}}{2 \sqrt{\pi}} + 0.649 \, q + o(q) \qquad (q \to 0) , $$ {#eq:mltp-lei}
değerine istediğimiz kadar yaklaşır ve baştaki terim, tek bir ortak faktör için mümkün olan en büyük terimdir. Zijian Wei, doğru hipotezlerin istatistiklerinin ortak dağılımı normal ise, $q \ln \frac1q$ mertebesinde bir üst sınır ispatlar [@wei2026]. Öteki istatistiklerin ortak dağılımı keyfî ise doğru mertebe budur. Sabit sayıda ortak faktör ve bağımsız artık terimlerle, bütün istatistiklerin ortak dağılımı normal ise en kötü oranın baştaki terimi @eq:mltp-lei içindeki terimdir.

Lei, bu baştaki terimin bütün $\Sigma$'lar için doğru olduğu sanısını ortaya atar. 27 Aralık 2026'da bu soru açıktı: Wei'nin ön baskısının 13 Aralık tarihli sürümü bunu açık sorular arasında sayar ve bunu çözen daha sonraki bir makale bulamadık.

::: check chk:mltp-dependence
1. $m$ p-değerinin hepsi düzgün dağılımlı tek bir değişkene eşittir. Bütün hipotezler doğruysa bunlar @def:mltp-prds koşulunu sağlar mı? @alg:mltp-bh yönteminin yanlış keşif oranı nedir?
2. Benjamini-Yekutieli yöntemi $m = 3$ ve $q = 0.05$ için hangi kritik sayıları kullanır?
3. @prop:mltp-gaussian-prds önermesinin ispatı $p_i = 2 \Phi(-\lvert X_i \rvert)$ için neden işe yaramaz?
:::
