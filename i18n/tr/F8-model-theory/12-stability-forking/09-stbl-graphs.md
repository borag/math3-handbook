---
title: "Uzun merdivenleri olmayan sonlu çizgeler"
source: content/F8-model-theory/12-stability-forking/09-stbl-graphs.md
source_hash: "6fe213f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün ispatları sonsuz modeller kullandı. Kısım 12.3'teki ağaç tek bir sonlu çizgede de işler ve orada sayılar verir. Bu kısım, uzun merdivenleri olmayan bir çizgenin, dolu ya da boş bloklardan oluşan bir tabloya yakın olduğunu gösterir.

$G = (V, E)$ sonlu bir çizge olsun. $v$'nin komşularının kümesi için $N(v)$ yazarız. $G$'nin bir *merdiveni* ve bir *ağacı*, Kısım 12.1 ve 12.3'teki gibi, $E(x, y)$ formülü için bir merdiven ve bir ağaçtır.

::: definition def:stbl-good-set (İyi kümeler)
$0 < \varepsilon < \frac{1}{2}$ olsun. Boş olmayan bir $A \subseteq V$ kümesi, her $v \in V$ köşesi için aşağıdaki geçerliyse *$\varepsilon$-iyi*dir:
$$ \lvert A \cap N(v) \rvert < \varepsilon \lvert A \rvert \quad \text{ya da} \quad \lvert A \setminus N(v) \rvert < \varepsilon \lvert A \rvert . $$
:::

Demek ki çizgenin her köşesi $A$'nın hemen hemen bütün elemanlarına aynı biçimde davranır. Tek köşeli bir küme $\varepsilon$-iyidir, çünkü iki sayıdan biri $0$'dır.

::: example ex:stbl-four-classes (Dört sınıf ve bir merdiven)
Her biri $10$ köşeli dört ayrık sınıf alın ve iki farklı köşeyi, aynı sınıftalarsa bir ayrıtla bağlayın. $C$ bir sınıf olsun. $C$'nin dışındaki bir köşenin $C$ içinde komşusu yoktur. Bir $v \in C$ köşesi $C$'nin $v$ dışındaki bütün köşelerine bağlıdır. Demek ki $C$ ancak ve ancak $\varepsilon > \frac{1}{10}$ ise $\varepsilon$-iyidir. Bütün $40$ köşenin $V$ kümesi için her $v$'nin $9$ komşusu vardır, dolayısıyla $V$ ancak ve ancak $\varepsilon > \frac{9}{40}$ ise $\varepsilon$-iyidir.

Şimdi yarı çizgeyi alın: köşeleri $a_1, \dots, a_n$ ve $b_1, \dots, b_n$'dir ve $i < j$ ise $a_i$'den $b_j$'ye bir ayrıt vardır. $A$, $a_i$ köşelerinin $s \geq 2$ tanesinden oluşan bir küme olsun ve $k$, $\frac{s}{2}$'nin tam kısmı olsun. Bir $b_j$, $A$'nın tam olarak ilk $k$ elemanına bağlıdır. $k \geq \frac{s}{3}$ olduğundan $A$ kümesi hiçbir $\varepsilon \leq \frac{1}{3}$ için $\varepsilon$-iyi değildir. Demek ki $a_i$'lerin $\varepsilon$-iyi kümelere bir bölüntüsünün $n$ parçası vardır. @fig:stbl-good iki tabloyu da gösterir.
:::

::: figure fig:stbl-good {fig=f8-stbl-good width=0.85}
Solda, $10$ köşeli dört sınıfı olan çizgenin tablosu. Koyu bir hücre bir ayrıttır. Her blok ya, köşegeni dışında, doludur ya da boştur. Sağda, $n = 40$ için bir yarı çizgenin tablosunun $a_i$ satırlı ve $b_j$ sütunlu parçası. Bu tablonun $a_i$ ve $a_j$'li ya da $b_i$ ve $b_j$'li parçaları boştur ve gösterilmemiştir.
:::

::: lemma lem:stbl-good-subset (İyi alt kümeler)
$h \geq 1$ olsun ve $G$'nin yüksekliği $h$ olan bir ağacı olmasın. O zaman boş olmayan her $A \subseteq V$'nin, en az $\varepsilon^{h - 1} \lvert A \rvert$ elemanlı $\varepsilon$-iyi bir alt kümesi vardır.
:::

