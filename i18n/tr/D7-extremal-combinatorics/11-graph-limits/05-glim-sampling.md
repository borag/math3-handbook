---
title: Örneklemler ve yakınsama
source: content/D7-extremal-combinatorics/11-graph-limits/05-glim-sampling.md
source_hash: "2c3366a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir grafondan rastgele çizgeler

Çizgelerden grafonlara geçtik. Dönüş yolu rastgele bir seçimdir.

::: definition def:glim-random-graph (W-rastgele çizge)
$W$ bir grafon olsun. $[0, 1]$ üzerinde düzgün dağılımlı bağımsız $x_1, x_2, \dots$ noktalarını seçin. Bu noktalar verildiğinde, her $i < j$ ikilisini $W(x_i, x_j)$ olasılığıyla birleştirin; bütün seçimler bağımsız olsun. $1, \dots, n$ köşeleri üzerindeki çizgeye **W-rastgele çizge** (W-random graph) denir ve bu çizge $\mathbb{G}(n, W)$ ile gösterilir.
:::

Sabit $W = p$ için bu, [[binomial-random-graph|binom rastgele çizge]] $G(n, p)$ olur. $\mathbb{G}(1, W), \mathbb{G}(2, W), \dots$ çizgeleri her adımda bir köşe büyür; bu yüzden aynı olasılık uzayı üzerinde tanımlıdırlar ve hemen hemen kesin yakınsamadan söz edebiliriz. $[0, 1)$ üzerinde, birbirinden ve noktalardan bağımsız düzgün $z_{ij}$ değişkenleri alabilir ve $z_{ij} < W(x_i, x_j)$ ise $ij$'yi ayrıt yapabiliriz. Sayılabilir sonsuzlukta bağımsız düzgün değişken @prop:fub-independent-sequences gereğince vardır. @fig:glim-samples, $W(x, y) = xy$ grafonundan alınan örneklemleri gösteriyor.

::: figure fig:glim-samples {fig=d7-glim-samples width=1}
$W(x, y) = xy$ grafonundan 20, 80 ve 320 noktalı örneklemler ve $W$'nin kendisi. Her örneklemde köşeler $x_i$ noktalarının sırasındadır. 320 noktanın resmi 40 satırla çizilmiştir ve bir hücrenin grisi, matrisin 64 elemanı arasında ayrıtların payıdır.
:::

