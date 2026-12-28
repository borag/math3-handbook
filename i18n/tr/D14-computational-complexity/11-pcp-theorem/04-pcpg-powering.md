---
title: Kuvvet alma
source: content/D14-computational-complexity/11-pcp-theorem/04-pcpg-powering.md
source_hash: "692a19a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Az sayıda ayrıt kötüyse rastgele bir ayrıt bunu neredeyse hiçbir zaman göstermez. $t$ adımlı bir yürüyüş $t$ ayrıt görür. Öyleyse yeni ayrıtlar yürüyüşler olsun.

## Kısıt olarak yürüyüşler

$G$, $d$-düzenli bir kısıt çizgesi olsun. Her köşede, köşenin $d$ ayrıtını numaralayın; bir ilmek bir numara alır. $t$ adımlı bir $w$ *yürüyüşü*, her $e_i$ ayrıtı $v_{i-1}$ ile $v_i$'yi birleştirmek üzere, bir $v_0, e_1, v_1, \dots, e_t, v_t$ listesidir. $n d^t$ yürüyüş vardır. Bir *düzgün yürüyüş*, bunlardan düzgün dağılımla seçilen biridir: $v_0$ başlangıcı düzgün dağılımlıdır ve her adım, bulunulan köşedeki ayrıtlardan birini düzgün dağılımla seçip kullanır.

::: definition def:pcpg-power (Bir kısıt çizgesinin kuvveti) {lean="none: Mathlib has no constraint graphs"}
$G = (V, E, \Sigma, C)$, $d$-düzenli bir kısıt çizgesi ve $t \geq 1$ olsun. $B(v)$, $v$'ye uzaklığı en çok $t$ olan köşelerin kümesi olsun. En çok $b = 1 + d + \dots + d^t$ elemanı vardır. $G$'yi, onun *kuvveti* olan aşağıdaki $G^t$ kısıt çizgesine dönüştüren işleme **kısıt çizgesinin kuvveti** (powering of a constraint graph) denir.

1. Köşeleri $G$'nin köşeleridir. Alfabesi $\Sigma^b$'dir. $v$ köşesinin bir $a_v$ harfi, $B(v)$'nin her köşesi için, sabit bir sırada, kelimenin bir yeri olmak üzere, bir $a_v \colon B(v) \to \Sigma$ fonksiyonu olarak okunur. Öbür yerler göz ardı edilir. $a_v(u)$'ya $v$'nin $u$ hakkındaki *görüşü* deriz.
2. $t$ adımlı her $w$ yürüyüşü için $v_0$ ile $v_t$ arasında bir ayrıt vardır. Her $i = 1, \dots, t$ için $(a(v_{i-1}), a'(v_i))$ ikilisi $e_i$'nin kısıtını sağlıyorsa, $v_0$'daki $a$ ve $v_t$'deki $a'$ harfleri bu ayrıtı sağlar.
:::

Bütün $v_i$'lerin iki uca da uzaklığı en çok $t$'dir, dolayısıyla görüşler vardır. Her köşe $d^t$ yürüyüşün başlangıcıdır ve yürüyüşler ters çevrilebildiğinden $d^t$ yürüyüşün de sonudur. $v_0 = v_t$ olan bir yürüyüş bir ilmek verir. $dn \leq 2|E|$ olduğundan ayrıtların sayısı $n d^t \leq 2 d^{t-1} |E|$'dir. Sabit $d$ ve $t$ için bu, bir sabit çarpı $|E|$'dir ve alfabe de bir sabittir. Büyük bir sabittir: büyüklüğü $|\Sigma|^b$'dir. @fig:pcpg-walk bir yürüyüşü ve adımlarından birine ait görüşleri gösterir.

::: figure fig:pcpg-walk {fig=d14-pcpg-walk width=0.95}
$t = 7$ adımlı bir yürüyüş. $v_3$'ten $v_4$'e giden adım için kısıt, $v_0$'ın $v_3$ hakkındaki görüşünü $v_7$'nin $v_4$ hakkındaki görüşüyle karşılaştırır.
:::

$\sigma$, $G$'nin hiçbir ayrıtını ihlal etmiyorsa $a_v(u) = \sigma(u)$ görüşleri $G^t$'nin hiçbir ayrıtını ihlal etmez. Demek ki $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G^t) = 0$ olur.

