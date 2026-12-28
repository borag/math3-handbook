---
title: Düzenli iki parçalı çizgelerde bağımsız kümeler
source: content/P5-information-theory/03-entropy-inequalities/06-shea-kahn.md
source_hash: "1e26d314"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin bir [[independent-set|bağımsız kümesi]], aralarında ayrıt bulunmayan köşelerden oluşan bir kümedir (@def:col-clique-independent). Boş küme de bunlardan biridir. Bir çizgenin kaç bağımsız kümesi olabilir?

Her köşenin $d$ komşusu olduğunu sabitleyelim. @fig:shea-cube içindeki küpün 8 köşesi vardır ve $d = 3$'tür. Bir program 35 bağımsız küme bulur. $K_{3,3}$ çizgesinin yalnızca 6 köşesi vardır. Bağımsız kümeleri bir tarafın alt kümeleridir, bu yüzden $8 + 8 - 1 = 15$ tane vardır, çünkü boş küme iki tarafa da aittir. Köşe sayıları farklı olan iki çizge için ortak bir ölçü gerekir. $N$ köşe için $i(G)^{1/N}$ sayılarını karşılaştırırız; burada $i(G)$ bağımsız kümelerin sayısıdır. Bu, küp için $35^{1/8} = 1.560$, $K_{3,3}$ için $15^{1/6} = 1.570$'tir.

Ayrık birleşim sayıları çarpar: birleşimin bir bağımsız kümesi, her parçada bir tanesinin seçimidir. Demek ki $i(G)^{1/N}$ ölçüsü bir $K_{d,d}$ bloğu için ve böyle birçok bloğun birleşimi için aynıdır. Sıradaki teorem, hiçbir düzenli iki parçalı çizgenin bu blokları geçemediğini söyler.

