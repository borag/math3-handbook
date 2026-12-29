---
title: Teorem ve zenginleştirmeler için biçimi
source: content/F8-model-theory/03-ultraproducts/02-ulpr-los.md
source_hash: "468e38a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Łoś teoremi formüllerden söz eder. Bu kısım onu kümelere ve fonksiyonlara taşır. Bunun için dile semboller ekleriz ve ultraçarpımın değişmediğini kontrol ederiz.

## Teorem, bu cildin harfleriyle

$I$ boş olmayan bir küme, $U$, $I$ üzerinde bir ultrafiltre ve $(\mathfrak{M}_i)_{i \in I}$, $\mathcal{L}$-yapılarının bir ailesi olsun. Dil herhangi bir büyüklükte olabilir. $\mathfrak{M}_i$ yapıları *çarpanlar*, $i$ ise bir *indis*tir. $\prod_{i \in I} \mathfrak{M}_i / U$ ultraçarpımının evreni, $a \in \prod_{i \in I} M_i$ fonksiyonlarının $[a]$ sınıflarının kümesidir (@def:lsk-ultraproduct). Böyle fonksiyonlardan oluşan bir $a = (a_1, \dots, a_n)$ sıralısı için $a(i) = (a_1(i), \dots, a_n(i))$ ve $[a] = ([a_1], \dots, [a_n])$ olsun.
$$ \lVert \varphi(a) \rVert = \{i \in I : \mathfrak{M}_i \models \varphi(a(i))\} $$
gösterimiyle Łoś teoremi şunu söyler:
$$ \prod_{i \in I} \mathfrak{M}_i / U \models \varphi([a]) \iff \lVert \varphi(a) \rVert \in U . $$

$U$, $i_0$'ın esas ultrafiltresiyse $[a] = [b]$, $a(i_0) = b(i_0)$ demektir ve $[a] \mapsto a(i_0)$, ultraçarpımdan $\mathfrak{M}_{i_0}$'a bir izomorfizmadır. Demek ki esas bir ultrafiltre çarpanlardan birini geri verir, yeni bir şey vermez. @exr:ulpr-principal ayrıntıları ister.

::: definition def:ulpr-ultrapower (Ultrakuvvet)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı ve $U$, $I$ üzerinde bir ultrafiltre olsun. $\mathfrak{M}^I / U$ **ultrakuvvet**i (ultrapower), her $i \in I$ için $\mathfrak{M}_i = \mathfrak{M}$ olan ailenin ultraçarpımıdır. $d \colon M \to M^I / U$ *köşegen dönüşümü*, $m$'yi, değeri $m$ olan sabit fonksiyonun sınıfına gönderir.
:::

Köşegen dönüşümü bir elemanter gömmedir (@prop:lsk-diagonal), dolayısıyla $\mathfrak{M} \equiv \mathfrak{M}^I / U$. Sık sık $d(m)$ yerine $m$ yazarız ve o zaman $\mathfrak{M} \preccurlyeq \mathfrak{M}^I / U$ olur. Örneğin $(\mathbb{Q}, <)$ sıralamasının bir ultrakuvveti yine uç noktasız bir yoğun doğrusal sıralamadır ve $K$ üzerindeki bir $V \neq 0$ vektör uzayının bir ultrakuvveti, $K$ üzerinde $V$'yi içeren bir vektör uzayıdır. $M$ sonluysa köşegen dönüşümü örtendir (@exr:lsk-finite-ultrapower).

## Sembolleri unutmak

$\mathcal{L} \subseteq \mathcal{L}'$ iki dil olsun. Bir $\mathcal{L}'$-yapısının $\mathfrak{M}' \restriction \mathcal{L}$ indirgemesinin aynı evrene sahip olduğunu ve $\mathcal{L}$ dışındaki sembolleri unuttuğunu hatırlayın (@def:mstr-expansion). @fig:ulpr-reduct, bir $\mathcal{L}'$-yapıları ailesinden bir $\mathcal{L}$-yapısına giden iki yolu gösterir.

