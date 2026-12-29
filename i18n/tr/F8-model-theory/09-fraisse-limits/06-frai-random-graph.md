---
title: "Rastgele çizge"
source: content/F8-model-theory/09-fraisse-limits/06-frai-random-graph.md
source_hash: "561f4f57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1'in çizgesine, Kısım 9.3 ve 9.5'in araçlarıyla geri döneriz. (*) özelliği birinci mertebeden cümlelerin bir listesine dönüşür ve bölümün teoremleri rastgele çizgeyi bir çırpıda verir.

## Genişletme özelliği

::: definition def:frai-extension-property (Bir çizgenin genişletme özelliği)
$k, l \geq 0$ olsun. $k$ ve $l$ için **genişletme aksiyomu** (extension axiom) şu cümledir:
$$ \forall u_1 \cdots \forall u_k \, \forall v_1 \cdots \forall v_l \, \Big( \bigwedge \text{farklı} \to \exists z \, \big( \bigwedge_{i} (z \neq u_i \wedge E(z, u_i)) \wedge \bigwedge_{j} (z \neq v_j \wedge \neg E(z, v_j)) \big) \Big) , $$
burada “farklı”, $u_i$'ler ve $v_j$'ler arasındaki herhangi iki farklı $w, w'$ değişkeni için $w \neq w'$ formüllerinin yerini tutar. Bir çizge bütün $k$ ve $l$ için genişletme aksiyomlarını sağlıyorsa *genişletme özelliği*ni taşır. Başka bir deyişle, herhangi iki ayrık ve sonlu $U$ ve $V$ köşe kümesi için, $U$'nun her köşesine bağlı olan ve $V$'nin hiçbir köşesine bağlı olmayan bir $z \notin U \cup V$ köşesi vardır.
:::

@fig:frai-extension bir durumu gösterir. $z$ köşesinin $U \cup V$ dışında olması istenir. $U$'nun bir köşesi için bu geri kalandan çıkar, çünkü bir köşe kendisine bağlı değildir; ama bu koşul olmasaydı $V$'nin bir köşesi kendi kendisinin tanığı olabilirdi. @prop:frai-pieces ispatı kümelerin dışında bir tanığa ihtiyaç duyar.

::: figure fig:frai-extension {fig=f8-frai-extension width=0.7}
Üç köşeli bir $U$ kümesi, iki köşeli bir $V$ kümesi ve $k = 3$ ve $l = 2$ için genişletme aksiyomunun verdiği bir $z$ köşesi. $U$'nun her köşesine bağlıdır, $V$'nin hiçbir köşesine bağlı değildir. Resim, $U \cup V$ içindeki ayrıtları göstermez; bunların hiçbir rolü yoktur.
:::

Genişletme özelliğini taşıyan sayılabilir çizge $\mathfrak{R}$, **rastgele çizge**dir (random graph). Sonraki teorem onun var olduğunu ve izomorfizma farkıyla tek olduğunu gösterir.

::: theorem thm:frai-random-graph (Rastgele çizge)

1. Genişletme özelliğini taşıyan sayılabilir bir çizge vardır ve böyle herhangi iki çizge izomorftur.
2. Sayılabilir bir çizge, ancak ve ancak sonlu çizgeler sınıfının Fraïssé limitiyse genişletme özelliğini taşır. Demek ki $\mathfrak{R}$ ultrahomojendir.
3. Her sayılabilir çizge $\mathfrak{R}$'nin üretilmiş bir alt çizgesine izomorftur.
4. Çizge aksiyomları ve genişletme aksiyomları tam bir teori oluşturur. Bu teoride niceleyici eleme vardır ve sayılabilir modelleri $\mathfrak{R}$'nin kopyalarıdır.

:::

::: proof
$\mathcal{K}$ sonlu çizgelerin sınıfı olsun; @ex:frai-graphs gereğince bu bir Fraïssé sınıfıdır.

$\mathfrak{G}$ genişletme özelliğini taşıyan bir çizge olsun. O zaman $\mathfrak{G}$, $\mathcal{K}$ için Kısım 9.3'teki anlamda genişletme özelliğini taşır. Gerçekten de $\mathfrak{A} \subseteq \mathfrak{B}$ sonlu çizgeler ve $f \colon \mathfrak{A} \to \mathfrak{G}$ bir gömme olsun. $B \setminus A$'nın köşelerini her seferinde bir tane olmak üzere ekleyin. Yeni bir $b$ köşesi için, $U$, $b$'nin görüntüsü önceden belirlenmiş köşeler arasındaki komşularının görüntüleri, $V$ de bu köşelerin öbürlerinin görüntüleri olsun. Bir $z \notin U \cup V$ tanığı doğru ayrıtları olan yeni bir köşedir ve $b$'yi $z$'ye göndeririz. Bu, tek köşeli bir alt çizgeye uygulanınca, her sonlu çizgenin $\mathfrak{G}$ içine gömüldüğünü de gösterir, çünkü $k = l = 0$ aksiyomu gereğince $\mathfrak{G}$'nin bir köşesi vardır. Demek ki $\operatorname{Age}(\mathfrak{G}) = \mathcal{K}$ olur.

