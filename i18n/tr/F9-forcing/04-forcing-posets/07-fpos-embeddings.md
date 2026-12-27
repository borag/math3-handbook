---
title: İki kısmi sıralı küme aynı işi gördüğünde
source: content/F9-forcing/04-forcing-posets/07-fpos-embeddings.md
source_hash: "9b2264a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kısmi sıralı küme farklı görünebilir ve yine de aynı jenerik nesneleri verebilir.

## Aynı dört uç

$\operatorname{Fn}(2, 2)$ kısmi sıralı kümesini, sıfırlardan ve birlerden oluşan, uzunluğu en çok 2 olan bütün dizilerin ağacıyla karşılaştırın. Birinci kısmi sıralı kümenin dokuz koşulu, ikincinin yedi koşulu vardır. Ağaçta ${\cdot}0$ ve ${\cdot}1$ koşulları yoktur, çünkü ağaç önce 0 numaralı yerdeki değere karar verir. Ama her iki kısmi sıralı kümenin her koşulunun altında $00$, $01$, $10$ ve $11$ koşullarının dördünden biri vardır. Jenerik bir filtre bu dördünden birini içerir ve o zaman filtrenin tamamını biliriz. @fig:fpos-embedding ortak kısmı gösteriyor.

::: figure fig:fpos-embedding {fig=f9-fpos-embedding width=0.98}
Aynı yoğun kısma sahip iki kısmi sıralı küme; ortak kısım renklidir. Sol: $\operatorname{Fn}(2, 2)$. Sağ: uzunluğu en çok 2 olan dizilerin ağacı.
:::

## İki tür dönüşüm

::: definition def:fpos-embedding (Yoğun gömmeler ve tam gömmeler)
$\mathbb{P}$ ve $\mathbb{Q}$ zorlama kısmi sıralı kümeleri olsun. Bir $i: \mathbb{P} \to \mathbb{Q}$ dönüşümüne, bütün $p, p' \in \mathbb{P}$ ve $q \in \mathbb{Q}$ için şunlar sağlanıyorsa *tam gömme* denir:

1. $p \le p'$ ise $i(p) \le i(p')$ olur;
2. $p \perp p'$ ise $i(p) \perp i(p')$ olur;
3. öyle bir $r \in \mathbb{P}$ koşulu vardır ki her $r' \le r$ için $i(r')$, $q$ ile bağdaşır. Böyle bir $r$'ye $q$'nun $\mathbb{P}$'ye bir *indirgemesi* denir.

$i$ dönüşümü 1 ve 2 özelliklerini taşıyorsa ve her $q \in \mathbb{Q}$ için $i(r) \le q$ olan bir $r \in \mathbb{P}$ varsa, $i$'ye **yoğun gömme** (dense embedding) denir.
:::

Özellik 1, özellik 2'nin karşıtını da verir: $r$, $p$ ile $p'$'nün ortak bir genişlemesiyse $i(r)$, $i(p)$ ile $i(p')$'nün ortak bir genişlemesidir. $i$'nin birebir olmasını ya da $i(p) \le i(p')$ koşulunun $p \le p'$ vermesini istemiyoruz. Yoğun bir gömme tamdır: $i(r) \le q$ ise bütün $r' \le r$ için $i(r') \le i(r) \le q$ olur. @thm:fpos-completion içindeki $e: \mathbb{P} \to \operatorname{RO}(\mathbb{P})^+$ dönüşümü yoğun bir gömmedir.

::: example ex:fpos-embeddings (Yoğun, tam ya da hiçbiri)
*Yoğun.* $2^{<\omega}$'nın $\operatorname{Fn}(\omega, 2)$ içine kapsama dönüşümü. Sonlu bir kısmi fonksiyon, tanım kümesi bir $n$ sayısı olana kadar genişletilebilir. Ağaçta bağdaşmayan iki dizi ortak bir yerde farklı değerler alır, bu yüzden $\operatorname{Fn}(\omega, 2)$ içinde de bağdaşmazlar.

