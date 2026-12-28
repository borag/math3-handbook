---
title: Rank-sıfırlık teoremi
source: content/A1-linear-algebra/06-linear-maps/03-rank-nullity.md
source_hash: "f2a4f672"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğrusal dönüşüm bilgi kaybedebilir ve değer kümesinin bir kısmına ulaşamayabilir. Çekirdek kaybı ölçer, görüntü ise dönüşümün neye ulaştığını ölçer. Tanım kümesinin boyutu sonluysa ikisinin büyüklükleri tek bir denklemle birbirine bağlanır. Bu, doğrusal dönüşümler hakkındaki en çok kullanılan teoremdir.

::: definition def:rank-of-map (Doğrusal dönüşümün rankı)
$T \colon V \to W$ doğrusal olsun ve $\operatorname{im} T$ sonlu boyutlu olsun. Bir **doğrusal dönüşümün rankı** (rank of a linear map), görüntüsünün boyutudur: $\operatorname{rank} T = \dim \operatorname{im} T$.
:::

::: lean def:rank-of-map
:::

::: definition def:nullity (Sıfırlık)
$T \colon V \to W$ doğrusal olsun ve $\ker T$ sonlu boyutlu olsun. $T$ dönüşümünün **sıfırlık** (nullity) değeri, çekirdeğinin boyutudur: $\dim \ker T$.
:::

::: lean def:nullity
:::

Bir $A$ matrisinin dönüşümü için görüntü sütun uzayıdır ve boyutu @alg:pivot-columns-basis gereğince pivot sayısına eşittir. Yani dönüşümün rankı, matrisin @def:rank ile tanımlanan rankıdır ve $\operatorname{rank} A$ gösterimi iki anlamda da aynı şeyi ifade eder. Çekirdek sıfır uzayıdır ve Bölüm 2'deki @thm:rank-nullity gereğince boyutu, temel çözümlerin sayısı olan $n - r$ sayısıdır.

## Teorem

Bölüm 2'de bir matris için saydık: $r$ pivot sütunu ve $n - r$ serbest sütun, yani $r + (n - r) = n$. Aynı sayım her doğrusal dönüşüm için geçerlidir. İspatta pivotlar yerine tabanlar kullanılır.

