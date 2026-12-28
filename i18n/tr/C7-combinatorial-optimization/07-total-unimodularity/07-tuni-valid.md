---
title: Yapıdan gelen kesmeler
source: content/C7-combinatorial-optimization/07-total-unimodularity/07-tuni-valid.md
source_hash: "c1199fee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'de küçük bir sırt çantası vardır: ağırlıkları $7, 4, 6, 3, 8$, değerleri $36, 23, 29, 14, 41$ olan beş öğe ve 15 sınırı. 0/1 programı olarak bu şudur:
$$ \max 36x_1 + 23x_2 + 29x_3 + 14x_4 + 41x_5 \quad \text{kısıtlar:} \quad 7x_1 + 4x_2 + 6x_3 + 3x_4 + 8x_5 \le 15 . $$ {#eq:tuni-knapsack}
Gevşetmesi, kilogram başına değeri en iyi olan öğeleri önce alır (@prop:grd-fractional-knapsack). 1 ve 2 numaralı öğeleri ve 5 numaralı öğenin yarısını alır; değeri $79.5$'tir. Ama 1, 2 ve 5 numaralı öğelerin toplam ağırlığı 19'dur, dolayısıyla hiçbir tam sayılı çözümde üçü birden yoktur:
$$ x_1 + x_2 + x_5 \le 2 . $$
$(1, 1, 0, 0, \frac12)$ noktası bunu ihlal eder. Kesmeyi satırlar için hiç ağırlık kullanmadan bulduk. Yalnızca satırın ne *anlama geldiğine* baktık.

## Örtüler

Bu kısımda satır, $0 \le a_j \le b$ tam sayılarıyla $ax \le b$'dir, dolayısıyla her öğe tek başına sığar. $K$, $ax \le b$ olan $x \in \{0, 1\}^n$'lerin kümesi olsun; bir $J$ öğeler kümesi için de $K_J$, $j \notin J$ için $x_j = 0$ olan $x \in K$'lerin kümesi olsun. 0 noktası ve $j \in J$ olan $e_j$ birim vektörleri $K_J$'dedir. Demek ki $\operatorname{conv} K_J$ politopunun boyutu $\lvert J \rvert$'dir.

::: proposition prop:tuni-cover-inequality (Örtü eşitsizlikleri) {lean="none: Mathlib has no knapsack polytope"}
$C$ bir *örtü*, yani $\sum_{j \in C} a_j > b$ olan bir öğeler kümesi olsun. O zaman şu **örtü eşitsizliği** (cover inequality)
$$ \sum_{j \in C} x_j \le \lvert C \rvert - 1 $$ {#eq:tuni-cover}
bütün $x \in K$ için geçerlidir. $C$'nin her has alt kümesi sığıyorsa @eq:tuni-cover eşitsizliği $\operatorname{conv} K_C$'nin bir fasetini tanımlar.
:::

::: proof
Eşitsizlik bozulursa bütün $j \in C$ için $x_j = 1$ ve $ax > b$ olur. Şimdi $C$'nin her has alt kümesi sığsın. $i \in C$ için $C \setminus \{i\}$'nin geliş vektörü $K_C$'dedir ve eşitsizliği eşitlikle sağlar. Bu $\lvert C \rvert$ nokta $\chi^C - e_i$'dir ve $e_i$ vektörleri afin bağımsız olduğundan onlar da afin bağımsızdır. Demek ki yüzün boyutu $\lvert C \rvert - 1$'dir.
:::

Her has alt kümesi sığıyorsa $C$'ye *en küçük örtü* deriz. Örnekte bunlardan yedi tane vardır:
$$ \{1, 2, 3\}, \ \{1, 3, 4\}, \ \{1, 2, 5\}, \ \{1, 3, 5\}, \ \{2, 3, 5\}, \ \{1, 4, 5\}, \ \{3, 4, 5\} . $$
@fig:tuni-cover yalnızca 1, 2 ve 5 numaralı öğeleri gösterir. Ağırlıkların eşitsizliği küpün köşesini eğik keser ve tam sayılı olmayan köşeler oluşturur. Örtü eşitsizliği üç tam sayı noktasından geçer.

::: figure fig:tuni-cover {fig=c7-tuni-cover width=0.92}
Küpün $(x_1, x_2, x_5)$ noktaları. Sol: $7x_1 + 4x_2 + 8x_5 \le 15$ satırıyla $(1, 1, \frac12)$ ve $(\frac37, 1, 1)$ köşeleri vardır. Sağ: $x_1 + x_2 + x_5 \le 2$ ile bütün köşeler tam sayılıdır.
:::

İhlal edilen bir örtü eşitsizliğini nasıl buluruz? @eq:tuni-cover eşitsizliğini $\sum_{j \in C} (1 - x_j) \ge 1$ olarak yazın. Bir $x$ noktası için, $1 - x_j \ge 0$ sayılarının toplamı en küçük olan bir örtü ararız. Bu, başka bir sırt çantası problemidir: maliyetler $1 - x_j$'dir ve ağırlık en az $b + 1$ olmalıdır. $0, \dots, b + 1$ ağırlıkları üzerinde bir tablo onu, @thm:dyp-knapsack teoremindeki gibi $O(nb)$ toplamayla çözer. Demek ki küçük bir $b$ sınırı için ayırma problemi (@def:pldy-separation-problem) kolaydır.

## Yükseltme

$\{1, 3, 5\}$ örtüsü $x_1 + x_3 + x_5 \le 2$ verir. 2 numaralı öğe ona katılabilir mi? 2 numaralı öğeyi alırsak $15 - 4 = 11$ için yer kalır. O zaman 1, 3, 5 numaralı öğelerden yalnızca biri sığar. Demek ki $x_1 + x_2 + x_3 + x_5 \le 2$ bile geçerlidir. Yeni eşitsizlik daha güçlüdür ve bize küçük bir sırt çantası problemine mal oldu.

::: proposition prop:tuni-lifting (Yükseltme) {lean="none: Mathlib has no knapsack polytope"}
$j \notin J$ için $\alpha_j = 0$ olmak üzere $K_J$ üzerinde $\alpha x \le \beta$ geçerli olsun. $k \notin J$ ve
$$ z = \max \{\alpha x : x \in K_J, \ ax \le b - a_k\} . $$
olsun. O zaman $K_{J \cup \{k\}}$ üzerinde $\alpha x + \gamma x_k \le \beta$, ancak ve ancak $\gamma \le \beta - z$ ise geçerlidir. $\alpha x \le \beta$, $\operatorname{conv} K_J$'nin bir fasetini tanımlıyorsa $\gamma = \beta - z$ ile yeni eşitsizlik $\operatorname{conv} K_{J \cup \{k\}}$'nin bir fasetini tanımlar.
:::

::: proof
$x_k = 0$ olan noktalar için yeni eşitsizlik eskisidir. $x_k = 1$ olan noktalar, $x \in K_J$ ve $ax \le b - a_k$ olan $x + e_k$'lerdir. Eşitsizlik bunların hepsi için ancak ve ancak $z + \gamma \le \beta$ ise geçerlidir. $x = 0$'a izin verildiğinden maksimum vardır.

İkinci kısım için: sonlu bir kümenin örtüsünün bir faseti, kümenin bazı noktalarının örtüsü olduğundan, faset $K_J$'nin $\lvert J \rvert$ afin bağımsız noktasını içerir. Bunlar yeni eşitsizliği eşitlikle sağlar. $x$, $z$ değerine ulaşıyorsa $x + e_k$ da eşitliği sağlar ve öbürlerinden afin bağımsızdır, çünkü yalnızca onun $k$ elemanı 0 değildir. Demek ki yeni yüzün boyutu en az $\lvert J \rvert$'dir. $\alpha \neq 0$ olduğundan politopun tamamı değildir. Demek ki bir fasettir.
:::

$J = C$ ile başlar ve öbür öğeleri birbiri ardına ekleriz. Sonunda $\operatorname{conv} K$'nin bir fasetini elde ederiz. Sonuç sıraya bağlıdır. $C = \{1, 3, 5\}$ için şunları elde ederiz:
$$ x_1 + x_2 + x_3 + x_5 \le 2 \ \text{ (önce 2, sonra 4)}, \qquad x_1 + x_3 + x_4 + x_5 \le 2 \ \text{ (önce 4, sonra 2)} . $$
1'den büyük katsayılar da ortaya çıkar. $4, 6, 3, 5, 8$ ağırlıkları, 11 sınırı ve $\{1, 2, 4\}$ örtüsü için 5, 3 sırası $x_1 + x_2 + x_4 + 2x_5 \le 2$ verir.

## Klikler ve uzunluğu tek sayı olan döngüler

$G = (V, E)$ ilmeksiz bir çizge olsun. $G$'nin bağımsız kümeleri, $x \in \{0, 1\}^V$ olmak üzere bütün $uv$ ayrıtları için $x_u + x_v \le 1$'in çözümleridir. Bütün elemanları $\frac12$ olan nokta gevşetmeyi sağlar, dolayısıyla gevşetmenin değeri, en iyi kümenin bir köşesi olan bir tam çizge için bile en az $\frac12 \lvert V \rvert$'dir. Yapı daha iyi eşitsizlikler verir:

- $Q$'nun köşeleri ikişer ikişer komşuysa $x(Q) \le 1$'dir, çünkü bağımsız bir kümenin $Q$'da en çok bir köşesi vardır. Bu bir *klik eşitsizliği*dir.
- $C$, $2k + 1$ köşeli bir döngüyse $x(V(C)) \le k$'dir. Bu bir *tek döngü eşitsizliği*dir. Onu, $C$'nin ayrıtlarından $\frac12$ ağırlıklarıyla bir yuvarlamayla elde ederiz.

@exr:tuni-clique-rounds alıştırmasında klik eşitsizliklerini birkaç turla elde edersiniz. @exr:tuni-odd-cycles alıştırmasında tek döngü eşitsizliklerini en kısa yollarla ayırırsınız. Klik eşitsizlikleri için ayırma NP-zordur. $x$'in bütün elemanları $\frac1k$ ise soru, $G$'nin ikişer ikişer komşu $k$'den çok köşesi olup olmadığı, yani $G$'nin tümleyeninin bu büyüklükte bir bağımsız kümesi olup olmadığıdır (@prop:ckl-independent-set).

::: pitfall pit:tuni-cover (Bir örtü bir satıra aittir)
Bir örtü eşitsizliği programın tamamı için geçerlidir, çünkü programın her satırı sağlanmalıdır. Ama yükseltilmiş bir katsayı, bir satır için ve hâlâ serbest olan *bütün* bilinmeyenler için hesaplanır. Bazı bilinmeyenler yükseltmeden önce sabitlenmişse eşitsizlik yalnızca bu sabit değerleri olan noktalar için geçerlidir.
:::

::: check chk:tuni-valid
1. $(\frac57, 1, 1, 0, 0)$ noktası hangi örtü eşitsizliğini ihlal eder?
2. $\{1, 2, 3\}$ örtü eşitsizliğini 5 numaralı öğeyle yükseltin.
3. $\operatorname{conv} K$'nin boyutunun $n$ olmasını istersek neden her öğe sığmalıdır?
4. Üç köşeli bir döngünün hangi eşitsizliği hem klik eşitsizliği hem de tek döngü eşitsizliğidir?
:::