Programda $b$, en büyük yuvarın büyüklüğüdür. $G^t$'nin bir harfi, $K$ tabanında yazılan, $K^b$'den küçük bir sayıdır ve $i$ numaralı basamağı, yuvardaki $i$ numaralı köşe hakkındaki görüştür. `from[v]` değeri $v$'den başlayan adımları listeler. Bir `step`, `from` ve `to` köşelerini ve ayrıtının bu yöndeki `ok` testini içerir. `ball[v]` değeri artan sırada $B(v)$'dir ve `Opinion(a, i, k)`, $a$'nın $k$ tabanındaki $i$ numaralı basamağıdır.

```go file=examples/D14/pcp/power.go region=power
// Power returns the graph G^t. It has one edge for each walk with t steps, from its first vertex to its
// last one. A letter of G^t is a list of letters of G, one for each vertex of the ball with radius t.
func (g Graph) Power(t int) Graph {
    from, ball := g.steps(), g.balls(t)
    p := Graph{N: g.N, K: 1}
    for range slices.MaxFunc(ball, func(b, c []int) int { return len(b) - len(c) }) {
        p.K *= g.K
    }
    says := func(v, a, u int) int { return Opinion(a, slices.Index(ball[v], u), g.K) }
    var extend func(walk []step)
    extend = func(walk []step) {
        first, last := walk[0].from, walk[len(walk)-1].to
        if len(walk) == t {
            walk = slices.Clone(walk)
            p.Edges = append(p.Edges, Edge{first, last, func(a, b int) bool {
                for _, s := range walk {
                    if !s.ok(says(first, a, s.from), says(last, b, s.to)) {
                        return false
                    }
                }
                return true
            }})
            return
        }
        for _, s := range from[last] {
            extend(append(walk, s))
        }
    }
    for v := range g.N {
        for _, s := range from[v] {
            extend([]step{s})
        }
    }
    return p
}
```

::: example ex:pcpg-cycle-powers (Bir döngünün kuvvetleri)
$5$ köşeli döngüyü, iki rengi ve “farklı” kısıtını alın. Bu çizge $2$-düzenlidir ve $5 \cdot 2^t$ yürüyüşü vardır. Sonra her köşeye, her zaman doğru olan bir ilmek verin. Şimdi çizge $3$-düzenlidir ve $5 \cdot 3^t$ yürüyüşü vardır. Yuvarların $t = 1$ için $3$, $t = 2, 3$ için $5$ köşesi vardır, dolayısıyla alfabelerin $8$, $32$ ve $32$ harfi vardır. Bütün $8^5$ ya da $32^5$ atama üzerinde tam bir arama, ihlal edilen yürüyüşlerin sayılarını verir:

| çizge | $G$ | $G^1$ | $G^2$ | $G^3$ |
| --- | --- | --- | --- | --- |
| döngü | $1/5$ | $2/10$ | $0/20$ | $12/40$ |
| ilmekli döngü | $1/10$ | $2/15$ | $8/45$ | $30/135$ |

İlmekler olmadan sağlanmama değeri $t = 2$ için $0$'a düşer. Bir yürüyüşün ilk adımı $v_0$'a kendisini, $v_2$'ye ise $v_2$'nin bir komşusunu sorar. İkinci adım $v_0$'a bir komşusunu, $v_2$'ye kendisini sorar. Demek ki her köşe kendisi için birinci rengi, iki komşusu için de ikinci rengi söyleyebilir ve bütün yürüyüşler sağlanır. İlmeklerle sağlanmama değeri $0.1$'den $0.133$, $0.178$ ve $0.222$ değerlerine büyür. İlmekler iki tür adımı karıştırır ve bir köşe, ilmek olmayan adımlarının sayısı çift sayı olan bir yürüyüşten sonra da tek sayı olan bir yürüyüşten sonra da aynı şeyi söylemek zorundadır.
:::

## Büyütme

