---
title: Bir kümeyi kesmek
source: content/P8-high-dimensional-probability/12-generic-chaining/04-gnc-partition.md
source_hash: "a6dabf3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $T$, $d$ uzaklığı olan ve $\Delta = \Delta(T)$ çapı sonlu olan bir kümedir; $F$ ise büyüme koşulunu $c_0$ ve $r$ sabitleriyle sağlayan bir fonksiyoneldir. @eq:gnc-partitions ile verilen toplamı en çok bir sabit çarpı $F(T) + \Delta$ olan bölüntüler kuruyoruz. Hiçbir rastgele değişken yoktur.

Planın üç adımı vardır.

1. *Bir kesim.* Bir $A$ kümesinden $a$ yarıçaplı $2^{2^n} - 1$ yuvar alırız; her seferinde $F$'nin merkez yakınında en büyük olduğu yuvarı seçeriz. O zaman büyüme koşulu gereğince $F$, geri kalanın her noktasının yakınında $F(A)$'dan $a 2^{n/2}$ mertebesinde daha küçüktür.
2. *Bütün kesimler.* Her düzeyde her parçayı bu yolla keseriz. Bir yuvardaki nokta çok daha küçük bir parçaya düşer. Geri kalandaki bir nokta için $F$ azalmıştır.
3. *Bir dal.* Bir $t$ noktasını içeren parçaları izleriz. Çapların bedeli bir geometrik seriyle ya da $F$'nin azalmasıyla ödenir.

## Bir kesim

::: lemma lem:gnc-cut (Açgözlü bir kesim) {lean="none: a step of thm:gnc-partition"}
$F(T) < \infty$ olsun, $A \subseteq T$ boş olmasın, $a > 0$, $n \ge 0$ ve $N = 2^{2^n}$ olsun. O zaman $A$, aşağıdaki iki türden en çok $N$ tane ayrık ve boş olmayan kümenin birleşimidir.