::: proof
Böyle bir alt küme olmadığını varsayalım. Bir ağaç kurarız. $A_\emptyset = A$ olsun. $s$, uzunluğu $i < h$ olan bir ikili kelime olsun ve $A_s \subseteq A$'nın en az $\varepsilon^i \lvert A \rvert$ elemanı olduğunu varsayalım. $\varepsilon^i \geq \varepsilon^{h-1}$ olduğundan $A_s$ kümesi $\varepsilon$-iyi değildir. Demek ki öyle bir $b_s$ köşesi vardır ki
$$ A_{s0} = A_s \cap N(b_s) \quad \text{ve} \quad A_{s1} = A_s \setminus N(b_s) $$
kümelerinin ikisinin de en az $\varepsilon \lvert A_s \rvert \geq \varepsilon^{i+1} \lvert A \rvert$ elemanı vardır. Sonunda, $t$'nin uzunluğu $h$ olmak üzere, hiçbir $A_t$ boş değildir. $A_t$ içindeki bir köşe, $t$ yolu boyunca $b_s$ sorularını ağacın istediği gibi cevaplar. Demek ki $G$'nin yüksekliği $h$ olan bir ağacı vardır; bu bir çelişkidir.
:::

::: proposition prop:stbl-good-partition (İyi kümelere bölüntü)
$h \geq 1$ olsun, $G$'nin yüksekliği $h$ olan bir ağacı olmasın ve $0 < \varepsilon < \frac{1}{2}$ ve $0 < \delta < 1$ olsun.

1. $V$ boş değilse, $m \leq \delta^{-1} \varepsilon^{1 - h}$ olmak üzere öyle ayrık $\varepsilon$-iyi $A_1, \dots, A_m$ kümeleri vardır ki $\delta \lvert V \rvert$'den az sayıda köşe bunların hiçbirinde değildir.
2. $A$ ve $B$ ayrık $\varepsilon$-iyi kümeler olsun ve $d$, $A$ ile $B$ arasındaki ayrıtların sayısının $\lvert A \rvert \cdot \lvert B \rvert$'ye bölümü olsun. O zaman $d \leq 3 \varepsilon$ ya da $d \geq 1 - 3 \varepsilon$ olur.
:::

::: proof
1. $R$, henüz kullanılmamış köşelerin kümesi olsun. $\lvert R \rvert \geq \delta \lvert V \rvert$ olduğu sürece $R$'nin en az $\varepsilon^{h-1} \lvert R \rvert \geq \varepsilon^{h-1} \delta \lvert V \rvert$ elemanlı $\varepsilon$-iyi bir alt kümesini seçin ve onu $R$'den çıkarın. Kümeler ayrıktır, dolayısıyla bu en çok $\delta^{-1} \varepsilon^{1-h}$ kez olur.

2. $A_1$, $\lvert B \setminus N(a) \rvert < \varepsilon \lvert B \rvert$ olan $a \in A$'ların kümesi ve $A_0 = A \setminus A_1$ olsun. $B$ $\varepsilon$-iyi olduğundan her $a \in A_0$'ın $B$ içinde $\varepsilon \lvert B \rvert$'den az komşusu vardır. $B_1$ ve $B_0$'ı aynı biçimde tanımlayın. $\alpha = \lvert A_1 \rvert / \lvert A \rvert$ ve $\beta = \lvert B_1 \rvert / \lvert B \rvert$ olsun.

$A_1 \times B_0$ içindeki ikilileri ele alın. $A_1$'in seçimi gereğince bunların en çok $\varepsilon \lvert A_1 \rvert \lvert B \rvert$ tanesi ayrıt değildir. $B_0$'ın seçimi gereğince bunların en çok $\varepsilon \lvert A \rvert \lvert B_0 \rvert$ tanesi ayrıttır. Demek ki
$$ \alpha (1 - \beta) \leq \varepsilon \alpha + \varepsilon (1 - \beta), \qquad (1 - \alpha) \beta \leq \varepsilon (1 - \alpha) + \varepsilon \beta , $$
burada ikinci eşitsizlik $A_0 \times B_1$'den gelir. Sağ tarafların toplamı $2 \varepsilon$'dur. Sol tarafların toplamı, $\alpha$ ve $1 - \alpha$'nın $1 - \beta$ ve $\beta$ ağırlıklarıyla bir ortalamasıdır. Demek ki $\alpha \leq 2 \varepsilon$ ya da $1 - \alpha \leq 2 \varepsilon$ olur.