::: theorem thm:pcpg-powering (Aralık büyütme) {lean="none: Mathlib has no constraint graphs; the proof needs the spectral bound for walks"}
$d$, $1 \leq \ell < d$ ve $s \geq 2$ tam sayılar, $\lambda < d$ gerçek bir sayı olsun. Yalnızca bu dört sayıya bağlı olan ve şu özelliği sağlayan bir $\beta > 0$ vardır. $G$, $s$ harfli bir alfabesi olan ve $\lambda(G) \leq \lambda$ koşulunu sağlayan $d$-düzenli bir kısıt çizgesi olsun. Her köşenin en az $\ell$ ilmeği olsun ve her harf her ilmeğin kısıtını sağlasın. O zaman her $t \geq 1$ için
$$ \mathrm{UNSAT}(G^t) \geq \beta \sqrt t \cdot \min \Bigl( \mathrm{UNSAT}(G), \frac1t \Bigr) , $$ {#eq:pcpg-powering}
olur ve $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G^t) = 0$ olur. $p = \frac{\ell}{d}$ ile şu değer alınabilir:
$$ \beta = \frac{\kappa^4}{4} \Bigl( 1 + \frac{d}{d - \lambda} \Bigr)^{-1} , \qquad \kappa = \frac{1}{2s} \exp \Bigl( - \frac{4 + \sqrt{2s}}{p} \Bigr) . $$ {#eq:pcpg-beta}
:::

Bu, **aralık büyütme**dir (gap amplification). İspatın planı dört adımdan oluşur.

1. $G^t$'nin bir atamasından, her köşe hakkındaki en yaygın görüşü alırız. Bu, $G$'nin bir $\sigma$ atamasıdır, dolayısıyla en az $\mathrm{UNSAT}(G) |E|$ ayrıttan oluşan bir $F$ kümesini ihlal eder.
2. Yalnızca yürüyüşün ortasında, yaklaşık $\sqrt t$ adımlık bir penceredeki adımlara bakarız. Pencerede iki uç da en az $\kappa$ olasılıkla $\sigma$ ile aynı görüştedir. Bunun için ilmekler gerekir.
3. Demek ki penceredeki, bir hata gösteren adımların beklenen $N$ sayısı, en az $\kappa^2$ çarpı $F$'nin oranı çarpı pencerenin uzunluğudur.
4. Bir genişleticide bu hatalar yığın hâlinde gelmez. Bu, $\mathbb{E}(N^2)$'yi sınırlar ve o zaman $N > 0$ olmasının olasılığı, $N$'nin beklenen değerine yakındır.

4\. adımla başlıyoruz. $n$ köşeli $d$-düzenli bir çizgede $F$, ilmek içermeyen bir ayrıt kümesi olsun. Bir düzgün yürüyüş, verilen bir adımda $F$'nin bir ayrıtını $p_F = \frac{2|F|}{dn}$ olasılıkla kullanır, çünkü adımdan önceki köşe düzgün dağılımlıdır ve $F$'nin her ayrıtı iki yönde kullanılabilir. $|E| \leq dn \leq 2|E|$ olduğundan
$$ \frac{|F|}{|E|} \leq p_F \leq \frac{2 |F|}{|E|} , $$ {#eq:pcpg-part}
olur.

::: lemma lem:pcpg-edge-walk (Yürüyüşler çok sık geri dönmez) {lean="none: the spectral bound for a walk is not in Mathlib"}
$G$, $n$ köşeli $d$-düzenli bir çizge, $\lambda = \lambda(G)$ ve $F$, ilmek olmayan ayrıtların boş olmayan bir kümesi olsun. $F$'nin bir ayrıtını düzgün dağılımla, iki ucundan birini de düzgün dağılımla seçin ve orada bir yürüyüş başlatın. Her $i \geq 1$ için yürüyüşün $i$ numaralı adımının $F$'nin bir ayrıtını kullanma olasılığı en çok şudur:
$$ \frac{2 |F|}{dn} + \Bigl( \frac{\lambda}{d} \Bigr)^{i - 1} \leq \frac{2 |F|}{|E|} + \Bigl( \frac{\lambda}{d} \Bigr)^{i - 1} . $$
:::

::: proof
$f(v) \leq d$, $F$'nin $v$'deki ayrıtlarının sayısı olsun. Başlangıcın dağılımı, $x(v) = \frac{f(v)}{2|F|}$ olan $x$'tir. $A$ komşuluk matrisi olmak üzere $W = \frac1d A$ olsun. $i$ numaralı adımdan önce yürüyüşün dağılımı $W^{i-1} x$'tir ve $v$'den sonraki adım $\frac{f(v)}{d}$ olasılıkla $F$ içindedir. Demek ki söz konusu olasılık şudur:
$$ \sum_v \frac{f(v)}{d} (W^{i-1} x)(v) = \frac{2|F|}{d} \, \langle x, W^{i-1} x \rangle . $$
$x = \frac1n \mathbf{1} + z$ yazın. $z$'nin elemanlarının toplamı $0$'dır, dolayısıyla $z$, $\mathbf{1}$'e ortogonaldir. Özvektörlerden oluşan ortonormal bir tabanda $W^{i-1}$, $z$'nin her parçasını mutlak değeri en çok $(\lambda/d)^{i-1}$ olan bir çarpanla çarpar. @prop:orth-parseval gereğince
$$ \langle x, W^{i-1} x \rangle = \frac1n + \langle z, W^{i-1} z \rangle \leq \frac1n + \Bigl( \frac{\lambda}{d} \Bigr)^{i-1} \|x\|^2 . $$
Son olarak $\|x\|^2 \leq \max_v x(v) \cdot \sum_v x(v) \leq \frac{d}{2|F|}$ olur. $\frac{2|F|}{d}$ ile çarpın. İkinci biçim $|E| \leq dn$'den çıkar.
:::

## Pencere

$t \geq 1$ için $J \geq 0$, $J^2 \leq t - 1$ olan ve $t - 1 - J$'nin çift sayı olduğu en büyük tam sayı olsun. $k_0 = \frac{t - 1 - J}{2} \geq 0$ koyun. Yürüyüşün bir adımı, $0 \leq j \leq J$ olmak üzere kendisinden önce tam olarak $k_0 + j$ adım varsa *pencerededir*. O zaman ondan sonra $t - 1 - k_0 - j = k_0 + (J - j)$ adım gelir. Demek ki iki yanda da en az $k_0$ ve en çok $k_0 + J$ adım vardır.

Pencerenin $J + 1$ adımı vardır ve $J + 1 \geq \frac12 \sqrt t$'dir: $J + 2$ fazla büyük olduğundan $(J + 2)^2 \geq t$ ve $J + 1 \geq \frac12 (J + 2)$ olur. Ayrıca
$$ J^2 \leq 4 k_0 \quad \text{şu durum dışında: } t = 2 . $$ {#eq:pcpg-window}
$J = 0$ için sol taraf $0$'dır. $J = 1$ için eşitsizlik $k_0 \geq 1$ ise geçerlidir; $k_0 = 0$ ise $t = 2$ demektir. $J \geq 2$ için $J^2 \leq t - 1 = 2 k_0 + J \leq 2 k_0 + \frac12 J^2$ olur.

$G^t$'nin bir $a$ atamasını sabitleyin. Bir $u$ köşesi için $\sigma(u)$ onun *yaygın harfi* olsun: $y$, $u$'dan başlayan $k_0$ adımlı bir düzgün yürüyüşün sonu olmak üzere, $a_y(u)$'nun en olası değeri. Beraberlik varsa böyle harflerin ilkini alın. $y$ köşesinin $u$'ya uzaklığı en çok $k_0 < t$'dir, dolayısıyla $a_y(u)$ bir görüştür.

::: lemma lem:pcpg-loops (Pencere yaygın harfle uyuşur) {lean="none: a step in a proof about constraint graphs, which Mathlib does not have"}
$G$, $t$, $p$ ve $\kappa$, @thm:pcpg-powering içindeki gibi olsun. $0 \leq j \leq J$ olsun, $u$ bir köşe ve $y$, $u$'dan başlayan $k_0 + j$ adımlı bir düzgün yürüyüşün sonu olsun. O zaman en az $\kappa$ olasılıkla $a_y(u) = \sigma(u)$ olur.
:::

Fikir: $k_0 + j$ adımlı bir yürüyüşü $k_0$ adımlı bir yürüyüşten ayırt etmek zordur, çünkü adımlardan kaçının ilmek olduğunu bilmeyiz.

::: proof
Her köşede ilmeklerin $\ell$ tanesini işaretleyin. Bir adım işaretli bir ilmek kullanıyorsa *boştur*. Bunun olasılığı her köşede $p$'dir. Demek ki $k$ adımlı bir yürüyüşte, boş olmayan adımların $M$ sayısının dağılımı, $k$ denemeli ve $1 - p$ olasılıklı binom dağılımıdır ve
$$ P_k(m) = \Pr[M = m] = \binom{k}{m} (1 - p)^m p^{k - m} . $$
olur. $M = m$ verilmişse $y$ sonu, hiçbir işaretli ilmek kullanmayan $m$ adımlı bir yürüyüşün sonudur. Demek ki $M = m$ koşulu altında $a_y(u) = \sigma(u)$ olmasının $g(m)$ olasılığı $k$'ye bağlı değildir. $k$ adım için olasılık $\sum_m P_k(m) g(m)$'dir. $k = k_0$ için bu en az $\frac1s$'dir, çünkü $\sigma(u)$, $s$ harfin en olasısıdır.

*Küçük durumlar.* $j = 0$ ise $\kappa < \frac1s$ olduğundan iş biter. $t = 2$ ve $j = 1$ ise $k_0 = 0$ ve $\sigma(u) = a_u(u)$ olur. Tek adım $p$ olasılıkla boştur ve o zaman $y = u$'dur. $e^x > x$'ten $\kappa \leq e^{-4/p} < \frac p4 < p$ elde ederiz.

*Öbür durumlar.* Şimdi $j \geq 1$, $t \neq 2$ ve $k_0 \geq 1$'dir. $P_{k_0 + j}$'yi $P_{k_0}$ ile karşılaştırırız. $m \leq k_0$ ve $m = (1 - p) k_0 + \delta$ için
$$ \frac{P_{k_0 + j}(m)}{P_{k_0}(m)} = \prod_{i=1}^{j} \frac{(k_0 + i) p}{k_0 + i - m} = \prod_{i=1}^{j} \Bigl( 1 + \frac{(1 - p) i - \delta}{(k_0 + i) p} \Bigr)^{-1} , $$
olur, çünkü $k_0 + i - m = (k_0 + i) p + (1 - p) i - \delta$'dır ve bu sayı pozitiftir. $(1 - p) i - \delta$ payı en çok $j + |\delta|$'dır. $1 + x \leq e^x$'ten şunu elde ederiz:
$$ \frac{P_{k_0 + j}(m)}{P_{k_0}(m)} \geq \exp \Bigl( - \frac{j (j + |\delta|)}{k_0 \, p} \Bigr) . $$ {#eq:pcpg-ratio}
$|\delta| \leq \sqrt{s k_0 / 2}$ olan $m$ sayıları için, @eq:pcpg-window eşitsizliğinden $j \leq J \leq 2 \sqrt{k_0}$'ı kullanın. Üs en az şudur:
$$ - \frac{2 \sqrt{k_0} \, \bigl( 2 \sqrt{k_0} + \sqrt{s k_0 / 2} \, \bigr)}{k_0 \, p} = - \frac{4 + \sqrt{2s}}{p} . $$
$k_0$ adım için $M$'nin varyansı $k_0 p (1 - p) \leq \frac{k_0}{4}$'tür. Chebyshev eşitsizliği (@thm:chebyshev-inequality) gereğince $|\delta| > \sqrt{s k_0/2}$ olmasının olasılığı en çok $\frac{k_0 / 4}{s k_0 / 2} = \frac{1}{2s}$'dir. Demek ki $|\delta| \leq \sqrt{s k_0 / 2}$ olan $m$ sayıları $\sum_m P_{k_0}(m) g(m) \geq \frac1s$ toplamına en az $\frac{1}{2s}$ katar. @eq:pcpg-ratio gereğince bunlar $\sum_m P_{k_0 + j}(m) g(m)$ toplamına en az $\frac{1}{2s} \exp \bigl( - \frac{4 + \sqrt{2s}}{p} \bigr) = \kappa$ katar.
:::

## İkinci moment

::: proof (@thm:pcpg-powering teoreminin ispatı)
Yukarıda $\mathrm{UNSAT}(G) = 0$ ise $\mathrm{UNSAT}(G^t) = 0$ olduğunu gördük. $\mathrm{UNSAT}(G) > 0$ olsun. $G^t$'nin herhangi bir $a$ atamasını, onun $\sigma$ yaygın harflerini ve $G$'nin $\sigma$'nın ihlal ettiği ayrıtlarının $F$ kümesini alın. O zaman $|F| \geq \mathrm{UNSAT}(G) |E| > 0$ olur ve $F$'nin ilmeği yoktur. $t$ adımlı bir düzgün yürüyüş seçin.

*Beklenen değer.* Penceredeki bir $i$ adımı için $A_i$ şu olay olsun:
$$ e_i \in F , \qquad a_{v_0}(v_{i-1}) = \sigma(v_{i-1}) , \qquad a_{v_t}(v_i) = \sigma(v_i) . $$
$A_i$ gerçekleşirse $(a_{v_0}(v_{i-1}), a_{v_t}(v_i))$, $e_i$'nin kısıtını sağlamaz ve $a$, $G^t$'nin yürüyüşe ait ayrıtını ihlal eder. $(v_{i-1}, e_i)$ ikilisi, bir köşe ve o köşedeki bir ayrıttan oluşan $dn$ ikili arasında düzgün dağılımlıdır, dolayısıyla $e_i \in F$ olmasının olasılığı $p_F$'dir. Bu ikili verilmişse, yürüyüşün adımdan önceki kısmı, geriye doğru okunduğunda, $v_{i-1}$'den başlayan bir düzgün yürüyüştür ve ondan sonraki kısmı $v_i$'den başlayan bir düzgün yürüyüştür. İki kısım bağımsızdır ve her ikisinin de $k_0$ ile $k_0 + J$ arasında adımı vardır. @lem:pcpg-loops gereğince $\Pr(A_i) \geq \kappa^2 p_F$ olur. $N$, penceredeki, $A_i$'nin gerçekleştiği adımların sayısı olsun. O zaman
$$ \mathbb{E}(N) \geq (J + 1) \, \kappa^2 \, p_F . $$

*İkinci moment.* $N' \geq N$, penceredeki, $e_i \in F$ olan adımların sayısı olsun. $i < i'$ için $e_i \in F$ koşulunu ele alın. O zaman $v_i$, $F$'nin düzgün dağılımla seçilen bir ayrıtının düzgün dağılımla seçilen bir ucudur ve $i'$ numaralı adım, $v_i$'den başlayan bir yürüyüşün $i' - i$ numaralı adımıdır. @lem:pcpg-edge-walk gereğince
$$ \Pr[e_i \in F, \, e_{i'} \in F] \leq p_F \Bigl( p_F + \Bigl( \frac{\lambda}{d} \Bigr)^{i' - i - 1} \Bigr) . $$
Kuvvetlerin $i'$ üzerinden toplamı en çok $\frac{d}{d - \lambda}$'dır. $D = 1 + \frac{2d}{d - \lambda}$ koyun. O zaman
$$ \mathbb{E}(N^2) \leq \mathbb{E}(N'^2) \leq (J + 1) p_F + 2 (J + 1) p_F \Bigl( (J + 1) p_F + \frac{d}{d - \lambda} \Bigr) = (J + 1) p_F \bigl( D + 2 (J + 1) p_F \bigr) . $$

*Sonuç.* $N > 0$ ise $X = 1$, aksi hâlde $X = 0$ olsun. O zaman $N = N X$ olur ve Cauchy-Schwarz eşitsizliği $\mathbb{E}(N)^2 \leq \mathbb{E}(N^2) \Pr(N > 0)$ verir. Demek ki
$$ \Pr(N > 0) \geq \frac{\kappa^4 (J + 1) p_F}{D + 2 (J + 1) p_F} . $$
Sağ taraf $(J + 1) p_F$ ile büyür. $\mu = \min(\mathrm{UNSAT}(G), \frac1t)$ koyun. @eq:pcpg-part gereğince $(J + 1) p_F \geq \frac12 \sqrt t \, \mu$ olur ve $\sqrt t \, \mu \leq 1$'dir. Buna göre $a$, $G^t$'nin ayrıtlarının en az şu oranını ihlal eder:
$$ \frac{\kappa^4 \, \frac12 \sqrt t \, \mu}{D + \sqrt t \, \mu} \geq \frac{\kappa^4}{2 (D + 1)} \sqrt t \, \mu $$
Ayrıca $2 (D + 1) = 4 \bigl( 1 + \frac{d}{d - \lambda} \bigr)$'dır. Bu, $G^t$'nin her $a$ ataması için geçerlidir.
:::

$\sqrt t$'nin nedeni penceredir. $t$ adımda boş adımların sayısı yaklaşık $\sqrt t$ kadar oynar, dolayısıyla yalnızca uzunlukları $O(\sqrt t)$ kadar farklı olan yürüyüşler birbirine benzer. @exr:pcpg-square-root bunu kesinleştirir.

Teoremde, $t$'yi büyük alırsak aralık istediğimiz herhangi bir çarpanla büyür. $G$'nin derecesi ve sabitler değişmez. Ama $G^t$'nin alfabesi $t$'ye bağlıdır, dolayısıyla teorem sonuca aynı $\beta$ ile ikinci kez uygulanamaz. Sonraki dört kısım alfabeyi sabit bir büyüklüğe geri getirir.

::: check chk:pcpg-powering
1. $10$ köşeli $4$-düzenli bir $G$ çizgesi için $G^3$'ün kaç ayrıtı vardır?
2. $t = 1, 2, 3, 10$ için $J$ ve $k_0$'ı hesaplayın.
3. İspat $\lambda < d$ olmasını nerede kullanır?
:::