Tersine, $\mathfrak{M}$, $\mathcal{K}$'nin limiti, $U$ ve $V$ de onun ayrık ve sonlu köşe kümeleri olsun. $\mathfrak{A}$, $U \cup V$ üzerindeki üretilmiş alt çizge, $\mathfrak{B}$ de $\mathfrak{A}$'ya yalnızca $U$'nun köşelerine bağlı yeni bir köşe eklenmiş çizge olsun. $\mathfrak{A} \subseteq \mathfrak{B}$ için genişletme özelliği $\mathfrak{B}$'nin $\mathfrak{A}$ üzerinde bir gömmesini verir. Yeni köşenin görüntüsü bir tanıktır ve bir gömme birebir olduğundan $U \cup V$ içinde değildir. $U \cup V$ boşsa herhangi bir köşe bir tanıktır.

Şimdi 2. madde @lem:frai-extension-homogeneous lemmasının 3. maddesinden ve @thm:frai-fraisse teoreminden, 1. madde de 2. maddeden çıkar. 3. madde @lem:frai-extension-homogeneous lemmasının 2. maddesidir, çünkü her çizgenin yaşı $\mathcal{K}$ içindedir. 4. madde için: genişletme özelliğini taşıyan çizgelerin teorisi, denklik farkıyla, Kısım 9.5'in $T_{\mathcal{K}}$ teorisidir. İkisi de alt yapıların çizge olduğunu ve her sonlu çizgenin olanaklı her yolla bir köşe genişlediğini söyler. Demek ki 4. madde @thm:frai-theory teoremidir.
:::

## Basamak çizgesi

::: proposition prop:frai-digits (Basamak çizgesi rastgele çizgedir)
Köşeler doğal sayılar olsun ve $i < j$ için, $j$'nin $2^i$ yerindeki ikili basamağı $1$ ise $i$ ile $j$'yi bağlayın. Bu çizge genişletme özelliğini taşır, dolayısıyla $\mathfrak{R}$'ye izomorftur.
:::

::: proof
$U$ ve $V$ ayrık ve sonlu kümeler olsun. $U \cup V$'nin her elemanından büyük bir $m$ seçin ve $z = 2^m + \sum_{u \in U} 2^u$ olsun. Her $w \in U \cup V$ için $w < m < 2^m \leq z$ olur, dolayısıyla $z \notin U \cup V$ olur ve $w$, ancak ve ancak $z$'nin $2^w$ yerindeki basamağı $1$ ise $z$'ye bağlıdır. $z$'nin ikili basamakları $2^m$ yerinde ve $u \in U$ için $2^u$ yerlerinde $1$, başka her yerde $0$'dır. Demek ki $z$ her $u \in U$'ya bağlıdır ve hiçbir $v \in V$'ye bağlı değildir, çünkü $v \notin U$ ve $v \neq m$'dir.
:::

## Rastgele çizgeyi parçalara ayırmak

::: proposition prop:frai-pieces (Bir parça bütündür)
$\mathfrak{R}$'nin köşe kümesi sonlu sayıda ayrık parçaya ayrılsın. O zaman parçalardan en az birinin üzerindeki üretilmiş alt çizge $\mathfrak{R}$'ye izomorftur.
:::

::: proof
Önce iki parça, $P_1$ ve $P_2$, olsun. Bir parça boşsa öbürü bütün $\mathfrak{R}$'dir. Değilse, üretilmiş alt çizgesi genişletme özelliğini taşıyan bir parça @thm:frai-random-graph gereğince $\mathfrak{R}$'nin bir kopyasıdır. Bu yüzden iki üretilmiş alt çizgenin hiçbirinin bu özelliği taşımadığını varsayalım; bir çelişki elde ederiz. $P_1 \setminus (U_1 \cup V_1)$ içinde tanığı olmayan ayrık ve sonlu $U_1, V_1 \subseteq P_1$ kümeleri ve $P_2 \setminus (U_2 \cup V_2)$ içinde tanığı olmayan ayrık ve sonlu $U_2, V_2 \subseteq P_2$ kümeleri vardır. $U = U_1 \cup U_2$ ve $V = V_1 \cup V_2$ kümeleri ayrıktır, dolayısıyla $\mathfrak{R}$'nin bir $z \notin U \cup V$ tanığı vardır. $z \in P_1$ ise $z \notin U_1 \cup V_1$ olur ve $z$, $P_1$ içinde $U_1$ ve $V_1$ için bir tanıktır; bu bir çelişkidir. $z \in P_2$ ise aynısı $U_2$ ve $V_2$ için geçerlidir.

$r > 2$ parça için, $P_1$'e ve öbürlerinin birleşimine ayırın. $P_1$, $\mathfrak{R}$'nin bir kopyası değilse öbürlerinin birleşimi bir kopyadır ve $r - 1$ parçaya ayrılmıştır. $r$ üzerinde tümevarım ispatı bitirir.
:::

İspat yalnızca genişletme özelliğini kullanır, parçaların nasıl seçildiğini kullanmaz. $\mathfrak{R}$'nin tümleyeni $\mathfrak{R}$'ye izomorftur: ayrıtlarla ayrıt olmayan çiftlerin yerlerini değiştirin; o zaman $U$ ve $V$ için genişletme özelliği, $V$ ve $U$ için olan özelliğe dönüşür.

::: check chk:frai-random-graph

1. $U = \{2\}$ ve $V = \{0, 1\}$ için @prop:frai-digits önermesindeki kural hangi köşeyi verir?
2. Köşeleri $\mathbb{N}$ olan ve her çifti bağlı olan çizge, $k = 0$ ve $l = 1$ için genişletme özelliğini taşır mı?
3. Basamak çizgesinde $P_1$ çift sayılar, $P_2$ tek sayılar olsun. @prop:frai-pieces hangi parçayı seçer, yoksa iki parça da $\mathfrak{R}$'nin kopyası olabilir mi?

:::