*Tam ama yoğun değil.* $\operatorname{Fn}(E, 2)$'nin $\operatorname{Fn}(\omega, 2)$ içine kapsama dönüşümü; burada $E$, çift sayılar kümesidir. Tanım kümesinde yalnızca çift sayılar bulunan hiçbir koşul $\{(1, 0)\}$ koşulunun altında değildir. Ama her $q \in \operatorname{Fn}(\omega, 2)$ koşulunun $r = q \restriction E$ indirgemesi vardır. $r' \in \operatorname{Fn}(E, 2)$ ve $r' \supseteq r$ ise $r' \cup q$ bir koşuldur.

*Tam değil.* $p = \{(0, 0)\}$ olsun ve $\{\mathbb{1}, p\}$ kümesinin $\operatorname{Fn}(\omega, 2)$ içine kapsama dönüşümünü alalım. $q = \{(0, 1)\}$ koşulunun indirgemesi yoktur: $p$, hem $\mathbb{1}$'in hem $p$'nin bir genişlemesidir ve $p \perp q$ olur.
:::

## Jenerik filtreler birlikte taşınır

::: lemma lem:fpos-dense-embedding (Gömmeler ve jenerik filtreler)
$\mathbb{P}$, $\mathbb{Q}$ ve $i: \mathbb{P} \to \mathbb{Q}$ dönüşümü $M$'nin elemanları olsun. $G \subseteq \mathbb{P}$ için $G^* = \{q \in \mathbb{Q} : i(p) \le q \text{, en az bir eleman için: } p \in G\}$ olsun.

1. $i$ tam bir gömme olsun. $H$, $M$ üzerinde $\mathbb{Q}$'da jenerikse $i^{-1}[H]$, $M$ üzerinde $\mathbb{P}$'de jeneriktir.
2. $i$ yoğun bir gömme olsun. $G$, $M$ üzerinde $\mathbb{P}$'de jenerikse $G^*$, $M$ üzerinde $\mathbb{Q}$'da jeneriktir.
3. $i$ yoğun bir gömme olsun. $\mathbb{P}$ üzerindeki jenerik filtreler ile $\mathbb{Q}$ üzerindekiler arasındaki $G \mapsto G^*$ ve $H \mapsto i^{-1}[H]$ dönüşümleri birbirinin tersidir. $M$'yi alt küme olarak içeren geçişken bir ZF modeli, ancak ve ancak $G^*$'ı içeriyorsa $G$'yi içerir.
:::

::: proof
*Madde 1.* $G = i^{-1}[H]$ olsun. Önce $\mathbb{P}$'nin her yoğun $D \in M$ alt kümesi için $G \cap D \ne \emptyset$ olduğunu gösterelim. $i[D]$ kümesi $M$'dedir ve $\mathbb{Q}$'da ön yoğundur: $q \in \mathbb{Q}$ koşulunun indirgemesi $r$ olsun ve $d \in D$ olmak üzere $d \le r$ olsun. O zaman $i(d)$, $q$ ile bağdaşır. @prop:fpos-equivalent gereğince $H$, $d \in D$ olan bir $i(d)$ içerir ve $d \in G \cap D$ olur.

Şimdi $G$'nin bir filtre olduğunu gösterelim. $G$, $i$'nin 1 özelliği gereğince yukarı doğru kapalıdır. Boş değildir, çünkü yoğun $\mathbb{P}$ kümesiyle kesişir; bu yüzden $\mathbb{1} \in G$ olur. $p, p' \in G$ olsun. Şu küme $M$'dedir ve yoğundur:
$$ D = \{r \in \mathbb{P} : r \perp p, \text{ veya } r \perp p', \text{ veya hem } r \le p \text{ hem de } r \le p'\} $$
Bir $r \in G \cap D$ alalım. $r \perp p$ ise $i(r) \perp i(p)$ olur, ama her ikisi de $H$'dedir. Demek ki bu olanaksızdır ve $r \perp p'$ de olanaksızdır. Dolayısıyla $r$, $p$ ile $p'$'nün $G$'deki ortak bir genişlemesidir.

