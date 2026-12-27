---
title: Kategori ve ölçü
source: content/F9-forcing/11-descriptive-determinacy/04-dsdt-regularity.md
source_hash: "b937160e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gerçek sayılar kümesi iki biçimde küçük olabilir: birinci kategoriden olabilir (@def:baire-meagre) ya da sıfır ölçülü olabilir (@def:leb-measure-zero). Bunların hiçbiri ötekini gerektirmez. Bu kısımda tek bir ispat, analitik kümelerin her iki kavram için de iyi davrandığını gösterir. Bu ispat seçim aksiyomunu kullanır.

## Küçük bir hata farkıyla iyi kümeler

::: definition def:dsdt-baire-property (Baire özelliği)
$A \subseteq X$ bir küme olsun. $A \mathbin{\triangle} O$ simetrik farkı birinci kategoriden olacak şekilde bir $O$ açık kümesi varsa $A$ kümesinin **Baire özelliği** (property of Baire) vardır.
:::

Her Borel kümesinin bu özelliği vardır. Açık bir kümenin bu özelliği vardır. $A \mathbin{\triangle} O$ birinci kategoriden ise $A$'nın tümleyeni, $X \setminus \overline{O}$ açık kümesinden $(A \mathbin{\triangle} O) \cup (\overline{O} \setminus O)$ kümesinin bir alt kümesi kadar farklıdır ve açık bir kümenin $\overline{O} \setminus O$ sınırı hiçbir yerde yoğun değildir. Sayılabilir bir birleşim için açık kümelerin birleşimini alırız.

Ölçü için, ölçü teorisine ait bir olguya ihtiyacımız var. N6 cildi ölçüleri inşa eder. Burada bu olguyu literatürden alıyoruz [@oxtoby1980; @kechris1995, Kısım 17].

> *Madenî para ölçüsü.* $\mathcal{C}$'nin Borel kümeleri üzerinde, bitlerden oluşan her sonlu $s$ dizisi için $\mu([s]) = 2^{-\operatorname{len}(s)}$ olan tek bir sayılabilir toplamsal $\mu$ fonksiyonu vardır. Sayılabilir toplamsal şu demektir: ayrık $B_0, B_1, \dots$ kümeleri için $\mu(\bigcup_i B_i) = \sum_i \mu(B_i)$. Her $B$ Borel kümesi ve her $\varepsilon > 0$ için $\mu(O) < \mu(B) + \varepsilon$ olan bir $O \supseteq B$ açık kümesi vardır.

Demek ki $\mu([s])$, hilesiz bir madenî paranın $s$'nin bitlerini vermesi olasılığıdır. Bir $A \subseteq \mathcal{C}$ kümesi, ölçüsü istenildiği kadar küçük Borel kümelerinin içinde kalıyorsa bir *sıfır kümesi*dir. O zaman ölçüsü $0$ olan bir Borel kümesinin içinde kalır. Bir $A \subseteq \mathcal{C}$ kümesi, en az bir $B$ Borel kümesi için $A \mathbin{\triangle} B$ bir sıfır kümesi ise *ölçülebilir*dir ve o zaman $\mu(A) = \mu(B)$ olur.

Bu, $[0, 1]$ üzerindeki Lebesgue ölçülebilirliği ile aynıdır. İkili basamaklar $\mathcal{C}$'yi $[0, 1]$ üzerine örten biçimde gönderir ve $[s]$, uzunluğu $2^{-\operatorname{len}(s)}$ olan bir aralığa gider. Yalnızca sayılabilir çoklukta noktanın iki ters görüntüsü vardır. Ayrıca bir küme, ancak ve ancak bir sıfır kümesi farkıyla bir Borel kümesi ise Lebesgue ölçülebilirdir [@oxtoby1980].

## Her ikisi için tek ispat

$\mathcal{I}$, $X$'in alt kümelerinden oluşan bir aile olsun. Bu aile, üyelerinin her alt kümesini ve üyelerinin her sayılabilir birleşimini içeriyorsa bir *σ-ideal*dir. İki özelliği daha olan bir σ-ideali ele alıyoruz:

1. $\mathcal{I}$'nin her üyesi, $\mathcal{I}$'de olan bir Borel kümesinin içinde kalır;
2. $\mathcal{I}$'de olmayan, ikişer ikişer ayrık Borel kümelerinden oluşan her aile sayılabilirdir.

Bir küme, en az bir Borel kümesinden $\mathcal{I}$'nin bir üyesi kadar farklıysa *$\mathcal{I}$-ölçülebilir*dir.

