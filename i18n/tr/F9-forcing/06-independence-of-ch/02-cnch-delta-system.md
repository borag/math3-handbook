---
title: Örtüşen sonlu kümeler
source: content/F9-forcing/06-independence-of-ch/02-cnch-delta-system.md
source_hash: "d691a67d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:cnch-triangles içindeki resmin sol kısmında olduğu gibi, yedi farklı nokta ikilisi alın. Bunlardan üçünün basit bir örüntüsü olduğunu iddia ediyoruz: ya ikişer ikişer ayrıktırlar ya da bir noktayı paylaşırlar ve başka hiçbir şeyi paylaşmazlar.

Bir nokta ikililerden üçünde bulunuyorsa, bu üç ikili bu noktayı paylaşır ve ispat biter. Bulunmuyorsa her nokta ikililerin en çok ikisinde bulunur. Bu yüzden her ikili, diğerlerinin en çok ikisiyle kesişir: her ucunda biriyle. Bir ikili seçin ve onunla kesişen ikilileri atın. Geriye en az dört ikili kalır. Bunlardan birini seçin ve yine onunla kesişen ikilileri atın. Geriye en az bir ikili kalır. Seçtiğimiz iki ikili ile bu sonuncusu ikişer ikişer ayrıktır.

Altı ikiliyle iddia yanlış olabilir. Şeklin sağ kısmı birbirinden uzak iki üçgeni gösteriyor. Her nokta yalnızca iki ikilide bulunur. Altı ikilinin herhangi üçü arasında ikisi aynı üçgendedir, bu yüzden kesişirler.

::: figure fig:cnch-triangles {fig=f9-cnch-triangles width=0.95}
Solda: ayrıt olarak çizilmiş yedi nokta ikilisi. Üç kalın ayrıt ikişer ikişer ayrıktır. Sağda: iki üçgen oluşturan altı ikili. Bunların hiçbir üçü ikişer ikişer ayrık değildir ve hiçbir üçü bir noktayı paylaşmaz.
:::

## Bir ortak parçası olan aileler

::: definition def:cnch-delta-system (Δ-sistemi)
Bir $(A_i)_{i \in I}$ kümeler ailesi, $I$ içindeki bütün $i \ne j$ için $A_i \cap A_j = R$ ise, *kökü* $R$ olan bir **Δ-sistemi**dir (Δ-system).
:::

Demek ki bir Δ-sisteminin kümeleri kökü paylaşır ve kökün dışında ikişer ikişer ayrıktır, @fig:cnch-delta-system içindeki gibi. Kök boş olabilir. O zaman kümeler ikişer ikişer ayrıktır. Kombinatorikte böyle bir aileye *ayçiçeği* de denir: kök çiçeğin ortasıdır, ayrık kalan parçalar da taç yapraklardır.

::: figure fig:cnch-delta-system {fig=f9-cnch-delta-system width=0.85}
Altı kümeden oluşan bir Δ-sistemi. Kümelerin hepsi, burada iki noktası olan $R$ kökünü içerir. Kalan $A_i \setminus R$ parçaları ikişer ikişer ayrıktır.
:::

::: example ex:cnch-delta-ordinals (Kökü bulun)
$\alpha < \omega_1$ için $A_\alpha = \{0, \alpha, \alpha + 1\}$ olsun. Bu aile bir Δ-sistemi değildir: $A_5 \cap A_6 = \{0, 6\}$ ve $A_5 \cap A_8 = \{0\}$. Şimdi yalnızca $\alpha > 0$ bir limit ordinal olan $A_\alpha$ kümelerini tutun. İki limit ordinal $\alpha < \beta$ için $\alpha + 1 < \beta$ olur, bu yüzden $A_\alpha \cap A_\beta = \{0\}$. $\aleph_1$ tane sayılabilir limit ordinal vardır. Böylece ailenin içinde, kökü $\{0\}$ olan sayılamaz bir Δ-sistemi bulduk.
:::

Bu, sonlu kümelerden oluşan her sayılamaz aile için işe yarar. Bu sonuca **Δ-sistemi lemması** (Δ-system lemma) denir.

::: lemma lem:cnch-delta-system (Δ-sistemi lemması)
$I$ sayılamaz bir küme ve $(A_i)_{i \in I}$ sonlu kümelerden oluşan bir aile olsun. O zaman öyle bir sayılamaz $J \subseteq I$ kümesi vardır ki $(A_i)_{i \in J}$ bir Δ-sistemidir.
:::