Birinci durumda $d \leq \alpha + (1 - \alpha) \varepsilon \leq 3 \varepsilon$ olur. İkinci durumda $d \geq \alpha (1 - \varepsilon) \geq (1 - 2 \varepsilon)(1 - \varepsilon) \geq 1 - 3 \varepsilon$ olur.
:::

@thm:stbl-equivalents teoremindeki gibi, merdivenler üzerindeki bir sınır ağaçlar üzerinde bir sınır verir. @exr:stbl-tree-height bir sayı bulur: $G$'nin uzunluğu $n$ olan bir merdiveni yoksa, yüksekliği $2^n - 1$ olan bir ağacı da yoktur. Demek ki $A_i$ kümelerinin sayısının, $G$'nin büyüklüğüne değil, $n$'ye, $\varepsilon$'a ve $\delta$'ya bağlı bir sınırı vardır.

Bunu, D7 cildinin ispatladığı, bütün çizgeler için Szemerédi lemmasıyla karşılaştırın. O da parça sayısının bir sınırı olan bir bölüntü verir. Ama bazı kötü parça ikililerine izin verir ve yoğunluklar $0$ ile $1$ arasındaki bütün sayılar olabilir. Yarı çizge, kötü ikililerden genel olarak kaçınılamayacağını gösterir. Uzun merdivenler yoksa kötü ikili de yoktur.

::: theorem thm:stbl-regularity (Malliaris ve Shelah)
Bütün $n \geq 1$ ve $0 < \varepsilon < \frac{1}{2}$ için aşağıdaki özelliği olan $m$ ve $n_0$ sayıları vardır. $G$, en az $n_0$ köşesi olan ve uzunluğu $n$ olan bir merdiveni olmayan sonlu bir çizge olsun. O zaman $V$'nin en çok $m$ parçaya öyle bir bölüntüsü vardır ki

1. herhangi iki parçanın büyüklükleri arasındaki fark en çok $1$'dir,
2. her parça $\varepsilon$-iyidir ve
3. herhangi iki $A$ ve $B$ parçası ya hemen hemen tümüyle bağlıdır ya da hemen hemen bağlı değildir.

Burada $A$'nın, $\varepsilon \lvert A \rvert$'dan az sayıda köşesi dışındaki bütün köşeleri, $B$'nin $\varepsilon \lvert B \rvert$'den az sayıda köşesi dışındaki bütün köşelerine bağlıysa $A$ ve $B$ *hemen hemen tümüyle bağlı*dır. İkinci durumda “bağlı” yerine “bağlı değil” okuyun.
:::

Bu teoremi ispatlamıyoruz; [@malliarisshelah2014, Teorem 5.18] içinde yer alır. Planlanan F19 cildi onu ispatlar. Küçük $\varepsilon$ için makale, $k$ yalnızca $n$'ye bağlı olmak üzere, bir $m \leq (3 + \varepsilon) (8 / \varepsilon)^k$ sınırı verir. Yukarıdaki önerme ana düşünceyi içerir. Teorem buna eşit büyüklükte parçaları ve artık kalmamasını ekler.

::: check chk:stbl-graphs

1. $10$ köşeli dört sınıfı olan çizgede $U$ iki sınıfın birleşimi olsun. $U$ hangi $\varepsilon$ için $\varepsilon$-iyi bir kümedir?
2. $A$, $\lvert A \rvert \leq \frac{1}{\varepsilon}$ olan $\varepsilon$-iyi bir küme olsun. Tanım $A$ hakkında ne söyler?
3. @lem:stbl-good-subset lemmasının ispatı, yalnızca sonsuz bir ağaç olmamasını değil, yüksekliği $h$ olan bir ağaç olmamasını nerede kullanır?
:::