::: lemma lem:dsdt-two-ideals (İki durum)
$X$'in birinci kategoriden alt kümeleri ve $\mathcal{C}$'nin sıfır kümeleri, 1 ve 2 özelliklerini taşıyan σ-ideallerdir. Birinci kategoriden kümeler için “$\mathcal{I}$-ölçülebilir”, “Baire özelliği olan” demektir.
:::

::: proof
*Birinci kategoriden kümeler.* Birinci kategoriden bir küme, hiçbir yerde yoğun olmayan kapalı kümelerin sayılabilir bir birleşiminin içinde kalır. Bu, özellik 1'i verir. Özellik 2 için $(B_i)_{i \in I}$, birinci kategoriden olmayan ayrık Borel kümeleri olsun. $B_i \mathbin{\triangle} O_i$ birinci kategoriden olacak şekilde $O_i$ açık kümeleri seçin. O zaman $O_i \ne \emptyset$ olur. $i \ne j$ için $O_i \cap O_j$ açık kümesi birinci kategoridendir, çünkü $B_i \cap B_j = \emptyset$. Demek ki Baire kategori teoremi (@thm:baire-category) gereğince bu küme boştur. Her $O_i$ bir $[s]$ temel kümesini içerir ve bunlardan yalnızca sayılabilir çoklukta vardır. Demek ki $I$ sayılabilirdir. Son iddia doğrudur, çünkü her Borel kümesinin Baire özelliği vardır.

*Sıfır kümeleri.* Özellik 1 tanımın bir parçasıdır. $(B_i)_{i \in I}$, pozitif ölçülü ayrık Borel kümeleri olsun. Her $n \ge 1$ için bunların en çok $n$ tanesinin ölçüsü en az $1/n$'dir, çünkü toplam en çok $1$'dir. Demek ki $I$ sayılabilirdir.
:::

::: lemma lem:dsdt-envelope (Zarflar)
$\mathcal{I}$, $X$ üzerinde 1 ve 2 özelliklerini taşıyan bir σ-ideal olsun. Her $A \subseteq X$ kümesi için öyle bir $\hat{A} \supseteq A$ Borel kümesi vardır ki her $B \supseteq A$ Borel kümesi için $\hat{A} \setminus B \in \mathcal{I}$ olur.
:::

::: proof
Zorn lemması gereğince, $\mathcal{I}$'de olmayan ve $A$ ile kesişmeyen, ikişer ikişer ayrık Borel kümelerinden oluşan bir maksimal aile vardır. Özellik 2 gereğince bu aile sayılabilirdir. $\hat{A}$, ailenin birleşiminin tümleyeni olsun. Bu, $A$'yı içeren bir Borel kümesidir. $B \supseteq A$ bir Borel kümesi olsun. $\hat{A} \setminus B$ kümesi Borel'dir, $A$ ile kesişmez ve ailenin bütün üyelerinden ayrıktır. $\mathcal{I}$'de olmasaydı onu aileye ekleyebilirdik.
:::

::: theorem thm:dsdt-baire-property (Analitik kümeler düzenlidir)
$\mathcal{I}$, $\mathcal{N}$ ya da $\mathcal{C}$ üzerinde 1 ve 2 özelliklerini taşıyan bir σ-ideal olsun. O zaman her analitik küme $\mathcal{I}$-ölçülebilirdir. Özel olarak, gerçek sayıların her analitik ve her koanalitik kümesinin Baire özelliği vardır ve $\mathcal{C}$'nin her analitik ve her koanalitik alt kümesi ölçülebilirdir.
:::