::: proof
*Tek bir büyüklük.* $I$ kümesi, $n \in \omega$ olmak üzere sayılabilir sayıdaki $\{i \in I : |A_i| = n\}$ kümelerinin birleşimidir. Sayılabilir kümelerin sayılabilir bir birleşimi sayılabilirdir (@thm:crd-union-bound). Bu yüzden bu kümelerden biri sayılamazdır ve bütün $A_i$ kümelerinin aynı $n$ büyüklüğünde olduğunu varsayabiliriz. $n$ üzerinde tümevarım kullanırız. $n = 0$ için bütün kümeler boştur ve $J = I$, $\emptyset$ köküyle istenen kümedir.

$n > 0$ olsun ve iddianın, büyüklüğü $n - 1$ olan kümelerin aileleri için doğru olduğunu varsayalım.

*Durum 1: bir $x$ noktası sayılamaz sayıda $A_i$ kümesinde bulunur.* $I' = \{i \in I : x \in A_i\}$ olsun. $i \in I'$ için $A_i \setminus \{x\}$ kümelerinin büyüklüğü $n - 1$'dir. Tümevarım hipotezine göre öyle bir sayılamaz $J \subseteq I'$ vardır ki bu kümeler $i \in J$ için, kökü bir $R$ olan bir Δ-sistemi oluşturur. O zaman $(A_i)_{i \in J}$, kökü $R \cup \{x\}$ olan bir Δ-sistemidir.

*Durum 2: her nokta yalnızca sayılabilir sayıda $A_i$ kümesinde bulunur.* $\xi < \omega_1$ için $i_\xi \in I$ elemanlarını, $A_{i_\xi}$ kümeleri ikişer ikişer ayrık olacak şekilde özyinelemeyle seçeriz. Her $\eta < \xi$ için $i_\eta$ elemanının seçilmiş olduğunu varsayalım. $B = \bigcup_{\eta < \xi} A_{i_\eta}$ kümesi, sonlu kümelerin sayılabilir bir birleşimi olarak sayılabilirdir. $B$'nin her noktası sayılabilir sayıda $A_i$ kümesinde bulunur. Bu yüzden yalnızca sayılabilir sayıda $A_i$ kümesi $B$ ile kesişir. $I$ sayılamaz olduğundan, $A_i \cap B = \emptyset$ olan bir $i \in I$ vardır. $i_\xi$ böyle bir $i$ olsun. $A_i$ kümelerinin $n > 0$ elemanı vardır, bu yüzden $A_{i_\xi}$ önceki bütün kümelerden farklıdır ve $i_\xi$ elemanları ikişer ikişer farklıdır. O zaman $J = \{i_\xi : \xi < \omega_1\}$ sayılamazdır ve $(A_i)_{i \in J}$, kökü boş olan bir Δ-sistemidir.
:::

İki durumu yedi ikiliyle karşılaştırın. Orada istediğimiz sayı “üç” idi ve üç ikilide bulunan bir nokta Durum 1'e karşılık geliyordu. Burada “üç”ün yerini “sayılamaz” alır.

Lemmada aynı küme, birçok $i$ için $A_i$ olarak ortaya çıkabilir. Bu, sayılamaz sayıda $i$ için olursa, bunlar kökü kümenin kendisi olan bir Δ-sistemi oluşturur. İspat, seçim aksiyomunu sayılabilir kümelerin birleşimi için ve $i_\xi$ elemanlarının seçimi için kullanır.

::: pitfall
Lemma sayılamaz bir aile gerektirir. $\{0\}, \{0, 1\}, \{0, 1, 2\}, \dots$ kümeleri sonsuz sayıda sonlu kümedir ve bunların hiçbir üçü bir Δ-sistemi oluşturmaz. Büyüklüğü sınırlı olan kümeler için sonsuz sayıda küme yeterlidir (@exr:cnch-countable-family).
:::

## Antizincirler sayılabilirdir

İki koşulun ortak bir genişlemesi yoksa bağdaşmayan koşullar olduklarını ve bir antizincirin, ikişer ikişer bağdaşmayan koşulların bir kümesi olduğunu hatırlayın.

::: definition def:cnch-ccc (Sayılabilir zincir koşulu)
Bir zorlama kısmi sıralı kümesinin içindeki her antizincir sayılabilirse, bu küme **sayılabilir zincir koşulu**nu (countable chain condition) sağlar ya da kısaca *ccc'yi sağlar*.
:::

Ad, bir antizincirin aynı büyüklükte bir zincir verdiği Boole cebirlerinden gelir. Bu koşulu bir $\mathbb{P} \in M$ kısmi sıralı kümesi için kullanır ve *$M$ içinde* okuruz: “$\mathbb{P}$, $M$ içinde ccc'yi sağlar” cümlesi, $\mathbb{P}$'nin her $A \in M$ antizincirinin $M$ içinde sayılabilir olduğunu söyler. $M$'nin dışından bakıldığında $M$'deki her kısmi sıralı küme sayılabilirdir ve koşul hiçbir şey söylemezdi.