*Madde 2.* $G^*$ yukarı doğru kapalıdır ve $\mathbb{1}$'i içerir. $p, p' \in G$ olmak üzere $i(p) \le q$ ve $i(p') \le q'$ ise $i(r)$, $q$ ile $q'$'nün $G^*$'daki ortak bir genişlemesidir; burada $r \in G$, $p$ ile $p'$'nün ortak bir genişlemesidir. Şimdi $D \in M$, $\mathbb{Q}$'nun açık yoğun bir kümesi olsun. @prop:fpos-equivalent gereğince böyle kümelerle kesişmek yeterlidir. $E = \{p \in \mathbb{P} : i(p) \in D\}$ olsun. $E$'nin yoğun olduğunu gösterelim. $p$ verilsin; $d \le i(p)$ olan bir $d \in D$ ve $i(p') \le d$ olan bir $p'$ alalım. O zaman $i(p') \in D$ olur, çünkü $D$ açıktır. $p$ ve $p'$ koşulları bağdaşır, çünkü $i(p') \le i(p)$ olur. Ortak bir $r$ genişlemesi için $i(r) \le i(p')$ olur, bu yüzden $r \in E$ ve $r \le p$ elde edilir. Demek ki bir $p \in G \cap E$ vardır ve $i(p) \in G^* \cap D$ olur.

*Madde 3.* $G \subseteq i^{-1}[G^*]$ olur ve madde 1 ve 2 gereğince her iki küme de jenerik filtredir. Bu yüzden @prop:fpos-dense-below içindeki madde 3 gereğince eşittirler. Aynı şekilde $(i^{-1}[H])^* \subseteq H$ olur, çünkü $H$ yukarı doğru kapalıdır; bu yüzden bu ikisi de eşittir. $G$ ve $G^*$ kümelerinin her biri, $i \in M$ dönüşümüyle öbüründen hesaplanabilir.
:::

Demek ki $2^{<\omega}$'nın $\operatorname{Fn}(\omega, 2)$ içine kapsama dönüşümü sayesinde, yeni bir gerçek sayı için bu kısmi sıralı kümelerin birini ya da öbürünü kullanabiliriz. Ağaç üzerindeki jenerik bir filtre bir daldır.

## Tek bir sayılabilir kısmi sıralı küme

Her koşulun bağdaşmayan iki genişlemesinin bulunduğu bütün sayılabilir kısmi sıralı kümeler aynı işi görür.

::: theorem thm:fpos-countable-atomless (Sayılabilir atomsuz kısmi sıralı kümeler)
$\mathbb{P}$, her koşulun bağdaşmayan iki genişlemesinin bulunduğu sayılabilir bir zorlama kısmi sıralı kümesi olsun. O zaman $\omega^{<\omega}$ ağacından $\mathbb{P}$ içine yoğun bir gömme vardır.
:::

Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz.

::: proof
*Adım 1.* $D$ açık yoğun bir küme ve $q \in \mathbb{P}$ olsun. İddiamız şudur: $q$'nun ikişer ikişer bağdaşmayan genişlemelerinden oluşan öyle bir sonsuz $A \subseteq D$ kümesi vardır ki $q$'nun her genişlemesi en az bir $a \in A$ ile bağdaşır.

$r_0, s_0$, $q$'nun bağdaşmayan genişlemeleri olsun; $r_1, s_1$, $s_0$'ın bağdaşmayan genişlemeleri olsun ve böyle devam edelim. O zaman $r_0, r_1, r_2, \dots$ ikişer ikişer bağdaşmaz, çünkü $m < n$ için $r_m \perp s_m$ ve $r_n \le s_m$ olur. $d_n \in D$ olan bir $d_n \le r_n$ seçelim. $\{d_0, d_1, \dots\}$ kümesi, $D$ içinde $q$'nun altında sonsuz bir antizincirdir. Bunu, $D$'nin $q$'nun altındaki elemanlarından oluşan bütün antizincirler arasında maksimal olan bir $A$ antizincirine genişletelim. Bir $r \le q$ hiçbir $a \in A$ elemanıyla bağdaşmasaydı, $d \in D$ olan bir $d \le r$ genişlemesini $A$'ya ekleyebilirdik. Demek ki $A$ istediğimiz gibidir.

*Adım 2.* $\mathbb{P} = \{p_0, p_1, p_2, \dots\}$ olsun; burada tekrarlara izin verilir. $D_n = \{q : q \le p_n \text{ veya } q \perp p_n\}$ kümesi açık ve yoğundur. $j: \omega^{<\omega} \to \mathbb{P}$ dönüşümünü uzunluk üzerinde özyinelemeyle tanımlayalım. $j(\emptyset) = \mathbb{1}$ olsun. $s$'nin uzunluğu $n$ ise ve $j(s)$ tanımlanmışsa, $q = j(s)$ için Adım 1'deki gibi bir $A_s \subseteq D_n$ kümesi alalım ve $j(s^\frown 0), j(s^\frown 1), \dots$, $A_s$'nin tekrarsız bir listesi olsun.

*Adım 3.* $j$ dönüşümü yoğun bir gömmedir. $t$, $s$'yi genişletiyorsa kuruluş gereği $j(t) \le j(s)$ olur. $s$ ile $t$ bağdaşmıyorsa öyle bir $u$ dizisi ve öyle $k \ne l$ sayıları vardır ki $s$, $u^\frown k$ dizisini ve $t$, $u^\frown l$ dizisini genişletir. $j(u^\frown k) \perp j(u^\frown l)$ olduğundan $j(s) \perp j(t)$ de olur.

Son özellik için, her $p \in \mathbb{P}$ koşulunun, uzunluğu $n$ olan en az bir $s$ için $j(s)$ ile bağdaştığını $n$ üzerinde tümevarımla gösterelim. $n = 0$ için bu doğrudur, çünkü $j(\emptyset) = \mathbb{1}$ olur. $r$, $p$ ile $j(s)$'nin ortak bir genişlemesiyse $r$, $A_s$'nin en az bir elemanıyla bağdaşır; bu yüzden $p$ de en az bir $j(s^\frown k)$ ile bağdaşır. Şimdi $p = p_n$ olsun ve $j(s)$, $p_n$ ile bağdaşacak şekilde uzunluğu $n + 1$ olan bir $s$ alalım. $j(s) \in D_n$ olduğundan $j(s) \le p_n$ elde ederiz.
:::

$\mathbb{P} \in M$, $M$'de sayılabilirse teorem $M$'de doğrudur ve $M$'de böyle bir $j$ dönüşümü vardır. @lem:fpos-dense-embedding ile, böyle her kısmi sıralı kümenin $\omega^{<\omega}$ ile aynı genişlemeleri verdiğini görürüz. Demek ki $\operatorname{Fn}(\omega, 2)$ üzerindeki jenerik bir fonksiyon $\operatorname{Fn}(\omega, \omega)$ üzerinde bir jenerik fonksiyon verir ve ters yönde de aynısı olur.

::: example ex:fpos-tree-code (Doğal sayılardan bitlere)
$\mathbb{P} = 2^{<\omega}$ için yoğun bir gömmeyi açıkça yazabiliriz. $j(k_0, k_1, \dots, k_{m - 1}) = 0^{k_0}\, 1\, 0^{k_1}\, 1 \cdots 0^{k_{m - 1}}\, 1$ olsun; burada $0^k$, $k$ tane sıfırın yerine geçer. Örneğin $j(2, 0, 3) = 00110001$ olur. Değerler, boş dizi ve 1 ile biten bütün dizilerdir. Her $s$'nin bu türden bir $s^\frown 1$ genişlemesi vardır, bu yüzden görüntü yoğundur. İki sayı dizisi ilk kez $m$ yerinde farklılaşıyorsa, öbür değerde hâlâ 0 bulunan bir yerde değerlerden birinin sıradaki 1'i bulunur. Demek ki değerler bağdaşmaz.
:::

::: pitfall
İki kısmi sıralı küme, birinden öbürüne yoğun bir gömme olmadan da aynı jenerik nesneleri verebilir. Böyle bir gömme bulamazsanız tamlamalarını karşılaştırın.
:::

::: check chk:fpos-embeddings
1. $E$ çift sayılar kümesi ve $q = \{(0, 1), (1, 0), (4, 0)\}$ olsun. $q$'nun $\operatorname{Fn}(E, 2)$'ye iki indirgemesini bulun.
2. @ex:fpos-tree-code içinde $j(0, 0, 2)$ değerini hesaplayın ve $j(s) = 0101$ olan $s$'yi bulun. Hangi sonsuz bit dizileri bir $\omega \to \omega$ fonksiyonundan gelmez?
3. $i: \mathbb{P} \to \mathbb{Q}$ yoğun bir gömme ve $\mathbb{P}$ atomsuz olsun. $\mathbb{Q}$'nun atomsuz olduğunu gösterin.
:::