Beklenen değerler baştan beri doğrudur. $F$, köşeleri $1, \dots, n$ olan bir çizge olsun. Sabit tutulan noktalar için $F$'nin bütün ayrıtlarının bulunması olasılığı $\prod_{ij \in E(F)} W(x_i, x_j)$ olur. Buna göre
$$ \mathbb{P}\big( F \subseteq \mathbb{G}(n, W) \big) = t(F, W) . $$ {#eq:glim-sample-density}

## Örneklemler yakınsar

::: lemma lem:glim-pair-average (İkililer üzerinden ortalamalar)
$h \colon [0, 1]^2 \to [0, 1]$ simetrik bir Borel fonksiyonu ve $x_1, x_2, \dots$ bağımsız düzgün noktalar olsun. O zaman hemen hemen kesin olarak $\displaystyle A_n = \frac{1}{n^2} \sum_{1 \le i, j \le n, \, i \ne j} h(x_i, x_j) \to \int_{[0, 1]^2} h$.
:::

::: proof
$I = \int h$ olsun. O zaman $\mathbb{E}[A_n] = (1 - \frac{1}{n}) I$. İkililerin ortak indisi yoksa $h(x_i, x_j)$ ve $h(x_k, x_l)$ terimleri bağımsızdır. En çok $4 n^3$ terim ikilisinin ortak indisi vardır ve her kovaryans en çok 1'dir. Bu yüzden $\operatorname{Var}(A_n) \le \frac{4}{n}$. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince $\mathbb{P}(\lvert A_{m^2} - \mathbb{E}[A_{m^2}] \rvert \ge \eta) \le \frac{4}{\eta^2 m^2}$. $m$ üzerinden toplam sonludur, bu yüzden @thm:borel-cantelli-first gereğince hemen hemen kesin olarak $A_{m^2} \to I$. $n^2 A_n$ toplamı $n$ ile azalmaz. $m^2 \le n \le (m+1)^2$ için bu şunu verir:
$$ \frac{m^4}{(m+1)^4} A_{m^2} \le A_n \le \frac{(m+1)^4}{m^4} A_{(m+1)^2} , $$
ve her iki taraf da $I$'ya yakınsar.
:::

::: theorem thm:glim-sampling (Örneklemler yakınsar)
$W$ bir grafon olsun. O zaman $n \to \infty$ için hemen hemen kesin olarak $\delta_\square(\mathbb{G}(n, W), W) \to 0$ olur.
:::

::: proof
Plan: önce, bütün küme ikilileri için bir kuyruk sınırıyla, rastgele ayrıtların yerine $W(x_i, x_j)$ sayılarını koyarız. Sonra $W$'nin yerine bir basamak fonksiyonu koyar ve ikisi için aynı noktaları kullanırız. Bir basamak fonksiyonu için değerlerin matrisi, blokları hemen hemen aynı olan bir basamak fonksiyonudur.

Bir $V$ grafonu için $M_n^V$, uzunluğu $\frac{1}{n}$ olan $I_i \times I_j$ blokları üzerinde, $i \ne j$ için $V(x_i, x_j)$ ve $i = j$ için 0 değerini alan basamak fonksiyonu olsun. $G_n = \mathbb{G}(n, W)$ olsun.

*(a) Ayrıtlardan değerlere.* Hemen hemen kesin olarak $\lVert W_{G_n} - M_n^W \rVert_\square \to 0$ olduğunu gösterelim. $x_i$ noktalarını sabit tutalım. $X, Y \subseteq \{1, \dots, n\}$ için $Z_{X,Y}$, iki matrisin farklarının $i \in X$ ve $j \in Y$ üzerinden toplamı olsun. Her $i < j$ ikilisi bu toplamda 0, 1 ya da 2 kez geçer. Bu yüzden $Z_{X,Y}$, beklenen değeri 0 olan en çok $\frac{n^2}{2}$ bağımsız terimin toplamıdır ve her terim, uzunluğu en çok 2 olan bir aralıkta bulunur. @thm:hoeffding gereğince, $\eta > 0$ için,
$$ \mathbb{P}\big( \lvert Z_{X,Y} \rvert \ge \eta n^2 \big) \le 2 \exp \Big( - \frac{2 \eta^2 n^4}{4 \cdot n^2 / 2} \Big) = 2 e^{-\eta^2 n^2} . $$ {#eq:glim-sample-tail}
$4^n$ tane $(X, Y)$ ikilisi vardır. @eq:glim-cut-steps gereğince $\lVert W_{G_n} - M_n^W \rVert_\square \ge \eta$ olması olasılığı en çok $2 \cdot 4^n e^{-\eta^2 n^2}$ olur. Bu, noktaların bütün seçimleri için geçerlidir, dolayısıyla koşul olmadan da geçerlidir. $n$ üzerinden toplam sonludur ve @thm:borel-cantelli-first, $\eta = 1, \frac{1}{2}, \frac{1}{3}, \dots$ alınarak iddiayı verir.

*(b) Basamak fonksiyonları.* $V$, $J_1, \dots, J_k$ aralıkları için basamak fonksiyonu olan bir grafon olsun. Hemen hemen kesin olarak $\delta_\square(M_n^V, V) \to 0$ olduğunu gösterelim. Köşeleri, noktalarını içeren aralığa göre sıralarsak $M_n^V$'nin sınıfı değişmez. Bundan sonra $M_n^V$, toplam alanı $\frac{1}{n}$ olan köşegen hücreleri dışında, $J_i' \times J_j'$ blokları üzerinde $V$'nin değerlerini alır. Burada $J_1', \dots, J_k'$ ardışık aralıklardır ve $J_i'$'nün uzunluğu, $x_1, \dots, x_n$ noktalarının $J_i$ içindeki payıdır. $b_i$ ve $b_i'$, $J_i$ ve $J_i'$ aralıklarının sağ uçları olsun. $i \ne i'$ olmak üzere hem $J_i$ hem de $J_{i'}'$ içinde bulunan bir $x$ noktası, en az bir $l < k$ için $b_l$ ile $b_l'$ arasında bulunur. Buna göre
$$ \delta_\square(M_n^V, V) \le \frac{1}{n} + 2 \sum_{l=1}^{k-1} \lvert b_l - b_l' \rvert . $$
@thm:strong-law gereğince, noktaların $b_l$'nin solunda kalanlarının payı olan $b_l'$, hemen hemen kesin olarak $b_l$'ye yakınsar.

*(c) Bütün grafonlar.* $\varepsilon > 0$ olsun. Basamak fonksiyonu olan ve $\lVert W - V \rVert_1 \le \varepsilon$ koşulunu sağlayan bir $V$ grafonu vardır. Bunu görmek için, $B_i$ dikdörtgenleriyle sonlu sayıda $c_i \mathbf{1}_{B_i}$ fonksiyonunun toplamı olan ve $\lVert W - s \rVert_1 \le \varepsilon$ koşulunu sağlayan bir $s$ alın (@thm:lsp-dense). $s(x, y)$'nin yerine $\frac{1}{2} (s(x, y) + s(y, x))$, sonra da 0'ın altındaki değerlerin yerine 0 ve 1'in üstündeki değerlerin yerine 1 koyun. Bunların hiçbiri $W$'ye uzaklığı artırmaz. Dikdörtgenlerin kenarları $[0, 1]$'i sonlu sayıda aralığa böler.

$W$ ve $V$ için aynı noktalarla şu elde edilir:
$$ \lVert M_n^W - M_n^V \rVert_1 = \frac{1}{n^2} \sum_{i \ne j} \lvert W(x_i, x_j) - V(x_i, x_j) \rvert . $$
@lem:glim-pair-average gereğince bu, hemen hemen kesin olarak $\lVert W - V \rVert_1 \le \varepsilon$ sayısına yakınsar. Üçgen eşitsizliği şunu verir:
$$ \delta_\square(G_n, W) \le \lVert W_{G_n} - M_n^W \rVert_\square + \lVert M_n^W - M_n^V \rVert_1 + \delta_\square(M_n^V, V) + \lVert V - W \rVert_1 , $$
ve böylece hemen hemen kesin olarak $\limsup_n \delta_\square(G_n, W) \le 2 \varepsilon$ olur. Bunu $\varepsilon = 1, \frac{1}{2}, \frac{1}{3}, \dots$ için kullanır ve teoremi elde ederiz.
:::

Demek ki her grafon bir çizge dizisinin limitidir. Hemen hemen kesin yakınsama, her $\varepsilon > 0$ için $\mathbb{P}(\delta_\square(\mathbb{G}(n, W), W) > \varepsilon) \to 0$ olmasını gerektirir ve bu daha zayıf biçim çoğu zaman yeterlidir. Sonraki ispatın bütün ihtiyacı da budur.

## İki tür yakınsama birdir

::: theorem thm:glim-equivalence (Yoğunluklar ve kesim uzaklığı)
1. $U$ ve $W$, her $H$ çizgesi için $t(H, U) = t(H, W)$ koşulunu sağlayan grafonlar olsun. O zaman $\delta_\square(U, W) = 0$.
2. $W_1, W_2, \dots$ grafonları için şu önermeler denktir:

(a) her $H$ çizgesi için $t(H, W_n)$ sayıları yakınsar;

(b) $\delta_\square(W_n, W) \to 0$ olan bir $W$ grafonu vardır.

Bunlar geçerliyse her $H$ çizgesi için $t(H, W_n) \to t(H, W)$ olur ve $W$, denklik farkıyla biriciktir.
:::

::: proof
*Madde 1.* $F$, $1, \dots, n$ köşeleri üzerinde bir çizge olsun. $\mathbb{G}(n, W) = F$ olasılığı, ayrıtlar üzerinden $W(x_i, x_j)$ ile diğer ikililer üzerinden $1 - W(x_i, x_j)$ çarpımının integralidir. Çarpımı açarsak, aynı köşeler üzerindeki $F' \supseteq F$ çizgeleriyle $\pm t(F', W)$ terimlerinin bir toplamını elde ederiz. Bu yüzden $\mathbb{G}(n, U)$ ve $\mathbb{G}(n, W)$ aynı dağılıma sahiptir. $\varepsilon > 0$ olsun. @thm:glim-sampling gereğince şu koşulu sağlayan bir $n$ vardır:
$$ \mathbb{P}\big( \delta_\square(\mathbb{G}(n, U), U) > \varepsilon \big) < \frac{1}{2} \quad \text{ve} \quad \mathbb{P}\big( \delta_\square(\mathbb{G}(n, W), W) > \varepsilon \big) < \frac{1}{2} . $$
Birinci sınırda $\mathbb{G}(n, U)$'nun yerine $\mathbb{G}(n, W)$ koyabiliriz. Demek ki $\delta_\square(F, U) \le \varepsilon$ ve $\delta_\square(F, W) \le \varepsilon$ olan bir $F$ çizgesi vardır. Bu, her $\varepsilon > 0$ için $\delta_\square(U, W) \le 2 \varepsilon$ verir.