::: proposition prop:cnch-ccc (Sonlu kısmi fonksiyonlar ve ccc)
$I$ ve $J$, $J \ne \emptyset$ olan kümeler olsun.

1. $J$ sayılabilirse $\operatorname{Fn}(I, J)$ ccc'yi sağlar. $I$ kümesi herhangi bir büyüklükte olabilir.
2. $I \ne \emptyset$ ise ve $J$ sayılamazsa $\operatorname{Fn}(I, J)$ ccc'yi sağlamaz.
:::

::: proof
*Madde 1.* $(p_i)_{i \in K}$, $K$ sayılamaz olmak üzere bir koşullar ailesi olsun. Bunlardan ikisinin, $i \ne j$ olan bir $p_i$ ile bir $p_j$ koşulunun, bağdaştığını gösteririz. $\operatorname{dom}(p_i)$ tanım kümeleri sonlu kümelerdir. @lem:cnch-delta-system gereğince öyle bir sayılamaz $K' \subseteq K$ vardır ki $i \in K'$ için tanım kümeleri, kökü bir $R$ olan bir Δ-sistemi oluşturur. Kök, sonlu bir kümenin parçası olarak sonludur. Bu yüzden $R$'den $J$'ye yalnızca sayılabilir sayıda fonksiyon vardır. $p_i \restriction R$ fonksiyonu her $i \in K'$ için bunlardan biridir. $R$'den $J$'ye her fonksiyon yalnızca sayılabilir sayıda $i$'ye ait olsaydı, $K'$ sayılabilir olurdu. Bu yüzden $K'$ içinde $p_i \restriction R = p_j \restriction R$ olan $i \ne j$ vardır. $p_i$ ve $p_j$ fonksiyonlarının ortak yerleri yalnızca $R$'deki yerlerdir ve orada aynı değerleri alırlar. Bu yüzden $p_i \cup p_j$, her ikisini de genişleten bir koşuldur. Demek ki koşulların hiçbir sayılamaz kümesi bir antizincir değildir.

*Madde 2.* Bir $x \in I$ alın. $j \in J$ için $\{(x, j)\}$ koşulları ikişer ikişer bağdaşmaz ve bunlardan sayılamaz sayıda vardır.
:::

Tablonun satır sayısı önemli değildir. $\operatorname{Fn}(\omega_2 \times \omega, 2)$ kısmi sıralı kümesinin $\aleph_2$ koşulu vardır ve içindeki her antizincir sayılabilirdir.

*Modelin içinde.* Önerme ZFC'nin bir teoremidir, bu yüzden $M$'de doğrudur. $I, J \in M$ olsun. $I \times J$ kümesinin her sonlu alt kümesi $M$'dedir, bu yüzden $\operatorname{Fn}(I, J)$, $M$'nin içinde ve dışında aynı kümedir. Dolayısıyla $J$, $M$ içinde sayılabilirse $\operatorname{Fn}(I, J)$, $M$ içinde ccc'yi sağlar.

::: remark rem:cnch-pairwise-compatible (Biraz daha fazlası)
Madde 1'in ispatı, bağdaşan iki koşuldan fazlasını verir. Sayılabilir sayıdaki $R \to J$ fonksiyonlarından biri sayılamaz sayıda $i \in K'$ elemanına aittir ve bu $i$'ler için $p_i$ koşulları *ikişer ikişer* bağdaşır. Demek ki $J$ sayılabilir olmak üzere, $\operatorname{Fn}(I, J)$ koşullarının her sayılamaz ailesinin, herhangi iki üyesi bağdaşan sayılamaz bir alt ailesi vardır. Kısım 7.6 bu özelliğe geri döner.
:::

::: check chk:cnch-delta-system
1. $\{1, 2, 3\}, \{1, 2, 4\}, \{1, 3, 4\}, \{1, 5, 6\}, \{2, 3, 7\}, \{1, 7, 8\}$ arasında üç üyeli bir Δ-sistemi bulun.
2. $\alpha < \omega_1$ için $B_\alpha = \{\alpha, \alpha + \omega\}$ olsun. Bu ailede sayılamaz bir Δ-sistemi bulun. Kökü nedir?
3. @prop:cnch-ccc için verilen ispat, $J$'nin sayılabilir olduğunu nerede kullanır?
4. $\operatorname{Fn}(\omega_1, \omega)$ ccc'yi sağlar mı? Peki $\operatorname{Fn}(3, \omega_1)$?
:::