::: proposition prop:ulpr-reduct (İndirgemeler ve ultraçarpımlar)
$(\mathfrak{M}'_i)_{i \in I}$, $\mathcal{L}'$-yapılarının bir ailesi ve $\mathfrak{M}_i = \mathfrak{M}'_i \restriction \mathcal{L}$ olsun. O zaman
$$ \Bigl( \prod_{i \in I} \mathfrak{M}'_i / U \Bigr) \restriction \mathcal{L} = \prod_{i \in I} \mathfrak{M}_i / U . $$
:::

::: figure fig:ulpr-reduct {fig=f8-ulpr-reduct width=0.85}
Karenin çevresindeki iki yol da aynı yapıyı verir. Sağa giden oklar ultraçarpımı alır, aşağı giden oklar $\mathcal{L}'$'nin $\mathcal{L}$'de olmayan sembollerini unutur. Resim elemanları göstermez. Elemanlar iki sonuçta da aynıdır.
:::

::: proof
$\mathfrak{M}'_i$ ve $\mathfrak{M}_i$ yapılarının evreni aynı $M_i$ kümesidir. $U$'ya göre hemen hemen bütün $i$ için $a(i) = b(i)$ olması bağıntısı bir dilin hiçbir sembolünü anmaz, dolayısıyla iki tarafın evreni aynıdır. @def:lsk-ultraproduct gereğince $\mathcal{L}$'nin bir sembolünün bir ultraçarpımdaki anlamı yalnızca bu sembolün çarpanlardaki anlamlarına bağlıdır ve bunlar $\mathfrak{M}'_i$ ile $\mathfrak{M}_i$'de aynıdır.
:::

Demek ki çarpanların kümelerine, fonksiyonlarına ya da elemanlarına yeni adlar verebilir, ultraçarpımı alabilir ve sonra adları orada kullanabiliriz. Başladığımız yapı değişmez.

## Kümeler ve fonksiyonlar

Her $i \in I$ için $D_i \subseteq M_i^k$ olsun. Şöyle yazarız:
$$ \prod_{i \in I} D_i / U = \{ [b] : b(i) \in D_i \text{ şunlar için: } U\text{'ya göre hemen hemen bütün } i \} . $$
Bu, ultraçarpımın sıralı $k$-lilerinin bir kümesidir. Yeni bir $R$ bağıntı sembolünün $\mathfrak{M}_i$ içindeki anlamı $D_i$ ise, @def:lsk-ultraproduct tanımının 3. maddesi gereğince bu küme $R$'nin ultraçarpımdaki anlamıdır. Bu biçimdeki bir kümeye *içsel* denir.

::: proposition prop:ulpr-definable-sets (Tanımlanabilir kümelerin ultraçarpımları vardır)
$\mathfrak{M} = \prod_{i \in I} \mathfrak{M}_i / U$ olsun, $\varphi(x, y)$ bir $\mathcal{L}$-formülü olsun ve $a$, $\prod_{i \in I} M_i$ içindeki fonksiyonlardan oluşan, uzunluğu $y$'ninkine eşit bir sıralı olsun.

1. $U$'ya göre hemen hemen bütün $i$ için $D_i = \varphi(\mathfrak{M}_i, a(i))$ ise $\prod_{i \in I} D_i / U = \varphi(\mathfrak{M}, [a])$ olur.
2. Her $i$ için $D_i \subseteq M_i^k$ ve $E_i \subseteq M_i^l$ olmak üzere $f_i \colon D_i \to E_i$ bir fonksiyon olsun. O zaman $[b] \mapsto [i \mapsto f_i(b(i))]$, $b(i) \notin D_i$ olan $i$ indislerinde herhangi değerlerle, $\prod_{i \in I} D_i / U$ kümesinden $\prod_{i \in I} E_i / U$ kümesine bir $f$ fonksiyonudur. $U$'ya göre hemen hemen bütün $i$ için $f_i$ birebirse $f$ birebirdir; $U$'ya göre hemen hemen bütün $i$ için $f_i$ örtense $f$ örtendir.
:::

::: proof
1. $U$'ya göre hemen hemen bütün $i$ için $b(i) \in D_i$ önermesi $\mathfrak{M}_i \models \varphi(b(i), a(i))$ ile aynıdır. Łoś teoremi gereğince ikincisi, ancak ve ancak $\mathfrak{M} \models \varphi([b], [a])$ ise $U$'ya göre hemen hemen bütün $i$ için geçerlidir.
2. $\mathfrak{M}_i$'yi $D_i$, $E_i$ ve $f_i$'nin grafiği için bağıntı sembolleriyle zenginleştirin. Bir $\sigma$ cümlesi üçüncü bağıntının birinci kümeden ikinci kümeye bir fonksiyonun grafiği olduğunu söyler; başka cümleler bu fonksiyonun birebir ya da örten olduğunu söyler. Ultraçarpımda üçüncü sembolün anlamı, $U$'ya göre hemen hemen bütün $i$ için $f_i(b(i)) = c(i)$ olan $([b], [c])$ ikililerinin kümesidir. Daha büyük dil için Łoś teoremi iddiayı verir ve @prop:ulpr-reduct, $\mathfrak{M}$'nin değişmediğini söyler.
:::

Örneğin her $i$ için $f_i$, $\mathfrak{M}_i$'nin bir otomorfizması olsun. O zaman $f$ ultraçarpımın bir otomorfizmasıdır, çünkü $f$ için bir sembol içeren cümleler $f$'nin $\mathcal{L}$'nin her sembolünü koruduğunu söyler.

1\. maddedeki formül bütün $i$ için aynıdır. Ortak bir formülü olmayan bir küme ailesinin de bir ultraçarpımı vardır ve sonraki örnek bu kümenin yeni olabileceğini gösterir.

::: example ex:ulpr-internal (Hiçbir formülün tanımlamadığı içsel bir küme)
$I = \mathbb{N}$ olsun, $U$ esas olmasın ve $\mathfrak{M}$, $(\mathbb{Q}, <)$ sıralamasının $U$ üzerindeki ultrakuvveti olsun. $D_i = \{0, 1, \dots, i\} \subseteq \mathbb{Q}$ ve $D = \prod_i D_i / U$ olsun. Her $n$ için, $U$'ya göre hemen hemen bütün $i$ için $D_i$'nin en az $n$ elemanı vardır, dolayısıyla $D$ sonsuzdur. $D$'nin en büyük eleman dışındaki her elemanının $D$ içinde bir sonraki elemanı vardır, çünkü bu her $D_i$ için doğrudur.

Parametreli bir formülün $\mathfrak{M}$ içinde $D$'yi tanımladığını varsayalım. $\operatorname{DLO}$ için niceleyici eleme (@thm:dfn-dlo-qe) gereğince $D$, noktaların ve uç noktaları parametreler ya da $\pm \infty$ olan açık aralıkların sonlu bir birleşimidir. $D$ sonsuz olduğundan bu aralıklardan biri boş değildir. Bu aralıkta $u < v$ alın. $D$ içinde $u$'dan sonraki eleman en çok $v$'dir, dolayısıyla aralığın içindedir. Ama sıralama yoğundur, bu yüzden $u$ ile bu eleman arasında aralığın bir noktası daha vardır. Bu nokta $D$ içindedir ve bu bir çelişkidir.
:::

::: check chk:ulpr-los
1. $\mathfrak{M} = (\mathbb{N}, <)$ olsun ve $D_i = \{n \in \mathbb{N} : n > i\}$ olmak üzere $D = \prod_i D_i / U \subseteq \mathbb{N}^{\mathbb{N}} / U$ olsun. $D$ parametrelerle tanımlanabilir mi?
2. $U$ esas olmasın. $(\mathbb{N}, <)$ yapısının ultrakuvvetinin bir alt kümesi olarak $\mathbb{N}$'nin bir üst sınırı olduğunu ve en büyük elemanı olmadığını gösterin. Neden içsel değildir?
3. $\mathbb{F}_p$ üzerinde $f_p(x) = x^2$ olsun. Asallar üzerindeki, esas olmayan hangi $U$ için bu fonksiyonların ultraçarpımı örtendir?
:::
