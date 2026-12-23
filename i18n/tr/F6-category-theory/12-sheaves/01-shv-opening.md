---
title: "Açık kümeler üzerinde fonksiyonlar"
source: content/F6-category-theory/12-sheaves/01-shv-opening.md
source_hash: "4974166b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $\mathbb{R}$'nin açık kümeleri üzerinde tanımlı fonksiyonlara bakar ve bir örtünün parçaları üzerinde tanımlı fonksiyonların ne zaman birleşim üzerindeki tek bir fonksiyondan geldiğini sorar. Cevap fonksiyon sınıfına bağlıdır ve bölümün geri kalanı onu bir tanıma dönüştürür.

## Kısıtlama ve yapıştırma

Bir $U \subseteq \mathbb{R}$ açık kümesi için $C(U)$, sürekli $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun. $V \subseteq U$ açık olduğunda, her $f \in C(U)$ fonksiyonunun $f|_V \in C(V)$ kısıtlaması vardır. $U$'nun kendisine kısıtlamak hiçbir şeyi değiştirmez ve $W \subseteq V \subseteq U$ için önce $V$'ye, sonra $W$'ye kısıtlamak, doğrudan $W$'ye kısıtlamakla aynıdır.

$U$, $U_i$ açık kümelerinin birleşimi olsun ve $f_i \in C(U_i)$ fonksiyonları şu koşulu sağlasın:
$$ f_i|_{U_i \cap U_j} = f_j|_{U_i \cap U_j} \quad \text{şu değerlerin her biri için: } i, j . $$ {#eq:shv-compatible}
O zaman öyle tek bir $f \in C(U)$ vardır ki her $i$ için $f|_{U_i} = f_i$ olur. $x \in U$ için $x \in U_i$ olan bir $i$ seçer ve $f(x) = f_i(x)$ alırız; @eq:shv-compatible, $i$ seçiminin önemli olmadığını söyler. $f$ fonksiyonu süreklidir: bir $W \subseteq \mathbb{R}$ açık kümesi için $f^{-1}(W)$ ters görüntüsü $f_i^{-1}(W)$ kümelerinin birleşimidir ve bunların her biri $U_i$ içinde, dolayısıyla $\mathbb{R}$ içinde açıktır. Böyle tek fonksiyon odur, çünkü her noktadaki değeri bellidir.

@fig:shv-opening içindeki resmin sol tarafı, $(-2, 1)$ üzerindeki $x^2$ fonksiyonunu ve $(-1, 2)$ üzerindeki bir $g$ fonksiyonunu gösterir; $g$, $1$'e kadar $x^2$, $1$'den sonra ise $2x - 1$ teğet doğrusudur. Bunlar $(-1, 1)$ üzerinde uyuşur, bu yüzden $(-2, 2)$ üzerinde tek bir sürekli fonksiyona yapışır.

## Üç fonksiyon türü daha

Aynı iki adım, yani kısıtlama ve yapıştırma, başka fonksiyon türleri için de anlamlıdır. Bu türler farklı davranır.

::: example ex:shv-four-kinds (Türevlenebilir, sınırlı ve sabit fonksiyonlar)
1. *Türevlenebilir fonksiyonlar.* $D(U)$, türevlenebilir $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun (@def:derivative). $x$ noktasındaki türev yalnızca fonksiyonun $x$ yakınındaki değerlerine bağlıdır. Bu yüzden @eq:shv-compatible koşulunu sağlayan $f_i \in D(U_i)$ fonksiyonları, $U$ üzerinde türevlenebilir bir fonksiyona yapışır. @fig:shv-opening içindeki $g$ fonksiyonu $1$'de türevlenebilirdir, çünkü iki formülün de oradaki türevi $2$'dir. Böylece $f$ ve $g$, $(-2, 2)$ üzerinde türevlenebilir bir fonksiyona yapışır.
2. *Sınırlı fonksiyonlar.* $B(U)$, $U$ üzerindeki sınırlı sürekli fonksiyonların kümesi olsun. Kısıtlama bir fonksiyonu sınırlı bırakır. Ama @fig:shv-opening içindeki resmin sağ tarafı, $x$ fonksiyonunun $n \in \mathbb{Z}$ için $(n - 1, n + 1)$ aralıklarına kısıtlamalarını gösterir. Her kısıtlama $|n| + 1$ ile sınırlıdır ve bunların herhangi ikisi kesişimlerinde uyuşur. Yine de yapışarak verdikleri tek fonksiyon $x$'tir ve bu fonksiyon $\mathbb{R}$ üzerinde sınırlı değildir.
3. *Sabit fonksiyonlar.* $K(U)$, sabit $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun. $U = (0, 1) \cup (2, 3)$ üzerinde, $(0, 1)$ üzerindeki $0$ sabiti ile $(2, 3)$ üzerindeki $1$ sabiti boş kesişimde uyuşur, ama $U$ üzerinde kısıtlamaları bu ikisi olan bir sabit fonksiyon yoktur. Yapışarak verdikleri fonksiyon *yerel sabittir*: her noktanın, üzerinde fonksiyonun sabit olduğu bir açık komşuluğu vardır.
:::

Üç türün her birinde $U$ üzerindeki bir fonksiyonu, bir örtünün parçalarına kısıtlamaları yine belirler, çünkü o bir fonksiyondur. Sağlanmayabilecek olan, yapıştırılan fonksiyonun aynı türün içinde var olmasıdır.

## Yerel ve global koşullar

Fonksiyonlar üzerindeki bir koşula şu durumda *yerel* deyin: $U$'nun her noktasının, $f|_V$ koşulu sağlayacak biçimde bir $V \subseteq U$ açık komşuluğu varsa, $U$ üzerindeki $f$ fonksiyonu da koşulu sağlar. Süreklilik, türevlenebilirlik ve yerel sabitlik yerel koşullardır. Sınırlılık ve sabitlik yerel değildir, çünkü bütün değerlerden aynı anda söz ederler. Yerel bir koşulu olan fonksiyonlar, $C(U)$ için verilen argüman gereğince yapışır: yapıştırılan fonksiyon koşulu her noktanın yakınında sağlar.

İlgili bir soru, yerel davranışı verilmiş olan ve her noktanın yakınında bulunan ama bütün uzay üzerinde bulunmayan bir fonksiyon ister. $p \colon \mathbb{R} \to S^1$, $p(t) = (\cos 2 \pi t, \sin 2 \pi t)$ doğruyu çemberin çevresine sarsın. Her $A \ne S^1$ açık yayı üzerinde $p \circ s = 1_A$ olan sürekli $s \colon A \to \mathbb{R}$ dönüşümleri vardır; bunlar açının $2 \pi$'ye bölünmüş dallarıdır. Bir yayın tek bir noktasında uyuşan iki dal bütün yay üzerinde uyuşur, bu yüzden dallar bağlantılı kesişimler boyunca yapışır. Yine de $p \circ s = 1_{S^1}$ olan sürekli bir $s \colon S^1 \to \mathbb{R}$ yoktur. @sec:shv-etale kısmı bu dönüşüme geri döner.

Bölüm bu gözlemleri kesinleştirir. Bir ön demet (@sec:shv-presheaves), $C(U)$, $D(U)$, $B(U)$ ya da $K(U)$ kümelerini kısıtlamalarıyla birlikte kaydeder; bir demet (@sec:shv-sheaves) ise yapıştırmanın her zaman işlediği bir ön demettir. Bölümün sorusu, hangi yerel verilerin global verilere yapıştığı ve yapışmadıkları bir ön demetin nasıl onarılacağıdır.

::: check chk:shv-opening
1. $P(U)$, yalnızca pozitif değerler alan sürekli $U \to \mathbb{R}$ fonksiyonlarının kümesi olsun. @eq:shv-compatible koşulunu sağlayan $f_i \in P(U_i)$ fonksiyonları $P(U)$ içinde bir fonksiyona yapışır mı?
2. Kaç tane yerel sabit $(0, 1) \cup (2, 3) \cup (4, 5) \to \{0, 1\}$ fonksiyonu vardır ve bunların kaçı sabittir?
3. Sınırlı sürekli fonksiyonların, sonlu sayıda açık kümeden oluşan her örtü boyunca yapıştığını gösterin.
:::