*Madde 2.* @thm:glim-counting gereğince (b), (a)'yı ve $t(H, W_n) \to t(H, W)$ yakınsamasını gerektirir. (b) hem $W$ hem de $W'$ için geçerliyse, üçgen eşitsizliği gereğince $\delta_\square(W, W') = 0$ olur.

Şimdi (a) geçerli olsun. @thm:glim-compactness gereğince bir alt dizi bir $W$ grafonuna yakınsar. @thm:glim-counting gereğince $t(H, W)$ yoğunlukları $t(H, W_n)$ sayılarının limitleridir. $\delta_\square(W_n, W)$'nin 0'a yakınsamadığını varsayalım. O zaman bir $\varepsilon > 0$ ve bütün terimleri için $\delta_\square(W_n, W) \ge \varepsilon$ olan bir alt dizi vardır. Kompaktlık gereğince bu alt dizinin bir parçası, $\delta_\square(W', W) \ge \varepsilon$ olan bir $W'$ grafonuna yakınsar. Ama $W'$, $W$ ile aynı yoğunluklara sahiptir ve bu, madde 1 ile çelişir.
:::

Her $H$ çizgesi için $t(H, G_n)$ sayıları yakınsıyorsa, $G_n$ çizgelerinin dizisine *yakınsak* denir. Teorem gereğince, $W_n = W_{G_n}$ alınırsa, dizinin o zaman bir limit grafonu vardır ve kompaktlık gereğince her çizge dizisinin yakınsak bir alt dizisi vardır. İki taraftan hangisini kullanacağımızı serbestçe seçebiliriz. Yoğunlukları hesaplamak kolaydır, kesim uzaklığı ise kümelerle yapılan kestirimler için elverişlidir.

@fig:glim-triangle bunu iki sayı için gösteriyor. $W \mapsto (t(K_2, W), t(K_3, W))$ dönüşümü kompakt bir uzay üzerinde süreklidir, bu yüzden görüntüsü düzlemde kapalı bir kümedir. Çizgelerin noktaları, limitlerinin noktasına yaklaşır.

::: figure fig:glim-triangle {fig=d7-glim-triangle width=1}
Ayrıt yoğunluğu ve üçgen yoğunluğu. (a) Küçük gri noktalar, 2 ile 6 arasında köşesi olan bütün çizgelerin $(t(K_2, G), t(K_3, G))$ noktalarıdır. Üstteki eğri $t^{3/2}$ eğrisidir; bu, Cauchy ve Schwarz eşitsizliğinin iki kez kullanılmasıyla bütün grafonlar için elde edilen bir sınırdır. (b) (a)'daki çerçevenin içinde kalan, $\frac{1}{2}$ ayrıt yoğunluğunun çevresindeki kısım, gri noktalar ve eğri olmadan. Siyah noktalar, @fig:glim-opening içindeki üç dizinin 10, 20, 40, 80 ve 160 köşeli çizgelerine aittir. Kırmızı halkalar, yukarıdan aşağıya, $(\frac{1}{2}, \frac{1}{4})$, $(\frac{1}{2}, \frac{1}{6})$ ve $(\frac{1}{2}, \frac{1}{8})$ limit noktalarıdır.
:::

::: check chk:glim-sampling
1. $W(x, y) = xy$ için $\mathbb{G}(3, W)$'nin bir üçgen olması olasılığı kaçtır? $\mathbb{G}(n, W)$'nin ayrıt sayısının beklenen değeri kaçtır?
2. $W$, $W_{K_2}$ grafonu olsun. $\mathbb{G}(n, W)$ çizgesini betimleyin.
3. $G_n$, çift $n$ için her biri $n$ köşeli iki tam çizgenin ayrık birleşimi, tek $n$ için $K_{n,n}$ tam iki parçalı çizgesi olsun. Dizi yakınsak mıdır?
:::
