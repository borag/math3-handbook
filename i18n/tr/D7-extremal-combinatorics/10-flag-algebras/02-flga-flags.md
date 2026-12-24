---
title: Tipler, bayraklar ve yoğunluklar
source: content/D7-extremal-combinatorics/10-flag-algebras/02-flga-flags.md
source_hash: "0572afd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İşaretli köşeleri olan çizgeler

Bütün bölüm için çizgelerden oluşan bir $\mathcal{G}$ sınıfını sabit tutalım. Bu, bütün çizgelerin sınıfı olabilir ya da bir $H$ için $H$ içermeyen bütün çizgelerin sınıfı olabilir. Üç özelliğe ihtiyacımız var. Sınıfın bir üyesine izomorf olan her çizge sınıfın üyesidir. Bir üyenin her üretilmiş alt çizgesi sınıfın üyesidir. Her $n \ge 0$ için $n$ köşeli bir üye vardır. $H$ içermeyen çizgeler için, $H$'nin en az bir ayrıtı varsa üçü de sağlanır, çünkü ayrıtı olmayan çizgeler sınıfın üyesidir. Şimdi $k$ köşeyi işaretleyelim ve onlara numara verelim.

::: definition def:flga-type (Tip)
Büyüklüğü $k \ge 0$ olan bir *tip*, köşe kümesi $[k]$ olan bir $\sigma \in \mathcal{G}$ çizgesidir. Büyüklüğü 0 olan yalnız bir tip vardır: $\emptyset$ ile yazılan boş tip.
:::

Numaraları farklı olan izomorf tipler farklı sayılır. Köşeleri 1, 2, 3 ve ayrıtı $12$ olan tip, ayrıtı $13$ olan tip değildir. Büyüklüğü 1 olan yalnız bir tip vardır ve $1$ ile yazılır.

::: definition def:flga-flag (Bayrak)
$\sigma$, büyüklüğü $k$ olan bir tip olsun. $\sigma$ için **bir tipin bayrağı** (flag of a type) ya da *$\sigma$-bayrağı*, bir $F = (M, \theta)$ ikilisidir; burada $M \in \mathcal{G}$ bir çizge, $\theta \colon [k] \to V(M)$ birebir bir dönüşümdür. Koşul şudur: $i$ ile $j$ köşeleri $\sigma$ içinde ancak ve ancak $\theta(i)$ ile $\theta(j)$ köşeleri $M$ içinde komşu ise komşudur. $\theta(1), \dots, \theta(k)$ köşelerine *kökler* denir. $F$'nin *büyüklüğü*, kökler de içinde olmak üzere $M$'nin bütün köşelerinin sayısıdır.

$(M, \theta)$ ve $(M', \theta')$ $\sigma$-bayraklarının bir izomorfizması, ayrıtları ve eksik ayrıtları koruyan ve her $i \in [k]$ için $\alpha(\theta(i)) = \theta'(i)$ eşitliğini sağlayan birebir örten bir $\alpha \colon V(M) \to V(M')$ dönüşümüdür.
:::

Her $\ell \ge k$ için $\mathcal{F}^\sigma_\ell$, büyüklüğü $\ell$ olan $\sigma$-bayraklarının kümesi olsun; burada izomorf bayraklar bir sayılır. $\sigma = \emptyset$ için bir bayrak bir çizgedir ve $\mathcal{F}^\emptyset_\ell$, $\mathcal{G}$ içindeki $\ell$ köşeli çizgelerin izomorfizma farkıyla listesidir.

En küçük $\sigma$-bayrağı, $\theta$ olarak özdeşlik dönüşümü alınan $\sigma$'nın kendisidir. Büyüklüğü $k$ olan yalnız bu bayrak vardır ve onu $1_\sigma$ ile yazarız. @fig:flga-flags, büyüklüğü 2 olan bir tipin büyüklüğü 3 olan bayraklarını gösteriyor.

::: figure fig:flga-flags {fig=d7-flga-flags width=1}
Solda iki komşu köşeli tip ve onun bütün çizgeler sınıfındaki büyüklüğü 3 olan dört bayrağı. Kökler numaralarıyla birlikte kare olarak, üçüncü köşe ise daire olarak çizilmiştir. Ortadaki iki bayrak farklıdır, çünkü bir izomorfizma 1 kökünü 1 köküne göndermek zorundadır.
:::

::: example ex:flga-one-root (Bir köklü bayraklar)
$\mathcal{G}$ bütün çizgelerin sınıfı ve $\sigma = 1$ olsun. Büyüklüğü 2 olan iki bayrak vardır: $e$ içinde kök ile öbür köşe komşudur, $\bar e$ içinde ise komşu değildir. Büyüklüğü 3 olan altı bayrak vardır. $r$ kök, $x, y$ de öbür köşeler olsun. Bu adları bütün bölümde kullanırız.

| Bayrak | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| Ayrıtlar | yok | $rx$ | $xy$ | $rx$, $ry$ | $rx$, $xy$ | $rx$, $ry$, $xy$ |

Üçgen içermeyen çizgelerin sınıfında $\alpha_5$ yoktur ve geriye beş bayrak kalır.
:::