::: theorem thm:rank-nullity-maps (Rank-sıfırlık teoremi)
$V$ sonlu boyutlu bir vektör uzayı olsun ve $T \colon V \to W$ doğrusal olsun. O zaman $T$ dönüşümünün görüntüsü sonlu boyutludur ve
$$ \dim V = \dim \ker T + \dim \operatorname{im} T . $$ {#eq:rank-nullity-maps}
:::

::: proof
Çekirdek $V$ uzayının bir alt uzayıdır, dolayısıyla @prop:subspace-dimension gereğince $q = \dim \ker T$ olmak üzere $\mathbf{k}_1, \dots, \mathbf{k}_q$ tabanına sahiptir. @thm:basis-exists gereğince bu bağımsız listeyi $V$ uzayının $\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$ tabanına tamamlayabiliriz, yani $\dim V = q + r$. $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ listesinin $\operatorname{im} T$ için bir taban olduğunu göstereceğiz. O zaman $\dim \operatorname{im} T = r$ olur ve teorem çıkar.

Bu vektörler görüntüyü gerer. $V$ içindeki her $\mathbf{v}$, $\sum a_i\mathbf{k}_i + \sum b_j\mathbf{v}_j$ biçimindedir. Bu yüzden @eq:linear-combination-map gereğince $T\mathbf{v} = \sum a_i\,T\mathbf{k}_i + \sum b_j\,T\mathbf{v}_j = \sum b_j\,T\mathbf{v}_j$ olur, çünkü $T\mathbf{k}_i = \mathbf{0}$.

Bu vektörler bağımsızdır. $\sum b_j\,T\mathbf{v}_j = \mathbf{0}$ olsun. O zaman $T(\sum b_j\mathbf{v}_j) = \mathbf{0}$ olur, yani $\sum b_j\mathbf{v}_j$ çekirdekte yer alır ve bir $\sum a_i\mathbf{k}_i$ bileşimidir. Bu, $\sum a_i\mathbf{k}_i - \sum b_j\mathbf{v}_j = \mathbf{0}$ verir. $\mathbf{k}_i$ ve $\mathbf{v}_j$ listesi bir tabandır, dolayısıyla bütün $a_i$ ve bütün $b_j$ sıfırdır.
:::

İspat sayımdan fazlasını gösterir. Çekirdeğin tabanını tamamlayan $\mathbf{v}_1, \dots, \mathbf{v}_r$ vektörleri, $T$ tarafından görüntünün bir tabanına gönderilir. Yani $T$, çekirdeğin $q$ yönünü atar ve diğer $r$ yönü kayıpsız korur.

Sözle söylersek: tanım kümesinin boyutu, sıfırlık ile rankın toplamıdır. $V$ uzayının her boyutu ya çekirdekte kaybolur ya da görüntüde korunur. Değer kümesi $W$ sayımda rol oynamaz ve sonsuz boyutlu bile olabilir.

::: example ex:rank-nullity (Boyutları saymak)
1. $D \colon \mathcal{P}_3 \to \mathcal{P}_3$ türev dönüşümünün çekirdeği sabitlerdir ve görüntüsü $\mathcal{P}_2$'dir: $4 = 1 + 3$.
2. $\mathbb{R}^{2 \times 2} \to \mathbb{R}$ izi sıfır dönüşümü değildir, bu yüzden görüntüsü 1 boyutlu $\mathbb{R}$'dir. Çekirdeğinin boyutu $4 - 1 = 3$'tür. Bu, @ex:kernel-image içindeki üç serbest eleman $a$, $b$, $c$ ile uyuşur.
3. $\mathbb{R}^{3 \times 3}$ üzerinde $A \mapsto A - A^{\mathsf T}$ dönüşümünün çekirdeği simetrik matrislerdir ve boyutu 6'dır. Bu yüzden görüntünün boyutu $9 - 6 = 3$'tür. Görüntü, $A^{\mathsf T} = -A$ olan matrislerin uzayında yer alır. Bu uzayın da boyutu 3'tür, dolayısıyla görüntü bu uzayın tamamıdır.
:::

Son örnek teoremin tipik kullanımını gösterir: çoğu zaman kolay olan çekirdeği buluruz ve teorem, görmesi çoğu zaman daha zor olan görüntünün boyutunu verir. @fig:rank-nullity türevin kuvvetlerini izler. Burada iki sayı da adım adım değişir.

::: figure fig:rank-nullity {fig=a1-rank-nullity width=0.75}
$\mathcal{P}_3$ üzerinde türevin $D^k$ kuvvetlerinin rankı ve sıfırlığı, $k = 0, \dots, 4$ için. $D^k$ dönüşümünün çekirdeği, derecesi $k$'den küçük polinomlar olan $\mathcal{P}_{k-1}$'dir ve görüntüsü $\mathcal{P}_{3-k}$'dir. Her çubuğun uzunluğu $\dim \mathcal{P}_3 = 4$'tür: $k$ büyüdükçe sıfırlık, her adımda ranktan bir boyut devralır.
:::

## Sayımın yasakladıkları

Rank-sıfırlık teoremi pek çok dönüşümü, onlara bakmadan eler. $T$ dönüşümünün görüntüsü $W$ uzayının bir alt uzayıdır, dolayısıyla boyutu en fazla $\dim W$'dir. Çekirdek ancak ve ancak boyutu 0 ise $\{\mathbf{0}\}$'dır.

::: corollary cor:dimension-bounds (Boyut sınırları)
$V$ ve $W$ sonlu boyutlu olsun ve $T \colon V \to W$ doğrusal olsun. $T$ birebir ise $\dim V \le \dim W$ olur. $T$ örten ise $\dim V \ge \dim W$ olur.
:::

::: proof
$T$ birebir ise çekirdek @prop:kernel-injective gereğince $\{\mathbf{0}\}$'dır, dolayısıyla @prop:subspace-dimension gereğince $\dim V = \dim \operatorname{im} T \le \dim W$ olur. $T$ örten ise görüntü $W$'dir, dolayısıyla $\dim V = \dim \ker T + \dim W \ge \dim W$ olur.
:::

::: lean cor:dimension-bounds
:::

Yani bir doğrusal dönüşüm $\mathbb{R}^3$ uzayını kayıpsız biçimde $\mathbb{R}^2$ içine gönderemez ve $\mathbb{R}^2$ uzayından $\mathbb{R}^3$ uzayını dolduramaz. Matrisler için ilk ifade Bölüm 2'deki @cor:more-unknowns sonucudur: $n > m$ olan $m \times n$ bir matrisin çekirdeği $\{\mathbf{0}\}$'dan farklıdır, bu yüzden $A\mathbf{x} = \mathbf{0}$ denkleminin $\mathbf{0}$'dan farklı bir çözümü vardır. İkinci ifade, bilinmeyenlerden daha çok denklemi olan bir $A\mathbf{x} = \mathbf{b}$ sisteminin bazı $\mathbf{b}$ değerleri için çözümünün olmadığını söyler.

İki boyut eşit olduğunda iki özellik birleşir.

::: corollary cor:injective-iff-surjective (Birebir olmak örten olmaktır)
$V$ ve $W$ aynı sonlu $n$ boyutuna sahip olsun ve $T \colon V \to W$ doğrusal olsun. O zaman $T$ ancak ve ancak örten ise birebirdir. Özellikle bu, sonlu boyutlu bir uzay üzerindeki her operatör için geçerlidir.
:::

::: proof
@prop:kernel-injective gereğince $T$ ancak ve ancak $\dim \ker T = 0$ ise birebirdir. @eq:rank-nullity-maps gereğince bu ancak ve ancak $\dim \operatorname{im} T = n$ ise gerçekleşir. $W$ uzayının $n = \dim W$ boyutlu bir alt uzayı, @prop:subspace-dimension gereğince $W$'nin tamamıdır. Dolayısıyla bu ancak ve ancak $T$ örten ise gerçekleşir.
:::

::: lean cor:injective-iff-surjective
:::

Bir kare matris için bu şunu söyler: $A\mathbf{x} = \mathbf{b}$ denkleminin her $\mathbf{b}$ için bir çözümü, ancak ve ancak $A\mathbf{x} = \mathbf{0}$ denkleminin tek çözümü $\mathbf{0}$ ise vardır. Bütün sağ taraflar için varlık ile teklik aynı özelliktir. @thm:invertible-matrix bunu tersinirliğin öbür biçimleriyle bir araya getirir.

::: example ex:interpolation-map (İnterpolasyon)
$a_0, a_1, \dots, a_n$, birbirinden farklı $n + 1$ sayı olsun ve $E \colon \mathcal{P}_n \to \mathbb{R}^{n+1}$, $p$ polinomunu $(p(a_0), \dots, p(a_n))$ değerlerine göndersin. Her değer bir değerlendirmedir, bu yüzden $E$ doğrusaldır. $Ep = \mathbf{0}$ ise $p$ polinomunun $n + 1$ kökü vardır ve derecesi en fazla $n$ olan bir polinomun $n$'den fazla kökü varsa bu polinom sıfır polinomudur. Yani $E$ birebirdir. İki uzayın da boyutu $n + 1$'dir, dolayısıyla @cor:injective-iff-surjective gereğince $E$ aynı zamanda örtendir. Böylece her $b_0, \dots, b_n$ değeri için, derecesi en fazla $n$ olan öyle tek bir polinom vardır ki her $i$ için $p(a_i) = b_i$ olur.
:::

Polinomu kurmadık. İspatı kolay olan teklik, varlığı bedavaya verdi. Bu örüntü sık görülür: sonlu boyutlu bir uzay üzerindeki bir operatör için, $T\mathbf{v} = \mathbf{0}$ eşitliğinin $\mathbf{v} = \mathbf{0}$ olmasını gerektirdiğinin ispatı, her $T\mathbf{v} = \mathbf{w}$ denkleminin bir çözümü olduğunu gösterir.

::: pitfall pit:infinite-dimension
@cor:injective-iff-surjective sonlu boyut ister. Bütün dizilerin uzayında sağa kaydırma $R$ birebirdir ama örten değildir, çünkü hiçbir görüntü sıfırdan farklı bir elemanla başlamaz. Sola kaydırma $L$ örtendir ama birebir değildir, çünkü $L(1, 0, 0, \dots) = \mathbf{0}$. Bütün polinomların $\mathcal{P}$ uzayında integral $J$ birebirdir ama örten değildir.
:::

::: pitfall pit:rank-nullity-target
Rank-sıfırlık teoremi tanım kümesinin boyutunu sayar, değer kümesinin boyutunu değil. $T \colon \mathbb{R}^2 \to \mathbb{R}^5$ için rank en fazla 2'dir ve $\dim \ker T + \dim \operatorname{im} T = 2$'dir, 5 değil.
:::

Bu kitabın Lean kütüphanesinde, Bölüm 2'deki matris için rank-sıfırlık teoremi `Math3.A1.rank_add_finrank_ker` teoremidir. Bu kısımdaki doğrusal dönüşüm için teorem ise Mathlib'in `LinearMap.finrank_range_add_finrank_ker` teoreminden gelir. İki Lean teoremi de belge notunda birbirinin adını verir.

::: lean thm:rank-nullity-maps
:::

::: check chk:rank-nullity
1. $T \colon \mathbb{R}^5 \to \mathbb{R}^3$ doğrusal dönüşümü örtendir. Çekirdeğinin boyutu kaçtır?
2. $\mathcal{P}_4$ uzayından $\mathbb{R}^{2 \times 2}$ uzayına giden bir doğrusal dönüşüm birebir olabilir mi?
3. $\mathcal{P}_3$ uzayından $\mathbb{R}$ uzayına giden $p \mapsto p(1)$ dönüşümünün rankını ve sıfırlığını bulun.
:::