1. En çok $N - 1$ *yuvar parçası*. Her yuvar parçası, merkezi o yuvar parçasında olan $a$ yarıçaplı bir açık yuvarın içinde bulunur.
2. Belki bir *geri kalan* $D$. Her $t \in D$ için
$$ F\big( D \cap B(t, a/r) \big) \le F(A) - \tfrac12 c_0 \, a \, 2^{n/2} . $$ {#eq:gnc-cut}
:::

::: proof
$D_0 = A$ ve $\eta = \frac12 c_0 a 2^{n/2}$ olsun. $D_{l-1} \ne \emptyset$ ve $l \le N - 1$ ise, şunu sağlayan bir $t_l \in D_{l-1}$ seçin:
$$ F\big( D_{l-1} \cap B(t_l, a/r) \big) \ge \sup_{t \in D_{l-1}} F\big( D_{l-1} \cap B(t, a/r) \big) - \eta . $$ {#eq:gnc-greedy}
Bu mümkündür, çünkü supremum en çok $F(A) \le F(T) < \infty$ olur. $D_{l-1} \cap B(t_l, a)$ kümesi bir yuvar parçasıdır ve $D_l = D_{l-1} \setminus B(t_l, a)$ olur. Bir $D_l$ boşsa geri kalan yoktur. Aksi hâlde geri kalan $D = D_{N-1}$ kümesidir.

$t \in D$ olsun ve $t_N = t$ koyalım. Her $t_m$, kendinden önceki noktaların yuvarlarında değildi, bu yüzden $l < m \le N$ için $d(t_l, t_m) \ge a$ olur. $l < N$ için $H_l = D_{l-1} \cap B(t_l, a/r)$ ve ayrıca $H_N = D \cap B(t, a/r)$ koyalım. $t \in D \subseteq D_{l-1}$ olduğundan, @eq:gnc-greedy ile yapılan seçim $F(H_l) \ge F( D_{l-1} \cap B(t, a/r) ) - \eta \ge F(H_N) - \eta$ verir. Bütün $H_l$ kümeleri $A$'nın içindedir. @eq:gnc-growth-condition gereğince $F(A) \ge 2 \eta + \min_l F(H_l) \ge \eta + F(H_N)$ olur ve bu, @eq:gnc-cut eşitsizliğidir.
:::

@fig:gnc-cut böyle bir kesimi gösteriyor. Geri kalan büyük olabilir ve @eq:gnc-cut yalnızca onun içindeki küçük yuvarlardan söz eder. Bu yüzden kazanç ancak iki ölçek sonra görünür.

::: figure fig:gnc-cut {fig=p8-gnc-cut width=0.72}
Düzlemde $900$ noktalı bir $A$ kümesinin $N = 4$ ile açgözlü bir kesimi. 1, 2, 3 numaralı yuvar parçaları, $a$ yarıçaplı çemberlerin içinde olup daha önceki hiçbir çemberin içermediği noktalardır. Çemberlerin dışındaki noktalar geri kalanı oluşturur ve bunların $14$ tanesi resmin dışındadır. Merkezlerin seçimi için $F(H)$, $H$'nin nokta sayısıdır; şekil yalnızca kesimin biçimini gösterir.
:::

## Bölüntüler

::: theorem thm:gnc-partition (Büyüme koşulundan bölüntüler) {lean="none: a tie is possible later; the statement has no probability in it"}
$\Delta(T) < \infty$ olsun ve $F$, büyüme koşulunu $c_0$ ve $r$ sabitleriyle ve $F(T) < \infty$ olacak şekilde sağlasın. O zaman $T$'nin, şunu sağlayan kabul edilebilir bir bölüntü dizisi vardır:
$$ \sup_{t \in T} \sum_{n=0}^\infty 2^{n/2} \Delta(A_n(t)) \le \frac{120 \, r}{c_0} F(T) + 6 \, \Delta(T) . $$ {#eq:gnc-partition}
:::

::: proof
$\Delta = 0$ ise bütün $n$ için $\mathcal{A}_n = \{T\}$ alın. $\Delta > 0$ ve $s = 2r \ge 4$ olsun.

*Kuruluş.* Her parça bir $k \in \{0, 1, 2, \ldots\}$ indisi alır ve şu geçerlidir:
$$ \text{indisi } k \ge 1 \text{ olan bir parça, yarıçapı şu olan bir açık yuvarın içindedir: } \tfrac12 \Delta s^{-k} . $$ {#eq:gnc-index}
Bu yüzden çapı en çok $\Delta s^{-k}$ olur ve bu $k = 0$ için de geçerlidir. $\mathcal{A}_0 = \{T\}$ olsun; burada $T$'nin indisi $0$'dır. $\mathcal{A}_n$ verilsin. İndisi $k$ olan her $A$ parçasını @lem:gnc-cut ile, $a = \frac12 \Delta s^{-k-1}$ ve $N = 2^{2^n}$ alarak kesin. Yuvar parçaları $k + 1$ indisini alır, geri kalan ise $k$ indisini korur. Bütün bu kümeler $\mathcal{A}_{n+1}$'i oluşturur. O zaman @eq:gnc-index yine geçerlidir ve $\lvert \mathcal{A}_{n+1} \rvert \le 2^{2^n} \cdot 2^{2^n} = 2^{2^{n+1}}$ olur.

*Bir dalın koşuları.* $t \in T$'yi sabit tutalım ve $A_n = A_n(t)$ yazalım. Bir düzeyden sonrakine geçerken $A_n$'nin indisi ya aynı kalır ya da $1$ artar. İndisin $k$ olduğu düzeyler $n_k, n_k + 1, \ldots, m_k$ olsun. Bunlara $k$ koşusu deriz. Böylece $n_0 = 0$ ve $n_{k+1} = m_k + 1$ olur. $n_k < m_k$ ise $A_{m_k}$, $A_{m_k - 1}$'in $a = \frac12 \Delta s^{-k-1}$ ile yapılan bir kesimindeki geri kalandır ve @eq:gnc-cut şunu verir:
$$ F\big( A_{m_k} \cap B(t, a/r) \big) \le F(A_{m_k - 1}) - \tfrac14 c_0 \, \Delta s^{-k-1} \, 2^{(m_k - 1)/2} . $$ {#eq:gnc-run}
Bir koşu sonsuz olamaz. Aksi hâlde aynı eşitsizlik $m_k$ yerine her büyük $m$ ile geçerli olurdu ve o zaman bütün büyük $m$ için $F(T) \ge \frac14 c_0 \Delta s^{-k-1} 2^{(m-1)/2}$ olurdu.

$b_k = \Delta s^{-k} \, 2^{m_k/2}$ koyalım. $k$ koşusunun düzeylerinin toplama katkısı en çok şudur:
$$ \Delta s^{-k} \sum_{n \le m_k} 2^{n/2} \le (2 + \sqrt2) \, b_k $$ {#eq:gnc-run-sum}
Burada @eq:gnc-partition içindeki toplam kastedilir. Bu yüzden $\sum_k b_k$ toplamını sınırlamamız gerekir.

*Uzun koşular.* $n_k < m_k$ olsun. @eq:gnc-run içinde yarıçap $a/r = \frac{1}{2r} \Delta s^{-k-1} = \Delta s^{-k-2}$ olur. $A_{n_{k+2}}$ parçasının indisi $k + 2$'dir. @eq:gnc-index gereğince noktalarının her birinin $t$'ye uzaklığı $\Delta s^{-k-2}$'den küçüktür. Bu yüzden $A_{n_{k+2}} \subseteq A_{m_k} \cap B(t, a/r)$ ve
$$ F(A_{m_k - 1}) - F(A_{n_{k+2}}) \ge \frac{c_0}{4s} \, \Delta s^{-k} \, 2^{(m_k - 1)/2} = \frac{c_0}{8 \sqrt2 \, r} \, b_k . $$ {#eq:gnc-long}
$k$ ve $k'$, $k < k'$ olmak üzere, pariteleri aynı olan uzun koşular olsun. O zaman $n_{k+2} \le n_{k'} \le m_{k'} - 1$ olur. Bu yüzden $m_k - 1$'den $n_{k+2}$'ye uzanan aralıklar, aynı pariteli uzun koşular için örtüşmez. $F(A_n)$, $n$ arttıkça azaldığından ve en az $0$ olduğundan, @eq:gnc-long eşitsizliğinin sol taraflarının toplamı her parite için en çok $F(T)$'dir. Dolayısıyla uzun koşuların $b_k$ sayılarının toplamı en çok $16 \sqrt2 \, r F(T)/c_0$ olur.

*Kısa koşular.* $n_k = m_k$ olsun. $k = 0$ ise $b_0 = \Delta$ olur. $k \ge 1$ ise $m_k = m_{k-1} + 1$ olur, bu yüzden $b_k = \frac{\sqrt2}{s} b_{k-1} \le \frac{\sqrt2}{4} b_{k-1}$.

*Toplam.* Her $M$ için
$$ \sum_{k \le M} b_k \le \frac{16 \sqrt2 \, r}{c_0} F(T) + \Delta + \frac{\sqrt2}{4} \sum_{k \le M} b_k . $$
Toplamı yalnız bırakın, $M \to \infty$ alın ve @eq:gnc-run-sum içindeki $2 + \sqrt2$ ile çarpın. $r F(T)/c_0$'ın çarpanı $(2 + \sqrt2) \, 16 \sqrt2 / (1 - \sqrt2/4) < 120$, $\Delta$'nın çarpanı ise $(2 + \sqrt2)/(1 - \sqrt2/4) < 6$ olur.
:::

@fig:gnc-tree bir dalı gösteriyor. Kısa bir koşuda çaplar, $2^{n/2}$ ağırlıklarının artışından daha hızlı azalır. Uzun bir koşuda çap sabitken ağırlık artar ve son terimin bedelini $F$ ödemek zorundadır.

::: figure fig:gnc-tree {fig=p8-gnc-tree width=0.95}
Bir bölüntü ağacının ilk beş düzeyi. Altında çizgiler olan her düğümde sağdaki son çizgi geri kalana gider. Öbür çizgiler yuvar parçalarına gider ve yalnızca bazı parçalar gösterilmiştir. Bir $t$ noktasının dalı renklidir ve bir düğümdeki sayı o düğümün indisidir. Bu dalın koşuları $0$ (düzey $0$ ile $2$ arası), $1$ (düzey $3$) ve $2$ (düzey $4$'ten başlayarak) koşularıdır.
:::

::: check chk:gnc-partition
1. Açgözlü seçim neden önce $F$'nin en büyük değerini alır? $t_l$'nin herhangi bir seçimi için ispat nerede başarısız olur?
2. $T$ sonlu olsun. Büyük $n$ için parçalar nasıl görünür ve @eq:gnc-partition içindeki toplam neden sonludur?
:::