::: theorem thm:shea-kahn (Düzenli iki parçalı çizgelerde bağımsız kümeler) {lean="none: not in Mathlib"}
$d \ge 1$ olsun ve $G$, her köşesinin derecesi $d$ olan $N$ köşeli iki parçalı bir çizge olsun. O zaman
$$ i(G) \le \left( 2^{d+1} - 1 \right)^{N/(2d)} . $$ {#eq:shea-kahn}
$G$, $K_{d,d}$ çizgelerinin bir ayrık birleşimi ise eşitlik geçerlidir.
:::

Buna **bağımsız kümeler için Kahn sınırı** (Kahn's bound for independent sets) denir. İspatın fikri, rastgele bir $I$ bağımsız kümesini iki adımda, önce bir tarafını, sonra öteki tarafını açığa çıkarmaktır.

::: proof
$A$ ve $B$ iki taraf olsun. Ayrıtları iki taraftan saymak $d |A| = d |B|$ verir, dolayısıyla $|A| = |B| = \frac N2$ olur. $I$, düzgün dağılımlı rastgele bir bağımsız küme olsun. $I \cap A$'yı, her $a \in A$ için $a \in I$ olup olmadığını söyleyen bitlerin listesi olarak görürüz; $B$ için de aynısını yaparız. $I$ kümesi $I \cap A$ ve $I \cap B$ ile belirlenir. Dolayısıyla
$$ \log i(G) = H(I) = H(I \cap A) + H(I \cap B \mid I \cap A) . $$ {#eq:shea-two-sides}

*$A$ tarafı.* $v \in B$ için $N(v)$ komşuluğu, $A$'nın $d$ elemanlı bir alt kümesidir. Her $a \in A$, komşularının her biri için bir tane olmak üzere, bu kümelerin tam $d$ tanesinde bulunur. Shearer eşitsizliği şunu verir:
$$ H(I \cap A) \le \frac1d \sum_{v \in B} H(I \cap N(v)) . $$
$q_v = \mathbb{P}(I \cap N(v) = \emptyset)$ olsun ve $E$, $I \cap N(v)$'nin boş olup olmadığını söyleyen bit olsun. $E$, $I \cap N(v)$'nin bir fonksiyonudur, bu yüzden zincir kuralı $H(I \cap N(v)) = H(E) + H(I \cap N(v) \mid E)$ verir. Küme boşsa bilinecek bir şey kalmaz. Boş değilse $2^d - 1$ kümeden biridir. Dolayısıyla
$$ H(I \cap N(v)) \le h(q_v) + (1 - q_v) \log(2^d - 1) . $$
Bu, $q_v = 0$ ve $q_v = 1$ için de geçerlidir. $d = 1$ için son logaritma 0'dır.

*$B$ tarafı.* Koşullu alt toplamsallık gereğince $H(I \cap B \mid I \cap A)$, $v \in B$ üzerinden, $I \cap A$ verildiğinde “$v \in I$” bitinin entropilerinin toplamından büyük değildir. Bu entropi, $I \cap A$'nın $J$ değerleri üzerinden bir ortalamadır. $J$, $v$'nin bir komşusunu içeriyorsa $v \notin I$ olduğu kesindir ve entropi 0'dır. $J \cap N(v) = \emptyset$ ise bir bitin entropisi en çok 1'dir. İkinci durumun olasılığı $q_v$'dir. Dolayısıyla $H(I \cap B \mid I \cap A) \le \sum_{v \in B} q_v$ olur.

*İki taraf birlikte.* Sınırları @eq:shea-two-sides içinde yerine koyun ve $q_v = \frac1d \, q_v \log 2^d$ yazın:
$$ \log i(G) \le \frac1d \sum_{v \in B} \left( h(q_v) + q_v \log 2^d + (1 - q_v) \log(2^d - 1) \right) . $$ {#eq:shea-kahn-sum}
$M = 2^d + (2^d - 1) = 2^{d+1} - 1$ olsun. $(q_v, 1 - q_v)$ dağılımı ve $(\frac{2^d}M, \frac{2^d - 1}M)$ inancı için Gibbs eşitsizliği (@lem:entr-gibbs) şunu söyler:
$$ h(q_v) \le q_v \log \frac M{2^d} + (1 - q_v) \log \frac M{2^d - 1} . $$
Dolayısıyla @eq:shea-kahn-sum içindeki her parantez en çok $\log M$'dir. Toplamın $\frac N2$ terimi vardır ve $\log i(G) \le \frac N{2d} \log(2^{d+1} - 1)$ olur.

*Eşitlik.* $K_{d,d}$'nin bağımsız kümeleri bir tarafın alt kümeleridir ve bunlardan $2^d + 2^d - 1$ tane vardır. Böyle $k$ çizgenin ayrık birleşiminin $N = 2dk$ köşesi ve $(2^{d+1} - 1)^k$ bağımsız kümesi vardır ve $k = \frac N{2d}$ olur.
:::

@fig:shea-kahn iki durumu bir köşede gösteriyor. Bir $v \in B$ köşesi, ikinci adımın entropisine ancak komşuluğunda $I$'nin hiçbir elemanı yoksa yarar ve o zaman birinci adım $v$'de entropi kaybetmiştir. $q_v$ sayısı, iki adımın entropiyi nasıl paylaştığını söyler ve Gibbs eşitsizliği en iyi paylaşımı bulur.

::: figure fig:shea-kahn {fig=p5-shea-kahn width=1.0 panels=2}
Bir $v \in B$ köşesi ve $A$'daki $d = 3$ komşusu. Solda: hiçbir komşu $I$'da değildir ve bunun olasılığı $q_v$'dir. O zaman $v$ serbesttir ve en çok bir bit entropisi vardır. Sağda: en az bir komşu $I$'dadır. O zaman $v$, $I$'da değildir ve komşuluğun en çok $2^3 - 1 = 7$ değeri vardır.
:::

::: example ex:shea-kahn-numbers (İki çizge)
6-döngü için $d = 2$ ve $N = 6$'dır. Sınır $7^{3/2} = 18.52$'dir ve program 18 bağımsız küme sayar. Küp için $d = 3$ ve $N = 8$'dir; sınır $15^{4/3} = 36.99$, sayı 35'tir.

Küp nerede kaybeder? $I \cap N(v)$ boşsa $v$ köşesi serbesttir ve $I$'nın geri kalanı, üç ışınlı bir yıldızın herhangi bir bağımsız kümesidir. Bunlardan $2^3 + 1 = 9$ tane vardır. Bu, 35 kümenin $2 \cdot (2^3 + 1) = 18$ tanesini verir. Dolayısıyla $q_v = \frac{18}{35} = 0.514$ olur ve bu, en iyi değer olan $\frac8{15} = 0.533$'e yakındır. İki adımda $H(I \cap A) = 3.072$ ve $H(I \cap B \mid I \cap A) = 2.057$'dir; toplamları $\log 35 = 5.129$ olur. İkinci adım kesin olarak $4 q_v$'dir, çünkü her serbest köşe hilesiz bir bittir. Shearer eşitsizliği birinci adımı 3.131 ile sınırlar. Boş olmayan bir $I \cap N(v)$ kümesi için $\log 7$ sınırı bunu 3.151'e çıkarır. Demek ki kaybın neredeyse tamamı birinci adımdadır.
:::

`IndependentSets` fonksiyonu, bir $v$ köşesindeki bir seçimle sayar: ya $v$ kümede değildir ya da kümededir ve o zaman komşuları kümede değildir. `free` sayısında, hakkında henüz hiçbir karar verilmemiş her köşe için bir bit vardır.

```go file=examples/P5/shearer/shearer.go region=independent
// IndependentSets counts the independent subsets of the set free, where
// near[v] is the neighbourhood of the vertex v. The empty set counts.
func IndependentSets(near []uint32, free uint32) int {
    if free == 0 {
        return 1
    }
    v := bits.TrailingZeros32(free)
    free &^= 1 << v
    return IndependentSets(near, free) + IndependentSets(near, free&^near[v])
}
```

## Uzunluğu tek sayı olan döngüler içeren düzenli çizgeler

Sınır, iki parçalı olmayan bir düzenli çizge için de geçerli midir? İspat birinci adımda iki tarafı kullandı. $d = 3$ olan $K_4$ için sayı $5$, sınır $15^{2/3} = 6.08$'dir. $C_5$ için bunlar 11 ve $7^{5/4} = 11.39$'dur. Noga Alon ve Jeff Kahn soruyu sordu, Yufei Zhao da 2010'da cevabın evet olduğunu ispatladı.

::: theorem thm:shea-zhao (Düzenli çizgelerde bağımsız kümeler, yalnızca ifade) {lean="none: not in Mathlib"}
$d \ge 1$ olsun ve $G$, her köşesinin derecesi $d$ olan $N$ köşeli bir çizge olsun. O zaman $i(G) \le (2^{d+1} - 1)^{N/(2d)}$ olur.
:::

Zhao'nun ispatı [@zhao2010] entropi argümanını tekrarlamaz. $G$'yi, $G$'nin her köşesinin iki kopyasını içeren iki parçalı bir çizgeyle karşılaştırır. @exr:shea-zhao bu ispatı adım adım izletir.

::: check chk:shea-kahn
1. @thm:shea-kahn teoreminin $d = 1$ durumunu doğrudan kontrol edin.
2. $G = K_{d,d}$ için $q_v$ nedir ve ispatın her adımı neden eşitlikle geçerlidir?
3. İspat, $v \in B$ olan $N(v)$ kümeleri için Shearer eşitsizliğini kullanır. Alt toplamsallık $H(I \cap A)$ için ne verirdi ve buradan $i(G)$ için hangi sınır çıkar?
:::