## Yoğunluklar

::: definition def:flga-density (Bir bayrağın yoğunluğu)
$\sigma$, büyüklüğü $k$ olan bir tip, $F$, büyüklüğü $\ell$ olan bir $\sigma$-bayrağı ve $(G, \theta)$, büyüklüğü $n \ge \ell$ olan bir $\sigma$-bayrağı olsun. $G$'nin kök olmayan $\ell - k$ köşesinden oluşan bir $S$ kümesini, böyle bütün kümeler eşit olasılıklı olacak şekilde seçin. $p(F; (G, \theta))$ ile gösterilen **bayrak yoğunluğu** (flag density), $S$ ile köklerin $F$'ye izomorf bir bayrak üretmesi olasılığıdır.
:::

Daha kesin söylersek, bu bayrak $(G[S \cup \theta([k])], \theta)$ bayrağıdır. $G$'nin kökleri belliyse $p(F; G)$ yazarız. $\sigma = \emptyset$ için bu, $G$'nin rastgele $\ell$ köşesinin $F$'nin üretilmiş bir kopyasını vermesi olasılığıdır. $\sigma = 1$ ve $v$ kökü için $p(e; (G, v)) = \frac{d(v)}{n-1} = x_v$ olur. Her durumda $p(1_\sigma; G) = 1$ olur.

Büyüklükleri $\ell_1, \ell_2$ olan iki $F_1, F_2$ $\sigma$-bayrağı ve $n \ge \ell_1 + \ell_2 - k$ için, kök olmayan köşelerden oluşan, $\ell_1 - k$ ve $\ell_2 - k$ elemanlı *ayrık* kümelerin bir $(S_1, S_2)$ ikilisini, bütün ikililer eşit olasılıklı olacak şekilde seçeriz. $p(F_1, F_2; G)$, $S_1$ ile köklerin $F_1$'in bir kopyasını ve aynı anda $S_2$ ile köklerin $F_2$'nin bir kopyasını üretmesi olasılığı olsun. $S_1$ ile $S_2$ arasındaki ayrıtlar serbesttir.

::: lemma lem:flga-chain (Zincir kuralı)
$\sigma$, büyüklüğü $k$ olan bir tip olsun.