::: proof
$A$ analitik olsun ve $T$, @lem:dsdt-tree-form içindeki gibi bir ağaç olsun. $t \in \omega^{<\omega}$ için şunları tanımlayalım:
$$ A_t = \{x : (x, y) \in [T] \text{ en az bir şu eleman için: } y \supseteq t\} , \qquad C_t = \{x : (x \restriction \operatorname{len}(t), t) \in T\} . $$ {#eq:dsdt-pieces}
O zaman $A_\emptyset = A$ ve $A_t \subseteq C_t$ olur. $C_t$ kümesi açık ve kapalıdır, çünkü $x$'in yalnızca sonlu sayıda terimi önemlidir. @lem:dsdt-envelope ile verilen zarfla $B_t = \hat{A_t} \cap C_t$ olsun. Demek ki $B_t$, $A_t \subseteq B_t \subseteq C_t$ olan bir Borel kümesidir.

*Hatalar.* $A_t = \bigcup_n A_{t^\frown n} \subseteq \bigcup_n B_{t^\frown n}$ olur ve son küme Borel'dir. Demek ki zarfın özelliği gereğince şu küme
$$ N_t = B_t \setminus \bigcup_{n \in \omega} B_{t^\frown n} $$ {#eq:dsdt-errors}
$\mathcal{I}$'dedir. Yalnızca sayılabilir çoklukta $t$ vardır, bu yüzden $N = \bigcup_t N_t$ kümesi $\mathcal{I}$'dedir.

*Başka hata yoktur.* $B_\emptyset \setminus N \subseteq A$ olduğunu iddia ediyoruz. $x \in B_\emptyset \setminus N$ olsun. $x \notin N_\emptyset$ olduğundan, $x \in B_{(y_0)}$ olan bir $y_0$ vardır. $x \notin N_{(y_0)}$ olduğundan, $x \in B_{(y_0, y_1)}$ olan bir $y_1$ vardır ve bu böyle sürer. Bu, bütün $n$'ler için $x \in B_{y \restriction n} \subseteq C_{y \restriction n}$ olacak şekilde bir $y \in \mathcal{N}$ verir; burada $y$ bütün $n$'ler için aynıdır. Demek ki bütün $n$'ler için $(x \restriction n, y \restriction n) \in T$ olur ve $x \in A$ elde edilir.

Demek ki $B_\emptyset \setminus N \subseteq A \subseteq B_\emptyset$ olur ve $A$, $B_\emptyset$ Borel kümesinden $\mathcal{I}$'nin bir üyesi kadar farklıdır. Koanalitik kümeler için tümleyenleri alırız.
:::

Ağacı izler ve her düğümde küçük bir hatayı göz ardı ederiz; yalnızca sayılabilir çoklukta düğüm vardır. Zarflar gereklidir, çünkü başlangıçta $A_t$ parçalarının ölçülebilir olduğunu bilmiyoruz.

::: example ex:dsdt-flips (Küçük kümeler için bir test)
Bir $A \subseteq \mathcal{C}$ kümesi, $x'$ dizisi $x$'ten yalnızca sonlu sayıda yerde farklı olduğunda $x \in A$ her zaman $x' \in A$ olmasını gerektiriyorsa *sonlu değişiklikler altında değişmez*dir. Sonsuz sayıda bir içeren dizilerin $P$ kümesi buna bir örnektir.

Böyle bir $A$'nın Baire özelliği olsun. O zaman $A$ birinci kategoridendir ya da tümleyeni öyledir. $A$ birinci kategoriden değilse, bir $O \ne \emptyset$ açık kümesi için $A \mathbin{\triangle} O$ birinci kategoridendir. Demek ki en az bir $s$ için $[s] \setminus A$ kümesi birinci kategoridendir. $s$ ile aynı uzunluktaki her $t$ için, ilk bitlerin değiştirilmesi $[s]$'yi $[t]$ üzerine örten biçimde gönderir, birinci kategoriden kümeleri korur ve $[s] \setminus A$'yı $[t] \setminus A$ üzerine örten biçimde gönderir. Demek ki $\mathcal{C} \setminus A$, birinci kategoriden kümelerin sonlu bir birleşimidir.

Demek ki bu değişmezliği taşıyan analitik bir küme için orta yol yoktur. Ölçü için benzer bir yasa geçerlidir: $\mu(A)$, $0$ ya da $1$'dir.
:::

Bu ne kadar ileri gider? İspat, $\omega$ üzerinde bir ağaca ihtiyaç duyar. Bir $\boldsymbol{\Sigma}^1_2$ kümesinin benzer bir ağacı vardır, ama bu ağaç sayılamaz bir ordinal üzerindedir (Kısım 11.5) ve $\aleph_1$ tane küçük kümenin birleşiminin küçük olması gerekmez. Kısım 11.6, bunun ispatın bir zayıflığı olmadığını gösterir: ZFC tutarlıysa, ZFC teoremi bir sonraki düzey için ispatlayamaz.

::: check chk:dsdt-regularity
1. @ex:dsdt-infinitely-many içindeki $P$ kümesinin Baire özelliği olduğunu hangi $O$ açık kümesi gösterir?
2. $\mathcal{I}$, $\mathcal{C}$'nin sayılabilir alt kümelerinin ailesi olsun. 1 ve 2 özelliklerinden hangisi sağlanmaz?
3. $\hat{A}$ ve $A^*$, $A$'nın iki zarfı olsun. $\hat{A} \mathbin{\triangle} A^* \in \mathcal{I}$ olduğunu gösterin.
4. @thm:dsdt-baire-property için verilen ispat, $T$'nin $\omega \times \omega_1$ üzerinde değil de $\omega \times \omega$ üzerinde bir ağaç olduğunu nerede kullanır?
:::