1. $F$, büyüklüğü $\ell$ olan bir $\sigma$-bayrağı, $\ell \le m \le n$ ve $G$, büyüklüğü $n$ olan bir $\sigma$-bayrağı olsun. O zaman şu sağlanır:
$$ p(F; G) = \sum_{M \in \mathcal{F}^\sigma_m} p(F; M) \, p(M; G) . $$ {#eq:flga-chain}
2. $F_1, F_2$, büyüklükleri $\ell_1, \ell_2$ olan $\sigma$-bayrakları, $\ell_1 + \ell_2 - k \le m \le n$ ve $G$, büyüklüğü $n$ olan bir $\sigma$-bayrağı olsun. O zaman şu sağlanır:
$$ p(F_1, F_2; G) = \sum_{M \in \mathcal{F}^\sigma_m} p(F_1, F_2; M) \, p(M; G) . $$ {#eq:flga-chain-pairs}
:::

::: proof
$G$'nin kök olmayan $m - k$ köşesinden oluşan rastgele bir $T$ kümesi, sonra da $\ell - k$ elemanlı rastgele bir $S \subseteq T$ kümesi seçin. Bu seçimde $G$'nin kök olmayan hiçbir köşesinin özel bir rolü yoktur, bu yüzden bu büyüklükteki bütün $S$ kümelerinin olasılığı aynıdır. Demek ki $p(F; G)$, $S$ ile köklerin $F$'yi üretmesi olasılığıdır. $T$ kümesi ile kökler, izomorfizma farkıyla, tek bir $M \in \mathcal{F}^\sigma_m$ bayrağı üretir ve burada $\mathcal{G}$'nin $G$'nin üretilmiş alt çizgelerini içerdiğini kullanırız. Bu bayrak $p(M; G)$ olasılıkla $M$'dir. Bu koşul altında $S$, $p(F; M)$ olasılıkla $F$'yi verir. $M$ üzerinden toplam, @eq:flga-chain eşitliğidir.

İkinci madde için önce $T$'yi, sonra $T$ içinde ayrık kümelerin rastgele bir ikilisini seçin. $m - k \ge (\ell_1 - k) + (\ell_2 - k)$ olduğundan her ikisi için de yer vardır. Yine $G$ içindeki ayrık kümelerin bütün ikililerinin olasılığı aynıdır ve aynı toplam @eq:flga-chain-pairs eşitliğini verir.
:::

@fig:flga-chain iki adımı gösteriyor. @eq:flga-edge-density formülü, $\ell = 2$, $m = 3$ ile ve kök olmadan, bir ayrıt için zincir kuralıydı.

::: figure fig:flga-chain {fig=d7-flga-chain width=0.8}
Bir kökle zincir kuralı. $r$ kökü karedir. Büyük daire $G$'dir. Kök ile ortadaki dairede bulunan rastgele $T$ kümesi, büyüklüğü 5 olan bir $M$ bayrağı üretir. İçi dolu iki köşe rastgele $S \subseteq T$ kümesidir ve kök ile $S$, büyüklüğü 3 olan bir $F$ bayrağı üretir.
:::

## İki yoğunluğun çarpımı

Büyük bir çizgede büyüklüğü sabit olan iki rastgele küme, $\frac1n$ mertebesinde bir olasılık dışında, ayrıktır.

::: lemma lem:flga-product (Yoğunlukların çarpımı)
$F_1, F_2$, büyüklükleri $\ell_1, \ell_2$ olan $\sigma$-bayrakları olsun; burada $\sigma$'nın büyüklüğü $k$'dir. $G$, büyüklüğü $n$ olan bir $\sigma$-bayrağı olsun ve $n > k$ ile $n \ge \ell_1 + \ell_2 - k$ sağlansın. O zaman şu sağlanır:
$$ \bigl\lvert p(F_1; G) \, p(F_2; G) - p(F_1, F_2; G) \bigr\rvert \le \frac{(\ell_1 - k)(\ell_2 - k)}{n - k} . $$
:::

::: proof
$S_1$ ve $S_2$ kümelerini, her birini @def:flga-density içindeki gibi, bağımsız olarak seçin. $A$, $S_1$'in $F_1$'i ve $S_2$'nin $F_2$'yi vermesi olayı olsun. Bağımsızlıktan $\mathbb{P}(A) = p(F_1; G)\, p(F_2; G)$ olur. $D$, $S_1 \cap S_2 = \emptyset$ olması olayı olsun. $n \ge \ell_1 + \ell_2 - k$ olduğundan bu olayın olasılığı pozitiftir. $D$ koşulu altında ayrık kümelerin bütün ikilileri eşit olasılıklıdır, bu yüzden $\mathbb{P}(A \mid D) = p(F_1, F_2; G)$ olur.

$\mathbb{P}(A) = \mathbb{P}(A \cap D) + \mathbb{P}(A \cap \overline{D})$ yazın; burada $\overline D$ karşıt olaydır. O zaman şu sağlanır:
$$ \mathbb{P}(A) - \mathbb{P}(A \mid D) = \mathbb{P}(A \cap \overline{D}) - \mathbb{P}(\overline{D}) \, \mathbb{P}(A \mid D) . $$
Sağdaki her iki sayı da 0 ile $\mathbb{P}(\overline{D})$ arasındadır, bu yüzden sol tarafın mutlak değeri en çok $\mathbb{P}(\overline D)$ olur. Kök olmayan $n - k$ köşenin her biri $\frac{\ell_1 - k}{n - k}$ olasılıkla $S_1$'de ve $\frac{\ell_2 - k}{n - k}$ olasılıkla $S_2$'dedir ve bu olaylar bağımsızdır. Demek ki ortak elemanların sayısının beklenen değeri $(n - k) \cdot \frac{(\ell_1 - k)(\ell_2 - k)}{(n-k)^2}$ olur. En az bir ortak eleman bulunması olasılığı bu beklenen değerden büyük değildir.
:::

::: example ex:flga-products (En küçük iki bayrağın çarpımları)
Bütün çizgelerin sınıfında $\sigma = 1$, $F_1, F_2 \in \{e, \bar e\}$ ve $m = 3$ alın. $p(F_1, F_2; M)$ değerini @ex:flga-one-root içindeki altı $M$ bayrağı için hesaplarız. $M$'nin kök olmayan iki köşesi, iki sıradan biriyle, $S_1$ ve $S_2$ olur.

| | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| $p(e, e; M)$ | 0 | 0 | 0 | 1 | 0 | 1 |
| $p(e, \bar e; M)$ | 0 | $\frac12$ | 0 | 0 | $\frac12$ | 0 |
| $p(\bar e, \bar e; M)$ | 1 | 0 | 1 | 0 | 0 | 0 |

Örneğin $\alpha_4$ içinde kök $x$'e komşudur, $y$'ye komşu değildir. Yalnızca $S_1 = \{x\}$, $S_2 = \{y\}$ sırası $(e, \bar e)$ ikilisini verir ve bu sıranın olasılığı $\frac12$'dir. @eq:flga-chain-pairs gereğince iki komşunun yoğunluğu $p(\alpha_3; G) + p(\alpha_5; G)$ olur ve $\frac1n$ mertebesinde bir hata farkıyla $x_v^2$'ye eşittir.
:::

::: check chk:flga-flags
1. Komşu olmayan iki köşeli tipin, bütün çizgelerin sınıfında, büyüklüğü 3 olan kaç bayrağı vardır?
2. Zincir kuralı $\ell = k$ için, yani $F = 1_\sigma$ için ne söyler?
3. $G$, büyüklüğü $k + 1$ olan bir $\sigma$-bayrağı olsun; burada $\sigma$'nın büyüklüğü $k$'dir. Ayrıca $\ell_1 = \ell_2 = k + 1$ olsun. $p(F_1, F_2; G)$ neden tanımlı değildir?
:::
